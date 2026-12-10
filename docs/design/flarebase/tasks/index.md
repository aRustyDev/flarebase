# Phase 10 task graph

[Design overview](../index.md) · [Reconciled stages](../stages/index.md) · [Roles](../workers/index.md) · [Contracts](../workers/contracts-flows.md#contract-records) · [Operations](../seams.md#operation-ownership) · [Gates](../evidence.md#open-decisions-and-qualification-gates) · [Data and permissions](../phase5/index.md) · [Runtime](../runtime/index.md) · [Machine-readable manifest](manifest.json)

Proposed task set at input revision `234919e2beea534403bc87dca42d25df60aaf0d0`; independent Phase 10 review is pending. No implementation, measurement or acceptance is claimed. All implementers, reviewers, evidence paths and accountable persons are unassigned. Every future record must include producer, reviewer, tested revision, environment, actor, scope, actual result, evidence path and cleanup receipt. Local fixture results cannot establish hosted guarantees. All Wasm is Rust; self-service capability is qualified or narrowed/deferred without provider intervention.

Read/check, controlled-effect and release-eligibility verdicts are separate. A read/check verdict never permits effects or production transfer. Cross-stage dependencies carry scoped vectors/evidence, not active grants, identities, fixture state or target receipts as live authority. Shared tasks appear once and are referenced by each role-stage below. A task uses its [role specification](../workers/index.md), [reconciled stage](../stages/index.md), indicated operations/contracts and Q gates.

## Task records

### FL-P0-B — Bootstrap isolated environment, identity, state and binding inventory

**Owner:** S6; implementer unassigned. **Stage/composition:** poc; one modular local synthetic composition. **Consumers:** next dependent tasks and independent reviewer. **Requirements:** O1–O9 / C1–C6; Q8/Q9.

**Dependencies:** None; fresh isolated bootstrap. **Activation:** All hard prerequisites accepted within matching operation, revision, environment and scope.

**Acceptance:** Positive: Verify operator readback and scope using existing resources. Forced-negative: Wrong-scope operator is denied; no Worker is required. **Evidence:** Producer: task implementer unassigned; independent reviewer unassigned. Future evidence path to be assigned; record tested revision, environment, actor, scope, actual result and cleanup receipt; no result yet.

**Cleanup before:** Custodian S6: inventory partial/current resources, identities, holds, scoped evidence and rollback; verify isolation and prerequisites. **During:** Custodian S6: restrict access, record redacted audit/evidence and preserve slot, stores, receipts, binding and scoped reconciliation access for uncertainty. **After:** Custodian S6: after safe disposition revoke/remove eligible resources and verify denial/readback; retain unresolved items and custody; unrelated cleanup may proceed.

**Retirement:** See owned retirement inventory; retain required evidence and access until safe disposition.

### FL-P0-E — Implement scoped Edge identity and C1 routing with endpoint oracle or explicit parity deferral

**Owner:** S1; implementer unassigned. **Stage/composition:** poc; one modular local synthetic composition. **Consumers:** next dependent tasks and independent reviewer. **Requirements:** O1–O8 / C1; Q1/Q2/Q9.

**Dependencies:** FL-P0-B. **Activation:** All hard prerequisites accepted within matching operation, revision, environment and scope.

**Acceptance:** Positive: Valid scoped caller and replay with current authorization succeed. Forced-negative: Expired, spoofed or foreign caller is denied without existence leak. **Evidence:** Producer: task implementer unassigned; independent reviewer unassigned. Future evidence path to be assigned; record tested revision, environment, actor, scope, actual result and cleanup receipt; no result yet.

**Cleanup before:** Custodian S1: inventory partial/current resources, identities, holds, scoped evidence and rollback; verify isolation and prerequisites. **During:** Custodian S1: restrict access, record redacted audit/evidence and preserve slot, stores, receipts, binding and scoped reconciliation access for uncertainty. **After:** Custodian S1: after safe disposition revoke/remove eligible resources and verify denial/readback; retain unresolved items and custody; unrelated cleanup may proceed.

**Retirement:** See owned retirement inventory; retain required evidence and access until safe disposition.

### FL-P0-A — Implement project-scoped immutable artifact publication, retrieval and safe collection

**Owner:** S4; implementer unassigned. **Stage/composition:** poc; one modular local synthetic composition. **Consumers:** next dependent tasks and independent reviewer. **Requirements:** O2/O3/O8 / C3; Q4/Q6/Q8.

**Dependencies:** FL-P0-B. **Activation:** All hard prerequisites accepted within matching operation, revision, environment and scope.

**Acceptance:** Positive: Verified digest and scoped immutable readback succeed. Forced-negative: Wrong scope, corrupt or missing bytes are denied; hosted lost-put and concurrent pin/GC race remain safe. **Evidence:** Producer: task implementer unassigned; independent reviewer unassigned. Future evidence path to be assigned; record tested revision, environment, actor, scope, actual result and cleanup receipt; no result yet.

**Cleanup before:** Custodian S4: inventory partial/current resources, identities, holds, scoped evidence and rollback; verify isolation and prerequisites. **During:** Custodian S4: restrict access, record redacted audit/evidence and preserve slot, stores, receipts, binding and scoped reconciliation access for uncertainty. **After:** Custodian S4: after safe disposition revoke/remove eligible resources and verify denial/readback; retain unresolved items and custody; unrelated cleanup may proceed.

**Retirement:** See owned retirement inventory; retain required evidence and access until safe disposition.

### FL-P0-C — Establish canonical target catalog, fixed binding and authoritative epoch acquisition

**Owner:** S3; implementer unassigned. **Stage/composition:** poc; one modular local synthetic composition. **Consumers:** next dependent tasks and independent reviewer. **Requirements:** O4/O6/O8 / C2/C3; Q3/Q4/Q5.

**Dependencies:** FL-P0-B. **Activation:** All hard prerequisites accepted within matching operation, revision, environment and scope.

**Acceptance:** Positive: Read/check verifies live binding, catalog and epoch ordered with rollover. Forced-negative: Wrong binding or stale epoch is denied before grant. **Evidence:** Producer: task implementer unassigned; independent reviewer unassigned. Future evidence path to be assigned; record tested revision, environment, actor, scope, actual result and cleanup receipt; no result yet.

**Cleanup before:** Custodian S3: inventory partial/current resources, identities, holds, scoped evidence and rollback; verify isolation and prerequisites. **During:** Custodian S3: restrict access, record redacted audit/evidence and preserve slot, stores, receipts, binding and scoped reconciliation access for uncertainty. **After:** Custodian S3: after safe disposition revoke/remove eligible resources and verify denial/readback; retain unresolved items and custody; unrelated cleanup may proceed.

**Retirement:** See owned retirement inventory; retain required evidence and access until safe disposition.

### FL-P0-G — Implement sole metadata authority, review, idempotency, grant, slot, audit, outbox and history

**Owner:** S2; implementer unassigned. **Stage/composition:** poc; one modular local synthetic composition. **Consumers:** next dependent tasks and independent reviewer. **Requirements:** O2–O7 / C1/C2/C5; Q2–Q4/Q6.

**Dependencies:** FL-P0-E, FL-P0-A, FL-P0-C. **Activation:** All hard prerequisites accepted within matching operation, revision, environment and scope.

**Acceptance:** Positive: Current rights and independent approval produce an atomic scoped grant and audit/outbox. Forced-negative: Revocation committed first, stale proof or conflicting key denies; already granted work reconciles. **Evidence:** Producer: task implementer unassigned; independent reviewer unassigned. Future evidence path to be assigned; record tested revision, environment, actor, scope, actual result and cleanup receipt; no result yet.

**Cleanup before:** Custodian S2: inventory partial/current resources, identities, holds, scoped evidence and rollback; verify isolation and prerequisites. **During:** Custodian S2: restrict access, record redacted audit/evidence and preserve slot, stores, receipts, binding and scoped reconciliation access for uncertainty. **After:** Custodian S2: after safe disposition revoke/remove eligible resources and verify denial/readback; retain unresolved items and custody; unrelated cleanup may proceed.

**Retirement:** See owned retirement inventory; retain required evidence and access until safe disposition.

### FL-P0-D — Implement durable outbox scanner and authenticated IDs-only wakeup

**Owner:** S5; implementer unassigned. **Stage/composition:** poc; one modular local synthetic composition. **Consumers:** next dependent tasks and independent reviewer. **Requirements:** O8 / C4; Q3/Q6/Q8.

**Dependencies:** FL-P0-G, FL-P0-C. **Activation:** All hard prerequisites accepted within matching operation, revision, environment and scope.

**Acceptance:** Positive: Dropped notification is rediscovered from the original outbox ID. Forced-negative: Duplicate, reorder, restart or poison preserves grant and slot; manual trigger cannot call Execution directly. **Evidence:** Producer: task implementer unassigned; independent reviewer unassigned. Future evidence path to be assigned; record tested revision, environment, actor, scope, actual result and cleanup receipt; no result yet.

**Cleanup before:** Custodian S5: inventory partial/current resources, identities, holds, scoped evidence and rollback; verify isolation and prerequisites. **During:** Custodian S5: restrict access, record redacted audit/evidence and preserve slot, stores, receipts, binding and scoped reconciliation access for uncertainty. **After:** Custodian S5: after safe disposition revoke/remove eligible resources and verify denial/readback; retain unresolved items and custody; unrelated cleanup may proceed.

**Retirement:** See owned retirement inventory; retain required evidence and access until safe disposition.

### FL-P0-X — Verify grant and artifact, target transaction and scoped receipt reconciliation

**Owner:** S3; implementer unassigned. **Stage/composition:** poc; one modular local synthetic composition. **Consumers:** next dependent tasks and independent reviewer. **Requirements:** O4/O6/O8 / C2–C5; Q3–Q5/Q7.

**Dependencies:** FL-P0-G, FL-P0-D, FL-P0-A, FL-P0-C. **Activation:** All hard prerequisites accepted within matching operation, revision, environment and scope.

**Acceptance:** Positive: One allowed effect has a matching target receipt and one history projection. Forced-negative: Same-incarnation epoch rollover aborts old claim/SQL/receipt; lost reply quarantines until late receipt or safe absence and fresh authorization. **Evidence:** Producer: task implementer unassigned; independent reviewer unassigned. Future evidence path to be assigned; record tested revision, environment, actor, scope, actual result and cleanup receipt; no result yet.

**Cleanup before:** Custodian S3: inventory partial/current resources, identities, holds, scoped evidence and rollback; verify isolation and prerequisites. **During:** Custodian S3: restrict access, record redacted audit/evidence and preserve slot, stores, receipts, binding and scoped reconciliation access for uncertainty. **After:** Custodian S3: after safe disposition revoke/remove eligible resources and verify denial/readback; retain unresolved items and custody; unrelated cleanup may proceed.

**Retirement:** See owned retirement inventory; retain required evidence and access until safe disposition.

### FL-P0-R — Exercise independently fenced recovery and current authority with stage-appropriate fixtures

**Owner:** S6; implementer unassigned. **Stage/composition:** poc; one modular local synthetic composition. **Consumers:** next dependent tasks and independent reviewer. **Requirements:** O9 / C6; Q7/Q10.

**Dependencies:** FL-P0-X, FL-P0-G. **Activation:** All hard prerequisites accepted within matching operation, revision, environment and scope.

**Acceptance:** Positive: Matching receipts reconcile and current authority plus fresh proof permit controlled reopen. Forced-negative: Revoked restored approval denies; prod grant winning before dev closure blocks dev change; closure winning denies stale proof. **Evidence:** Producer: task implementer unassigned; independent reviewer unassigned. Future evidence path to be assigned; record tested revision, environment, actor, scope, actual result and cleanup receipt; no result yet.

**Cleanup before:** Custodian S6: inventory partial/current resources, identities, holds, scoped evidence and rollback; verify isolation and prerequisites. **During:** Custodian S6: restrict access, record redacted audit/evidence and preserve slot, stores, receipts, binding and scoped reconciliation access for uncertainty. **After:** Custodian S6: after safe disposition revoke/remove eligible resources and verify denial/readback; retain unresolved items and custody; unrelated cleanup may proceed.

**Retirement:** See owned retirement inventory; retain required evidence and access until safe disposition.

### FL-P0-V — Review stage evidence and issue separate read/check, controlled-effect and release-eligibility verdicts

**Owner:** S2; implementer unassigned. **Stage/composition:** poc; one modular local synthetic composition. **Consumers:** next dependent tasks and independent reviewer. **Requirements:** O1–O9 / C1–C6; Q1–Q10.

**Dependencies:** FL-P0-E, FL-P0-A, FL-P0-C, FL-P0-G, FL-P0-D, FL-P0-X, FL-P0-R. **Activation:** All hard prerequisites accepted within matching operation, revision, environment and scope.

**Acceptance:** Positive: Independent reviewer accepts only proven scoped cases. Forced-negative: Read/check alone cannot authorize effect or transfer; missing owner/evidence blocks applicable verdict. **Evidence:** Producer: task implementer unassigned; independent reviewer unassigned. Future evidence path to be assigned; record tested revision, environment, actor, scope, actual result and cleanup receipt; no result yet.

**Cleanup before:** Custodian S2: inventory partial/current resources, identities, holds, scoped evidence and rollback; verify isolation and prerequisites. **During:** Custodian S2: restrict access, record redacted audit/evidence and preserve slot, stores, receipts, binding and scoped reconciliation access for uncertainty. **After:** Custodian S2: after safe disposition revoke/remove eligible resources and verify denial/readback; retain unresolved items and custody; unrelated cleanup may proceed.

**Retirement:** See owned retirement inventory; retain required evidence and access until safe disposition.

### FL-P0-T — Retire partial or complete stage inventory after safe disposition

**Owner:** S6; implementer unassigned. **Stage/composition:** poc; one modular local synthetic composition. **Consumers:** next dependent tasks and independent reviewer. **Requirements:** O9 / C5/C6; Q7/Q8/Q10.

**Dependencies:** FL-P0-B. **Activation:** Activate when B has started, including partial failure; B need not succeed and V/X are not prerequisites.

**Acceptance:** Positive: Revoke retired access, read back logical deletion and prove old caller denial. Forced-negative: Unknown effect retains slot, stores, receipt, binding and reconciliation access; unrelated cleanup continues. **Evidence:** Producer: task implementer unassigned; independent reviewer unassigned. Future evidence path to be assigned; record tested revision, environment, actor, scope, actual result and cleanup receipt; no result yet.

**Cleanup before:** Custodian S6: inventory partial/current resources, identities, holds, scoped evidence and rollback; verify isolation and prerequisites. **During:** Custodian S6: restrict access, record redacted audit/evidence and preserve slot, stores, receipts, binding and scoped reconciliation access for uncertainty. **After:** Custodian S6: after safe disposition revoke/remove eligible resources and verify denial/readback; retain unresolved items and custody; unrelated cleanup may proceed.

**Retirement:** See owned retirement inventory; retain required evidence and access until safe disposition.

### FL-PT-B — Bootstrap isolated environment, identity, state and binding inventory

**Owner:** S6; implementer unassigned. **Stage/composition:** prototype; separate simulated private interfaces. **Consumers:** next dependent tasks and independent reviewer. **Requirements:** O1–O9 / C1–C6; Q8/Q9.

**Dependencies:** FL-P0-V. **Activation:** All hard prerequisites accepted within matching operation, revision, environment and scope.

**Acceptance:** Positive: Verify operator readback and scope using existing resources. Forced-negative: Wrong-scope operator is denied; no Worker is required. **Evidence:** Producer: task implementer unassigned; independent reviewer unassigned. Future evidence path to be assigned; record tested revision, environment, actor, scope, actual result and cleanup receipt; no result yet.

**Cleanup before:** Custodian S6: inventory partial/current resources, identities, holds, scoped evidence and rollback; verify isolation and prerequisites. **During:** Custodian S6: restrict access, record redacted audit/evidence and preserve slot, stores, receipts, binding and scoped reconciliation access for uncertainty. **After:** Custodian S6: after safe disposition revoke/remove eligible resources and verify denial/readback; retain unresolved items and custody; unrelated cleanup may proceed.

**Retirement:** See owned retirement inventory; retain required evidence and access until safe disposition.

### FL-PT-E — Implement scoped Edge identity and C1 routing with endpoint oracle or explicit parity deferral

**Owner:** S1; implementer unassigned. **Stage/composition:** prototype; separate simulated private interfaces. **Consumers:** next dependent tasks and independent reviewer. **Requirements:** O1–O8 / C1; Q1/Q2/Q9.

**Dependencies:** FL-PT-B. **Activation:** All hard prerequisites accepted within matching operation, revision, environment and scope.

**Acceptance:** Positive: Valid scoped caller and replay with current authorization succeed. Forced-negative: Expired, spoofed or foreign caller is denied without existence leak. **Evidence:** Producer: task implementer unassigned; independent reviewer unassigned. Future evidence path to be assigned; record tested revision, environment, actor, scope, actual result and cleanup receipt; no result yet.

**Cleanup before:** Custodian S1: inventory partial/current resources, identities, holds, scoped evidence and rollback; verify isolation and prerequisites. **During:** Custodian S1: restrict access, record redacted audit/evidence and preserve slot, stores, receipts, binding and scoped reconciliation access for uncertainty. **After:** Custodian S1: after safe disposition revoke/remove eligible resources and verify denial/readback; retain unresolved items and custody; unrelated cleanup may proceed.

**Retirement:** See owned retirement inventory; retain required evidence and access until safe disposition.

### FL-PT-A — Implement project-scoped immutable artifact publication, retrieval and safe collection

**Owner:** S4; implementer unassigned. **Stage/composition:** prototype; separate simulated private interfaces. **Consumers:** next dependent tasks and independent reviewer. **Requirements:** O2/O3/O8 / C3; Q4/Q6/Q8.

**Dependencies:** FL-PT-B. **Activation:** All hard prerequisites accepted within matching operation, revision, environment and scope.

**Acceptance:** Positive: Verified digest and scoped immutable readback succeed. Forced-negative: Wrong scope, corrupt or missing bytes are denied; hosted lost-put and concurrent pin/GC race remain safe. **Evidence:** Producer: task implementer unassigned; independent reviewer unassigned. Future evidence path to be assigned; record tested revision, environment, actor, scope, actual result and cleanup receipt; no result yet.

**Cleanup before:** Custodian S4: inventory partial/current resources, identities, holds, scoped evidence and rollback; verify isolation and prerequisites. **During:** Custodian S4: restrict access, record redacted audit/evidence and preserve slot, stores, receipts, binding and scoped reconciliation access for uncertainty. **After:** Custodian S4: after safe disposition revoke/remove eligible resources and verify denial/readback; retain unresolved items and custody; unrelated cleanup may proceed.

**Retirement:** See owned retirement inventory; retain required evidence and access until safe disposition.

### FL-PT-C — Establish canonical target catalog, fixed binding and authoritative epoch acquisition

**Owner:** S3; implementer unassigned. **Stage/composition:** prototype; separate simulated private interfaces. **Consumers:** next dependent tasks and independent reviewer. **Requirements:** O4/O6/O8 / C2/C3; Q3/Q4/Q5.

**Dependencies:** FL-PT-B. **Activation:** All hard prerequisites accepted within matching operation, revision, environment and scope.

**Acceptance:** Positive: Read/check verifies live binding, catalog and epoch ordered with rollover. Forced-negative: Wrong binding or stale epoch is denied before grant. **Evidence:** Producer: task implementer unassigned; independent reviewer unassigned. Future evidence path to be assigned; record tested revision, environment, actor, scope, actual result and cleanup receipt; no result yet.

**Cleanup before:** Custodian S3: inventory partial/current resources, identities, holds, scoped evidence and rollback; verify isolation and prerequisites. **During:** Custodian S3: restrict access, record redacted audit/evidence and preserve slot, stores, receipts, binding and scoped reconciliation access for uncertainty. **After:** Custodian S3: after safe disposition revoke/remove eligible resources and verify denial/readback; retain unresolved items and custody; unrelated cleanup may proceed.

**Retirement:** See owned retirement inventory; retain required evidence and access until safe disposition.

### FL-PT-G — Implement sole metadata authority, review, idempotency, grant, slot, audit, outbox and history

**Owner:** S2; implementer unassigned. **Stage/composition:** prototype; separate simulated private interfaces. **Consumers:** next dependent tasks and independent reviewer. **Requirements:** O2–O7 / C1/C2/C5; Q2–Q4/Q6.

**Dependencies:** FL-PT-E, FL-PT-A, FL-PT-C. **Activation:** All hard prerequisites accepted within matching operation, revision, environment and scope.

**Acceptance:** Positive: Current rights and independent approval produce an atomic scoped grant and audit/outbox. Forced-negative: Revocation committed first, stale proof or conflicting key denies; already granted work reconciles. **Evidence:** Producer: task implementer unassigned; independent reviewer unassigned. Future evidence path to be assigned; record tested revision, environment, actor, scope, actual result and cleanup receipt; no result yet.

**Cleanup before:** Custodian S2: inventory partial/current resources, identities, holds, scoped evidence and rollback; verify isolation and prerequisites. **During:** Custodian S2: restrict access, record redacted audit/evidence and preserve slot, stores, receipts, binding and scoped reconciliation access for uncertainty. **After:** Custodian S2: after safe disposition revoke/remove eligible resources and verify denial/readback; retain unresolved items and custody; unrelated cleanup may proceed.

**Retirement:** See owned retirement inventory; retain required evidence and access until safe disposition.

### FL-PT-D — Implement durable outbox scanner and authenticated IDs-only wakeup

**Owner:** S5; implementer unassigned. **Stage/composition:** prototype; separate simulated private interfaces. **Consumers:** next dependent tasks and independent reviewer. **Requirements:** O8 / C4; Q3/Q6/Q8.

**Dependencies:** FL-PT-G, FL-PT-C. **Activation:** All hard prerequisites accepted within matching operation, revision, environment and scope.

**Acceptance:** Positive: Dropped notification is rediscovered from the original outbox ID. Forced-negative: Duplicate, reorder, restart or poison preserves grant and slot; manual trigger cannot call Execution directly. **Evidence:** Producer: task implementer unassigned; independent reviewer unassigned. Future evidence path to be assigned; record tested revision, environment, actor, scope, actual result and cleanup receipt; no result yet.

**Cleanup before:** Custodian S5: inventory partial/current resources, identities, holds, scoped evidence and rollback; verify isolation and prerequisites. **During:** Custodian S5: restrict access, record redacted audit/evidence and preserve slot, stores, receipts, binding and scoped reconciliation access for uncertainty. **After:** Custodian S5: after safe disposition revoke/remove eligible resources and verify denial/readback; retain unresolved items and custody; unrelated cleanup may proceed.

**Retirement:** See owned retirement inventory; retain required evidence and access until safe disposition.

### FL-PT-X — Verify grant and artifact, target transaction and scoped receipt reconciliation

**Owner:** S3; implementer unassigned. **Stage/composition:** prototype; separate simulated private interfaces. **Consumers:** next dependent tasks and independent reviewer. **Requirements:** O4/O6/O8 / C2–C5; Q3–Q5/Q7.

**Dependencies:** FL-PT-G, FL-PT-D, FL-PT-A, FL-PT-C. **Activation:** All hard prerequisites accepted within matching operation, revision, environment and scope.

**Acceptance:** Positive: One allowed effect has a matching target receipt and one history projection. Forced-negative: Same-incarnation epoch rollover aborts old claim/SQL/receipt; lost reply quarantines until late receipt or safe absence and fresh authorization. **Evidence:** Producer: task implementer unassigned; independent reviewer unassigned. Future evidence path to be assigned; record tested revision, environment, actor, scope, actual result and cleanup receipt; no result yet.

**Cleanup before:** Custodian S3: inventory partial/current resources, identities, holds, scoped evidence and rollback; verify isolation and prerequisites. **During:** Custodian S3: restrict access, record redacted audit/evidence and preserve slot, stores, receipts, binding and scoped reconciliation access for uncertainty. **After:** Custodian S3: after safe disposition revoke/remove eligible resources and verify denial/readback; retain unresolved items and custody; unrelated cleanup may proceed.

**Retirement:** See owned retirement inventory; retain required evidence and access until safe disposition.

### FL-PT-R — Exercise independently fenced recovery and current authority with stage-appropriate fixtures

**Owner:** S6; implementer unassigned. **Stage/composition:** prototype; separate simulated private interfaces. **Consumers:** next dependent tasks and independent reviewer. **Requirements:** O9 / C6; Q7/Q10.

**Dependencies:** FL-PT-X, FL-PT-G. **Activation:** All hard prerequisites accepted within matching operation, revision, environment and scope.

**Acceptance:** Positive: Matching receipts reconcile and current authority plus fresh proof permit controlled reopen. Forced-negative: Revoked restored approval denies; prod grant winning before dev closure blocks dev change; closure winning denies stale proof. **Evidence:** Producer: task implementer unassigned; independent reviewer unassigned. Future evidence path to be assigned; record tested revision, environment, actor, scope, actual result and cleanup receipt; no result yet.

**Cleanup before:** Custodian S6: inventory partial/current resources, identities, holds, scoped evidence and rollback; verify isolation and prerequisites. **During:** Custodian S6: restrict access, record redacted audit/evidence and preserve slot, stores, receipts, binding and scoped reconciliation access for uncertainty. **After:** Custodian S6: after safe disposition revoke/remove eligible resources and verify denial/readback; retain unresolved items and custody; unrelated cleanup may proceed.

**Retirement:** See owned retirement inventory; retain required evidence and access until safe disposition.

### FL-PT-V — Review stage evidence and issue separate read/check, controlled-effect and release-eligibility verdicts

**Owner:** S2; implementer unassigned. **Stage/composition:** prototype; separate simulated private interfaces. **Consumers:** next dependent tasks and independent reviewer. **Requirements:** O1–O9 / C1–C6; Q1–Q10.

**Dependencies:** FL-PT-E, FL-PT-A, FL-PT-C, FL-PT-G, FL-PT-D, FL-PT-X, FL-PT-R. **Activation:** All hard prerequisites accepted within matching operation, revision, environment and scope.

**Acceptance:** Positive: Independent reviewer accepts only proven scoped cases. Forced-negative: Read/check alone cannot authorize effect or transfer; missing owner/evidence blocks applicable verdict. **Evidence:** Producer: task implementer unassigned; independent reviewer unassigned. Future evidence path to be assigned; record tested revision, environment, actor, scope, actual result and cleanup receipt; no result yet.

**Cleanup before:** Custodian S2: inventory partial/current resources, identities, holds, scoped evidence and rollback; verify isolation and prerequisites. **During:** Custodian S2: restrict access, record redacted audit/evidence and preserve slot, stores, receipts, binding and scoped reconciliation access for uncertainty. **After:** Custodian S2: after safe disposition revoke/remove eligible resources and verify denial/readback; retain unresolved items and custody; unrelated cleanup may proceed.

**Retirement:** See owned retirement inventory; retain required evidence and access until safe disposition.

### FL-PT-T — Retire partial or complete stage inventory after safe disposition

**Owner:** S6; implementer unassigned. **Stage/composition:** prototype; separate simulated private interfaces. **Consumers:** next dependent tasks and independent reviewer. **Requirements:** O9 / C5/C6; Q7/Q8/Q10.

**Dependencies:** FL-PT-B. **Activation:** Activate when B has started, including partial failure; B need not succeed and V/X are not prerequisites.

**Acceptance:** Positive: Revoke retired access, read back logical deletion and prove old caller denial. Forced-negative: Unknown effect retains slot, stores, receipt, binding and reconciliation access; unrelated cleanup continues. **Evidence:** Producer: task implementer unassigned; independent reviewer unassigned. Future evidence path to be assigned; record tested revision, environment, actor, scope, actual result and cleanup receipt; no result yet.

**Cleanup before:** Custodian S6: inventory partial/current resources, identities, holds, scoped evidence and rollback; verify isolation and prerequisites. **During:** Custodian S6: restrict access, record redacted audit/evidence and preserve slot, stores, receipts, binding and scoped reconciliation access for uncertainty. **After:** Custodian S6: after safe disposition revoke/remove eligible resources and verify denial/readback; retain unresolved items and custody; unrelated cleanup may proceed.

**Retirement:** See owned retirement inventory; retain required evidence and access until safe disposition.

### FL-MV-B — Bootstrap isolated environment, identity, state and binding inventory

**Owner:** S6; implementer unassigned. **Stage/composition:** mvp; isolated hosted S1–S3; S4/S5 embedded; S6 operator. **Consumers:** next dependent tasks and independent reviewer. **Requirements:** O1–O9 / C1–C6; Q8/Q9.

**Dependencies:** FL-PT-V. **Activation:** All hard prerequisites accepted within matching operation, revision, environment and scope.

**Acceptance:** Positive: Verify operator readback and scope using existing resources. Forced-negative: Wrong-scope operator is denied; no Worker is required. **Evidence:** Producer: task implementer unassigned; independent reviewer unassigned. Future evidence path to be assigned; record tested revision, environment, actor, scope, actual result and cleanup receipt; no result yet.

**Cleanup before:** Custodian S6: inventory partial/current resources, identities, holds, scoped evidence and rollback; verify isolation and prerequisites. **During:** Custodian S6: restrict access, record redacted audit/evidence and preserve slot, stores, receipts, binding and scoped reconciliation access for uncertainty. **After:** Custodian S6: after safe disposition revoke/remove eligible resources and verify denial/readback; retain unresolved items and custody; unrelated cleanup may proceed.

**Retirement:** See owned retirement inventory; retain required evidence and access until safe disposition.

### FL-MV-E — Implement scoped Edge identity and C1 routing with endpoint oracle or explicit parity deferral

**Owner:** S1; implementer unassigned. **Stage/composition:** mvp; isolated hosted S1–S3; S4/S5 embedded; S6 operator. **Consumers:** next dependent tasks and independent reviewer. **Requirements:** O1–O8 / C1; Q1/Q2/Q9.

**Dependencies:** FL-MV-B. **Activation:** All hard prerequisites accepted within matching operation, revision, environment and scope.

**Acceptance:** Positive: Valid scoped caller and replay with current authorization succeed. Forced-negative: Expired, spoofed or foreign caller is denied without existence leak. **Evidence:** Producer: task implementer unassigned; independent reviewer unassigned. Future evidence path to be assigned; record tested revision, environment, actor, scope, actual result and cleanup receipt; no result yet.

**Cleanup before:** Custodian S1: inventory partial/current resources, identities, holds, scoped evidence and rollback; verify isolation and prerequisites. **During:** Custodian S1: restrict access, record redacted audit/evidence and preserve slot, stores, receipts, binding and scoped reconciliation access for uncertainty. **After:** Custodian S1: after safe disposition revoke/remove eligible resources and verify denial/readback; retain unresolved items and custody; unrelated cleanup may proceed.

**Retirement:** See owned retirement inventory; retain required evidence and access until safe disposition.

### FL-MV-A — Implement project-scoped immutable artifact publication, retrieval and safe collection

**Owner:** S4; implementer unassigned. **Stage/composition:** mvp; isolated hosted S1–S3; S4/S5 embedded; S6 operator. **Consumers:** next dependent tasks and independent reviewer. **Requirements:** O2/O3/O8 / C3; Q4/Q6/Q8.

**Dependencies:** FL-MV-B. **Activation:** All hard prerequisites accepted within matching operation, revision, environment and scope.

**Acceptance:** Positive: Verified digest and scoped immutable readback succeed. Forced-negative: Wrong scope, corrupt or missing bytes are denied; hosted lost-put and concurrent pin/GC race remain safe. **Evidence:** Producer: task implementer unassigned; independent reviewer unassigned. Future evidence path to be assigned; record tested revision, environment, actor, scope, actual result and cleanup receipt; no result yet.

**Cleanup before:** Custodian S4: inventory partial/current resources, identities, holds, scoped evidence and rollback; verify isolation and prerequisites. **During:** Custodian S4: restrict access, record redacted audit/evidence and preserve slot, stores, receipts, binding and scoped reconciliation access for uncertainty. **After:** Custodian S4: after safe disposition revoke/remove eligible resources and verify denial/readback; retain unresolved items and custody; unrelated cleanup may proceed.

**Retirement:** See owned retirement inventory; retain required evidence and access until safe disposition.

### FL-MV-C — Establish canonical target catalog, fixed binding and authoritative epoch acquisition

**Owner:** S3; implementer unassigned. **Stage/composition:** mvp; isolated hosted S1–S3; S4/S5 embedded; S6 operator. **Consumers:** next dependent tasks and independent reviewer. **Requirements:** O4/O6/O8 / C2/C3; Q3/Q4/Q5.

**Dependencies:** FL-MV-B. **Activation:** All hard prerequisites accepted within matching operation, revision, environment and scope.

**Acceptance:** Positive: Read/check verifies live binding, catalog and epoch ordered with rollover. Forced-negative: Wrong binding or stale epoch is denied before grant. **Evidence:** Producer: task implementer unassigned; independent reviewer unassigned. Future evidence path to be assigned; record tested revision, environment, actor, scope, actual result and cleanup receipt; no result yet.

**Cleanup before:** Custodian S3: inventory partial/current resources, identities, holds, scoped evidence and rollback; verify isolation and prerequisites. **During:** Custodian S3: restrict access, record redacted audit/evidence and preserve slot, stores, receipts, binding and scoped reconciliation access for uncertainty. **After:** Custodian S3: after safe disposition revoke/remove eligible resources and verify denial/readback; retain unresolved items and custody; unrelated cleanup may proceed.

**Retirement:** See owned retirement inventory; retain required evidence and access until safe disposition.

### FL-MV-G — Implement sole metadata authority, review, idempotency, grant, slot, audit, outbox and history

**Owner:** S2; implementer unassigned. **Stage/composition:** mvp; isolated hosted S1–S3; S4/S5 embedded; S6 operator. **Consumers:** next dependent tasks and independent reviewer. **Requirements:** O2–O7 / C1/C2/C5; Q2–Q4/Q6.

**Dependencies:** FL-MV-E, FL-MV-A, FL-MV-C. **Activation:** All hard prerequisites accepted within matching operation, revision, environment and scope.

**Acceptance:** Positive: Current rights and independent approval produce an atomic scoped grant and audit/outbox. Forced-negative: Revocation committed first, stale proof or conflicting key denies; already granted work reconciles. **Evidence:** Producer: task implementer unassigned; independent reviewer unassigned. Future evidence path to be assigned; record tested revision, environment, actor, scope, actual result and cleanup receipt; no result yet.

**Cleanup before:** Custodian S2: inventory partial/current resources, identities, holds, scoped evidence and rollback; verify isolation and prerequisites. **During:** Custodian S2: restrict access, record redacted audit/evidence and preserve slot, stores, receipts, binding and scoped reconciliation access for uncertainty. **After:** Custodian S2: after safe disposition revoke/remove eligible resources and verify denial/readback; retain unresolved items and custody; unrelated cleanup may proceed.

**Retirement:** See owned retirement inventory; retain required evidence and access until safe disposition.

### FL-MV-D — Implement durable outbox scanner and authenticated IDs-only wakeup

**Owner:** S5; implementer unassigned. **Stage/composition:** mvp; isolated hosted S1–S3; S4/S5 embedded; S6 operator. **Consumers:** next dependent tasks and independent reviewer. **Requirements:** O8 / C4; Q3/Q6/Q8.

**Dependencies:** FL-MV-G, FL-MV-C. **Activation:** All hard prerequisites accepted within matching operation, revision, environment and scope.

**Acceptance:** Positive: Dropped notification is rediscovered from the original outbox ID. Forced-negative: Duplicate, reorder, restart or poison preserves grant and slot; manual trigger cannot call Execution directly. **Evidence:** Producer: task implementer unassigned; independent reviewer unassigned. Future evidence path to be assigned; record tested revision, environment, actor, scope, actual result and cleanup receipt; no result yet.

**Cleanup before:** Custodian S5: inventory partial/current resources, identities, holds, scoped evidence and rollback; verify isolation and prerequisites. **During:** Custodian S5: restrict access, record redacted audit/evidence and preserve slot, stores, receipts, binding and scoped reconciliation access for uncertainty. **After:** Custodian S5: after safe disposition revoke/remove eligible resources and verify denial/readback; retain unresolved items and custody; unrelated cleanup may proceed.

**Retirement:** See owned retirement inventory; retain required evidence and access until safe disposition.

### FL-MV-X — Verify grant and artifact, target transaction and scoped receipt reconciliation

**Owner:** S3; implementer unassigned. **Stage/composition:** mvp; isolated hosted S1–S3; S4/S5 embedded; S6 operator. **Consumers:** next dependent tasks and independent reviewer. **Requirements:** O4/O6/O8 / C2–C5; Q3–Q5/Q7.

**Dependencies:** FL-MV-G, FL-MV-D, FL-MV-A, FL-MV-C. **Activation:** After read/check qualification, controlled synthetic disposable effect only; no production eligibility implied.

**Acceptance:** Positive: One allowed effect has a matching target receipt and one history projection. Forced-negative: Same-incarnation epoch rollover aborts old claim/SQL/receipt; lost reply quarantines until late receipt or safe absence and fresh authorization. **Evidence:** Producer: task implementer unassigned; independent reviewer unassigned. Future evidence path to be assigned; record tested revision, environment, actor, scope, actual result and cleanup receipt; no result yet.

**Cleanup before:** Custodian S3: inventory partial/current resources, identities, holds, scoped evidence and rollback; verify isolation and prerequisites. **During:** Custodian S3: restrict access, record redacted audit/evidence and preserve slot, stores, receipts, binding and scoped reconciliation access for uncertainty. **After:** Custodian S3: after safe disposition revoke/remove eligible resources and verify denial/readback; retain unresolved items and custody; unrelated cleanup may proceed.

**Retirement:** See owned retirement inventory; retain required evidence and access until safe disposition.

### FL-MV-R — Exercise independently fenced recovery and current authority with stage-appropriate fixtures

**Owner:** S6; implementer unassigned. **Stage/composition:** mvp; isolated hosted S1–S3; S4/S5 embedded; S6 operator. **Consumers:** next dependent tasks and independent reviewer. **Requirements:** O9 / C6; Q7/Q10.

**Dependencies:** FL-MV-X, FL-MV-G. **Activation:** All hard prerequisites accepted within matching operation, revision, environment and scope.

**Acceptance:** Positive: Matching receipts reconcile and current authority plus fresh proof permit controlled reopen. Forced-negative: Revoked restored approval denies; prod grant winning before dev closure blocks dev change; closure winning denies stale proof. **Evidence:** Producer: task implementer unassigned; independent reviewer unassigned. Future evidence path to be assigned; record tested revision, environment, actor, scope, actual result and cleanup receipt; no result yet.

**Cleanup before:** Custodian S6: inventory partial/current resources, identities, holds, scoped evidence and rollback; verify isolation and prerequisites. **During:** Custodian S6: restrict access, record redacted audit/evidence and preserve slot, stores, receipts, binding and scoped reconciliation access for uncertainty. **After:** Custodian S6: after safe disposition revoke/remove eligible resources and verify denial/readback; retain unresolved items and custody; unrelated cleanup may proceed.

**Retirement:** See owned retirement inventory; retain required evidence and access until safe disposition.

### FL-MV-V — Review stage evidence and issue separate read/check, controlled-effect and release-eligibility verdicts

**Owner:** S2; implementer unassigned. **Stage/composition:** mvp; isolated hosted S1–S3; S4/S5 embedded; S6 operator. **Consumers:** next dependent tasks and independent reviewer. **Requirements:** O1–O9 / C1–C6; Q1–Q10.

**Dependencies:** FL-MV-E, FL-MV-A, FL-MV-C, FL-MV-G, FL-MV-D, FL-MV-X, FL-MV-R. **Activation:** All hard prerequisites accepted within matching operation, revision, environment and scope.

**Acceptance:** Positive: Independent reviewer accepts only proven scoped cases. Forced-negative: Read/check alone cannot authorize effect or transfer; missing owner/evidence blocks applicable verdict. **Evidence:** Producer: task implementer unassigned; independent reviewer unassigned. Future evidence path to be assigned; record tested revision, environment, actor, scope, actual result and cleanup receipt; no result yet.

**Cleanup before:** Custodian S2: inventory partial/current resources, identities, holds, scoped evidence and rollback; verify isolation and prerequisites. **During:** Custodian S2: restrict access, record redacted audit/evidence and preserve slot, stores, receipts, binding and scoped reconciliation access for uncertainty. **After:** Custodian S2: after safe disposition revoke/remove eligible resources and verify denial/readback; retain unresolved items and custody; unrelated cleanup may proceed.

**Retirement:** See owned retirement inventory; retain required evidence and access until safe disposition.

### FL-MV-T — Retire partial or complete stage inventory after safe disposition

**Owner:** S6; implementer unassigned. **Stage/composition:** mvp; isolated hosted S1–S3; S4/S5 embedded; S6 operator. **Consumers:** next dependent tasks and independent reviewer. **Requirements:** O9 / C5/C6; Q7/Q8/Q10.

**Dependencies:** FL-MV-B. **Activation:** Activate when B has started, including partial failure; B need not succeed and V/X are not prerequisites.

**Acceptance:** Positive: Revoke retired access, read back logical deletion and prove old caller denial. Forced-negative: Unknown effect retains slot, stores, receipt, binding and reconciliation access; unrelated cleanup continues. **Evidence:** Producer: task implementer unassigned; independent reviewer unassigned. Future evidence path to be assigned; record tested revision, environment, actor, scope, actual result and cleanup receipt; no result yet.

**Cleanup before:** Custodian S6: inventory partial/current resources, identities, holds, scoped evidence and rollback; verify isolation and prerequisites. **During:** Custodian S6: restrict access, record redacted audit/evidence and preserve slot, stores, receipts, binding and scoped reconciliation access for uncertainty. **After:** Custodian S6: after safe disposition revoke/remove eligible resources and verify denial/readback; retain unresolved items and custody; unrelated cleanup may proceed.

**Retirement:** See owned retirement inventory; retain required evidence and access until safe disposition.

### FL-PR-B — Bootstrap isolated environment, identity, state and binding inventory

**Owner:** S6; implementer unassigned. **Stage/composition:** production; separate S1–S3; S4/S5 embedded; S6 separately authorized operator. **Consumers:** next dependent tasks and independent reviewer. **Requirements:** O1–O9 / C1–C6; Q8/Q9.

**Dependencies:** FL-MV-V. **Activation:** All hard prerequisites accepted within matching operation, revision, environment and scope.

**Acceptance:** Positive: Verify operator readback and scope using existing resources. Forced-negative: Wrong-scope operator is denied; no Worker is required. **Evidence:** Producer: task implementer unassigned; independent reviewer unassigned. Future evidence path to be assigned; record tested revision, environment, actor, scope, actual result and cleanup receipt; no result yet.

**Cleanup before:** Custodian S6: inventory partial/current resources, identities, holds, scoped evidence and rollback; verify isolation and prerequisites. **During:** Custodian S6: restrict access, record redacted audit/evidence and preserve slot, stores, receipts, binding and scoped reconciliation access for uncertainty. **After:** Custodian S6: after safe disposition revoke/remove eligible resources and verify denial/readback; retain unresolved items and custody; unrelated cleanup may proceed.

**Retirement:** See owned retirement inventory; retain required evidence and access until safe disposition.

### FL-PR-E — Implement scoped Edge identity and C1 routing with endpoint oracle or explicit parity deferral

**Owner:** S1; implementer unassigned. **Stage/composition:** production; separate S1–S3; S4/S5 embedded; S6 separately authorized operator. **Consumers:** next dependent tasks and independent reviewer. **Requirements:** O1–O8 / C1; Q1/Q2/Q9.

**Dependencies:** FL-PR-B. **Activation:** All hard prerequisites accepted within matching operation, revision, environment and scope.

**Acceptance:** Positive: Valid scoped caller and replay with current authorization succeed. Forced-negative: Expired, spoofed or foreign caller is denied without existence leak. **Evidence:** Producer: task implementer unassigned; independent reviewer unassigned. Future evidence path to be assigned; record tested revision, environment, actor, scope, actual result and cleanup receipt; no result yet.

**Cleanup before:** Custodian S1: inventory partial/current resources, identities, holds, scoped evidence and rollback; verify isolation and prerequisites. **During:** Custodian S1: restrict access, record redacted audit/evidence and preserve slot, stores, receipts, binding and scoped reconciliation access for uncertainty. **After:** Custodian S1: after safe disposition revoke/remove eligible resources and verify denial/readback; retain unresolved items and custody; unrelated cleanup may proceed.

**Retirement:** See owned retirement inventory; retain required evidence and access until safe disposition.

### FL-PR-A — Implement project-scoped immutable artifact publication, retrieval and safe collection

**Owner:** S4; implementer unassigned. **Stage/composition:** production; separate S1–S3; S4/S5 embedded; S6 separately authorized operator. **Consumers:** next dependent tasks and independent reviewer. **Requirements:** O2/O3/O8 / C3; Q4/Q6/Q8.

**Dependencies:** FL-PR-B. **Activation:** All hard prerequisites accepted within matching operation, revision, environment and scope.

**Acceptance:** Positive: Verified digest and scoped immutable readback succeed. Forced-negative: Wrong scope, corrupt or missing bytes are denied; hosted lost-put and concurrent pin/GC race remain safe. **Evidence:** Producer: task implementer unassigned; independent reviewer unassigned. Future evidence path to be assigned; record tested revision, environment, actor, scope, actual result and cleanup receipt; no result yet.

**Cleanup before:** Custodian S4: inventory partial/current resources, identities, holds, scoped evidence and rollback; verify isolation and prerequisites. **During:** Custodian S4: restrict access, record redacted audit/evidence and preserve slot, stores, receipts, binding and scoped reconciliation access for uncertainty. **After:** Custodian S4: after safe disposition revoke/remove eligible resources and verify denial/readback; retain unresolved items and custody; unrelated cleanup may proceed.

**Retirement:** See owned retirement inventory; retain required evidence and access until safe disposition.

### FL-PR-C — Establish canonical target catalog, fixed binding and authoritative epoch acquisition

**Owner:** S3; implementer unassigned. **Stage/composition:** production; separate S1–S3; S4/S5 embedded; S6 separately authorized operator. **Consumers:** next dependent tasks and independent reviewer. **Requirements:** O4/O6/O8 / C2/C3; Q3/Q4/Q5.

**Dependencies:** FL-PR-B. **Activation:** All hard prerequisites accepted within matching operation, revision, environment and scope.

**Acceptance:** Positive: Read/check verifies live binding, catalog and epoch ordered with rollover. Forced-negative: Wrong binding or stale epoch is denied before grant. **Evidence:** Producer: task implementer unassigned; independent reviewer unassigned. Future evidence path to be assigned; record tested revision, environment, actor, scope, actual result and cleanup receipt; no result yet.

**Cleanup before:** Custodian S3: inventory partial/current resources, identities, holds, scoped evidence and rollback; verify isolation and prerequisites. **During:** Custodian S3: restrict access, record redacted audit/evidence and preserve slot, stores, receipts, binding and scoped reconciliation access for uncertainty. **After:** Custodian S3: after safe disposition revoke/remove eligible resources and verify denial/readback; retain unresolved items and custody; unrelated cleanup may proceed.

**Retirement:** See owned retirement inventory; retain required evidence and access until safe disposition.

### FL-PR-G — Implement sole metadata authority, review, idempotency, grant, slot, audit, outbox and history

**Owner:** S2; implementer unassigned. **Stage/composition:** production; separate S1–S3; S4/S5 embedded; S6 separately authorized operator. **Consumers:** next dependent tasks and independent reviewer. **Requirements:** O2–O7 / C1/C2/C5; Q2–Q4/Q6.

**Dependencies:** FL-PR-E, FL-PR-A, FL-PR-C. **Activation:** All hard prerequisites accepted within matching operation, revision, environment and scope.

**Acceptance:** Positive: Current rights and independent approval produce an atomic scoped grant and audit/outbox. Forced-negative: Revocation committed first, stale proof or conflicting key denies; already granted work reconciles. **Evidence:** Producer: task implementer unassigned; independent reviewer unassigned. Future evidence path to be assigned; record tested revision, environment, actor, scope, actual result and cleanup receipt; no result yet.

**Cleanup before:** Custodian S2: inventory partial/current resources, identities, holds, scoped evidence and rollback; verify isolation and prerequisites. **During:** Custodian S2: restrict access, record redacted audit/evidence and preserve slot, stores, receipts, binding and scoped reconciliation access for uncertainty. **After:** Custodian S2: after safe disposition revoke/remove eligible resources and verify denial/readback; retain unresolved items and custody; unrelated cleanup may proceed.

**Retirement:** See owned retirement inventory; retain required evidence and access until safe disposition.

### FL-PR-D — Implement durable outbox scanner and authenticated IDs-only wakeup

**Owner:** S5; implementer unassigned. **Stage/composition:** production; separate S1–S3; S4/S5 embedded; S6 separately authorized operator. **Consumers:** next dependent tasks and independent reviewer. **Requirements:** O8 / C4; Q3/Q6/Q8.

**Dependencies:** FL-PR-G, FL-PR-C. **Activation:** All hard prerequisites accepted within matching operation, revision, environment and scope.

**Acceptance:** Positive: Dropped notification is rediscovered from the original outbox ID. Forced-negative: Duplicate, reorder, restart or poison preserves grant and slot; manual trigger cannot call Execution directly. **Evidence:** Producer: task implementer unassigned; independent reviewer unassigned. Future evidence path to be assigned; record tested revision, environment, actor, scope, actual result and cleanup receipt; no result yet.

**Cleanup before:** Custodian S5: inventory partial/current resources, identities, holds, scoped evidence and rollback; verify isolation and prerequisites. **During:** Custodian S5: restrict access, record redacted audit/evidence and preserve slot, stores, receipts, binding and scoped reconciliation access for uncertainty. **After:** Custodian S5: after safe disposition revoke/remove eligible resources and verify denial/readback; retain unresolved items and custody; unrelated cleanup may proceed.

**Retirement:** See owned retirement inventory; retain required evidence and access until safe disposition.

### FL-PR-X — Verify grant and artifact, target transaction and scoped receipt reconciliation

**Owner:** S3; implementer unassigned. **Stage/composition:** production; separate S1–S3; S4/S5 embedded; S6 separately authorized operator. **Consumers:** next dependent tasks and independent reviewer. **Requirements:** O4/O6/O8 / C2–C5; Q3–Q5/Q7.

**Dependencies:** FL-PR-G, FL-PR-D, FL-PR-A, FL-PR-C, FL-PR-F. **Activation:** Live effect only after independently accepted PR-F fence and transfer receipts; read/check does not satisfy effect gate.

**Acceptance:** Positive: One allowed effect has a matching target receipt and one history projection. Forced-negative: Same-incarnation epoch rollover aborts old claim/SQL/receipt; lost reply quarantines until late receipt or safe absence and fresh authorization. **Evidence:** Producer: task implementer unassigned; independent reviewer unassigned. Future evidence path to be assigned; record tested revision, environment, actor, scope, actual result and cleanup receipt; no result yet.

**Cleanup before:** Custodian S3: inventory partial/current resources, identities, holds, scoped evidence and rollback; verify isolation and prerequisites. **During:** Custodian S3: restrict access, record redacted audit/evidence and preserve slot, stores, receipts, binding and scoped reconciliation access for uncertainty. **After:** Custodian S3: after safe disposition revoke/remove eligible resources and verify denial/readback; retain unresolved items and custody; unrelated cleanup may proceed.

**Retirement:** See owned retirement inventory; retain required evidence and access until safe disposition.

### FL-PR-R — Exercise independently fenced recovery and current authority with stage-appropriate fixtures

**Owner:** S6; implementer unassigned. **Stage/composition:** production; separate S1–S3; S4/S5 embedded; S6 separately authorized operator. **Consumers:** next dependent tasks and independent reviewer. **Requirements:** O9 / C6; Q7/Q10.

**Dependencies:** FL-PR-X, FL-PR-G. **Activation:** All hard prerequisites accepted within matching operation, revision, environment and scope.

**Acceptance:** Positive: Matching receipts reconcile and current authority plus fresh proof permit controlled reopen. Forced-negative: Revoked restored approval denies; prod grant winning before dev closure blocks dev change; closure winning denies stale proof. **Evidence:** Producer: task implementer unassigned; independent reviewer unassigned. Future evidence path to be assigned; record tested revision, environment, actor, scope, actual result and cleanup receipt; no result yet.

**Cleanup before:** Custodian S6: inventory partial/current resources, identities, holds, scoped evidence and rollback; verify isolation and prerequisites. **During:** Custodian S6: restrict access, record redacted audit/evidence and preserve slot, stores, receipts, binding and scoped reconciliation access for uncertainty. **After:** Custodian S6: after safe disposition revoke/remove eligible resources and verify denial/readback; retain unresolved items and custody; unrelated cleanup may proceed.

**Retirement:** See owned retirement inventory; retain required evidence and access until safe disposition.

### FL-PR-V — Review stage evidence and issue separate read/check, controlled-effect and release-eligibility verdicts

**Owner:** S2; implementer unassigned. **Stage/composition:** production; separate S1–S3; S4/S5 embedded; S6 separately authorized operator. **Consumers:** next dependent tasks and independent reviewer. **Requirements:** O1–O9 / C1–C6; Q1–Q10.

**Dependencies:** FL-PR-E, FL-PR-A, FL-PR-C, FL-PR-G, FL-PR-D, FL-PR-X, FL-PR-R. **Activation:** All hard prerequisites accepted within matching operation, revision, environment and scope.

**Acceptance:** Positive: Independent reviewer accepts only proven scoped cases. Forced-negative: Read/check alone cannot authorize effect or transfer; missing owner/evidence blocks applicable verdict. **Evidence:** Producer: task implementer unassigned; independent reviewer unassigned. Future evidence path to be assigned; record tested revision, environment, actor, scope, actual result and cleanup receipt; no result yet.

**Cleanup before:** Custodian S2: inventory partial/current resources, identities, holds, scoped evidence and rollback; verify isolation and prerequisites. **During:** Custodian S2: restrict access, record redacted audit/evidence and preserve slot, stores, receipts, binding and scoped reconciliation access for uncertainty. **After:** Custodian S2: after safe disposition revoke/remove eligible resources and verify denial/readback; retain unresolved items and custody; unrelated cleanup may proceed.

**Retirement:** See owned retirement inventory; retain required evidence and access until safe disposition.

### FL-PR-T — Retire partial or complete stage inventory after safe disposition

**Owner:** S6; implementer unassigned. **Stage/composition:** production; separate S1–S3; S4/S5 embedded; S6 separately authorized operator. **Consumers:** next dependent tasks and independent reviewer. **Requirements:** O9 / C5/C6; Q7/Q8/Q10.

**Dependencies:** FL-PR-B. **Activation:** Activate when B has started, including partial failure; B need not succeed and V/X are not prerequisites.

**Acceptance:** Positive: Revoke retired access, read back logical deletion and prove old caller denial. Forced-negative: Unknown effect retains slot, stores, receipt, binding and reconciliation access; unrelated cleanup continues. **Evidence:** Producer: task implementer unassigned; independent reviewer unassigned. Future evidence path to be assigned; record tested revision, environment, actor, scope, actual result and cleanup receipt; no result yet.

**Cleanup before:** Custodian S6: inventory partial/current resources, identities, holds, scoped evidence and rollback; verify isolation and prerequisites. **During:** Custodian S6: restrict access, record redacted audit/evidence and preserve slot, stores, receipts, binding and scoped reconciliation access for uncertainty. **After:** Custodian S6: after safe disposition revoke/remove eligible resources and verify denial/readback; retain unresolved items and custody; unrelated cleanup may proceed.

**Retirement:** See owned retirement inventory; retain required evidence and access until safe disposition.

### FL-PR-H — Establish production readiness and independent emergency containment before transfer

**Owner:** S6; implementer unassigned. **Stage/composition:** production; separate S1–S3; S4/S5 embedded; S6 separately authorized operator. **Consumers:** next dependent tasks and independent reviewer. **Requirements:** O1–O9 / C1–C6; Q2–Q10.

**Dependencies:** FL-PR-E, FL-PR-A, FL-PR-C, FL-PR-G, FL-PR-D, FL-MV-V, FL-MV-R. **Activation:** All hard prerequisites accepted within matching operation, revision, environment and scope.

**Acceptance:** Positive: Matching MVP effect and recovery evidence, current rights, bindings and executable rollback are independently accepted. Forced-negative: Missing scope, owner, evidence or containment keeps intake closed. **Evidence:** Producer: task implementer unassigned; independent reviewer unassigned. Future evidence path to be assigned; record tested revision, environment, actor, scope, actual result and cleanup receipt; no result yet.

**Cleanup before:** Custodian S6: inventory partial/current resources, identities, holds, scoped evidence and rollback; verify isolation and prerequisites. **During:** Custodian S6: restrict access, record redacted audit/evidence and preserve slot, stores, receipts, binding and scoped reconciliation access for uncertainty. **After:** Custodian S6: after safe disposition revoke/remove eligible resources and verify denial/readback; retain unresolved items and custody; unrelated cleanup may proceed.

**Retirement:** See owned retirement inventory; retain required evidence and access until safe disposition.

### FL-PR-F — Fence incumbent metadata and target writers, reconcile grants and transfer ownership

**Owner:** S6; implementer unassigned. **Stage/composition:** production; separate S1–S3; S4/S5 embedded; S6 separately authorized operator. **Consumers:** next dependent tasks and independent reviewer. **Requirements:** O6/O8/O9 / C2/C5/C6; Q3/Q4/Q7/Q9.

**Dependencies:** FL-PR-H. **Activation:** All hard prerequisites accepted within matching operation, revision, environment and scope.

**Acceptance:** Positive: Independent fence receipts and safe disposition precede verified successor identity and epoch. Forced-negative: Unverified fence or in-flight grant prevents transfer and live effects. **Evidence:** Producer: task implementer unassigned; independent reviewer unassigned. Future evidence path to be assigned; record tested revision, environment, actor, scope, actual result and cleanup receipt; no result yet.

**Cleanup before:** Custodian S6: inventory partial/current resources, identities, holds, scoped evidence and rollback; verify isolation and prerequisites. **During:** Custodian S6: restrict access, record redacted audit/evidence and preserve slot, stores, receipts, binding and scoped reconciliation access for uncertainty. **After:** Custodian S6: after safe disposition revoke/remove eligible resources and verify denial/readback; retain unresolved items and custody; unrelated cleanup may proceed.

**Retirement:** See owned retirement inventory; retain required evidence and access until safe disposition.

### FL-PR-TI — Retire incumbent only after transfer and accepted bounded operation

**Owner:** S6; implementer unassigned. **Stage/composition:** production; separate S1–S3; S4/S5 embedded; S6 separately authorized operator. **Consumers:** next dependent tasks and independent reviewer. **Requirements:** O8/O9 / C5/C6; Q7/Q8/Q9.

**Dependencies:** FL-PR-F, FL-PR-X, FL-PR-V. **Activation:** Success-only: F, bounded X and V accepted; safe disposition and independent denial required.

**Acceptance:** Positive: Independent old-writer denial and successor sole ownership with retained evidence. Forced-negative: Unresolved effect or missing transfer receipt blocks retirement. **Evidence:** Producer: task implementer unassigned; independent reviewer unassigned. Future evidence path to be assigned; record tested revision, environment, actor, scope, actual result and cleanup receipt; no result yet.

**Cleanup before:** Custodian S6: inventory partial/current resources, identities, holds, scoped evidence and rollback; verify isolation and prerequisites. **During:** Custodian S6: restrict access, record redacted audit/evidence and preserve slot, stores, receipts, binding and scoped reconciliation access for uncertainty. **After:** Custodian S6: after safe disposition revoke/remove eligible resources and verify denial/readback; retain unresolved items and custody; unrelated cleanup may proceed.

**Retirement:** See owned retirement inventory; retain required evidence and access until safe disposition.

### FL-PR-RB — Contain failed transfer or authorized reversal and reconcile before reopening a writer

**Owner:** S6; implementer unassigned. **Stage/composition:** production; separate S1–S3; S4/S5 embedded; S6 separately authorized operator. **Consumers:** next dependent tasks and independent reviewer. **Requirements:** O8/O9 / C5/C6; Q3/Q7/Q9.

**Dependencies:** FL-PR-F. **Activation:** Activate when F has started and transfer fails/is incomplete, post-transfer fault occurs, or authorized reversal is requested; F/X/V need not succeed.

**Acceptance:** Positive: Independently re-fence, resolve effects and freshly authorize verified sole owner. Forced-negative: Unresolved grant or uncertain ownership keeps writes closed; old binary does not undo SQL. **Evidence:** Producer: task implementer unassigned; independent reviewer unassigned. Future evidence path to be assigned; record tested revision, environment, actor, scope, actual result and cleanup receipt; no result yet.

**Cleanup before:** Custodian S6: inventory partial/current resources, identities, holds, scoped evidence and rollback; verify isolation and prerequisites. **During:** Custodian S6: restrict access, record redacted audit/evidence and preserve slot, stores, receipts, binding and scoped reconciliation access for uncertainty. **After:** Custodian S6: after safe disposition revoke/remove eligible resources and verify denial/readback; retain unresolved items and custody; unrelated cleanup may proceed.

**Retirement:** See owned retirement inventory; retain required evidence and access until safe disposition.

## Role-stage coverage

| Role | PoC | Prototype | MVP | Production |
| --- | --- | --- | --- | --- |
| S1 | FL-P0-E | FL-PT-E | FL-MV-E | FL-PR-E |
| S2 | FL-P0-G, FL-P0-V | FL-PT-G, FL-PT-V | FL-MV-G, FL-MV-V | FL-PR-G, FL-PR-V |
| S3 | FL-P0-C, FL-P0-X | FL-PT-C, FL-PT-X | FL-MV-C, FL-MV-X | FL-PR-C, FL-PR-X |
| S4 | FL-P0-A | FL-PT-A | FL-MV-A | FL-PR-A |
| S5 | FL-P0-D | FL-PT-D | FL-MV-D | FL-PR-D |
| S6 | FL-P0-B, FL-P0-R, FL-P0-T | FL-PT-B, FL-PT-R, FL-PT-T | FL-MV-B, FL-MV-R, FL-MV-T | FL-PR-B, FL-PR-R, FL-PR-T, FL-PR-H, FL-PR-F, FL-PR-TI, FL-PR-RB |

## Production transfer and conditional failure

FL-PR-H requires independently executable containment before FL-PR-F begins. FL-PR-F closes intake and independently fences metadata and target writers, verifies both receipts, retains controlled reconciliation access and resolves all previously granted work before verifying successor identity and epoch. FL-PR-X cannot perform a live effect before accepted FL-PR-F. FL-PR-TI is success-only. FL-PR-RB can start when FL-PR-F starts and is triggered by failed/incomplete transfer, post-transfer fault or authorized reversal; it does not wait for transfer, effect or verdict success. Reopening any fenced incumbent needs fresh authorization and independent proof of sole ownership; old code cannot undo committed SQL. If safety is uncertain, remain closed.

Each FL-*-T activates once the corresponding bootstrap has started, including partial construction or failure. Its B dependency denotes *started*, not successful completion. Inventory actual partial resources and perform unrelated cleanup while preserving slot, stores, binding, receipts and reconciliation access for each unresolved attempt. A matching receipt, proved abort, or completed independent fence plus fresh authoritative absence permits safe disposition; cleanup never authorizes a retry.

## Owned retirement records

| Custodian | Temporary mechanism, replacement and independent retirement receipt |
| --- | --- |
| S1/S2/S6 | Fixture identities, stores and routes: successor private path and scoped identity; retire after safe disposition, verify old-principal denial and inventory. |
| S4 | Inline bytes, object copies and orphans: retain inline if qualified; if superseded verify scoped digest/reference and recheck publication, pins, holds and recovery before logical deletion and retained-copy inventory. |
| S5 | Manual scanner trigger and delivery path: qualify successor rediscovery of missed IDs, drain/reconcile pending work and verify no direct dispatch bypass. |
| S3/S6 | Shims, hooks, targets and bindings: transfer test vectors, not authority; retain quarantine resources/access until safe disposition, then prove old-binding denial and hook removal. |
| S6/evidence custodian | Exports, diagnostics, backups, state and incumbent: record holds and custody; independently verify fence, resolved grants, successor sole ownership, old-writer denial and logical removal. Physical erasure and provider retention remain unproven. |

Every stage T task owns these records within its inventory; PR-TI owns successful incumbent retirement and PR-RB owns failure rollback. No provider intervention, quota exception or Support action is a prerequisite. Deploy readers before writers, drain incompatible epochs and shadow only pure computation. See [lifecycle](../phase5/lifecycle.md) and [permissions](../phase5/permissions.md).

## Coverage and review gate

E covers O1–O8/C1; A O2/O3/O8/C3; C O4/O6/O8/C2/C3; G O2–O7/C1/C2/C5; D O8/C4; X O4/O6/O8/C2–C5; R and T O9/C5/C6. Q1–Q10 and per-stage scoped evidence are in the records. Each track advances working, observed, refined, assured, secured, tuned and extended while enforcing minimum security at first effect. A fresh independent reviewer must assess the exact candidate revision, graph and failure/cleanup paths before roadmap derivation; no verdict has been recorded.
