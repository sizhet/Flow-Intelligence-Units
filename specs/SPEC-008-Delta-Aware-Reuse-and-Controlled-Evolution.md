# SPEC-008 — Delta-Aware Reuse and Controlled Evolution

**Research program:** Flow Intelligence Units (FIU)  
**Version:** v0.1.0  
**Status:** Proposed engineering specification; not a validated implementation  
**Dependencies:** SPEC-001 through SPEC-007

## 1. Purpose and normative language

This specification connects reversible state-container computation, differential lineage, generational lineage, and shared resource management. Its purpose is to reduce unnecessary recomputation and requalification while preserving the correctness, authority, and evidential integrity of evolving intelligence capabilities.

MUST denotes a requirement for conformance to the proposed profile; SHOULD denotes a recommended practice with documented exceptions; MAY denotes an optional capability. These requirements are research proposals, not claims of demonstrated performance.

![Delta-aware reuse and resource evolution](../figures/Fig-011-Delta-Aware-Reuse-and-Resource-Evolution.png)

*Figure 011. Differential change, dependency-aware reuse, and qualified resource evolution. The figure is a planned repository asset.*

## 2. Scope and fundamental distinctions

A Delta is a typed, bounded description of a change relative to an identified base version or state. It MAY concern a method, flow schema, implementation, resource, policy, evaluator, or execution state. A Delta is not necessarily a small textual patch: its semantic consequences may be extensive.

The system MUST distinguish:

- **State Delta:** a change to a particular execution state.
- **Structural Delta:** a change to an IU/FIU schema, contract, or composition.
- **Method Delta:** a change to application or generation behavior.
- **Resource Delta:** a change to a resource or its admissible use.
- **Evaluation Delta:** a change to an evaluator, threshold, or qualification scope.
- **Governance Delta:** a change to permissions, obligations, or deployment policy.

One proposal MAY contain several typed changes. Their combined effects MUST be considered. A small Delta MUST NOT be assumed to have a small impact.

## 3. Identity and version invariants

Every committed artifact version MUST have an immutable reference. A mutable alias such as `latest` MUST be resolved before an experiment or execution is recorded. A Delta MUST identify its exact base and target object type. Committing a change creates a new version rather than rewriting historical evidence.

Differential events record derivation; generation events record production. A generated patch MAY require both event types. Neither relation establishes an actual runtime dependency. Composition and resource-use records remain independently maintained under SPEC-005 through SPEC-007.

Unknown provenance MUST be represented explicitly. Missing dependency information MUST NOT be interpreted as evidence of independence.

## 4. Delta contract

The following YAML is illustrative, not a machine-readable schema.

```yaml
delta_id: delta:normalizer:017
base_ref: method:normalizer@1.2.0
target_kind: method
change_kind: method
operations:
  - path: /missing_value_policy
    op: replace
    expected: interpolate
    value: reject_window
preconditions:
  - base_digest_matches
  - authorized_change
claimed_write_set: [missing_value_policy]
claimed_read_set: [window_validity]
semantic_scope: [windows_with_missing_values]
reversibility: artifact_version_restore
external_effect_policy: sandbox_only
experiment_ref: experiment:017
status: proposed
```

A Delta MUST specify preconditions, change operations, declared scope, authority, and reversal or compensation policy. Claimed read/write sets are hypotheses until supported by analysis or observation. Sensitive values SHOULD be represented by authorized references rather than embedded in shared records.

Applying a Delta to a mismatched base MUST fail or initiate an explicit rebase procedure. Silent rebasing is prohibited.

## 5. State-container execution

A State-Container provides a versioned logical execution context with a base snapshot, local changes, resource bindings, and evidence references. Candidate branches SHOULD share immutable base data where possible while isolating writes.

The runtime MUST distinguish proposed, applied-in-sandbox, evaluated, committed, rejected, and abandoned changes. A commit MUST check base consistency and relevant authorization. Concurrent incompatible writes MUST be rejected or resolved by an explicit qualified merge policy.

