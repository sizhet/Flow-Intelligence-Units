# Start Here — Flow Intelligence Units (FIU)

**From Comparative Flow Structures to Industrialized, Integrated, and Growing Intelligence Production**

Release target: v0.1.0 | Status: specification-first research program; proposed architectures and testable hypotheses.

![FIU research architecture](figures/Fig-001-Flow-Intelligence-Units-Research-Architecture.png)

*Figure 1. Overview of the proposed research architecture, not evidence of an implemented or validated production system.*

## 1. What is this repository about?

FIU investigates how intelligence capabilities can be represented, called, composed, generated, qualified, shared and evolved. It starts with four concrete flow families and expands toward a broader question: **how might the mode of intelligence production itself evolve?**

An Intelligence Unit (IU) is an identifiable, callable, composable and evaluable organizational unit of intelligence capability, potentially supporting learning, adaptation and evolution across computational substrates. A Flow Intelligence Unit (FIU) is an IU whose capability is realized through the organization, coordination, generation, execution or evolution of interacting intelligence activities.

The program does not require every IU to learn, every flow to be linear, or every agent to be replaced. Its purpose is to investigate useful structural distinctions and their comparative engineering value.

Begin with the [README](README.md), consult the [glossary](GLOSSARY.md) for terminology, and use the [contents](CONTENTS.md) for the complete inventory.

## 2. Choose your entry point

| Your objective | Recommended entry | Expected outcome |
|---|---|---|
| Understand the research vision | FIU-001, FIU-013, FIU-017 | Understand the transition from method learning to production learning |
| Understand flow semantics | FIU-002–004, SPEC-001–003 | Distinguish capabilities, flows, traces and recursive composition |
| Build a method generator | FIU-005–008, SPEC-004–005, EX-005–006 | Implement a bounded mother–child learning loop |
| Improve resource reuse | FIU-009–011, SPEC-006–008, EX-007–008 | Track dependencies and qualify reuse |
| Study collective learning | FIU-012, SPEC-010, EX-009 | Compare four leverage mechanisms |
| Investigate LLM method intelligence | FIU-016, EX-010, EXT-005 | Design behavioral distillation experiments |
| Integrate agents | FIU-018–020, SPEC-011, EX-011 | Extract and qualify durable capabilities |
| Evaluate productivity | FIU-014, SPEC-012, comparative efficiency framework | Compare qualified utility against lifecycle cost |
| Contribute to the research | Discussion Archive, open residuals, relay invitation | Identify a bounded and testable contribution |

## 3. A short orientation route (approximately 15–30 minutes)

1. Read the [README](README.md).
2. Read [FIU-001 — Introduction and Research Vision](papers/FIU-001-Introduction-and-Research-Vision.md).
3. Review [FIU-003 — Intelligence Units and Flow Intelligence Units](papers/FIU-003-Intelligence-Units-and-Flow-Intelligence-Units.md).
4. Read [Key Insights and Consensus](discussion-archive/KEY-INSIGHTS-AND-CONSENSUS.md).
5. Check [Claims and Evidence](research/CLAIMS-AND-EVIDENCE.md) before treating any architectural advantage as established.

Reading times are approximate planning suggestions, not measured reader-performance data.

## 4. The five research tracks

| Track | Papers | Central question |
|---|---|---|
| I — Structural Unification | FIU-001–004 | Which common flow structures can be organized without losing domain semantics? |
| II — Generational Intelligence | FIU-005–008 | How can method generation itself become a learning object? |
| III — Collective Learning Leverage | FIU-009–012 | When does sharing generation, learning, resources and composition improve outcomes? |
| IV — Industrialized Intelligence Production | FIU-013–017 | Can production capabilities and their organization become reusable, learnable assets? |
| V — Agent Ecosystem Integration | FIU-018–020 | How can exploratory agents contribute to open, qualified intelligence production? |

These tracks are complementary perspectives, not mandatory stages of development.

## 5. Route A — Structural Intelligence researchers

