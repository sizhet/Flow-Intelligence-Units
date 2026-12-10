# FIU-003 — Intelligence Units and Flow Intelligence Units

**Research program:** Flow Intelligence Units (FIU)  
**Version:** v0.1.0  
**Status:** Proposed conceptual architecture and specification-first research  
**Track:** I — Structural Unification

![IU, FIU, CCC, BU, and Agent relationships](../figures/Fig-003-IU-FIU-CCC-BU-and-Agent-Relationships.png)

*Figure 3. Proposed functional distinctions and recursive organizational relationships. The figure is a planned companion asset, not evidence of an implemented architecture.*

## Abstract

Intelligence engineering increasingly involves heterogeneous capabilities: deterministic algorithms, language models, agents, tools, professional software, and workflows. Their useful capabilities are often expressed through incompatible interfaces and organizational conventions. This paper proposes the Intelligence Unit (IU) as a substrate-neutral abstraction for identifiable, callable, composable, and evaluable capabilities, and the Flow Intelligence Unit (FIU) as a specialization whose capability is realized through the organization of interacting intelligence activities. The objective is not to replace existing computational abstractions, but to investigate whether common capability contracts, recursive composition, qualification, resource sharing, and explicit learning relationships can improve the economics of intelligence production. The paper distinguishes IU and FIU from CCC, Brain Unit (BU), and Agent; introduces capability identity, granularity, lifecycle, and cross-substrate implementation; and establishes foundations for mother–child method generation and collective generational learning. All proposed advantages remain subject to comparative engineering validation.

**Keywords:** Intelligence Unit, Flow Intelligence Unit, capability contract, recursive composition, structural intelligence, agent integration, method learning, MTE.

## 1. Motivation and research scope

The comparative analysis in [FIU-002](FIU-002-Comparative-Analysis-of-Flow-Intelligence.md) identifies recurring organizational requirements across Calling Paths, Method Learning, Market Informetrics, and Trajectory Channel Intelligence. These include individual steps, local decisions, whole-flow coordination, and the distinction between generating a method and applying it. The commonality motivates an abstraction above particular algorithms and execution frameworks.

The research question is whether a capability can become an engineering asset that remains identifiable across applications, can be invoked and composed under explicit conditions, and can accumulate evidence and learning experience over time.

An abstraction that merely renames a function, service, or agent provides little value. The proposed contribution must instead be assessed through the integration of capability identity, qualification, recursive organization, resource dependencies, and controlled evolution. Demand-driven unification is the governing principle: retain domain-specific semantics whenever their removal would reduce correctness, efficiency, or expressiveness.

## 2. Definition of an Intelligence Unit

> An Intelligence Unit (IU) is an identifiable, callable, composable, and evaluable organizational unit of intelligence capability, potentially supporting learning, adaptation, and evolution across different computational substrates.

The term intelligence capability is used operationally. It refers to a capability contributing to a specified computational, reasoning, decision, generation, or action objective. It does not imply consciousness, autonomy, general intelligence, or a capacity for self-improvement.

An IU may be realized by a fixed numerical algorithm, a database query, an LLM invocation, an agent, a human-assisted procedure, or a composite system. Its boundary is determined by the capability contract and the perspective of its caller rather than by a prescribed physical or software size.

The minimum proposed properties are:

- **Identity:** a stable reference to the capability and a distinguishable implementation version.
- **Callability:** a defined invocation or activation mechanism.
- **Composability:** explicit conditions under which the capability can participate in larger organizations.
- **Evaluability:** an observable outcome or evidence interface permitting assessment against a declared objective.

Learning, adaptation, and evolution are optional capabilities, not admission requirements. A mature deterministic solver can be an IU without changing its algorithm during operation. A surrounding learning FIU may nevertheless learn when to select it or how to configure it.

## 3. Definition of a Flow Intelligence Unit

> A Flow Intelligence Unit (FIU) is an Intelligence Unit whose capability is realized through the organization, coordination, generation, execution, or evolution of a flow of interacting intelligence activities.

Every FIU is an IU under the proposed abstraction; not every IU needs to expose a flow. A flow may be sequential, conditional, parallel, recursive, event-driven, continuous, or hybrid. A trajectory-channel FIU, for example, must retain geometric and temporal semantics rather than reduce all operations to discrete workflow steps.

The distinguishing feature is that the organization of activities is relevant to the capability contract. An arbitrary execution log is not an FIU merely because it contains a sequence of events. A reusable FIU requires a defined capability, organization semantics, invocation conditions, and an evaluation mechanism.

A conceptual representation is:

```text
FIU = <IUContract, FlowSchema, BindingRules,
       CoordinationPolicy, EvaluationPolicy, ResourceReferences>
```

This is a conceptual decomposition rather than a normative serialization. [SPEC-002](../specs/SPEC-002-FIU-Structure-and-Flow-Semantics.md) will specify the proposed engineering representation.

## 4. Capability, implementation, and execution identity

Three identities should not be conflated:

| Identity | Meaning | Example |
|---|---|---|
| Capability identity | The intended reusable function and contract | Locate a candidate trajectory channel |
| Implementation identity | A concrete realization and version | Indexed geometric solver v1.2 |
| Execution identity | A particular invocation with its context and evidence | Run 2026-12-10-001 |

A capability may have multiple implementations. An implementation may satisfy multiple capability contracts, provided each relationship is independently qualified. Execution evidence belongs to the implementation, configuration, and context actually exercised.

The Universal Type and Name (UTN) approach may provide a naming and type organization mechanism. A name alone does not establish semantic equivalence. Contract compatibility, evidence scope, and version compatibility remain necessary.

A change in implementation does not automatically preserve qualification. A change in intended capability may require a new capability identity or an explicitly versioned contract. Identity management should support branching without silently overwriting historical evidence.

## 5. The IU capability contract

A capability contract is the proposed minimum boundary between a caller and an IU. It should expose enough information for safe and meaningful invocation without requiring disclosure of all internal implementation details.

| Contract dimension | Proposed semantics |
|---|---|
| Identity and version | Capability reference, implementation reference, contract version |
| Objective | Intended outcome and capability description |
| Input and output | Types, units, schemas, uncertainty and error representation |
| Scope | Applicable contexts, assumptions, exclusions and preconditions |
| State and effects | Read/write state, external effects, idempotency and cancellation |
| Resources | Tool, data, model, compute and intermediate-result dependencies |
| Authority | Required permissions, execution budgets and approval boundaries |
| Evaluation | Acceptance criteria, evaluator references and evidence scope |
| Failure | Failure modes, partial results, escalation and recovery behavior |
| Evolution | Version lineage, compatibility and optional learning interfaces |

A lightweight contract may contain only the fields needed for a low-risk deterministic operation. A high-impact autonomous capability may require substantially richer declarations. Contract completeness should be proportional to risk and integration needs.

The following illustrative record is not a final schema:

```yaml
capability_id: example.normalize-series
contract_version: 0.1.0
implementation_ref: example.zscore@1.0.0
objective: Normalize a finite numerical series
inputs:
  values: finite_numeric_sequence
outputs:
  normalized: numeric_sequence
  parameters: normalization_parameters
preconditions:
  - nonempty_series
  - nonzero_variance
side_effects: none
qualification:
  status: candidate
  evaluator_ref: example.normalization-tests
resource_refs: []
learning_mode: external
```

The record deliberately labels the implementation as a candidate. A declared evaluator is not evidence that evaluation has been performed. See [SPEC-001](../specs/SPEC-001-IU-Identity-and-Capability-Contract.md).

## 6. Illustrative capability families

IU is an open abstraction rather than a closed taxonomy. The following families illustrate different functional roles:

| Family | Example capability |
|---|---|
| Operation IU | Numerical transformation, database retrieval, tool invocation |
| Decision IU | Candidate selection, branch qualification, switching |
| Knowledge IU | Evidence retrieval, structured knowledge access |
| Evaluation IU | Test execution, constraint checking, residual detection |
| Generation IU | Candidate method or plan proposal |
| Flow IU (FIU) | Coordinated generation, execution, evaluation or learning flow |

These categories may overlap. An evaluation IU may itself be an FIU; a generation IU may use knowledge retrieval and decision IUs. The classification is perspective-dependent and should not impose artificial exclusivity.

## 7. Recursive encapsulation and granularity

An IU can be a system from one perspective and a component from another. A coding FIU may contain parsing, localization, editing, and testing IUs. A software-engineering FIU may call that coding FIU as a single capability.

```text
Software Engineering FIU
  ├── Requirement Interpretation IU
  ├── Coding FIU
  │     ├── Localization IU
  │     ├── Candidate Generation IU
  │     ├── Patch Application IU
  │     └── Test and Qualification FIU
  └── Release Qualification IU
```

Recursive encapsulation does not imply that all internal state or authority should be inherited by callers. The external contract defines what is exposed. Internal structure may be inspected for diagnosis or qualification when authorized.

Granularity is a design variable. Fine-grained units can improve localization and reuse but increase orchestration and qualification overhead. Coarse-grained units can simplify invocation but obscure reusable subflows and failure causes. The appropriate boundary depends on task distribution, resource costs, observability, and semantic cohesion.

Granularity Relay investigates when a caller should treat a capability as a whole and when it should descend into its internal structure. This is developed in [FIU-004](FIU-004-Recursive-Composition-and-Multi-Granularity-Intelligence.md).

## 8. Flow schema, instance, trace, and family

| Object | Meaning |
|---|---|
| Flow Schema | Reusable organization of activities, constraints and coordination rules |
| Flow Instance | A schema bound to a particular task, configuration and resources |
| Execution Trace | Observed events, decisions, state transitions and outcomes of an invocation |
| Flow Family | Related flow schemas organized by shared structure, generation origin or qualified functional similarity |

A trace can provide evidence for extracting a candidate schema. It cannot by itself establish that the extracted method generalizes. Replay, counterexamples, independent evaluation, and unseen tasks are necessary where relevant.

A flow family may be organized through a differential tree, a generational graph, or another domain-appropriate index. Similarity is not identity; a common generation origin does not establish functional equivalence.

## 9. Relationship to CCC and structural intelligence

CCC is used in the broader Structural Intelligence research program as a structural expression and computational organization primitive. IU emphasizes capability boundaries and invocation; FIU emphasizes the organization of activities that realize a capability.

These are complementary perspectives, not competing names. CCC-based representations can describe IU contracts, flow nodes, evidence, residuals, or resource dependencies. An IU can expose CCC-based localization or Two-Ways CCC qualification as its capability. Conversely, an IU need not internally use CCC to participate in the proposed architecture.

Differential trees can organize related capabilities and flow variants. Metric or encoded representations can assist candidate retrieval, followed by fine-grained contract and evidence qualification. Encoding proximity alone is insufficient to authorize substitution or execution.

The research opportunity is to connect structural representation with capability organization and method learning without forcing every implementation into one representation.

## 10. Relationship to Brain Units and Agents

| Abstraction | Primary perspective |
|---|---|
| CCC | Structural expression, comparison, localization and computation |
| BU (Brain Unit) | Professional functional division within an intelligence architecture |
| Agent | An actor with some degree of goal-directed decision and action autonomy |
| IU | An identifiable, callable, composable and evaluable capability |
| FIU | An IU realized through the organization of interacting activities |

A BU may expose several IUs, or be encapsulated as one IU from a higher-level perspective. An Agent may contain planning, execution and learning FIUs. An FIU may call agents alongside deterministic algorithms and tools. An Agent may itself be wrapped as an IU if its invocation, authority, outcomes and evaluation boundaries can be meaningfully specified.

These are composition and encapsulation relationships, not a universal inheritance hierarchy. In particular, autonomy is not required of an IU, and the social, environmental and negotiation aspects of multi-agent systems cannot be reduced to flow composition alone.

Existing agent frameworks, workflow engines, service contracts, tool protocols and evaluation systems already provide parts of this engineering functionality. FIU research should inherit these mechanisms where useful and test the additional value of their integration with explicit generation lineage, resource reuse and method learning. No claim of priority or superiority is made here.

## 11. Cross-substrate realization and MTE

The proposed abstraction separates capability identity from implementation substrate. Consider a document-classification capability realized by a rule engine, a trained classifier, an LLM, or a hybrid system. These implementations may share a contract while differing in latency, cost, uncertainty, failure modes and resource requirements.

Multi-substrate Technology Evolution (MTE) motivates studying whether useful capability boundaries can persist while their realizations change. A migration is not automatically equivalent: the new realization must satisfy the applicable contract and be requalified against representative cases, including failure and boundary cases.

Evidence transfer should be explicit. Tests of the shared contract may remain useful, whereas implementation-specific reliability measurements may not transfer. A capability space holder can preserve a place in an architecture while alternative implementations are explored, but it must not conceal an unqualified implementation behind a stable name.

## 12. Mother–child generation as an organizational relationship

An IU or FIU may generate another capability artifact. For example, a method-generation FIU may produce a candidate coding workflow that becomes an application-method FIU after qualification.

```text
Method Generation FIU (MG-FIU)
    -> candidate method artifact
    -> independent qualification
    -> Application Method FIU (AM-FIU)
    -> application evidence and residuals
    -> feedback to the generation mechanism
```

Mother FIU and Child FIU describe relative roles in a generation event, not fixed classes or intelligence ranks. A child may subsequently act as a mother. Multiple contributing generators may be recorded. Generation does not imply ownership of all child resources or authority over child execution.

A Generative Method FIU (GM-FIU) is an application-method FIU that dynamically generates plans, paths, actions or other relevant artifacts. It should not be confused with every generated method: a generated fixed sorting method is not necessarily generative in operation.

The engineering significance is that production capability itself becomes an identifiable, evaluable and potentially learnable asset. See [FIU-005](FIU-005-Dual-Level-Method-Intelligence.md) and [FIU-006](FIU-006-Mother-Child-FIU-and-Recursive-Generation.md).

## 13. Three organizational planes

The same IU identity may participate in several distinct relationship graphs:

- **Composition Plane:** which capabilities compose, call or coordinate other capabilities.
- **Generational Plane:** which generation events produce which capability artifacts and versions.
- **Resource Plane:** which capabilities consume, produce or share tools, data, methods and intermediate results.

These planes should not be conflated. A child may use a resource from an unrelated capability family; a caller need not have generated the capability it invokes. Resource reuse requires compatibility and dependency qualification independently of generational kinship.

Differential evolution, evidence, residuals and governance are cross-cutting concerns. The three-plane organization is a proposed starting point, not an assertion that all future intelligence relationships fit into exactly three graphs. See [FIU-009](FIU-009-Multi-Plane-Organization-of-Intelligence-Units.md).

## 14. Qualification and lifecycle

A useful lifecycle distinguishes proposal from demonstrated capability:

```text
Candidate -> Evaluated -> Qualified within declared scope
          -> Active / Suspended / Superseded / Retired
```

Evaluation can fail, produce inconclusive evidence, or reveal a narrower scope. Qualification is contextual and versioned rather than a universal certificate of correctness. Operational status is separate from qualification: a qualified implementation may be suspended due to resource failure, changed permissions or newly discovered evidence.

Residuals should record discrepancies between expected and observed behavior, including context and evaluator information. A residual may arise from the IU, its caller, a resource dependency, the environment or the evaluator itself. Localization must precede attribution.

Controlled Delta Experiments can compare a baseline version with a candidate change, preserving evidence and supporting rollback where the affected state is reversible. Irreversible external effects require prevention, authorization and compensating procedures rather than an assumed rollback guarantee.

## 15. Collective learning and intelligence production

The IU/FIU abstraction is intended to support four complementary leverage mechanisms:

| Mechanism | Potential benefit | Required qualification |
|---|---|---|
| Composition leverage | Reuse of compatible capabilities in new organizations | Integration and interaction tests |
| Resource leverage | Reduced repeated computation and development | Dependency, validity and access checks |
| Generational leverage | Reuse of mechanisms that produce method families | Unseen-child generation tests |
| Learning leverage | Shared evidence and residuals improve future capabilities | Controlled comparisons and independent validation |

These benefits are conditional. Standardization introduces costs; shared defects can propagate; coordination can become a bottleneck; and specialization may outperform common organization. Collective Learning should preserve independent exploration and competing implementations rather than enforce premature convergence.

The long-term industrial analogy is that capability contracts may function like reusable engineering components, FIUs like production organizations, and Mother FIUs like mechanisms for producing production capabilities. Integrated Intelligence Architecture and Intelligence Design Automation are future research directions, not implemented outcomes of this release.

## 16. LLM and Agent integration

LLMs may provide broad proposal, abstraction, imitation and composition capabilities. Agents provide observable application experience through tool calls, actions, state changes and evaluation results. Both can be wrapped as IUs or participate in FIUs without replacing their existing internal architectures.

A potential Agent-to-FIU distillation procedure is to collect authorized execution evidence, extract candidate reusable subflows, specify their contracts, qualify them independently, and register successful candidates as versioned assets. Private data, credentials and sensitive execution traces must not be indiscriminately shared.

The hypothesis that LLMs implicitly learn reusable method-generation or organization capabilities is distinct from the claim that they internally implement the proposed IU/FIU architecture. Behavioral extraction can support the former without proving the latter. See [FIU-016](FIU-016-LLM-as-a-Potential-Pioneer-of-Intelligence-Production.md) and [FIU-019](FIU-019-Agent-to-FIU-Distillation-and-Integration.md).

## 17. Bottom-up example: a normalization capability

Consider a market-series normalization operation used by several pattern-discovery workflows. A deterministic normalization algorithm is an Operation IU. A flow that selects a normalization perspective, fits parameters, transforms data, checks validity and records evidence is an FIU. A method-generation FIU may propose alternative normalization flows for different market conditions.

The fitted parameters and normalized intermediate series may be shared only when input identity, fitting window, parameters, perspective and version are compatible. In a time-series experiment, fitting on future observations would introduce leakage; a shared artifact must therefore record its temporal scope. A new normalization strategy should be tested against the same task split and evaluation budget as its baseline.

