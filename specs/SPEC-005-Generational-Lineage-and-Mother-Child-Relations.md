# SPEC-005 — Generational Lineage and Mother–Child Relations

**Research program:** Flow Intelligence Units (FIU)  
**Version:** v0.1.0  
**Status:** Proposed engineering specification; implementation and conformance testing pending  
**Dependencies:** SPEC-001 through SPEC-004

## Abstract

This specification defines the identity, event, provenance, query, and feedback interfaces needed to organize Mother–Child FIU relations and differential evolution. It distinguishes the production of a capability from the modification of an existing capability and from its composition or invocation. A versioned event graph provides the authoritative historical record; generational and differential lineages are task-oriented projections of that record. The specification supports multi-source generation, controlled proliferation, scoped qualification, shared-resource dependency localization, and backward method learning without assuming that provenance establishes causation. It is transport-neutral and designed for incremental implementation.

![Mother–Child FIU and recursive generation](../figures/Fig-006-Mother-Child-FIU-and-Recursive-Generation.png)

*Figure 006. Generating and generated FIUs are relative roles, not fixed intelligence ranks.*

![Differential and generational lineages](../figures/Fig-007-Differential-and-Generational-Lineages.png)

*Figure 007. Differential and generational relations provide complementary views of capability history.*

## 1. Scope and normative language

MUST denotes a required condition for conformance to the relevant implementation profile. SHOULD denotes a recommended condition whose omission requires a documented reason. MAY denotes an optional capability. These terms specify the proposed FIU interfaces, not an established external standard.

The minimum profile covers versioned generation events, differential events, lineage queries, qualification references, and feedback routing. Multi-source generation and distributed provenance are extension profiles. Implementations MUST identify the profile they support. No particular database, programming language, or computational substrate is required.

## 2. Fundamental entities

An IU is an identifiable, callable, composable, and evaluable unit of intelligence capability. An FIU realizes such capability through the organization, coordination, generation, execution, or evolution of a flow of interacting intelligence activities.

A Mother FIU is a generating FIU relative to a specified generation event. A Child FIU is a generated FIU relative to that event. A child MAY become a mother in another event. These roles MUST NOT imply superior intelligence, ownership, execution authority, or automatic qualification.

A method artifact is a versioned representation of a method that may be bound to an implementation. An artifact is not necessarily an executable FIU. The generated artifact MUST be distinguished from any IU/FIU subsequently realized from it. A realization or binding reference MUST connect them when applicable.

## 3. Identity and immutable references

Every lineage participant MUST be referenced by a typed, version-specific identity consistent with SPEC-001 and SPEC-004. A stable identifier denotes the continuing identity; a version identifies an immutable revision. UTN supports semantic organization but MUST NOT be the sole identity key.

References SHOULD include a content digest where reproducible serialization is available. An event MUST NOT silently resolve a historical reference to the latest version. Unknown or unavailable origins MUST be represented explicitly rather than fabricated.

An implementation MUST distinguish capability, artifact, implementation, binding, execution, qualification, resource, and event identifiers. Their lifecycles are related but not interchangeable.

## 4. Typed relationships

| Relationship | Meaning | Required historical basis |
|---|---|---|
| GENERATES | A generating capability produces a candidate output | Generation event |
| DERIVES_FROM | A revision or variant is derived from a base | Differential event |
| COMPOSES | A capability incorporates another capability | Composition manifest |
| CALLS | An execution invokes another capability | Execution record |
| USES_RESOURCE | An activity consumes or depends on a resource | Dependency or execution record |
| REALIZES | An implementation or capability realizes an artifact | Binding or realization record |
| QUALIFIES | An evaluation supports a scoped capability claim | Qualification record |
| FEEDBACK_TO | Evidence is routed toward a learning target | Feedback record |

A relation MUST have an explicit type. A caller is not necessarily a mother; a called unit is not necessarily a child. A resource provider is not automatically a generator. The same pair of entities MAY participate in multiple independently evidenced relationships.

## 5. Generation event contract

A generation event MUST identify the generating capability version, the request or task framing, the actual candidate outputs, the generation execution, and the applicable constraints. It SHOULD record source artifacts, resource dependencies, and evaluation references. The event describes what was produced, not whether the product is qualified.

The following YAML is illustrative rather than a formal schema:

```yaml
schema_version: '0.1.0'
event_id: gen:normalization:0042
event_type: GENERATION
recorded_at: '2026-12-10T18:00:00Z'
generator_refs:
  - kind: FIU
    id: fiu:normalization-generator
    version: '1.2.0'
request_ref: request:0042
execution_ref: execution:0042
source_refs:
  - kind: METHOD_ARTIFACT
    id: method:robust-scaling-template
    version: '1.0.0'
resource_refs:
  - kind: RESOURCE
    id: resource:statistics-library
    version: '2.1.0'
outputs:
  - kind: METHOD_ARTIFACT
    id: method:window-normalization-a
    version: '0.1.0'
    initial_status: CANDIDATE
constraint_ref: constraints:normalization:3
outcome: PRODUCED
```

Failed, aborted, and partially successful generation attempts SHOULD also be recorded. An attempt that produces no artifact MUST NOT create a fictitious child. Retried submissions MUST be idempotent at the event-recording boundary.

## 6. Differential event contract

A differential event records a transformation of an existing artifact or capability into a new revision or variant. It MUST specify the base version, output version, Delta reference, and transformation execution or accountable actor. It SHOULD identify the intended change, affected dependencies, and requalification requirements.

```yaml
schema_version: '0.1.0'
event_id: delta:normalization:0091
event_type: DIFFERENTIAL
base_refs:
  - kind: METHOD_ARTIFACT
    id: method:window-normalization-a
    version: '0.1.0'
output_ref:
  kind: METHOD_ARTIFACT
  id: method:window-normalization-a
  version: '0.2.0'
delta_ref: cde:missing-value-policy:0091
execution_ref: execution:0091
reason_ref: residual:missing-observation:001
requalification_status: REQUIRED
```

If a Mother FIU generates a patch that transforms an existing child, the implementation MUST preserve both the generation event and the differential event, linked by the actual execution or output reference. Neither relation substitutes for the other.

## 7. Authoritative graph and lineage projections

The historical derivation graph MUST use immutable version references and event identities. Generation and differential derivation edges MUST NOT introduce a cycle among historical versions. Feedback, recursive runtime calls, and resource dependency views are separate relation classes and MAY contain cycles subject to their own semantics.

A generational lineage projects generating capabilities, generation events, and produced artifacts or capabilities. A differential lineage projects base versions, Delta events, and derived versions. Both MAY be displayed as trees when the selected perspective admits a tree. Multi-parent cases require a graph or explicit cross-links; a tree projection MUST NOT conceal additional recorded parents.

The graph is a logical model. A relational database with indexed event and participant tables is sufficient for the MVP. A graph database is optional.

## 8. Multi-source generation and recursive production

An event MAY identify multiple generating capabilities. Their roles SHOULD distinguish joint generation, proposal, orchestration, and supporting computation. Mere tool use MUST NOT be interpreted as joint motherhood.

A child that later generates another capability is a mother in the later event. Recursive production MUST be subject to explicit depth, cost, output-count, and authorization limits. A generation request MUST NOT grant its outputs permission to generate further outputs automatically.

A method with a human-authored or unknown origin remains a legitimate intelligence asset. Explicit Mother FIU provenance is not a prerequisite for registration or qualification.

## 9. Qualification and deployment separation

Generation creates a candidate, not a qualified product. Registration, compatibility, qualification, and authorization MUST remain distinct decisions. The qualification of a mother MUST NOT automatically qualify its children. Likewise, evidence supporting one child MUST NOT automatically qualify siblings.

Qualification records MUST identify the evaluated version, applicability scope, evaluator version, evidence, and decision. A deployed binding MUST pin the qualified artifact and implementation versions. Updating a mother MUST NOT silently replace existing children or their deployed bindings.

An impact assessment MAY identify children requiring requalification when a shared dependency or newly discovered defect affects their claims. Historical origin alone is insufficient to establish such an impact.

## 10. Shared resources and dependency semantics

Generational kinship provides a useful search perspective for shared tools, intermediate results, templates, and evidence. It does not establish reuse compatibility. Actual dependencies MUST be recorded separately from lineage relations.

A resource reuse decision MUST check applicable contracts, versions, context, permissions, and invalidation conditions under SPEC-007 and SPEC-008. A resource change SHOULD trigger impact localization over actual dependency references rather than indiscriminate invalidation of an entire family.

The Composition Plane, Generational Plane, and Resource Plane are complementary logical views. Differential evolution cuts across all three. Their linkage MUST preserve version-specific identity.

