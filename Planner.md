## Overview

Major steps:

* Query text —> (parser( —> AST
* AST —> (single node planner) —> single node plan
* Single node plan —> (distributed planner) —> distributed plan
* Distributed plan —> (planner) —> executable fragments
* Executable fragments —> Thrift

Note that Impala does not use a "logical plan" or optimizer in the classic sense. The focus is on producing an executable plan and is based on the assumption that moving from an AST to a distributed plan is a simple, deterministic process. Impala does not evaluate alternatives: it assumes that there is one correct mapping for all plans.

Work that would be done in an optimizer in other projects is done as plain old code steps in Impala. That is, Impala does not need Calcite, say, to figure out whether to push a filter condition to the scan: Impala always does so. Impala does not need a cost-based model to work out the best plan as it always follows the same heuristic steps which have, presumably, been shown to work during Impala's end-to-end testing.

Instead, the focus in the planner is to set up the details needed in order to generate the Thrift plan: the planner moves to implementation details as soon as possible, rather than working through a logical plan first as is done in other products.

The limited optimization that is done occurs in `SingleNodePlanner.createCheapestJoinPlan()` which:

* Given a set of table nodes of the form (ti-1, ti, ti+1), in which ti is the target table, and ti-1 and ti+1 are links to the previous and next tables in FROM clause ordering,
* Loop through all tables not yet in the plan, looking for join candidates,
* Pick the one with the smallest materialized size to "minimize the memory consumption of the materialized hash tables".

The logic for this is quite convoluted. Here's an attempted explanation.

The function works with a `TableRef` which are "references to views, base tables (Hdfs, HBase or DataSource tables), and nested collections." Surpisingly, it "Contains the join specification." That is, a `TableRef` is not only a table, it is also a join of that table with another `TableRef`. That is, in the join notation:

```
t1 >< t2
```

The `TableRef` encapsulates the `(t1 ><)` portion, with a separate `TableRef`, referenced by the `leftTableRef_` field, representing `t2`. Said another way, a `TableRef`, despite its name, is a join and the right side of a join, with a link to the left side.

Input to the function is:

* A list of `parentRefPlans` which is a list of pairs of `TableRef`s and their `ScanNode`s. These are the "uncorrelated" table: those that do not reference tables in another query block.

The function works in two steps. The first loops over all the (table, scan node) pairs to get the cardinality of the scan. This comes from the scan node and (presumably) reflects any predicates ("conjuncts") applied to that scan node. Thus, the cardinality of the scan node will typically be less than the cardinality of the table itself.

Given the scan cardinality, compute the materialized size as the scan cardinality * average row width:

```
      long materializedSize =
          (long) Math.ceil(plan.getAvgRowSize() * (double) plan.getCardinality());
```

From this, create a new list of candidates: pairs of (table ref, materialized size) pairs.

Then, in the second step, sort the candidate list by materialized size: "order candidates by descending materialized size; we want to minimize the memory consumption of the materialized hash tables required for the join sequence".

As an aside, Impala tries to create joins as a chain:

```
(((t1 >< t2) >< t3) >< t4)
```

The left is the probe side of the join, the right is the build side. The output of one join feeds into the probe side of the next. So, we want to chose a `t2` that minimizes the build side of the first join, then a `t3` that minimizes the build side of the second join, and so on.

Next, iterate over the sorted tables. For each, attempt to create a join plan by calling `createJoinPlan()`. We want a plan that takes the give table as its left (hence probe) node. (This seems odd given that the sort attempted to minimize *build* size memory...)
