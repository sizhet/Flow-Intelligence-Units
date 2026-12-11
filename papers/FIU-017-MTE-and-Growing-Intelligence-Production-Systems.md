# FIU-017 — MTE and Growing Intelligence Production Systems

**Research program:** Flow Intelligence Units (FIU)  
**Track IV:** Industrialized Intelligence Production  
**Version:** v0.1.0  
**Status:** Proposed architecture and testable research hypotheses

## Abstract

This paper integrates the preceding research on Flow Intelligence Units (FIUs), generational method learning, shared resources, industrialized method generation, intelligence productivity, and intelligence design automation within the perspective of Multi-substrate Technology Evolution (MTE). It proposes a Growing Intelligence Production System (GIPS): a system in which qualified intelligence capabilities are produced, composed, applied, evaluated, and selectively evolved, while the mechanisms responsible for their production can themselves become learning objects. The proposal distinguishes growth in intelligence stock from growth in production capability and growth in production productivity. It treats computational substrates as complementary implementation environments rather than interchangeable representations of identical intelligence. Cross-substrate transfer requires explicit capability contracts, evidence, and requalification. A bounded production-learning architecture, a cross-substrate transfer protocol, comparative experiments, and governance constraints are proposed. The potential relevance to advanced AI and ASI is a research opening, not a demonstrated trajectory or a prediction of inevitability.

![Growing Intelligence Production and MTE Pathways](../figures/Fig-020-Growing-Intelligence-Production-and-MTE-Pathways.png)

*Figure 020. Proposed relationships among computational substrates, qualified intelligence assets, production architectures, and evidence-driven production learning. Arrows represent candidate engineering interfaces, not established evolutionary laws.*

## 1. Research question and continuity

The preceding papers progressively move the object of engineering from an individual method to the system that produces methods. FIU-005 distinguishes generation from application; FIU-006 introduces relative Mother–Child roles; FIU-007 separates differential and generational lineages; FIU-008 introduces generational residual localization. FIU-009 through FIU-012 organize composition, generation, and resources as complementary planes of collective learning. FIU-013 through FIU-016 extend these ideas toward industrial production, productivity, design automation, and the possible implicit generation capabilities of LLMs.

The present question is whether these mechanisms can form a coherent, growing production system across multiple computational substrates. A second question is whether learning the production mechanism can yield a better future cost–quality frontier than repeatedly improving individual products. Neither question is answered merely by assembling more agents or generating more artifacts.

MTE provides the evolutionary perspective: a capability may be discovered in one implementation environment, represented explicitly in another, and integrated with capabilities implemented elsewhere. The engineering objective is qualified inheritance and complementary specialization, not replacement of every existing technology by a universal runtime.

## 2. From growing intelligence to growing intelligence production

A Growing Intelligence system may improve a method, enlarge its qualified method family, or acquire new application capabilities. A Growing Intelligence Production System additionally improves how those capabilities are generated, qualified, integrated, maintained, and transferred.

Three distinct growth objects are proposed:

| Growth object | Typical evidence |
|---|---|
| Intelligence stock | New qualified capability covering previously unsupported tasks |
| Production capability | A reusable generator, design method, or qualification procedure |
| Production productivity | Improved qualified utility per lifecycle cost on comparable future tasks |

The third object cannot be inferred from the first two. A larger library may increase maintenance cost; a more elaborate generator may reduce net utility. A production-learning claim therefore requires longitudinal evidence, including unsuccessful generation attempts and the cost of learning itself.

A GIPS is an architectural proposal, not a new autonomous agent category. Its learning may be partly human-directed, offline, or externally governed. An individual IU need not learn in order to participate in a growing system.

## 3. Multi-substrate Technology Evolution

A substrate is an implementation environment with particular representational, computational, and operational affordances. Examples include numerical algorithms, relational databases, symbolic rule engines, explicit structural computation, neural models, and agent orchestration runtimes. Physical hardware and software execution environments may be distinguished at finer granularity when relevant.

MTE emphasizes that a useful capability may survive changes in its implementation, but its identity cannot be established by a shared name alone. A numerical approximation, a symbolic proof, and an LLM-generated explanation may address the same task while offering different guarantees. Transfer may preserve a bounded input–output contract without preserving internal mechanisms, cost, or failure modes.

Three relations should remain distinct: migration changes the implementation of a capability; composition combines complementary capabilities; generation produces a candidate capability or architecture. One engineering event may involve all three, but each relation requires its own evidence.

