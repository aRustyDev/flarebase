# Bootstrap, evidence and decisions

[Overview](index.md) · [Seams](seams.md) · [Diagrams](architecture.md)

## Evidence scope

| Evidence | Supports | Does not establish |
| --- | --- | --- |
| Repository baseline `7807cada4303fd769fe4e32846eeb30e45dec861` | Empty application baseline with license and ignore file. | Runtime or deployed behavior. |
| [Bytebase release 3.24.1](https://github.com/bytebase/bytebase/releases/tag/3.24.1), revision `c492a5468ac9aedb8688b8aa43e055d8e8bcedf0` | A public upstream version to investigate. | Detailed route semantics or Flarebase compatibility. |
| [D1 Worker API](https://developers.cloudflare.com/d1/worker-api/d1-database/) (consulted 2026-12-09) | Binding API and documented batch/session behavior to assess. | This design's exact guard, SQL-policy, atomicity or hosted behavior. |
| [D1 Time Travel](https://developers.cloudflare.com/d1/reference/time-travel/) (consulted 2026-12-09) | In-place point-in-time restoration, plan-specific history and documented effects on in-flight queries. | A clone, a zero-loss recovery guarantee, or recovery of separate metadata and target databases as one transaction. |
| [D1 import/export](https://developers.cloudflare.com/d1/best-practices/import-export-data/) (consulted 2026-12-09) | Documented SQL export and import into a target database. | A verified consistent rehearsal for this workload or guaranteed complete disposal. |
| [Durable Object rules](https://developers.cloudflare.com/durable-objects/best-practices/rules-of-durable-objects/) (consulted 2026-12-09) | Coordination model and caveats around concurrency. | Authority to assume serialized external I/O or atomicity across services. |

No hosted experiment or recovery objective has been measured. For authoritative decisions use a fresh first-read-primary session or a qualified atomic batch, and verify applicability to metadata versus target D1 separately. Consult current provider documentation and test the precise path before implementation.

## Initial fresh-environment bootstrap proposal

1. An authorized operator selects an account and tier, checks documented product availability, quotas, resource scopes, and required roles; chooses an isolated environment and a state backend. Account-specific readiness and provider coverage are **unqualified**.
2. Prefer OpenTofu or Terraform for supported resources; identify any manual self-service setup and record the actor and reproducible readback. Provision metadata D1, a distinct disposable target D1, artifact storage if required, then private services, target bindings and public edge in dependency order. Exact resource support, permissions and secrets lifecycle remain open.
3. Separate a scoped provisioning credential from the synthetic application actor and runtime bindings; keep provider control-plane credentials out of Execution. Seed synthetic identity, registry, bounded SQL policy and one allowlisted migration. Verify binding identity, policy and fencing, then perform the [first slice](index.md). Record scoped evidence for both databases, failure and lost-response cases.
4. On failure, stop admission, fence execution, reconcile any potentially in-flight batch and preserve evidence before rollback. Do not infer non-application from an absent receipt. Rehearse isolated recovery through verified export/import to a **different disposable database**; separately exercise fenced in-place Time Travel on a disposable database. Time Travel is not a clone operation.
5. Retire test identities, bindings, services, artifacts and databases in reverse order, with operator readback of deletion and any retention limits. [D1 undelete](https://developers.cloudflare.com/api/d1/methods/undelete/) is available for seven days after deletion; logical deletion readback is not proof of permanent erasure. Local cleanup alone does not prove provider-side disposal. Never tear down uncertain in-flight work without a defined safe disposition.

Each step is a future operator procedure, not evidence that provisioning or deletion was performed. No new provider intervention or Support ticket is assumed; if self-service guarantees cannot be established, narrow or block that capability and keep independent work moving.

## Open decisions and qualification gates

All owners are unassigned until explicitly accepted.

| ID | Decision / required evidence |
| --- | --- |
| Q1 | Map pinned upstream APIs and semantics to O1–O9; define compatibility scope and omissions. |
| Q2 | Choose identity issuer, project policy, independent-review rules, role ownership and revocation freshness; test forged headers and cross-scope access. |
| Q3 | Verify metadata admission atomicity, current authoritative read/session behavior, target batch rollback and an actually aborting grant-bound epoch guard under concurrency. Test delayed dispatch across same-incarnation epoch rollover: old grant aborts without user SQL or receipt, slot remains quarantined until safe reconciliation, and only a fresh authorized grant can use the new epoch. Qualify authoritative epoch acquisition and rollover serialization. |
| Q4 | Establish canonical target identity and binding verification; prove target/version uniqueness, scoped receipt matching, safe handling of ambiguous in-flight work and eventual slot release. |
| Q5 | Define and test bounded SQL allowlist/parser against reserved ledger, epoch and transaction manipulation; unresolved bypass blocks execution. |
| Q6 | Define artifact integrity, retention, outbox delivery, scheduler replay and history bounds; evaluate relevant service limits and cost. |
| Q7 | Prove independent fencing, recovery reconciliation and live binding match across metadata and target restores. Drill restoring metadata from before a membership removal, approval revocation, pause and cancellation: none may revive authority; qualify a current independent source or invalidate approvals and reauthorize. Test dev restore/rebind starting between the live proof read and production grant, closure winning before grant, grant winning before closure, in-flight grant drain and fresh generation reopening. Out-of-band changes remain blocked until detected and fenced. Establish any RPO/RTO only from scoped evidence. |
| Q8 | Qualify account/tier availability, self-service permissions, IaC coverage, quotas, lifecycle and provider-side disposal. Mark unsupported or provider-dependent paths blocked or narrow their envelope. |
| Q10 | Distinguish metadata, target, artifact and account loss; verify fencing and reconciliation for each before recovery is enabled. |
| Q9 | Assign operating, security, compatibility and recovery owners, review service boundaries and choose contract schemas and error mappings. |
