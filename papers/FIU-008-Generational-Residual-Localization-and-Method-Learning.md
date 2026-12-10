# FIU-008 — Generational Residual Localization and Method Learning

**Research program:** Flow Intelligence Units (FIU)  
**Track II:** Generational Intelligence  
**Version:** v0.1.0  
**Status:** Proposed architecture, algorithmic design and testable research hypotheses

![Generational residual localization and learning](../figures/Fig-008-Generational-Residual-Localization-and-Learning.png)

*Figure 8. Proposed feedback architecture: qualified child observations are organized across generation lineages, competing explanations are tested, and controlled changes to child or mother capabilities are independently evaluated. The figure is architectural, not experimental evidence.*

## Abstract

A method generation capability can produce multiple application methods, each of which subsequently encounters its own operating conditions, evidence and failures. When these experiences are retained with explicit generation provenance, they create an opportunity to learn not only the individual methods but also the capability that produced them. This paper proposes Generational Residual Localization (GRL), a process for identifying whether observed residuals are attributable to an application method, its generating FIU, shared resources, composition, evaluation or environmental change. GRL couples differential and generational lineages with multi-granularity localization, Two-Ways CCC qualification and controlled Delta experiments. Its purpose is to select an appropriate learning target rather than automatically propagate every child failure to its mother. The resulting feedback loop may reduce repeated repair, improve future method generation and support collective learning across independently operated method families. The proposed comparative advantage is conditional on reliable provenance, independent qualification, sufficient task diversity and bounded experimentation costs. No empirical performance advantage is claimed in this release.

**Keywords:** FIU, Mother–Child FIU, generational feedback, residual localization, method learning, Two-Ways CCC, CDE, controlled proliferation, collective learning.

## 1. Research motivation

The preceding papers establish the IU as a callable and evaluable capability unit, the FIU as a flow-organized capability, and the Mother–Child relation as an explicit production relationship. A generating FIU can produce a family of methods without necessarily executing them itself. Each child may then be independently deployed, adapted or retired.

This separation creates a new learning opportunity. Conventional repair often starts with the failing application. A generational perspective additionally asks whether the application failure contains evidence about the process that produced the application method. A correction at the generation level may benefit future children, whereas repeated local corrections may consume resources without changing the source of the recurring defect.

The converse matters equally: a defect confined to one child must not unnecessarily destabilize a successful generation capability. The central question is therefore **where to learn**, not merely how to repair.

## 2. Definitions and learning targets

A **residual** is an evidenced discrepancy between an observation and an explicit expectation, constraint, reference or qualification criterion under a stated perspective. A residual may also identify missing evidence; absence of evidence must not be confused with demonstrated failure.

A **generational residual candidate** is a residual whose explanation may involve a generation event or a generating capability. It is not a confirmed mother-level defect.

**Generational Residual Localization (GRL)** is the proposed process of constructing, comparing and testing explanations for residuals across generation relationships, differential versions, composition dependencies and shared resources, in order to identify appropriate intervention and learning targets.

**Generational Method Learning** is a persistent, qualified change to a method generation capability, supported by evidence from generation or application experience. Recording a failure, editing a prompt or producing a new candidate does not by itself establish learning.

A Mother FIU and Child FIU are relative roles. A child that generates further methods can act as a mother in another event. Multiple generating sources may participate in a single event. A generation relation does not establish ownership, runtime dependence or causal responsibility for every subsequent failure.

## 3. Residual taxonomy and competing explanations

| Residual class | Candidate explanation | Candidate intervention |
|---|---|---|
| Local application | Child-specific decision or parameter | Child Delta |
| Generation | Repeated omission in a generation rule or selection strategy | Mother Delta |
| Composition | Incompatible interfaces or coordination | Composition repair |
| Resource | Shared tool, stale intermediate result or data defect | Resource repair and invalidation |
| Qualification | Weak oracle, leakage or incorrect acceptance criterion | Independent evaluator repair |
| Environment | Distribution shift or changed constraints | Reframe, specialize or abstain |
| Evidence | Missing provenance or inadequate observations | Active observation |
| Objective | Conflicting or incorrectly specified goals | Authorized requirement review |