## 4. Capability identity across substrates

An IU identity should refer to a versioned capability contract, not merely a code artifact or model identifier. The contract specifies task scope, input and output semantics, constraints, expected guarantees, and qualification evidence. An implementation binding identifies the substrate, runtime, dependencies, and operational limits. Execution records identify the actual binding used.

Cross-substrate equivalence is always relative to a perspective and acceptance criterion. A replacement may be acceptable for approximate retrieval but unacceptable for exact accounting. A faster implementation may violate a latency tail, privacy constraint, or numerical stability requirement.

A transfer decision can be represented as `qualified(source, target, perspective, scope, evidence)`. Qualification is directional when the target supports only a subset of source behavior. Transitivity is not assumed: accumulated approximation or changed context may invalidate a chain of individually acceptable transfers.

The system should preserve source identity, target identity, transfer event, and evidence. If a target changes the capability contract materially, it is a new capability version or a specialized IU rather than an invisible substitution.

## 5. Complementary substrate specialization

| Substrate | Candidate contribution | Important limitation |
|---|---|---|
| LLM | Proposal, language framing, abstraction, candidate diversity | Output plausibility is not qualification |
| SI structural computation | Localization, CCC comparison, differential organization, explicit method assets | Representation and search policies require validation |
| SQL and data engines | In-situ filtering, joins, aggregation, reproducible data access | Query semantics and data quality constrain results |
| Numerical computation | Optimization, geometry, simulation, continuous trajectories | Approximation and conditioning matter |
| Symbolic methods | Rule checking, constraints, proof where applicable | Formalization and tractability limits |
| Agent runtime | Tool interaction, observation, orchestration | External effects and permissions require controls |

These are functional examples, not exclusive assignments. A neural model may perform structural operations; a symbolic engine may generate candidates. Substrate selection should be driven by task evidence, guarantees, integration cost, and operational constraints rather than a fixed hierarchy of technologies.

## 6. Reference production architecture

A minimal architecture has five cooperating functions: requirement framing; candidate production; independent qualification; authorized application; and production learning. A shared resource plane supports these functions without granting unrestricted access. Composition and generational planes record different relations among the same versioned entities.

The Method Generation FIU (MG-FIU) produces candidate method artifacts. Qualified artifacts may be bound to Application Method FIUs (AM-FIUs). A Generative Method FIU (GM-FIU) is an application method that generates plans, actions, or other task-level structures. These roles are not mutually exclusive across granularity: a generator may itself be a child of a higher-level design FIU.

Production learning consumes evidence and residuals rather than unrestricted runtime traces. It proposes bounded changes to generators, resource policies, or design methods. An independent gate evaluates the proposed change before promotion. The incumbent remains available until replacement is authorized.

The architecture permits centralized, distributed, and federated implementations. A single local process with a versioned registry is sufficient for an initial MVP.

## 7. Three organizational planes and two lineages

The Composition Plane represents execution and integration relationships: which unit calls another, which interface is bound, and which constraints govern coordination. The Generational Plane represents production relationships: which generator and generation event produced a candidate. The Resource Plane represents dependencies, shared assets, access, and reuse qualification.

Differential lineage records transformations between artifact versions. Generational lineage records production events between generators and products. They are related but not interchangeable. A generator may produce a patch to an existing method; the event then participates in both lineages. Historical derivation remains distinct from feedback and runtime cycles.

Cross-plane localization asks whether a residual originates in a component, a composition, a generator, a resource, or an interaction. Typed links support competing explanations but do not establish causation. Controlled interventions and independent evidence remain necessary.

The logical planes may be implemented as views over a common typed event graph, consistent with FIU-009. Separate physical databases are not required.

## 8. Four levels of production learning

The following levels identify learning objects rather than mandatory maturity stages:

- **PL1 — Product learning:** improve a particular application method.
- **PL2 — Generator learning:** improve a Mother FIU that produces a family of methods.
- **PL3 — Production organization learning:** improve composition, resource sharing, qualification, or substrate selection policies.
- **PL4 — Production design learning:** improve the IDA method that designs or modifies production architectures.

At PL2 and above, a change may affect many future products. Its potential leverage is accompanied by a larger potential blast radius. Evaluation must therefore include unaffected task families, regression tests, and common-mode failure checks.

PL4 does not authorize a system to redefine its own objectives, permissions, or acceptance criteria. Those constraints remain externally governed. A proposal to improve a validator is itself subject to a separately controlled evaluation process.

