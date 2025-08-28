# STS (Security Token Service)

The Security Token Service (STS) in SeaweedFS provides AWS-compatible temporary credential issuance and token validation. It enables secure, time-limited access to S3 resources through industry-standard JWT tokens and assume-role operations.

## Overview

SeaweedFS STS implements core AWS STS APIs with the following features:

- **AWS STS Compatibility**: Drop-in replacement for AWS STS operations
- **Stateless JWT Design**: No server-side session storage required  
- **Multiple Identity Sources**: OIDC and static credentials
- **Role-Based Access Control**: Fine-grained permissions through roles
- **Temporary Credentials**: Time-limited access tokens with automatic expiration
- **Cross-Account Access**: Support for assume role operations across accounts

## Core Concepts

### Tokens and Credentials

#### JWT Session Tokens
- **Format**: RFC 7519 compliant JWT tokens
- **Signing**: HMAC-SHA256 or RSA signatures
- **Claims**: Standard and custom claims for identity and permissions
- **Validation**: Stateless validation without database lookups

#### Temporary Credentials  
- **Access Key ID**: Temporary access key for AWS SDK compatibility
- **Secret Access Key**: Temporary secret key
- **Session Token**: JWT token containing role and permissions
- **Expiration**: Configurable token lifetime (default 1 hour)

### Roles and Policies

#### Roles
Roles define a set of permissions that can be assumed by authenticated users:

```json
{
  "name": "data-scientist",
  "policies": [
    {
      "effect": "Allow",
      "actions": ["s3:GetObject", "s3:PutObject"],  
      "resources": ["arn:aws:s3:::ml-datasets/*"]
    }
  ]
}
```

#### Policies
Policies specify what actions are allowed or denied on which resources:

```json
{
  "effect": "Allow",
  "actions": ["s3:ListBucket", "s3:GetObject"],
  "resources": [
    "arn:aws:s3:::my-bucket",
    "arn:aws:s3:::my-bucket/*"
  ],
  "conditions": {
    "IpAddress": {
      "aws:SourceIp": "203.0.113.0/24"
    }
  }
}
```

## Configuration

### Basic STS Configuration

```json
{
  "sts": {
    "issuer": "https://sts.mycompany.com",
    "signingKey": "your-256-bit-secret-key-for-jwt-signing",
    "defaultTokenDuration": "1h",
    "maxTokenDuration": "12h"
  }
}
```

### Advanced STS Configuration

```json
{
  "sts": {
    "issuer": "https://sts.mycompany.com",
    "signingKey": "your-256-bit-secret-key-for-jwt-signing", 
    "signingAlgorithm": "HS256",
    "defaultTokenDuration": "1h",
    "maxTokenDuration": "12h",
    "minTokenDuration": "15m",
    "allowedClients": ["seaweedfs-web", "seaweedfs-cli", "custom-app"],
    "tokenValidation": {
      "clockSkew": "5m",
      "requireAudience": true,
      "requireSubject": true
    },
    "sessionStore": {
      "type": "memory",
      "cleanupInterval": "10m",
      "maxSessions": 10000
    },
    "endpoints": {
      "assumeRoleWithWebIdentity": "/sts/assume-role-with-web-identity",
      "assumeRoleWithCredentials": "/sts/assume-role-with-credentials", 
      "validateToken": "/sts/validate-token",
      "revokeToken": "/sts/revoke-token"
    }
  }
}
```

### Role Configuration

