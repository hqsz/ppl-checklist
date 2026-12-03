---
trigger: The change adds a query, or changes the predicate, join condition, or ordering of an existing one.
level: critical
---

# The predicates and ordering of a new or changed query are backed by an index

## Check
1. List the columns the query uses in its predicate, joins, and ordering.
2. Look in the repository's schema definitions (migration files, DDL, index declarations on entities) for an index that covers them. A composite index helps only when its columns are used from the leftmost one onward.
3. Check for forms that defeat an index that exists: a function applied to the column, a LIKE with a leading wildcard, an implicit conversion between types.

## Failure scenario
A new query filters on a column with no index. Nothing shows while the table is small. Once rows accumulate, every call scans the whole table, and other queries on the same database slow down with it.

## Level
Usually critical: the table's size cannot be seen from the code, so assume it grows.
- Lower to minor when the table is small by nature and does not grow (code tables, configuration tables).