Reversibility of an internal state does not imply reversibility of an external action. External writes, messages, financial transactions, and physical actions MUST be prevented in experimental branches unless separately authorized and governed. Compensation is not equivalent to erasing an effect.

## 6. Dependency-aware impact analysis

Impact analysis starts from the changed version, changed semantic fields, and relevant policy changes. It traverses reverse dependency indexes across the Resource, Composition, and Generational Planes.

Declared, observed, and inferred dependencies MUST retain their evidence classes. A resource binding alone does not prove use. Historical observed dependencies may be incomplete for unexecuted branches; a conservative declared dependency MAY therefore be necessary.

The result SHOULD distinguish directly affected, transitively affected, conditionally affected, demonstrably unaffected, and unknown objects. A generational descendant is a candidate for review, not automatically an affected runtime consumer. Conversely, unrelated FIUs may be affected by a shared resource change.

## 7. Impact report contract

```yaml
impact_report_id: impact:017
base_snapshot_ref: snapshot:104
change_ref: delta:normalizer:017
coverage: partial
items:
  - object_ref: result:features@4
    classification: unaffected
    evidence_refs: [dependency:raw_features:22]
    reason: missing_value_policy_not_consumed
  - object_ref: result:normalized@7
    classification: affected
    evidence_refs: [dependency:normalize:31]
    reason: policy_consumed
  - object_ref: method:child-c@2
    classification: unknown
    reason: incomplete_execution_coverage
required_actions: [recompute_normalized, inspect_child_c]
```

An impact report MUST record the snapshot, traversal bounds, coverage limitations, evidence paths, and unresolved cases. An `unaffected` classification MUST be justified for the requested use and context; it is not a universal claim about the object.

## 8. Delta-aware reuse qualification

Reuse is a decision about a particular resource version and requested use. The system MUST verify identity, input equivalence under the relevant semantics, dependency validity, context, qualification scope, freshness, integrity, and authorization.

Two-phase localization MAY first retrieve candidate resources by UTN, CCC, differential trees, metric indexes, or content digests. The second phase MUST qualify the candidate against the actual contract. Two-Ways CCC SHOULD seek both supporting compatibility conditions and disqualifying conditions, including combinations of conditions where appropriate.

A useful abstract predicate is:

`Reusable = Compatible AND DependencyValid AND Qualified AND Authorized AND FreshEnough AND IntegrityValid`.

Unknown mandatory conditions MUST block direct reuse. The system MAY instead revalidate, recompute, or request additional evidence. A matching cache key alone is insufficient unless the key and its validity policy demonstrably cover the relevant semantics.

## 9. Incremental recomputation and invalidation

A change notification MUST identify the changed object and version, semantic scope, and applicable policy. Consumers SHOULD use reverse indexes to identify potentially affected results. Invalidation MUST be scoped: a historical result may remain valid for its original inputs and versions while being inadmissible for a new request.

Recomputation SHOULD follow the dependency order of the affected execution graph. Cyclic runtime computations require an explicit iteration or convergence policy; a topological order cannot be assumed for arbitrary flows.

Unchanged, qualified intermediate results MAY be reused. New results MUST record the exact resource versions actually used, including reused inputs. In-flight executions SHOULD remain pinned to a consistent snapshot or stop if a mandatory revocation makes continuation inadmissible.

## 10. Controlled Delta experiment contract

A controlled experiment MUST define a baseline, candidate change, task population, evaluation protocol, budgets, safety constraints, and decision rule before comparing outcomes. It SHOULD record random seeds, model versions, tool versions, resource snapshots, and known confounders where applicable.

```yaml
experiment_id: experiment:017
baseline_ref: method:normalizer@1.2.0
candidate_delta_ref: delta:normalizer:017
task_set_ref: dataset:heldout-windows@1
fixed_refs: [evaluator:quality@2, tool:features@3]
metrics: [validity_rate, task_loss, total_cost]
constraints: [no_external_writes, equal_task_budget]
decision_rule: predefined_noninferiority_and_cost_test
status: planned
```

