# Flow Intelligence Units (FIU)

## From Comparative Flow Structures to Industrialized, Integrated, and Growing Intelligence Production

**Structural Intelligence (SI) Research Program · v0.1.0**  
**Status:** Specification-first research proposal, executable reference examples, and open validation program.

![FIU research architecture](figures/Fig-001-Flow-Intelligence-Units-Research-Architecture.png)

*Figure 1. Proposed research architecture. Architectural relationships and anticipated advantages are not evidence of validated system-level performance.*

[Start Here](START-HERE.md) · [Contents](CONTENTS.md) · [Glossary](GLOSSARY.md) · [Figures](FIGURE-INDEX.md) · [Research Relay](RELAY-INVITATION.md)

## 1. Research vision

How can intelligence move from discovering individual solutions toward producing, composing, qualifying, sharing, and learning the capabilities that produce solutions?

FIU begins with a comparative study of four existing SI research directions: Calling Paths, Method Learning and Generative Methods, Market Informetrics, and Trajectory Channel Intelligence. Their common organizational requirements motivate a reusable intelligence-unit abstraction without requiring their native semantics to become identical.

The larger research question is the **evolution of the mode of intelligence production**. A method may be a product; a method generator may be a means of production; and a qualified generation capability may itself become a product and a learning object. Production organization and architecture design may, in turn, become objects of method learning.

This is a proposed research direction, not a claim that industrialized intelligence production has already been achieved or that it necessarily leads to artificial superintelligence (ASI).

## 2. Comparative starting point

| Flow family | Native organization | Candidate common intelligence |
|---|---|---|
| Calling Paths | Calls, SOS transitions, branches and recursive subpaths | Localization, selection, execution and recovery |
| Method Learning | Framing, proposal, execution, qualification and archival | Candidate generation and residual-driven learning |
| Market Informetrics | Event sequences, perspective-dependent encoding, evidence and triggering | Method selection, qualification and controlled branching |
| Trajectory Channel Intelligence | Ordered observations, continuous geometry, cross-sections and channels | Channel construction, localization, switching and evolution |

The comparison identifies three complementary levels: step/transition semantics, per-node intelligence, and whole-flow intelligence. Whole-flow capability requires its own evaluation; it cannot be inferred merely from the capabilities of individual nodes.

FIU accommodates linear, conditional, parallel, recursive, event-driven, continuous and hybrid flows. In particular, trajectory geometry must not be reduced to a discrete calling path at the expense of its native semantics.

See [FIU-002](papers/FIU-002-Comparative-Analysis-of-Flow-Intelligence.md) and [SPEC-002](specs/SPEC-002-FIU-Structure-and-Flow-Semantics.md).

## 3. Intelligence Units and Flow Intelligence Units

An **Intelligence Unit (IU)** is an identifiable, callable, composable, and evaluable organizational unit of intelligence capability, potentially supporting learning, adaptation, and evolution across different computational substrates.

A **Flow Intelligence Unit (FIU)** is an Intelligence Unit whose capability is realized through the organization, coordination, generation, execution, or evolution of a flow of interacting intelligence activities.

| Concept | Primary role |
|---|---|
| CCC | Structural representation, comparison and localization |
| IU | Identifiable capability and calling contract |
| FIU | Flow-organized intelligence capability |
| Brain Unit (BU) | Professional architectural division of intelligence responsibilities |
| Agent | Autonomous or semi-autonomous actor operating under goals and permissions |

These abstractions may overlap in implementation but are not interchangeable. An Agent may contain FIUs; an FIU may call an Agent; an Agent capability may be encapsulated as an IU. An IU need not be adaptive or self-learning. A fixed algorithm can implement a valid capability contract.

Recursive composition permits nodes, transitions, subflows and entire systems to become callable units at appropriate granularities. Granularity Relay concerns choosing and changing that granularity under task, cost and qualification constraints.

A flow schema, instantiated flow, execution trace and flow family are distinct objects. A trace is evidence for a candidate method, not automatically a reusable method.

See [FIU-003](papers/FIU-003-Intelligence-Units-and-Flow-Intelligence-Units.md), [FIU-004](papers/FIU-004-Recursive-Composition-and-Multi-Granularity-Intelligence.md) and [SPEC-001](specs/SPEC-001-IU-Identity-and-Capability-Contract.md).

## 4. Dual-level method intelligence

FIU distinguishes the intelligence that produces methods from the intelligence that applies them.