## 9. Bounded recursive production

A production FIU may generate a candidate production FIU. This creates a recursive production relation, but not a guarantee of improvement. Each generation event must have a bounded scope, budget, depth, termination criterion, and qualification policy.

A practical recursion starts with a fixed generator and a human-reviewed candidate modification. Only after repeated evidence of safe improvement should more automated candidate production be considered. The system should never treat the mere ability to generate its successor as proof that the successor is better.

A candidate may be rejected, retained for a narrower scope, or promoted after qualification. Promotion does not automatically replace previously qualified children. Existing versions remain pinned until explicit migration and impact assessment. External side effects require separate compensation or recovery procedures; rolling back an artifact does not undo the world.

## 10. Cross-substrate transfer protocol

A proposed transfer lifecycle is:

1. Frame the capability and target task scope.
2. Collect source implementation evidence and identify semantic guarantees.
3. Abstract a candidate substrate-independent contract using CCC perspectives where useful.
4. Generate one or more target implementations.
5. Compare source and target under matched inputs, counterexamples, and resource constraints.
6. Qualify the target independently for a stated scope.
7. Register the transfer event, versioned bindings, dependencies, and residuals.
8. Monitor deployment evidence and revise, specialize, or revoke qualification when warranted.

Two-phase localization can first retrieve candidate implementations by coarse capability descriptors and then compare fine-grained semantics. Two-Ways CCC may organize supporting and opposing evidence. Neither similarity nor a successful demonstration alone establishes compatibility.

A transfer can fail constructively: the residual may reveal a substrate-specific requirement, a missing representation, or a useful specialization. Failed transfer evidence should be retained within privacy and access constraints.

## 11. LLM–SI bidirectional inheritance

FIU-016 proposes that LLMs may exhibit transferable implicit generation capabilities. A GIPS can use LLMs to propose methods, identify candidate common generators, and suggest alternative compositions. SI can organize these proposals into explicit contracts, lineages, resources, and independently qualified method families.

The reverse direction can supply qualified methods, counterexamples, structured retrieval, and tool interfaces to an LLM. This is broad functional distillation; it does not necessarily modify model weights. Persistent learning must be distinguished from in-context adaptation and external memory updates.

The G0–G6 active distillation experiment provides a starting point: define task families and validators, obtain individual methods, abstract a candidate mother, implement an explicit FIU, test held-out tasks, compare with direct LLM generation, and learn from residuals.

Successful behavioral transfer supports a claim about reusable functional capability. It does not prove that an LLM internally implements FIU structures or a particular mother-method mechanism.

## 12. Integrated intelligence and design automation

IIA supplies the representation and integration of qualified components. IDA supplies candidate architecture generation and optimization. A GIPS couples these capabilities to application evidence and production learning.

The EDA analogy is useful because it distinguishes reusable components, design descriptions, synthesis, binding, verification, and optimization. However, intelligence tasks often have open-ended semantics, uncertain environments, and incomplete validators. The analogy cannot justify treating an intelligence component as if it had the same deterministic guarantees as a digital logic cell.

An IDA FIU may select a numerical solver, an LLM proposal module, an SQL retrieval unit, and a structural qualification unit for a task family. Its design decisions should be recorded as candidate methods with evidence. A later design may reuse a verified subflow or specialize a shared resource. Architecture learning should compare the new design against a fixed incumbent and account for integration and maintenance costs.

## 13. Collective learning and federated production

Collective learning can share observations, application methods, method families, generation capabilities, and methods for improving generation capabilities. Higher-level contributions may amplify benefits across future tasks, but only if transfer and qualification costs are manageable.

The four leverage mechanisms of FIU-012 — generation, learning, resource, and composition — are complementary. Their effects may overlap. A shared generator may benefit from shared tools, while a composition improvement may reduce qualification cost. Benefits should not be added without accounting for interactions.

Federation allows local units to retain specialized data and execution authority while contributing qualified artifacts or abstracted residuals. Shared resources may be promoted or specialized according to evidence, not merely generational kinship. A common generator can also propagate common defects; independent validation and diverse perspectives are essential counterweights.

## 14. Production productivity and scaling

For a fixed evaluation horizon, define a proposed productivity measure as `P = U / C`, where U is qualified application utility and C is full lifecycle cost. Costs include framing, generation, qualification, integration, execution, maintenance, learning, and retirement. Hard safety and correctness constraints are acceptance gates, not benefits that can be traded away for lower cost.

