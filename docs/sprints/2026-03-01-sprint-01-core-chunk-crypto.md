# Sprint: Core Chunk + Crypto Integrity

Date: 2026-03-01  
Project: chunkvault  
Branch: sprint-core-chunk-crypto  
Status: Active (when branch created)

---

## Purpose

Lock down the **mathematical core** of chunkvault before building:

- HTTP
- SQLite
- Server
- Social layer
- Accounting logic

This sprint ensures:

- Chunking is stable.
- Encryption is correct.
- Chunk IDs are deterministic.
- AAD binding works.
- Manifest encoding is deterministic.
- Restore reconstructs identical bytes.

If this sprint is wrong, everything built later is unsafe.

---

## Scope (Frozen)

Work inside:

```
crates/cvlib/
```

No other crates.
No networking.
No database.
No filesystem persistence.
All operations in-memory.

---

## Deliverables

### 1. Strongly Typed IDs

Implement:

- `ChunkId([u8; 32])`
- `FileId([u8; 32])`
- `SnapshotId(Vec<u8>)`
- `VaultId(Vec<u8>)`
- `UserId(Vec<u8>)`
- `DeviceId(Vec<u8>)`

Requirements:

- Length validation enforced.
- Base64url encode/decode centralized.
- No stringly-typed IDs allowed.

---

### 2. Hashing

Implement:

```
blake3_hash(data: &[u8]) -> [u8; 32]
```

Rules:

- No direct blake3 usage outside hash module.
- Deterministic across runs.

---

### 3. Chunking (FastCDC)

Implement:

```
chunk_bytes(input: &[u8]) -> Vec
```

Where:

```
struct Chunk {  
index: u32,  
plain: Vec,  
}
```

Rules:

- Deterministic boundaries.
- No encryption or compression inside chunking module.

---

### 4. Compression

Implement:

```
compress(data: &[u8]) -> Vec  
decompress(data: &[u8]) -> Vec
```

Rules:

- Compression happens before encryption.
- Decompression must restore identical bytes.

---

### 5. Encryption (XChaCha20-Poly1305)

Implement:

```
encrypt(key, plaintext, aad) -> Ciphertext  
decrypt(key, ciphertext, aad) -> plaintext
```

Where:

```
struct Ciphertext {  
nonce: [u8; 24],  
bytes: Vec,  
}
```

Rules:

- Unique nonce per encryption.
- Decrypt must fail on tampering.
- No unwraps.

---

### 6. AAD Construction (v1)

Implement:

```
build_aad_v1(  
vault_id,  
user_id,  
file_id,  
chunk_plain_hash,  
chunk_index  
) -> Vec
```

Rules:

- Byte-for-byte deterministic.
- Must match manifest specification.
- No hidden randomness.

---

### 7. Chunk ID Rule

Define:

```
chunk_id = blake3(ciphertext_bytes)
```

Server-independent.
Pure function.

---

### 8. Minimal ManifestV1

Implement:

- `ManifestV1`
- `FileEntryV1`
- `ChunkRefV1`

Implement:

```
encode_manifest(&ManifestV1) -> Vec  
decode_manifest(&[u8]) -> ManifestV1
```

Rules:

- Canonical CBOR only.
- Serialize → deserialize → serialize must produce identical bytes.

---

## Required Tests (Must All Pass)

### Test 1 — Chunk Determinism

Given identical plaintext:

- Same chunk boundaries.
- Same ciphertext.
- Same chunk IDs.

---

### Test 2 — Delta Sanity

Modify small region in large buffer:

- Only affected chunks differ.
- Unaffected chunks identical.

---

### Test 3 — AEAD Integrity

- Flip 1 bit in ciphertext → decrypt fails.
- Flip 1 bit in AAD → decrypt fails.

---

### Test 4 — Chunk ID Invariant

- `blake3(ciphertext) == chunk_id`
- Mutated ciphertext must fail match.

---

### Test 5 — CBOR Stability

- Serializing same manifest twice produces identical bytes.
- Decode + re-encode produces identical bytes.

---

### Test 6 — Full Roundtrip Restore

Given random 5–10 MB buffer:

- chunk
- compress
- encrypt
- reconstruct via decrypt + decompress

Result must equal original byte-for-byte.

---

## Explicitly Out of Scope

- HTTP
- SQLite
- Snapshot commit transactions
- Refcounts
- Accounting
- Auth
- CLI UX
- Filesystem scanning

---

## Definition of Done

Sprint is complete when:

- All required tests pass.
- No `unwrap()` in core library logic.
- No `TODO` in crypto pipeline.
- `cargo fmt` clean.
- `cargo clippy` clean.
- Code aligns with:
  - `implementation-contract.md`
  - `manifest-format.md`

---

## Exit Criteria

You must be able to:

- Feed arbitrary bytes.
- Produce chunk IDs + ciphertext.
- Restore original bytes exactly.
- Confirm determinism across runs.

Only then may Sprint 2 begin.

---

## Strategic Reminder

This sprint builds:

> The mathematical core of chunkvault.

Everything else is plumbing.

