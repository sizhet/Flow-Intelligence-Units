# FIU-001 — Introduction and Research Vision

## Flow Intelligence Units (FIU)
### From Comparative Flow Structures to Industrialized, Integrated, and Growing Intelligence Production

**Series:** Flow Intelligence Units (FIU)  
**Version:** v0.1.0  
**Date:** 2026-12-10  
**Status:** Research vision and proposed architecture; specification-first, not an experimentally validated system.

![FIU research architecture](../figures/Fig-001-Flow-Intelligence-Units-Research-Architecture.png)

*Figure 1. Proposed research architecture, from comparative flow structures to growing intelligence production. Connections indicate research relationships rather than demonstrated technological transitions.*

## Abstract

Intelligence engineering increasingly involves not only the execution of individual methods but also the generation, selection, composition, qualification, reuse, and evolution of methods. Calling paths, growing method-learning frameworks, market informetrics, trajectory channels, and contemporary AI agents provide distinct examples of this broader organizational problem.

This research program introduces the Intelligence Unit (IU) and Flow Intelligence Unit (FIU) as substrate-neutral capability abstractions. It investigates whether common flow structures can be organized into reusable, recursively composable intelligence components while preserving domain-specific semantics. A central proposal is the explicit Mother–Child relationship between a method-generation FIU and the method capabilities it produces. Such relationships make generation itself an object of engineering, qualification, and learning. Shared tools, intermediate results, evidence, and other resources may further reduce the marginal cost of producing and applying method families.

The long-term vision is a transition from largely artisanal method discovery toward industrialized, integrated, and growing intelligence production. Large language models (LLMs) may already exhibit aspects of implicit intelligence production, while agent ecosystems provide a rich environment for distributed engineering exploration. FIU seeks to investigate how these achievements can be inherited, qualified, integrated, and evolved through open Collective Learning. The proposed architecture is a complementary research pathway, not a claim of superiority over existing systems or a demonstrated route to artificial superintelligence (ASI).

**Keywords:** Intelligence Unit, Flow Intelligence Unit, method generation, Mother–Child FIU, generational learning, resource reuse, Collective Learning, intelligence productivity, agent integration, MTE.

## 1. Research motivation

A successful method is valuable. A reusable mechanism that generates a family of successful methods may be more valuable under suitable economic and technical conditions. A system that learns to improve such a mechanism introduces a further level of potential leverage.

The research question is therefore not merely how to solve a task, but how to organize the production of task-solving capabilities so that useful experience can accumulate across tasks, generations, implementations, and research communities.

Three complementary concerns motivate FIU:

- **Representation:** how intelligence structures are expressed, compared, and localized.
- **Learning and evolution:** how methods are acquired, qualified, transferred, repaired, and grown.
- **Production and integration:** how intelligence capabilities and their generation mechanisms are composed, produced, reused, and collectively improved.

FIU concentrates on the third concern while inheriting the first two from the Structural Intelligence (SI) research program. These are complementary perspectives, not a mandatory hierarchy of software layers.

## 2. Comparative foundations: four flow structures

The program begins with four existing research settings rather than a universal runtime design.

| Setting | Flow organization | Local intelligence | Whole-flow capability | Generation and application |
|---|---|---|---|---|
| Calling paths | SOS-related calls and transitions | Selection, switching, branching | Coordinated task execution, including AI coding | Generate a calling path; apply it |
| Method learning | Frame, propose, execute, qualify, archive | Candidate diversity and controlled trials | Growing method capability | Generate a method; apply it |
| Market informetrics | Framing, CCC encoding, pattern discovery, evidence and archival | Pattern selection, alternative hypotheses, intervention detection | Market perception and decision support | Generate a candidate pattern method; evaluate and apply it |
| Trajectory channels | Ordered observations, time or spatial slicing, cross-sections and transitions | Localization, channel selection, switching | Coordinated navigation or process decisions | Construct a channel or trajectory method; use it |

Four comparative dimensions are especially important: step and transition structure; per-node decision intelligence; whole-flow coordination and capability; and the dual relationship between method generation and method application.

