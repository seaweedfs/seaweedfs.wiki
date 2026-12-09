# S3 Vectors API

What the SeaweedFS S3 Vectors API supports, and where it differs from AWS. For setup see [[S3 Vector Bucket]]; for permissions see [[S3 Vector Bucket Security]].

## Operations

Requests go to the S3 port, signed with SigV4 for the service `s3vectors`. Use an AWS CLI or SDK `s3vectors` client with its endpoint set to the SeaweedFS S3 address; every example on these pages was run with the AWS CLI and boto3.

| Operation | Supported |
|-----------|-----------|
| `CreateVectorBucket`, `GetVectorBucket`, `ListVectorBuckets`, `DeleteVectorBucket` | yes |
| `PutVectorBucketPolicy`, `GetVectorBucketPolicy`, `DeleteVectorBucketPolicy` | yes |
| `CreateIndex`, `GetIndex`, `ListIndexes`, `DeleteIndex` | yes |
| `UpdateIndexMode`, `PutVectorBucketDefaultIndexMode` | from 4.58, `ENHANCED` only, see [Index mode](#index-mode) |
| `UpdateMetadataConfiguration` | from 4.58, see [Text-search fields](#text-search-fields) |
| `PutVectors`, `GetVectors`, `ListVectors`, `DeleteVectors`, `QueryVectors` | yes |
| `TagResource`, `UntagResource`, `ListTagsForResource` | yes, see [Tags](#tags) |

Every bucket and index can be addressed by name or by ARN. ARNs always use region `us-east-1` and account `000000000000`, e.g. `arn:aws:s3vectors:us-east-1:000000000000:bucket/media/index/movies`; an ARN with another partition, region or account, or a name that disagrees with the ARN, is rejected with `ValidationException`. The region a request is signed for is not checked.

## Vector buckets

* **Names**: 3 to 63 characters, lowercase letters, digits and hyphens, starting and ending with a letter or digit.
* **Deleting** a bucket that still has indexes fails with `ConflictException`.
* **Encryption**: with `encryptionConfiguration` `{"sseType": "AES256"}`, every object of the bucket's indexes is written with SSE-S3: `HeadObject` on them shows `ServerSideEncryption: AES256`, and queries work as in an unencrypted bucket. `GetVectorBucket` returns the setting. It needs an SSE-S3 key on the S3 gateway (`s3.sse.kek` or `s3.sse.key` in `security.toml`; `weed mini` creates one); without a key, `CreateVectorBucket` is refused with `AES256 encryption needs an SSE-S3 key on the S3 gateway: set s3.sse.kek or s3.sse.key in security.toml`. `weed-vector` writes the index files itself and needs the same key, or index operations on the bucket are refused with `ValidationException: the bucket encrypts with SSE-S3, which needs s3.sse.kek or s3.sse.key for the engine as for the S3 gateway`; with `weed mini`, pass it the generated one (see [[S3 Vector Bucket#running-the-engine]]). `aws:kms` is rejected with `unsupported sseType "aws:kms"`.
* A vector bucket is a table bucket with format `LANCE`, and its objects are visible through the S3 API under `vector/<index>/`.

## Indexes

```python
s3v.create_index(
    vectorBucketName="media", indexName="movies",
    dataType="float32", dimension=384, distanceMetric="cosine",
    metadataConfiguration={"nonFilterableMetadataKeys": ["description"]},
)
```

* **Names**: lowercase letters, digits, `-` and `_`, starting with a letter or digit. The AWS CLI and SDKs require 3 to 63 characters before sending.
* **`dataType`**: `float32` only (`only float32 vectors are supported`).
* **`dimension`**: 1 to 4096 (`dimension must be 1..=4096`).
* **`nonFilterableMetadataKeys`**: up to 10 keys of 1 to 63 characters. Those keys are stored and returned, but a filter that names one is rejected with `metadata key "description" is not filterable`.
* **`textSearchConfigurations`**: from 4.58, see [Text-search fields](#text-search-fields).
* Deleting an index removes its vectors. An index created again under the same name starts empty and may have a different dimension or metric.

### Index mode

Every index runs as an AWS `ENHANCED` index: it prefilters by metadata and has the `ENHANCED` [metadata limits](#writing-vectors). `GetIndex` returns `indexMode: ENHANCED` and `GetVectorBucket` returns `defaultIndexMode: ENHANCED`; `ListVectorBuckets` summaries leave it out, as on AWS.

* **`UpdateIndexMode`** with `indexMode` `ENHANCED`, and **`PutVectorBucketDefaultIndexMode`** with `defaultIndexMode` `ENHANCED`, succeed with an empty 200 response and change nothing, so tools that switch older AWS indexes to `ENHANCED` work unchanged.
* `CLASSIC`, a missing mode or any other value is rejected with `ValidationException`, e.g. `indexMode "CLASSIC" is not supported: every index uses ENHANCED`. A missing index or bucket returns `NotFoundException`.
* They check the actions `s3vectors:UpdateIndexMode` on the index and `s3vectors:PutVectorBucketDefaultIndexMode` on the bucket.

### Text-search fields

From 4.58, an index can name up to 10 metadata keys whose text is kept searchable, in `metadataConfiguration.textSearchConfigurations` on `CreateIndex`, or later with `UpdateMetadataConfiguration` (boto3 1.44.4 or later). `QueryVectors` searches them with `queryTexts` once they are `ACTIVE` (see [Text and hybrid queries](#text-and-hybrid-queries)).

```python
s3v.create_index(
    vectorBucketName="media", indexName="movies",
    dataType="float32", dimension=384, distanceMetric="cosine",
    metadataConfiguration={"textSearchConfigurations": [
        {"metadataKey": "title", "language": "en"}, {"metadataKey": "plot"}]},
)
s3v.update_metadata_configuration(
    vectorBucketName="media", indexName="movies",
    add={"textSearchConfigurations": [{"metadataKey": "review", "language": "de"}]},
)
s3v.get_index(vectorBucketName="media", indexName="movies")["index"]["metadataConfiguration"]["textSearchConfigurations"]
# [{"metadataKey": "review", "language": "de", "status": "BUILDING"},
#  {"metadataKey": "title", "language": "en", "status": "ACTIVE"},
#  {"metadataKey": "plot", "status": "ACTIVE"}]
```

* **`metadataKey`**: 1 to 63 characters, each key once. The key may also be in `nonFilterableMetadataKeys`.
* **`language`**: `en`, `fr`, `es`, `pt`, `it`, `de` or `nl` analyzes the text with that language's stemming and stop words; without `language` the text is only split into lowercase words. `zh`, `ja` and `ko`, which AWS accepts, are refused with `language zh is not supported yet`; any other code with `unknown language "xx"`.
* **`status`** in `GetIndex`: fields created with the index are `ACTIVE` at once. A field added later is `BUILDING` until its text index has been built.
* **`UpdateMetadataConfiguration`** takes exactly one of `add` (entries with `metadataKey` and `language`) or `delete` (entries with `metadataKey`), and returns the `indexArn`. Adding a key that is already a field with another language, deleting a key that is not a field, or going over 10 fields is refused with `ValidationException`, e.g. `title is already a text-search field`. An add the index already holds exactly succeeds, so a retried add is safe. A deleted field leaves `GetIndex` at once.
* While a field is `BUILDING` or being removed, or while `CreateIndex` has not finished the index, `UpdateMetadataConfiguration` is refused with `ConflictException`, e.g. `text-search field review is still building`.
* Text-search fields need every registered `weed-vector` engine to be 4.58 or later: otherwise `CreateIndex` with fields and an `add` are refused with `ServiceUnavailableException`. `GetIndex` of an index with text-search fields asks the engine for them, so it fails with `ServiceUnavailableException` while the engine cannot be reached.
* `UpdateMetadataConfiguration` checks the action `s3vectors:UpdateMetadataConfiguration` on the index.

## Tags

```python
s3v.tag_resource(resourceArn=bucket_arn, tags={"team": "search", "env": "dev"})
s3v.untag_resource(resourceArn=bucket_arn, tagKeys=["env"])
s3v.list_tags_for_resource(resourceArn=bucket_arn)["tags"]  # {"team": "search"}
```

* `resourceArn` is a vector bucket or index ARN. An index has its own tags and does not inherit the bucket's.
* `CreateVectorBucket` and `CreateIndex` accept `tags` too.
* A resource can carry at most 50 tags, counting the ones it already has. A `TagResource` that would exceed that is rejected with `ValidationException`.
* Keys are 1 to 128 characters and values up to 256, made of letters, digits, spaces and `_ . : / = + - @`.
* `TagResource` overwrites the value of a key that is already set. `UntagResource` ignores keys that are not set.
* A missing bucket or index gets `NotFoundException`.
* A vector bucket policy can allow or deny requests by these tags. See [[S3 Vector Bucket Security#tag-conditions]].

## Distance metrics

The metric is fixed when the index is created and used by every query; it is returned by `GetIndex` and in each `QueryVectors` response as `distanceMetric`. The metric name is not case-sensitive.

| `distanceMetric` | `distance` in results | Example: query `[1, 0]` |
|------------------|-----------------------|-------------------------|
| `euclidean` (default when omitted) | Euclidean distance | `[3, 4]` from `[0, 0]` → `5.0` |
| `cosine` | 1 − cosine similarity | `[10, 0]` → `0.0` |
| `dotproduct` | 1 − dot product | `[2, 0]` → `-1.0`, `[1, 1]` → `0.0`, `[-1, 0]` → `2.0` |

Results are ordered by ascending `distance`. `dotproduct` is a SeaweedFS addition; AWS offers `euclidean` and `cosine`. Any other name is rejected with `unknown distanceMetric`.

## Writing vectors

```python
s3v.put_vectors(vectorBucketName="media", indexName="movies", vectors=[
    {"key": "alien", "data": {"float32": [0.2, 0.8, 0.1]},
     "metadata": {"genre": "scifi", "year": 1979, "cast": {"lead": "Weaver"}, "tags": ["space", "horror"]}},
])
```

* **`PutVectors` is an upsert by key**: writing an existing key replaces its vector and metadata.
* **A batch is all or nothing**: 1 to 500 vectors, and if any vector has the wrong dimension, or a key appears twice in the batch, the whole request fails with `ValidationException` and nothing is written.
* **Vector keys** are 1 to 1024 characters.
* **Metadata** is any JSON object: strings, numbers, booleans, arrays and nested objects come back unchanged. Keys may contain characters such as `'`.
* **Metadata limits**, as on AWS ENHANCED indexes: up to 50 keys and 100 KB per vector, of which at most 40 KB (2 KB up to 4.57) may be in filterable keys (those not in `nonFilterableMetadataKeys`). From 4.58, each string in a filterable key, including strings inside lists and nested objects, is at most 2 KB. Sizes are measured on the JSON encoding as the client sends it. A vector over a limit fails the batch with `ValidationException`; put large values in `nonFilterableMetadataKeys`.
* **`DeleteVectors`** takes 1 to 500 keys.
* The request body is limited to 32 MiB. A larger request is refused with `ValidationException: request body exceeds 32 MiB`, with or without `Content-Length`. In our test 500 vectors of 4096 dimensions made bodies of 9.8, 19.6 and 25.4 MiB depending on the digits per value, all accepted; with 13 digits per value the body was 33.2 MiB and was refused.

## Reading vectors

* **`GetVectors`** takes 1 to 100 keys; keys that do not exist are left out of the result. Data and metadata are returned only when `returnData` / `returnMetadata` are set.
* **`ListVectors`** pages through every vector: 500 per page by default, `maxResults` up to 1000, continued with `nextToken`. An invalid `nextToken` is rejected.
* **Parallel listing**: pass `segmentCount` (up to 16) and a `segmentIndex` from 0 to `segmentCount - 1` to list one disjoint part of the index; the parts together hold every vector exactly once. `segmentIndex` without `segmentCount` is rejected.

## Querying

```python
s3v.query_vectors(
    vectorBucketName="media", indexName="movies",
    queryVector={"float32": [0.15, 0.85, 0.15]}, topK=10,
    filter={"$and": [{"genre": "scifi"}, {"year": {"$gte": 1978}}]},
    returnDistance=True, returnMetadata=True,
)
```

* **`topK`**: 1 to 10000. `topK` larger than the index returns every vector, as long as no vector index is built (see the last point).
* **Pages of 100 hits**: from 4.58, as on AWS, a response holds at most 100 hits. With `topK` above 100 it also returns a `nextToken`; repeat the request with that `nextToken` for the next 100 hits, until a response has none. All pages answer from the index as the first page read it, so writes made in between are not seen. A token is valid for 5 minutes, for the same caller, `topK`, query vector, `filter` and `queryMode`; otherwise the page is refused with `ValidationException: nextToken has expired or does not match this request`. Paging needs boto3 1.44.4 or later. A `weed-vector` engine older than 4.58 returns all `topK` hits at once, without a `nextToken`.
* **`queryMode`**: from 4.58, `ENHANCED` or no mode. `CLASSIC` is refused with `ValidationException: queryMode CLASSIC is not supported for an ENHANCED index`, as AWS does for an `ENHANCED` index.
* **Permissions**: `QueryVectors` checks `s3vectors:QueryVectors`. From 4.58, a query with a `filter`, `returnMetadata` or `queryTexts` also needs `s3vectors:GetVectors` on the index, as on AWS.
* The query vector must have the index's dimension.
* `distance` is in the result only with `returnDistance`, and `metadata` only with `returnMetadata`.
* **`queryTexts`**: from 4.58, a full-text or hybrid search, see [Text and hybrid queries](#text-and-hybrid-queries).
* **Default searches are exact until a vector index is built**: without one, the query scores candidates without an approximate index. Once the [[Lance Maintenance Worker]] has built an approximate index (from 50,000 vectors by default), a query searches part of it (see [[S3 Vector Bucket#how-it-works]]) and returns only what it finds there, so a `topK` near the size of the index can return fewer results than exist: with 4,000 vectors in 63 partitions, `topK` 4000 returned 1,924 to 2,071 vectors. A filtered query that comes back short is run again as an exact scan, so a filter that 400 of those vectors matched returned all 400 for `topK` 500 (see [[S3 Vector Bucket Metadata Filtering#how-a-filtered-query-runs]]).

### Text and hybrid queries

From 4.58, `queryTexts` searches the index's [text-search fields](#text-search-fields). Without `queryVector` the query ranks by text alone; with one it is a hybrid query that fuses the text ranking with the vector ranking. `returnScores` adds each hit's scores (boto3 1.44.4 or later).

```python
s3v.query_vectors(
    vectorBucketName="media", indexName="movies", topK=10,
    queryTexts=[{"metadataKey": "title", "text": "space station"},
                {"metadataKey": "plot", "text": "crew rescue"}],
    queryVector={"float32": [0.15, 0.85, 0.15]},  # omit for a text-only query
    filter={"genre": "scifi"},
    returnScores=True, returnDistance=True,
)
```

* **`queryTexts`**: 1 to 10 entries, each naming a different `metadataKey` of 1 to 63 characters, with a `text` of 1 to 1,024 characters. Each key must be a text-search field of the index in the `ACTIVE` state; a missing key, or one still `BUILDING`, is refused with `ValidationException`.
* **Text ranking**: each field is scored with BM25 (Lucene's, `k1` 1.2 and `b` 0.75), analyzed with the field's `language`, and a row's text score is the sum over the fields it matches. Only rows that match at least one query word are text hits. Rows written since the [[Lance Maintenance Worker]]'s `lance_text_index` job last ran are searched too, and ranked together with the indexed rows. A deleted or overwritten row still counts in the word statistics until the table is compacted, as in Lucene.
* **Hybrid ranking**: the text and the vector ranking each contribute their best `4 × topK` candidates (at least 100, at most 10,000), and a row scores `1/(60 + rank)` in each ranking it appears in (reciprocal rank fusion). A row can be a hit through either ranking alone.
* **`filter`** applies before ranking, to both rankings, as in a vector query.
* **Ties** go by key: equal scores, or equal fused scores, are returned in key order.
* **`returnScores`**: each hit gets `scores` with `bm25Scores`, a list of `{"metadataKey", "score"}` for the fields it matched; in a hybrid query also `fused`, and `vectorDistance` when the row is in the vector ranking. Without `queryTexts`, `returnScores` adds nothing. `distance` (with `returnDistance`) is only set for hybrid hits in the vector ranking.
* **Pages**: as for a vector query, at most 100 hits per response with a `nextToken` for the rest (see [Querying](#querying)); the token is also bound to the `queryTexts`.
* **Permissions**: needs `s3vectors:GetVectors` as well as `s3vectors:QueryVectors` on the index.
* The `x-seaweedfs-vector-search-mode: indexed-only` header is refused with `queryTexts`.

### Search indexed data only

This SeaweedFS extension needs the gateway and the `weed-vector` engine from 4.56 on.

Send `x-seaweedfs-vector-search-mode: indexed-only` on `QueryVectors` to skip fragments the vector index or any required metadata index does not cover. Omit the header or set it to `all` to include recent writes. For SigV4 requests, add the header before signing so it appears in `SignedHeaders`.

With the `s3v` boto3 client from the example above:

```python
def set_indexed_only(request, **kwargs):
    request.headers["x-seaweedfs-vector-search-mode"] = "indexed-only"

events = s3v.meta.events
query_event = "before-sign.s3vectors.QueryVectors"
events.register(query_event, set_indexed_only)
try:
    result = s3v.query_vectors(
        vectorBucketName="media", indexName="movies",
        queryVector={"float32": [0.15, 0.85, 0.15]}, topK=10,
    )
finally:
    events.unregister(query_event, set_indexed_only)

headers = result["ResponseMetadata"]["HTTPHeaders"]
print(headers["x-seaweedfs-vector-data-excluded"])
```

Successful indexed-only responses include these HTTP headers:

| Header | Value |
|---|---|
| `x-seaweedfs-vector-search-mode` | `indexed-only` |
| `x-seaweedfs-vector-data-excluded` | `true` if any fragments were excluded, otherwise `false` |
| `x-seaweedfs-vector-excluded-fragments` | Number of excluded fragments in the table snapshot |

Check that the response echoes `x-seaweedfs-vector-search-mode: indexed-only` before relying on reduced coverage. Older gateways can ignore the request header. A fragment can contain many vectors. The count describes index coverage and does not indicate how many potential matches were skipped. New or updated vectors and data rewritten by compaction can be temporarily absent until indexing catches up. Deletions still apply. A valid search with no covered fragments returns an empty list. If the approximate search comes back short, the engine can score the covered fragments exactly.

A missing usable vector index or an unsupported metadata filter returns `ValidationException`. A gateway that supports this mode returns `ServiceUnavailableException` if the vector engine is too old to run it. See [filtering in indexed-only mode](S3-Vector-Bucket-Metadata-Filtering#filtering-in-indexed-only-mode) for supported filters.

## Metadata filters

`QueryVectors` takes a `filter` on the metadata stored with each vector: `$eq`, `$ne`, `$gt`, `$gte`, `$lt`, `$lte`, `$in`, `$nin`, `$exists`, `$and` and `$or`, with up to 100 constraints. Arrays match by their elements, types are compared strictly, and a key listed in `nonFilterableMetadataKeys` cannot be filtered on. [[S3 Vector Bucket Metadata Filtering]] has the syntax, how missing keys, `null`, arrays and mixed types match, how a filtered query runs, and what it costs.

## Errors

| Error | When |
|-------|------|
| `ValidationException` (400) | invalid parameters, limits exceeded (including a body over 32 MiB), invalid policy |
| `AccessDeniedException` (403) | not allowed; see [[S3 Vector Bucket Security]] |
| `AccessDenied` (403) | the credential is unknown or the signature is wrong |
| `NotFoundException` (404) | bucket, index or policy does not exist |
| `ConflictException` (409) | bucket or index already exists; bucket still has indexes; `UpdateMetadataConfiguration` while a [text-search field](#text-search-fields) is building or being removed, or while the index is still being created |
| `ServiceUnavailableException` (503) | no `weed-vector` engine is registered; an [indexed-only](#search-indexed-data-only) query reached an engine older than 4.56; [text-search fields](#text-search-fields) with an engine older than 4.58, or `GetIndex` of an index with text-search fields while the engine cannot be reached |
| `InternalFailure` (500) | an engine error, with the message `internal error, see the S3 gateway log`; the gateway logs the cause (see [[S3 Vector Bucket#troubleshooting]]) |
