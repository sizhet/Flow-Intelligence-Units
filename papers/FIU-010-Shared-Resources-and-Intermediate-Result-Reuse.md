# FIU-010 — Shared Resources and Intermediate Result Reuse

**Series:** Flow Intelligence Units (FIU)  
**Track III:** Collective Learning Leverage  
**Version:** v0.1.0  
**Status:** Proposed architecture and testable engineering hypotheses

![Shared resources and intermediate result reuse](../figures/Fig-010-Shared-Resources-and-Intermediate-Result-Reuse.png)

*Figure 010. Proposed resource organization across Mother and Child FIUs. Shared access does not imply shared ownership, universal validity, or automatic qualification.*

## Abstract

A family of methods produced by a Mother Flow Intelligence Unit (FIU) may share much more than a generational origin. Its members may use the same tools, structural representations, intermediate computations, evidence, and execution facilities. This paper proposes a Shared Resource Plane (SRP) through which such assets can be identified, localized, qualified, reused, and evolved independently of the composition and generation relationships of intelligence units. Particular attention is given to intermediate results: rather than recomputing a common prefix for every candidate method, a system may preserve qualified partial results and selectively recompute affected portions after a controlled Delta. The proposed architecture combines capability contracts, dependency tracking, CCC-based structural comparison, Two-Ways CCC qualification, and reversible State-Container Delta experiments (CDE). It distinguishes exact reuse, qualified adaptation, and evidence reuse, and treats resource organization itself as a potential learning object. The central hypothesis is that resource reuse can reduce the marginal cost of method generation, application, and validation sufficiently to support controlled proliferation and collective generational learning. The advantage is conditional on semantic compatibility, independent qualification, governance, and total lifecycle cost. No empirical performance result is claimed.

**Keywords:** IU, FIU, Mother–Child FIU, shared resource plane, intermediate results, incremental computation, resource qualification, collective learning, controlled proliferation, intelligence productivity.

## 1. Research motivation

FIU-005 and FIU-006 distinguish method generation from method application and make their relationship explicit through Mother–Child FIUs. FIU-009 introduces three organizational planes: composition, generation, and resources. This paper develops the resource plane as an engineering mechanism rather than merely a descriptive graph.

Consider a Mother FIU that produces twenty candidate methods for related tasks. Each candidate may require the same input normalization, feature extraction, structural indexing, or test preparation. Independent execution can repeat these operations twenty times. Sharing a qualified intermediate result can remove much of that repetition without requiring the candidate methods themselves to become identical.

The opportunity is not limited to descendants of one Mother FIU. Unrelated methods may also share a resource when their contracts are compatible. Conversely, closely related descendants may require different resources when their perspectives, data versions, or constraints diverge.

The proposed principle is therefore:

> Generational kinship creates opportunities for resource reuse; qualified compatibility determines whether reuse is admissible.

Resource reuse is not new in computing. Libraries, caches, materialized views, build systems, memoization, and incremental computation already provide important mechanisms. FIU investigates how these mechanisms can participate in explicit generational method learning and collective intelligence production.

## 2. Five forms of reuse

| Form | Reused object | Potential benefit | Principal qualification question |
|---|---|---|---|
| Tool reuse | Algorithm, API, service, executable IU | Avoid repeated implementation | Does the capability contract match? |
| Method reuse | Qualified FIU or sub-FIU | Avoid repeated method design | Does the method apply in this context? |
| Intermediate result reuse | Partial computation, index, state snapshot | Avoid repeated computation | Are inputs, semantics and dependencies compatible? |
| Evidence reuse | Test result, counterexample, measurement | Avoid unnecessary repeated verification | Does the evidence support the new claim? |
| Generation capability reuse | Mother FIU or generation strategy | Avoid repeated method discovery | Can it generate qualified methods for the new task family? |

These forms can coexist. A generated method may call a shared tool, consume a shared intermediate result, and inherit a test suite. Its final qualification remains a separate obligation. Reusing evidence is not equivalent to inheriting a passing status.

## 3. Shared Resource Plane

The SRP is a logical organization of resources and their relationships to intelligence units. It need not be a centralized database. A local process, a federated service, an artifact registry, or a domain-specific storage system may implement parts of the plane.

Eight illustrative resource categories are proposed:

| Category | Examples |
|---|---|
| Tool resources | Solvers, APIs, parsers, executable IUs |
| Intermediate results | Partial solutions, aligned trajectories, feature tables |
| Structural resources | CCC representations, differential trees, indices, flow schemas |
| Method resources | Qualified application and generation FIUs |
| Evidence resources | Measurements, test results, counterexamples |
| Learning resources | Residual records, Delta experiments, transfer experience |
| Governance resources | Policies, validation protocols, permission contracts |
| Execution resources | Compute allocations, environments, storage, test facilities |

The categories are not mutually exclusive. An index may be both a structural resource and an intermediate result. A qualification suite may be both a tool and a governance resource. Classification should support retrieval and management rather than force a single taxonomy.

The MVP prioritizes tools and intermediate results. Other categories may be represented by references until their operational semantics are needed.

## 4. Resource identity and capability contracts

A resource reference should identify a particular artifact or service version, not merely a human-readable name. A resource contract describes the conditions under which the resource can be consumed.

A proposed minimum contract includes:

- Stable resource identity and immutable version or snapshot identifier.
- Resource kind, producer identity, and provenance.
- Input and output schemas, units, coordinate systems, and relevant perspective.
- Dependency versions, parameters, environment, and time validity.
- Qualification status, supporting evidence, and known limitations.
- Access permissions, retention policy, and ownership or stewardship.
- Cost estimates and invalidation or recomputation policy.

An illustrative record follows. It is not the normative schema of SPEC-007.

```yaml
resource_id: market.normalized-window
version: v3
kind: intermediate_result
producer: normalization-fiu@v2
input_snapshot: dataset-A@2026-12-01
parameters:
  window_length: 60
  normalization: zscore
  fit_scope: training_partition_only
perspective: normalized-price-trajectory
output_schema: normalized-window-v1
dependencies:
  - dataset-A@2026-12-01
  - normalization-fiu@v2
qualification:
  status: candidate
  evidence_refs: []
access_scope: experiment-team
invalidation_policy: dependency_or_contract_change
```

The example intentionally uses candidate status. Metadata alone cannot establish correctness. A consumer must evaluate the contract and the evidence appropriate to its task.

## 5. Mother–Child resource organization

A Mother FIU may provide references to shared libraries, test facilities, common input preparation, and generation-time intermediate results. Child FIUs may consume these assets without embedding private copies. They may also produce new resources that are subsequently shared with siblings or promoted to a wider community.

```mermaid
flowchart TD
    M[Mother FIU] -->|generates| A[Child FIU A]
    M -->|generates| B[Child FIU B]
    M -->|generates| C[Child FIU C]
    M -->|uses| R[Shared Resource Plane]
    A -->|qualified access| R
    B -->|qualified access| R
    C -->|qualified access| R
    B -->|candidate resource| Q[Independent qualification]
    Q -->|accepted version| R
    A -->|application evidence| M
    C -->|application evidence| M
```

The arrows represent different typed relationships. Generation does not imply ownership. Resource access does not imply generation. A shared resource can have its own producer, version history, and qualification lifecycle.

A resource may remain valid after its original Mother FIU is retired. Equally, an updated Mother FIU does not automatically invalidate all existing Child FIUs. Invalidation follows actual dependencies and contracts, not family membership alone.

## 6. Intermediate results as first-class intelligence assets

An intermediate result is a computation artifact produced before the final output of a method. It may be a partial solution, a transformed dataset, a candidate set, a structural index, a constraint propagation state, or a validated subproblem result.

A useful intermediate result should be independently addressable, interpretable within its declared scope, and connected to the computation that produced it. Its value depends on whether another computation can consume it without violating semantics or constraints.

A result that is useful only inside a private execution context may still be retained locally. Promotion to a shared asset requires additional work: defining the interface, recording dependencies, testing compatibility, and establishing a retention policy. Not every intermediate result deserves persistence.

This distinction matters for intelligence production. A factory does not necessarily archive every temporary state of every machine. It organizes useful components, work-in-progress, and production records according to their expected downstream value. The same economic reasoning should guide FIU resource management.

## 7. Exact reuse, adaptation, and recomputation

Three reuse modes should be distinguished.

**Exact reuse** is appropriate when the required computation and relevant input state match the qualified resource contract. Content-addressed artifacts and deterministic computations can often support this mode. Nondeterministic operations require an explicit policy concerning seeds, uncertainty, and acceptable variation.

**Qualified adaptation** applies when a resource can be transformed into a suitable result. For example, a trajectory expressed in one coordinate system may be converted into another. The transformation itself must be qualified, including error bounds and information loss. Adaptation produces a new artifact with its own provenance.

**Recomputation** is required when neither exact reuse nor qualified adaptation is justified, or when reuse is more expensive than fresh computation.