Structural resemblance does not imply computational equivalence. A continuous trajectory channel cannot be reduced without qualification to a discrete calling path. Market evidence is subject to temporal leakage, changing regimes, and intervention. A method-learning flow requires independent evaluation, not merely successful execution. Whole-flow capability must be established through task-level evidence rather than inferred from the number or sophistication of its nodes.

The goal is **demand-driven unification**: retain domain-specific semantics and unify only those structures whose reuse produces demonstrable benefits. See [FIU-002](FIU-002-Comparative-Analysis-of-Flow-Intelligence.md).

## 3. Fundamental abstractions: IU and FIU

### 3.1 Intelligence Unit (IU)

An **Intelligence Unit (IU)** is an identifiable, callable, composable, and evaluable organizational unit of intelligence capability, potentially supporting learning, adaptation, and evolution across different computational substrates.

An IU may be implemented by a deterministic algorithm, a learned model, an LLM invocation, a professional software component, an agent, or a composite system. Autonomous learning is not a prerequisite. A fixed algorithm can be a valid IU if its capability and operating contract are sufficiently specified.

A minimal capability contract should identify the unit, its version, inputs and outputs, scope, constraints, resource dependencies, and qualification status. State, permissions, side effects, and failure semantics are included where applicable. The proposed contract is developed in [SPEC-001](../specs/SPEC-001-IU-Identity-and-Capability-Contract.md).

### 3.2 Flow Intelligence Unit (FIU)

A **Flow Intelligence Unit (FIU)** is an IU whose capability is realized through the organization, coordination, generation, execution, or evolution of a flow of interacting intelligence activities.

A FIU is not merely a graph or a recorded sequence. Its capability depends on the semantics of its nodes, transitions, decisions, constraints, and execution environment. Flow schemas, instances, execution traces, and families must be distinguished. A trace may provide evidence for a reusable method, but does not automatically constitute one.

FIUs may organize sequential, conditional, parallel, recursive, event-driven, continuous, or hybrid activities. A node may itself be a FIU; a sub-flow may be encapsulated as an IU; a whole system at one granularity may be a component at another. Granularity is a design and potentially a learning variable, not a fixed universal partition.

### 3.3 Relationships to existing abstractions

| Abstraction | Primary research perspective |
|---|---|
| CCC | Structural expression, comparison, localization, and computation |
| IU | Capability encapsulation and composition |
| FIU | Capability realized through flow organization |
| Brain Unit (BU) | Professional functional division within an intelligence architecture |
| Agent | A subject with some degree of autonomous decision and action |

These categories overlap without being interchangeable. An agent can contain FIUs and can itself be encapsulated as an IU. A FIU can coordinate agents and non-agent algorithms. CCC structures may support IU expression, qualification, and localization without being replaced by IU terminology. See [FIU-003](FIU-003-Intelligence-Units-and-Flow-Intelligence-Units.md) and [FIU-004](FIU-004-Recursive-Composition-and-Multi-Granularity-Intelligence.md).

## 4. Dual-level method intelligence and Mother–Child relationships

The central structural proposal is to distinguish the intelligence that generates a method from the intelligence that applies the resulting method.

- **Method Generation FIU (MG-FIU):** frames a problem, proposes candidate methods, coordinates qualification, and archives accepted method artifacts.
- **Application Method FIU (AM-FIU):** localizes an applicable method, binds it to a task, executes it, and evaluates its outcome.
- **Generative Method FIU (GM-FIU):** an AM-FIU that dynamically generates plans, paths, actions, or other outputs as part of its application capability.

A generated method is not necessarily generative. A generated fixed sorting routine, for example, may be an application method without being a GM-FIU.

A Mother FIU (Generating FIU) produces a Child FIU (Generated FIU) through a recorded generation event. These are relative roles, not permanent categories or intelligence ranks. A child may become a mother in another generation. Generation may involve multiple sources, human contributions, existing artifacts, and external tools. Not every existing method has an identifiable explicit mother.

