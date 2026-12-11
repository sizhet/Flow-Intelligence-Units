# FIU-015 — Integrated Intelligence and Design Automation

**Research Program:** Flow Intelligence Units (FIU)  
**Subtitle:** From Comparative Flow Structures to Industrialized, Integrated, and Growing Intelligence Production  
**Track IV:** Industrialized Intelligence Production  
**Version:** v0.1.0  
**Status:** Proposed architecture, engineering analogy, and testable research hypotheses

## Abstract

Industrialized method generation creates a new engineering problem: how to organize independently developed intelligence capabilities into qualified, maintainable systems, and how to automate and learn the design of those systems. This paper proposes Integrated Intelligence Architecture (IIA) and Intelligence Design Automation (IDA) as complementary research directions within the IU/FIU framework. Drawing a bounded analogy with integrated circuits and electronic design automation (EDA), it investigates capability contracts, reusable intelligence components, hierarchical composition, architecture synthesis, resource allocation, verification, and controlled evolution. Composition, generational, and resource planes provide distinct organizational views; differential and generational lineages preserve the evidence needed for design repair and learning. IDA is treated as a potential Mother FIU whose products are candidate integrated architectures, and whose own design methods may become learning objects. The proposed MVP compares conventional workflow engineering, direct LLM generation, reusable component assembly, and evidence-driven architecture generation under matched quality and cost constraints. The analogy is functional rather than physical, and neither an empirical productivity advantage nor an inevitable trajectory toward artificial superintelligence is asserted.

![Integrated intelligence and design automation](../figures/Fig-015-Integrated-Intelligence-and-Design-Automation.png)

*Figure 015. Proposed IIA/IDA architecture: reusable IU/FIU libraries, design requirements, architecture generation, independent qualification, deployment, and residual-driven design learning. Conceptual architecture, not an implemented system.*

## 1. From industrialized production to integrated design

FIU-013 distinguished the production of methods from the production of the capabilities that generate methods. FIU-014 introduced lifecycle productivity and generational scaling. These developments raise a further question: can the organization of many intelligence capabilities itself become an engineered product?

A method that solves one task may depend on localization, proposal generation, execution, evaluation, and evidence archival. Each activity may be implemented by an independently evolving IU. Their composition may form a FIU, and several such FIUs may constitute a larger production system. A growing library makes many compositions possible, but does not tell us which composition is suitable, affordable, or safe.

The integration problem therefore concerns the selection, binding, coordination, qualification, and maintenance of capabilities under explicit requirements. The design problem concerns generating and improving the methods that perform integration. Neither problem disappears merely because an LLM can generate a workflow description.

## 2. Two complementary research objects

**Integrated Intelligence Architecture (IIA)** is a proposed organization of identifiable intelligence capabilities, their interactions, resources, and qualification obligations into a system intended to satisfy a declared capability contract.

**Intelligence Design Automation (IDA)** is a proposed family of methods and tools for generating, analyzing, binding, qualifying, and evolving candidate integrated intelligence architectures under declared objectives and constraints.

IIA is the design object; IDA is the design capability. A particular IDA implementation may itself be an IIA. This recursive relationship does not require unbounded recursion: a design process can be fixed, manually governed, or restricted to a finite design space.

An architecture is not identical to its execution trace. A design describes allowed interactions and obligations; an instance binds versions and resources; a trace records what occurred. Qualification applies to a stated architecture or instance and scope, not to every possible future execution.

## 3. The EDA analogy and its boundaries

| EDA concept | Candidate IIA/IDA counterpart | Important difference |
|---|---|---|
| Standard cell | Contracted IU | Capability may be probabilistic or context-dependent |
| Reusable IP core | Qualified FIU or method family | Evidence and applicability may expire |
| Hardware description | Typed intelligence architecture specification | May express semantic, event-driven, and continuous behavior |
| Logic synthesis | Candidate flow generation and decomposition | Requirements may be incomplete or ambiguous |
| Placement and routing | Substrate binding, communication, and resource allocation | Logical dependencies are not physical wires |
| Timing and power analysis | Latency, budget, reliability, and resource analysis | Cost and quality can depend on task distributions |
| Design verification | Contract checks, simulation, held-out tasks, independent evaluation | General semantic correctness may be undecidable or unobservable |
| SoC or chiplet integration | Hierarchical or federated IU/FIU composition | No claim of physical chip equivalence |

