# SPEC-012 — Intelligence Productivity and MVP Evaluation

**Research program:** Flow Intelligence Units (FIU)  
**Release:** v0.1.0  
**Status:** Proposed engineering specification; empirical validation pending  
**Dependencies:** SPEC-001–SPEC-011

## Abstract

This specification defines a comparative evaluation framework for intelligence production systems. It distinguishes qualified intelligence stock, realized task utility, lifecycle cost, and learning of production capability. It establishes evaluation contracts, experimental controls, four leverage mechanisms, and a staged minimum viable product (MVP) roadmap. The objective is not to demonstrate superiority by construction, but to identify the conditions under which reusable, generational, resource-aware, and compositional intelligence architectures provide measurable advantages over credible alternatives.

![Intelligence stock, productivity, and scaling](../figures/Fig-014-Intelligence-Stock-Productivity-and-Scaling.png)

*Figure 014. Qualified intelligence assets, production mechanisms, application utility, and lifecycle cost form a measurable feedback loop. Scaling is a research hypothesis, not a validated result.*

## 1. Scope and normative language

MUST denotes a requirement for conformance to this proposed specification; SHOULD denotes a recommended practice whose omission requires justification; MAY denotes an optional extension. Conformance does not establish empirical superiority. This document specifies evaluation semantics rather than a mandatory database, programming language, or execution framework.

The unit of comparison MUST be a declared task population, evaluation horizon, architecture configuration, and accounting boundary. Results from different boundaries MUST NOT be presented as directly comparable without reconciliation.

## 2. Evaluation objects and identity

An evaluation MUST identify the versions of the architecture, IU/FIU contracts, generators, application methods, resources, adapters, evaluators, and governance policies actually used. It MUST distinguish a proposed architecture from its deployed implementation and actual execution traces.

The evaluation object MAY be an individual IU, an FIU, a method family, a Mother–Child production system, or a federated intelligence production ecosystem. Its granularity and perspective MUST be explicit. A composition-level result does not establish the performance of every constituent, and constituent qualification does not establish whole-system utility.

## 3. Intelligence Stock

Intelligence Stock is the collection of currently qualified, accessible intelligence capabilities and assets within a declared organizational scope. It includes application methods, generation capabilities, reusable compositions, and resources that support those capabilities. Candidate, rejected, expired, suspended, or revoked assets MUST be reported separately.

A stock manifest SHOULD report active versions, capability coverage, applicability boundaries, dependency health, accessibility, and evidence maturity. Aliases and duplicate implementations MUST NOT be counted as independent capabilities merely because they have different identifiers. Distinct implementations MAY be counted separately as operational assets, while capability coverage remains a separate measure.

Stock growth MUST distinguish additions, retirements, replacements, and changes in qualification. Asset count alone is not a measure of intelligence. A larger stock can increase maintenance cost without increasing useful coverage.

## 4. Qualified task utility

For a fixed task set T, define realized utility:

```text
U = sum(w_i * q_i * u_i for i in T)
```

Here `w_i` is a predeclared task weight, `u_i` is measured task utility on a declared scale, and `q_i` is an eligibility indicator for mandatory qualification and governance gates. A failed gate cannot be compensated by higher throughput. Utility scales MUST be comparable within the aggregation; otherwise report a vector of domain-specific outcomes.

Failed, refused, timed-out, and incomplete tasks MUST remain in the denominator of completion and success rates. Their costs MUST be included. Partial credit MAY be assigned using a predefined rubric. Harm, unauthorized effects, and severe constraint violations MUST be reported independently rather than concealed by a utility average.

## 5. Full lifecycle cost

The accounting ledger MUST include relevant costs incurred by successful and unsuccessful attempts:

| Cost class | Examples |
|---|---|
| Generation | Framing, proposals, synthesis, failed candidates |
| Qualification | Evaluators, counterexamples, held-out tests, human review |
| Integration | Adapters, composition, binding, migration |
| Execution | Model calls, tools, compute, storage, network |
| Organization | Index maintenance, discovery, dependency tracking |
| Learning | Feedback, experiments, generator revisions |
| Maintenance | Requalification, repair, retirement, incident response |
| Governance | Authorization, oversight, audit, coordination |

Each cost event MUST have a unique identity and an allocation policy. Shared costs MUST be allocated once within the system boundary; internal transfers MUST NOT be double counted. Report both marginal and amortized cost, and disclose assumptions about existing infrastructure and sunk costs. Monetary conversion MAY be used with declared rates; token counts, human time, latency, and energy SHOULD also be retained as separate dimensions when available.