```mermaid
flowchart TD
    A[Mother FIU: generation capability] --> B[Candidate method artifacts]
    B --> C[Independent qualification]
    C --> D[Accepted child FIU versions]
    D --> E[Application and evaluation]
    E --> F[Evidence and residuals]
    F --> G[Generational learning and controlled Delta]
    G --> A
    C --> H[Rejected candidates and counterexamples]
    H --> G
```

Generation produces candidates, not automatic qualification. Child versions retain their own evidence and applicability boundaries. Updating a mother does not silently replace or invalidate every child; impact analysis and requalification determine the appropriate action.

The research opportunity is to make the production mechanism itself an intelligence asset and a learning object. This enables a recursive question: can a FIU generate or improve the FIUs that generate methods?

For v0.1.0, the MVP should focus on two explicit levels and bounded generation. Higher-order recursion remains a research extension. See [FIU-005](FIU-005-Dual-Level-Method-Intelligence.md) and [FIU-006](FIU-006-Mother-Child-FIU-and-Recursive-Generation.md).

## 5. Two lineages and generational residual localization

A **Differential Lineage** records how a capability changes through revisions, local Deltas, branching, merging, or rollback. A **Generational Lineage** records how a capability participates in producing another capability.

The two relations must not be conflated. A revised mother and a revised child may each have their own differential histories while generation events connect specific versions across those histories. Generation records should identify contributing sources and preserve provenance; recursive roles do not require cyclic provenance for a single event.

When several child methods exhibit related failures, the common generation mechanism becomes a candidate location for diagnosis. However, shared data, resources, evaluators, or environmental changes may also explain correlated residuals. Controlled Delta experiments should discriminate among these alternatives before modifying the mother.

This motivates **Generational Residual Localization**: deciding whether a residual is best addressed at a child, a shared resource, a mother, or a higher organizational level. Two-Ways CCC, differential trees, and CDE provide candidate tools for localization, qualification, and reversible intervention. Their effectiveness in this setting remains to be evaluated.

See [FIU-007](FIU-007-Differential-and-Generational-Lineages.md) and [FIU-008](FIU-008-Generational-Residual-Localization-and-Method-Learning.md).

## 6. Multi-plane organization and shared resources

The Mother–Child relationship is not only generational. It creates opportunities for substantial engineering reuse.

A mother and its children may share tool libraries, method components, intermediate results, structural indexes, qualification suites, evidence, and execution facilities. Related children may reuse common preprocessing or partial computations rather than independently rebuilding them. Unrelated FIUs may also share resources when their contracts are compatible.

Three organizational planes are proposed:

| Plane | Organizing question |
|---|---|
| Composition Plane | Which units compose or call which other units? |
| Generational Plane | Which capabilities participate in generating which capabilities? |
| Resource Plane | Which units consume, produce, or share which resources? |

The Shared Resource Plane (SRP) need not be centralized or owned by a mother. Resource promotion can elevate a qualified local asset to family-wide or cross-family use. Resource specialization can create a local variant where common resources are insufficient.

Delta-aware reuse requires explicit dependencies, compatible input and perspective semantics, version checks, freshness, permission checks, and invalidation rules. For example, changing one stage of a market-pattern pipeline may permit reuse of unaffected preprocessing results, but only if their dependencies and qualification remain valid. Evidence reuse likewise does not imply automatic transfer of qualification.

Generational kinship is not a resource-access permission or a proof of reuse eligibility. Resource sharing must respect isolation, licensing, confidentiality, and cost-benefit constraints.

See [FIU-009](FIU-009-Multi-Plane-Organization-of-Intelligence-Units.md), [FIU-010](FIU-010-Shared-Resources-and-Intermediate-Result-Reuse.md), and [FIU-011](FIU-011-Resource-Promotion-Specialization-and-Growth.md).

## 7. Collective Learning and comparative leverage

Four potential efficiency mechanisms motivate the architecture.

