Impala loads a great variety of tables for functional testing. Occasionally we find the need to add another. Doing so is a black art, known to the Impala veterans, but a mystery to us newbies. Here's what I've learned. There are two or three files needed:

* `/testdata/datasets/functional/functional_schema_template.sql` - The schema definition for the table. See below for details.
* `/testdata/datasets/functional/schema_constraints.csv` - Instructions for how to apply the schema.
* `/testdata/<name>/data.csv` - Data for the table (optional).

## Overview

The [[Data Loading]] process involves three main steps:

* Generate the data itself into a CSV file (optional)
* Generate SQL statements from a template and "helper" files,
* Execute the statements using Impala or Hive to create and populate the tables.

Most tables are partitioned and require statements to define partitions in HMS if data is loaded directly into HDFS (as is done in the load scripts? Else, shouldn't Hive or Impala know when they create partitions themselves?)

The SQL generation step produces SQL for a wide variety of data sources and formats: Avro, HBase, ORC, RC, SequenceFile, Text with bzip, Text with Lzo compression, plain text, Kudu, Impala, etc.

## Schema Template

Define the schema in the schema template. This file defines the components of a {{CREATE TABLE}} statement used by a file called `generate-schema-statements.py` to create the actual SQL statements for each supported data format (HBase; HDFS Parquet, text, etc.; Kudu).

The syntax of the file is cryptic. Here is an example:

```
====
---- DATASET
functional
---- BASE_TABLE_NAME
alltypesinsert
---- CREATE
CREATE TABLE IF NOT EXISTS {db_name}{db_suffix}.{table_name}
LIKE {db_name}{db_suffix}.alltypes STORED AS {file_format};
====
```

Or:

```
====
---- DATASET
functional
---- BASE_TABLE_NAME
alltypesagg
---- PARTITION_COLUMNS
year int
month int
day int
---- COLUMNS
id int
bool_col boolean
...
---- ROW_FORMAT
delimited fields terminated by ','  escaped by '\\'
---- HBASE_REGION_SPLITS
'1','3','5','7','9'
```

The file must start and end with the `====` line, and this separator must appear between each table definition. Omitting this line causes cryptic errors.

Each section is introduced by a `----` section line including the section name. Only the defined section names are allowed: any other names, or variations on spelling, etc., will cause a cryptic error.

### Sections

The sections are:

#### `DATASET`

Required.

The name of the database in which the table resides. Should be `functional` for functional (Planner) tests. SQL generation uses this as a base name and will generation many variation such as `functional_rc_def` etc. As best as I can tell, the base name itself (e.g. `functional`) is used for the "none, none" variation of text files.

#### `BASE_TABLE_NAME`

Required.

The name of the table. The name must be valid for all storage systems on which it will appear: HBase, HMS, Kudu and HDFS. Impala seems to prefer terse, abbreviated names in all lower case: "alltypesinsert", not "All_Insert_Types" and not "AllTypesInsert". Underscores appear to be OK.

#### `COLUMNS`

Required.

The list of columns in the table in the form "name type" without a trailing comma. It seems you can either use this section (and the scripts will generate the SQL) or use the `CREATE` section to specify the SQL yourself.

#### `PARTITION_COLUMNS`

Optional, needed for template tables with partitions.

The list of partition columns allows (it seems) for HDFS (and perhaps Kudu) but not HBase. If provided, the scripts will generate the `PARTITIONED BY` clause for the `CREATE TABLE` statement. Ignored (I think) if the `CREATE` section appears. Ignored for formats that do not support partitions. (That is, you do not have to use constraints (see below) to restrict the formats to those that support partitions.)

#### `CREATE`

Optional, use instead of a template.

Provide the `CREATE TABLE` SQL. Allows variable substitution using names defined below. Variable substitution is of the form `{name}`. Apparently used for table creation through Impala.

#### `CREATE_HIVE`

Optional, use instead of a template.

Alternative to `CREATE` (I think) used to create the table via Hive instead of Impala. Name substitution is available.

#### `ROW_FORMAT`

Required (?) if using a template.

The row format clause to append to the `CREATE TABLE` statement when the script generates the statement.

#### `HBASE_REGION_SPLITS`

Required (?) for if using an template that will create an HBase table.

HBase region splits used only for HBase tables. Omitted for tables not stored in HBase (as specified in the constraints file.)

#### `ALTER`

SQL statements to execute after `CREATE TABLE` before loading data. Often used to create partitions.

#### `LOAD`

SQL statements executed in Hive to load data into the table.

#### `LOAD_DEPENDENT`

???

### Variables

The following variables appear to be supported:

* `{db_name}` - Database name as specified in the `DATASET` section.
* `{db_suffix}` - ??
* `{table_name}` - Table name as specified in the `BASE_TABLE_NAME` section.
* `{db_name}{db_suffix}.{table_name}` - Pattern for the fully qualified table name.
* `{file_format}` - File format for the `STORED AS` clause generated by the `generate-schema-statements.py` script.
* `{hdfs_location}` - Location for the `LOCATION` clause generated by the `generate-schema-statements.py` script.

### Comments

Comments are not supported in the schema template file despite code that attempts to handle them in `generate-schema-statements.py`. You can include SQL comments in sections that allow SQL. But, you cannot include comments to describe the schema itself as they will cause the job to fail (with a very cryptic error.)

## Constraints

The scripts are designed to load each test table into all storage engines (HDFS, HBase, Kudu) in all formats. However, each format and storage engine has its own quirks and limitations. The `schema-constraints.csv` file identifies those constraints. (Though it is a CSV file, it really just has a single column). For example:

```
table_name:manynulls, constraint:exclude, table_format:hbase/none/none
```

The fields are name/value pairs. The keys are:

* `table_name` the name of the table as given in the `BASE_TABLE_NAME` section.
* `constraint` one of:
  * `exclude` (all but the named format)
  * `restrict_to` (only the named format)
  * `only` for the given format, use only those tables listed with this option. (?)
* `table_format` a table format in the form of major format and variations.

A table can appear multiple times to provide multiple constraints.

The file allows comments:

```
# Tables with only one column are not supported in hbase.
```

## Compute Stats

The file `${IMPALA_HOME}/testdata/bin/compute-table-stats.sh`:

```
# Runs compute table stats over a curated set of Impala test tables.
```

If you add a new table (called "new_table" below), add the line to the list of tables:

```
# Run compute stats over as many of the tables used in the Planner tests as possible.
${COMPUTE_STATS_SCRIPT} --db_names=functional\
    --table_names="alltypes,alltypesagg,alltypesaggmultifilesnopart,alltypesaggnonulls,
    alltypessmall,alltypestiny,jointbl,dimtbl,stringpartitionkey,nulltable,new_table"
```

This line, by the way, tells you which table have stats and, by comparing this list with the full list from `SHOW TABLES`, which tables *do not* have stats.

## Generated Files

`generate-schema-statements.py` generates two sets of files.

'create-<db>-query-<mode>-<tool>-generated-<format>.sql` contains the `CREATE TABLE` and `ALTER TABLE .. ADD PARTITION` statements which are generated from the template file.

'load-<db>-query-<mode>-<tool>-generated-<format>.sql` contains customer (not from template) `CREATE TABLE` and `CREATE VIEW` statements along with `LOAD DATA` statements for all tables. Contains custom load statements such as the following which copies data from one table to another:

```
INSERT OVERWRITE TABLE functional.manynulls                                               
SELECT id, if((id div 500) % 2 = 0, NULL, id) as nullcol                                  
FROM functional.alltypesagg;  
```

## Troubleshooting

God help you is all I can say. Errors occur, but are not clearly reported. The following is a typical error output:

```
+ for idx in '"${!RUN_STEP_PIDS[@]}"'
+ pid=2081
+ msg='Loading TPC-H data'
+ wait 2081
+ ret=1
+ echo 'Background task Loading TPC-H data (pid 2081) failed.'
Background task Loading TPC-H data (pid 2081) failed.
...
+ return 1
++ report_build_error 85
+++ cd /home/progers/Impala
+++ awk 'NR == 85' /home/progers/Impala/testdata/bin/create-load-data.sh
++ ERROR_MSG='    -cm_host)'
+++ basename -- /home/progers/Impala/testdata/bin/create-load-data.sh
++ FILENAME=create-load-data.sh
++ echo ERROR in /home/progers/Impala/testdata/bin/create-load-data.sh at line 85: '-cm_host)'
ERROR in /home/progers/Impala/testdata/bin/create-load-data.sh at line 85: -cm_host)
++ /home/progers/Impala/bin/generate_junitxml.py --step create-load-data --error 'Error in /home/progers/Impala/testdata/bin/create-load-data.sh at line 85:     -cm_host)'
```

The above is from an attempt to add a new table unrelated to TPC-H, though that is what is claimed to have failed. The log will tell you the problem is related to `-cm_host`, but the experts will tell you that the message is completely wrong and that you should look elsewhere.

Your mission is to paw through dozens of log files trying to figure out what might have gone wrong. This usually takes many hours, so be patient.

The first thing everyone suggests is that you ran out of disk space. Loading data takes ~100-150GB of disk. The error could appear in any of the log files: HDFS, Kudu, HMS... Or, you can simply use `df` to check disk space.

For minor issues, check if the output mentions a log file for one of the generated SQL files:

```
21:57:29 Error executing hive SQL:
  /home/user/Impala/logs/data_loading/sql/functional/load-functional-query-exhaustive-hive-generated-text-none-none.sql
  See: /home/user/Impala/logs/data_loading/sql/functional/load-functional-query-exhaustive-hive-generated-text-none-none.sql.log
```

The log may provide hints. I saw one case where a lack of a semi-colon in a prior entry caused my new entry to fail.

Sometimes things get so badly mangled that you may need to delete the VM on which you are running Impala and create a new one. (I had one failure that no one could diagnose: I had to build an entirely new machine to recover.)

## Example: `manynulls`

Here is an example of how the system works for a table created via SQL statements: the `manynulls` table. First, here is the definition in `functional_schema_template.py`:

```
====
---- DATASET
functional
---- BASE_TABLE_NAME
manynulls
---- COLUMNS
id int
nullcol int
---- ALTER
-- Ensure the nulls are clustered together.
ALTER TABLE {table_name} SORT BY (id);
---- CREATE_KUDU
DROP VIEW IF EXISTS {db_name}{db_suffix}.{table_name};
DROP TABLE IF EXISTS {db_name}{db_suffix}.{table_name}_idx;

CREATE TABLE {db_name}{db_suffix}.{table_name}_idx (
  kudu_idx BIGINT PRIMARY KEY,
  id INT,
  nullcol INT NULL
)
PARTITION BY HASH (kudu_idx) PARTITIONS 3 STORED AS KUDU;
CREATE VIEW {db_name}{db_suffix}.{table_name} AS
SELECT id, nullcol
FROM {db_name}{db_suffix}.{table_name}_idx;
---- DEPENDENT_LOAD
INSERT OVERWRITE TABLE {db_name}{db_suffix}.{table_name}
SELECT id, nullcol
FROM {db_name}.{table_name};
---- DEPENDENT_LOAD_KUDU
INSERT into TABLE {db_name}{db_suffix}.{table_name}_idx
SELECT row_number() over (order by id),
       id, nullcol
FROM {db_name}.{table_name};
---- LOAD
INSERT OVERWRITE TABLE {db_name}{db_suffix}.{table_name}
SELECT id, if((id div 500) % 2 = 0, NULL, id) as nullcol
FROM functional.alltypesagg;
====
```

In `functional/schema-constraints.csv`:

```
# liketbl, tblwithraggedcolumns and manynulls all have
# NULLs in primary key columns. hbase does not support
# writing NULLs to primary key columns.
table_name:manynulls, constraint:exclude, table_format:hbase/none/none
```

The table template gives rise to many versions of the table, except (as shown above) for HBase. Here is the one in `create-functional-query-exhaustive-impala-generated-text-none-none.sql`:

```
CREATE EXTERNAL TABLE IF NOT EXISTS functional.manynulls (                                                                              
id int,                                                                                   
nullcol int                                                                               
)                                                                                         
STORED AS TEXTFILE                                                                        
LOCATION '/test-warehouse/manynulls';                                                     
                                                                                          
USE functional;                                                                           
-- Ensure the nulls are clustered together.                                               
ALTER TABLE manynulls SORT BY (id);
```

Notice that the `CREATE TABLE` uses the `DATASET`, `BASE_TABLE_NAME` and `COLUMNS` fields (this table has no partitions.)

Then, the `DATASET` and `ALTER` sections are used to generate the block that contains `ALTER TABLE`.

Then `load-functional-query-exhaustive-hive-generated-text-none-none.sql` contains the `LOAD` block:

```
INSERT OVERWRITE TABLE functional.manynulls                                               
SELECT id, if((id div 500) % 2 = 0, NULL, id) as nullcol                                  
FROM functional.alltypesagg;  
```

Finally, this table has no stats computed since the table does not appear in the list in `compute-stats.sh`:

```
    --table_names="alltypes,alltypesagg,alltypesaggmultifilesnopart,alltypesaggnonulls,
    alltypessmall,alltypestiny,jointbl,dimtbl,stringpartitionkey,nulltable,alltypespart"
```
