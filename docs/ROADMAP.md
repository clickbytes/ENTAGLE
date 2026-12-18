# ENTAGLE roadmap

Status: **proposed**. No stage is claimed complete beyond publishing this concept. Each stage closes with evidence, not just new code.

| Stage | Objective | Exit gate |
| --- | --- | --- |
| R00 | Prior art and requirements (Git, patch-based VCS, semantic storage, content addressing and graph versioning) | Public comparison and non-claims; identify differentiating use cases. |
| R01 | Minimal ERF logical model | Written invariants; schema, identity, relation and snapshot examples; failing and passing fixtures. |
| R02 | Canonical encoding and reference implementation | Identical canonical hashes across at least two independent implementations or test decoders; tampering detection. |
| R03 | Local storage and atomic transactions | Crash recovery, CAS ref updates, object/edge histories, graph snapshot replay. |
| R04 | Deterministic queries and workspaces | Bounded traversals, partial-state reporting, common-base merge and explicit conflicts. |
| R05 | ResearchGraph provider, import and query parity | Compare record/edge counts and legacy query results; preserve evidence and exact IDs/sections. |
| R06 | Research workflows | Preregistration, pinned run inputs, negative outcomes, separate iterations/releases, author approval. |
| R07 | RSP and EPP | Versioned schemas, negotiation, cancellation, permissions, adversarial input tests. |
| R08 | MCP and bounded context | Legacy read compatibility; provenance, budgets, cursors, omitted-edge accounting and no unauthorized mutation. |
| R09 | Git bridge | Fixture import and replay; exact file projection; explicit loss report and sidecar round trip. |
| R10 | Distributed sync | Partial replica, interrupted transfers, concurrent edits, integrity and authorization tests. |
| R11 | Software provider | Lossless C# source projection; derived Roslyn graph and dependency impact evaluation. |
| R12 | Integration and evaluation | PULSE/LINKZ optional adapters; representative ResearchGraph, SYNAPSE and synthetic federated workloads. |

## Baselines and measurements

Compare against Git + current ResearchGraph, not a deliberately weak baseline. Measure cold/warm query latency, bytes read/transferred, graph storage amplification, deduplication, transaction throughput, memory use, import time, history replay and agent context bytes/tokens. Reproduce the measurement with fixed data, tool versions, hardware and seeds. Report unfavorable results and equivalence limits.

## First milestone (R01–R03)

Use small synthetic graphs and a file-based repository. Implement only immutable blocks, stable logical IDs, versioned edges, transactions, a root map, a named ref, offline queries and crash recovery. Do not begin with a custom database, distributed consensus, AI merge or a bespoke IDE.

Open design decisions: stable map representation, canonical encoding profile, hash agility, schema migration, access-control model, retention/GC, merge conflict representation, signed attestations, and transport framing. Record alternatives and tests before promoting a draft to a standard.

## Release criteria

A format release requires versioned spec, fixtures, integrity verification, documented compatibility, migration risks and reviewed test evidence. A public release is separate from individual research iterations or development workspaces.
