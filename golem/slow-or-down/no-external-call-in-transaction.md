---
trigger: The change adds or moves an external call (HTTP, RPC, message publish), or changes the transaction boundary of code that makes one.
level: critical
---

# No external call runs while a database transaction is open

## Check
1. For each external call, walk up the call path and determine whether a transaction is open when it runs. A transaction declared on a caller, or on the class, covers the call too.
2. If one is open, it is a finding, unless an exception is stated: a decision in the drawing that allows it, or a comment at the call site that says why.

## Failure scenario
The remote service slows down. Requests wait on it while holding a transaction and a database connection; the pool empties and unrelated requests fail. Or: the external call succeeds, the transaction later rolls back, and the other system has done work that this system has no record of.
