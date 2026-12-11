# Testable Hypotheses

**Research program:** Flow Intelligence Units (FIU)  
**Release:** v0.1.0  
**Status:** Proposed experimental protocols; no new empirical results claimed.

## 1. Purpose and evidence boundary

This document converts the FIU research program into falsifiable engineering investigations. H01–H10 retain their canonical meanings from [Claims and Evidence](CLAIMS-AND-EVIDENCE.md) and link to [Structural Claims Registry](STRUCTURAL-CLAIMS-REGISTRY.md). Extension-local hypotheses refine these global questions rather than replace them. Definitions are conventions to be assessed for usefulness and coherence, not empirical laws to be proved by a fixture.

![FIU research architecture](../figures/Fig-001-Flow-Intelligence-Units-Research-Architecture.png)

*Figure 1. The proposed research architecture; arrows do not establish empirical causation.*

The existing reference kernels provide bounded executable demonstrations as recorded in the evidence ledger. They do not establish production superiority, autonomous learning, actual LLM distillation or ASI. This protocol proposes future experiments and does not promote any hypothesis to validated status.

## 2. Common experimental contract

Before execution, register a versioned protocol containing the target population, task distribution, admissibility constraints, comparator implementations, resource envelope, primary endpoint, minimum practically meaningful effect, uncertainty procedure and stopping rule. Separate discovery, development and final evaluation. Freeze the final evaluator and task set before comparative execution. For adaptive experiments, use chronological batches and a final untouched batch. Any change to a frozen protocol creates a new revision and is reported as exploratory unless independently confirmed.

Use paired tasks where feasible. Randomize execution order and record cold/warm conditions. Treat task families, shared generators, participants and common resources as potential dependence clusters; repeated traces are not automatically independent samples. Select sample size using pilot variance and a predeclared meaningful effect, rather than an arbitrary universal count. For stochastic systems, report seeds or sampling settings and repeated runs. For deterministic finite domains, report exact coverage and do not extrapolate beyond the enumerated domain.

## 3. Metrics and decision rules

Use SPEC-012's qualified utility and full lifecycle cost. For a fixed demand set, report both numerator and denominator, not just their ratio. Count generation, qualification, integration, execution, organization, learning, maintenance and governance. Include unsuccessful attempts and abstentions; do not compute productivity only over successful tasks. Record task coverage and severity-weighted failures separately. Mandatory safety, semantic and authorization constraints are gates, not costs that can be offset by higher utility.

For a higher-is-better primary endpoint define the paired effect as treatment minus baseline; for cost define savings as baseline minus treatment. Predeclare a positive practical margin delta. A confirmatory advantage requires the lower uncertainty bound to exceed delta, matched utility or a predeclared noninferiority condition, and all mandatory gates. An upper bound below delta challenges the practical advantage in the tested scope; an interval spanning delta is inconclusive. A hard-gate failure rejects the affected candidate irrespective of aggregate effect. For exact deterministic comparisons use exact differences rather than artificial confidence intervals. Report multiplicity handling for multiple confirmatory endpoints and distinguish exploratory subgroup findings. Absence of significance is not proof of equivalence.

## 4. Global hypotheses and experimental protocols

### H01 — Common Flow Structure

**Proposition:** A shared FIU representation can preserve domain semantics while reducing repeated flow-organization work.

**Traceability:** SC-002, SC-003, SC-004; CE-02, CE-03. Reference entry: EX-001–004. Roadmap entry: M1 (dependencies on earlier milestones apply).

**Experiment:** Use matched coding, method-generation, market-normalization and trajectory-channel tasks. Encode each using its native representation and a common FIU schema with domain extensions. Round-trip the representation and execute both. Include branching, parallel joins, event triggers and continuous channel geometry.

**Strong baselines:** Native domain models and a conventional typed workflow graph with equivalent adapters.

**Controls:** Freeze domain contracts before encoding; hold out flow variants and one domain for transfer analysis.

**Endpoints:** Semantic round-trip fidelity, task success, representation effort, adapter effort and unsupported operations.

**Falsification and limitations:** Loss of required continuous geometry, transition semantics or task utility rejects the proposed representation for that scope. No reduction in total organization effort challenges its comparative value.