These categories are non-exclusive. A single incident may require several interventions. The same symptom can arise from different mechanisms, and different symptoms can arise from one mechanism. Shared ancestry is a useful search index, not proof of causality.

## 4. Evidence and provenance contract

A minimum residual record should identify the affected capability version, execution instance, generation event where known, expected and observed behavior, perspective, operating context, evidence references, relevant resource versions and qualification criterion. It should preserve uncertainty and distinguish observations from proposed explanations.

```yaml
residual_id: R-017
child_version: child-B@1
execution_id: run-041
generation_event: GE-009
mother_versions: [generator@1]
perspective: temporal-data-integrity
criterion: no_future_information
observation: future_information_detected
status: observed
resource_versions: [split-tool@2, dataset@4]
evidence_refs: [audit-041]
candidate_explanations:
  - generation_rule_omission
  - shared_split_tool_defect
  - child_specific_override
qualification_status: pending
```

This illustrative record is not a normative schema. SPEC-009 and SPEC-010 will define the proposed interfaces. Evidence references should resolve to authorized, versioned records. Sensitive execution data may remain local while appropriately minimized evidence summaries are shared.

## 5. Dual-lineage localization

Differential Lineage records transformations between capability versions; Generational Lineage records production events. The two answer different questions:

- What changed between a successful and a failing version?
- Which generation capability and context produced the failing method?

A residual query begins at an execution record, identifies the exact child version, inspects its differential ancestors, and retrieves relevant generation events. Composition and resource dependencies are then consulted to identify alternative shared causes. A candidate mother-level explanation should be compared with sibling methods that succeed under comparable conditions, not only with failing siblings.

The underlying provenance can be a typed event graph. Differential Trees may serve as task-specific organizational projections for localization. Multi-parent generation and merges must not be forced into a single-parent tree that loses provenance. Historical generation events remain immutable even when a newer mother version is accepted.

## 6. Multi-granularity and generational relay

GRL uses the coarsest resolution sufficient for the current diagnosis. It can move from a whole-flow discrepancy to a subflow, node, edge, resource or qualification decision. If local evidence is insufficient, it can relay upward to a generating FIU or across to a shared dependency.

Composition Relay changes the resolution of the capability under investigation. Generational Relay changes the production level under investigation. Perspective Relay changes the comparison criterion. Substrate Relay examines whether the same capability behaves differently under another implementation. These relays can cooperate but should remain distinguishable in the evidence record.

A relay must have a reason, an expected information gain and a bounded cost. Recursively ascending to every ancestor is neither necessary nor desirable. Unresolved residuals may be archived with explicit uncertainty rather than forcing an unsupported diagnosis.

## 7. Two-Ways CCC qualification

The proposed use of Two-Ways CCC is to organize supporting and opposing structural evidence for candidate explanations. The forward direction asks which shared generation structures, constraints or omissions are consistent with the observed residual. The reverse direction searches for counterexamples, successful siblings, alternative causes and conditions under which the explanation should fail.

For example, a candidate explanation may be a Boolean combination of structural conditions: a generation rule omits temporal ordering AND a task requires chronological separation AND no downstream guard corrects the omission. A sibling with a downstream guard may succeed without disproving the conditional explanation.

This is an application of the existing SI research direction, not a claim that structural similarity alone provides causal inference. A qualified explanation requires appropriate intervention or other independent evidence. Confidence scores may prioritize tests, but they are not calibrated probabilities unless calibration has been established.

## 8. Controlled Delta experiments

CDE provides a proposed engineering mechanism for isolating changes in a state-container and evaluating reversible Deltas. A GRL experiment should pin the baseline mother, child, resources, evaluator and task context; change a specified target; record the resulting generation or execution; and compare independently qualified outcomes.

Useful intervention arms include a child-only repair, a mother-only repair followed by regeneration, a shared-resource repair and an unchanged baseline. Where interactions are suspected, a small factorial experiment may be appropriate. A change in evaluator should be separately tracked and should not be allowed to redefine success retrospectively.

Rollback applies to version selection and controlled internal state. External side effects may not be reversible; experiments involving such effects require sandboxing or explicit authorization. Accepted changes create new versions and do not overwrite historical evidence.

