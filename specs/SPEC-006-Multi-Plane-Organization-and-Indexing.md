# SPEC-006 — Multi-Plane Organization and Indexing

**Research program:** Flow Intelligence Units (FIU)  
**Version:** v0.1.0  
**Status:** Proposed engineering specification; implementation and conformance testing pending  
**Dependencies:** SPEC-001 through SPEC-005

## Abstract

This specification defines three complementary logical organization planes for intelligence capabilities: Composition Plane (CP), Generational Plane (GP), and Resource Plane (RP). It specifies shared identity references, typed relationships, plane-specific indexes, cross-plane localization, consistency, access control, and evidence-driven evolution of organization policies. A common versioned record layer supports distinct projections without conflating composition, generation, resource dependency, or differential evolution. The proposed minimum implementation uses ordinary relational storage and bounded queries. More elaborate indexes and distributed projections are optional and must justify their lifecycle costs through comparative evaluation.

![Three-plane intelligence organization](../figures/Fig-009-Three-Plane-Intelligence-Organization.png)

*Figure 009. Three logical organization planes connected through versioned identities, evidence and qualification. The illustration represents a proposed architecture, not measured performance.*

## 1. Scope and normative language

MUST identifies a requirement for conformance to a declared profile. SHOULD identifies a recommendation whose omission requires a documented reason. MAY identifies an optional capability. These requirements belong to the proposed FIU specification, not an established external standard.

The core profile MUST support version-specific references, typed relationship records, three logical projections, authorized cross-plane queries, and explicit incomplete-result reporting. An extended profile MAY support distributed storage, learned indexes, approximate retrieval, or dynamic perspectives. Physical separation of the planes is not required.

## 2. Three-plane semantics

| Plane | Primary computational question | Principal records |
|---|---|---|
| CP — Composition Plane | How is a capability composed, coordinated and executed? | Composition manifests, flow schemas, bindings, calls, execution records |
| GP — Generational Plane | How was a capability produced and where may generational learning occur? | Generation events, artifacts, mother–child roles, feedback |
| RP — Resource Plane | What resources are required, produced, shared or reused? | Resource versions, dependency records, usage, access and reuse decisions |

The Shared Resource Plane (SRP) is the shared-resource organization within RP. Private resources MAY be represented without being shared. Differential Lineage is a cross-cutting evolution semantics, not a fourth mandatory plane. Qualification and authorization likewise apply across planes rather than being inferred from membership in one plane.

## 3. Common identity and reference layer

Every indexed object MUST have a typed stable identity and, where versioned, an immutable version reference consistent with SPEC-001 and SPEC-005. UTN is a semantic localization aid and MUST NOT substitute for identity. Historical queries MUST resolve the recorded version, not the latest version.

An index entry MUST identify its source record and source revision or event. A reference MAY resolve to a restricted object, a tombstone, or an unavailable remote record. These cases MUST be distinguished from a confirmed absence, subject to disclosure policy. Identifiers alone confer neither permission nor qualification.

## 4. Authoritative records and typed relationships

The authoritative record layer MUST preserve the semantics defined by SPEC-005. COMPOSES and CALLS support CP; GENERATES and FEEDBACK_TO support GP; USES_RESOURCE supports RP. DERIVES_FROM, REALIZES and QUALIFIES connect relevant objects across planes. A single record MAY support several projections, but its original meaning MUST remain unchanged.

Additional resource relations such as PRODUCES_RESOURCE and REUSES_RESOURCE MAY be introduced as explicit extension types with documented direction, endpoints and evidence requirements. They MUST NOT be inferred merely from resource similarity or common ancestry.

A planned dependency, observed dependency and inferred dependency MUST be distinguishable. Only observed or otherwise qualified dependencies may support a claim about actual execution. A composition cycle in a recursive schema is not equivalent to a cycle in historical derivation. Historical generation and differential derivation MUST remain acyclic as specified in SPEC-005.

## 5. Composition Plane contract

CP MUST distinguish declared composition from observed invocation. Its minimum indexes support parent-to-component and component-to-parent retrieval, schema-to-binding retrieval, and execution-to-call retrieval. Node and transition identifiers MUST be scoped to their flow schema version.

