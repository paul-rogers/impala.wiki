## Overview

Major steps:

* Query text —> (parser) —> AST
* AST —> (single node planner) —> single node plan
* Single node plan —> (distributed planner) —> distributed plan
* Distributed plan —> (planner) —> executable fragments
* Executable fragments —> Thrift

## Optimization in Impala

Note that Impala does not use a "logical plan" or optimizer in the classic sense. The focus is on producing an executable plan and is based on the assumption that moving from an AST to a distributed plan is a simple, deterministic process. Impala does not evaluate alternatives: it assumes that there is one correct mapping for all plans.

Work that would be done in an optimizer in other projects is done as plain old code steps in Impala. That is, Impala does not need Calcite, say, to figure out whether to push a filter condition to the scan: Impala always does so. Impala does not need a cost-based model to work out the best plan as it always follows the same heuristic steps which have, presumably, been shown to work during Impala's end-to-end testing.

Instead, the focus in the planner is to set up the details needed in order to generate the Thrift plan: the planner moves to implementation details as soon as possible, rather than working through a logical plan first as is done in other products.

## Optimization via Local Hash Table Size Minimization

The limited optimization that is done occurs in `SingleNodePlanner.createCheapestJoinPlan()` which:

* Given a set of table nodes of the form (ti-1, ti, ti+1), in which ti is the target table, and ti-1 and ti+1 are links to the previous and next tables in FROM clause ordering,
* Loop through all tables not yet in the plan, looking for join candidates,
* Pick the one with the smallest materialized size to "minimize the memory consumption of the materialized hash tables".

The logic for this is quite convoluted. Here's an attempted explanation.

## TableRef

The function works with a `TableRef` which are "references to views, base tables (Hdfs, HBase or DataSource tables), and nested collections." Surpisingly, it "Contains the join specification." That is, a `TableRef` is not only a table, it is also a join of that table with another `TableRef`. That is, in the join notation:

```
t1 >< t2
```

The `TableRef` encapsulates the `(t1 ><)` portion, with a separate `TableRef`, referenced by the `leftTableRef_` field, representing `t2`. Said another way, a `TableRef`, despite its name, is a join and the right side of a join, with a link to the left side.

## Finding the Cheapest Plan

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

## Join Chains

Impala tries to create joins as a chain:

```
(((t1 >< t2) >< t3) >< t4)
```

The left is the probe side of the join, the right is the build side. The output of one join feeds into the probe side of the next.

## Minimize Hash Table Size

We want the largest cardinality on the right (probe) side, the smaller cardinality on the left (build) side. So, we want to chose a `t1` with the maximum scan cardinality, then choose a `t2` that minimizes the cardinality of the inner-most join. We then choose a minimum cardinality `t3` that minimizes the output cardinality of the next join, an so on.

Notice that there are two minimization goals: one is to minimize the build side of a join (the input cardinality of the right-side table), and we want to minimize the output cardinality of the join itself. The code is not clear on how it achieves this multi-objective optimization.

To achieve this, the code sorts the list of `TableRef`s by decreasing order of the materialized size of the scan cardinality. (That is, by decreasing estimated size of the hash table required when using that table on the build side.) As the code says, "order candidates by descending materialized size; we want to minimize the memory consumption of the materialized hash tables required for the join sequence".

Then, iterate over the tables, from largest to smallest materialized size and attempt to create a join plan by calling `createJoinPlan()`. We want a plan that takes the given table as its left (hence probe) node. Since the tables are ordered by materialized size, we'd like the largest one to be on the probe side of a join. For example, if a table returns 1 billion rows, while another table returns 10, we'd rather put the larger table on the probe side.

The `createJoinPlan()` function seeks to "minimize the resulting cardinality at each step in the join chain, which minimizes the total number of hash table lookups." Note that this is a bold assertion. Rather than evaluating a number of different join orders, and choosing the one with the overall minimal cost, it asserts that we can find that minimum one step at a time: by minimizing each step we minimize the total.

