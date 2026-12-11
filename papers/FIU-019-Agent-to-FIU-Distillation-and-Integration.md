# FIU-019 — Agent-to-FIU Distillation and Integration

**Research program:** Flow Intelligence Units (FIU)  
**Subtitle:** From Comparative Flow Structures to Industrialized, Integrated, and Growing Intelligence Production  
**Track V:** Agent Ecosystem Integration  
**Version:** v0.1.0  
**Status:** Proposed architecture and testable research hypotheses

## Abstract

Agent ecosystems provide a distributed environment for exploring intelligence capabilities through language, tools, workflows, environmental interaction, and task execution. Yet successful execution does not by itself establish a durable, transferable method. This paper proposes Agent-to-FIU Distillation (AFD), an evidence-driven process for extracting candidate Intelligence Units (IUs), Flow Intelligence Units (FIUs), and generation capabilities from observable agent behavior and authorized artifacts. Candidate capabilities are independently qualified, integrated through explicit contracts, and subjected to continuing application and generational learning. Three organizational planes distinguish composition, generation, and resource dependencies. Differential and generational lineages preserve the history of extracted and subsequently evolved assets. The proposal connects open agent ecosystems with structured intelligence production without requiring agents to adopt a common internal implementation. A bottom-up experimental framework compares direct LLM execution, conventional agent workflows, reusable FIUs, and growing Mother–Child FIU families under matched task and resource constraints. The principal hypothesis is that selective extraction and qualification can improve lifecycle productivity when transferable structure exists and reuse opportunities justify extraction costs. No experimental result or claim about inaccessible model internals is asserted.

![Fig-019 — Agent-to-FIU and Open Collective Learning](../figures/Fig-019-Agent-to-FIU-and-Open-Collective-Learning.png)

*Figure 019. Proposed transition from observable agent exploration to qualified intelligence assets, open integration, and generational feedback. The figure is a conceptual architecture, not evidence of implemented capability.*

## 1. Research problem and motivation

An agent can complete a task through a mixture of model inference, tool calls, retrieved information, human guidance, and environmental feedback. A successful run is valuable evidence, but its value may remain tied to a particular task, model, tool configuration, or runtime. Repeating the entire exploration for related tasks may be unnecessary if a stable method can be identified and reused.

The research question is not whether agents should be replaced by FIUs. It is whether their exploration can supply evidence for reusable intelligence assets and whether those assets can improve subsequent agent exploration. The intended relationship is reciprocal: agents discover and exercise capabilities; FIUs organize qualified capabilities; agents subsequently call, test, and challenge those capabilities.

Existing workflow libraries, agent orchestration, tool registries, program synthesis, and experience replay already address parts of this problem. AFD proposes a particular integration of structural extraction, independent qualification, typed lineage, shared resources, and generational learning. Its incremental contribution must be demonstrated against those positive baselines rather than assumed from terminology.

## 2. Operational definitions and boundaries

An IU is an identifiable, callable, composable, and evaluable organizational unit of intelligence capability. An FIU is an IU whose capability is realized through the organization, coordination, generation, execution, or evolution of interacting intelligence activities.

Agent-to-FIU Distillation is the controlled transformation of observable agent activities and authorized artifacts into candidate intelligence capability specifications, followed by implementation, independent qualification, and integration where justified.

Distillation here denotes functional abstraction and transfer. It need not involve neural weight training. A distilled artifact may be a deterministic function, a symbolic rule, a workflow, a model-assisted procedure, or a hybrid. An agent may contain FIUs, call external FIUs, or itself be encapsulated as an IU. These are organizational roles, not intelligence rankings.

A trace is evidence of execution. A method is a reusable prescription or capability with declared applicability. A flow schema describes organization; a flow instance binds that schema to a task; an execution trace records a particular run; a flow family organizes related variants. These objects must not be conflated.

## 3. Three levels of distillation

| Level | Extraction target | Qualification question |
|---|---|---|
| Activity distillation | Local transformation, decision, or tool-mediated capability | Does the capability work within its declared scope? |
| Flow distillation | Coordinated activities, transitions, branches, and recovery policies | Does the organization improve task outcomes across relevant cases? |
| Generational distillation | A mechanism that produces related methods or architectures | Does the generator produce useful children on unseen tasks? |

The levels are recursive and can coexist. A flow extracted at one granularity may become a node in a larger flow. A generation FIU may itself be generated by another FIU. The appropriate granularity is an empirical design choice: a large extracted flow may preserve useful coordination but be difficult to transfer; a small IU may be reusable but lose the context that made it effective.

