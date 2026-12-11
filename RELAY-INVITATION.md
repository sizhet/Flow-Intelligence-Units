# Relay Invitation — Flow Intelligence Units (FIU)

*From Comparative Flow Structures to Industrialized, Integrated, and Growing Intelligence Production*

**Release target:** v0.1.0  
**Status:** Open research invitation; proposed contribution and review conventions.

## 1. An invitation to collective learning

FIU invites researchers, engineers, domain specialists and independent critics to participate in the investigation of intelligence production as a learnable and evolving process. The project begins with comparative flow structures and extends toward reusable Intelligence Units (IUs), Flow Intelligence Units (FIUs), generational method learning, shared resources, integrated intelligence architecture and open production ecosystems.

The central invitation is not to adopt a complete architecture. It is to identify a meaningful research residual, choose an appropriate perspective, and produce a bounded contribution that others can inspect, challenge, reproduce and inherit.

**From sharing methods to sharing the intelligence that generates methods.**

A qualified method may be useful to many callers. A qualified generator may produce useful methods for a family of tasks. A qualified learning mechanism may improve that generator in response to new evidence. Whether these forms of sharing yield comparative advantages is an empirical question, not a premise of participation.

## 2. What is open for relay?

The five research tracks described in [README](README.md) are complementary entry points. Contributors may work on one local mechanism without accepting every broader hypothesis.

| Track | Contribution opportunity |
|---|---|
| I — Structural Unification | Test whether common contracts preserve native flow semantics and reduce integration cost. |
| II — Generational Intelligence | Investigate Mother–Child FIUs, dual lineages and competing explanations of shared residuals. |
| III — Collective Learning Leverage | Measure generation, learning, resource and composition leverage, including interactions and overhead. |
| IV — Industrialized Intelligence Production | Investigate qualified productivity, IIA, IDA, cross-substrate binding and production learning. |
| V — Agent Ecosystem Integration | Extract durable capabilities from authorized agent traces and compare open integration approaches. |

See [START-HERE](START-HERE.md) for reader-specific routes and [FUTURE-DIRECTIONS](FUTURE-DIRECTIONS.md) for strategic research horizons.

## 3. Professional entry points

| Contributor perspective | Suggested starting contribution |
|---|---|
| Structural or symbolic AI researcher | Counterexample to a proposed common flow representation; typed semantics or qualification rule. |
| Method learning researcher | Generator-family experiment with held-out tasks and controlled repair. |
| Software or database engineer | Minimal versioned registry, dependency-aware cache or SQL provenance query. |
| LLM researcher | Real G0–G6 active distillation study with a frozen evaluator. |
| Agent developer | Authorized trace extraction and independent caller qualification. |
| Domain specialist | Native solver or workflow baseline; realistic failure cases and utility criteria. |
| Production or EDA researcher | Typed architecture specification and bounded synthesis or binding comparison. |
| Evaluation or governance specialist | Independent gate, fault injection, evidence audit or negative result. |
| Research archivist or educator | Traceable conceptual clarification, reproducibility guide or terminology correction. |

These are perspectives, not exclusive roles. A contributor can combine them or introduce a new one with an explicit scope.

## 4. Candidate Relay Pieces

The following portfolio inherits the identifiers and scope from [Open Residuals and Relay](research/OPEN-RESIDUALS-AND-RELAY.md). These are proposed packages, not assigned projects or completed implementations.

| Candidate | Residuals | Minimum deliverable | Strong comparator |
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

A contributor may narrow a package, branch it, or propose a new residual. Preserve the source identifier and explain the difference. Do not silently redefine an existing package.

## 5. Recommended first experiments

Four laboratories offer particularly useful entry points:

- [EX-005 — Mother FIU and Child Method Family](examples/EX-005-Mother-FIU-and-Child-Method-Family.md): extend a deterministic generator to held-out tasks and independently qualify its children.
- [EX-007 — Shared Tool and Intermediate Result Reuse](examples/EX-007-Shared-Tool-and-Intermediate-Result-Reuse.md): compare qualified reuse with independent computation, including invalidation and maintenance costs.
- [EX-010 — LLM Implicit Mother Method Distillation](examples/EX-010-LLM-Implicit-Mother-Method-Distillation-Lab.md): replace the hand-authored reference fixture with actual model runs and independent assessment.
- [EX-011 — Agent-to-FIU Extraction and Reuse](examples/EX-011-Agent-to-FIU-Extraction-and-Reuse-Lab.md): replace synthetic traces with authorized observable executions and test extracted assets with new callers.