For an incumbent and a candidate production architecture, compare productivity on matched tasks and report quality, coverage, latency, and risk separately. A production-learning intervention is economically favorable only if expected future benefits exceed its learning, requalification, migration, and maintenance costs under the chosen horizon and uncertainty assumptions.

For illustration, suppose a redesign costs 80 units and reduces the cost of each future qualified task from 12 to 9 units at equal utility. The simple break-even condition is `3N > 80`, or at least 27 tasks. If requalification adds 40 units, the threshold becomes 41 tasks for strictly positive savings. These are hypothetical arithmetic examples, not measured performance.

Qualification throughput, resource capacity, and human review may become bottlenecks even when generation is cheap. Scaling the production mechanism must therefore include scaling the ability to reject, maintain, and retire products.

## 15. Four cross-domain research environments

| Flow structure | Candidate production-learning object | Qualification example |
|---|---|---|
| Calling Paths and AI Coding | Generator of testable repair or implementation subflows | Held-out tests and regression checks |
| Method Learning Framework | Generator of candidate application methods | Independent task-family evaluator |
| Market Informetrics | Generator of normalization and diagnostic methods | Chronological holdout, leakage controls, cost-aware evaluation |
| Trajectory Channel Intelligence | Generator of channel construction and selection methods | Geometric validity and held-out trajectory performance |

These domains share a production-learning skeleton while retaining their native semantics. A market pattern cannot be qualified by a software unit test alone; a trajectory channel cannot be reduced to a discrete calling path without accounting for geometric error. Cross-domain relay should transfer an abstract method only after identifying the relevant invariants and residuals.

## 16. Illustrative bottom-up MVP

Consider a synthetic trajectory-processing task family. A baseline numerical method constructs cross-sections under fixed sampling assumptions. An LLM proposes alternative alignment and outlier policies. An SI registry stores candidate method contracts and differential variants. A numerical validator evaluates geometry and held-out trajectories. A SQL engine retrieves historical observations and versioned evidence.

A Mother FIU produces candidate child methods for different sampling regimes. When multiple children fail under irregular sampling, generational residual localization compares a shared alignment assumption, a data adapter defect, and an evaluator artifact as competing causes. A controlled Delta changes one candidate cause at a time. The selected modification is promoted only if held-out performance improves and unaffected regimes remain within acceptance bounds.

This example is a proposed laboratory, not an implemented system. It demonstrates why heterogeneous computation, explicit production lineage, and independent qualification can be useful together. The same experiment should also be run with simpler scripts and conventional orchestration to determine whether FIU organization adds value.

## 17. Minimal production-learning algorithm

```text
INPUT: task_family, incumbent, registry, external_policy, budget
freeze evaluation scope and independent acceptance criteria
while budget permits and termination criteria are not met:
    candidates = propose_bounded_changes(incumbent, qualified_evidence)
    for candidate in candidates:
        check contracts, permissions, dependencies and impact scope
        if admissible:
            evaluate candidate on development tasks and regressions
            record cost, failures, evidence and lineage
    select candidate using predeclared development criteria
    evaluate selected candidate on protected held-out tasks
    if independent gate approves and lifecycle benefit is supported:
        register new qualified version; authorize scoped deployment
    else:
        retain incumbent; archive residuals and rejected candidates
    update budget and stop on insufficient evidence or excessive risk
RETURN: qualified versions, evidence, costs, unresolved residuals
```

Protected evaluation data should not become an iterative optimization target. Repeated selection requires fresh holdouts or an appropriate statistical protocol. The independent gate may be deterministic, human-reviewed, or a combination, depending on task risk. The algorithm is a specification sketch, not a complete implementation.

## 18. Comparative validation roadmap

Start with a fixed task family and reproducible baselines. Compare A: direct LLM or independent method development; B: conventional reusable workflow and resource registry; C: fixed Mother–Child FIU with explicit qualification; D: the same architecture with bounded generational learning; E: D with cross-substrate transfer and IDA-assisted design. Keep task splits, tool access, evaluation criteria, and budget accounting comparable. Where architecture differences change cost, report both equal-budget and equal-quality comparisons.

Measure qualified coverage, utility, total cost, marginal cost, regression rate, transfer success, review effort, and time to recovery. Record failed candidates and common-mode errors. Use ablations to isolate resource reuse, generational learning, and design learning. Evaluate multiple task families and repeated seeds where stochastic generation is involved.

