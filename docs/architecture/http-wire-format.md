# HTTP Wire Format (Normative)

Date: 2026-03-01  
Project: chunkvault  
Status: Draft (normative for MVP)

## Purpose

This document defines the **exact wire-level rules** for:

- HTTP version expectations
- Header names and casing
- Binary ID encoding (base64url)
- Size limits
- Required vs optional headers
- Validation rules

This is stricter than `api.md`.  
If there is ambiguity, this document wins.

---

# 1. Transport Layer

## HTTP Version

- Server MUST support HTTP/1.1.
- HTTP/2 is allowed.
- HTTP/3 is out of scope (later).

## Content-Length

- All PUT/POST requests with body MUST include `Content-Length`.
- Chunked transfer encoding MAY be supported but is NOT required for MVP.

---

# 2. Authentication

## Header (Required for all non-health endpoints)

```

Authorization: Bearer

```

Rules:

- `Bearer` is case-sensitive.
- Token is opaque ASCII string.
- Missing or invalid token → `401`.

---

# 3. Binary ID Encoding

## In JSON

All binary identifiers MUST be encoded as:

- **base64url**
- No padding
- RFC 4648 URL-safe alphabet
- No line breaks

Example:
```

"n8xq8m9rXWQ2b0Y2dG8mKkGZkQm2l0oH2YkFQ9J9b5A"

```

## Lengths

| ID Type        | Byte Length | JSON Encoded Length |
|---------------|------------|---------------------|
| ChunkId       | 32         | 43 chars            |
| SnapshotId    | 16–32      | 22–43 chars         |
| VaultId       | 16–32      | 22–43 chars         |
| UserId        | 16–32      | 22–43 chars         |
| DeviceId      | 16–32      | 22–43 chars         |
| FileId        | 32         | 43 chars            |

Validation:

- Server MUST reject malformed base64url.
- Server MUST reject wrong decoded byte length.

---

# 4. Chunk Upload Wire Rules

## Endpoint

```

PUT /v1/chunks/{chunk_id}

```

## Path parameter

- `{chunk_id}` MUST be base64url (no padding).
- Decoded length MUST be 32 bytes.
- Server MUST verify:
  - `blake3(body_bytes) == chunk_id`.

If mismatch → `400 BAD_CHUNK_HASH`.

## Headers (Required)

```

Authorization: Bearer  
Content-Type: application/octet-stream  
Content-Length:

```

## Body

- Raw ciphertext bytes.
- Must not exceed `max_chunk_bytes`.

## Default Limits (MVP)

| Parameter             | Default |
|----------------------|---------|
| max_chunk_bytes      | 16 MiB  |
| max_has_ids          | 50,000  |
| max_manifest_bytes   | 50 MiB  |

Server MAY configure different values.

If exceeded → `413`.

---

# 5. Manifest Upload Wire Rules

## Endpoint

```

PUT /v1/snapshots/{snapshot_id}

```

## Required Headers

```

Authorization: Bearer  
Content-Type: application/cbor  
Content-Length:

```

## Optional Headers

```

X-CV-Device-Id:  
X-CV-Parent-Snapshot-Id:  
X-CV-Manifest-Hash:

```

### Header validation rules

- Header names are case-insensitive (HTTP spec).
- Values MUST be base64url when applicable.
- `X-CV-Device-Id` length 16–32 bytes decoded.
- `X-CV-Parent-Snapshot-Id` length 16–32 bytes decoded.
- `X-CV-Manifest-Hash` length 32 bytes decoded.

If `X-CV-Manifest-Hash` present:
- Server MUST compute BLAKE3(manifest_bytes)
- Must match header or reject `400 MANIFEST_HASH_MISMATCH`.

## Body

- Raw CBOR bytes.
- Must decode to `ManifestV1` per manifest spec.
- Must not exceed `max_manifest_bytes`.

---

# 6. JSON Control Endpoints

All JSON endpoints:

- MUST use `Content-Type: application/json`.
- Server MUST return `application/json`.
- Unknown fields MAY be ignored (forward compatibility).
- Required fields MUST be validated.

---

# 7. Error Response Wire Format

All error responses MUST follow:

```

Content-Type: application/json

````

Body:

```json
{
  "error": {
    "code": "STRING_CODE",
    "message": "Human readable message",
    "details": { }
  }
}
````

### Required error codes (MVP)

- INVALID_JSON
- INVALID_BASE64
- INVALID_ID_LENGTH
- BAD_CHUNK_HASH
- SNAPSHOT_PARENT_MISMATCH
- SNAPSHOT_MISSING_CHUNKS
- UNAUTHORIZED
- FORBIDDEN
- NOT_FOUND
- RATE_LIMITED
- PAYLOAD_TOO_LARGE
- INTERNAL_ERROR

---

# 8. Accounting Wire Rules

## Ingress accounting

- On successful chunk upload:
    - `ingress_bytes += Content-Length`
- Even if chunk already exists (MVP policy: count network usage)

## Egress accounting

- On successful chunk download:
    - `egress_bytes += bytes_sent`

## Snapshot commit accounting

- On snapshot commit:
    - Recompute referenced ciphertext bytes
    - Update `current_bytes`
    - Update byte-seconds accumulator

Wire layer does not expose internal accounting state beyond `/usage`.

---

# 9. Path and Query Rules

- Paths MUST NOT contain trailing slash unless defined.
- Query parameters:
    - Must be ASCII.
    - Unknown params MAY be ignored.

Example:

```
GET /v1/usage?period=month&year=2026&month=3
```

---

# 10. Deterministic Behavior Requirements

To ensure reproducibility across clients:

- CBOR encoding MUST use canonical ordering.
- Clients SHOULD:
    - Sort file entries lexicographically by path.
    - Sort chunk refs by `chunk_index`.
- Server MUST treat manifest bytes as opaque (no re-encoding).

---

# 11. Logging and Observability

Server SHOULD log:

- request_id (random per request)
- user_id
- endpoint
- response status
- duration_ms
- bytes_in
- bytes_out

Logs MUST NOT log:

- plaintext
- decrypted data
- user passphrases
- raw chunk bytes

---

# 12. Security Baseline

- Server MUST never store plaintext chunks.
- Server MUST never log decrypted data.
- Server MUST verify chunk hash before storing.
- Server MUST verify manifest structure before commit.
- Server MUST reject malformed base64.

---

# 13. Future Extensions (Wire-Compatible)

The following can be added without breaking v1:

- `ETag` headers on chunk GET
- Conditional requests
- Resumable chunk uploads
- mTLS
- Signed snapshot commits
- Cross-user sharing endpoints

All future endpoints MUST live under `/v1` unless breaking change.

---

# Summary

This document fixes:

- Exact encoding of IDs (base64url, no padding)
- Required headers
- Payload size rules
- Error format
- Deterministic behavior expectations

This prevents subtle incompatibilities between clients and server  
as the project evolves.
