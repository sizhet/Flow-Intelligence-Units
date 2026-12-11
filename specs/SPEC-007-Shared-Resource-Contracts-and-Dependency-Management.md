# SPEC-007 — Shared Resource Contracts and Dependency Management

**Research program:** Flow Intelligence Units (FIU)  
**Version:** v0.1.0  
**Status:** Proposed engineering specification; implementation and conformance testing pending  
**Track:** Shared Resource Plane and Collective Learning Leverage

## Abstract

This specification defines the contracts through which Intelligence Units (IUs) and Flow Intelligence Units (FIUs) discover, qualify, bind, consume, share, and evolve resources. It separates resource identity, ownership, access, compatibility, qualification, and actual dependency. It supports mother–child resource sharing without requiring common ownership or centralized storage. Its initial implementation targets reusable tools and intermediate computational results, while retaining interfaces for broader intelligence assets. The specification establishes the dependency foundation for delta-aware reuse, controlled proliferation, and resource organization learning.

![Shared resources and intermediate result reuse](../figures/Fig-010-Shared-Resources-and-Intermediate-Result-Reuse.png)

*Figure 10. Proposed shared-resource organization; arrows represent potential or recorded resource relationships, not automatic reuse authorization.*

## 1. Scope and normative language

MUST denotes a required condition for conformance to the proposed profile; SHOULD denotes a recommended practice with documented exceptions; MAY denotes an optional capability. These terms specify intended behavior, not verified implementation results.

This document depends on [SPEC-001](SPEC-001-IU-Identity-and-Capability-Contract.md), [SPEC-005](SPEC-005-Generational-Lineage-and-Mother-Child-Relations.md), and [SPEC-006](SPEC-006-Multi-Plane-Organization-and-Indexing.md). It defines resource contracts and dependency recording; detailed delta execution and requalification are delegated to [SPEC-008](SPEC-008-Delta-Aware-Reuse-and-Controlled-Evolution.md).

## 2. Resource identity and organization

A resource is an identifiable asset or capability available to support intelligence activity under a declared contract. The Resource Plane contains both private and shareable resources. The Shared Resource Plane (SRP) is its sharing-oriented logical subset, not necessarily a separate database.

A resource MUST have a stable identity and an immutable version reference. A mutable alias MAY resolve to a version during discovery, but execution MUST pin the resolved version. Ownership, custody, publication, and authorization MUST be represented separately. A resource MAY itself be an IU or FIU; its resource contract describes its role as a dependency rather than replacing its capability contract.

## 3. Resource categories

| Category | Examples | Primary qualification concern |
|---|---|---|
| Tool | Solver, API, parser | Behavior, permissions, side effects |
| Intermediate result | Feature matrix, partial computation | Provenance, input equivalence, freshness |
| Structural | CCC index, differential tree | Semantic coverage, index consistency |
| Method | Qualified method artifact | Applicability and evidence |
| Evidence | Test observations, counterexamples | Integrity, scope, collection protocol |
| Learning | Feedback corpus, diagnostic policy | Consent, bias, transfer scope |
| Governance | Policy, approval rule | Authority, effective version |
| Execution | Compute allocation, runtime service | Availability, isolation, limits |

Categories MAY overlap. The contract MUST identify the relevant semantics rather than infer them from a category label. MVP implementations SHOULD prioritize tools and intermediate results.

## 4. Resource contract

A contract MUST declare identity, version, type, semantic scope, input/output expectations where applicable, dependencies, access requirements, and qualification references. It MUST distinguish a known absence of dependencies from an unknown dependency set. A digest verifies content integrity but does not prove semantic correctness.

The following YAML is illustrative rather than a formal schema:

```yaml
resource_id: res:market:normalized-series
utn: Market.NormalizedSeries
version: 1.2.0
category: intermediate_result
contract_version: 0.1.0
content_digest: sha256:<computed-digest>
owner_ref: org:producer
custodian_ref: store:research
sharing_scope: family
scope:
  input_schema: market-series-v1
  normalization: zscore
  axis: y
  missing_policy: reject
  fit_window: training-only
  units: dimensionless
  freshness_policy: immutable-snapshot
provenance:
  producer_execution_ref: exec:example-001
  dependency_completeness: declared_complete
  input_snapshot_refs: [data:series@3]
  implementation_ref: impl:normalize@2
  configuration_ref: config:normalization@4
qualification_refs: [qual:normalization@1]
access_policy_ref: policy:research-family@2
lifecycle_status: active
```

The example identifiers and digest placeholder are not production credentials or validated records. A concrete implementation MUST define canonical reference syntax and validation rules.

## 5. Sharing scope and authority

Four suggested scopes are local, family, cross-family, and federated. Scope describes intended distribution, not computational granularity or permission. A local resource MAY be large; a federated resource MAY be a small scalar result.

A consumer MUST satisfy both the sharing policy and the actual authorization policy. A family relationship MUST NOT grant implicit access. Derived results MUST retain applicable licensing, privacy, confidentiality, and retention constraints. Revocation MUST block new unauthorized use; treatment of previously derived results MUST follow the governing policy and applicable obligations.

## 6. Discovery and two-phase localization

Phase 1 retrieves candidates using UTN, CCC descriptions, differential trees, metric indexes, or exact keys. Approximate retrieval MAY prioritize likely matches but MUST NOT authorize reuse.

Phase 2 verifies structural compatibility, version, context, freshness, qualification scope, and permission. Two-Ways CCC SHOULD support both evidence for applicability and explicit search for disqualifying conditions. Boolean combinations of conditions MAY express compound incompatibilities. Unknown mandatory conditions MUST produce an indeterminate or rejected decision, not a positive match.

The discovery response SHOULD expose candidate references, evidence paths, exclusions, and search completeness. Restricted resources MUST NOT leak through unauthorized search metadata.

## 7. Resource request and binding

A request MUST identify the consumer, execution or planned invocation, required semantics, constraints, and intended operation. A binding MUST pin the resource version, applicable qualification, policy decision, and validity conditions. Binding is distinct from actual consumption.

```yaml
request_id: req:example-007
consumer_ref: fiu:curve-analysis@2
execution_ref: exec:example-002
required_utn: Market.NormalizedSeries
required_scope:
  normalization: zscore
  axis: y
  fit_window: training-only
operation: read
binding:
  binding_id: bind:example-007
  resource_ref: res:market:normalized-series@1.2.0
  qualification_ref: qual:normalization@1
  authorization_decision_ref: auth:example-007
  compatibility_status: qualified
```

A binding MUST be checked again when its validity conditions change. A successful lookup or binding MUST NOT be recorded as actual resource use unless consumption occurred.

## 8. Tool resource semantics

Tool contracts MUST declare invocation schema, implementation version, expected output, failure behavior, and side-effect class. Stateful tools MUST declare relevant state and isolation requirements. Tools with external effects MUST require explicit execution authorization and appropriate idempotency or reconciliation mechanisms.

A tool's qualification does not authorize all operations. A read-only query and a database mutation require distinct permission checks even when implemented by the same tool. A cached tool result MUST NOT substitute for an external action that the task actually requires.

## 9. Intermediate-result reuse

An intermediate result MUST identify its producer, relevant input snapshots, algorithm and configuration versions, semantic context, and output integrity. Randomness, environment, numerical tolerance, and time dependence MUST be recorded when relevant to validity.

Exact reuse requires equivalence of all material dependencies under the declared contract. Approximate reuse MAY be allowed only with an explicit tolerance, qualified error bound or empirical acceptance criterion, and downstream permission. A cache hit is not a qualification decision.

For market data, fitting normalization on future observations is incompatible with a training-only contract even if dimensions and output distributions appear similar. Time boundaries and missing-data policies are material dependencies.

## 10. Dependency record

The system MUST distinguish declared, observed, and inferred dependencies. Observed dependency records MUST identify the consumer execution and the resource version actually consumed. Inferred dependencies MUST carry uncertainty and MUST NOT silently replace observed facts.

```yaml
dependency_id: dep:example-001
consumer_execution_ref: exec:example-002
consumer_version_ref: fiu:curve-analysis@2
resource_ref: res:market:normalized-series@1.2.0
binding_ref: bind:example-007
relation: USES_RESOURCE
observation_status: observed
role: input_feature_matrix
materiality: required
consumption_status: consumed
```

Dependency completeness SHOULD be assessed per execution. Missing records are not evidence of independence. For an external service whose internal dependencies cannot be inspected, the contract MUST declare that limitation.

## 11. Cross-plane dependency management

The Composition Plane identifies the calling activity; the Generational Plane identifies the origin of the consumer or producer; the Resource Plane identifies the actual resource dependency. These relationships MUST remain distinct and joinable through immutable references.

A mother–child relationship is not itself a dependency. A child MAY continue using a pinned resource after its mother changes, provided the resource remains valid and authorized. A resource change MAY affect unrelated FIUs that consume it.

Reverse indexes SHOULD support resource-to-consumer traversal, including transitive derived-result dependencies. Historical execution records MUST remain available according to retention policy even when active bindings change.

## 12. Change notification and impact analysis

A resource update MUST create a new version or an explicit status event. Existing immutable content MUST NOT be silently overwritten. Changes SHOULD declare affected fields, compatibility claims, and known dependency impact.

Impact analysis MUST distinguish confirmed affected consumers, potentially affected consumers, and consumers demonstrated unaffected. Unknown dependency completeness MUST prevent an unsupported unaffected conclusion. Affected active bindings MUST be requalified, suspended, or replaced according to policy. Historical evidence MUST retain its original version context.

## 13. Delta-aware reuse interface

A reuse decision SHOULD receive the prior result, proposed delta, dependency closure, target contract, and evidence of unaffected computation. It MUST return a decision and rationale: reuse, recompute, requalify, or indeterminate.

A delta that modifies only a downstream scoring threshold MAY leave a normalized input matrix reusable. A delta changing the fitting window generally requires recomputation or explicit proof of equivalence. Unaffected computation MUST NOT be inferred merely from common ancestry.

SPEC-008 defines controlled delta experiments, invalidation propagation, and rollback behavior in greater detail. Reverting an internal binding does not undo an external side effect.

## 14. Resource promotion and specialization

Promotion expands a resource's qualified sharing scope. A locally successful tool MUST NOT be promoted solely because it was generated by a successful mother. Promotion SHOULD require independent evidence of broader applicability, permission to distribute, and lifecycle cost assessment.

Specialization creates a variant with a narrower or different contract when local requirements justify divergence. The system MUST preserve differential lineage and relevant generation events. Specialization MUST NOT silently change the common resource for existing consumers.

A promoted resource MAY later be restricted, deprecated, or superseded. Qualification is scoped and revisable; historical evidence remains attributable to the tested version.

## 15. Lifecycle and operational safeguards

Suggested states are candidate, active, restricted, deprecated, suspended, and retired. Qualification and authorization are separate records rather than lifecycle labels. Transitions MUST record actor, reason, effective time, and affected version.

Federated resource providers MAY retain private data and expose only authorized capabilities or summaries. Consumers SHOULD use least-privilege access, bounded budgets, and explicit failure handling. Sensitive evidence MUST NOT be copied merely to improve reuse rates. Concurrent consumers MUST respect resource capacity and isolation constraints.

## 16. Reference interfaces and algorithm

| Interface | Intended function |
|---|---|
| `register_resource` | Validate and register a versioned contract |
| `discover_resources` | Retrieve authorized candidates |
| `qualify_compatibility` | Evaluate semantic fit and counterexamples |
| `bind_resource` | Pin version and authorization |
| `record_consumption` | Record actual dependency |
| `get_dependents` | Traverse reverse dependency indexes |
| `assess_reuse` | Evaluate delta-aware reuse |
| `propose_promotion` | Submit broader sharing candidate |
| `specialize_resource` | Create a versioned variant |

```text
resolve_resource(request):
    candidates = discover_authorized_candidates(request)
    for candidate in rank(candidates):
        decision = qualify_compatibility(candidate, request)
        if decision != qualified: continue
        authorization = check_current_authorization(candidate, request)
        if authorization != allowed: continue
        binding = pin_version(candidate, decision, authorization)
        return binding
    return no_admissible_resource

consume(binding, execution):
    recheck_validity_and_authorization(binding)
    result = invoke_or_read(binding)
    record_actual_consumption(binding, execution, result.status)
    return result
```

The pseudocode omits transport, transactions, and concurrency details. A production implementation MUST ensure that consumption and dependency recording are reliably reconciled, including partial failures.

## 17. Worked example: mother–child normalization family