The analogy suggests a productive division of engineering labor: library development, design representation, synthesis, integration, verification, and lifecycle management. It does not establish that intelligence has the same algebra, determinism, or verification guarantees as digital logic.

Existing workflow engines, software component systems, program synthesis, compiler optimization, AutoML, and agent orchestration already implement portions of this division. IDA is a research proposal for their possible integration with explicit generational learning and structural residual localization, not a claim to have invented automated design.

## 4. Intelligence components and reusable IP

An IU is an identifiable, callable, composable, and evaluable organizational unit of intelligence capability. A FIU realizes capability through a flow of interacting intelligence activities. Either may serve as a reusable design component when its contract and evidence permit.

A component library should expose stable identity, version, capability, input and output semantics, state assumptions, resource dependencies, failure behavior, permissions, and qualification scope. A component may be implemented by a deterministic algorithm, an LLM call, a database operation, an agent, a human review step, or a hybrid subsystem.

The term intelligence IP is used here as an engineering analogy for reusable capability assets; it does not determine legal ownership or licensing. Actual reuse requires appropriate authorization and license compatibility.

A useful library contains not only components but also negative evidence, known incompatibilities, alternative implementations, and applicability boundaries. A component that performs well in isolation may fail when composed with another component whose assumptions differ.

## 5. Architecture representation and design contracts

A candidate architecture should be representable independently of any single runtime. A minimal design record may look as follows:

```yaml
architecture_id: example.method-production
version: 0.1.0-candidate
requirements_ref: req:normalization-family:v1
nodes:
  - id: frame
    capability_ref: iu:task-framing:v1
  - id: propose
    capability_ref: fiu:method-proposal:v2
  - id: qualify
    capability_ref: iu:independent-evaluator:v1
edges:
  - from: frame
    to: propose
    type: data_dependency
  - from: propose
    to: qualify
    type: candidate_submission
constraints:
  max_candidates: 8
  max_cost_units: 100
  independent_qualification: true
resources:
  - ref: resource:training-fixtures:v3
    access: read_only
status: candidate
```

This illustrative record is not a normative schema. SPEC-001 through SPEC-009 define the intended contract boundaries. An actual design may also require event semantics, parallel joins, recursive termination, continuous trajectory constraints, compensation policies, and explicit state ownership.

A design language should preserve semantic obligations rather than merely serialize a graph. For example, a trajectory channel may impose geometric constraints that cannot be reduced to a sequence of discrete node labels without losing information.

## 6. Three-plane organization of integrated intelligence

IIA uses the three organizational planes introduced in FIU-009.

- The **Composition Plane** describes callable components, flow structure, data and control dependencies, and coordination.
- The **Generational Plane** records which Mother FIUs generated candidate architectures, methods, or components, with versioned generation events.
- The **Resource Plane** describes shared tools, intermediate results, evidence, data, and execution dependencies.

These are logical views, not a requirement for three physical databases. A common identity and version system connects the views. Differential lineage records transformations across versions, while generational lineage records production relationships. A composition edge does not imply generation, and a generation edge does not imply resource compatibility.

Cross-plane queries support design analysis: which architectures use a component, which generator produced them, which evidence justified their deployment, and which shared resource change may affect them? These questions are essential to controlled maintenance and cannot reliably be answered by a flat inventory alone.

## 7. Architecture synthesis as a generative method

IDA may be modeled as a Method Generation FIU (MG-FIU) that produces candidate architecture artifacts. When activated, a qualified architecture may instantiate an Application Method FIU (AM-FIU). A Generative Method FIU (GM-FIU) is the subset of application methods that dynamically generate plans, actions, or other operational structures.

This distinction prevents conflating a generated architecture with a generative architecture. A generated fixed workflow need not generate anything during application. Conversely, a manually designed workflow may implement a generative method.

Architecture synthesis begins with requirements, searches available capabilities, proposes decompositions, selects compatible components, binds resources, and emits candidates with explicit assumptions. It may use deterministic search, constraint solving, optimization, LLM proposals, or combinations of these. The synthesis method itself is a candidate learning object.

## 8. A proposed IDA lifecycle

| Stage | Activity | Output |
|---|---|---|
| D0 | Frame task family, objectives, constraints | Versioned requirements |
| D1 | Localize relevant capabilities and resources | Candidate component set |
| D2 | Generate alternative architectures | Candidate designs |
| D3 | Bind versions, substrates, and resources | Executable candidate instances |
| D4 | Check contracts and structural obligations | Static qualification evidence |
| D5 | Simulate and test independently | Behavioral evidence and residuals |
| D6 | Select or reject under declared policy | Qualified design or rejection record |
| D7 | Deploy within authorized scope and monitor | Execution traces and application evidence |
| D8 | Localize residuals and propose controlled changes | Candidate design or generator updates |

