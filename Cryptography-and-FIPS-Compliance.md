# Cryptography and FIPS Compliance

This document describes the cryptographic algorithms used in SeaweedFS and provides guidance for FIPS 140-3 compliance.

## Overview

SeaweedFS uses Go's standard library cryptographic packages (`crypto/*`) for all encryption operations. All algorithms used for cryptography are **FIPS-approved algorithms**. MD5 and SHA1 are used by default for some checksums that are not used for security (see [Non-security hashing](#non-security-hashing)). Starting with Go 1.24, native FIPS 140-3 mode can be enabled at runtime.

## Cryptographic Algorithms Used

### Data Encryption (At Rest)

| Feature | Algorithm | Key Size | Notes |
|---------|-----------|----------|-------|
| Filer Data Encryption | AES-256-GCM | 256-bit | Per-file random keys stored in filer metadata |
| SSE-C (Customer Keys) | AES-256-CTR | 256-bit | Customer-provided keys, never stored |
| SSE-S3 (Managed Keys) | AES-256-CTR | 256-bit | Object data; each object's key is wrapped with AES-256-GCM under the SeaweedFS-managed key |
| SSE-KMS | AES-256-CTR | 256-bit | Object data, under a data key from the external KMS |

### Authentication & Signatures

| Feature | Algorithm | Notes |
|---------|-----------|-------|
| S3 Signature V4 | HMAC-SHA256 | AWS-compatible request signing |
| S3 Signature V2 | HMAC-SHA1 | Legacy AWS signature support |
| JWT Tokens | HMAC-SHA256 | For volume server and filer access control |
| OIDC Tokens | RSA, ECDSA | For OIDC identity provider integration |
| SSE-C Key Validation | MD5 | For key integrity verification (AWS S3 compatible) |

### Non-security hashing

Outside `fips140=only` these use MD5 or SHA-1. None of them protects data; under `fips140=only` each uses SHA-256 cut to the same length instead.

| Use | Algorithm outside `fips140=only` |
|-----|-----------------------------------|
| S3 object, part and multipart ETags; the content digest stored with each file and chunk | MD5 |
| Checking a client's `Content-MD5` (S3, filer HTTP, volume server) | MD5 |
| Directory keys in the `leveldb2`, `leveldb3`, `rocksdb` and `arangodb` filer stores; `dir_hash` in `cassandra2` and `ydb`; `elastic` document IDs; inode numbers | MD5 |
| Multipart upload IDs, IAM policy IDs, OIDC provider and session-revocation file names, `tikv` key prefixes | SHA-1 |

### Transport Encryption (In Transit)

| Feature | Protocol | Configuration |
|---------|----------|---------------|
| gRPC (Control Plane) | TLS 1.2/1.3 | mTLS with configurable cipher suites |
| HTTP (Data Plane) | HTTPS (TLS 1.2/1.3) | Certificate-based with configurable versions |

## FIPS 140-3 Compliance

### Algorithm Compliance

