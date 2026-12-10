# FIU-009 — Multi-Plane Organization of Intelligence Units

**Research program:** Flow Intelligence Units (FIU)  
**Track III:** Collective Learning Leverage  
**Version:** v0.1.0  
**Status:** Proposed architecture, engineering design and testable research hypotheses

![Three-plane intelligence organization](../figures/Fig-009-Three-Plane-Intelligence-Organization.png)

*Figure 9. Proposed organization of composition, generation and resource relationships around versioned IU/FIU identities. Qualification, differential evolution and evidence connect the planes without collapsing their distinct semantics. This is an architecture illustration, not experimental evidence.*

## Abstract

An intelligence capability can participate simultaneously in a runtime flow, a family of generated methods and a network of shared resources. Organizing all three relationships as a single hierarchy obscures important differences in their computational semantics. This paper proposes a multi-plane architecture for Intelligence Units (IUs) and Flow Intelligence Units (FIUs), distinguishing a Composition Plane, a Generational Plane and a Resource Plane. The planes share stable capability references, versioned implementations, evidence and qualification contracts, while retaining independent relationship types, indexing strategies and lifecycle rules. Cross-plane localization enables an observed failure to be investigated as a composition defect, a generation defect, a resource defect or a combination thereof. The architecture supports recursive composition, Mother–Child generation, resource promotion, Delta-aware reuse and collective generational learning. Its research objective is not to impose a universal graph representation, but to determine when explicit organization of these relationships improves intelligence production, integration and learning efficiency. A lightweight MVP and controlled comparative experiments are proposed. No empirical superiority is claimed.

**Keywords:** IU, FIU, multi-plane organization, Mother–Child FIU, shared resource plane, composition, lineage, residual localization, collective learning, intelligence production.

## 1. Research motivation

The preceding papers introduce recursive capability composition, dual-level method intelligence, Mother–Child generation, differential and generational lineages, and generational residual localization. Together they reveal that the same capability may have several distinct organizational neighborhoods.

A market pattern detector may call a normalization IU, originate from a method generator, share a cached feature matrix with unrelated detectors, and evolve through several differential versions. None of these facts implies the others. A generator need not call its child during application. A shared resource need not belong to a common mother. A caller need not have produced the capability it calls.

The distinction becomes important when the system must answer engineering questions: What must be executed? What produced this method? What can be reused? What must be requalified after a change? Where should a recurring failure be learned? Each question follows a different relationship, and some require coordinated traversal of several relationships.

The proposed architecture makes these questions first-class organizational concerns. It inherits the SI research direction of multi-plane organization while specializing it for intelligence capability production and application. The planes are logical views, not mandatory physical databases, services or neural layers.

## 2. Three planes and their semantic boundaries

| Plane | Primary question | Principal objects | Representative relations |
|---|---|---|---|
| Composition Plane (CP) | How is capability realized through interacting activities? | IU, FIU, flow schema, invocation, execution instance | contains, calls, transitions-to, coordinates |
| Generational Plane (GP) | How is a capability produced and improved through its descendants? | Mother FIU, child artifact, generation event, qualification evidence | generated-by, contributed-to, feedback-to |
| Resource Plane (RP) | What assets enable execution, generation and qualification? | tool, dataset, intermediate result, method asset, evidence, compute allocation | requires, produces, reuses, invalidates |

The Shared Resource Plane (SRP) denotes the shared-resource organization within the Resource Plane, including family-local and cross-family sharing. Private resources may also be registered in RP without becoming globally accessible.

Differential Lineage, introduced in FIU-007, remains a separate relationship semantics. It is a cross-cutting version and evolution mechanism, not a synonym for GP and not a fourth mandatory organizational plane in this release. A differential event can affect an IU, a flow schema, a generator, a resource or an organizational policy.

Three planes are a proposed minimum useful decomposition for this research program. Other perspectives, such as authorization, deployment topology or temporal scheduling, may deserve independent views when demand and comparative evidence justify them.

