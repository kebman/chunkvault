Suggested path:

`~/projects/chunkvault/docs/architecture/manifest-format.md`

```markdown
# Manifest Format

Date: 2026-03-01  
Project: chunkvault  
Status: Draft (intended to become normative)

## Purpose

A **manifest** is an immutable description of a file tree snapshot inside a user vault.
It maps logical paths to ordered encrypted chunks and captures enough metadata to:

- Upload only missing chunks (delta sync)
- Restore bytes exactly
- Detect corruption/tampering deterministically
- Support conflict handling and versioning
- Support usage accounting (ciphertext-based)

Manifests are **append-only**: new versions are written; old versions are retained per policy.

---

## Encoding

Baseline:
- Encoding: **CBOR**
- Serde: `serde` + CBOR crate (e.g. `ciborium`)
- All numeric fields are unsigned unless otherwise specified.
- All IDs are explicit bytes (not hex strings) in the serialized form.

Human tooling:
- CLI may export a JSON view for debugging, but CBOR is canonical.

---

## Versioning

All manifests include:
- `manifest_version: u16`
- `crypto_suite: CryptoSuiteId`
- `kdf_suite: KdfSuiteId`

Rules:
- Readers MUST reject unknown `manifest_version` unless explicitly configured otherwise.
- Crypto/KDF suite IDs are versioned to allow future migrations.

Initial values:
- `manifest_version = 1`
- `crypto_suite = 1` (XChaCha20-Poly1305 + BLAKE3)
- `kdf_suite = 1` (Argon2id)

---

## Identity and naming

Definitions:
- **vault_id**: stable identifier of a user vault (bytes)
- **user_id**: authenticated user identity (bytes)
- **device_id**: stable client identity used for conflict attribution (bytes)
- **snapshot_id**: unique ID for this manifest (bytes), e.g. random 16/32 bytes
- **parent_snapshot_id**: optional ID of previous snapshot (bytes)

Notes:
- `user_id` is used for authorization and accounting.
- `vault_id` is used to bind ciphertext context (AAD) and prevent cross-vault chunk reuse.

---

## Path semantics

- Paths are **case-sensitive** in the virtual namespace.
- Path separator is `/`.
- Paths are normalized:
  - no `.` or `..`
  - no empty segments
  - no leading `/`
- Clients on case-insensitive filesystems must detect collisions.

---

## Data model

### High-level structure

A manifest represents a directory tree snapshot:
- `entries`: list of file entries and directory entries
- Directories may be implicit (derived from file paths) or explicit entries (TBD)
- MVP can treat directories as implicit; later may add explicit directory metadata.

---

## Cryptographic binding (AAD)

Each encrypted chunk uses AEAD with AAD to prevent mix-and-match attacks.

### Normative AAD construction (v1)

AAD is bytes of:

```

"chunkvault:aad:v1" ||
vault_id ||
user_id ||
chunk_plain_hash ||
chunk_index_u32 ||
file_id

