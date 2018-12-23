## Joins

There is great confusion over which child is which when working with joins.

Definitions:

| Join | Side | Aliases | Description |
| ---- | ---- | ------- | ----------- |
| Hash | Build | Right | The side used to build the hash table. All rows are read before any probe rows. |
| Hash | Probe | Left | The side used to probe against the hash table. |
| Nested Loop | Inner | Build, Right | The inner part of the loop: the set of rows cached, iterated over for each outer row. |
| Nested Loop | Outer | Probe, Left | The outer loop, each row is visited once, all inner rows are visited for each outer row. |

Locations:

| Join | Side | Plan Tree | Thrift | Exec | Describe |
| ---- | ---- | --------- | ------ | ---- | -------- |
| Hash | Build | | | 1 | |
| Hash | Probe | | | 0 | |
| Nested Loop | Build | | | 1 | | 
| Nested Loop | Probe | | | 0 | |

Reference material:

* ```blocking-join.cpp```: "Abstract base class for join nodes that block while consuming all rows from their right child in Open()." For a hash join, the side consumed in open is the build side, so build == right, probe = left.
* ```blocking-join.cpp```: ```BlockingJoinNode::ProcessBuildInputAndOpenProbe```, opens ```child(0)``` in Open with comment "Open the left child". So, left == 0 --> probe = 0, build = 1.
* ```nested-loop-join.cpp```: ```FindBuildMatches``` mentions ```while (!build_row_iterator_.AtEnd())``` which shows that the build side is the inner loop side. Thus, the probe side is the outer loop.
