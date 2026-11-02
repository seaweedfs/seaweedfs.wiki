# S3 Vector Bucket Security

Who may call the [[S3 Vectors API]], and how to grant access with a vector bucket policy. Vector bucket policies use the same policy evaluation as [[S3 Tables Security]], with `s3vectors:` actions.

## Authentication

Requests are signed with SigV4 for the service `s3vectors`, with an identity from the S3 configuration (`-s3.config`, see [[S3 Credentials]]). An unknown access key is refused with `403 AccessDenied: authentication failed`.

On a SeaweedFS without identities, every request is accepted whatever its access key, and `weed-vector` needs no credentials (see [[S3 Vector Bucket#quick-start]]). Configure identities for anything beyond a trial.

## Who can do what

Access comes from two places: the actions listed for the identity in the S3 configuration, and the bucket's policy.

| Caller | Access |
|--------|--------|
| An identity with the `Admin` action in the `admin` account: the identity named `admin`, or one configured with `"account": {"id": "admin"}` | Everything on every vector bucket. Bucket policies do not apply to it, not even a `Deny`. |
| Any other identity with the `Admin` action, or with `s3vectors:*` | Can create vector buckets and use every vector bucket, unless a bucket policy denies it. |
| An identity with specific actions such as `s3vectors:QueryVectors` | Those operations on every vector bucket, unless a bucket policy denies them. `s3vectors:CreateVectorBucket` lets it create buckets. |
| An identity with actions scoped to one bucket, such as `s3vectors:QueryVectors:team-a` or `s3vectors:*:team-a` | Those operations on that bucket and its indexes only, unless its policy denies them. A scoped action never lets it create a bucket. |
| The bucket's owner: the account that created it | Everything on that bucket, unless its policy denies it. An identity without an `account` is its own account; every identity in the creating account owns the bucket. |
| Any other identity | Only what the bucket's policy allows. |

Identity actions look like this in the `-s3.config` file:

```json
{
  "identities": [
    {"name": "search", "credentials": [{"accessKey": "search", "secretKey": "search-secret"}],
     "actions": ["s3vectors:GetVectors", "s3vectors:QueryVectors"]}
  ]
}
```

`search` can then call `GetVectors` and `QueryVectors` on every vector bucket, and nothing else.

* The `Read`, `Write` and `List` actions do **not** grant anything on vector buckets. An identity with only those got `AccessDeniedException` for every vector operation, including `CreateVectorBucket`.
* `ListVectorBuckets` returns only the buckets on which the caller has `s3vectors:ListVectorBuckets` or `s3vectors:GetVectorBucket`, scoped ones included: an identity with `s3vectors:*:team-b` lists `team-b`. The `search` identity above can query every bucket but lists none.

## Vector bucket policies

Attach a policy with `PutVectorBucketPolicy`. The caller needs `s3vectors:PutVectorBucketPolicy`: an admin identity has it, and so does an identity the bucket's current policy grants it.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {"AWS": "reader"},
      "Action": [
        "s3vectors:GetVectorBucket",
        "s3vectors:ListIndexes",
        "s3vectors:GetIndex",
        "s3vectors:GetVectors",
        "s3vectors:ListVectors",
        "s3vectors:QueryVectors"
      ],
      "Resource": [
        "arn:aws:s3vectors:us-east-1:000000000000:bucket/team-a",
        "arn:aws:s3vectors:us-east-1:000000000000:bucket/team-a/index/*"
      ]
    }
  ]
}
```

```python
s3v.put_vector_bucket_policy(vectorBucketName="team-a", policy=json.dumps(policy))
```

With this policy, identity `reader` can list the bucket, its indexes and their vectors, and query them; `PutVectors` and `DeleteIndex` still get `AccessDeniedException`.

* **Principal**: the caller's account, as `{"AWS": "reader"}` or a list, or `"*"` for every authenticated identity. An identity's account is its name when it has no `account` in the S3 configuration, and its `account.id` otherwise. A statement that names an identity with an `account` by its name does not match it, not even a `Deny`.
* **Action**: `s3vectors:` followed by the operation name, e.g. `s3vectors:QueryVectors`, or `s3vectors:*`. Each operation of the [[S3 Vectors API]] checks the action of the same name. A `CreateVectorBucket` or `CreateIndex` with `tags` also needs `s3vectors:TagResource`.
* **Resource**: the bucket ARN, an index ARN, or a wildcard such as `arn:aws:s3vectors:us-east-1:000000000000:bucket/team-a/index/*`. ARNs always use region `us-east-1` and account `000000000000`.
* **Deny wins**: a matching `Deny` overrides any `Allow`, the owner's access and the identity's own actions. Only an identity with the `Admin` action in the `admin` account is exempt.

Example: let every identity query one index, but shut out `writer` entirely:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {"Effect": "Allow", "Principal": "*", "Action": "s3vectors:QueryVectors",
     "Resource": "arn:aws:s3vectors:us-east-1:000000000000:bucket/team-a/index/idx"},
    {"Effect": "Deny", "Principal": {"AWS": "writer"}, "Action": "s3vectors:*", "Resource": "*"}
  ]
}
```

An identity with no vector grants of its own can then call `QueryVectors` on `idx`, but not `GetVectors`; `writer` gets `AccessDeniedException` even for `QueryVectors`.

`GetVectorBucketPolicy` returns the document as it was stored; with no policy it returns `NotFoundException`. `DeleteVectorBucketPolicy` removes it, and with it every access the policy granted.

## The engine's identity

`weed-vector` reads and writes every index's files with the identity passed in its `--storage-option` flags, whoever called the API. Authorization happens in the gateway before the engine is called. In our tests the engine used an identity with the `Admin` action. On a SeaweedFS without identities it needs none.

## Rejected policies

`PutVectorBucketPolicy` refuses, with `ValidationException`, a policy that it could not enforce:

| Policy content | Message |
|----------------|---------|
| An action of another service, e.g. `s3tables:GetTable` or `s3:GetObject` | `action "s3:GetObject" is not enforceable in a vector bucket policy` |
| A resource ARN of another service, e.g. `arn:aws:s3tables:...` | `resource "arn:aws:s3tables:..." is not enforceable in a vector bucket policy` |
| `NotAction` | `NotAction is not supported` |
| `NotResource` | `NotResource is not supported` |
