# SPEC-001 — IU Identity and Capability Contract

**Research program:** Flow Intelligence Units (FIU)  
**Version:** v0.1.0  
**Status:** Proposed engineering specification; not a validated interoperability standard  
**Scope:** Identity, capability declaration, qualification and invocation of Intelligence Units

## Abstract

This specification establishes a minimal common contract for identifiable, callable, composable and evaluable intelligence capabilities across heterogeneous computational substrates. It separates capability identity, contract revision, implementation identity, binding and execution. It supports fixed algorithms, learned methods, LLM-assisted operations, agents and recursively composed Flow Intelligence Units without requiring a common internal representation. Qualification is scoped, versioned and evidence-backed; neither registration nor successful invocation implies general validity. The specification provides a bottom-up implementation profile, illustrative records and conformance tests for subsequent FIU specifications.

![IU, FIU, CCC, BU and Agent relationships](../figures/Fig-003-IU-FIU-CCC-BU-and-Agent-Relationships.png)

*Figure 003. Conceptual relationships among organizational units, structural representations, professional units and autonomous actors. These are complementary roles, not mutually exclusive implementation classes.*

## 1. Normative conventions and scope

MUST and MUST NOT identify requirements for conformance to this proposed specification. SHOULD identifies a recommended default that may be departed from with a recorded rationale. MAY identifies an optional capability. These terms do not imply that an implementation already exists.

The MVP covers local registration, exact version resolution, typed invocation, evidence recording and explicit qualification. Distributed discovery, automatic semantic compatibility, autonomous evolution and cross-substrate transfer are extension profiles, not prerequisites for MVP conformance.

The contract is transport-neutral. YAML below is illustrative serialization, not a complete machine-readable schema. JSON, SQL records or other equivalent representations MAY be used if the required semantics are preserved.

## 2. Intelligence Unit definition

An Intelligence Unit (IU) is an identifiable, callable, composable and evaluable organizational unit of intelligence capability, potentially supporting learning, adaptation and evolution across different computational substrates.

An IU need not be autonomous, probabilistic, self-learning or implemented by an AI model. A deterministic numerical routine MAY implement an IU when its capability and evaluation boundary are explicitly defined. An IU is an organizational abstraction, not a claim about consciousness or intelligence rank.

An FIU is an IU whose capability is realized through the organization, coordination, generation, execution or evolution of a flow of interacting intelligence activities. FIU-specific semantics are delegated to SPEC-002.

## 3. Organizational relationships

| Object | Primary role | Relationship to IU |
|---|---|---|
| CCC | Structural expression, comparison and localization | MAY describe an IU, its inputs, outputs or evidence |
| FIU | Flow-organized intelligence capability | Specialization of IU |
| BU | Professional architectural division of intelligence functions | MAY contain, host or coordinate multiple IUs |
| Agent | Actor with delegated autonomy and environment interaction | MAY expose an IU contract or call IUs |
| Method artifact | Persistent representation of a method | MAY be bound to an implementation of an IU |

These relationships MUST NOT be collapsed into identity equivalence. An agent may expose several capabilities; several agents may implement the same contract. A CCC representation is not automatically callable. A method artifact is not automatically qualified or executable.

## 4. Identity model and UTN

The identity model separates the following records:

| Record | Meaning |
|---|---|
| `iu_id` | Stable capability identity within an issuing namespace |
| `utn` | Universal Type and Name descriptor for semantic organization |
| `contract_version` | Immutable revision of the declared capability contract |
| `implementation_id` and `implementation_version` | Concrete realization and revision |
| `binding_id` | Versioned association of contract, implementation and resources |
| `execution_id` | Unique invocation occurrence |
| `qualification_id` | Evidence-backed decision for a specific scope |

An IU identifier MUST NOT be recycled for an unrelated capability. A UTN descriptor supports localization but MUST NOT be assumed globally unique or sufficient to establish equivalence. Aliases and translations MAY be maintained with provenance. An MVP MAY use namespaced URIs or UUIDs; a global naming authority is not required.

A material change to capability meaning SHOULD create a new identity or explicitly related capability branch. Compatible revisions MAY retain the identity. The decision and rationale MUST be recorded. Identical names, embeddings or signatures do not establish behavioral equivalence.

## 5. Version and resolution semantics

Published contract and implementation revisions MUST be immutable. Corrections create new revisions. Semantic versioning is recommended, but a version number alone is not evidence of compatibility.

