

For an overview of SeaweedFS security architecture and communication layers, see [[Security-Overview]].
For FIPS 140-3 compliance information, see [[Cryptography-and-FIPS-Compliance]].

The first step is generating `security.toml` file via `weed scaffold -config=security`:

```
$ weed scaffold -config=security

# Put this file to one of the location, with descending priority
#    ./security.toml
#    $HOME/.seaweedfs/security.toml
#    /etc/seaweedfs/security.toml
# this file is read by master, volume server, and filer

# comma separated origins allowed to make requests to the filer and s3 gateway.
# enter in this format: https://domain.com, or http://localhost:port
[cors.allowed_origins]
values = "*"

# this jwt signing key is read by master and volume server, and it is used for write operations:
# - the Master server generates the JWT, which can be used to write a certain file on a volume server
# - the Volume server validates the JWT on writing
# the jwt defaults to expire after 10 seconds.
[jwt.signing]
key = ""
expires_after_seconds = 10           # seconds

# by default, if the signing key above is set, the Volume UI over HTTP is disabled.
# by setting ui.access to true, you can re-enable the Volume UI. Despite
# some information leakage (as the UI is not authenticated), this should not
# pose a security risk.
[access]
ui = false

# by default the filer UI is enabled. This can be a security risk if the filer is exposed to the public
# and the JWT for reads is not set. If you don't want the public to have access to the objects in your
# storage, and you haven't set the JWT for reads it is wise to disable access to directory metadata.
# This disables access to the Filer UI, and will no longer return directory metadata in GET requests.
[filer.expose_directory_metadata]
enabled = true

# this jwt signing key is used for read operations on volume servers:
# - the Master server generates the JWT, which can be used to read a certain file on a volume server
# - every process that reads chunks straight from volume servers generates its
#   own: filer, s3, mount, webdav, sftp, filer.sync, filer.backup, workers,
#   admin and weed shell. Without the key, their reads fail with "wrong jwt".
# - the Volume server validates the JWT on reading
[jwt.signing.read]
key = ""
expires_after_seconds = 10           # seconds


# If this JWT key is configured, Filer only accepts writes over HTTP if they are signed with this JWT:
# - f.e. the S3 API Shim generates the JWT
# - the Filer server validates the JWT on writing
# the jwt defaults to expire after 10 seconds.
#
# NOTE: This key is ALSO used as a fallback signing key for S3 STS if s3.iam.config does not specify a signingKey.
[jwt.filer_signing]
key = ""
expires_after_seconds = 10           # seconds

# If this JWT key is configured, Filer only accepts reads over HTTP if they are signed with this JWT:
# - f.e. the S3 API Shim generates the JWT
# - the Filer server validates the JWT on writing
# the jwt defaults to expire after 10 seconds.
[jwt.filer_signing.read]
key = ""
expires_after_seconds = 10           # seconds

# gRPC mTLS configuration
# All gRPC TLS authentications are mutual (mTLS)
# The values for ca, cert, and key are paths to the certificate/key files
# The host name is not checked, only that the peer certificate chains up to the
# ca below, so the certificate files can be shared. Restrict who may connect with
# allowed_wildcard_domain here or allowed_commonNames per component.
# ca accepts a PEM bundle, so peers issued by different CAs can be trusted at once.
[grpc]
ca = ""
# Set wildcard domain for enable TLS authentication by common names
allowed_wildcard_domain = "" # .mycompany.com
# Client certificate common names that every mTLS gRPC server accepts for the
# standard grpc.health.v1.Health service only. Give a monitoring probe a
# CA-signed client certificate with one of these names, e.g. blackbox_exporter's
# grpc prober, or grpc_health_probe with -tls-client-cert run as a Kubernetes
# exec probe (the built-in Kubernetes grpc probe cannot present a client
# certificate). The probe can check that the port serves and that the server
# certificate is valid, but any other RPC is refused with PermissionDenied. The
# names need no place in allowed_commonNames, and a name listed here stays
# confined even if it is.
health_check_commonNames = ""   # comma-separated, e.g. "blackbox-exporter"

# Volume server gRPC options (server-side)
# Enables mTLS for incoming gRPC connections to volume server
[grpc.volume]
cert = ""
key = ""
allowed_commonNames = ""    # comma-separated SSL certificate common names

# Master server gRPC options (server-side)
# Enables mTLS for incoming gRPC connections to master server
[grpc.master]
cert = ""
key = ""
allowed_commonNames = ""    # comma-separated SSL certificate common names

# Filer server gRPC options (server-side)
# Enables mTLS for incoming gRPC connections to filer server
[grpc.filer]
cert = ""
key = ""
allowed_commonNames = ""    # comma-separated SSL certificate common names
# Server components also dial their peers, reusing cert/key above by default.
# If your CA issues serverAuth-only certificates, set a separate pair for the
# outgoing direction. Available in every [grpc.<component>] section.
client_cert = ""
client_key = ""

# S3 server gRPC options (server-side)
# Enables mTLS for incoming gRPC connections to S3 server
[grpc.s3]
cert = ""
key = ""
allowed_commonNames = ""    # comma-separated SSL certificate common names

[grpc.msg_broker]
cert = ""
key = ""
allowed_commonNames = ""    # comma-separated SSL certificate common names

[grpc.msg_agent]
cert = ""
key = ""
allowed_commonNames = ""    # comma-separated SSL certificate common names

# gRPC client configuration for outgoing gRPC connections
# Used by clients (S3, mount, backup, benchmark, filer.copy, filer.replicate, upload, etc.)
# when connecting to any gRPC server (master, volume, filer)
# filer.sync can load a separate file per cluster with -a.security / -b.security, see
# https://github.com/seaweedfs/seaweedfs/wiki/Filer-Active-Active-cross-cluster-continuous-synchronization#cross-cluster-tls
[grpc.client]
cert = ""
key = ""

# HTTPS client configuration for outgoing HTTP connections
# Used by S3, mount, filer.copy, backup, and other clients when communicating with master/volume/filer
# Set enabled=true to use HTTPS instead of HTTP for data operations (separate from gRPC)
# If [https.filer] or [https.volume] are enabled on servers, clients must have [https.client] enabled=true
[https.client]
enabled = false  # Set to true to enable HTTPS for all outgoing HTTP client connections
cert = ""        # Client certificate for mTLS (optional if server doesn't require client cert)
key = ""         # Client key for mTLS (optional if server doesn't require client cert)
ca = ""          # CA certificate to verify server certificates (required when enabled=true)

# Volume server HTTPS options (server-side)
# Enables HTTPS for incoming HTTP connections to volume server
[https.volume]
cert = ""
key = ""
ca = ""

# Master server HTTPS options (server-side)
# Enables HTTPS for incoming HTTP connections to master server (web UI, HTTP API)
[https.master]
cert = ""
key = ""
ca = ""

# Filer server HTTPS options (server-side)
# Enables HTTPS for incoming HTTP connections to filer server (web UI, HTTP API)
[https.filer]
cert = ""
key = ""
ca = ""
# disable_tls_verify_client_cert = true|false (default: false)

# Trusted reverse proxies allowed to set X-Forwarded-For / X-Real-Ip for
# aws:SourceIp condition evaluation in S3 bucket and IAM policies. When the
# direct TCP peer is in this list, forwarded headers are honored; otherwise
# the direct peer address is used (matching AWS S3 semantics). Leave empty to
# always use the direct peer, which is the safe default.
# Can also be set via env var: WEED_S3_TRUSTED_PROXIES_WHITE_LIST
[s3.trusted_proxies]
white_list = ""  # comma separated; bare IPs or CIDRs, e.g. "10.10.10.0/24"

# white list. It's checking request ip address.
[guard]
white_list = ""
```

