---
trigger: The change adds or modifies tests.
level: minor
---

# A test fails when the behavior it claims to verify is broken

## Check
For each test, name the behavior it claims to verify and look for the assertion that would fail if that behavior were removed. It cannot fail when it has one of these forms:
1. It asserts only on values the test itself supplied (what went into a constructor or builder comes back out of a getter).
2. The code under change is replaced by a mock, so the new code never runs in the test.
3. It verifies an interaction the code no longer uses, such as `never()` on a method that was replaced by another.
4. It has no assertion, or only checks that nothing was thrown.

## Failure scenario
A test builds an object and asserts that its getters return what the constructor was given. The calculation the change added is later broken, and every test stays green.

## Level
Usually minor.
- Raise to major when the test is the only one covering the changed behavior: the behavior is then effectively untested.
