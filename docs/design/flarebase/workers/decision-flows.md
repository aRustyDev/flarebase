# Per-flow decision charts

[Role index](index.md) · [Shared contracts](contracts-flows.md) · [System sequences](../architecture.md)

These are proposed control flows, not implemented or hosted guarantees. The durable grant pins the authoritative expected target ownership epoch; its acquisition, guard and rollover ordering require qualification. Decision owners remain unassigned.

## Admission and revocation

[Governance](governance.md) owns the atomic decision; [Edge](edge.md) supplies authenticated context.

```mermaid
flowchart TD
  A[Scoped request] --> B{Identity and scope valid?}
  B -- No --> D[Deny]
  B -- Yes --> C{Atomic predicates current?}
  C -- No: control or review changed --> D
  C -- Yes --> E[Pin target epoch and commit grant, slot, outbox]
  E --> F[Existing grant may finish and reconcile]
  R[Pause, cancel or revoke] --> G[Commit control generation change]
  G --> C
```

The transaction orders control changes and grants. If control change commits first admission denies; if grant commits first, it remains granted work. Catalog/epoch freshness must be serialized or established by a qualified trusted generation.

## Execution and reconciliation

[Execution](execution.md) uses the existing grant and [Governance](governance.md) owns slot and history.

```mermaid
flowchart TD
  A[Wakeup: fetch scoped grant and artifact] --> B{Binding, digest and grant valid?}
  B -- No --> Q[Reject and quarantine]
  B -- Yes --> C{Live epoch equals grant epoch?}
  C -- No --> Q
  C -- Yes --> D[Batch: aborting epoch guard, claim, SQL, receipt]
  D --> E{Matching receipt?}
  E -- Yes --> F[Verify receipt, project history and release slot]
  E -- No --> G{Proved abort or independent fence and absence?}
  G -- No --> Q
  G -- Yes --> H[Resolve old attempt; require fresh authorization]
  Q --> I[Reconcile without blind retry]
  I --> E
```

The preflight comparison does not replace the aborting guard inside the target batch. An epoch change between preflight and batch must abort. A late matching receipt found during reconciliation resolves the existing attempt through verification and slot release. An absent receipt while work may still be in flight remains uncertain and quarantined. A new epoch requires a fresh grant after safe resolution.

## Metadata restore across revocation

[Recovery operator](recovery.md) coordinates both fences and current authorization.

```mermaid
flowchart TD
  A[Close admission and fence both writers] --> B[Restore metadata]
  B --> C{Qualified independent current authority?}
  C -- Yes --> D[Reconcile current rights and controls]
  C -- No --> E[Invalidate restored approvals]
  E --> F{Trusted current rights and fresh authorization?}
  F -- No --> X[Remain closed]
  F -- Yes --> G[Record fresh independent approval]
  D --> H{Fences, effects and recovery generation verified?}
  G --> H
  H -- No --> X
  H -- Yes --> J[Controlled reopen]
```

## Dev restore versus production grant

[Recovery operator](recovery.md) and [Governance](governance.md) use the same metadata authority for closure and grants.

```mermaid
flowchart TD
  A[Request dev restore or rebind] --> B[Atomically close prod admission and advance generation]
  B --> C{Earlier prod grant committed?}
  C -- Yes --> D[Drain or safely reconcile granted work]
  C -- No --> E[Fence dev writer]
  D --> E
  E --> F[Restore or rebind dev]
  F --> G{Live binding and receipt verified?}
  G -- No --> X[Stay closed]
  G -- Yes --> H[Record new generation proof and reopen]
  P[Prod request with prior live proof] --> Q{Grant commits before closure?}
  Q -- No --> X
  Q -- Yes --> D
```

Production grant atomically compares the open flag, generation and proof. The live-read-to-grant race, both commit orderings and out-of-band change detection are open qualification tests.
