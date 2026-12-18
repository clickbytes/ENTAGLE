# ResearchGraph as the first ENTAGLE provider

**Status:** migration proposal. Do not change the existing research-boilerplate or its forks until the importer, compatibility tests and consent policy are established.

## Starting point

[research-boilerplate](https://github.com/clickbytes/research-boilerplate) currently stores research records in Markdown, derives an in-memory graph, supports exact addresses and typed traversal, and uses Git for history. Its [iteration policy](https://github.com/clickbytes/research-boilerplate/blob/main/docs/ITERATIONS.md) couples an iteration, a version branch and the release process. The [record policy](https://github.com/clickbytes/research-boilerplate/blob/main/docs/RECORDS.md) and [ResearchGraph CLI](https://github.com/clickbytes/research-boilerplate/blob/main/docs/CLI.md) are important compatibility targets.

The proposal is to retain the scientific rules while moving the versioned structure and provenance into ERF. ResearchGraph becomes a domain profile and provider.

## Record mapping

| Current record or mechanism | Proposed native representation |
| --- | --- |
| claims/C-NNNN.md | research:claim (immutable statement, status/evidence evolution) |
| questions/Q-NNNN.md | research:question |
| iterations/I-NNNN.md | research:iteration |
| sources/S-NNNN.md | research:source with source limits and reading status |
| decisions/D-NNNN.md | research:decision with explicit supersession |
| tasks/T-NNNN.md | core:task |
| HYPOTHESIS.md | research:hypothesis and versioned formulation |
| proofs and tests | pinned evidence, method and artifact references |
| IDS.txt | historical alias registry with no ID reuse |
| version/0.Y and research/topic | imported Git refs; new workspaces and independent iterations |
| CHANGELOG.md, VERSIONS.md, build/ | deterministic projections, not manually edited state |
| Git tags/releases | imported historical release records |
| build.py --check | provider validation plus core transaction checks |
| tools/release.py | approval-gated release workflow |
| tools/protocol.py | legacy-compatible read-only MCP adapter |

Define typed relations such as assumes, supports, challenges, cites, answers, tests, derives_from, supersedes, uses_input and produced_by. Ordinary mentions are not evidence. Circular premises do not establish derivation. All relation meanings, validation requirements and allowed endpoint types live in the provider schema.

## Iteration lifecycle

A research iteration addresses a question and can have several experiment runs. Scope and author approvals are explicit. Each preregistration fixes the prediction, rejection criteria, method and input revisions; any later amendment makes a new revision and records why. Each run pins its actual preregistration, code, dataset, parameters, seed, environment and output hashes. Outcomes remain identifiable as positive, negative, inconclusive, failed or not run. An observation does not become a verified claim without review.

```text
Question -> Iteration -> Preregistration (frozen revision)
                       -> Run A -> Result A -> Evidence
                       -> Run B -> Result B -> Evidence
                       -> Review -> Decision -> Follow-up question
```

A closed iteration may contribute to zero or many release manifests. A release can include several iterations and must pin a coherent root. Version numbering is a provider policy separate from object IDs. The existing 0.Y.Z convention can be retained as a legacy publication profile without requiring one branch per iteration.

## Example from SYNAPSE

The existing [I-0008](https://github.com/clickbytes/SYNAPSE/blob/main/iterations/I-0008.md) record concerns Q-0046, cites C-0149 through C-0153 and points toward Q-0048. It belongs to version 0.7. Its result has both a passing mechanism gate and limitations. The migration must preserve those qualifications, not collapse the record into a single success flag.

In ERF this becomes a linked subgraph containing the iteration, frozen method/prediction (if verified from the actual Git record), evidence, decision, and follow-up question. Existing historical branches and tags remain recoverable provenance. A missing preregistration commit is marked unverified, never fabricated.

## Workflow parity and safety

- Preserve original record Markdown, exact IDs/sections, all failed and refuted claims, source reading limits, and decision history.
- Make existing query semantics reproducible: find, get, outline, context, trace, impact, review. Existing letters and IDs are scoped aliases.
- Maintain bounded response budgets, cursor/root pinning and omission disclosure.
- Preserve the format and keys of clickbytes-findings/1 until an explicit compatibility migration.
- Keep generated manuscripts, papers, README, briefs and publication packages reproducible from pinned inputs and projection tool versions.
- Enforce author control over scope, formulation, external contact and publication. A tool cannot approve its own proposal.
- After changed evidence, mark dependants for review; do not mechanically overturn or validate a scientific finding.
- Require explicit provenance and validation. Validation of the record schema is not validation of the scientific content.

## Migration procedure

1. Read-only import of a fixed Git ref into a separate ENTAGLE store. Record source URL, original commit, tag and imported bytes.
2. Compare canonical record count, alias registry, payload bytes, edges, queries, source limits and generated views against the old CLI.
3. Import historical reachable refs and report any shallow/missing data. Replay earlier snapshots without allowing later evidence to leak backward.
4. Exercise parallel, isolated workspaces, preregistration and amendment with synthetic fixtures.
5. Re-export a Git file view and compare contents. Preserve additional graph semantics in a sidecar archive.
6. Trial in a disposable copy of SYNAPSE, then a multi-repository SEED-like fixture. No destructive changes to original repositories.
7. Only migrate production projects after author approval and passing conformance tests.

Primary success metric: no silent loss of the research framework's records, constraints, evidence or reproducibility. Secondary metrics: reduced agent context payload, fewer manual version-management steps and measurable retrieval/runtime performance.
