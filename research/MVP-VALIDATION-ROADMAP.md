# MVP Validation Roadmap

**Research program:** Flow Intelligence Units (FIU)  
**Release:** v0.1.0  
**Status:** Proposed engineering and validation roadmap; not a completed system

## 1. Purpose and scope

The FIU program investigates whether intelligence capabilities can be organized, generated, composed, qualified, reused and improved as durable assets. This roadmap translates that proposition into bounded engineering experiments. It prioritizes bottom-up construction, independently inspectable evidence, and inheritance of established mechanisms rather than a new general-purpose platform.

![Growing intelligence production and MTE pathways](../figures/Fig-020-Growing-Intelligence-Production-and-MTE-Pathways.png)

*Figure 20. Candidate long-term architecture. The MVP implements selected mechanisms, not the entire architecture or an ASI system.*

The reference laboratories in `examples/` and `extensions/` provide starting fixtures. Their bounded executable checks do not establish production readiness, autonomous learning, or comparative superiority. The evidence ledger governs the status of each result. All acceptance gates below are proposed and remain pending until recorded evidence supports them.

## 2. Stage map

| Stage | Deliverable | Hypotheses | Principal dependency |
|---|---|---|---|
| M0 | Reproducible baseline and measurement harness | H01–H10 | Task contracts |
| M1 | Typed IU/FIU registry and callable flow | H01, H02 | M0 |
| M2 | Versioned mother and child method family | H03 | M1 |
| M3 | Shared resources and dependency-aware recomputation | H05, H06 | M1; M2 for family tests |
| M4 | Controlled generational diagnosis and repair | H04 | M2, M3 |
| M5 | Observable LLM and agent distillation | H08, H09 | M0–M2; M3/M4 for growing variants |
| M6 | Comparative collective production learning | H07, H10 | Relevant qualified M2–M5 assets |

```mermaid
flowchart TD
    M0[ M0 Baselines ] --> M1[ M1 IU/FIU contracts ]
    M1 --> M2[ M2 Mother-child production ]
    M1 --> M3[ M3 Resource and Delta reuse ]
    M2 --> M4[ M4 Generational learning ]
    M3 --> M4
    M2 --> M5[ M5 LLM and agent distillation ]
    M4 --> M6[ M6 Collective production learning ]
    M5 --> M6
    M6 -. qualified policy revision .-> M2
    M6 -. qualified resource revision .-> M3
```

This is a dependency map, not a calendar or mandatory serial schedule. Governance and independent evaluation apply throughout. A failed hypothesis does not block unrelated research; it blocks claims and deployment decisions that require that hypothesis.

## 3. Minimal implementation architecture

Start with a local Python runtime, SQLite metadata store, immutable fixture files and a command-line test harness. These are suggested defaults, not required substrates. Use ordinary typed functions, established workflow libraries, dependency tracking and database transactions where adequate. No distributed scheduler, vector database, custom language, autonomous agent swarm or model training is required for the first four stages.

Maintain three logical views over versioned records:

- Composition Plane: component slots, contracts, bindings and actual calls.
- Generational Plane: generator versions, generation events, child artifacts and feedback.
- Resource Plane: resource versions, actual dependencies, authorization and reuse decisions.

Differential lineage crosses these views. A single relational database is sufficient initially. Immutable artifact versions and execution receipts remain distinct from mutable aliases. Store large payloads outside the registry with integrity references. Do not treat the database as a security boundary by itself.

A suggested implementation layout, to be created only when implementation begins:

```text
implementation/
  README.md
  fiu_mvp/       # contracts, registry, runtime, generation, resources, evaluation
  tests/         # contract, regression, adversarial and integration tests
  fixtures/      # versioned discovery, development and held-out tasks
  experiments/   # baseline and intervention runners
  evidence/      # manifests, metrics, failures and review records
```

## 4. M0 — Baselines and measurement

**Objective.** Establish a trustworthy comparison before introducing FIU-specific organization.

**Inputs:** task-family manifests, semantic contracts, fixture splits, resource limits and evaluator versions. **Outputs:** repeatable baseline runs, qualification decisions, cost ledgers and failure records.