Execution records MUST pin the exact contract, implementation and resource revisions used. A mutable alias such as `latest` MAY be used for discovery, but MUST resolve to immutable references before execution. Reproducibility also depends on external state, randomness and environment; pinning versions alone does not guarantee replay.

A breaking revision includes changes to required input semantics, output guarantees, side effects, authorization requirements or supported scope that invalidate existing consumers. A compatibility claim MUST specify its direction and scope. A consumer MUST NOT silently substitute a new implementation merely because its version appears newer.

## 6. Capability contract

A contract MUST declare identity, purpose, supported scope, input and output schemas, preconditions, postconditions, failure semantics, state and side-effect policy, authorization requirements and evaluation references. It SHOULD declare units, uncertainty, resource limits, dependencies, determinism and observability requirements where relevant.

The following example is synthetic and deliberately narrow:

```yaml
schema_version: '0.1.0'
iu_id: 'urn:fiu:example:window-normalizer'
utn:
  type: 'numeric.sequence.transformation'
  name: 'WindowNormalizer'
contract_version: '0.1.0'
kind: IU
purpose: 'Normalize a finite nonconstant numeric window to [0,1].'
scope:
  domain: finite_numeric_sequences
  excluded: [missing_values, constant_windows, nonfinite_values]
inputs:
  values: {type: array, items: number, min_items: 2}
outputs:
  normalized: {type: array, items: number}
preconditions:
  - all_values_finite
  - max_strictly_greater_than_min
postconditions:
  - output_length_equals_input_length
  - all_outputs_in_closed_unit_interval_with_tolerance
  - preserves_order_with_tolerance
state: stateless
side_effects: none
authorization: {required_permissions: []}
execution_policy:
  determinism: deterministic_within_numeric_tolerance
  timeout_ms: 1000
  max_items: 10000
failure_codes: [INVALID_INPUT, OUT_OF_SCOPE, TIMEOUT, INTERNAL_ERROR]
evaluation_refs: ['urn:fiu:example:normalizer-tests:0.1.0']
```

Predicates in this record require executable validators or explicit human evaluation procedures. Their names alone are not executable guarantees. The numerical tolerance and floating-point policy MUST be fixed by the referenced evaluation profile before qualification.

## 7. State, effects and authorization

An IU MUST declare whether it is stateless, stateful or dependent on external state. Stateful invocations MUST identify relevant state revisions or explicitly record that the state cannot be reconstructed. Side effects MUST be declared separately from returned outputs.

The caller MUST authorize effects independently of capability qualification. An IU qualified for generating a proposed database update is not thereby authorized to execute it. Permission propagation MUST be bounded by the caller's delegated scope and the callee's contract; nested invocation MUST NOT expand privileges implicitly.

For irreversible effects, a runtime SHOULD require explicit approval or an applicable preauthorized policy. Rollback of an artifact or state container MUST NOT be represented as reversal of an external effect unless a verified compensating operation exists.

## 8. Implementation and binding

An implementation record describes how a capability is realized, without redefining its public contract. Multiple implementations MAY satisfy one contract. A binding pins the selected implementation, resource dependencies and execution environment.

```yaml
binding_id: 'urn:fiu:example:normalizer-binding:1'
contract_ref: 'urn:fiu:example:window-normalizer@0.1.0'
implementation_ref: 'urn:fiu:example:python-normalizer@0.1.0'
substrate: python_numeric_runtime
resource_refs: []
environment_ref: 'urn:fiu:example:runtime-profile:1'
qualification_refs: []
status: candidate
```

This record is intentionally unqualified. A registry MUST NOT interpret a nonempty implementation reference as evidence of readiness. For an LLM implementation, the binding SHOULD record model identifier, prompt or method revision, tool configuration, sampling policy and known limitations. For remote services, record provider revision when available and explicitly mark unknown or mutable dependencies.

## 9. Qualification and evidence

Qualification is a scoped decision about a specific capability realization under stated conditions. It MUST reference the contract, implementation or binding, evaluation profile, evidence, evaluator and decision time. It MUST distinguish candidate, qualified, restricted, suspended and retired eligibility states; implementations MAY use equivalent names.

A qualified record MUST identify the tested domain, acceptance criteria and limitations. A failed test MUST remain available as evidence where retention policy permits. Qualification is not universal correctness, permission to deploy, or proof of internal reasoning.

```yaml
qualification_id: 'urn:fiu:example:q:001'
binding_ref: 'urn:fiu:example:normalizer-binding:1'
evaluation_profile_ref: 'urn:fiu:example:normalizer-tests:0.1.0'
evidence_refs: []
decision: pending
scope: finite_nonconstant_windows
limitations: [floating_point_tolerance_required]
evaluator_ref: null
```

