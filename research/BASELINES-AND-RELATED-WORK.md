# Baselines and Related Work

**Research program:** Flow Intelligence Units (FIU)  
**Release:** v0.1.0  
**Status:** Selected related-work map and proposed comparative protocols; not a systematic review or a novelty determination.  
**Date:** 2026-12-10

## 1. Purpose and research position

FIU investigates the organization, generation, qualification, composition and learning of intelligence capabilities. Its research question is not whether existing computing can execute flows, synthesize programs, reuse results or learn methods. These are established research directions. The question is whether their explicit coordination through IU/FIU contracts, generational relations, shared resources and residual-driven learning produces useful comparative advantages under declared constraints.

![FIU research architecture](../figures/Fig-001-Flow-Intelligence-Units-Research-Architecture.png)

*Figure 1. Proposed FIU research architecture, not a claim of historical priority or demonstrated superiority.*

This document complements [Claims and Evidence](CLAIMS-AND-EVIDENCE.md), [Structural Claims Registry](STRUCTURAL-CLAIMS-REGISTRY.md) and [Testable Hypotheses](TESTABLE-HYPOTHESES.md). It separates inheritance, overlap, candidate research residuals and comparative obligations. The references are representative starting points, not an exhaustive search of publications or implementations. No new empirical result is reported here.

## 2. Related-work map

| Established direction | Inherited mechanism | FIU research residual | Global hypothesis |
|---|---|---|---|
| Workflow, process modeling and mining | Control flow, execution logs, conformance | Domain-preserving multi-granularity flow organization | H01, H09 |
| Typed components and service composition | Interfaces, substitution, orchestration | Contextual capability qualification and reusable generation | H02 |
| Program synthesis and factories | Specification-to-program generation | Versioned generator families and cross-child learning | H03, H04 |
| Meta-learning and AutoML | Learning algorithms, search and configuration | Explicit production-method assets and lifecycle accounting | H03, H10 |
| Incremental computing and build systems | Dependency tracking, invalidation, memoization | Joint method, resource and qualification changes | H05, H06 |
| Provenance and debugging | Derivation, traceability, causal diagnosis | Cross-plane generational residual localization | H04, H06 |
| Knowledge distillation and transfer | Transfer of learned capability | Observable method and generator extraction | H08 |
| Agent orchestration and workflow optimization | Tool use, dynamic plans, learned workflows | Qualified persistent FIU assets and open generational feedback | H09, H10 |
| EDA and compiler engineering | Synthesis, mapping, verification, reusable IP | Intelligence architecture design across substrates | H02, H10 |
| Distributed and federated learning | Shared learning across participants | Sharing explicit generation and production-learning capability | H07 |
| Access control and safety engineering | Authorization, isolation, independent checks | Governance of recursive production and its learning | H02, H06, H10 |

The residual column states research questions, not capabilities absent from every existing system. A comparator may already implement several or all of them.

## 3. Workflow, process mining and domain semantics

Workflow patterns and process modeling provide established representations for sequencing, branching, synchronization and exceptions. Process mining connects recorded executions to process discovery and conformance analysis [R01–R02]. FIU should inherit these techniques rather than claim flow graphs or trace extraction as inventions.

H01 requires a comparison with native domain representations and a typed workflow graph. Coding paths, method generation, market normalization and trajectory channels should retain their domain contracts. In particular, continuous cross-sections and channel membership must not be reduced to discrete graph edges without a qualified approximation. Measure semantic round-trip fidelity, unsupported operations, representation effort and integration effort. If a conventional workflow with a geometric adapter provides equivalent semantics at lower cost, retain that adapter and narrow the FIU claim.

## 4. Component engineering and capability contracts

Typed APIs, component systems, dependency injection and service composition already support modularity and substitution. Interface descriptions and compatibility checks are not new. SPEC-001–003 propose an IU/FIU identity and calling convention that additionally records contextual qualification, binding, evidence and recursive composition.