## Potential Pitfalls

Unfortunately, this can result in picking a minimal first join that results in a very poor choice for a later join. If we have three tables of cardinality 10, 100 and 1000, we achieve a minimum via:

```
(t1000 >< t10) >< t100
```

But this only works if the `t1000` and `t10` table have a many-to-one (M:1) relationship. If they have a many-to-many (M:M) relationship, or no relationship at all, we produce a cross-join which blows up the output cardinality of the join. That is, in the worst case, output cardinality could be 1000 * 10 = 10,000. Then, assuming a M:1 relationship with t100, the cross product can be reduced back down to 1000 rows, say. The total has table size is 110, but we've processed 10K + 1000 + 100 + 10 = 11,110 rows.

Instead, total cost may be minimized by exploiting the M:1 relationships, which might require:

```
(t1000 >< t100) >< t10
```

If we  believe that `t1000:t100` is M:1 as is `(t1000 >< t100):t10`, then the cardinality out of the two joins is no larger than 1000 for a total of 2000. The total has table size is the same.

The lesson here is that cardinality by itself is not sufficient, the algorithm just also consider the selectivity of the join which requires knowledge of table relationships.

Note that, in Impala terminology, a 1:M relationship is called "PK/FK", while M:1 is "FK/PK".

## Minimal-Cardinality Join Selection

To handle this extra consideration, `createJoinPlan()` loops over all tables not yet part of the plan. For each it creates a candidate join between the given probe table and the candidate build table. The join node computes the likely output cardinality using the predicates assigned to the join and a number of heuristics.

If multiple tables are candidates, the function chooses the one with the smallest output cardinality. This then answers the question of how the code achieves the dual optimization goals.

* `createCheapestJoinPlan()` picks the largest-cardinality table on the probe side of the inner-most join, while
* `createJoinPlan()` picks the join with that table the results in the smallest output cardinality, then iterates to join all remaining tables using the same criteria, building the join tree from bottom to top.

There are nuances, such as special handling of outer and semi-joins.

The above relies on a good join cardinality estimate from the join node.

## Join Implementation Selection

The `createJoinPlan()` function calls `createJoinNode()` to create a join. For a normal inner join, the decision is very simple:

* If there are no equality predicates, use a nested loop join.
* If the build side produces a single row, use a nested loop join.
* Else use a hash join.

Note that there is no special handling for large build-side cardinalities. Perhaps we assume that distribution will keep memory manageable, or perhaps the joins both spill to disk. This is a topic to investigate later.

Note also that there is no special handling of the O(n^2) problem with a nested loop join for large input cardinalities. Perhaps since Impala is specialized for 1:M relationships ("FK/FK" relations) the issue does not arise in practice.

## Join Cardinality Estimation

Join cardinality is estimated in `JoinNode.computeStats()`, and especially in `getJoinCardinality()`, which implements the infamous "FK/PK" heuristics. "The FK/PK detection logic is based on the assumption that most joins are FK/PK. ... In the absence of relevant stats, we assume FK/PK with a join selectivity of 1." As noted above, M:1 is more common name for "FK/PK".

Note that the assumption might work in general, but is being evaluated where we cannot be certain. The loop earlier simply picked a candidate R table to join with the given L table. We don't know if the candidate has any relationship with the L table. So, if we assume one, we may grossly underestimate join cardinality.

Better would be to assume a M:1 relationship exists only between tables where the user has explicitly expressed a join in the query.

Earlier logic ensured that the larger table is on the probe (left) side. So, the code assumes that the L is the detail table with the foreign key (FK), while the smaller build-side table is the master table with the primary key (PK). That is L:R is M:1, joined on `L.<FK> = R.<PK>`.

Next, let's translate the code's naming to the more traditional (and descriptive, if somewhat offensive) RDBMS naming:

* *master table:* the 1 side fo the M:1 relationship, has a unique primary key (PK) typically enforced via a unique index. Referred to as the R (build) table in Impala.
* *detail table:* the M side of the M:1 relationship, has a non-unique foreign key (FK) that points to one entry in the master table. Referred to as the L (probe) table in Impala.

To paraphrase the comment, cardinality estimation is:

```
cardinality = |scan(d)| * (|scan(m)| / |m|) * (NDV(m.pk) / NDV(d.fk))
```

Where:

* `|scan(d)|` is the cardinality of the detail scan after applying any predicates to the table cardinality.
* `|scan(m)|` is the same for the master scan.
* `|m|` is the cardinality of the master table itself.
* `NDV(m.pk)` is the NDV of the presumed primary key column in the master (right, build, smaller) table.
* `NDV(d.fk)` is the NDV of the presumed foreign key column in the detail (left, probe, larger) table.

Let's tear this apart.

In RDBMS, a Primary Key is a unique column (or, more typically, set of columns) that are generally indexed via a unique index, ensuring uniqueness. Since keys are unique:

```
NDV(m.pk) = |m|
```

Then since there is a M:1 relationship between the detail (d) and master (m) tables:

```
NDV(d.fk) <= |m| << |d|
```

We can also determine the selectivity of the predicates on the master table:

```
selectivity(m) = |scan(m)| / |m|
```

The result varies from 0 (no rows match the predicates) to 1 (all rows match).

There is some built-in selectivity: perhaps not all the primary keys are actually referenced. In fact, we can figure out how many actually are used:

```
coverage = NDV(d.fk) / NDV(m.pk)
```

If all primary keys appear in the detail table, coverage is 1. If none appear (the detail table is empty), then coverage is 0.

The predicates for the detail scan likewise eliminated some number rows, so we have `|scan(d)|` rows to consider. How many of them will match the join? If we assume every detail row matches some master row, and we retained `selectivity(m)` rows, then the number of remaining detail rows after the join should be:

```
|join| = |scan(d)| * selectivity(m) * coverage
```

That is, we only consider scanned rows. We only worry about the ratio primary keys actually selected as given by `selectivity(m)`. And, we'll only match those keys actually referenced as given by `coverage`.

### Bug in the Code

If we expand this out we'll get a surprise:

```
|join| = |scan(d)| * selectivity(m) * coverage
|join| = |scan(d)| * (|scan(m)| / |m|) * (NDV(d.fk) / NDV(m.pk))
```

Compare this to the formula in the code:

```
cardinality = |scan(d)| * (|scan(m)| / |m|) * (NDV(m.pk) / NDV(d.fk))
```

If the formula explained in the comments is the one actually implemented, it contains a severe error: the cardinality will explode up wards the smaller the coverage because the formula in the code has the coverage inverted.

The actual formula in the comments (with some annotations) is:

```
              |scan(L)|     |scan(R)|
              ----^-----    ----^-----
cardinality = |child(0)| * (|child(1)| / |R|) * (NDV(R.d) / NDV(L.c))

L = detail, L.c = d.fk
R = master, R.d = m.pk
```

Using this, we can check how the code implements the formula:

```
      ndvRatio = slots.rhsNdv() / slots.lhsNdv();
      double rhsSelectivity = rhsCard / slots.rhsNumRows();
      long joinCard = (long) Math.ceil(lhsCard * rhsSelectivity * ndvRatio);
```

Indeed, the code is wrong. Let's see how. Let's assume that our detail table has 10K rows, our master table 100 rows, and that only 25 of the master records are referenced. Let's assume the scans remove no rows. Using the formula derived above:

```
|join| = |scan(d)| * (|scan(m)| / |m|) * (NDV(d.fk) / NDV(m.pk))
       = |d| * (|m| / |m|) * (NDV(d.fk) / NDV(m.pk))
       = 10,000 * 1 * (25 / 100)
       = 10,000 / 4
       = 2,500
```

