# S5 Scheduler role, embedded in Governance

[Role index](index.md) · [Contracts](contracts-flows.md#contract-records)

**Responsibility and caller.** An internal timer or optional Workflow wakes an authorized scanner for O8. It reads pending durable metadata outbox records via Governance and sends only scoped opaque work IDs to Execution. It cannot grant admission, send SQL or use target bindings. Workflow, Queue or timer are delivery options, not authority. Duplicate or missed delivery is addressed by rediscovery of durable outbox work.

**Retry and failure.** Use bounded retries/backoff and expose age, attempts and a poison state to operators; poisoning preserves the grant and slot for reconciliation, never silently drops or reauthorizes work. Exact limits, retry policy and retention are open Q6/Q8. Execution retrieves the existing grant, not trust in the wakeup. After crashes or lost wakeups resume scanning; account loss, missing outbox or uncertain target outcome requires [recovery](recovery.md).

**Operations.** Healthy means scanner progress; ready means Governance/outbox read and dispatch path available. A paused scanner may remain healthy but is not ready to deliver. Report redacted backlog age and errors; Governance retains durable product audit. Deploy compatible ID readers before writers; do not discard pending records during upgrades. Self-service provisioning and cleanup follow [bootstrap](../evidence.md); hosted retry, poison and delivery tests remain open.
