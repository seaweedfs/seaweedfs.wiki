# S3 Vector Bucket Performance

Measured numbers for [[S3 Vector Bucket]]s, and how to reproduce them with the perf suite that ships in the repository.

## The perf suite

`test/s3vectors/perf_test.py` starts a local cluster (master, volume server, filer, S3 gateway and `weed-vector`), loads random vectors through the S3 Vectors API and times every data-plane operation. It checks correctness, not speed: recall is checked against an exact search done in the client (with `PERF_INDEX` it is reported, not asserted), and every listing must return every vector.

```bash
cd test/s3vectors
pip install -r requirements.txt          # boto3, pytest
make perf                                # builds weed, weed-vector, weed-vector-cli and weed-volume, then runs the suite
# or, with the binaries already in this directory:
VOLUME_SERVER_IMPL=go ./run_perf.sh
```

The Python packages are `boto3` 1.40 or newer and `pytest` 8 or newer. `make perf` needs Go and Rust; like `weed-vector` (see [[S3 Vector Bucket#getting-weed-vector]]), it builds without a system `protoc`.

| Variable | Default | Meaning |
|----------|---------|---------|
| `PERF_VECTORS` | 10000 | vectors to ingest |
| `PERF_DIM` | 128 | dimension |
| `PERF_BATCH` | 500 | vectors per `PutVectors` call |
| `PERF_QUERIES` | 100 | timed queries per scenario |
| `PERF_TOPK` | 10 | `topK` |
| `PERF_CONCURRENCY` | `1,4,8` | client threads for the throughput scenario |
| `PERF_RECALL` | 20 | queries checked against the exact search |
| `PERF_INDEX` | unset | `1` builds the vector index after the load, so the queries run through it |
| `PERF_PARTITIONS` | the square root of the vector count | partitions of that index |
| `PERF_CLUSTERS` | 0 | draw the vectors around this many shared centres; `0` draws each one independently |
| `PERF_NOISE` | 0.3 | spread of the vectors around their centre |
| `PERF_REPORT` | `perf-results.json` in the cluster directory | where the JSON report goes |
| `VOLUME_SERVER_IMPL` | `go,rust` | which volume server(s) to run against |

Each scenario starts with one untimed call, and the throughput scenario creates and warms its clients before the timer starts. The suite prints a summary and writes all numbers to the JSON report.

## Results

The sections up to [The read cache](#the-read-cache) were measured with an open-source engine that read and wrote the index files through the S3 gateway, as releases up to 4.52 do. [Direct storage](#direct-storage) compares that with the engine that keeps them on the filers and volume servers itself.

One 16-core x86_64 host, every process on it, `cosine` metric, top-10, one client unless noted. Other work kept the host's load average between 3.4 and 4.9 during the runs, so read differences of a few milliseconds, and the Go/Rust columns against each other, as noise.

| | Go volume, 10k × 128 | Rust volume, 10k × 128 | Go volume, 50k × 384 | Rust volume, 50k × 384 |
|---|---:|---:|---:|---:|
| Ingest (vectors/s) | 4,579 | 4,476 | 1,805 | 1,654 |
| PutVectors, 500 per call, p50 | 109 ms | 111 ms | 272 ms | 282 ms |
| Upsert 500 existing, p50 | 111 ms | 114 ms | 285 ms | 270 ms |
| Query top-10, p50 / p95 | 23 / 43 ms | 21 / 44 ms | 56 / 73 ms | 53 / 73 ms |
| Query + metadata, p50 | 22 ms | 29 ms | 37 ms | 41 ms |
| Query with a 10% filter, p50 | 40 ms | 51 ms | 82 ms | 45 ms |
| Recall@10 | 1.000 | 1.000 | 1.000 | 1.000 |
| Queries/s with 1 / 4 / 8 clients | 33 / 135 / 286 | 29 / 186 / 285 | 18 / 55 / 64 | 25 / 56 / 54 |
| GetVectors, 100 keys, p50 | 53 ms | 52 ms | 58 ms | 60 ms |
| DeleteVectors, 100 keys, p50 | 25 ms | 23 ms | 44 ms | 44 ms |
| ListVectors (vectors/s), 1 / 4 / 16 segments | 18k / 63k / 134k | 24k / 69k / 129k | 18k / 75k / 169k | 16k / 74k / 170k |

What the numbers show:

* **Queries scan every vector.** These runs built no vector index (see [Through a vector index](#through-a-vector-index) for runs that did), so latency grows with the size of the index: going from 10k × 128 to 50k × 384 (15 times the data) raised the median query from about 22 ms to about 55 ms. Recall is 1.000 throughout.
* **Throughput grows with clients until the index gets large.** At 10k × 128, 8 clients reach about 285 queries/s; at 50k × 384 throughput levels off between 4 and 8 clients at 55 to 65 queries/s.
* **Parallel listing scales.** `ListVectors` with 16 segments read the whole index 5 to 11 times faster than one sequential listing.
* **Ingest is steady.** Batch latency did not grow from the first to the last tenth of the load (for example 283 ms → 272 ms at 50k × 384).
* **No consistent difference between the volume servers.** The largest gap, the filtered query at 50k × 384 (82 ms on Go, 45 ms on Rust), goes the other way at 10k × 128 (40 ms against 51 ms).

Filtered queries at several match rates, with caches off, and with clustered rows are in [Filtered queries](#filtered-queries).

## Through a vector index

The runs above have no vector index, so every query compares against all vectors. With `PERF_INDEX=1` the suite builds the IVF index after the load, with the `weed-vector-cli index build` command, and the queries then go through it. On a running cluster the [[Lance Maintenance Worker]]'s `lance_vector_index` job builds it.

Setup: the same 16-core host, shared with other work (load average 3 to 15), every process on it; Go volume server, `cosine` metric, top-10, 384 dimensions, 100 timed queries per scenario, master at 878979af70. The vectors are drawn around 100 shared centres (`PERF_CLUSTERS=100`), the same data with and without the index. The build sizes the index at the square root of the vector count, 224 partitions at 50k and 447 at 200k, and a query searches a tenth of them, 23 and 45. Each configuration ran twice, alternating, and the cells show both runs:

| 50k × 384 | No index | Indexed |
|---|---:|---:|
| Query top-10, p50 / p95 | 36 / 84 ms, 40 / 80 ms | 23 / 61 ms, 45 / 58 ms |
| Query + metadata, p50 | 44 ms, 58 ms | 44 ms, 52 ms |
| Query with a 10% filter, p50 | 70 ms, 110 ms | 61 ms, 110 ms |
| Queries/s with 1 / 4 / 8 clients | 29 / 54 / 59, 20 / 59 / 61 | 45 / 136 / 200, 28 / 129 / 225 |
| Recall@10, unfiltered and filtered | 1.000 | 1.000 |
| Index build | | 2.0 s, 2.2 s |

| 200k × 384 | No index | Indexed |
|---|---:|---:|
| Query top-10, p50 / p95 | 83 / 121 ms, 81 / 120 ms | 37 / 86 ms, 65 / 89 ms |
| Query + metadata, p50 | 85 ms, 83 ms | 44 ms, 56 ms |
| Query with a 10% filter, p50 | 237 ms, 362 ms | 228 ms, 198 ms |
| Queries/s with 1 / 4 / 8 clients | 12 / 18 / 17, 12 / 18 / 18 | 18 / 82 / 115, 29 / 80 / 108 |
| Recall@10, unfiltered and filtered | 1.000 | 1.000 |
| Index build | | 4.6 s, 6.2 s |

* **Throughput with several clients is where the index pays.** With 8 clients it served 200 to 225 queries/s instead of 59 to 61 at 50k × 384, and 108 to 115 instead of 17 to 18 at 200k × 384.
* **One client gains at 200k.** At 200k × 384 the median query took 37 to 65 ms instead of 81 to 83 ms. At 50k × 384 the two runs disagree (23 and 45 ms, against 36 and 40 ms without the index), so no gain can be read from them.
* **The 10% filter gains little.** At 50k its medians (61 and 110 ms) were about those without the index (70 and 110 ms), and at 200k it took 198 to 228 ms instead of 237 to 362 ms.
* **Recall depends on the data.** It was 1.000 here because the vectors cluster, as embeddings do. On vectors drawn independently (`PERF_CLUSTERS=0`) recall@10 followed the share of partitions searched: 0.13 with 8 of 224 partitions and 0.56 with 64 of 224.
* **Building is quick next to loading.** 2 s at 50k and 5 to 6 s at 200k, on vectors that took 27 to 29 s and about two minutes to ingest.

Filtered queries at several match rates, with caches off, and with clustered rows are in [Filtered queries](#filtered-queries).

## Beyond one engine

The open-source gateway sends every query to one `weed-vector` engine at a time. Every number above comes from a single engine, and the numbers in this section are measured without a vector index. The [SeaweedFS Enterprise](https://seaweedfs.com/) version adds distributed vector querying: each index is placed on groups of engines, a query goes to one group, each engine in that group searches its share of the index, and the gateway merges the results. The Enterprise engines read the Lance files straight from the filers and volume servers; at the time of these runs the open-source engine still went through the gateway. When an engine is lost, queries keep returning the same results from the remaining engines.

In Enterprise builds with [indexed-only search](S3-Vectors-API#search-indexed-data-only), the gateway sends that request to one vector engine. The distributed measurements below use the default search mode.

Setup: one 16-core x86_64 host, shared with other work (load average 9 to 19), every process on it; Go volume server, `cosine` metric, top-10, 100 timed queries per scenario. The open-source build is master at d727c6970f; the Enterprise build was a pre-release in which every engine reads directly. Each configuration ran twice, and the cells show both runs:

* **Single engine**: the open-source `weed-vector`.
* **1 group of 4**: four Enterprise engines in one group (`min_width = 4`, `min_replicas = 1` in `master.toml`), so each query is split four ways. Enterprise now also sets this for one index alone, with the tags `seaweedfs:min-width=4` and `seaweedfs:max-replicas=1` on the index; see [Tuning one index](https://seaweedfs.com/docs/distributed_vector_search/#tuning-one-index).

| 50k × 384 | Single engine | 1 group of 4 |
|---|---:|---:|
| Query top-10, p50 / p95 | 42 / 87 ms, 54 / 82 ms | 23 / 70 ms, 21 / 72 ms |
| Query + metadata, p50 | 45 ms, 57 ms | 25 ms, 23 ms |
| Query with a 10% filter, p50 | 84 ms, 116 ms | 29 ms, 31 ms |
| Queries/s with 1 / 4 / 8 clients | 24 / 47 / 52, 20 / 58 / 62 | 41 / 55 / 58, 42 / 62 / 63 |
| GetVectors, 100 keys, p50 | 68 ms, 58 ms | 67 ms, 62 ms |
| Ingest (vectors/s) | 1,733, 1,727 | 1,757, 1,690 |

| 200k × 384 | Single engine | 1 group of 4 |
|---|---:|---:|
| Query top-10, p50 / p95 | 273 / 392 ms*, 83 / 121 ms | 58 / 101 ms, 58 / 98 ms |
| Query + metadata, p50 | 104 ms, 85 ms | 63 ms, 63 ms |
| Query with a 10% filter, p50 | 303 ms, 354 ms | 73 ms, 73 ms |
| Queries/s with 1 / 4 / 8 clients | 10 / 12 / 13, 12 / 18 / 18 | 17 / 18 / 18, 17 / 17 / 18 |
| GetVectors, 100 keys, p50 | 138 ms, 112 ms | 135 ms, 120 ms |
| Ingest (vectors/s) | 1,365, 1,673 | 1,634, 1,649 |

\* The first run's unfiltered scenario coincided with a load spike on the host; the scenarios right after it on the same cluster, and the repeat run, were at 83 to 104 ms. The Enterprise build's engine, queried singly on the same day, gave 86 and 82 ms.

Recall@10 was 1.000 in every run, filtered queries included, and the gateway routed every timed query to all four engines (none fell back to the single engine).

* **Splitting a query cuts its latency.** With one group of four engines, the filtered query took 73 ms instead of 303 to 354 ms at 200k × 384, and 29 to 31 ms instead of 84 to 116 ms at 50k × 384. Unfiltered queries took 58 ms instead of 83 ms at 200k, and 21 to 23 ms instead of 42 to 54 ms at 50k.
* **One client gets 1.4 to 2 times the throughput.** 41 to 42 queries/s instead of 20 to 24 at 50k × 384, and 17 instead of 10 to 12 at 200k × 384.
* **Throughput at 4 to 8 clients is bound by this host's CPU.** All engines shared the same 16 cores, so with 4 or 8 clients the four engines ended within a few queries/s of the single engine. Engines on separate hosts were not measured.
* **Default placement sits in between.** With the controller's defaults the same four engines were placed as two replica groups instead of one group of four. Medians were 47 ms at 50k and 70 to 80 ms at 200k, filtered 40 ms and 128 to 139 ms. At 200k each query was split over two engines, and the first few hundred queries went to one engine before the index was widened; the timed scenario started inside that window.
* **Ingest does not change.** Vectors were written by the single open-source engine, through the gateway, in every configuration, at 1.6k to 1.8k vectors/s here.

These 200k indexes were queried right after the bulk load, as 400 fragments of 500 rows, with no [[Lance Maintenance Worker]] compacting them.

Filtered queries at several match rates, with caches off, and with clustered rows are in [Filtered queries](#filtered-queries).

## The read cache

`weed-vector` keeps reads of an index's data files in memory, 512 MiB by default (`--read-cache-mb`, `WEED_VECTOR_READ_CACHE_MB`; `0` disables it). The results above ran with the default. The same 50k × 384 index on the Go volume server, with the cache off and on, run alternately twice:

| | Cache off (`0`) | Cache 512 MiB |
|---|---:|---:|
| Query top-10, p50 | 127 ms, 127 ms | 48 ms, 36 ms |
| Query with a 10% filter, p50 | 233 ms, 233 ms | 71 ms, 48 ms |
| GetVectors, 100 keys, p50 | 332 ms, 319 ms | 59 ms, 76 ms |
| Queries/s with 1 / 4 / 8 clients | 7.5 / 11.5 / 12.2, 7.8 / 11.6 / 11.9 | 19 / 59 / 59, 26 / 50 / 50 |

Without the cache, every query read the index's files back through the S3 gateway and the volume server. The cache cut median query latency to about a third and raised throughput about four to five times, even though other work loaded the host more during the cached runs (load average 19 to 21, against 6 to 10).

This index holds about 77 MB of raw vector data (50,000 × 384 × 4 bytes), well inside the default cache. An index larger than the cache was not measured.

Filtered queries at several match rates, with caches off, and with clustered rows are in [Filtered queries](#filtered-queries).

## Direct storage

With [#12469](https://github.com/seaweedfs/seaweedfs/pull/12469) and [#12470](https://github.com/seaweedfs/seaweedfs/pull/12470) the open-source engine reads and writes the index files on the filers and volume servers itself instead of through the S3 gateway. To see what that changes, master before [#12468](https://github.com/seaweedfs/seaweedfs/pull/12468) (every byte through the gateway) and master after [#12470](https://github.com/seaweedfs/seaweedfs/pull/12470) ran the perf suite alternately, twice each, on one 16-core x86_64 host shared with other work: release builds, Go volume server, `cosine`, top-10, 50,000 vectors, no vector index. The cells show both runs.

| 50k × 128, read cache on | Through the gateway | Direct |
|---|---:|---:|
| Ingest (vectors/s) | 4,208, 4,265 | 3,947, 4,458 |
| Query top-10, p50 | 26.5 ms, 28.0 ms | 24.7 ms, 22.4 ms |
| Query with a 10% filter, p50 | 76.8 ms, 69.0 ms | 83.7 ms, 101.7 ms |
| Queries/s with 1 / 4 / 8 clients | 29 / 94 / 132, 35 / 91 / 116 | 32 / 115 / 126, 30 / 113 / 141 |
| GetVectors, 100 keys, p50 | 46.8 ms, 43.7 ms | 38.5 ms, 36.8 ms |

| 50k × 1024, read cache off (`--read-cache-mb 0`) | Through the gateway | Direct |
|---|---:|---:|
| Ingest (vectors/s) | 701, 657 | 642, 579 |
| Query top-10, p50 | 205 ms, 440 ms | 232 ms, 240 ms |
| GetVectors, 100 keys, p50 | 342 ms, 377 ms | 226 ms, 152 ms |
| DeleteVectors, 100 keys, p50 | 182 ms, 312 ms | 63 ms, 150 ms |

Recall@10 was 1.000 in every run. The host's load average was about 5 when the 1024-dimension runs started and between 31 and 48 at the start of the later ones; the two runs through the gateway differ by more than two times there.

* **Reads by key were faster direct.** `GetVectors` of 100 keys took about 17% less time at 128 dimensions with the cache, and about half the time without it, in every run.
* **Queries moved in no single direction.** Unfiltered queries were a little faster direct with the cache; without it the runs overlap (205 and 440 ms through the gateway, 232 and 240 ms direct). Queries with a 10% filter were slower direct in both cached runs. With two runs each on a shared host, none of this is firm.
* **Ingest costs the same either way.** A `PutVectors` call of 500 vectors took about 110 ms at 128 dimensions and about 700 ms at 1,024 in both builds, which the S3 hop the direct engine saves does not move.

Filtered queries at several match rates, with caches off, and with clustered rows are in [Filtered queries](#filtered-queries).

## Reuse across reads

Before [#12573](https://github.com/seaweedfs/seaweedfs/pull/12573), every read opened its index from scratch: it read the latest manifest, loaded the vector index into a fresh Lance session, and wrote and deleted a lease tag on the filer. #12573 keeps these between reads in three steps: one shared session, one lease per version shared by its reads, and the opened index. Master before it and a build after each step ran the perf suite twice each, in alternating order, on one 16-core x86_64 host shared with other work (load average 5 to 15): release builds, Go volume server, single engine, `cosine`, top-10, 50,000 × 128, vector index built (`PERF_INDEX=1`), 200 queries per scenario. The cells show both runs, p50 in ms.

| | Before | + shared session | + shared lease | + kept index |
|---|---:|---:|---:|---:|
| Query top-10 | 24.7, 22.2 | 20.3, 16.3 | 15.0, 13.9 | 10.9, 10.9 |
| Query, returning metadata | 43.0, 27.0 | 38.9, 20.8 | 31.5, 18.1 | 14.6, 13.2 |
| Query with a 10% filter | 72.7, 63.5 | 59.7, 58.5 | 56.5, 56.6 | 55.5, 51.6 |
| GetVectors, 100 keys | 48.7, 41.3 | 37.6, 37.9 | 35.2, 36.4 | 32.8, 40.3 |
| Queries/s, 1 client | 39, 44 | 59, 60 | 68, 67 | 70, 92 |
| Queries/s, 8 clients | 148, 178 | 215, 305 | 363, 352 | 299, 407 |

Recall@10 over 5 sampled queries was 0.72 and 0.76 before and 0.74 and 0.82 after; the cache does not change what a query searches. The builds measured are the three commits before review fixes that changed when leases are pruned and kept indexes are dropped, which were not measured.

Filtered queries at several match rates, with caches off, and with clustered rows are in [Filtered queries](#filtered-queries).

## Filtered queries

How a query with a metadata filter performs as fewer rows match, with the engine's caches warm or off, and with the matching rows scattered over the index or written together. [[S3 Vector Bucket Metadata Filtering#how-a-filtered-query-runs]] explains what runs.

### The workload

`test_query_filter_workload` in `perf_test.py`, added by [#12818](https://github.com/seaweedfs/seaweedfs/pull/12818) (still open when this was written), writes the suite's vectors to one more index per placement, each vector with an `author` key, builds the IVF index, and times `{"author": name}` queries for each planted author plus an unfiltered control:

| Variable | Default | Meaning |
|----------|---------|---------|
| `PERF_FILTER_AUTHORS` | `alice=0.1,bob=0.01,carol=0.0001,dave=#5,nobody=#0` | planted authors: a share of the rows or `#` a row count. Here 10%, 1%, 0.01% (at least one row), 5 rows (fewer than `topK`) and no rows. Every other vector gets one of `u0`..`u999` |
| `PERF_FILTER_LOCALITY` | `scattered` | `scattered`: an author's rows sit at random positions; `clustered`: they are consecutive keys, written in the same `PutVectors` calls. Both: `scattered,clustered` |
| `PERF_FILTER_MODES` | `warm` | `warm`: the engine restarted with its default caches; `cold`: restarted with `WEED_VECTOR_READ_CACHE_MB`, `WEED_VECTOR_INDEX_CACHE_MB` and `WEED_VECTOR_METADATA_CACHE_MB` at 0, so every query reads its files again |
| `PERF_FILTER_ROUNDS` | 1 | rounds; each runs every author and placement in turn |

The author placement uses the fixed seed 5, and the vectors the suite's fixed seed 1. Each scenario times `PERF_QUERIES` queries after one untimed call and reports p50/p95, recall@10 against an exact cosine search over the matching rows (numpy), results per query, results without a finite distance, and reads per query: the engine's storage reads and bytes (`SeaweedFS_vector_storage_read_*`, warm only, since a 0 MB read cache removes the counter) and the volume server's requests (`SeaweedFS_volumeServer_request_total`). The engine does not report how many partitions a query probed.

```bash
cd test/s3vectors
pip install -r requirements.txt          # boto3, pytest, numpy
VOLUME_SERVER_IMPL=go VECTOR_QUERY_MODE=single \
PERF_VECTORS=50000 PERF_DIM=128 PERF_CLUSTERS=100 PERF_NOISE=0.3 PERF_INDEX=1 PERF_QUERIES=50 \
PERF_FILTER_LOCALITY=scattered,clustered PERF_FILTER_MODES=warm,cold PERF_FILTER_ROUNDS=2 \
  python3 -m pytest -sv perf_test.py -k filter_workload
```

### Setup

* **Code:** master `a91def90c0` plus the test commits of #12818 (`3480ca8162`), release builds (Go built with go1.26.6), Lance 10.0.0.
* **Host:** AMD Ryzen 7 5700G (8 cores, 16 threads), 62 GB RAM, NVMe, Linux 7.0, every process on it. The host was shared with other builds and tests: the 1-minute load average was 12 to 41 during the 50k run and 15 to 100 during the 200k run.
* **Cluster:** single engine, Go volume server, `cosine`, `topK` 10, 50 timed queries per scenario, 128 dimensions, vectors drawn around 100 centres (`PERF_CLUSTERS=100`, `PERF_NOISE=0.3`), IVF index with the default partitions (224 at 50k, 447 at 200k).
* **Rounds:** two, each running every author and placement in turn; cells show `round 1 / round 2`. The first warm round starts right after the engine restart, so it also fills the caches; the second is the steady state. **The first warm round at 200k coincided with a load spike (load 55 to 97 for its first eight scenarios), so its latencies are not comparable with the rest.**
* **Setup times:** ingest took 12 s per index at 50k; at 200k, 55 s for the scattered index and 248 s for the clustered one, which was loaded during the same load spike. The index builds took 0.7 to 0.8 s at 50k and 2.5 s and 21.4 s at 200k.

Every response carried a `vectors` field, and every distance was finite.

### Results

| 50k, warm | rows | placement | p50 ms | p95 ms | recall@10 (worst) | results (fewest) | storage reads, KB per query | volume requests per query |
|---|---:|---|---:|---:|---|---|---:|---:|
| unfiltered | 50,000 | scattered | 18 / 15 | 47 / 33 | 1.000 (1.0) | 10 (10) | 12.6, 577 / 0.0, 0 | 13 / 0 |
| unfiltered | 50,000 | clustered | 19 / 15 | 47 / 31 | 1.000 (1.0) | 10 (10) | 12.7, 583 / 0.0, 0 | 13 / 0 |
| 10% | 5,000 | scattered | 82 / 86 | 92 / 99 | 1.000 (1.0) | 10 (10) | 0.5, 1 / 0.0, 0 | 0 / 0 |
| 10% | 5,000 | clustered | 86 / 86 | 98 / 127 | 1.000 (1.0) | 10 (10) | 0.2, 1 / 0.0, 0 | 0 / 0 |
| 1% | 500 | scattered | 60 / 53 | 79 / 60 | 0.992 (0.8) | 10 (10) | 0.2, 1 / 0.0, 0 | 0 / 0 |
| 1% | 500 | clustered | 54 / 50 | 63 / 56 | 0.992 (0.9) | 10 (10) | 0.0, 0 / 0.0, 0 | 0 / 0 |
| 0.01% | 5 | scattered | 109 / 98 | 131 / 105 | 1.000 (1.0) | 5 (5) | 0.0, 0 / 0.0, 0 | 0 / 0 |
| 0.01% | 5 | clustered | 123 / 96 | 200 / 111 | 1.000 (1.0) | 5 (5) | 0.0, 0 / 0.0, 0 | 0 / 0 |
| 5 rows | 5 | scattered | 123 / 104 | 217 / 112 | 1.000 (1.0) | 5 (5) | 0.0, 0 / 0.0, 0 | 0 / 0 |
| 5 rows | 5 | clustered | 117 / 243 | 187 / 579 | 1.000 (1.0) | 5 (5) | 0.0, 0 / 0.0, 0 | 0 / 0 |
| none | 0 | scattered | 105 / 155 | 127 / 508 |  | 0 (0) | 0.0, 0 / 0.1, 5 | 0 / 0 |
| none | 0 | clustered | 102 / 167 | 112 / 189 |  | 0 (0) | 0.0, 2 / 0.0, 5 | 0 / 0 |

| 50k, caches off | rows | placement | p50 ms | p95 ms | recall@10 (worst) | results (fewest) | volume requests per query |
|---|---:|---|---:|---:|---|---|---:|
| unfiltered | 50,000 | scattered | 104 / 86 | 133 / 128 | 1.000 (1.0) | 10 (10) | 130 / 130 |
| unfiltered | 50,000 | clustered | 100 / 106 | 134 / 138 | 1.000 (1.0) | 10 (10) | 130 / 130 |
| 10% | 5,000 | scattered | 232 / 119 | 294 / 163 | 1.000 (1.0) | 10 (10) | 431 / 431 |
| 10% | 5,000 | clustered | 211 / 121 | 271 / 182 | 1.000 (1.0) | 10 (10) | 421 / 421 |
| 1% | 500 | scattered | 219 / 86 | 293 / 150 | 0.992 (0.8) | 10 (10) | 430 / 430 |
| 1% | 500 | clustered | 75 / 82 | 158 / 133 | 0.992 (0.9) | 10 (10) | 405 / 405 |
| 0.01% | 5 | scattered | 171 / 359 | 320 / 957 | 1.000 (1.0) | 5 (5) | 833 / 833 |
| 0.01% | 5 | clustered | 163 / 320 | 402 / 1284 | 1.000 (1.0) | 5 (5) | 809 / 809 |
| 5 rows | 5 | scattered | 289 / 142 | 440 / 566 | 1.000 (1.0) | 5 (5) | 833 / 833 |
| 5 rows | 5 | clustered | 139 / 136 | 330 / 209 | 1.000 (1.0) | 5 (5) | 809 / 809 |
| none | 0 | scattered | 143 / 171 | 154 / 729 |  | 0 (0) | 845 / 845 |
| none | 0 | clustered | 140 / 138 | 228 / 429 |  | 0 (0) | 845 / 845 |

At 50k the 0.01% author has 5 rows, like the 5-row author.

| 200k, warm | rows | placement | p50 ms | p95 ms | recall@10 (worst) | results (fewest) | storage reads, KB per query | volume requests per query |
|---|---:|---|---:|---:|---|---|---:|---:|
| unfiltered | 200,000 | scattered | 66 / 40 | 177 / 65 | 1.000 (1.0) | 10 (10) | 31.6, 2322 / 0.0, 0 | 32 / 0 |
| unfiltered | 200,000 | clustered | 96 / 38 | 162 / 64 | 1.000 (1.0) | 10 (10) | 31.6, 2284 / 0.0, 0 | 32 / 0 |
| 10% | 20,000 | scattered | 1211 / 235 | 2219 / 262 | 1.000 (1.0) | 10 (10) | 4.7, 9 / 0.0, 0 | 5 / 0 |
| 10% | 20,000 | clustered | 1269 / 432 | 2580 / 867 | 1.000 (1.0) | 10 (10) | 1.2, 3 / 0.0, 0 | 1 / 0 |
| 1% | 2,000 | scattered | 955 / 240 | 2059 / 652 | 1.000 (1.0) | 10 (10) | 2.5, 6 / 0.0, 0 | 3 / 0 |
| 1% | 2,000 | clustered | 1590 / 211 | 2452 / 238 | 1.000 (1.0) | 10 (10) | 0.1, 0 / 0.0, 0 | 0 / 0 |
| 0.01% | 20 | scattered | 3140 / 532 | 5317 / 1362 | 0.972 (0.7) | 10 (10) | 0.5, 39 / 0.0, 0 | 1 / 0 |
| 0.01% | 20 | clustered | 1743 / 425 | 3181 / 765 | 0.968 (0.8) | 10 (10) | 0.2, 42 / 0.0, 0 | 0 / 0 |
| 5 rows | 5 | scattered | 2123 / 451 | 3943 / 674 | 1.000 (1.0) | 5 (5) | 0.0, 0 / 0.0, 0 | 0 / 0 |
| 5 rows | 5 | clustered | 454 / 432 | 1256 / 652 | 1.000 (1.0) | 5 (5) | 0.0, 0 / 0.0, 0 | 0 / 0 |
| none | 0 | scattered | 403 / 400 | 466 / 1014 |  | 0 (0) | 0.0, 0 / 0.0, 0 | 0 / 0 |
| none | 0 | clustered | 403 / 442 | 710 / 1277 |  | 0 (0) | 0.0, 0 / 0.0, 0 | 0 / 0 |

| 200k, caches off | rows | placement | p50 ms | p95 ms | recall@10 (worst) | results (fewest) | volume requests per query |
|---|---:|---|---:|---:|---|---|---:|
| unfiltered | 200,000 | scattered | 266 / 79 | 1107 / 270 | 1.000 (1.0) | 10 (10) | 200 / 200 |
| unfiltered | 200,000 | clustered | 309 / 113 | 1405 / 440 | 1.000 (1.0) | 10 (10) | 199 / 199 |
| 10% | 20,000 | scattered | 279 / 295 | 1678 / 990 | 1.000 (1.0) | 10 (10) | 1401 / 1401 |
| 10% | 20,000 | clustered | 1051 / 258 | 1767 / 1175 | 1.000 (1.0) | 10 (10) | 1397 / 1397 |
| 1% | 2,000 | scattered | 291 / 452 | 1177 / 1284 | 1.000 (1.0) | 10 (10) | 1401 / 1401 |
| 1% | 2,000 | clustered | 209 / 309 | 1117 / 769 | 1.000 (1.0) | 10 (10) | 1382 / 1382 |
| 0.01% | 20 | scattered | 471 / 550 | 1708 / 991 | 0.972 (0.7) | 10 (10) | 2888 / 2889 |
| 0.01% | 20 | clustered | 632 / 455 | 3055 / 1321 | 0.968 (0.8) | 10 (10) | 2839 / 2838 |
| 5 rows | 5 | scattered | 1021 / 413 | 2178 / 569 | 1.000 (1.0) | 5 (5) | 3002 / 3002 |
| 5 rows | 5 | clustered | 525 / 434 | 1520 / 1027 | 1.000 (1.0) | 5 (5) | 2977 / 2977 |
| none | 0 | scattered | 472 / 472 | 1022 / 1086 |  | 0 (0) | 3015 / 3015 |
| none | 0 | clustered | 427 / 464 | 1466 / 748 |  | 0 (0) | 3015 / 3015 |

What the numbers show:

* **A filter costs more than the vector search, even when nothing has to be read.** With warm caches the filtered queries read almost nothing from storage (under 5 reads per query in the first round, 0.1 or fewer in the second), yet at 50k they took 50 to 86 ms against 15 ms unfiltered, and at 200k 211 to 532 ms against 38 to 40 ms. The prefilter evaluates the filter over every row's metadata.
* **With the caches off, a filter reads the metadata of the whole index.** 405 to 431 volume server requests per query at 50k and 1,382 to 1,401 at 200k, for 10% and 1% alike, against 130 and 200 unfiltered.
* **Few or no matches cost an exact scan on top.** When the index search comes back short (5 rows, no rows, and, judging by its read count, most queries of the 20-row author), the engine re-runs the query as an exact scan ([#12802](https://github.com/seaweedfs/seaweedfs/pull/12802)). With the caches off that doubled the requests (809 to 845 at 50k, 2,838 to 3,015 at 200k). Warm, a query with no match took 102 to 167 ms at 50k and 400 to 442 ms at 200k, more than the 1% filter.
* **Results are complete.** The 5-row author returned all 5 rows and recall 1.000, no-match queries returned 0 vectors, and the 20-row author at 200k returned 10 results on every query.
* **Recall stays approximate when the probes find `topK` rows.** The 20-row author at 200k got recall 0.968 to 0.972, the worst query 0.7, and the 1% author at 50k 0.992. The fallback does not run when 10 rows come back.
* **Placement made no consistent difference.** Scattered and clustered rows read the same metadata and gave latencies within the round-to-round spread. With the caches warm, clustered rows needed fewer storage reads in the first round (1.2 against 4.7 per query for 10% at 200k), but both rounded to nothing once the cache was full.

### With indexed metadata keys

Measured at 50,000 rows through the S3 Vectors API, on the branch of [#12813](https://github.com/seaweedfs/seaweedfs/pull/12813): 128 dimensions, cosine, 100 clusters, an `author` key spread across them, one engine and a Go volume server, release builds. Two indexes hold the same rows, one with `author` indexed. Warm, top-10, 20 queries per row, two rounds with all rows interleaved in each.

| author (matching rows) | without the index, p50 ms | with the index, p50 ms | recall@10 without → with |
|---|---|---|---|
| 10% (5,000) | 113.5 / 110.7 | 12.2 / 23.4 | 1.000 → 1.000 |
| 1% (500) | 92.3 / 106.1 | 23.4 / 23.4 | 1.000 → 0.995 |
| 62 rows | 67.1 / 52.4 | 14.0 / 14.3 | 0.815 → 1.000 |
| 44 rows | 55.3 / 100.0 | 19.9 / 13.3 | 0.845 → 1.000 |
| 5 rows | 151.1 / 167.0 | 13.3 / 21.8 | 1.000 → 1.000 |
| no filter | 7.8 / 10.8 | | |

Up to 256 matching rows the indexed path scores the matches exactly, which is why recall reaches 1.000 there. Above that both search the vector index; the two indexes trained their vector indexes separately, so recall there can differ between them.

Counting a key's matches through its index ([#12820](https://github.com/seaweedfs/seaweedfs/pull/12820)), measured on a local table of 2M rows (warm, two rounds): 1.2 to 2.9 ms in one segment, 2 to 5 ms in 16 segments, 9 to 14 ms in 65 segments, and 0.4 to 1.5 ms when it stops at 256 matches.

### Skipping data the indexes do not cover

[Indexed-only search](S3-Vectors-API#search-indexed-data-only) can reduce work when new writes leave fragments outside the indexes. The engine can still score covered fragments exactly when a query is selective or the approximate search returns too few results. The measurements above use the default mode, which also searches uncovered fragments.

### Prototype: 256 to 2,000 matching rows

**These numbers come from a prototype, not from master.** They were measured with a local benchmark that calls the engine's query code on a Lance table in the engine's schema, built from master `4ac3633f1c` with a prototype patch that adds a typed `author` column with a `LABEL_LIST` scalar index next to the JSON metadata. It predates [indexed metadata keys](#with-indexed-metadata-keys), which ship paths 2 and 3: path 3 up to 256 matching rows, path 2 above.

* **Data:** 200,000 × 128 vectors around 100 centres (noise 0.3, numpy seed 1), written as 400 fragments of 500 rows; IVF with 447 partitions, 45 to 180 probed. Authors with 256, 500, 1,000 and 2,000 rows, either at random positions (scattered) or as consecutive rows (clustered).
* **Paths:** 1. the JSON prefilter as the gateway sends it, plus IVF (master's path); 2. the scalar index as the prefilter, plus IVF; 3. the scalar index to find the matching rows, then exact scoring of every one of them. Paths 1 and 2 had the short-result fallback on; it never fired here, since every query returned 10 rows.
* **Runs:** two rounds, each running every path, author and placement in turn; cells show `round 1 / round 2` for p50, and round 1 for reads and bytes (from Lance's I/O counters). Warm: 50 queries per scenario on one open table. Cold: 20 queries, each on a fresh Lance session (no index or metadata cache; the OS page cache stays warm). Recall@10 is against an exact search over the matching rows, with the worst query in brackets. The host's load average was 21 to 67.

| 200k, warm | placement | 1. JSON prefilter + IVF | 2. scalar index prefilter + IVF | 3. scalar lookup + exact scoring | count through the scalar index |
|---:|---|---|---|---|---|
| 256 | scattered | 196.9 / 221.9 ms, recall 0.990 (0.9), 429 reads, 14.25 MB | 9.2 / 3.2 ms, recall 0.990 (0.9), 10 reads, 0.03 MB | 25.7 / 9.4 ms, recall 1.000 (1.0), 265 reads, 0.16 MB | 1.5 / 0.6 ms |
| 256 | clustered | 241.5 / 177.4 ms, recall 0.950 (0.7), 417 reads, 14.11 MB | 2.6 / 3.4 ms, recall 0.950 (0.7), 1 reads, 0.00 MB | 5.2 / 4.5 ms, recall 1.000 (1.0), 2 reads, 0.14 MB | 0.4 / 0.7 ms |
| 500 | scattered | 229.0 / 188.3 ms, recall 1.000 (1.0), 412 reads, 12.32 MB | 5.2 / 4.1 ms, recall 1.000 (1.0), 10 reads, 0.03 MB | 16.8 / 13.8 ms, recall 1.000 (1.0), 497 reads, 0.30 MB | 0.8 / 0.8 ms |
| 500 | clustered | 268.5 / 179.8 ms, recall 0.998 (0.9), 402 reads, 12.30 MB | 5.6 / 3.4 ms, recall 0.998 (0.9), 2 reads, 0.01 MB | 7.7 / 4.6 ms, recall 1.000 (1.0), 4 reads, 0.26 MB | 0.4 / 0.4 ms |
| 1,000 | scattered | 252.9 / 188.0 ms, recall 0.998 (0.9), 411 reads, 12.32 MB | 4.1 / 5.3 ms, recall 0.998 (0.9), 10 reads, 0.03 MB | 33.6 / 18.8 ms, recall 1.000 (1.0), 962 reads, 0.63 MB | 1.8 / 0.9 ms |
| 1,000 | clustered | 255.6 / 182.5 ms, recall 0.998 (0.9), 403 reads, 12.30 MB | 2.5 / 3.3 ms, recall 0.998 (0.9), 3 reads, 0.01 MB | 7.4 / 5.0 ms, recall 1.000 (1.0), 6 reads, 0.52 MB | 0.9 / 0.6 ms |
| 2,000 | scattered | 241.1 / 179.3 ms, recall 1.000 (1.0), 410 reads, 12.32 MB | 4.4 / 4.0 ms, recall 1.000 (1.0), 10 reads, 0.03 MB | 32.8 / 20.2 ms, recall 1.000 (1.0), 1855 reads, 1.36 MB | 1.7 / 0.6 ms |
| 2,000 | clustered | 276.6 / 186.2 ms, recall 1.000 (1.0), 404 reads, 12.31 MB | 2.6 / 3.6 ms, recall 1.000 (1.0), 4 reads, 0.01 MB | 14.1 / 4.5 ms, recall 1.000 (1.0), 8 reads, 1.04 MB | 0.8 / 0.5 ms |

| 200k, cold | placement | 1. JSON prefilter + IVF | 2. scalar index prefilter + IVF | 3. scalar lookup + exact scoring | count through the scalar index |
|---:|---|---|---|---|---|
| 256 | scattered | 265.1 / 190.8 ms, recall 0.995 (0.9), 1331 reads, 24.56 MB | 11.3 / 9.9 ms, recall 0.995 (0.9), 149 reads, 10.69 MB | 12.4 / 14.3 ms, recall 1.000 (1.0), 469 reads, 0.95 MB | 1.9 / 2.8 ms |
| 256 | clustered | 286.9 / 208.0 ms, recall 0.940 (0.7), 1312 reads, 24.40 MB | 20.0 / 10.1 ms, recall 0.940 (0.7), 122 reads, 10.49 MB | 11.4 / 6.4 ms, recall 1.000 (1.0), 14 reads, 0.17 MB | 2.5 / 2.0 ms |
| 500 | scattered | 244.1 / 194.8 ms, recall 1.000 (1.0), 1331 reads, 24.55 MB | 8.0 / 10.5 ms, recall 1.000 (1.0), 149 reads, 10.69 MB | 20.2 / 18.6 ms, recall 1.000 (1.0), 812 reads, 1.55 MB | 1.8 / 2.6 ms |
| 500 | clustered | 262.4 / 202.0 ms, recall 1.000 (1.0), 1313 reads, 24.40 MB | 6.6 / 9.6 ms, recall 1.000 (1.0), 125 reads, 10.50 MB | 4.7 / 7.4 ms, recall 1.000 (1.0), 18 reads, 0.30 MB | 1.4 / 2.5 ms |
| 1,000 | scattered | 371.0 / 197.2 ms, recall 0.995 (0.9), 1330 reads, 24.55 MB | 11.4 / 9.3 ms, recall 0.995 (0.9), 147 reads, 10.69 MB | 63.0 / 22.1 ms, recall 1.000 (1.0), 1356 reads, 2.20 MB | 2.2 / 2.4 ms |
| 1,000 | clustered | 223.8 / 202.3 ms, recall 1.000 (1.0), 1317 reads, 24.40 MB | 7.3 / 8.6 ms, recall 1.000 (1.0), 129 reads, 10.50 MB | 5.6 / 7.3 ms, recall 1.000 (1.0), 22 reads, 0.57 MB | 2.5 / 2.6 ms |
| 2,000 | scattered | 236.5 / 191.1 ms, recall 1.000 (1.0), 1330 reads, 24.55 MB | 8.8 / 10.3 ms, recall 1.000 (1.0), 150 reads, 10.69 MB | 33.7 / 33.7 ms, recall 1.000 (1.0), 2272 reads, 3.03 MB | 1.8 / 3.1 ms |
| 2,000 | clustered | 208.9 / 433.0 ms, recall 1.000 (1.0), 1318 reads, 24.41 MB | 6.5 / 39.8 ms, recall 1.000 (1.0), 131 reads, 10.51 MB | 4.6 / 24.3 ms, recall 1.000 (1.0), 26 reads, 1.09 MB | 1.3 / 7.4 ms |

* **Exact scoring (3) had recall 1.000 throughout; IVF (1 and 2) had 0.94 to 1.000**, the worst query 0.7, at 256 clustered rows.
* **The cost of exact scoring depends on where the rows are.** It reads about one request per matching row when they are scattered (265 reads at 256 rows, 1,855 at 2,000, warm) and a handful when they are clustered (2 to 8 warm). Warm, that was 9 to 34 ms scattered against 4.5 to 14 ms clustered.
* **Against the scalar-index IVF (2)**, which took 2.5 to 9 ms warm and 6.5 to 40 ms cold whatever the placement, exact scoring of clustered rows was 1 to 12 ms slower warm and faster in every cold cell, while exact scoring of scattered rows was 3 to 8 times slower warm and 1.8 to 5.5 times slower cold at 500 to 2,000 matches.
* **Counting the matches through the scalar index took 0.4 to 7.4 ms**, so a planner can afford to count before choosing a path.
* **Path 1, today's JSON prefilter, took 177 to 277 ms warm and 191 to 433 ms cold** in this band, reading the whole metadata (12 to 14 MB warm, 24 MB cold) regardless of placement.
