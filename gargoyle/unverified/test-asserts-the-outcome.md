---
trigger: The change adds or modifies a test of behavior that computes a value, changes state, or raises an error.
level: minor
---

# A test asserts the outcome the change produces

## Check
List what the behavior under test produces: computed values, changed state, created records, the kind and code of an error. For each, look for an assertion that compares it with an expected value. Not-null, a count, a success status, or "something was thrown" is not a comparison.

## Failure scenario
A test checks that the response is not null and that the list has one entry. The change computes the amount wrongly, and the test passes.

## Level
Usually minor.
- Raise to major when the test is the only one covering the changed behavior.
