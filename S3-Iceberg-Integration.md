# S3 Iceberg Integration

SeaweedFS provides a built-in Iceberg REST Catalog that can be used with popular analytics engines like Apache Spark and Trino.

## Architecture

The SeaweedFS S3 Tables feature implements the **Iceberg REST Catalog API**. This allows clients to talk directly to SeaweedFS to manage Iceberg namespaces and tables, while the underlying data files (Parquet, Avro, Metadata JSON) are stored in SeaweedFS S3 buckets.

- **Endpoint**: The Iceberg REST API is available on the S3 port (default `8333`) under `/v1/`.
- **Authentication**: Uses AWS Signature Version 4 (SigV4) with the `s3tables` service name.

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
    --conf "spark.sql.catalog.iceberg.rest.signing-name=s3tables" \
    --conf "spark.sql.catalog.iceberg.rest.signing-region=us-east-1"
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
iceberg.rest-catalog.signing-region=us-east-1

# S3 FileIO Configuration
fs.native-s3.enabled=true
s3.endpoint=http://localhost:8333
s3.path-style-access=true
s3.signer-type=AwsS3V4Signer
s3.aws-access-key=YOUR_ACCESS_KEY
s3.aws-secret-key=YOUR_SECRET_KEY
```

---

## Notes on Table Buckets

When configuring the catalog, the `warehouse` location typically points to a specific **Table Bucket**.
- **Spark**: `--conf "spark.sql.catalog.iceberg.warehouse=s3tablescatalog/my-table-bucket"`
- **Trino**: `iceberg.rest-catalog.prefix=my-table-bucket` (optional, can also be part of warehouse path)

SeaweedFS treats the Table Bucket as the root for that catalog instance. You can have multiple catalogs pointing to different table buckets.