## gRPC health checks (From 4.56)

Every gRPC port (master, volume server in Go and Rust, filer, S3, message queue broker and agent, admin worker server, mount) answers the standard `grpc.health.v1.Health` service, so generic probes can check it without a SeaweedFS client:

* `Check` with an empty service name answers `SERVING` once the server accepts RPCs.
* `Check` with a service name, e.g. `master_pb.Seaweed`, `volume_server_pb.VolumeServer` or `filer_pb.SeaweedFiler`, answers `SERVING` if that service is registered on the port, and `NOT_FOUND` otherwise.
* `Watch` sends the current status and keeps the stream open until the client leaves or the server shuts down.

Without gRPC mTLS any client can call it, including the built-in Kubernetes `grpc` probe:

```yaml
livenessProbe:
  grpc:
    port: 19333
```

### Health-check-only client certificates

With gRPC mTLS on, a probe has to finish the handshake with a CA-signed client certificate. Putting its name on `allowed_commonNames` would open every RPC on the port to it. Instead, list the probe's certificate common name in `[grpc] health_check_commonNames` (env `WEED_GRPC_HEALTH_CHECK_COMMONNAMES`):

```toml
[grpc]
ca = "/etc/seaweedfs/certs/ca.crt"
health_check_commonNames = "blackbox-exporter"
```

