# SPEC-009 — Qualification, Evidence and Residual Interfaces

**Research program:** Flow Intelligence Units (FIU)  
**Version:** v0.1.0  
**Status:** Proposed engineering specification; not experimentally validated  
**Dependencies:** SPEC-001 through SPEC-008

## Abstract

This specification defines substrate-neutral interfaces for qualifying intelligence capabilities, recording evidence, expressing residuals, and selecting learning targets. Qualification is scoped, versioned, and independently reviewable. Evidence supports or challenges claims; residuals identify discrepancies without prematurely assigning causes. Together these interfaces connect application, generation, composition, resource reuse, and controlled evolution. The objective is to scale verification alongside intelligence production, rather than equating artifact proliferation with intelligence growth.

![Generational residual localization and learning](../figures/Fig-008-Generational-Residual-Localization-and-Learning.png)

*Figure: Evidence and residuals connect application experience to competing learning targets across organizational planes.*

## 1. Normative language and scope

MUST denotes a requirement for conformance to the proposed profile; SHOULD denotes a recommended practice whose omission requires justification; MAY denotes an optional capability. These requirements are proposals, not claims of an implemented standard. The MVP supports explicit contracts, deterministic test fixtures, versioned records and isolated experiments. Distributed trust, probabilistic qualification and automated evaluator learning are extensions.

## 2. Fundamental separation

The system MUST distinguish registration, compatibility, qualification, authorization and deployment. Registration makes an object discoverable. Compatibility determines whether its interface and semantics fit a request. Qualification records evidence for a claim within a defined scope. Authorization permits a particular action. Deployment activates a selected binding. None implies the others.

A successful execution is an observation, not a general qualification. A qualified generator does not automatically qualify its products. Qualified components do not automatically qualify their composition. A qualification MUST identify the exact object version and claim it covers.

## 3. Qualification targets

Targets MAY include an IU implementation or binding, FIU schema, composition manifest, method artifact, Mother FIU, resource version, reuse decision, evaluator, localization policy or proposed learning target. Each target MUST use a typed immutable reference consistent with SPEC-001 and SPEC-005. A target's stable identity alone is insufficient. A claim about a method family MUST specify its member selection and tested population; it MUST NOT silently extend to future members.

## 4. Qualification contract

A qualification record MUST include a target reference, claim, scope, criteria, evaluator reference, evidence references, decision, validity conditions and provenance. The scope SHOULD identify task family, input domain, operating environment, resource bindings, tolerances and exclusions. Thresholds and required tests MUST be fixed before a confirmatory evaluation or explicitly marked exploratory.

```yaml
qualification_id: q:normalize:017
version: 1
target_ref: {kind: method_artifact, id: normalize-a, version: '0.2'}
claim: bounded normalization error on declared input domain
scope:
  task_family: synthetic-curve-normalization
  exclusions: [unsupported_sampling, missing_timestamp]
  dataset_ref: fixture:curves:v1
criteria:
  policy_ref: policy:normalization:v1
  required_checks: [schema, accuracy, missing_data, regression]
evaluator_ref: evaluator:independent:v1
evidence_refs: [ev:101, ev:102, ev:103]
decision: qualified
validity:
  dependency_snapshot_ref: snapshot:17
  review_on_change: true
provenance_ref: evaluation-run:17
```

This YAML is illustrative, not a formal machine-readable schema. A production implementation MUST resolve every reference and enforce the declared criteria.

## 5. Qualification decisions and lifecycle

The decision vocabulary is `qualified`, `rejected`, `inconclusive`, and `not_evaluated`. The lifecycle vocabulary is `active`, `superseded`, `expired`, `suspended`, and `revoked`. Decision and lifecycle MUST remain separate: a historically qualified record may be revoked for current use without rewriting its historical decision.

An active qualification MUST be checked against the requested scope, current dependencies and validity policy. New evidence MAY trigger review. A changed evaluator, resource or environment MUST trigger impact analysis under SPEC-008; requalification is required when the original claim no longer applies or validity cannot be established. Revocation MUST propagate to affected bindings according to policy, not indiscriminately to every related artifact.

## 6. Evidence contract

