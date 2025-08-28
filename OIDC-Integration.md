# OIDC Integration

OpenID Connect (OIDC) integration allows SeaweedFS to authenticate users through external identity providers like Google, Keycloak, Auth0, and other OIDC-compliant services. This enables seamless single sign-on (SSO) and centralized user management for S3 API access.

## Overview

OIDC integration in SeaweedFS provides:

- **Single Sign-On (SSO)**: Users authenticate once with their corporate identity provider
- **Centralized User Management**: User accounts managed in your existing identity system
- **Standards Compliance**: Full OIDC 1.0 and JWT (RFC 7519) compatibility
- **Flexible Role Mapping**: Map OIDC claims to SeaweedFS roles and permissions
- **High Performance**: Stateless JWT token validation with caching

## Supported Identity Providers

SeaweedFS OIDC integration works with any OIDC 1.0 compliant provider:

### Tested Providers
- **Google Workspace/Cloud Identity**
- **Keycloak (Red Hat SSO)**
- **Auth0**
- **Okta**
- **Amazon Cognito**
- **GitHub (OAuth 2.0 + OIDC)**

### Provider Requirements
- OIDC Discovery endpoint (`/.well-known/openid-configuration`)
- JWKS (JSON Web Key Set) endpoint for token verification
- Support for `aud` (audience) claim validation
- JWT token issuance with standard claims (`iss`, `sub`, `exp`, `iat`)

## Configuration

### Basic OIDC Provider Setup

```json
{
  "providers": [
    {
      "name": "my-oidc-provider",
      "type": "oidc",
      "enabled": true,
      "config": {
        "issuer": "https://accounts.google.com",
        "clientId": "your-client-id.googleusercontent.com",
        "jwksUri": "https://www.googleapis.com/oauth2/v3/certs"
      }
    }
  ]
}
```

### Advanced OIDC Configuration

```json
{
  "name": "enterprise-sso",
  "type": "oidc", 
  "enabled": true,
  "config": {
    "issuer": "https://sso.company.com/auth/realms/employees",
    "clientId": "seaweedfs-s3-gateway",
    "jwksUri": "https://sso.company.com/auth/realms/employees/protocol/openid-connect/certs",
    "userInfoEndpoint": "https://sso.company.com/auth/realms/employees/protocol/openid-connect/userinfo",
    "roleMapping": {
      "rules": [
        {
          "claim": "groups",
          "value": "s3-administrators", 
          "role": "s3-admin"
        },
        {
          "claim": "groups",
          "value": "data-scientists",
          "role": "ml-bucket-access"
        },
        {
          "claim": "email",
          "value": "*@company.com",
          "role": "company-user"
        },
        {
          "claim": "department",
          "value": "IT",
          "role": "it-admin"
        }
      ],
      "defaultRole": "guest"
    },
    "claimsMapping": {
      "username": "preferred_username",
      "email": "email", 
      "displayName": "name",
      "groups": "groups"
    },
    "tokenValidation": {
      "requiredClaims": ["email", "sub"],
      "audienceValidation": true,
      "issuerValidation": true,
      "signatureValidation": true
    }
  }
}
```

## Provider-Specific Setup

### Google Workspace/Cloud Identity

#### 1. Create OAuth 2.0 Client
1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Navigate to **APIs & Services** → **Credentials**
3. Click **Create Credentials** → **OAuth 2.0 Client ID**
4. Choose **Web application**
5. Add your SeaweedFS domain to **Authorized redirect URIs**

#### 2. SeaweedFS Configuration
```json
{
  "name": "google-workspace",
  "type": "oidc",
  "enabled": true,
  "config": {
    "issuer": "https://accounts.google.com", 
    "clientId": "123456789-abcdefghijklmnop.apps.googleusercontent.com",
    "jwksUri": "https://www.googleapis.com/oauth2/v3/certs",
    "roleMapping": {
      "rules": [
        {
          "claim": "hd",
          "value": "company.com",
          "role": "company-employee"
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
```

