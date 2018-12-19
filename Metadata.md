[Hive Thrift API](https://github.com/apache/hive/blob/master/standalone-metastore/metastore-common/src/main/thrift/hive_metastore.thrift)

Impala Data Model:
```
FileDesc: name, length, compression, modTime, isEc, FileBlock[]
FileBlock: offset, length, (host index, disk id)[]

FileDescriptor: netAddr, FileDesc
BlockReplica: cached, host index
HdfsPartition: HdfsTable, partition keys[], row count, id counter, id, HdfsStorageDescriptor,
  encoded file descriptor[], compression location, is dirty, is marked cached,
  access level, hms parameters[], partition stats,
  has incremental stats
CachedHmsPartitionDescriptor: abbreviated form of the Hive PartitionDescriptor
```

Notes:

* Impala fetches block data one file at a time. For a large file (many blocks) this can cause may RPC calls.
* HDFS appears to allow block migration. Not clear that Impala handles this. (There is no way to know from HDFS that the block moved without asking; there is no higher-level metadata.)

## Metadata Operations 

Impala appears to support most of Hive's metadata operations. The flow is roughly:

* The parser converts the SQL statement into a statement node such as ```CreateTableStmt```.
* The analyzer validates the statement in place.
* (What) converts the plan to Thrift.
* Thrift is sent to/returned to the back-end BE.
* The BE sends the Thrift to the catalogd server.
* The BE on catalogd calls into Java with the Thrift objects.
* The ```CatalogOpExecutor``` in Java interprets the Thrift objects to make Hive calls and update the cached metadata.