A fourth operational outcome, abstention, is appropriate when the system lacks permission, evidence, or a safe computation path. The resource manager must not silently substitute a superficially similar artifact.

## 8. Structural localization and Two-Ways CCC

Resource discovery can use a two-phase localization strategy. First, a coarse index retrieves candidates by resource kind, capability, schema, domain, or encoded structural similarity. Second, fine-grained qualification checks the conditions that determine admissibility.

CCC representations and metric encodings may help identify related resources even when names differ. Similarity is a retrieval signal, not a proof of equivalence. Two-Ways CCC provides a proposed framework for examining both supporting compatibility and counterevidence: which required properties are satisfied, which are absent, and which conflicting properties disqualify the candidate?

A compatibility decision may involve Boolean combinations of conditions. For example, a normalized market window might be admissible only if its data snapshot, window definition, fitting scope, and time boundary all match, or if a qualified conversion explicitly resolves the differences.

The decision should retain the relevant evidence and unresolved residuals. Failed reuse attempts can improve future localization and contract design.

## 9. Delta-aware intermediate result reuse

Consider a flow A → B → C → D → E. A controlled experiment replaces C with C′. If A and B have no affected dependencies and their output contracts remain valid, their intermediate results can be reused. D and E require impact analysis because they may depend on the changed output of C.

The actual dependency graph, rather than visual position in a flow, determines the affected set. A branch may have hidden dependencies through mutable state, external services, or shared resources. Conversely, a downstream computation may remain reusable if the changed component produces an equivalent qualified output.

A conservative proposed procedure is:

```text
INPUT: baseline execution, proposed Delta, target output contract
1. Freeze the baseline versions and relevant execution context.
2. Identify changed components, inputs, policies and resources.
3. Traverse typed dependencies to identify potentially affected artifacts.
4. For each candidate reusable artifact:
   a. verify access and integrity;
   b. compare its contract with the new requirement;
   c. check dependency versions and relevant state;
   d. qualify exact reuse or a declared adaptation.
5. Recompute affected or unqualified artifacts in an isolated experiment.
6. Independently validate the resulting output.
7. Record actual reuse, costs, evidence and residuals.
8. Commit accepted versions or discard the experimental branch.
```

This procedure connects the SRP to CDE. Reversible local state changes support controlled experiments, but external side effects may not be reversible. Such effects require isolation, explicit authorization, or compensating actions. A cached result must never be treated as a substitute for an externally required action.

## 10. Evidence reuse and independent qualification

Evidence is often more expensive to obtain than a candidate method is to generate. Shared test suites, counterexamples, benchmark inputs, and verified subproblem results may therefore be particularly valuable.

However, evidence has a scope. A test that qualifies a parser on one schema does not qualify it on every schema. A result that supports a Mother FIU does not necessarily qualify each generated Child FIU. A market backtest does not establish future trading profitability.

Evidence records should identify the claim, tested version, environment, data partition, validator, and limitations. A new consumer may reuse evidence for an unchanged subclaim while independently testing new behavior. Shared validators can also introduce correlated errors; independent checks and negative controls remain necessary.

The goal is to avoid redundant verification, not to eliminate verification.

## 11. Four application perspectives

| Domain | Shared tools | Intermediate results | Important boundary |
|---|---|---|---|
| Calling Paths / AI Coding | Parser, compiler, test runner | AST, dependency graph, localized error set | Source revision, build environment and test scope |
| Method Learning | Candidate generator, validator, CDE engine | Partial candidate evaluations, constraint states | Candidate version and experiment isolation |
| Market Informetrics | Framing, normalization, CCC encoding | Metric points, feature tables, pattern candidates | Time boundaries, data leakage, normalization perspective |
| Trajectory Channel Intelligence | Alignment, section extraction, spatial index | Aligned trajectories, cross-sections, passage sets | Coordinate frame, geometry, sampling and uncertainty |

The common resource contract should not erase domain semantics. A trajectory cross-section may be reusable only under particular alignment and geometric assumptions. A market feature table may be valid for one training partition but invalid for a later evaluation if its normalization used future data. Domain-specific qualification remains a professional IU capability.

## 12. Bottom-up example: market pattern generation

Suppose a Mother FIU generates three candidate pattern methods using the same historical input snapshot. Their common prefix performs framing, training-only normalization, and CCC encoding. The candidates differ in their pattern detection and qualification logic.

