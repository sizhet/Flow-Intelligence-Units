# SPEC-002 — FIU Structure and Flow Semantics

**Research program:** Flow Intelligence Units (FIU)  
**Version:** v0.1.0  
**Status:** Proposed engineering specification; conformance not yet demonstrated  
**Dependencies:** SPEC-001; FIU-002, FIU-003, FIU-004

## 1. Purpose and normative language

This specification defines the minimum structural and execution semantics of a Flow Intelligence Unit (FIU). It supports the comparative organization of calling paths, method-learning flows, market-informetrics method generation, and trajectory channels without requiring their domain computations to become identical.

MUST denotes a requirement for conformance to the proposed specification; SHOULD denotes a recommended default with documented exceptions; MAY denotes an optional capability. These requirements are design proposals, not claims about an implemented standard. The MVP is transport-neutral and does not require a particular graph database, scheduler, model, or programming language.

![Recursive composition and multi-granularity FIU](../figures/Fig-004-Recursive-Composition-and-Multi-Granularity-FIU.png)

*Figure 004. Recursive organization of intelligence activities across multiple granularities. The figure is a planned repository asset.*

## 2. FIU definition and boundary

An FIU is an Intelligence Unit whose capability is realized through the organization, coordination, generation, execution, or evolution of a flow of interacting intelligence activities. Every FIU MUST satisfy the IU capability contract defined in SPEC-001. An FIU MAY be deterministic, stochastic, adaptive, or fixed. Self-learning is not a prerequisite for FIU identity.

A workflow graph is a possible representation of an FIU, not sufficient evidence of intelligence capability. A graph becomes an FIU candidate when it has an identifiable capability, a callable boundary, specified semantics, and evaluation criteria. Qualification is separate from registration. A single execution trace is evidence, not a qualified method.

An FIU MAY encapsulate an Agent, call an Agent, or be called by an Agent. A Brain Unit may host multiple FIUs. CCC representations may describe and compare FIU structures; they do not replace execution semantics.

## 3. Structural objects

The following objects MUST remain distinguishable, even when stored in one database.

| Object | Required meaning |
|---|---|
| Flow Schema | Versioned definition of admissible activities, transitions, policies and constraints |
| Flow Instance | Binding of a schema to a task, context, implementations and resources |
| Execution Trace | Observed events and outcomes of one execution attempt |
| Flow Family | Related schemas with explicit membership and selection conditions |
| Method Artifact | Versioned reusable method description, potentially implemented as an FIU |
| Qualification Record | Evidence and verdict scoped to a capability, implementation and conditions |

A schema MUST NOT be silently modified by execution. Runtime adaptation MAY select a permitted transition or create a versioned candidate delta. Persistent adoption of that delta requires separate qualification. A family membership assertion does not confer qualification on its members.

## 4. Three levels of flow intelligence

### 4.1 Step and transition

A step identifies an activity with inputs, outputs, state access, and an implementation reference. A transition specifies when and how control, data, events, or continuous state pass between activities. A transition MAY itself be implemented by an IU, for example a qualified geometric switching criterion.

### 4.2 Per-node intelligence

A node MAY localize its context, propose alternatives, compare candidates, select a method, switch or branch, execute a controlled experiment, or emit a residual. Each operation MUST respect the enclosing FIU contract. Local intelligence does not authorize arbitrary modification of the parent schema or external environment.

### 4.3 Whole-flow intelligence

The whole-flow level coordinates objectives, constraints, budgets, cross-node dependencies, recovery, and evaluation. It MAY implement capabilities that are not attributable to any single node. Such capabilities MUST be evaluated at the flow boundary; successful node-level tests alone do not establish whole-flow qualification.

## 5. Flow schema contract

A schema MUST identify its IU contract, schema identity and version, entry and completion conditions, nodes, transitions, state model, execution policies, and evaluation references. A schema SHOULD declare its supported flow kinds, permitted dynamic changes, and relevant resource dependencies.

A node identifier MUST be unique within a schema version. Node references in traces MUST resolve to the pinned schema version or to an explicitly recorded runtime extension. The schema MAY use hierarchical references rather than flattening every subflow.

Illustrative YAML (not a machine-validated schema):