## 3. Composition Plane: recursive capability realization

The Composition Plane organizes how an IU realizes its capability through other IUs. A FIU may contain atomic operations, decision units, nested FIUs, external agents and domain-specific computational components. Composition includes control, data and state dependencies, not merely sequential execution.

A composition schema specifies admissible interactions; an instance binds inputs, implementations and resources; a trace records observed execution. These objects must remain distinguishable. A successful trace is evidence about an instance, not automatically a reusable flow schema.

Composition relations may express conditional branching, parallel evaluation, iteration, asynchronous events, recursive calls and continuous process transitions. A trajectory channel, for example, requires geometric and temporal semantics that cannot be reduced to an ordinary discrete workflow without a qualified approximation.

Recursive encapsulation permits a sub-FIU to expose a capability contract while retaining internal structure for diagnosis. A caller may initially reason at the whole-FIU level and descend only when a residual requires finer localization. This is the Granularity Relay principle developed in FIU-004.

Composition cycles are not intrinsically invalid: loops and recursive calls can be legitimate. Their execution must nevertheless have explicit termination, progress or bounded-resource conditions. Containment cycles that make ownership or expansion undefined should be rejected or represented with explicit reference semantics.

## 4. Generational Plane: capability production and feedback

The Generational Plane organizes the production of capability artifacts. A generation event binds one or more generating sources, their versions, the generation context, constraints, candidate outputs and qualification results. Mother and child are roles in that event, not permanent ranks.

A Mother FIU may generate an application FIU, a specialized decision IU, a reusable flow schema or another method generator. An artifact can subsequently participate in a different generation event as a mother. Multiple sources, including human contributions, may participate in production; provenance should preserve their distinct roles rather than invent a single parent.

Generation and application are separated by qualification and binding. A candidate artifact is not a deployed child simply because it was produced. Existing children remain pinned to their recorded generation provenance when a mother changes. A new mother version may generate replacements, but adoption requires explicit compatibility and qualification decisions.

Backward feedback carries child application evidence, generation failures and residual candidates to appropriate learning targets. It does not automatically modify the mother. Generational Residual Localization (GRL) compares mother-level explanations with local, composition, resource and environmental explanations before a controlled intervention is selected.

Generation provenance should be event-ordered: an event cannot use its own not-yet-produced artifact as an input. Feedback may form a conceptual learning cycle across successive versions without introducing a causal cycle in the historical event record.

## 5. Resource Plane: shared means of production

The Resource Plane organizes assets used to generate, execute, evaluate and evolve intelligence capabilities. It includes both reusable artifacts and consumable allocations.

| Resource class | Examples | Principal qualification concern |
|---|---|---|
| Tool | API, parser, solver, geometric kernel | Interface, permissions, version |
| Intermediate result | Feature matrix, aligned trajectory, partial proof | Input provenance, freshness, semantics |
| Structural | CCC encoding, differential index, flow schema | Perspective and representation compatibility |
| Method | Qualified reusable method artifact | Scope and applicability |
| Evidence | Test results, counterexamples, reference observations | Independence, validity and scope |
| Learning | Residual records, Delta experiments, repair histories | Context and transfer conditions |
| Governance | Policy, acceptance criteria, authorization contract | Authority and effective version |
| Execution | Compute quota, storage, external service capacity | Availability, isolation and budget |

A method artifact can be an IU when invoked as a capability and a resource when consumed as an input to generation. The distinction is a relationship role, not a requirement to duplicate the artifact.

Resource sharing is especially promising among related children because they may have compatible generation contexts, tools and intermediate computations. However, kinship is neither necessary nor sufficient for reuse. Unrelated FIUs may share a qualified resource, while siblings may require incompatible versions or perspectives.

The SRP is therefore a federated organization of qualified resource references, not a universal mutable global store. Resource owners, operators and consumers may be different parties. Access, licensing, confidentiality and invalidation obligations must be explicit.