## 6. Intelligence Productivity

For positive total lifecycle cost C and comparable utility U:

```text
IP = U / C
Relative productivity = IP_candidate / IP_baseline - 1
```

The relative ratio is undefined when baseline productivity is zero. A zero-cost denominator MUST be treated as undefined, not infinite productivity. Negative utility, if supported by the rubric, requires separate interpretation rather than ordinary percentage claims.

Productivity MUST be reported with task success, quality, risk, coverage, and latency. A candidate that is cheaper but fails mandatory quality or governance gates MUST NOT be declared superior. Where costs or outcomes cannot be reduced to a common scale, report a Pareto frontier rather than an arbitrary composite score.

## 7. Intelligence Production Learning

Production learning means improving the capability that generates, integrates, qualifies, or maintains intelligence assets. It is distinct from improving a single application method and from merely increasing the number of generated artifacts.

A production-learning claim MUST compare a versioned production mechanism before and after a controlled change on previously unseen tasks under matched evaluation conditions. Report the cost of learning the mechanism itself, including failed experiments. Separate initial construction cost, subsequent adaptation cost, and recurring operational cost.

A persistent learning claim requires an identifiable durable change. In-context adaptation or faster generation alone is insufficient evidence of persistent learning. LLM behavioral evidence MUST NOT be interpreted as proof of a particular hidden neural organization.

## 8. Four leverage mechanisms

![Four collective learning leverage mechanisms](../figures/Fig-012-Four-Collective-Learning-Leverage-Mechanisms.png)

| Mechanism | Intervention | Primary comparison |
|---|---|---|
| Generation | Reusable method generator | Independent method construction |
| Learning | Residual-driven generator improvement | Frozen generator or independent child repair |
| Resource | Qualified shared resources and Delta reuse | Independent resource construction or full recomputation |
| Composition | Reusable IU/FIU contracts and compositions | Repeated integration without the proposed reuse mechanism |

These mechanisms MAY interact. Savings measured separately MUST NOT be added as if independent. Where feasible, a factorial design with four binary factors SHOULD estimate main effects and interactions. All sixteen combinations are candidates, not mandatory arms: structurally impossible combinations MUST be excluded and the resulting limits on inference disclosed. For example, generator learning requires a generator; a nested or conditional experiment may be more appropriate.

## 9. Comparative architecture arms

The initial Agent/LLM comparison SHOULD include:

- A: Direct LLM with a credible task prompt and permitted tools.
- B: Conventional Agent or workflow with competent orchestration and existing reuse facilities.
- C: Agent plus reusable IU/FIU assets with a fixed production mechanism.
- D: Agent plus growing Mother–Child FIU with controlled generational learning.

The same task distribution, underlying model where feasible, tool permissions, external data access, evaluator, and budget rules MUST apply. Differences that constitute the intervention MUST be recorded rather than artificially removed. Baseline B SHOULD retain competitive existing caching, workflow reuse, and validation facilities. A comparison against a deliberately weakened baseline is not evidence of architectural advantage.

## 10. Evaluation request contract

The following YAML is illustrative, not a machine-validated schema.

```yaml
evaluation_id: eval-fiu-001
protocol_version: '0.1.0'
task_manifest_ref: tasks/normalization-v1
split_manifest_ref: splits/chronological-v1
architecture_arms: [A, B, C, D]
configuration_refs: [config/A-v1, config/B-v1, config/C-v1, config/D-v1]
evaluator_ref: evaluator/independent-v1
qualification_policy_ref: policy/quality-v1
cost_policy_ref: policy/lifecycle-v1
budget_policy_ref: policy/matched-v1
randomization_policy_ref: policy/paired-seeds-v1
analysis_plan_ref: analysis/preregistered-v1
horizon: 30_tasks
stop_policy_ref: policy/bounded-v1
authorization_ref: auth/sandbox-v1
```

The protocol MUST be frozen before final evaluation. Changes MUST create a new version and distinguish exploratory from confirmatory results. Budget exhaustion and safety stops MUST be recorded as outcomes.

## 11. Execution and cost records

The minimum execution record is:

```yaml
execution_id: run-001
evaluation_id: eval-fiu-001
arm: D
task_ref: task-021
configuration_ref: config/D-v1
seed: 42
status: completed
qualification_ref: qualification/run-001
utility: 0.8
cost_event_refs: [cost-001, cost-002]
evidence_refs: [evidence-001]
residual_refs: []
```

```yaml
cost_event_id: cost-001
execution_ref: run-001
category: qualification
quantity: 2
unit: human_minutes
rate_policy_ref: policy/lifecycle-v1
allocation_scope: evaluation
```

