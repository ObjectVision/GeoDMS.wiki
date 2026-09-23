*[[Relational functions]] pareto_optimal*

## syntax

- pareto_optimal(*partition_rel*, *crit1*, ..., *critN*)
- pareto_optimal_eps(*partition_rel*, *crit1*, *eps1*, ..., *critN*, *epsN*)

## definition

pareto_optimal(*partition_rel*, *crit1*, ..., *critN*) results in a boolean [[attribute]] with the [[domain unit]] of its [[argument|arguments]]: true for the elements that are Pareto-optimal within their partition on the criteria *crit1* to *critN*, all of which are minimised, false for the others.

An element is dominated when another element of the same partition is less than or equal on every criterion and strictly less on at least one of them. Elements that are equal on all criteria are exact duplicates: the first of them (the lowest [[index number]]) is optimal and the others are not, so the true elements of a partition are its distinct Pareto front, one representative per combination of criterion values. An element with a [[null]] partition or a null criterion is never optimal and dominates nothing.

- *partition_rel*: a [[relation]] to a domain unit, the partition within which elements are compared
- *crit1* ... *critN*: one to eight numeric attributes, the criteria. They may have different [[value type|value types]]; they are compared as float64. A criterion that should be maximised is negated by the modeller.

## description

The function replaces the self-join idiom for a Pareto selection: a [[join_equal_values]] of a partition relation with itself, per pair a conjunction of `<=` over the criteria with a tie-break on the index number, and [[any]] over the pairs. That idiom materialises every pair of elements within a partition, k² pairs for a partition of k elements, and compares all with all. pareto_optimal sorts the elements once on (partition, crit1, ..., critN, index number) and sweeps that order per partition, which costs n log n for the sort and, with two criteria, one comparison per element: every earlier element of the partition already has crit1 less than or equal, so an element is optimal exactly when its crit2 is below the smallest crit2 accepted so far. This is the rule with which the **pareto** option of [[impedance_matrix]] keeps its fronts during the route search (see [[Impedance options]]), applied afterwards to a table. With three or more criteria each element is compared against the elements of its partition accepted so far only; their number is the size of the front, not of the partition.

With one criterion the result marks the minimum per partition, the first occurrence on ties.

### epsilon-dominance

pareto_optimal_eps takes after each criterion a nonnegative [[parameter]] *eps* in the unit of that criterion, the width of the buckets in which the criterion is compared: the sweep works on `floor(crit / eps)` instead of on the value itself (0 keeps the criterion exact). An element is then dominated when an accepted element of its partition is less than or equal on every bucket, so a partition keeps at most one element per box, and the front on a criterion with *eps* holds at most range / *eps* elements. Which element of a box survives is settled by the order of the sweep: the smallest raw values in criterion order, so *eps1* decides which elements count as equal on the first criterion, and among those the lower bucket of the second criterion wins, then the smaller first criterion. The result is a subset of the exact result, and every exactly optimal element that drops out has a surviving element in its partition that is less than *eps* better or equal on every criterion. This is the offline form of the **imp2_epsilon** argument of the **pareto** section of [[impedance_matrix]] (see [[Impedance options]]), which buckets the second criterion only.

```
attribute<bool> is_optimal_10ct (Route) := pareto_optimal_eps(Route/OD_rel, Route/Duration, 0[s], Route/Cost, 0.10[Euro]);
```

On the example table below an *eps* of 0.10 on the cost changes nothing: the costs 5.0, 3.0 and 1.0 of OD pair 0 lie in the buckets 50, 30 and 10. With an *eps* of 5.0 they lie in the buckets 1, 0 and 0, and (40, 1.0) falls away because (20, 3.0) already occupies bucket 0.

The subset itself follows with [[select_with_attr_by_cond]] or [[collect_by_cond]] on the result, or the result is kept as a condition on the original domain.

## applies to

- *partition_rel* with a [[value type]] of the group CanBeDomainUnit
- *crit1* ... *critN* with a Numeric value type and [[value composition]] Single

## conditions

All arguments have the same domain unit.

## since version

20.21.0

## example

```
attribute<bool> is_optimal (Route) := pareto_optimal(Route/OD_rel, Route/Duration, Route/Cost);
unit<uint32> front := select_with_attr_by_cond(Route, Route/is_optimal);
```

| Route/OD_rel | Route/Duration | Route/Cost | **is_optimal** |
|-------------:|---------------:|-----------:|:---------------|
| 0            | 10             | 5.0        | **true**       |
| 0            | 20             | 3.0        | **true**       |
| 0            | 30             | 4.0        | **false**      |
| 0            | 20             | 3.0        | **false**      |
| 0            | 40             | 1.0        | **true**       |
| 0            | 40             | 1.0        | **false**      |
| 1            | 10             | 1.0        | **true**       |
| 1            | 10             | 1.0        | **false**      |
| 1            | 5              | 2.0        | **true**       |
| 0            | null           | 0.0        | **false**      |

*domain Route, nr of rows = 10*

In OD pair 0 the third route (30, 4.0) is dominated by (20, 3.0), the fourth is a duplicate of the second and the sixth a duplicate of the fifth; in OD pair 1 the two routes (10, 1.0) and (5, 2.0) do not dominate each other and the duplicate falls away. The last route has a null duration and is never optimal.

## see also

- [[join_equal_values]]
- [[min_index]]
- [[impedance_matrix]] and the **pareto** section of [[Impedance options]]
- [[select_with_attr_by_cond]]