| Leverage | Mechanism | Representative measurement |
|---|---|---|
| Generational | Reuse a generation capability across a method family | Cost per independently qualified child |
| Learning | Aggregate child evidence to improve shared mechanisms | Held-out improvement per learning budget |
| Resource | Reuse tools, intermediate results, and qualified assets | Avoided computation and net lifecycle cost |
| Composition | Combine existing capabilities into new qualified flows | Integration cost and successful novel task coverage |

These mechanisms can reinforce one another, but their gains may overlap and must not be double-counted. Negative transfer, shared defects, coordination costs, and excessive candidate proliferation may eliminate their advantages.

A simple illustrative production model compares independent development cost `n × c` with shared generation cost `S + n × m`, where `S` is the setup cost and `m` the marginal cost per qualified child. Under constant costs and equivalent quality, sharing becomes no more expensive when `n × (c − m) ≥ S`. If `c ≤ m`, there is no positive setup cost that can be recovered by this model. Actual comparisons must include validation, integration, resource invalidation, maintenance, and governance costs.

The central Collective Learning proposition is to move beyond sharing results and individual methods toward sharing the intelligence that generates methods, the resources that make production efficient, and the mechanisms that improve all three.

This does not require a centralized learning system. Independent communities may contribute compatible capability contracts, qualified methods, counterexamples, generation strategies, or reusable resources while retaining local data and implementation autonomy.

See [FIU-012](FIU-012-Collective-Generational-Learning-and-Comparative-Leverage.md).

## 8. Evolution of the mode of intelligence production

Industrial history offers an analogy for a possible change in intelligence engineering. Artisanal production relies heavily on individual expertise and repeated local effort. Industrial production introduces standardized components, specialized tools, reusable intermediate products, production lines, quality control, and systematic improvement of production processes.

Method generation is not historically devoid of automation: constructive mathematics, compilers, program synthesis, automated machine learning, evolutionary search, and workflow systems already automate important aspects of it. FIU investigates whether their lessons can be extended and integrated across a broader range of intelligence capabilities.

| Industrial analogy | FIU research counterpart |
|---|---|
| Standardized component | IU capability contract |
| Production line | Method Generation FIU |
| Product family | Qualified child methods |
| Shared tools and intermediate products | Shared Resource Plane |
| Quality control | Independent qualification and evidence |
| Process improvement | Generational feedback and method learning |
| Production equipment as a product | FIU-to-FIU generation |

The intended transition is from discovering useful methods individually toward systematically producing, qualifying, integrating, and improving method families. The analogy is not a claim that all intelligence can be standardized or that this transition has already been achieved.

### 8.1 Intelligence productivity

Distinguish intelligence stock (available qualified capability), intelligence productivity (qualified capability produced per resource expenditure), and intelligence production learning (improvement of the production mechanism itself).

An illustrative productivity measure is:

`P = Σ(w_i × ΔU_i) / C_total`

Here `ΔU_i` is an independently evaluated incremental capability benefit, `w_i` is a declared task weight, and `C_total` includes generation, qualification, integration, maintenance, and relevant governance costs. Costs must use a consistent unit or be reported as a vector. Benefits must be measured against a stated baseline and overlapping gains must be accounted for. This is a proposed evaluation construct, not a universal intelligence metric.

### 8.2 Integrated intelligence and design automation

Integrated circuit engineering suggests a further research aperture: standardized cell libraries, IP cores, synthesis, placement, routing, and verification enable complex systems to be assembled from reusable components.

An **Integrated Intelligence Architecture (IIA)** might similarly organize qualified IUs and FIUs into larger systems. **Intelligence Design Automation (IDA)** could investigate automated capability decomposition, architecture synthesis, resource binding, integration, and qualification from requirements.

The analogy concerns computational organization first, not a claim about physical chip implementation. Stateful, stochastic, context-sensitive, and learning components require verification approaches beyond those of ordinary deterministic logic. IIA and IDA remain future research directions.

See [FIU-013](FIU-013-From-Artisanal-Discovery-to-Industrialized-Method-Generation.md), [FIU-014](FIU-014-Intelligence-Productivity-and-Generational-Scaling.md), and [FIU-015](FIU-015-Integrated-Intelligence-and-Design-Automation.md).

