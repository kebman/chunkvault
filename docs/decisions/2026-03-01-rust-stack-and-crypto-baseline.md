# Rust Stack and Crypto Baseline

Date: 2026-03-01  
Project: chunkvault  
Status: Accepted

## Decision

chunkvault will be implemented in **Rust**.

## Rationale (short)

- Hot path is streaming IO + CPU work (chunking, hashing, compression, encryption).
- Rust gives strong correctness guarantees for crypto, storage integrity, and concurrency.
- Single static-ish binaries are ideal for cross-platform distribution (macOS ARM64, Linux, Windows).
- Long-lived daemon safety and data correctness are prioritized over fastest initial dev speed.

---

## Target platforms

- macOS (Apple Silicon + Intel)
- Linux (Arch and other distros)
- Windows 10/11

---

## Repo structure (proposed)

```
chunkvault/  
crates/  
chunkvault/ # CLI  
chunkvaultd/ # daemon/server  
cvlib/ # shared library: chunking, crypto, manifest, storage primitives  
docs/  
data/ # local dev only (gitignored)
```

---

## Rust stack (baseline)

### Runtime + server
- Async runtime: `tokio`
- HTTP server: `axum`
- HTTP client: `reqwest`

### Serialization
- Primary: `serde`
- Manifest encoding: **CBOR**
  - `ciborium` (or equivalent CBOR crate)
- Optional later: protobuf (`prost`) if needed for strict schemas

### Storage
- Metadata DB: `sqlite` via `sqlx` (recommended) or `rusqlite`
- Chunk storage: filesystem files under sharded paths (portable)

### CLI
- Argument parsing: `clap`
- Logging: `tracing` + `tracing-subscriber`
- Config: `figment` or minimal `serde` config file reader

---

## Crypto baseline (accepted)

### Goals
- Encryption-at-rest is **default**.
- Server stores **only ciphertext** (zero plaintext on server).
- Delta sync must remain effective (content-defined chunking must work).
- Integrity is explicit: corruption should be detected deterministically.

### Algorithms (defaults)
- Chunking: **FastCDC** (content-defined chunking)
- Hash: **BLAKE3**
- Encryption: **XChaCha20-Poly1305** (AEAD)
- Compression: **zstd** (default ON, before encryption)

### Crates (expected)
- `blake3`
- `chacha20poly1305` (with XChaCha20-Poly1305 support)
- `rand` or `rand_core` (nonce generation)
- `zstd`

---

## Encryption pipeline (normative)

### Plaintext handling
- Plaintext is read from the user’s source folders.
- Plaintext is **never** persisted into the vault store.
- Plaintext is processed in streaming form where possible.

### Chunk-then-encrypt (chosen)
To preserve delta efficiency:

1. Read plaintext file stream
2. Chunk plaintext via FastCDC => `chunk_plain`
3. Compress: `chunk_comp = zstd(chunk_plain)` (default)
4. Encrypt per chunk:
   - Generate nonce `N`
   - `chunk_cipher = AEAD_Encrypt(K_user, N, chunk_comp, AAD)`
5. Compute chunk id:
   - `chunk_id = blake3(chunk_cipher)`
6. Upload/store only missing `chunk_id`s
7. Commit manifest that references ordered `(chunk_id, len, nonce, flags)`

**Why this choice:** CDC boundaries remain stable even when inserts occur, so only affected chunks change.

---

## Key management (baseline)

### Key model
- Each user vault has a master key `K_user`.
- `K_user` is derived or stored locally on clients:
  - MVP: passphrase-derived key is acceptable.
  - Later: store in OS keychain (macOS Keychain / Windows Credential Manager / Linux secret service).

### Derivation (MVP)
- Derive `K_user` from passphrase using a modern KDF.
  - Recommended: `argon2id` (crate `argon2`)
- Store only:
  - salt
  - KDF params
  - key id / version

### Per-chunk nonces
- Each chunk encryption uses a unique nonce (24 bytes for XChaCha).
- Nonces are stored in the manifest (or deterministically derived later if needed).

### AAD (Associated Data)
Bind ciphertext to context to prevent mix-and-match:
- AAD should include: `user_id`, `vault_id`, `chunk_id_version`, possibly `file_id`
- Keep it stable and versioned.

---

## Integrity and corruption detection

- AEAD provides per-chunk integrity (tamper detection).
- `chunk_id = blake3(ciphertext)` additionally detects storage corruption/mismatch.
- Restore verifies:
  - chunk hash matches id
  - AEAD decrypt succeeds
  - optional whole-file hash (manifest-level) matches

---

## Transport security (baseline)

- MVP assumes private network overlay:
  - **WireGuard/Tailscale** recommended
- Therefore TLS is optional initially.
- If exposed beyond private overlay:
  - Add TLS (mTLS or standard TLS + token) later.

Regardless of TLS/WG:
- Payload chunks are already ciphertext; transport is defense-in-depth.

---

## Accounting (ties to crypto/store)

- Storage usage is computed on **ciphertext size** (real disk use).
- Bandwidth usage is computed on transferred bytes (ciphertext).
- Snapshot accumulator stores:
  - `stored_byte_seconds`
  - `ingress_bytes`
  - `egress_bytes`

This keeps accounting honest and implementation-simple.

---

## Non-goals (for this decision)

- Multi-user sharing semantics (shared folders / shared containers)
- Cross-user dedup fairness policy
- Automated payments
- Full metadata fidelity (xattrs/ACLs/resource forks)
- Public TLS automation

---

## Follow-up docs

- `docs/architecture/containers-vs-chunks.md` (already created)
- Next recommended:
  - `docs/architecture/manifest-format.md`
  - `docs/architecture/sqlite-schema.md`
  - `docs/security/threat-model.md`
