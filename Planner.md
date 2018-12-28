## Overview

Major steps:

* Query text —> (parser) —> AST
* AST —> (single node planner) —> single node plan
* Single node plan —> (distributed planner) —> distributed plan
* Distributed plan —> (planner) —> executable fragments
* Executable fragments —> Thrift

### References

Join planning is a well-explored field. Some good references:

* Ramakrishnan & Gehrke, "Database Management Systems", 2e, Chapter 14. (There is a newer edition available.) [R&K]
* Swami & Schiefer, [On the Estimation of Join Result Sizes](https://pdfs.semanticscholar.org/2735/672262940a23cfce8d4cc1e25c0191de7da7.pdf) [S&S]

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

## Assumptions

Impala uses a number of industry-standard assumptions:

* Left-deep plans (R&K, 2e, page 292)
* Data shape (S&S, section 2):
  1. Independence: Within each relation, values chosen from distinct columns that are involved in join predicates are independent.
  2. Uniformity of Attribute Values: The distinct values in a join column appear equifrequently in the column.
  3. Containment: When joining two tables, the set of values in the join column with the smaller column cardinality is a subset of the set of values in the join column with the larger column cardinality.

Note that, in the following discussion, we relax constraint 3 (containment) for table-to-table joins.

## Join Cardinality Estimation

Join cardinality is estimated in `JoinNode.computeStats()`, and especially in `getJoinCardinality()`, which implements the infamous "FK/PK" heuristics. "The FK/PK detection logic is based on the assumption that most joins are FK/PK. ... In the absence of relevant stats, we assume FK/PK with a join selectivity of 1." As noted above, M:1 is more common name for "FK/PK".

Earlier logic ensured that the larger table is on the probe (left) side. So, the code assumes that the L is the detail table with the foreign key (FK), while the smaller build-side table is the master table with the primary key (PK). That is L:R is M:1, joined on `L.<FK> = R.<PK>`.

Next, let's translate the code's naming to the more traditional (and descriptive, if somewhat offensive) RDBMS naming:

* *master table:* the 1 side fo the M:1 relationship, has a unique primary key (PK) typically enforced via a unique index. Referred to as the R (build) table in Impala. We will use the symbol `m` for the master table, and `m.pk` for the (presumed) primary key column.
* *detail table:* the M side of the M:1 relationship, has a non-unique foreign key (FK) that points to one entry in the master table. Referred to as the L (probe) table in Impala. We will use the symbol `d` for the detail table, and `d.fk` for the (presumed) foreign key column.

And, we need some notation:

* `|x|` is the cardinality of relation (table) `x`. The relation can be a base table or the output of a prior join.
* `|scan\(x)|` is the cardinality out of an Impala scan node after applying filter predicates.
* `ndv\(x)` is the NDV of column `x`.

In an RDBMS, a Primary Key is a unique column (or, more typically, set of columns) that are generally indexed via a unique index, ensuring uniqueness. Since keys are unique:

```
ndv(m.pk) = |m|
```

Then since there is a M:1 relationship between the detail (d) and master (m) tables:

```
ndv(d.fk) <= |m| << |d|
```

If we read all rows from both tables, and all primary keys appear as foreign keys, the the join cardinality is simply:

```
|d >< m| = |d|
```

If we filter out some detail rows, then cardinality is:

```
|d >< m| = |scan(d)|
```

If we filter out rows in the master table, and we assume uniform distribution of foreign keys, then the probability of any foreign key finding a primary key match is:

```
p(pk) = |scan(m)| / |m|
```

The result varies is a probabilty of a given pk presenting to the join that runs from 0 (no rows match the predicates) to 1 (all rows present).

The revised join cardinality is:

```
|d >< m| = |scan(d)| * p(pk)
           |scan(d)| * |scan(m)| / |m|
```

There is some built-in selectivity: perhaps not all the primary keys are actually referenced. In fact, we can figure out how many actually are used. Lets assume that not all primary keys appear as foreign keys in the detail table. Then, the probability of a match is:

```
p(match) = ndv(d.fk) / ndv(m.pk)
```

If all primary keys appear in the detail table, the probability of a match is 1. If none appear (the detail table is empty), then the probability is 0.

On the other if more foreign keys exist than primary keys, then some of the foreign keys won't find a match on an inner join, so:

```
p(match) = ndv(m.pk) / ndv(d.fk)
```

If all primary keys appear in the detail table, the probability of a match is 1. If there are twice as many foreign keys as primary keys, the probability of a match is 50%.

Combining the two cases:

```
p(match) = ndv(d.fk) / ndv(m.pk) if ndv(d.fk) < ndv(m.pk),
           ndv(m.pk) / ndv(d.fk) otherwise.
```

Adding this to the join cardinality estimate for the normal case of fewer FK's than PK's we get:

```
|d >< m| = |scan(d)| * p(pk) * p(match)
         = |scan(d)| * |scan(m)| / |m| * ndv(d.fk) / ndv(m.pk)
```

On the other hand, if we assume more foreign keys than primary keys, we get:

```
|d >< m| = |scan(d)| * p(pk) * p(match)
         = |scan(d)| * |scan(m)| / |m| * ndv(m.pk) / ndv(d.fk)
```

The actual formula in the code comment (with some annotations) is:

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

[IMPALA-8014](https://issues.apache.org/jira/browse/IMPALA-8014) describes the fact that the formula has a bug.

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

## Cardinality for Generic (non-M:1) Case

The other way that Impala estimates cardinality is for the "Generic" case where Impala does not believe a M:1 ("FK/PK") relationship exists. If we don't believe that a M:1 relationship exists, we then must assume that an M:N (many-to-many) relationship exists. An M:N relationship means that, for some given key, multiple rows in each table match that key.

Let's work out the cardinality of the join.

Assume two tables, left (`l`) and right (`r`), with no predicate. We have a Cartesian product:

```
|l >< r| = |l| * |r|
```

Suppose we have an equi-join predicate: `l.a = r.b` and that we have the NDV values for both key columns.

Lets assume the left is the probe side. How many rows will it match? It will match a group of rows with a given value, or `|r.b=x|`, which is:

```
|r 𝜎 r.b=x| = |r| / ndv(r.b)
```

And the total number of output rows, to a first approximation, is:

```
|l >< r| = |l| * |r 𝜎 r.b=x|
         = |l| * |r| / ndv(r.b)
```

If all values in r are unique, then `|r| / ndv(r.b)` is one and we match one row. If all values are the same, `|r| / ndv(r.b) = |r|`, so we match all rows (or none).

Next, how many rows will appear on the left (probe) side? It is the output of the previous join, or the scan of the table in that node, thus `scan(l)`.

How many rows on the right? Impala requires that the right side be a table, so the number is `|scan(r)|`. (Actually, either side can be a table scan, but the reasoning is symmetrical.) If we randomly sample the r table to get scan(r), then we assume we randomly sample r.b as well, reducing the number of members in each group on the right. So, the next approximation is:

```
|l >< r| = |scan(l)| * |scan(r)| / ndv(r.b)
```

Note that we still divide the right cardinality by `ndv(r.b)`. The idea is that any predicates on r, unless they are on a key, are not correlated with the key value. The predicate uniformly reduces the total number of rows, but not the number of groups. Instead, random sampling reduces the *size* of the group of rows that match some key.

If selection is aggressive enough, it may reduce the number of rows below the number of keys. Then, the formula becomes a probability that any given key appears in the right hand table.

Let's go to the next step. The above assumes that all keys from l match keys in r. But, if there are more key values in l than r, some can't match, and visa-versa. What is the probability that a row from l will find a match? We can reason it out like this:

* If there are the same number of values in both tables, we can assume all keys in the one table find matches in the other.
* If there are fewer values in l.a than in r.b, we can assume we'll match all values in l.a, but discard the extra values in r.b that don't match.
* If there are more values in l.a than in r.b, we can assume we'll match all values in r.b, then discard the extra values in l.a that don't match.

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
           ndv(l.a) / ndv(r.b) otherwise
         = min( ndv(r.b) / ndv(l.a), ndv(l.a) / ndv(r.b) )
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
```

Think if this as the inverse of the above: every row in r matches the set of rows in l with the same key value.

Let's check if the derived formula makes sense.

* `|l| = 10000`
* `|r| = 100`
* `scan(l) = 3000`
* `scan(r) = 50`
* `ndv(l.a) = 40`
* `ndv(r.a) = 20`

Let's start with an intuitive analysis:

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

Consider the generic formula worked out above:

```
p(match) = ndv(r.b) / ndv(l.a) if ndv(r.b) < ndv(l.a),
           ndv(l.a) / ndv(r.b) otherwise
|l >< r| = |scan(l)| * |scan(r)| / ndv(r.b) * p(match)
```

Intuitively, each row from the left side matches a group of rows on the right hand side. How big is that group? It is the total rows divided by the ndv of the right hand key (assuming uniform key distribution). As explained above, it is:

```
|r 𝜎 r.b=x| = |r| / ndv(r.b)
```

Assuming a uniform reduction via a non-key filter:

```
|scan(r 𝜎 r.b=x)| = |scan(r)| / ndv(r.b)
```

The formula is the "the cardinality of a selection of table r where r.b equals some key value x". That's a mouthful, so let's abbreviate:

```
|r.b|       = |r| / ndv(r.b)
|scan(r.b)| = |scan(r)| / ndv(r.b)
```

We can now rewrite the generic-case equation from above:

```
|l >< r| = |scan(l)| * |scan(r)| / ndv(r.b) * p(match)
         = |scan(l)| * |scan(r.b)| * p(match)
```

What happens as the number of right-hand keys increases? The group size decreases. The largest that the `ndv(r.b)` can get is `|r|`, so in the limit the group size goes to 1.

Let's assume we know from metadata that `ndv(r.b) = |r|`, then we can ignore the group size term, so:

```
|l >< r| = |scan(l)| * |scan(r.b)| * p(match)

|r.b| = 1

|l >< r| = |scan(l)| * |scan(r.b)| * p(match)
         = |scan(l)| * 1 * p(match)
         = |scan(l)| * p(match)
```

Now, let's recall the formula used in the 1:M ("PK/FK") case:

```
|d >< m| = |d| * p(match)
```

They are identical.

But, what about that `p(match)` term, perhaps that is different in the two cases. In the one case, it tells us a M:N probability, in the other it tells us the M:1 probability. Let's check:

```
p(match) = ndv(d.fk) / ndv(m.pk) if ndv(d.fk) < ndv(m.pk),
           ndv(m.pk) / ndv(d.fk) otherwise.
p(match) = ndv(r.b) / ndv(l.a) if ndv(r.b) < ndv(l.a),
           ndv(l.a) / ndv(r.b) otherwise
```

Except for a difference in names, the formulas are identical. This means that the M:1 case is automatically handled by the M:N case, with 1 simply a degenerate value for N.

This, in turn, means that Impala need not implement two cardinality estimation paths; a single path will suffice.

Let's double check.

How does the code pick the M:1 path? By considering if `ndv(r.b) = |r|`. If so, then `r` is actually `m` (a master table and `l` is `d` (a detail table) and we have the FK/PK case.

On the other hand, if `ndv(r.b) < |r|`, we have a M:N case, each row in `l` matches multiple rows in `r` and we have the generic case.

But, what if `ndv(r.b)` is less then `|r|` by a small amount, say 10%? That means each row in `l` will match mostly one row, but about 10% of the time it will match two. So, the generic formula for this case should be close to the FK/PK formula. What if the difference is 5% or 1%? The generic formula should match even closer to the FK/PK formula. Finally when the difference is 0%, the generic formula must converge with the FK/PK formula.

Said another way, as the M:N groups on the "N" side get ever smaller, they will converge on a group size of 1, which is the M:1 case.

Given all this, the M:1 (FK/PK) formula *must* be a special case of the more generic M:N (generic) formula.

## Revisiting from First Principles

The analysis above suggests we revisit the core ideas behind Impala plan optimization. As noted, we have two parallel goals:

* Minimize hash table size, determined by build cardinality
* Minimize join output cardinality

Since we wish to minimize two (related) variables, we are in the realm of multi-objective optimization. One way to approach it is with a joint cost function that allows us to compare the two objectives:

```
cost(plan) = f(|build|) + g(|join|)
```

Suppose we have two choices for a join: one has a small input cardinality, but a large output cardinality, the other has a larger input cardinality, but reduces the output cardinality. How do we decide?

### Heuristics and their Limits

Today, Impala has a simple rule for output cardinality control:

* Determine if a M:1 (FK/PK) relationship exists between the probe:build sides. If so, then the join is a candidate as it ensures that the output cardinality won't grow beyond the probe cardinality.
* Of all the M:1 candidates, pick the one with the smallest input cardinality.
* Repeat the above using the output of the previous join as the probe side of the next join.

The model is based on certain assumptions:

* A M:1 relationship will always be cheaper than a M:N relationship.
* Smaller build cardinality is always better than smaller output cardinality.

While these are good rules of thumb, they are not universal laws. Consider this scenario for the first case:

* We have two possible build-side tables, both of which need the same size hash table. One is a M:1 relationship that does not reduce output cardinality. The other is a M:N relationship which reduces output cardinality by 90%. Which is better?
* We have two possible M:1 build-side tables: one needs 1 MB of memory, but does not reduce output cardinality. The other needs 2 MB of memory but reduces output cardinality by 90%. Which is better?
* A particular build-side table is large, but produces a 90% reduction in output from the probe side. Should we apply smaller builds first (pick the ones with the smallest hash tables) and to the bigger (more selective one) last? Or, should we do the most selective (largest build side) first, and enjoy the benefit of fewer output rows through all the other joins?

A very pragmatic question to ask is this: is any of this relevant in the real world? Don't real data warehouses always use clear M:1 relationships with cardinality reduction at each step? Can't we just ignore the above issues? As it turns out, we've seen cases similar to the above which, when planned with Impala's existing heuristics, result in less-than-optimal plans.

### Cost-Based Dynamic Programming

A classic approach to the above optimization problem is dynamic programming: consider a range of options at each step, combine those with a range of options at the next step, and keep the cumulative best, where best is defined by a cost function.

For example, suppose we have five tables. There are 5! (120) different possible plans -- too many to consider in detail. So, we proceed as follows:

* In the first round, pick the x best choices for the first table (the x largest input tables.)
* In the next round, pick the y best choices for the second table for each of the x cases. Keep x of the best.
* Repeat until the plan is complete. Pick the best of the remaining plans.

This approach allows the planner to "look ahead", to consider the effect of multiple rounds of decision making. Today, Impala uses x=1 so that Impala looks only one step ahead: it can't use the combined cost of two stages, say, to answer the trade-off questions posed above.

### Cost Function

The above works with a cost function such as:

```
cost(plan) = f(|build|) + g(|join|)
```

A naive cost function sets `f` and `g` to the identity function:

```
cost(plan) = |build| * |join|
```

Comments in the code appear to assume (but never actually use) a cost function which assumes that it costs twice a as much to build a table than to probe:

```
cost(plan) = 2 * |build| + |join|
```

If we think deeper, we see that we have a very strong preference for smaller build-side cardinality. Would we be willing to double the build side table to reduce output cardinality by 90%? Seems reasonable. For a 10% reduction? Probably not. So, the weight should be stronger to reflect this:

```
cost(plan) = 10 * |build| + |join|
```

If the build side doubles, the join cardinality has to reduce by a factor of 10 to compensate. Of course, we would really prefer not to have large has tables, though changes in size of small tables are not much of a concern. So, perhaps the cost function should be non-linear:

```
cost(plan) = |build| * log(|build|) + |join|
```

This says, when the table is small, we're willing to grow the table to get a smallish reduction in output. But, as the table grows, we need a very large reduction in join cardinality to justify the cost.

The exact cost function requires more analysis and probably empirical experiments. The key point is, we can design such a function and it can encode our intuition for the tradeoffs we are willing to make.

### Uniform Cardinality Estimation

The final step is to recognize, as shown above, that the "generic" and "FK/PK" cases are really the same: both are based on NDV values and table cardinalities: the math for the generic case reduces to the "FK/PK" case. Further, once we move to a cost-based model, the intuition that "FK/PK is better" is encoded into the cost function which is designed so that a M:N join has to provide a large cardinality reduction to be considered over a M:1 relationship.