Single-factor experiments SHOULD be used when meaningful. Interacting causes MAY require factorial or sequential experiments. A failed experiment MUST remain available as evidence subject to retention and access policy. Evaluation changes MUST NOT be silently mixed with method changes.

## 11. Generational residual localization

Repeated failures among children MAY indicate a shared generation defect. They may also arise from common tools, data, evaluators, deployment contexts, or correlated local choices. Lineage is localization evidence, not causal proof.

The system SHOULD compare affected and unaffected children, actual resource dependencies, generation events, and differential histories. It SHOULD form competing hypotheses and choose bounded experiments that discriminate among them.

Possible learning targets include the child method, Mother FIU, shared resource, integration policy, evaluator, or localization method itself. A qualified local repair does not automatically justify a mother-level repair. A mother-level repair requires evidence of transferable benefit across an appropriate child population.

## 12. Mother–child evolution policy

Updating a Mother FIU MUST NOT silently mutate previously generated children. Existing children retain their pinned provenance and qualification scope. A new mother version MAY produce new candidate children, patches, or migration proposals.

The system SHOULD choose among retaining existing children, selectively patching affected children, regenerating a subset, and regenerating a family. The decision MUST consider actual impact, risk, qualification cost, and expected utility. All new or modified artifacts require applicable independent qualification.

Controlled proliferation MUST have explicit budgets, stopping criteria, and deployment authority. Generation success is not deployment permission.

## 13. Qualification and deployment gates

Candidate changes MUST pass relevant contract, safety, and task-level tests before deployment. Reuse of previous qualification evidence is admissible only when its scope remains valid and the unchanged assumptions are supported. Composition-level qualification MUST be considered independently of component qualification.

A deployment decision SHOULD include a versioned manifest, affected consumers, migration plan, monitoring criteria, and rollback policy. High-impact changes SHOULD use staged deployment or shadow evaluation where feasible. An experiment MUST NOT self-authorize a production change.

## 14. Rollback and compensation

Rollback of an artifact means restoring an authorized prior binding or version. It MUST NOT delete the history of the rejected change. State restoration requires a valid snapshot and a defined consistency boundary.

External effects require separate treatment: compensation MAY be possible, but its feasibility, authorization, and residual effects MUST be recorded. A system MUST NOT claim complete reversal when external consequences remain.

Revoked permissions or invalidated safety qualifications MUST NOT be restored merely by rolling back an artifact version.

## 15. Reference algorithm

```text
propose_change(base, delta, task_scope):
    require exact_base_and_authority(base, delta)
    branch = isolated_state_container(base)
    impact = analyze_dependencies(delta, branch.snapshot)
    for requested_result in planned_execution(branch):
        candidates = localize_resources(requested_result)
        eligible = qualify_reuse(candidates, impact, task_scope)
        if eligible is not empty:
            bind_and_record_actual_use(select(eligible))
        else:
            recompute_and_record_dependencies(requested_result)
    outcome = evaluate_against_pinned_baseline(branch)
    archive(delta, impact, outcome)
    if independent_qualification_passes(outcome):
        return candidate_for_authorized_deployment(branch)
    return rejected_or_unresolved_candidate(branch)
```

The algorithm is conceptual. Production implementations MUST additionally handle failures, concurrent updates, resource revocation, and bounded execution. Selection among eligible resources MAY itself be a learned method.

## 16. Illustrative market normalization case

Consider three child normalization methods produced by a common Mother FIU. All consume a raw feature matrix; two consume a shared missing-value policy. A candidate change replaces interpolation with window rejection.

The raw feature matrix MAY remain reusable if its computation does not depend on the changed policy and all other contract conditions hold. Normalized outputs that consume the policy require recomputation or evidence of equivalence for the particular windows. The third child MUST be inspected if its dependency coverage is incomplete.

A comparison across held-out windows with and without missing observations can distinguish a local normalization problem from a shared policy problem. The evaluator and chronological data split SHOULD remain fixed to avoid confounding and look-ahead leakage. No trading effectiveness is implied by this example.

