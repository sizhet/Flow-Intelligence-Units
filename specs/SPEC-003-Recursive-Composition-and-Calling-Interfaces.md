# SPEC-003 — Recursive Composition and Calling Interfaces

**Research program:** Flow Intelligence Units (FIU)  
**Release:** v0.1.0  
**Status:** Proposed engineering specification; not an implemented or validated standard  
**Dependencies:** SPEC-001, SPEC-002

## Abstract

This specification defines recursive composition and calling interfaces for Intelligence Units (IUs) and Flow Intelligence Units (FIUs). A capability that constitutes a complete system at one organizational granularity may serve as a callable component at another. The specification separates capability identity, composition structure, runtime invocation, generational lineage, and resource dependencies. It introduces Granularity Relay as a controlled selection of organizational resolution and provides contracts for nested execution, state isolation, budget propagation, evidence aggregation, and independent composition qualification. Its objective is to enable integrated and growing intelligence architectures without imposing a common computational substrate.

![Recursive composition and multi-granularity FIU](../figures/Fig-004-Recursive-Composition-and-Multi-Granularity-FIU.png)

*Figure 004. Recursive organization of intelligence capabilities across granularities. The architecture is proposed, not experimentally established.*

## 1. Scope and normative language

MUST denotes a requirement for conformance to the proposed interface; SHOULD denotes a recommended default with documented exceptions; MAY denotes an optional capability. These terms do not imply that an implementation currently exists.

This specification governs composition manifests, call requests and responses, granularity selection, execution boundaries, and qualification. It does not prescribe a scheduler, graph database, transport protocol, model architecture, or programming language. SPEC-001 governs IU identity and capability contracts; SPEC-002 governs flow structure and execution semantics. Later specifications govern generation, resources, evidence, and evaluation.

## 2. Recursive organizational principle

An IU MAY encapsulate a fixed algorithm, an adaptive decision procedure, an agent, or an entire FIU. An FIU MUST expose a capability contract at its external boundary, even when its internal organization contains multiple nested FIUs.

Composition is relative to an organizational perspective. A subsystem can be treated as atomic by one caller and decomposed by another authorized caller. Atomicity at an interface does not imply computational simplicity or absence of internal intelligence.

A component reference MUST identify the intended contract version. Runtime bindings MUST additionally identify the selected implementation and relevant resource versions. A caller MUST NOT infer compatibility solely from a shared name or UTN.

## 3. Composition objects and granularities

| Object | Meaning | Example |
|---|---|---|
| Node capability | Local activity or decision | Candidate selection |
| Transition capability | Computation governing a transition | Guard evaluation or channel switching |
| Subflow capability | Coordinated subset with a declared boundary | Test and repair loop |
| Whole-flow capability | Complete externally evaluable flow | Software repair FIU |
| Composite system | Multiple cooperating capabilities | Integrated engineering system |

A node or transition MAY be promoted to an independently callable IU when its boundary and evidence support that decision. A subflow MAY become an FIU when its capability is realized through interacting activities. Neither promotion nor decomposition is mandatory.

The granularity identifier MUST be interpreted within a declared perspective. A numerical depth alone is insufficient to identify equivalent granularities across domains.

## 4. Composition versus generation

A composition edge means that a capability uses or coordinates another capability. A generation edge means that a generation event produced a candidate artifact. A differential edge describes a versioned transformation. These relationships MUST remain distinguishable.

A parent caller is not necessarily a Mother FIU. A called component is not necessarily a generated Child FIU. A Mother FIU MAY generate a component that is never called by that mother. Multiple independent callers MAY reuse the same component.

Historical derivation records MUST NOT be rewritten to represent runtime recursion. Runtime call cycles and historical provenance are different structures. SPEC-005 and SPEC-006 provide the corresponding lineage and multi-plane organization interfaces.

## 5. Composition manifest

A composition manifest MUST declare its identity, version, external contract, component references, port mappings, coordination policy, failure policy, and qualification scope. It SHOULD identify resource dependencies and the evidence required for evaluating the composite.

The following YAML is illustrative, not a formal schema. Identifiers are local examples.

```yaml
composition_id: comp:repair-flow
version: 0.1.0
external_contract_ref: iu:repair@0.1.0
perspective: software-repair
components:
  - slot_id: diagnose
    contract_ref: iu:diagnose@0.1.0
  - slot_id: repair
    contract_ref: iu:patch-flow@0.1.0
  - slot_id: verify
    contract_ref: iu:test@0.1.0
connections:
  - from: diagnose.findings
    to: repair.findings
  - from: repair.patch
    to: verify.patch
coordination_policy_ref: policy:repair-sequence@1
failure_policy_ref: policy:bounded-repair@1
qualification_ref: null
```