**Evidence promotion:** Preserve the current ledger status until a versioned run manifest, raw or authorized abstracted observations, comparator results, uncertainty analysis and negative outcomes are available. Independent replication and system-level evaluation require separate records.

### H02 — IU/FIU Integration Efficiency

**Proposition:** Versioned capability contracts and recursive composition reduce repeated integration cost without weakening admission conditions.

**Traceability:** SC-001, SC-005, SC-006, SC-013, SC-024, SC-027, SC-030; CE-01, CE-04, CE-09, CE-17, CE-20. Reference entry: EX-011–012; EXT-004. Roadmap entry: M1 (dependencies on earlier milestones apply).

**Experiment:** Integrate interchangeable implementations and nested flows into several consumers. Introduce schema, unit, state, effect and permission mismatches. Compare cold integration and later version migration, including Python/SQL bindings.

**Strong baselines:** Typed APIs, conventional adapters, dependency injection and workflow registries with equivalent validation.

**Controls:** Use the same implementation library, documentation, developers or matched developer skill, and independent contract tests.

**Endpoints:** Engineering time, adapter count, lifecycle cost, successful substitutions, false admissions and false rejections.

**Falsification and limitations:** Any prohibited substitution is a safety failure. No meaningful net integration savings at matched utility challenges the efficiency hypothesis.

**Evidence promotion:** Preserve the current ledger status until a versioned run manifest, raw or authorized abstracted observations, comparator results, uncertainty analysis and negative outcomes are available. Independent replication and system-level evaluation require separate records.

### H03 — Generational Production Leverage

**Proposition:** A qualified Mother FIU can produce useful method families more economically than independent method construction in suitable recurring task families.

**Traceability:** SC-007, SC-008, SC-009, SC-012, SC-019, SC-020; CE-05, CE-06, CE-08, CE-12, CE-13, CE-14. Reference entry: EX-005, EX-009; EXT-002. Roadmap entry: M2 (dependencies on earlier milestones apply).

**Experiment:** Generate operation-policy combinations and progressively introduce new constraints and task families. Freeze the mother before held-out evaluation. Count construction, child qualification, maintenance and failed proposals. Compare retained, patched and regenerated children.

**Strong baselines:** Independent methods, parameterized factories and conventional program synthesis using the same task specifications.

**Controls:** Vary demand, family heterogeneity and validation cost; do not credit the mother with pre-existing baseline functionality.

**Endpoints:** Qualified utility, family coverage, cost per qualified method, break-even demand, regression rate and generation latency.

**Falsification and limitations:** No net advantage over the strongest baseline at the declared demand and quality challenges leverage. Correlated defects that erase savings are negative evidence.

**Evidence promotion:** Preserve the current ledger status until a versioned run manifest, raw or authorized abstracted observations, comparator results, uncertainty analysis and negative outcomes are available. Independent replication and system-level evaluation require separate records.

### H04 — Generational Residual Learning

**Proposition:** Cross-child evidence and typed lineage improve localization and repair of shared generational defects.

**Traceability:** SC-010, SC-011, SC-012, SC-013; CE-07, CE-08, CE-09, CE-12. Reference entry: EX-006. Roadmap entry: M4 (dependencies on earlier milestones apply).

**Experiment:** Blind the diagnosis procedure to injected child, mother, resource, evaluator, joint and masked faults. Include clean controls and successful siblings. Compare isolated child, mother, resource and evaluator deltas and selected joint interventions. Requalify on untouched tasks.

**Strong baselines:** Conventional debugging, dependency tracing, independent child repair and a non-learning lineage-aware policy.

**Controls:** Randomize fault location and severity; retain independent ground truth and evaluator controls; cluster by shared cause.

**Endpoints:** Cause-set precision/recall, diagnostic cost, time to containment, repaired utility, false attribution and regression.

**Falsification and limitations:** Failure to distinguish competing causes, unjustified mother repair, or no diagnostic advantage challenges the hypothesis. A shared residual alone is not causal evidence.

**Evidence promotion:** Preserve the current ledger status until a versioned run manifest, raw or authorized abstracted observations, comparator results, uncertainty analysis and negative outcomes are available. Independent replication and system-level evaluation require separate records.

### H05 — Shared Resource Efficiency

