# FIU-011 — Resource Promotion, Specialization, and Growth

**Flow Intelligence Units (FIU)**  
*From Comparative Flow Structures to Industrialized, Integrated, and Growing Intelligence Production*

**Track III — Collective Learning Leverage**  
Version: v0.1.0 | Research paper | 2026-12-10  
Evidence status: Proposed architecture and testable research hypotheses; no experimental results are claimed.

![Resource promotion, specialization, and delta-aware evolution](../figures/Fig-011-Delta-Aware-Reuse-and-Resource-Evolution.png)

*Figure 11. Proposed bidirectional resource growth: local discoveries may be promoted to qualified shared resources, while shared resources may be specialized through controlled deltas. Qualification and dependency analysis govern both directions.*

## Abstract

The efficiency of a Mother–Child FIU architecture depends not only on the quality of its generation methods but also on the organization of the resources used to generate, execute, and qualify its products. A static shared library captures only part of this opportunity. Resources discovered in individual Child FIUs may become useful across a method family, while resources initially designed for broad reuse may require specialization as application conditions diverge. This paper proposes Resource Promotion and Resource Specialization as complementary mechanisms of growing resource intelligence. It introduces scope-aware qualification, reversible resource evolution, dependency-sensitive reuse, and learning of sharing policies. The objective is not maximal sharing but qualified sharing at a granularity that yields measurable comparative advantage. The architecture connects the Composition, Generational, and Resource Planes with differential evolution, residual localization, and collective learning. A lightweight MVP and controlled comparative experiments are proposed to investigate whether resource organization can become a persistent learning object and contribute to industrialized intelligence production.

**Keywords:** Intelligence Unit; Flow Intelligence Unit; Mother–Child FIU; Resource Promotion; Resource Specialization; Shared Resource Plane; CDE; Differential Trees; Collective Learning; Intelligence Productivity.

## 1. From resource reuse to resource growth

[FIU-010](FIU-010-Shared-Resources-and-Intermediate-Result-Reuse.md) treats tools, methods, intermediate results, evidence, and generation capabilities as reusable resources. This paper asks a further question: who learns which resources should be shared, at what granularity, and under which conditions?

A library designed before deployment cannot anticipate every useful abstraction. Child FIUs encounter new data distributions, constraints, failure modes, and execution environments. Their local adaptations may reveal reusable capabilities that the original Mother FIU did not anticipate. Conversely, an initially successful shared resource may become inadequate as its consumers diversify.

The proposed architecture therefore treats resource organization as a changing product of experience rather than a permanent administrative arrangement. The central research principle is:

> Promote what has qualified broader utility; specialize what has qualified local necessity; learn the organization that determines when either action is worthwhile.

Growth means improvement in qualified utility, coverage, or efficiency, not merely an increase in the number of stored resources.

## 2. Resource promotion

Resource Promotion is the controlled expansion of the eligible reuse scope of a resource after evidence supports its utility and compatibility beyond its original context.

A Child FIU may discover a useful preprocessing operation, partial solution, validation fixture, or method fragment. Promotion makes that asset discoverable and eligible for use by additional FIUs. It does not automatically make the asset mandatory or transfer ownership to a Mother FIU.

A promotion may require no change to the resource content, only a new qualified scope and publication record. Alternatively, it may require abstraction, parameterization, documentation, or removal of context-specific assumptions. In the latter case, the generalized resource is a new version or derivative, requiring its own qualification.

Promotion is distinct from copying, caching, and method generation. Copying changes location; caching changes access cost; promotion changes the qualified sharing scope. A generation event may create a new resource, but its creation does not establish broader applicability.

## 3. Resource specialization

Resource Specialization is the controlled construction or selection of a resource variant for a narrower context whose requirements are not adequately satisfied by the current shared resource.

A specialization may adjust a parameter, substitute an algorithm, change a representation, introduce a domain constraint, or create a distinct implementation. Its purpose is to preserve or improve task-specific utility without unnecessarily destabilizing other consumers.

Not every difference warrants a fork. A qualified parameter binding may be sufficient. A new variant becomes appropriate when the required semantics, evidence, performance, or governance constraints cannot be represented safely by the existing contract.

Specialization is not failure of unification. It is a mechanism for retaining professional and contextual advantages within an open common architecture. A specialized resource may later be promoted to a different family if new evidence supports broader use.