A null qualification reference denotes an unqualified candidate, not permission to execute in production. The flow semantics of connections, guards, and scheduling follow SPEC-002.

## 6. Calling interface

A call request MUST specify the requested capability, input references or values, caller identity, execution context, constraints, and remaining budget. It MUST carry an authorization context or reference appropriate to the requested effects. Credentials SHOULD remain outside portable manifests and traces.

```yaml
call_id: call:example-01
parent_execution_id: exec:root-01
requested_contract: iu:patch-flow@0.1.0
input_refs:
  findings: artifact:diagnosis-01
state_snapshot_ref: state:root-01@3
constraints:
  allowed_effects: [sandbox_write]
  deadline_ms: 30000
budget:
  remaining_calls: 8
  remaining_depth: 3
  remaining_cost_units: 12
qualification_policy_ref: policy:repair-qualification@1
authorization_ref: auth:scoped-example
trace_policy_ref: policy:redacted-trace@1
idempotency_key: repair-example-01
```

The callee MUST validate the request against its contract before accepting execution. Missing required inputs, incompatible versions, insufficient authorization, or exhausted budgets MUST result in explicit rejection or a documented safe fallback.

## 7. Response and outcome semantics

A response MUST distinguish execution status from task quality. A successful invocation is not necessarily a successful task, and neither implies a qualified reusable method.

```yaml
call_id: call:example-01
execution_id: exec:patch-01
status: completed
binding_ref: binding:patch-local@1
output_refs:
  patch: artifact:patch-01
state_delta_ref: delta:patch-01
effect_receipt_refs: []
evidence_refs: [evidence:patch-run-01]
residual_refs: [residual:untested-edge-case]
consumed_budget:
  calls: 2
  cost_units: 4
qualification_status: not_assessed
```

Supported outcome categories SHOULD include completed, partial, rejected, failed, cancelled, and timed_out. Unknown outcomes following a communication failure MUST be represented explicitly rather than silently treated as failures safe to retry.

## 8. Binding and compatibility

Binding selects a concrete implementation and resources for a requested capability. Candidate discovery MAY use UTN, metric encoding, CCC similarity, or differential-tree localization. Discovery MUST be followed by compatibility and qualification checks appropriate to the task.

Compatibility includes input and output semantics, units, state assumptions, side effects, timing constraints, resource versions, and error behavior. A high similarity score is not sufficient evidence of compatibility.

An adapter MAY bridge compatible differences. Its transformation, information loss, and applicable scope MUST be documented. An adapter that changes capability semantics requires independent evaluation.

## 9. Granularity Relay

Granularity Relay is the controlled movement between organizational resolutions to improve execution, localization, evaluation, or learning. It includes encapsulating a validated subflow, expanding a coarse capability into inspectable components, and switching to an alternative resolution when residuals justify the cost.

A caller SHOULD select the coarsest admissible granularity that meets task, evidence, and governance requirements. This is a proposed heuristic, not a universal optimality theorem. Fine-grained inspection MAY be necessary even when coarse execution is adequate.

Relay decisions MUST preserve the identity of the original task and record the source perspective, target perspective, reason, expected benefit, and actual outcome. A relay MUST NOT bypass authorization or qualification requirements.

## 10. Granularity selection and learning

For candidate resolution g, a possible decision objective is:

`J(g) = expected_task_loss(g) + lambda * expected_lifecycle_cost(g)`

The terms MUST be normalized or expressed in compatible units; lambda is a declared trade-off parameter. Feasibility constraints, including authorization and minimum quality, are hard constraints rather than penalties that can be traded away.

A simple MVP MAY use fixed thresholds: retain the coarse call when it is qualified and sufficient; expand when a material residual cannot be localized; stop when the remaining budget is insufficient. Later systems MAY learn the selection policy from recorded outcomes and controlled comparisons.

The policy itself is a method artifact. A learned change MUST be versioned and qualified against held-out tasks, including cases where unnecessary decomposition increases cost.

## 11. State and CDE boundaries

Each invocation MUST declare whether state is immutable, isolated, shared under synchronization, or externally managed. A nested call SHOULD receive a snapshot or explicit state reference rather than unrestricted access to caller state.

Candidate branches SHOULD produce deltas against a declared base snapshot. Before merging a delta, the caller MUST check base-version compatibility, write conflicts, invariants, and permissions. Conflicting deltas require an explicit resolution policy.