```json
{
  "roles": [
    {
      "name": "s3-admin",
      "description": "Full S3 administrative access",
      "maxSessionDuration": "4h",
      "policies": [
        {
          "effect": "Allow",
          "actions": ["s3:*"],
          "resources": ["*"]
        }
      ]
    },
    {
      "name": "read-only-user",  
      "description": "Read-only access to specific buckets",
      "maxSessionDuration": "8h",
      "policies": [
        {
          "effect": "Allow",
          "actions": ["s3:GetObject", "s3:ListBucket"],
          "resources": [
            "arn:aws:s3:::public-datasets",
            "arn:aws:s3:::public-datasets/*"
          ]
        }
      ]
    },
    {
      "name": "data-scientist",
      "description": "ML workflow access", 
      "maxSessionDuration": "12h",
      "policies": [
        {
          "effect": "Allow",
          "actions": [
            "s3:GetObject",
            "s3:PutObject", 
            "s3:DeleteObject",
            "s3:ListBucket"
          ],
          "resources": [
            "arn:aws:s3:::ml-datasets",
            "arn:aws:s3:::ml-datasets/*",
            "arn:aws:s3:::ml-models", 
            "arn:aws:s3:::ml-models/*"
          ]
        },
        {
          "effect": "Deny",
          "actions": ["s3:DeleteBucket"],
          "resources": ["*"]
        }
      ]
    }
  ]
}
```

## API Reference

### AssumeRoleWithWebIdentity

Assumes a role using an OIDC identity token.

#### Request
```bash
POST /sts/assume-role-with-web-identity
Content-Type: application/x-amz-json-1.1

{
  "RoleArn": "data-scientist",
  "RoleSessionName": "ml-analysis-session",
  "WebIdentityToken": "eyJhbGciOiJSUzI1NiIsImtpZCI6...",
  "DurationSeconds": 3600
}
```

#### Response  
```json
{
  "Credentials": {
    "AccessKeyId": "ASIAV4EXAMPLE",
    "SecretAccessKey": "wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY",
    "SessionToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9...",
    "Expiration": "2023-08-28T14:30:00Z"
  },
  "AssumedRoleUser": {
    "AssumedRoleId": "AROAV4EXAMPLE:ml-analysis-session",
    "Arn": "arn:aws:sts::123456789012:assumed-role/data-scientist/ml-analysis-session"
  },
  "Provider": {
    "Name": "google-oidc",
    "Type": "oidc"
  }
}
```

### AssumeRoleWithCredentials  

Assumes a role using static credentials (development in progress for LDAP integration).

#### Request
```bash
POST /sts/assume-role-with-credentials
Content-Type: application/x-amz-json-1.1

{
  "RoleArn": "s3-user",
  "RoleSessionName": "user-session", 
  "Username": "static-user",
  "Password": "user-password",
  "Provider": "static-credentials",
  "DurationSeconds": 7200
}
```

#### Response
```json
{
  "Credentials": {
    "AccessKeyId": "ASIAV4EXAMPLE2", 
    "SecretAccessKey": "wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY2",
    "SessionToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9...",
    "Expiration": "2023-08-28T16:30:00Z"
  },
  "AssumedRoleUser": {
    "AssumedRoleId": "AROAV4EXAMPLE2:user-session",
    "Arn": "arn:aws:sts::123456789012:assumed-role/s3-user/user-session"  
  },
  "Provider": {
    "Name": "static-credentials",
    "Type": "static"
  }
}
```

### ValidateToken

Validates a session token and returns user information.

#### Request
```bash
POST /sts/validate-token
Content-Type: application/json

{
  "sessionToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9..."
}
```

#### Response
```json
{
  "valid": true,
  "identity": {
    "userId": "user123",
    "roleArn": "data-scientist", 
    "sessionName": "ml-analysis-session",
    "provider": "google-oidc",
    "issuedAt": "2023-08-28T13:30:00Z",
    "expiresAt": "2023-08-28T14:30:00Z"
  },
  "permissions": [
    "s3:GetObject:ml-datasets/*",
    "s3:PutObject:ml-datasets/*",
    "s3:ListBucket:ml-datasets"
  ]
}
```

### RevokeToken

Revokes a session token before its natural expiration.

#### Request  
```bash
POST /sts/revoke-token
Content-Type: application/json

{
  "sessionToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9..."
}
```

#### Response
```json
{
  "revoked": true,
  "message": "Token successfully revoked"
}
```