The projection SHOULD preserve call roles, data and control dependencies, granularity, and qualification scope. A nested FIU MAY be treated as an atomic capability for invocation while its internal structure remains accessible for authorized diagnosis. Recursive expansion MUST have a depth or work budget and a visited-state policy. A runtime call does not establish a generational relationship.

## 6. Generational Plane contract

GP MUST index generation events by generator version and output version, and preserve multi-source generation without selecting an arbitrary unique mother. It SHOULD support ancestor, descendant, sibling-candidate and feedback queries. Sibling candidates are objects sharing a recorded generator or generation event; this relationship does not establish equivalent behavior.

Differential histories MUST remain separately queryable. A new mother version does not retroactively alter the origin of existing children. Feedback routing MUST preserve the distinction between a proposed learning target and a qualified causal explanation.

## 7. Resource Plane contract

RP MUST distinguish resource identity, resource version, dependency scope and actual use. Minimum resource categories are tools and intermediate results. The extended profile MAY include structural, method, evidence, learning, governance and execution resources, following FIU-010 and FIU-011.

Indexes SHOULD support resource-to-consumer and consumer-to-resource traversal, compatibility lookup, dependency invalidation and scope-aware discovery. Family membership MAY prioritize a search but MUST NOT establish reuse eligibility. Reuse requires compatibility, validity, authorization and applicable qualification under SPEC-007 and SPEC-008.

## 8. Projection and index manifest

Each projection MUST declare its source, supported relation types, version policy, visibility policy and freshness semantics. The following YAML is illustrative, not a formal machine-readable schema.

```yaml
schema_version: '0.1.0'
projection_id: projection:gp:core
projection_version: '0.1.0'
plane: GP
source_ref: records:local:events
relation_types: [GENERATES, FEEDBACK_TO]
index_keys:
  - [generator_id, generator_version]
  - [output_id, output_version]
version_policy: exact
visibility_policy_ref: policy:tenant:read:v1
consistency: snapshot
source_watermark: 420
status: ready
```

The watermark identifies a source-specific committed position, not a universal clock. A federated query MUST preserve a vector of source positions when no common snapshot exists. Rebuilding a projection MUST NOT modify authoritative history.

## 9. Minimum physical storage profile

A relational implementation MAY use the following logical tables. Names are illustrative and do not prescribe a database product.

| Table | Purpose | Suggested index |
|---|---|---|
| object_versions | Typed immutable object revisions | (type, id, version) unique |
| relation_records | Typed, evidenced edges | (type, source_ref); (type, target_ref) |
| generation_events | Generator, inputs and outputs | generator_ref; event_id |
| differential_events | Base and derived versions | base_ref; derived_ref |
| execution_calls | Observed invocation | execution_id; callee_ref |
| resource_dependencies | Declared and observed use | resource_ref; consumer_ref |
| qualification_records | Scoped evidence and validity | subject_ref; scope_key |
| projection_checkpoints | Materialization progress | projection_id; source_id |

Multi-output events SHOULD use normalized participant records or equivalent lossless structures. Foreign keys or equivalent validation MUST prevent silent reference corruption. Restricted or remote references MAY use explicitly typed placeholders. Indexes SHOULD be selected against observed query workloads rather than created indiscriminately.

## 10. Semantic indexing and Two-Phase Localization

Phase 1 retrieves plausible candidates through UTN, CCC encoding, exact keys, differential-tree neighborhoods, or metric similarity. Phase 2 evaluates structural compatibility, actual relation evidence, version, scope and qualification. Approximate retrieval MUST report its limitations and MUST NOT be represented as exhaustive.

Two-Ways CCC MAY support both positive matching and counterexample-driven exclusion. A similarity score is not a probability of causation or a qualification decision. Hard constraints MUST be enforced independently of ranking. When candidate coverage is inadequate, the system SHOULD expand the search or report uncertainty rather than silently select an unsupported target.

## 11. Cross-plane query contract