The default MVP strategy is to extract the coarsest sufficient capability that has a stable contract and a measurable reuse opportunity. Finer decomposition is justified by residuals, integration requirements, or comparative experiments.

## 4. Evidence capture and admissibility

Capture authorized observable events: task requirements, tool requests and responses, state changes, externally supplied plans, branch decisions exposed by the runtime, error reports, outputs, evaluation results, and resource versions. Record timestamps or ordering, task identity, environment, model configuration when available, permissions, and evidence provenance.

Do not require private chain-of-thought or infer hidden neural mechanisms from visible traces. A reconstructed decision rule is a candidate explanation of behavior, not a verified account of internal reasoning. Missing events should be marked unknown rather than invented.

Evidence collection must respect consent, data minimization, access controls, licensing, and retention constraints. Credentials and unnecessary personal information must not enter reusable assets. Sensitive traces may remain local while authorized summaries or test cases are shared. Redaction must be recorded when it changes the evidential meaning of an event.

## 5. AFD lifecycle: D0–D8

| Stage | Activity | Output |
|---|---|---|
| D0 | Frame task family, baseline, permissions, and evaluation | Experiment contract |
| D1 | Capture observable runs and outcomes | Versioned evidence bundle |
| D2 | Localize recurring activities and structural residuals | Candidate regions and contrasts |
| D3 | Abstract capabilities, flow schemas, and applicability | Candidate IU/FIU contracts |
| D4 | Implement or adapt candidates | Executable candidate artifacts |
| D5 | Independently qualify and challenge candidates | Scoped qualification records |
| D6 | Register and integrate approved assets | Versioned bindings and dependencies |
| D7 | Observe subsequent application | Utility, cost, failure, and residual evidence |
| D8 | Localize and learn product, generator, or organization | Controlled Delta proposals |

The lifecycle is iterative, not a mandatory linear pipeline. D5 can reject a candidate or return it to D3. D7 can trigger suspension. D8 may conclude that no change is justified. Each iteration has explicit budget and termination conditions. Extraction is optional when the expected benefit is insufficient.

## 6. Structural localization and candidate discovery

The first phase uses inexpensive retrieval over task descriptors, tool signatures, event types, metric encodings, and coarse flow patterns. The second phase examines the actual evidence, constraints, dependencies, and structural differences of shortlisted candidates. CCC representations and differential trees can support both phases without requiring all agent runtimes to use the same internal representation.

Two-Ways CCC supplies a useful qualification orientation: search for evidence that supports a proposed common structure and actively search for cases that contradict it. A common sequence of calls may reflect a tool requirement rather than a transferable decision method. Conversely, different sequences may realize the same capability under different resource bindings.

Candidate boundaries should be challenged by removing activities, replacing resources, varying inputs, and testing failure recovery. Structural similarity is a retrieval signal, not permission to reuse. A candidate should include explicit preconditions, postconditions, state assumptions, and uncertainty about unobserved dependencies.

## 7. From traces to flow semantics

Represent candidate flows as typed nodes and transitions with explicit data, control, evidence, and resource references. Preserve conditional branches, parallel activities, synchronization, recursive calls, event triggers, and continuous or hybrid computation where applicable. A trajectory-channel computation should not be reduced to a simple discrete sequence if its geometry determines behavior.

Per-node intelligence may select a candidate, switch a method, request evidence, or propose a controlled Delta. Whole-flow intelligence may coordinate goals, constraints, recovery, and evaluation across nodes. Neither property follows automatically from the existence of a graph.

Extraction should distinguish necessary ordering from incidental ordering. For example, two independent data queries may have occurred sequentially because of runtime scheduling. A parallel candidate may be valid, but only after dependency and resource contention checks. Similarly, an observed recovery path should not become a universal rule until its triggering conditions have been tested.

## 8. Capability contracts and agent adapters

An adapter translates between an agent runtime and a declared IU/FIU interface. It is not required to expose the agent's internal model or orchestration. The contract should specify identity, version, scope, input and output schemas, state semantics, permissions, resource dependencies, cost limits, failure behavior, and evidence obligations.

Illustrative candidate record (not a finalized SPEC-011 schema):