```yaml
schema_id: fiu.example.normalize
schema_version: 0.1.0
contract_ref: iu.normalize@0.1.0
flow_kinds: [conditional, event_driven]
entry: frame
completion: [qualified, rejected, exhausted]
state_model: task_state@0.1.0
nodes:
  - id: frame
    capability_ref: iu.frame@0.1.0
  - id: propose
    capability_ref: iu.propose@0.1.0
  - id: evaluate
    capability_ref: iu.evaluate@0.1.0
  - id: archive
    capability_ref: iu.archive@0.1.0
transitions:
  - {from: frame, to: propose, guard: framed}
  - {from: propose, to: evaluate, guard: candidate_available}
  - {from: evaluate, to: archive, guard: accepted}
  - {from: evaluate, to: propose, guard: retry_allowed}
policies:
  max_attempts: 3
  on_budget_exhaustion: exhausted
  on_no_enabled_transition: rejected
  external_effects: deny_unless_authorized
  persistent_schema_update: qualification_required
qualification_ref: null
```

The null qualification reference deliberately identifies an unqualified example. A deployment MUST resolve all referenced contracts and policies before execution.

## 6. Node and transition semantics

Each node MUST declare or inherit its input/output contract, state access, permitted effects, failure outcomes, and resource requirements. Nodes SHOULD report structured evidence rather than relying exclusively on natural-language summaries.

Transitions MUST specify source, destination, enabling condition and transfer semantics. The MVP SHOULD distinguish control, data, event and continuous-boundary transitions. A transition can carry several of these semantics, provided the implementation declares them explicitly. Guard evaluation MUST distinguish true, false, and unknown; unknown MUST NOT silently be treated as true. Guard evaluation with external effects requires explicit authorization.

If several transitions are enabled, the schema MUST define whether to select one, execute several, defer, or request an external decision. Selection policies MAY be learned but MUST remain bounded by hard constraints. An unhandled absence of enabled transitions MUST produce a typed failure or declared terminal outcome.

## 7. Flow kinds

| Kind | Minimum execution semantics |
|---|---|
| Linear | Ordered progression with explicit failure handling |
| Conditional | Guarded alternatives and conflict resolution |
| Parallel | Fork, isolation, join, cancellation and result reconciliation |
| Recursive | Callable subflow, base case, depth and budget limits |
| Event-driven | Event identity, correlation, ordering and duplicate policy |
| Continuous | State domain, evolution or observation semantics, boundaries and tolerances |
| Hybrid | Explicit interfaces between discrete and continuous regimes |

These kinds MAY coexist within a schema. A schema MUST declare the semantics of each kind it uses. An implementation need not support every kind to conform to the discrete MVP profile. Unsupported kinds MUST be rejected rather than silently approximated.

## 8. Parallel and recursive execution

Parallel branches MUST declare their state isolation and resource access policies. A join MUST define its completion condition (all, any, quorum, or a qualified custom policy), failure propagation, and reconciliation. Shared mutable state requires a declared concurrency mechanism. Arrival order alone MUST NOT determine the result unless it is part of the contract.

Recursive calls MUST identify their callable target and stopping condition. A recursion budget MUST cover depth, work, and elapsed time as appropriate. The enclosing FIU MUST retain authority over delegated budgets and permissions. A recursive execution relationship is not automatically a generational relationship: calling a subflow does not imply producing a new FIU.

## 9. Event-driven semantics

An event-driven FIU MUST specify accepted event types, correlation keys, ordering assumptions, and the treatment of late or duplicate events. It SHOULD record event time separately from processing time when this distinction affects correctness. Retrying an event MUST NOT repeat a non-idempotent external effect without a declared reconciliation or authorization policy.

Market-informetrics flows SHOULD distinguish observed market events, derived features, candidate signals, and evaluation outcomes. Future observations MUST NOT enter a historical decision state. The specification does not qualify a trading strategy or authorize financial transactions.

## 10. Continuous and hybrid semantics

Trajectory Channel Intelligence requires more than a sequence of discrete nodes. A continuous profile MUST declare the state space, coordinate or metric conventions, parameter domain, observation or evolution model, boundary predicates, and numerical tolerances. A trajectory channel MAY represent a family of admissible trajectories with cross-sections indexed by time, arc length, or another declared alignment coordinate.

Cross-section construction, membership, localization, and channel switching MAY be separate IUs. Their geometric meaning MUST be preserved in the FIU contract. A sampled approximation MUST record its sampling policy and known error limits; it MUST NOT be represented as an exact continuous solution without justification.

Hybrid transitions MUST specify the conversion between continuous state and discrete events, including crossing detection, uncertainty, reset rules where applicable, and termination safeguards against repeated switching. A continuous profile MAY delegate numerical computation to a specialized solver. The discrete MVP MAY use a mock solver only if the limitation is explicit.