EX-006 and EX-008 provide follow-up laboratories for generational residual localization and Delta-aware recomputation. EX-012 offers a small integration kernel. None of these reference examples establishes full-system superiority or proves an internal LLM mechanism.

## 6. The Relay Piece organization pattern

A Relay Piece is a self-contained, incrementally inheritable research package. The following is a suggested future layout, not a set of additional files required for v0.1.0:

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

A small correction may need only a README, a patch and a test. Add directories only when the contribution requires them. Record source release, relevant contracts, dependencies, evidence and remaining residuals. A separate repository is equally acceptable when independent ownership, release cadence or scope warrants it; provide a stable reference and compatible manifest rather than duplicating assets unnecessarily.

## 7. Contribution manifest

The following template follows the research contribution contract. Populate fields with actual records; empty fields do not confer qualification or authorization.

```yaml
relay_id: FIU-RP-004
revision: 1
status: proposed
residual_refs: [OR-006, OR-007, OR-025]
claim_refs: []
hypothesis_refs: [H04]
source_release: v0.1.0
perspective: generational_fault_localization
protocol_ref: null
baseline_refs: []
artifact_refs: []
evidence_refs: []
counterexample_refs: []
dependency_refs: []
known_limitations: []
sharing_scope: local
license_ref: null
authorization_ref: null
review_status: not_reviewed
```

Include contributor attribution where appropriate, immutable artifact versions, execution environment, input provenance, reproduction instructions and expected versus observed outcomes. For model studies, record model identifiers, accessible configuration, prompts, tool budgets and evaluator versions. For restricted inputs, publish only authorized abstractions and explicitly describe reproducibility limits. Never request private model reasoning or unrestricted agent logs.

## 8. From research residual to qualified contribution

```mermaid
flowchart TD
    A[Identify a research residual] --> B[Frame scope and competing explanations]
    B --> C[Declare baseline and evaluation protocol]
    C --> D[Produce bounded artifact or experiment]
    D --> E[Independent review]
    E --> F{Evidence supports scoped claim?}
    F -->|Yes| G[Admit qualified contribution]
    F -->|No or uncertain| H[Archive negative or inconclusive evidence]
    G --> I[Expose remaining residuals]
    H --> I
    I --> A
```

Independent review is a proposed admission requirement for qualified claims, not a claim that a review service already exists. Preserve the original evidence when a revision is made. A completed Relay Piece may remain inconclusive, and a negative result may be more informative than a successful demonstration.

## 9. Evidence and comparative evaluation

Use [Claims and Evidence](research/CLAIMS-AND-EVIDENCE.md), [Structural Claims Registry](research/STRUCTURAL-CLAIMS-REGISTRY.md), and [Testable Hypotheses](research/TESTABLE-HYPOTHESES.md) to identify what a contribution actually supports. Distinguish definitions, proposed architecture, derivations, experiments, hypotheses and open questions.

Compare against strong conventional alternatives, not deliberately weakened baselines. The proposed baseline ladder B0–B4 spans native/direct approaches, conventional workflows or factories, IU/FIU contracts, generational and resource organization, and controlled residual-driven learning. Select meaningful comparisons and report the reason for exclusions.

Predeclare utility, practical effect margins, mandatory gates, budgets, test splits and uncertainty treatment. Include qualification, integration, execution, organization, learning, maintenance and governance costs alongside generation costs. Do not infer statistical independence from repeated outputs sharing a generator, dataset or evaluator. A deterministic test supports only its tested scope.

See [Comparative Efficiency Framework](research/COMPARATIVE-EFFICIENCY-FRAMEWORK.md), [Baselines and Related Work](research/BASELINES-AND-RELATED-WORK.md), and [SPEC-012](specs/SPEC-012-Intelligence-Productivity-and-MVP-Evaluation.md).

## 10. Five complementary levels of collective learning

| Level | Shareable contribution |
|---|---|
| CL1 | Results and observations, including failures and counterexamples. |
| CL2 | Application methods with qualified scope and contracts. |
| CL3 | Method families with variation and applicability evidence. |
| CL4 | Generation capabilities that produce candidate methods. |
| CL5 | Generation-learning capabilities that improve production in response to evidence. |