## Usage Examples

### Command Line Interface

#### Using AWS CLI
```bash
# Assume role with OIDC token
export OIDC_TOKEN=$(gcloud auth print-identity-token)

CREDENTIALS=$(aws sts assume-role-with-web-identity \
  --endpoint-url=http://localhost:8333 \
  --role-arn=data-scientist \
  --role-session-name=analysis-session \
  --web-identity-token=$OIDC_TOKEN \
  --duration-seconds=7200 \
  --output=json)

# Extract credentials
export AWS_ACCESS_KEY_ID=$(echo $CREDENTIALS | jq -r '.Credentials.AccessKeyId')
export AWS_SECRET_ACCESS_KEY=$(echo $CREDENTIALS | jq -r '.Credentials.SecretAccessKey')  
export AWS_SESSION_TOKEN=$(echo $CREDENTIALS | jq -r '.Credentials.SessionToken')

# Use S3 with temporary credentials
aws s3 ls s3://ml-datasets/ --endpoint-url=http://localhost:8333
```

#### Direct API Calls
```bash
# Assume role with web identity
curl -X POST http://localhost:8333/sts/assume-role-with-web-identity \
  -H "Content-Type: application/x-amz-json-1.1" \
  -d '{
    "RoleArn": "data-scientist",
    "RoleSessionName": "api-session", 
    "WebIdentityToken": "'$OIDC_TOKEN'",
    "DurationSeconds": 3600
  }'

# Validate token
curl -X POST http://localhost:8333/sts/validate-token \
  -H "Content-Type: application/json" \
  -d '{"sessionToken": "your-jwt-token-here"}'
```

### Programming Examples

#### Python with boto3
```python
import boto3
import json

# Create STS client
sts_client = boto3.client(
    'sts',
    endpoint_url='http://localhost:8333',
    region_name='us-east-1'
)

# Assume role with OIDC token
def assume_role_with_oidc(oidc_token, role_name, session_name):
    response = sts_client.assume_role_with_web_identity(
        RoleArn=role_name,
        RoleSessionName=session_name,
        WebIdentityToken=oidc_token,
        DurationSeconds=3600
    )
    
    return {
        'AccessKeyId': response['Credentials']['AccessKeyId'],
        'SecretAccessKey': response['Credentials']['SecretAccessKey'],
        'SessionToken': response['Credentials']['SessionToken'],
        'Expiration': response['Credentials']['Expiration']
    }

# Create S3 client with temporary credentials
def create_s3_client(credentials):
    return boto3.client(
        's3',
        endpoint_url='http://localhost:8333',
        aws_access_key_id=credentials['AccessKeyId'],
        aws_secret_access_key=credentials['SecretAccessKey'],
        aws_session_token=credentials['SessionToken']
    )

# Usage
oidc_token = get_oidc_token_from_provider()  # Your implementation
creds = assume_role_with_oidc(oidc_token, 'data-scientist', 'python-session')
s3_client = create_s3_client(creds)

# Perform S3 operations  
buckets = s3_client.list_buckets()
print(f"Available buckets: {[b['Name'] for b in buckets['Buckets']]}")
```

#### JavaScript/Node.js
```javascript
const AWS = require('aws-sdk');

// Create STS client
const sts = new AWS.STS({
    endpoint: 'http://localhost:8333',
    region: 'us-east-1'
});

// Assume role function
async function assumeRoleWithOIDC(oidcToken, roleName, sessionName) {
    const params = {
        RoleArn: roleName,
        RoleSessionName: sessionName,
        WebIdentityToken: oidcToken,
        DurationSeconds: 3600
    };
    
    const response = await sts.assumeRoleWithWebIdentity(params).promise();
    return response.Credentials;
}

// Create S3 client with temporary credentials
function createS3Client(credentials) {
    return new AWS.S3({
        endpoint: 'http://localhost:8333',
        accessKeyId: credentials.AccessKeyId,
        secretAccessKey: credentials.SecretAccessKey,
        sessionToken: credentials.SessionToken,
        s3ForcePathStyle: true
    });
}

// Usage example
async function main() {
    const oidcToken = await getOIDCTokenFromProvider(); // Your implementation
    const credentials = await assumeRoleWithOIDC(oidcToken, 'data-scientist', 'nodejs-session');
    const s3 = createS3Client(credentials);
    
    const buckets = await s3.listBuckets().promise();
    console.log('Available buckets:', buckets.Buckets.map(b => b.Name));
}

main().catch(console.error);
```

