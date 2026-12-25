To be compatible with Amazon S3 API, a separate "weed s3" command is provided. This provides much faster access when reading or writing files, compared to operating files on the cloud.

# How It Works

`weed s3` starts a stateless gateway server to bridge the Amazon S3 API to SeaweedFS Filer.
For convenience, `weed server -s3` starts a master, a volume server, a filer, and the S3 gateway. `weed filer -s3` can start a filer and the S3 gateway together also.

Each bucket is stored in one collection, and mapped to folder `/buckets/<bucket_name>` by default. A bucket can be deleted efficiently by deleting the whole collection.

From version 3.51 the collection name is `filerGroup_bucketname` or `bucketname` if filer group is not set.

## Support Many Buckets

Each bucket has its own collection. Usually one collection uses 7 volumes, where each volume is 30GB by default. So if you want to create multiple buckets, you may run out of volumes very quickly unless you have a large disk.

Try to keep the volume size low. For example,
```bash
weed master -volumeSizeLimitMB=1024
```

In addition, you can also configure the per bucket storage this way in `weed shell`:
```bash
fs.configure -locationPrefix=/buckets/ -volumeGrowthCount=1 -apply
```
This will add 1 physical volume when existing volumes are full. If using replication, you will need to add more volumes, so that it is a multiple of the number of replicas:
```bash
fs.configure -locationPrefix=/buckets/ -replication=001 -volumeGrowthCount=2 -apply
```

See [[Path Specific Configuration]]

## Multiple S3 Nodes

You can start multiple S3 instances pointing to a filer for horizontal scaling. The easiest way is to run filer together with S3:

```bash
weed filer -s3
```

# Supported APIs

The following tables list all standard AWS S3 API operations and their support status in SeaweedFS, using official AWS API operation names.

For IAM action names used in bucket policies (e.g., `s3:ListBucketMultipartUploads`), see [[S3 Bucket Policies]].

## Bucket Operations

| API Operation | Supported | Notes |
|---|---|---|
| CreateBucket | Yes | |
| DeleteBucket | Yes | Deletes the entire collection |
| HeadBucket | Yes | |
| ListBuckets | Yes | |
| ListDirectoryBuckets | No | S3 Express One Zone |

## Bucket Configuration

