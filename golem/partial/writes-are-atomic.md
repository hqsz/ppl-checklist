---
trigger: The change writes to the database in more than one statement for one logical operation, adds a write next to an existing one, or moves writing code across a transactional method boundary.
level: critical
---

# Writes that must succeed or fail together are in one transaction that is actually in effect

## Check
1. List the writes the change performs for one logical operation. Are they all inside the same transaction?
2. Is that transaction actually in effect at the call site? A transactional declaration does nothing when the method is called from inside its own class, when it is on a private method, or when the object is not managed by the framework. Follow the call from its caller to confirm.

## Failure scenario
One method performs two writes. It is called from inside its own class, so its transactional declaration is bypassed and each write commits on its own. The second write fails. The first remains, leaving a state no code path expects.