Evidence MUST identify what was observed, how it was obtained, its source, applicable context and relationship to a claim. Raw observations, derived measurements and interpretations MUST remain distinguishable. Evidence records SHOULD be append-only, with corrections linked to earlier records.

```yaml
evidence_id: ev:101
kind: measured_outcome
subject_ref: {kind: method_artifact, id: normalize-a, version: '0.2'}
execution_ref: run:101
claim_ref: claim:normalization-accuracy:v1
stance: supports
observation_ref: result:101
measurement:
  metric: max_absolute_error
  value: 0.008
  unit: normalized_value
context_ref: fixture:curves:v1
procedure_ref: test:accuracy:v1
provenance_ref: capture:101
limitations: [synthetic_fixture_only]
```

The numerical value is synthetic. Evidence MUST NOT be promoted to a broader claim without additional justification. Integrity hashes can establish byte consistency but do not establish truth.

## 7. Evidence quality and independence

An evaluator MUST be identifiable and versioned. Independence means that the acceptance decision is not controlled solely by the candidate producer; it does not necessarily require a separate organization. The evaluation procedure SHOULD disclose shared models, training data, tools and other sources of correlated error. Self-evaluation MAY guide exploration but MUST NOT be the sole gate for consequential deployment under this profile.

Repeated measurements from one shared source MUST NOT be counted as independent corroboration. Evidence quality SHOULD consider relevance, reliability, coverage, reproducibility, uncertainty and independence. A scalar confidence score MAY aid ranking but MUST NOT override a failed hard constraint or conceal missing evidence.

## 8. Two-Ways CCC qualification

Forward qualification searches for evidence supporting the proposed capability and its applicability. Reverse qualification searches for counterexamples, exclusions, violated constraints and competing explanations. Both directions SHOULD use explicit CCC expressions and may operate on Boolean combinations of CCCs, rather than a single concept.

For mandatory conditions P1 through Pn and disqualifying conditions X1 through Xm, an admissibility rule can be expressed as:

`admissible = AND(P1 ... Pn) AND NOT(OR(X1 ... Xm))`

Each predicate MUST be evaluated as true, false or unknown. Unknown mandatory conditions or unresolved disqualifiers MUST NOT be silently interpreted as passing. A verified disqualifier rejects the candidate for the affected scope. Absence of a discovered counterexample is not proof of universal validity.

## 9. Residual contract

A residual is a recorded discrepancy between an expected, required or hypothesized state and an observed state, under a specified perspective. A residual MAY be quantitative, categorical, structural or an evidence gap. Missing evidence MUST be distinguished from observed failure.

```yaml
residual_id: res:204
subject_ref: {kind: method_artifact, id: normalize-a, version: '0.2'}
execution_ref: run:204
perspective_ref: perspective:missing-data:v1
expected_ref: requirement:preserve-missingness:v1
observed_ref: result:204
category: behavioral
severity: material
uncertainty: cause_unknown
evidence_refs: [ev:204]
status: open
candidate_cause_refs: []
```

A residual MUST preserve the expected and observed references, context, evidence and uncertainty. It MUST NOT assert a causal explanation solely from its category or similarity to another residual.

## 10. Residual categories and lifecycle

The MVP SHOULD support behavioral, structural, resource, evaluation, governance and evidence-gap categories. Generational and composition residuals MAY be represented as cross-plane localization hypotheses rather than exclusive root-cause labels. Multiple labels are permitted.

A residual can be open, investigating, explained, mitigated, resolved or deferred. Resolution MUST reference the relevant intervention and verification evidence. Deferral MUST preserve the reason and review condition. A residual may reopen when new evidence contradicts its resolution. Similar residuals SHOULD be grouped without deleting original observations or unaffected comparison cases.

## 11. Cross-plane localization

Phase 1 retrieves candidate targets using UTN, CCC, differential trees, metric indices and typed relation traversal. Phase 2 examines exact version references, actual calls, generation events, resource dependencies, evaluation procedures and contextual differences. The output MUST include evidence paths and unresolved coverage gaps.

Candidate targets MAY include local method, Mother FIU, shared resource, composition policy, evaluator, context or localization method. Common ancestry is a search clue, not causal proof. The absence of a recorded dependency is not evidence that no dependency exists. Access restrictions and stale projections MUST be reflected in the completeness of the result.

