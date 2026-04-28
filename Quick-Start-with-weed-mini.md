# Quick Start with `weed mini`

> **Note**: The `weed mini` command is designed for learning, development, and testing only. It may not guarantee backward compatibility between versions. For production deployments, use the [Multi-Component Setup](Getting-Started.md#multi-component-setup-for-production-and-advanced-users).

## Overview

`weed mini` is an all-in-one SeaweedFS command designed specifically for S3 beginners, small deployments, and development environments. It starts all essential SeaweedFS components in a single process with optimized defaults. If there are enough disk space, `weed mini` should be trouble-free in most cases.

**Perfect for:**
- Learning SeaweedFS and S3-compatible storage
- Development and testing
- Prototyping
- Small deployments with minimal configuration

## Features

The `weed mini` command starts:
- **Master Server** - Cluster coordination
- **Volume Server** - Data storage
- **Filer** - Hierarchical file system interface
- **S3 Gateway** - S3-compatible API endpoint
- **WebDAV Gateway** - WebDAV file access
- **Admin UI** - Web-based management console
- **Maintenance Worker** - Background tasks (vacuuming, erasure coding, balancing)

All components run in a single process with optimized settings:
- Auto-configured volume size limit (suitable for most use cases)
- Auto-scaling volumes based on available disk space
- Single master mode (no cluster coordination overhead)
- 1-second pre-stop time (faster startup/shutdown)
- Embedded IAM for S3 credential management

## Quick Start

### Basic Usage

```bash
weed mini -dir=/data
```

This starts all services with the default configuration:
- Master UI: http://localhost:9333
- Filer UI: http://localhost:8888
- S3 Endpoint: http://localhost:8333
- WebDAV: http://localhost:7333
- Admin UI: http://localhost:23646
- Volume Server: http://localhost:9340

### Custom Data Directory

```bash
weed mini -dir=/path/to/data
```

### Custom Port

```bash
weed mini -dir=/data -master.port=9444 -s3.port=8334
```

### S3 with Reverse Proxy

If `weed mini` is behind a reverse proxy (e.g. Nginx, Cloudflare Tunnel), use the `-s3.externalUrl` flag to ensure S3 signature verification works correctly:

```bash
# SeaweedFS reachable externally at https://s3.example.com
weed mini -dir=/data -s3.externalUrl=https://s3.example.com
```

For more configuration details, see the **[[S3 Nginx Proxy]]** page.

## Run with Docker

The `chrislusf/seaweedfs` image runs `weed mini -dir=/data` by default, so no command arguments are required.

### Simple `docker run`

```bash
docker run -d --name weed-mini \
  -p 8333:8333 -p 8888:8888 -p 9333:9333 -p 23646:23646 \
  -e AWS_ACCESS_KEY_ID=admin \
  -e AWS_SECRET_ACCESS_KEY=secret \
  chrislusf/seaweedfs
```

Exposed ports:
- `8333` — S3 endpoint
- `8888` — Filer UI
- `9333` — Master UI
- `23646` — Admin UI

`AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` seed the initial IAM credentials for the `mini` user at startup. Without them the S3 gateway starts in "Allow All" mode (see [Default S3 Access](#default-s3-access)).

### Persisting data across restarts

Mount a named volume (or a host path) at `/data`:

```bash
docker run -d --name weed-mini \
  -p 8333:8333 \
  -v weed-data:/data \
  -e AWS_ACCESS_KEY_ID=admin \
  -e AWS_SECRET_ACCESS_KEY=secret \
  chrislusf/seaweedfs
```

### Create the first bucket

Use the built-in `weed shell` — it talks directly to the master, so there's no AWS CLI to install and no credentials to set up:

```bash
docker exec -i weed-mini weed shell <<< "s3.bucket.create -name my-bucket"
docker exec -i weed-mini weed shell <<< "s3.bucket.list"
```

For an interactive prompt, run `docker exec -it weed-mini weed shell` and type `help` to see all commands (`s3.bucket.create`, `s3.bucket.list`, `s3.bucket.delete`, etc.).

### Use as a GitHub Actions service container

GitHub Actions service containers cannot pass arguments to the image entrypoint, so the default `CMD` is what makes the image work directly under `services:`:

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    services:
      seaweedfs:
        image: chrislusf/seaweedfs
        ports:
          - 8333:8333
        env:
          AWS_ACCESS_KEY_ID: admin
          AWS_SECRET_ACCESS_KEY: secret
    env:
      AWS_ACCESS_KEY_ID: admin
      AWS_SECRET_ACCESS_KEY: secret
      AWS_DEFAULT_REGION: us-east-1
      S3_ENDPOINT: http://localhost:8333
    steps:
      - uses: actions/checkout@v5
      - name: Wait for S3 endpoint
        run: |
          for _ in $(seq 1 60); do
            curl -sfo /dev/null "$S3_ENDPOINT/" && exit 0
            sleep 1
          done
          echo "S3 endpoint did not become ready" >&2
          exit 1
      - name: Create the test bucket
        run: aws --endpoint-url "$S3_ENDPOINT" s3 mb s3://my-bucket
      - run: ./run-tests.sh
```

## S3 Credentials Setup

### Option 1: Environment Variables (Recommended)

Set AWS credentials before starting:

```bash
export AWS_ACCESS_KEY_ID=your-access-key
export AWS_SECRET_ACCESS_KEY=your-secret-key
export S3_ENDPOINT=http://localhost:8333
weed mini -dir=/data
```

The initial IAM config will be created automatically for the `mini` user with these credentials.

### Option 2: Admin UI

1. Start `weed mini`
2. Open http://localhost:23646 in your browser
3. Navigate to the IAM/Credentials section
4. Create new identities with S3 credentials

## Default S3 Access

By default, the SeaweedFS S3 gateway starts in **"Allow All" mode** if no S3 credentials are configured. This is designed for maximum ease of use in development and testing environments, and it applies to all S3 instances, including `weed mini`.

- **No credentials configured**: All S3 operations are allowed without authentication.
- **Credentials added**: As soon as *any* credentials are configured (either initially via flags/env vars or dynamically via the Admin UI/Shell), **authentication is automatically enabled** and all requests will then require valid credentials.

### Enabling Authentication

To enable authentication for `weed mini`, use one of the following methods:

1. **Environment Variables**: Set `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` before starting.

```bash
export AWS_ACCESS_KEY_ID=any
export AWS_SECRET_ACCESS_KEY=any
export S3_ENDPOINT=http://localhost:8333
weed mini -dir=/data
```

2. **Config File**: Use the `-s3.config` flag with a JSON credentials file.

```bash
weed mini -dir=/data -s3.config=s3.config
```

3. **Dynamic Configuration**: Start normally, then add users through the **Admin UI** or **weed shell**. The server will automatically switch from "Allow All" to "Authentication Required" mode.

---

## Using S3 Endpoint

### Unauthenticated Access (Default)

If you haven't configured any credentials, you can use the S3 endpoint with the `--no-sign-request` flag in the AWS CLI:

```bash
# Create a bucket
aws --endpoint-url $S3_ENDPOINT s3 mb s3://my-bucket --no-sign-request

# List contents
aws --endpoint-url $S3_ENDPOINT s3 ls s3://my-bucket/ --no-sign-request
```

### Authenticated Access

If you have configured credentials, you'll need to use your access keys:

```bash
# Using AWS CLI
aws configure
# AWS Access Key ID: <your-access-key>
# AWS Secret Access Key: <your-secret-key>

# Use the local endpoint
aws --endpoint-url $S3_ENDPOINT s3 ls s3://my-bucket/
```

## Web Interfaces

### Admin UI
- **URL**: http://localhost:23646
- **Purpose**: User/credential management, task monitoring, system status
- **No authentication by default** (configurable)

### Filer UI
- **URL**: http://localhost:8888
- **Purpose**: Hierarchical file system browser
- **View and manage files** with directory structure

### Master UI
- **URL**: http://localhost:9333
- **Purpose**: Cluster topology and volume management
- **Monitor volume distribution** across servers

## Common Options

```bash
# Specify data directory
weed mini -dir=/data

# Custom S3 port
weed mini -dir=/data -s3.port=8334

# Custom IAM config file
weed mini -dir=/data -s3.iam.config=/path/to/iam.json
```

## Stopping the Server

```bash
# Press Ctrl+C in the terminal
# All services will gracefully shut down
```

## Next Steps

- Read [S3-API-FAQ.md](S3-API-FAQ.md) for S3-specific questions
- Check [Filer-Commands-and-Operations.md](Filer-Commands-and-Operations.md) for file operations
- See [Admin-UI.md](Admin-UI.md) for admin interface documentation
- Explore [Production-Setup.md](Production-Setup.md) when ready to scale beyond `mini`

## Performance Considerations

The `mini` command is optimized for development and small deployments. For production workloads:

- **Separate components** on different servers (see [Production-Setup.md](Production-Setup.md))
- **Increase volume size limits** based on your needs
- **Use dedicated object storage** for cloud integration
- **Configure replication** for data safety
- **Set up monitoring** and alerting

## Related Documentation

- [Getting-Started.md](Getting-Started.md) - Traditional multi-process setup
- [Production-Setup.md](Production-Setup.md) - Production deployment guidance
- [S3-Credentials.md](S3-Credentials.md) - Detailed credential management
- [Admin-UI.md](Admin-UI.md) - Admin interface documentation
- [Docker-Compose-for-S3.md](Docker-Compose-for-S3.md) - Docker deployment