For H02, implement the same library behind conventional typed adapters and FIU contracts. Include units, state, side effects, authorization and version mismatches in both arms. Both must reject prohibited substitutions. Compare cold integration and subsequent migration costs, including developer effort and maintenance. Do not charge only the baseline for adapter development or only FIU for shared infrastructure. A contract registry is not evidence that a capability is qualified.

## 5. Program synthesis, factories and generational intelligence

Program synthesis constructs implementations from specifications, examples or constraints. The survey by Gulwani, Polozov and Singh [R03] is a useful entry point. Parameterized factories, templates, compiler generators and counterexample-guided synthesis already separate production from execution and can improve a generator using feedback.

FIU-005–008 distinguish Method Generation FIU, Application Method FIU and Generative Method FIU. Mother and Child denote relative generation roles rather than intelligence rank. The proposed research residual is the combined organization of generation events, differential revisions, actual dependencies, independent qualification and feedback across a method family.

For H03 compare independent development, a competent parameterized factory or synthesizer, and a Mother FIU using the same candidate space and validator. For H04 inject defects into children, generators, shared resources and evaluators, including joint and masked failures. Compare conventional provenance-assisted debugging and FIU cross-plane diagnosis. Shared failures are not proof of a shared generator defect. A repaired child and a repaired generator require separate qualification.

## 6. Meta-learning, AutoML and production learning

Meta-learning investigates learning procedures that generalize across tasks; MAML [R04] is one representative approach. AutoML includes automated model and pipeline selection, hyperparameter optimization and related search [R05]. These fields already study higher-order optimization and adaptation.

FIU's PL1–PL4 distinguish product method, generation method, production organization and production design learning. These are functional research objects, not asserted neural layers or a replacement for meta-learning. An explicit generator may use a learned model, symbolic synthesis or a fixed algorithm. Compare H10 with a tuned fixed policy, conventional adaptive configuration and an FIU policy with the same observations, search budget and qualification capacity. Charge exploration and policy maintenance; evaluate on future chronological batches. A policy that only improves its training tasks does not establish production learning advantage.

## 7. Incremental computation, caching and CDE

Self-adjusting computation has formal treatments of change propagation and memoized reuse [R06]. Build Systems à la Carte [R07] provides a systematic comparison of scheduling and rebuilding strategies. These are particularly strong baselines for SPEC-007–008. The mere observation that fewer computations are needed after a local change is not an FIU novelty claim.

Compare full recomputation, exact content-addressed caching, dependency-aware incremental recomputation and FIU Delta-aware reuse. Use identical semantic inputs, implementation versions, dependencies and invalidation tests. Add qualification expiry, authorization revocation and generator changes. Measure actual work, dependency overhead, stale-result errors, requalification and total cost. Unknown material dependencies cannot justify reuse. An internal state rollback does not undo an external effect.

EX-007–008 provide small reference kernels; their call-count reductions do not establish superiority over a mature incremental engine. A negative H05 or H06 result may justify using that engine directly as an IU implementation.

## 8. Provenance, causal diagnosis and research assets

W3C PROV [R08] offers a standardized vocabulary for entities, activities, agents and provenance exchange. FIU's composition, generational and resource planes are proposed logical projections over typed records, not a requirement for three databases. Differential evolution crosses these planes. Existing provenance and version-control systems should be reused wherever possible.

Compare ordinary execution logs, version history, a typed provenance graph and the FIU projections on the same defect corpus. Measure diagnosis accuracy, evidence collection cost and affected-set precision and recall. Separate observed dependencies from inferred dependencies. A lineage edge is not causal proof; controlled interventions and competing explanations remain necessary. The structural claims registry applies similar versioning ideas to research propositions, without equating scientific support with runtime dependency.

## 9. Distillation, transfer and LLM behavior

Knowledge distillation [R09] and transfer learning already address reuse of learned capabilities. FIU-016 and EXT-005 propose active extraction of observable application methods, composition patterns and generation policies into explicit assets. This is broader than the specific teacher-student training procedure commonly called knowledge distillation; terminology should not obscure that distinction.