A query MUST specify a seed, perspective, allowed relation types, version or snapshot policy, authorization context, and traversal budget. Results MUST identify their evidence paths, completeness status and relevant source watermarks.

```yaml
query_id: query:residual:0042
seed_ref: execution:market:0042
perspective: residual_localization
planes: [CP, GP, RP]
relation_types: [CALLS, GENERATES, USES_RESOURCE, DERIVES_FROM]
version_policy: recorded
limits:
  max_depth: 4
  max_edges: 500
  timeout_ms: 2000
authorization_context_ref: auth:diagnostic:0042
```

A response SHOULD contain `candidate_refs`, `evidence_path_refs`, `source_watermarks`, `completeness`, `termination_reason`, and `unresolved_refs` where disclosure is permitted. Completeness values distinguish complete within declared scope, partial, stale, denied and failed results. A complete bounded query is not a claim of global completeness.

## 12. Reference cross-plane localization algorithm

```text
localize(seed, perspective, policy, budget):
    authorize query and establish source snapshots
    frontier = permitted exact and semantic seed candidates
    while frontier not empty and budget remains:
        select next candidate using perspective policy
        retrieve allowed typed neighbors from relevant planes
        verify source records, versions and visibility
        record evidence paths and unresolved references
        expand unvisited admissible states within budget
    qualify candidate relevance and test exclusion conditions
    return candidates, evidence paths, completeness, watermarks
```

Traversal state SHOULD include object version, relation direction and relevant perspective state, not only object identity. Budget exhaustion MUST produce an explicit partial result. The algorithm proposes localization candidates; it does not establish causal responsibility. SPEC-009 and SPEC-010 govern evidence qualification and learning decisions.

## 13. Consistency and projection maintenance

Authoritative event commits MUST be atomic within the declared local transaction boundary. Materialized indexes MAY be asynchronous. A projection MUST expose its freshness or checkpoint status and MUST NOT silently claim current coverage when behind its source.

Updates SHOULD be idempotent using event identifiers and projection versions. Rebuilds SHOULD support reconciliation against authoritative records. A failed projection update MUST NOT erase committed history. Decisions requiring current qualification, resource validity or authorization MUST check the authoritative state or a sufficiently fresh validated snapshot; otherwise they MUST abstain or defer.

## 14. Delta-aware cross-plane impact analysis

A differential event MAY affect composition bindings, generated artifacts, resource dependencies, or qualification scope. Impact analysis MUST start from the changed version and declared change footprint, then traverse actual relevant dependency edges. It SHOULD distinguish directly affected, potentially affected, unaffected within known evidence, and unresolved objects.

An index hit alone MUST NOT trigger automatic deployment, deletion or invalidation of unrelated children. Unaffected results MAY be reused only under SPEC-008. Unknown dependencies MUST be handled conservatively. A rollback changes an active binding or creates a compensating event; it MUST NOT rewrite historical lineage or imply reversal of external effects.

## 15. Authorization and federated organization

Every traversal MUST enforce access policy at the source and at result disclosure. Cross-plane joins MUST NOT expose restricted identities, counts or relationships through unauthorized inference. Authorization context MUST be propagated without granting additional privileges.

Federated implementations MAY exchange scoped manifests, qualified evidence summaries and versioned references instead of raw records. They MUST distinguish remote unavailability from verified absence. Resource sharing is voluntary and scope-bound; a common mother or common UTN does not imply shared ownership or access.

## 16. Organization policy as a learning object

Index selection, perspective choice, traversal order, candidate granularity and stopping criteria MAY be encapsulated as IU/FIU capabilities. A policy version MUST be independently identifiable and its evaluation workload recorded. Learning MAY propose a new policy but MUST NOT change historical facts, weaken access controls or bypass qualification.

A proposed policy SHOULD be compared with exact lookup and fixed traversal baselines on held-out workloads. Metrics include candidate recall, false exclusions, query latency, evidence completeness, storage overhead, update cost and downstream task utility. A faster index with materially worse coverage is not automatically an improvement. Promotion requires a scoped qualification decision and rollback path.

## 17. Worked example: market normalization family

