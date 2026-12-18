# SSE-KMS: Server-Side Encryption with Key Management Service

SeaweedFS works with your existing Key Management Service (KMS) so you can keep keys where they belong. This guide walks you through AWS KMS, Google Cloud KMS, OpenBao/Vault, and the built-in local provider. Azure Key Vault is also available as experimental (build tag `azurekms`).

## Supported KMS Providers

| Provider | Status | Use Cases |
|----------|--------|-----------|
| **AWS KMS** | Full support | AWS-centric deployments |
| **Google Cloud KMS** | Full support | GCP-centric deployments |
| **OpenBao/Vault** | Full support | Hybrid/on-premises environments |
| **Azure Key Vault** | Experimental (build tag `azurekms`) | Azure-centric deployments |
| **Local** | Full support | Tests and self-managed key material (see [Local Provider](#local-provider)) |

## Quick Start Guide

### 1. Configure SeaweedFS

Tell SeaweedFS about your KMS in the S3 config JSON file:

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
        "transit_path": "transit",
        "cache_enabled": true,
        "cache_ttl": "1h"
      }
    }
  }
}
```

### 2. Start S3 with KMS Config

```bash
# Start S3 API with KMS and IAM configuration
weed s3 -config=s3_kms_config.json -port=8333
```

**Note:** The S3 config JSON file contains both KMS provider settings AND IAM-style access control (identities, credentials, permissions).

### 3. Test the Integration

```bash
# Ensure $S3_ENDPOINT is set
export S3_ENDPOINT=http://localhost:8333

# Upload object with SSE-KMS
aws --endpoint-url $S3_ENDPOINT s3 cp test-file.txt s3://mybucket/test-file.txt \
  --server-side-encryption aws:kms \
  --ssekms-key-id alias/my-key
```

---

## AWS KMS Integration

### Step 1: Create KMS Key

```bash
# Create customer-managed KMS key
aws kms create-key --description "SeaweedFS encryption key"

# Create key alias
aws kms create-alias \
  --alias-name alias/seaweedfs-key \
  --target-key-id <key-id-from-above>
```

### Step 2: Configure SeaweedFS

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
    "default_provider": "aws-kms",
    "providers": {
      "aws-kms": {
        "type": "aws",
        "region": "us-east-1",
        "key_id": "alias/seaweedfs-key"
      }
    }
  }
}
```

### Step 3: Test AWS KMS

```bash
# Upload with AWS KMS encryption
aws --endpoint-url $S3_ENDPOINT s3 cp file.txt s3://mybucket/file.txt \
  --server-side-encryption aws:kms \
  --ssekms-key-id alias/seaweedfs-key
```

---

## Google Cloud KMS Integration

### Step 1: Create KMS Resources

```bash
# Create key ring
gcloud kms keyrings create seaweedfs-keyring --location us-east1

# Create encryption key
gcloud kms keys create seaweedfs-key \
  --keyring seaweedfs-keyring \
  --location us-east1 \
  --purpose encryption
```

### Step 2: Configure SeaweedFS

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
    "default_provider": "gcp-kms",
    "providers": {
      "gcp-kms": {
        "type": "gcp",
        "project_id": "my-project-id",
        "credentials_file": "/etc/seaweedfs/gcp-kms-key.json",
        "cache_enabled": true,
        "cache_ttl": "1h"
      }
    }
  }
}
```

Besides the [cache settings](#data-key-caching), the provider block takes only connection settings: `project_id`, one of `credentials_file`, `credentials_json` (base64-encoded) or `use_default_credentials: true`, and optionally `request_timeout` (seconds). The key is not set here; each upload names it.

### Step 3: Test Google Cloud KMS

Pass the key's full resource name. The provider has no default key, so an SSE-KMS upload without a key ID fails.

```bash
# Upload with Google Cloud KMS encryption
aws --endpoint-url $S3_ENDPOINT s3 cp file.txt s3://mybucket/file.txt \
  --sse aws:kms \
  --sse-kms-key-id projects/my-project-id/locations/us-east1/keyRings/seaweedfs-keyring/cryptoKeys/seaweedfs-key
```

---

## OpenBao/Vault Integration

### Step 1: Setup OpenBao/Vault

```bash
# Start OpenBao in dev mode (for testing)
openbao server -dev -dev-root-token-id="root-token"

# Enable transit secrets engine
openbao secrets enable transit

# Create encryption key
openbao write -f transit/keys/seaweedfs-key
```

### Step 2: Configure SeaweedFS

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
        "transit_path": "transit",
        "cache_enabled": true,
        "cache_ttl": "1h"
      }
    }
  }
}
```

### Step 3: Test OpenBao/Vault

```bash
# Upload with Vault encryption
aws --endpoint-url $S3_ENDPOINT s3 cp file.txt s3://mybucket/file.txt \
  --server-side-encryption aws:kms \
  --ssekms-key-id seaweedfs-key
```

---

## Azure Key Vault Integration (Experimental)

Azure Key Vault support exists behind the build tag `azurekms` and is considered experimental. To enable it, build SeaweedFS with the tag and configure the provider:

```bash
# Build with Azure KMS support (example)
go build -tags azurekms ./weed
```

```json
{
  "kms": {
    "providers": {
      "azure": {
        "type": "azure",
        "vault_url": "https://<your-vault>.vault.azure.net/",
        "tenant_id": "<tenant>",
        "client_id": "<client>",
        "client_secret": "<secret>",
        "use_default_creds": false
      }
    }
  }
}
```

---

## Local Provider

The `local` provider keeps master keys inside the S3 gateway, with no external KMS. Use it for tests and single-site setups where you manage the key material yourself.

List the master keys in its `keys` list. Each entry has a `key_id`, 32 bytes of `key_material` as 64 hex characters or standard base64, and optional `aliases` and `description`. The keys are read again on every restart and config reload, so objects encrypted under a listed key stay readable.

```json
{
  "kms": {
    "default_provider": "local",
    "providers": {
      "local": {
        "type": "local",
        "keys": [
          {
            "key_id": "default-key",
            "key_material": "<64 hex characters, e.g. from: openssl rand -hex 32>",
            "aliases": ["aws/s3"],
            "description": "bucket default"
          },
          {
            "key_id": "customer-a",
            "key_material": "<base64 of 32 random bytes, e.g. from: openssl rand -base64 32>",
            "aliases": ["customer-a"]
          }
        ]
      }
    }
  }
}
```

- A request that names no key ID, including a write to a bucket whose default encryption names no key, uses the key with the alias `aws/s3`, as AWS does. If no listed key has that alias, those requests fail and the gateway logs a warning at startup.
- Request keys by key ID (`customer-a`) or alias (`alias/customer-a`). Key IDs and aliases keep their case.
- `key_material` can name an environment variable as `${NAME}` (for example `"key_material": "${S3_KMS_DEFAULT_KEY}"`), so the key can come from a Kubernetes Secret instead of the config file. A trailing newline in the value is ignored. If the variable is unset or empty, or the reference is malformed, the provider fails to load and the gateway does not start.
- The provider fails to load if a key ID or alias is used twice, if key material is not 32 bytes, or if `enableOnDemandCreate` is set together with `keys`.
- Without `keys`, the provider generates its keys in memory. They are lost on a restart or config reload, and so is every object they encrypted. Only use that mode for throwaway tests.
- Keep the key material secret and backed up: losing it makes every object encrypted under it unreadable.

---

## Data Key Caching

`cache_enabled`, `cache_ttl` and `max_cache_size` work with every provider type (`aws`, `gcp`, `openbao`/`vault`, `azure`, `local`), not only OpenBao. Set them inside the provider's block. SeaweedFS keeps decrypted data keys in memory so that repeated reads of the same SSE-KMS object do not call the KMS each time. Writes are not cached: every new object still calls the KMS to create or wrap its data key.

| Setting | Default | Meaning |
|---------|---------|---------|
| `cache_enabled` | `true` | Cache decrypted data keys in memory |
| `cache_ttl` | `"1h"` | How long a decrypted data key stays cached (Go duration, e.g. `"5m"`, `"30m"`, `"2h"`) |
| `max_cache_size` | `1000` | Maximum number of cached data keys |

A shorter `cache_ttl` makes key disablement or revocation in the KMS take effect sooner, at the cost of more KMS Decrypt calls. Caching applies from version 4.38; earlier versions accept these settings but do not cache.

---

## Multi-Provider Configuration

### Provider Selection Strategies

```json
{
  "identities": [...],
  "kms": {
    "default_provider": "openbao",
    "providers": {
      "openbao": {
        "type": "openbao",
        "address": "https://vault.internal:8200",
        "token": "root-token",
        "transit_path": "transit"
      },
      "aws-kms": {
        "type": "aws",
        "region": "us-east-1",
        "key_id": "alias/seaweedfs-aws"
      },
      "gcp-kms": {
        "type": "gcp",
        "project_id": "my-gcp-project",
        "credentials_file": "/etc/seaweedfs/gcp-key.json"
      }
    },
    "buckets": {
      "financial-data": {"provider": "openbao"},
      "ml-models": {"provider": "gcp-kms"},
      "general-storage": {"provider": "aws-kms"}
    }
  }
}
```

## Security Best Practices

### 1. Key Management

- Grant minimal required KMS permissions
- Use resource-based policies where possible
- Implement proper key rotation policies
- Document key usage and ownership

### 2. Access Control

```json
{
  "identities": [
    {
      "name": "admin",
      "credentials": [{"accessKey": "admin", "secretKey": "password"}],
      "actions": ["Admin", "Read", "Write"]
    },
    {
      "name": "readonly",
      "credentials": [{"accessKey": "readonly", "secretKey": "password"}], 
      "actions": ["Read"]
    }
  ]
}
```

## Related Documentation

- **[Server-Side Encryption](Server-Side-Encryption.md)**: Overview of all SSE types
- **[SSE-C Guide](Server-Side-Encryption-SSE-C.md)**: Customer-provided keys
- **[Amazon S3 API](Amazon-S3-API.md)**: Main S3 API documentation