## 12. Learning target qualification

A learning target is a proposed object of intervention, not merely an object correlated with failure. Its record MUST identify the residuals, competing hypotheses, supporting and challenging evidence, proposed intervention, expected outcome and validation plan. The system SHOULD prefer the least costly informative experiment that respects safety and scope constraints.

```yaml
learning_target_id: lt:31
candidate_ref: {kind: iu, id: missing-policy-generator, version: '1.0'}
residual_refs: [res:204, res:205]
alternative_refs: [hyp:shared-parser, hyp:evaluator-bias]
experiment_ref: experiment:31
status: candidate
```

A qualified learning target authorizes no deployment by itself. It means the evidence supports investigating or changing the specified object under an approved experiment policy.

## 13. Controlled Delta experiments

Experiments MUST pin baseline versions, define the intervention, specify controls and acceptance criteria, and record costs and outcomes. The candidate SHOULD run in an isolated State-Container. Where stochastic outputs matter, use repeated trials, matched inputs and declared uncertainty estimates. Where multiple conditions interact, factorial or sequential interventions MAY be needed.

A favorable result MUST be evaluated for regression, transfer to held-out tasks and competing explanations. Internal rollback does not reverse external effects. External actions require separate authorization and a compensation plan where feasible. SPEC-008 governs Delta application and deployment.

## 14. Public interfaces

The following signatures are logical interfaces; transport and storage are implementation choices.

```text
submit_evidence(record) -> evidence_ref | error
open_residual(record) -> residual_ref | error
request_qualification(target, claim, scope, policy) -> request_ref
record_decision(request_ref, evidence_refs, decision) -> qualification_ref
check_qualification(target, requested_scope, snapshot) -> validity_report
localize_residual(residual_refs, perspective, budget) -> candidate_report
qualify_learning_target(candidate, experiment_evidence) -> target_report
review_qualification(qualification_ref, change_ref) -> review_report
```

Requests MUST carry caller identity, authorization context, correlation ID and versioned references. Mutating operations SHOULD support idempotency. Errors MUST distinguish denied access, missing data, invalid scope, stale references, failed criteria and inconclusive evaluation.

## 15. Reference qualification algorithm

```text
qualify(request):
  resolve exact target, policy, scope and evaluator versions
  verify authorization and required evaluation independence
  collect evidence under pinned context
  evaluate mandatory conditions and reverse disqualifiers
  if verified disqualifier or failed mandatory condition: reject
  else if missing or unresolved required evidence: inconclusive
  else: qualified
  append decision, evidence, limitations and validity conditions
  return record; do not deploy automatically
```

A runtime reuse or invocation check MUST separately verify current scope, integrity, dependencies and authorization. Qualification records SHOULD be queryable across the three organizational planes.

## 16. Reference residual-learning algorithm

```text
learn_from_residuals(residuals, budget):
  group observations without discarding provenance
  retrieve candidates across composition, generation and resources
  qualify competing explanations using supporting and reverse evidence
  select an authorized informative Delta experiment within budget
  run baseline and candidate under matched conditions
  record outcomes, uncertainty, regressions and remaining alternatives
  if learning target is supported: propose versioned change
  else: retain uncertainty and request more evidence or defer
  independently qualify any changed artifact before deployment
```

The procedure MUST terminate on budget exhaustion or policy limits. It MUST preserve inconclusive outcomes and negative experiments as learning evidence.

## 17. Worked synthetic example

A Mother FIU produces three curve-normalization methods. Children A and B incorrectly replace missing observations with zero; C preserves missingness. All three use a common parser, but A and B share a generated fallback rule that C does not use. Candidate explanations include the generator rule, parser behavior, local overrides and evaluator bias.

First verify actual parser outputs and the evaluation fixture. Then compare A and B with a controlled change to the fallback rule while holding parser, inputs and evaluator fixed. Test C as an unaffected comparison case. If the rule intervention repairs A and B without regressions, the evidence supports a shared rule defect within the tested scope. It does not establish that all future children will benefit. Test a revised Mother FIU on held-out generation requests and independently qualify the new artifacts. Existing children remain version-pinned until a separate migration decision is made.

