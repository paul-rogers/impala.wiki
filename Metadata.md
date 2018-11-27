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