Reversibility applies only to state and effects for which rollback is supported. External messages, transactions, or physical actions MUST NOT be represented as automatically reversible. Compensation, where available, is a separate authorized operation. SPEC-008 elaborates Delta-aware evolution.

## 12. Recursive calls and termination

Recursive composition MAY involve nested static components or dynamically selected calls. Runtime recursion MUST be bounded by explicit depth, work, cost, and time limits appropriate to the implementation. The caller MUST propagate constraints to descendants; a descendant MUST NOT enlarge its inherited authority or budget.

A recursive algorithm SHOULD declare a progress measure or stopping predicate where meaningful. Repeated calls on equivalent states SHOULD trigger cycle detection or bounded termination. A finite budget remains necessary when progress cannot be proven.

Static composition cycles MAY be valid when the flow declares loop semantics. Undeclared cycles MUST be rejected. Runtime call graphs MUST retain parent execution references for diagnosis without confusing them with generational lineage.

## 13. Parallel and asynchronous composition

Parallel branches MUST have a defined state-isolation or synchronization policy. Shared budget allocations MUST be reserved or otherwise accounted for to prevent concurrent overspending. A join MUST declare whether it waits for all branches, a quorum, the first qualified result, or another explicit condition.

Cancellation SHOULD propagate to outstanding descendants. Cancellation does not guarantee that an external effect has not occurred. Late results and uncertain effects MUST be reconciled before retries or state merges.

Asynchronous calls SHOULD carry correlation identifiers, deadlines, and delivery semantics. Idempotency keys alone do not guarantee exactly-once external effects; the receiving implementation must support the declared deduplication behavior.

## 14. Whole-composition qualification

Qualification of each component is necessary where required by policy but is not sufficient for qualification of the composite. Interactions may introduce timing failures, incompatible assumptions, correlated errors, or emergent effects.

A composition qualification record MUST identify the manifest version, tested bindings or permitted binding classes, task scope, evaluation criteria, evidence, and known exclusions. Changes to a component or coordination policy MUST trigger dependency-aware impact analysis and requalification where affected.

Whole-flow evaluation SHOULD include end-to-end task utility, failure recovery, resource consumption, and constraint satisfaction. Two-Ways CCC MAY support positive applicability checks and negative or counterexample conditions, including combinations of multiple CCCs. It does not replace independent empirical evaluation.

## 15. Evidence and residual propagation

Nested calls MUST return or reference sufficient evidence to evaluate their declared obligations. The caller SHOULD aggregate evidence without erasing its provenance, uncertainty, or scope. Evidence aggregation MUST NOT count the same observation as independent corroboration merely because multiple components reference it.

Residual records SHOULD distinguish local capability failure, transition failure, coordination failure, resource incompatibility, and unresolved attribution. Cross-child patterns MAY motivate investigation of a Mother FIU, but shared failure is not proof of a generational cause.

The evidence and residual interfaces follow SPEC-009 and SPEC-010. Sensitive traces SHOULD be minimized and access-controlled; observable execution evidence does not require disclosure of private model reasoning.

## 16. Reference calling algorithm

```text
CALL(request, context):
    validate_request_and_authority(request, context)
    reserve_bounded_budget(request)
    try:
        candidates = discover(request.contract, request.constraints)
        admissible = filter_compatibility_and_qualification(candidates)
        if admissible is empty:
            return explicit_rejection_or_authorized_fallback()
        binding = select_binding_and_granularity(admissible, context)
        snapshot = establish_state_boundary(binding, request)
        result = execute_with_inherited_limits(binding, snapshot)
        validate_outputs_and_effect_receipts(result)
        evaluate_and_record_evidence(result, binding)
        if commit_requested_and_authorized(result):
            check_conflicts_and_commit(result.delta)
        return structured_response(result)
    finally:
        reconcile_consumed_budget_and_outstanding_effects()
```

This pseudocode is a conceptual interface skeleton. A production implementation must define exception handling, durable effect reconciliation, concurrency, and transport behavior. A fallback is subject to the same hard constraints as the original call.

## 17. Illustrative cross-domain composition

In AI coding, a repair FIU calls diagnosis, patch generation, and verification capabilities. A failed integration test may trigger expansion of the patch subflow rather than replacement of the entire repair method.

In method learning, a generation FIU produces candidate application FIUs. Their evaluation invokes separate qualification capabilities; generation does not confer qualification.

In Market Informetrics, a framing FIU calls encoding, localization, evidence evaluation, and archival capabilities. A candidate signal is not an authorization to trade. Historical replay must preserve temporal availability of information.

