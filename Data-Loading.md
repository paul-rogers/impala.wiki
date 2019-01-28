Impala tests load data in one of two ways:

* Loaded as part of the initial build into a set of semi-permanent tables used across a wide number of tests. Examples: function, TPC-H, TPC-DS.
* Loaded ad-hoc as part of an individual end-to-end test. The test creates a table, loads data, uses it in a test, and tears it down.

Only the end-to-end tests can do ad-hoc loading as only those tests have visibility to a fully functional Impala cluster. The Front-End tests run in a stand-alone Java FE without a full Impala BE or cluster.

## Loading

An overview of data loading is available [this overview](https://docs.google.com/document/d/1cvRkSMas3z3lehcQVP5mOphPhwyxdXKkjAgzV-5i7ww/edit) (which may be private). This page is more of a cheat-sheet for people already familiar with the tools.

## Loading Specific Tables

If you need to add tables, you'll find it far faster to load just the specific tables or functional area in question rather than taking a half hour (or longer) to reload all data, only to learn that something is wrong in one of your scripts.

Though `buildall.sh` is the primary entry point, that script calls a the `load-data.py` script to do the actual work. Use `build all.sh` to reload everything. Remove any existing data and load data from scratch:

```
${IMPALA_HOME}/buildall.sh -noclean -notests -format -testdata
```

To load specific bits, use `load-data.py`:

```
${IMPALA_HOME}/bin/load-data.py --help
Usage: load-data.py [options]

Options:
  -h, --help            show this help message and exit
  -e EXPLORATION_STRATEGY, --exploration_strategy=EXPLORATION_STRATEGY
                        The exploration strategy for schema gen: 'core',
                        'pairwise', or 'exhaustive'
  --hive_warehouse_dir=HIVE_WAREHOUSE_DIR
                        The HDFS path to the base Hive test warehouse
                        directory
  -w WORKLOADS, --workloads=WORKLOADS
                        Comma-separated list of workloads to load data for. If
                        'all' is specified then data for all workloads is
                        loaded.
  -s SCALE_FACTOR, --scale_factor=SCALE_FACTOR
                        An optional scale factor to generate the schema for
  -f, --force_reload    Skips HDFS exists check and reloads all tables
  --impalad=IMPALAD     Impala daemon to connect to
  --hive_hs2_hostport=HIVE_HS2_HOSTPORT
                        HS2 host:Port to issue Hive queries against using
                        beeline
  --table_names=TABLE_NAMES
                        Only load the specified tables - specified as a comma-
                        seperated list of base table names
  --table_formats=TABLE_FORMATS
                        Override the test vectors and load using the specified
                        table formats. Ex.
                        --table_formats=seq/snap/block,text/none
  --hdfs_namenode=HDFS_NAMENODE
                        HDFS name node for Avro schema URLs, default
                        localhost:20500
  --workload_dir=WORKLOAD_DIR
                        Directory that contains Impala workloads
  --dataset_dir=DATASET_DIR
                        Directory that contains Impala datasets
  --use_kerberos        Load data on a kerberized cluster.
  --principal=PRINCIPAL
                        Kerberos service principal, required if --use_kerberos
                        is set
  --num_processes=NUM_PROCESSES
                        Number of parallel processes to use.
```

## Open Questions

* Which options must be set? Which are inherited from the environment?
* How to delete existing data to reload? Can this be done per-table?
