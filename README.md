<p align="center">
  <img src="assets/entagle-banner.svg" alt="ENTAGLE — a graph-native repository format" width="100%">
</p>

# ENTAGLE

**A graph-native repository format for the evolution of software, research and knowledge.**

ENTAGLE is an experimental proposal for a universal repository format, protocol and provider ecosystem. Instead of making a filesystem tree the primary structure of a project, it makes **versioned objects and their relationships** the source of truth.

The ambition is simple: a repository should tell us not only what changed, but what a change means, what depends on it, why it was made, and which version of the supporting knowledge was available at the time.

> **Version objects. Connect knowledge. Preserve evolution.**

**Status:** concept and specification work. No working repository engine, performance claims or compatibility guarantees yet. The name is intentionally spelled **ENTAGLE**; it uses connectedness as a metaphor, not quantum computing.

## Why another repository format?

Git is excellent at preserving file snapshots and distributed commit history. Its commit history is already a directed acyclic graph (DAG), but its snapshot contents are organized as filesystem trees. A code dependency, a research claim, a test result or a decision often has to be reconstructed from files and conventions.

ENTAGLE proposes to make these relationships first-class, versioned data.

<p align="center"><img src="assets/git-vs-entagle.svg" alt="Git file tree compared with an ENTAGLE object graph; both keep a causal history DAG" width="100%"></p>

| Git-oriented workflow | ENTAGLE proposal |
| --- | --- |
| File tree as the snapshot representation | Typed object graph as the canonical state |
| A branch names a line of repository history | A workspace or named ref selects an evolving graph state |
| File changes are compared; semantics are inferred by tools | Object revisions and typed relations are directly addressable |
| Research iterations are often implemented using branches | Iterations, experiments and releases are distinct objects |
| Agents discover context by reading a checkout | Agents request a bounded, revision-pinned subgraph |

This is a research hypothesis, not a claim that ENTAGLE is already faster or better than Git. Git remains a valuable interoperability target.

## One format, many domains

An object may be a file, module, interface, test, document, dataset, hypothesis, claim, experiment, requirement or decision. Each has a durable identity, immutable revisions and typed links.

The core is deliberately domain-neutral:

- **Object:** stable logical identity, independent of path or name.
- **Revision:** an immutable version of an object.
- **Relation:** a versioned edge with defined semantics.
- **Transaction:** an atomic group of object and relation changes.
- **Snapshot:** an exact, verifiable graph state.
- **Ref:** a named pointer to a snapshot or history head.
- **Schema / policy:** provider-defined constraints and workflow rules.
- **Attestation:** a record of validation, provenance or approval.

The canonical content stays in an independently verifiable object store; search and graph indexes are rebuildable. Ordinary source files can still be materialized for existing compilers and editors.

## History is a graph, not just a list of releases

Objects and relations evolve independently. Transactions create consistent graph snapshots and record their causal parents. The content graph may contain cycles; the immutable history graph must not.

<p align="center"><img src="assets/evolution.svg" alt="Parallel research iterations with positive, negative and inconclusive outcomes leading to a separately approved release" width="100%"></p>

A research iteration is not a branch, a commit, or a release. Many iterations may run against a pinned baseline at the same time. Results can be accepted, rejected, or remain inconclusive without deleting the work. A separately approved release can collect multiple completed iterations.

The same model applies to software: a change to a contract can be traced to implementations, tests, documentation and dependent modules. A provider may assist with semantic merge, but unresolved conflicts are never silently accepted.

## Architecture

<p align="center"><img src="assets/architecture.svg" alt="ENTAGLE core and format connected to clients through a repository protocol and to domain providers through a provider protocol" width="100%"></p>

| Component | Purpose |
| --- | --- |
| **ERF** — ENTAGLE Repository Format | Portable records, immutable revisions, graph roots, history and packs |
| **RSP** — Repository Server Protocol | Typed queries, transactions, workspaces, notifications and synchronization |
| **EPP** — ENTAGLE Provider Protocol | Schemas, domain validation, diff/merge, analysis and projections |
| **MCP adapter** | Controlled, bounded access for AI agents |
| **Git bridge** | Import historical repositories and export compatible filesystem views |
| **ResearchGraph provider** | First domain profile, based on the existing research framework |

RSP follows the architectural idea of a language-server-style protocol: clients communicate with a repository server without loading all domain-specific dependencies. MCP is an adapter for agents, not the storage format. Language servers can supply semantic information through providers; the core does not embed a compiler.

## First use case: ResearchGraph

[research-boilerplate](https://github.com/clickbytes/research-boilerplate) already provides stable record IDs, typed research relationships, evidence tracing, preregistration, author decisions and an MCP query interface. Its research versions currently rely on Git version branches and release merges.

ENTAGLE retains those research safeguards while making records, relationships, preregistrations, runs, iterations and releases native graph objects. ResearchGraph is the proposed first provider, not a dependency of the universal core.

For example, consider a claim that relies on a simulation and a dataset. ENTAGLE should let an agent retrieve the claim plus the exact input versions, method, results, limitations and related decisions. A changed input can mark downstream claims for review; it must never automatically decide whether a scientific claim is true.

## Intended workflow

The following commands illustrate the planned CLI, **not an existing executable**:

```sh
entagle init
entagle graph query --from research:C-0149 --depth 2
entagle history research:C-0149
entagle workspace create experiment-a --from released
entagle transaction validate
entagle transaction commit
entagle release prepare
```

All read operations should support explicit revision selectors, traversal bounds and provenance. Writes must validate against schemas and policies, check expected revisions, and be recorded atomically.

## Development direction

1. Specify the smallest deterministic graph format and conformance fixtures.
2. Build a local reference engine, integrity checks and crash-safe transactions.
3. Import ResearchGraph records and compare existing query results.
4. Support independent preregistered experiments, explicit approvals and historical replay.
5. Introduce RSP/EPP, MCP, Git import/export and selective synchronization.
6. Measure correctness, performance and interoperability against existing tools.

See [the roadmap](docs/ROADMAP.md) for milestones and exit criteria. The initial prototype must work offline and without an LLM.

## Design documents

| Document | What it covers |
| --- | --- |
| [Architecture](docs/ARCHITECTURE.md) | Object model, history, storage, transaction and protocol boundaries |
| [ResearchGraph migration](docs/RESEARCHGRAPH.md) | Mapping from the current research-boilerplate and preserving scientific safeguards |
| [Roadmap](docs/ROADMAP.md) | Planned milestones, tests, and decision gates |
| [Agent instructions](AGENTS.md) | Scope, evidence rules, and development practices |

## Non-goals

ENTAGLE is not a quantum-computing system, an automatic proof of scientific truth, a database tied to one vendor, or a claim that all source code should be split into semantic objects on day one. It does not replace Git until interoperability and measured benefits are demonstrated. It does not require PULSE, LINKZ or a particular AI provider.

---

**ENTAGLE — a connected history of projects.**

Part of the [Clickbytes](https://github.com/clickbytes) research ecosystem. Independently designed to work beyond it.