```mermaid
flowchart LR
    T[Task family and constraints] --> M[MG-FIU: frame and propose]
    M --> Q[Independent qualification]
    Q -->|Admitted| A[Versioned method artifact]
    A --> B[Bind and activate AM-FIU]
    B --> E[Execute and evaluate]
    E --> R[Evidence and residuals]
    R --> L[Localize learning target]
    L --> M
    L --> B
    Q -->|Rejected or inconclusive| R
```

- **MG-FIU:** Method Generation FIU, responsible for producing candidate method artifacts and coordinating their qualification and archival.
- **AM-FIU:** Application Method FIU, responsible for applying a method under its declared scope.
- **GM-FIU:** Generative Method FIU, a subset of AM-FIU whose application dynamically generates plans, paths, actions or other task-level structures.

A generated method is not necessarily a generative method. A generation process is itself a method and may become a learning object.

See [FIU-005](papers/FIU-005-Dual-Level-Method-Intelligence.md) and [SPEC-004](specs/SPEC-004-Method-Generation-and-Application-Interfaces.md).

## 5. Mother–Child FIUs and generational learning

Mother FIU and Child FIU designate relative generating and generated roles, not intelligence ranks. A child may become a mother in another generation event; multiple sources may contribute to a generated artifact.

Two lineages must remain distinct:

- **Differential Lineage:** an artifact is transformed into another version or variant.
- **Generational Lineage:** a generation capability produces another artifact.

Both may coexist in a typed, versioned provenance graph. Neither proves causality or transfers qualification automatically. Updating a mother does not automatically invalidate or replace existing children.

Generational Residual Localization investigates whether repeated child failures originate in a local method, a common generator, a shared resource, an evaluator, an environment, or interacting causes. Two-Ways CCC and controlled Delta experiments within CDE provide candidate mechanisms for distinguishing these explanations.

Learn the child when evidence supports a local cause; learn the mother when evidence supports a shared generational cause; learn the localization method when the diagnosis itself repeatedly fails.

See [FIU-006](papers/FIU-006-Mother-Child-FIU-and-Recursive-Generation.md), [FIU-007](papers/FIU-007-Differential-and-Generational-Lineages.md), [FIU-008](papers/FIU-008-Generational-Residual-Localization-and-Method-Learning.md).

## 6. Three organizational planes and shared resources

| Plane | Organizing question |
|---|---|
| Composition Plane | What is composed, called or coordinated? |
| Generational Plane | What produced this capability, and under which generation event? |
| Resource Plane | Which versioned resources are used, shared or depended upon? |

These are complementary logical views, not a requirement for three physical databases. Differential evolution cuts across all three.

The Shared Resource Plane (SRP) is the shared portion of the Resource Plane. It supports tools, intermediate results, structural resources, methods, evidence, learning resources, governance resources and execution resources. Sharing may occur within a family, across families or through federated organization.

Generational kinship creates reuse opportunities; qualified compatibility determines admissibility. Resource promotion broadens qualified sharing scope, while specialization creates a variant for particular requirements. Neither automatically transfers permissions or qualification.

Delta-aware reuse localizes affected, unaffected and unknown dependencies. Reuse requires compatibility, dependency validity, qualification, authorization, freshness and integrity. Unknown impact must not be silently classified as unaffected. Internal rollback does not guarantee reversal of external effects.

See [FIU-009](papers/FIU-009-Multi-Plane-Organization-of-Intelligence-Units.md), [SPEC-007](specs/SPEC-007-Shared-Resource-Contracts-and-Dependency-Management.md) and [SPEC-008](specs/SPEC-008-Delta-Aware-Reuse-and-Controlled-Evolution.md).

## 7. Four collective learning leverage mechanisms

| Mechanism | Candidate advantage |
|---|---|
| Generation Leverage | Amortize the cost of producing methods through shared generators |
| Learning Leverage | Use cross-child evidence to improve shared generation capabilities |
| Resource Leverage | Reuse qualified tools and intermediate results |
| Composition Leverage | Reuse compatible components, subflows and architectures |

The mechanisms may reinforce, overlap or constrain one another. Their advantages must be measured jointly and separately against competent baselines, not assumed additive.

Collective learning may share results (CL1), application methods (CL2), method families (CL3), generation capabilities (CL4), or generation-learning capabilities (CL5). These are sharing levels, not mandatory maturity stages.

**From sharing methods to sharing the intelligence that generates methods.**