Stages may repeat or run in parallel. Rejection is a legitimate output. Deployment is not automatic merely because a candidate passes a local test. External actions require appropriate authorization, and high-impact changes may require human approval.

## 9. Two-phase localization and design-space reduction

A large component library creates a combinatorial design space. SI offers a proposed two-phase localization strategy. First, approximate retrieval uses capability descriptions, metric embeddings, CCC encodings, and organizational indexes to identify promising regions. Second, structural qualification checks detailed contracts, evidence, dependencies, and negative conditions.

Differential trees can organize related capability variants and support coarse-to-fine exploration. Two-Ways CCC can compare required and offered conditions in both directions, identifying missing obligations and incompatible surplus assumptions. These mechanisms propose and filter candidates; they do not guarantee globally optimal designs.

Granularity Relay is a design decision: a complete FIU may be reused as a black box when its contract suffices, or decomposed into smaller IUs when residuals demand finer control. The preferred granularity is the coarsest one that meets the task and qualification requirements, subject to empirical comparison.

## 10. Binding, allocation, and heterogeneous substrates

A logical architecture may have multiple implementations. A localization IU may use a vector index, SQL query, differential tree, or a hybrid method. A proposal IU may use different LLMs or deterministic generators. Binding selects implementations, versions, and execution locations under constraints.

The placement-and-routing analogy is useful for investigating communication costs, data locality, concurrency, latency, privacy boundaries, and resource contention. It is not a literal physical layout problem. A design may deliberately keep sensitive data local while sharing abstracted residuals with a federated learning system.

MTE provides a broader research perspective: capability identity and evidence may be carried across substrates when equivalence is qualified. Changing the implementation substrate does not automatically preserve behavior. Cross-substrate transfer must be tested under the same contract and relevant operating conditions.

## 11. Verification as a first-class design capability

Verification should be designed into the architecture rather than appended after generation. Structural checks may establish type compatibility, bounded recursion, explicit permissions, and required evidence links. Behavioral checks may assess correctness, robustness, calibration, cost, and recovery under declared conditions.

The proposal generator should not be the sole authority that qualifies its own products. Independent evaluators, held-out tasks, deterministic oracles where available, and adversarial tests reduce common-mode failures. Evaluators themselves need versioning and qualification.

A passed test establishes evidence only within its scope. It does not prove general correctness for open-ended tasks. Unknowns should remain visible, and the system should abstain or escalate when qualification is insufficient. The architecture must support rejection, bounded retries, and safe termination.

## 12. Delta-aware architecture evolution

A design may fail because of a local component, a composition decision, a shared resource, a generator, or an evaluator. Generational Residual Localization (FIU-008) and the three-plane organization help identify competing explanations.

CDE provides a proposed mechanism for controlled design changes: preserve the baseline, declare a Delta, identify affected dependencies, execute an isolated comparison, and accept or reject the change according to independent evidence. Unaffected intermediate results may be reused only if their dependency and compatibility contracts remain valid.

Rollback of a design record is not rollback of external effects. Deployment policies must distinguish reversible internal state from irreversible actions and require compensation or human intervention where necessary.

A new generator version does not automatically invalidate every architecture generated by its predecessor. Impact analysis and evidence determine whether requalification is required.

## 13. Three levels of design intelligence

| Level | Learning or automation object | Example |
|---|---|---|
| L1 — Production Automation | Execution of an existing production design | Run a qualified method-generation pipeline |
| L2 — Architecture Generation | Construction of candidate production designs | Generate a new pipeline from reusable IUs |
| L3 — Architecture Learning | Improvement of the design method itself | Learn when a different decomposition reduces future qualification cost |

L3 is particularly relevant to growing intelligence production. A Mother IDA FIU may generate Child architecture FIUs, receive evidence from their application, and improve its synthesis or binding methods. The resulting improvement must be measured on future tasks rather than only on the examples used for repair.

These levels are functional distinctions, not intelligence ranks. A system may excel at L1 and lack L2 or L3. A human-designed fixed synthesis algorithm can be useful without autonomous learning.

## 14. An illustrative bottom-up design case