Using the formula from the code:

```
L = d
R = m
cardinality = |child(0)| * (|child(1)| / |R|) * (NDV(R.d) / NDV(L.c))
            = |scan(L)| * (|scan(R)| / |R|) * (NDV(R.d) / NDV(L.c))
            = |scan(d)| * (|scan(m)| / |m|) * (NDV(m.pk) / NDV(d.fk))
            = |d| * (|m| / |m|) * (NDV(m.pk) / NDV(d.fk)) 
            = 10,000 * 1 * (100 / 25)
            = 10,000 * 4
            = 40,000
```

As a result, the fewer of the primary keys are referenced, the more we expect the input rows to be replicated.

Let's think about this. Perhaps this is an attempt to somehow smoothly convert to the standard Cartesian product result:

```
|join| = |t1| * |t2|
```

In the limit, when the detail table references just one row in the master table, we get the above. But, this seems not to make common sense: if the detail table joins with only one master table row, then the join cardinality cannot grow any larger than the detail table cardinality!

If we assume that a M:1 (FK/PK) relationship does exist, then each detail row points to exactly one master table row. The cardinality of the join cannot grow beyond that of the detail table, it can only shrink reflecting the subset of master key columns actually selected.

Printing out the `ndvRatio` when running some queries:

```
ndv ratio = 2.0977582147609786
ndv ratio = 3.3183831043488135
ndv ratio = 2.0977582147609786
ndv ratio = 2.0977582147609786
```

So, this seems like a real bug.

### Enhancement

Once the bug is fixed, we can notice another improvement. For planner test:

```
ndv ratio = 1.5245451773554224
ndv ratio = 0.10545630784098954
ndv ratio = 0.959424038561171
ndv ratio = 335.3333333333333
```

Let's assume we invert these. We get the corrected values:

```
0.67
10
1.04
0.003
```

If we assume that this really is a 1:M relationship then `ndv(fk) <= ndv(pk)` and `ndv(fk) / ndv(pk) <= 1`. If we see a ratio significantly above 1, we know that this is not a 1:M relationship and we should use the fallback (cross product) cardinality.

## Example

Let's try the logic on a real-world example. Suppose we have records for a set of universities, each with a table of students, classes and enrollments.

* univ( _uid_, uname)
* stud( _sid_, uid, sname), stud.uid --> univ,uid
* clas( _cid_, uid, cname), class.uid --> univ.uid
* enrl( _eid_, uid, sid, cid), enrl.uid --> univ.uid, enrl.sid -> stud.sid, enrl.cid --> clas.cid

The _bold_ columns are primary keys, ndv( _t.pk_ ) = |t|.

We have some stats:

* `|univ| = 10`
* `|clas| = 1000` (100 classes per university)
* `|stud| = 10K` (1K students per university)
* `|enrl| = 40K` (40 students per class, 4 classes per student)
* `NDV(uname) = 10` (names are unique)
* `NDV(cname) = 250` (some duplicate class names across universities)
* `NDV(enrl.sid) = 10K` (all students take at least one class)
* `NDV(enrl.cid) = 1000` (all classes contain at least one student)
* `NDV(enrl.uid), NDV(clas.uid), NDV(stud.uid) = 10` (all universities have data)

Suppose we express a query:

```
SELECT cname, sname
FROM enrl e
JOIN clas c ON e.eid = c.cid
JOIN stud s ON e.sid = s.sid
JOIN univ u ON e.uid = u.uid
WHERE uname = "State U" AND cname = "CS 101"
```

Using Impala's logic,

* `|scan(univ)| = 1`
* `|scan(clas)| = |clas| / NDV(cname) = 1000 / 250 = 4`

The largest scan cardinality is scan(enrl) at 40K, so that becomes the probe of the first join.

Because all primary keys are referenced by foreign keys, we can ignore the adjustment factor. So, the join cardinality for join candidates is:

```
|enrl >< clas| = |enrl| * |scan(cls)| / |clas|
               = 40K * (4 / 1K) = 160
|enrl >< stud| = |enrl| * |scan(stud)| / |stud|
               = 40K * (10K / 10K) = 40K
|enrl >< univ| = |enrl| * |scan(univ)| / |univ|
               = 40K * (1 / 10) = 4K 
```

Given this, we'd pick `enrl >< clas` using predicate `enrl.cid = cls.cid`. The actual output cardinality will be about what is predicted.

Next round. Let's call the result of the above join `tmp1`:

```
|tmp1 >< stud| = |tmp1| * |scan(stud)| / |stud|
               = 160 * (10K / 10K) = 160
|tmp1 >< univ| = |tmp1| * |scan(univ)| / |univ|
               = 160 * (1 / 10) = 16 
```

This underestimates the number of enrollments for "CS 101" at "State U" because we don't realize that the name is correlated with the University.

We'll pick `tmp1 >< univ` on `e.uid = u.uid` to produce `tmp2`, leaving one final choice

```
|tmp2 >< stud| = |tmp2| * |scan(stud)| / |stud|
               = 16 * (10K / 10K) = 16
```

The expected answer is the average number of students per class, or about 40.

## Cardinality for Normal (non-M:1) Case

Assume two tables, left (`l`) and right (`r`), with no predicate. We have a Cartesian product:

```
|l >< r| = |l| * |r|
```

Suppose we have an equi-join predicate: `l.a = r.b` and that we have the NDV values for both columns.

Lets assume the left is the probe side. How many rows will it match? It will match all the rows with a given value, or |b=x|, which is:

```
|r.b=x| = |r| / ndv(r.b)
```

And the total number of output rows, to a first approximation, is:

```
|join| = |l| * |r| / ndv(r.b)
```

If all values in r are unique, then `|r| / ndv(r.b)` is one and we match one row. If all values are the same, `|r| / ndv(r.b) = |r|`, so we match all rows (or none).

Next, how many rows will appear on the left (probe) side? It is the output of the previous join, or the scan of the table in that node, thus `scan(l)`.

How many rows on the right? Impala requires that the right side be a table, so the number is `|scan(r)|`. (Actually, either side can be a table scan, but the reasoning is symmetrical.) If we randomly sample the r table to get scan(r), then we assume we randomly sample r.b as well, reducing the NDV. So, the next approximation is:

```
|l >< r| = |scan(l)| * |scan(r)| / ndv(r.b)
```

The above assumes that all rows from l match rows in r. But, if there are more key values in l than r, some can't match, and visa-versa. What is the probability that a row from l will find a match? We can reason it out like this:

* If there are fewer values in l.a than in r.b, we can assume all will match.
* If there are more values in l.a than in r.b, we can assume we'll match all values in l.a, then discard the extra values that don't match.

So, the probability of a match, `p(match)` from the l perspective is:

```
p(match for l row) = 1 if ndv(l.a) <= ndv(r.b),
                     ndv(r.b) / ndv(l.a) otherwise
                   = min(1, ndv(r.b) / ndv(l.a))
```

The reasoning is symmetrical. So:

```
p(match for r row) = 1 if ndv(r.b) <= ndv(l.a).
                     ndv(l.a) / ndv(r.b) otherwise.
                   = min(1, ndv(l.a) / ndv(r.b))
```

Combining the two:

```
p(match) = ndv(r.b) / ndv(l.a) if ndv(r.b) < ndv(l.a),
           ndv(l.a) / ndv(r.b) otherwise.
```

Let's check. If the ndv's are equal, the probability of a match is 1. If either table is empty, the probability is 0. If ndv(l.a) is half that of ndv(l.b) the probability is 0.5 and visa versa. All good.

Putting it all together:

```
|l >< r| = |scan(l)| * |scan(r)| / ndv(r.b) * p(match)
```