These levels are not a ranking of contributor merit. Sharing a trustworthy counterexample at CL1 may improve many CL4 generators. A CL5 contribution does not bypass qualification of its generated methods.

The four candidate leverage mechanisms — Generation, Learning, Resource and Composition — may interact. Measure incremental and combined effects without double counting. The collective ecosystem should preserve competing methods where evidence does not justify consolidation.

## 11. Inheritance, lineage and shared resources

Use the Composition Plane to describe how contributions fit together, the Generational Plane to record production relationships, and the Resource Plane to describe actual dependencies and reusable assets. Differential Lineage records revisions and transformations across these views; Generational Lineage records production events. Neither establishes causal validity by itself.

A contribution can promote a local resource to a broader sharing scope only after compatibility, qualification, authorization and lifecycle obligations have been assessed. Shared ancestry does not grant reuse rights. Delta-aware reuse must distinguish affected, unaffected and unknown dependencies. A new Mother FIU revision does not automatically replace previously qualified children.

See [SPEC-005](specs/SPEC-005-Generational-Lineage-and-Mother-Child-Relations.md), [SPEC-007](specs/SPEC-007-Shared-Resource-Contracts-and-Dependency-Management.md), [SPEC-008](specs/SPEC-008-Delta-Aware-Reuse-and-Controlled-Evolution.md), and [SPEC-010](specs/SPEC-010-Generational-Feedback-and-Collective-Learning.md).

## 12. Open ecosystem and governance

Participation should be possible across independent repositories, institutions and computational substrates. A contribution may be an external reference, an adapter, an independently replicated result or a critique. A centralized execution platform is not required.

Separate registration, compatibility, qualification, authorization and deployment. Preserve attribution and license obligations. Obtain permission before collecting or redistributing traces, datasets or credentials. Do not connect experimental recursive generators to unrestricted external actions. Apply explicit resource budgets, termination conditions, independent gates and reconciliation of uncertain external effects. Stop or narrow experiments when required permissions or safety conditions are absent.

The proposed governance conventions are not security certification. See [Research Boundaries and Governance](research/RESEARCH-BOUNDARIES-AND-GOVERNANCE.md) and [EXT-008](extensions/EXT-008-Governance-of-Recursive-and-Industrialized-Intelligence-Production.md).

## 13. How to initiate a relay

Once the repository is publicly available, use its supported contribution channels, such as a GitHub issue, pull request, or an independently maintained repository with a stable reference. Begin with a short proposal describing the residual, perspective, baseline, intended artifact, estimated effort, dependencies and stopping conditions. Do not assume a response deadline, funding, automatic acceptance or maintainer review capacity.

A useful initial contribution may be a single reproducible counterexample. Prefer a small, complete research loop over an expansive unqualified implementation. Preserve the distinction between proposed, investigated, partially addressed and resolved-in-scope residuals.

## 14. Research inheritance and the next relay

The [discussion archive](discussion-archive/README.md) preserves the conceptual development of FIU through curated research records. It is not a verbatim transcript. Contributors may challenge the original assumptions, improve the terminology or propose alternative architectures. Record the semantic Delta and its consequences rather than silently rewriting the inherited concepts.

The long-term research opening is to learn not only intelligence products and their generators, but also their production organization and design methods. Whether such learning scales efficiently and safely remains open. Multi-substrate Technology Evolution (MTE), Integrated Intelligence Architecture (IIA) and Intelligence Design Automation (IDA) are proposed research directions, not established routes to ASI.

**Inherit what is useful. Challenge what is uncertain. Qualify what is reusable. Leave the next research residual visible.**

## 15. Navigation

- [README](README.md) — research vision
- [START-HERE](START-HERE.md) — professional entry routes
- [CONTENTS](CONTENTS.md) — asset inventory
- [GLOSSARY](GLOSSARY.md) — canonical terminology
- [FUTURE-DIRECTIONS](FUTURE-DIRECTIONS.md) — strategic research directions
- [MVP Validation Roadmap](research/MVP-VALIDATION-ROADMAP.md) — M0–M6
- [Relay directory](relay/README.md) — proposed contribution organization
- [Implementation directory](implementation/README.md) — proposed engineering entry

*Release boundary: this invitation describes proposed research participation conventions. It introduces no new experimental results, allocated projects, guaranteed review process or validated productivity claims.*
