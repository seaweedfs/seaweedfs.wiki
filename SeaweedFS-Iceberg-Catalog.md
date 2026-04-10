# SeaweedFS Iceberg Catalog

SeaweedFS provides a built-in Iceberg REST Catalog that can be used with popular analytics engines like Apache Spark and Trino.

## Architecture

The SeaweedFS S3 Tables feature implements the **Iceberg REST Catalog API**. This allows clients to talk directly to SeaweedFS to manage Iceberg namespaces and tables, while the underlying data files (Parquet, Avro, Metadata JSON) are stored in SeaweedFS S3 buckets.

- **Endpoint**: The Iceberg REST API is available on the S3 port (default `8333`) under `/v1/`.
- **Authentication**: Uses AWS Signature Version 4 (SigV4) with the `s3tables` service name.

## Catalog and Bucket Relationship

In SeaweedFS, an **Iceberg Catalog** corresponds 1:1 with a **Table Bucket**.

- When you configure a client (Spark/Trino) with a URI like `http://localhost:8333/v1/my-catalog/`, SeaweedFS maps requests to the bucket named `my-catalog`.
- If no catalog/prefix is provided in the URL (e.g., `http://localhost:8333/v1/`), it defaults to using a bucket named `warehouse`.

This architecture allows you to manage multiple independent Iceberg catalogs on the same SeaweedFS cluster simply by creating multiple buckets.

## Metadata Storage

SeaweedFS stores Iceberg metadata using a hybrid approach to maximize performance and compatibility:

### Namespaces
Namespace metadata (creation time, properties) is stored as **Extended Attributes (xattrs)** on the directory corresponding to the namespace in the Filer.
- This ensures lightweight namespace operations.
- The directory structure in the Filer mirrors the namespace hierarchy.

### Tables
Table metadata follows the standard Iceberg V2 specification:
- **Metadata Location**: Stored in the `metadata/` subdirectory of the table.
- **Data Location**: Stored in the `data/` subdirectory.
- **Format**:
    - `vN.metadata.json`: The table metadata file.
    - `snap-*.avro`: Snapshot manifest lists.
    - `*.avro`: Manifest files.
    - `*.parquet`: Data files.

## Authentication and Authorization

Security is managed using the standard **AWS Signature Version 4 (SigV4)** protocol, integrated with SeaweedFS's IAM system.

### Authentication
- Clients must sign requests using the `s3tables` service name (not `s3`).
- SeaweedFS validates the signature using the access key and secret key provided in the client configuration.

### Authorization (IAM)
Permissions are managed via **S3 Bucket Policies** applied to the Table Bucket.
- You can define granular permissions for `CreateNamespace`, `CreateTable`, `WriteTable`, etc.
- Example Policy to allow read-only access:
  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Effect": "Allow",
        "Action": [
          "s3tables:ListNamespaces",
          "s3tables:GetTable",
          "s3tables:ListTables"
        ],
        "Resource": "arn:aws:s3tables:region:account:bucket/my-catalog/*"
      }
    ]
  }
  ```

### Signing Details
- **Service Name**: `s3tables`
- **Region**: Defaults to `us-east-1` (configurable)
- **Endpoint**: The S3 API port (default `8333`)

---

## Apache Spark Integration

To connect Spark to SeaweedFS S3 Tables, you need the Iceberg Spark runtime and the AWS bundle for S3 support.

### Prerequisites

Required packages:
- `org.apache.iceberg:iceberg-spark-runtime-3.5_2.12` (or matching your Spark version)
- `org.apache.iceberg:iceberg-aws-bundle`

### Configuration

Use the `rest` catalog type and configure SigV4 signing.

**Example `spark-sql` command:**

```bash
spark-sql \
    --packages "org.apache.iceberg:iceberg-spark-runtime-3.5_2.12:1.7.2,org.apache.iceberg:iceberg-aws-bundle:1.7.2" \
    --conf "spark.sql.extensions=org.apache.iceberg.spark.extensions.IcebergSparkSessionExtensions" \
    --conf "spark.sql.defaultCatalog=iceberg" \
    --conf "spark.sql.catalog.iceberg=org.apache.iceberg.spark.SparkCatalog" \
    --conf "spark.sql.catalog.iceberg.type=rest" \
    --conf "spark.sql.catalog.iceberg.uri=http://localhost:8333" \
    --conf "spark.sql.catalog.iceberg.warehouse=s3tablescatalog/my-table-bucket" \
    --conf "spark.sql.catalog.iceberg.io-impl=org.apache.iceberg.aws.s3.S3FileIO" \
    --conf "spark.sql.catalog.iceberg.s3.endpoint=http://localhost:8333" \
    --conf "spark.sql.catalog.iceberg.s3.path-style-access=true" \
    --conf "spark.sql.catalog.iceberg.s3.access-key-id=YOUR_ACCESS_KEY" \
    --conf "spark.sql.catalog.iceberg.s3.secret-access-key=YOUR_SECRET_KEY" \
    --conf "spark.sql.catalog.iceberg.rest.sigv4-enabled=true" \
    --conf "spark.sql.catalog.iceberg.rest.signing-name=s3tables"