```yaml
unit_id: fiu:example:normalization-selection
version: 0.1.0
kind: FIU
status: candidate
capability: select_and_validate_normalization
scope:
  domain: synthetic_time_series
  exclusions: [unverified_live_trading]
inputs: [series_ref, task_constraints, evaluation_policy]
outputs: [method_ref, evidence_ref, residual_ref]
state: explicit_versioned_context
permissions: [read_authorized_dataset, execute_sandbox_test]
resources:
  - id: resource:normalization-library
    version: 1.0.0
qualification:
  status: pending
  evaluator_ref: evaluator:heldout-series-v1
provenance:
  source_trace_refs: [trace:example-01, trace:example-02]
limits:
  max_candidates: 5
  max_runtime_seconds: 120
```

The record separates a candidate from a qualified deployment. Runtime bindings must enforce permissions rather than merely document them. A caller cannot obtain greater authority through an adapter than its approved task and resource policies allow. Errors should distinguish unsupported inputs, unavailable resources, failed qualification, and execution failure.

## 9. Independent qualification and counterexamples

Qualification evaluates a candidate against declared scope, task utility, reliability, cost, and safety constraints. Use held-out tasks and an evaluator not controlled solely by the candidate generator. Where possible, use deterministic tests, independently specified reference solutions, or blinded human evaluation. A separate model evaluator can help but may share biases with the generator.

Qualification should include negative cases, resource substitution, malformed inputs, distribution shift, and recovery behavior. A successful replay of the original trace is insufficient evidence of transfer. A failed candidate can still contribute useful residuals or a narrower applicability hypothesis.

Qualification is versioned and scoped. Changes in model, resource, environment, contract, or evaluator may require requalification. Authorization for deployment is separate from technical qualification. An asset that is qualified for simulation is not automatically qualified for real-world execution.

## 10. Three-plane integration and lineage

The Composition Plane records calls, containment, coordination, and runtime bindings. The Generational Plane records which generation events produced which candidate artifacts, including extraction and multi-source generation. The Resource Plane records tools, intermediate results, evidence, and other dependencies.

An agent trace can contribute evidence to a generation event without itself becoming a Mother FIU. If a repeatable extraction capability generates a candidate FIU, that capability can be represented as a candidate generating FIU. A subsequent repair of the extracted FIU is a differential event; if a generator produces the repair, both differential and generational relationships may be recorded.

Typed events preserve provenance. Differential trees and generational views support localization. Resource references expose shared causes of failure. Runtime feedback cycles must not be confused with historical derivation. Version-pinned bindings allow controlled comparison and avoid silently changing previously qualified applications.

## 11. Shared resources and Delta-aware reuse

Agents may repeatedly compute similar intermediate results, retrieve the same evidence, or invoke the same tools. AFD can identify candidate resources independently of extracting a complete method. Resource promotion makes qualified local resources available to a broader family; specialization creates variants when shared resources fail local requirements.

Reuse requires compatible inputs, dependencies, versions, permissions, and validity conditions. A change in a normalization policy, for example, may invalidate downstream features while leaving raw data retrieval valid. CDE supports reversible state changes and controlled recomputation where the runtime permits them. External effects require separate compensation or prevention; they cannot be assumed reversible.

A resource may be shared across unrelated FIUs. Generational kinship creates opportunities, not automatic compatibility. The Resource Plane should support invalidation, dependency traversal, revocation, and retention policies. Reuse savings must include lookup, validation, storage, and maintenance overhead.

## 12. Generational distillation and Agent Builders

An Agent Builder may be a candidate Mother FIU if it realizes a repeatable capability for generating agent configurations, methods, or architectures. Its children may be agent implementations, FIU artifacts, or hybrid configurations. The mother role is relative to a documented generation event, not a claim of greater intelligence.

Generational distillation compares multiple generated artifacts and their application evidence to infer a candidate shared generator. It may use parameterized templates, rule sets, search policies, or LLM-assisted generation. Qualification must test the generator on unseen tasks, not merely evaluate its existing children.

Repeated child failures can motivate a mother-level investigation, but competing causes include shared tools, data, evaluation policies, environment, and correlated model errors. Controlled Delta experiments should distinguish these explanations. Updating a mother does not automatically replace or invalidate all existing children.

## 13. Bidirectional integration and learning

AFD is not a one-way migration away from agents. A qualified FIU can be called by an agent as a tool, embedded in its workflow, or used to generate a task-specific method. Agents can provide environmental evidence, discover exceptions, and propose alternative flows. This creates a forward path from exploration to assets and a backward path from application to learning.