## 6. Common identity and cross-plane references

The three planes need a common reference discipline. Following FIU-003, capability identity, implementation identity and execution identity should be distinguished. UTN-compatible naming can support discovery, but a name alone does not establish equivalence or compatibility.

A capability reference identifies the intended function and contract. An implementation reference identifies a particular realization and version. An execution reference identifies an observed invocation with its bound inputs and resources. A resource reference additionally identifies the artifact or allocation and its relevant validity conditions.

Cross-plane references should resolve to immutable historical versions where reproducibility is required. A mutable alias such as `latest` may be convenient for discovery, but it must be resolved and recorded before execution or qualification. Content hashes can help verify artifact identity; they do not prove semantic equivalence or correctness.

The following illustrative record is deliberately small. SPEC-006 will define the formal interfaces.

```yaml
capability_ref: iu:market:pattern-detector
implementation_ref: impl:detector-A@1.2
composition:
  schema_ref: flow:detector-A@1.2
  calls: [impl:normalizer@2.0, impl:scorer@1.1]
generation:
  event_ref: gen:104
  mother_refs: [impl:pattern-generator@1.0]
resources:
  - ref: artifact:feature-matrix@17
    role: input
    qualification_ref: qual:feature-matrix:17
  - ref: tool:market-reader@3.0
    role: tool
evolution:
  previous_implementation_ref: impl:detector-A@1.1
  delta_ref: delta:208
qualification_ref: qual:detector-A:1.2
```

The record is a projection of relationships, not a complete execution manifest. A real manifest must additionally capture relevant inputs, environment, permissions and evidence. Each relationship should have its own identity and provenance where independent lifecycle management is needed.

## 7. Typed graphs, indexes and organizational projections

A practical MVP may use a typed event graph backed by ordinary relational tables. Separate adjacency indexes for composition, generation and resource dependencies can support efficient queries without requiring three physically separate stores.

A canonical event record preserves history. Task-specific projections organize that history for localization. Differential trees may group related capability versions, generation families or resource variants under selected perspectives. Such trees are indexes or organizational views; they need not replace a multi-parent historical graph.

| Query | Starting plane | Additional traversal |
|---|---|---|
| Which units execute for this task? | CP | RP for resource binding |
| Which generator produced this child? | GP | Differential lineage for exact version |
| Which consumers use a stale result? | RP | CP for execution impact |
| Which siblings exhibit similar failures? | GP | CP and RP for competing causes |
| Which methods can reuse a qualified intermediate? | RP | CP for interface and semantic compatibility |
| Which generator update is worth testing? | GP | RP, CP and evidence for cost and impact |

Metric encoding and CCC-based localization may help identify structurally similar objects before expensive qualification. Similarity is a retrieval aid, not a substitute for exact dependency checks or semantic verification. The system should retain the perspective and index version used to retrieve candidates.

A simple indexed relational baseline is essential: the value of the proposed multi-plane organization must be separated from the value of merely adding indexes or better provenance.

## 8. Cross-plane localization and Relay

An observed residual rarely identifies its cause directly. A failed child may reflect a local decision, a shared generator, an incompatible composition edge, a stale resource or a defective evaluator. Cross-plane localization enables the system to expand the search along relationships relevant to competing explanations.

A proposed procedure is:

1. Bind the observation to its execution, implementation, qualification criterion and perspective.
2. Localize the discrepancy within the current composition granularity.
3. Inspect resource dependencies for incompatible, stale or missing assets.
4. Retrieve generation relatives and compare residual signatures under compatible contexts.
5. Inspect differential histories for changes associated with the discrepancy.
6. Construct competing explanations and use Two-Ways CCC to seek supporting and disqualifying evidence.
7. Select a bounded CDE intervention, independently evaluate it and record the outcome.
8. Retain, reject or branch the proposed change; update relevant indexes and evidence references.

