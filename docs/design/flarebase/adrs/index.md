# Flarebase architecture decision records

[Design overview](../index.md) · [Reconciled stages](../stages/index.md) · [Task graph](../tasks/index.md) · [Roadmap](../roadmap/index.md) · [Evidence and gates](../evidence.md)

**Status and provenance:** decision extraction from the accepted design and roadmap at `4f4aeb75ac3d9ff0343a3572026fc238e1938330`, with independently reviewed task graph at `36e050ff912393d097124ffe0b70cbd09efcf2b7`. The later roadmap records the task-set review pass; historical pending text and stage drafts remain unchanged. This ADR candidate has not yet received independent review. A design constraint is scoped to those reviewed representations, not proof of implementation, provider behavior, operational threshold or assigned person. Conditional choices need their stated gates; open owners and implementation evidence remain unassigned. No earlier standalone ADR or genuinely superseded ADR was identified.

Every record names an accountable role, but the person is **unassigned**. Evidence producer and independent reviewer are likewise unassigned; future evidence must record exact revision, environment, actor, scope, positive and forced-negative observations, result, custody and cleanup receipt. Alternatives described below are comparisons; where historical sources did not examine one, it is a Phase 12 proposal, not a historical approval. No destination issue was verified. No provider intervention or Support action is a dependency.

## Decision index

