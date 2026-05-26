# S3 Conditional Operations

SeaweedFS supports AWS S3-compatible conditional headers for safe concurrent
access patterns, optimistic locking, and efficient conditional operations.

**The conditional check and the write are atomic — cluster-wide.** The
precondition is evaluated against the live object and the write is applied
under the same lock, on the filer that owns the key in the cluster's hash
ring. Two clients racing an `If-Match` update never both succeed, regardless
of which filer each one talks to. See
[[Filer Operation Serialization]] for the underlying primitive
(`ObjectTransaction`) and how it stays correct across filer restarts and
ring changes.

## Supported Conditional Headers

| Header | Applies To | Condition | Use Case |
|--------|------------|-----------|----------|
| **If-Match** | GET, PUT, COPY | ETag matches | Ensure object hasn't changed |
| **If-None-Match** | GET, PUT, COPY | ETag doesn't match | Prevent overwrites, caching |
| **If-Modified-Since** | GET, COPY | Modified after date | Conditional downloads |
| **If-Unmodified-Since** | GET, PUT, COPY | Not modified after date | Safe modifications |

## HTTP Examples

### Conditional GET (Caching)

```bash
# First, get the object and note its ETag
curl -I "http://localhost:8333/mybucket/myfile.txt"
# Response: ETag: "d41d8cd98f00b204e9800998ecf8427e"

# Conditional GET - only download if object changed
curl -H "If-None-Match: \"d41d8cd98f00b204e9800998ecf8427e\"" \
  "http://localhost:8333/mybucket/myfile.txt"
```

### Conditional PUT (Optimistic Locking)

```bash
# Safe update - only modify if object hasn't changed
curl -X PUT -H "If-Match: \"d41d8cd98f00b204e9800998ecf8427e\"" \
  -H "Content-Type: text/plain" \
  --data "Updated content" \
  "http://localhost:8333/mybucket/myfile.txt"

# Prevent overwrites - only create if object doesn't exist
curl -X PUT -H "If-None-Match: *" \
  -H "Content-Type: text/plain" \
  --data "New file content" \
  "http://localhost:8333/mybucket/newfile.txt"
```

### If-Modified-Since

```bash
# Only download if modified after specific date
curl -H "If-Modified-Since: Wed, 15 Jan 2024 10:00:00 GMT" \
  "http://localhost:8333/mybucket/log-file.txt"
```

### If-Unmodified-Since

```bash
# Update only if not modified since last read
curl -X PUT \
  -H "If-Unmodified-Since: Wed, 15 Jan 2024 10:00:00 GMT" \
  -H "Content-Type: text/plain" \
  --data "Updated content" \
  "http://localhost:8333/mybucket/document.txt"
```

### Copy Operations

```bash
# Copy only if source object hasn't changed
curl -X PUT \
  -H "x-amz-copy-source: /source-bucket/source-file.txt" \
  -H "x-amz-copy-source-if-match: \"source-etag\"" \
  "http://localhost:8333/dest-bucket/dest-file.txt"
```

## HTTP Status Codes

| Status Code | Condition | Meaning |
|-------------|-----------|---------|
| **200 OK** | Condition met | Operation succeeded |
| **304 Not Modified** | If-None-Match matched | Object unchanged (GET only) |
| **412 Precondition Failed** | Condition not met | Operation blocked by condition |

## Atomicity and concurrency

The contract is the same as AWS S3: a successful `PUT` with a precondition
header means the precondition held *at the moment the write was applied*,
not merely at some earlier read. The two cases worth calling out:

* **`If-None-Match: "*"` (compare-and-create).** At most one of any number
  of concurrent `PUT`s for the same key succeeds; the rest return
  `412 Precondition Failed`. Use this as a primitive for distributed
  leader election, exclusive file creation, or idempotent uploads.
* **`If-Match: "<etag>"` (optimistic concurrency).** A read-modify-write
  cycle that fails with `412` means another writer changed the object
  between your read and your write. Retry against the new ETag.

How it stays correct across a multi-filer cluster:

1. The S3 gateway forwards each write to a filer. That filer issues a
   single `ObjectTransaction` RPC describing the precondition plus the
   mutations (e.g. write the object + flip the version pointer + delete
   the prior null-version entry).
2. The transaction is routed by key to the *owner* filer for that object
   — the same filer for every concurrent writer of the same key,
   regardless of which gateway or filer they entered through.
3. The owner takes an exclusive per-path lock for the key's lifetime of
   the transaction, evaluates the precondition against the current
   metadata, and applies the mutations under that lock. The whole
   sequence is one RPC; there is no caller-held distributed lock that
   can leak on a slow or crashed client.
4. During filer membership changes, the same routing primitive applies a
   cooling-window dual-read and a warm-up period so a new owner never
   serves a write whose precondition it cannot yet verify. The
   precondition guarantee survives ring changes.

The detailed mechanism is in [[Filer Operation Serialization]]. The same
primitive also powers cross-mount POSIX advisory locks; see
[[Distributed POSIX Locks]].

## Related Documentation

- [[Amazon S3 API]]
- [[S3 Object Versioning]]
- [[S3 Object Lock and Retention]]
- [[Filer Operation Serialization]]
- [[Distributed POSIX Locks]]