Consider a family of market-curve normalization tasks, with different sampling intervals, missing-data patterns, and alignment objectives. An IDA candidate generator retrieves framing, normalization, localization, and evaluation IUs. It proposes a simple fixed normalization flow and an adaptive flow with an explicit missingness branch.

The two candidates share immutable training fixtures and an independent evaluator. Their versions and resource dependencies are recorded. Held-out synthetic curves test shape preservation, leakage avoidance, and sensitivity to missing data. Suppose the adaptive flow improves one task subset but exceeds its latency budget on another. The result is a residual, not a universal preference for adaptation.

A controlled design Delta might introduce a cheap missingness diagnostic before selecting the adaptive branch. A further experiment could determine whether the diagnostic is reusable across task families. If so, it becomes a candidate for resource promotion; if not, it remains local. If many generated architectures exhibit the same unnecessary adaptive branch, the Mother IDA FIU becomes a candidate repair target.

This scenario is illustrative. No market performance or trading profitability is claimed. A similar design experiment can use AI coding, general method learning, or trajectory-channel computation with domain-appropriate independent validators.

## 15. A bounded design-and-learning loop

```text
DESIGN(requirements, library, budget):
    snapshot := pin_versions(library, requirements)
    candidates := propose_architectures(snapshot, budget)
    qualified := []
    for candidate in bounded(candidates, budget):
        if not structural_checks(candidate):
            archive_rejection(candidate)
            continue
        evidence := independent_evaluate(candidate, budget)
        archive(candidate, evidence, lineage, dependencies)
        if qualification_policy_accepts(evidence):
            qualified.append(candidate)
    return select_under_constraints(qualified) or ABSTAIN

LEARN_DESIGN_METHOD(child_evidence, baseline_generator):
    hypotheses := localize_competing_residual_causes(child_evidence)
    delta := propose_bounded_generator_change(hypotheses)
    if independent_future_task_comparison(delta, baseline_generator):
        return approved_versioned_update(delta)
    return baseline_generator
```

This pseudocode is a conceptual skeleton. A practical implementation must specify cost accounting, held-out data management, evaluation thresholds, state isolation, permissions, and termination. The acceptance comparison must include maintenance and qualification cost, not merely candidate generation speed.

## 16. LLMs, agents, and existing design automation

LLMs may propose decompositions, translate requirements into candidate flow descriptions, and suggest component substitutions. Their behavioral ability to generate useful methods motivates the hypothesis that they already possess some implicit design-production capability. It does not establish a particular internal Mother FIU representation.

Agent frameworks may supply execution, tool access, orchestration, and observable traces. Agent-to-FIU distillation can extract candidate reusable subflows from those traces, subject to independent qualification. Existing workflow engines, compilers, synthesis tools, and optimization systems should be treated as reusable baselines and possible components rather than displaced by terminology.

IDA may therefore be hybrid: LLM proposal, deterministic structural checks, conventional optimization, domain-specific validation, and SI residual-driven learning. The division of labor is itself a research object. FIU-016 and FIU-019 develop the LLM and agent directions further.

## 17. Collective learning and design productivity

The four leverage mechanisms of FIU-012 apply to integrated design. Generation leverage shares synthesis capability; learning leverage aggregates child architecture evidence; resource leverage shares qualified tools and intermediate results; composition leverage reuses integrated subsystems.

The productivity measure from FIU-014 should include requirements engineering, library maintenance, candidate generation, integration, verification, deployment, monitoring, repair, and governance. A faster synthesis process that creates more costly validation work may reduce total productivity.

For illustration, if conventional design costs 100 units per task and an IDA library costs 300 units to establish plus 60 units per task, break-even occurs at 7.5 tasks, or eight whole tasks for strict savings. At ten tasks the illustrative costs are 1,000 and 900 units. This calculation assumes matched quality, constant marginal cost, and no omitted lifecycle expenses; it is not empirical evidence.

## 18. MVP and comparative validation

Start with a small library of versioned components, one task family, a typed architecture record, and an independent evaluator. Avoid building a general-purpose design language or distributed platform before the integration benefit is demonstrated.

Compare four conditions: A, conventional manually engineered workflows; B, direct LLM-generated workflows; C, reusable contracted IU/FIU assembly; D, reusable assembly plus Mother IDA generation and residual-driven learning. All conditions should have comparable task information, tool access, compute budgets, and acceptance criteria. Report human effort separately and include it in total cost under declared valuation assumptions.