LLM-assisted abstraction may produce candidate contracts or methods from authorized traces. FIU-to-LLM feedback can supply qualified examples, retrieved methods, counterexamples, and structured tool interfaces. Such feedback does not imply persistent parameter learning unless an actual training process is performed and evaluated.

The learning target may be the child method, its generator, the resource organization, or the extraction policy itself. Repeatedly poor extraction choices are evidence for investigating the distillation method rather than merely repairing its products.

## 14. Proposed algorithm skeleton

```text
AFD(task_family, authorized_runs, registry, budget):
    establish baseline and independent evaluation policy
    evidence = normalize_observable_events(authorized_runs)
    regions = coarse_localize(evidence, registry)
    candidates = refine_and_abstract(regions, evidence)
    for candidate in bounded_rank(candidates, budget):
        contract = declare_scope_dependencies_permissions(candidate)
        artifact = implement_or_adapt(candidate, contract)
        report = independent_qualify(artifact, heldout_tasks)
        if report.passes_scope_and_policy:
            register_versioned_asset(artifact, report, lineage)
            bind_only_with_authorization(artifact)
        else:
            retain_admissible_residual(report)
    observe authorized subsequent applications
    localize competing causes of recurring residuals
    propose bounded product, generator, or organization deltas
    qualify changes before promotion; preserve rollback bindings
    return assets, evidence, residuals, full_cost_record
```

This is an algorithmic research skeleton, not executable software. Ranking should account for expected reuse, uncertainty, qualification cost, and potential risk. Budget exhaustion or lack of evidence should terminate the attempt without forcing an extraction. A registry entry must never bypass deployment approval.

## 15. Illustrative bottom-up experiment

Consider a synthetic market-curve task family requiring selection of a normalization method, feature computation, and held-out evaluation. Agents explore several candidate methods under a fixed budget. Their observable traces reveal a recurring sequence: inspect missingness, choose a normalization policy, compute features, test invariance, and record residuals.

A candidate flow is extracted with explicit branching for missing values and scale changes. A shared raw-data resource is registered separately from derived features. The candidate is tested on unseen synthetic series, including discontinuities and missing blocks. If a recurring failure appears across children, compare a generator policy change with a shared library repair and a local child repair while holding other factors constant.

This example illustrates how AFD, resource reuse, and generational localization can cooperate. It is not a trading strategy, a backtest, or evidence of financial performance. The same design can be exercised with coding tasks, generic method-generation tasks, and trajectory-channel computations. Each domain requires its own independent evaluator and meaningful applicability constraints.

## 16. Comparative productivity and break-even

Let N be the number of comparable tasks, b the baseline per-task cost, F the fixed extraction and qualification cost, r the per-task cost after integration, and M(N) the additional lifecycle maintenance cost. Under equal qualified utility, AFD has a cost advantage when:

`N(b - r) > F + M(N)`.

For an illustrative constant maintenance cost of 2 units per task, b = 20, r = 10, and F = 80, the break-even point is N = 10. At N = 20, baseline cost is 400 and AFD cost is 320, a 20% reduction. This is arithmetic under assumptions, not measured performance. If reuse frequency is low, validation is expensive, or the extracted method reduces quality, the advantage may disappear.

Report qualified utility per total lifecycle cost alongside absolute quality, latency, failure rate, human effort, and resource consumption. Include failed extraction attempts, rejected candidates, requalification, integration, and maintenance. Do not count generated artifacts as qualified intelligence stock or double-count savings from overlapping leverage mechanisms.

## 17. MVP comparison and ablation design

| Group | Architecture |
|---|---|
| A | Direct LLM |
| B | Conventional agent or workflow with reasonable existing reuse |
| C | Agent with qualified reusable IU/FIU assets |
| D | Agent with growing Mother–Child FIU families |

Use matched task families, model versions, tool permissions, independent evaluators, and comparable budgets. Report both fixed-budget utility and cost-to-target-quality. Separate discovery, qualification, and held-out evaluation sets. Repeat across seeds or task samples and report uncertainty. For longitudinal experiments, expose groups to equivalent feedback opportunities and account for accumulated maintenance costs.

Ablations should isolate structural localization, shared resources, independent qualification, and generational feedback where meaningful. Compare against ordinary workflow extraction and parameterized templates, not only against unstructured prompting. Avoid giving the FIU group privileged test information. Evaluate negative-transfer cases and tasks for which extraction is not expected to pay off.