See [FIU-012](papers/FIU-012-Collective-Generational-Learning-and-Comparative-Leverage.md), [EX-009](examples/EX-009-Collective-Learning-Leverage-Experiment.md) and the [Comparative Efficiency Framework](research/COMPARATIVE-EFFICIENCY-FRAMEWORK.md).

## 8. Industrialized intelligence production

![Candidate production modes](figures/Fig-013-From-Artisanal-Discovery-to-Industrialized-Intelligence.png)

*Figure 13. Conceptual production-mode comparison; the canonical classification is specified in FIU-013.*

FIU-013 proposes seven coexisting production modes:

| Mode | Organization |
|---|---|
| P0 | Artisanal discovery |
| P1 | Tool-assisted generation |
| P2 | Componentized production |
| P3 | Flow-organized production |
| P4 | Generational production |
| P5 | Integrated production |
| P6 | Growing production |

Industrialization of Method Generation is a nearer-term engineering objective; Industrialization of Intelligence Production is the broader research perspective. Existing synthesis, compilers, workflow systems, AutoML and meta-learning already address important parts of this space. FIU proposes an integration and learning framework, not a claim of exclusive invention.

**Intelligence Stock** denotes accumulated intelligence assets. **Intelligence Productivity** is qualified utility divided by total lifecycle cost. **Intelligence Production Learning** concerns improving the production mechanisms themselves.

Lifecycle cost includes generation, qualification, integration, execution, organization, learning, maintenance and governance. Hard safety or authorization failures cannot be offset by higher productivity. Stock growth does not imply productivity growth.

Seven engineering scaling dimensions are substrate, generation, qualification, composition, resource, learning and collective scaling. Generation throughput alone is insufficient: qualification and governance capacity must also scale.

See [FIU-013](papers/FIU-013-From-Artisanal-Discovery-to-Industrialized-Method-Generation.md), [FIU-014](papers/FIU-014-Intelligence-Productivity-and-Generational-Scaling.md) and [SPEC-012](specs/SPEC-012-Intelligence-Productivity-and-MVP-Evaluation.md).

## 9. Integrated Intelligence Architecture and Intelligence Design Automation

**IIA** is the intelligence architecture being designed. **IDA** is the capability for designing, generating, binding, qualifying and optimizing that architecture.

EDA provides an engineering analogy, not a claim of physical equivalence:

| EDA inspiration | Candidate IDA counterpart |
|---|---|
| Standard cells | IU capability library |
| IP cores | FIU and method-family library |
| Hardware description | Intelligence architecture description |
| Synthesis | Flow and architecture generation |
| Placement and routing | Substrate binding and resource allocation |
| Verification | Independent qualification |
| SoC and chiplets | Hierarchical and federated composition |

Production automation, architecture generation and architecture learning are distinct research objects. Recursive IDA must remain bounded and independently governed.

See [FIU-015](papers/FIU-015-Integrated-Intelligence-and-Design-Automation.md) and [EXT-003](extensions/EXT-003-Intelligence-Design-Automation-and-EDA-Inspired-Engineering.md).

## 10. LLMs as potential production pioneers

LLMs may already exhibit functional capabilities relevant to industrialized intelligence production. FIU-016 distinguishes knowledge, application-method, composition, method-generation and production-organization learning (L1–L5). These are analytical categories, not identified neural layers.

Implicit Mother Method Learning is a hypothesis about transferable method-generation behavior. It must be distinguished from retrieval, memorization, in-context adaptation, generation speed and persistent learning.

The proposed active distillation protocol G0–G6 frames a task family and independent validators, obtains individual LLM methods, abstracts a candidate mother, implements an explicit FIU, tests unseen tasks, compares direct LLM and FIU-assisted production, and iterates through residual-driven updates. Behavioral evidence cannot establish a particular internal neural mechanism.

Bidirectional distillation may use explicit FIUs to support LLM context, retrieval, tools or separately governed parameter learning. These mechanisms must not be conflated.

See [FIU-016](papers/FIU-016-LLM-as-a-Potential-Pioneer-of-Intelligence-Production.md), [EX-010](examples/EX-010-LLM-Implicit-Mother-Method-Distillation-Lab.md) and [EXT-005](extensions/EXT-005-Bidirectional-Distillation-between-LLM-and-FIU.md).

## 11. Open Agent ecosystems and MTE

Agent exploration can supply diverse candidate methods and observable evidence. FIU is intended to complement, not replace, Agent ecosystems. Structural, generational, resource, learning and integration residuals motivate the proposed integration.