Implement native task solutions and strong conventional alternatives: typed adapters, ordinary factories, established caching and incremental recomputation, and conventional workflow orchestration where relevant. Preserve both successful and unsuccessful attempts. Pin seeds, runtime versions, model identifiers where applicable, and data snapshots. Separate discovery, development and held-out tasks by meaningful task family or source rather than merely random rows when leakage is possible.

**Acceptance:** a clean checkout can reproduce deterministic baseline outputs; invalid inputs and deliberate defects are detected; all attempted work is accounted for; evaluator rules and practical effect margins are fixed before comparative runs. Record uncertainty and repeated-run variance for stochastic systems. A baseline with unresolved correctness defects is not an admissible efficiency comparator.

**Handoff:** reusable task contracts, evaluator adapters, baseline manifests and measurement schema. See `BASELINES-AND-RELATED-WORK.md`, `TESTABLE-HYPOTHESES.md` and SPEC-012.

## 5. M1 — IU/FIU representation and composition

**Objective.** Test whether explicit capability contracts and flow organization preserve domain semantics and reduce integration effort.

Implement stable IU identity, contract versions, implementation bindings, call requests and receipts. Distinguish flow schema, instance, execution trace and family. Support linear and conditional flows first; add bounded parallelism and recursion only when demanded by a fixture. Represent continuous trajectory geometry through a qualified numerical adapter rather than pretending that every flow is a discrete path.

Use EX-001–004 as domain probes. Compare native implementations and conventional typed adapters against FIU bindings. Measure integration effort, adapter count, semantic failures, trace completeness and lifecycle overhead. Exercise node, transition, subflow and whole-flow granularity; whole-flow qualification must not be inferred from component qualification.

**Acceptance:** equivalent outputs and mandatory effects for declared fixtures; rejection of incompatible units, versions, permissions and unknown contracts; bounded execution and auditable receipts. Any claim of integration advantage additionally requires the H02 comparison margin. Semantic equivalence alone is a feasibility result.

**Handoff:** registry, callable interface, composition manifests and qualification fixtures. SPEC-001–003 and SPEC-009 are the primary contracts.

## 6. M2 — Mother–child method production

**Objective.** Establish explicit generation capability as a reusable asset distinct from application methods.

Start with EX-005 and its small missing-aware aggregation family. Implement an MG-FIU that emits versioned method artifacts, a registry that preserves generation events, and AM-FIU bindings that execute independently qualified children. GM-FIU is reserved for application methods that generate plans, paths or actions at runtime; a generated method need not be generative.

Compare independently authored methods, a strong conventional parameterized factory, and the FIU-organized factory using equivalent task contracts. Count generator construction, child generation, qualification, integration, maintenance and failed candidates. Sweep demand size and task heterogeneity. Preserve old child bindings when the mother changes.

**Acceptance:** multiple children generated under bounded budgets; each child separately qualified; unsupported requests abstain; mother revisions do not silently replace deployed children; generation and differential events remain distinguishable. H03 requires net lifecycle advantage against the strong factory, not merely fewer source lines.

**Handoff:** versioned mother, child family, generation ledger and independent qualification harness. See SPEC-004–005 and EX-005.

## 7. M3 — Shared resources and Delta-aware reuse

**Objective.** Reduce redundant work without changing qualified semantics or violating resource boundaries.

Use EX-007 and EX-008. Begin with shared tools and immutable intermediate results. Implement explicit resource contracts, actual dependency records, snapshot-aware keys, reuse admission and invalidation. Test exact reuse first; approximate reuse is a separate extension requiring qualified tolerances and downstream permission.

Run independent computation, conventional memoization, established incremental computation and FIU resource-plane variants. Intervene on downstream thresholds, encoder versions, input snapshots and sharing scopes. Include unrelated method families that can share a resource and related children that cannot.

**Acceptance:** every incremental result agrees with full recomputation under the declared contract; affected or unknown dependencies are not silently reused; unauthorized, stale or revoked resources are denied; historical bindings remain reproducible. Measure validation, indexing, storage and invalidation costs, not just cache hits. A wrong reuse decision fails the correctness gate regardless of speed.

**Handoff:** resource registry, dependency graph, reuse evaluator and Delta experiment harness. See SPEC-006–008 and EX-007–008.

## 8. M4 — Generational residual localization

**Objective.** Determine when to repair a child, mother, shared resource, evaluator, framing or localization policy.