**Proposition:** Qualified tool and intermediate-result reuse reduces total lifecycle cost across consumers while preserving correctness and access boundaries.

**Traceability:** SC-014, SC-016; CE-10, CE-11. Reference entry: EX-007–008. Roadmap entry: M3 (dependencies on earlier milestones apply).

**Experiment:** Run related and unrelated consumers over repeated and changing snapshots. Vary resource contracts, freshness, fit windows, versions and access permissions. Compare cold and warm runs and measure invalidation and promotion overhead.

**Strong baselines:** Shared libraries, content-addressed caches and conventional memoization with equally strong access and freshness checks.

**Controls:** Equalize cache capacity, workload order, data snapshots and security requirements; distinguish hits from avoided computation.

**Endpoints:** Actual producer calls, cache hits, end-to-end latency, storage, lifecycle cost, stale reuse and unauthorized access.

**Falsification and limitations:** Any unauthorized or semantically invalid reuse rejects admissibility in that case. No net cost benefit over conventional caching challenges incremental value.

**Evidence promotion:** Preserve the current ledger status until a versioned run manifest, raw or authorized abstracted observations, comparator results, uncertainty analysis and negative outcomes are available. Independent replication and system-level evaluation require separate records.

### H06 — Delta-Aware Controlled Proliferation

**Proposition:** Dependency-aware Delta processing can safely reduce recomputation and requalification during bounded method-family evolution.

**Traceability:** SC-015, SC-016, SC-031; CE-10, CE-11, CE-20. Reference entry: EX-008; EXT-008. Roadmap entry: M3 (dependencies on earlier milestones apply).

**Experiment:** Apply randomized state, method, resource, evaluator and governance changes to versioned dependency graphs. Include missing edges, shared causes, revoked assets and interrupted execution. Compare selective recomputation with a full fresh oracle; enforce generation and evaluation budgets.

**Strong baselines:** Full recomputation and conventional incremental build or dataflow engines with dependency tracking.

**Controls:** Pin versions and input snapshots; count dependency discovery and validation costs; unknown impact must not be silently classified as unaffected.

**Endpoints:** Output equivalence, affected-set recall, unnecessary recomputation, requalification cost, budget violations and unknown-impact handling.

**Falsification and limitations:** Any unsafe reuse, missed material dependency or unauthorized deployment rejects the relevant admissibility claim. No net savings challenges efficiency.

**Evidence promotion:** Preserve the current ledger status until a versioned run manifest, raw or authorized abstracted observations, comparator results, uncertainty analysis and negative outcomes are available. Independent replication and system-level evaluation require separate records.

### H07 — Collective Generational Learning

**Proposition:** Sharing qualified generation and learning capability can improve future task-family utility beyond sharing individual methods.

**Traceability:** SC-017, SC-018, SC-020, SC-029; CE-12, CE-14, CE-19. Reference entry: EX-009; EXT-006. Roadmap entry: M6 (dependencies on earlier milestones apply).

**Experiment:** Assign simulated or consenting independent participants disjoint task families. Compare sharing results, methods, families, generators and generator-learning capability. Evaluate future tasks with a common external oracle. Ablate generation, learning, resource and composition leverage and measure interactions.

**Strong baselines:** Conventional shared repositories, reusable factories, federated collaboration and method retrieval with equivalent resources.

**Controls:** Randomize by participant or family, not individual correlated traces; prohibit unauthorized sharing; keep evaluation tasks isolated.

**Endpoints:** Future qualified utility, cost, contribution diversity, coordination overhead, correlated failures and cross-family transfer.

**Falsification and limitations:** No future benefit after coordination and qualification costs challenges collective leverage. Negative transfer or concentration risk must be reported.

**Evidence promotion:** Preserve the current ledger status until a versioned run manifest, raw or authorized abstracted observations, comparator results, uncertainty analysis and negative outcomes are available. Independent replication and system-level evaluation require separate records.

### H08 — LLM Implicit Generative Intelligence

**Proposition:** Observable LLM behavior may support extraction of transferable method-generation and organization capability into explicit FIUs.

**Traceability:** SC-023, SC-024, SC-025; CE-16, CE-17. Reference entry: EX-010; EXT-005. Roadmap entry: M5 (dependencies on earlier milestones apply).

**Experiment:** Run G0–G6 with real versioned LLMs: frame tasks, elicit observable methods, abstract competing mothers, implement, qualify on unseen combinations, compare and apply controlled feedback. Separate context guidance, external tool integration and parameter training. Test composition and production-organization transfer separately.

**Strong baselines:** Direct LLM, LLM with retrieval/tools, conventional factory or synthesis, and individual method retrieval under matched budgets.

**Controls:** Record model/version, prompts, sampling, tools and costs; prevent evaluation leakage; use independent task authors where feasible; no hidden reasoning required.

**Endpoints:** Held-out utility, transfer coverage, extraction and qualification cost, robustness, abstention, feedback benefit and reproducibility across model runs.

**Falsification and limitations:** Failure of explicit abstractions to generalize beyond demonstrations, or no benefit over matched baselines, challenges the functional hypothesis. No behavioral result establishes internal neural mechanism.

**Evidence promotion:** Preserve the current ledger status until a versioned run manifest, raw or authorized abstracted observations, comparator results, uncertainty analysis and negative outcomes are available. Independent replication and system-level evaluation require separate records.

### H09 — Agent-to-FIU Distillation

**Proposition:** Authorized observable Agent traces can supply durable, reusable IU/FIU assets that transfer to new consumers and tasks.

**Traceability:** SC-028, SC-029, SC-030; CE-18, CE-19, CE-20. Reference entry: EX-011; EXT-006. Roadmap entry: M5 (dependencies on earlier milestones apply).

**Experiment:** Collect consented traces from real agents, extract activity, flow and generation candidates, independently qualify them, and deploy to new authorized consumers. Include failed traces, changing environments and incompatible callers. Test builder extraction separately.

**Strong baselines:** Direct agents, conventional workflow extraction, tool registries and manually authored reusable workflows.

**Controls:** Equalize tool access and task budgets; use observable records only; hold out consumers and task variants; separate extraction from evaluation.

**Endpoints:** Extraction precision, reusable asset coverage, new-consumer success, integration effort, lifecycle cost and permission violations.

**Falsification and limitations:** Failure to transfer beyond source traces or no net benefit challenges the claim. Unauthorized data sharing or effects reject deployment regardless of utility.

**Evidence promotion:** Preserve the current ledger status until a versioned run manifest, raw or authorized abstracted observations, comparator results, uncertainty analysis and negative outcomes are available. Independent replication and system-level evaluation require separate records.

### H10 — Production Organization Learning

**Proposition:** A bounded production policy can learn to improve future qualified intelligence productivity without weakening mandatory governance.

**Traceability:** SC-019, SC-020, SC-021, SC-022, SC-026, SC-027, SC-031, SC-032; CE-13, CE-14, CE-15, CE-17, CE-20. Reference entry: EX-012; EXT-002–003, EXT-007–008. Roadmap entry: M6 (dependencies on earlier milestones apply).

**Experiment:** Compare frozen and adaptive policies for generator selection, granularity, qualification allocation, resource reuse and substrate binding. Use sequential task batches with distribution shifts. Test PL1–PL4 separately and cap recursive depth. Evaluate candidate policy deltas in isolation before independent approval.

**Strong baselines:** Fixed expert policies, conventional adaptive scheduling, optimization and AutoML-style policy search with matched resources.

**Controls:** Freeze authority and evaluation rules; count exploration failures and policy maintenance; preserve a frozen baseline and untouched final evaluation batches.

**Endpoints:** Future qualified utility per full lifecycle cost, adaptation cost, qualification backlog, robustness, governance violations and recovery time.

**Falsification and limitations:** No improvement on future batches after learning costs challenges the hypothesis. Any self-authorized relaxation or mandatory constraint violation rejects the candidate policy.

**Evidence promotion:** Preserve the current ledger status until a versioned run manifest, raw or authorized abstracted observations, comparator results, uncertainty analysis and negative outcomes are available. Independent replication and system-level evaluation require separate records.

## 5. Cross-hypothesis ablations

The four leverage mechanisms G (generation), L (learning), R (resources) and C (composition) should be separated when experimentally meaningful. A full factorial design has sixteen combinations, but some arms may be infeasible because a learning mechanism requires a generator. Use nested or conditional comparisons in those cases; do not invent missing arms. Report interaction effects and avoid double counting savings. Compare against the strongest conventional baseline, not merely an intentionally weak independent implementation.

