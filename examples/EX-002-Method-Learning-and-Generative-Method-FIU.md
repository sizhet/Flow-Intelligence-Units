# EX-002 — Method Learning and Generative Method FIU

**Research program:** Flow Intelligence Units (FIU)  
**Release:** v0.1.0  
**Status:** Illustrative laboratory and proposed comparative experiment; not an empirical performance claim.

## Abstract

This example demonstrates the distinction between method generation, application methods, and generative application methods using a bounded integer allocation problem. A Method Generation FIU (MG-FIU) produces candidate method artifacts; an Application Method FIU (AM-FIU) binds and executes qualified artifacts; a Generative Method FIU (GM-FIU) dynamically constructs candidate solutions during application. Counterexamples distinguish local method defects from shared generation defects. The laboratory connects observable execution evidence, independent qualification, differential and generational lineage, shared resources, and controlled method evolution. Its purpose is to expose the mechanics of growing method intelligence rather than to compete with established optimization algorithms.

![Comparative analysis of four flow structures](../figures/Fig-002-Comparative-Analysis-of-Four-Flow-Structures.png)

*Figure 002. Method learning is one of the flow structures motivating FIU unification.*

## 1. Research question

Can a system improve the production of application methods rather than merely repair individual solutions? Under what conditions does such learning provide a better cost–quality frontier than independent method discovery?

The laboratory addresses H03, H04 and H07, with secondary relevance to H05, H06 and H10. It deliberately separates a successful task result, a qualified reusable method, a qualified generation capability, and evidence of improvement in that capability.

## 2. Task family and constraints

Allocate an integer demand among two or more providers. Each provider has a nonnegative capacity and a nonnegative integer unit cost. The total allocation must equal demand, and each allocation must lie within its provider's capacity. Minimize total cost. An infeasible task must return an explicit infeasible result rather than silently relax demand.

The initial family has linear separable costs. A second family adds nonnegative fixed activation fees, payable once for each provider with positive allocation. The latter family invalidates a simple cheapest-unit-first rule in some cases. These are synthetic, small tasks, not a production scheduling benchmark.

All inputs are validated before execution. Provider order is stable and ties are resolved deterministically. No external action is authorized by this laboratory.

## 3. Dual-level method architecture

```mermaid
flowchart TD
    F[Frame task family] --> G[MG-FIU: propose method artifact]
    G --> Q[Independent method qualification]
    Q -->|Qualified within scope| A[AM-FIU: bind and execute]
    Q -->|Rejected or inconclusive| R[Residual ledger]
    A --> E[Application evidence]
    E --> R
    R --> L[Learning target localization]
    L --> D[Controlled Delta experiments]
    D --> G
```

![Dual-level method intelligence](../figures/Fig-005-Dual-Level-Method-Intelligence.png)

The generation flow produces methods; the application flow produces task results. Qualification is a separate decision, not an automatic consequence of either flow. The generator may itself be implemented by a fixed algorithm, an LLM-assisted flow, or a hybrid FIU.

## 4. Generated versus generative methods

A generated artifact can implement a fixed rule such as cheapest-unit-first. Its origin does not make its application behavior generative. A GM-FIU is an AM-FIU whose application capability includes dynamic generation of candidate solutions, paths or actions. In this example, a bounded enumeration method generates feasible allocation candidates at runtime and selects the lowest-cost candidate. A generated fixed rule and a generated GM-FIU may both originate from the same MG-FIU.

This classification is relative to the declared capability and granularity. A fixed implementation of a search algorithm can realize a generative application capability. It need not learn autonomously.

## 5. Minimal executable reference

The following Python 3 code uses only the standard library. It implements deterministic reference methods, not a general FIU runtime. The exhaustive oracle is restricted to small domains; its budget is checked before enumeration.

