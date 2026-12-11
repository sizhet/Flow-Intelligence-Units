# FIU Glossary

**Flow Intelligence Units (FIU)** — v0.1.0  
**Role:** Canonical terminology reference for the FIU research program  
**Status:** Proposed research vocabulary and engineering conventions; not a certification of empirical claims.

This glossary fixes the intended meanings of terms within this repository. Definitions are local to the FIU research program unless otherwise stated. The specifications govern implementation requirements; papers explain motivation; the research registry governs evidence status. A defined term is not evidence that its proposed capability exists or improves performance.

## 1. Foundational intelligence objects

| Term | Canonical meaning and boundary |
|---|---|
| SI — Structural Intelligence | The broader research program concerned with structural expression, organization, comparison, computation and growing intelligence. Do not expand SI as Structured Intelligence. |
| IU — Intelligence Unit | An identifiable, callable, composable and evaluable organizational unit of intelligence capability, potentially supporting learning, adaptation and evolution across different computational substrates. A fixed algorithm can realize an IU; self-learning is not mandatory. |
| FIU — Flow Intelligence Unit | An IU whose capability is realized through the organization, coordination, generation, execution or evolution of a flow of interacting intelligence activities. Do not expand FIU as Functional Intelligence Unit. |
| CCC | Inherited SI structural expression and computational organization primitive supporting comparison and localization. CCC may describe an IU, flow, evidence or resource; it is not automatically a callable capability. This glossary does not redefine the inherited CCC vocabulary. |
| BU — Brain Unit | Professional functional division within an intelligence architecture; not necessarily a single IU or FIU. |
| Agent | Autonomous or semi-autonomous acting entity. An Agent may contain FIUs, call FIUs or be exposed through an IU contract; an FIU may call an Agent. Neither term implies the other. |
| UTN — Universal Type and Name | Semantic naming and type organization descriptor. A UTN match is a localization aid, not proof of identity, equivalence or compatibility. |
| Capability contract | Versioned description of inputs, outputs, scope, constraints, preconditions, postconditions, state, effects, authorization and evaluation requirements. |
| Implementation | Concrete realization of a capability on a substrate. Several implementations may realize the same contract within qualified scope. |
| Binding | Selection and configuration of a particular implementation and dependencies for execution. Binding is distinct from registration, qualification and authorization. |
| Intelligence asset | Identifiable, versioned artifact or capability that may be retained, evaluated and reused. Candidate assets must not be represented as qualified assets. |

Authority: [FIU-003](papers/FIU-003-Intelligence-Units-and-Flow-Intelligence-Units.md), [SPEC-001](specs/SPEC-001-IU-Identity-and-Capability-Contract.md).

## 2. Flow semantics and granularity

| Term | Meaning |
|---|---|
| Flow | Organization of interacting activities and transitions, potentially including continuous dynamics, not merely a linear list of steps. |
| Flow schema | Reusable structural description of permitted activities, transitions and constraints. |
| Flow instance | A particular realization or binding of a schema to a task and context. |
| Execution trace | Observed execution record. A trace is evidence, not automatically a reusable method. |
| Flow family | Related flows organized by qualified commonality and relevant variation. |
| Step/Transition Intelligence | Capability associated with individual activities and transitions. |
| Per-Node Intelligence | Local decision capability, including localization, candidate selection, branching, switching and controlled experimentation. |
| Whole-Flow Intelligence | Goal-directed coordination, constraint management, recovery and evaluation across the flow. Its utility requires whole-flow evidence. |
| Recursive composition | Organization of capabilities at multiple granularities: node, transition, subflow, whole flow and composite system. |
| Granularity Relay | Selection or transition between useful capability granularities; prefer the coarsest sufficient admissible unit, subject to evidence and cost. |
| Calling Path | Organized sequence or network of capability calls; not synonymous with a private chain of thought. |
| Trajectory Channel | Geometric or hybrid organization of trajectories, cross-sections and admissible passage regions. Continuous geometry must not be discarded merely to fit a discrete workflow. |
| Perspective | Explicit viewpoint determining relevant representation, comparison, constraints or evaluation. Perspective changes may require requalification. |

Supported flow families include linear, conditional, parallel, recursive, event-driven, continuous and hybrid flows. These categories may overlap. The three intelligence levels are not mandatory maturity stages.