## 6. Experimental record contract

```yaml
protocol_id: FIU-H08-P01
protocol_version: 0.1.0
hypothesis_ref: H08
status: proposed
claim_refs: [SC-023, SC-024, SC-025]
evidence_refs: []
primary_endpoint: held_out_qualified_utility
practical_margin: null  # must be fixed before confirmatory execution
noninferiority_margin: null
unit_of_analysis: task_family
baseline_refs: []
treatment_refs: []
dataset_split_refs: []
evaluator_version_ref: null
resource_budget_ref: null
authorization_ref: null
stopping_rule: null
uncertainty_method: null
run_manifest_refs: []
result_status: not_run
```

Null fields are unresolved design requirements, not permission to execute an underspecified confirmatory experiment. Record implementation versions, input digests, environment, randomization, observed dependencies, costs, failure traces, evaluator decisions and deviations. Protect confidential data; an abstracted evidence record must retain sufficient provenance for its intended review without granting access to raw private traces.

## 7. MVP sequencing and dependency gates

| Milestone | Primary hypotheses | Exit condition |
|---|---|---|
| M0 — Baselines | All | Reproducible baseline and independent task contracts |
| M1 — Representation | H01, H02 | Semantic fidelity and contract admission tests |
| M2 — Generation | H03 | Qualified child families and versioned lineage |
| M3 — Resources and Delta | H05, H06 | Safe reuse and full-recomputation comparison |
| M4 — Generational learning | H04 | Blinded competing-cause experiments |
| M5 — LLM and Agent distillation | H08, H09 | Real authorized behavior and held-out transfer |
| M6 — Collective productivity | H07, H10 | Future-task comparison with full lifecycle accounting |

A milestone exit is an engineering readiness decision, not proof of its associated hypothesis. H10 governance constraints apply from M0 onward; they must not be deferred until M6. Initial implementation priority remains EX-005, EX-007, EX-010 and EX-011, with synthetic reference kernels preceding real-system experiments.

## 8. Evidence lifecycle and negative results

Maintain separate records for protocol registration, execution, interpretation and review. Use statuses not_run, inconclusive, supported_in_scope, challenged_in_scope and rejected_in_scope for experimental conclusions; these do not replace DEF/ARC/DER/EXP/HYP/OPN evidence classes. Preserve failed runs and contradictory evidence. A revision may narrow scope, change a premise or branch a claim; never overwrite the original result. Report whether replication is a same-environment rerun, independent implementation or independent research team evaluation.

## 9. Governance and research boundaries

All experiments must operate within explicit authorization, resource and recursion limits. Use isolated state, reversible internal deltas where possible and independent qualification before deployment. External effects require separate authorization and reconciliation; a state rollback is not a guarantee of external reversal. Stop on mandatory violations and retain incident evidence. No candidate learning policy may authorize its own relaxation of protected constraints. No ASI conclusion follows from higher throughput or productivity alone.

## 10. Relay invitation and navigation

A useful Relay Piece may reproduce a reference kernel, implement a stronger baseline, supply a counterexample, test a new domain or propose a controlled protocol revision. Report negative results with the same care as positive ones. Prefer a narrow, independently reviewable experiment over an unbounded demonstration of the entire architecture.

- [Claims and Evidence](CLAIMS-AND-EVIDENCE.md)
- [Structural Claims Registry](STRUCTURAL-CLAIMS-REGISTRY.md)
- [Baselines and Related Work](BASELINES-AND-RELATED-WORK.md)
- [Comparative Efficiency Framework](COMPARATIVE-EFFICIENCY-FRAMEWORK.md)
- [Open Residuals and Relay](OPEN-RESIDUALS-AND-RELAY.md)
- [MVP Validation Roadmap](MVP-VALIDATION-ROADMAP.md)
- [Research Boundaries and Governance](RESEARCH-BOUNDARIES-AND-GOVERNANCE.md)
- [Repository README](../README.md)

**Research principle:** Design experiments that can reveal where FIU helps, where it does not, and why. A useful counterexample is a contribution to growing structural intelligence.