For H08, use G0–G6 in EX-010: frame a task family, obtain observable method artifacts, abstract a candidate mother, implement it, evaluate unseen tasks, compare direct LLM execution and perform controlled feedback. Include a conventional retrieval/tool baseline and a human-authored generator. Match model, prompts, sampling budget, task access and evaluator. Separate in-context adaptation, external persistent memory and parameter updates. Successful behavioral transfer does not demonstrate an internal neural Mother FIU. The existing synthetic experiments do not involve a live LLM.

## 10. Agent orchestration and open production ecosystems

ReAct [R10] illustrates interleaving reasoning-related outputs and actions; DSPy [R11] illustrates programmable and optimizable language-model pipelines. Agent workflow search and automated agent design are especially relevant comparators, including AFlow [R12] and ADAS [R13]. FIU should not claim that generating or optimizing agent workflows is unprecedented.

H09 compares direct agents, reusable workflows, qualified extracted FIUs and growing generator families. Use authorized observable traces, not private model reasoning. Freeze extraction rules before testing unseen tasks and consumers. Evaluate extraction cost, reuse success, semantic fidelity, permissions and maintenance. A trace is not automatically a method, and an Agent Builder is only a candidate Mother FIU until its generation contract is qualified. Existing registries and orchestration frameworks may implement FIU contracts through adapters rather than being replaced.

## 11. EDA, compilers and cross-substrate integration

Electronic design automation offers a useful engineering analogy: standard cells, reusable IP, architecture descriptions, synthesis, mapping and verification. Logic synthesis and compiler optimization are established forms of automated production. EXT-003 proposes Intelligence Design Automation (IDA) and Integrated Intelligence Architecture (IIA), not a claim that intelligence is physically equivalent to a chip.

Compare manual integration, conventional typed compilation or workflow mapping, and IDA-assisted mapping. Use identical libraries, target constraints and independent tests. For cross-substrate substitution, measure semantic equivalence, precision, latency, transfer overhead and effects. A Python/SQL finite-domain agreement does not establish unrestricted equivalence. Use mature compilers and numerical solvers as implementation substrates rather than reimplementing them for naming consistency.

## 12. Collective learning and governance

Distributed and federated learning already share learning across participants; federated averaging [R14] is a representative parameter-learning approach. FIU's CL1–CL5 instead distinguish shared observations, application methods, method families, generation capability and production-learning capability. These categories may coexist with federated parameter learning.

For H07 compare isolated learning, shared results, shared methods, conventional shared factories and shared generators with qualified cross-child feedback. Account for privacy, coordination, maintenance, correlated failures and unequal participant workloads. Treat participants and generator families as dependence clusters. Sharing an abstraction does not authorize disclosure of its raw source data.

Governance should inherit least privilege, independent testing, bounded execution and risk management, including the NIST AI RMF [R15]. EXT-008 proposes explicit governance FIUs, not self-authorizing policy changes. Compare conventional access control and resource reservation with FIU integration under identical mandatory gates. Safety violations cannot be offset by productivity gains.

## 13. Baseline ladder and experimental fairness

| Arm | Architecture | Purpose |
|---|---|---|
| B0 | Native independent method or direct LLM | Establish basic task performance |
| B1 | Strong conventional workflow, factory, solver or adaptive system | Establish realistic engineering baseline |
| B2 | B1 with equivalent IU/FIU contracts | Isolate representation and integration |
| B3 | B2 with explicit generation lineage and shared resources | Isolate production organization |
| B4 | B3 with controlled residual-driven learning | Isolate learning contribution |

This ladder is a template, not a mandatory implementation order. Use task-specific arms from TESTABLE-HYPOTHESES and preserve strong conventional combinations. Where mechanisms depend on one another, use nested ablations rather than impossible factorial arms. EX-009's four-leverage factorial model is a useful accounting demonstration, not evidence of real-world interaction effects.

Match task distribution, utility requirements, implementation libraries, compute and tool access, human effort, evaluator and governance constraints. Record cold and warm conditions. Include unsuccessful attempts and abstentions. Compare qualified utility and all eight lifecycle cost categories in SPEC-012. Report uncertainty and predeclared practical margins; do not infer equivalence from a nonsignificant difference. Publish negative outcomes and retain the original protocol when a revised one is introduced.

