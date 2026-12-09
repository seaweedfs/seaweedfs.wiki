# Lance Maintenance Worker

A Lance table needs upkeep the Iceberg worker cannot do, because reading the Lance format in Go is not implemented. The Lance maintenance worker is a separate process, written in Rust, that connects to the admin server over the same plugin protocol `weed worker` uses.

It is **not a sidecar**: `PluginControlService` is a language-agnostic gRPC contract for external maintenance workers, and `weed worker` is the Go reference implementation of it. Everything the Go worker gets from the protocol — scheduling, retries, dedupe, progress, concurrency limits, and a settings page rendered in the admin UI from the worker's own descriptor — the Rust worker gets too.

Source: `seaweed-worker/` in the SeaweedFS repository. The binary is
`weed-worker`: it is the Rust side of `weed worker`, the way `weed-volume` is
the Rust side of `weed volume`, and the Lance jobs are the first family it
carries rather than the only one it ever will.

## Getting it

### Docker

```bash
docker run chrislusf/seaweedfs worker-rust --admin admin:12535
```

The standard image carries it at `/usr/bin/weed-worker` on `amd64` and `arm64`,
beside the Rust volume server. The verb mirrors `volume-rust`, so plain `worker`
still runs the Go one. On `arm` and `386` the image says the worker is not
available for the platform rather than failing as "not found".

### From a release

```bash
curl -fsSL https://raw.githubusercontent.com/seaweedfs/seaweedfs/master/install.sh \
  | bash -s -- --component worker-rust
```

`--component all` takes it along with `weed` and the Rust volume server, and
skips it on a platform it has no build for. The assets behind it are
`weed-worker_linux_amd64.tar.gz` and `weed-worker_linux_arm64.tar.gz`, with
md5s, on each GitHub release. Linux only: the worker runs beside the cluster it
maintains, and lance, arrow and datafusion make every extra target an expensive
build.

