# Advanced IAM System

SeaweedFS includes a comprehensive Identity and Access Management (IAM) system that provides enterprise-grade authentication and authorization for S3 API access. The Advanced IAM System supports multiple identity providers, fine-grained policies, and AWS STS-compatible token services.

## Overview

The Advanced IAM System is built around three core components:

1. **Identity Providers**: Support for OIDC, LDAP, and traditional credentials
2. **Security Token Service (STS)**: AWS-compatible token issuance and validation
3. **Policy Engine**: Fine-grained access control with AWS IAM-compatible policies

## Key Features

### Multi-Provider Authentication
- **OIDC Integration**: Connect with Google, Keycloak, and other OIDC providers
- **LDAP Support**: Enterprise directory integration (development in progress)
- **Static Credentials**: Traditional access key/secret key authentication
- **JWT Tokens**: Standards-compliant JWT token validation with proper audience handling

### Advanced Authorization
- **Role-Based Access Control (RBAC)**: Map external identities to internal roles
- **Fine-Grained Policies**: Bucket, object, and action-level permissions
- **Dynamic Role Mapping**: Automatic role assignment based on OIDC claims
- **Cross-Account Access**: Support for assume role operations across accounts

### High Performance & Scalability
- **Stateless Design**: JWT-based tokens eliminate server-side session storage
- **Distributed Configuration**: Shared configuration across multiple S3 gateway instances
- **Caching**: Efficient provider metadata and token validation caching
- **Load Balancer Friendly**: No session affinity requirements

### Enterprise Security
- **Standards Compliance**: RFC 7519 (JWT), OpenID Connect 1.0
- **Secure Token Storage**: Encrypted token issuance with configurable signing keys
- **Audit Logging**: Comprehensive authentication and authorization event logging
- **Token Lifecycle Management**: Configurable token expiration and revocation

## Architecture

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   S3 Client     │    │  Identity        │    │  External       │
│   (AWS CLI/SDK) │────│  Provider        │────│  IdP (OIDC/LDAP)│
└─────────────────┘    │  Integration     │    └─────────────────┘
                       └──────────────────┘
                               │
                       ┌──────────────────┐
                       │  Security Token  │
                       │  Service (STS)   │
                       └──────────────────┘
                               │
                       ┌──────────────────┐
                       │  S3 API Gateway  │
                       │  with IAM        │
                       └──────────────────┘
                               │
                       ┌──────────────────┐
                       │  SeaweedFS       │
                       │  Filer           │
                       └──────────────────┘
```

## Quick Start

### 1. Basic Configuration

Create an advanced IAM configuration file:

```json
{
  "providers": [
    {
      "name": "google-oidc",
      "type": "oidc",
      "enabled": true,
      "config": {
        "issuer": "https://accounts.google.com",
        "clientId": "your-google-client-id.googleusercontent.com",
        "jwksUri": "https://www.googleapis.com/oauth2/v3/certs"
      }
    }
  ],
  "roles": [
    {
      "name": "s3-admin",
      "policies": [
        {
          "effect": "Allow",
          "actions": ["s3:*"],
          "resources": ["*"]
        }
      ]
    },
    {
      "name": "bucket-reader",
      "policies": [
        {
          "effect": "Allow",
          "actions": ["s3:GetObject", "s3:ListBucket"],
          "resources": ["arn:aws:s3:::my-bucket/*"]
        }
      ]
    }
  ],
  "sts": {
    "issuer": "https://sts.mycompany.com",
    "signingKey": "your-256-bit-signing-key",
    "defaultTokenDuration": "1h"
  }
}
```

### 2. Start S3 Server with Advanced IAM

```bash
# Start S3 server with IAM configuration
weed s3 -filer=localhost:8888 -iam.config=/path/to/iam-config.json
```

### 3. Authenticate with OIDC

```bash
# Get OIDC token from your provider (example with Google)
export OIDC_TOKEN="eyJhbGciOiJSUzI1NiIsImtpZCI6..."

# Assume role using OIDC token
aws sts assume-role-with-web-identity \
  --endpoint-url=http://localhost:8333 \
  --role-arn=s3-admin \
  --role-session-name=my-session \
  --web-identity-token=$OIDC_TOKEN

# Use returned credentials for S3 operations
export AWS_ACCESS_KEY_ID="returned-access-key"
export AWS_SECRET_ACCESS_KEY="returned-secret-key"
export AWS_SESSION_TOKEN="returned-session-token"

