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
```