```

> [!NOTE]
> The `warehouse` property should be in the format `s3tablescatalog/<table-bucket-name>`.

---

## Trino Integration

Trino connects via the `iceberg` connector with the `rest` catalog type.

### Configuration (`etc/catalog/iceberg.properties`)

```properties
connector.name=iceberg
iceberg.catalog.type=rest
iceberg.rest-catalog.uri=http://localhost:8333
iceberg.rest-catalog.warehouse=s3tablescatalog/my-table-bucket

# Enable SigV4 authentication for the REST catalog
iceberg.rest-catalog.security=SIGV4
iceberg.rest-catalog.signing-name=s3tables

# S3 FileIO Configuration
fs.native-s3.enabled=true
s3.endpoint=http://localhost:8333
s3.path-style-access=true
s3.signer-type=AwsS3V4Signer
s3.aws-access-key=YOUR_ACCESS_KEY
s3.aws-secret-key=YOUR_SECRET_KEY
s3.region=us-east-1
```

---

## Notes on Table Buckets

When configuring the catalog, the `warehouse` location typically points to a specific **Table Bucket**.
- **Spark**: `--conf "spark.sql.catalog.iceberg.warehouse=s3tablescatalog/my-table-bucket"`
- **Trino**: `iceberg.rest-catalog.prefix=my-table-bucket` (optional, can also be part of warehouse path)

SeaweedFS treats the Table Bucket as the root for that catalog instance. You can have multiple catalogs pointing to different table buckets.

---

## DuckDB Integration

DuckDB connects via the Iceberg extension using OAuth2 authentication. See the dedicated [[DuckDB Iceberg Integration]] page for setup instructions.

---

## Anonymous Access (Zero Config)

If SeaweedFS is running in **Zero Configuration** mode (no `-s3.config` or `-iam.config` provided), the Iceberg Catalog allows anonymous access by default. This is useful for local development and testing.

### Spark Configuration for Anonymous Access

To connect without credentials, disable SigV4 signing in the Spark configuration:

```bash
spark-sql \
    --packages "org.apache.iceberg:iceberg-spark-runtime-3.5_2.12:1.7.2,org.apache.iceberg:iceberg-aws-bundle:1.7.2" \
    --conf "spark.sql.extensions=org.apache.iceberg.spark.extensions.IcebergSparkSessionExtensions" \
    --conf "spark.sql.defaultCatalog=iceberg" \
    --conf "spark.sql.catalog.iceberg=org.apache.iceberg.spark.SparkCatalog" \
    --conf "spark.sql.catalog.iceberg.type=rest" \
    --conf "spark.sql.catalog.iceberg.uri=http://localhost:8333" \
    --conf "spark.sql.catalog.iceberg.warehouse=s3tablescatalog/my-table-bucket" \
    --conf "spark.sql.catalog.iceberg.io-impl=org.apache.iceberg.aws.s3.S3FileIO" \
    --conf "spark.sql.catalog.iceberg.s3.endpoint=http://localhost:8333" \
    --conf "spark.sql.catalog.iceberg.s3.path-style-access=true" \
    --conf "spark.sql.catalog.iceberg.rest.sigv4-enabled=false"
```
