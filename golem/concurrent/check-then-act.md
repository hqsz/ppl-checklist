---
trigger: The change reads a condition and then writes based on it, in code that two requests, consumers, or jobs can run at the same time for the same data.
level: critical
---

# A decision made from a read still holds when the write happens

## Check
1. Find each place where the code reads something (exists or not, a status, a balance, a count) and then writes because of what it read.
2. Can a second run read the same thing between the first run's read and its write? Look for what prevents it: a unique constraint, a lock, a version column, a conditional update.
3. If nothing prevents it, what do two runs that both pass the read leave behind?

## Failure scenario
Two requests for the same key arrive together. Both check "already handled?", both see no, both proceed, and the side effect is applied twice even though a duplicate check exists.

## Not applicable when
The change has no read-then-write on shared data, or the code can only run one at a time for the same data.