The example is a pending record, not a successful evaluation. Independent qualification means evaluation criteria and acceptance decisions are sufficiently separated from candidate generation to reduce circular validation; organizational independence is desirable where risk warrants it.

## 10. Invocation interface

A request MUST identify the resolved binding or an exact contract plus an explicit resolution policy, typed input, caller context, authorization and execution budget. A response MUST identify the execution, status and resolved revisions. Successful responses MUST satisfy the output contract; failures MUST be explicit rather than disguised as successful outputs.

```yaml
request:
  request_id: req-001
  binding_ref: 'urn:fiu:example:normalizer-binding:1'
  inputs: {values: [2, 4, 6]}
  budget: {timeout_ms: 1000}
  mode: sandbox_evaluation
response_example:
  execution_id: exec-001
  status: success
  outputs: {normalized: [0.0, 0.5, 1.0]}
  evidence_refs: []
```

The response is an illustrative expected result, not an observed execution. An unqualified binding MAY run in an explicitly authorized sandbox evaluation mode; it MUST NOT be silently admitted to qualified production use.

## 11. Invocation algorithm

```text
invoke(request):
    binding = resolve_and_pin(request)
    verify_identity_and_integrity(binding)
    check_authorization(request, binding)
    check_budget_and_effect_policy(request, binding)
    if request.mode == production:
        require_current_scoped_qualification(binding, request)
    validate_input_and_preconditions(request, binding)
    execution = start_execution_record(binding, request)
    try:
        result = execute_with_limits(binding, request)
        validate_output_and_postconditions(result, binding)
        record_outcome_and_evidence(execution, result)
        return success_envelope(execution, result)
    except declared_failure as failure:
        record_failure_and_known_effects(execution, failure)
        return failure_envelope(execution, failure)
```

An implementation MUST also handle unexpected errors and uncertain external outcomes. A timeout does not prove that no side effect occurred. Retries require idempotency or explicit reconciliation. Logging MUST respect data minimization and access controls.

## 12. Discovery and compatibility

Discovery MAY use UTN, CCC representations, metric encoding and differential trees to retrieve candidate capabilities. Candidate similarity is not qualification. A second phase MUST check relevant input semantics, output guarantees, constraints, permissions, dependencies and evidence scope before production binding.

Two-Ways CCC MAY support comparison by seeking both supporting structural correspondence and disqualifying differences or counterexamples. The precise comparison method remains a research object. Where compatibility cannot be established, the system MUST return an unresolved or incompatible result rather than invent a guarantee.

An adapter MAY bridge units, schemas or protocols. The adapter and resulting composition require their own qualification where transformation can alter semantics. Interface compatibility is necessary but not sufficient for whole-flow correctness.

## 13. Composition and generation boundaries

Composition records identify which capabilities are called or coordinated. Generation records identify which capabilities produced new method artifacts or IU/FIU revisions. Resource records identify dependencies and reuse. These relations MUST remain distinguishable even when the same entities participate in all three planes.

A Mother FIU is a generating FIU relative to a generated Child FIU. Generation does not confer qualification, and parent qualification does not automatically transfer to children. An IU MAY be both a child in one relation and a mother in another. SPEC-005 and SPEC-006 define the relevant lineage and organization interfaces.

## 14. Residual and learning interface

An IU SHOULD emit structured residual records when observed outcomes differ from declared expectations or when applicability cannot be established. A residual MUST distinguish observed evidence from proposed explanation. A failure may originate in the input, local implementation, shared resource, evaluator, environment or generating method.

A learning operation MAY propose a controlled Delta to an implementation, contract, resource binding or generation mechanism. It MUST NOT overwrite an immutable qualified revision. Candidate changes require impact analysis and scoped requalification before promotion. Existing consumers remain pinned unless an authorized migration is performed.

## 15. Cross-substrate capability transfer

A capability identity MAY be preserved across computational substrates when its declared semantics remain applicable. Transfer from Python to SQL, from an LLM-assisted workflow to a symbolic method, or from an agent to an explicit FIU is not automatically equivalent. The target realization MUST be evaluated against the relevant contract and target environment.

Transfer evidence SHOULD include paired cases, boundary cases, counterexamples, uncertainty and cost. Where a target supports only a narrower scope, register a restricted binding or a distinct related capability rather than claiming full equivalence. This is a proposed MTE interface, not proof of substrate-independent intelligence.

## 16. Registry and lifecycle

