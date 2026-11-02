# S3 Vector Bucket Performance

Measured numbers for [[S3 Vector Bucket]]s, and how to reproduce them with the perf suite that ships in the repository.

## The perf suite

`test/s3vectors/perf_test.py` starts a local cluster (master, volume server, filer, S3 gateway and `weed-vector`), loads random vectors through the S3 Vectors API and times every data-plane operation. It checks correctness, not speed: recall is checked against an exact search done in the client, and every listing must return every vector.

```bash
cd test/s3vectors
pip install -r requirements.txt          # boto3, pytest
make perf                                # builds weed, weed-vector and weed-volume, then runs the suite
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
| `PERF_REPORT` | `perf-results.json` in the cluster directory | where the JSON report goes |
| `VOLUME_SERVER_IMPL` | `go,rust` | which volume server(s) to run against |

Each scenario starts with one untimed call, and the throughput scenario creates and warms its clients before the timer starts. The suite prints a summary and writes all numbers to the JSON report.

## Results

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

* **Queries scan every vector.** No approximate index is built, so latency grows with the size of the index: going from 10k × 128 to 50k × 384 (15 times the data) raised the median query from about 22 ms to about 55 ms. Recall is 1.000 throughout.
* **Throughput grows with clients until the index gets large.** At 10k × 128, 8 clients reach about 285 queries/s; at 50k × 384 throughput levels off between 4 and 8 clients at 55 to 65 queries/s.
* **Parallel listing scales.** `ListVectors` with 16 segments read the whole index 5 to 11 times faster than one sequential listing.
* **Ingest is steady.** Batch latency did not grow from the first to the last tenth of the load (for example 283 ms → 272 ms at 50k × 384).
* **No consistent difference between the volume servers.** The largest gap, the filtered query at 50k × 384 (82 ms on Go, 45 ms on Rust), goes the other way at 10k × 128 (40 ms against 51 ms).

## Beyond one engine

The open-source gateway sends every query to one `weed-vector` engine at a time, so every number above comes from a single engine. The [SeaweedFS Enterprise](https://seaweedfs.com/) version adds distributed vector querying: each index is placed on groups of engines, a query goes to one group, each engine in that group searches its share of the index, and the gateway merges the results. When an engine is lost, queries keep returning the same results from the remaining engines.

The numbers below were measured with an Enterprise build that includes a fix on its way into the Enterprise version. Before it, each query was searched by a single engine of the group, which re-read the whole index through the S3 gateway on every query.

Setup: one 16-core x86_64 host, shared with other work, with every process on it, including four search engines; Go volume server, `cosine` metric, top-10. Three configurations, each run twice (the cells show both runs):

* **Single engine**: the open-source `weed-vector`.
* **4 groups of 1**: each query goes to one engine, and queries are spread over the four.
* **1 group of 4**: each query is split over all four engines, each searching a quarter of the index.

| 50k × 384 | Single engine | 4 groups of 1 | 1 group of 4 |
|---|---:|---:|---:|
| Query top-10, p50 / p95 | 66 / 113 ms, 57 / 82 ms | 28 / 80 ms, 40 / 69 ms | 21 / 68 ms, 20 / 64 ms |
| Query with a 10% filter, p50 | 74 ms, 125 ms | 61 ms, 95 ms | 25 ms, 26 ms |
| Queries/s with 1 / 4 / 8 clients | 28 / 50 / 56, 19 / 56 / 62 | 35 / 63 / 65, 29 / 69 / 69 | 47 / 57 / 61, 48 / 63 / 65 |

| 200k × 384 | Single engine | 4 groups of 1 | 1 group of 4 |
|---|---:|---:|---:|
| Query top-10, p50 / p95 | 81 / 105 ms, 84 / 113 ms | 71 / 110 ms, 70 / 107 ms | 57 / 89 ms, 62 / 88 ms |
| Query with a 10% filter, p50 | 380 ms, 316 ms | 249 ms, 290 ms | 73 ms, 78 ms |
| Queries/s with 1 / 4 / 8 clients | 12 / 16 / 17, 10 / 13 / 14 | 14 / 19 / 18, 13 / 20 / 18 | 14 / 17 / 17, 17 / 18 / 17 |

Recall@10 was 1.000 in every run, filtered queries included.

* **Splitting a query cuts its latency.** With one group of four engines, the filtered query took about 75 ms instead of 316 to 380 ms at 200k × 384, and 25 ms instead of 74 to 125 ms at 50k × 384; one client ran about 48 queries/s instead of 19 to 28 at 50k × 384.
* **Spreading queries keeps up with one engine.** Four groups of one engine matched or beat the single engine's median latency and its throughput at both sizes.
* **Throughput at 4 to 8 clients is bound by this host's CPU.** All engines shared the same 16 cores, so no configuration went far beyond the single engine with 4 or 8 clients. Engines on separate hosts were not measured.

## The read cache

`weed-vector` keeps reads of an index's data files in memory, 512 MiB by default (`--read-cache-mb`, `WEED_VECTOR_READ_CACHE_MB`; `0` disables it). The results above ran with the default. The same 50k × 384 index on the Go volume server, with the cache off and on, run alternately twice:

| | Cache off (`0`) | Cache 512 MiB |
|---|---:|---:|
| Query top-10, p50 | 127 ms, 127 ms | 48 ms, 36 ms |
| Query with a 10% filter, p50 | 233 ms, 233 ms | 71 ms, 48 ms |
| GetVectors, 100 keys, p50 | 332 ms, 319 ms | 59 ms, 76 ms |
| Queries/s with 1 / 4 / 8 clients | 7.5 / 11.5 / 12.2, 7.8 / 11.6 / 11.9 | 19 / 59 / 59, 26 / 50 / 50 |

Without the cache, every query reads the index's files back through the S3 gateway and the volume server. The cache cut median query latency to about a third and raised throughput about four to five times, even though other work loaded the host more during the cached runs (load average 19 to 21, against 6 to 10).

This index holds about 77 MB of raw vector data (50,000 × 384 × 4 bytes), well inside the default cache. An index larger than the cache was not measured.