## 11. Generational feedback contract

Application evidence SHOULD be routed to relevant learning targets using the following illustrative envelope:

```yaml
feedback_id: feedback:0081
execution_ref: execution:application:0081
artifact_ref:
  kind: METHOD_ARTIFACT
  id: method:window-normalization-a
  version: '0.2.0'
evidence_refs: [evidence:0081]
residual_refs: [residual:missing-observation:001]
lineage_event_refs: [gen:normalization:0042, delta:normalization:0091]
candidate_targets:
  - target_ref: fiu:normalization-generator@1.2.0
    hypothesis: shared_generation_policy
  - target_ref: resource:statistics-library@2.1.0
    hypothesis: shared_resource_behavior
  - target_ref: method:window-normalization-a@0.2.0
    hypothesis: local_method_defect
causal_status: UNRESOLVED
```

Feedback is a proposal for investigation, not a command to mutate a mother. Access to raw evidence MUST be governed by the originating party's authorization and privacy constraints. Abstracted residuals MAY be shared when sufficient for the investigation.

## 12. Generational residual localization

The system SHOULD first localize relevant child executions and group comparable residuals using CCC and differential organization. It SHOULD then traverse generational and resource perspectives to identify competing explanations.

Two-Ways CCC qualification SHOULD seek both supporting and disconfirming evidence. Candidate explanations MAY be Boolean combinations of conditions rather than single objects. Shared failures can arise from the generator, a resource, an evaluator, the environment, task selection, integration, or multiple interacting causes.

A lineage association MUST NOT be reported as a demonstrated causal mechanism. If evidence is insufficient, the system MUST retain an unresolved status. Controlled Delta experiments SHOULD isolate proposed changes where feasible.

## 13. Reference localization procedure

```text
localize_learning_targets(residual_set, budget):
    observations = retrieve_comparable_executions(residual_set)
    candidates = union(
        local_method_versions(observations),
        generation_ancestors(observations),
        actual_resource_dependencies(observations),
        evaluator_and_context_refs(observations))
    hypotheses = construct_competing_explanations(candidates)
    for hypothesis in prioritize(hypotheses):
        if budget.exhausted(): break
        evidence = seek_support_and_counterexamples(hypothesis)
        record_assessment(hypothesis, evidence)
    return ranked_hypotheses_with_uncertainty()
```

The procedure MUST preserve unresolved alternatives and MUST NOT deploy changes. An authorized experiment coordinator MAY subsequently create a CDE experiment. The ranking method itself MAY become a learning object if its decisions repeatedly fail.

## 14. Controlled evolution and rollback

A proposed mother modification MUST create a new version and preserve the previous version. Its qualification SHOULD compare generated children on held-out tasks, including previously successful cases. New outputs MUST undergo their own qualification before deployment.

Rollback of an active binding means selecting a previously authorized compatible version; it MUST NOT delete historical events. Rollback of an artifact does not undo external side effects. Compensation for external effects requires explicit application-specific procedures.

Concurrent branches MAY coexist. Merging them MUST record all relevant bases and a new output version, together with conflict resolution and qualification evidence.

## 15. Query interfaces

The minimum logical query interface SHOULD support:

| Operation | Result |
|---|---|
| `get_generation(event_id)` | Version-pinned generation record |
| `get_origins(ref)` | Recorded origins and unknown-origin status |
| `get_children(generator_ref, scope)` | Direct generated outputs and event references |
| `get_ancestors(ref, relation_types, depth)` | Bounded typed ancestry |
| `get_differential_history(ref)` | Base versions, Delta events, branches |
| `get_dependents(resource_ref)` | Recorded actual dependents |
| `get_feedback(ref, scope)` | Authorized evidence and residual references |
| `compare_lineages(ref_a, ref_b)` | Shared and distinct recorded ancestry |

Queries MUST distinguish direct from transitive relations and disclose depth limits, filtering, and incomplete provenance. Results SHOULD be reproducible against a specified graph snapshot. Distributed queries MAY return partial results with explicit coverage metadata.

## 16. Worked example: normalization method family

A Mother FIU generates three candidate normalization methods for distinct market-curve contexts. Two qualified children later exhibit failures when observations are missing. The third child does not fail, but it uses a different statistics resource version and encounters fewer missing observations.

The generational view identifies a shared generator. The resource view identifies the common library used by the failing children. The differential view reveals a local patch applied to one child. None alone proves causation.

