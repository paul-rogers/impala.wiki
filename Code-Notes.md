## C++ & Java

Impala is a C++ application that starts a JVM (via some HDFS-provided mechanism).

* Communication is via Thrift structure (`common/thrift`)
* BE-to-FE: `be/src/service/frontend.*`
* `JniFrontend.java` &ndash; deserialized Thrift, calls Java code
* `Frontend.java` &ndash; main driver

## APIs

Two clients:

* Beeswax (old) &ndash; `impala-beeswax-server.cc`
* Thrift (new) &ndash; `impala-hs2-thrift.cc`

## Frontend Overview

* Parsing based on Flex (`fe/src/main/jflex`) and Cup (`fe/src/main/cup`)
* `Frontend.parse()`: Input is text, output is an AST based on `StatementBase` and `Expr`
  * Input is query text
  * Output is AST
* `AnalysisContext.analyze()` and `authorize()` does analysis
  * Statement-wide information (tables, tuple types, etc.)
  * Validation and authorization
  * Rewrites AST: performance, SQL features, etc.
  * Input is AST
  * Output is rewritten AST + `Analyzer.GlobalState`
  * Metadata used: Table & view schemas, Sentry authorization and permissions
* Planning
  * Input: AST, `Analyzer.GlobalState`, table metadata
  * Output: `TPlanFragmentTree` (as Thrift structure)
  * Metadata: Table and partition sizes (row counts), column stats (NDV)
* Scheduling
  * Given a plan, decide on distribution & parallelization
  * Emphasizes data locality (but not yet rack-aware)
  * In C++: `be/src/scheduing/scheduler.*`
  * Input: `TPlanFragmentTree`, `TScanRange`, cluster membership
  * Output: `QuerySchedule`
  * Metadata: Data chunk information (`TScanRange`) and locality

Metadata

* Hive Metastore
  * Table schemas
  * Table and column statistics
  * Basic storage information
* Sentry
  * Privileges
* Storage
  * HDFS: files, blocks, block locations
  * Kudu: scan tokens
  * HBase: key ranges
* Consistency based on explicit refresh: per-table or all metadata

## Execution

Coordinator

* `be/src/runtime/coordinator*`
* Maintains coordinator-side state for a query
* Sends requests to executors to start fragment instances
* Tracks status of fragment instances
* Cancels query if errors
* Coordinator plan fragment gathers rows for return to client

Executor

* `QueryExecMgr::StartQuery()` and `StartQueryHelper()`
* Creates `QueryState` and `FragmentInstance`
* `QueryState::StartFInstances()`
* Spawns fragment instance threads (`QueryState::ExecFInstance()`)
* Thread to report status to coordinator

Scanner Threads

* Multiple scanner threads connected via producer/consumer queue to scan node
* "Traditional" (`hdfs-scan-node`)
  * `ScanNode` has a pool of scanner threads, number depends on system load
  * Scanner threads produce batches, `ScanNode` consumes them
  * Problems: unpredictable performance, possibly inefficient
* "Multithreaded" (actually, single threaded) `MT_DOP` (`hdfs-scan-node-mt`)
  * `ScanNode` is single threaded and does its own scan with no scanner threads
  * Parallelism determined by `MT_DOP` query option
  * Limited: only for queries without joins, especially for "compute stats"

Exchanges

* Data transfers in row batches
* Multiple receivers
* `DataStreamSender` (`DataSink`) and `DataStreamReceiver` (`ExchangeNode`)
* Recent shift from Thrift to Kudu RPC

## Code Generation

* `be/src/codegen` - provides LLVM codegen mechanisms
* `common/function-registry/impala_functions.py` generates the function registry