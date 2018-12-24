## Overview

Major steps:

* Query text —> (parser( —> AST
* AST —> (single node planner) —> single node plan
* Single node plan —> (distributed planner) —> distributed plan
* Distributed plan —> (planner) —> executable fragments
* Executable fragments —> Thrift

### Optimization in Impala

Note that Impala does not use a "logical plan" or optimizer in the classic sense. The focus is on producing an executable plan and is based on the assumption that moving from an AST to a distributed plan is a simple, deterministic process. Impala does not evaluate alternatives: it assumes that there is one correct mapping for all plans.

Work that would be done in an optimizer in other projects is done as plain old code steps in Impala. That is, Impala does not need Calcite, say, to figure out whether to push a filter condition to the scan: Impala always does so. Impala does not need a cost-based model to work out the best plan as it always follows the same heuristic steps which have, presumably, been shown to work during Impala's end-to-end testing.

Instead, the focus in the planner is to set up the details needed in order to generate the Thrift plan: the planner moves to implementation details as soon as possible, rather than working through a logical plan first as is done in other products.

### Optimization via Local Hash Table Size Minimization

The limited optimization that is done occurs in `SingleNodePlanner.createCheapestJoinPlan()` which:

* Given a set of table nodes of the form (ti-1, ti, ti+1), in which ti is the target table, and ti-1 and ti+1 are links to the previous and next tables in FROM clause ordering,
* Loop through all tables not yet in the plan, looking for join candidates,
* Pick the one with the smallest materialized size to "minimize the memory consumption of the materialized hash tables".

The logic for this is quite convoluted. Here's an attempted explanation.

### TableRef

The function works with a `TableRef` which are "references to views, base tables (Hdfs, HBase or DataSource tables), and nested collections." Surpisingly, it "Contains the join specification." That is, a `TableRef` is not only a table, it is also a join of that table with another `TableRef`. That is, in the join notation:

```
t1 >< t2
```

The `TableRef` encapsulates the `(t1 ><)` portion, with a separate `TableRef`, referenced by the `leftTableRef_` field, representing `t2`. Said another way, a `TableRef`, despite its name, is a join and the right side of a join, with a link to the left side.

### Finding the Cheapest Plan

Input to the `createCheapestJoinPlan()` function is:

* A list of `parentRefPlans` which is a list of pairs of `TableRef`s and their `ScanNode`s. These are the "uncorrelated" table: those that do not reference tables in another query block.

The function works in two steps. The first loops over all the (table, scan node) pairs to get the cardinality of the scan. This comes from the scan node and (presumably) reflects any predicates ("conjuncts") applied to that scan node. Thus, the cardinality of the scan node will typically be less than the cardinality of the table itself.

Given the scan cardinality, compute the materialized size as the scan cardinality * average row width:

```
      long materializedSize =
          (long) Math.ceil(plan.getAvgRowSize() * (double) plan.getCardinality());
```

From this, create a new list of candidates: pairs of (table ref, materialized size) pairs.

The next step performs an optimization process. 

### Join Chains

Impala tries to create joins as a chain:

```
(((t1 >< t2) >< t3) >< t4)
```

The left is the probe side of the join, the right is the build side. The output of one join feeds into the probe side of the next.

### Minimize Hash Table Size

We want the largest cardinality on the right (probe) side, the smaller cardinality on the left (build) side. So, we want to chose a `t1` with the maximum scan cardinality, then choose a `t2` that minimizes the cardinality of the inner-most join. We then choose a minimum cardinality `t3` that minimizes the output cardinality of the next join, an so on.

Notice that there are two minimization goals: one is to minimize the build side of a join (the input cardinality of the right-side table), and we want to minimize the output cardinality of the join itself. The code is not clear on how it achieves this multi-objective optimization.

To achieve this, the code sorts the list of `TableRef`s by decreasing order of the materialized size of the scan cardinality. (That is, by decreasing estimated size of the hash table required when using that table on the build side.) As the code says, "order candidates by descending materialized size; we want to minimize the memory consumption of the materialized hash tables required for the join sequence".

Then, iterate over the tables, from largest to smallest materialized size and attempt to create a join plan by calling `createJoinPlan()`. We want a plan that takes the given table as its left (hence probe) node. Since the tables are ordered by materialized size, we'd like the largest one to be on the probe side of a join. For example, if a table returns 1 billion rows, while another table returns 10, we'd rather put the larger table on the probe side.

The `createJoinPlan()` function seeks to "minimize the resulting cardinality at each step in the join chain, which minimizes the total number of hash table lookups." Note that this is a bold assertion. Rather than evaluating a number of different join orders, and choosing the one with the overall minimal cost, it asserts that we can find that minimum one step at a time: by minimizing each step we minimize the total.

### Potential Pitfalls

Unfortunately, this can result in picking a minimal first join that results in a very poor choice for a later join. If we have three tables of cardinality 10, 100 and 1000, we achieve a minimum via:

```
(t1000 >< t10) >< t100
```

But this only works if the `t1000` and `t10` table have a many-to-one (M:1) relationship. If they have a many-to-many (M:M) relationship, or no relationship at all, we produce a cross-join which blows up the output cardinality of the join. That is, in the worst case, output cardinality could be 1000 * 10 = 10,000. Then, assuming a M:1 relationship with t100, the cross product can be reduced back down to 1000 rows, say. The total has table size is 110, but we've processed 10K + 1000 + 100 + 10 = 11,110 rows.

Instead, total cost may be minimized by exploiting the M:1 relationships, which might require:

```
(t1000 >< t100) >< t10
```

If we t1000:t100 is M:1 as is `(t1000 >< t100)`:t10, then the cardinality out of the two joins is no larger than 1000 for a total of 2000. The total has table size is the same.

The lesson here is that cardinality by itself is not sufficient, the algorithm just also consider the selectivity of the join which requires knowledge of table relationships.

Note that, in Impala terminology, a 1:M relationship is called "PK/FK", while M:1 is "FK/PK".

### Minimal-Cardinality Join Selection

To handle this extra consideration, `createJoinPlan()` loops over all tables not yet part of the plan. For each it creates a candidate join between the given probe table and the candidate build table. The join node computes the likely output cardinality using the predicates assigned to the join and a number of heuristics.

If multiple tables are candidates, the function chooses the one with the smallest output cardinality. This then answers the question of how the code achieves the dual optimization goals.

* `createCheapestJoinPlan()` picks the largest-cardinality table on the probe side of the inner-most join, while
* `createJoinPlan()` picks the join with that table the results in the smallest output cardinality, then iterates to join all remaining tables using the same criteria, building the join tree from bottom to top.

There are nuances, such as special handling of outer and semi-joins.

The above relies on a good join cardinality estimate from the join node.

### Join Implementation Selection

The `createJoinPlan()` function calls `createJoinNode()` to create a join. For a normal inner join, the decision is very simple:

* If there are no equality predicates, use a nested loop join.
* If the build side produces a single row, use a nested loop join.
* Else use a hash join.

Note that there is no special handling for large build-side cardinalities. Perhaps we assume that distribution will keep memory manageable, or perhaps the joins both spill to disk. This is a topic to investigate later.

Note also that there is no special handling of the O(n^2) problem with a nested loop join for large input cardinalities. Perhaps since Impala is specialized for 1:M relationships ("FK/FK" relations) the issue does not arise in practice.