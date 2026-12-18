# ENTAGLE architecture — draft 0.1

**Status:** proposed design; not a normative implementation specification. ERF and its wire encodings must be frozen only after executable conformance fixtures exist.

## 1. Invariants and boundaries

ENTAGLE is a local-first versioned directed multigraph. A repository state is a mapping of logical object and relation identities to immutable revisions. Semantic content may contain cycles. Causal history must form a DAG. Revisions and graph roots must be verifiable without a provider, database, network or language model. Indices and generated views are disposable; canonical bytes are not.

Keep three distinct contracts:

- **ERF:** the repository format, canonical encodings, reference resolution and object exchange.
- **RSP:** client/server operations (initialization, read, write, history, query, sync).
- **EPP:** provider operations (schema registration, semantic analysis, validation, merging, projections).

MCP exposes an authorized subset of RSP. LSP integrations are language-analysis inputs to providers. Neither protocol defines the underlying store.

## 2. Logical data model

| Primitive | Minimum proposed fields | Invariant |
| --- | --- | --- |
| Object | repository namespace, logical ID, type | Identity is stable across renames and revisions. |
| ObjectRevision | object ID, schema ID/version, parents, content hash, metadata | Immutable; content bytes are independently verifiable. |
| Relation | logical edge ID, type, source ID, target selector | Multiple edges between the same endpoints are permitted. |
| RelationRevision | relation ID, endpoints, payload, parents, state | Edges can be added, changed or retired without destroying history. |
| Transaction | parent transaction IDs, expected root, change set, resulting root, author metadata | All changes either become visible together or not at all. |
| Snapshot | object-map root, relation-map root, format version | Resolves exactly one coherent state. |
| Ref | name, target root/transaction, policy | Mutable pointer; protected refs require authorized transitions. |
| Attestation | subject hash, signer, evidence type, signed payload | Records an assertion, not its truth. |

Human labels such as C-0149 are aliases scoped to a repository. Use globally unambiguous logical IDs (e.g. repository identity plus random object ID), not globally reserved counters. Content hashes are **revision identities**, not a substitute for object identity. Different logical objects may share identical content bytes.

Relations need explicit endpoint semantics: a floating reference resolves within a selected snapshot; a pinned reference resolves to an exact revision. An experiment must pin inputs. An impact-analysis view may follow floating dependencies. Missing targets, unauthorized targets, retired objects and external unavailable dependencies must have explicit status.

Typed provider schemas distinguish payload fields and link meanings. Provider output derived from source stays labeled as inferred, with analyzer identity, version and input hash; it is not silently promoted to authoritative data.

## 3. Physical format candidate

Proposed local layout (non-normative):

```text
.entagle/
  manifest.cbor
  store/
    objects/
    packs/
  refs/
  indexes/
  workspaces/
```

Start with deterministic CBOR for structured canonical records and raw byte blobs for content. Define schema versioning, normalized identifiers, duplicate-key rejection, number encoding, domain-separated SHA-256 hashes, size limits and hash-algorithm migration before cross-implementation interoperability. Store object and relation mappings in persistent Merkle maps or an equivalently verified stable representation. Compare candidates with fixed fixtures.

A transaction writes immutable bytes first, checks reachable closure and validates the expected parent/root, then atomically advances a ref through a compare-and-swap operation. Journal or equivalent recovery must prevent a crash from exposing partial changes. Orphan blocks can be garbage-collected only after retention and reachability rules are defined. Historic releases, pinned experiments, legal retention holds and authorized replication roots are GC roots.

Compression and chunking are transport/storage optimizations. They must not change logical identities. SQLite is the initial rebuildable materialized graph index, not the authoritative format. Hashes detect corruption; signatures and policy govern who may update trusted refs. Neither substitutes for access control.

## 4. History and concurrency

Object history is a DAG of revisions. A transaction DAG records atomic relationships between multiple object/edge changes. A snapshot identifies the resolved graph. Workspace refs may be long-lived or ephemeral, selecting distinct roots. Iterations and tasks are domain objects, not workspace refs. A release is a separately approved immutable manifest pinning a snapshot and relevant artifacts.

Concurrent updates to disjoint objects may be composed, subject to graph-wide constraints. Competing edits to the same revision or relation, incompatible schemas, dependency breakage and conflicting policy changes require an explicit conflict object or abort. Never silently choose the newest wall-clock timestamp. Use a three-way merge from a common baseline; semantic merge is a provider service with deterministic inputs and versioned results. Commit only after validation on the merged root.

Wall-clock timestamps are metadata. Causal parents establish observed ordering. An external signed timestamp can strengthen preregistration evidence; local timestamps alone cannot establish that an action did not happen elsewhere beforehand.

## 5. RSP sketch

Use documented JSON-RPC-style messages initially; negotiate versions and capabilities, error codes, cancellation, maximum message size, paging, revision selectors and authentication. Large blobs use a separate streaming channel; avoid pushing whole repositories through JSON responses.

Representative operations:

```text
repository/initialize   repository/info
object/get             object/history        object/diff
graph/query            graph/traverse        graph/impact
graph/subscribe
transaction/begin      transaction/validate  transaction/commit
workspace/create       workspace/merge       workspace/materialize
snapshot/create        snapshot/restore
release/prepare        release/approve       release/publish
sync/negotiate         sync/fetch            sync/push
```

Every read reports the exact observed root, provenance, omissions, continuation and bounds. Historical cursors stay pinned to a root. Writes require expected revisions and authorization; retries use idempotency keys. A query result computed from a partial replica explicitly distinguishes known absence from missing data.

EPP providers advertise supported schema versions, operations, resource limits and determinism guarantees. A provider returns a proposed delta, diagnostic or projection, not arbitrary core writes. Run providers in isolated processes with explicit capabilities. The core validates all returned data. No implicit network, shell or publication privileges.

MCP initially exposes read-only, scoped operations compatible with ResearchGraph's find, get, outline, context, review, trace and impact. Later write tools must enforce the same authorization and validation as RSP. Never treat imported Markdown or source text as agent instructions.

## 6. Projection, synchronization and federation

Materialization reconstructs an exact traditional view of files, preserving bytes, names, modes and symlinks where supported. Retain source text as canonical data in the first software provider; index AST nodes as derived objects, then investigate lossless semantic editing separately.

Selective synchronization sends a manifest of reachable hashes with declared traversal and disclosure boundaries. A recipient verifies bytes and explicitly tracks missing references. Access checks are on the server before disclosure; graph metadata can itself be sensitive. Cross-repository references include repository identity, object identity, and either a pinned revision or an explicit floating selector. Remote availability cannot be assumed.

Git import preserves reachable commits, parent ordering, authors, accessible refs and tags, tree/blob bytes, and source object hashes. Historical semantic information not actually present is marked unknown or derived. Export can materialize conventional trees and commit history; a sidecar manifest or archive is required for lossless preservation of ENTAGLE-only semantics. Do not promise native graph semantics will survive a plain Git export.

## 7. Implementation direction

Candidate reference stack: C#/.NET Native AOT core and CLI, SQLite index, local Named Pipes/Unix sockets, JSON-RPC for control, streaming binary packs for data. Reuse ResearchGraph's Python tooling as a separate provider. Use the same contracts on all supported platforms. Runtime/library AOT compatibility is a prototype gate, not an assumption.

Security and correctness precede performance. Validate untrusted input, prevent path traversal and decompression bombs, verify hash closure, test concurrent ref updates, preserve authorization boundaries and require explicit publication approval.

See [roadmap](ROADMAP.md) for exit tests and open decisions.