Every component then accepts that certificate in the handshake, even when `allowed_commonNames` or `allowed_wildcard_domain` is set, but refuses any RPC outside `grpc.health.v1.Health` with `PermissionDenied`. The probe still checks the server certificate chain and expiry. A name listed both here and in `allowed_commonNames` stays confined to the health service. Leaving the key empty changes nothing.

blackbox_exporter's `grpc` prober:

```yaml
modules:
  seaweedfs_grpc:
    prober: grpc
    grpc:
      tls: true
      tls_config:
        ca_file: /etc/seaweedfs/certs/ca.crt
        cert_file: /etc/seaweedfs/certs/blackbox-exporter.crt
        key_file: /etc/seaweedfs/certs/blackbox-exporter.key
        server_name: master   # a name on the server certificate
```

The built-in Kubernetes `grpc` probe cannot present a client certificate, so with mTLS run [grpc_health_probe](https://github.com/grpc-ecosystem/grpc-health-probe) as an exec probe. The binary is not in the SeaweedFS image; add it to your image or mount it:

```yaml
livenessProbe:
  exec:
    command:
      - /bin/grpc_health_probe
      - -addr=localhost:19333
      - -tls
      - -tls-ca-cert=/etc/seaweedfs/certs/ca.crt
      - -tls-client-cert=/etc/seaweedfs/certs/blackbox-exporter.crt
      - -tls-client-key=/etc/seaweedfs/certs/blackbox-exporter.key
      - -tls-server-name=master
```

## Filesystem gRPC JWT claims and keys (From 4.56)

The `[jwt.filer_signing]` settings govern bearer tokens for filesystem gRPC calls. A TOML setting can also be supplied as an environment variable by uppercasing its full setting name, replacing `.` with `_`, and prefixing it with `WEED_`.

### Scope claims and keep-only rules (From 4.56)

Scoped filesystem gRPC tokens can carry these claims:

* `allowed_prefixes` grants read and write access below the listed clean, absolute filer paths.
* `read_prefixes` grants read access below the listed paths; it does not grant writes.
* `allowed_methods` restricts the filesystem gRPC method names the token may call. Path grants and the methods available to scoped callers still apply   when this claim is absent.

For example, a token can combine path and method restrictions:

```json
{
  "jti": "mount-session-123",
  "exp": 1893456000,
  "allowed_prefixes": ["/tenant-a"],
  "read_prefixes": ["/shared/docs"],
  "allowed_methods": ["LookupDirectoryEntry", "ListEntries"]
}
```

`jti` and `exp` are required for a scoped filesystem gRPC token. A token missing either claim is refused. Scoped writes use keep-only rules: stored chunks retained by the request must remain the stored data, and a new chunk ID requires an assignment proof bound to the token holder, chunk-ID range, and resolved collection. The proof does not grant a path or permit attaching a chunk belonging to another path. Dropping stored chunks remains allowed, and new inline content is allowed within the token's writable path grant. Requests outside a path or method grant, or without a required assignment proof, are refused. An existing chunk must keep its exact stored file-ID spelling; a second spelling of the same needle is refused for a scoped update.

From 4.57 the filer folds the chunk lists of scoped writes into manifest chunks, as it does for unscoped ones. A scoped request may keep a manifest chunk only exactly as it is stored at the target; any other manifest is refused, with or without an assignment proof. The chunks a dropped manifest holds count as stored, so a request may list them flat, for example after a truncate through the manifest. An append carries data chunks only.

Hard links under a scoped token (From 4.56): a scoped token cannot give a file a second name. A create that attaches a hard-link ID stored at another path is refused, so `ln` in a mount with a scoped token fails with a permission error. A scoped write also cannot change a hard link's count or detach its chunks. Through a hard link that has more than one name, a scoped token may only remove its own name; data writes, chmod and truncate are refused, because another name may lie outside the token's grants. Unscoped clients keep the existing hard-link behavior.

When `grpc_require_token=false`, calls without a bearer token retain their existing behavior. Scope enforcement does not turn authentication on for every filer call; network access to the filer must still be restricted as appropriate for the deployment.

### Filesystem gRPC key separation and rotation (From 4.56)

* `grpc_key` (`WEED_JWT_FILER_SIGNING_GRPC_KEY`) defaults to `""` and is an optional signing key for filesystem gRPC scope tokens and assignment proofs.   When it is set, filer peer calls use it. When it is empty, the current shared `jwt.filer_signing.key` (`WEED_JWT_FILER_SIGNING_KEY`) is used; its shared   HTTP current/previous pair is used for verification.
* `grpc_previous_key` (`WEED_JWT_FILER_SIGNING_GRPC_PREVIOUS_KEY`) defaults to `""` and is accepted only for verifying filesystem gRPC scope tokens and assignment proofs when `grpc_key` is set; it does not sign new tokens. The HTTP `previous_key` belongs to a separate trust domain. After rotating `grpc_key`, keep `grpc_previous_key` configured for at least the assignment lifetime plus the scoped-token lifetime, allowing for the configured clock leeway.
* Metadata subscriptions prefer the shared `jwt.filer_signing.key` when it is configured, because older filers verify subscription admin tokens with that   key. If the shared key is empty, subscription peer calls fall back to the current filesystem gRPC key; `grpc_previous_key` is accepted only to verify   older tokens and is never used to sign new ones.
* Without filer gRPC TLS, the bearer token travels in plaintext gRPC metadata. The token authorizes a call but does not encrypt or authenticate the transport. Configure filer and client gRPC mTLS when the token must be protected in transit.

### Bounded metadata subscriptions (From 4.56)

A general scoped filesystem gRPC token may subscribe only within its `allowed_prefixes` and `read_prefixes`. The request must name at least one authorized prefix or directory. The filer checks every requested subscription prefix and watched directory and filters every event, including events in the first and  tail batches. A rename crossing the boundary exposes only the side inside the grant. Shared metadata-log references are withheld; scoped subscribers receive only filtered inline events and progress markers. The subscription ends at the token's exact `exp` and does not refresh its grants while it remains open. If hidden events advance the resume position past the bounded threshold, the filer sends an empty progress marker so the subscriber can continue without seeing those events. With require mode disabled, tokenless, unscoped, and dedicated-subscription-only callers retain their existing behavior. General scoped RPC and non-subscription stream checks use the configured clock leeway; that leeway does not extend subscription delivery. Dedicated subscription verification also ends at exact `exp`.

### Assignment and clock settings (From 4.56)

* `assign_expires_after_seconds` (`WEED_JWT_FILER_SIGNING_ASSIGN_EXPIRES_AFTER_SECONDS`) controls assignment proof lifetime. Its default is `86400` seconds. A zero or negative value   uses the default rather than creating a proof without an expiry.
* `clock_leeway_seconds` (`WEED_JWT_FILER_SIGNING_CLOCK_LEEWAY_SECONDS`) permits clock skew while decoding scoped JWTs and validating assignment proofs. Its default is `30` seconds; a negative value is treated as zero. This is clock tolerance, not an extension to the token lifetime.

### Requiring a token for filesystem gRPC (From 4.56)

`grpc_require_token` (`WEED_JWT_FILER_SIGNING_GRPC_REQUIRE_TOKEN`) defaults to `false` for compatibility with existing tokenless callers. When set to `true`, every filesystem gRPC call must carry a valid bearer token. A caller is refused even when it is an mTLS-verified peer if it presents no bearer token.

Clients that hold a filer signing key send a token on every filesystem gRPC call. Each call gets a fresh 10-second admin token signed with `jwt.filer_signing.grpc_key` when it is set, otherwise with `jwt.filer_signing.key`. Metadata subscriptions prefer `jwt.filer_signing.key` when it is set, because older filers verify subscription admin tokens only with that key. This covers the S3 gateway, IAM API, `weed shell` (including the master's maintenance scripts), SFTP, WebDAV, the admin dashboard, plugin and task workers, the message queue broker and Kafka gateway, the query engine, replication, `filer.sync`, `filer.sync.verify`, `filer.backup`, `filer.meta.backup`, `filer.meta.tail`, `filer.remote.sync`, `filer.remote.gateway`, `filer.copy` and `filer.cat`. A client with neither key stays tokenless.

Clients re-read `security.toml` at most once a second, so a rotated key takes effect without a restart. If the file exists but cannot be read, for example a root-only file in a non-root process, the client keeps the keys it last read. `filer.sync` signs each side's calls with the keys from that side's `-a.security` / `-b.security` file; if that file cannot be read, calls to that side fail instead of falling back, so one cluster's key is never sent to the other. An open stream keeps the token it was opened with; a reconnect signs a new one.

`weed mount` sends a token only when it is started with `-filer.tokenFile` (From 4.57, see [[FUSE Mount]]); it does not sign tokens from `security.toml`, so without that option it stays tokenless. A `Ping` that the master relays to a filer carries no token. A require-mode filer refuses both tokenless cases. Enable require mode only after every filer is upgraded and every client making filesystem gRPC calls sends a valid token. mTLS alone does not satisfy require mode.

With require mode disabled, tokenless callers keep their existing behavior. A client that holds a signing key always sends a token, though, and a token signed with a key the filer does not accept is refused even in optional mode. Before upgrading clients, make sure each client's `jwt.filer_signing` keys match the filer's. A client that has only `key` is accepted by a filer with the same `key`, even when the filer also sets `grpc_key`.

HTTP append and offset requests forwarded between filers carry the caller's HTTP bearer unchanged. With require mode enabled, that token must remain valid, allowing for configured clock leeway, when the forwarded gRPC call is admitted.

## Using Environment Variables for Secrets

All `security.toml` values can be overridden via environment variables, which avoids storing secrets in plaintext config files. This is especially useful for:

- **NixOS** and other declarative systems where config files are stored in Git
- **Docker / Kubernetes** deployments using secret management
- **CI/CD** pipelines where secrets come from a vault

The convention is: prefix with `WEED_`, uppercase the key path, and replace `.` with `_`.

### JWT Signing Keys

Instead of putting JWT keys in `security.toml`:
```shell
# Volume server JWT (write)
export WEED_JWT_SIGNING_KEY="your-secret-key"

# Volume server JWT (read): also needed by every chunk reader
# (filer, S3 gateway, mount, webdav, sftp, filer.sync, workers, ...)
export WEED_JWT_SIGNING_READ_KEY="your-read-secret-key"

# Filer JWT (write)
export WEED_JWT_FILER_SIGNING_KEY="your-filer-secret-key"

# Filer JWT (read)
export WEED_JWT_FILER_SIGNING_READ_KEY="your-filer-read-secret-key"
```

### TLS Certificate Paths

```shell
# gRPC CA certificate
export WEED_GRPC_CA="/path/to/ca.crt"

# gRPC volume server certificates
export WEED_GRPC_VOLUME_CERT="/path/to/volume.crt"
export WEED_GRPC_VOLUME_KEY="/path/to/volume.key"

# gRPC master server certificates
export WEED_GRPC_MASTER_CERT="/path/to/master.crt"
export WEED_GRPC_MASTER_KEY="/path/to/master.key"

# gRPC filer server certificates
export WEED_GRPC_FILER_CERT="/path/to/filer.crt"
export WEED_GRPC_FILER_KEY="/path/to/filer.key"

# gRPC client certificates
export WEED_GRPC_CLIENT_CERT="/path/to/client.crt"
export WEED_GRPC_CLIENT_KEY="/path/to/client.key"
```

### Docker Compose Example

```yaml
services:
  master:
    image: chrislusf/seaweedfs:latest
    environment:
      WEED_JWT_SIGNING_KEY: "${JWT_SECRET}"
      WEED_JWT_FILER_SIGNING_KEY: "${JWT_FILER_SECRET}"
      WEED_GRPC_CA: /run/secrets/ca.crt
      WEED_GRPC_MASTER_CERT: /run/secrets/master.crt
      WEED_GRPC_MASTER_KEY: /run/secrets/master.key
    secrets:
      - ca.crt
      - master.crt
      - master.key
    command: master
```

### Mixing Config File and Environment Variables

You can keep non-sensitive settings in `security.toml` and override only the secrets via environment variables. Environment variables take precedence over values in the config file.

```toml
# security.toml — no secrets here, safe to commit to Git
[jwt.signing]
key = ""                         # overridden by WEED_JWT_SIGNING_KEY
expires_after_seconds = 10

[grpc]
ca = "/etc/seaweedfs/certs/ca.crt"
```

For the full list of environment variable conventions, see [[Environment Variables]].

## Certificate Rotation Without Restarts (k8s cert-manager)

SeaweedFS re-reads certificate and key files from disk on a refresh tick and on `SIGHUP`, so rotating certs (for example when cert-manager renews a `Certificate` resource and updates the mounted `Secret`) does not require a process restart.

**Scope:**

| Surface | Cert/key rotates without restart | CA rotates without restart | Refresh window |
|---|---|---|---|
| gRPC mTLS (`[grpc.*]`), server and client, all roles (master, volume, filer, s3, mq.broker, mq.agent, admin, worker, mount, backup, upload, …) | Yes | Yes | ~5h, SIGHUP immediate |
| HTTPS server (`[https.master]`, `[https.volume]`, `[https.filer]`, `[https.s3]`, `[https.admin]`, WebDav) | Yes | No (ClientCAs loaded once) | ~5h, SIGHUP immediate |
| HTTPS client (`[https.client]`), used by FUSE mount, backup, upload, filer.copy, filer→volume, s3→filer/volume | Yes | No (RootCAs loaded once) | ~5h, SIGHUP immediate |

New TLS handshakes pick up the rotated cert. In-flight connections keep the cert they were established with, which is normal TLS behavior. HTTPS clients hold pooled TCP connections via `http.Transport`, so rotation takes effect as pooled connections recycle (idle timeout + churn), not instantly on the first renewal.

**CA rotation caveat.** CA bundles hot-reload on gRPC only. The gRPC root CA is loaded through a `certreload` provider of its own, so a rolled CA reaches gRPC peers on the next tick or on SIGHUP. HTTPS builds its client CA pool (`[https.*] ca`, `ClientCAs`) and root pool (`[https.client] ca`, `RootCAs`) once at startup, so a rolled CA still needs a rolling restart for HTTPS. In k8s, cert-manager rotates leaf certs far more often than CAs.

**How it works.** Every server `tls.Config` gets a `GetCertificate` callback, and every client gets `GetClientCertificate`. Both are backed by `weed/security/certreload`, which re-reads and re-parses the files on every refresh tick and keeps the last good material if a read fails. On gRPC a second provider of the same kind serves the root CA. The default refresh interval is 5 hours. A failed re-read keeps the previous material, so a broken rotation does not take the listener down.

**Immediate reload on SIGHUP.** Each `weed` process registers its providers with the reload handler, so `kill -HUP <pid>` re-reads all of them at once instead of waiting for the next tick. On master, volume, filer and s3 the same SIGHUP also reloads `security.toml` and the JWT signing keys:

```bash
kubectl exec deploy/seaweedfs-filer -- kill -HUP 1
```

**Tuning the refresh window.** Set the environment variable `WEED_TLS_CERT_REFRESH_INTERVAL` (accepts any `time.ParseDuration` value, e.g. `30m`, `5m`, `500ms`) on every `weed` process that should pick up rotations faster. Useful with short-lived certs (Vault, cert-manager with `duration: 24h`, etc.). Example:

```yaml
env:
  - name: WEED_TLS_CERT_REFRESH_INTERVAL
    value: "1m"
```

The same env var tunes both gRPC mTLS and HTTPS reload.

**Requirements for hot reload to work:**

1. **The file paths must stay stable.** cert-manager → k8s Secret → volume mount does this by default: the file paths (e.g. `/etc/seaweedfs/tls/tls.crt`) are unchanged; only the symlinked target under `..data` flips. Point `cert` / `key` in `security.toml` at those stable paths.
2. **Both cert and key must update atomically.** cert-manager's Secret update is atomic from the pod's perspective (kubelet swaps the `..data` symlink), so the refresh never sees a half-rotated pair. If you manage certs manually, write to a temp file and `mv` into place. Do not edit in place.
3. **The refresh window is up to ~5 hours, or immediate on SIGHUP.** For tighter bounds (short-lived certs from Vault, etc.), set `WEED_TLS_CERT_REFRESH_INTERVAL` or send SIGHUP after the files change.

**cert-manager example (HTTPS filer).** Mount the issued Secret at a known path and reference those files in `security.toml`:

```yaml
# Certificate resource
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: seaweedfs-filer-tls
spec:
  secretName: seaweedfs-filer-tls
  duration: 2160h       # 90d
  renewBefore: 360h     # 15d
  issuerRef:
    name: my-issuer
    kind: ClusterIssuer
  dnsNames:
    - filer.seaweedfs.svc.cluster.local
```

```yaml
# Pod spec excerpt
volumes:
  - name: filer-tls
    secret:
      secretName: seaweedfs-filer-tls
containers:
  - name: filer
    volumeMounts:
      - name: filer-tls
        mountPath: /etc/seaweedfs/tls
        readOnly: true
```

```toml
# security.toml
[https.filer]
cert = "/etc/seaweedfs/tls/tls.crt"
key  = "/etc/seaweedfs/tls/tls.key"
ca   = "/etc/seaweedfs/tls/ca.crt"
```

When cert-manager renews the Secret, the next refresh tick (within ~5h) picks up the new material, or you can send SIGHUP to pick it up at once. You do not need a reloader sidecar or a `kubectl rollout restart`.

**Logs to watch for.** A successful rotation is silent. If a re-read fails, for example because the new pair does not parse or the files are missing, the log gets `certreload: periodic refresh <files>: <err>` on a tick, or `certreload: SIGHUP refresh <files>: <err>` for a forced reload. Existing connections continue with the old cert, so there is no outage, but new handshakes fail until the files are fixed.

**What about `weed mount`, `weed mq.broker`, and other components?**

- **`weed mount`, `weed mq.broker`, `weed mq.agent`, `weed mq.kafka.gateway`**: these are gRPC-only (no HTTPS listener), so TLS rotation is already handled by the gRPC mTLS refresh path. Mount also talks to volume servers over HTTPS when `[https.client].enabled = true`; that path is the HTTPS client covered above, which rotates client cert/key without restart.
- **`weed worker`, `weed admin`, `weed sftp`, `weed filer.sync`, `weed backup`, `weed upload`, `weed filer.copy`**: all use the gRPC client plus, where relevant, the HTTPS client. Both rotate without restart.
- **Filer notification → Kafka SASL/TLS** (`weed/notification/kafka/kafka_sasl_tls.go`) and **filer-store drivers** (mysql/redis/mongodb TLS) load certs once via `tls.LoadX509KeyPair`. These are outside the `security.toml` cert-manager flow; rotating them requires restarting the filer.

---

The following command is what I used to generate the private key and certificate files, using https://github.com/square/certstrap. To compile this tool, you can run `go get github.com/square/certstrap` - or alternatively `brew install certstrap` if you are on Mac OS and use [Homebrew](https://brew.sh).

```
certstrap init --common-name "SeaweedFS CA"
certstrap request-cert --common-name volume01
certstrap request-cert --common-name master01
certstrap request-cert --common-name filer01
certstrap request-cert --common-name client01
certstrap sign --expires "2 years" --CA "SeaweedFS CA" volume01
certstrap sign --expires "2 years" --CA "SeaweedFS CA" master01
certstrap sign --expires "2 years" --CA "SeaweedFS CA" filer01
certstrap sign --expires "2 years" --CA "SeaweedFS CA" client01
```

Here is my `security.toml` file content:
```

# Put this file to one of the location, with descending priority
#    ./security.toml
#    $HOME/.seaweedfs/security.toml
#    /etc/seaweedfs/security.toml

[jwt.signing]
key = "blahblahblahblah"

[jwt.filer_signing]
key = "blahblahblahblah"

# all grpc tls authentications are mutual 
[grpc]
ca = "/Users/chris/.seaweedfs/out/SeaweedFS_CA.crt"

[grpc.volume]
cert = "/Users/chris/.seaweedfs/out/volume01.crt"
key  = "/Users/chris/.seaweedfs/out/volume01.key"

[grpc.master]
cert = "/Users/chris/.seaweedfs/out/master01.crt"
key  = "/Users/chris/.seaweedfs/out/master01.key"

[grpc.filer]
cert = "/Users/chris/.seaweedfs/out/filer01.crt"
key  = "/Users/chris/.seaweedfs/out/filer01.key"

[grpc.client]
cert = "/Users/chris/.seaweedfs/out/client01.crt"
key  = "/Users/chris/.seaweedfs/out/client01.key"


```

### For Java gRPC
Java gRPC uses Netty's SslContext. From https://netty.io/wiki/sslcontextbuilder-and-private-key.html

> The SslContextBuilder and so Netty's SslContext implementations only support PKCS8 keys.
>
> If you have a key with another format you need to convert it to PKCS8 first to be able to use it. This can be done easily by using openssl.
>
> For example to convert a non-encrypted PKCS1 key to PKCS8 you would use:
>
> openssl pkcs8 -topk8 -nocrypt -in pkcs1_key_file -out pkcs8_key.pem

### Existing certificates

If you are using existing certificates: make sure they all have the **Extended Key Usage** 'TLS Web Server Authentication' AND 'TLS Web Client Authentication' set - as grpc uses them for both use-cases!

Else you will see those errors: `error reading server preface: remote error: tls: bad certificate`

Choose your CA carefully when using existing certificates in an enterprise environment. Since Seaweed only checks the certificate against the CA and optionally validates the CN of the certificate against a whitelist, do not use the root CA of the company or any other CA you don't control, as this means someone else can generate a client certificate your cluster will accept as legitimate. Instead, generate an intermediate CA for each Seaweed cluster and use it to generate server and client certificates. This intermediate CA is the one you should use in `grpc.ca` and `https.*.ca` properties.