## 18. Open interoperability and collective learning

Open integration should use portable capability contracts and adapters rather than a mandatory agent runtime. Existing tool-access protocols, agent communication mechanisms, workflow engines, and registries can provide transport or execution foundations. FIU-specific semantics concern qualified capability, lineage, resource dependencies, and learning; they do not require replacing those foundations.

A contribution to collective learning may be an authorized evidence bundle, a qualified method, a method family, a generation capability, or a method for improving generation. Contributors may retain local execution and sensitive data while sharing permitted abstractions. Provenance, licensing, revocation, and qualification scope must travel with shared assets.

An open ecosystem should support competing generators and evaluators, independent replication, and alternative perspectives. A single registry or mother is not required. Federation can preserve diversity while making compatible assets discoverable. The next paper develops this ecosystem-level organization in greater detail.

## 19. Testable hypotheses and governance

H09 is the principal research hypothesis: observable agent exploration can, under identifiable conditions, be distilled into durable and transferable qualified IU/FIU assets. Supporting hypotheses concern H02 (contract-based integration), H04 (cross-child feedback), H05 (resource reuse), H07 (sharing generation capabilities), and H10 (learning production productivity).

Possible falsifiers include failure to generalize beyond source traces, no lifecycle advantage over strong workflow baselines, excessive extraction or validation overhead, and systematic degradation caused by shared generators. Negative findings should narrow the applicability scope rather than be hidden by selecting successful examples.

Governance requires explicit authorization, sandboxing where appropriate, bounded generation, independent qualification, auditability, and human oversight proportional to consequences. Agent-generated instructions and retrieved content are untrusted inputs. Credentials, policy changes, external transactions, and irreversible actions require separate controls. Recursive generation must not expand permissions or remove its own evaluation and termination requirements.

## 20. Conclusion and research relay

Agent-to-FIU Distillation proposes a bridge between open-ended exploration and structured intelligence production. Its value lies not in converting every agent action into a reusable object, but in identifying transferable capabilities, qualifying them, integrating them economically, and learning from their subsequent use. The bridge is bidirectional: structured assets can support new exploration, while new exploration supplies evidence for improving those assets and their generators.

The proposed lifecycle, contract, and algorithm require implementation and comparative validation. The initial MVP should prioritize a small authorized task family, an independent evaluator, a reusable flow candidate, and a controlled comparison against an existing workflow baseline. Generational extraction and federation can follow when the simpler loop demonstrates value.

> Distill observable capability, not presumed hidden reasoning; qualify transfer before reuse; learn the generation mechanism when evidence supports a shared cause.

### Related research and navigation

- [FIU-018 — From Agentic Exploration to Structured Intelligence Production](FIU-018-From-Agentic-Exploration-to-Structured-Intelligence-Production.md)
- [FIU-020 — Open Agent Ecosystems and Collective Intelligence Production](FIU-020-Open-Agent-Ecosystems-and-Collective-Intelligence-Production.md)
- [FIU-008 — Generational Residual Localization and Method Learning](FIU-008-Generational-Residual-Localization-and-Method-Learning.md)
- [FIU-016 — LLM as a Potential Pioneer of Intelligence Production](FIU-016-LLM-as-a-Potential-Pioneer-of-Intelligence-Production.md)
- [SPEC-011 — Agent Adapters and FIU Interoperability](../specs/SPEC-011-Agent-Adapters-and-FIU-Interoperability.md)
- [SPEC-009 — Qualification Evidence and Residual Interfaces](../specs/SPEC-009-Qualification-Evidence-and-Residual-Interfaces.md)
- [EX-011 — Agent-to-FIU Extraction and Reuse Lab](../examples/EX-011-Agent-to-FIU-Extraction-and-Reuse-Lab.md)
- [EXT-005 — Bidirectional Distillation between LLM and FIU](../extensions/EXT-005-Bidirectional-Distillation-between-LLM-and-FIU.md)
- [EXT-006 — From Agent Marketplaces to Intelligence Production Ecosystems](../extensions/EXT-006-From-Agent-Marketplaces-to-Intelligence-Production-Ecosystems.md)
- [Baselines and Related Work](../research/BASELINES-AND-RELATED-WORK.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

**Release note:** v0.1.0 establishes a specification-first research proposal. Figure and companion-document references follow the planned repository structure. No empirical validation, comprehensive literature review, or production-ready interoperability implementation is claimed.
