# Flarebase: initial seams and system design

**Status:** Phase 3 revised proposal, 2026-12-09. No runtime, deployment, production behavior, hosted qualification, or native compatibility is established. Target repository baseline: `7807cada4303fd769fe4e32846eeb30e45dec861` (license and ignore file only). The public [Bytebase 3.24.1 release](https://github.com/bytebase/bytebase/releases/tag/3.24.1) identifies upstream revision `c492a5468ac9aedb8688b8aa43e055d8e8bcedf0`; detailed endpoint and behavioral compatibility is unverified because the pinned source files were unavailable during planning. Candidate capabilities below are Flarebase requirements, not claims of parity. Compatibility owner: **unassigned**; obtain pinned sources and map supported routes, semantics, errors and omissions before making a parity claim.

- [Seam inventory and operations](seams.md)
- [Architecture, sequence and state diagrams](architecture.md)
- [Bootstrap, evidence and open decisions](evidence.md)
- [Decomposition and platform comparison](decomposition.md)
- [Worker and role specifications](workers/index.md)
- [Data flows, permissions and lifecycle](phase5/index.md)
- [Runtime tradeoffs and qualification](runtime/index.md)
- [Reconciled stage design](stages/index.md)
- [Role-stage task graph](tasks/index.md)
- [Delivery roadmap](roadmap/index.md)
- [Architecture decision records](adrs/index.md)

The proposed system controls migrations on preconfigured D1 targets. The first useful slice uses a synthetic scoped caller, one disposable bound target and one allowlisted migration, including a target receipt, stale-approval and scope denial, invalid-SQL rollback, and lost-response lookup. Nothing in this bundle authorizes actual provisioning or execution.
