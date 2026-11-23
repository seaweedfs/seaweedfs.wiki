# Cryptography and FIPS Compliance

This document describes the cryptographic algorithms used in SeaweedFS and provides guidance for FIPS 140-3 compliance.

## Overview

SeaweedFS uses Go's standard library cryptographic packages (`crypto/*`) for all encryption operations. All algorithms used for cryptography are **FIPS-approved algorithms**. MD5 and SHA1 are used by default for some checksums that are not used for security. Starting with Go 1.24, native FIPS 140-3 mode can be enabled at runtime.

## Cryptographic Algorithms Used

### Data Encryption (At Rest)

| Feature | Algorithm | Key Size | Notes |
|---------|-----------|----------|-------|
| Filer Data Encryption | AES-256-GCM | 256-bit | Per-file random keys stored in filer metadata |
| SSE-C (Customer Keys) | AES-256-CTR | 256-bit | Customer-provided keys, never stored |
| SSE-S3 (Managed Keys) | AES-256-GCM | 256-bit | SeaweedFS-managed keys |
| SSE-KMS | AES-256-GCM | 256-bit | External KMS-managed data encryption keys |

### Authentication & Signatures

| Feature | Algorithm | Notes |
|---------|-----------|-------|
| S3 Signature V4 | HMAC-SHA256 | AWS-compatible request signing |
| S3 Signature V2 | HMAC-SHA1 | Legacy AWS signature support |
| JWT Tokens | HMAC-SHA256 | For volume server and filer access control |
| OIDC Tokens | RSA, ECDSA | For OIDC identity provider integration |
| SSE-C Key Validation | MD5 | For key integrity verification (AWS S3 compatible) |

### Transport Encryption (In Transit)

| Feature | Protocol | Configuration |
|---------|----------|---------------|
| gRPC (Control Plane) | TLS 1.2/1.3 | mTLS with configurable cipher suites |
| HTTP (Data Plane) | HTTPS (TLS 1.2/1.3) | Certificate-based with configurable versions |

## FIPS 140-3 Compliance

### Algorithm Compliance

All cryptographic algorithms used by SeaweedFS are **FIPS-approved**:

| SeaweedFS Feature | Algorithm | FIPS 140-3 Status |
|-------------------|-----------|-------------------|
| Data Encryption | AES-256-GCM | ✅ Approved |
| SSE-C Encryption | AES-256-CTR | ✅ Approved |
| S3 Signatures | HMAC-SHA256 | ✅ Approved |
| Hashing | SHA-256 | ✅ Approved |
| OIDC Validation | RSA, ECDSA | ✅ Approved |
| Transport | TLS 1.2/1.3 | ✅ Approved |
| Legacy S3 Signatures | HMAC-SHA1 | ⚠️ Approved (use V4 preferred) |
| SSE-C Key Validation | MD5 | ⚠️ Used for AWS S3 compatibility only |

### FIPS 140-3 Mode

**FIPS 140-3 mode is enabled by default** in Docker containers. SeaweedFS requires Go 1.24+, which has native FIPS 140-3 support.

```bash
# FIPS is enabled by default in Docker
docker run chrislusf/seaweedfs server ...

# To disable FIPS mode
docker run -e GODEBUG=fips140=off chrislusf/seaweedfs server ...

# For non-Docker: enable FIPS mode
GODEBUG=fips140=on ./weed server ...

# Strict FIPS mode (non-approved functions will error/panic)
GODEBUG=fips140=only ./weed server ...
```

#### `fips140=only`

`fips140=only` is supported in releases after 4.54; in 4.54 and earlier, `weed server -filer` panics at startup in this mode, so use `fips140=on` there. Go panics on any MD5 or SHA-1 call under `fips140=only`, so SeaweedFS uses SHA-256, cut to the same length, wherever it used MD5 or SHA-1 for non-security purposes. Compared with the other modes:

- S3 object and multipart ETags are not MD5 digests of the content.
- A client's `Content-MD5` is accepted but not checked (S3, filer HTTP, volume server), and the filer sends no `Content-MD5` response header.
- Refused with an error: S3 Signature V2, SSE-C, SHA-1 checksums, PostgreSQL `md5` authentication, OIDC TLS thumbprints, and `weed update`.
- Filer store keys and other hashed names differ between the modes. `leveldb2` and `leveldb3` refuse to open a store created in the other mode (`... was created under GODEBUG=fips140=only and can only be opened with it`). To move an existing store, export it with `fs.meta.save` without `fips140=only` and import it with `fs.meta.load` into a new store under `fips140=only`. The other filer stores do not detect a mode change.

Switching an existing cluster into or out of `fips140=only` is a migration: finish or abort open multipart uploads, stop every filer, S3 and IAM process, change the mode, then start them together. Running both modes against one cluster, or replicating with `filer.sync` or the S3 sink between a `fips140=only` cluster and one outside it, is not supported. Volume servers (Go and Rust) need no change.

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
