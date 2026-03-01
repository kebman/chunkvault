# API (HTTP) — MVP

Date: 2026-03-01  
Project: chunkvault  
Status: Draft (intended to become normative for MVP)

## Purpose

Defines the HTTP API between:
- `chunkvault` (client)
- `chunkvaultd` (server)

MVP goals:
- Upload only missing chunks (delta)
- Commit immutable manifests (snapshots)
- Restore by fetching manifests + chunks
- Track per-user ingress/egress + stored bytes-time
- Social-first: requests are authenticated and namespaced to a user vault

Non-goals (MVP):
- Sharing (ACLs, shared folders)
- Cross-user dedup
- Public exposure with TLS automation
- Payments

---

## Transport

- MVP assumes private overlay (WireGuard/Tailscale).
- If running over plain LAN, this is still acceptable because payload chunks are ciphertext.
- TLS can be added later without changing endpoints.

---

## Authentication (MVP)

### Header
All authenticated requests MUST include:

- `Authorization: Bearer <token>`

Server maps token -> `user_id` and `vault_id`.

### Notes
- Token rotation/revocation is server-managed.
- MFA/passkeys/OIDC is later.

---

## Content Types

- JSON for control-plane endpoints
- `application/octet-stream` for chunk bytes
- `application/cbor` for manifest bytes (canonical encoding)

---

## ID encoding (JSON)

In JSON, all binary IDs are encoded as **base64url without padding**.

Types:
- `ChunkId`: 32 bytes (BLAKE3 of ciphertext)
- `SnapshotId`: 16–32 bytes (random)
- `VaultId`, `UserId`, `DeviceId`, `FileId`: bytes (length varies; stable)

Example:

```json
{ "chunk_id": "n8xq8m9r...base64url..." }
````

---

## Error model

All errors return JSON:

```json
{
  "error": {
    "code": "SOME_CODE",
    "message": "Human readable",
    "details": { "optional": "object" }
  }
}
```

Common HTTP codes:

- `400` invalid input
- `401` missing/invalid auth
- `403` not allowed
- `404` not found
- `409` conflict (snapshot parent mismatch, etc.)
- `413` payload too large
- `429` rate limited
- `500` server error

---

# Endpoints

Base path: `/v1`

## 1) Health

### GET /v1/health

No auth required (optional to keep private).

Response `200`:

```json
{
  "status": "ok",
  "server_time_ms": 0,
  "version": "0.1.0"
}
```

---

## 2) Auth bootstrap (optional MVP)

If you want a simple local bootstrap to create tokens:

### POST /v1/admin/bootstrap

- MAY be disabled in production builds.
- Intended for local testing.

Request:

```json
{
  "username": "krister",
  "device_id": "base64url..."
}
```

Response `200`:

```json
{
  "user_id": "base64url...",
  "vault_id": "base64url...",
  "token": "opaque-token-string"
}
```

(If you already have a config-based token system, skip this endpoint.)

---

## 3) Chunk existence check (delta preflight)

### POST /v1/chunks/has

Auth required.

Purpose:  
Client sends many chunk IDs; server returns which are missing.

Request:

```json
{
  "chunk_ids": ["base64url...", "base64url..."],
  "want": "missing" 
}
```

Response `200`:

```json
{
  "missing": ["base64url...", "base64url..."],
  "present_count": 123,
  "missing_count": 2
}
```

Notes:

- Server MAY limit list size (e.g., max 50k IDs). If exceeded: `413`.
- This endpoint does not change accounting.

---

## 4) Upload a chunk (ciphertext bytes)

### PUT /v1/chunks/{chunk_id}

Auth required.

Headers:

- `Content-Type: application/octet-stream`
- `Content-Length: <n>`

Body:

- raw ciphertext chunk bytes (already encrypted client-side)

Response `201` (created):

```json
{ "stored": true, "chunk_id": "base64url...", "cipher_len_bytes": 123456 }
```

Response `200` (already exists):

```json
{ "stored": false, "chunk_id": "base64url...", "cipher_len_bytes": 123456 }
```

Accounting:

- Increments `ingress_bytes` by bytes received (even if already exists) OR only if stored.
    - **MVP recommendation:** increment by bytes received (honest network use).
    - If you prefer "only stored", document it clearly.

Validation:

- Server MUST verify that `blake3(body) == chunk_id` else `400 BAD_CHUNK_HASH`.

Rate limiting:

- Server MAY enforce per-user upload rate / concurrent uploads.

---

## 5) Download a chunk

### GET /v1/chunks/{chunk_id}

Auth required.

Response `200`:

- `Content-Type: application/octet-stream`
- Body: raw ciphertext bytes

Response `404` if not found.

Accounting:

- Increment `egress_bytes` by bytes sent.

Caching:

- Clients MAY cache chunks locally (dedup restore speedup).

---

## 6) Commit a snapshot manifest (create)

### PUT /v1/snapshots/{snapshot_id}

Auth required.

Headers:

- `Content-Type: application/cbor`
- `X-CV-Device-Id: <base64url...>` (optional if token already binds device)
- `X-CV-Parent-Snapshot-Id: <base64url...>` (optional but recommended)
- `X-CV-Manifest-Hash: <base64url...>` (optional: blake3(manifest bytes))

Body:

- manifest CBOR bytes (as defined in `docs/architecture/manifest-format.md`)

Response `201`:

```json
{
  "snapshot_id": "base64url...",
  "vault_id": "base64url...",
  "created_at_ms": 0,
  "file_count": 42
}
```

Conflict detection:

- If `Parent-Snapshot-Id` provided and does not match server’s current head snapshot for this vault:
    - Return `409 SNAPSHOT_PARENT_MISMATCH`
    - Include server head snapshot id in details:

```json
{
  "error": {
    "code": "SNAPSHOT_PARENT_MISMATCH",
    "message": "Parent does not match server head",
    "details": { "server_head_snapshot_id": "base64url..." }
  }
}
```

Atomicity:

- Server MUST validate that all referenced `chunk_id`s exist before accepting snapshot.
    - If missing: `409 SNAPSHOT_MISSING_CHUNKS` with a capped list of missing chunk_ids.

Accounting:

- On successful commit:
    - Update refcounts (increment for referenced, decrement for dereferenced)
    - Update `current_bytes` (ciphertext referenced by active head snapshot)
    - Accumulate byte-seconds (event-ready logic) OR let snapshot job do it
    - Record audit event `SNAPSHOT_CREATED`

---

## 7) Get a snapshot manifest (read)

### GET /v1/snapshots/{snapshot_id}

Auth required.

Response `200`:

- `Content-Type: application/cbor`
- Body: manifest bytes

Optional headers:

- `X-CV-Manifest-Hash: <base64url...>` (server computed)
- `X-CV-Created-At-Ms: <ms>`

---

## 8) Get current vault head snapshot

### GET /v1/vault/head

Auth required.

Response `200`:

```json
{
  "vault_id": "base64url...",
  "head_snapshot_id": "base64url...",
  "created_at_ms": 0
}
```

---

## 9) Usage report (bargaining chip)

### GET /v1/usage?period=month&year=2026&month=3

Auth required.

Response `200`:

```json
{
  "user_id": "base64url...",
  "vault_id": "base64url...",
  "period": { "type": "month", "year": 2026, "month": 3 },
  "storage": {
    "stored_byte_seconds": 1234567890,
    "gb_hours": 12.34,
    "current_bytes": 987654321
  },
  "bandwidth": {
    "ingress_bytes": 111,
    "egress_bytes": 222,
    "ingress_gb": 0.0,
    "egress_gb": 0.0
  }
}
```

Notes:

- Server can compute month boundaries in local server time (document timezone).
- If no period query is given, default to "current month".

---

## 10) Optional: rate limits / quotas introspection

### GET /v1/limits

Auth required.

Response `200`:

```json
{
  "max_has_ids": 50000,
  "max_chunk_bytes": 16777216,
  "max_concurrent_uploads": 4,
  "upload_bytes_per_sec": 5000000
}
```

---

# Client flows (MVP)

## Upload (sync) flow

1. Client scans files -> chunks plaintext via FastCDC
2. Encrypt each chunk, compute `chunk_id`
3. POST `/chunks/has` with chunk IDs
4. PUT each missing chunk `/chunks/{chunk_id}`
5. PUT `/snapshots/{snapshot_id}` with manifest
6. Done

## Restore flow

1. GET `/vault/head` -> snapshot id
2. GET `/snapshots/{snapshot_id}` -> manifest
3. For each file, GET missing chunks `/chunks/{chunk_id}`
4. Verify hash, decrypt, decompress, reconstruct

---

# Payload limits (recommended defaults)

- `max_chunk_bytes`: 4–16 MiB ciphertext (tunable)
- `max_has_ids`: 50k per request
- `max_manifest_bytes`: 5–50 MiB (depending on directory size; tunable)

Server should return `413` with details if exceeded.

---

# Open questions (explicit)

1. Multipart chunk upload (resume) — likely unnecessary if chunks are small.
2. Tombstones vs full snapshot listings — TBD.
3. Device registration endpoint — optional; can be purely client-side.
4. Admin endpoints for listing users/vaults — later.

---

# Summary

This API keeps the MVP small:

- has/check/upload/download chunks
- commit/read snapshots
- head discovery
- usage report

Everything else (sharing, TLS automation, payments) can be layered on later.
