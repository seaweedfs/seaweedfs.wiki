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

## Beyond one engine

The open-source gateway sends every query to one `weed-vector` engine at a time. Every number above comes from a single engine, and the numbers in this section are measured without a vector index. The [SeaweedFS Enterprise](https://seaweedfs.com/) version adds distributed vector querying: each index is placed on groups of engines, a query goes to one group, each engine in that group searches its share of the index, and the gateway merges the results. The Enterprise engines read the Lance files straight from the filers and volume servers; at the time of these runs the open-source engine still went through the gateway. When an engine is lost, queries keep returning the same results from the remaining engines.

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