This sequence is a default search policy, not a universal causal ordering. A known resource outage may justify starting in RP; a repeated family-level defect may justify starting in GP. The choice of plane, traversal direction and granularity can itself become a method-learning object.

Cross-plane Relay should carry the original observation, current hypothesis, evidence, unresolved constraints and budget. It must not silently convert correlation into causal responsibility. If the available evidence cannot discriminate between explanations, the result should remain unresolved.

## 9. Cross-plane change propagation and qualification

A change in one plane may have consequences in another, but propagation is not synonymous with automatic mutation.

A tool version change in RP may affect execution instances in CP and generation or validation procedures in GP. A mother change in GP affects future production and may motivate requalification of existing children, but does not rewrite their history. A composition change in CP may alter resource requirements and create new generation feedback.

Impact analysis should distinguish historical reproducibility, current operational validity and prospective adoption. An old result can remain valid evidence of a historical execution while being unsuitable for a new task. A revoked resource may require immediate operational isolation without erasing its provenance.

CDE provides a proposed mechanism for staging changes, comparing alternatives and rolling back authorized state transitions. External irreversible effects cannot necessarily be undone by rolling back internal state; such effects require separate controls and compensating actions where feasible.

Qualification is cross-cutting. Local component qualification does not imply whole-flow qualification, and a qualified generator does not guarantee that every child is valid. Resource reuse must be independently qualified for the new consumer's context. These distinctions prevent a shared architecture from amplifying defects through unexamined trust inheritance.

## 10. Worked example: shared normalization and a family of detectors

Consider an illustrative market informetrics experiment, using synthetic or historical data and no live trading. A Mother FIU generates three detector methods A, B and C. A and B call the same normalization IU; C uses a specialized normalization strategy. A and B consume the same qualified feature matrix when their input windows, parameters and perspective match.

CP records the detector flows and their normalization and scoring calls. GP records the three generation events and the mother version. RP records the dataset snapshot, normalizer version, feature matrix and evaluator dependencies.

Suppose A and B fail on a new test family while C succeeds. This pattern is compatible with several explanations: a shared feature defect, a normalization defect, a generation rule applied only to A and B, or a test distribution favoring C. The common mother alone is insufficient evidence.

A controlled experiment holds detector versions and the evaluator fixed while recomputing the feature matrix with a corrected normalizer. A second experiment changes the candidate generation rule while retaining the original resource configuration. A factorial design may be required if the effects interact. Independent holdout data are used to avoid fitting the diagnosis to the original failure.

If the resource intervention resolves the residual without regressions, RP becomes the immediate repair target. If a qualified generation rule change improves newly generated detectors across held-out contexts, GP becomes a learning target. Both changes may be warranted. No result is asserted here; the example defines a diagnostic experiment.

This case illustrates why a generation tree alone cannot organize the entire production system. The shared resource may cross family boundaries, and the relevant repair can occur outside the generation lineage.

## 11. Four-domain comparative application

| Domain | Composition Plane | Generational Plane | Resource Plane |
|---|---|---|---|
| Calling Paths / AI Coding | Calls, dependency resolution, tests, repair flows | Path builders and generated repair methods | ASTs, dependency indexes, build artifacts, test fixtures |
| Method Learning | Proposal, execution, qualification and archive | Generators, candidate families, meta-methods | Candidate pools, validators, partial computations, residuals |
| Market Informetrics | Framing, encoding, pattern localization and evidence | Pattern generators and detector families | Data snapshots, feature matrices, normalization tools |
| Trajectory Channel Intelligence | Alignment, cross-section, localization, switching | Channel construction and selection methods | Aligned trajectories, cross-sections, geometric indexes |

The common organization does not imply interchangeable domain semantics. Coding tests cannot qualify a trading pattern; a geometric channel constraint cannot be reduced to a generic success flag. Each domain retains its own evidence standards, uncertainty model and specialized computations.

