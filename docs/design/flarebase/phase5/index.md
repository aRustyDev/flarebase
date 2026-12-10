# Data flows, permissions and lifecycle

[Design overview](../index.md) · [Worker roles](../workers/index.md) · [Contracts](../workers/contracts-flows.md) · [Evidence and open gates](../evidence.md)

This Phase 5 inventory is a proposal for synthetic examples, not evidence of a deployment, residency, exact account permissions or observed provider behavior. All owners and retention periods are unassigned unless explicitly identified; Q1–Q10 remain open. The scope is S1–S6 and O1–O9; [C1–C6](../workers/contracts-flows.md#contract-records) are proposed versioned interfaces.

- [Hop-by-hop flows, classifications and copy inventory](flows.md)
- [Control-plane, runtime and application permission planes](permissions.md)
- [Stage bootstrap, revocation, recovery and cleanup](lifecycle.md)

A requested handle is not a grant; a metadata grant is not a target receipt. Runtime authorization, provider control-plane authorization and application rights are independent. Do not assume a read-shaped RPC limits the effective storage binding or a resource selector narrows a token's permission scope. Until scope, atomicity, fencing, recovery and disposal are qualified for the actual environment, restrict to fixtures or block the affected capability. Self-service and operator readback are required; provider intervention is not a bootstrap dependency.