A naive implementation runs the entire prefix independently for each candidate. An SRP-enabled implementation computes the prefix once, records its contract, and binds each compatible candidate to the resulting immutable artifact. A fourth candidate changes the normalization perspective; it must not consume the original normalized artifact without a qualified transformation.

The experiment compares final outputs against independent recomputation. It records prefix cost, lookup and validation overhead, storage, candidate execution cost, and invalidation events. A deliberately mismatched fitting scope serves as a negative control. No trading claim is made; the purpose is to test resource compatibility and computational efficiency.

## 13. Comparative cost model

Let N denote the number of comparable candidate executions, S the cost of a common computation, D the remaining per-candidate cost, H the per-candidate reuse overhead, and F the fixed cost of resource preparation and management. All quantities must use consistent cost units.

Without reuse:

$$C_{ind}=N(S+D).$$

With one qualified shared computation:

$$C_{share}=S+F+N(D+H).$$

The proposed savings are:

$$C_{ind}-C_{share}=(N-1)S-F-NH.$$

When S exceeds H, the continuous break-even threshold is (S+F)/(S-H); integer execution counts must meet or exceed that threshold for nonnegative savings. When S is no greater than H and fixed costs are nonnegative, no positive savings arise under this simplified model.

For illustration only, let N=10, S=60, D=40, H=5, and F=30. Independent cost is 1,000 units; shared cost is 540 units, a hypothetical reduction of 46%. This is not a measured benchmark.

Real experiments must include invalidation, adaptation, storage, transfer, maintenance, failures, and independent qualification costs. The relevant comparison is total lifecycle cost at comparable output quality, not cache hit rate alone.

## 14. Resource promotion and specialization

A Child FIU may discover a useful intermediate computation or tool that was not available in the shared library. If other tasks can benefit, the resource can be proposed for promotion. Promotion requires a stable contract, evidence of applicability, ownership or stewardship, and a cost-benefit assessment.

Conversely, a shared resource may become too general or unsuitable for a specialized domain. A local branch can preserve the common origin while adapting its contract. This is resource specialization, not an automatic failure of unification.

FIU-011 develops these processes in detail. Here the important point is that the sharing boundary can evolve: local, family-level, cross-family, or community-wide. A system may learn which granularity provides the best comparative efficiency. Centralization is not presumed optimal.

## 15. Resource reuse and controlled proliferation

Method generation becomes more practical when candidate experiments have low marginal cost. Shared tools, common intermediate results, and reusable validation facilities may allow more candidate methods to be explored within the same budget.

This creates a potential feedback loop: more qualified experiments yield more evidence and reusable assets; better assets reduce the cost of later experiments; later experiments improve the Mother FIU and the resource organization. The loop is a hypothesis, not a guarantee. Excessive candidate generation can exhaust validation capacity, amplify shared defects, and create maintenance burdens.

Controlled proliferation therefore requires explicit budgets, diversity criteria, independent qualification, and stopping rules. The system should prefer informative experiments rather than maximize candidate count.

## 16. Resource governance and failure modes

| Failure mode | Proposed control |
|---|---|
| Stale intermediate result | Versioned dependencies, validity checks, invalidation |
| Semantically incorrect reuse | Contract comparison, counterexamples, independent validation |
| Hidden shared mutable state | Immutable snapshots or isolated transactions |
| Correlated defects | Independent validators, alternative resources, impact analysis |
| Unauthorized sharing | Access control, provenance, data minimization |
| Excessive retention | Lifecycle policies and measured reuse value |
| Resource bottleneck | Capacity budgets, federation, local fallback |
| Negative transfer | Specialization, branch isolation, rollback |

A shared resource can increase the blast radius of a defect. A resource update should be staged and evaluated against dependent consumers before broad adoption. Existing qualified versions should remain available where policy and retention permit. Confidential data, credentials, proprietary artifacts, and restricted evidence must not become collective assets merely because they are useful.

## 17. LLM and Agent ecosystem integration

Existing Agent systems already use tool registries, retrieval, memory, workflow caches, and shared execution environments. These are valuable baselines and potential implementation resources. FIU does not require replacing them.

An Agent execution trace may reveal repeated subflows and intermediate artifacts. Agent-to-FIU Distillation can propose reusable components, but traces must be checked for hidden context, nondeterminism, permissions, and task-specific assumptions. A trace is evidence of an execution, not automatically a reusable method or resource.

LLMs may also assist in recognizing structural similarity, proposing resource contracts, and identifying adaptation opportunities. Their proposals require independent verification. The possible analogy between shared neural representations and explicit resource reuse is a research hypothesis; behavioral evidence does not establish internal architectural equivalence.