```

Where:
- `chunk_plain_hash` is BLAKE3 of the plaintext chunk bytes (before compression).
- `chunk_index_u32` is the chunk’s ordinal index within the file (0-based).
- `file_id` is a stable file identifier (see below).

Rationale (short):
- Binds chunks to a specific vault + user.
- Binds chunk to its position and file identity (prevents reordering attacks).
- Includes plaintext hash to bind encryption to the original content (optional but useful).

### Alternative AAD (allowed later)
A future version may remove `chunk_plain_hash` if overhead is undesired.
If changed, `aad_scheme_id` MUST be incremented.

Manifest must specify:
- `aad_scheme_id: u16` (initial = 1)

---

## File identity (`file_id`)

A file has:
- logical `path`
- stable `file_id` to survive rename/move (later)

MVP options:
- Option A (simple): `file_id = blake3(path_bytes)`
  - Rename changes `file_id` (acceptable for MVP).
- Option B (better): random `file_id` assigned at first sight and tracked in local client state
  - Enables rename detection (later).

### Decision
- MVP: Option A
- Later: Option B with local path<->file_id map.

Manifest stores `file_id` explicitly.

---

## Chunk model

### Chunk IDs
- `chunk_id = blake3(chunk_cipher_bytes)` (32 bytes)

### Nonce
- 24 bytes nonce (XChaCha20-Poly1305)
- Stored per chunk.

### Ciphertext length
- Stored explicitly for accounting and verification.

### Compression
- Stored as a flag / enum in the chunk record.

---

## Manifest schema (CBOR / serde)

All byte arrays below are raw bytes in CBOR (major type 2).

### Types

#### `ManifestV1`

Fields:

- `manifest_version: u16` (must be 1)
- `crypto_suite: u16` (must be 1)
- `kdf_suite: u16` (must be 1)
- `aad_scheme_id: u16` (must be 1)

- `vault_id: bytes`
- `user_id: bytes`
- `device_id: bytes`

- `snapshot_id: bytes`
- `parent_snapshot_id: optional<bytes>`

- `created_at_unix_ms: u64`

- `root: DirectoryListingV1` (or `entries: Vec<EntryV1>`)

- `stats: ManifestStatsV1` (optional but recommended)

#### `DirectoryListingV1`
- `entries: Vec<EntryV1>`

#### `EntryV1` (enum)
Either:
- `FileEntryV1`
- `TombstoneV1` (optional; for deletions without full rescan semantics)
- (Later) `DirEntryV1` (explicit directories)

#### `FileEntryV1`
- `path: string` (normalized, `/` separated, case-sensitive)
- `file_id: bytes` (see above)
- `size_plain_bytes: u64` (original file size)
- `mtime_unix_ms: u64` (source mtime)
- `mode_bits: optional<u32>` (later; ignore on restore in MVP)
- `chunks: Vec<ChunkRefV1>`
- `whole_file_hash: optional<bytes>` (BLAKE3 over plaintext file bytes OR over chunk_plain_hashes; defined below)

#### `ChunkRefV1`
- `chunk_id: bytes` (32 bytes)
- `nonce: bytes` (24 bytes)
- `cipher_len_bytes: u32`
- `plain_len_bytes: u32` (optional; useful for progress)
- `flags: u16`
  - bit 0: compressed_zstd
  - remaining bits reserved

#### `TombstoneV1` (optional)
- `path: string`
- `deleted_at_unix_ms: u64`

#### `ManifestStatsV1` (optional)
- `file_count: u32`
- `total_plain_bytes: u64`
- `total_cipher_bytes: u64` (sum of referenced chunk ciphertext sizes; may double-count shared chunks)
- `unique_chunk_count: optional<u64>` (if known)
- `note: optional<string>` (debug)

---

## Whole-file hash definition

`whole_file_hash` is optional but recommended for end-to-end integrity.

Two valid strategies (pick one; MVP picks A):

A) Hash over plaintext bytes:
- `whole_file_hash = blake3(file_plain_bytes)`

B) Hash over plaintext chunk hashes:
- `whole_file_hash = blake3( chunk_plain_hash_0 || chunk_plain_hash_1 || ... )`

### Decision
- MVP: **A** (simpler to reason about; can be computed during scan)

---

## Conflict handling metadata (manifest-level)

Conflicts are represented by creating new file entries with conflict paths.
To help humans, store attribution:

Manifest fields (optional now, recommended later):
- `conflict_of_snapshot_id: optional<bytes>`
- `conflict_reason: optional<string>`

MVP can omit these.

---

## Validation rules (normative)

A reader MUST validate:
1. `manifest_version`, `crypto_suite`, `kdf_suite`, `aad_scheme_id` are supported.
2. All paths are normalized and contain no illegal segments.
3. For each file:
   - chunk list is non-empty unless file size is 0
   - chunk refs have correct lengths (chunk_id 32 bytes, nonce 24 bytes)
4. On restore:
   - fetched chunk bytes hash to `chunk_id`
   - AEAD decrypt succeeds with derived key + nonce + AAD
   - decompression succeeds if flagged
   - reconstructed plaintext length matches `size_plain_bytes`
   - optional `whole_file_hash` matches

A writer SHOULD:
- Keep manifests small by using chunk refs rather than embedding data.
- Avoid rewriting old manifests; create new snapshots.

---

## Key derivation and where KDF params live

KDF parameters are not stored per manifest; they belong to a user vault config.

Store in vault config (separate document / db table):
- `kdf_suite`
- salt
- memory/time/parallelism params
- key version

Manifest references only `kdf_suite` and `crypto_suite`.

---

## Open questions (explicit)

1. File identity: move to stable random `file_id` once rename detection matters.
2. Directory entries: MVP can treat directories as implicit.
3. Tombstones: optional; may simplify deletions and incremental sync.
4. AAD content: current scheme includes `chunk_plain_hash`. If too heavy, revise in v2.

---

## Minimal JSON debug view (non-normative)

CLI may offer:

- `chunkvault manifest show --json <manifest.cbor>`

But JSON is not authoritative.

---

## Summary

Manifest v1 is:
- immutable, versioned
- per-user, per-vault bound
- file tree snapshot with encrypted chunk references
- designed for delta sync, corruption detection, and future extensibility
```

If you want next: I can write `docs/architecture/sqlite-schema.md` that matches this manifest model (users, vaults, snapshots, chunk index, refcounts, accounting accumulators, and audit log tables).

