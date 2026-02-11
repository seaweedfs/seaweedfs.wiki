# S3 Tables

> [!IMPORTANT]
> **Work in Progress**
> This feature is currently under development.

## Introduction

SeaweedFS is adding support for Amazon S3 Tables, which provides a way to manage structured datasets using the Apache Iceberg table format. S3 Tables combine the scalability of S3 with the performance and features of dedicated table formats.

## Key Features

- **Apache Iceberg Support**: Native support for Iceberg tables.
- **Table Buckets**: Dedicated buckets for storing your tables.
- **Namespaces**: Logical grouping of tables within a table bucket.

## Documentation

- [S3 Table Bucket Commands](S3-Table-Bucket-Commands) - Examples of how to manage table buckets, namespaces, and tables.
- [SeaweedFS Iceberg Catalog](SeaweedFS-Iceberg-Catalog) - Usage with Apache Spark and Trino.
- [S3 Tables Security](S3-Tables-Security) - IAM permissions and policy reference.
