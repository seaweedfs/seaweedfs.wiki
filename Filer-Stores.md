### Comparing Storage Options

The Filer Store persists all file metadata and directory information.

| Filer Store Name | Lookup | number of entries in a folder | Scalability | Directory Renaming | TTL | [Fast Bucket Deletion](https://github.com/seaweedfs/seaweedfs/wiki/S3-API-FAQ#how-to-speed-up-bucket-deletion) |Note |
| ---------------- | -- | -- | -- | -- | -- | -- | -- |
| memory       | O(1)   | limited by memory | Local, Fast                | | Yes| | for testing only, no persistent storage |
| leveldb      | O(logN)| unlimited | Local, Very Fast               | | Yes| | Default, fairly scalable |
| leveldb2     | O(logN)| unlimited | Local, Very Fast               | | Yes| | Similar to leveldb, part of the lookup key is 128bit MD5 instead of the long full file path |
| leveldb3     | O(logN)| unlimited | Local, Very Fast               | | Yes| Yes| Similar to leveldb2, separate leveldb instance for each bucket |
| RocksDB      | O(logN)| unlimited | Local, Very Fast               | | Native| | Default, fairly scalable. Need to manually build. |
| Sqlite       | O(logN)| unlimited | Local, Very Fast               |Atomic| Yes | Yes | Default, fairly scalable, Stream backup. Need to manually build. |
| Mongodb      | O(logN)| unlimited | Local or Distributed, Fast     | | Yes| | Easy to manage |
| Arangodb     | O(logN)| unlimited | Local or Distributed, Fast     | | Native| Yes | Easy to manage; Scalable |
| YDB          | O(logN)| unlimited | Local or Distributed, Fast     |Atomic| Native| Yes | Easy to manage; True elastic Scalability; High Availability. Need to manually build. |
| [Redis2](https://github.com/seaweedfs/seaweedfs/wiki/Filer-Redis-Setup)| O(1)   | limited   | Local or Distributed, Fastest  ||Native| | one directory's children are stored in one key~value entry |
| [Redis3](https://github.com/seaweedfs/seaweedfs/wiki/Filer-Redis-Setup)| O(1)   | unlimited   | Local or Distributed, Fastest  ||Native| | one directory's children are spread into multiple key~value entries |
| Cassandra    | O(logN)| unlimited | Local or Distributed, Very Fast||Native| |                |
| MySql        | O(logN)| unlimited | Local or Distributed, Fast     |Atomic| Yes| | Easy to manage |
| MySql2       | O(logN)| unlimited | Local or Distributed, Fast    |Atomic| Yes| Yes| Easy to manage |
| Postgres     | O(logN)| unlimited | Local or Distributed, Fast     |Atomic| Yes| | Easy to manage |
| Postgres2    | O(logN)| unlimited | Local or Distributed, Fast    |Atomic| Yes| Yes| Easy to manage |
| MemSql       | O(logN)| unlimited | Distributed, Fast     |Atomic| Yes| Yes| Scalable |
| TiDB         | O(logN)| unlimited | Distributed, Fast     |Atomic| Yes| Yes| Scalable |
| CockroachDB  | O(logN)| unlimited | Distributed, Fast     |Atomic| Yes| Yes| Scalable |
| YugabyteDB   | O(logN)| unlimited | Distributed, Fast     |Atomic| Yes| Yes| Scalable |
| Etcd         | O(logN)| unlimited | Distributed, 10,000 writes/sec     || Yes| | No SPOF. High Availability. Limited Capacity.|
| ElasticSearch| O(logN)| unlimited | Distributed, Fast     || Yes| | Scalable, Searchable. Need to manually build. |
| HBase        | O(logN)| unlimited | Distributed, Fast     | | Native| | Scalable |
| TiKV         | O(logN)| unlimited | Distributed, Fast     |Atomic|Yes| Yes| Scalable. High Availability. Need to manually build. |
| Tarantool    | O(logN)| unlimited | Local or Distributed, Fast ||Yes|| Scalable. High Availability. Need to manually build. |

#### Switching between different Stores
It is easy to switch between different filer stores.  
This is useful if you started with embedded DB and want to move to distributed one or in reverse. See [[Migrate Between Filer Stores]] for all options, including online migration.

For example:
```sh

# make sure you don't create or modify files in filer before this to maintain consistency of metadata
# save current filer meta data to local disk

$ weed shell
> fs.cd /
> fs.meta.save
...
total 65 directories, 292 files
meta data for http://localhost:8888/ is saved to localhost-8888-20190417-005421.meta
> exit

# you can turn off old filer if you have metadata saved to file
# now switch to a new filer, and load the previously saved metadata
$ weed shell
> fs.meta.load localhost-8888-20190417-005421.meta
...
total 65 directories, 292 files
localhost-8888-20190417-005421.meta is loaded to http://localhost:8888/

# optionally, you can use concurrency to speed up the meta load process
# -concurrency=N specifies the number of parallel meta load operations to filer
# caution: this may not work correctly with some databases like Redis

# $ weed shell
# > fs.meta.load -concurrency=1 localhost-8888-20190417-005421.meta
```

### MySql and MySql2: names that differ only in trailing spaces

Since [seaweedfs#14481](https://github.com/seaweedfs/seaweedfs/pull/14481), new `mysql` and `mysql2` tables declare the `name` column as `VARBINARY(3064)`, so `report` and `report ` are two files, as they are two objects in AWS S3. Tables created earlier use `VARCHAR(766)` with the `utf8mb4_bin` collation, which ignores trailing spaces: a `PUT` of `report ` overwrites `report`, a `GET` or `DELETE` of `report ` hits `report`, and a file named only with spaces is never listed.

Existing tables, and configurations that set their own `createTable`, are not changed. To convert a table, run this on `filemeta` and, with `mysql2`, on each bucket's table:

```sql
ALTER TABLE filemeta MODIFY name VARBINARY(3064) NOT NULL;
```

This keeps the stored bytes, so it is right when the `name` column is `utf8mb4` or `utf8`, as in every documented schema. If the column has another charset, such as `latin1`, convert the table to `utf8mb4` first, or names with accents can no longer be found:

```sql
ALTER TABLE filemeta CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_bin;
ALTER TABLE filemeta MODIFY name VARBINARY(3064) NOT NULL;
```

`CONVERT TO` keeps each column's length, so a name that is too long for the key fails the `ALTER` instead of being cut. When the `name` collation is not binary, the filer prints a startup warning with the statements that fit its charset.

Notes:
* Rows that already overwrote each other cannot be brought back.
* Going back to `utf8mb4_bin` fails with a duplicate key error once both `report` and `report ` exist, so remove or rename one of them first.
* `fs.meta.save` and `fs.meta.load` into a new database also work if nothing writes to the old filer meanwhile, but on an old table the listing leaves out files whose names are only spaces. Prefer the `ALTER TABLE`.

### Extending Storage Options

For any new storage option, please implement the FilerStore interface. It should be fairly straight forward to implement. Welcome to contribute back.
