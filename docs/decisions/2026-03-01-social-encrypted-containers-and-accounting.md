# ADR-0001: Social-first, per-user encrypted containers, snapshot accounting

Date: 2026-03-01  
Status: Accepted (with noted “Later” items)  
Project: chunkvault

## Context

chunkvault is a cross-platform (Windows/macOS/Linux) private storage/sync system with:
- delta-style uploads (send only what changed),
- built-in multi-user (“social”) from day 1,
- usage tracking for fair cost-sharing among friends (GB-hours + bandwidth),
- encryption as a default baseline,
- sharing and cross-user dedup as later concerns.

This ADR records the decisions and the recommended implementation direction.

---

## Decisions (Yes / No / Later) + recommendations

### 1) Social must be built-in from day 1
- Decision: **NO** (to solo-first MVP), meaning **YES** to social-first.
- Recommendation: **YES (social-first)** because your real use-case includes friends and fairness from the start.
- Implementation note: still keep “single-user mode” as a configuration where you run with 1 account.

### 2) Friends access controls and policies
- Decision: **LATER** (heavy policy layer)
- Recommendation: **LATER** — implement minimal auth + user identity now; leave advanced policy (tiers, paid plans, etc.) for later.

### 3) Cross-user dedup
- Decision: **LATER** (unclear requirement)
- Recommendation: **LATER** — it complicates “who pays for shared chunks?” and is not needed for correctness.

### 4) Sharing semantics (shared folders / same container)
- Decision: **LATER**
- Recommendation: **LATER** — keep ownership boundaries clean first; add sharing once core sync + conflicts are stable.

### 5) Usage tracking
- Decision: **YES**
- Recommendation: **YES** — it’s a bargaining chip now and a payment bolt-on later.

### 6) Accounting method
- Decision: **SNAPSHOT** now; event-based is “ideal”.
- Recommendation: **SNAPSHOT now** because it’s robust and simple. Design tables so **event-based can be added later** without migration pain.

### 7) Payments system
- Decision: **NO / Much later**
- Recommendation: **LATER** — store the right metrics so payments can be added as a separate layer.

### 8) Encryption
- Decision: **YES** (default)
- Clarification: “messages are encrypted” ≠ “stored data is encrypted”.
- Recommendation: **YES (default encryption-at-rest)** to protect against theft/compromise and to make “friend nodes” safer long-term.

### 9) Per-user encrypted container
- Decision: **YES (high priority)**
- Recommendation: **YES** — a per-user container makes accounting and isolation straightforward.

### 10) Transport security (TLS/HTTPS)
- Decision: **LATER**
- Recommendation: **LATER** if you operate only over WireGuard/Tailscale initially. Add TLS if you ever expose service publicly.

### 11) Auth/login
- Decision: **YES** (obvious)
- Recommendation: **YES** — each request is associated with an authenticated user identity; encryption happens after login within the client pipeline.

### 12) Metadata portability (xattrs, permissions, etc.)
- Decision: **LATER**
- Recommendation: **LATER** — build a translation layer later.

### 13) Path case-sensitivity
- Decision: **YES (case sensitive)**
- Recommendation: **YES** — treat the virtual namespace as case-sensitive; detect collisions on case-insensitive filesystems.

### 14) Conflict handling
- Decision: **YES (high priority)**
- Recommendation: **YES** — conflicts will happen as soon as multi-device/multi-user exists. Must be explicit and deterministic.

---

## Core model (accepted): “Per-user encrypted container + delta updates”

### Goal
Each user has a logical “container” that:
- is encrypted at rest,
- grows/shrinks over time,
- supports delta-style sync (only changed parts are transferred),
- has a clear measurable size for accounting.

### Recommended implementation approach
**Do NOT implement it as a single monolithic encrypted file that you patch by offsets** (unless you want to build a virtual filesystem + block device semantics). That becomes complex fast across OSes.

Instead implement the container as a **content-addressed encrypted chunk store + manifests**, which behaves like a container but remains filesystem-friendly and delta-efficient:

- Container (logical): `vault://<user_id>`
- Physical on disk:
  - encrypted chunks addressed by hash
  - manifests mapping paths -> ordered chunk list
  - metadata DB for accounting and refcounts