SeaweedFS Enterprise has its own worker build; add `--enterprise` to install it
from `weed-worker-enterprise_linux_<arch>.tar.gz` on the
[Enterprise releases](https://github.com/seaweedfs/artifactory/releases), from 4.54 on:

```bash
curl -fsSL https://raw.githubusercontent.com/seaweedfs/seaweedfs/master/install.sh \
  | bash -s -- --enterprise --component worker-rust
```

### From source

A Rust toolchain and a protoc; see [Building it](#building-it) below.

## Running it

```bash
weed-worker --admin localhost:12535
```

Admin is all it needs, as with `weed worker`. Every request admin sends names the cluster's filers and the Lance Namespace of each S3 gateway, which tells the master the port it serves the namespace on once that listener is up. Admin lists the filers and gateways of its own `-filerGroup`, so run it with the group the filers use. A process sticks to one of the named gateways, picked at random, so several workers spread over them.

Up to 4.55 the worker took `--masters`, `--namespace` and `--filer-group` instead; from 4.56 they are gone, and a worker under an admin or gateways older than 4.56 is named no namespace and says so when it runs a job.

`--admin` takes the admin server's **HTTP** address; the gRPC port is derived from it the same way the Go worker does. Dialling the gRPC port directly fails with "frame with invalid size", which reads like a protocol bug rather than a wrong port.

| Flag | Default | Meaning |
|------|---------|---------|
| `--admin` | `localhost:12535` | admin server's HTTP address |
| `--security-toml` | found like `weed` does | the cluster's `security.toml` (`WEED_WORKER_SECURITY_TOML`) |
| `--filer-signing-key` | `jwt.filer_signing.key` | cluster key for the namespace and the admin stream (`WEED_FILER_SIGNING_KEY`); see [Credentials](#credentials) |
| `--id` | hostname-derived | worker id; **two workers sharing one id evict each other** |
| `--heartbeat-seconds` | `10` | |
| `--max-concurrency` | `1` | detection and execution slots |
| `--tls-ca`, `--tls-cert`, `--tls-key` | | mTLS for the control stream; all three together |
| `--tls-server-name` | | when admin's certificate does not name the address dialled |
| `--metrics-port` | `0` (off) | serves `/health`, `/ready`, `/metrics` |
| `--metrics-ip` | `127.0.0.1` | the endpoint is unauthenticated |

### Credentials

The worker holds no S3 credentials. The namespace tells it where a table is; it reads and writes the table's files on the filers admin names and on the volume servers, with what the cluster's `security.toml` gives it, as `weed-vector` does: `grpc.client` for the filers, `https.client` for volume servers under HTTPS, `jwt.signing.read.key` where volume reads are signed, and `s3.sse.kek` or `s3.sse.key` for buckets with SSE-S3 encryption. It writes a table as its bucket declares, read from the bucket's record on the filer.

The namespace knows the worker by a token derived from the cluster's `jwt.filer_signing.key`, the same key that signs the admin stream when admin requires it. The worker takes it from `--filer-signing-key`, else `WEED_JWT_FILER_SIGNING_KEY`, else `[jwt.filer_signing]` in `security.toml`. A worker without it is listed no tables. `--access-key` and `--secret-key` are gone (`error: unexpected argument '--access-key' found`).

If detection reports nothing at all, the cluster key is the first thing to check: a table the worker cannot open is skipped with a warning, and a sweep that could open nothing looks exactly like a cluster with no work to do. The `objects_skipped_total` metric below exists to tell those apart.

### TLS

`--tls-ca`, `--tls-cert` and `--tls-key` take the same certificates the Go worker reads from the `[grpc.worker]` section of `security.toml`, and must be given together — a CA on its own would quietly mean one-way TLS, which a mutual setup rejects anyway. Without them the stream is plaintext, which is the Go worker's behaviour too when nothing is configured.

## The jobs

| Job type | What it does | Detected from |
|----------|--------------|---------------|
| `lance_compact` | merges small fragments | fragment count |
| `lance_vector_index` | builds the vector index of an S3 Vectors table that has none | row count |
| `lance_optimize_indices` | extends indices to cover rows written after they were built | rows no index covers |
| `lance_cleanup_versions` | removes old versions and the files only they referenced, and purges deleted rows on request | version count and age, or a [purge request](#purging-deleted-rows) |
| `lance_metadata_index` | adds, maintains and removes the [indexed metadata keys](S3-Vector-Bucket-Metadata-Filtering#indexed-metadata-keys) of S3 Vectors indexes | keys requested or being removed, and rows a ready key's index does not cover |
| `lance_text_index` | from 4.58, adds, maintains and removes the [text-search fields](S3-Vectors-API#text-search-fields) of S3 Vectors indexes | fields requested or being removed, and rows a ready field's index does not cover |

**`lance_optimize_indices` is the one that matters most**, and has no Iceberg equivalent. Rows written after an index was built are not covered by it. A default query through the [[S3 Vector Bucket]] API still searches those rows. This job is what brings them into the vector index.

**S3 Vectors tables** (the tables in a vector bucket's `vector` namespace, one per index) get two more rules. `lance_vector_index` builds a table's IVF index once it holds `min_rows` rows and has no index. `lance_optimize_indices` then extends that index when the uncovered rows exceed a tenth of the indexed rows or `max_unindexed_rows`, whichever is smaller, and trains it again, with partitions for the current row count, once the table has grown to four times the rows it was sized for. Both jobs may run for up to an hour, and so may `lance_cleanup_versions`, because a purge (below) rebuilds the indices.

`lance_metadata_index` works on the keys an index's table records. For a requested key it adds the key's column, derived from every row's metadata, builds the key's index and marks it ready; for a key being removed it drops the index and the column. For a ready key it folds the rows its index does not cover yet into the newest segment once they reach `min_unindexed_rows`, or starts a new segment once that one holds `segment_rows`. Before folding, it derives the key's values again for those rows and rewrites any that a write racing the key's addition left wrong. The admin dispatches the job when an operator adds or removes a key in the admin UI; otherwise each detection run proposes the work it finds. A job fails, without writing, on a table dropped while it runs.

`lance_text_index` does the same for the [text-search fields](S3-Vectors-API#text-search-fields) of an index, from 4.58. For a requested field it adds the field's column and builds its inverted index over the whole table, after which `GetIndex` shows the field `ACTIVE`; for a removed field it drops the index and the column. A field added to an index stays `BUILDING` until this job has run. For a ready field, the rows no segment covers get a segment of their own once there are `min_unindexed_rows` of them, their text reaches `min_unindexed_bytes`, or the oldest has waited `max_unindexed_age_seconds`; segments already built are kept. Compaction and purges keep the text indexes valid.

With [indexed-only search](S3-Vectors-API#search-indexed-data-only), new data becomes eligible after the vector index covers it. For filtered queries, every metadata index used by the filter must cover it too. If there are too few new rows to trigger a maintenance job, uncovered fragments can stay out of indexed-only results until more writes arrive. The response headers show whether a query skipped any fragments.

Each job type has a settings form in the admin UI, rendered from the worker's descriptor:

| Setting | Job | Default |
|---------|-----|---------|
| `min_fragments` | compact | 8 |
| `target_rows_per_fragment` | compact | 1048576 |
| `min_rows` | vector index | 50000 |
| `max_unindexed_rows` | optimize indices | 100000 |
| `segment_rows` | metadata index | 1000000 |
| `min_unindexed_rows` | metadata index | 50000 |
| `segment_rows` | text index | 1000000 |
| `min_unindexed_rows` | text index | 10000 |
| `min_unindexed_bytes` | text index | 67108864 (64 MiB) |
| `max_unindexed_age_seconds` | text index | 600 |
| `retain_hours` | cleanup | 168 |
| `min_versions_to_keep` | cleanup | 5 |

`min_versions_to_keep` is a floor applied when the job runs, not only when it is proposed: versions that age past the retention window between proposal and execution do not take the table below it.

### Per-table retention

A table can override the cleanup job's retention in its own Lance config. The setting travels with the table, and any client that can write the table can set it:

| Table config key | Overrides | Range |
|------------------|-----------|-------|
| `seaweedfs.cleanup.retain_hours` | `retain_hours` | 0 to 8760 |
| `seaweedfs.cleanup.min_versions` | `min_versions_to_keep` | 1 to 1000 |

A value that is not an integer in range is ignored with a warning, and the worker's setting applies.

### Purging deleted rows

A deleted row stays in storage until compaction rewrites its fragment, which deletions alone cause only once more than a tenth of the fragment is deleted, and until the cleanup job has removed every version that still references it, a week with the defaults. To remove deleted rows now, request a purge by giving `seaweedfs.purge.requested` a new value:

```python
import lance
from datetime import datetime, timezone

ds = lance.dataset("s3://vectors/ml/embeddings", storage_options=opts)
ds.update_config({"seaweedfs.purge.requested": datetime.now(timezone.utc).isoformat()})
```

The next `lance_cleanup_versions` detection proposes the table whatever its version count, and the job:

1. rewrites every fragment that has deleted rows;
2. rebuilds the vector indices, because compaction only remaps an index and an IVF_FLAT index would still hold the deleted vector's values, then every scalar index from the rows that remain;
3. removes the older versions, keeping only the latest, and records the request in `seaweedfs.purge.completed`.

A tagged version fails the removal, and so does the lease an [[S3 Vector Bucket]] read holds on the version it reads; the request then stays pending. So does a version from before the rebuild that the cleanup's retention keeps, which the job reports as `purge pending`. Either way the next run retries only the removal, not the rebuild. A purge fails without touching the table when a vector column's index is sharded over several index names, since a rebuild would build each name over the whole table.

### Job types start disabled

Like every plugin job type, these are `enabled=false` until an operator turns them on in the admin UI (or via `PUT /api/plugin/job-types/{jobType}/config`). A connected worker with nothing running is usually this.

## What the worker tells the admin UI

SeaweedFS cannot read a Lance table, so the admin UI would otherwise show a location and nothing else. The worker fills that in:

- **Observations** — while detection opens a dataset to decide whether it needs work, it reports the schema, row count, fragment count and version count. Admin caches the last one per table and serves it back with the time it was taken and which worker took it. Nothing is scheduled from it; it is a cache with its staleness on the label. Also available at `GET /api/plugin/observations`.
- **Sample rows** — fetched from a worker when the Browse Data page is opened, never cached, because rows are the table's data rather than a description of it.

## Metrics

With `--metrics-port`, the worker serves the same three endpoints as `weed worker -metricsPort`:

| Path | |
|------|--|
| `/health` | process is alive |
| `/ready` | the control stream is up — a worker whose admin has gone away is running but will do nothing |
| `/metrics` | Prometheus |

Names are `SeaweedFS_worker_*`; see [[System Metrics]] for the list. The pair worth alerting on is `objects_seen_total` against `objects_skipped_total`.

Note the port convention: master 9324, volume 9325, filer 9326, s3 9327 — so a worker on the same host wants 9328.

## Building it

```bash
cd seaweed-worker
cargo build --release -p weed-lance-worker      # binary at target/release/weed-worker
```

The package keeps the lance name; the binary it produces does not.

`seaweed-worker-core` compiles the protocol straight out of `weed/pb/plugin.proto`
with a protoc it vendors, so it needs no system install. The lance crates compile
protos of their own, in build scripts nothing SeaweedFS sets can reach, so they
need a protoc on PATH (`brew install protobuf`, `apt install protobuf-compiler`)
or `PROTOC` naming one. A cold build pulls in lance and DataFusion and takes a
while — the binary is around 200MB.

## See also

- [[SeaweedFS Lance Catalog]]
- [[Worker]] — the Go plugin worker
- [[Plugin Worker Scheduling]]
- [[System Metrics]]