## 14. Representative bibliography and verification scope

The following selected references provide starting points for implementation and deeper review. R06–R08 were checked against publisher or standards pages during preparation; R03 was checked against an author's survey description. Other entries are bibliographic leads supplied from established literature and should be checked against the original publications before a formal literature review. No claim is made that every full text was reviewed.

- R01. van der Aalst et al. (2003). *Workflow Patterns*. Distributed and Parallel Databases. https://doi.org/10.1023/A:1022883727209
- R02. van der Aalst (2016). *Process Mining: Data Science in Action*, 2nd ed. https://doi.org/10.1007/978-3-662-49851-4
- R03. Gulwani, Polozov and Singh (2017). *Program Synthesis*. Foundations and Trends in Programming Languages. https://doi.org/10.1561/2500000010 ; author overview: https://alexpolozov.com/blog/program-synthesis-2018/
- R04. Finn, Abbeel and Levine (2017). *Model-Agnostic Meta-Learning for Fast Adaptation of Deep Networks*. https://proceedings.mlr.press/v70/finn17a.html
- R05. Hutter, Kotthoff and Vanschoren, eds. (2019). *Automated Machine Learning: Methods, Systems, Challenges*. https://doi.org/10.1007/978-3-030-05318-5
- R06. Acar, Blume and Donham (2013). *A consistent semantics of self-adjusting computation*. Journal of Functional Programming. https://www.cambridge.org/core/journals/journal-of-functional-programming/article/consistent-semantics-of-selfadjusting-computation/441A28C813BDA23B57F1ED2BB1A7E36E
- R07. Mokhov, Mitchell and Peyton Jones (2020). *Build systems à la carte: Theory and practice*. https://doi.org/10.1017/S0956796820000088
- R08. W3C (2013). *PROV-Overview*. https://www.w3.org/TR/prov-overview/
- R09. Hinton, Vinyals and Dean (2015). *Distilling the Knowledge in a Neural Network*. https://arxiv.org/abs/1503.02531
- R10. Yao et al. (2023). *ReAct: Synergizing Reasoning and Acting in Language Models*. https://arxiv.org/abs/2210.03629
- R11. Khattab et al. (2024). *DSPy: Compiling Declarative Language Model Calls into Self-Improving Pipelines*. https://arxiv.org/abs/2310.03714
- R12. Zhang et al. (2025). *AFlow: Automating Agentic Workflow Generation*. https://arxiv.org/abs/2410.10762
- R13. Hu, Lu and Clune (2025). *Automated Design of Agentic Systems*. https://arxiv.org/abs/2408.08435
- R14. McMahan et al. (2017). *Communication-Efficient Learning of Deep Networks from Decentralized Data*. https://proceedings.mlr.press/v54/mcmahan17a.html
- R15. NIST (2023). *Artificial Intelligence Risk Management Framework (AI RMF 1.0)*. https://doi.org/10.6028/NIST.AI.100-1

## 15. Relay and research boundary

Future contributors should register comparator versions, source references, overlapping capabilities, missing functionality, adaptation cost and evaluation results. A discovery that an existing system already solves a proposed residual is a positive research contribution: inherit it, narrow the claim, and redirect the experiment. A formal novelty assessment requires a broader literature and implementation review, including EDA, component engineering, causal debugging and recent agent design work. This document does not establish priority, patentability, system superiority or an ASI pathway.

Next: [Comparative Efficiency Framework](COMPARATIVE-EFFICIENCY-FRAMEWORK.md). See also [MVP Validation Roadmap](MVP-VALIDATION-ROADMAP.md), [Open Residuals and Relay](OPEN-RESIDUALS-AND-RELAY.md) and [Research Boundaries and Governance](RESEARCH-BOUNDARIES-AND-GOVERNANCE.md).

> Inherit established intelligence mechanisms; isolate the remaining structural residuals; and qualify any proposed advantage against the strongest relevant alternative.
