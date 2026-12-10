# Proposed architecture and flows

[Overview](index.md) · [Seams and operation owners](seams.md) · [Comparison](decomposition.md) · [Evidence](evidence.md)

These diagrams describe proposed boundaries, not deployed infrastructure. S1–S6 and O1–O9 refer to the [inventory](seams.md).

## Deployment and trust boundaries

```mermaid
flowchart LR
  Client[Scoped client] -->|O1-O8 REST / selected Connect| Edge[S1 Edge]
  Edge -->|authenticated context| Gov[S2 Governance]
  subgraph Private[Private runtime boundary]
    Gov -->|grant, slot, outbox, history| Meta[(Metadata D1)]
    Gov -->|scoped artifact access| Art[S4 embedded artifact role]
    Art --> R2[(R2 or bounded inline bytes)]
    Sched[S5 embedded scanner] -->|rediscover outbox IDs| Gov
    Sched -->|C4 IDs-only wakeup| Exec[S3 Execution]
    Exec -->|fetch grant and scoped artifact| Gov
    Exec --> Coord[Per-target coordinator]
    Coord --> Target[(Bound target D1 and ledger)]
  end
  Operator[S6 Recovery operator] -. fence metadata writer .-> Gov
  Operator -. fence and verify target .-> Target
```

## Grant, target effect and verified history

```mermaid
sequenceDiagram
  actor C as Scoped caller
  participant E as S1 Edge
  participant G as S2 Governance
  participant M as Metadata D1
  participant S as S5 Outbox scanner
  participant X as S3 Execution
  participant T as Target D1
  C->>E: Request plan and target with idempotency key
  E->>G: Authenticated scoped request
  G->>M: Record request and atomically revalidate all admission predicates
  alt Admission denied
    M-->>G: Denial or stale input
    G-->>E: Denial
    E-->>C: Scoped denial
  else Admission granted
    M-->>G: Durable grant, target slot and outbox
    G-->>E: Grant or lookup handle
    E-->>C: Scoped response
    S->>G: Request pending outbox IDs
    G->>M: Read pending outbox
    M-->>G: Pending IDs
    G-->>S: Scoped pending IDs
    S->>X: IDs-only wakeup, retry if lost
    X->>G: Fetch scoped grant and artifact by digest
    G-->>X: Authorized grant and artifact bytes
    X->>X: Verify artifact digest and live binding
    X->>T: Batch: aborting incarnation and epoch guard, claim, SQL, receipt
    alt Committed
      T-->>X: Receipt or response lost
      X->>T: Scoped authoritative receipt lookup if needed
      X->>G: Submit verified matching receipt
      G->>M: Project verified history and release slot
    else Failure or ambiguous outcome
      T-->>X: Error or uncertain response
      X->>G: Report failed or uncertain attempt
      G->>M: Quarantine slot until safe resolution
    end
  end
```

Duplicates fetch the existing grant; they do not authorize a new target effect. An absent receipt during possible in-flight execution does not permit retry. Retry requires a proved abort, or a completed independent fence followed by verified absence. Metadata and target effects are not a distributed transaction.

## Plan state

```mermaid
stateDiagram-v2
  [*] --> Draft
  Draft --> Checked: check passes
  Checked --> Approved: review
  Approved --> Invalidated: revoke or change
  Invalidated --> Draft: revise
```

## Attempt state

```mermaid
stateDiagram-v2
  [*] --> Requested
  Requested --> Denied: admission predicates fail
  Requested --> Granted: atomic grant, slot and outbox
  Granted --> Applying: dispatch with verified artifact
  Applying --> Verified: matching target receipt
  Applying --> Failed: proven abort
  Applying --> Uncertain: lost reply or possible in-flight batch
  Uncertain --> Verified: matching receipt
  Uncertain --> Disposed: independent fence and verified absence
  Uncertain --> Failed: proved abort
  Disposed --> FreshRequested: new attempt after disposition
  Failed --> FreshRequested: new attempt after disposition
  FreshRequested --> FreshGranted: fresh atomic authorization and grant
  FreshGranted --> Applying: dispatch new grant
```

Pause, cancellation or revocation committed before grant blocks admission; after grant, work may finish and must reconcile. FreshRequested and FreshGranted represent a distinct attempt with a new grant, never a transition that reauthorizes the old grant. State names are design vocabulary, not an implemented API.

## Dev restore and production admission ordering

```mermaid
sequenceDiagram
  actor R as Recovery operator
  participant G as Governance
  participant M as Metadata D1
  participant D as Dev target
  participant P as Production admission
  P->>D: Read live predecessor proof
  R->>G: Request dev restore or rebind
  G->>M: Atomically close prod admission and advance generation
  M-->>G: Closure committed
  G->>G: Fence dev and resolve earlier prod grants
  R->>D: Restore or rebind after safe disposition
  P->>M: Attempt grant with old proof and generation
  M-->>P: Deny if closure committed first
  R->>D: Verify live binding, incarnation and receipt
  R->>G: Submit fresh scoped proof
  G->>M: Record new generation proof and reopen
```

If the production grant commits first, it is already granted: the operator must safely drain or reconcile it before changing dev. The proposed atomic comparison and fencing require qualification. Metadata restoration additionally requires current independent authorization and controls or invalidation and fresh authorization as described in [the recovery protocol](seams.md#restore-authorization-and-predecessor-ordering).
