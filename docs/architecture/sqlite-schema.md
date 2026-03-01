# SQLite Schema

Date: 2026-03-01  
Project: chunkvault  
Status: Draft (intended to become normative for MVP)

## Purpose

This document defines the SQLite schema for:

- Users and vault identity
- Snapshots (manifests)
- Chunk index and refcounts
- Accounting (snapshot-based, event-ready)
- Basic audit logging

Goals:

- Simple
- Correct
- Easy to evolve
- No premature optimization
- Compatible with snapshot accounting now and event-based later

SQLite is the single source of truth for metadata.  
Chunk ciphertext is stored on filesystem.

---

# Design Principles

1. All IDs are stored as BLOB (raw bytes), not hex strings.
2. Time is stored as INTEGER (unix ms).
3. Refcounts are explicit.
4. Accounting uses accumulated byte-seconds.
5. Schema is append-friendly.
6. Avoid cascading deletes that risk accidental data loss.

---

# Tables

## 1. users

Represents authenticated identities.

```sql
CREATE TABLE users (
    user_id            BLOB PRIMARY KEY,
    username           TEXT UNIQUE NOT NULL,
    created_at_ms      INTEGER NOT NULL,
    is_active          INTEGER NOT NULL DEFAULT 1
);
```

Notes:

- `user_id` = stable binary ID (e.g., 16–32 random bytes).
- `username` is display only.

---

## 2. vaults

Logical container per user.

```sql
CREATE TABLE vaults (
    vault_id           BLOB PRIMARY KEY,
    user_id            BLOB NOT NULL,
    created_at_ms      INTEGER NOT NULL,
    FOREIGN KEY(user_id) REFERENCES users(user_id)
);
```

MVP assumption:

- One vault per user.

Future:

- Multiple vaults per user allowed.

---

## 3. snapshots

Each row represents one manifest (snapshot).

```sql
CREATE TABLE snapshots (
    snapshot_id            BLOB PRIMARY KEY,
    vault_id               BLOB NOT NULL,
    parent_snapshot_id     BLOB,
    created_at_ms          INTEGER NOT NULL,
    device_id              BLOB NOT NULL,
    manifest_cipher_bytes  INTEGER NOT NULL,
    file_count             INTEGER,
    total_plain_bytes      INTEGER,
    FOREIGN KEY(vault_id) REFERENCES vaults(vault_id)
);
```

Notes:

- `manifest_cipher_bytes` is size of serialized manifest blob.
- Manifest blob should be stored on filesystem under `manifests/<vault_id>/<snapshot_id>.cbor`.

---

## 4. snapshot_files

Flattened file entries per snapshot.

```sql
CREATE TABLE snapshot_files (
    snapshot_id        BLOB NOT NULL,
    file_id            BLOB NOT NULL,
    path               TEXT NOT NULL,
    size_plain_bytes   INTEGER NOT NULL,
    mtime_unix_ms      INTEGER NOT NULL,
    whole_file_hash    BLOB,
    PRIMARY KEY (snapshot_id, file_id),
    FOREIGN KEY(snapshot_id) REFERENCES snapshots(snapshot_id)
);
```

Notes:

- `path` is normalized and case-sensitive.
- `file_id` may initially be `blake3(path)`; later may become stable random ID.

---

## 5. snapshot_file_chunks

Ordered mapping of file → chunk refs.

```sql
CREATE TABLE snapshot_file_chunks (
    snapshot_id        BLOB NOT NULL,
    file_id            BLOB NOT NULL,
    chunk_index        INTEGER NOT NULL,
    chunk_id           BLOB NOT NULL,
    nonce              BLOB NOT NULL,
    cipher_len_bytes   INTEGER NOT NULL,
    plain_len_bytes    INTEGER,
    flags              INTEGER NOT NULL,
    PRIMARY KEY (snapshot_id, file_id, chunk_index),
    FOREIGN KEY(snapshot_id, file_id)
        REFERENCES snapshot_files(snapshot_id, file_id)
);
```

Notes:

- `chunk_index` preserves order.
- `chunk_id` references the global `chunks` table.
- `nonce` length must be validated at application layer.

---

## 6. chunks

Global chunk index.

```sql
CREATE TABLE chunks (
    chunk_id            BLOB PRIMARY KEY,
    cipher_len_bytes    INTEGER NOT NULL,
    created_at_ms       INTEGER NOT NULL,
    refcount            INTEGER NOT NULL
);
```

