---
trigger: The change adds or modifies a string query with named placeholders, or the parameters of a method that carries one.
level: critical
---

# Every named placeholder in a query has a parameter bound under exactly that name

## Check
List the query's named placeholders and the names its method parameters are bound under. Compare them character by character, including singular versus plural. Every placeholder needs one binding with the identical name.

## Failure scenario
A query uses `IN :types` while the method binds its parameter under the name `type`. Both are strings, so the code compiles; the tests replace the repository with a mock, so the query never runs; it fails the first time that path reaches a database.