Proposed hypotheses refine H03–H10 of the FIU program: cross-substrate contracts reduce integration effort without weakening guarantees; bounded mother learning improves future family-level productivity; resource and composition learning improve lifecycle cost; explicit production learning provides gains beyond fixed orchestration. Null or negative results are valid outcomes. Existing synthesis, workflow, AutoML, and meta-learning techniques are necessary baselines; a systematic related-work review remains open.

## 19. Governance, failure modes, and potential ASI pathways

Production systems can amplify errors as well as capabilities. Correlated generator defects, evaluator leakage, resource poisoning, unauthorized tool use, uncontrolled recursion, and maintenance debt can erase apparent productivity gains. Governance must constrain generation scope, execution authority, resource access, promotion, and retirement. Audit records, version pinning, independent validation, human escalation, and stop conditions should be integral to the architecture.

A possible MTE pathway is increasing cooperation among specialized substrates, qualified component libraries, and learning production mechanisms. This could contribute to more capable AI systems. It is not evidence that ASI will emerge, that recursive improvement is unbounded, or that FIU is a necessary or sufficient route. Other architectures may achieve comparable or superior outcomes.

The research program should prioritize bounded, useful engineering demonstrations over speculative capability escalation. Objectives, permissions, and acceptance criteria must not be silently rewritten by generated successors. Deployment decisions remain subject to external governance and domain-specific risk assessment.

## 20. Conclusion and relay invitation

The central proposal is to treat intelligence production itself as a qualified, composable, and learnable engineering capability. MTE supplies a perspective on inheritance across computational substrates; IU/FIU supplies candidate organizational contracts; generational learning supplies a feedback mechanism; shared resources and collective learning supply potential leverage; IIA and IDA supply candidate integration and design mechanisms.

The strongest claim currently justified is architectural: these mechanisms can be specified together and tested through bounded comparative experiments. Their empirical productivity, generality, and long-term evolutionary significance remain open.

> Grow qualified intelligence assets; learn the mechanisms that produce them; qualify every transfer and every production change against evidence and lifecycle cost.

The next research track examines how the diverse Agent ecosystem may contribute observations, methods, and production capabilities to this architecture without sacrificing its exploratory diversity.

### Related papers and engineering assets

- [FIU-012 — Collective Generational Learning](FIU-012-Collective-Generational-Learning-and-Comparative-Leverage.md)
- [FIU-013 — Industrialized Method Generation](FIU-013-From-Artisanal-Discovery-to-Industrialized-Method-Generation.md)
- [FIU-014 — Intelligence Productivity](FIU-014-Intelligence-Productivity-and-Generational-Scaling.md)
- [FIU-015 — Integrated Intelligence and Design Automation](FIU-015-Integrated-Intelligence-and-Design-Automation.md)
- [FIU-016 — LLM as a Potential Pioneer](FIU-016-LLM-as-a-Potential-Pioneer-of-Intelligence-Production.md)
- [FIU-018 — From Agentic Exploration to Structured Intelligence Production](FIU-018-From-Agentic-Exploration-to-Structured-Intelligence-Production.md)
- [SPEC-001 — IU Identity and Capability Contract](../specs/SPEC-001-IU-Identity-and-Capability-Contract.md)
- [SPEC-009 — Qualification Evidence and Residual Interfaces](../specs/SPEC-009-Qualification-Evidence-and-Residual-Interfaces.md)
- [SPEC-012 — Intelligence Productivity and MVP Evaluation](../specs/SPEC-012-Intelligence-Productivity-and-MVP-Evaluation.md)
- [EX-012 — Integrated Intelligence Production MVP](../examples/EX-012-Integrated-Intelligence-Production-MVP.md)
- [EXT-004 — Cross-Substrate IU Identity and MTE](../extensions/EXT-004-Cross-Substrate-IU-Identity-and-MTE.md)
- [EXT-007 — Intelligence Production Scaling and Potential ASI Pathways](../extensions/EXT-007-Intelligence-Production-Scaling-and-Potential-ASI-Pathways.md)
- [EXT-008 — Governance of Recursive and Industrialized Intelligence Production](../extensions/EXT-008-Governance-of-Recursive-and-Industrialized-Intelligence-Production.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

**Release note:** v0.1.0 establishes a conceptual architecture and proposed validation program. No benchmark, implemented GIPS, cross-substrate equivalence result, or ASI claim is reported as validated. Relative links refer to the planned FIU repository assets.
