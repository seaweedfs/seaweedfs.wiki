# S3 Rate Limiting

SeaweedFS provides rate limiting features to control resource usage and prevent overload on the S3 API server. There are two mechanisms available:

1. **Concurrent Upload Limiting** - Command-line flags for simple upload throttling
2. **Circuit Breaker** - Advanced per-action and per-bucket rate limiting

## Concurrent Upload Limiting

These command-line flags control the total concurrent upload capacity when starting `weed s3`:

| Flag | Default | Description |
|------|---------|-------------|
| `-concurrentUploadLimitMB` | 0 | Limit total concurrent upload data size in MB. 0 means unlimited. |
| `-concurrentFileUploadLimit` | 0 | Limit number of concurrent file uploads (0 = unlimited) |

### Example

```bash
# Limit concurrent uploads to 256MB total data and max 100 files
weed s3 -filer=localhost:8888 -concurrentUploadLimitMB=256 -concurrentFileUploadLimit=100
```

### Behavior

- The limits cover write operations (PUT and POST).
- Admission compares the bytes already in flight plus this upload's own charge against the limit. An upload is always admitted when nothing else is in flight, even if it alone exceeds the limit.
- When the limit is reached, a new request waits for room for up to `-inflightUploadDataTimeout` (default 60s). On the volume server, primary-to-replica forwards never wait: a forward is admitted while the uploads in flight are within the limit, and refused at once with 503 and `Retry-After` while they are over it.
- If no room frees up in time, the request is rejected. The S3 gateway returns `503 SlowDown` with `Retry-After: 1` and closes an HTTP/1 connection. The volume server returns `503` with `Retry-After: 1` and closes the connection when the body is over 256 KiB or its length is unknown, so the client stops sending.
- Setting `-concurrentUploadLimitMB` or `-concurrentFileUploadLimit` to `0` turns that limit off. With no limit set, the S3 gateway skips the accounting, so its in-flight gauges read 0.
- Prometheus exposes `seaweedfs_s3_inflight_upload_count` and `seaweedfs_s3_inflight_upload_bytes`.

## Volume Server Upload Limits

`weed volume` has its own pair of flags for the writes it accepts:

| Flag | Default | Description |
|------|---------|-------------|
| `-concurrentUploadLimitMB` | 0 | Total concurrent upload data size in MB. 0 means unlimited. |
| `-inflightUploadDataTimeout` | 60s | How long a client upload waits for room. Client writes wait at most 5s however this is set, and 0 also means 5s; only values under 5s change the wait. A request still waiting then gets a 503 and `Retry-After`. Primary-to-replica forwards never wait; they are refused at once with 503 only while the uploads in flight are over the limit. |

Under `weed server` the flags are `-volume.concurrentUploadLimitMB` and `-volume.inflightUploadDataTimeout`; the S3 side takes `-s3.*`. The filer takes the same three flags (`-concurrentUploadLimitMB`, `-concurrentFileUploadLimit`, `-inflightUploadDataTimeout`) and answers a rejected upload with `503` and `Retry-After: 1`.

## Circuit Breaker

The circuit breaker provides more granular rate limiting that can be configured globally or per-bucket, and by action type.

### Configuration

Circuit breaker is configured via `weed shell` and stored in the filer at `/etc/s3/circuit_breaker.json`. Changes are picked up dynamically by the S3 server.

### Available Actions

| Action | Description |
|--------|-------------|
| `Read` | GET/HEAD object operations |
| `Write` | PUT/POST object operations |
| `List` | List bucket/objects operations |
| `Tagging` | Object tagging operations |
| `Admin` | Administrative operations |

### Limit Types

| Type | Description |
|------|-------------|
| `Count` | Maximum number of simultaneous requests |
| `MB` | Maximum total content size (in MB) of simultaneous requests |

### Examples

#### Global Limits