## 9. Proposed localization and learning algorithm

```text
INPUT: residual records, lineage graph, dependency graph,
       qualification policy, experiment budget
1. Validate provenance and observation quality.
2. Group comparable residuals by perspective and context.
3. Retrieve successful and failing comparison cases.
4. Propose local, generational, resource and other explanations.
5. Search for supporting evidence and counterexamples.
6. Rank feasible interventions by expected information gain,
   expected utility, risk and total cost.
7. Run bounded controlled Delta experiments.
8. Independently qualify changed and regenerated methods.
9. Accept, branch, reject or defer each candidate change.
10. Archive evidence, residuals and lineage events.
11. Evaluate transfer on held-out tasks and monitor regression.
OUTPUT: qualified changes, unresolved residuals, evidence,
        updated learning and generation records
```

The algorithm is a research skeleton, not a completed runtime. Candidate ranking may initially be human-assisted or use a simple heuristic. Learning the localization policy itself is a later meta-method research direction.

## 10. Forward generation and backward learning

The forward flow is requirement framing, candidate generation, qualification, artifact registration and application. The backward flow is observation, residual extraction, evidence organization, explanation testing and controlled generation-method improvement.

A newly accepted mother version can produce future children under a revised generation strategy. Existing children remain pinned to their own qualified versions unless a migration is explicitly selected. A critical defect may trigger quarantine or requalification of affected children, but ancestry alone is insufficient to determine the impact set.

A feedback loop is considered closed only when evidence of the intervention and its downstream effects returns to the learning record. An unresolved or rejected change is also valuable learning evidence. The system should preserve negative results to reduce repeated unsuccessful experiments.

## 11. Bottom-up example: temporal validation methods

Consider a Mother FIU that generates data-validation methods for several synthetic time-series tasks. Child A validates a forecasting dataset, Child B validates a rolling-window dataset, and Child C validates an event-trigger dataset. A and B fail a temporal leakage audit; C passes because it has an independent chronological guard.

Three explanations are proposed: the mother omits a required temporal constraint, a shared split tool violates its contract, or each failing child independently overrides the correct rule. The following experiment is illustrative, not executed:

| Arm | Intervention | Diagnostic purpose |
|---|---|---|
| A0 | No change | Establish reproducible baseline |
| A1 | Repair Child A and B individually | Measure local repair cost and effectiveness |
| A2 | Add temporal constraint to mother and regenerate | Test generation-level explanation |
| A3 | Replace shared split tool with independently checked implementation | Test resource-level explanation |
| A4 | Combine A2 and A3 if justified | Test interaction |

All arms use the same independent leakage oracle and held-out task family. Child C is included in regression testing. If A3 alone resolves the problem, a mother repair may be unnecessary. If A2 produces qualified methods across new tasks while A3 does not, evidence supports the generation-level explanation under the tested conditions. If neither succeeds, the explanation set must be expanded.

The experiment should retain the cost of failed candidates, human review, resource preparation and qualification, rather than count only successful repairs.

## 12. Shared resources and Delta-aware learning

Mother and child FIUs may share tools, intermediate results, structural indexes, qualification suites and method libraries. These assets can reduce the cost of testing competing explanations, but shared resources can also create correlated failures.

Reuse is permitted only when resource identity, version, input contract, perspective, dependencies and validity scope are compatible. A Delta affecting one subflow may leave earlier intermediate results valid; this must be established through dependency and semantic checks. Unaffected results can be reused, affected results must be recomputed, and uncertain results require validation or conservative invalidation.

A successful child-local repair may be promoted into a shared resource or generation rule after broader qualification. Conversely, a common rule may be specialized when a task family requires different behavior. Resource promotion is not equivalent to mother-level learning, although the two may cooperate.

## 13. Comparative efficiency and break-even conditions

Let N denote the number of comparable child methods requiring repair or future generation. Let c_L be the average fully accounted local repair cost, C_G the cost of diagnosing and changing the mother, c_R the average cost of regeneration and requalification, and C_M the additional migration and maintenance cost. A simplified comparison is:

```text
Local strategy:       C_local = N * c_L
Generational strategy: C_gen = C_G + N * c_R + C_M
```