## 9. LLMs as potential pioneers of industrialized intelligence production

LLMs provide a compelling research setting because they can rapidly generate candidate programs, explanations, plans, and methods across many task domains. Their success may reflect not only accumulated knowledge and individual methods but also implicit learning of reusable generation, composition, and organization capabilities.

This is an explanatory hypothesis, complementary to parameter scaling, data scaling, compute scaling, optimization, and existing generalization research. It does not establish that LLMs internally implement explicit Mother–Child FIUs.

Learning speed must distinguish training efficiency, in-context adaptation, method generation speed, and persistent capability learning. Rapid generation or contextual adaptation does not establish persistent parameter or method updates.

An active distillation experiment can collect methods generated for related tasks, extract a candidate mother method, express it as a FIU, and test its ability to produce qualified methods for held-out task families. Direct LLM generation and explicit FIU-assisted generation should be compared under controlled budgets. Successful behavioral distillation would establish the utility of the extracted structure, not prove its internal neural realization.

The complementary engineering opportunity is bidirectional: LLMs can contribute broad knowledge, imitation, abstraction, and candidate generation; explicit FIUs can contribute traceability, qualification, resource organization, and persistent controlled learning. Both may benefit from the other's achievements.

See [FIU-016](FIU-016-LLM-as-a-Potential-Pioneer-of-Intelligence-Production.md).

## 10. Agent ecosystems: from exploratory engineering to collective production

The expanding ecosystem of agents, tools, skills, workflows, and multi-agent systems can be viewed as a distributed exploratory phase of intelligence engineering. The informal Old Wild West analogy highlights diversity and rapid experimentation, alongside the possibility of repeated, isolated trial and error. It is not a dismissal of existing agent engineering or standardization efforts.

FIU proposes an integration perspective rather than a replacement framework. Existing agent capabilities can be adapted through lightweight contracts. Observable execution traces may support extraction of candidate reusable flows, followed by independent qualification and held-out testing. Agent builders may serve as candidate Mother FIUs when they generate reusable capabilities; learning to improve the builder is a distinct further objective.

A proposed Agent-to-FIU distillation loop is:

1. Execute an existing agent on a real task under bounded permissions.
2. Collect authorized observable calls, state changes, outcomes, and evidence.
3. Extract candidate IUs and sub-flows, including applicability constraints.
4. Qualify candidates independently and test on unseen tasks.
5. Archive accepted versions, dependencies, and residuals.
6. Use cross-child evidence to improve generation mechanisms through controlled changes.

Not every trace yields a reusable method. Privacy, access controls, proprietary assets, and external side effects must be respected. Existing workflow orchestration, tool protocols, interoperability standards, observability, and evaluation systems should be inherited wherever useful.

The objective is to transform isolated trial and error into collectively accumulated trial and error, and potentially into generationally leveraged Collective Learning, while preserving exploratory diversity.

See [FIU-018](FIU-018-From-Agentic-Exploration-to-Structured-Intelligence-Production.md), [FIU-019](FIU-019-Agent-to-FIU-Distillation-and-Integration.md), and [FIU-020](FIU-020-Open-Agent-Ecosystems-and-Collective-Intelligence-Production.md).

## 11. Five research tracks

| Track | Papers | Central question |
|---|---|---|
| I — Structural Unification | FIU-001–004 | How can capabilities and flows be expressed and recursively composed? |
| II — Generational Intelligence | FIU-005–008 | How can generation relationships become explicit learning objects? |
| III — Collective Learning Leverage | FIU-009–012 | Under what conditions do shared generation, learning, resources, and composition reduce costs? |
| IV — Industrialized Intelligence Production | FIU-013–017 | Can intelligence production itself become increasingly systematic, integrated, and learnable? |
| V — Agent Ecosystem Integration | FIU-018–020 | How can existing distributed engineering achievements become reusable collective assets? |

These tracks connect structural proposals to testable engineering questions and then to longer-term research apertures. Specifications define proposed contracts; examples illustrate or prescribe experiments; extensions explore hypotheses beyond the initial MVP. None should be interpreted as evidence of implementation merely because a document exists.