aws s3 ls --endpoint-url=http://localhost:8333
```

## Configuration Guide

### Provider Configuration

#### OIDC Provider
```json
{
  "name": "keycloak",
  "type": "oidc",
  "enabled": true,
  "config": {
    "issuer": "https://keycloak.company.com/realms/seaweedfs",
    "clientId": "seaweedfs-s3",
    "jwksUri": "https://keycloak.company.com/realms/seaweedfs/protocol/openid-connect/certs",
    "roleMapping": {
      "rules": [
        {
          "claim": "groups",
          "value": "s3-admins",
          "role": "s3-admin"
        },
        {
          "claim": "groups", 
          "value": "s3-users",
          "role": "bucket-reader"
        }
      ],
      "defaultRole": "guest"
    }
  }
}
```

#### LDAP Provider (Development in Progress)
```json
{
  "name": "company-ldap",
  "type": "ldap",
  "enabled": false,
  "config": {
    "note": "LDAP integration is currently under development"
  }
}
```

### Role and Policy Configuration

#### Comprehensive Role Definition
```json
{
  "name": "data-scientist",
  "policies": [
    {
      "effect": "Allow",
      "actions": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject"
      ],
      "resources": [
        "arn:aws:s3:::ml-datasets/*",
        "arn:aws:s3:::ml-models/*"
      ]
    },
    {
      "effect": "Allow",
      "actions": ["s3:ListBucket"],
      "resources": [
        "arn:aws:s3:::ml-datasets",
        "arn:aws:s3:::ml-models"
      ]
    },
    {
      "effect": "Deny",
      "actions": ["s3:DeleteBucket"],
      "resources": ["*"]
    }
  ]
}
```

### STS Configuration

```json
{
  "sts": {
    "issuer": "https://sts.mycompany.com",
    "signingKey": "your-256-bit-signing-key-here",
    "defaultTokenDuration": "1h",
    "maxTokenDuration": "12h",
    "allowedClients": ["seaweedfs-web", "seaweedfs-cli"],
    "sessionStore": {
      "type": "filer",
      "filerAddress": "localhost:8888"
    }
  }
}
```

## Distributed Deployment

For production deployments with multiple S3 gateway instances:

### Load Balancer Configuration
```nginx
upstream seaweedfs-s3 {
    # No session affinity needed - stateless design
    server gateway-1:8333;
    server gateway-2:8334; 
    server gateway-3:8335;
}

server {
    listen 80;
    location / {
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_pass http://seaweedfs-s3;
    }
}
```

### Shared Configuration
All S3 gateway instances share the same configuration:

```bash
# Start multiple instances with shared config
weed s3 -filer=filer1:8888,filer2:8888 -iam.config=/shared/config.json -port=8333
weed s3 -filer=filer1:8888,filer2:8888 -iam.config=/shared/config.json -port=8334  
weed s3 -filer=filer1:8888,filer2:8888 -iam.config=/shared/config.json -port=8335
```

## Integration Examples

### Google Cloud Identity
```json
{
  "providers": [
    {
      "name": "google-workspace",
      "type": "oidc", 
      "enabled": true,
      "config": {
        "issuer": "https://accounts.google.com",
        "clientId": "123456789-abcdef.apps.googleusercontent.com",
        "jwksUri": "https://www.googleapis.com/oauth2/v3/certs",
        "roleMapping": {
          "rules": [
            {
              "claim": "email",
              "value": "*@company.com",
              "role": "company-user"
            },
            {
              "claim": "email", 
              "value": "admin@company.com",
              "role": "s3-admin"
            }
          ]
        }
      }
    }
  ]
}
```



## Monitoring and Troubleshooting

### Health Checks
```bash
# Check IAM service status
curl http://localhost:8333/iam/health

# List loaded providers
curl http://localhost:8333/iam/providers

# Validate a token
curl -X POST http://localhost:8333/sts/validate-token \
  -H "Content-Type: application/json" \
  -d '{"sessionToken": "eyJ0eXAiOiJKV1QiLCJhbGc..."}'
```

### Common Issues

**OIDC Provider Not Loading:**
- Check issuer URL accessibility
- Verify client ID configuration
- Ensure JWKS endpoint is reachable

**Role Mapping Not Working:**  
- Verify claim names match token contents
- Check case sensitivity in claim values
- Test role mapping rules with sample tokens

**Token Validation Failing:**
- Confirm audience claim matches client ID  
- Check token expiration time
- Verify signing key configuration

## Migration Guide

### From Traditional S3 Credentials

1. **Keep Existing Credentials**: The advanced IAM system is backward compatible
2. **Add Provider Configuration**: Configure OIDC/LDAP providers alongside existing credentials
3. **Gradual Migration**: Move users to provider-based authentication over time
4. **Test Thoroughly**: Validate all access patterns before removing static credentials

### Configuration Priority

1. **Advanced IAM Configuration** (highest priority)
2. **Traditional S3 Configuration File** 
3. **Filer-Based Configuration**
4. **Environment Variables** (lowest priority)

## Best Practices

### Security
- **Use HTTPS**: Always use TLS for OIDC and LDAP connections
- **Rotate Keys**: Regularly rotate STS signing keys
- **Principle of Least Privilege**: Grant minimum required permissions
- **Monitor Access**: Enable comprehensive audit logging

### Performance  
- **Cache Configuration**: Use appropriate TTL values for provider metadata
- **Token Duration**: Balance security with performance for token lifetime
- **Load Balancing**: Distribute load across multiple S3 gateway instances
- **Health Monitoring**: Implement proper health checks for all components

### Operational
- **Configuration Management**: Use version control for IAM configurations
- **Testing**: Validate configurations in staging before production
- **Documentation**: Maintain clear documentation of roles and permissions
- **Backup**: Backup IAM configurations and signing keys

## Related Documentation

- **[[OIDC Integration]]**: Detailed OIDC provider setup and configuration
- **[[STS Security Token Service]]**: Complete STS API reference and usage
- **[[S3 Credentials]]**: Traditional credential management (still supported)
- **[[Security Overview]]**: General SeaweedFS security architecture
- **[[Amazon IAM API]]**: Basic IAM API compatibility (legacy)

## API Reference

The Advanced IAM System exposes RESTful APIs for integration:

- **Provider Management**: `/iam/providers`
- **Role Management**: `/iam/roles`  
- **Token Operations**: `/sts/assume-role-with-web-identity`
- **Health Checks**: `/iam/health`

See individual component documentation for complete API specifications.
