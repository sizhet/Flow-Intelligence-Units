# FIU Research Relay — Organization and Evolution

*Flow Intelligence Units (FIU): From Comparative Flow Structures to Industrialized, Integrated, and Growing Intelligence Production*

**Baseline:** v0.1.0  
**Status:** Proposed research organization; candidate Relay Pieces, not completed projects.

## 1. Purpose

This directory is the entry point for incremental research inheritance, criticism, experimentation and evolution. A Relay Piece is a bounded research contribution with an explicit question, inherited baseline, proposed change, evidence and remaining residuals. It may be a paper, specification, experiment, implementation, counterexample or reusable intelligence capability. It need not endorse FIU or implement the entire architecture.

The root [Relay Invitation](../RELAY-INVITATION.md) explains why and how to participate. This document explains how contributions are organized and maintained. The [research residual registry](../research/OPEN-RESIDUALS-AND-RELAY.md) is the source of candidate identifiers and research scope.

**From sharing methods to sharing the intelligence that generates methods.**

## 2. Candidate Relay registry

The following entries inherit the initial registry without changing its identifiers. No candidate directory is implied to exist yet.

| Candidate Relay Piece | Residuals | Minimum deliverable | Comparative baseline |
|---|---|---|---|
| FIU-RP-001 — Common Flow Semantics | OR-001, OR-004 | Four-domain round-trip and execution suite, including continuous geometry | Native models and typed workflow graphs |
| FIU-RP-002 — Capability and Granularity Relay | OR-002, OR-003 | Versioned contract registry and granularity-selection benchmark | Typed adapters and fixed decomposition |
| FIU-RP-003 — Mother–Child Production | OR-005, OR-008 | Two generator revisions, child family, migration matrix and held-out tests | Parameterized factory and synthesis |
| FIU-RP-004 — Generational Residual Localization | OR-006, OR-007, OR-025 | Blind fault-injection corpus with competing repairs and provenance queries | Conventional debugging and provenance |
| FIU-RP-005 — Shared Resource and Delta Lab | OR-009–012 | Dependency-aware cache, invalidation tests and lifecycle cost ledger | Content-addressed cache and incremental engine |
| FIU-RP-006 — Collective Generational Learning | OR-013, OR-016 | Chronological cross-family feedback experiment with independent clusters | Shared methods and adaptive factory |
| FIU-RP-007 — Active LLM–FIU Distillation | OR-014, OR-015 | Real model G0–G6 run manifests, frozen evaluator and held-out families | Direct LLM, retrieval and hand-built generator |
| FIU-RP-008 — Agent-to-FIU Extraction | OR-021, OR-022 | Authorized traces, extracted assets and independent caller tests | Conventional agent workflow reuse |
| FIU-RP-009 — Leverage Selection and Higher-Order Production | OR-017, OR-018 | Feasible factorial arms and future-demand evaluation | Fixed production policy and factory generator |
| FIU-RP-010 — IDA and Cross-Substrate Binding | OR-019, OR-023 | Typed architecture description, real heterogeneous bindings and qualification | Compiler mapping and workflow search |
| FIU-RP-011 — Open Contribution Ecosystem | OR-024 | Two trust-domain contribution exchange with scoped rights and revocation | Conventional federated registry |
| FIU-RP-012 — Governed Production Scaling | OR-020, OR-026–028 | Bounded concurrent sandbox, independent gate and capacity stress tests | Conventional quotas, access control and test scheduling |

Contributors may narrow a candidate, combine compatible questions or propose a new identifier. Coordinate identifier assignment before merging; independent repositories may use their own namespaced identifiers. A candidate is not a reservation of a research topic.

## 3. Modular directory convention

For example, a future contribution could use:

```text
relay/
└── FIU-RP-004-Generational-Residual-Localization/
    ├── README.md
    ├── papers/
    ├── specs/
    ├── examples/
    ├── extensions/
    ├── research/
    │   ├── CLAIMS-AND-EVIDENCE.md
    │   ├── TESTABLE-HYPOTHESES.md
    │   ├── OPEN-RESIDUALS-AND-RELAY.md
    │   └── MVP-VALIDATION-ROADMAP.md
    └── figures/
```

