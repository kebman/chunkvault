# chunkvault

Encrypted, chunk-based, social-first storage engine with deterministic manifests and usage accounting.

---

## Overview

chunkvault is a Rust-based storage engine built around:

- Content-defined chunking (delta-efficient updates)
- Mandatory client-side encryption
- Immutable snapshot manifests
- Deterministic encoding and hashing
- Per-user vault isolation
- Measurable storage and bandwidth usage

It is designed to be precise, predictable, and extensible.

---

## Core Ideas

### Deterministic Storage

Files are split into stable chunks using content-defined chunking.

Each chunk is:

- Compressed
- Encrypted (XChaCha20-Poly1305)
- Identified by `blake3(ciphertext)`

The same input produces the same chunk boundaries and IDs.

---

### Immutable Snapshots

State is represented as append-only manifests:

- Versioned
- Canonically encoded (CBOR)
- Referencing encrypted chunks

Snapshots are atomic and reproducible.

---

### Social-First Architecture

From day one:

- Multiple users
- Isolated vaults
- Explicit identity
- Usage visibility

Storage and bandwidth are measurable:

- Stored byte-seconds (GB-hours)
- Ingress bytes
- Egress bytes

Fairness is built into the model.

---

### Explicit Cryptographic Boundaries

- Encryption is default-on.
- Server stores only ciphertext.
- Integrity is verified at every step.
- Public contracts are versioned.
- No silent behavior changes.

---

## Architecture Snapshot

```
plaintext  
-> FastCDC chunking  
-> zstd compression  
-> XChaCha20-Poly1305 encryption  
-> chunk_id = blake3(ciphertext)
```

Manifests reference ordered encrypted chunks.

Restore is deterministic and byte-exact.

---

## Project Structure

```
crates/  
cvlib/ # cryptographic + chunk core  
chunkvault/ # CLI (planned)  
chunkvaultd/ # daemon/server (planned)

docs/  
architecture/  
decisions/  
process/  
sprints/
```

---

## Current Focus

Core chunk and crypto integrity:

- Deterministic chunking
- Correct AEAD encryption
- Stable chunk IDs
- Canonical CBOR manifests
- Full roundtrip restore tests

The foundation is correctness.

---

## Design Philosophy

- Correctness without compromise.
- Determinism before cleverness.
- Contracts before shortcuts.
- Measurability before automation.

---

## License

MIT