Read [FIU-002](papers/FIU-002-Comparative-Analysis-of-Flow-Intelligence.md), [FIU-003](papers/FIU-003-Intelligence-Units-and-Flow-Intelligence-Units.md) and [FIU-004](papers/FIU-004-Recursive-Composition-and-Multi-Granularity-Intelligence.md), followed by [SPEC-002](specs/SPEC-002-FIU-Structure-and-Flow-Semantics.md) and [SPEC-003](specs/SPEC-003-Recursive-Composition-and-Calling-Interfaces.md).

Compare Calling Paths, Method Learning, Market Informetrics and Trajectory Channel Intelligence at three levels: steps and transitions, per-node intelligence, and whole-flow intelligence. Preserve the native semantics of each domain, especially continuous trajectory geometry.

CCC supports structural representation, comparison and localization; IU/FIU identifies callable capabilities; Brain Units (BU) organize professional architectural responsibilities; agents act within an environment. These concepts are complementary rather than synonyms.

Suggested contribution: find a flow family that challenges the common semantics, document the residual, and propose the smallest useful contract change. Test H01 and H02 against competent native implementations.

## 6. Route B — Method learning and generational intelligence

Read [FIU-005](papers/FIU-005-Dual-Level-Method-Intelligence.md), [FIU-006](papers/FIU-006-Mother-Child-FIU-and-Recursive-Generation.md), [FIU-007](papers/FIU-007-Differential-and-Generational-Lineages.md) and [FIU-008](papers/FIU-008-Generational-Residual-Localization-and-Method-Learning.md).

A Method Generation FIU (MG-FIU) produces candidate method artifacts. An Application Method FIU (AM-FIU) applies a method to tasks. A Generative Method FIU (GM-FIU) is an AM-FIU that dynamically generates plans, paths or actions. Generated and generative are not equivalent.

Mother and child are relative generational roles. Differential lineage records derivation; generational lineage records production. Neither establishes causal responsibility or inherited qualification.

Start with [EX-005](examples/EX-005-Mother-FIU-and-Child-Method-Family.md) and [EX-006](examples/EX-006-Generational-Residual-and-Mother-Method-Repair.md). Compare local repair, mother repair, shared resource repair and evaluator repair under controlled changes. Common residuals alone do not identify the mother as the cause.

## 7. Route C — Software architects and resource engineers

Read [FIU-009](papers/FIU-009-Multi-Plane-Organization-of-Intelligence-Units.md), [FIU-010](papers/FIU-010-Shared-Resources-and-Intermediate-Result-Reuse.md) and [FIU-011](papers/FIU-011-Resource-Promotion-Specialization-and-Growth.md).

The three logical planes are Composition, Generational and Resource. They can be projections over one typed, versioned event graph. The Shared Resource Plane is a sharing-oriented part of the Resource Plane, not a fourth organizational plane.

Use [SPEC-006](specs/SPEC-006-Multi-Plane-Organization-and-Indexing.md), [SPEC-007](specs/SPEC-007-Shared-Resource-Contracts-and-Dependency-Management.md) and [SPEC-008](specs/SPEC-008-Delta-Aware-Reuse-and-Controlled-Evolution.md). Run [EX-007](examples/EX-007-Shared-Tool-and-Intermediate-Result-Reuse.md) and [EX-008](examples/EX-008-Delta-Aware-Recomputation-and-Resource-Promotion.md).

Test exact and approximate reuse separately. Unknown dependencies must not be treated as unaffected. Compare against mature caching and incremental computation, including dependency maintenance and qualification costs.

## 8. Route D — LLM researchers

Read [FIU-016](papers/FIU-016-LLM-as-a-Potential-Pioneer-of-Intelligence-Production.md), [EXT-005](extensions/EXT-005-Bidirectional-Distillation-between-LLM-and-FIU.md) and [EX-010](examples/EX-010-LLM-Implicit-Mother-Method-Distillation-Lab.md).

The five proposed functional levels are knowledge, application method, composition, method generation and production organization learning. They are not claims about neural layers. Training, in-context adaptation, generation speed and persistent learning must be distinguished.

The G0–G6 experimental route is:

- G0: define task families and independent validators.
- G1: elicit individual method candidates from an LLM.
- G2: abstract a candidate shared generation method.
- G3: express it as an explicit FIU.
- G4: test on unseen tasks.
- G5: compare direct LLM and FIU-assisted approaches under matched budgets.
- G6: localize residuals, revise the generator and repeat qualification.

