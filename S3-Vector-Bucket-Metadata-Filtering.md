# S3 Vector Bucket Metadata Filtering

A `QueryVectors` call can take a `filter` on the metadata stored with each vector. Only vectors whose metadata matches are candidates for the `topK` nearest. This page covers the filter syntax, how values match, how a filtered query runs, and what it costs. For the rest of the API see [[S3 Vectors API]]; for setup see [[S3 Vector Bucket]].

```python
s3v.query_vectors(
    vectorBucketName="media", indexName="movies",
    queryVector={"float32": [0.15, 0.85, 0.15]}, topK=10,
    filter={"$and": [{"genre": "scifi"}, {"year": {"$gte": 1978}}]},
    returnDistance=True, returnMetadata=True,
)
```

A filter only narrows a query. It is not access control: see [[S3 Vector Bucket Security]].

## Writing filters

| Filter | Matches |
|--------|---------|
| `{"genre": "scifi"}` | `genre` equals `"scifi"`, or is an array that holds `"scifi"` |
| `{"genre": {"$eq": "scifi"}}`, `{"$ne": ...}` | equal / not equal; for an array, holds / does not hold the value |
| `{"year": {"$gt": 1977}}`, `$gte`, `$lt`, `$lte` | numeric comparison; the operand must be a number (`$gt expects a number`) |
| `{"genre": {"$in": ["drama", "western"]}}`, `$nin` | equal to (for an array, holds) one of / none of the values |
| `{"tags": {"$exists": true}}` | the key is present (or absent, with `false`) |
| `{"$and": [ ... ]}`, `{"$or": [ ... ]}` | all / any of the sub-filters |
| `{"genre": "scifi", "year": 2014}` | several keys in one object: all must match |

* An unknown operator is rejected (`unsupported operator $regex`).
* A filter holds up to 100 constraints, one per comparison on a field: `{"year": 1979}` is one, `{"year": {"$gte": 1970, "$lt": 1980}}` two, and `$and` / `$or` add none of their own.

## How values match

* **Arrays match by their elements.** With `"tags": ["space", "classic"]`, `{"tags": "space"}`, `{"tags": {"$eq": "classic"}}` and `{"tags": {"$in": ["prison", "space"]}}` all match. `$ne` and `$nin` are their opposites, so `{"tags": {"$ne": "space"}}` does not match. `$gt`, `$gte`, `$lt` and `$lte` do not look inside arrays: `{"scores": {"$gt": 2}}` does not match `"scores": [1, 2.5]`.
* **Types are compared strictly**, inside arrays too. `1`, `"1"`, `true` and `"true"` are four different values: `{"scores": 1}` matches `[1, 2.5]` but not `["1", "2.5"]`, and `{"flags": true}` matches `[true]` but not `["true"]`. `{"a": 7}` matches `"a": 7` and not `"a": "7"`, and `{"a": false}` matches only `false`.
* **A missing key** matches no `$eq`, `$in` or comparison, and matches every `$ne` and `$nin`: `{"a": {"$ne": "x"}}` and `{"a": {"$nin": ["x", 7]}}` both return vectors that have no `a`, including vectors with no metadata at all. `{"a": {"$exists": false}}` returns only those. A filter on a key that no vector has returns nothing for `$eq`, and every vector for `$ne`.
* **`null`** can be stored (`"a": null`), and `GetVectors` returns it. Such a vector counts as having the key (`$exists: true`) and matches `$ne` and `$nin` of a string or number. A filter cannot test for null: `{"a": null}` and `{"a": {"$ne": null}}` are rejected with `unsupported filter operand <nil>`.
* **An empty array** (`"a": []`) has the key and holds nothing, so it matches `$exists: true`, `$ne` and `$nin`, and no `$eq` or `$in`. `{"a": {"$in": []}}` matches nothing.
* **Nested objects are not searched.** A dotted path such as `{"info.lang": "fr"}` matches nothing, and `{"info": {"lang": "fr"}}` is rejected with `unsupported operator lang`. A vector whose `a` is an object matches `$exists: true` and `$ne`.
* **Non-filterable keys** (`nonFilterableMetadataKeys` on `CreateIndex`) are stored and returned with `returnMetadata`, but a filter on one is rejected: `metadata key "private" is not filterable`.
* Array matching needs a gateway and a `weed-vector` of the same release. With an older `weed-vector`, a number or boolean can also match a string element with the same text.

The cases in this section were checked through the S3 API on master `a91def90c0`.

## How a filtered query runs

`weed-vector` turns the filter into a predicate on the Lance table's metadata column and hands it to Lance as a **prefilter**: the set of matching rows is worked out first, and the vector search then only scores rows in that set.

