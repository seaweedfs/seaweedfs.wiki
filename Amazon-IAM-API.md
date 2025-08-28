# Amazon IAM API

SeaweedFS provides comprehensive AWS IAM API compatibility through two approaches:

1. **Advanced IAM System** (Recommended): Full-featured IAM with OIDC, LDAP, STS, and advanced policies
2. **Legacy IAM Command** (Basic): Simple IAM API bridge for basic operations

## Advanced IAM System (Recommended)

The Advanced IAM System provides enterprise-grade identity and access management with:

- **Multi-Provider Authentication**: OIDC, LDAP, and traditional credentials
- **AWS STS Compatibility**: Full Security Token Service implementation  
- **Fine-Grained Policies**: Bucket, object, and action-level permissions
- **Role-Based Access Control**: Dynamic role mapping and assume role operations
- **Distributed Configuration**: Shared configuration across multiple S3 gateway instances

### Quick Start with Advanced IAM

```bash
# Create advanced IAM configuration
cat > iam-config.json << 'EOF'
{
  "providers": [
    {
      "name": "google-oidc",
      "type": "oidc",
      "enabled": true,
      "config": {
        "issuer": "https://accounts.google.com",
        "clientId": "your-client-id.googleusercontent.com"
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
    }
  ],
  "sts": {
    "issuer": "https://sts.mycompany.com",
    "signingKey": "your-256-bit-signing-key"
  }
}
EOF

# Start S3 server with advanced IAM
weed s3 -filer=localhost:8888 -iam.config=iam-config.json
```

### AWS STS API Support

The Advanced IAM System provides full AWS STS compatibility:

```bash
# Assume role with OIDC token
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

For complete documentation, see:
- **[[Advanced IAM System]]**: Main IAM system overview
- **[[OIDC Integration]]**: OIDC provider configuration
- **[[STS Security Token Service]]**: STS API reference

## Legacy IAM Command (Basic)

For simple use cases, a separate `weed iam` command provides basic AWS IAM API compatibility.

### How it works
`weed iam` starts a stateless gateway server to bridge the Amazon IAM API to SeaweedFS Filer.

### Supported APIs (POST actions only)

```
* CreateAccessKey
* ListAccessKeys  
* DeleteAccessKey
* CreateUser
* ListUsers
* GetUser
* UpdateUser
* DeleteUser
* CreatePolicy
* PutUserPolicy
* GetUserPolicy
* DeleteUserPolicy
```

### Authentication

By default, the access key and secret key to access `weed iam` is not authenticated. To enable credential-based access, create admin credentials:

```bash
echo 's3.configure -access_key some_access_key1 -secret_key some_secret_key1 -user iam -actions Admin -apply' | weed shell
```

### Usage Example

```bash
# Start IAM service
weed iam -filer=localhost:8888

# Create user via AWS CLI
aws iam create-user --user-name testuser --endpoint-url=http://localhost:8333

# Create access key
aws iam create-access-key --user-name testuser --endpoint-url=http://localhost:8333
```

## Migration Path

### From Legacy IAM to Advanced IAM

1. **Assessment**: Review current IAM usage and requirements
2. **Configuration**: Create Advanced IAM configuration file
3. **Testing**: Test new configuration in staging environment  
4. **Migration**: Switch S3 servers to use Advanced IAM configuration
5. **Cleanup**: Remove legacy IAM service once migration is complete

### Benefits of Migration

- **Enhanced Security**: OIDC/LDAP integration, JWT tokens, fine-grained policies
- **Better Scalability**: Stateless design, distributed configuration
- **AWS Compatibility**: Full STS API support, better SDK integration
- **Enterprise Features**: SSO, role-based access, conditional policies

## API Compatibility

### Advanced IAM System APIs

- **STS APIs**: `AssumeRoleWithWebIdentity`, `AssumeRoleWithCredentials`, `ValidateToken`
- **IAM Management**: Role and policy management via configuration
- **Health & Monitoring**: Service health checks, metrics, audit logging

### Legacy IAM Command APIs

- **Basic IAM APIs**: User and access key management
- **Policy APIs**: Simple user policy operations
- **No STS Support**: No temporary credentials or role assumption

## Best Practices

1. **Use Advanced IAM for New Deployments**: Better security and features
2. **Migrate Legacy Systems**: Plan migration to Advanced IAM System  
3. **Enable Audit Logging**: Monitor all IAM operations
4. **Regular Access Reviews**: Periodically review roles and permissions
5. **Secure Configuration**: Protect IAM configuration files and signing keys

## Related Documentation

- **[[Advanced IAM System]]**: Complete advanced IAM documentation
- **[[S3 Credentials]]**: S3 authentication methods
- **[[OIDC Integration]]**: OIDC provider setup
- **[[STS Security Token Service]]**: STS API and token management
- **[[Security Configuration]]**: General security settings