Create only the directories needed by the contribution. A single reproducible counterexample with a README may be sufficient. Code, fixtures and reports may be added where necessary. This is a future layout, not an expansion of the v0.1.0 asset inventory.

Each Relay Piece should be independently understandable: state its question, baseline, scope, evidence status, execution instructions where applicable, and remaining limitations. Avoid copying the entire parent repository; cite versioned source assets instead.

## 4. Identity, provenance and inheritance

Maintain a stable relay identifier, revision, contributors, source versions and explicit dependency references. A branch may inherit multiple contributions. Record differential lineage (what was changed) separately from generational lineage (what generated a new asset). Composition and resource dependency relations are separate again; none of these relations alone establishes causation, compatibility or qualification.

Pin a released tag, commit or version DOI when available. A moving branch name is not sufficient for reproducibility. Preserve earlier evidence with its original version; do not silently reinterpret it as evidence for a later revision.

See [SPEC-005](../specs/SPEC-005-Generational-Lineage-and-Mother-Child-Relations.md) and [SPEC-006](../specs/SPEC-006-Multi-Plane-Organization-and-Indexing.md).

## 5. Contribution manifest

A lightweight manifest may be embedded in the Relay README. The following is an illustrative template, not an actual experiment or registration:

```yaml
relay_id: FIU-RP-004
revision: 0.1.0-draft
status: proposed
baseline:
  repository: https://github.com/sizhet/Flow-Intelligence-Units
  version: 0.1.0
  immutable_ref: null  # fill with actual tag/commit/DOI
residuals: [OR-006, OR-007, OR-025]
contributors: []
claims: []
hypotheses: []
source_assets: []
lineage:
  derives_from: []
  generated_by: []
resources: []
comparison:
  baseline: conventional debugging and provenance
  protocol: null
  budget: null
  held_out_tasks: null
evidence:
  artifacts: []
  independent_review: not_performed
qualification: not_evaluated
license_and_permissions: null
remaining_residuals: []
```

Replace placeholders before making reproducibility or reuse claims. Record actual resource versions, permitted scope and evaluation conditions. Do not publish secrets, private traces or restricted data. A manifest is a descriptive record, not a grant of authority.

## 6. Relay workflow

```mermaid
flowchart TD
    A[Localize research residual] --> B[Select perspective and bounded scope]
    B --> C[Pin baseline and define comparison]
    C --> D[Produce contribution and evidence]
    D --> E[Independent qualification]
    E --> F[Qualified within scope]
    E --> G[Rejected or inconclusive]
    F --> H[Integrate, reference or branch]
    G --> I[Preserve counterexamples and limitations]
    H --> J[Register remaining residuals]
    I --> J
    J --> A
```

Independent qualification means evaluation separated from the proposal process to the extent practical, with disclosed evaluator dependencies. It does not imply an existing review institution. Self-tests remain useful but must be identified as such.

## 7. Evidence and comparative evaluation

Use the evidence conventions in [CLAIMS-AND-EVIDENCE](../research/CLAIMS-AND-EVIDENCE.md). Distinguish definitions, proposed architectures, derivations, experiments, hypotheses and open questions. Report synthetic examples as synthetic; record real execution conditions separately. Negative and inconclusive findings are legitimate contributions.

Compare against strong conventional alternatives under matched task scope, resource budget, evaluation criteria and permitted tools. Report lifecycle cost, qualified utility, uncertainty, failure modes and evaluator limitations. Avoid counting correlated observations as independent evidence. Preserve held-out tasks and counterexamples where appropriate.

Use [COMPARATIVE-EFFICIENCY-FRAMEWORK](../research/COMPARATIVE-EFFICIENCY-FRAMEWORK.md) and [SPEC-012](../specs/SPEC-012-Intelligence-Productivity-and-MVP-Evaluation.md). Qualification, authorization and deployment are separate decisions.