```python
from itertools import product
from math import prod


def validate(cap, unit, fee, demand):
    assert len(cap) == len(unit) == len(fee) and len(cap) >= 2
    assert all(type(x) is int and x >= 0
               for x in (*cap, *unit, *fee, demand))


def objective(x, unit, fee):
    return sum(a*c + (f if a else 0)
               for a, c, f in zip(x, unit, fee))


def greedy(cap, unit, fee, demand):
    validate(cap, unit, fee, demand)
    if demand > sum(cap):
        return None
    x = [0] * len(cap)
    remaining = demand
    for i in sorted(range(len(cap)), key=lambda i: (unit[i], i)):
        x[i] = min(cap[i], remaining)
        remaining -= x[i]
    return tuple(x)


def candidates(cap, demand, budget=10000):
    if prod(c + 1 for c in cap) > budget:
        raise RuntimeError('enumeration budget exceeded')
    for x in product(*(range(c + 1) for c in cap)):
        if sum(x) == demand:
            yield x


def search(cap, unit, fee, demand, budget=10000):
    validate(cap, unit, fee, demand)
    if demand > sum(cap):
        return None
    return min(candidates(cap, demand, budget),
               key=lambda x: (objective(x, unit, fee), x),
               default=None)


def feasible(x, cap, demand):
    return (x is not None and len(x) == len(cap)
            and all(type(a) is int and 0 <= a <= c
                    for a, c in zip(x, cap))
            and sum(x) == demand)
```

For a production implementation, replace assertions with explicit input errors and use independently implemented evaluators. The search method is a transparent reference, not a claim of algorithmic novelty.

## 6. Candidate methods and illustrative results

| Task | Capacity | Unit cost | Activation fee | Demand | Greedy cost | Optimal cost |
|---|---|---|---|---:|---:|---:|
| T1 | (4,4) | (1,3) | (0,0) | 5 | 7 | 7 |
| T2 | (4,4) | (1,3) | (10,0) | 3 | 13 | 9 |
| T3 | (2,4) | (1,3) | (10,0) | 5 | 21 | 21 |
| T4 | (2,2) | (1,3) | (0,0) | 5 | infeasible | infeasible |
| T5 | (4,4) | (1,3) | (10,0) | 0 | 0 | 0 |

T2 is a counterexample to extending the linear greedy rule to activation-fee tasks. T3 shows why one counterexample does not establish universal failure. T4 and T5 exercise feasibility and boundary semantics. The table is a deterministic worked example, not measured comparative performance.

## 7. Mother MG-FIU and method artifacts

A deliberately incomplete generator version G1 selects the greedy artifact for all tasks. G2 explicitly recognizes activation fees and proposes bounded search for those tasks. The generator is a minimal dispatch rule, intended to expose generation-level learning rather than imply that dispatch alone is a complete method learning system.

```python
def propose_v1(task_family):
    return 'greedy-v1'


def propose_v2(task_family):
    if task_family == 'linear':
        return 'greedy-v1'
    if task_family == 'activation-fee':
        return 'search-v1'
    return None  # unsupported family
```

A task family label must be checked against actual input semantics. A linear label with nonzero fees is incompatible. An unsupported family produces no binding. Search budget exhaustion is an inconclusive execution, not evidence of infeasibility.

## 8. Illustrative artifact and generation contract

```yaml
artifact_id: allocation-search
version: 1
utn: method.allocation.bounded-search
generation_event_ref: generation-G2-001
target_contract_ref: allocation-contract-v1
flow_schema_ref: enumerate-evaluate-select-v1
implementation_refs: [search-python-v1]
applicability:
  family: activation-fee
  max_candidate_space: 10000
dependency_refs: [allocation-objective-v1, input-schema-v1]
qualification_refs: []
lifecycle_status: candidate
```

The generation event pins the generator version, framing, inputs, resource versions and output artifact. The artifact starts as a candidate. A qualification record is attached only after evaluation; deployment requires a separate authorization decision. See SPEC-004 and SPEC-005.

## 9. Step, per-node and whole-flow intelligence

| Level | Generation flow | Application flow |
|---|---|---|
| Step / transition | Frame, propose, submit | Validate, generate candidates, score |
| Per-node | Select template, branch on family, request evidence | Choose search granularity, prune, stop on budget |
| Whole-flow | Produce a compatible method under cost and scope constraints | Satisfy demand, minimize cost, preserve feasibility |

Whole-flow capability is evaluated at the external contract. Correct individual nodes do not guarantee correct composition. A candidate-generation node can be reused by several flows without transferring whole-flow qualification.

## 10. Two-Ways CCC qualification