If c_L exceeds c_R, the generational strategy is cheaper when N exceeds (C_G + C_M)/(c_L - c_R), assuming equivalent qualified utility and constant marginal costs. If these assumptions fail, use task-specific costs and quality-adjusted outcomes instead.

For illustration, with c_L = 100, C_G = 400, c_R = 35 and C_M = 120, the strict cost advantage begins at N = 9. These are hypothetical cost units, not measurements. A small family, high requalification cost or unstable generation mechanism can favor local repair.

The four proposed leverage mechanisms are generational reuse of production capability, learning from shared evidence, resource reuse and composition reuse. Their benefits may overlap; experiments must avoid double counting savings.

## 14. Four application perspectives

| Domain | Child residual | Possible generation-level learning |
|---|---|---|
| Calling Paths / AI Coding | Repeated omission of dependency tests | Improve path generation and test-selection strategy |
| Method Learning | Candidate family violates a shared constraint | Improve proposal framing or qualification routing |
| Market Informetrics | Patterns fail under a changed regime or leakage audit | Improve normalization, framing or candidate generation; distinguish market intervention from generator defect |
| Trajectory Channel Intelligence | Generated channels violate clearance or continuity | Improve cross-section or channel construction strategy while preserving continuous geometry semantics |

These are conceptual mappings. Domain-specific validators remain indispensable. A profitable historical pattern is not evidence of future trading performance, and a geometrically valid trajectory is not automatically safe for deployment.

## 15. LLM and Agent integration

LLMs may assist with explanation generation, comparison of traces, abstraction of common repairs and proposals for mother-level changes. An Agent Builder may serve as a candidate Mother FIU when its generation process and resulting artifacts can be identified and evaluated.

Agent-to-FIU distillation should begin with observable actions, state transitions, tool calls and independently verified outcomes. A plausible verbal explanation is not sufficient evidence of the actual internal mechanism. Extracted generation strategies should be tested on unseen tasks against direct LLM and conventional Agent baselines.

The hypothesis that LLMs implicitly learn reusable mother methods remains distinct from the engineering claim that explicit FIUs can be extracted from behavior. Successful behavioral distillation would support the latter without proving internal architectural isomorphism. Fast in-context adaptation must also be distinguished from persistent capability learning.

## 16. Collective generational learning

Different teams may operate child methods in different environments while sharing qualified residual summaries, generation contracts, counterexamples, resource improvements and controlled Delta results. A shared mother capability can then be improved using evidence beyond the experience of any individual team.

A contribution should identify its provenance, applicable perspective, limitations and reproducibility conditions. Independent teams may retain competing mother versions rather than converge prematurely on one universal strategy. Shared evidence should not require unrestricted sharing of private execution data.

The objective is to move from isolated repair to collectively accumulated repair, and from collectively accumulated repair to learning the mechanisms that produce methods. Comparative efficiency must be measured against the coordination, privacy, integration and verification costs introduced by collective participation.

## 17. MVP validation protocol

Begin with a small synthetic task family and deterministic independent validators. Use a fixed generator version, a versioned resource library and explicit generation events. Introduce known defects at child, mother and resource levels, including mixed defects and negative controls. Randomize or balance task assignments and keep held-out tasks separate from diagnosis and repair.

Compare direct LLM repair, conventional Agent repair, reusable FIU repair and growing Mother–Child FIU repair under comparable model, tool, human-review and compute budgets. Record diagnosis accuracy, false mother-attribution rate, repair success, held-out transfer, regression rate, total cost, time to qualified change and resource reuse. Report repeated trials, variability and unresolved cases. Avoid using the same generator as the sole evaluator of its own products.

The initial implementation need not include a universal runtime. A versioned manifest, execution logs, dependency records, simple differential projections and a controlled experiment harness are sufficient to investigate the central hypotheses.

## 18. Testable hypotheses and falsification

