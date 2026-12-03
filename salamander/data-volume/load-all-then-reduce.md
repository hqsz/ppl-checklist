---
trigger: The change loads a collection of rows or entities and then filters, groups, sums, or picks from it in application code.
level: major
---

# The database does the filtering and aggregation it can do; the application reads only what it needs

## Check
1. For each collection the change loads, find what the code actually uses from it: some of the rows, a count, a sum, a few fields.
2. Could one query with a predicate, an aggregate, or a projection have produced the same result?

## Failure scenario
To get one total, the code reads every row that belongs to a parent and adds them up in memory. The amount read grows as history accumulates, and a request reads the whole history to produce one value.

## Not applicable when
The whole collection is genuinely needed in memory, or its size is bounded by a small constant.

## Level
Usually major.
- Raise to critical when the size has no bound and the path is hot or is a job that must finish within a fixed time.
- Lower to minor when the path is not hot and the size is small.