The research opportunity is to share organizational mechanisms while preserving these differences. A dependency invalidation policy, generation event contract or resource promotion procedure may transfer even when the underlying algorithms cannot.

## 12. Organization as a learning object

The initial planes may be manually designed and version-fixed. Over time, the system may discover that its organization is itself inefficient. Repeated cross-plane queries may justify a new index; repeated recomputation may justify resource promotion; frequent interface mismatches may justify a different composition boundary.

Candidate organizational changes include moving a resource from local to family-level scope, specializing a common resource, splitting an overly broad IU, introducing a reusable sub-FIU, changing the default localization order, or adding a perspective-specific index.

These changes are method candidates. They require explicit cost, quality and governance evaluation rather than automatic adoption based on frequency alone. An index that accelerates one query may increase update cost; a shared resource may increase contention or correlated failure; a larger component may simplify calling while making diagnosis harder.

A useful organization-learning loop is observe workload and residuals, propose a structural Delta, evaluate under a controlled workload, qualify the change, and retain or revert it. The organization of the intelligence system becomes a persistent learning object alongside its application and generation methods.

## 13. Collective learning and the four leverage mechanisms

The planes provide complementary entry points for collective contributions. A contributor may improve a reusable component in CP, a generator in GP, or a tool or intermediate resource in RP. Evidence and differential histories allow improvements to be investigated and selectively adopted without requiring all contributors to share one runtime or one dataset.

**Composition Leverage** arises when qualified capabilities can be combined into new flows at lower integration cost. **Generational Leverage** arises when a qualified generator produces useful method families more efficiently than independent production. **Resource Leverage** arises when compatible assets avoid redundant development or computation. **Learning Leverage** arises when accumulated evidence improves future decisions and production mechanisms.

These effects can interact. Shared intermediate results can make candidate experiments cheaper; cheaper experiments can produce more evidence; qualified evidence can improve a mother method; improved generation may produce more reusable components. Conversely, a defective shared resource or generator can amplify failure.

The architecture should therefore support both sharing and isolation. Collective learning means accumulating transferable qualified improvements, not indiscriminately pooling every artifact or observation. Privacy-preserving summaries and locally executed validation may be preferable to centralizing raw data.

## 14. Comparative efficiency and accounting

A multi-plane architecture introduces overhead: identity management, relationship recording, indexing, qualification, access control and invalidation. Its value must be evaluated against that overhead.

For a fixed task distribution and quality threshold, define an illustrative total cost:

```
C_total = C_setup + C_generation + C_execution + C_qualification
          + C_integration + C_maintenance + C_governance
```

All terms must use compatible units, or be reported as a vector rather than summed. Resource savings should not be counted twice as both execution and generation savings. Failed candidates, revalidation, migration and shared infrastructure costs must be included.

Compare an independent implementation with a multi-plane implementation under equivalent task coverage and acceptance criteria. Report the difference in total cost, successful qualified outputs, localization latency, repair effectiveness and reuse rate. A lower cost accompanied by lower quality is not sufficient evidence of advantage.

The architecture is most likely to help when tasks recur, method families share qualified assets, and provenance supports useful cross-plane diagnosis. It may be inferior for one-off tasks, highly heterogeneous contexts, rapidly invalidated resources or systems whose existing organization already supplies equivalent capabilities at lower cost.

## 15. LLM and Agent ecosystem integration

LLMs may provide candidate flows, resource selection strategies, generation abstractions and explanations of residuals. These outputs can be mapped into the planes through explicit contracts and independent qualification. This is a behavioral engineering proposal, not a claim that a language model internally implements these planes.

An existing Agent can be registered as an IU, expose a reusable FIU, or act as a generator. Its observable tool calls and execution traces provide candidate composition evidence. Agent Builder outputs provide candidate generation provenance. Tool registries, memory stores and cached artifacts provide resource references.

