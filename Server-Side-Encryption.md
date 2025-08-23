# Server-Side Encryption (SSE)

SeaweedFS supports AWS S3-compatible server-side encryption to protect data at rest. Two encryption methods are available, each offering different levels of control over encryption keys and management.

## Overview

| Encryption Type | Key Management | Use Case |
|------------------|----------------|----------|
| **SSE-KMS** | External KMS providers | Enterprise key management, audit trails |
| **SSE-C** | Customer-provided | Full customer control, regulatory compliance |

## Encryption Types

### SSE-KMS (Server-Side Encryption with Key Management Service)
- **Best for**: Enterprise environments with external KMS infrastructure
- **Key management**: External providers (AWS KMS, Google Cloud KMS, OpenBao/Vault)
- **Features**: Centralized key management, detailed audit logs, per-bucket key assignment
- **Configuration**: Requires KMS provider setup in S3 config
- **Documentation**: [SSE-KMS Guide](Server-Side-Encryption-SSE-KMS.md)

### SSE-C (Server-Side Encryption with Customer-Provided Keys)
- **Best for**: Maximum control over encryption keys, regulatory compliance
- **Key management**: Customer provides encryption keys with each request
- **Features**: No key storage on server, customer has full control
- **Configuration**: Keys provided via HTTP headers
- **Documentation**: [SSE-C Guide](Server-Side-Encryption-SSE-C.md)

## Quick Start

### SSE-KMS (Enterprise)
```bash
# Configure KMS in s3 config file (see KMS Providers Integration guide)
# Then upload with KMS encryption
aws s3 cp file.txt s3://mybucket/file.txt \
  --server-side-encryption aws:kms \
  --ssekms-key-id test-key-123
```

### SSE-C (Customer Keys)
```bash
# Generate customer key
openssl rand 32 > customer-key.bin

# Upload with customer-provided key
aws s3 cp file.txt s3://mybucket/file.txt \
  --sse-c AES256 \
  --sse-c-key fileb://customer-key.bin
```

## Configuration

### Basic Setup
Configure KMS providers and IAM settings in the S3 config file:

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
- Range requests (SSE-KMS only; SSE-C does not support range requests)

**AWS S3 Compatibility:**
- Identical API behavior and headers
- Compatible with all S3 clients and SDKs
- Same error codes and responses

## Implementation Notes

- **SSE-KMS**: Supports AWS KMS, Google Cloud KMS, OpenBao/Vault
- **SSE-C**: Full support with security best practices
- **Azure Key Vault**: Not yet implemented (planned)

**Note**: SSE-S3 (server-managed keys) is currently in development and not yet production-ready.

For detailed setup guides, examples, and configuration options, see the individual encryption method documentation linked above.