## 18. MVP validation and falsifiable hypotheses

The initial experiment should use deterministic or controlled computations with observable dependencies. Compare four configurations: independent execution, tool reuse only, tool plus intermediate result reuse, and Delta-aware reuse. Hold tasks, input snapshots, validators, and output requirements constant.

Record correctness, false reuse acceptance, false rejection, computation avoided, lookup and qualification overhead, storage, invalidation cost, and total lifecycle cost. Include unchanged inputs, compatible changes, incompatible changes, and deliberately hidden or missing dependencies. Use fresh recomputation as an independent reference where feasible.

The following subhypotheses elaborate H05 and H06 in the repository research program:

- H05a: qualified shared tools reduce repeated implementation cost in a related method family.
- H05b: qualified intermediate result reuse reduces total computation cost at comparable correctness.
- H05c: structural localization improves resource discovery relative to exact-name retrieval without unacceptable false acceptance.
- H06a: Delta-aware reuse reduces controlled experiment cost relative to full recomputation.
- H06b: resource promotion improves subsequent family-level productivity after accounting for qualification and maintenance.

Reject or narrow these hypotheses when overhead exceeds savings, correctness deteriorates, or benefits fail to transfer beyond the selected examples. Report negative results and the conditions under which reuse is not advantageous.

## 19. Collective learning and industrialized intelligence production

The Mother–Child relationship offers a natural starting point for resource sharing, but Collective Learning should extend beyond family boundaries. Researchers may contribute qualified tools, intermediate results, test suites, resource contracts, and reusable generation capabilities independently. Shared contracts and evidence make such contributions easier to integrate without requiring a single runtime or central owner.

Resource leverage complements generational, learning, and composition leverage. Together they suggest a possible transition from isolated method discovery toward repeatable intelligence production. The industrial analogy is useful because common tooling, standardized components, and reusable work-in-progress can reduce marginal production cost. It does not establish that intelligence production will follow the same historical path or that FIU is the only viable architecture.

A particularly important research question is whether the organization of shared resources can itself be learned: which assets to retain, how to index them, when to specialize, and when to recompute. This turns resource management from a fixed infrastructure policy into a candidate method-learning problem.

## 20. Conclusion and relay invitation

The Shared Resource Plane makes resource relationships explicit alongside composition and generation. It allows Mother and Child FIUs to exploit common tools and intermediate results while preserving independent qualification, domain semantics, and versioned dependencies.

> Share the tools that produce methods, preserve the qualified intermediate results that reduce repeated computation, and collectively learn when and how those resources should be reused.

The immediate engineering objective is modest: demonstrate correct, cost-effective reuse in a small method family, including controlled Delta experiments and negative controls. The longer-term objective is to investigate whether resource leverage can support scalable, integrated, and growing intelligence production.

### Repository navigation

- [FIU-006 — Mother–Child FIU and Recursive Generation](FIU-006-Mother-Child-FIU-and-Recursive-Generation.md)
- [FIU-007 — Differential and Generational Lineages](FIU-007-Differential-and-Generational-Lineages.md)
- [FIU-009 — Multi-Plane Organization](FIU-009-Multi-Plane-Organization-of-Intelligence-Units.md)
- [FIU-011 — Resource Promotion, Specialization and Growth](FIU-011-Resource-Promotion-Specialization-and-Growth.md)
- [FIU-012 — Collective Generational Learning and Comparative Leverage](FIU-012-Collective-Generational-Learning-and-Comparative-Leverage.md)
- [SPEC-007 — Shared Resource Contracts](../specs/SPEC-007-Shared-Resource-Contracts-and-Dependency-Management.md)
- [SPEC-008 — Delta-Aware Reuse](../specs/SPEC-008-Delta-Aware-Reuse-and-Controlled-Evolution.md)
- [EX-007 — Shared Tool and Intermediate Result Reuse](../examples/EX-007-Shared-Tool-and-Intermediate-Result-Reuse.md)
- [EX-008 — Delta-Aware Recomputation](../examples/EX-008-Delta-Aware-Recomputation-and-Resource-Promotion.md)
- [Comparative Efficiency Framework](../research/COMPARATIVE-EFFICIENCY-FRAMEWORK.md)
- [Baselines and Related Work](../research/BASELINES-AND-RELATED-WORK.md)

*Forward references are planned repository assets. This paper proposes an architecture and experimental program; it does not report completed implementation or empirical validation. A systematic related-work comparison remains a release-stage research task.*