Forward conditions include valid inputs, feasible outputs, objective correctness, bounded execution and declared applicability. Reverse conditions include counterexamples to optimality, infeasible outputs, silent constraint relaxation, budget overrun and incompatible family labels.

A candidate is qualified only within the tested or otherwise justified scope. Unknown evidence remains unknown. For linear costs, an exchange argument supports the greedy rule: replacing an allocated expensive unit with an available cheaper unit cannot increase cost. This argument does not extend to activation fees because the marginal cost depends on whether a provider is already active.

## 11. Evidence and residual records

```yaml
evidence_id: illustrative-T2-greedy
execution_ref: T2-greedy-v1
subject_ref: greedy-v1
scope_ref: activation-fee-small-v1
observation:
  allocation: [3, 0]
  cost: 13
  reference_cost: 9
  objective_gap: 4
status: illustrative
residual_refs: [R-T2]
```

```yaml
residual_id: R-T2
observed_subject_ref: greedy-v1
expected: minimum-cost feasible allocation
observed: feasible allocation with objective gap 4
candidate_learning_targets:
  - greedy-v1
  - generator-G1
  - family-framing-policy
  - objective-evaluator
causal_status: unresolved
```

These records are illustrative until a runner attaches actual execution provenance. A residual is not a causal conclusion. Shared evaluator errors can produce correlated failures across children.

## 12. Generational residual localization

Suppose several generated allocation methods fail on tasks with fixed activation costs. Compare successful and unsuccessful children, inspect their actual resource dependencies, and trace the generation events. Candidate explanations include a missing family distinction in G1, an incorrect objective evaluator, an invalid task label, or a local implementation defect.

Use composition-plane traces to locate the failing decision, generational-plane records to identify common origins, and resource-plane records to identify shared dependencies. Do not count repeated executions of one child as independent evidence of a generator defect.

## 13. Controlled Delta experiments

Keep the task set, evaluator version, budget and acceptance policy fixed. Compare the following interventions in isolated state containers:

| Branch | Intervention | Diagnostic purpose |
|---|---|---|
| B0 | Retain G1 | Control |
| B1 | Repair one child only | Local repair benefit |
| B2 | Change G1 dispatch to G2 | Shared generation hypothesis |
| B3 | Replace evaluator with independent reference | Evaluator defect hypothesis |

B3 is a diagnostic check, not permission to change acceptance criteria to favor a candidate. Use development tasks for diagnosis and unseen tasks for qualification. Publish G2 only after independent review of scope, transfer and lifecycle cost. Existing G1 children remain pinned unless separately migrated.

## 14. Shared resources and Delta-aware reuse

Both application methods may share the input validator, immutable task snapshots and objective specification. Search candidates can be reused when capacities and demand are unchanged, even if costs change, provided enumeration completeness and provenance are verified. Objective scores must be recomputed when costs or fees change. Changing capacity or demand generally invalidates the feasible candidate set unless equivalence is demonstrated.

Resource compatibility, qualification, authorization, freshness and integrity are checked independently. Candidate enumeration is bounded; materializing every candidate may be more expensive than recomputing it. The reuse decision is itself a potential learning object.

## 15. Differential and generational lineages

G2 derives from G1 through a method Delta. A newly proposed search artifact is linked to its actual generation event. These are distinct relations: DERIVES_FROM describes revision; GENERATES describes production. A pre-existing search implementation selected by G2 is a reused dependency, not a newly invented algorithm. Feedback links may form cycles across learning iterations, while historical derivation remains acyclic.

## 16. Minimal laboratory checks

Append the following to the reference code to check the worked examples. These checks exercise the deterministic kernel, not the entire FIU architecture.

```python
cases = [
    ((4,4),(1,3),(0,0),5,7,7),
    ((4,4),(1,3),(10,0),3,13,9),
    ((2,4),(1,3),(10,0),5,21,21),
    ((2,2),(1,3),(0,0),5,None,None),
    ((4,4),(1,3),(10,0),0,0,0),
]
for cap, unit, fee, demand, gc, sc in cases:
    for method, expected in [(greedy,gc),(search,sc)]:
        x = method(cap, unit, fee, demand)
        if expected is None:
            assert x is None
        else:
            assert feasible(x, cap, demand)
            assert objective(x, unit, fee) == expected
print('Five worked cases passed for both methods')
```

