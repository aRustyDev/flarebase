# Shared contracts and flows

[Role index](index.md) · [System architecture and plan/attempt states](../architecture.md) · [Recovery rules](recovery.md)

All shapes are conceptual version 1 records, not wire formats or an assertion of upstream compatibility. Identifiers are synthetic scoped opaque values. Exact schemas, methods, authentication mechanism, error mappings, retention and async response semantics remain open Q1/Q2/Q6/Q9. Transport is private service binding or internal role call unless stated; a payload alone is never authority.

## Contract records

| ID | Producer → authorized consumer | Minimal proposed fields / rule |
| --- | --- | --- |
| C1 scoped command/query | Edge → Governance edge interface | `version`, `project`, `principal`, `operation`, `client_key`, `canonical_digest`, authenticated context, request body. Governance rechecks rights; same scope/principal/operation/key and digest resolves existing request, different digest conflicts. Foreign scopes do not reveal existence. |
| C2 durable grant | Governance → Execution-only interface | `version`, `grant_id`, `project`, `principal`, `operation`, `release_digest`, `plan_digest`, `check_digest`, `policy_digest`, `catalog_generation`, `target`, `target_version`, `target_incarnation`, `expected_target_ownership_epoch`, `control_generation`, `predecessor_generation`, `attempt`, `artifact_digest`. The immutable expected epoch is authoritative at grant time, distinct from target incarnation and metadata control generation; grant and target slot/outbox are committed together after all checks. Request handle does not imply grant. |
| C3 artifact | Governance embedded Artifact → Governance → authorized Execution | `project`, `digest`, immutable bytes and format; grant must authorize scope/digest and consumer verifies bytes. Metadata publication follows verified content write; orphan cleanup must not race publication. |
| C4 wakeup | embedded Scheduler → Execution | `version`, opaque `grant_id` and scoped dispatch ID only; duplicate delivery has no authority and must fetch C2. Outbox rediscovery and bounded retries survive lost wakeups. |
| C5 outcome | Execution → Governance Execution-only interface | `version`, `project`, `grant_id`, `attempt`, `target`, `target_version`, `incarnation`, `target_ownership_epoch`, `artifact_digest`, `receipt` or explicit `uncertain`/proved-abort result. Governance verifies scoped target evidence before history/slot transition; a client cannot submit a target receipt as authority. |
| C6 recovery | authorized operator → Governance and separately fenced target | `recovery_generation`, authorization/control proof or invalidation and fresh authorization, target binding/incarnation, predecessor generation, receipt and fence evidence. Reopen only when verified; protocol and independent authority are open. |

## Component and operation map

```mermaid
flowchart LR
  User[Scoped client] -->|C1| Edge[S1 Edge]
  Edge -->|C1| Gov[S2 Governance]
  Gov -->|grant and outbox| Meta[(Metadata D1)]
  Gov --> Art[S4 Artifact role]
  Art --> Store[(Artifact bytes)]
  Scan[S5 Scheduler] -->|read outbox IDs| Gov
  Scan -->|C4 wakeup| Ex[S3 Execution]
  Ex -->|C2 and C3 fetch| Gov
  Ex -->|guard, claim, SQL, receipt| Target[(Target D1)]
  Ex -->|C5 outcome| Gov
  Op[S6 operator] -. C6 fence and recovery .-> Gov
  Op -. C6 fence .-> Target
```

## Normal and lost reply

```mermaid
sequenceDiagram
  participant C as Client
  participant B as Edge
  participant G as Governance
  participant M as Metadata
  participant S as Scheduler
  participant E as Execution
  participant T as Target
  C->>B: Public request
  B->>G: C1 scoped request
  G->>M: Atomic checks, grant, slot, audit and outbox
  G-->>B: Requested handle or grant
  B-->>C: Scoped response
  S->>G: Request pending outbox IDs
  G->>M: Read pending outbox
  M-->>G: Pending IDs
  G-->>S: Scoped pending IDs
  S->>E: C4 IDs only wakeup
  E->>G: Fetch C2 grant and C3 artifact
  G-->>E: Scoped grant and bytes
  E->>E: Verify digest, binding and epoch
  E->>T: Guard, unique claim, SQL and receipt batch
  T--xE: Reply lost
  E->>T: Scoped authoritative receipt lookup
  alt Matching receipt
    E->>G: C5 verified outcome
    G->>M: Verified history and slot release
  else Missing while possibly in flight
    E->>G: C5 uncertain outcome
    G->>M: Quarantine slot
  end
```

A missing receipt during possible in-flight execution is not a retry permit. Proved abort or completed independent fence plus verified absence is required, followed by fresh authorization. A receipt is a target effect, not a metadata grant.

## Revocation and admission race

```mermaid
sequenceDiagram
  actor R as Reviewer or operator
  participant G as Governance
  participant M as Metadata authority
  participant S as Scheduler
  participant E as Execution
  alt Control change commits first
    R->>G: Revoke, pause or cancel
    G->>M: Commit control generation change
    G->>M: Attempt grant with previous generation
    M-->>G: Deny stale admission
  else Grant commits first
    G->>M: Atomically commit grant and outbox
    M-->>G: Existing grant committed
    R->>G: Revoke, pause or cancel
    G->>M: Commit control generation change
    S->>G: Request pending outbox IDs
    G->>M: Read pending outbox
    M-->>G: Pending IDs
    G-->>S: Scoped pending IDs
    S->>E: C4 IDs-only wakeup
    E->>G: Fetch existing grant
    G-->>E: Scoped existing grant
    Note over E: Already granted work may finish and reconcile
  end
```

## Metadata restore across revocation

```mermaid
sequenceDiagram
  actor O as Recovery operator
  participant G as Governance
  participant M as Metadata
  participant A as Independent authority
  O->>G: Close admission and fence both writers
  O->>M: Restore pre-revocation metadata
  Note over G,M: Restored approval and control are not current authority
  alt Qualified current independent authority
    O->>A: Obtain current rights and controls
    A-->>G: Reconcile current authority to new generation
  else Invalidate and reauthorize
    O->>G: Invalidate restored approvals
    O->>A: Establish current membership and controls
    A-->>G: Current rights and controls
    O->>G: Obtain fresh independent approval and authorization
  end
  G->>G: Verify fences, receipts and recovery generation
  G-->>O: Reopen only after all checks pass
```

If an independent current source or fresh authorization cannot be established, remain closed. [Dev restore and production grant race](../architecture.md#dev-restore-and-production-admission-ordering) specifies the other critical ordering.

## Independent recovery fence state

```mermaid
stateDiagram-v2
  [*] --> Open
  Open --> Closed: stop admission
  Closed --> Fenced: fence both writers
  Fenced --> Reconciling: verify authority and effects
  Reconciling --> Fenced: mismatch or uncertainty
  Reconciling --> Ready: fresh proof and authorization
  Ready --> Open: controlled reopen
```

Fence semantics, independent authority, durability and state transition implementation are qualification gates, not verified capabilities. For bootstrap and disposal see [evidence](../evidence.md).