Agent-to-FIU Distillation distinguishes activity-to-IU, flow-to-FIU and generational-to-MG-FIU extraction. An Agent Builder may become a candidate Mother FIU, subject to independent qualification. Open adapters, versioned contribution manifests and scoped permissions support federated collective learning without requiring centralized ownership or disclosure of raw private traces.

**MTE — Multi-substrate Technology Evolution** — provides a broader perspective: LLM proposal, SI organization, SQL in-situ data processing, numerical computation, symbolic verification and Agent runtime may complement one another while preserving qualified capability contracts across bindings.

Four production-learning objects are PL1 product learning, PL2 generator learning, PL3 production organization learning and PL4 production design learning. Production, learning and governance capabilities should co-grow. Potential ASI pathways remain open hypotheses, not predicted outcomes.

See [FIU-017](papers/FIU-017-MTE-and-Growing-Intelligence-Production-Systems.md), [FIU-018](papers/FIU-018-From-Agentic-Exploration-to-Structured-Intelligence-Production.md), [FIU-019](papers/FIU-019-Agent-to-FIU-Distillation-and-Integration.md) and [FIU-020](papers/FIU-020-Open-Agent-Ecosystems-and-Collective-Intelligence-Production.md).

## 12. Five research tracks

| Track | Papers | Focus |
|---|---|---|
| I | FIU-001–004 | Structural unification |
| II | FIU-005–008 | Generational intelligence |
| III | FIU-009–012 | Collective learning leverage |
| IV | FIU-013–017 | Industrialized intelligence production |
| V | FIU-018–020 | Agent ecosystem integration |

## 13. Repository organization

```text
Flow-Intelligence-Units/
├── papers/                 # 20 research papers
├── specs/                  # 12 proposed engineering specifications
├── examples/               # 12 reference labs
├── extensions/             # 8 research extensions
├── research/               # 8 evidence and validation documents
├── discussion-archive/     # 5 intellectual-history documents
├── figures/                # 20 research illustrations
├── implementation/        # implementation entry point
├── relay/                 # collective research entry point
└── root navigation and release assets
```

The [Contents](CONTENTS.md) provides the full file index. Specifications describe proposed contracts; examples are reference kernels, not a complete production system.

## 14. MVP and validation roadmap

| Milestone | Candidate deliverable |
|---|---|
| M0 | Strong conventional baselines and frozen task fixtures |
| M1 | IU/FIU identity, contracts and flow representation |
| M2 | Mother–Child generation and versioned lineage |
| M3 | Shared resources and Delta-aware dependency management |
| M4 | Generational residual localization and controlled learning |
| M5 | Live LLM and Agent distillation experiments |
| M6 | Collective production productivity and governance evaluation |

A Python and SQLite reference implementation is proposed. Start with small reproducible kernels rather than a comprehensive platform. Prioritized entry points are [EX-005](examples/EX-005-Mother-FIU-and-Child-Method-Family.md), [EX-007](examples/EX-007-Shared-Tool-and-Intermediate-Result-Reuse.md), [EX-006](examples/EX-006-Generational-Residual-and-Mother-Method-Repair.md), [EX-010](examples/EX-010-LLM-Implicit-Mother-Method-Distillation-Lab.md), [EX-011](examples/EX-011-Agent-to-FIU-Extraction-and-Reuse-Lab.md) and [EX-012](examples/EX-012-Integrated-Intelligence-Production-MVP.md).

The roadmap separates functional correctness, comparative advantage and governance acceptance. See [MVP Validation Roadmap](research/MVP-VALIDATION-ROADMAP.md) and [Implementation](implementation/README.md).

## 15. Evidence and research boundaries

This repository distinguishes definitions, proposed architectures, mathematical derivations, executed reference experiments, testable hypotheses and open questions. Reference examples use bounded synthetic fixtures; their results do not establish real-world performance, live LLM distillation, independent replication or system-level validation.

For example, a synthetic cost model compares independent production costing 600 units with shared generation costing 420 units for 30 tasks under explicitly assumed costs. This yields 30% cost savings and approximately 42.9% higher productivity **only under equal qualified utility and the stated assumptions**. It is not a measured deployment result.

The H01–H10 research hypotheses cover common flow semantics, contract integration, generational efficiency, residual learning, resource reuse, incremental computation, collective learning, LLM distillation, Agent extraction and production learning. Comparators should include strong existing workflows, factories, caches, incremental engines, and Agent frameworks where relevant. Use matched budgets, held-out tasks, independent evaluators and explicit uncertainty.