## 4. Scope and granularity are independent dimensions

A resource has both a structural granularity and an eligible sharing scope. A fine-grained normalization function may be globally reusable; a large domain-specific FIU may be useful only within one project.

| Scope | Typical consumers | Qualification emphasis |
|---|---|---|
| Local | One FIU or execution context | Local correctness and provenance |
| Family | Related Child FIUs | Compatibility across family members |
| Cross-family | Multiple method families | Transfer and heterogeneous conditions |
| Federated | Independent organizations or systems | Interoperability, permissions, independent evidence |

These scopes are illustrative, not a mandatory hierarchy. Scope can be expressed as predicates over capabilities, perspectives, data contracts, permissions, and environments. A resource may have overlapping scopes without a single global owner.

Granularity may range from an operation or intermediate value to a sub-FIU, method family, or complete generation capability. The preferred scope and granularity are those that minimize total qualified production cost under applicable constraints, not necessarily the broadest scope or finest decomposition.

## 5. Bidirectional growth in Mother–Child FIU families

The forward direction of a Mother–Child relationship provides opportunities for sharing tools, contracts, intermediate results, and qualification infrastructure. The backward direction provides evidence about which resources work, fail, or deserve broader reuse.

```mermaid
flowchart TD
    M[Mother FIU] --> A[Child FIU A]
    M --> B[Child FIU B]
    M --> C[Child FIU C]
    R[Qualified shared resource library] --> A
    R --> B
    R --> C
    A --> L[Local resource discovery]
    L --> Q[Promotion qualification]
    Q --> R
    B --> S[Contextual residual]
    S --> D[Controlled specialization]
    D --> V[Qualified local variant]
    V --> B
    Q --> F[Resource policy learning]
    D --> F
    F --> M
```

The diagram is a logical organization, not a requirement that all resources reside in one central repository. A resource provider may be an independent professional IU, service, or external library. A Mother FIU may consume a resource discovered by its descendants without acquiring control over those descendants.

Generational kinship is a useful localization signal, not a permission grant or compatibility proof. Unrelated FIUs may share resources when their contracts qualify.

## 6. Resource identity and evolutionary records

The architecture distinguishes a resource identity, an immutable version, a concrete realization or stored instance, and a scope qualification record. This prevents a change in sharing policy from being confused with a change in resource content.

An illustrative record is:

```yaml
resource_id: normalization/robust-scale
version: 1.2.0
kind: tool
content_digest: illustrative-digest
origin:
  producer_fiu: market-child-a@1.0
  event_id: discovery-001
contract:
  input_schema: numeric-series-v1
  perspective: robust-scale-v1
  constraints: [finite-values, explicit-fit-window]
qualification:
  status: candidate
  scope: market-family-a
  evidence_refs: []
dependencies:
  - resource: quantile-estimator@2.1
policy:
  owner: example-provider
  access: authorized-family-members
  invalidation: dependency-or-contract-change
lineage:
  derived_from: normalization/robust-scale@1.1.0
```

This is a conceptual record, not a normative schema. Empty evidence references and candidate status intentionally prevent an untested asset from being represented as qualified. SPEC-007 and SPEC-008 will define the formal interfaces.

A promotion event records previous and proposed scopes, evidence, decision authority, and any derivative version. A specialization event records the source version, residual, delta, target context, and validation outcome. Neither event should silently rewrite historical dependencies.

## 7. Promotion as a qualification process

Promotion can be organized as a small FIU in its own right:

1. Detect a candidate through repeated use, duplicated effort, or evidence of transfer.
2. Localize potentially compatible consumers using metadata, CCC, or encoding-assisted retrieval.
3. Identify common requirements and context-specific assumptions.
4. Compare direct reuse, parameterization, abstraction, and independent implementation.
5. Qualify the candidate against representative tasks, counterexamples, and held-out contexts.
6. Estimate net utility, including migration, validation, maintenance, and coordination costs.
7. Publish a versioned scope record and permit opt-in adoption.
8. Monitor outcomes and narrow or revoke the scope when evidence changes.

Two-Ways CCC provides a proposed structural mechanism for examining both supporting compatibility and disqualifying conditions. Similarity alone does not establish substitutability. Exact contracts and domain-specific tests remain decisive where required.

A candidate may be rejected even when technically reusable if the cost of abstraction or maintenance exceeds expected benefit. Rejection is useful learning evidence and should be retained with its context.

