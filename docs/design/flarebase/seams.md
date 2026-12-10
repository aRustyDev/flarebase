# Initial seam inventory

[Overview](index.md) · [Diagrams](architecture.md) · [Evidence and decisions](evidence.md)

## Boundaries and authoritative state

| ID / role | Proposed responsibility and state | Trust and operating criterion |
| --- | --- | --- |
| S1 Edge | Public REST and selected Connect unary JSON entry, authenticate caller, remove untrusted actor headers, derive scoped identity; no authoritative state. | Public boundary; healthy if it can process requests, ready only when authentication and private governance access work. Protocol and identity mechanism are open. |
| S2 Governance | Sole metadata D1 writer: releases, plans/checks, reviews, target registry, admissions, control generations, idempotency, audit/outbox and bounded history. | Private service; healthy when processing, ready when authoritative metadata reads/writes and authorization policy are available. Failure closes admission. |
| S3 Execution | Private executor with preconfigured target bindings and per-canonical-target Durable Object coordinator. Target database owns migration claim, ownership epoch and receipt in reserved ledger. No provider control-plane credentials. | Ready only for a verified bound target and functioning authoritative target transaction; coordinator health alone is insufficient. |
| S4 Artifact | Project-scoped digest-verified R2 artifact API; may initially be embedded in Governance. | Ready only when scope and content digest can be verified. Artifact retention and size limits are open. |
| S5 Scheduler | Scan the durable outbox for pending IDs and retry IDs-only wakeups; Workflows are optional and the role may initially be embedded. Wakeup conveys no authorization or SQL. | Healthy while active; ready when rediscovery and delivery work. Missed or duplicate wakeups do not create authority. |
| S6 Recovery operator | Guarded human/operator role, not a mandatory service; fences writers and verifies restored metadata, receipts and live binding identity before reopening. | Privileged control-plane and runtime authority are separate; recovery never follows solely from a scheduler event. |

Keep checks, approval, history and registry with Governance until evidence shows an independent writer or deployment is needed; likewise avoid a broker split before requirements justify it. S4/S5 are roles, not commitments to separate deployables. See the [decomposition comparison](decomposition.md) for tradeoffs and qualification gates.

## Operation ownership

All writes in this table are proposed; each scope check is made from authenticated identity rather than caller-supplied actor headers. Crossings use private service bindings unless stated; actual schemas, authentication and error mappings remain open. All decision owners below are unassigned.

| ID / operation and caller | Authoritative read / write and transport | Failure / unresolved decision |
| --- | --- | --- |
| O1 Identity and scope, client → Edge → Governance | Edge validates identity; Governance reads membership and policy in metadata; authenticated scoped context crosses private binding. | Reject absent, forged, stale or out-of-scope identity; decide identity issuer, delegation and policy freshness. |
| O2 Release create/list/get, scoped client | Governance reads/writes release metadata; artifact role stores and verifies project/digest content; REST or selected Connect at edge. | Deny cross-project lookup; missing or mismatched artifact fails closed; decide compatibility and retention. |
| O3 Plan independently of rollout, author | Governance reads release, target registry and policy; writes versioned plan/digest via private binding. | Changed input creates a new plan, not mutation of approved content; define plan representation and constraints. |
| O4 Register catalog target, check and status, operator/author | Governance writes registry and check records, reads target binding identity and check result via Execution. | Unknown or changed binding fails closed; establish registration authority and check semantics. |
| O5 Approve, reject or revoke, independent reviewer | Governance atomically writes review against exact current plan digest and successful check; author cannot approve own plan. | Stale or unauthorized review denied; revoke increments control generation; decide reviewer rules and evidence lifetime. |
| O6 Admit dev then prod, authorized operator | Governance atomically revalidates actor/project rights, independent review, release/check/plan/catalog/policy digests, control generation, canonical target/version, attempt, live predecessor proof and unique target in-flight slot; writes admission and audit/outbox. | Deny stale or missing prerequisite; decide environment policy and predecessor identity. Pause/cancel/revoke committed before admission wins; previously admitted work may finish and reconcile. |
| O7 History and parent chain, scoped reader | Governance reads bounded metadata history and parent links; scoped query through Edge. | Deny foreign scope; bound traversal and detect cycles; decide retention and pagination. |
| O8 Dispatch, reconcile, pause, cancel, operator / scheduler | Governance writes control and attempt state; scheduler rediscovers durable outbox records and sends IDs only; Execution retrieves the grant and scope/digest-authorized artifact through Governance, verifies bytes and uses the bound target; target transaction writes claim and receipt. Governance reconciles from scoped receipt. | Duplicates and lost replies trigger lookup/reconciliation, not blind replay; a missing ledger row while a batch may still be in flight is not permission to retry. Define timeout, ambiguous outcome and operator escalation. |
| O9 Restore, cutover, retire, recovery operator | Operator fences metadata and target writers independently; compares original scope, target/version/hash/attempt and receipts with live binding identity and restored target incarnation, then authorizes Governance state reconciliation and controlled reopening. | On mismatch or uncertain in-flight work remain fenced; decide fence mechanism, restore authority, disposal evidence and recovery objectives. |

## Admission and execution invariants

Governance's D1 atomic admission is authority, not the Durable Object's local sequencing: external I/O may interleave. The target batch must contain an **aborting** live target incarnation and ownership-epoch guard, a unique claim for canonical target/version, and the user SQL with receipt; a no-op guard does not fence an old writer. Qualify transaction and SQL semantics for the chosen D1 interface before relying on this design. A bounded SQL policy must prevent access to reserved ledger/epoch objects and transaction controls; its completeness is a release gate. Receipt and digest lookups are scoped. Atomicity across metadata and target databases is not assumed. A missing receipt during possible in-flight work quarantines the slot. Retry requires a proved abort, or a completed independent fence followed by verified absence. Dev predecessor receipts must match the live restored incarnation before prod admission. If SQL isolation, binding identity, fencing or transaction semantics are unqualified, retain the incumbent as sole fenced writer and limit the new path to read/check or fixture use.

The proposed admission state and operation flow are illustrated in [architecture](architecture.md). Open owners, bootstrap and scoped evidence are in [evidence](evidence.md).