Extend EX-006 with hidden defect labels and independently authored challenge cases. Include clean, local, shared, joint and masked defects. Compare local repair, conventional provenance-assisted debugging and cross-plane diagnosis. Use controlled CDE branches with fixed snapshots and an evaluator not modified by the candidate repair. Preserve competing explanations until evidence distinguishes them.

Use Two-Ways CCC to express mandatory positive conditions and exclusion conditions. Unknown evidence is not affirmative qualification. Compare selective repair, mother revision and selective regeneration on both affected and previously successful children. Count correlated residuals separately from independent task families.

**Acceptance:** diagnosis evaluated against hidden labels; repairs pass independent regression and fresh-task tests; no silent loss of previously qualified behavior; inconclusive cases remain inconclusive. A repaired child does not prove the proposed causal attribution. Report diagnosis accuracy, repair cost, false attribution and defect propagation separately.

**Handoff:** residual records, controlled intervention runner, migration decisions and versioned repair policy. See SPEC-009–010 and EX-006.

## 9. M5 — Active LLM and agent distillation

**Objective.** Test whether observable model or agent behavior can be distilled into durable, transferable IU/FIU assets.

### M5a — LLM active distillation

Follow EX-010 and EXT-005: G0 frame task families and independent evaluators; G1 collect individual model-produced methods; G2 abstract a candidate mother; G3 express it as an explicit FIU; G4 test unseen tasks; G5 compare direct LLM, conventional prompting or workflow optimization, and FIU-assisted variants; G6 apply controlled residual-driven revision and repeat evaluation on fresh tasks.

Use actual model calls only in this stage, with consent and a defined cost ceiling. Record model version, prompts, tool access, sampling configuration, observable outputs and token costs. Do not request or infer private reasoning. Distinguish in-context adaptation, external persistent assets and parameter learning. No behavioral experiment alone establishes an internal neural mother-method mechanism.

### M5b — Agent-to-FIU distillation

Follow EX-011 and SPEC-011. Capture permitted observable action traces; localize reusable activities or flows; abstract contracts; implement and qualify candidates; bind them to new authorized callers. Compare ordinary reusable workflows and strong agent orchestration with extracted FIUs. A builder is only a candidate MG-FIU until its generation capability is qualified across a task family.

**Acceptance:** fresh-task and cross-caller evidence, explicit abstention, scoped authorization, trace provenance and full cost accounting. Test malicious or malformed trace content as untrusted data. No live external effects are needed initially. Simulated agents and hand-authored demonstrations remain reference evidence, not actual distillation results.

**Handoff:** qualified extracted assets, adapters, reproducible experiment manifests and residual feedback. If model or agent access is unavailable, retain M5 as pending; do not relabel synthetic fixtures as live experiments.

## 10. M6 — Collective production learning

**Objective.** Compare sharing results, methods, method families, generation capabilities and generation-learning capabilities (CL1–CL5).

Start with isolated local participants and versioned contribution manifests; federated deployment is optional. Compare fixed policies with controlled learning of generator selection, granularity, resource reuse and qualification routing. Use EX-009, EX-012 and the comparative efficiency framework. Evaluate the four leverage mechanisms G/L/R/C in meaningful factorial or nested comparisons. Do not force infeasible combinations into a factorial design.

Measure qualified utility, total lifecycle cost, time to qualified delivery, failure correlation, contribution review cost and learning investment. Evaluate future task batches not used to choose the policy. Compare with strong conventional collaborative and adaptive systems. Include small-demand, high-coordination-cost and distribution-shift scenarios where sharing may be disadvantageous.

**Acceptance:** reproducible contribution lineage, permission-preserving reuse, independent review, and a held-out comparison of fixed versus revised policies. H07/H10 require practically meaningful net future improvement after learning and governance costs. Negative or inconclusive results are legitimate research deliverables.

**Handoff:** collective experiment ledger, production policy versions and qualified or rejected policy revisions. Higher-order generator production, IIA and IDA remain optional subsequent research, not prerequisites for MVP completion.

## 11. Integrated vertical slice

EX-012 is the integration target, not a substitute for stage-specific tests. A small market-curve task family can exercise shape versus magnitude normalization, a versioned mother, reusable intermediate vectors and independent semantic qualification. Use synthetic or properly licensed historical inputs, with time-respecting splits and no future leakage. This is a method-production experiment, not evidence of profitable trading.