Notes:

- `refcount` counts total references across all snapshots.
- Refcount is updated transactionally during snapshot commit.

MVP:

- Refcount is maintained strictly.

Later:

- Refcounts can be rebuilt via a full scan if corruption occurs.

---

## 7. accounting_users

Per-user accounting accumulator.

```sql
CREATE TABLE accounting_users (
    user_id                    BLOB PRIMARY KEY,
    current_bytes              INTEGER NOT NULL DEFAULT 0,
    last_bytes_update_ms       INTEGER NOT NULL,
    stored_byte_seconds_accum  INTEGER NOT NULL DEFAULT 0,
    ingress_bytes              INTEGER NOT NULL DEFAULT 0,
    egress_bytes               INTEGER NOT NULL DEFAULT 0,
    FOREIGN KEY(user_id) REFERENCES users(user_id)
);
```

Field meanings:

- `current_bytes`  
    Current total referenced ciphertext bytes for the active snapshot.
- `last_bytes_update_ms`  
    Last timestamp at which `current_bytes` was accounted.
- `stored_byte_seconds_accum`  
    Accumulated byte-seconds up to `last_bytes_update_ms`.
- `ingress_bytes`  
    Total uploaded ciphertext bytes.
- `egress_bytes`  
    Total downloaded ciphertext bytes.

---

## 8. audit_log

Lightweight operational audit.

```sql
CREATE TABLE audit_log (
    id                INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id           BLOB,
    event_type        TEXT NOT NULL,
    related_id        BLOB,
    created_at_ms     INTEGER NOT NULL,
    details_json      TEXT
);
```

Examples of `event_type`:

- SNAPSHOT_CREATED
- CHUNK_UPLOADED
- CHUNK_DELETED
- CONFLICT_CREATED

---

# Accounting Algorithms

## Snapshot-based accumulation (MVP)

When a snapshot is committed or during periodic job:

1. `now_ms = current_time`
2. `delta_ms = now_ms - last_bytes_update_ms`
3. `stored_byte_seconds_accum += current_bytes * (delta_ms / 1000)`
4. `last_bytes_update_ms = now_ms`

If snapshot changes referenced bytes:

- Run accumulation first.
- Then update `current_bytes`.

## Reporting

To compute GB-hours:

```text
gb_hours = stored_byte_seconds_accum / 1024^3 / 3600
```

To compute bandwidth in GB:

```text
ingress_gb = ingress_bytes / 1024^3
egress_gb  = egress_bytes / 1024^3
```

---

# Snapshot Commit Transaction (Normative Flow)

All changes must happen inside a single SQL transaction.

1. Insert row into `snapshots`.
2. Insert rows into `snapshot_files`.
3. Insert rows into `snapshot_file_chunks`.
4. For each referenced `chunk_id`:
    - If chunk does not exist:
        - Insert into `chunks` with `refcount = 1`.
    - Else:
        - Increment `refcount`.
5. Compare against previous snapshot:
    - For chunks no longer referenced:
        - Decrement `refcount`.
6. Update accounting:
    - Accumulate byte-seconds.
    - Update `current_bytes`.

Commit transaction.

---

# Garbage Collection

A chunk is eligible for deletion if:

```text
refcount = 0
```

GC policy:

- Do not delete immediately.
- Mark as eligible.
- Periodic GC job deletes orphan chunks from disk and removes DB row.

Never delete chunks in the same transaction as refcount decrement.

---

# Required Indexes

```sql
CREATE INDEX idx_snapshots_vault ON snapshots(vault_id);
CREATE INDEX idx_snapshot_files_path ON snapshot_files(path);
CREATE INDEX idx_snapshot_file_chunks_chunk ON snapshot_file_chunks(chunk_id);
CREATE INDEX idx_chunks_refcount ON chunks(refcount);
CREATE INDEX idx_audit_user ON audit_log(user_id);
```

---

# Migration Strategy

- Use `PRAGMA user_version` for schema versioning.
- Migrations are append-only.
- Never auto-drop tables.
- Prefer additive schema changes.

---

# Summary

The schema:

- Separates ciphertext storage (filesystem) from metadata (SQLite).
- Uses explicit refcounts for safe garbage collection.
- Supports snapshot-based accounting now.
- Is ready for event-based accounting later without structural redesign.
- Aligns with social-first architecture (user → vault → snapshots).
