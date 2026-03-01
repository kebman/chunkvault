# API Examples (curl)

Date: 2026-03-01  
Project: chunkvault  
Status: Draft (examples for MVP API)

## Notes

- All requests use base path: `http://127.0.0.1:7777/v1`
- Auth header: `Authorization: Bearer <TOKEN>`
- Binary IDs in JSON are **base64url without padding**.
- Chunks are ciphertext bytes (`application/octet-stream`).
- Manifests are CBOR (`application/cbor`).

These examples assume:
- `TOKEN` is already provisioned.
- `chunkvaultd` is running locally.

Set a couple of shell vars:

```bash
export CV_BASE="http://127.0.0.1:7777/v1"
export CV_TOKEN="REPLACE_ME"
````

Helper headers:

```bash
auth_header() { printf "Authorization: Bearer %s" "$CV_TOKEN"; }
```

---

## 1) Health

```bash
curl -sS "$CV_BASE/health" | jq
```

---

## 2) Bootstrap (optional endpoint)

If enabled:

```bash
curl -sS -X POST "$CV_BASE/admin/bootstrap" \
  -H "Content-Type: application/json" \
  -d '{
    "username": "krister",
    "device_id": "AAECAwQFBgcICQoLDA0ODw"
  }' | jq
```

Response contains `token`, `user_id`, `vault_id`.

---

## 3) Check missing chunks (delta preflight)

Create a JSON file:

```bash
cat > has.json <<'JSON'
{
  "chunk_ids": [
    "n8xq8m9rXWQ2b0Y2dG8mKkGZkQm2l0oH2YkFQ9J9b5A",
    "oE6c8v2qVfQq4qkzD7c9X2i8bQ0Yg0tYpGQnVx6V1pI"
  ],
  "want": "missing"
}
JSON
```

Call:

```bash
curl -sS -X POST "$CV_BASE/chunks/has" \
  -H "$(auth_header)" \
  -H "Content-Type: application/json" \
  --data-binary @has.json | jq
```

---

## 4) Upload a chunk (PUT /chunks/{chunk_id})

Prepare a ciphertext chunk file:

```bash
dd if=/dev/urandom of=chunk.bin bs=1k count=64
```

Compute `chunk_id` as base64url(blake3(ciphertext)).  
(For now, assume you already have it from the client; curl-only demo  
does not compute BLAKE3 unless you have a helper tool.)

Set:

```bash
export CHUNK_ID="REPLACE_WITH_BASE64URL_BLAKE3_OF_CHUNK_BIN"
```

Upload:

```bash
curl -sS -X PUT "$CV_BASE/chunks/$CHUNK_ID" \
  -H "$(auth_header)" \
  -H "Content-Type: application/octet-stream" \
  --data-binary @chunk.bin | jq
```

Expected:

- `201` when first stored
- `200` if already exists

---

## 5) Download a chunk (GET /chunks/{chunk_id})

```bash
curl -sS "$CV_BASE/chunks/$CHUNK_ID" \
  -H "$(auth_header)" \
  -o chunk_downloaded.bin
```

Compare:

```bash
cmp chunk.bin chunk_downloaded.bin && echo "OK: identical"
```

---

## 6) Commit a snapshot manifest (PUT /snapshots/{snapshot_id})

### Prepare a manifest file

In real usage, the client generates CBOR. For curl demo we just upload a file.

Assume you have:

- `manifest.cbor` (bytes)
- `SNAPSHOT_ID` (base64url)
- optional parent snapshot

```bash
export SNAPSHOT_ID="REPLACE_WITH_BASE64URL_RANDOM"
export PARENT_SNAPSHOT_ID="REPLACE_WITH_BASE64URL_OR_EMPTY"
```

Commit:

```bash
curl -sS -X PUT "$CV_BASE/snapshots/$SNAPSHOT_ID" \
  -H "$(auth_header)" \
  -H "Content-Type: application/cbor" \
  -H "X-CV-Device-Id: AAECAwQFBgcICQoLDA0ODw" \
  -H "X-CV-Parent-Snapshot-Id: $PARENT_SNAPSHOT_ID" \
  --data-binary @manifest.cbor | jq
```

Possible responses:

- `201` created
- `409 SNAPSHOT_MISSING_CHUNKS` if referenced chunks aren’t uploaded
- `409 SNAPSHOT_PARENT_MISMATCH` if parent doesn’t match server head

---

## 7) Get current vault head snapshot

```bash
curl -sS "$CV_BASE/vault/head" \
  -H "$(auth_header)" | jq
```

---

## 8) Download a snapshot manifest

```bash
curl -sS "$CV_BASE/snapshots/$SNAPSHOT_ID" \
  -H "$(auth_header)" \
  -o manifest_downloaded.cbor
```

Optionally inspect headers:

```bash
curl -sSI "$CV_BASE/snapshots/$SNAPSHOT_ID" \
  -H "$(auth_header)"
```

---

## 9) Usage report

Current month (default):

```bash
curl -sS "$CV_BASE/usage" \
  -H "$(auth_header)" | jq
```

Specific month:

```bash
curl -sS "$CV_BASE/usage?period=month&year=2026&month=3" \
  -H "$(auth_header)" | jq
```

---

## 10) Limits / quotas (optional)

```bash
curl -sS "$CV_BASE/limits" \
  -H "$(auth_header)" | jq
```

---

# Practical developer tips

## Binary IDs in JSON (base64url)

If you need to convert hex <-> base64url in scripts, you can use  
language helpers (node/python) or platform tools.

Example with Node (installed on many systems):

```bash
node -e 'const b=Buffer.from(process.argv[1],"hex"); console.log(b.toString("base64url"));' \
  "deadbeef"
```

Example reverse:

```bash
node -e 'const b=Buffer.from(process.argv[1],"base64url"); console.log(b.toString("hex"));' \
  "3q2-7w"
```

## When curl is not enough

For real usage you will rely on `chunkvault` CLI to:

- compute FastCDC chunks
- compress/encrypt
- compute BLAKE3 ids
- generate CBOR manifests

curl examples are only to validate server wiring.
