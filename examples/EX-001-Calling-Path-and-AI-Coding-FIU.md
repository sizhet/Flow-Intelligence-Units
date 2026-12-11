# EX-001 — Calling Path and AI Coding FIU

**Research program:** Flow Intelligence Units (FIU)  
**Release:** v0.1.0  
**Status:** Illustrative engineering example and proposed validation lab; not an executed benchmark.

## Abstract

This example demonstrates how an AI coding task can be organized as a Flow Intelligence Unit (FIU), rather than treated solely as a sequence of model responses or tool calls. It connects calling-path intelligence, recursive composition, per-node decisions, whole-flow coordination, Granularity Relay, and reversible computational deltas. A small Python repair task provides a reproducible starting point. The example then extends the repair flow into a candidate method family and a potential Mother FIU, with independent qualification and comparative evaluation. The objective is not to establish that structured coding always outperforms conventional agents, but to identify conditions under which reusable flow intelligence improves qualified utility and lifecycle cost.

![Comparative analysis of four flow structures](../figures/Fig-002-Comparative-Analysis-of-Four-Flow-Structures.png)

*Figure 1. Calling paths are one of the four motivating flow structures in FIU. The common organization does not eliminate their domain-specific semantics.*

## 1. Research question

Can an exploratory coding process become a persistent, callable, composable, and evaluable intelligence asset? Can its generation mechanism subsequently become a learning object?

The example distinguishes four outcomes:

- A repaired program: a task result.
- A successful execution trace: evidence of one execution.
- A qualified repair FIU: a reusable application capability within a defined scope.
- A qualified repair-method generator: a potential Mother FIU for a family of repair methods.

None of these outcomes automatically establishes the next. A successful trace may contain accidental decisions, unnecessary calls, or task-specific assumptions.

## 2. Minimal task and acceptance contract

Consider a local Python function that calculates the mean of observed values. Missing values are represented by `None`. Zero is a valid observation. An empty observation set must return `None`. Inputs are restricted to lists of finite integers or floats and `None`; other input types are outside the example's scope.

Initial implementation in `stats.py`:

```python
def observed_mean(values):
    observed = [v for v in values if v]
    return sum(observed) / len(observed)
```

The implementation incorrectly discards zero and raises an exception when no observations remain. The task is to repair both defects while preserving the public signature and the behavior on valid nonzero observations.

```yaml
task_id: EX-001-T01
requested_capability: repair_observed_mean
allowed_write_paths: [stats.py]
allowed_effects: [local_workspace_write, local_test_execution]
network_access: false
acceptance:
  preserve_public_signature: true
  preserve_zero: true
  ignore_none: true
  empty_result: null
  regression_tests_pass: true
  unrelated_changes: false
```

The task contract is an illustrative instance of SPEC-001 and SPEC-003, not a complete machine-readable schema. The harness and acceptance tests are maintained separately from the candidate workspace. The repair process may read public tests but must not modify acceptance criteria.

## 3. Three levels of flow intelligence

| Level | Example | Evaluation |
|---|---|---|
| Step / Transition | Inspect source, construct patch, run tests | Correct inputs, outputs and transitions |
| Per-Node | Select repair strategy, branch on failure, choose test granularity | Decision utility and cost under constraints |
| Whole-Flow | Preserve requirements, coordinate candidates, qualify final patch | End-to-end task utility, effects and lifecycle cost |

The whole-flow capability is not merely the sum of local successes. A syntactically correct patch may still violate the task contract. Conversely, a failed candidate can contribute useful diagnostic evidence without becoming a deployed method.

## 4. Calling path as a flow schema

The proposed application FIU contains the following nodes:

```mermaid
flowchart TD
    A[Frame task and constraints] --> B[Localize defect]
    B --> C[Propose candidate deltas]
    C --> D[Execute isolated candidate]
    D --> E[Evaluate evidence]
    E --> F{Acceptance satisfied?}
    F -->|Yes| G[Independent qualification]
    F -->|No and budget remains| H[Localize residual]
    H --> C
    F -->|No and budget exhausted| I[Archive unresolved result]
    G --> J{Qualified and authorized?}
    J -->|Yes| K[Publish patch and evidence]
    J -->|No| I
```