The reference lab is a hand-authored behavioral surrogate, not a live LLM experiment. A successful live experiment would support scoped behavioral transfer, not prove an internal neural mechanism.

## 9. Route E — Agent developers and ecosystem builders

![Agent exploration and structured intelligence](figures/Fig-018-From-Agentic-Exploration-to-Structured-Intelligence.png)

*Figure 18. Proposed complementary roles of agent exploration and structured production.*

Read [FIU-018](papers/FIU-018-From-Agentic-Exploration-to-Structured-Intelligence-Production.md), [FIU-019](papers/FIU-019-Agent-to-FIU-Distillation-and-Integration.md), [FIU-020](papers/FIU-020-Open-Agent-Ecosystems-and-Collective-Intelligence-Production.md) and [SPEC-011](specs/SPEC-011-Agent-Adapters-and-FIU-Interoperability.md).

Distill observable activities into candidate IUs, flows into candidate FIUs, and reusable generation capability into candidate MG-FIUs. An agent builder may be a mother candidate, but qualification must be demonstrated independently. Do not require private model reasoning or assume permission to share raw traces.

Use [EX-011](examples/EX-011-Agent-to-FIU-Extraction-and-Reuse-Lab.md) as a small reference kernel. Compare direct LLM, conventional agent/workflow, agent with reusable IU/FIU, and agent with growing mother–child organization. Match task distributions, tools, budgets and validators. Preserve exploration diversity rather than imposing a single architecture.

## 10. Route F — Production engineering and MTE researchers

Read [FIU-013](papers/FIU-013-From-Artisanal-Discovery-to-Industrialized-Method-Generation.md), [FIU-014](papers/FIU-014-Intelligence-Productivity-and-Generational-Scaling.md), [FIU-015](papers/FIU-015-Integrated-Intelligence-and-Design-Automation.md) and [FIU-017](papers/FIU-017-MTE-and-Growing-Intelligence-Production-Systems.md).

IIA is Integrated Intelligence Architecture, the designed system. IDA is Intelligence Design Automation, the capability to design that system. EDA is an engineering analogy, not a claim of physical chip equivalence.

MTE means Multi-substrate Technology Evolution. Investigate complementary roles for LLMs, explicit SI organization, SQL, numerical computation, symbolic verification and agent runtimes. Cross-substrate transfer must preserve qualified capability semantics, not merely identifiers.

PL1–PL4 designate product, generator, production organization and production design learning. These are candidate learning objects, not inevitable evolutionary stages. Explore [EXT-003](extensions/EXT-003-Intelligence-Design-Automation-and-EDA-Inspired-Engineering.md) and [EXT-004](extensions/EXT-004-Cross-Substrate-IU-Identity-and-MTE.md).

## 11. Route G — MVP implementers

Read the [implementation entry](implementation/README.md), [MVP validation roadmap](research/MVP-VALIDATION-ROADMAP.md) and [qualification specification](specs/SPEC-009-Qualification-Evidence-and-Residual-Interfaces.md).

A recommended minimal stack is Python, SQLite, immutable fixtures and a CLI. This is a proposed implementation choice, not a requirement on future substrates.

| Milestone | Minimal outcome |
|---|---|
| M0 | Reproducible strong baselines and task fixtures |
| M1 | Versioned IU/FIU contracts and execution traces |
| M2 | Mother–child generation and dual lineage |
| M3 | Resource dependencies and qualified Delta-aware reuse |
| M4 | Residual routing and bounded generator repair |
| M5 | Real LLM and agent adapter experiments |
| M6 | Comparative collective productivity and governance evaluation |

Suggested first lab sequence: EX-005 → EX-007 → EX-006 → EX-010 → EX-011 → EX-012. The early labs isolate mechanisms before integration. EX-012 is a reference integration kernel, not a production platform.

For a first contribution, reproduce one lab, record interpreter and dependency versions, capture outputs, and add one counterexample. Do not report an unexecuted example as a reproduced result.

## 12. Route H — Comparative evaluation and governance