| API Operation | Supported | Notes |
|---|---|---|
| GetBucketAcl | Yes | |
| PutBucketAcl | Yes | |
| GetBucketCors | Yes | See [[S3 CORS]] |
| PutBucketCors | Yes | |
| DeleteBucketCors | Yes | |
| GetBucketDefaultStorageClass | Yes | Returns `STANDARD` when no default is set |
| PutBucketDefaultStorageClass | Yes | `STANDARD` or `INTELLIGENT_TIERING`; applied to new objects written without `x-amz-storage-class`. The class is recorded, not used for placement |
| GetBucketEncryption | Yes | See [[Server-Side Encryption]] |
| PutBucketEncryption | Yes | |
| DeleteBucketEncryption | Yes | |
| GetBucketLifecycleConfiguration | Yes | See [[S3 Lifecycle]] |
| PutBucketLifecycleConfiguration | Yes | Transition rules not supported |
| DeleteBucketLifecycle | Yes | |
| GetBucketLocation | Yes | Returns default location |
| GetBucketOwnershipControls | Yes | |
| PutBucketOwnershipControls | Yes | |
| DeleteBucketOwnershipControls | Yes | |
| GetBucketPolicy | Yes | See [[S3 Bucket Policies]] |
| PutBucketPolicy | Yes | |
| DeleteBucketPolicy | Yes | |
| GetBucketRequestPayment | Yes | Always returns BucketOwner |
| GetBucketTagging | Yes | |
| PutBucketTagging | Yes | |
| DeleteBucketTagging | Yes | |
| GetBucketVersioning | Yes | See [[S3 Object Versioning]] |
| PutBucketVersioning | Yes | |
| GetObjectLockConfiguration | Yes | See [[S3 Object Lock and Retention]] |
| PutObjectLockConfiguration | Yes | |
| GetPublicAccessBlock | Yes | |
| PutPublicAccessBlock | Yes | |
| DeletePublicAccessBlock | Yes | |
| GetBucketAccelerateConfiguration | Yes | Always returns `Suspended` |
| GetBucketAnalyticsConfiguration | Yes | Stub: returns `NoSuchConfiguration` |
| ListBucketAnalyticsConfigurations | Yes | Stub: returns an empty list |
| GetBucketIntelligentTieringConfiguration | Yes | Stub: returns `NoSuchConfiguration` |
| ListBucketIntelligentTieringConfigurations | Yes | Stub: returns an empty list |
| GetBucketInventoryConfiguration | Yes | Stub: returns `NoSuchConfiguration` |
| ListBucketInventoryConfigurations | Yes | Stub: returns an empty list |
| GetBucketLogging | Yes | Always returns an empty `BucketLoggingStatus` |
| GetBucketMetricsConfiguration | Yes | Stub: returns `NoSuchConfiguration` |
| ListBucketMetricsConfigurations | Yes | Stub: returns an empty list |
| GetBucketPolicyStatus | Yes | Computes `IsPublic` from the bucket policy |
| PutBucketRequestPayment | Yes | Accepts only `Payer=BucketOwner` |
| PutBucketAccelerateConfiguration | No | |
| PutBucketAnalyticsConfiguration | No | |
| DeleteBucketAnalyticsConfiguration | No | |
| PutBucketIntelligentTieringConfiguration | No | |
| DeleteBucketIntelligentTieringConfiguration | No | |
| PutBucketInventoryConfiguration | No | |
| DeleteBucketInventoryConfiguration | No | |
| PutBucketLogging | No | |
| PutBucketMetricsConfiguration | No | |
| DeleteBucketMetricsConfiguration | No | |
| GetBucketNotificationConfiguration | Yes | Since 4.57. Events go to the MQ topic of each target in `/etc/s3/notification/targets.json` and are forwarded to webhook, Kafka (since 4.58), SQS and Google Pub/Sub (both since 4.60) targets; see [Notification targets](#notification-targets) |
| PutBucketNotificationConfiguration | Yes | Since 4.57. Events go to the MQ topic of each target in `/etc/s3/notification/targets.json` and are forwarded to webhook, Kafka (since 4.58), SQS and Google Pub/Sub (both since 4.60) targets; see [Notification targets](#notification-targets) |
| GetBucketReplication | No | |
| PutBucketReplication | No | |
| DeleteBucketReplication | No | |
| GetBucketWebsite | No | |
| PutBucketWebsite | No | |
| DeleteBucketWebsite | No | |

### Notification targets

A bucket notification configuration can only send events to targets listed in the filer file `/etc/s3/notification/targets.json`. Its destination ARN names a target by its last segment, so `arn:aws:sqs:us-east-1:000000000000:orders` means the target `orders`. A bucket can use a target only if the target is `enabled` and one of its `allowed_buckets` globs matches the bucket name. Each event goes to the target's MQ topic first, and from there to the destination its `type` names:

| type | Destination | Fields |
| --- | --- | --- |
| `topic` | Only the MQ topic | |
| `webhook` | An HTTP POST of the event JSON to `endpoint` | `endpoint`, `bearer_token` |
| `kafka` | A Kafka topic, since 4.58 | `hosts`, `topic`, `sasl_enabled`, `sasl_mechanism`, `sasl_username`, `sasl_password`, `tls_enabled`, `tls_ca_cert`, `tls_client_cert`, `tls_client_key`, `tls_insecure_skip_verify` |
| `aws_sqs` | An SQS queue, since 4.60 | `region`, `sqs_queue_name`, `aws_access_key_id`, `aws_secret_access_key`, `endpoint` |
| `google_pub_sub` | A Google Cloud Pub/Sub topic, since 4.60 | `project_id`, `topic`, `google_application_credentials` |

An `aws_sqs` target sends each event as its own message, with the same `{"Records":[...]}` body AWS puts in a queue, up to 10 messages per request. Messages SQS refuses are sent again, and so are messages to a queue that does not exist yet. Without `aws_access_key_id` and `aws_secret_access_key`, the AWS SDK's default credentials are used (environment, profile or instance role). Set `endpoint` to use a service other than AWS that speaks the SQS API, such as ElasticMQ or LocalStack. FIFO queues are not supported, as with AWS S3.

```json
{"targets": [{"name": "orders", "type": "aws_sqs", "enabled": true, "region": "us-east-1",
  "sqs_queue_name": "events", "allowed_buckets": ["*"]}]}
```

A `google_pub_sub` target publishes each event as its own message with the same `{"Records":[...]}` body, sending a batch of events in one Publish request. A refused request is sent again, and so is one to a topic that does not exist yet. `topic` is a topic in `project_id`, or a full `projects/<project>/topics/<topic>` name. Without `google_application_credentials` (a service account key file), Google's default credentials are used. If `PUBSUB_EMULATOR_HOST` is set, events go to the Pub/Sub emulator at that address.

```json
{"targets": [{"name": "orders", "type": "google_pub_sub", "enabled": true, "project_id": "my-project",
  "topic": "events", "allowed_buckets": ["*"]}]}
```

## Object Operations

| API Operation | Supported | Notes |
|---|---|---|
| CopyObject | Yes | Supports version ID, encryption, metadata directive |
| DeleteObject | Yes | Supports version ID; also deletes folders |
| DeleteObjects | Yes | Multi-object delete |
| GetObject | Yes | Supports range requests, conditional headers, SSE, user metadata. With `x-amz-checksum-mode: ENABLED`, a `partNumber` read of a multipart object returns that part's checksum; a Range read returns none |
| GetObjectAcl | Yes | |
| GetObjectAttributes | Yes | `ObjectParts` lists each part's checksum. An SSE-C object needs its customer key, as for HeadObject |
| GetObjectLegalHold | Yes | See [[S3 Object Lock and Retention]] |
| GetObjectRetention | Yes | |
| GetObjectTagging | Yes | |
| HeadObject | Yes | Returns user metadata, encryption info. With `x-amz-checksum-mode: ENABLED`, a `partNumber` request returns that part's checksum |
| ListObjects | Yes | V1 (legacy) |
| ListObjectsV2 | Yes | Also takes MinIO's `metadata=true`; see [ListObjectsV2 with metadata=true](#listobjectsv2-with-metadatatrue) |
| ListObjectVersions | Yes | See [[S3 Object Versioning]] |
| PostObject | Yes | Browser-based form uploads via POST policy |
| PutObject | Yes | Supports SSE, user metadata (`x-amz-meta-*`), conditional headers, archive auto-extract: `?extract=zip`, `X-Seaweedfs-Extract: zip` or `x-amz-meta-snowball-auto-extract: true` writes each member of a zip as its own object under the key's directory. Since 4.60, `x-amz-meta-snowball-auto-extract` also takes a tar (plain, gzip or S2), as sent by minio-go `PutObjectsSnowball`, minio-py `upload_snowball_objects` and AWS Snowball; it also honors `x-amz-meta-minio-snowball-prefix`, `-ignore-dirs` and `-ignore-errors`. A tar is checked whole before any member is written, and a member that fails fails the request unless ignore-errors is set. Appending (`x-amz-write-offset-bytes`, which AWS supports only in S3 Express directory buckets) is not supported: a PutObject, UploadPart, UploadPartCopy or POST Object with it, as a header, a presigned query parameter or a form field, is refused with `501 NotImplemented` and the object is left unchanged |
| PutObjectAcl | Yes | |
| PutObjectLegalHold | Yes | |
| PutObjectRetention | Yes | |
| PutObjectTagging | Yes | |
| DeleteObjectTagging | Yes | |
| GetObjectTorrent | No | |
| RenameObject | Yes | Atomic metadata-only move; unversioned buckets only. See [[S3 RenameObject]] |
| RestoreObject | No | |
| SelectObjectContent | No | |
| WriteGetObjectResponse | No | S3 Object Lambda |

## Multipart Upload Operations

| API Operation | Supported | Notes |
|---|---|---|
| CreateMultipartUpload | Yes | IAM action: `s3:CreateMultipartUpload` |
| UploadPart | Yes | IAM action: `s3:UploadPart` |
| UploadPartCopy | Yes | |
| CompleteMultipartUpload | Yes | IAM action: `s3:CompleteMultipartUpload`. With `x-amz-mp-object-size`, a total part size that differs from it gets `400 InvalidRequest` and the upload is kept. A body that lists no parts gets `400 MalformedXML` and the upload is kept |
| AbortMultipartUpload | Yes | IAM action: `s3:AbortMultipartUpload` |
| ListMultipartUploads | Yes | IAM action: `s3:ListBucketMultipartUploads` |
| ListParts | Yes | IAM action: `s3:ListMultipartUploadParts` |

All multipart operations are implicitly allowed when `s3:PutObject` is granted. See [[S3 Bucket Policies#multipart-upload-permission-inheritance]].

### Long-running copies

Like AWS S3, a CopyObject or UploadPartCopy that is still running after about one second gets a `200 OK` straight away. The XML declaration follows, then whitespace every second until the copy ends, so clients and proxies do not time out the idle connection. If the copy fails after that point, the status stays 200 and the body holds an `<Error>` document instead of the copy result, so clients must check the body (AWS SDKs do). This does not apply when the destination bucket has versioning enabled, when an UploadPartCopy response must carry SSE headers, or while a remote-mounted source with `x-amz-copy-source-if-*` conditions is fetched into the cluster (the conditions are checked on the fetched object and keep their 412). Those requests answer with the final status once the copy is done.

## Additional APIs

SeaweedFS also implements these related AWS service APIs on the same S3 endpoint:

| Service | Operations | Documentation |
|---|---|---|
| Security Token Service (STS) | AssumeRole, AssumeRoleWithWebIdentity, AssumeRoleWithLDAPIdentity, GetFederationToken, GetCallerIdentity | [[STS]] |
| IAM API | User, policy, access key, and group management | [[Amazon IAM API]], [[AWS IAM CLI]] |
| S3 Tables | Table bucket, namespace, and table management (Apache Iceberg) | [[S3 Table Bucket]] |

## SeaweedFS Extensions

These are SeaweedFS-specific S3 subresources, not part of the AWS S3 API. They use the same S3 endpoint and SigV4 authentication but are not callable by standard AWS tools (`aws s3api`, `s3cmd`, `rclone`). Use any SigV4-capable HTTP client.

| Subresource | Operations | IAM Permission | Documentation |
|---|---|---|---|
| `?seaweedfs-quota` | `PUT /{bucket}?seaweedfs-quota`, `GET /{bucket}?seaweedfs-quota` | `s3:PutBucketQuota`, `s3:GetBucketQuota` | [[S3 Bucket Quota]] |

### ListObjectsV2 with metadata=true

Like MinIO, `ListObjectsV2` accepts `metadata=true`. Each `<Contents>` then carries a `<UserMetadata>` element with the fields GET and HEAD send for that key: `content-type`, every `X-Amz-Meta-*` field, and, for a symlink made through `weed mount`, `content-type` `inode/symlink` with `X-Amz-Meta-Seaweedfs-Symlink-Target`. This lets a client read object types and metadata without a HEAD per key.

```xml
<Contents>
  <Key>a/env/bin/python</Key>
  ...
  <UserMetadata><content-type>inode/symlink</content-type><X-Amz-Meta-Seaweedfs-Symlink-Target>python3.10</X-Amz-Meta-Seaweedfs-Symlink-Target></UserMetadata>
</Contents>
```

- MinIO clients ask for it with minio-go `ListObjectsOptions.WithMetadata`, minio-java `ListObjectsArgs.includeUserMetadata`, minio-py `list_objects(include_user_meta=True)`, and `mc find --metadata`.
- A key's metadata is listed only when the caller may `s3:GetObject` that key, with the same bucket-policy checks as GET. Other keys are listed without `<UserMetadata>`, and anonymous callers get none.
- In versioned buckets the fields come from the current version.
- A field whose name is not a valid XML element name is left out. Object tags (MinIO's `<UserTags>`) are not listed.
- `ListObjects` (V1) and `ListObjectVersions` ignore the parameter. Without it, the response is unchanged.

# Feature Differences

| Feature | SeaweedFS | Amazon S3 |
|---|---|---|
| Multi byte ranges reads | Yes | No |
| DeleteObject deletes a folder | Yes | No |
| Same path for both a file and a folder | No | Yes |
| Allows more than "/" as a delimiter | No | Yes |
| Object Versioning | Yes | Yes |
| MFA Delete for versioning | No | Yes |
| Server-Side Encryption (SSE-KMS) | Yes | Yes |
| Server-Side Encryption (SSE-C) | Yes | Yes |
| Server-Side Encryption (SSE-S3) | Yes | Yes |
| KMS Providers (Multi-cloud) | Yes | No |
| Conditional Headers (All operations) | Yes | Yes |
| Range requests with SSE | Yes | Yes |
| Presigned URLs | Yes | Yes |

## Empty Folders

SeaweedFS has directories while AWS S3 only has objects with "fake" directories. In AWS S3, if the last file is deleted in a directory, the directory will disappear also.

To be consistent with AWS S3, SeaweedFS automatically cleans up empty folders asynchronously after file deletions.

A folder marker (a key ending in `/`, such as `dir/`) is stored on the directory itself and behaves like an object: it keeps the `x-amz-meta-*` user metadata and the standard headers (`Cache-Control`, `Content-Disposition`, `Content-Encoding`, `Content-Language`, `Expires`) sent with its PUT, and GET and HEAD return them. In a bucket that has never had versioning configured, a copy of `dir/` onto itself with `x-amz-metadata-directive: REPLACE` (or a new tagging set or storage class) updates the marker in place and leaves the keys under it alone. File-system clients such as s3fs use this to keep a directory's mode, owner and times.

A POST Object (browser form) upload to a `dir/` key stores the same marker as a PUT. A marker holds at most 1 KiB of content: a larger body is refused with `EntityTooLarge`, except in a bucket with versioning enabled, where it is stored as a version. The marker's content takes the bucket's default encryption, a body that does not match its `x-amz-checksum-*` or `Content-MD5` is refused with `BadDigest`, and GET and HEAD return the stored checksum under `x-amz-checksum-mode: ENABLED`.

# Related Pages

**Configuration & Authentication**
- [[S3 Configuration]] — Overview of all configuration options
- [[S3 Credentials]] — Access key and identity management
- [[OIDC Integration]] — OIDC, STS, and role-based access
- [[STS]] — Temporary credentials, roles, and trust policies
- [[Amazon IAM API]] / [[AWS IAM CLI]] — IAM API operations
- [[Security Configuration]] — mTLS and JWT between S3 gateway and filer

**Security & Policies**
- [[S3 Bucket Policies]] — IAM-style policies with condition operators
- [[S3 Policy Conditions]] — Condition key reference
- [[S3 Policy Variables]] — Policy variable substitution
- [[S3 Object Lock and Retention]] — Object lock, retention, legal hold
- [[S3 Object Versioning]] — Version management

**Encryption**
- [[Server-Side Encryption]] — SSE overview
- [[Server-Side Encryption SSE-KMS]] — AWS KMS, Google Cloud KMS, OpenBao/Vault
- [[Server-Side Encryption SSE-C]] — Customer-provided keys

**Features**
- [[S3 Conditional Operations]] — If-Match, If-None-Match, If-Modified-Since, If-Unmodified-Since
- [[S3 RenameObject]] — Atomic metadata-only object rename
- [[S3 CORS]] — Cross-Origin Resource Sharing
- [[S3 Bucket Quota]] — Storage quota management
- [[S3 Rate Limiting]] — Request rate limiting
- [[S3 API Audit log]] — Audit logging

**S3 Tables & Iceberg**
- [[S3 Table Bucket]] — S3 Tables API
- [[SeaweedFS Iceberg Catalog]] — Apache Iceberg REST catalog
- [[Iceberg Table Maintenance]] — Table maintenance operations
- [[S3 Tables Security]] — Table bucket security

**Deployment & Operations**
- [[S3 Nginx Proxy]] — Reverse proxy and X-Forwarded-* header support
- [[Docker Compose for S3]] — Docker deployment
- [[S3 API Benchmark]] — Performance benchmarking
- [[S3 API FAQ]] — Frequently asked questions

**Client Tools**
- [[AWS CLI with SeaweedFS]] — AWS CLI usage, presigned URLs
- [[s3cmd with SeaweedFS]]
- [[rclone with SeaweedFS]]
- [[restic with SeaweedFS]]
- [[nodejs with Seaweed S3]]
