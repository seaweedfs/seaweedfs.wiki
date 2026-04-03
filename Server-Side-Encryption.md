# Server-Side Encryption (SSE)

If you're using SeaweedFS with the S3 API, you can encrypt objects at rest without changing your apps. We support the same server-side encryption (SSE) options as Amazon S3, so you can pick the one that fits how you already manage keys.

## Overview

Use this quick guide to choose the right option:

| Encryption Type | Key Management | Use Case |
|------------------|----------------|----------|
| **SSE-KMS** | External KMS providers | Enterprise key management, audit trails |
| **SSE-C** | Customer-provided | Full customer control, regulatory compliance |
| **SSE-S3** | SeaweedFS-managed | Simple server-managed encryption, bucket defaults |

## Encryption Types

### SSE-KMS (Server-Side Encryption with Key Management Service)
- **Pick this if**: You already use a KMS and want strong audit trails
- **Keys live in**: External providers (AWS KMS, Google Cloud KMS, OpenBao/Vault, Azure Key Vault [experimental])
- **Why teams like it**: Centralized key management, detailed audit logs, per-bucket key assignment, optional Bucket Key optimization
- **Configuration**: Requires KMS provider setup in the S3 config
- **Documentation**: [SSE-KMS Guide](Server-Side-Encryption-SSE-KMS.md)

### SSE-C (Server-Side Encryption with Customer-Provided Keys)
- **Pick this if**: You want to bring your own keys and keep full control
- **Keys live in**: Your application (sent per request)
- **Why teams like it**: No key storage on the server; maximum control for compliance-heavy environments
- **Configuration**: Keys provided via HTTP headers
- **Documentation**: [SSE-C Guide](Server-Side-Encryption-SSE-C.md)

### SSE-S3 (Server-Managed Keys)
- **Pick this if**: You want simple, fully managed encryption with minimal setup
- **Keys live in**: SeaweedFS (we handle the key management for you)
- **Why teams like it**: Works with explicit `x-amz-server-side-encryption: AES256` and bucket default encryption; supports multipart uploads and range requests
- **Configuration**: Optional bucket-level default encryption via the standard S3 bucket encryption API
- **Key Encryption Key (KEK)**: The recommended way to provide the KEK is via the `WEED_S3_SSE_KEK` or `WEED_S3_SSE_KEY` environment variable. This avoids storing the master key on the filer. See [KEK Configuration](#kek-configuration) below.

## Quick Start

### SSE-KMS (Enterprise)
```bash
# Ensure $S3_ENDPOINT is set
export S3_ENDPOINT=http://localhost:8333

# Configure KMS in s3 config file (see KMS Providers Integration guide)
# Then upload with KMS encryption
aws --endpoint-url $S3_ENDPOINT s3 cp file.txt s3://mybucket/file.txt \
  --server-side-encryption aws:kms \
  --ssekms-key-id test-key-123
```

### SSE-C (Customer Keys)
```bash
# Generate customer key
openssl rand 32 > customer-key.bin

# Upload with customer-provided key
aws --endpoint-url $S3_ENDPOINT s3 cp file.txt s3://mybucket/file.txt \
  --sse-c AES256 \
  --sse-c-key fileb://customer-key.bin
```

### SSE-S3 (Server-Managed)
```bash
# Explicit SSE-S3 on upload (or configure bucket default encryption)
aws --endpoint-url $S3_ENDPOINT s3 cp file.txt s3://mybucket/file.txt \
  --server-side-encryption AES256
```

## Configuration

### Basic Setup
Configure KMS providers and IAM settings in your S3 config file:

```json
{
  "identities": [
    {
      "name": "admin",
      "credentials": [{"accessKey": "admin", "secretKey": "password"}],
      "actions": ["Admin", "Read", "Write"]
    }
  ],
  "kms": {
    "default_provider": "openbao",
    "providers": {
      "openbao": {
        "type": "openbao",
        "address": "http://localhost:8200",
        "token": "root-token",
        "transit_path": "transit"
      }
    }
  }
}
```

**Note:** The S3 config JSON file contains both KMS encryption settings AND IAM-style access control (user identities, credentials, permissions).

### Start S3 API with Encryption Support
```bash
# Start with KMS config
weed s3 -config=s3_kms_config.json
```

## Features

**Supported Operations:**
- All standard S3 operations (PUT, GET, HEAD, COPY, DELETE)
- Multipart uploads with consistent encryption
- Cross-encryption copy operations
- Object metadata preservation
- Range requests for SSE-C, SSE-KMS, and SSE-S3

**AWS S3 Compatibility:**
- Identical API behavior and headers
- Compatible with all S3 clients and SDKs
- Same error codes and responses

## KEK Configuration

SSE-S3 uses envelope encryption: a Key Encryption Key (KEK) protects per-object Data Encryption Keys (DEKs). You can provide the KEK in two ways:

### Recommended: Environment Variable

Two options — pick one (they cannot both be set):

#### `WEED_S3_SSE_KEK` — hex-encoded, drop-in for existing filer KEK

Same format as the filer file `/etc/s3/sse_kek`. If the filer file also exists, the values **must match** or the server refuses to start. This is ideal for migrating an existing deployment.

```bash
# For new deployments, generate a fresh key:
export WEED_S3_SSE_KEK=$(openssl rand -hex 32)

# For existing deployments, copy the value from the filer:
# weed shell → fs.cat /etc/s3/sse_kek
export WEED_S3_SSE_KEK=<value from filer>

weed s3 -filer=localhost:8888
```

#### `WEED_S3_SSE_KEY` — any secret string (HKDF-derived)

A 256-bit key is derived automatically via HKDF-SHA256, so any passphrase works. However, this **cannot be used while `/etc/s3/sse_kek` exists** on the filer — you must delete the filer file first to avoid silently orphaning data encrypted with the old KEK.

```bash
export WEED_S3_SSE_KEY=my-secret-passphrase
weed s3 -filer=localhost:8888
```

The same secret always produces the same derived key, so all S3 API servers in a cluster must use the same value. Store it in your secrets manager (Vault, AWS Secrets Manager, Kubernetes Secrets, etc.) and inject it at startup.

### Legacy: Filer-Stored KEK (backward compatibility only)

If neither environment variable is set, SeaweedFS falls back to loading the KEK from `/etc/s3/sse_kek` on the filer. This supports existing deployments that already have the file.

If the filer file does not exist either, **SSE-S3 is disabled**. Any S3 request with `x-amz-server-side-encryption: AES256` will return an error. To enable SSE-S3, set one of the environment variables above.

### Migration from Filer KEK to Environment Variable

1. Read the existing KEK: `weed shell` → `fs.cat /etc/s3/sse_kek`
2. Set the env var with the **exact same value**: `export WEED_S3_SSE_KEK=<value>`
3. Restart all S3 API servers — they will use the env var and verify it matches the filer file
4. Once all servers use the env var, optionally delete `/etc/s3/sse_kek` from the filer

> **Note:** Use `WEED_S3_SSE_KEK` (not `WEED_S3_SSE_KEY`) for migration — it uses the same hex format as the filer file. `WEED_S3_SSE_KEY` derives a different key via HKDF and refuses to start while the filer file exists.

## Implementation Notes

- **SSE-KMS**: Supports AWS KMS, Google Cloud KMS, OpenBao/Vault; Azure Key Vault is available behind the `azurekms` build tag (experimental)
- **SSE-C**: Full support with security best practices
- **SSE-S3**: Supported with SeaweedFS-managed keys and bucket default encryption

For hands-on setup guides and examples, see the individual encryption method docs linked above.