A controlled experiment can hold task data and evaluator fixed while changing the library version, then compare a generator-policy Delta under the same evaluation protocol. A local patch may be sufficient for one child, while a generator change may benefit future children. Existing deployed children remain pinned until a separate migration decision is made.

This example is synthetic and demonstrates the interface, not measured performance or investment utility.

## 17. Collective learning and controlled proliferation

A family of children can provide distributed application evidence for learning a common generation method. The proposed leverage arises when the cost of diagnosing and improving a shared mechanism is lower than repeatedly repairing individual children, subject to equivalent or improved utility and risk.

A generation system MUST enforce candidate budgets, independent qualification, and deployment authorization. Shared defects can propagate as readily as shared improvements. The system SHOULD measure rejected candidates, maintenance costs, correlated failures, and requalification costs, not merely the number of generated assets.

Federated participants MAY retain local evidence and exchange scoped residual summaries. A receiving participant MUST NOT infer ownership or authority from provenance links.

## 18. MVP implementation profile

Start with one generator, three child artifacts, one shared resource, two differential revisions, and an independent evaluator. Store typed entities, immutable events, participant roles, dependency records, qualification records, and feedback envelopes. Index by stable identity, version, event type, generator, output, and resource.

The first implementation SHOULD support direct and bounded transitive queries, one controlled generator Delta, and explicit binding rollback. Compare ordinary version history and execution logs with the coupled lineage view while holding available evidence and task budget constant. Measure localization accuracy, investigation cost, and false attribution. Multi-source generation, federation, and automated learning-target selection can follow after the basic record semantics are stable.

## 19. Proposed conformance tests

| ID | Test | Expected result |
|---|---|---|
| T01 | Register a generation event | Exact generator and output versions retained |
| T02 | Retry identical event | No duplicate historical event |
| T03 | Record failed generation | No fictitious child created |
| T04 | Query unknown origin | Explicit unknown status |
| T05 | Generate a patch | Both generation and differential events retained |
| T06 | Record multi-source output | All actual generating roles preserved |
| T07 | Insert historical derivation cycle | Rejected |
| T08 | Record recursive runtime call | Not mistaken for derivation cycle |
| T09 | Update mother version | Existing child bindings unchanged |
| T10 | Deploy unqualified child | Rejected under qualification-required policy |
| T11 | Change shared resource | Actual dependency impact identified |
| T12 | Route common residual | Multiple competing targets retained |
| T13 | Query bounded ancestry | Truncation explicitly reported |
| T14 | Roll back binding | History retained; no implied external undo |
| T15 | Request unauthorized evidence | Access denied or authorized summary returned |
| T16 | Exceed generation budget | Further generation blocked |

These tests are proposed acceptance criteria; no execution results are claimed.

## 20. Integration and research boundaries

This specification establishes provenance and feedback semantics, not a complete causal inference engine, distributed consensus protocol, or production runtime. YAML examples are illustrative; formal schemas and field-level compatibility checks remain implementation work. The comparative leverage of generational learning remains a testable hypothesis.

**Related papers:** [FIU-006](../papers/FIU-006-Mother-Child-FIU-and-Recursive-Generation.md), [FIU-007](../papers/FIU-007-Differential-and-Generational-Lineages.md), [FIU-008](../papers/FIU-008-Generational-Residual-Localization-and-Method-Learning.md).

**Related specifications:** [SPEC-004](SPEC-004-Method-Generation-and-Application-Interfaces.md), [SPEC-006](SPEC-006-Multi-Plane-Organization-and-Indexing.md), [SPEC-007](SPEC-007-Shared-Resource-Contracts-and-Dependency-Management.md), [SPEC-008](SPEC-008-Delta-Aware-Reuse-and-Controlled-Evolution.md), [SPEC-009](SPEC-009-Qualification-Evidence-and-Residual-Interfaces.md), [SPEC-010](SPEC-010-Generational-Feedback-and-Collective-Learning.md).

**Examples:** [EX-005](../examples/EX-005-Mother-FIU-and-Child-Method-Family.md), [EX-006](../examples/EX-006-Generational-Residual-and-Mother-Method-Repair.md).

> Preserve how intelligence is generated and how it evolves as distinct, connected histories. Use lineage to localize learning opportunities, and use qualified evidence to decide what should actually change.

---

*FIU v0.1.0 — Specification-first research release. Proposed interfaces and experiments are open to independent validation and collective learning relay.*