Agent-to-FIU Distillation should preserve the distinction between observed execution and inferred reusable method. A successful trace must be replayed or tested on unseen tasks before its extracted flow is accepted as a reusable capability. Unavailable internal provenance should be marked unknown, not reconstructed as fact.

The proposed architecture is an open integration layer. Existing workflow engines, agent frameworks, artifact registries and provenance systems may already implement substantial portions of these functions. Adapters and common contracts are preferable to replacing functioning systems without demonstrated benefit.

## 16. From multi-plane organization to industrialized intelligence production

Industrialized production depends on coordinating products, production processes and resources. In the FIU analogy, CP organizes the assembly and operation of intelligence capabilities; GP organizes their production and the evolution of production capability; RP organizes reusable means of production.

This separation makes specialization possible. Different contributors can develop component libraries, method generators, resource services and qualification systems while retaining traceable interfaces. The long-term Integrated Intelligence Architecture and Intelligence Design Automation directions may build on these capabilities to investigate automated synthesis, binding and verification of intelligence systems.

The integrated-circuit analogy is organizational, not a claim about physical chip implementation or deterministic equivalence. Intelligence units can be stochastic, context-dependent and adaptive; their qualification is correspondingly more difficult. The proposed industrialization requires verification capacity, governance and resource management to grow alongside generation capacity.

The key transition is from producing isolated methods to organizing a reusable system of production, and eventually learning how to improve that organization. This remains one potential MTE direction, not an established or exclusive route toward ASI.

## 17. Lightweight MVP and comparative experiment

Implement the initial architecture using versioned JSON or relational records, a small deterministic workflow runner, a method generator, a resource registry and an independent test harness. No universal runtime is required.

Use a task family with shared preprocessing and at least two alternative generation strategies. Record every generation event, execution and resource binding. Introduce controlled local, generator and resource defects, including ambiguous cases. Keep a hidden ground-truth intervention label for scoring diagnosis; allow unresolved outcomes when evidence is insufficient.

Compare four configurations: ordinary workflow with logs; workflow with equivalent provenance in a generic typed graph; explicit three-plane views and indexes; and three-plane organization with learned localization and reuse policies. Match underlying algorithms, task distribution, budgets and qualification criteria. Add ablations for individual plane indexes and resource reuse to identify which mechanism contributes to any observed benefit.

Measure correct localization, false mother-level attribution, query cost, invalidation completeness, recomputation cost, qualified output rate, integration effort and total lifecycle cost. Use repeated trials and report variability, including failures and overhead. The experiment should distinguish architecture benefits from improvements due solely to additional metadata or engineering effort.

## 18. Testable hypotheses and falsification

| Local ID | Proposed hypothesis | Evidence against the hypothesis |
|---|---|---|
| FIU009-H1 | Typed plane views improve localization efficiency over equivalent unstructured records | No improvement after accounting for indexing and metadata cost |
| FIU009-H2 | Cross-plane diagnosis reduces incorrect attribution of shared failures to mothers | Equal or higher false attribution under controlled defects |
| FIU009-H3 | Qualified resource references enable net reuse savings | Validation, invalidation and coordination exceed savings |
| FIU009-H4 | Learned plane-selection policies improve diagnosis under repeated workloads | No held-out improvement over fixed policies at equal budget |
| FIU009-H5 | Common contracts reduce cross-agent integration effort | Equivalent existing interfaces perform as well or better |

These local hypotheses refine program-level H01, H02, H04–H07 and H09–H10. They are proposed tests, not results. Negative findings should be retained as collective learning assets and may justify simpler architectures or domain-specific alternatives.

## 19. Governance, boundaries and related work

The architecture requires version pinning, access control, provenance integrity, resource isolation, bounded traversal and generation budgets, independent qualification and authorized deployment. Shared evidence must not be treated as universally transferable. A generator must not be able to grant itself new permissions or silently change acceptance criteria.