Measure held-out task success, integration defects, qualification cost, total lifecycle cost, reuse frequency, recovery effort, and the effect of generator updates on future tasks. Use repeated task families and multiple seeds where applicable. Ablate resource reuse, lineage-aware localization, and learned synthesis independently when feasible.

The MVP should test whether a design capability can improve across generations without degrading qualification or governance. A null or negative result is valuable evidence about the boundaries of the proposed architecture.

## 19. Testable hypotheses and research boundaries

| Local hypothesis | Proposed test | Evidence against |
|---|---|---|
| IDA-H1: contracts reduce integration cost | Compare C with A/B at matched quality | Equal or higher lifecycle cost |
| IDA-H2: multi-plane organization improves repair localization | Inject known component, resource, and generator defects | No improvement over ordinary provenance |
| IDA-H3: learned synthesis improves future designs | Compare D with frozen C or frozen generator | No held-out improvement or quality regression |
| IDA-H4: shared design resources improve productivity | Ablate resource reuse under matched validation | Savings offset by invalidation or maintenance |
| IDA-H5: hierarchical composition improves design scalability | Compare flat and hierarchical designs across complexity levels | Integration overhead dominates |

These local hypotheses refine the repository-wide H02, H03, H04, H05, H06, and H10. They are not validated claims. No universal architecture language, automatic semantic verification, or inevitable scaling law is proposed as established fact.

Recursive design must remain bounded by budgets, authorization, independent qualification, and explicit stopping conditions. Correlated defects, stale evidence, hidden resource dependencies, and excessive component proliferation are material risks. Potential ASI relevance remains a long-term research question, not a forecast or a justification for unrestricted self-modification.

## 20. Conclusion: learning the design of intelligence production

IIA and IDA extend the FIU research program from reusable methods to reusable and learnable design capabilities. The EDA analogy provides a useful engineering vocabulary for component libraries, hierarchical integration, synthesis, binding, and verification, while the distinctive FIU research question concerns generational feedback and the learning of production architecture itself.

The central proposition is:

> A qualified intelligence architecture can be a product; the capability that designs it can be a means of production; the method that improves that design capability can itself become a learning object.

The immediate objective is modest: demonstrate a bounded, independently evaluated design-and-learning loop that improves useful outcomes per lifecycle cost. Broader industrialized and integrated intelligence production should be investigated through incremental evidence, open interfaces, and collective learning rather than assumed from analogy.

## Repository navigation

- Previous: [FIU-014 — Intelligence Productivity and Generational Scaling](FIU-014-Intelligence-Productivity-and-Generational-Scaling.md)
- Next: [FIU-016 — LLM as a Potential Pioneer of Intelligence Production](FIU-016-LLM-as-a-Potential-Pioneer-of-Intelligence-Production.md)
- Foundations: [FIU-003](FIU-003-Intelligence-Units-and-Flow-Intelligence-Units.md), [FIU-004](FIU-004-Recursive-Composition-and-Multi-Granularity-Intelligence.md), [FIU-009](FIU-009-Multi-Plane-Organization-of-Intelligence-Units.md), [FIU-013](FIU-013-From-Artisanal-Discovery-to-Industrialized-Method-Generation.md)
- Specifications: [SPEC-003](../specs/SPEC-003-Recursive-Composition-and-Calling-Interfaces.md), [SPEC-006](../specs/SPEC-006-Multi-Plane-Organization-and-Indexing.md), [SPEC-008](../specs/SPEC-008-Delta-Aware-Reuse-and-Controlled-Evolution.md), [SPEC-009](../specs/SPEC-009-Qualification-Evidence-and-Residual-Interfaces.md), [SPEC-012](../specs/SPEC-012-Intelligence-Productivity-and-MVP-Evaluation.md)
- Example: [EX-012 — Integrated Intelligence Production MVP](../examples/EX-012-Integrated-Intelligence-Production-MVP.md)
- Extension: [EXT-003 — Intelligence Design Automation and EDA-Inspired Engineering](../extensions/EXT-003-Intelligence-Design-Automation-and-EDA-Inspired-Engineering.md)
- Research: [Baselines and Related Work](../research/BASELINES-AND-RELATED-WORK.md), [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md), [Research Boundaries and Governance](../research/RESEARCH-BOUNDARIES-AND-GOVERNANCE.md)

**Release note:** v0.1.0 is a specification-first research proposal. The figure, linked specifications, examples, and research records are planned repository assets; their references do not imply implementation or empirical validation. The EDA mapping is an engineering analogy, and the numerical example is hypothetical. A systematic related-work comparison remains a research task.
