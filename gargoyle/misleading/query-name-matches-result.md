---
trigger: The change adds or renames a method or query that fetches data and returns it.
level: minor
---

# A query method's name says what it actually returns

## Check
Read the query's predicate and the return type, and compare them with the name: the thing it says it finds, the criteria it says it filters by, and whether it says all or some.

## Failure scenario
A finder named after entity A returns rows of entity B. A later caller trusts the name and uses it for the wrong purpose, and the call reads correctly, so it passes review.
