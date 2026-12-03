---
trigger: The change adds or modifies code that can run again for the same input. A message or event consumer; a state-changing API endpoint or webhook whose request can be retried or resubmitted; a job or loop that commits in steps and can be rerun after failing partway.
level: critical
---

# Running the same work twice has the same effect as running it once

## Check
1. What identifies a piece of work as "the same one" (a message id, a request key, a business key, a processed marker)? Is that identity checked before the side effects?
2. Are the side effects naturally repeatable (set a value) or accumulating (add an amount, insert a row, send a notification)?
3. If the work commits in steps and stops partway, what does a rerun do with the steps already committed: skip them, or apply them again?

## Failure scenario
A consumer handles a message and crashes before acknowledging it. The message is redelivered, nothing recognizes it as already handled, and the same side effect is applied twice. Or: a job commits item by item and dies partway. The rerun starts from the beginning and applies the same step again to the items already committed.