The minimal sequence is: frame demand → localize candidate capability → generate or bind method → qualify → authorize → execute → record evidence and residual → propose bounded revision → requalify → compare future performance. Preserve the original version and a full-recomputation control. Add real LLM and agent adapters only after the deterministic path is stable.

## 12. Acceptance and evidence contract

Each stage has separate functional, comparative and governance gates. Functional success does not imply a comparative advantage. Mandatory governance failures cannot be compensated by aggregate utility. Use statuses `pending`, `pass`, `fail`, `inconclusive` and `not_applicable` with reasons. A stage may yield useful evidence even when its advantage hypothesis fails.

```yaml
stage_id: M3
run_id: example-pending-001
status: pending
hypotheses: [H05, H06]
artifact_versions: []
fixture_manifest_ref: null
baseline_run_refs: []
evaluator_version_ref: null
qualification_policy_ref: null
practical_effect_margin: null
metrics:
  qualified_utility: null
  lifecycle_cost: null
  invalid_reuse_count: null
  uncertainty_ref: null
gates:
  functional: pending
  comparative: pending
  governance: pending
evidence_refs: []
residual_refs: []
reviewer_ref: null
limitations: [Illustrative unexecuted record]
```

This is a proposed stage-level manifest referencing the existing execution, evidence and experiment contracts, not a replacement for them. Preserve raw observations and versioned evaluation results. Reviewers should be independent of the candidate-generation decision wherever feasible; otherwise disclose the limitation.

## 13. Cost, governance and stopping rules

Use SPEC-012's qualified utility divided by lifecycle cost, with generation, qualification, integration, execution, organization, learning, maintenance and governance costs. Report resource units separately when conversion weights are disputed. Predeclare budgets, practical margins, sample sizes and stopping criteria before formal runs. Report all failed candidates and aborted experiments. Avoid repeated tuning on the held-out set.

Bound recursion, candidate count, elapsed time, tool privileges and total expenditure. Reserve shared budgets atomically if concurrent execution is introduced. Stop on unauthorized effects, uncontained integrity failures or exhausted budgets. Internal rollback does not undo external effects; reconcile uncertain execution receipts before retrying. Governance policy revisions require authorized review, not self-approved relaxation.

## 14. Relay delivery and priority

| Priority | Entry | Minimal independently useful result |
|---|---|---|
| First | EX-005 / M2 | Versioned mother and independently tested children |
| First | EX-007 / M3 | Correct shared-result reuse versus conventional cache |
| Next | EX-006 / M4 | Blinded defect localization and controlled repair |
| Next | EX-010 / M5a | Actual LLM experiment on unseen task families |
| Next | EX-011 / M5b | Actual agent extraction and cross-caller qualification |
| Integration | EX-012 / M6 | Comparable production ledger and policy intervention |

M0 and relevant M1 contracts precede these priorities. The entries align with the candidate FIU-RP program in `OPEN-RESIDUALS-AND-RELAY.md`; no new relay numbering is introduced. Each contribution should include source, setup instructions, fixture provenance, baseline, evaluation rules, raw results, limitations, counterexamples and a proposed next residual. A negative result should be archived rather than discarded.

## 15. Navigation and release boundary

- [Claims and evidence](CLAIMS-AND-EVIDENCE.md)
- [Structural claims registry](STRUCTURAL-CLAIMS-REGISTRY.md)
- [Testable hypotheses](TESTABLE-HYPOTHESES.md)
- [Baselines and related work](BASELINES-AND-RELATED-WORK.md)
- [Comparative efficiency framework](COMPARATIVE-EFFICIENCY-FRAMEWORK.md)
- [Open residuals and relay](OPEN-RESIDUALS-AND-RELAY.md)
- [Research boundaries and governance](RESEARCH-BOUNDARIES-AND-GOVERNANCE.md)
- [Implementation entry](../implementation/README.md)
- [Relay entry](../relay/README.md)

Release v0.1.0 is a specification-first research release. This roadmap proposes engineering milestones, not a delivery schedule or a claim that M0–M6 have been completed. Full system validation, independent replication and comparative performance measurement remain future work.

**Research principle:** Build the smallest qualified intelligence production loop; inherit its durable assets; expand only when comparative evidence and governance justify the next step.