#### Go Example
```go
package main

import (
    "context"
    "fmt"
    "time"
    
    "github.com/aws/aws-sdk-go-v2/aws"
    "github.com/aws/aws-sdk-go-v2/config"
    "github.com/aws/aws-sdk-go-v2/service/s3"
    "github.com/aws/aws-sdk-go-v2/service/sts"
    "github.com/aws/aws-sdk-go-v2/credentials"
)

func main() {
    ctx := context.Background()
    
    // Create STS client
    cfg, err := config.LoadDefaultConfig(ctx,
        config.WithEndpointResolverWithOptions(aws.EndpointResolverWithOptionsFunc(
            func(service, region string, options ...interface{}) (aws.Endpoint, error) {
                if service == sts.ServiceID {
                    return aws.Endpoint{URL: "http://localhost:8333"}, nil
                }
                return aws.Endpoint{}, fmt.Errorf("unknown endpoint requested")
            }),
        ),
    )
    if err != nil {
        panic(err)
    }
    
    stsClient := sts.NewFromConfig(cfg)
    
    // Assume role with OIDC token
    oidcToken := getOIDCTokenFromProvider() // Your implementation
    assumeRoleResp, err := stsClient.AssumeRoleWithWebIdentity(ctx, &sts.AssumeRoleWithWebIdentityInput{
        RoleArn:          aws.String("data-scientist"),
        RoleSessionName:  aws.String("go-session"),
        WebIdentityToken: aws.String(oidcToken),
        DurationSeconds:  aws.Int32(3600),
    })
    if err != nil {
        panic(err)
    }
    
    // Create S3 client with temporary credentials
    s3Cfg, err := config.LoadDefaultConfig(ctx,
        config.WithCredentialsProvider(credentials.NewStaticCredentialsProvider(
            *assumeRoleResp.Credentials.AccessKeyId,
            *assumeRoleResp.Credentials.SecretAccessKey,
            *assumeRoleResp.Credentials.SessionToken,
        )),
        config.WithEndpointResolverWithOptions(aws.EndpointResolverWithOptionsFunc(
            func(service, region string, options ...interface{}) (aws.Endpoint, error) {
                if service == s3.ServiceID {
                    return aws.Endpoint{URL: "http://localhost:8333"}, nil
                }
                return aws.Endpoint{}, fmt.Errorf("unknown endpoint requested")
            }),
        ),
    )
    if err != nil {
        panic(err)
    }
    
    s3Client := s3.NewFromConfig(s3Cfg, func(o *s3.Options) {
        o.UsePathStyle = true
    })
    
    // List buckets
    listBucketsResp, err := s3Client.ListBuckets(ctx, &s3.ListBucketsInput{})
    if err != nil {
        panic(err)
    }
    
    fmt.Println("Available buckets:")
    for _, bucket := range listBucketsResp.Buckets {
        fmt.Printf("- %s\n", *bucket.Name)
    }
}
```

## Token Structure

### JWT Claims

SeaweedFS STS tokens contain the following claims:

#### Standard Claims
- **`iss` (Issuer)**: STS service issuer URL
- **`sub` (Subject)**: User identifier from identity provider
- **`aud` (Audience)**: Intended token recipients
- **`exp` (Expiration)**: Token expiration timestamp
- **`iat` (Issued At)**: Token issuance timestamp
- **`nbf` (Not Before)**: Token validity start time