Authority: [FIU-002](papers/FIU-002-Comparative-Analysis-of-Flow-Intelligence.md), [SPEC-002](specs/SPEC-002-FIU-Structure-and-Flow-Semantics.md), [SPEC-003](specs/SPEC-003-Recursive-Composition-and-Calling-Interfaces.md).

## 3. Method and generational intelligence

| Term | Meaning |
|---|---|
| Method | Reusable organization of activities for a specified class of problems, with explicit applicability and evaluation conditions. |
| Method artifact | Recorded candidate or qualified method description; not necessarily executable. |
| Method Learning | Learning or improving methods, their selection, composition, generation or organization, rather than only adjusting parameters. |
| MG-FIU — Method Generation FIU | FIU that frames, proposes, qualifies and archives method candidates through a generation process. Qualification decisions must remain appropriately independent. |
| AM-FIU — Application Method FIU | FIU that localizes, selects, executes and evaluates a method in an application context. |
| GM-FIU — Generative Method FIU | Application Method FIU that dynamically generates plans, paths or actions during application. Generated does not mean generative. |
| Mother FIU | Generating FIU relative to a particular generation event. Not a permanent rank or a guarantee of superiority. |
| Child FIU | Generated FIU relative to a particular generation event; may itself become a Mother FIU. |
| Method family | Related method artifacts or capabilities with shared characteristics and explicit differences; common origin is one possible organizing relation. |
| Generation event | Versioned record connecting generator, inputs, context and produced artifact; may involve multiple sources. |
| Generational Lineage | Historical production relations between generators and generated artifacts. |
| Differential Lineage | Historical derivation relations between versions or variants produced by modification, branching or refinement. |
| Generational Residual Localization | Investigation of whether residuals arise from child, generator, resource, evaluator, environment or interacting causes. Shared failures are clues, not causal proof. |
| Generational Method Learning Leverage | Hypothesized lifecycle advantage from learning a shared generator rather than independently repairing many children. Requires comparative evidence. |
| Controlled proliferation | Bounded generation of variants with explicit budgets, admission, independent qualification and termination. |

A generation process is itself a potential method-learning object. Mother updates do not automatically invalidate, replace or qualify children. Generation, differential derivation, composition and runtime calls are separate relations.

Authority: [SPEC-004](specs/SPEC-004-Method-Generation-and-Application-Interfaces.md), [SPEC-005](specs/SPEC-005-Generational-Lineage-and-Mother-Child-Relations.md), [SPEC-010](specs/SPEC-010-Generational-Feedback-and-Collective-Learning.md).

## 4. Organization and resource intelligence

| Term | Meaning |
|---|---|
| Composition Plane | Logical view of capability assembly, calls and composition relationships. |
| Generational Plane | Logical view of generation events and mother–child relationships. |
| Resource Plane | Logical view of resources, dependencies, bindings and consumption. |
| SRP — Shared Resource Plane | Shared-resource organization within the Resource Plane; may be federated and need not be owned by a Mother FIU. |
| Differential evolution | Cross-cutting version and change relationships across the three planes, not a fourth canonical plane. |
| Resource | Versioned asset used in production, execution, learning or governance. |
| Intermediate result | Output of an upstream computation that may be reused if material dependencies and admission conditions remain valid. |
| Resource promotion | Qualification of a resource for broader sharing scope; does not automatically transfer permissions. |
| Resource specialization | Creation of a resource variant for specific requirements, with lineage and separate qualification. |
| Delta | Explicit change to state, structure, method, resource, evaluation or governance. Small expression size does not imply small impact. |
| CDE | Inherited SI computation architecture using state containers and controlled, reversible internal Delta operations. Controlled Delta experiments are a use of CDE, not its acronym expansion. External effects are not automatically reversible. |
| Delta-aware reuse | Reuse after checking change impact and material dependencies; affected items require appropriate recomputation or requalification, unknown items require investigation. |
| Two-phase localization | Candidate retrieval followed by semantic and evidence-based qualification. |
| Two-Ways CCC | Comparison seeking both supporting structural correspondence and disqualifying differences or counterexamples, including Boolean combinations where appropriate. |
| Residual | Unresolved discrepancy, missing capability, constraint violation or evidence gap relative to an explicit expectation and perspective. |

