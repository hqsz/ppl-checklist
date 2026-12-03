---
trigger: The change iterates over a collection and, inside the loop, reads from the database or makes an external call. Directly, through a called method, or by touching a lazily loaded association.
level: major
---

# The number of round trips does not grow with the number of items

## Check
1. For each loop the change adds or touches, follow the body down to data access and external calls. Count queries and external calls per iteration, including lazy loading and getters that query internally.
2. Estimate the collection size in the path's realistic worst case.
3. Was there already a way to fetch the same thing at once (a batch query, a join fetch, a bulk API) that the change could have used?

## Failure scenario
One request loads N items and then queries or calls once more per item. N+1 round trips go out, and at the realistic N for this path the round trips dominate the request time.

## Not applicable when
The loop contains no data access and no external call, or the collection size is bounded by a small constant that the code enforces.

## Level
Usually major.
- Raise to critical when the collection size has no bound and the path is hot or is a job that must finish within a fixed time.
- Lower to minor when the path is not hot and the collection is small.