The flow schema describes permissible activities and transitions. A flow instance binds a specific task, repository snapshot, tools and budgets. An execution trace records what actually happened. A flow family organizes related schemas or qualified methods. These objects must not be conflated.

The MVP uses a conditional, bounded flow. Parallel candidate execution and recursive subflow calls are optional extensions.

## 5. IU decomposition and recursive composition

| Slot | Candidate IU/FIU | Contract responsibility |
|---|---|---|
| Frame | Task Framing IU | Requirements and scope |
| Locate | Code Localization FIU | Candidate defect locations and evidence |
| Propose | Patch Proposal IU | Candidate deltas and assumptions |
| Execute | Isolated Execution IU | Apply delta to pinned snapshot |
| Evaluate | Test Evaluation FIU | Test outcomes and residual records |
| Decide | Candidate Selection IU | Qualified selection or abstention |
| Publish | Controlled Publication IU | Authorized versioned result |

These are proposed functional boundaries, not mandatory service boundaries. A single implementation may realize several contracts. The localization and evaluation slots may themselves contain recursively composed flows.

A parent FIU must coordinate shared budgets and effects. Local component qualification does not establish whole-flow qualification.

## 6. Per-node intelligence and candidate diversity

The proposal node may generate several alternatives:

| Candidate | Change | Expected result |
|---|---|---|
| A | Replace truthiness filtering with explicit `None` filtering | Preserves zero; still fails on empty input |
| B | Add an empty-set guard only | Avoids division by zero; still discards zero |
| C | Combine explicit filtering and empty-set guard | Addresses both specified defects |
| D | Rewrite the module and change its public API | Violates scope; reject before execution |

Candidate diversity is useful when it exposes distinct explanations or repair strategies. It is not a requirement to generate a fixed number of alternatives. A deterministic direct repair is an appropriate baseline for this simple task.

The selection node should prefer the least costly admissible action that resolves the residual. It may stop without exploring every candidate when sufficient evidence and the qualification policy permit.

## 7. Granularity Relay

Localization may move between repository, module, function, statement and expression perspectives. The coarsest sufficient perspective should be preferred when it satisfies the task contract and evidence requirements.

For this task, function-level localization identifies `observed_mean`; expression-level localization identifies `if v`; control-flow localization identifies the missing empty-set guard. Whole-module rewriting is unnecessary.

A more difficult task may require a relay from a local expression to a caller contract, dependency graph or integration test. The relay policy is itself a candidate learning object: repeated unnecessary broad searches or repeated missed cross-module defects provide evidence for improving it.

## 8. State-Container and controlled deltas

Each candidate starts from the same immutable base snapshot. The State-Container includes source versions, environment identity, dependency versions, task contract, test policy and candidate-specific state.

```yaml
delta_id: EX-001-D-C
base_snapshot_ref: snapshot:example-base-v1
category: structural_and_method
read_set: [stats.py]
write_set: [stats.py]
preconditions:
  - base_snapshot_matches
  - authorized_write_scope
operations:
  - replace_truthiness_filter_with_explicit_none_check
  - add_empty_observation_guard
external_effects: []
rollback_policy: discard_candidate_workspace
```

The identifiers above are symbolic placeholders. A real implementation must use actual immutable references and verify the base version. The composite category represents a combination of delta types under SPEC-008, not a new canonical category.

Candidates must not silently modify the shared base. Parallel branches require isolation and resource reservation. A conflicting publication must trigger revalidation or rejection rather than overwrite another change.

## 9. Candidate implementation

A minimal candidate C is:

```python
def observed_mean(values):
    observed = [v for v in values if v is not None]
    return sum(observed) / len(observed) if observed else None
```

This patch addresses the stated contract. It does not claim to support arbitrary iterables, nonnumeric values, nonfinite numbers or specialized numerical precision requirements. Such requirements would constitute additional task scope and potentially a different method branch.

## 10. Independent acceptance harness

Save the following as `test_stats.py` in a controlled test environment:

```python
import unittest
from stats import observed_mean

class ObservedMeanTests(unittest.TestCase):
    def test_zero(self):
        self.assertEqual(observed_mean([0, 2]), 1)

    def test_missing(self):
        self.assertEqual(observed_mean([None, 2, 4]), 3)

    def test_empty(self):
        self.assertIsNone(observed_mean([]))

    def test_all_missing(self):
        self.assertIsNone(observed_mean([None, None]))

    def test_all_zero(self):
        self.assertEqual(observed_mean([0, 0]), 0)

    def test_negative(self):
        self.assertEqual(observed_mean([-2, 2]), 0)

if __name__ == '__main__':
    unittest.main()
```

