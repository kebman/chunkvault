# Containers vs Chunk-Based Vault Architecture

Date: 2026-03-01  
Project: chunkvault  
Status: Informational (supports architectural direction)

## Purpose

This document compares two possible approaches for implementing
"per-user encrypted containers with delta updates":

1. Single encrypted container file (block device style)
2. Logical container built on encrypted content-addressed chunks

The goal is to choose an approach that:

- Works across Windows, macOS (Intel + M1), and Linux (Arch)
- Supports delta uploads efficiently
- Makes per-user accounting (GB-hours + bandwidth) simple
- Avoids accidental architectural traps

---

# Option A — Single Encrypted Container File (Block Device Model)

## Concept

Each user has:

```
vaults/  
userA.container  
userB.container
```

Each `.container` is:

- A single growing/shrinking file
- Encrypted as a whole (LUKS-style or custom format)
- Treated like a virtual filesystem
- Delta-sync happens at block-level offsets

## What this implies

You must implement:

- Virtual filesystem or block device layer
- Block allocation strategy
- Offset-based delta protocol
- Free space management
- Fragmentation control
- Internal GC
- Possibly journaling
- Cross-platform sparse file handling

## Advantages

- Very clean accounting: container file size = user storage usage
- Strong isolation: one file per user
- Easy mental model

## Disadvantages (Serious)

### 1. You are building a filesystem

Even if you don't call it that.

- Directory structures
- Inode equivalents
- Free block map
- Crash recovery
- Journaling
- Consistency guarantees

This is non-trivial.

### 2. Delta updates become offset-based

If 1 byte shifts early in a file:
- Entire block alignment changes
- You may lose delta efficiency

You essentially reinvent rsync on encrypted block storage.

### 3. Cross-platform headaches

- Sparse files behave differently
- File locking differs
- Windows + macOS + Linux semantics differ
- Memory-mapped IO differs

### 4. Sharing later becomes harder

If you ever want shared folders:
- You now need cross-container linking
- Or multiple users mounting same container
- Or splitting container internally

This becomes messy.

---

# Option B — Logical Container on Encrypted Chunk Store (Recommended)

## Concept

Each user has a logical container:

```
vault://userA/  
vault://userB/
```

On disk:

```
data/  
chunks/  
ab/cd/<chunk_id>  
manifests/  
userA/  
file1/  
v1.cbor  
v2.cbor  
db.sqlite
```

Each file is:

- Chunked (CDC)
- Each chunk encrypted independently
- Identified by hash of ciphertext
- Reconstructed from manifest

The "container" is:

- The set of manifests and chunks referenced by that user

## Advantages

### 1. True delta behavior

- Change 5 MB in a 4 GB file
- Only new chunks are uploaded
- CDC ensures stable boundaries

### 2. Simple storage model

- Filesystem stores chunks as files
- No virtual block layer
- No block allocation complexity
- No custom FS needed

### 3. Natural versioning

Each manifest is immutable.
Versioning is append-only.

### 4. Easy accounting

User's "container size" =
sum(size of encrypted chunks referenced by active manifests)

You can compute this:

- Via refcount table
- Or via periodic scan

### 5. Sharing later is easier

Sharing = another user referencing same chunks
(when/if you enable cross-user dedup)

No block offset madness.

### 6. Cross-platform friendly

Just:
- Files
- SQLite
- HTTP
- Rust

No OS-specific block tricks.

---

# Security Comparison

## Option A — Encrypted container file

Encryption:
- Usually at whole-file or block-device layer
- Server can’t read data if key not available

But:
- If server runs container mounted, server process can read plaintext
- Block-level encryption doesn’t imply client-side zero-trust

## Option B — Client-side encrypted chunks

Encryption:
- Happens before upload
- Server stores only ciphertext chunks
- Server never sees plaintext

Stronger isolation model.

---

# Accounting Comparison

## Option A

Very simple:

```
container_file_size = storage usage
```

Bandwidth:
- Count bytes transferred

BUT:
- Internal free space may inflate usage
- Fragmentation complicates fairness
- Dedup across files impossible without extreme complexity

## Option B

Storage usage =
sum(unique chunk sizes referenced by user)

You can choose:

- Per-user isolated chunk namespace (simplest)
- Or global chunk store with refcounts (more complex later)

Bandwidth accounting identical in both models.

---

# Conflict Handling

## Option A

You must implement:
- Locking inside container
- Possibly file-level journals
- Merge logic at virtual FS level

## Option B

Conflict = new manifest version
- Easy
- Deterministic
- Recoverable

---

# Complexity Summary

| Dimension              | Single Container | Chunk-Based Vault |
|-----------------------|-----------------|-------------------|
| Implementation effort | Very high      | Moderate          |
| Delta efficiency      | Hard           | Excellent         |
| Cross-platform ease   | Poor           | Good              |
| Sharing extensibility | Hard           | Easy              |
| Accounting clarity    | Simple but rigid | Simple and flexible |
| Future DHT extension  | Awkward        | Natural           |

---

# Recommendation

Use:

> Logical per-user encrypted container implemented as
> encrypted content-addressed chunk store + manifests.

This preserves:

- Delta uploads
- Clean accounting
- Social-first design
- Cross-platform viability
- Future extensibility (sharing, DHT, federation)

Avoid building a virtual block device or encrypted sparse container file.

---

# Mental Model

Think of chunkvault as:

> "An encrypted Git for large binary trees with accounting."

Not:

> "An encrypted virtual disk in the cloud."

That distinction prevents architectural regret later.