Cost events MAY be associated with multiple executions through an allocation ledger, but their allocated totals MUST reconcile to the original cost. Sensitive inputs and raw traces SHOULD remain access-controlled; aggregate reporting MUST preserve sufficient provenance for authorized review.

## 12. Evaluation result contract

```yaml
result_id: result-001
evaluation_ref: eval-fiu-001
arm: D
attempted_tasks: 30
qualified_tasks: 24
utility_total: 21.6
cost_total: 420
cost_unit: illustrative_units
productivity: 0.0514285714
mandatory_gate_violations: 0
uncertainty_ref: null
limitations: [synthetic_example_only]
evidence_refs: []
```

The example is synthetic and MUST NOT be registered as experimental evidence. A real result MUST include uncertainty estimates where meaningful, coverage of missing observations, actual cost provenance, and the relevant qualification records. A missing uncertainty estimate requires explanation.

## 13. Experimental controls and uncertainty

Tasks SHOULD be paired across arms. Random seeds, execution order, and resource budgets SHOULD be controlled or randomized. Repeated runs SHOULD measure stochastic variability. Development, qualification, and final test sets MUST be separated; related tasks and shared source data SHOULD be grouped to prevent leakage. Market experiments MUST respect chronological availability of data and avoid look-ahead and survivorship biases.

Report effect sizes, uncertainty intervals, and the number of independent task or family units. Cluster-aware resampling or hierarchical analysis SHOULD be used when children share generators, resources, or evaluators. Repeated observations from a shared failure source are not independent replications. Small pilot samples SHOULD be described as exploratory. Predeclare primary outcomes and handle multiple comparisons explicitly.

## 14. Break-even and sensitivity analysis

For a homogeneous illustrative task family:

```text
C_ind(N) = N * c_ind
C_gen(N) = F + N * c_child + M(N)
```

If `M(N) = m*N`, equal qualified utility is assumed, and `c_ind > c_child + m`, the continuous break-even threshold is:

```text
N_star = F / (c_ind - c_child - m)
```

Strict savings require integer N greater than N_star. If the denominator is nonpositive and F is nonnegative, there is no positive scale-driven saving under this model.

Synthetic example: F=120, c_ind=20, c_child=8, m=2. At N=12 the costs are equal. At N=30 independent cost is 600 and generational cost is 420: 30% savings and 42.86% higher productivity if utility is equal and positive. These numbers are not empirical findings. Sensitivity analysis MUST vary task similarity, qualification cost, drift, failure rate, coordination overhead, and reuse eligibility. Nonlinear maintenance and capacity constraints MAY eliminate the apparent advantage.

## 15. Seven scaling dimensions

Evaluate substrate capacity, generation throughput, qualification capacity, composition capacity, resource reuse, learning efficiency, and collective coordination separately. Generation throughput MUST be distinguished from qualified asset throughput and realized utility.

A system SHOULD report candidate backlog, qualification latency, rejection rate, correlated defects, and retirement rate. If production exceeds validation capacity, unqualified assets MUST remain isolated from deployment. Budget, authorization, termination, and human oversight constraints MUST remain effective as production scales. Scaling in one dimension does not establish scaling in the others or an ASI trajectory.

## 16. MVP validation roadmap

| Stage | Minimum implementation | Evidence gate |
|---|---|---|
| M0 | Competitive baselines and frozen task/evaluation manifests | Reproducible baseline and reconciled ledger |
| M1 | IU/FIU identity, contracts, linear/conditional composition | Contract and composition tests pass |
| M2 | One MG-FIU, several child methods, independent qualification | Versioned generation events and held-out child results |
| M3 | Shared tools, intermediate results, dependency-aware Delta reuse | Reuse agrees with full recomputation within declared tolerance |
| M4 | Cross-child feedback, competing causes, controlled mother/child repair | Held-out comparison against frozen and local-repair alternatives |
| M5 | Observable LLM/Agent distillation and bounded adapters | Transfer and authorization tests; A–D comparison |
| M6 | Federated contribution and production learning | Comparative lifecycle productivity and governance results |

Stages are engineering gates, not a claim of inevitable progression. A failed gate MUST trigger repair, scope reduction, or an explicit no-go decision. M6 need not require a distributed runtime for the initial laboratory experiment; independently controlled contribution partitions can test the semantics first.

## 17. Hypothesis-to-experiment mapping