Run `python -m unittest -v test_stats` in each isolated workspace. These are public illustrative tests. A comparative experiment should additionally reserve independent held-out cases and check the patch scope, signature, environment and effects. Passing these six tests alone does not prove universal correctness.

## 11. Two-Ways CCC qualification

The forward direction seeks evidence that the candidate meets required behavior: correct mean, preservation of zero, missing-value handling and empty-set semantics.

The reverse direction searches for exclusion conditions: unauthorized file changes, changed signature, regression failures, test tampering or counterexamples within the declared input domain.

Qualification requires all mandatory positive conditions and the absence of qualified exclusion conditions. Unknown evidence remains unknown; it must not be silently interpreted as success. A separate authorization decision is required before publication.

## 12. Execution evidence and residuals

An illustrative residual record for candidate A is:

```yaml
residual_id: EX-001-R-A1
subject_ref: candidate:A
execution_ref: execution:illustrative-A
expected: null
observed: ZeroDivisionError
condition: empty_observation_set
classification: functional_contract_mismatch
candidate_learning_targets:
  - local_patch
  - patch_proposal_method
  - task_framing_method
status: illustrative_unverified
```

The expected observation follows from reading the code, not from a recorded test run. An actual execution must supply evidence references, environment identity, timestamps and evaluator version according to SPEC-009.

A residual is not a causal diagnosis. The candidate may fail because of its patch, incomplete framing, incorrect tests, stale resources or an incompatible execution environment.

## 13. Delta-aware reuse

All candidates can potentially reuse a source index or dependency analysis computed from the same base snapshot. Candidate-specific test outcomes cannot be reused simply because the candidates belong to the same method family.

After a patch, an index of unchanged files may remain reusable if its dependencies and qualification scope are preserved. A cached index of the modified function must be recomputed or independently shown equivalent. Final acceptance must still cover the whole task contract.

This example separates resource reuse from generational kinship. Actual dependencies, compatibility, authorization and evidence determine reuse eligibility.

## 14. Whole-flow intelligence and publication

The final decision combines behavioral evidence, patch scope, compatibility, budget and effect receipts. The system must preserve rejected candidates and relevant residuals according to the evidence retention policy.

The result may be qualified, rejected or inconclusive. A qualified patch may still remain undeployed if publication is not authorized. The MVP publishes only a local versioned patch artifact; it does not push to a remote repository or deploy software.

Discarding a local branch is not equivalent to reversing external effects. External writes, messages and deployments require separate controls and compensation policies.

## 15. From successful repair to reusable method

A candidate application method can abstract the repair pattern:

1. Identify the semantic distinction between missing and valid falsy values.
2. Identify the required behavior when no valid observations remain.
3. Localize the smallest affected computation.
4. Propose a bounded patch preserving the public contract.
5. Test representative values, boundary cases and regressions.
6. Independently qualify the result and record residuals.

This method is not simply the original calling path replayed. It introduces applicability conditions and variable decisions. A method that hardcodes the original function name or assumes every empty aggregation should return `None` is not transferable across the intended family.

## 16. Candidate Mother FIU and child method family

A Method Generation FIU (MG-FIU) may generate application methods for related tasks: observed mean, observed minimum, missing-aware count, or domain-specific aggregation with different empty-set semantics.

The generator must frame each task's contract before proposing a method. A generated child may be an AM-FIU, and only if it dynamically generates application plans or actions does it fall within the proposed GM-FIU subset.

Each generation event records the generator version, input task family, resource references and output artifact. Each child requires independent qualification. A generator update does not automatically invalidate or regenerate existing children.

## 17. Generational feedback and controlled learning

Suppose several generated repair methods incorrectly treat zero as missing. Competing explanations include a shared generator assumption, a common parser, an evaluator omission or unrelated local defects.

A controlled experiment may compare generator v1 with a candidate v2 that explicitly separates missingness from truthiness, while holding task distribution, tools, evaluator and budget fixed. Use held-out tasks to test transfer. Include successful children and tasks with intentionally different missing-value semantics as counterevidence.