| Hypothesis | Supporting result | Result challenging the hypothesis |
|---|---|---|
| H04: cross-child residual aggregation improves mother learning | Better held-out generation after controlled feedback | No gain or increased regression at equal budget |
| H03: generation capability improves family production efficiency | Lower cost per qualified method at comparable quality | Setup and requalification costs dominate |
| H05/H06: resource and Delta reuse improve efficiency | Lower total cost with no material validity loss | Stale results or invalidation costs erase gains |
| H07: shared generation learning improves collective efficiency | Transfer across independently operated task families | Coordination costs or negative transfer dominate |

These identifiers refer to the repository-level hypothesis registry. Local experiments should specify thresholds, sample sizes and stopping criteria before evaluation. Negative results should narrow the applicable scope rather than be discarded.

## 19. Governance and research boundaries

Recursive feedback can amplify both useful improvements and defects. Mother-level changes may have a wider prospective impact than local repairs. The system therefore needs independent qualification, bounded generation depth, explicit budgets, permission isolation, version pinning, regression checks and authorized deployment decisions.

A generator must not silently weaken its own acceptance criteria or expand its permissions to improve a productivity metric. Qualification capacity must scale alongside generation capacity. Human review is appropriate for high-impact changes, unresolved objective conflicts and external side effects.

The industrialization analogy concerns the organization of production and learning, not an established path to ASI. This paper proposes a mechanism for improving the means of method production; it does not establish autonomous recursive self-improvement or guarantee superior intelligence.

## 20. Conclusion and relay invitation

Generational Residual Localization extends method learning from individual application methods to the mechanisms that produce them. Its essential contribution is a disciplined choice of learning target across differential, generational, composition and resource relationships. Forward generation creates qualified candidate capabilities; backward learning uses their experience to test and improve the production mechanism.

The proposed comparative advantage is not that every problem should be repaired at the mother level. It is that a growing intelligence system can investigate whether a recurring problem is more efficiently resolved locally, collectively or at its generational source.

> Learn the child when the residual is local. Learn the mother when evidence qualifies a shared generational cause. Learn the localization method when the choice itself repeatedly fails.

This closes Track II and prepares Track III: the multi-plane organization and shared resource mechanisms required for collective generational learning. Researchers are invited to contribute counterexamples, independent validators, controlled experiments and alternative localization strategies.

### Repository connections

- [FIU-005 — Dual-Level Method Intelligence](FIU-005-Dual-Level-Method-Intelligence.md)
- [FIU-006 — Mother–Child FIU and Recursive Generation](FIU-006-Mother-Child-FIU-and-Recursive-Generation.md)
- [FIU-007 — Differential and Generational Lineages](FIU-007-Differential-and-Generational-Lineages.md)
- [FIU-009 — Multi-Plane Organization](FIU-009-Multi-Plane-Organization-of-Intelligence-Units.md)
- [SPEC-008 — Delta-Aware Reuse](../specs/SPEC-008-Delta-Aware-Reuse-and-Controlled-Evolution.md)
- [SPEC-009 — Qualification, Evidence and Residual Interfaces](../specs/SPEC-009-Qualification-Evidence-and-Residual-Interfaces.md)
- [SPEC-010 — Generational Feedback](../specs/SPEC-010-Generational-Feedback-and-Collective-Learning.md)
- [EX-006 — Mother Method Repair](../examples/EX-006-Generational-Residual-and-Mother-Method-Repair.md)
- [EX-009 — Collective Learning Leverage](../examples/EX-009-Collective-Learning-Leverage-Experiment.md)
- [Testable Hypotheses](../research/TESTABLE-HYPOTHESES.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

### Inherited research directions

This proposal draws on the SI research program's [Method Evolution and Transfer](https://github.com/sizhet/Method-Evolution-and-Transfer), [Dynamic Growing Method Learning and Iterative Localization](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization), [Growing Rule and Method Intelligence](https://github.com/sizhet/Growing-Rule-and-Method-Intelligence), and [Residual and Directional Intelligence](https://github.com/sizhet/Residual-and-Directional-Intelligence). These are research connections, not independent empirical validation. A systematic comparison with causal diagnosis, program repair, provenance, incremental computation and meta-learning is reserved for the repository's related-work document.

*Release note: Figure 8 and forward references are planned repository assets. All examples, cost values and algorithmic interfaces in this paper are illustrative or proposed unless explicitly stated otherwise.*