The algorithms SeaweedFS uses for security functions are **FIPS-approved**; MD5 and SHA-1 appear only in the [non-security hashing](#non-security-hashing) above and in the SSE-C key check:

| SeaweedFS Feature | Algorithm | FIPS 140-3 Status |
|-------------------|-----------|-------------------|
| Filer Data Encryption | AES-256-GCM | ✅ Approved |
| SSE-S3, SSE-KMS and SSE-C object data | AES-256-CTR | ✅ Approved |
| SSE-S3 key wrapping | AES-256-GCM | ✅ Approved |
| S3 Signatures | HMAC-SHA256 | ✅ Approved |
| Hashing | SHA-256 | ✅ Approved |
| OIDC Validation | RSA, ECDSA | ✅ Approved |
| Transport | TLS 1.2/1.3 | ✅ Approved |
| Legacy S3 Signatures | HMAC-SHA1 | ⚠️ Approved (use V4 preferred) |
| SSE-C Key Validation | MD5 | ⚠️ Used for AWS S3 compatibility only |

### FIPS 140-3 Mode

**FIPS 140-3 mode is on by default in the Docker image**: for the Go processes, and in releases after 4.56 for the Rust binaries too (see [In the Docker image](#in-the-docker-image)). SeaweedFS requires Go 1.24+, which has native FIPS 140-3 support.

`GODEBUG=fips140=on` and `fips140=only` switch on whichever FIPS module the binary was built with. The CMVP-validated Go Cryptographic Module is the frozen v1.0.0 snapshot, which a build selects with `GOFIPS140=v1.0.0`; without it, a build uses the module as it is in the Go toolchain, not the validated v1.0.0 snapshot. `go version -m weed` shows `GOFIPS140=v1.0.0-...` for a build that uses the validated module. The published Docker images are built without `GOFIPS140`, so to run the validated module, build `weed` yourself:

```bash
GOFIPS140=v1.0.0 go build -o weed ./weed
go version -m weed | grep GOFIPS140
```

```bash
# FIPS is on by default in Docker
docker run chrislusf/seaweedfs server ...

# To disable FIPS mode
docker run -e WEED_FIPS_MODE=off chrislusf/seaweedfs server ...

# Strict FIPS mode (non-approved functions will error/panic)
docker run -e WEED_FIPS_MODE=strict chrislusf/seaweedfs server ...

# For non-Docker: enable FIPS mode
GODEBUG=fips140=on WEED_FIPS_MODE=on ./weed server ...

# For non-Docker: strict FIPS mode
GODEBUG=fips140=only WEED_FIPS_MODE=strict ./weed server ...
```

#### `fips140=only`

`fips140=only` is supported in releases after 4.54; in 4.54 and earlier, `weed server -filer` panics at startup in this mode, so use `fips140=on` there. Go panics on any MD5 or SHA-1 call under `fips140=only`, so SeaweedFS uses SHA-256, cut to the same length, wherever it used MD5 or SHA-1 for non-security purposes. Compared with the other modes:

- S3 object and multipart ETags are not MD5 digests of the content.
- A client's `Content-MD5` is accepted but not checked (S3, filer HTTP, volume server), and the filer sends no `Content-MD5` response header.
- Refused with an error: S3 Signature V2, SSE-C, SHA-1 checksums, PostgreSQL `md5` authentication, OIDC TLS thumbprints, and `weed update`.
- Filer store keys and other hashed names differ between the modes. `leveldb2` and `leveldb3` refuse to open a store created in the other mode (`... was created under GODEBUG=fips140=only and can only be opened with it`). To move an existing store, export it with `fs.meta.save` without `fips140=only` and import it with `fs.meta.load` into a new store under `fips140=only`. The other filer stores do not detect a mode change.

Switching an existing cluster into or out of `fips140=only` is a migration: finish or abort open multipart uploads, stop every filer, S3 and IAM process, change the mode, then start them together. Running both modes against one cluster, or replicating with `filer.sync` or the S3 sink between a `fips140=only` cluster and one outside it, is not supported. Volume servers (Go and Rust) need no change.

#### `fips.mode` in security.toml

From 4.56, `security.toml` can state the mode once for every process, Go and Rust:

```toml
[fips]
mode = "on"   # "off", "on" or "strict"
```

`WEED_FIPS_MODE` overrides the file, and an empty value counts as unset. When neither sets it, each process keeps its own default, except in the Docker image (below); an unknown value stops a process at startup.

- **Go processes** still take their mode from `GODEBUG` and only check it: `off` needs `GODEBUG=fips140=off`, `on` needs `fips140=on` and `strict` needs `fips140=only`. On a mismatch the process exits at startup, naming the file (or `WEED_FIPS_MODE`) and the mode it runs with, so one deployment cannot run half of its processes in FIPS mode.
- **Rust binaries** (`weed-volume`, `weed-worker`, `weed-vector`) do not run on the Go runtime and take their mode from this setting. Under `on` and `strict` their TLS offers and accepts only the versions, cipher suites, key exchange groups and signature schemes Go allows in FIPS mode, and a `tls.cipher_suites` entry outside that list stops the volume server at startup. They use aws-lc-rs without its FIPS feature, so their cryptographic module is not validated.

Set `strict` together with `fips140=only`:

```bash
GODEBUG=fips140=only WEED_FIPS_MODE=strict ./weed server ...
```

#### In the Docker image

In releases after 4.56, the image's entrypoint runs every process, Go and Rust, in one mode, `on` unless you choose another.

- Choose it with `WEED_FIPS_MODE=off`, `on` or `strict`. The entrypoint gives the Go processes the matching `fips140` GODEBUG; the Rust binaries read `WEED_FIPS_MODE` themselves.
- `fips.mode` in `security.toml` alone cannot change the image's mode. The entrypoint does not read the file, so the Go processes get `fips140=on` and refuse to start when the file names another mode. Set `WEED_FIPS_MODE` to match it.
- `WEED_FIPS_MODE_DEFAULT` holds the image's mode, `on`. Set it empty to leave every process at its own default (Go `fips140=off`, Rust off), as outside the image.
- **Deprecated:** a `fips140` in `GODEBUG` with `WEED_FIPS_MODE` unset, such as `-e GODEBUG=fips140=off`, still picks the mode for every process, with a warning. A later release stops reading it; use `WEED_FIPS_MODE`.
- The Helm chart, and anything else that starts `/usr/bin/weed` or the Rust binaries directly, bypasses the entrypoint: set `WEED_FIPS_MODE` and the matching `GODEBUG` in every container.

#### JWT signing keys

Under `fips140=only`, FIPS 140 needs HMAC keys of at least 14 characters (112 bits). A `weed` process in that mode refuses to start when a JWT signing key in `security.toml` is shorter, and names each short key. Outside that mode a short key works, and each process logs a warning at startup. S3 secrets need at least 10 characters: SigV4 keys its first HMAC with `AWS4` followed by the secret.

The servers that sign and check a key must hold the same value:

| Setting | Shared by |
|---------|-----------|
| `jwt.signing.key`, `jwt.signing.read.key` | masters, volume servers and filers |
| `jwt.filer_signing.key`, `jwt.filer_signing.read.key`, `jwt.filer_signing.grpc_key` | filers, S3 servers and other filer clients (mount, WebDAV, `filer.sync`) |
| `jwt.filer_signing.subscribe.key` | filers, and `weed shell fs.meta.token`, which mints subscription tokens |

To replace a short key, choose a new key of at least 14 characters (for example `openssl rand -base64 32`), then either:

- **Staying in `fips140=only`:** set the new key on every server that shares it and restart them together. Requests in flight during the restart are refused and retried.
- **Without downtime**, on 4.55 or later, with the servers outside `fips140=only` while you switch:
  1. On every server, set the new key as `previous_key` and send `SIGHUP` (or restart). Servers now accept both keys and still sign with the old one.
  2. On every server, swap them: the new key as `key`, the old one as `previous_key`, then `SIGHUP`. Servers now sign with the new key.
  3. Once tokens signed with the old key have expired (`expires_after_seconds`, 10 by default), remove `previous_key` on every server and send `SIGHUP`.
  4. Turn on `fips140=only`.

Under `fips140=only` the old short key cannot sit in `previous_key`, which is why the switch without downtime happens outside that mode. Tokens issued by `fs.meta.token` stop working once `jwt.filer_signing.subscribe.key` changes; issue them again.

You can verify FIPS mode is enabled programmatically:

```go
import "crypto/fips140"

if fips140.Enabled() {
    fmt.Println("FIPS 140-3 mode is enabled")
}
```

## Recommended Configuration for FIPS Environments

1. **Enable FIPS mode** at runtime:
   ```bash
   GODEBUG=fips140=on ./weed server ...
   ```

2. **Use S3 Signature V4** (not V2) to avoid SHA1:
   - All modern S3 clients use V4 by default

3. **Enable TLS 1.2 or higher** with FIPS-approved cipher suites:
   ```toml
   # In security.toml
   [tls]
   min_version = "TLS 1.2"
   cipher_suites = "TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384,TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256"
   ```

4. **Use SSE-KMS or SSE-S3** for encryption:
   - Both use AES-256-GCM which is FIPS approved
   - SSE-C also uses FIPS-approved algorithms but relies on MD5 for key validation (AWS S3 compatibility requirement)

## Cryptographic Implementation Details

### Random Number Generation

SeaweedFS uses `crypto/rand` for all cryptographic random number generation:

- Cipher key generation
- Nonce/IV generation  
- Upload ID generation
- Version ID generation

### Key Storage

| Key Type | Storage Location | Protection |
|----------|-----------------|------------|
| Filer encryption keys | Filer metadata store | Per-file, randomly generated |
| SSE-C keys | Never stored | Customer-provided per request |
| SSE-S3 keys | In-memory or KMS | Managed by SeaweedFS or external KMS |
| SSE-KMS keys | External KMS | AWS KMS, Google Cloud KMS, OpenBao/Vault, Azure Key Vault |
| TLS certificates | File system | User-managed |
| JWT signing keys | security.toml | User-configured |

## Security Best Practices

1. **Enable FIPS mode** with `GODEBUG=fips140=on` in regulated environments
2. **Enable mTLS** for all gRPC communications
3. **Use HTTPS** for all HTTP endpoints in production
4. **Configure JWT signing** for volume server access control
5. **Use external KMS** (SSE-KMS) for enterprise key management with audit trails
6. **Regularly rotate** TLS certificates and JWT signing keys
7. **Restrict cipher suites** to FIPS-approved algorithms

## Related Documentation

- [Security Overview](Security-Overview.md)
- [Security Configuration](Security-Configuration.md)
- [Server-Side Encryption](Server-Side-Encryption.md)
- [Filer Data Encryption](Filer-Data-Encryption.md)