The three planes are complementary logical views, not necessarily three physical databases. Eight resource categories are Tool, Intermediate Result, Structural, Method, Evidence, Learning, Governance and Execution resources. Sharing scopes are Local, Family, Cross-Family and Federated; scope is not authorization.

Reuse admission requires compatibility, dependency validity, qualification, authorization, freshness and integrity. Unknown impact is not equivalent to unaffected impact.

Authority: [SPEC-006](specs/SPEC-006-Multi-Plane-Organization-and-Indexing.md), [SPEC-007](specs/SPEC-007-Shared-Resource-Contracts-and-Dependency-Management.md), [SPEC-008](specs/SPEC-008-Delta-Aware-Reuse-and-Controlled-Evolution.md).

## 5. Collective learning and leverage

| Mechanism | Canonical meaning |
|---|---|
| Generation Leverage (G) | Amortizing method-production effort through shared generation capability. |
| Learning Leverage (L) | Using qualified cross-child or cross-task evidence to improve shared methods and generators. |
| Resource Leverage (R) | Reusing qualified tools, intermediate results and other resources. |
| Composition Leverage (C) | Reusing compatible components, subflows and architectures. |

These four mechanisms are candidate advantages, not measured universal effects. They may interact, overlap or impose additional coordination costs. Multi-agent collaboration and cross-domain transfer are application settings, not replacement categories.

| Level | Collective learning sharing object |
|---|---|
| CL1 | Results and observations |
| CL2 | Application methods |
| CL3 | Method families |
| CL4 | Generation capabilities |
| CL5 | Generation-learning capabilities |

**Collective Learning:** distributed contribution, qualification, inheritance, criticism and improvement of intelligence assets and production capabilities. It need not be centralized. **Relay:** bounded continuation of research or capability development that preserves relevant provenance and exposes residuals. **Leverage Combination Selection Intelligence:** candidate capability for selecting useful combinations of G, L, R and C under actual costs and constraints.

Authority: [FIU-012](papers/FIU-012-Collective-Generational-Learning-and-Comparative-Leverage.md), [SPEC-012](specs/SPEC-012-Intelligence-Productivity-and-MVP-Evaluation.md).

## 6. Intelligence production and scaling

| Term | Meaning |
|---|---|
| Industrialization of Method Generation | Nearer-term organization of repeatable, qualified method production. |
| Industrialization of Intelligence Production | Broader research perspective encompassing component, method, architecture and production-capability generation. |
| Intelligence Stock | Accumulated intelligence assets, distinguished by qualification, applicability, version and maintenance status. |
| Intelligence Productivity | Qualified utility divided by total lifecycle cost, within a defined task distribution and evaluation policy. |
| Intelligence Production Learning | Improvement of the mechanisms that produce, qualify, integrate and maintain intelligence assets. |
| IIA — Integrated Intelligence Architecture | Intelligence architecture being designed, integrating capabilities, flows, methods and resources. |
| IDA — Intelligence Design Automation | Capability for designing, generating, binding, qualifying and optimizing intelligence architectures. |
| EDA — Electronic Design Automation | Engineering inspiration for IDA, not a claim that intelligence systems are physically equivalent to chips. |
| GIPS — Growing Intelligence Production Systems | Proposed systems in which production, learning and governance capabilities can co-evolve under controlled conditions. |
| MTE — Multi-substrate Technology Evolution | Evolution through complementary roles, transfer and integration across computational substrates. Never Multi-Task Evolution or Multi-Track Evolution in this repository. |
| ASI — Artificial Superintelligence | Broad prospective research context; FIU does not establish a necessary or sufficient pathway to ASI. |

### Production modes (FIU-013)

| ID | Mode |
|---|---|
| P0 | Artisanal discovery |
| P1 | Tool-assisted generation |
| P2 | Componentized production |
| P3 | Flow-organized production |
| P4 | Generational production |
| P5 | Integrated production |
| P6 | Growing production |

These modes may coexist; they are not an inevitable historical sequence.

### Engineering scaling dimensions (FIU-014 / SPEC-012)

Substrate, Generation, Qualification, Composition, Resource, Learning and Collective scaling. Other analytical scaling views in EXT-001 and EXT-007 are complementary, not replacements for this seven-dimensional engineering classification.

Lifecycle cost includes generation, qualification, integration, execution, organization, learning, maintenance and governance. Stock growth is not productivity growth; generation throughput is not qualified throughput. Hard safety and authorization failures cannot be offset by higher productivity.