## 12. MVP and comparative evaluation

The initial program should avoid building a universal agent runtime. A lightweight implementation can reuse existing algorithms, agent systems, and workflow facilities.

| Stage | Target |
|---|---|
| M0 | Establish existing agent and algorithm baselines |
| M1 | Represent IU contracts, FIU schemas, and observable traces |
| M2 | Record bounded Mother–Child generation and independent qualification |
| M3 | Implement shared resources, dependency checks, and Delta-aware reuse |
| M4 | Aggregate generational residuals and test controlled mother-method repair |
| M5 | Test LLM distillation and cross-agent integration |
| M6 | Evaluate cumulative intelligence production and learning efficiency |

Four comparison groups are proposed: direct LLM; conventional agent or workflow; agent with a reusable IU/FIU library; and agent with a growing Mother–Child FIU architecture. Where possible, use factorial ablations to isolate generation, learning, resource, and composition effects. Control model version, task distribution, tools, permissions, evaluation criteria, and total budget, including setup and maintenance. Use held-out tasks, repeated trials, and report uncertainty and failures.

Priority experiments are [EX-005](../examples/EX-005-Mother-FIU-and-Child-Method-Family.md), [EX-007](../examples/EX-007-Shared-Tool-and-Intermediate-Result-Reuse.md), [EX-010](../examples/EX-010-LLM-Implicit-Mother-Method-Distillation-Lab.md), and [EX-011](../examples/EX-011-Agent-to-FIU-Extraction-and-Reuse-Lab.md).

## 13. Testable research hypotheses

| ID | Proposed hypothesis | Potential disconfirming evidence |
|---|---|---|
| H01 | Common flow structures have engineering reuse value | Semantic adaptation costs exceed reuse gains |
| H02 | IU/FIU contracts reduce integration cost | Equivalent baseline interfaces integrate more efficiently |
| H03 | Mother FIUs improve method-family production efficiency | Setup and qualification costs outweigh marginal savings |
| H04 | Cross-child residuals improve mother-method learning | Controlled repairs do not improve held-out children |
| H05 | Shared tools and intermediate results reduce total cost | Invalidation and coordination costs erase savings |
| H06 | Delta-aware reuse improves controlled proliferation efficiency | Full recomputation is cheaper or more reliable |
| H07 | Shared generation capability improves collective learning | Sharing individual methods performs equally well or better |
| H08 | LLM behavior reflects transferable generation and organization capabilities | Extracted generation structures fail to transfer beyond matched baselines |
| H09 | Agent experience can become persistent qualified FIU assets | Extracted flows fail independent reuse tests |
| H10 | Intelligence productivity can itself be improved through learning | Repeated production-learning cycles yield no net held-out improvement |

H08's behavioral formulation is distinct from any claim about internal neural mechanisms. Failure of a particular extraction technique does not by itself disprove all implicit generation learning. The detailed protocols belong in [TESTABLE-HYPOTHESES](../research/TESTABLE-HYPOTHESES.md).

## 14. Research inheritance and related work

FIU inherits SI research on CCC and encoding, differential trees, Two-Ways CCC, CDE, method evolution and transfer (MET), dynamic growing method learning (DGML-IFL), imitation-based method transfer (IBMT), growing rule and method intelligence (GRMI), calling-path intelligence, multi-plane organization, market informetrics, residual and directional intelligence, trajectory channels, and controlled method proliferation.