For the case that `ndv(l.a) > ndv(r.b)`:

```
|l >< r| = |scan(l)| * (|scan(r)| / ndv(r.b)) * (ndv(r.b) / ndv(l.a))
         = |scan(l)| * |scan(r)| / ndv(l.a)
         = (|scan(l)| / ndv(l.a)) * |scan(r)|
```

Think if this as the inverse of the above: every row in r matches the set of rows in l with the same key value.

The code uses the following:

```
      double lhsAdjNdv = slots.lhsNdv();
      if (slots.lhsNumRows() > lhsCard) lhsAdjNdv *= lhsCard / slots.lhsNumRows();
      double rhsAdjNdv = slots.rhsNdv();
      if (slots.rhsNumRows() > rhsCard) rhsAdjNdv *= rhsCard / slots.rhsNumRows();
      long joinCard = Math.round((lhsCard / Math.max(1, Math.max(lhsAdjNdv, rhsAdjNdv))) *
          rhsCard);
```

Where:

* `lhsCard` is the output cardinality of the l (previous join) table or `|l|`
* `rhsCard` is the output cardinality of the r (scanned) table or `|scan(r)|`
* `slots.lhsNdv()` is the NDV of the left key or `ndv(l.a)`
* `slots.lnsNumRows()` is the cardinality of the LHS table, or `|l|`
* `slots.rhsNdv()` is the NDV of the right key or `ndv(r.a)`
* `slots.rnsNumRows()` is the cardinality of the LHS table, or `|r|`

Translated to our notation:

```
adjNdv(l.a) = ndv(l.a) * ( |scan(l)| / |l| if |l| > |scan(l)|, 1 otherwise )
adjNdv(r.b) = ndv(r.b) * ( |scan(r)| / |r| if |r| > |scan(r)|, 1 otherwise )
|join| = |scan(l)| * |scan(r)| / max( adjNdv(l.a), adjNdv(r.b) )
```

Since `|scan(x)| <= |x|` we can reduce the above to:

```
adjNdv(l.a) = ndv(l.a) * |scan(l)| / |l|
adjNdv(r.b) = ndv(r.b) * |scan(r)| / |r|
|join| = |scan(l)| * |scan(r)| / max( adjNdv(l.a), adjNdv(r.b) )
```

For one case:

```
|join| = |scan(l)| * |scan(r)| / adjNdv(l.a)
       = |scan(l)| * |scan(r)| / (ndv(l.a) * |scan(l)| / |l|)
       = |scan(l)| * |scan(r)| * |l| / (ndv(l.a) * |scan(l)|)
       = |scan(l)| * |scan(r)| * (|l| / |scan(l)|) / ndv(l.a)
```

Comparing the two results

```
|l >< r|  = |scan(l)| * |scan(r)| / ndv(l.a)
         != |scan(l)| * |scan(r)| * (|l| / |scan(l)|) / ndv(l.a)
```

The only way we get the code's answer is if we assume `|l| / |scan(r)| = 1` which seems unlikely. That is, the code applies an unnecessary multiplication factor that increases as the ratio of scanned rows decreases.

So, another bug. Let's check.

* `|l| = 10000`
* `|r| = 100`
* `scan(l) = 3000`
* `scan(r) = 50`
* `ndv(l.a) = 40`
* `ndv(r.a) = 20`

So:

```
|l >< r| = |l| * |r| * adjustments
```

Adjustments:

* The left side scan returns only 30% of the total rows. 
* The left hand has twice the key values of the right, so we have to discard half of the left rows.
* Of the l keys with a match in r, it will match, on average, 100/20 = 5 rows.
* But half of r is filtered out, reducing the available matching rows.

And:

```
|l >< r| = (|l| / 2) * (|r| / 20 / 2)
         = 10000 * 30% / 2 * 100 * / 20 / 2
         = 1500 * 2.5
         = 3750
```