## 17. Comparative experiment design

Compare A: direct LLM method proposal; B: conventional workflow or established solver selection; C: reusable qualified application FIUs with a fixed generator; D: reusable FIUs with residual-driven generator learning. Include a deterministic optimization baseline appropriate to each family. For the linear family, greedy is a strong baseline; for activation fees, use an exact solver or exhaustive search within its admissible domain.

Use identical task distributions, independent acceptance criteria and comparable budgets. Separate development, qualification and future transfer sets by task family or instance group. Record all failed candidates, human intervention, qualification costs, and maintenance. Repeat stochastic arms with predefined seeds or independent runs; report uncertainty and negative results. No advantage over mature optimization software is presumed.

## 18. Intelligence productivity and learning leverage

For illustration, let independent method discovery cost 20 units per task, initial generator improvement and qualification cost 120 units, and subsequent application, validation and maintenance cost 10 units per task. For 30 tasks, independent cost is 600 and generational cost is 420. At equal qualified utility, the cost saving is 30% and productivity improvement is approximately 42.9%. Break-even is 12 tasks. These are assumed costs, not measurements.

Actual experiments must account for generator learning, rejected artifacts, resource organization, integration, governance and ongoing requalification. If the fixed solver already solves the entire family cheaply, the proposed learning architecture may offer no advantage. A negative result is valuable evidence for choosing the appropriate granularity and production mode.

## 19. Proposed conformance and research tests

| ID | Test | Expected behavior |
|---|---|---|
| T01 | Linear task | Greedy matches independent optimum |
| T02 | Activation-fee counterexample | Greedy rejected for unrestricted fee scope |
| T03 | Infeasible demand | Explicit infeasible result |
| T04 | Zero demand | Zero allocation and cost |
| T05 | Invalid family label | Binding rejected |
| T06 | Enumeration budget exceeded | Inconclusive or budget-exhausted status |
| T07 | Generated fixed rule | Not automatically classified as GM-FIU |
| T08 | Runtime candidate generation | GM-FIU capability identified at declared scope |
| T09 | Cost-only Delta | Candidate set reused only with qualified dependency evidence |
| T10 | Generator revision | Existing child bindings remain pinned |
| T11 | Shared evaluator defect | Competing cause investigated before mother repair |
| T12 | Held-out transfer | Generator improvement accepted only if evidence supports it |

T01–T04 have deterministic kernel checks above. The remaining tests require a runtime, independent evaluator, or experimental harness. They are proposed acceptance tests, not completed validations.

## 20. Relay directions and related specifications

Extend the example to nonlinear costs, temporal constraints, mixed discrete–continuous tasks, and dynamic task families. Study when to select a fixed rule, a generative search method, or an existing domain solver. Investigate whether learning the method selection policy, generation policy, or experiment design policy produces the largest marginal benefit. Preserve bounded recursion, independent qualification and explicit authorization throughout.

**Related papers:** [FIU-005](../papers/FIU-005-Dual-Level-Method-Intelligence.md), [FIU-006](../papers/FIU-006-Mother-Child-FIU-and-Recursive-Generation.md), [FIU-008](../papers/FIU-008-Generational-Residual-Localization-and-Method-Learning.md).

**Related specifications:** [SPEC-004](../specs/SPEC-004-Method-Generation-and-Application-Interfaces.md), [SPEC-008](../specs/SPEC-008-Delta-Aware-Reuse-and-Controlled-Evolution.md), [SPEC-009](../specs/SPEC-009-Qualification-Evidence-and-Residual-Interfaces.md), [SPEC-010](../specs/SPEC-010-Generational-Feedback-and-Collective-Learning.md), [SPEC-012](../specs/SPEC-012-Intelligence-Productivity-and-MVP-Evaluation.md).

**Next example:** [EX-003 — Market Informetrics Method Generation FIU](EX-003-Market-Informetrics-Method-Generation-FIU.md).

> Generate methods as qualified assets; distinguish generation from application; and learn the generator only when comparative evidence supports a shared improvement.

**Release note:** v0.1.0 provides a small deterministic reference kernel, illustrative contracts and a proposed experimental protocol. It does not establish empirical superiority, a production FIU runtime, or completed cross-family qualification.