Representative project entry points include [MET](https://github.com/sizhet/Method-Evolution-and-Transfer), [DGML-IFL](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization), [IBMT](https://github.com/sizhet/Imitation-Based-Method-Transfer), [GRMI](https://github.com/sizhet/Growing-Rule-and-Method-Intelligence), [MI-SESI](https://github.com/sizhet/Market-Informetrics-and-Structural-Intelligence), and [RDI](https://github.com/sizhet/Residual-and-Directional-Intelligence). These are research lineage pointers, not independent empirical validation.

External comparison should cover workflow management, process mining, hierarchical task networks, behavior trees, component-based software, incremental computation, provenance, program synthesis, meta-learning, agent interoperability, and evaluation. FIU does not claim to invent these mechanisms. Its proposed contribution is their comparative organization around explicit capability production, generational relationships, shared resources, and collective method learning. A systematic related-work and naming-collision review remains necessary before asserting novelty. See [BASELINES-AND-RELATED-WORK](../research/BASELINES-AND-RELATED-WORK.md).

## 15. MTE, governance, and potential ASI pathways

Multi-substrate Technology Evolution (MTE) provides a long-term perspective in which conventional software, LLMs, SI structures, agents, and other computational substrates can inherit and complement one another. Capability identity may persist across implementations when contracts and evidence support it; requalification is required when semantics or operating conditions change.

Industrialized intelligence production may be one complementary pathway toward increasingly capable intelligence systems. It is neither necessary nor sufficient for ASI, and no ASI capability is claimed here.

Scaling production must be accompanied by scaling qualification, constraints, and governance. Shared generation defects can propagate across children. Unbounded recursion and candidate proliferation can exhaust resources. Common standards can suppress useful diversity. Accordingly, the architecture should support bounded recursion, explicit budgets, least-privilege access, independent evaluation, versioned changes, rollback, human oversight, and termination mechanisms. Irreversible external actions require safeguards beyond internal Delta rollback.

See [FIU-017](FIU-017-MTE-and-Growing-Intelligence-Production-Systems.md) and [RESEARCH-BOUNDARIES-AND-GOVERNANCE](../research/RESEARCH-BOUNDARIES-AND-GOVERNANCE.md).

## 16. Evidence status and release boundaries

| Research element | Status at v0.1.0 planning |
|---|---|
| IU/FIU definitions and terminology | Proposed definitions |
| Mother–Child and three-plane organization | Proposed architecture |
| Cost models and examples | Illustrative models and experiment designs |
| Comparative efficiency advantages | Unvalidated research hypotheses |
| LLM implicit mother methods | Behavioral and mechanistic research hypotheses |
| Agent-to-FIU integration | Proposed engineering pathway |
| IIA, IDA, and ASI implications | Future research directions |

This introduction reports no completed benchmark, measured speedup, validated universal schema, or implemented industrial production system. Planned companion files and figures are referenced using their canonical repository paths and must be generated and checked before release.

## 17. Collective Learning invitation

The research program invites contributions at multiple granularities: a qualified IU, a reusable FIU, a counterexample, a resource contract, an agent adapter, a mother-method extraction experiment, or a controlled comparative evaluation. Negative results and limits of unification are valuable contributions.

The objective is not to force a single architecture on a diverse ecosystem, but to discover which shared structures and production mechanisms make collective progress more efficient and reliable.

> Share useful methods. Share the intelligence that generates methods. Share the resources that make generation and application efficient. Collectively learn and evolve all three.

## 18. Conclusion

FIU begins with comparative flow intelligence and extends toward the engineering of intelligence production itself. IU/FIU provides the proposed capability vocabulary; Mother–Child relationships make generation explicit; multiple organizational planes support composition and resource reuse; qualification and controlled evolution support cumulative learning.

LLMs may offer an early example of implicit intelligence production, and agent ecosystems provide a valuable distributed exploration environment. Their achievements should be inherited and tested, not replaced by an unvalidated universal framework.

The highest research vision is the **Evolution of the Mode of Intelligence Production**: to investigate how intelligence capabilities, their production mechanisms, and the methods that improve those mechanisms can become increasingly reusable, composable, qualified, and collectively learnable.

The immediate task is modest and concrete: establish the contracts, build bounded experiments, compare against strong baselines, preserve evidence and counterexamples, and invite independent research relays.

---

**Navigation:** [Repository README](../README.md) · [Next: FIU-002](FIU-002-Comparative-Analysis-of-Flow-Intelligence.md) · [MVP roadmap](../research/MVP-VALIDATION-ROADMAP.md) · [Relay invitation](../RELAY-INVITATION.md)
