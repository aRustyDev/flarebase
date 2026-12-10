# Proposed architecture and flows

[Overview](index.md) · [Seams and operation owners](seams.md) · [Evidence](evidence.md)

These diagrams describe proposed boundaries, not deployed infrastructure. S1–S6 and O1–O9 refer to the [inventory](seams.md).

## Deployment and trust boundaries

```mermaid
flowchart LR
  Client[Scoped client] -->|O1-O8 public REST / selected Connect| Edge[S1 Edge Worker]
  subgraph Private[Private runtime boundary]
    Edge -->|authenticated context| Gov[S2 Governance]
    Gov -->|metadata writes| Meta[(Metadata D1)]
    Gov -->|scoped digest| Art[S4 Artifact role]
    Art --> R2[(R2 artifacts)]
    Sched[S5 Scheduler role] -->|IDs only wakeup| Gov
    Gov -->|admitted attempt| Exec[S3 Execution]
    Exec --> Coord[Per-target Durable Object]
    Coord --> Target[(Bound target D1 and ledger)]
  end
  Operator[S6 Recovery operator] -. guarded fencing and reconciliation .-> Gov
  Operator -. verified binding and target .-> Target
```

## Admission, execution and uncertain reply

```mermaid
sequenceDiagram
  actor C as Scoped caller
  participant E as S1 Edge
  participant G as S2 Governance
  participant M as Metadata D1
  participant X as S3 Execution
  participant T as Target D1
  C->>E: Request admission (plan, target, idempotency key)
  E->>G: Authenticated scope and request
  G->>M: Atomically revalidate and claim target slot
  alt Admission denied
    M-->>G: Stale review, control or scope
    G-->>C: Denial
  else Admission granted
    M-->>G: Admission and attempt
    G->>X: Dispatch admitted attempt
    X->>T: Batch: aborting epoch guard, unique claim, SQL, receipt
    alt Target commits
      T-->>X: Receipt or lost response
      X->>T: Scoped authoritative receipt lookup if uncertain
      X->>G: Reconcile verified receipt
      G->>M: Update outcome and release slot
      G-->>C: Outcome or lookup handle
    else Batch fails or remains uncertain
      T-->>X: Failure or ambiguous response
      X->>G: Report failure or unresolved attempt
      G-->>C: Failure or pending reconciliation
    end
  end
```

Receipt absence during a potentially in-flight batch is not proof that execution did not occur. D1 target and metadata writes are separate; this is a reconciliation protocol, not a distributed transaction.

## Plan and attempt state

```mermaid
stateDiagram-v2
  [*] --> Draft
  Draft --> Checked: current digest passes check
  Checked --> Draft: inputs change
  Checked --> Approved: independent review
  Approved --> Checked: revoke or invalidate
  Approved --> Admitted: atomic policy and slot check
  Admitted --> Applying: dispatch
  Applying --> Applied: verified target receipt
  Applying --> Failed: proven rollback
  Applying --> Uncertain: lost reply or in-flight ambiguity
  Uncertain --> Applied: matching receipt verified
  Uncertain --> Failed: safe non-application proven
  Admitted --> Reconciling: pause or cancel after admission
  Reconciling --> Applied: admitted batch completed
  Reconciling --> Failed: non-application proven
```

Pause, cancel or revocation before admission blocks it; once granted, completion and reconciliation are possible. State names are design vocabulary, not an implemented API.