- [Claims and Evidence](research/CLAIMS-AND-EVIDENCE.md)
- [Structural Claims Registry](research/STRUCTURAL-CLAIMS-REGISTRY.md)
- [Testable Hypotheses](research/TESTABLE-HYPOTHESES.md)
- [Baselines and Related Work](research/BASELINES-AND-RELATED-WORK.md)
- [Research Boundaries and Governance](research/RESEARCH-BOUNDARIES-AND-GOVERNANCE.md)

Illustrations are conceptual. Canonical terminology, qualification rules and evidence status are governed by the versioned papers, specifications and research registry. Registration, compatibility, qualification, authorization and deployment are separate decisions. Governance intelligence does not confer governance authority.

## 16. Discussion Archive and intellectual inheritance

The [Discussion Archive](discussion-archive/README.md) preserves the intellectual development of the research, not only its final formulations:

- [Research Discussion](discussion-archive/2026-12-10-RESEARCH-DISCUSSION.md)
- [Concept Evolution](discussion-archive/CONCEPT-EVOLUTION.md)
- [Key Insights and Consensus](discussion-archive/KEY-INSIGHTS-AND-CONSENSUS.md)
- [Open Research Questions](discussion-archive/OPEN-RESEARCH-QUESTIONS.md)

These are curated and reconstructed records, not a verified verbatim transcript. Discussion consensus is local and provisional, not scientific-community consensus or experimental proof. Provenance and evidence status must remain distinct.

Preserve the research results, the evolution of the ideas that produced them, and the residuals that invite the next contribution.

## 17. Collective Learning Relay

Contributions are welcome in the form of independent implementations, counterexamples, stronger baselines, qualification methods, resource contracts, cross-substrate bindings, and new research branches. A negative result is valuable when its scope, evidence and reproducibility are clear.

A contribution should identify its target claim or residual, baseline and versions, proposed Delta, test conditions, evidence, limitations and applicable permissions. Preserve prior versions and record supersession rather than silently rewriting history.

See [Open Residuals and Relay](research/OPEN-RESIDUALS-AND-RELAY.md), [Future Directions](FUTURE-DIRECTIONS.md), [Relay Invitation](RELAY-INVITATION.md) and [Relay Entry Point](relay/README.md).

## 18. Related SI research programs

FIU inherits and connects research directions rather than replacing them:

- [Method Evolution and Transfer](https://github.com/sizhet/Method-Evolution-and-Transfer)
- [Dynamic Growing Method Learning and Iterative Localization](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization)
- [Imitation-Based Method Transfer](https://github.com/sizhet/Imitation-Based-Method-Transfer)
- [Growing Rule and Method Intelligence](https://github.com/sizhet/Growing-Rule-and-Method-Intelligence)
- [Language-Mediated Structural Intelligence](https://github.com/sizhet/Language-Mediated-Structural-Intelligence)
- [Market Informetrics and Structural Intelligence](https://github.com/sizhet/Market-Informetrics-and-Structural-Intelligence)
- [Residual and Directional Intelligence](https://github.com/sizhet/Residual-and-Directional-Intelligence)

See the related-work document for broader conventional research baselines. The links above identify research-program relationships, not independent endorsements or evidence of comparative superiority.

## 19. Citation, release and license

Consult [CITATION.cff](CITATION.cff) for citation metadata, [CHANGELOG](CHANGELOG.md) for version history, [Release Notes](GitHub-Release-Notes-v0.1.0.md) for release scope, and [LICENSE](LICENSE) for applicable terms. DOI metadata should be taken from the actual archived release; no unassigned DOI is asserted here.

DOI: 10.5281/zenodo.25145456

---

## 20. DBM-SI Series Navigation

See:\
[./research/DBM-SI-Series-of-gitHub-Repositories/DBM-SI-Series-of-gitHub-Repositories.md](./research/DBM-SI-Series-of-gitHub-Repositories/DBM-SI-Series-of-gitHub-Repositories.md)

---

## 21. Closing perspective

From learning methods to learning method generators; from sharing methods to sharing production capabilities; from assembling intelligence systems to learning how to design them.

FIU invites research into these transitions through concrete contracts, bounded experiments, comparative evaluation and open collective learning. The objective is not uncontrolled proliferation of intelligence artifacts, but the qualified, economical and governed growth of useful intelligence production capabilities.