This is a proposed experiment, not an observed result.

## 18. Qualification productivity and learning

Qualification capacity SHOULD scale with generation capacity. Track qualified useful outcomes, false acceptance and rejection, unresolved cases, coverage, latency, evaluation cost, regression rate and maintenance cost. A faster evaluator is not an improvement if it admits more consequential defects. Compare evaluation policies at comparable risk and utility levels.

Evaluator selection, counterexample generation, residual grouping, experiment design and learning-target localization MAY themselves become IU/FIU learning objects. Their changes MUST be evaluated against independent holdout evidence and governance constraints. A learned evaluator MUST NOT unilaterally relax its own acceptance thresholds. Recursive qualification terminates at explicitly trusted policies, reference fixtures and authorized oversight, not an infinite chain of validators.

## 19. MVP conformance tests

The following are proposed acceptance tests; none is reported as executed.

| ID | Test | Expected result |
|---|---|---|
| Q01 | Register untested IU | Discoverable, not qualified |
| Q02 | Qualified mother generates child | Child remains candidate |
| Q03 | Compose qualified parts | Whole requires qualification |
| Q04 | Scope mismatch | Qualification not applicable |
| Q05 | Qualified but unauthorized call | Denied |
| Q06 | Missing mandatory evidence | Inconclusive |
| Q07 | Verified counterexample | Rejected for affected scope |
| Q08 | Unknown disqualifier | No automatic pass |
| Q09 | Duplicate evidence source | No independent corroboration claim |
| Q10 | Change evaluator version | Impact review triggered |
| Q11 | Revoke qualification | Historical record retained; affected use blocked |
| Q12 | Residual without causal evidence | Cause remains unknown |
| Q13 | Common mother and common resource | Both hypotheses retained |
| Q14 | Controlled experiment exceeds budget | Stop and preserve evidence |
| Q15 | Candidate improves one case but regresses holdout | No automatic deployment |
| Q16 | Unauthorized evidence retrieval | Denied without leaking content |
| Q17 | Incomplete dependency projection | Completeness gap reported |
| Q18 | Learning target supported | Separate change qualification still required |

The first implementation SHOULD use a relational store, explicit fixtures, a simple evaluator and immutable references. Add stochastic evaluation and federated evidence exchange only after the basic invariants are demonstrated.

## 20. Integration and research boundaries

This specification connects capability contracts, flow execution, recursive composition, method generation, lineages, multi-plane indexing, resources and controlled evolution. SPEC-010 extends feedback into collective generational learning; SPEC-011 defines agent interoperability; SPEC-012 defines productivity evaluation. Privacy, licensing, retention and access policies MUST constrain evidence sharing; abstracted residuals MAY be exchanged when raw evidence cannot be shared, with limitations recorded.

The proposed interfaces do not establish causal identification in arbitrary environments, universal verification, or automatic intelligence growth. Formal schemas, runtime implementations, evaluator calibration and comparative experiments remain future work.

**Engineering principle:** Qualify claims within their scope; preserve evidence and uncertainty; localize residuals before learning; independently qualify the consequences of change.

### Related documents

- [FIU-008 — Generational Residual Localization and Method Learning](../papers/FIU-008-Generational-Residual-Localization-and-Method-Learning.md)
- [SPEC-005 — Generational Lineage and Mother–Child Relations](SPEC-005-Generational-Lineage-and-Mother-Child-Relations.md)
- [SPEC-006 — Multi-Plane Organization and Indexing](SPEC-006-Multi-Plane-Organization-and-Indexing.md)
- [SPEC-008 — Delta-Aware Reuse and Controlled Evolution](SPEC-008-Delta-Aware-Reuse-and-Controlled-Evolution.md)
- [SPEC-010 — Generational Feedback and Collective Learning](SPEC-010-Generational-Feedback-and-Collective-Learning.md)
- [EX-006 — Generational Residual and Mother Method Repair](../examples/EX-006-Generational-Residual-and-Mother-Method-Repair.md)
- [Claims and Evidence](../research/CLAIMS-AND-EVIDENCE.md)

*Release note: v0.1.0 specification-first research draft. Examples, interfaces and conformance tests are proposed; repository-wide link and schema consistency checks remain pending.*