In Trajectory Channel Intelligence, a coarse channel-selection FIU may call a specialized cross-section computation IU when boundary uncertainty requires finer resolution. Numerical tolerances and continuous geometry remain part of the domain contract, not generic graph semantics.

## 18. Bottom-up MVP and comparative evaluation

The first implementation SHOULD support versioned manifests, synchronous nested calls, explicit bindings, isolated state, bounded budgets, structured outcomes, and end-to-end qualification. Parallelism, distributed scheduling, learned granularity selection, and continuous-domain adapters MAY follow incrementally.

Compare a flat implementation, fixed hierarchical composition, and adaptive Granularity Relay under matched tasks, resources, permissions, and evaluation criteria. Record setup, execution, qualification, debugging, and maintenance costs. Evaluate utility, residual localization accuracy, recovery cost, and unnecessary decomposition. Include tasks where flat execution is preferable.

The hypothesis is that recursive composition and appropriate granularity selection can reduce lifecycle cost while preserving quality. No efficiency improvement is asserted without measurement. SPEC-012 defines the broader productivity evaluation framework.

## 19. Proposed conformance tests

| ID | Test | Expected outcome |
|---|---|---|
| C01 | Nested qualified IU call | Correct binding and parent execution reference |
| C02 | Incompatible port semantics | Rejection or qualified adapter |
| C03 | Missing authorization | No unauthorized execution |
| C04 | Unqualified candidate in production | Rejection under production policy |
| C05 | Depth or work budget exhausted | Bounded termination |
| C06 | Undeclared static cycle | Manifest rejected |
| C07 | Declared bounded recursion | Terminates within limits |
| C08 | Concurrent branch budget reservation | Aggregate budget not exceeded |
| C09 | Conflicting state deltas | No silent overwrite |
| C10 | Unknown external effect after timeout | Reconciliation before retry |
| C11 | Qualified components, failed integration | Composite not qualified |
| C12 | Coarse-to-fine relay | Perspective and reason recorded |
| C13 | Repeated evidence reference | No false independent corroboration |
| C14 | Component version change | Impact analysis and scoped requalification |
| C15 | Composition and generation edges | Distinct provenance records |
| C16 | Continuous-domain adapter | Units and tolerance preserved or loss declared |

These tests are proposed acceptance criteria. They have not been executed. Passing them would establish only the tested interface properties, not general intelligence or universal transferability.

## 20. Research boundaries and navigation

Recursive composition does not guarantee improved intelligence, and finer granularity does not guarantee improved localization. Excessive decomposition can increase coordination overhead, fragment evidence, and reduce reliability. The proposed architecture preserves flat, hierarchical, and adaptive alternatives for comparison.

The key engineering principle is:

> Compose capabilities recursively, relay granularity only where justified, and qualify the intelligence of the resulting whole independently of its parts.

Related texts:

- [FIU-003 — Intelligence Units and Flow Intelligence Units](../papers/FIU-003-Intelligence-Units-and-Flow-Intelligence-Units.md)
- [FIU-004 — Recursive Composition and Multi-Granularity Intelligence](../papers/FIU-004-Recursive-Composition-and-Multi-Granularity-Intelligence.md)
- [FIU-015 — Integrated Intelligence and Design Automation](../papers/FIU-015-Integrated-Intelligence-and-Design-Automation.md)
- [SPEC-001 — IU Identity and Capability Contract](SPEC-001-IU-Identity-and-Capability-Contract.md)
- [SPEC-002 — FIU Structure and Flow Semantics](SPEC-002-FIU-Structure-and-Flow-Semantics.md)
- [SPEC-004 — Method Generation and Application Interfaces](SPEC-004-Method-Generation-and-Application-Interfaces.md)
- [SPEC-005 — Generational Lineage and Mother-Child Relations](SPEC-005-Generational-Lineage-and-Mother-Child-Relations.md)
- [SPEC-008 — Delta-Aware Reuse and Controlled Evolution](SPEC-008-Delta-Aware-Reuse-and-Controlled-Evolution.md)
- [SPEC-009 — Qualification, Evidence and Residual Interfaces](SPEC-009-Qualification-Evidence-and-Residual-Interfaces.md)
- [SPEC-012 — Intelligence Productivity and MVP Evaluation](SPEC-012-Intelligence-Productivity-and-MVP-Evaluation.md)
- [EX-012 — Integrated Intelligence Production MVP](../examples/EX-012-Integrated-Intelligence-Production-MVP.md)

**Release note:** v0.1.0 establishes a specification-first research baseline. YAML examples are illustrative; machine-readable schemas, executable conformance tests, interoperability measurements, and repository-wide link validation remain future work.
