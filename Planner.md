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

| Join Side | Plan Tree | Thrift | Exec | Describe |
| --------- | --------- | ------ | ---- | -------- |
| Probe | 0 | Earlier | 0 | Later, at same level |
| Build | 1 | Later | 1 | Earlier, indented |

Planner structure:

```
HashJoinNode(Probe, Build)

NestedLoopJoinNode(Outer, Inner)
```

`DESCRIBE` structure:

```
HASH JOIN
|--<build side>
<probe side>

NESTED LOOP JOIN
|--<inner loop>
<outer loop>
```

Reference material:

* `blocking-join.cpp`: "Abstract base class for join nodes that block while consuming all rows from their right child in Open()." For a hash join, the side consumed in open is the build side, so build == right, probe = left.
* `blocking-join.cpp`: `BlockingJoinNode::ProcessBuildInputAndOpenProbe`, opens `child(0)` in Open with comment "Open the left child". So, left == 0 --> probe = 0, build = 1.
* `nested-loop-join.cpp`: `FindBuildMatches` mentions `while (!build_row_iterator_.AtEnd()) which shows that the build side is the inner loop side. Thus, the probe side is the outer loop.
* `exec-node.cpp`, `CreateTreeHelper` populates children in increasing order as it iterates over the Thrift nodes. From the `.h` file: "Creates exec node tree from list of nodes contained in plan via depth-first traversal." This means that `child(0)` occurs in the file before that child's nodes, and before the nodes for `child(1)`.
* `PlanNode.java`, `treeToThriftHelper``` adds nodes to the "container" in tree order, so `getChild(0)` occurs earlier than ```getChild(1)```. Thus, child index order in the planner matches that in the exec engine.
* `PlanNode.java`, `getExplainString` builds the `DESCRIBE` string is in the order opposite of children. A comment explains that Child 2 appears first, indented. Child 1 appears last. (Translating from the comment to indexes, `getChild(1)` appears first, `getChild(0)` appears last. That is, confusingly, the child order in `EXPLAIN` is opposite to that in the Planner, Thrift and the exec engine.