```bash
# Limit globally: max 500 concurrent Read requests, max 200 concurrent Write requests
weed shell
> s3.circuitBreaker -global -type Count -actions Read,Write -values 500,200 -apply

# Limit by content size: max 1024MB concurrent Write data globally
> s3.circuitBreaker -global -type MB -actions Write -values 1024 -apply

# Apply same limit to all actions
> s3.circuitBreaker -global -type Count -actions Read,Write,List,Tagging,Admin -values 100 -apply
```

#### Per-Bucket Limits

Bucket limits apply only while the global config is enabled. If you have no global limit, turn on the global switch by itself (4.58 and later; earlier versions also need at least one global limit):

```bash
# Enable the global config without a global limit of its own
> s3.circuitBreaker -global -apply

# Limit specific buckets: max 200 concurrent Reads, 100 concurrent Writes
> s3.circuitBreaker -buckets mybucket,otherbucket -type Count -actions Read,Write -values 200,100 -apply

# Different limits per action for a bucket
> s3.circuitBreaker -buckets critical-bucket -type Count -actions Read -values 50 -apply
> s3.circuitBreaker -buckets critical-bucket -type Count -actions Write -values 10 -apply
```

#### Managing Configuration

```bash
# View current configuration (without -apply)
> s3.circuitBreaker

# Disable circuit breaker for specific buckets
> s3.circuitBreaker -buckets mybucket -disable -apply

# Disable global circuit breaker
> s3.circuitBreaker -global -disable -apply

# Delete circuit breaker config for specific buckets
> s3.circuitBreaker -buckets mybucket -delete -apply

# Delete specific actions from global config
> s3.circuitBreaker -global -actions Read -type Count -delete -apply

# Clear all circuit breaker configuration
> s3.circuitBreaker -delete -apply
```

### Behavior

- When a count or byte limit is exceeded, the server returns **HTTP 503 (Service Unavailable)** with error code `SlowDown`, as AWS S3 does when it throttles
- Both global and bucket-specific limits are checked; the request must pass both
- Bucket limits are checked only while the global config is enabled, so `s3.circuitBreaker -global -disable -apply` turns them off too
- Configuration changes are applied dynamically without restarting the S3 server

### Configuration File Format

The circuit breaker configuration is stored as JSON. Here's an example of what the configuration looks like:

```json
{
  "global": {
    "enabled": true,
    "actions": {
      "Read:Count": 500,
      "Write:Count": 200,
      "Write:MB": 1073741824
    }
  },
  "buckets": {
    "mybucket": {
      "enabled": true,
      "actions": {
        "Read:Count": 100,
        "Write:Count": 50
      }
    }
  }
}
```

Keys are `<Action>:<Type>`, with the type spelled as in `-type` (`Count` or `MB`). `MB` limits are stored in bytes, so `-values 1024` becomes `1073741824`.

## Choosing the Right Approach

| Use Case | Recommended Approach |
|----------|---------------------|
| Simple upload throttling | `-concurrentUploadLimitMB` and `-concurrentFileUploadLimit` flags |
| Per-bucket limits | Circuit breaker with `-buckets` |
| Different limits per action type | Circuit breaker with `-actions` |
| Dynamic configuration changes | Circuit breaker (no restart needed) |
| Reject requests when overloaded | Circuit breaker (503 SlowDown at once), or the upload limits once `-inflightUploadDataTimeout` expires (503 SlowDown) |
| Queue requests when overloaded | Concurrent upload flags (queues until the timeout expires) |

## Monitoring

Rate limiting metrics are exposed via Prometheus when `-metricsPort` is configured:

```bash
weed s3 -filer=localhost:8888 -metricsPort=9327
```

Relevant metrics:
- `seaweedfs_s3_inflight_upload_count` - Current number of in-flight uploads
- `seaweedfs_s3_inflight_upload_bytes` - Current bytes of in-flight upload data
- `seaweedfs_s3_request_total` - Total requests by action and status (look for 503 status)