* **The prefilter reads every row's metadata.** In Lance's query plan for a 1% filter on 50,000 rows (master `4ac3633f1c`), building the set of matching rows read the metadata of all 100 fragments, 3.0 MB, and took 34.5 of the query's 36.5 ms; the vector search took about 1 ms. Through the S3 API on master `a91def90c0`, a filtered query with the engine's caches off made 3 to 7 times the volume server requests of an unfiltered one (430 against 130 at 50,000 rows, 1,400 against 200 at 200,000), and with the caches warm a filtered query took 50 to 86 ms against 15 ms unfiltered at 50,000 rows, whether 10% or 1% of the rows matched.
* **Without a vector index** the search is exact: every matching row is scored.
* **With a vector index (IVF)** the search scores matching rows only in the partitions it probes (see [[S3 Vector Bucket#how-it-works]] for how many). Unfiltered, this is why a `topK` near the size of the index returns fewer vectors than exist: 4,000 vectors in 63 partitions with `topK` 4000 returned 1,924 to 2,071.
* **A short filtered answer falls back to an exact scan** ([#12802](https://github.com/seaweedfs/seaweedfs/pull/12802)). When a filtered query through the index returns fewer than `topK` vectors, or a vector without a finite distance, the engine runs it again as an exact scan of the data the index search covered, which on a single engine is the whole index. On the 4,000-vector index above, a filter that 400 vectors matched returned all 400 for `topK` 500, and a filter that 5 matched returned all 5 with finite distances for `topK` 10, on 5 of 5 queries each. The scan costs another pass over the table: with the caches off, a query whose filter matched 5 rows or none made about twice the volume server requests of a 1% filter (833 against 430 at 50,000 rows, 3,000 against 1,400 at 200,000).

### Recall at low match counts

The fallback only runs when the answer is short. When the probed partitions hold `topK` matching rows, those are returned even if better matches sit in partitions that were not probed, so recall can drop below 1 when few rows match. Measured through the S3 API on master `a91def90c0`, 128 dimensions, cosine, `topK` 10, 50 queries, recall@10 against an exact search over the matching rows:

| Rows | Matching rows | Recall@10 (worst query) | Results per query |
|---:|---:|---|---:|
| 50,000 | 5,000 (10%) | 1.000 (1.0) | 10 |
| 50,000 | 500 (1%) | 0.992 (0.8 to 0.9) | 10 |
| 50,000 | 5 | 1.000 (1.0) | 5 |
| 200,000 | 20,000 (10%) | 1.000 (1.0) | 10 |
| 200,000 | 2,000 (1%) | 1.000 (1.0) | 10 |
| 200,000 | 20 (0.01%) | 0.968 to 0.972 (0.7 to 0.8) | 10 |
| 200,000 | 5 | 1.000 (1.0) | 5 |
| 50,000 and 200,000 | 0 | | 0 |

Before #12802, a 20-row filter at 200,000 rows returned 7.8 results out of 10 on average, with recall 0.73, in a local benchmark of the engine's query code on master `4ac3633f1c`.

## Performance

Median latency of a filtered query through the S3 API on master `a91def90c0`, single engine, Go volume server, 128 dimensions, cosine, IVF index, `topK` 10, second of two rounds, on a shared host (load average 14 to 37 in these rounds). [[S3 Vector Bucket Performance#filtered-queries]] has the full tables, the first rounds, the commands and the setup.

| Filter | 50k, warm | 50k, caches off | 200k, warm | 200k, caches off |
|---|---:|---:|---:|---:|
| none | 15 ms | 86 to 106 ms | 38 to 40 ms | 79 to 113 ms |
| 10% of rows | 86 ms | 119 to 122 ms | 235 to 432 ms | 258 to 295 ms |
| 1% | 50 to 53 ms | 82 to 86 ms | 211 to 240 ms | 309 to 452 ms |
| 0.01% (20 rows) | | | 425 to 532 ms | 455 to 550 ms |
| 5 rows | 96 to 243 ms | 136 to 359 ms | 432 to 451 ms | 413 to 434 ms |
| no rows | 156 to 167 ms | 139 to 171 ms | 400 to 442 ms | 464 to 472 ms |

The ranges cover the two placements of the matching rows, scattered over the index or written together; neither was consistently faster. At 50,000 rows the 0.01% author has 5 rows and is in the "5 rows" line.

## Limits

The limits on metadata size, filterable metadata, `nonFilterableMetadataKeys` and filter constraints are in [[S3 Vector Bucket#limits]].
