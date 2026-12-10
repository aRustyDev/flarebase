# Decomposition and platform comparison

[Overview](index.md) · [Seams](seams.md) · [Flows](architecture.md) · [Evidence and decisions](evidence.md)

This comparison is a proposal based on public documentation consulted 2026-12-09, not a hosted benchmark. No account, quota or provider-side cleanup was tested. All decision owners remain unassigned.

| Candidate | Ownership, privileges and deployment | Throughput, failure and operating consequences |
| --- | --- | --- |
| Modular single-deployment disposable PoC | Simplest delivery; modules retain the same logical writers but one deployment has the widest union of bindings. | Useful for synthetic qualification; larger privilege and failure blast radius. No production isolation is established. |
| Edge + Governance + Execution, embedded artifact and scheduler | Target candidate: public ingress separate from private sole metadata writer and bounded target executor. Clearer privileges and independent deployment. | Metadata D1 admission can become a serial hot spot; cross-service retries and compatibility add operational cost. |
| Separate artifact or scheduler | Extract only on measured contention, credential or retention isolation, or an independent release need. | Extra calls, failures and deployments; neither component gains authority to admit or execute. |
| Incumbent or container fallback | Keep incumbent as sole fenced writer until transaction, SQL policy, identity, binding and private egress are qualified. A container alternative needs its own compatibility, network, persistence, identity and cost proof. | Avoids assuming the proposed executor is safe; migration and operational cost remain unmeasured. |

Version private contracts; use additive schemas and deploy readers before writers. Drain mixed epochs for breaking changes. No dual writers without a separately proven fencing and migration protocol.

| Mechanism | Assessment and unresolved qualification |
| --- | --- |
| Metadata D1 | Candidate authority only if all admission predicates, target slot and outbox commit in the same transaction. A per-target Durable Object cannot atomically update external D1. DO SQLite is an alternative only if it owns every predicate and required scope. |
| Target D1 and Durable Object | DO coordinates per target but external I/O may interleave; target D1's qualified aborting guard, claim and receipt provide effect authority. Test wrong binding, stale epoch, rollback and unknown commit. |
| Inline bytes or R2 | Bounded inline artifacts can serve a PoC subject to D1 row and statement limits. R2 adds independent storage; scope checks, immutable/conditional publication, digest verification, retention and garbage collection need proof. Execution obtains artifacts through Governance and verifies bytes. [R2 limits](https://developers.cloudflare.com/r2/platform/limits/). |
| Workflow / Queue | Optional IDs-only wakeups; durable outbox and rediscovery remain authority for pending work. [Queues provide at-least-once delivery](https://developers.cloudflare.com/queues/reference/delivery-guarantees/); do not assume ordering or exactly-once effects. Evaluate [Workflow limits and retention](https://developers.cloudflare.com/workflows/reference/limits/), retry and cost. |
| K2 / KV | K2 beta is optional derived fanout, not admission authority; qualify availability and retention before adopting. KV's eventual consistency makes it unsuitable for current authorization or admission authority. |

[D1 limits](https://developers.cloudflare.com/d1/platform/limits/) distinguish invocation query limits from per-statement limits inside a batch. Qualify batch invocation accounting for the chosen interface, and measure serialized hot-key contention, row/index writes, R2 operations, DO duration, Workflow retention, Queue retries, p95/p99, outbox age, target-slot occupancy and cost under representative workloads. No performance or recovery target is asserted here.

## Recovery envelopes

Metadata loss may erase grants or projections while target effects survive, and can revive revoked rights or controls; fence both writers and apply the independent current-authority or invalidate-and-reauthorize procedure in [restore authorization and predecessor ordering](seams.md#restore-authorization-and-predecessor-ordering) before reopening. Before dev restore or rebind, atomically close production admission and invalidate its predecessor generation, safely resolve earlier grants, then record fresh live proof before reopening. Artifact loss blocks replay or verification unless the exact scoped digest is recovered. Whole-account loss requires an independently qualified recovery location, identity, backups and bindings; none is assumed. Separate metadata, target and artifact backup procedures and establish RPO/RTO only from scoped evidence. See [bootstrap and gates](evidence.md).