Using the formula derived above:

```
p(match) = ndv(r.b) / ndv(l.a) if ndv(r.b) < ndv(l.a),
           ndv(l.a) / ndv(r.b) otherwise
|l >< r| = |scan(l)| * |scan(r)| * (|r| / ndv(r.b)) * p(match)
         = |scan(l)| * |scan(r)| * (|r| / ndv(r.b)) * (ndv(r.b) / ndv(l.a))
         = |scan(l)| * |scan(r)| * |r| / ndv(l.a)
         = 3000 * 50 * 100 / 40
         = 3750
```

Which all works out.

Using the code's formula:

```
|l >< r| = |scan(l)| * |scan(r)| * (|l| / |scan(l)|) / ndv(l.a)
         = (|scan(l)| / |scan(l)|) * |scan(r)| * |l| / ndv(l.a)
         = |scan(r)| * |l| / ndv(l.a)
         = 50 * 10,000 / 50
         = 10,000
```

Which does not quite work out.

## Compound Keys

The discussion above focused on a single key. Tables often have multiple keys. Impala's primary key detection algorithm uses a heuristic to detect such keys. Consider the simplest case, a simple table of stores and products:

```
inventory(store_id, product_id, quantity)
```

Assume every store caries every product. Then, if we have 10 stores and 100 products, we'd have 1000 entries in the table. The compound key `(store_id, product_id)` uniquely identifies each row. Further, `ndv(store_id)` = 10 and `ndv(product_id)` = 100. Thus, the heuristic is:

```
ndv(key1) * ndv(key2) ≈ |table|
```

In our case, 10 * 100 = 1000, so the math works.

The detection does not work as well for hierarchies. In the multi-tenant class registration system above, assume that each university has its own student id numbers. So, for the student table:

```
student(uid, sid, name)
```

Where `(uid, sid)` is the compound primary key. But, if each university has its own numbering system, the sids won't overlap much. In this case, with 10 universities of 1000 students each:

```
ndv(uid) = 10
ndv(sid) = 9000  (some overlap)
ndv(uid) * ndv(sid) = 90,000 ~= |student| = 10,000
```

Here, a Impala cannot detect the primary key. Instead, Impala would need an external hint. An RDBMS would define a unique index on these keys, which is a dead giveaway. Perhaps HMS can provide something similar.

## Simplifying the Problem

The above analysis reveals that the code is a bit overly complex: that there are not two cases ("PK/FK" and "generic") but just one.

Consider the generic formula, assuming all table rows for simplicity:

```
|l >< r| = |l| * |r| * (|r| / ndv(r.b)) * p(match)
```

Intuitively, each row from the left size matches a group of rows on the right hand side. How big is that group? It is the total rows divided by the ndv of the right hand key (assuming uniform key distribution), or:

```
|r 𝜎 r.b=x| = |r| / ndv(r.b)
```

The formula is the "the cardinality of a selection of table r where r.b equals some key value x". That's a mouthful, so let's abbreviate:

```
|r.b| = |r| / ndv(r.b)
```

We can now rewrite the equation above:

```
|l >< r| = |l| * |r| * (|r| / ndv(r.b)) * p(match)
         = |l| * |r| * |r.b| * p(match)
```

What happens as the number of right-hand keys increases? The group size decreases. The largest that the `ndv(r.b)` can get is `|r|`, so in the limit the group size goes to 1.

Let's assume we know from metadata that `ndv(r.b) = |r|`, then we can ignore the group size term, so:

```
|l >< r| = |l| * |r.b| * p(match)

|r.b| = 1

|l >< r| = |l| * |r.b| * p(match)
         = |l| * 1 * p(match)
         = |l| * p(match)
```

Now, let's recall the formula used in the 1:M ("PK/FK") case:

```
|d >< m| = |d| * p(match)
```

They are identical.

If we compare the full formula, the considers scan cardinalities:


