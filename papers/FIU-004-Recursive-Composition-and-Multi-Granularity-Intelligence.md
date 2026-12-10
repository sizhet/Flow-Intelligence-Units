# FIU-004 — Recursive Composition and Multi-Granularity Intelligence

**Research program:** Flow Intelligence Units (FIU)  
**Version:** v0.1.0  
**Status:** Proposed architecture and specification-first research  
**Track:** I — Structural Unification

![Recursive composition and multi-granularity FIU](../figures/Fig-004-Recursive-Composition-and-Multi-Granularity-FIU.png)

*Figure 4. Proposed recursive organization of node capabilities, transition intelligence, sub-flows and whole-flow capabilities. Composition and generation are distinct relations. The planned figure illustrates an architecture, not an experimentally validated system.*

## Abstract

The usefulness of an Intelligence Unit (IU) depends not only on its individual capability but also on how that capability participates in larger organizations. This paper investigates recursive composition as an engineering foundation for Flow Intelligence Units (FIUs). It distinguishes node, transition, sub-flow and whole-flow intelligence; introduces perspective-dependent granularity and Granularity Relay; and proposes mechanisms for structural localization, controlled local modification, cross-granularity learning and resource reuse. The architecture accommodates discrete, continuous and hybrid flows without requiring identical execution semantics. Composition recursion is explicitly distinguished from generational recursion: a flow that contains another capability does not necessarily generate it, and a generated capability need not remain a component of its generator. The proposed framework connects existing algorithms, LLMs, agents and domain-specific software to a common capability organization layer. Its intended value is measurable improvement in integration, qualification, reuse and collective learning, rather than structural uniformity for its own sake.

**Keywords:** recursive composition, Flow Intelligence Unit, Granularity Relay, node intelligence, transition intelligence, differential trees, controlled evolution, collective learning, intelligence integration.

## 1. Motivation and scope

[FIU-002](FIU-002-Comparative-Analysis-of-Flow-Intelligence.md) compares Calling Paths, Method Learning, Market Informetrics and Trajectory Channel Intelligence. [FIU-003](FIU-003-Intelligence-Units-and-Flow-Intelligence-Units.md) introduces the IU as an identifiable, callable, composable and evaluable capability, and the FIU as an IU whose capability is realized through flow organization.

The next question is how these capabilities can be recursively organized without losing their individual semantics or the semantics of their larger objectives. A useful system must support both the encapsulation of mature capabilities and the selective opening of their internal structures when diagnosis, adaptation or learning requires finer resolution.

Conventional software already provides functions, modules, hierarchical workflows, components and services. Recursive composition itself is not a new computational invention. The research opportunity lies in combining these established mechanisms with explicit capability qualification, structural localization, generational lineage, shared resources and persistent method learning. The comparison must therefore be against competent existing engineering systems, not merely against unstructured prompting.

## 2. Four organizational granularities

| Granularity | Organizational role | Illustrative capability |
|---|---|---|
| Node IU | Performs or proposes a local operation | Normalize a curve, execute a test, compute a distance |
| Edge / transition intelligence | Determines whether and how activities connect | Select a branch, qualify a transition, transform an interface |
| Sub-FIU | Encapsulates a coordinated group of activities | Generate and qualify a candidate pattern |
| Whole-FIU | Coordinates a capability relative to an overall objective | Discover, evaluate and archive a family of methods |

These are analytical perspectives, not a fixed four-level inheritance hierarchy. A node at one granularity may itself be a whole FIU at another. An edge may be a simple typed dependency or may invoke an IU that evaluates a complex transition condition. Not every edge needs an independent intelligence unit.

The whole-flow capability is not automatically the sum of node capabilities. Scheduling, feedback, state consistency, objective alignment and cross-node constraints can determine whether individually qualified components produce a qualified system. Conversely, a successful system-level outcome does not prove that every internal component is reusable in other contexts.

## 3. Recursive composition and encapsulation

The proposed organizing principle is:

> An IU can be a system from one perspective and a component from another.

A composite FIU exposes a capability contract to its caller while retaining an internal organization of activities. The caller need not know every implementation detail. When a failure occurs or a learning opportunity is identified, authorized inspection may reveal selected sub-flows, dependencies or transition policies.

A conceptual decomposition is:

```text
Composite FIU
  External capability contract
  Internal flow schema
    Node IU A
    Transition policy T1
    Sub-FIU B
      Node IU B1
      Node IU B2
    Node IU C
  Coordination and evaluation policies
  Resource bindings and evidence references
```

The external contract must not be inferred merely from the internal graph. It declares the capability, input and output conditions, scope, authority, resource assumptions and evaluation obligations. The internal organization is one implementation of that contract. Alternative organizations may realize the same capability identity subject to requalification.

Composition may be hierarchical, but shared components make the actual dependency structure a graph rather than a strict ownership tree. A reusable solver may participate in many FIUs without being copied or assigned exclusive ownership by any of them. Structural views can expose a tree for navigation while preserving graph references and shared identities.

## 4. Composition recursion versus generational recursion

Two recursive mechanisms must remain distinct throughout the FIU research program.

| Relation | Question answered | Example |
|---|---|---|
| Composition | What capabilities constitute or are invoked by this capability? | A coding FIU calls a test IU |
| Generation | What mechanism produced this capability or method artifact? | A method generation FIU produces a new coding workflow |
| Differential evolution | From which version and modification did this version arise? | A workflow changes its test-selection policy |
| Resource dependency | What resources does this capability consume or provide? | Several workflows reuse an indexed code representation |

A mother FIU may generate a child that executes independently. A composite FIU may invoke a component developed elsewhere. A generated child may subsequently become a mother in another generation event. None of these relationships implies automatic inheritance of authority, qualification or ownership.

Composition recursion concerns organization within a capability. Generational recursion concerns production of capabilities, including the production of generation mechanisms themselves. Differential evolution concerns changes between versions. These relations may intersect, but their edges must remain typed and independently traceable.

[FIU-005](FIU-005-Dual-Level-Method-Intelligence.md) and [FIU-006](FIU-006-Mother-Child-FIU-and-Recursive-Generation.md) develop the generation/application distinction. [FIU-007](FIU-007-Differential-and-Generational-Lineages.md) develops the lineage model.

## 5. Flow semantics and typed connections

A flow is not necessarily a linear sequence. Its organization may include sequential dependencies, conditional branches, parallel activities, event-triggered transitions, bounded recursion, feedback loops and continuous evolution.

A connection should declare the semantics needed by its participants. Examples include data transfer, control transfer, synchronization, constraint propagation, state transition and evidence feedback. A single pair of nodes may have multiple typed connections.

For a discrete workflow, readiness may be determined by completed prerequisites. For a trajectory channel, a transition may depend on geometric feasibility, continuity, time alignment or a boundary-crossing condition. For a hybrid system, a discrete decision may activate a continuous controller, whose observations subsequently trigger another discrete decision.

The common FIU abstraction should expose these semantic distinctions rather than replace them with generic arrows. Domain-specific solvers, geometric representations and scheduling rules remain responsible for their professional computation.

[SPEC-002](../specs/SPEC-002-FIU-Structure-and-Flow-Semantics.md) and [SPEC-003](../specs/SPEC-003-Recursive-Composition-and-Calling-Interfaces.md) will define the proposed interface and connection conventions.

## 6. Local intelligence and whole-flow coordination

A node may select a method, propose candidates, estimate confidence, invoke a tool, or return a residual. A transition policy may decide whether to proceed, branch, switch, retry or terminate. These local decisions can improve adaptability but cannot independently guarantee the global objective.

For example, a coding agent may produce a locally plausible patch that violates a repository-wide compatibility constraint. A market-pattern candidate may fit a local interval but fail out-of-sample evaluation. A trajectory segment may be feasible in isolation but incompatible with a subsequent segment.

Whole-flow coordination must therefore provide objective and constraint propagation, resource allocation, dependency management, conflict handling, termination conditions and end-to-end evaluation. Local policies may optimize within their delegated scope, while the whole FIU remains accountable for its declared capability.

This is not a requirement for centralized control. Distributed coordination is compatible with the architecture if responsibility, state consistency and conflict resolution are explicit. The appropriate balance between local autonomy and global coordination is itself a research variable.

## 7. Granularity Relay

Granularity Relay is the proposed movement of a computational, diagnostic or learning task between organizational resolutions when its current resolution is insufficient or unnecessarily expensive.

A typical downward relay starts with a whole-flow failure, localizes a suspect sub-flow, examines transition conditions and then identifies a node or resource dependency. An upward relay starts with local evidence, determines its wider implications and requalifies affected higher-level capabilities. A lateral relay may transfer a qualified sub-flow or a residual to another FIU at a comparable resolution.

```text
Whole-FIU objective / residual
          |  downward localization
          v
Sub-FIU capability / residual
          |
          v
Node or transition / local evidence
          |
          +--> controlled repair and local qualification
          |
          ^  upward impact assessment and requalification
Whole-FIU evidence / updated capability
```

A relay should carry a task objective, perspective, relevant evidence, unresolved residual, scope and resource budget. It should return a result with its qualification status and remaining uncertainty. A relay is not a license to bypass component boundaries or inspect private state.

The finest granularity is not always best. Excessive decomposition can increase coordination costs, lose useful context and expose irrelevant implementation details. The preferred resolution is the coarsest one sufficient to resolve the current task under its quality and cost constraints.

## 8. Multi-granularity structural localization

The proposed localization approach combines coarse candidate retrieval with finer structural qualification. At the whole-FIU level, capability descriptions, CCC expressions or encodings may retrieve candidate organizations. At the sub-flow level, comparison can examine objectives, typed dependencies, method roles and resource requirements. At the node or transition level, exact contracts, state conditions and domain-specific tests can qualify a proposed substitution.

A conceptual sequence is:

1. Frame the task and choose the relevant comparison perspective.
2. Retrieve candidate FIUs or sub-FIUs using an appropriate index.
3. Compare their structural and functional correspondence.
4. Apply Two-Ways CCC where applicable to examine supporting and opposing evidence for the proposed match.
5. Check interface, state, authority, resource and domain constraints.
6. Qualify, reject or retain the candidate as unresolved.

Encoding similarity is a retrieval signal, not proof of behavioral substitutability. A structurally similar flow can have a different objective, data regime or risk boundary. Likewise, two different internal structures may implement equivalent external capabilities.

The localization strategy may itself be implemented as an FIU and improved through observed retrieval failures, qualification costs and missed useful candidates.

## 9. Differential trees and controlled local evolution

Differential organization can represent alternative node policies, transition conditions, sub-flows or whole-flow schemas relative to a known baseline. A Delta should identify its target version, intended change, dependencies, expected effect, validation requirements and rollback conditions.

Consider an illustrative flow:

```text
Baseline:  A -> B -> C  -> D -> E
Candidate: A -> B -> C' -> D -> E
```

The candidate changes only C. Results from A and B may be reusable if their input identity, state, version, perspective and resource dependencies remain compatible. D and E must be assessed for downstream impact; their previous outputs cannot be presumed valid. A feedback loop or shared mutable resource may also invalidate apparently upstream results.

The CDE approach motivates controlled, reversible structural experiments. Reversibility of a representation or software state does not guarantee reversibility of external actions. Experiments involving irreversible effects require isolation, simulation, compensation where possible, or explicit authorization before execution.

A differential tree is a useful view of related alternatives, not a replacement for the full dependency graph. Concurrent modifications and multi-source integration require explicit conflict handling and version provenance.

## 10. Qualification across granularities

Qualification is a relation between a capability, a declared context, an evaluation procedure and evidence. It is not a permanent global label attached to a unit.

| Level | Example qualification obligation |
|---|---|
| Node | Input/output correctness, local constraints, failure behavior |
| Transition | Guard correctness, state compatibility, permitted routing |
| Sub-FIU | Internal coordination, local objective and interface contract |
| Whole-FIU | End-to-end objective, global constraints, cost and recovery behavior |

Qualified components are useful building blocks but do not automatically qualify their composition. An unchanged component may require renewed evaluation when its context changes. Conversely, a local modification need not force full recomputation of every unrelated component if impact analysis and existing evidence justify selective requalification.

Qualification evidence should record the evaluated version, environment, task distribution, evaluator, outcome and limitations. For stochastic components, repeated trials and uncertainty estimates may be necessary. Evidence reuse is permitted only within its established scope.

## 11. Cross-granularity learning

Learning may target different organizational objects. A node can improve its local method; a transition policy can improve candidate selection; a sub-FIU can improve coordination; a whole FIU can improve decomposition, scheduling or resource allocation.

Local improvement does not necessarily improve the whole system. A faster candidate generator may overload validation. A more selective transition may suppress valuable diversity. A highly optimized sub-flow may reduce transferability to other task families.

A proposed learning loop therefore records both local and whole-flow effects:

```text
Observe -> Localize -> Propose Delta -> Qualify locally
        -> Assess cross-granularity impact -> Qualify globally
        -> Accept / Reject / Branch / Roll back -> Archive evidence
```

Repeated failures across different sub-flows may reveal a shared coordination defect or an inappropriate decomposition policy. In that case, the learning target should be relayed upward rather than repeatedly repairing individual nodes. The reverse is also possible: a global symptom may be caused by one local dependency.

Learning how to select the appropriate granularity is a distinct research objective. It should be evaluated against fixed-granularity diagnostic and optimization baselines.

## 12. Resource sharing and composition economics

Recursive encapsulation should not require duplication of tools, models, indexes, datasets or intermediate results. A Shared Resource Plane can expose reusable resources under explicit access, compatibility, provenance and invalidation rules.

Composition may reuse an existing capability without copying its implementation. It may also reuse an intermediate result when the dependency contract permits. These are different savings: the former reduces engineering effort, while the latter can reduce execution cost.

For a family of tasks, let the total independent implementation cost be C_ind and the total shared composition cost be C_comp. The proposed comparison is:

```text
C_comp = C_contract + C_adapter + C_shared
       + C_execution + C_qualification + C_maintenance
Net benefit = C_ind - C_comp
```

Both totals must cover equivalent task quality, resource scope and evaluation horizon. Costs should be reported separately when labor, compute and latency cannot be defensibly converted into a common unit. Shared-resource contention, invalidation and coordination overhead must be included.

Composition Leverage is the potential advantage of assembling qualified capabilities rather than rebuilding them. Resource Leverage concerns shared resources and reusable intermediate results. They can reinforce each other, but overlapping savings must not be counted twice. [FIU-010](FIU-010-Shared-Resources-and-Intermediate-Result-Reuse.md) and [FIU-012](FIU-012-Collective-Generational-Learning-and-Comparative-Leverage.md) develop these mechanisms.

## 13. Four domain perspectives

| Domain | Node / transition | Sub-FIU | Whole-FIU |
|---|---|---|---|
| Calling Paths | Tool invocation, branch or switch | Diagnose and repair a defect | Complete a qualified coding task |
| Method Learning | Propose, execute or evaluate a candidate | Generate and qualify a method family | Learn and maintain useful methods |
| Market Informetrics | Frame, normalize, encode or test | Discover a pattern under declared constraints | Maintain qualified market-information methods |
| Trajectory Channels | Compute a section or assess feasibility | Align and construct a channel | Select and adapt a feasible trajectory organization |

These mappings are illustrative rather than claims that all domains share identical algorithms. Market evaluation must preserve temporal ordering and avoid look-ahead leakage. Trajectory computation must preserve geometry, dynamics and relevant continuity constraints. Coding workflows must preserve repository state, test validity and authorization boundaries.

The common abstraction is the ability to identify, organize, qualify and evolve capabilities at multiple resolutions. The professional computation remains domain-specific.

## 14. Bottom-up example: a coding FIU

Consider a bounded repository-maintenance task: repair a failing unit test without changing the public interface. A whole FIU coordinates diagnosis, candidate patch generation, validation and reporting. Its diagnosis sub-FIU invokes a test runner, a dependency analyzer and an error-localization IU. Its patch sub-FIU invokes a candidate generator and a constrained editor. A qualification sub-FIU runs targeted and regression tests and checks the interface constraint.

Suppose two candidate patches fail because they modify an unrelated shared interface. The residual is initially visible at whole-flow evaluation. A downward Granularity Relay localizes the failure to the patch-generation sub-flow and then to its constraint-binding policy. A controlled Delta adds explicit interface constraints to the candidate-generation context. The existing diagnosis result can be reused if repository state and dependencies are unchanged.

The revised policy is first tested locally, then evaluated against the complete task and independent regression tests. If accepted, it becomes a new version of the patch sub-FIU. If it proves useful across multiple repositories, it may be promoted as a shared capability after broader qualification.

This example is a proposed experiment, not a reported implementation. It illustrates how local modification, evidence reuse, cross-granularity evaluation and resource promotion can be connected without rebuilding the entire workflow.

## 15. LLM and Agent integration

LLMs can propose decompositions, identify candidate sub-flows, suggest transition policies and help abstract recurring execution patterns. Agents can provide observable tool calls, state changes, execution results and failure evidence. Existing workflow engines can provide mature scheduling and execution semantics.

The FIU architecture should inherit these capabilities through lightweight contracts and adapters. It should not require a new runtime when existing mechanisms are adequate. An agent may be encapsulated as an IU, expose selected internal FIUs, or invoke external FIUs as tools.

An observed execution trace is not automatically a reusable method. Agent-to-FIU Distillation requires abstraction of the objective, preconditions, reusable organization and evaluation obligations, followed by independent qualification on appropriate unseen tasks. Successful behavioral extraction does not establish that the underlying LLM internally represents the same FIU hierarchy.

This provides an empirical bridge between the distributed exploration of current Agent ecosystems and the proposed Collective Learning architecture.

## 16. From composition to intelligence production

Recursive composition makes it possible to treat larger capabilities as engineering components. A generation FIU can potentially select, configure and assemble existing IUs into a candidate child FIU. A higher-order generator may produce or modify the organization of that generation FIU itself.

The industrial analogy is the progression from individual craft operations to reusable components, coordinated production lines and increasingly automated design and integration. The analogy is useful because it directs attention toward interfaces, qualification, resource libraries, integration costs and production capacity. It is not a claim that intelligence components behave like deterministic electronic standard cells or that a physical integrated circuit implementation is required.

The important transition is from composing capabilities manually to learning and qualifying the methods that perform composition. Composition policies, decomposition strategies and integration methods can themselves become reusable FIUs. Their improvement may affect many downstream capabilities, creating a potential generational learning advantage as well as a risk of propagating common defects.

## 17. MVP and comparative validation

A lightweight MVP should begin with existing algorithms and a working workflow or agent, rather than a universal recursive runtime. Proposed artifacts include a versioned IU contract, a typed flow schema, observable execution traces, resource references, local Delta records and qualification results.

The experiment should compare:

- A competent fixed workflow or conventional agent baseline.
- The same system with reusable IU/sub-FIU contracts and composition.
- The same system with multi-granularity localization and controlled Delta repair.
- An optional growing generation FIU that learns composition or decomposition policies.

Hold model, tool permissions, task distribution, evaluation criteria and resource budgets comparable. Separate initial setup costs from recurring execution, diagnosis, integration and maintenance costs. Include unseen tasks, injected dependency failures, incompatible component substitutions and cases where a flat workflow is already sufficient.

Measure task success, integration effort, localization accuracy, time to repair, invalid reuse rate, requalification cost, total resource consumption and transfer performance. Report negative results and uncertainty. Ablate composition, localization and resource reuse separately to identify the source of any observed gain.

The primary hypotheses are H01 (useful common flow structure) and H02 (reduced integration cost through capability contracts), with supporting experiments for H05, H06 and H09. No performance improvement is assumed in advance.

## 18. Boundaries and open residuals

The proposed architecture faces several unresolved problems. Excessive decomposition may create interface overhead and fragile dependencies. Overly coarse encapsulation may conceal useful learning signals. Recursive calls can exhaust resources or fail to terminate. Shared mutable resources can propagate errors across otherwise independent flows. Qualification of stochastic or continuous components may be costly.

A recursive organization must enforce explicit depth, iteration, time and resource budgets, with termination and cancellation semantics. Capability authority must be delegated explicitly and must not expand through composition or generation. External effects require appropriate authorization and isolation. Evidence and resource sharing must respect confidentiality, licensing and access constraints.

Open research questions include the selection of useful granularity, the minimum viable contract, the treatment of cycles and continuous flows, the economics of selective requalification, and the transferability of composition policies across domains and substrates.

Existing hierarchical planning, behavior trees, workflow engines, component architectures, incremental computation and program synthesis are essential comparison points. A systematic literature and engineering baseline review remains pending; no priority or novelty claim is made for recursive composition itself.

## 19. Collective Learning invitation

Contributors need not implement the entire FIU architecture. A qualified node IU, a reusable transition policy, a sub-FIU, a decomposition method, an adapter, an evaluation suite or a documented counterexample can each be a useful Relay Piece.

The proposed collective advantage comes from preserving the identity, context, evidence and dependencies of such contributions so that other researchers can compare and reuse them. A useful local contribution may be promoted to a broader resource; a common capability may be specialized for a domain without losing its provenance.

The long-term research invitation is to share not only composed intelligence systems, but also the methods that discover, compose, qualify and improve them. Independent exploration and competing organizations should remain possible. Unification should be earned by demonstrated comparative benefit.

## 20. Conclusion

Recursive composition provides a proposed bridge from individual intelligence capabilities to larger flow organizations. Multi-granularity intelligence provides a means of examining, qualifying and evolving those organizations at appropriate resolutions. Granularity Relay connects local evidence with whole-flow objectives and makes the choice of learning target an explicit engineering problem.

Composition, generation, differential evolution and resource dependency must remain distinct relationships. Their coordinated organization may support reusable capability libraries, controlled method proliferation and increasingly systematic intelligence production.

This paper completes Track I, Structural Unification. The next track investigates how a flow can generate another flow, how the resulting mother–child relationship can be represented, and how application experience can improve the production mechanism itself.

## Related repository documents

- [FIU-001 — Introduction and Research Vision](FIU-001-Introduction-and-Research-Vision.md)
- [FIU-002 — Comparative Analysis of Flow Intelligence](FIU-002-Comparative-Analysis-of-Flow-Intelligence.md)
- [FIU-003 — Intelligence Units and Flow Intelligence Units](FIU-003-Intelligence-Units-and-Flow-Intelligence-Units.md)
- [FIU-005 — Dual-Level Method Intelligence](FIU-005-Dual-Level-Method-Intelligence.md)
- [FIU-009 — Multi-Plane Organization of Intelligence Units](FIU-009-Multi-Plane-Organization-of-Intelligence-Units.md)
- [SPEC-002 — FIU Structure and Flow Semantics](../specs/SPEC-002-FIU-Structure-and-Flow-Semantics.md)
- [SPEC-003 — Recursive Composition and Calling Interfaces](../specs/SPEC-003-Recursive-Composition-and-Calling-Interfaces.md)
- [SPEC-008 — Delta-Aware Reuse and Controlled Evolution](../specs/SPEC-008-Delta-Aware-Reuse-and-Controlled-Evolution.md)
- [EX-001 — Calling Path and AI Coding FIU](../examples/EX-001-Calling-Path-and-AI-Coding-FIU.md)
- [EX-008 — Delta-Aware Recomputation and Resource Promotion](../examples/EX-008-Delta-Aware-Recomputation-and-Resource-Promotion.md)
- [EXT-001 — Intelligence Unit Scaling and Composition Laws](../extensions/EXT-001-Intelligence-Unit-Scaling-and-Composition-Laws.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

*Release note: Cross-references follow the planned v0.1.0 repository structure. Companion specifications, figures and research registries may remain pending during staged generation.*