#### 3. Usage Example
```bash
# Get Google OIDC token (example using gcloud)
export GOOGLE_TOKEN=$(gcloud auth print-identity-token)

# Assume role with Google token  
aws sts assume-role-with-web-identity \
  --endpoint-url=http://localhost:8333 \
  --role-arn=company-employee \
  --role-session-name=google-sso-session \
  --web-identity-token=$GOOGLE_TOKEN
```



### Keycloak

#### 1. Create Client in Keycloak
1. Login to Keycloak Admin Console
2. Select your realm
3. Go to **Clients** → **Create**
4. Set **Client ID**: `seaweedfs-s3`
5. Set **Access Type**: `public` or `confidential`
6. Configure **Valid Redirect URIs**

#### 2. SeaweedFS Configuration
```json
{
  "name": "keycloak-sso",
  "type": "oidc", 
  "enabled": true,
  "config": {
    "issuer": "https://keycloak.company.com/auth/realms/seaweedfs",
    "clientId": "seaweedfs-s3",
    "jwksUri": "https://keycloak.company.com/auth/realms/seaweedfs/protocol/openid-connect/certs",
    "userInfoEndpoint": "https://keycloak.company.com/auth/realms/seaweedfs/protocol/openid-connect/userinfo",
    "roleMapping": {
      "rules": [
        {
          "claim": "realm_access.roles",
          "value": "s3-admin",
          "role": "s3-admin"
        },
        {
          "claim": "resource_access.seaweedfs-s3.roles",
          "value": "bucket-manager", 
          "role": "bucket-admin"
        }
      ]
    }
  }
}
```

### Auth0