## 11. State, resources and effects

An instance MUST pin the schema, implementation bindings, resource versions or snapshots, task inputs, and relevant execution policy. The state model MUST distinguish task state, node-local state, shared state, and external state. An implementation SHOULD use reversible State-Container Delta operations where practical.

A delta MUST declare its base state, affected fields, dependency impact, and commit status. Rollback of internal state MUST NOT be confused with reversal of external effects. Irreversible actions require authorization and a declared failure/reconciliation policy. Resource reuse requires compatibility and dependency validation under SPEC-007 and SPEC-008; shared lineage alone is insufficient.

## 12. Per-node decision contract

A node with adaptive decision capability SHOULD expose a bounded decision interface containing context reference, candidate set, hard constraints, ranking or selection policy, evidence, uncertainty, and chosen action. Candidate discovery MAY use CCC encoding and differential-tree localization. Qualification SHOULD apply Two-Ways CCC: examine both supporting correspondence and disqualifying differences or counterexamples.

Candidate selection MUST allow rejection or abstention when no candidate satisfies mandatory conditions. Candidate diversity and parallel trials MAY be used within the allocated budget. A node MUST distinguish selection among existing alternatives from generation of a new method artifact. A generated candidate MUST NOT automatically become a registered qualified method.

## 13. Whole-flow coordination contract

The enclosing FIU MUST specify the task objective, mandatory constraints, success and failure criteria, and execution budget. It MUST reconcile node-level results against global invariants. For example, independently valid steps may still produce an invalid result when their units, temporal assumptions, or side effects conflict.

Whole-flow evaluation SHOULD include utility, correctness, cost, robustness and recovery as appropriate to the domain. A higher-level capability, such as AI coding or market perception, MUST be supported by task-level evidence rather than inferred from graph size or the presence of an LLM. Whole-flow coordination MAY select a different granularity or subflow when evidence supports that choice.

## 14. Execution lifecycle and algorithm

An execution attempt MUST have a unique identifier and a terminal status. Recommended states are CREATED, READY, RUNNING, WAITING, SUCCEEDED, FAILED, CANCELLED and EXHAUSTED. Implementations MAY add states with documented semantics. Successful execution is not equivalent to method qualification.

```text
execute(schema_ref, task, context, authorization, budget):
    schema = resolve_and_pin(schema_ref)
    validate_contracts_and_supported_flow_kinds(schema)
    instance = bind(schema, task, context, authorization, budget)
    while not terminal(instance):
        if budget_exhausted(instance):
            terminate(instance, EXHAUSTED)
            break
        ready = determine_enabled_activities(instance)
        if not ready:
            wait_or_terminate_by_declared_policy(instance)
            continue
        decisions = select_within_constraints(ready, instance)
        for decision in schedule_by_declared_semantics(decisions):
            check_authorization_and_dependencies(decision)
            outcome = invoke_and_record(decision)
            reconcile_state_and_effects(instance, outcome)
        evaluate_global_invariants(instance)
    return result_trace_evidence_and_residuals(instance)
```

This pseudocode is an orchestration outline, not a complete concurrent or continuous scheduler. The implementation MUST supply the appropriate event, join, solver and failure semantics. Waiting MUST have a timeout or explicitly bounded external cancellation policy.

## 15. Trace, evidence and residual interfaces

Trace events MUST identify execution, schema version, activity or transition, event identity, status and relevant input/output references. They SHOULD record timing, resource consumption, decision evidence, errors and dependency changes. Sensitive content SHOULD be referenced or redacted rather than copied indiscriminately.

A residual SHOULD identify expected versus observed behavior, scope, evidence, candidate causes, and uncertainty. Residuals MAY concern a node, transition, whole flow, resource, evaluator, or generating FIU. A residual is not proof of its cause. Shared failures across child flows require competing explanations and controlled experiments under FIU-008 and SPEC-010.

## 16. Composition, generation and evolution

A subflow MUST expose a capability boundary compatible with SPEC-001 and the calling interface in SPEC-003. Composition edges describe how activities work together. Generational edges describe production of new artifacts or capabilities. Resource edges describe dependencies and reuse. These relationships MUST remain distinguishable under SPEC-005 and SPEC-006.

MG-FIU and AM-FIU roles are defined in SPEC-004. A GM-FIU is an application FIU that generates plans, paths or actions as part of its application capability; it is not synonymous with a generated FIU. Runtime branching, persistent differential evolution, and generational production MUST be recorded separately when they occur.

