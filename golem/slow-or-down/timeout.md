---
trigger: The change adds or modifies an outbound call to another service (HTTP client, RPC, SDK call that goes over the network).
level: critical
---

# Every outbound call has a bounded wait and a defined outcome when the wait expires

## Check
1. Find the client configuration used by the call. Is there a connect timeout and a read timeout, or does it fall back to a default that is infinite or very long?
2. Find what the caller does when the call times out. Is the exception caught, and does the caller leave its own state consistent?
3. If the call changes state on the remote side: after a timeout the remote side may or may not have done the work. Does the code treat "timed out" as "failed"? Is that safe?

## Failure scenario
The remote service stalls. With no timeout configured, every calling thread blocks until the default expires, and under load the service stops answering. Or: the call times out, the local record is marked failed, but the remote side completed, and the two systems now disagree.

## Not applicable when
The change touches no outbound network call, or only changes code that is already covered by an unchanged, explicitly configured timeout and failure handler.