#### 1. Create Application in Auth0
1. Go to [Auth0 Dashboard](https://manage.auth0.com/)
2. Navigate to **Applications** → **Create Application**
3. Choose **Single Page Application** or **Regular Web Application**
4. Configure **Allowed Callback URLs**
5. Note the **Domain** and **Client ID**

#### 2. SeaweedFS Configuration
```json
{
  "name": "auth0-sso",
  "type": "oidc",
  "enabled": true,
  "config": {
    "issuer": "https://your-domain.auth0.com/",
    "clientId": "your-auth0-client-id",
    "jwksUri": "https://your-domain.auth0.com/.well-known/jwks.json",
    "roleMapping": {
      "rules": [
        {
          "claim": "https://myapp.com/roles",
          "value": "admin",
          "role": "s3-admin"
        },
        {
          "claim": "https://myapp.com/groups",
          "value": "developers",
          "role": "dev-bucket-access"
        }
      ]
    }
  }
}
```

## Role Mapping

Role mapping allows you to automatically assign SeaweedFS roles based on OIDC token claims.

### Supported Claim Types

#### String Claims
```json
{
  "claim": "email",
  "value": "admin@company.com",
  "role": "s3-admin"
}
```

#### Array Claims  
```json
{
  "claim": "groups",
  "value": "s3-administrators",
  "role": "s3-admin"
}
```

#### Wildcard Matching
```json
{
  "claim": "email", 
  "value": "*@company.com",
  "role": "company-employee"
}
```

#### Nested Claims (JSON Path)
```json
{
  "claim": "realm_access.roles",
  "value": "s3-user",
  "role": "s3-user"
}
```

### Complex Role Mapping Example

```json
{
  "roleMapping": {
    "rules": [
      {
        "claim": "groups",
        "value": "Domain Admins",
        "role": "s3-admin"
      },
      {
        "claim": "department", 
        "value": "Data Science",
        "role": "ml-bucket-access"
      },
      {
        "claim": "email",
        "value": "*@company.com",
        "role": "company-user"
      },
      {
        "claim": "custom_claims.s3_permissions",
        "value": "full-access",
        "role": "s3-power-user"
      }
    ],
    "defaultRole": "guest",
    "allowMultipleRoles": true,
    "roleHierarchy": {
      "s3-admin": ["s3-power-user", "s3-user", "guest"],
      "s3-power-user": ["s3-user", "guest"], 
      "s3-user": ["guest"]
    }
  }
}
```

## Token Validation

### JWT Token Requirements

SeaweedFS validates OIDC JWT tokens according to RFC 7519:

#### Required Claims
- **`iss` (Issuer)**: Must match configured issuer
- **`aud` (Audience)**: Must match configured client ID (supports arrays)
- **`sub` (Subject)**: Unique user identifier
- **`exp` (Expiration)**: Token expiration time
- **`iat` (Issued At)**: Token issuance time

#### Optional Claims
- **`azp` (Authorized Party)**: Alternative to audience for some providers
- **`email`**: User email address
- **`name`**: User display name  
- **`groups`**: User group memberships
- **Custom claims**: Provider-specific claims

### Validation Process

```
1. Extract JWT from Authorization header: "Bearer <token>"
2. Parse JWT structure and validate format
3. Fetch JWKS from provider and validate signature  
4. Validate issuer claim matches configuration
5. Validate audience claim (string or array)
6. Check token expiration and not-before times
7. Extract user identity and claims
8. Apply role mapping rules
9. Return authenticated identity with assigned roles
```

### Token Caching

```json
{
  "config": {
    "caching": {
      "jwksCache": {
        "enabled": true,
        "ttl": "1h",
        "maxSize": 100
      },
      "userInfoCache": {
        "enabled": true,
        "ttl": "15m", 
        "maxSize": 1000
      }
    }
  }
}
```

## Usage Examples

### Command Line Authentication

#### Step 1: Get OIDC Token
```bash
# Method 1: Using provider SDK/CLI
export OIDC_TOKEN=$(gcloud auth print-identity-token)

# Method 2: Using curl (example with client credentials)
export OIDC_TOKEN=$(curl -s -X POST https://provider.com/oauth/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=client_credentials&client_id=CLIENT_ID&client_secret=CLIENT_SECRET" \
  | jq -r '.id_token')

# Method 3: Browser-based flow (redirect to provider)
# Visit: https://provider.com/oauth/authorize?client_id=CLIENT_ID&response_type=id_token&...
```

#### Step 2: Assume Role with OIDC Token
```bash
# Assume role using OIDC token
CREDENTIALS=$(aws sts assume-role-with-web-identity \
  --endpoint-url=http://localhost:8333 \
  --role-arn=data-scientist \
  --role-session-name=my-analysis-session \
  --web-identity-token=$OIDC_TOKEN \
  --output=json)

# Extract temporary credentials
export AWS_ACCESS_KEY_ID=$(echo $CREDENTIALS | jq -r '.Credentials.AccessKeyId')
export AWS_SECRET_ACCESS_KEY=$(echo $CREDENTIALS | jq -r '.Credentials.SecretAccessKey') 
export AWS_SESSION_TOKEN=$(echo $CREDENTIALS | jq -r '.Credentials.SessionToken')
```

#### Step 3: Use S3 API
```bash
# List buckets
aws s3 ls --endpoint-url=http://localhost:8333

# Upload file
aws s3 cp myfile.txt s3://ml-datasets/ --endpoint-url=http://localhost:8333

# Download file
aws s3 cp s3://ml-datasets/myfile.txt . --endpoint-url=http://localhost:8333
```

### Programmatic Authentication

#### Python Example
```python
import boto3
import requests
from botocore.config import Config

# Get OIDC token from your provider
def get_oidc_token():
    # Implementation depends on your provider
    # This is a simplified example
    response = requests.post('https://provider.com/oauth/token', {
        'grant_type': 'client_credentials',
        'client_id': 'your-client-id',
        'client_secret': 'your-client-secret'
    })
    return response.json()['id_token']

# Create STS client
sts_client = boto3.client(
    'sts',
    endpoint_url='http://localhost:8333',
    config=Config(signature_version='v4')
)

# Assume role with OIDC token  
oidc_token = get_oidc_token()
response = sts_client.assume_role_with_web_identity(
    RoleArn='data-scientist',
    RoleSessionName='python-analysis',
    WebIdentityToken=oidc_token
)

# Use temporary credentials
credentials = response['Credentials']
s3_client = boto3.client(
    's3',
    endpoint_url='http://localhost:8333',
    aws_access_key_id=credentials['AccessKeyId'],
    aws_secret_access_key=credentials['SecretAccessKey'],
    aws_session_token=credentials['SessionToken']
)

# Perform S3 operations
buckets = s3_client.list_buckets()
print(f"Available buckets: {[b['Name'] for b in buckets['Buckets']]}")
```

#### JavaScript/Node.js Example
```javascript
const AWS = require('aws-sdk');
const axios = require('axios');

// Get OIDC token
async function getOIDCToken() {
    const response = await axios.post('https://provider.com/oauth/token', {
        grant_type: 'client_credentials',
        client_id: 'your-client-id', 
        client_secret: 'your-client-secret'
    });
    return response.data.id_token;
}

// Assume role and create S3 client
async function createS3Client() {
    const sts = new AWS.STS({
        endpoint: 'http://localhost:8333',
        region: 'us-east-1'
    });
    
    const oidcToken = await getOIDCToken();
    const assumeRoleResponse = await sts.assumeRoleWithWebIdentity({
        RoleArn: 'data-scientist',
        RoleSessionName: 'nodejs-session',
        WebIdentityToken: oidcToken
    }).promise();
    
    return new AWS.S3({
        endpoint: 'http://localhost:8333',
        accessKeyId: assumeRoleResponse.Credentials.AccessKeyId,
        secretAccessKey: assumeRoleResponse.Credentials.SecretAccessKey,
        sessionToken: assumeRoleResponse.Credentials.SessionToken,
        s3ForcePathStyle: true
    });
}

// Usage
createS3Client().then(async (s3) => {
    const buckets = await s3.listBuckets().promise();
    console.log('Available buckets:', buckets.Buckets.map(b => b.Name));
});
```

## Troubleshooting

### Common Issues

#### Token Validation Errors

**Error**: `invalid audience claim`
```json
// Solution: Check audience claim in token
{
  "config": {
    "clientId": "correct-client-id-from-token-aud-claim"
  }
}
```

**Error**: `invalid issuer claim`  
```json
// Solution: Verify issuer URL matches exactly
{
  "config": {
    "issuer": "https://accounts.google.com",  // No trailing slash
    "issuer": "https://your-provider.com/issuer"  // Provider-specific issuer URL
  }
}
```

**Error**: `failed to fetch JWKS`
```bash
# Solution: Check network connectivity
curl https://www.googleapis.com/oauth2/v3/certs

# Check firewall rules and DNS resolution  
nslookup accounts.google.com
```

#### Role Mapping Issues

**Problem**: User gets default role instead of expected role
```json
// Debug: Check exact claim values in JWT token
// Decode token at jwt.io and verify claim names/values
{
  "roleMapping": {
    "rules": [
      {
        "claim": "groups",  // Make sure this matches token claim exactly
        "value": "s3-users",  // Case sensitive!
        "role": "s3-user"
      }
    ]
  }
}
```

**Problem**: User has no access (guest role)
```json
// Solution: Add catch-all rule or default role  
{
  "roleMapping": {
    "defaultRole": "basic-user",  // Instead of guest
    "rules": [
      {
        "claim": "email",
        "value": "*@company.com",  // Broad wildcard rule
        "role": "company-employee"
      }
    ]
  }
}
```

### Debugging Commands

#### Validate OIDC Configuration
```bash
# Check provider discovery endpoint
curl https://accounts.google.com/.well-known/openid-configuration

# Check JWKS endpoint  
curl https://www.googleapis.com/oauth2/v3/certs

# Test token validation manually
curl -X POST http://localhost:8333/sts/validate-token \
  -H "Content-Type: application/json" \
  -d '{"sessionToken": "YOUR_JWT_TOKEN_HERE"}'
```

#### Decode JWT Tokens
```bash
# Extract token parts (header.payload.signature)
echo "YOUR_JWT_TOKEN" | cut -d. -f2 | base64 -d | jq .

# Or use online tools like jwt.io (for non-sensitive tokens)
```

#### Check SeaweedFS Logs
```bash
# Enable debug logging for OIDC 
weed s3 -filer=localhost:8888 -iam.config=config.json -v=3

# Watch for authentication events
tail -f /var/log/seaweedfs/s3.log | grep -i oidc
```

### Performance Optimization

#### JWKS Caching
```json
{
  "config": {
    "caching": {
      "jwksCache": {
        "enabled": true,
        "ttl": "1h",          // Cache JWKS for 1 hour
        "refreshInterval": "30m",  // Refresh every 30 minutes  
        "maxSize": 10         // Cache up to 10 different JWKS
      }
    }
  }
}
```

#### Connection Pooling
```json
{
  "config": {
    "httpClient": {
      "timeout": "10s",
      "maxIdleConns": 100,
      "maxConnsPerHost": 10,
      "idleConnTimeout": "90s"
    }
  }
}
```

## Security Best Practices

### Provider Configuration
1. **Use HTTPS Only**: Always use `https://` URLs for all endpoints
2. **Validate Certificates**: Ensure proper SSL/TLS certificate validation
3. **Secure Client Credentials**: Store client secrets securely
4. **Scope Permissions**: Request only necessary OIDC scopes

### Token Handling  
1. **Short Token Lifetimes**: Use reasonable expiration times (1-8 hours)
2. **Secure Storage**: Never log or store JWT tokens in plain text
3. **Token Rotation**: Implement token refresh mechanisms
4. **Validate All Claims**: Don't rely on client-side validation only

### Network Security
1. **Firewall Rules**: Restrict access to OIDC endpoints
2. **Rate Limiting**: Implement rate limiting for authentication endpoints  
3. **Monitoring**: Monitor for unusual authentication patterns
4. **Audit Logging**: Log all authentication events

### Role-Based Access Control
1. **Principle of Least Privilege**: Grant minimum necessary permissions
2. **Regular Access Reviews**: Periodically review and update role mappings
3. **Separation of Duties**: Use different roles for different functions
4. **Emergency Access**: Maintain emergency access procedures

## Advanced Configuration

### Multi-Provider Setup
```json
{
  "providers": [
    {
      "name": "google-employees",
      "type": "oidc",
      "enabled": true,
      "config": {
        "issuer": "https://accounts.google.com",
        "clientId": "employee-client-id.googleusercontent.com"
      }
    },
    {
      "name": "azure-contractors", 
      "type": "oidc",
      "enabled": true,
      "config": {
        "issuer": "https://sts.windows.net/contractor-tenant-id/",
        "clientId": "contractor-client-id"
      }
    }
  ]
}
```

### Environment-Specific Configuration
```json
{
  "providers": [
    {
      "name": "dev-oidc",
      "type": "oidc", 
      "enabled": "${ENVIRONMENT}" == "development",
      "config": {
        "issuer": "https://dev-sso.company.com"
      }
    },
    {
      "name": "prod-oidc",
      "type": "oidc",
      "enabled": "${ENVIRONMENT}" == "production", 
      "config": {
        "issuer": "https://sso.company.com"
      }
    }
  ]
}
```

## Related Documentation

- **[[Advanced IAM System]]**: Main IAM system overview
- **[[STS Security Token Service]]**: STS API and token management  
- **[[S3 Credentials]]**: Traditional credential management
- **[[Security Configuration]]**: General security settings
- **[[Security Overview]]**: SeaweedFS security architecture