A mother MG-FIU generates three child methods for curve comparison. A and B require the same training-only Y normalization on the same snapshot; C requires independent X-axis alignment. A and B may reuse the same qualified normalized matrix if all material dependencies match. C cannot substitute that matrix for its X-alignment result.

Suppose A changes its downstream threshold. Its normalized matrix may remain reusable. Suppose B changes its missing-value policy from rejection to imputation. The original matrix is no longer qualified for that contract. If a shared normalizer is found defective, reverse dependency queries identify all actual consumers, including unrelated FIUs. The mother is a candidate learning target only if evidence supports a generational cause.

This is a synthetic scenario, not a measured market experiment. See [EX-007](../examples/EX-007-Shared-Tool-and-Intermediate-Result-Reuse.md) and [EX-008](../examples/EX-008-Delta-Aware-Recomputation-and-Resource-Promotion.md).

## 18. Resource leverage and learning

Resource reuse SHOULD be evaluated against an independent-computation baseline at equivalent task quality. Count discovery, compatibility checks, storage, transfer, authorization, invalidation, maintenance, and requalification costs, not just avoided computation.

For illustration, if independent computation costs 12 units per task, reusable preparation costs 30 units once, and each qualified reuse costs 3 units, ten tasks cost 120 versus 60 units before other overhead. The illustrative saving is 50%; it disappears if additional overhead reaches 60 units. This is arithmetic, not empirical evidence.

Resource selection, promotion, specialization, and dependency capture policies MAY become learning objects. Controlled experiments SHOULD compare their full lifecycle costs and false-reuse rates. A higher cache-hit rate alone does not establish improved intelligence productivity.

## 19. MVP and conformance tests

The initial profile SHOULD use a relational registry, immutable resource references, a tool adapter, a deterministic intermediate-result store, and reverse dependency indexes. Federation and approximate reuse MAY be deferred.

| Test | Expected behavior |
|---|---|
| T01 Identity | Distinct versions resolve unambiguously |
| T02 Pinning | Alias changes do not alter existing bindings |
| T03 Authorization | Family membership alone cannot grant access |
| T04 Discovery | Unauthorized metadata is not exposed |
| T05 Compatibility | Same shape but different semantics is rejected |
| T06 Unknown | Missing mandatory provenance prevents reuse |
| T07 Tool effects | Read authorization does not authorize writes |
| T08 Consumption | Unused bindings do not become observed dependencies |
| T09 Failure | Partial consumption is recorded and reconciled |
| T10 Exact reuse | Matching material dependencies permit qualified reuse |
| T11 Temporal scope | Future-data leakage is rejected |
| T12 Approximation | Unqualified tolerance is rejected |
| T13 Impact | Reverse traversal finds unrelated actual consumers |
| T14 Delta | Unaffected result is reused only with supporting evidence |
| T15 Promotion | Broader scope requires new qualification and permission |
| T16 Specialization | Variant preserves original consumer bindings |
| T17 Revocation | New unauthorized access is blocked |
| T18 Audit | Historical evidence retains original resource versions |

All tests are proposed acceptance criteria and remain unexecuted. Test fixtures SHOULD include negative cases and incomplete dependency records.

## 20. Research boundaries and navigation

This specification does not establish that resource sharing always improves productivity, that lineage establishes causality, or that a single universal resource schema is optimal. It defines a minimal interoperability foundation for testing those propositions. Formal machine-readable schemas, distributed consistency protocols, and performance measurements remain open implementation work.

Related papers: [FIU-009](../papers/FIU-009-Multi-Plane-Organization-of-Intelligence-Units.md), [FIU-010](../papers/FIU-010-Shared-Resources-and-Intermediate-Result-Reuse.md), [FIU-011](../papers/FIU-011-Resource-Promotion-Specialization-and-Growth.md), and [FIU-012](../papers/FIU-012-Collective-Generational-Learning-and-Comparative-Leverage.md).

Next: [SPEC-008 — Delta-Aware Reuse and Controlled Evolution](SPEC-008-Delta-Aware-Reuse-and-Controlled-Evolution.md).

**Core principle:** Share resources through qualified contracts, record dependencies through actual use, and evolve sharing scope only when evidence and authority justify the change.

---
*Release note: v0.1.0 is a specification-first research proposal. Repository-relative links target planned assets and require release-time verification.*