| Hypothesis | Primary test | Evidence against the proposed advantage |
|---|---|---|
| H01 common flow organization | EX-001–004 | No transferable benefit or loss of domain semantics |
| H02 contract-based integration | M1 | Equal or greater integration cost without quality gain |
| H03 generator leverage | EX-005 | No lifecycle advantage across tested task scale |
| H04 cross-child learning | EX-006 | Mother repair fails to improve held-out children |
| H05 shared resources | EX-007 | Management cost offsets reuse benefit |
| H06 Delta reuse | EX-008 | Incorrect reuse or no net savings |
| H07 collective generation learning | EX-009 | No advantage over sharing application methods |
| H08 implicit transferable generation | EX-010 | Distilled capability fails held-out transfer |
| H09 Agent capability extraction | EX-011 | No durable qualified reuse benefit |
| H10 production learning | EX-012 | No improved future cost-quality frontier |

These are proposed tests. Failure to detect an advantage is not proof that no advantage exists in any setting. Report the tested domain, statistical precision, and alternative explanations.

## 18. Reference evaluation procedure

```text
EVALUATE(protocol):
    validate manifests, permissions, budgets and analysis plan
    freeze test tasks and independent evaluator
    for each permitted arm and paired task:
        execute within the declared budget
        capture outcomes, effects, evidence and all costs
        independently qualify outcomes
        record failures, unknowns and residuals
    reconcile shared and individual lifecycle costs
    compute utility, coverage, productivity and uncertainty
    compare gates, baselines, ablations and sensitivity
    archive results, including negative and inconclusive findings
    route qualified residuals to a separate learning phase
    return versioned evaluation report
```

Learning MUST NOT modify a frozen test configuration during confirmatory evaluation unless online adaptation is explicitly the intervention and the protocol defines its information boundary. New versions MUST receive new evaluation records.

## 19. Proposed conformance tests

| ID | Required behavior |
|---|---|
| T01 | Reject missing architecture or evaluator versions |
| T02 | Exclude unqualified assets from active stock |
| T03 | Distinguish aliases from capability coverage |
| T04 | Include failed and timed-out task costs |
| T05 | Prevent shared cost double counting |
| T06 | Treat zero productivity denominator as undefined |
| T07 | Reject superiority claims after mandatory gate failure |
| T08 | Detect train/test or chronological leakage |
| T09 | Preserve paired task and seed identifiers |
| T10 | Record correlated evidence and independent sample units |
| T11 | Reconcile ledger allocations to source events |
| T12 | Compare incremental results with full recomputation |
| T13 | Distinguish frozen generator from learned generator |
| T14 | Record infeasible factorial combinations |
| T15 | Enforce budget, permissions and termination |
| T16 | Keep synthetic examples separate from measured evidence |
| T17 | Preserve negative and inconclusive results |
| T18 | Require new qualification after relevant version changes |

These tests are proposed acceptance criteria; none is claimed to have been executed for this release.

## 20. Research boundaries and navigation

The evaluation framework is deliberately transport-neutral and compatible with a SQL-based MVP. The YAML contracts and formulas are proposed interfaces, not validated software. Domain-specific utility scales, baseline implementations, statistical power, cost rates, and acceptance thresholds remain implementation decisions requiring explicit experimental justification.

The central principle is: **Count qualified capability rather than generated artifacts; measure useful outcomes against full lifecycle cost; learn the production mechanism only when evidence supports a better future cost-quality frontier.**

Related documents:

- [FIU-012 — Collective Generational Learning and Comparative Leverage](../papers/FIU-012-Collective-Generational-Learning-and-Comparative-Leverage.md)
- [FIU-014 — Intelligence Productivity and Generational Scaling](../papers/FIU-014-Intelligence-Productivity-and-Generational-Scaling.md)
- [SPEC-009 — Qualification, Evidence and Residual Interfaces](SPEC-009-Qualification-Evidence-and-Residual-Interfaces.md)
- [SPEC-010 — Generational Feedback and Collective Learning](SPEC-010-Generational-Feedback-and-Collective-Learning.md)
- [SPEC-011 — Agent Adapters and FIU Interoperability](SPEC-011-Agent-Adapters-and-FIU-Interoperability.md)
- [EX-012 — Integrated Intelligence Production MVP](../examples/EX-012-Integrated-Intelligence-Production-MVP.md)
- [Comparative Efficiency Framework](../research/COMPARATIVE-EFFICIENCY-FRAMEWORK.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

**Release note:** v0.1.0 completes the proposed twelve-specification FIU engineering framework. Implementation, machine-readable schemas, repository-wide consistency checks, and empirical validation remain open research and engineering work.