#### Custom Claims
- **`role` (Role)**: Assumed role name
- **`snam` (Session Name)**: Role session name
- **`pid` (Provider ID)**: Identity provider name
- **`ptype` (Provider Type)**: Provider type (oidc/ldap)
- **`perms` (Permissions)**: Granted permissions array

#### Example JWT Payload
```json
{
  "iss": "https://sts.mycompany.com",
  "sub": "user123@company.com",
  "aud": ["seaweedfs-s3"],
  "exp": 1692366600,
  "iat": 1692363000,
  "nbf": 1692363000,
  "role": "data-scientist",
  "snam": "analysis-session",
  "pid": "google-oidc",
  "ptype": "oidc",
  "perms": [
    "s3:GetObject:ml-datasets/*",
    "s3:PutObject:ml-datasets/*", 
    "s3:ListBucket:ml-datasets"
  ]
}
```

### Token Validation Process

1. **Extract Token**: Parse JWT from Authorization header or request
2. **Verify Signature**: Validate token signature using configured signing key
3. **Check Expiration**: Ensure token is not expired
4. **Validate Issuer**: Confirm issuer matches STS configuration
5. **Check Audience**: Verify audience claim contains expected values
6. **Extract Claims**: Parse role, permissions, and user information
7. **Apply Permissions**: Use token claims for authorization decisions

## Advanced Features

### Token Refresh

```bash
# Refresh token before expiration
REFRESH_RESPONSE=$(curl -X POST http://localhost:8333/sts/refresh-token \
  -H "Content-Type: application/json" \
  -d '{"sessionToken": "'$CURRENT_TOKEN'", "durationSeconds": 3600}')

# Extract new token
NEW_TOKEN=$(echo $REFRESH_RESPONSE | jq -r '.sessionToken')
```

### Cross-Account Access

```json
{
  "roles": [
    {
      "name": "cross-account-role",
      "trustedAccounts": ["123456789012", "987654321098"],
      "policies": [
        {
          "effect": "Allow",
          "actions": ["s3:GetObject"],
          "resources": ["arn:aws:s3:::shared-bucket/*"]
        }
      ]
    }
  ]
}
```

### Conditional Policies  

```json
{
  "policies": [
    {
      "effect": "Allow",
      "actions": ["s3:GetObject"],
      "resources": ["arn:aws:s3:::secure-bucket/*"],
      "conditions": {
        "IpAddress": {
          "aws:SourceIp": ["203.0.113.0/24", "203.0.114.0/24"]
        },
        "StringEquals": {
          "s3:x-amz-server-side-encryption": "AES256"
        },
        "DateGreaterThan": {
          "aws:CurrentTime": "2023-01-01T00:00:00Z"
        }
      }
    }
  ]
}
```

### Multi-Factor Authentication

```json
{
  "sts": {
    "mfaRequired": true,
    "mfaMaxAge": 300,
    "mfaTrustDuration": "12h"
  }
}
```

## Monitoring and Troubleshooting  

### Health Checks

```bash
# Check STS service health
curl http://localhost:8333/sts/health

# Verify token signing configuration  
curl http://localhost:8333/sts/config
```

### Metrics and Logging

#### Prometheus Metrics
```
# Token issuance metrics
sts_tokens_issued_total{role="data-scientist"} 150
sts_token_validation_duration_seconds{quantile="0.95"} 0.012

# Provider metrics  
sts_provider_requests_total{provider="google-oidc", status="success"} 890
sts_role_assumption_total{role="s3-admin"} 45
```

#### Log Examples
```
INFO  [STS] Token issued for user=user123@company.com role=data-scientist session=ml-session duration=1h
WARN  [STS] Token validation failed: token expired (exp=1692363000, now=1692366700)
ERROR [STS] Provider google-oidc authentication failed: invalid token signature
```

### Common Issues

#### Token Validation Errors

