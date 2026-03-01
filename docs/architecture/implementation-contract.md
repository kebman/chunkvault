# Implementation Contract (Anti-Drift)

Date: 2026-03-01  
Project: chunkvault  
Status: Normative (must be kept in sync with code)

## Purpose

Prevent architectural drift between:
- docs (specs)
- Rust code (implementation)
- future contributors (including future-you)

This document defines:
- the **contract surface** that must remain stable
- the **source-of-truth** rules (docs vs code)
- module boundaries and naming that code MUST follow
- required tests and invariants
- rules for changing specs (versioning and ADR process)

If code and docs disagree, this document tells you how to resolve it.

---

# 1) Sources of Truth (Priority Order)

1. **Wire format**: `docs/architecture/http-wire-format.md`
2. **Manifest format**: `docs/architecture/manifest-format.md`
3. **DB schema**: `docs/architecture/sqlite-schema.md`
4. **API**: `docs/architecture/api.md` (non-normative if conflicting with wire format)
5. **Decisions**: `docs/decisions/*.md`

Code MUST implement the wire/manifest/DB specs exactly.

---

# 2) Versioning Rules (No Silent Changes)

## 2.1 Manifest
- Any incompatible change requires:
  - `manifest_version` increment
  - a new section in `manifest-format.md` describing vNext
  - at least one migration/compat test

## 2.2 Wire format / endpoints
- Any incompatible change requires:
  - new endpoint or new `/v2`
  - or an explicit compatibility mode
- Never change base64url rules, ID lengths, or required headers silently.

## 2.3 DB schema
- Use SQLite migrations.
- No destructive auto-migrations at runtime.
- Schema changes must be captured in:
  - migration file(s)
  - updated `sqlite-schema.md`
  - updated `PRAGMA user_version` target

---

# 3) Required Rust Module Boundaries

To prevent “random code everywhere”, the crates MUST follow these responsibilities.

## 3.1 `cvlib` (shared library)
**Owns the canonical implementation of:**
- ID types and encoding
- chunking
- hashing
- crypto
- manifest structs + CBOR encode/decode
- wire-format validation helpers (IDs, headers)
- error codes (shared enum)

**Must not:**
- perform network IO
- perform database IO
- read/write chunk files directly (except via traits)

## 3.2 `chunkvaultd` (server)
**Owns:**
- HTTP handlers (axum)
- auth/token mapping
- SQLite persistence
- chunk file storage
- accounting updates
- audit logging
- GC scheduling

**Must not:**
- invent new manifest fields
- accept non-canonical encodings
- store plaintext

## 3.3 `chunkvault` (client CLI)
**Owns:**
- scanning local FS
- generating manifests
- managing local cache
- upload/download flows
- conflict behavior on client side
- user config and key handling UX

**Must not:**
- re-implement crypto primitives differently than `cvlib`
- generate non-canonical CBOR
- invent new wire rules

---

# 4) Canonical Types (Single Definition)

These types MUST exist in `cvlib` and be used everywhere:

- `ChunkId([u8; 32])`
- `FileId([u8; 32])`
- `ManifestVersion(u16)`
- `SnapshotId(Vec<u8>)` (bounded 16–32 bytes)
- `VaultId(Vec<u8>)` (bounded 16–32 bytes)
- `UserId(Vec<u8>)` (bounded 16–32 bytes)
- `DeviceId(Vec<u8>)` (bounded 16–32 bytes)

Rules:
- No duplicate implementations of base64url encode/decode.
- All encode/decode lives in `cvlib::id`.

---

# 5) Canonical Encodings

## 5.1 base64url
- base64url without padding (RFC 4648)
- must be identical across client/server

## 5.2 CBOR
- CBOR is canonical on the wire for manifests.
- CBOR encoding MUST be canonical/stable:
  - deterministic map key ordering (if maps are used)
  - stable field ordering for structs
- If deterministic CBOR is hard with chosen crate:
  - enforce “struct-only” encoding (no maps)
  - do not emit arbitrary key maps

---

# 6) Invariants (Must Hold)

## 6.1 Chunk invariants
- `chunk_id == blake3(ciphertext_bytes)`
- ciphertext bytes MUST be stored exactly as received (no rewriting)
- server MUST verify hash before storing

## 6.2 Crypto invariants
- encryption is default (ciphertext stored only)
- AEAD decrypt must fail on tampering
- nonces must never repeat for a given key
- compression happens before encryption (if enabled)

## 6.3 Snapshot invariants
- snapshot commit MUST be atomic:
  - either fully committed with refcounts updated
  - or not committed at all
- server MUST reject snapshot if any referenced chunk is missing

## 6.4 Accounting invariants
- ingress_bytes increments by bytes received on chunk upload (policy locked for MVP)
- egress_bytes increments by bytes sent on chunk download
- stored_byte_seconds_accum must be monotonic

## 6.5 Case sensitivity
- virtual paths are case-sensitive
- clients must detect collisions on case-insensitive FS

## 6.6 Conflicts
- must never silently overwrite conflicting updates
- conflicts create a recoverable alternate path/version

---

# 7) Required Test Suite (Anti-Drift Gates)

These tests MUST exist and MUST pass in CI before merging.

## 7.1 `cvlib` unit tests
1. base64url roundtrip for all ID types
2. chunk_id correctness:
   - hash(ciphertext) == chunk_id
3. encrypt/decrypt roundtrip:
   - plaintext -> compress -> encrypt -> decrypt -> decompress == plaintext
4. AAD mismatch fails decryption
5. canonical CBOR stability test:
   - same manifest struct serializes to identical bytes across runs

## 7.2 server integration tests
1. PUT chunk with wrong chunk_id rejected
2. PUT snapshot with missing chunks rejected
3. Parent snapshot mismatch returns 409
4. Usage counters increment (ingress/egress)
5. Snapshot commit updates `current_bytes`

## 7.3 end-to-end test
- Generate manifest for a small directory
- Upload missing chunks
- Commit snapshot
- Restore into empty directory
- Byte-compare restored files with original

---

# 8) Change Process (How to Evolve Without Drift)

Any change that affects:
- manifest fields
- wire rules
- DB schema
- accounting semantics

MUST include, in the same PR/commit:
1. doc update
2. code update
3. tests updated/added

If it’s a “decision change”:
- add or update a dated decision doc in `docs/decisions/`

---

# 9) Minimal “Spec Checklist” for Each PR

Before merging any PR that touches core:

- [ ] Docs updated (if spec changes)
- [ ] Manifest version bumped if incompatible
- [ ] Wire format unchanged or backward compatible
- [ ] DB schema migration added (if needed)
- [ ] Unit tests updated
- [ ] Integration tests updated
- [ ] End-to-end test still passes

---

# 10) What This Document Does NOT Do

- It does not replace code review.
- It does not define “nice-to-have” features.
- It does not promise public security guarantees.

It exists to keep chunkvault consistent and evolvable.

---

## Summary

This contract freezes the core:
- IDs
- encodings
- manifests
- chunk invariants
- atomic commit rules
- accounting semantics
- required tests

If you follow this, drift becomes visible immediately.