## 17. Comparative efficiency and learning objectives

For equal qualified utility, define full recomputation cost `C_full` and incremental cost `C_inc = C_localize + C_validate + C_recompute + C_manage + C_requalify`. Reuse has a cost advantage only if `C_inc < C_full` under comparable accounting boundaries.

Illustrative units: full recomputation and requalification cost 100; incremental localization 8, reuse validation 7, affected recomputation 30, management 5, and requalification 10 total 60. The hypothetical saving is 40%. This is arithmetic, not measured evidence. If dependency uncertainty requires 45 additional units, the incremental approach costs 105 and loses its advantage.

Evaluation SHOULD include task quality, stale-reuse errors, missed impacts, unnecessary invalidation, latency, storage, and maintenance. Impact analysis, reuse selection, experiment design, and migration selection MAY become learnable IU/FIU capabilities, subject to independent evaluation.

## 18. Bottom-up MVP profile

The initial profile SHOULD use a single SQL-friendly registry, immutable artifact references, explicit dependency edges, local isolated branches, and deterministic tools. It MUST support exact-base checks, dependency recording, conservative invalidation, selective recomputation, independent comparison, and authorized version promotion.

A second profile MAY add dynamic dependencies, parallel candidate branches, cross-family resources, and mother-level experiments. Federated consistency and automated production architecture learning are later research extensions, not initial prerequisites.

## 19. Proposed conformance tests

| ID | Test | Expected behavior |
|---|---|---|
| T01 | Wrong base version | Reject or explicitly rebase |
| T02 | Immutable history | Preserve original version and evidence |
| T03 | Isolated branch | No writes leak to baseline |
| T04 | Conflicting writes | Reject or qualified merge |
| T05 | Unaffected resource | Reuse only after scoped checks |
| T06 | Changed dependency | Invalidate for new request |
| T07 | Missing dependency | Mark unknown; do not assume safe reuse |
| T08 | Transitive impact | Locate downstream consumers |
| T09 | Unrelated shared consumer | Include actual dependency |
| T10 | Mother update | Do not silently mutate children |
| T11 | Generated patch | Record generation and derivation |
| T12 | Expired authorization | Deny reuse or execution |
| T13 | Evaluator change | Record separately; avoid confounding |
| T14 | Failed candidate | Archive negative evidence |
| T15 | Composition regression | Block unqualified deployment |
| T16 | External effect | Block unauthorized action; disclose irreversibility |
| T17 | Rollback | Restore authorized binding, retain history |
| T18 | Budget exhaustion | Stop safely and report incomplete work |

These are proposed acceptance tests; none is reported as executed in this specification.

## 20. Research boundaries and navigation

The central engineering principle is: **Preserve what remains qualified, recompute what is affected, and evolve only what evidence and authority justify changing.**

Delta-aware reuse is not a guarantee of efficiency or correctness. Its comparative advantage depends on dependency observability, change locality, qualification cost, and workload characteristics. The research program should test these conditions rather than presume them.

Related texts:

- [FIU-007 — Differential and Generational Lineages](../papers/FIU-007-Differential-and-Generational-Lineages.md)
- [FIU-008 — Generational Residual Localization and Method Learning](../papers/FIU-008-Generational-Residual-Localization-and-Method-Learning.md)
- [FIU-010 — Shared Resources and Intermediate Result Reuse](../papers/FIU-010-Shared-Resources-and-Intermediate-Result-Reuse.md)
- [SPEC-007 — Shared Resource Contracts](SPEC-007-Shared-Resource-Contracts-and-Dependency-Management.md)
- [SPEC-009 — Qualification, Evidence and Residual Interfaces](SPEC-009-Qualification-Evidence-and-Residual-Interfaces.md)
- [EX-008 — Delta-Aware Recomputation and Resource Promotion](../examples/EX-008-Delta-Aware-Recomputation-and-Resource-Promotion.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

*Release note: v0.1.0 is a specification-first research baseline. YAML, pseudocode, examples, and tests require implementation and validation. Relative links refer to the planned repository structure.*