This example illustrates the separation of capability, composition, generation and resource relationships without requiring an autonomous agent or a general-purpose runtime. It is a proposed experiment, not a reported result.

## 18. MVP validation and falsification

The initial implementation should use lightweight metadata and adapters around existing algorithms and agent workflows. Compare a direct implementation, a conventional workflow, and an IU/FIU-organized implementation under matched tasks, resource budgets and acceptance criteria.

| Test | Measurement | Evidence against the proposed advantage |
|---|---|---|
| Contract portability | Adapter effort and semantic compatibility | Repeated bespoke adapters dominate cost |
| Recursive reuse | Successful reuse and integration overhead | Fine-grained composition increases total cost |
| Qualification | Detection of incompatible or failing candidates | Contract checks add cost without improving reliability |
| Substrate substitution | Quality, cost and failure differences after migration | Shared contract hides consequential semantic differences |
| Resource reuse | End-to-end cost including invalidation and maintenance | Stale artifacts or coordination costs erase savings |
| Generational learning | Held-out child quality per total budget | Mother updates fail to outperform independent learning |

Record failures as well as successes. Report setup, execution, evaluation, integration and maintenance costs separately before aggregating them. Use common cost units or report a vector of costs when conversion is not defensible. Avoid attributing gains to IU/FIU when they arise solely from stronger models, additional tools or larger budgets.

These experiments principally address H01 and H02 and provide foundations for H03–H10 in the planned [hypothesis registry](../research/TESTABLE-HYPOTHESES.md).

## 19. Boundaries and open research questions

The abstraction is intentionally broad, but breadth creates risks of vacuity and excessive metadata. The minimum useful contract, appropriate granularity, semantic compatibility rules, qualification cost, and lifecycle governance remain open engineering questions.

Other questions include how to represent continuous flows, how to handle partial observability and nondeterminism, how to isolate shared-resource failures, how to compare alternative generation lineages, and how to preserve independent exploration in collective systems.

Recursive generation must have explicit budgets, authority boundaries and termination conditions. A capability must not acquire permissions merely because its generator possesses them. Higher production throughput is not beneficial if verification and governance cannot keep pace.

No claim is made that IU/FIU is the only path to growing intelligence or ASI. A systematic comparison with existing component models, service-oriented architectures, workflow systems, behavior trees, hierarchical planning, program synthesis and agent interoperability approaches is planned in [BASELINES-AND-RELATED-WORK](../research/BASELINES-AND-RELATED-WORK.md). Naming priority and novelty have not been established by a literature review.

## 20. Conclusion

IU and FIU provide proposed complementary abstractions for capability encapsulation and flow organization. Their value should lie not in replacing existing engineering constructs but in connecting reusable capabilities with explicit contracts, recursive composition, qualification, generation relationships, resource dependencies and learning feedback.

The central transition is from producing isolated solutions to producing reusable capabilities, and from producing reusable capabilities to learning the mechanisms that generate and organize them. Whether this transition yields comparative efficiency advantages is an empirical question.

The Collective Learning invitation is therefore to contribute not only individual IUs and FIUs, but also their generation methods, evaluation suites, shared resources, counterexamples and evidence of successful or unsuccessful integration. This provides a practical research foundation for investigating industrialized, integrated and growing intelligence production.

## Related repository documents

- [FIU-001 — Introduction and Research Vision](FIU-001-Introduction-and-Research-Vision.md)
- [FIU-002 — Comparative Analysis of Flow Intelligence](FIU-002-Comparative-Analysis-of-Flow-Intelligence.md)
- [FIU-004 — Recursive Composition and Multi-Granularity Intelligence](FIU-004-Recursive-Composition-and-Multi-Granularity-Intelligence.md)
- [SPEC-001 — IU Identity and Capability Contract](../specs/SPEC-001-IU-Identity-and-Capability-Contract.md)
- [SPEC-002 — FIU Structure and Flow Semantics](../specs/SPEC-002-FIU-Structure-and-Flow-Semantics.md)
- [SPEC-003 — Recursive Composition and Calling Interfaces](../specs/SPEC-003-Recursive-Composition-and-Calling-Interfaces.md)
- [SPEC-009 — Qualification, Evidence and Residual Interfaces](../specs/SPEC-009-Qualification-Evidence-and-Residual-Interfaces.md)
- [SPEC-011 — Agent Adapters and FIU Interoperability](../specs/SPEC-011-Agent-Adapters-and-FIU-Interoperability.md)

*Release note: Cross-references follow the planned v0.1.0 repository structure. Companion specifications, figures and research registries may remain pending during staged document generation.*
