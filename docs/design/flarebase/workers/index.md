# Worker and role specifications

[Design overview](../index.md) · [Seam inventory](../seams.md) · [Evidence and qualification gates](../evidence.md)

These are proposed private contracts and deployment roles, not an implemented API or hosted qualification. All owners and contract details are unassigned unless specified; identifiers and records below are synthetic. The [initial useful slice](../index.md) is contingent on Q1–Q10 as applicable. No production access or provider intervention is implied.

| Role | Spec | Operations and gates |
| --- | --- | --- |
| S1 | [Edge](edge.md) | O1–O8; Q1, Q2, Q9 |
| S2 | [Governance](governance.md) | O1–O9; Q1–Q4, Q6–Q10 |
| S3 | [Execution](execution.md) | O4, O6, O8–O9; Q3–Q5, Q7–Q10 |
| S4 | [Artifact, embedded](artifact.md) | O2–O3, O8; Q4, Q6, Q8–Q9 |
| S5 | [Scheduler, embedded](scheduler.md) | O8; Q3, Q6, Q8–Q9 |
| S6 | [Recovery operator](recovery.md) | O9; Q2–Q4, Q7–Q10 |

[Shared contracts and flows](contracts-flows.md) and [decision flowcharts](decision-flows.md) define crossing identities, synthetic record shapes, failure sequences and fence state. [System architecture](../architecture.md) contains deployment, primary sequence, plan and attempt states, and dev restore ordering. [Bootstrap and source scope](../evidence.md) distinguish self-service proposals from verified behavior.

Common rules: no raw SQL, token, artifact bytes or personal data in telemetry; use scoped opaque identifiers, outcome and bounded reason codes. Durable product audit is written by Governance in its metadata transaction, not inferred from logs. Version contracts; deploy additive readers before writers and drain mixed epochs for breaking changes. Never claim readiness while mandatory policy, bindings, authoritative store or recovery fence cannot be verified. Owners must qualify provider limits, scoped provisioning credentials, self-service teardown and disposal readback; unsupported capabilities remain blocked without provider intervention. Every proposed hosted experiment remains open.

<!-- OBS-v1 -->
## Worker observability acceptance

Each active role inherits the stage-specific signal contract and operation proof. Embedded work uses the serving host. Preserve explicitly disabled roles and document their activation gate. See [Flarebase OBS-v1](../observability.md#task-observe).
