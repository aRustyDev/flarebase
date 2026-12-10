# Backward stage analysis: production to PoC

[Baseline design](../index.md) · [Role specifications](../workers/index.md) · [Contracts C1–C6](../workers/contracts-flows.md#contract-records) · [Operations O1–O9](../seams.md#operation-ownership) · [Open gates Q1–Q10](../evidence.md#open-decisions-and-qualification-gates)

**Status:** independent backward draft based on design revision `a5af6cc88ec4383ef7689480326b963483399437`; not the canonical roadmap or a forward-stage analysis. All stages, tests, ownership and approvals are proposed. No deployment, permission, provider quota, RPO/RTO, disposal or recovery result is evidenced by this draft. Evidence from fixtures proves only the recorded fixture and version; it cannot establish hosted or production guarantees. Stage and evidence owners are **unassigned** until accepted. This draft is for independent review and later reconciliation.

Across all stages, C1 scopes identity and idempotency; C2 is the durable grant with immutable expected target ownership epoch, slot and outbox; C3 is scoped digest-verified content; C4 carries IDs only; C5 is the target receipt/outcome; C6 carries guarded recovery evidence. S2 owns metadata authority; DO and dispatch are not authority. Missing receipt while a target effect may still be in flight quarantines the slot. A late matching receipt may resolve the original attempt; retry needs proved abort or independent completed fence plus verified absence and fresh authorization. All Wasm candidates use Rust. Self-service, isolation and disposal scope are qualification gates; narrow or defer any capability that cannot meet them without provider intervention.

## Production: target obligations and prerequisites

| Role / composition | Obligations, inputs and exit evidence |
| --- | --- |
| S1 Edge, deployed | O1–O8/C1: verified issuer/audience/expiry, stripped spoofed headers, current scoped rights and foreign denial; Q1/Q2/Q9. Exit: independent production-scope identity, routing and denial evidence, not a fixture result. |
| S2 Governance, deployed | O1–O9/C1/C2/C5/C6: sole metadata writer; atomic current rights, independent review, plan/check/policy, target/version/incarnation, pinned expected epoch and predecessor generation; slot, audit and outbox in grant transaction. Q2–Q4/Q6–Q10. Exit: hosted atomicity, concurrency, revocation and recovery evidence for exact versions and bindings. |
| S3 Execution, deployed with fixed target bindings | O4/O6/O8/O9/C2–C5: verify grant, bytes, binding/incarnation and immutable expected epoch; aborting target guard, unique claim, allowlisted SQL and receipt. Q3–Q5/Q7–Q10. Exit: independently qualified SQL policy, guard, rollback, epoch rollover, uncertain/lost/late response and fencing on selected targets. |
| S4 Artifact, embedded in S2 | O2–O3/O8/C3: immutable scoped digest bytes, safe publication and pin-aware cleanup; Q4/Q6/Q8/Q9. Exit: qualified integrity, access, retention and cleanup evidence. Extract only after a reviewed isolation or operational need. |
| S5 Scheduler, embedded in S2 | O8/C4: bounded outbox rediscovery, duplicate/poison handling and IDs-only dispatch; Q3/Q6/Q8/Q9. Exit: qualified delivery and backlog/recovery evidence. Optional transport is deferred until separately qualified. |
| S6 Recovery, separately authorized operator | O9/C6: independently fence both writers, restore current rights/control or invalidate and reauthorize, reconcile receipts, atomically close prod and advance predecessor generation, confirm closure, fence dev and safely resolve every already-granted production attempt before modifying dev; reopen only on fresh live proof. Q2–Q4/Q7–Q10. Exit: witnessed scoped restore and race drills and a named operating authority. |

**Entry and cutover.** MVP evidence must match the candidate revision, environment, bindings and workload scope; gaps require production-specific qualification. A separately authorized operator confirms current rights, exact permission scope, policy/parser approval, pinned binding/incarnation/epoch, authoritative grant/slot/outbox, lost-response reconciliation, dependency closure and independently fenced restore. Keep the incumbent as sole writer until all gates pass. Close intake and safely drain its outstanding work before epoch transfer; independently verify the fence and new writer identity before admitting work. Never dual-write. Broad engines/API parity, optional delivery and any unqualified capability remain deferred. No fixture grants, resource limits or recovery objectives are inherited.

**Fresh environment and lifecycle.** Before: independently scoped account/tier, operator and application identities, state backend, secrets and OpenTofu/Terraform coverage are checked; operator records any documented manual self-service step and validates effective binding scope. Provision metadata and targets, artifact/delivery only when qualified, private Workers/bindings, then Edge; independently read back resources. During: smoke valid and denied routes, monitor redacted diagnostics and durable audit, preserve receipt and epoch evidence, stop admission on uncertainty. After/rollback: close intake, fence, drain or reconcile, preserve restorable audit/receipts and holds, retire old grants and identities only after disposition; verify old writer/caller denial and resource readback. Logical removal does not prove immediate erasure. Unsupported self-service scope blocks cutover rather than assuming intervention.

**Handoff:** production operations receive the qualified MVP evidence bundle, versioned contracts, authority transfer receipt, rollback/fence instructions and explicit unresolved decisions. Incumbent retirement requires a separately verified fence and evidence of new single-writer operation; otherwise incumbent remains owner. No production exit is claimed.

## MVP: hosted disposable qualification

| Role / composition | Prerequisite and expected scoped evidence |
| --- | --- |
| S1 hosted disposable | O1/C1: separate synthetic identity, valid/foreign/stale token and header denial. Q1/Q2/Q9. |
| S2 hosted disposable | O2–O7/C1/C2: scoped plans/reviews, grant/slot/outbox and control races; replay rechecks rights. Q2–Q4/Q6/Q9. |
| S3 hosted disposable | O4/O6/O8/C2–C5: separately bound dev/prod fixtures; target receipt, SQL rollback, wrong binding, same-incarnation epoch rollover and lost/late response. Q3–Q5/Q7. |
| S4 embedded, private R2 only if qualified | O2–O3/O8/C3: immutable publication, digest verification, lost put/readback, scoped access and orphan/GC races; otherwise bounded inline fixture. Q4/Q6/Q8. |
| S5 embedded bounded scanner | O8/C4: rediscovery, duplicate/reorder, bounded retries and poison preserving slot; Workflow/Queue deferred until separately qualified. Q3/Q6/Q8. |
| S6 isolated operator | O9/C6: separately fence writers; export/import into distinct disposable target and independently fenced in-place Time Travel. Test restore across revoked rights and both dev restore versus prod grant orderings; when a production grant commits before closure, verify dev remains unchanged while it is unresolved, then modify dev only after safe disposition. Q2–Q4/Q7–Q10. |

**Entry:** Prototype supplies reproducible local C1–C6 fixtures and negative cases; operator checks account/tier, service availability, precise scope, limits and isolated credentials independently. **Exit:** record exact versions, environment and reproducible results for each case above, plus telemetry redaction, runtime comparison, load/cost and cleanup readback. No live cutover or unmeasured RPO/RTO. If guard, policy, binding, delivery or recovery fails, the affected effectful path stays blocked.

**Lifecycle:** before, create separate operator/application identities and scoped state; provision metadata D1, distinct disposable dev/prod targets, optional qualified storage, private services and bindings, then Edge. Verify inventory and allow/deny smoke. During, observe audit and redacted diagnostics, inject bounded failures and preserve evidence; never use real target data. After or rollback, close admission, fence/drain or quarantine and reconcile all grants, preserve evidence/holds, revoke identities and remove bindings/resources in reverse order. Read back logical deletion and test old caller denial; separately record retained backups, exports, diagnostics and undelete window. No physical-erasure inference.

**Handoff:** MVP operator supplies scoped hosted receipts, negative tests, runtime/permission results and cleanup evidence to production reviewer. Inline fixture artifacts and manual wakeups transfer only as test data, never as live authority; production selects a qualified replacement.

## Prototype: local integration

| Role / composition | Prerequisite and expected evidence |
| --- | --- |
| S1 simulated | O1/C1 scoped identity, spoofed header and foreign denial in local fixture; Q1/Q2. |
| S2 simulated | O2–O7/C1/C2 plan/check/review, idempotency conflicts, grant/slot/outbox and history contract cases; Q2–Q4/Q6. |
| S3 simulated with DO/target shim | O4/O6/O8/C2–C5 parser policy, epoch guard, rollback, duplicate delivery, lost/late receipt and quarantine cases; Q3–Q5. |
| S4 embedded fixture | O2–O3/O8/C3 immutable digest and scoped lookup contract, with simulated storage; Q4/Q6. |
| S5 embedded fixture | O8/C4 bounded scanner or explicitly labeled manual wakeup; duplicate, poison and rediscovery behavior; Q6. |
| S6 operator rehearsal | O9/C6 local simulated fences, revocation restore and dev/prod race; Q7/Q10. |

**Entry:** PoC hands off a synthetic migration, scoped test identities, receipt and pinned fixture revision. Freeze the candidate C1–C6 shapes for local compatibility tests; use simulated providers and do not claim hosted semantics. **Exit:** reproducible local tests for idempotency, independent review, grant/outbox, bounded SQL policy, dev/prod ordering, both races and history, with explicit unsupported provider behaviors. Operator hands cases and expected outcomes to MVP; MVP must requalify the same properties on actual isolated services.

**Lifecycle:** before, create fresh local identities/state and separate metadata/target fixtures, pin inputs and prevent remote bindings. During, run smoke and negative/fault cases, track expected receipts and do not promote simulated fences as production proof. After or rollback, close admission and reconcile ambiguity. While any attempt remains quarantined, retain its slot, metadata and target stores, receipts and scoped reconciliation access; do not retire the required shims, credentials or copies. Teardown is permitted only after a matching receipt, proved abort, or independently completed fence plus verified absence safely resolves each attempt. Then remove local shims, stores and synthetic credentials/copies subject to holds and verify denial/readback; retain redacted reproducibility evidence.

## PoC: smallest synthetic slice

| Role / composition | Minimal function and scope |
| --- | --- |
| S1 modular simulated | O1/C1 synthetic caller and foreign/stale scope denial. |
| S2 modular simulated | O2–O6/C1/C2 scoped release, plan/check and independent review; grant, target slot and minimal durable local outbox. |
| S3 modular simulated | O4/O8/C2/C5 one allowlisted migration in a separate synthetic target, aborting epoch check/claim and target receipt. |
| S4 embedded inline | O2/C3 bounded synthetic bytes and verified digest; no R2 guarantee. |
| S5 embedded scanner or explicitly manual wakeup | O8/C4 IDs-only dispatch with no independent authority; manual path is temporary. |
| S6 simulated operator | O9/C6 synthetic fence and cleanup; no hosted recovery assertion. |

**Entry:** fresh local synthetic identities, pinned versions/seed, isolated metadata and target stores, bounded SQL policy and no remote bindings. **Exit:** demonstrate one allowlisted migration and scoped authoritative fixture receipt; stale approval and foreign scope deny, invalid SQL rolls back, unknown/lost reply stays quarantined until a matching late receipt or safe proof, and stale expected epoch denies. Record inputs, outputs and limitations. Local simulation does not prove D1 atomicity, permission scope or hosted fencing.

**Lifecycle:** before, create isolated fixture stores and identity, confirm target cannot address remote resources. During, record grant and receipt separately and use only synthetic data; stop if effect state becomes ambiguous. After, close intake and reconcile. If an attempt remains quarantined, retain its slot, metadata and target stores, receipts and scoped reconciliation identity/access. Do not remove these until a matching receipt, proved abort, or independently completed fence plus verified absence safely resolves it. Only then remove fixture identity/store and temporary fault data, verify old synthetic identity denial and local deletion, and retain scoped redacted evidence under an explicit hold policy. Hand off test vectors, contract revision and limitations to Prototype, not live state.

## Temporary mechanisms and retirement

All owners below are **unassigned**; each needs a named owner and observable receipt before promotion or retirement.

| Temporary item / serving stage | Replacement and transfer rule | Cleanup trigger and readback |
| --- | --- | --- |
| Synthetic credentials and fixture metadata/target stores, PoC/Prototype | Stage-specific hosted identities and separately provisioned stores; transfer only sanitized test vectors and verified contract expectations, never authority or fixture grants. | After handoff and safe disposition of every attempt, revoke fixture credentials, remove stores/copies subject to holds, test old identity denial and record local inventory. Quarantine alone is not disposition: retain slot, stores, receipt evidence and scoped reconciliation access until resolved. |
| Manual wakeup and inline artifact, PoC/Prototype or narrowed MVP | Qualified outbox scanner and, if justified, scoped immutable storage. Verify existing pending work and digest before transfer; no wakeup grants authority. | After replacement proves rediscovery/integrity and pending work is reconciled, disable manual path, retire copies and verify no active caller or unreferenced fixture. |
| Provider/DO shims and fault hooks, Prototype | Qualified hosted bindings and controlled fault exercises. Transfer test cases only; shims do not establish hosted guarantees. | Disable hooks and remove simulated resources after local handoff; verify no deployment binding or fault injection remains active. |
| Hosted disposable fixture, MVP | Production-specific independently provisioned resources and evidence. Do not transfer permissions, target receipts or test identities as live authority. | Once reviewer accepts evidence and all attempts are safe, fence, revoke, remove resources/copies subject to retention/holds, verify logical removal and old caller denial. |
| Incumbent target writer, Production cutover | New Execution only after all gates and independent fence/authority transfer receipt. No dual-write; preserve recoverable audit and target receipts. | After outstanding work is safely resolved and replacement verified, revoke old writer access and independently prove denial. If proof is missing keep incumbent as sole writer or remain closed. |

Every temporary item needs a named custodian, cleanup task, replacement condition and readback; deletion of a local file or resource alone does not prove downstream or provider-side disposal. The corresponding stage owner must carry unresolved cleanup and retained-copy obligations into the next handoff.