## 17. Comparative domain profiles

| Domain | Steps and transitions | Local intelligence | Whole-flow evaluation |
|---|---|---|---|
| Calling paths | SOS activities and calls | Select, switch, branch, recover | Task completion and constraints |
| Method learning | Frame, propose, qualify, archive | Candidate generation and counterexamples | Transfer and method quality |
| Market informetrics | Event framing, encoding, evidence, archive | Trigger and method selection | Out-of-sample utility and risk |
| Trajectory channels | Alignment, sections, localization, switching | Geometric membership and alternatives | Feasibility, continuity and objective |

The table is a comparative profile, not a mandate to flatten each domain into the same graph. Domain-specific invariants and evaluators MUST remain explicit. Examples EX-001 through EX-004 SHOULD demonstrate the shared interface and the retained specialized semantics.

## 18. MVP conformance tests

| ID | Test | Expected result |
|---|---|---|
| F02-01 | Resolve pinned schema and IU contract | Unresolved references rejected |
| F02-02 | Duplicate node identity | Schema rejected |
| F02-03 | Unknown guard | No unauthorized transition |
| F02-04 | Multiple enabled guards | Declared selection policy applied |
| F02-05 | Parallel join with failed branch | Declared join/failure policy applied |
| F02-06 | Recursive budget exhausted | Bounded terminal outcome |
| F02-07 | Duplicate event with external effect | No unauthorized repeated effect |
| F02-08 | Node success violates global invariant | Whole-flow success withheld |
| F02-09 | Runtime delta attempts persistent update | Qualification gate enforced |
| F02-10 | Unsupported continuous profile | Explicit rejection |
| F02-11 | Sampled channel boundary uncertainty | Tolerance and uncertainty retained |
| F02-12 | Trace replay under pinned deterministic inputs | Equivalent declared outcome or documented exception |
| F02-13 | Resource version changes | Dependency validation before reuse |
| F02-14 | Successful trace submitted as qualified method | Separate qualification required |

Tests F02-05 through F02-07 and F02-11 apply to implementations claiming the corresponding optional profiles. The discrete core MUST pass the remaining applicable tests. These are proposed acceptance tests; none is reported as executed.

## 19. Implementation profiles and research boundaries

The initial MVP SHOULD implement linear and conditional flows, typed state, bounded retries, explicit evidence and residual records, and nested calls. Parallel, recursive, event-driven and continuous/hybrid profiles SHOULD be introduced incrementally with their own tests. A simple versioned JSON or YAML registry and local execution engine are sufficient for the initial experiment.

Compare the FIU implementation with an ordinary workflow engine using the same task family, tools, evaluators and budgets. Measure integration cost, correctness, failure recovery, reuse and maintenance. A more elaborate representation is not automatically superior. If the additional organization does not improve the relevant cost-quality frontier, simplify it or restrict its scope.

Open questions include optimal granularity, learned transition policies, distributed consistency, continuous approximation bounds, and the cost of whole-flow qualification. Formal machine-readable schemas and operational semantics for each optional profile remain future implementation work.

## 20. Navigation and release note

- [FIU-002 — Comparative Analysis](../papers/FIU-002-Comparative-Analysis-of-Flow-Intelligence.md)
- [FIU-004 — Recursive Composition](../papers/FIU-004-Recursive-Composition-and-Multi-Granularity-Intelligence.md)
- [SPEC-001 — IU Identity and Capability Contract](SPEC-001-IU-Identity-and-Capability-Contract.md)
- [SPEC-003 — Recursive Composition and Calling Interfaces](SPEC-003-Recursive-Composition-and-Calling-Interfaces.md)
- [SPEC-004 — Method Generation and Application Interfaces](SPEC-004-Method-Generation-and-Application-Interfaces.md)
- [SPEC-006 — Multi-Plane Organization and Indexing](SPEC-006-Multi-Plane-Organization-and-Indexing.md)
- [SPEC-009 — Qualification, Evidence and Residual Interfaces](SPEC-009-Qualification-Evidence-and-Residual-Interfaces.md)
- [EX-004 — Trajectory Channel Intelligence FIU](../examples/EX-004-Trajectory-Channel-Intelligence-FIU.md)

**v0.1.0 release note:** Initial proposed structural and flow semantics. The YAML and pseudocode are illustrative, and the conformance suite has not been executed. Relative references identify planned repository assets and require release-time verification.

> Standardize the semantics needed for coordination and qualification; preserve the specialized computation that gives each flow its capability.