## 8. Collective learning contribution objects

| Level | Contribution object |
|---|---|
| CL1 | Results, observations and counterexamples |
| CL2 | Application methods |
| CL3 | Method families |
| CL4 | Generation capabilities |
| CL5 | Generation-learning capabilities |

These are complementary objects, not ranks of contribution quality. A single counterexample may improve multiple generators. Evaluate Generation, Learning, Resource and Composition leverage separately and account for interactions and overhead.

A Relay Piece may contribute to any of the four production learning objects: PL1 Product Learning, PL2 Generator Learning, PL3 Production Organization Learning or PL4 Production Design Learning. These are not mandatory stages.

## 9. Integration, specialization and controlled evolution

A contribution can remain an independent research asset, be referenced by the parent project, be integrated as a compatible extension, or branch into a distinct research program. Integration is not automatic. Evaluate semantic compatibility, dependencies, evidence, licensing, maintenance cost and governance constraints.

For proposed changes, identify affected, demonstrated unaffected and unknown dependencies across the Composition, Generational and Resource planes. Unknown impact must not be treated as safe reuse. A new mother version does not automatically replace or invalidate every child. Retain, patch, specialize or regenerate according to qualified evidence and explicit migration decisions.

See [SPEC-007](../specs/SPEC-007-Shared-Resource-Contracts-and-Dependency-Management.md), [SPEC-008](../specs/SPEC-008-Delta-Aware-Reuse-and-Controlled-Evolution.md) and [SPEC-009](../specs/SPEC-009-Qualification-Evidence-and-Residual-Interfaces.md).

## 10. Independent DOI repositories and open collaboration

A Relay Piece may be developed in an independent repository and released under its own DOI. Provide a stable citation, a versioned relationship to the inherited FIU baseline, and a concise contribution manifest. Use the parent repository as a navigation point rather than a mandatory centralized host.

Shared assets require compatible contracts, valid dependencies, qualification and permission. Neither generational kinship nor open publication automatically authorizes reuse of all underlying resources. Respect applicable licenses, data rights and attribution. Record restrictions and revocation conditions where relevant.

## 11. Suggested first relays

For a lightweight bottom-up engineering start, consider RP-003 (mother–child production), RP-005 (resource and Delta reuse), and RP-004 (residual localization). RP-007 and RP-008 extend the research toward real LLM and agent experiments once evaluation and authorization are established. This is a suggested ordering, not a prerequisite for independent work.

The [implementation guide](../implementation/README.md) and [MVP roadmap](../research/MVP-VALIDATION-ROADMAP.md) provide the proposed M0–M6 engineering sequence. The [research boundaries](../research/RESEARCH-BOUNDARIES-AND-GOVERNANCE.md) remain applicable to all relays.

## 12. Definition of a review-ready Relay Piece

- A bounded question and stable identifier are present.
- Inherited sources and proposed changes are explicit.
- Claims are separated from hypotheses and evidence.
- Evaluation conditions, baselines and limitations are disclosed.
- Reproduction instructions and permitted artifacts are supplied where applicable.
- Compatibility, resource rights and qualification scope are recorded.
- Negative findings and remaining residuals are preserved.

Review-ready does not mean qualified, merged or deployed.

## 13. Navigation and closing perspective

Return to the [README](../README.md), [START-HERE](../START-HERE.md), [CONTENTS](../CONTENTS.md), [GLOSSARY](../GLOSSARY.md), [FUTURE-DIRECTIONS](../FUTURE-DIRECTIONS.md), or [Relay Invitation](../RELAY-INVITATION.md). The [discussion archive](../discussion-archive/README.md) preserves curated intellectual context, not a verbatim transcript.

**Inherit what is useful. Challenge what is uncertain. Qualify what is reusable. Leave the next research residual visible.**

The aim is not merely to accumulate research products, but to investigate how the methods, generators, organizations and design capabilities that produce them can themselves become inheritable objects of collective learning.