This gives you:
- “container size” = total referenced encrypted bytes (plus overhead)
- delta updates = only new/changed chunks
- easy pruning/GC = delete chunks not referenced by retained manifests
- straightforward multi-device reconciliation (with conflict rules)

---

## Encryption design (recommended for this ADR)

### Principle
- Plaintext exists only in the user’s source folders on their own machine.
- Everything stored in the vault is encrypted.
- Everything transferred over network is already encrypted payload (and may also ride inside WireGuard/TLS).

### Where encryption happens
**Client-side pipeline** (recommended):
1. Read plaintext file content.
2. Split into chunks using content-defined chunking (CDC).
3. Encrypt each chunk independently.
4. Hash ciphertext to form `chunk_id`.
5. Upload missing chunks and commit manifest.

Why:
- Preserves delta behavior (CDC works on plaintext boundaries).
- Server never sees plaintext.
- Chunk encryption is parallelizable.

### Algorithms (proposed defaults)
- Chunking: FastCDC (variable chunk size)
- Hash: BLAKE3
- Encryption: XChaCha20-Poly1305 per chunk
- Compression: zstd before encryption (optional default ON)

### Key model
- Each user has a vault master key `K_user` (derived from passphrase or stored in OS keychain).
- Each chunk uses a unique nonce.
- Manifest stores per-chunk nonce (or nonce derivation scheme).
- Server does not have keys.

---

## Accounting model (accepted)

### Metrics to record (per user)
- `stored_byte_seconds` (convert to GB-hours for reporting)
- `ingress_bytes` (uploads)
- `egress_bytes` (downloads)

Optional:
- request counts, peak rates, restore bytes, etc.

### Snapshot method (v1)
Every fixed interval (e.g., hourly):
- compute `current_referenced_bytes(user)` from manifest state (see below),
- add: `stored_byte_seconds += current_bytes * interval_seconds`.

Reporting:
- `GB_hours = stored_byte_seconds / (1024^3) / 3600`

### “Event-based ideal” (v2)
When a manifest commit changes referenced bytes:
- accumulate time since last change * previous bytes,
- update current bytes and timestamp.

**Design now for later:**
Store both:
- `current_bytes` per user
- `last_bytes_update_ts` per user
- `stored_byte_seconds_accum` per user

Then snapshot and event-based can coexist without schema break.

---

## Conflicts (accepted, high priority)

### Required behavior
- Detect concurrent edits across devices (or users if sharing comes later).
- Never silently overwrite without leaving a recoverable version.

### MVP conflict strategy
- Each file has versions (append-only manifest commits).
- On conflict:
  - keep both versions,
  - create a conflict-named path (e.g., `filename (conflict <device> <timestamp>).ext`)
  - record conflict in audit log.

---

## Case sensitivity (accepted)

### Virtual namespace
- Case-sensitive paths in manifests and API.

### On case-insensitive OS FS (macOS default, Windows)
- Client must detect collisions:
  - `a/Photo.jpg` vs `a/photo.jpg` cannot both exist locally on such FS.
- Client behavior options (choose one later; recommended default now):
  - refuse sync with explicit error and remediation,
  - or auto-rename one side with a deterministic rule.

---

## What is explicitly “Later” (non-goals for initial implementation)

- Cross-user dedup fairness policies
- Shared folders / shared containers
- Public internet exposure + TLS + cert automation
- Full metadata fidelity (xattrs/resource forks/ACLs)
- Automated payment rails

---

## Implementation notes (first-class “social” without premature complexity)

Minimal “social-first” baseline:
- Users exist from day 1: `user_id`, auth token/public key.
- All data is namespaced by user container: `vault://user_id/...`
- Admin actions are just another role later (or a local config flag).

Recommended: start with **token auth over WireGuard** for friend testing.
Add stronger auth (mTLS / OIDC / passkeys) later.

---

## Summary

Accepted direction:
- Social-first architecture from day 1.
- Per-user encrypted logical container implemented as encrypted chunk store + manifests.
- Snapshot accounting for GB-hours + bandwidth with schema designed for event-based later.
- Case-sensitive namespace + collision detection.
- Conflict handling is mandatory and explicit.

This keeps the system practical on mixed laptops now, and scalable enough to add sharing/payment later.