### Production learning objects (FIU-017)

| ID | Object |
|---|---|
| PL1 | Product Learning |
| PL2 | Generator Learning |
| PL3 | Production Organization Learning |
| PL4 | Production Design Learning |

These are distinct potential learning objects, not obligatory stages. MTE may involve LLM proposal, SI organization, SQL in-situ computation, numerical solving, symbolic verification and Agent runtime evidence.

Authority: [FIU-013](papers/FIU-013-From-Artisanal-Discovery-to-Industrialized-Method-Generation.md), [FIU-014](papers/FIU-014-Intelligence-Productivity-and-Generational-Scaling.md), [FIU-015](papers/FIU-015-Integrated-Intelligence-and-Design-Automation.md), [FIU-017](papers/FIU-017-MTE-and-Growing-Intelligence-Production-Systems.md).

## 7. LLM and active distillation

| Term | Meaning |
|---|---|
| LLM — Large Language Model | Potential source of method proposals, compositions and transferable generation behavior. |
| Implicit Mother Method Learning | Hypothesis that LLM behavior may exhibit transferable method-generation capability across tasks; not an established internal neural mechanism. |
| Active FIU Distillation | Deliberate probing, abstraction, explicit implementation and independent evaluation of candidate capabilities from observable behavior. |
| Bidirectional Distillation | LLM-to-FIU extraction and FIU-to-LLM support through context, retrieval, tools or separately governed parameter learning. |
| In-context adaptation | Behavioral adaptation within supplied context; not necessarily persistent learning. |

| ID | Functional learning level |
|---|---|
| L1 | Knowledge Learning |
| L2 | Application Method Learning |
| L3 | Composition Learning |
| L4 | Method Generation Learning |
| L5 | Production Organization Learning |

L1–L5 are analytical categories, not neural layers. Training learning speed, in-context adaptation, generation speed and persistent learning must be distinguished.

| ID | Active distillation experiment |
|---|---|
| G0 | Frame task family and independent validators |
| G1 | Obtain individual LLM methods |
| G2 | Abstract candidate mother method |
| G3 | Implement explicit FIU |
| G4 | Test unseen tasks |
| G5 | Compare direct LLM and FIU-assisted production |
| G6 | Update through residual-driven learning and repeat |

Authority: [FIU-016](papers/FIU-016-LLM-as-a-Potential-Pioneer-of-Intelligence-Production.md), [EX-010](examples/EX-010-LLM-Implicit-Mother-Method-Distillation-Lab.md), [EXT-005](extensions/EXT-005-Bidirectional-Distillation-between-LLM-and-FIU.md).

## 8. Agent ecology and open production

**Agent-to-FIU Distillation:** extraction of candidate reusable capabilities from observable agent activity, flow or generation evidence. Three levels: Activity → IU; Flow → FIU; Generational → Mother FIU (MG-FIU). These need not be sequential. Agent Builder is a candidate generator, not automatically a qualified Mother FIU.

Five Agent Ecology Residuals: **Structural, Generational, Resource, Learning, Integration**.

| ID | Candidate ecosystem activity |
|---|---|
| E0 | Exploration |
| E1 | Evidence capture |
| E2 | Capability extraction |
| E3 | Independent qualification |
| E4 | Structured integration |
| E5 | Generational learning |

| ID | Agent-to-FIU distillation procedure |
|---|---|
| D0 | Framing |
| D1 | Evidence capture |
| D2 | Localization |
| D3 | Abstraction |
| D4 | Implementation |
| D5 | Qualification |
| D6 | Integration |
| D7 | Application |
| D8 | Learning |

**Open intelligence production ecosystem:** interoperable, potentially federated organization of exploration, capability development, resource provision, integration, qualification and stewardship. Open contribution does not imply unrestricted access to private traces or resources. Agent exploration and FIU organization are complementary; superiority requires comparative validation.

Authority: [FIU-018](papers/FIU-018-From-Agentic-Exploration-to-Structured-Intelligence-Production.md), [FIU-019](papers/FIU-019-Agent-to-FIU-Distillation-and-Integration.md), [FIU-020](papers/FIU-020-Open-Agent-Ecosystems-and-Collective-Intelligence-Production.md), [SPEC-011](specs/SPEC-011-Agent-Adapters-and-FIU-Interoperability.md).