A cross-plane index can reveal sensitive relationships even without exposing underlying artifacts. Discovery permissions should therefore be enforced on both objects and relationship queries. Federation should support local validation and selective disclosure. Missing references, partial visibility and unavailable resources must be explicit states rather than silently interpreted as absence.

Relevant established engineering directions include workflow and dependency graphs, build systems, incremental computation, artifact registries, provenance models, software product lines, service composition and agent orchestration. Multi-view architecture and graph indexing are not new in themselves. The research claim concerns their proposed integration with recursive generation, differential evolution, qualification and collective method learning. A systematic related-work comparison is reserved for the repository's research document; no novelty or superiority claim is established here.

## 20. Conclusion and relay invitation

Multi-plane organization separates how intelligence capabilities are composed, how they are produced and how they obtain reusable resources. Common identity and evidence contracts allow these views to cooperate without conflating their meanings. Differential evolution preserves the history of changes across all three.

> Organize composition for execution, generation for production, and resources for reuse. Couple them through qualified evidence so that the organization itself can become a learning object.

The proposed architecture offers a concrete way to investigate collective intelligence production without demanding a single universal implementation. Its value will depend on measurable improvements in localization, reuse, integration, qualification and learning under realistic constraints.

Researchers are invited to contribute alternative plane decompositions, lightweight implementations, independent baselines, counterexamples and cross-domain adapters. The next paper focuses on the Resource Plane's most immediately testable engineering opportunity: shared tools and intermediate-result reuse.

### Repository connections

- [FIU-003 — Intelligence Units and Flow Intelligence Units](FIU-003-Intelligence-Units-and-Flow-Intelligence-Units.md)
- [FIU-004 — Recursive Composition](FIU-004-Recursive-Composition-and-Multi-Granularity-Intelligence.md)
- [FIU-006 — Mother–Child FIU](FIU-006-Mother-Child-FIU-and-Recursive-Generation.md)
- [FIU-007 — Differential and Generational Lineages](FIU-007-Differential-and-Generational-Lineages.md)
- [FIU-008 — Generational Residual Localization](FIU-008-Generational-Residual-Localization-and-Method-Learning.md)
- [FIU-010 — Shared Resources and Intermediate Result Reuse](FIU-010-Shared-Resources-and-Intermediate-Result-Reuse.md)
- [FIU-012 — Collective Generational Learning](FIU-012-Collective-Generational-Learning-and-Comparative-Leverage.md)
- [SPEC-006 — Multi-Plane Organization and Indexing](../specs/SPEC-006-Multi-Plane-Organization-and-Indexing.md)
- [SPEC-007 — Shared Resource Contracts](../specs/SPEC-007-Shared-Resource-Contracts-and-Dependency-Management.md)
- [SPEC-008 — Delta-Aware Reuse](../specs/SPEC-008-Delta-Aware-Reuse-and-Controlled-Evolution.md)
- [EX-007 — Shared Tool and Intermediate Result Reuse](../examples/EX-007-Shared-Tool-and-Intermediate-Result-Reuse.md)
- [EX-009 — Collective Learning Leverage](../examples/EX-009-Collective-Learning-Leverage-Experiment.md)
- [Comparative Efficiency Framework](../research/COMPARATIVE-EFFICIENCY-FRAMEWORK.md)
- [Baselines and Related Work](../research/BASELINES-AND-RELATED-WORK.md)

### Inherited research directions

The proposal connects to the SI research program's [Mountain-Echo Search and Structural Intelligence](https://github.com/sizhet/Mountain-Echo-Search-and-Structural-Intelligence), including its multi-plane organizational direction, [Dynamic Growing Method Learning and Iterative Localization](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization), and [Residual and Directional Intelligence](https://github.com/sizhet/Residual-and-Directional-Intelligence). These connections identify inherited research concepts rather than independent validation of the FIU architecture.

*Release note: Figure 9 and forward references are planned repository assets. The record format, algorithms, examples and experiments are proposed or illustrative; no implementation or empirical advantage is asserted in this paper.*
