---
trigger: Within one operation, the change fetches the same data or computes the same value in more than one place, or adds such a fetch or computation inside a loop or a method that is called repeatedly.
level: major
---

# One operation does not produce the same result twice

## Check
1. For each fetch or computation the change adds, determine whether its inputs change while the operation runs.
2. If they do not, was the same result already available somewhere it could have been passed in from?

## Failure scenario
A loop runs the same aggregate query with the same arguments on every iteration. The result is identical each time, and one query is wasted per iteration.

## Level
Usually major.
- Raise to critical when the size has no bound and the path is hot or is a job that must finish within a fixed time.
- Lower to minor when the path is not hot and the size is small.