- [ADR-001 — Bounded D1 migration and stage verdicts](#adr-001)
- [ADR-002 — Hosted Worker boundaries and embedded roles](#adr-002)
- [ADR-003 — Current authorization, independent review and replay](#adr-003)
- [ADR-004 — Sole metadata grant authority](#adr-004)
- [ADR-005 — Canonical target, immutable epoch and receipt](#adr-005)
- [ADR-006 — Bounded SQL and catalog policy](#adr-006)
- [ADR-007 — Ambiguous effect quarantine and verified history](#adr-007)
- [ADR-008 — Scoped immutable artifact publication](#adr-008)
- [ADR-009 — Durable scanner and IDs-only delivery](#adr-009)
- [ADR-010 — Independent restore fencing and current authority](#adr-010)
- [ADR-011 — Production admission during dev restore or rebind](#adr-011)
- [ADR-012 — Single-writer transfer, live operation and reversal](#adr-012)
- [ADR-013 — Scoped permissions, self-service and disposal](#adr-013)
- [ADR-014 — Runtime candidates and Rust-only Wasm](#adr-014)

<a id="adr-001"></a>
## ADR-001: Bounded D1 migration and stage verdicts

**Status and scope:** Conditional bounded production project/target; broader route/engine parity open. **Accountable role:** S2 Governance/release; actual owner unassigned. **Affected:** S1/S2/S3/S6; O1–O9; C1–C6; all stages.

**Source and history:** [Candidate comparison](../decomposition.md#decomposition-and-platform-comparison) at the accepted corpus revision above; [reconciled stages](../stages/index.md) and [roadmap](../roadmap/index.md) govern later scope. No standalone ADR approval exists; independent ADR review is pending.

**Context and decision:** Bounded D1 service and separate fixture, hosted read/check, controlled-effect and live-release verdicts; dependent promotion needs separately qualified paired targets.

**Alternatives and rationale:** The full upstream-port comparison is explicitly considered in this Phase 12 extraction; it is not a previously approved option. Full upstream port or container-backed parity needs distinct compatibility and operational evidence; incumbent/read/check retains useful narrower scope. Limits privilege and unsupported claims, but each expansion needs evidence.

**Evidence and affected work:** Pinned route/error oracle, scoped denial and independently qualified effect and release evidence; read/check cannot grant writes. Tasks: [FL-P0-V](../tasks/index.md#fl-p0-v--review-stage-evidence-and-issue-separate-readcheck-controlled-effect-and-release-eligibility-verdicts), [FL-PT-V](../tasks/index.md#fl-pt-v--review-stage-evidence-and-issue-separate-readcheck-controlled-effect-and-release-eligibility-verdicts), [FL-MV-C](../tasks/index.md#fl-mv-c--establish-canonical-target-catalog-fixed-binding-and-authoritative-epoch-acquisition), [FL-MV-V](../tasks/index.md#fl-mv-v--review-stage-evidence-and-issue-separate-readcheck-controlled-effect-and-release-eligibility-verdicts), [FL-PR-E](../tasks/index.md#fl-pr-e--implement-scoped-edge-identity-and-c1-routing-with-endpoint-oracle-or-explicit-parity-deferral), [FL-PR-H](../tasks/index.md#fl-pr-h--establish-production-readiness-and-independent-emergency-containment-before-transfer), [FL-PR-V](../tasks/index.md#fl-pr-v--review-stage-evidence-and-issue-separate-readcheck-controlled-effect-and-release-eligibility-verdicts). Producer and independent reviewer are unassigned; results remain unmeasured.

**Fallback and reconsideration:** Defer unsupported routes or retain read/check/qualified sole incumbent. Revisit on: New scoped compatibility evidence or requirements for broader target/engine scope. Related records: [ADR-002](#adr-002), [ADR-003](#adr-003), [ADR-012](#adr-012).

<a id="adr-002"></a>
## ADR-002: Hosted Worker boundaries and embedded roles

**Status and scope:** Conditional hosted composition; private binding qualification open. **Accountable role:** Deployment and binding security; actual owner unassigned. **Affected:** S1–S6; C1–C6; all stages.

**Source and history:** [Deployment and trust boundaries](../architecture.md#deployment-and-trust-boundaries) at the accepted corpus revision above; [reconciled stages](../stages/index.md) and [roadmap](../roadmap/index.md) govern later scope. No standalone ADR approval exists; independent ADR review is pending.

**Context and decision:** Modular PoC, simulated private Prototype, then separate Edge/Governance/Execution; Artifact/Scheduler embedded and Recovery independently authorized.

**Alternatives and rationale:** Earlier extraction of an embedded role is explicitly considered here as a conditional alternative; no extraction was previously approved. One deployable has broad shared privileges; early role extraction adds operational overhead; incumbent is a fallback. Separate ingress, metadata and target privilege but embedded roles share Governance bindings and introduce deployment skew.

**Evidence and affected work:** Private caller allow/deny, actual binding isolation, no bypass and reader-before-writer skew. Tasks: [FL-P0-B](../tasks/index.md#fl-p0-b--bootstrap-isolated-environment-identity-state-and-binding-inventory), [FL-PT-B](../tasks/index.md#fl-pt-b--bootstrap-isolated-environment-identity-state-and-binding-inventory), [FL-MV-B](../tasks/index.md#fl-mv-b--bootstrap-isolated-environment-identity-state-and-binding-inventory), [FL-PR-B](../tasks/index.md#fl-pr-b--bootstrap-isolated-environment-identity-state-and-binding-inventory). Producer and independent reviewer are unassigned; results remain unmeasured.

**Fallback and reconsideration:** Close private paths or use isolated fixtures if scope cannot be proved. Revisit on: Measured isolation, contention or independent release need. Related records: [ADR-004](#adr-004), [ADR-009](#adr-009), [ADR-013](#adr-013).

<a id="adr-003"></a>
## ADR-003: Current authorization, independent review and replay

**Status and scope:** Design invariant; issuer, current-rights source, freshness and delegation open. **Accountable role:** S1/S2 application security; actual owner unassigned. **Affected:** S1/S2; O1–O8; C1/C2; all stages.

**Source and history:** [S1 Edge Worker](../workers/edge.md#s1-edge-worker) at the accepted corpus revision above; [reconciled stages](../stages/index.md) and [roadmap](../roadmap/index.md) govern later scope. No standalone ADR approval exists; independent ADR review is pending.

**Context and decision:** Edge validates credential and strips actor headers; Governance rechecks current project rights, exact checked-plan independent review and scoped key/digest on replay. Control committed first wins.

**Alternatives and rationale:** Trusting caller-supplied actor headers is an explicit unsafe comparison in this extraction, not an approved historical option. Trust caller actor headers, self-approval or replay without fresh rights would bypass authority. Granted work may finish and reconcile; foreign existence and raw claims remain protected. Q6/Q9 ownership for schema and error mappings remains unassigned; Governance must bound history pagination and cycle handling, keep unsampled product audit separate from redacted diagnostics, and bound telemetry cardinality.

**Evidence and affected work:** Wrong audience, forged headers, expired/foreign actor, changed body, self-review and replay after revoke; test both grant/control orderings. Tasks: [FL-PT-G](../tasks/index.md#fl-pt-g--implement-sole-metadata-authority-review-idempotency-grant-slot-audit-outbox-and-history), [FL-MV-E](../tasks/index.md#fl-mv-e--implement-scoped-edge-identity-and-c1-routing-with-endpoint-oracle-or-explicit-parity-deferral), [FL-MV-G](../tasks/index.md#fl-mv-g--implement-sole-metadata-authority-review-idempotency-grant-slot-audit-outbox-and-history), [FL-MV-R](../tasks/index.md#fl-mv-r--exercise-independently-fenced-recovery-and-current-authority-with-stage-appropriate-fixtures), [FL-PR-G](../tasks/index.md#fl-pr-g--implement-sole-metadata-authority-review-idempotency-grant-slot-audit-outbox-and-history). Producer and independent reviewer are unassigned; results remain unmeasured.

**Fallback and reconsideration:** Fail closed when current authority unavailable. Revisit on: Issuer, policy, delegation or revocation-freshness change. Related records: [ADR-004](#adr-004), [ADR-007](#adr-007), [ADR-010](#adr-010), [ADR-013](#adr-013).

<a id="adr-004"></a>
## ADR-004: Sole metadata grant authority

**Status and scope:** Conditional on hosted authoritative reads and atomic transaction evidence; atomicity required. **Accountable role:** S2 metadata; actual owner unassigned. **Affected:** S2; O2–O8; C1/C2/C5; all stages.

**Source and history:** [S2 Governance Worker](../workers/governance.md#s2-governance-worker) at the accepted corpus revision above; [reconciled stages](../stages/index.md) and [roadmap](../roadmap/index.md) govern later scope. No standalone ADR approval exists; independent ADR review is pending.

**Context and decision:** One authority atomically revalidates rights, review, plan/check/catalog/policy, control, target/incarnation/expected epoch, predecessor and slot; commit grant, slot, audit and outbox together.

**Alternatives and rationale:** The external-lock-only variant is explicitly compared here; no earlier approval of that variant is asserted. Split writers or external lock cannot provide this atomicity; a DO-only alternative would need to own every predicate and grant write. Request receipt, durable grant and target effect remain distinct, across separate databases.

**Evidence and affected work:** Concurrent claims, control races, rollover ordering and rollback; no grant without slot/audit/outbox. Tasks: [FL-P0-G](../tasks/index.md#fl-p0-g--implement-sole-metadata-authority-review-idempotency-grant-slot-audit-outbox-and-history), [FL-MV-G](../tasks/index.md#fl-mv-g--implement-sole-metadata-authority-review-idempotency-grant-slot-audit-outbox-and-history), [FL-MV-V](../tasks/index.md#fl-mv-v--review-stage-evidence-and-issue-separate-readcheck-controlled-effect-and-release-eligibility-verdicts), [FL-PR-G](../tasks/index.md#fl-pr-g--implement-sole-metadata-authority-review-idempotency-grant-slot-audit-outbox-and-history), [FL-PR-X](../tasks/index.md#fl-pr-x--verify-grant-and-artifact-target-transaction-and-scoped-receipt-reconciliation). Producer and independent reviewer are unassigned; results remain unmeasured.

**Provider source:** [D1 Worker API](https://developers.cloudflare.com/d1/worker-api/d1-database/).

**Fallback and reconsideration:** Block effects until transaction and freshness proved. Revisit on: Change in authoritative store or predicate ownership. Related records: [ADR-003](#adr-003), [ADR-005](#adr-005), [ADR-009](#adr-009).

<a id="adr-005"></a>
## ADR-005: Canonical target, immutable epoch and receipt

**Status and scope:** Design invariant; D1 target effect and epoch acquisition need evidence. **Accountable role:** S3 Execution with S2/S6; actual owner unassigned. **Affected:** S2/S3/S6; O4/O6/O8; C2/C3/C5; all stages.

**Source and history:** [S3 Execution Worker](../workers/execution.md#s3-execution-worker) at the accepted corpus revision above; [reconciled stages](../stages/index.md) and [roadmap](../roadmap/index.md) govern later scope. No standalone ADR approval exists; independent ADR review is pending.

**Context and decision:** Grant pins authoritative expected ownership epoch distinct from incarnation and control generations. Target batch aborts on live mismatch and contains unique target/version claim, allowed SQL and scoped receipt.

**Alternatives and rationale:** A preflight-only or no-op guard is explicitly compared here as an unsafe alternative, not a prior accepted decision. Preflight only, no-op guard, reading new epoch into old grant or DO-only lock does not fence target effect. Catalog freshness and rollover serialization must be proved; external DO I/O can interleave.

**Evidence and affected work:** Force same-incarnation rollover between preflight and batch; old claim, SQL and receipt all abort; deny wrong binding. Tasks: [FL-MV-C](../tasks/index.md#fl-mv-c--establish-canonical-target-catalog-fixed-binding-and-authoritative-epoch-acquisition), [FL-MV-X](../tasks/index.md#fl-mv-x--verify-grant-and-artifact-target-transaction-and-scoped-receipt-reconciliation), [FL-PR-C](../tasks/index.md#fl-pr-c--establish-canonical-target-catalog-fixed-binding-and-authoritative-epoch-acquisition), [FL-PR-F](../tasks/index.md#fl-pr-f--fence-incumbent-metadata-and-target-writers-reconcile-grants-and-transfer-ownership), [FL-PR-X](../tasks/index.md#fl-pr-x--verify-grant-and-artifact-target-transaction-and-scoped-receipt-reconciliation). Producer and independent reviewer are unassigned; results remain unmeasured.

**Fallback and reconsideration:** Remain read/check or fixtures until qualified. Revisit on: Binding identity, target transaction or epoch model change. Related records: [ADR-004](#adr-004), [ADR-006](#adr-006), [ADR-007](#adr-007), [ADR-012](#adr-012).

<a id="adr-006"></a>
## ADR-006: Bounded SQL and catalog policy

**Status and scope:** Design constraint; grammar, parser, limits and freshness remain open. **Accountable role:** S3 target policy; actual owner unassigned. **Affected:** S3; O4/O8; C2/C3/C5; all stages.

**Source and history:** [Open decisions and qualification gates](../evidence.md#open-decisions-and-qualification-gates) at the accepted corpus revision above; [reconciled stages](../stages/index.md) and [roadmap](../roadmap/index.md) govern later scope. No standalone ADR approval exists; independent ADR review is pending.

**Context and decision:** Use a bounded enforceable allowlist; protect ledger, epoch and transaction controls. Parser traps fail closed.

**Alternatives and rationale:** A superficial string-only checker is explicitly considered here as an unsafe alternative; no historical approval is asserted. Unrestricted SQL or superficial string checks cannot establish reserved-state isolation; read/check is a viable narrow alternative. Policy and catalog digest/freshness are effect prerequisites.

**Evidence and affected work:** Golden allow/deny, malformed/oversized statements, reserved objects, transaction control, drift and invalid-final-statement rollback. Tasks: [FL-P0-X](../tasks/index.md#fl-p0-x--verify-grant-and-artifact-target-transaction-and-scoped-receipt-reconciliation), [FL-PT-X](../tasks/index.md#fl-pt-x--verify-grant-and-artifact-target-transaction-and-scoped-receipt-reconciliation), [FL-MV-C](../tasks/index.md#fl-mv-c--establish-canonical-target-catalog-fixed-binding-and-authoritative-epoch-acquisition), [FL-MV-X](../tasks/index.md#fl-mv-x--verify-grant-and-artifact-target-transaction-and-scoped-receipt-reconciliation), [FL-PR-X](../tasks/index.md#fl-pr-x--verify-grant-and-artifact-target-transaction-and-scoped-receipt-reconciliation). Producer and independent reviewer are unassigned; results remain unmeasured.

**Fallback and reconsideration:** Read/check only while policy is unproved. Revisit on: SQL grammar, parser, catalog or D1 interface change. Related records: [ADR-005](#adr-005), [ADR-014](#adr-014).

<a id="adr-007"></a>
## ADR-007: Ambiguous effect quarantine and verified history

**Status and scope:** Design invariant from first effect through retirement; operational thresholds open. **Accountable role:** S3/S2 reconciliation and S6 custody; actual owner unassigned. **Affected:** S2/S3/S6; O7–O9; C5/C6; all stages.

**Source and history:** [Execution and reconciliation](../workers/decision-flows.md#execution-and-reconciliation) at the accepted corpus revision above; [reconciled stages](../stages/index.md) and [roadmap](../roadmap/index.md) govern later scope. No standalone ADR approval exists; independent ADR review is pending.

**Context and decision:** Retain slot, stores, binding, receipts and scoped access for uncertain effects; matching late receipt resolves original attempt once. Proved abort or completed independent fence plus fresh authoritative absence resolves nonapplication; a new attempt needs fresh authorization.

**Alternatives and rationale:** Blind timeout replay is explicitly considered here as an unsafe alternative, not an approved prior rule. Blind timeout replay, queue expiry or projected history as target authority cannot prove absence. Unrelated cleanup proceeds; affected evidence stays held until safe disposition. Governance owns bounded, paginated, cycle-detecting history; Q6 retention and telemetry cardinality and Q9 schema/error-map ownership remain open. Durable unsampled audit is separate from redacted diagnostics.

**Evidence and affected work:** Lost response, late/mismatched receipt, rollback and ongoing effect; bound history and detect cycles. Tasks: [FL-PT-G](../tasks/index.md#fl-pt-g--implement-sole-metadata-authority-review-idempotency-grant-slot-audit-outbox-and-history), [FL-MV-G](../tasks/index.md#fl-mv-g--implement-sole-metadata-authority-review-idempotency-grant-slot-audit-outbox-and-history), [FL-PR-G](../tasks/index.md#fl-pr-g--implement-sole-metadata-authority-review-idempotency-grant-slot-audit-outbox-and-history), [FL-P0-X](../tasks/index.md#fl-p0-x--verify-grant-and-artifact-target-transaction-and-scoped-receipt-reconciliation), [FL-PT-X](../tasks/index.md#fl-pt-x--verify-grant-and-artifact-target-transaction-and-scoped-receipt-reconciliation), [FL-MV-X](../tasks/index.md#fl-mv-x--verify-grant-and-artifact-target-transaction-and-scoped-receipt-reconciliation), [FL-MV-R](../tasks/index.md#fl-mv-r--exercise-independently-fenced-recovery-and-current-authority-with-stage-appropriate-fixtures), [FL-MV-T](../tasks/index.md#fl-mv-t--retire-partial-or-complete-stage-inventory-after-safe-disposition), [FL-PR-RB](../tasks/index.md#fl-pr-rb--contain-failed-transfer-or-authorized-reversal-and-reconcile-before-reopening-a-writer), [FL-PR-T](../tasks/index.md#fl-pr-t--retire-partial-or-complete-stage-inventory-after-safe-disposition). Producer and independent reviewer are unassigned; results remain unmeasured.

**Fallback and reconsideration:** Keep quarantined and retain named custody. Revisit on: New authoritative outcome or fencing mechanism. Related records: [ADR-005](#adr-005), [ADR-010](#adr-010), [ADR-013](#adr-013).

<a id="adr-008"></a>
## ADR-008: Scoped immutable artifact publication

**Status and scope:** Scope/digest design rule; hosted inline versus private R2 conditional. **Accountable role:** S4 Artifact with S2 metadata; actual owner unassigned. **Affected:** S2/S3/S4; O2/O3/O8; C3; all stages.

**Source and history:** [S4 Artifact role, embedded in Governance](../workers/artifact.md#s4-artifact-role-embedded-in-governance) at the accepted corpus revision above; [reconciled stages](../stages/index.md) and [roadmap](../roadmap/index.md) govern later scope. No standalone ADR approval exists; independent ADR review is pending.

**Context and decision:** Use bounded inline PoC; hosted inline or private R2 requires separate qualification. Governance publishes metadata and Execution obtains grant-bound bytes through Governance and verifies digest.

**Alternatives and rationale:** Public/direct artifact fetch is explicitly considered here as a scope-leaking alternative, not an approved deployment. Public/direct fetch risks scope leakage; R2 object-first publication creates a cross-store orphan gap. No D1/R2 atomicity; retire inline only if superseded after pins, holds and recovery review.

**Evidence and affected work:** Immutable write/readback, foreign/missing/corrupt denial, lost put, concurrent publication/GC and reference protection. Tasks: [FL-P0-A](../tasks/index.md#fl-p0-a--implement-project-scoped-immutable-artifact-publication-retrieval-and-safe-collection), [FL-PT-A](../tasks/index.md#fl-pt-a--implement-project-scoped-immutable-artifact-publication-retrieval-and-safe-collection), [FL-MV-A](../tasks/index.md#fl-mv-a--implement-project-scoped-immutable-artifact-publication-retrieval-and-safe-collection), [FL-PR-A](../tasks/index.md#fl-pr-a--implement-project-scoped-immutable-artifact-publication-retrieval-and-safe-collection), [FL-MV-T](../tasks/index.md#fl-mv-t--retire-partial-or-complete-stage-inventory-after-safe-disposition), [FL-PR-T](../tasks/index.md#fl-pr-t--retire-partial-or-complete-stage-inventory-after-safe-disposition). Producer and independent reviewer are unassigned; results remain unmeasured.

**Fallback and reconsideration:** Retain ambiguous content or block dependent effect. Revisit on: Storage mode, retention, extraction or publication change. Related records: [ADR-004](#adr-004), [ADR-013](#adr-013).

<a id="adr-009"></a>
## ADR-009: Durable scanner and IDs-only delivery

**Status and scope:** Reconciled scanner design rule; optional transport conditional. **Accountable role:** S5 Scheduler with S2 outbox; actual owner unassigned. **Affected:** S2/S3/S5; O8; C4; all stages.

**Source and history:** [S5 Scheduler role, embedded in Governance](../workers/scheduler.md#s5-scheduler-role-embedded-in-governance) at the accepted corpus revision above; [reconciled stages](../stages/index.md) and [roadmap](../roadmap/index.md) govern later scope. No standalone ADR approval exists; independent ADR review is pending.

**Context and decision:** Manual PoC action invokes durable-outbox scanner; Prototype simulates timer and MVP qualifies autonomous scanning. Authenticated C4 contains scoped IDs only.

**Alternatives and rationale:** Direct executor dispatch is explicitly compared here; historical manual-wakeup wording did not approve it. Direct executor dispatch or transient queue as authority cannot establish a grant. Historical manual-wakeup ambiguity is not an approved direct-dispatch decision. Duplicates, poison and lost notifications preserve grant and slot; optional Queue/Workflow has independent gate.

**Evidence and affected work:** Drop notification and rediscover original ID; test duplicates, poison, restart, bypass denial and optional retention/retry. Tasks: [FL-P0-D](../tasks/index.md#fl-p0-d--implement-durable-outbox-scanner-and-authenticated-ids-only-wakeup), [FL-PT-D](../tasks/index.md#fl-pt-d--implement-durable-outbox-scanner-and-authenticated-ids-only-wakeup), [FL-MV-D](../tasks/index.md#fl-mv-d--implement-durable-outbox-scanner-and-authenticated-ids-only-wakeup), [FL-PR-D](../tasks/index.md#fl-pr-d--implement-durable-outbox-scanner-and-authenticated-ids-only-wakeup), [FL-PR-X](../tasks/index.md#fl-pr-x--verify-grant-and-artifact-target-transaction-and-scoped-receipt-reconciliation). Producer and independent reviewer are unassigned; results remain unmeasured.

**Fallback and reconsideration:** Retain embedded scanner or hold delivery. Revisit on: Transport, scanner ownership or retention requirements change. Related records: [ADR-004](#adr-004), [ADR-007](#adr-007), [ADR-012](#adr-012).

<a id="adr-010"></a>
## ADR-010: Independent restore fencing and current authority

**Status and scope:** Design invariant; fence, authority custody and recovery objectives need evidence. **Accountable role:** S6 Recovery and independent evidence custodian; actual owner unassigned. **Affected:** S2/S3/S6; O9; C6; prototype–production.

**Source and history:** [S6 Recovery operator role](../workers/recovery.md#s6-recovery-operator-role) at the accepted corpus revision above; [reconciled stages](../stages/index.md) and [roadmap](../roadmap/index.md) govern later scope. No standalone ADR approval exists; independent ADR review is pending.

**Context and decision:** Independently fence metadata and target writers and preserve reconciliation access. Restore current independently trusted rights/control or invalidate approvals, independently establish current rights and obtain fresh review and authorization.

**Alternatives and rationale:** Restore-only reliance on restored metadata is explicitly compared here as unsafe, not an approved recovery procedure. Restore-only reliance on old metadata can resurrect revoked authority; in-place Time Travel and separate export/import have distinct scopes. Metadata, target, artifact and whole-account loss are separate; evidence and authority must survive relevant failure domain.

**Evidence and affected work:** Restore pre-revocation state, prove separate fences, deny stale controls and validate receipt/artifact; drill in-place and distinct disposable import. Tasks: [FL-PT-R](../tasks/index.md#fl-pt-r--exercise-independently-fenced-recovery-and-current-authority-with-stage-appropriate-fixtures), [FL-MV-R](../tasks/index.md#fl-mv-r--exercise-independently-fenced-recovery-and-current-authority-with-stage-appropriate-fixtures), [FL-PR-H](../tasks/index.md#fl-pr-h--establish-production-readiness-and-independent-emergency-containment-before-transfer), [FL-PR-R](../tasks/index.md#fl-pr-r--exercise-independently-fenced-recovery-and-current-authority-with-stage-appropriate-fixtures). Producer and independent reviewer are unassigned; results remain unmeasured.

**Provider sources:** [D1 Time Travel](https://developers.cloudflare.com/d1/reference/time-travel/) and [D1 import/export](https://developers.cloudflare.com/d1/best-practices/import-export-data/).

**Fallback and reconsideration:** Remain closed if authority, fences or outcome uncertain. Revisit on: Failure domain, authority custody or recovery mechanism change. Related records: [ADR-003](#adr-003), [ADR-007](#adr-007), [ADR-011](#adr-011), [ADR-013](#adr-013).

<a id="adr-011"></a>
## ADR-011: Production admission during dev restore or rebind

**Status and scope:** Design ordering for separately qualified paired targets; out-of-band detection open. **Accountable role:** S2 admission and S6 recovery; actual owner unassigned. **Affected:** S2/S6; O6/O9; C2/C5/C6; prototype–production.

**Source and history:** [Restore authorization and predecessor ordering](../seams.md#restore-authorization-and-predecessor-ordering) at the accepted corpus revision above; [reconciled stages](../stages/index.md) and [roadmap](../roadmap/index.md) govern later scope. No standalone ADR approval exists; independent ADR review is pending.

**Context and decision:** Atomically close dependent prod admission and advance predecessor generation; confirm closure, fence dev and dispose earlier prod grants before changing dev. Verify live binding/incarnation/receipt and publish fresh generation proof before reopen.

**Alternatives and rationale:** Cached predecessor proof alone is explicitly considered here as an unsafe alternative, not an approved promotion rule. Cached receipt or preflight alone cannot authorize grant after closure. Grant transaction compares open flag, generation and proof; out-of-band changes remain unsupported.

**Evidence and affected work:** Force both commit orders and stale proof read before closure; grant-first preserves dev until safe disposition. Tasks: [FL-PT-R](../tasks/index.md#fl-pt-r--exercise-independently-fenced-recovery-and-current-authority-with-stage-appropriate-fixtures), [FL-MV-R](../tasks/index.md#fl-mv-r--exercise-independently-fenced-recovery-and-current-authority-with-stage-appropriate-fixtures), [FL-MV-X](../tasks/index.md#fl-mv-x--verify-grant-and-artifact-target-transaction-and-scoped-receipt-reconciliation), [FL-PR-X](../tasks/index.md#fl-pr-x--verify-grant-and-artifact-target-transaction-and-scoped-receipt-reconciliation), [FL-PR-R](../tasks/index.md#fl-pr-r--exercise-independently-fenced-recovery-and-current-authority-with-stage-appropriate-fixtures). Producer and independent reviewer are unassigned; results remain unmeasured.

**Fallback and reconsideration:** Keep prod admission closed on uncertainty. Revisit on: Promotion policy, binding or independently fenced restore change. Related records: [ADR-004](#adr-004), [ADR-005](#adr-005), [ADR-010](#adr-010), [ADR-012](#adr-012).

<a id="adr-012"></a>
## ADR-012: Single-writer transfer, live operation and reversal

**Status and scope:** Production sequence design rule; actual transfer and readiness need evidence. **Accountable role:** S6 release/rollback and independent fence reviewer; actual owner unassigned. **Affected:** S2/S3/S5/S6; O6/O8/O9; C2/C4/C5/C6; production.

**Source and history:** [Production transfer and conditional failure](../tasks/index.md#production-transfer-and-conditional-failure) at the accepted corpus revision above; [reconciled stages](../stages/index.md) and [roadmap](../roadmap/index.md) govern later scope. No standalone ADR approval exists; independent ADR review is pending.

**Context and decision:** PR-G/D complete synthetic only before H; live grants and live C4 wakeups are denied before accepted F. F independently fences both incumbent writers, resolves grants and verifies successor sole ownership/epoch; X alone qualifies live admission, delivery and effect after F.

**Alternatives and rationale:** Dual-write shadowing is explicitly considered here as an unsafe comparison, not an approved transfer mode. Direct cutover or dual-write risks conflicting effects; shadow only pure computation. RB activates when F starts on failure/reversal; TI requires accepted F, bounded X and V, safe disposition and independent old-writer denial. A fenced incumbent needs fresh authority and sole-ownership proof; old code cannot undo SQL.

**Evidence and affected work:** Deny live effect before F; test both fence receipts, unresolved grants, old-writer denial and branching rollback. Tasks: [FL-PR-G](../tasks/index.md#fl-pr-g--implement-sole-metadata-authority-review-idempotency-grant-slot-audit-outbox-and-history), [FL-PR-D](../tasks/index.md#fl-pr-d--implement-durable-outbox-scanner-and-authenticated-ids-only-wakeup), [FL-PR-H](../tasks/index.md#fl-pr-h--establish-production-readiness-and-independent-emergency-containment-before-transfer), [FL-PR-F](../tasks/index.md#fl-pr-f--fence-incumbent-metadata-and-target-writers-reconcile-grants-and-transfer-ownership), [FL-PR-X](../tasks/index.md#fl-pr-x--verify-grant-and-artifact-target-transaction-and-scoped-receipt-reconciliation), [FL-PR-R](../tasks/index.md#fl-pr-r--exercise-independently-fenced-recovery-and-current-authority-with-stage-appropriate-fixtures), [FL-PR-V](../tasks/index.md#fl-pr-v--review-stage-evidence-and-issue-separate-readcheck-controlled-effect-and-release-eligibility-verdicts), [FL-PR-RB](../tasks/index.md#fl-pr-rb--contain-failed-transfer-or-authorized-reversal-and-reconcile-before-reopening-a-writer), [FL-PR-TI](../tasks/index.md#fl-pr-ti--retire-incumbent-only-after-transfer-and-accepted-bounded-operation). Producer and independent reviewer are unassigned; results remain unmeasured.

**Fallback and reconsideration:** Keep verified safe incumbent sole writer or close writes. Revisit on: Writer, rollout, recovery or authority transfer mechanism change. Related records: [ADR-005](#adr-005), [ADR-007](#adr-007), [ADR-009](#adr-009), [ADR-010](#adr-010), [ADR-013](#adr-013).

<a id="adr-013"></a>
## ADR-013: Scoped permissions, self-service and disposal

**Status and scope:** Privilege and quarantine lifecycle constraints; exact scopes and disposal open. **Accountable role:** S6 provisioning/recovery and independent security/evidence custodians; actual owner unassigned. **Affected:** S1–S6; O1–O9; C1–C6; all stages.

**Source and history:** [Permission inventory](../phase5/permissions.md#permission-inventory) at the accepted corpus revision above; [reconciled stages](../stages/index.md) and [roadmap](../roadmap/index.md) govern later scope. No standalone ADR approval exists; independent ADR review is pending.

**Context and decision:** Separate control-plane, runtime binding and application grants; use supported pinned IaC or documented self-service with independent readback. T activates once B starts; preserve quarantine evidence/access and named custody through handoffs. Successor B requires predecessor V, acknowledged versioned scoped evidence, an eligible-resource cleanup receipt and acknowledged named custody of every retained unresolved item. Handoffs transfer no live grants, identities or target authority.

**Alternatives and rationale:** Broad administrative grants are explicitly compared here as an alternative; no approval of broad privileges is asserted. Broad admin grants and unverified read-shaped RPCs do not ensure narrow underlying privilege; isolation or capability hold is preferable when scope is excessive. D1 Write endpoint selection does not prove per-database token scope; R2 S3 tokens and native bindings differ. Logical deletion does not prove erasure of retained/provider/client copies. Q6 retention, bounded telemetry cardinality and durable unsampled audit versus redacted diagnostics remain qualification gates; Q9 schema/error-map ownership and accountable custodians are unassigned.

**Evidence and affected work:** Verify actor scope and old-caller denial, partial bootstrap cleanup, holds and independent copy inventory; D1 undelete window applies. Tasks: [FL-P0-T](../tasks/index.md#fl-p0-t--retire-partial-or-complete-stage-inventory-after-safe-disposition), [FL-PT-T](../tasks/index.md#fl-pt-t--retire-partial-or-complete-stage-inventory-after-safe-disposition), [FL-MV-B](../tasks/index.md#fl-mv-b--bootstrap-isolated-environment-identity-state-and-binding-inventory), [FL-MV-T](../tasks/index.md#fl-mv-t--retire-partial-or-complete-stage-inventory-after-safe-disposition), [FL-PR-B](../tasks/index.md#fl-pr-b--bootstrap-isolated-environment-identity-state-and-binding-inventory), [FL-PR-T](../tasks/index.md#fl-pr-t--retire-partial-or-complete-stage-inventory-after-safe-disposition), [FL-PR-RB](../tasks/index.md#fl-pr-rb--contain-failed-transfer-or-authorized-reversal-and-reconcile-before-reopening-a-writer), [FL-PR-TI](../tasks/index.md#fl-pr-ti--retire-incumbent-only-after-transfer-and-accepted-bounded-operation). Producer and independent reviewer are unassigned; results remain unmeasured.

**Fallback and reconsideration:** Isolate, narrow or hold rather than assuming provider intervention. Revisit on: Permission, resource scope, residency, retention or provider capability change. Related records: [ADR-002](#adr-002), [ADR-003](#adr-003), [ADR-007](#adr-007), [ADR-010](#adr-010).

<a id="adr-014"></a>
## ADR-014: Runtime candidates and Rust-only Wasm

**Status and scope:** Rust-only Wasm design constraint; runtime choice and performance open. **Accountable role:** S1–S5 runtime and independent security/cost reviewers; actual owner unassigned. **Affected:** S1–S5; C1–C6; all stages.

**Source and history:** [Runtime tradeoffs and qualification](../runtime/index.md#runtime-tradeoffs-and-qualification) at the accepted corpus revision above; [reconciled stages](../stages/index.md) and [roadmap](../roadmap/index.md) govern later scope. No standalone ADR approval exists; independent ADR review is pending.

**Context and decision:** Compare JS/TS host, full Rust Worker and bounded Rust/Wasm kernel without moving authority or bindings into kernels; all Wasm is Rust.

**Alternatives and rationale:** Weaker validation after a trap is explicitly considered here as an unsafe alternative, not an approved fallback. Full Rust and mixed compute are hypotheses; forced fallback to weaker validation after a trap is unacceptable. Host API parity, security and correctness veto speed; local kernel and ABI copies differ from hosted CPU and client wall time.

**Evidence and affected work:** Pinned matched workloads, bounded buffers, FFI/dependency review, traps, equivalent contracts, external latency, cost and remote-unobservable metrics. Tasks: [FL-PT-X](../tasks/index.md#fl-pt-x--verify-grant-and-artifact-target-transaction-and-scoped-receipt-reconciliation), [FL-MV-C](../tasks/index.md#fl-mv-c--establish-canonical-target-catalog-fixed-binding-and-authoritative-epoch-acquisition), [FL-MV-X](../tasks/index.md#fl-mv-x--verify-grant-and-artifact-target-transaction-and-scoped-receipt-reconciliation), [FL-MV-V](../tasks/index.md#fl-mv-v--review-stage-evidence-and-issue-separate-readcheck-controlled-effect-and-release-eligibility-verdicts), [FL-PR-V](../tasks/index.md#fl-pr-v--review-stage-evidence-and-issue-separate-readcheck-controlled-effect-and-release-eligibility-verdicts). Producer and independent reviewer are unassigned; results remain unmeasured.

**Provider sources:** [Workers Wasm](https://developers.cloudflare.com/workers/runtime-apis/webassembly/) and [Workers timers](https://developers.cloudflare.com/workers/runtime-apis/performance/).

**Fallback and reconsideration:** Retain qualified baseline or hold candidate; quarantine if effect may have started. Revisit on: Host API, toolchain, workload or validated cost/performance evidence changes. Related records: [ADR-005](#adr-005), [ADR-006](#adr-006), [ADR-013](#adr-013).

<!-- OBS-v1 -->
## Worker observability acceptance

OBS-v1 is the portfolio development requirement. Retain stronger service-specific restrictions. Any prohibited signal needs a reviewed alternative with an owner, test receipt and review trigger. Existing proposed sink and release decisions keep their status. See [Flarebase OBS-v1](../observability.md#dec-obs-v1).