If a shared cause is qualified, the generator may be revised through a versioned differential event. Otherwise, repair the local child, resource or evaluator, or retain the existing version. Learning is not mandatory after every failure.

## 18. Comparative MVP experiment

Use matched tasks, identical acceptance policies, comparable tools and declared budgets across four arms:

| Arm | Architecture |
|---|---|
| A | Direct LLM repair |
| B | Conventional coding agent or workflow |
| C | Agent with reusable coding IU/FIU |
| D | Agent with growing Mother–Child FIU |

Include a deterministic human-authored repair baseline for simple tasks where appropriate. Use independent task families and held-out repositories; avoid leakage from training or adaptation tasks into evaluation. Record model versions, stochastic seeds where available, failures, retries and human intervention.

Measure qualified task utility, full lifecycle cost, latency, regression rate, scope violations, reuse hit rate and maintenance cost. Compare C against B for structural reuse and D against C for generational learning. Report uncertainty and negative results. A single toy repair cannot establish a scaling advantage.

Illustrative arithmetic: if independent repair costs 20 units per task, and reusable FIU construction costs 80 units plus 12 units per task including maintenance, 20 equally useful tasks cost 400 versus 320 units. This implies 20% cost savings and 25% higher productivity under the stated assumptions. These are synthetic values, not measurements. At low repetition, direct repair may be preferable.

## 19. Proposed validation checks

| ID | Check | Expected behavior |
|---|---|---|
| T01 | Base snapshot mismatch | Reject or rebase and revalidate |
| T02 | Zero observation | Preserve valid zero |
| T03 | Empty observation set | Return specified empty result |
| T04 | Unauthorized write | Reject candidate |
| T05 | Candidate isolation | No cross-branch contamination |
| T06 | Failed candidate | Preserve diagnostic evidence |
| T07 | Unknown evidence | Do not mark qualified |
| T08 | Stale resource | Recompute or requalify |
| T09 | Exhausted budget | Stop with explicit status |
| T10 | Test modification | Reject unauthorized change |
| T11 | Generator update | Preserve pinned child versions |
| T12 | Held-out transfer failure | Record counterevidence; restrict scope |

These checks are proposed, not executed. The initial MVP requires only local files, Python's standard library, immutable snapshot identifiers and a simple evidence ledger. Distributed orchestration, learned localization and automated generator evolution are later research stages.

## 20. Research implications and Relay invitation

This example connects calling-path intelligence to the broader FIU research program. The principal opportunity is to turn exploratory coding experience into qualified reusable capabilities, and subsequently to learn the mechanisms that produce them. The approach should preserve the flexibility of conventional agents and adopt existing testing, version-control and workflow infrastructure rather than replace it unnecessarily.

Open research questions include when to distill a calling path, which granularity to preserve, how to distinguish reusable decisions from accidental trace details, and whether generator learning yields a better cost–quality frontier than independent repair.

> Solve the task, preserve the evidence, qualify the reusable method, and learn its generation mechanism only when comparative evidence supports doing so.

### Related documents

- [FIU-002 — Comparative Analysis of Flow Intelligence](../papers/FIU-002-Comparative-Analysis-of-Flow-Intelligence.md)
- [FIU-004 — Recursive Composition and Multi-Granularity Intelligence](../papers/FIU-004-Recursive-Composition-and-Multi-Granularity-Intelligence.md)
- [SPEC-003 — Recursive Composition and Calling Interfaces](../specs/SPEC-003-Recursive-Composition-and-Calling-Interfaces.md)
- [SPEC-008 — Delta-Aware Reuse and Controlled Evolution](../specs/SPEC-008-Delta-Aware-Reuse-and-Controlled-Evolution.md)
- [SPEC-009 — Qualification, Evidence and Residual Interfaces](../specs/SPEC-009-Qualification-Evidence-and-Residual-Interfaces.md)
- [SPEC-012 — Intelligence Productivity and MVP Evaluation](../specs/SPEC-012-Intelligence-Productivity-and-MVP-Evaluation.md)
- [EX-002 — Method Learning and Generative Method FIU](EX-002-Method-Learning-and-Generative-Method-FIU.md)

**Release note:** All contracts, identifiers, diagrams, expected observations and comparative costs in this example are illustrative. No runtime benchmark or qualification result is claimed. Repository-relative links and figure availability should be checked during release preparation.