## 8. Specialization as residual-driven branching

A shared resource may produce a residual: incorrect output, excessive latency, inadequate precision, a violated constraint, or incompatibility with a new environment. The first task is localization, not immediate branching.

The residual may originate in the caller, data, resource, dependency, evaluator, or environment. A controlled investigation should compare these explanations. If a shared resource is adequate and the caller is misconfigured, a resource fork would add unnecessary complexity.

When a resource-level cause is qualified, the system can test increasingly invasive alternatives: parameter binding, local adapter, replacement of a dependency, reversible resource delta, and independent specialized implementation. The smallest sufficient intervention is preferred when it meets quality and cost requirements.

CDE provides the proposed mechanism for recording and testing reversible deltas. For externally visible side effects, rollback requires explicit compensation or isolation; reverting a resource version alone is insufficient.

## 9. Delta-aware reuse and impact analysis

A resource change should not force unconditional recomputation of all consumers. Nor should a cached result be reused merely because a version label appears similar.

Consider a flow A → B → C → D, where C is specialized to C′. Results from A and B may remain reusable if their inputs, contracts, dependencies, perspectives, and validity conditions remain unchanged. D must be examined for sensitivity to the changed output of C′. If D depends only on an invariant that is independently established, reuse may still be admissible.

A conservative MVP uses exact dependency fingerprints and invalidates downstream results whenever a relevant dependency changes. More advanced semantic reuse requires qualified equivalence or a domain-specific proof of unaffected behavior.

```text
for each affected consumer or result:
    check authorization and validity window
    compare pinned dependency versions and input contracts
    if exact reuse conditions hold:
        reuse with provenance
    elif qualified invariance is established:
        reuse within the proven scope
    else:
        recompute or requalify
record the decision, cost, and observed residual
```

This connects established incremental computation and dependency management practices to the proposed FIU learning architecture. It does not claim that incremental computation itself is novel.

## 10. Multi-plane organization of resource growth

The Composition Plane identifies where resources are consumed in execution. The Generational Plane identifies how method families and generation events relate. The Resource Plane identifies assets, dependencies, scope, and reuse relations.

A local discovery may be located through the Composition Plane, associated with related Child FIUs through the Generational Plane, and promoted through the Resource Plane. A resource failure may be traced in the opposite direction to affected consumers and generation mechanisms.

The planes share versioned identifiers and evidence references, but their edges have different semantics. A composition edge is not a generation event; a generation edge is not a dependency; a resource dependency is not an authorization relation.

Differential Lineage records how a resource changes. Generational Lineage records how a resource or FIU is produced. Promotion records scope changes. Keeping these records distinct enables more precise impact analysis and learning.

## 11. Four comparative application settings

| Flow structure | Candidate for promotion | Reason for specialization |
|---|---|---|
| Calling Paths / AI Coding | AST parser, dependency index, test fixture | Language version, repository policy, build environment |
| Method Learning | Candidate evaluator, partial search result, counterexample set | Objective, search constraints, evaluator semantics |
| Market Informetrics | Framing operation, fitted normalization artifact, feature pipeline | Market regime, sampling interval, fit window, leakage constraints |
| Trajectory Channel Intelligence | Alignment routine, cross-section index, geometric primitive | Coordinate frame, uncertainty model, topology, safety margin |

In Market Informetrics, a normalization algorithm may be shared widely while its fitted parameters remain specific to a training window. A future observation must not influence a historical fit. In TCI, a shared cross-section routine does not make cross-sections from incompatible coordinate systems interchangeable.

These examples illustrate the difference between reusable capability and reusable result. They are proposed application settings, not reported deployments.

## 12. Learning the organization of resources

The resource organization policy itself can be represented as a method. Given observed usage, residuals, candidate scopes, dependencies, and costs, it proposes whether to retain locally, promote, specialize, merge, retire, or defer a resource.

A policy can learn from incorrect promotion decisions, unnecessary forks, missed reuse opportunities, expensive invalidations, and repeated qualification failures. Such evidence can drive controlled changes to candidate retrieval, scope predicates, thresholds, or evaluation methods.

This is a second-order learning problem: the system learns not only how to perform a task but how to organize the means used to perform and generate tasks.

An initial MVP should use transparent rules and human approval. A later policy may use LLM proposals or learned ranking, while keeping permissions and qualification as independently enforced constraints. No autonomous self-improvement capability is assumed.

## 13. Comparative efficiency and break-even conditions

For a proposed promotion, let N denote expected compatible uses over a fixed evaluation horizon. Let B be the avoided cost per use relative to independent production, and let V be the additional per-use lookup, adaptation, and qualification cost. Let F be the fixed promotion cost and M the expected maintenance and coordination cost over the horizon.

The illustrative net benefit is:

$$G_P = N(B-V)-F-M.$$

Promotion is economically favorable under this simplified model when the net benefit is positive and quality, safety, and permission constraints are satisfied. If B exceeds V, the continuous break-even usage count is (F+M)/(B−V). Strictly positive benefit requires an integer count greater than this threshold.

For example, with B=80, V=20, F=300, and M=180, eight uses exactly break even; nine uses yield a positive net benefit of 60 cost units. Twenty uses yield 720 cost units. These are hypothetical values, not measured savings.

Specialization should likewise compare local utility improvement and avoided failure or adaptation costs against fork creation, requalification, and ongoing maintenance. All alternatives must be evaluated over comparable horizons and quality requirements. Uncertain demand and correlated failures warrant sensitivity analysis rather than a single point estimate.

## 14. Resource growth and controlled proliferation

A growing resource library may reduce the marginal cost of generating and testing Child FIUs. More child methods may, in turn, reveal additional reusable resources and residuals. This creates a possible reinforcing loop between resource growth and method proliferation.

The loop is not necessarily beneficial. Excessive variants increase search cost, duplicate evidence, and complicate dependency management. Shared defects may propagate across a larger family. Qualification capacity can become the limiting resource.

Controlled Proliferation therefore requires budgets for candidate creation, storage, testing, and maintenance; diversity-preserving selection; explicit retirement rules; and independent qualification. Resource growth should be measured by useful coverage and cost-adjusted utility rather than asset count.

## 15. LLM and Agent ecosystem integration

Existing agents, tools, skills, and workflows already provide important sources of reusable resources. Agent execution traces can reveal repeated tool sequences, intermediate artifacts, and validation procedures. An LLM may propose abstractions or specialized variants from these observations.

Agent-to-FIU Distillation should extract candidates from observable behavior, preserve provenance, and qualify them independently. A successful trace does not establish a reusable method; a plausible LLM explanation does not establish internal resource organization or a latent mother method.

Adapters should preserve existing capability contracts and access restrictions. Sensitive intermediate results should remain local unless explicit authorization and suitable data governance permit sharing. Federated providers may expose qualified interfaces without distributing their underlying data.

The proposed FIU architecture is an integration and learning opportunity, not a requirement to replace existing package managers, caches, agent frameworks, or workflow systems.

## 16. Bottom-up MVP experiment

A lightweight experiment can use a family of deterministic tabular validation tasks. Each task requires schema inspection, normalization, constraint checking, and a report. Some tasks share a common schema; others introduce incompatible units or missing-value policies.

Start with independent Child FIUs and a pinned common validator. Record tool calls, intermediate results, dependencies, cost, and independently checked correctness. Allow one child to discover a reusable schema inspection artifact. Test promotion to compatible siblings, and test specialization of the validator for a deliberately incompatible unit convention.

Compare four resource policies under equal task sequences and budgets:

| Group | Resource policy |
|---|---|
| A | Independent local resources |
| B | Fixed shared library with exact-key caching |
| C | Qualified promotion and specialization |
| D | C plus residual-driven learning of the resource organization policy |

Use held-out tasks, injected dependency changes, and negative compatibility cases. Record correctness, total compute and human effort, qualification cost, reuse hit rate, false reuse rate, invalidation accuracy, variant maintenance cost, and transfer performance. Include the cost of building the shared architecture. Report unsuccessful promotions and forks, not only successful examples.

EX-008 will elaborate this experiment. No experiment has been executed for this paper.

## 17. Testable hypotheses and failure conditions

The following sub-hypotheses refine the repository-level H05–H07 and H10 research directions; they do not replace the central hypothesis registry.