## 9. Qualification, governance and evidence

| Term | Meaning |
|---|---|
| Registration | Recording identity and metadata; not approval to execute. |
| Compatibility | Satisfaction of relevant interface and semantic requirements. |
| Qualification | Evidence-based decision about fitness for a defined scope and evaluation policy. |
| Authorization | Permission from an appropriate authority to perform an action or access a resource. |
| Deployment | Admission or activation in a particular operational environment. |
| Independent qualification | Evaluation sufficiently separated from candidate generation to avoid circular acceptance; independence must be demonstrated for the intended use. |
| Counterexample | Evidence challenging a claim or candidate within specified conditions. |
| Governance intelligence | Capability for improving governance analysis or methods; does not confer governance authority. |
| Controlled evolution | Versioned, bounded change with evidence, impact analysis and appropriate approval. |
| MVP — Minimum Viable Product | Bounded implementation for investigating specific mechanisms, not a complete production system. |
| Baseline | Competent comparison method under matched task, utility, resource and evaluation conditions. |
| Reference experiment | Executable bounded example; synthetic results do not establish general comparative advantage. |

Qualification decisions: qualified, rejected, inconclusive, not evaluated. Lifecycle status is separate. Unknown evidence must not be treated as affirmative qualification. Internal rollback does not guarantee reversal of external effects.

Evidence classes in the research ledger: DEF (definition), ARC (proposed architecture), DER (derivation), EXP (executed reference experiment), HYP (hypothesis), OPN (open question). Discussion archive provenance is separate from evidence class. Consult the actual ledger before citing an experimental claim.

Authority: [SPEC-009](specs/SPEC-009-Qualification-Evidence-and-Residual-Interfaces.md), [Claims and Evidence](research/CLAIMS-AND-EVIDENCE.md), [Research Boundaries and Governance](research/RESEARCH-BOUNDARIES-AND-GOVERNANCE.md).

## 10. Release terminology checklist

| Figure | Required canonical vocabulary |
|---|---|
| 001–004 | IU/FIU, CCC/BU/Agent distinctions, three flow intelligence levels, recursive granularity |
| 005–008 | MG-FIU/AM-FIU/GM-FIU, relative mother–child roles, dual lineages, competing residual causes |
| 009–011 | Composition/Generational/Resource planes, SRP, qualified reuse, affected/unaffected/unknown |
| 012 | G/L/R/C and CL1–CL5; interactions are hypotheses |
| 013–014 | P0–P6, qualified utility / lifecycle cost, seven engineering scaling dimensions |
| 015 | IIA versus IDA; EDA-inspired mapping, independent qualification |
| 016–017 | L1–L5, G0–G6, implicit mother-method hypothesis and behavioral evidence boundary |
| 018–019 | E0–E5, five residuals, three distillation levels, D0–D8, CL1–CL5 |
| 020 | MTE, PL1–PL4, production/learning/governance co-growth, potential pathways only |

Use English labels consistently in figures. Avoid invented acronym expansions, unqualified numerical advantages, and visual checkmarks implying experimental validation. Mark conceptual curves and synthetic examples explicitly. Do not introduce new canonical taxonomies through illustrations alone.

## 11. Terminology evolution and navigation

A proposed terminology change should identify the existing term, affected contracts and figures, intended semantic Delta, compatibility consequences, competing alternatives and evidence. Preserve earlier versions and aliases where useful; do not silently redefine an established identifier. Numbered taxonomies are local to their stated source: for example D0–D8 in Agent distillation is not the D1–D5 functional distillation classification in EXT-005.

For intellectual history see [Concept Evolution](discussion-archive/CONCEPT-EVOLUTION.md) and [Key Insights and Consensus](discussion-archive/KEY-INSIGHTS-AND-CONSENSUS.md). For research boundaries and unresolved claims see [Testable Hypotheses](research/TESTABLE-HYPOTHESES.md) and [Open Residuals and Relay](research/OPEN-RESIDUALS-AND-RELAY.md).

Return to [README](README.md), [START HERE](START-HERE.md), [CONTENTS](CONTENTS.md) or [FIGURE INDEX](FIGURE-INDEX.md).

**Release principle:** Preserve useful semantic distinctions, qualify capability claims, and make terminology changes explicit and inheritable.