A minimal registry stores capability identities, immutable contract revisions, implementations, bindings, qualification decisions and execution references. It MUST enforce referential integrity and distinguish registration from qualification. A registry MAY be implemented using local files or SQL; a distributed ledger is not required.

Lifecycle transitions SHOULD be recorded as events: draft, registered candidate, evaluated, qualified or restricted, suspended, superseded and retired. Qualification may expire or be revoked as evidence changes. Historical executions retain their original references and decisions. Retirement does not erase provenance.

## 17. Security and governance

Capability metadata and tool descriptions are untrusted inputs until validated. A runtime MUST NOT treat a contract description as authorization to override policy. Credentials MUST NOT be embedded in public contracts or evidence records. Sensitive execution data SHOULD remain in access-controlled storage with references or appropriately minimized summaries.

Federated registries MAY use signatures and issuer trust policies. Integrity signatures establish provenance or integrity, not behavioral correctness. Resource limits, cancellation, bounded recursion and human oversight SHOULD be proportional to operational risk.

## 18. MVP conformance tests

| ID | Test | Expected result |
|---|---|---|
| T01 | Register two revisions of one IU | Stable identity; distinct immutable revisions |
| T02 | Resolve mutable alias | Exact revisions pinned before invocation |
| T03 | Submit valid normalization input in sandbox | Expected output within declared tolerance |
| T04 | Submit constant or nonfinite window | Explicit rejection; no fabricated output |
| T05 | Invoke unqualified binding in production | Denied |
| T06 | Invoke with missing required permission | Denied before external effects |
| T07 | Substitute implementation without qualification | Denied or restricted to evaluation |
| T08 | Change shared dependency revision | Impact recorded; qualification reassessed as required |
| T09 | Compose two individually qualified units | Composition evaluated independently |
| T10 | Suspend a qualification | New production calls blocked for affected scope |
| T11 | Transfer capability to another substrate | Target qualification required |
| T12 | Timeout with uncertain external effect | Explicit uncertain outcome; no blind retry |

These are proposed acceptance tests, not completed test results. MVP conformance requires T01–T07 and T10 for the local profile, plus applicable effect tests. Composition, dependency and transfer tests apply when those extension capabilities are implemented.

## 19. Research evaluation and open issues

H02 proposes that common IU/FIU contracts can reduce integration cost without reducing application quality. Compare a direct integration baseline, an existing typed workflow or tool interface, and the proposed IU contract profile using the same tasks, implementations and validation budgets. Measure adapter effort, integration defects, qualification overhead, reuse frequency and full lifecycle cost. A negative result is informative: the contract may be too broad, too costly or insufficiently expressive.

Open issues include UTN governance, semantic version compatibility, probabilistic output contracts, evidence portability, distributed trust, automated adapter synthesis and learning the appropriate capability granularity. These are research questions rather than mandatory MVP features. Existing API schemas, workflow systems and agent interoperability protocols are positive baselines; this specification does not claim to replace them.

## 20. Related specifications and navigation

- [FIU-003 — Intelligence Units and Flow Intelligence Units](../papers/FIU-003-Intelligence-Units-and-Flow-Intelligence-Units.md)
- [FIU-004 — Recursive Composition and Multi-Granularity Intelligence](../papers/FIU-004-Recursive-Composition-and-Multi-Granularity-Intelligence.md)
- [SPEC-002 — FIU Structure and Flow Semantics](SPEC-002-FIU-Structure-and-Flow-Semantics.md)
- [SPEC-003 — Recursive Composition and Calling Interfaces](SPEC-003-Recursive-Composition-and-Calling-Interfaces.md)
- [SPEC-007 — Shared Resource Contracts and Dependency Management](SPEC-007-Shared-Resource-Contracts-and-Dependency-Management.md)
- [SPEC-009 — Qualification, Evidence and Residual Interfaces](SPEC-009-Qualification-Evidence-and-Residual-Interfaces.md)
- [SPEC-011 — Agent Adapters and FIU Interoperability](SPEC-011-Agent-Adapters-and-FIU-Interoperability.md)
- [SPEC-012 — Intelligence Productivity and MVP Evaluation](SPEC-012-Intelligence-Productivity-and-MVP-Evaluation.md)
- [Repository contents](../CONTENTS.md)

**Release note:** v0.1.0 establishes a proposed minimal identity and capability contract. Examples, predicates and conformance tests are illustrative and have not been executed. Related files and figure references follow the planned repository structure and require release-time link verification. Formal schemas, protocol bindings and comparative validation are future implementation work.