| Local ID | Hypothesis | Evidence against it |
|---|---|---|
| R11-A | Qualified promotion lowers total cost for compatible recurring tasks. | Maintenance and qualification erase the savings. |
| R11-B | Residual-driven specialization improves local utility without degrading unaffected consumers. | Variants provide no gain or introduce regressions. |
| R11-C | Delta-aware reuse reduces recomputation while preserving correctness. | Stale results or dependency omissions cause errors. |
| R11-D | Learning resource organization improves future decisions relative to a fixed policy. | No held-out benefit after accounting for learning cost. |

Experiments should control task difficulty, resource availability, evaluator quality, and execution budgets. Repeated runs and uncertainty estimates are needed where stochastic components are used. A failure to outperform simple caching or existing dependency management is a meaningful result.

## 18. Governance and lifecycle boundaries

Promotion must not widen access permissions automatically. Qualification scope and access scope are independent. Resource provenance, licensing, privacy, security, and retention constraints must remain enforceable across families.

Published versions should remain pinned for reproducibility. Deprecation, revocation, and retirement require explicit consumer notification and migration decisions. Historical evidence should be retained subject to applicable retention and privacy obligations; obsolete assets need not remain executable.

A shared resource can create correlated failure across many FIUs. Independent validators, staged rollout, isolated trials, and rollback or compensation mechanisms should limit the blast radius. Resource growth policies require bounded recursion, explicit budgets, and accountable decision authority.

## 19. Collective learning and industrialized intelligence production

Industrial production benefits from standardized tools, reusable intermediate products, specialized suppliers, and continuously improved production processes. Resource promotion and specialization offer a proposed computational analogue: local discoveries can become shared production assets, while professional variants preserve advantages under divergent requirements.

Collective Learning can therefore share more than finished methods. It can share generation capabilities, qualified resources, evidence about compatibility, and the methods used to organize those resources. This creates a research opportunity for independent contributors to improve different parts of the intelligence production system without adopting a single implementation substrate.

The relevant objective is not universal centralization. It is a federated, evidence-qualified ecology in which resources can be discovered, composed, specialized, and evolved with measurable comparative advantage. Whether this contributes to long-term Intelligence Productivity Scaling remains an open hypothesis.

## 20. Conclusion and research relay

Resource Promotion and Resource Specialization provide complementary directions of resource growth. Promotion expands qualified sharing opportunities; specialization preserves contextual utility. Differential evolution, dependency analysis, and multi-plane organization connect both directions to Mother–Child FIU learning.

The proposed architecture makes resource organization a potential learning object alongside application methods and generation methods. Its engineering value must be established against strong existing baselines, including ordinary libraries, memoization, incremental computation, and fixed workflow systems.

The next paper, [FIU-012 — Collective Generational Learning and Comparative Leverage](FIU-012-Collective-Generational-Learning-and-Comparative-Leverage.md), integrates Resource Leverage with Generation, Learning, and Composition Leverage into a common comparative evaluation framework.

### Repository cross-references

- [FIU-006 — Mother–Child FIU and Recursive Generation](FIU-006-Mother-Child-FIU-and-Recursive-Generation.md)
- [FIU-007 — Differential and Generational Lineages](FIU-007-Differential-and-Generational-Lineages.md)
- [FIU-008 — Generational Residual Localization and Method Learning](FIU-008-Generational-Residual-Localization-and-Method-Learning.md)
- [FIU-009 — Multi-Plane Organization of Intelligence Units](FIU-009-Multi-Plane-Organization-of-Intelligence-Units.md)
- [FIU-010 — Shared Resources and Intermediate Result Reuse](FIU-010-Shared-Resources-and-Intermediate-Result-Reuse.md)
- [SPEC-007 — Shared Resource Contracts and Dependency Management](../specs/SPEC-007-Shared-Resource-Contracts-and-Dependency-Management.md)
- [SPEC-008 — Delta-Aware Reuse and Controlled Evolution](../specs/SPEC-008-Delta-Aware-Reuse-and-Controlled-Evolution.md)
- [EX-008 — Delta-Aware Recomputation and Resource Promotion](../examples/EX-008-Delta-Aware-Recomputation-and-Resource-Promotion.md)
- [Comparative Efficiency Framework](../research/COMPARATIVE-EFFICIENCY-FRAMEWORK.md)
- [Baselines and Related Work](../research/BASELINES-AND-RELATED-WORK.md)

*Release note: This paper is a specification-first research contribution. The figure and references to later repository assets are planned relative links. The illustrative schema, algorithms, and numerical examples are not validated implementations. A systematic related-work review remains part of the repository research program.*