Consider three generated normalization methods A, B and C. A and B exhibit similar missing-value residuals, while C has no observed failure on its evaluated tasks. CP identifies the actual normalization and evaluation calls. GP identifies the recorded mother version and differential histories. RP identifies a shared preprocessing resource used by A and B but not C.

The shared resource is a plausible competing explanation, not a proven cause. A controlled experiment replaces only that resource with a qualified alternative while holding the evaluator, task data and method versions fixed. A separate experiment changes the mother policy and regenerates candidate children. Held-out cases and counterexamples distinguish the effects. The system records both generation and differential events where applicable.

This is a synthetic engineering scenario. No experimental outcome is asserted. The same query pattern can support calling-path diagnosis, method generation and trajectory-channel selection while retaining domain-specific evidence semantics.

## 18. Bottom-Up MVP and evaluation

M0: implement exact typed references and relational indexes. M1: materialize CP, GP and RP views and compare them with authoritative records. M2: implement bounded cross-plane localization with explicit evidence paths. M3: add Delta impact analysis and authorized resource discovery. M4: compare semantic candidate retrieval and learned perspective policies against fixed baselines.

Use identical underlying records, tasks, permissions and evaluators when comparing a conventional unified record query with plane-specific indexes and coordinated cross-plane localization. Include index construction, maintenance, storage, query and qualification costs. Report accuracy and coverage separately from speed. No performance advantage is presumed.

## 19. Proposed conformance tests

| ID | Test | Expected behavior |
|---|---|---|
| T01 | Same UTN, distinct identities | No identity collapse |
| T02 | Historical version lookup | Exact recorded version |
| T03 | Caller is not generator | No inferred mother relation |
| T04 | Multi-source generation | All authorized origins retained |
| T05 | Differential update | Prior history preserved |
| T06 | Planned versus observed dependency | Distinct evidence status |
| T07 | Unrelated units share resource | Discovery without inferred kinship |
| T08 | Same-family incompatible resource | Reuse denied |
| T09 | Recursive composition | Bounded traversal |
| T10 | Stale projection | Freshness disclosed |
| T11 | Duplicate event delivery | Idempotent projection |
| T12 | Projection rebuild | Equivalent authorized results at same snapshot |
| T13 | Traversal budget exhausted | Explicit partial response |
| T14 | Restricted cross-plane edge | No unauthorized disclosure |
| T15 | Remote source unavailable | Unknown, not absent |
| T16 | Shared residual across children | Competing explanations retained |
| T17 | Resource Delta with unknown dependency | Conservative impact classification |
| T18 | Learned index loses required recall | Promotion rejected or scope restricted |

These are proposed acceptance tests; they have not been executed.

## 20. Integration and release boundary

This specification establishes logical organization and query contracts, not a mandatory graph engine, universal index, or complete distributed runtime. Resource compatibility and dependency contracts are elaborated in SPEC-007; Delta-aware reuse in SPEC-008; evidence and residual interfaces in SPEC-009; collective feedback in SPEC-010; productivity evaluation in SPEC-012.

Related papers: [FIU-007](../papers/FIU-007-Differential-and-Generational-Lineages.md), [FIU-008](../papers/FIU-008-Generational-Residual-Localization-and-Method-Learning.md), [FIU-009](../papers/FIU-009-Multi-Plane-Organization-of-Intelligence-Units.md), [FIU-010](../papers/FIU-010-Shared-Resources-and-Intermediate-Result-Reuse.md), and [FIU-011](../papers/FIU-011-Resource-Promotion-Specialization-and-Growth.md).

Previous: [SPEC-005](SPEC-005-Generational-Lineage-and-Mother-Child-Relations.md). Next: [SPEC-007](SPEC-007-Shared-Resource-Contracts-and-Dependency-Management.md).

**Engineering principle:** Organize composition for execution, generation for production, and resources for reuse. Connect the planes through qualified evidence, and learn the organization only where comparative results justify change.

**Release note:** v0.1.0 is a specification-first research proposal. YAML, tables and pseudocode are illustrative contracts. Formal schemas, implementation, conformance testing and repository-wide link validation remain pending.