Read [SPEC-012](specs/SPEC-012-Intelligence-Productivity-and-MVP-Evaluation.md), [Comparative Efficiency Framework](research/COMPARATIVE-EFFICIENCY-FRAMEWORK.md), [Baselines and Related Work](research/BASELINES-AND-RELATED-WORK.md), and [Research Boundaries and Governance](research/RESEARCH-BOUNDARIES-AND-GOVERNANCE.md).

Intelligence productivity is qualified utility divided by total lifecycle cost. Intelligence stock growth does not imply productivity growth. Generation, Learning, Resource and Composition leverage may interact; do not sum their individual savings without accounting for overlap and coordination.

Evaluate functional correctness, comparative advantage and governance separately. Include qualification, integration, execution, learning, maintenance and governance costs. Mandatory safety and authorization gates cannot be traded away for a higher productivity score.

The [testable hypotheses](research/TESTABLE-HYPOTHESES.md) define H01–H10. The [structural claims registry](research/STRUCTURAL-CLAIMS-REGISTRY.md) identifies the claims and their dependencies. Use strong conventional baselines, independent evaluation, held-out tasks and explicit uncertainty where appropriate.

## 13. Route I — Collective learning and research relay

Start with the [discussion archive](discussion-archive/README.md), [concept evolution](discussion-archive/CONCEPT-EVOLUTION.md), [open research questions](discussion-archive/OPEN-RESEARCH-QUESTIONS.md) and [open residuals and relay](research/OPEN-RESIDUALS-AND-RELAY.md).

The archive is a curated reconstruction, not a complete verbatim transcript. Its purpose is to preserve the evolution of research concepts, provisional consensus and unresolved questions.

Collective learning may share results (CL1), application methods (CL2), method families (CL3), generation capabilities (CL4), or generation learning capabilities (CL5). Higher levels are not automatically superior. Share qualified abstractions with provenance, respect permissions, and preserve competing approaches.

Use the [relay invitation](RELAY-INVITATION.md) and [relay entry](relay/README.md) to propose a bounded contribution. A useful relay can reproduce, refine, challenge or falsify a claim; it need not endorse the whole program.

## 14. Read evidence before drawing conclusions

| Evidence category | Interpretation |
|---|---|
| Definition | A stipulated conceptual distinction |
| Proposed architecture | A candidate engineering organization |
| Derivation | A result conditional on stated assumptions |
| Executed reference experiment | Evidence limited to the implemented kernel and fixtures |
| Hypothesis | A proposition requiring further tests |
| Open question | An unresolved research direction |

Reference experiments do not establish general comparative superiority, live LLM distillation, production readiness or ASI. Conceptual illustrations are not empirical plots. Consult the evidence ledger for the scope of each result and reproduce experiments independently when possible.

## 15. A practical first relay

Choose one task family and one measurable residual. Record the baseline, proposed change, expected benefit, constraints, qualification criteria and cost envelope. Run the baseline and treatment on matched fixtures. Preserve failures and inconclusive outcomes as well as successes. Submit a versioned contribution with evidence, limitations and the next open residual.

A minimal contribution record may contain:

```yaml
relay_id: candidate-relay
claim_refs: [H05]
question: Does qualified intermediate-result reuse reduce lifecycle cost?
baseline: versioned-conventional-cache
candidate: versioned-FIU-resource-contract
fixtures: declared-and-held-out
qualification: independent-output-and-permission-checks
cost_scope: generation-validation-execution-maintenance
status: proposed
results: null
limitations: []
next_residual: null
```

This is an illustrative contribution template, not an executed experiment or assigned relay identifier.

## 16. Navigation and next steps

Use [CONTENTS](CONTENTS.md) for all assets, [GLOSSARY](GLOSSARY.md) for definitions, [FIGURE-INDEX](FIGURE-INDEX.md) for illustration placement, and [FUTURE-DIRECTIONS](FUTURE-DIRECTIONS.md) for longer-term questions. See [CHANGELOG](CHANGELOG.md), [CITATION](CITATION.cff) and [LICENSE](LICENSE) for release history, citation and licensing.

The research invitation is simple: inherit useful distinctions, challenge proposed advantages, qualify reusable capabilities, and leave the next research residual visible.

**From learning methods to learning how intelligence is produced — through bounded experiments and open collective learning.**