**Error**: `Token signature verification failed`
```bash
# Check signing key configuration
# Ensure signingKey is properly configured and matches across all instances
```

**Error**: `Token expired`
```bash
# Check token expiration and clock synchronization  
date
# Adjust token duration if needed
```

**Error**: `Invalid audience claim`
```bash
# Verify audience configuration matches client expectations
curl -X POST http://localhost:8333/sts/validate-token -d '{"sessionToken": "..."}' | jq .
```

#### Role and Permission Issues

**Error**: `Access denied for action s3:GetObject`
```json
// Check role policies include required permissions
{
  "policies": [
    {
      "effect": "Allow", 
      "actions": ["s3:GetObject"],  // Ensure this action is included
      "resources": ["arn:aws:s3:::bucket/*"]  // Ensure resource matches
    }
  ]
}
```

**Error**: `Role not found: data-scientist`
```json
// Verify role exists in configuration
{
  "roles": [
    {
      "name": "data-scientist",  // Must match role name in assume-role request
      "policies": [...]
    }
  ]
}
```

### Performance Tuning

#### Token Caching
```json
{
  "sts": {
    "caching": {
      "enabled": true,
      "tokenCache": {
        "size": 10000,
        "ttl": "5m"
      },
      "providerCache": {
        "size": 100,
        "ttl": "1h" 
      }
    }
  }
}
```

#### Connection Pooling
```json
{
  "sts": {
    "httpClient": {
      "maxIdleConns": 100,
      "maxConnsPerHost": 10,
      "idleConnTimeout": "90s",
      "timeout": "30s"
    }
  }
}
```

## Security Best Practices

### Key Management
1. **Strong Signing Keys**: Use cryptographically strong signing keys (256+ bits)
2. **Key Rotation**: Regularly rotate signing keys with proper transition periods
3. **Secure Storage**: Store signing keys in secure key management systems
4. **Key Distribution**: Ensure consistent key distribution across instances

### Token Security
1. **Short Lifetimes**: Use reasonable token expiration times (1-8 hours)
2. **Secure Transmission**: Always use HTTPS for token exchange
3. **No Logging**: Never log complete tokens in plain text
4. **Token Cleanup**: Implement token revocation and cleanup mechanisms

### Access Control
1. **Least Privilege**: Grant minimum necessary permissions 
2. **Regular Audits**: Review roles and permissions regularly
3. **Conditional Policies**: Use conditions to restrict access further
4. **Emergency Procedures**: Maintain break-glass access procedures

### Monitoring and Auditing
1. **Comprehensive Logging**: Log all authentication and authorization events
2. **Real-time Monitoring**: Monitor for unusual patterns and failures
3. **Alerting**: Set up alerts for security-relevant events
4. **Audit Trails**: Maintain comprehensive audit trails for compliance

## Migration and Integration

### From AWS STS
SeaweedFS STS is designed to be a drop-in replacement for AWS STS:

1. **API Compatibility**: Same API endpoints and response formats
2. **SDK Support**: Works with existing AWS SDKs and tools
3. **Configuration Migration**: Roles and policies can be migrated with minimal changes
4. **Mixed Environments**: Can be used alongside AWS STS for hybrid deployments

### Integration Patterns

#### API Gateway Pattern
```
Client -> API Gateway -> SeaweedFS STS -> S3 Gateway -> SeaweedFS
```

#### Direct Integration Pattern  
```
Client -> SeaweedFS STS -> S3 Gateway -> SeaweedFS
```

#### Sidecar Pattern
```
Application -> STS Sidecar -> S3 Gateway -> SeaweedFS
```

## Related Documentation

- **[[Advanced IAM System]]**: Main IAM system overview  
- **[[OIDC Integration]]**: OIDC provider setup and configuration
- **[[S3 Credentials]]**: Traditional credential management
- **[[Security Configuration]]**: General security settings
- **[[Security Overview]]**: SeaweedFS security architecture
