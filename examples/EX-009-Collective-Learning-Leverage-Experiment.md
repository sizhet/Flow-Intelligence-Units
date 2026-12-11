# EX-009 — Collective Learning Leverage Experiment

**Research program:** Flow Intelligence Units (FIU)  
**Release:** v0.1.0  
**Status:** Executable synthetic laboratory and proposed comparative research protocol

## Abstract

This example integrates four mechanisms of collective intelligence production: Generation Leverage (G), Learning Leverage (L), Resource Leverage (R), and Composition Leverage (C). It proposes a controlled comparison of their individual contributions, interactions, lifecycle costs, and qualification outcomes. A deterministic Python laboratory evaluates all sixteen combinations in an explicitly constructed cost model. The laboratory is a reproducible accounting and experimental-design example, not empirical evidence of the productivity of an implemented FIU runtime. A subsequent experiment must replace synthetic costs and assumed outcomes with independently measured evidence. The central research object is the capability to select, combine, and improve intelligence production mechanisms under qualified task demand.

![Four collective learning leverage mechanisms](../figures/Fig-012-Four-Collective-Learning-Leverage-Mechanisms.png)

*Figure 12. Four complementary leverage mechanisms, coupled through evidence and lifecycle cost. Their effects need not be additive.*

## 1. Research question

Can a community improve its production of qualified methods by sharing not only results and methods, but also generation capabilities, learning capabilities, resources, and composition structures? Under which conditions does such organization outperform strong conventional alternatives?

The experiment extends EX-005 through EX-008. It deliberately distinguishes producing a method from executing it, and both from learning the mechanism that produces it. An increase in the number of generated artifacts is not sufficient evidence of an increase in intelligence productivity.

## 2. Task family and demand

Use a synthetic family of missing-aware aggregation tasks, inherited from EX-005 and EX-006. Thirty task requests are distributed across mean, minimum, and count operations, with explicit skip or reject policies. Each request specifies input semantics, empty-input behavior, numerical tolerance, and an independent acceptance contract. Zero is a valid observation; missing values are represented separately.

For a future runtime trial, partition requests into discovery, qualification, and held-out demand before running any arm. Include unfamiliar operation-policy combinations, changed resource versions, and negative cases. Do not tune on held-out results. Repeated requests are legitimate workload observations but are not independent evidence of transfer.

The numerical laboratory below abstracts these tasks into thirty equal-utility demand units. It does not execute the aggregation methods themselves.

## 3. Four operational factors

| Factor | Off | On |
|---|---|---|
| G | Independent method proposal | Reuse a scoped Mother MG-FIU |
| L | Local repair and feedback | Aggregate qualified feedback across tasks and update a shared learning target |
| R | Independent intermediate computation | Qualified shared tools and intermediate results |
| C | Independent assembly | Reuse qualified composition contracts and subflows |

G and L are distinct: a fixed generator can be reused without learning, and collective feedback can improve shared repair policies even without an explicit generator. C and R are distinct: a reusable flow schema is not a cached result. In a runtime where L specifically requires G, the L-only arm is structurally inadmissible; use a nested design rather than inventing observations.

## 4. Collective learning levels

CL1 shares observations and results. CL2 shares application methods. CL3 shares method families. CL4 shares qualified generation capabilities. CL5 shares capabilities for learning and improving generation mechanisms. These levels describe contribution types, not mandatory stages or intelligence rankings.

A contribution can support several factors, but its costs and utility must be counted only once. A community can remain federated: contributors need not share raw data, execution privileges, or private task context.

## 5. Experimental organization

```mermaid
flowchart TD
  A[Freeze task demand and contracts] --> B[Allocate comparable experimental arms]
  B --> C[Generate and compose candidate methods]
  C --> D[Bind qualified resources and execute]
  D --> E[Independent evaluation]
  E --> F[Record utility, residuals and lifecycle cost]
  F --> G[Controlled feedback and learning]
  G --> H[Held-out comparative evaluation]
  H --> I[Retain, revise or reject production policy]
```

Every arm receives the same task contracts, permitted data, execution budget, and acceptance thresholds. The organization mechanism is the intervention. Keep the independent evaluator outside the intervention unless evaluator learning is itself a separately controlled factor.

## 6. Three-plane records

The Composition Plane records actual calls, component bindings, and coordination. The Generational Plane records generation events and differential versions. The Resource Plane records actual consumption, provenance, compatibility, and authorization. A shared identifier connects the views; none of the views substitutes for the others.

```yaml
trial_id: CL-009-001
arm: GLRC
workload_ref: synthetic-demand@1
factors: {G: true, L: true, R: true, C: true}
qualification_policy_ref: acceptance@1
cost_model_ref: synthetic-ledger@1
seed: 0
status: proposed-runtime-trial
```

The seed is reserved for future stochastic trials; the reference kernel is deterministic.

## 7. Qualification before productivity

Define qualified utility U as the sum of task weights multiplied by accepted task utility. Mandatory failures contribute no qualified utility and must be reported separately by severity. A hard safety, authorization, or contractual violation disqualifies the arm from deployment regardless of its apparent productivity.

Intelligence Productivity IP = U / lifecycle cost. Report coverage, abstention, failures, and cost alongside IP. An arm that solves fewer tasks cheaply is not automatically preferable. The synthetic kernel assumes equal utility for all arms solely to isolate accounting effects.

## 8. Lifecycle ledger

Use mutually exclusive cost categories: generation, qualification, integration, execution, organization, learning, maintenance, and governance. Include failed candidates, shared defects, coordination, resource invalidation, and migration. Allocate shared fixed costs once at the chosen accounting boundary. Record amortization assumptions and sensitivity to future demand.

The synthetic model starts with a cost of 20 units per request. Fixed investments and marginal savings are explicit assumptions. Pairwise terms represent overlap or synergy; they are not measured coefficients. The ledger is intentionally simplified and does not pretend to measure the eight categories independently.

## 9. Executable reference kernel

The following Python 3 code uses only the standard library. It enumerates all sixteen arms, computes conditional factorial contrasts, and checks an adverse coordination scenario. No market data, external service, or model calls are required.

```python
from itertools import product, combinations
from math import isclose

FACTORS = ('G', 'L', 'R', 'C')
FIXED = dict(G=60, L=35, R=24, C=30)
SAVING = dict(G=4, L=3, R=3, C=2)
# Positive means additional saving; negative means overlap.
PAIR = {('G', 'L'): 1.5, ('R', 'C'): -1.0}

def cost(active, n=30, coordination=0):
    active = frozenset(active)
    if not active <= set(FACTORS) or n <= 0 or coordination < 0:
        raise ValueError('invalid experiment parameters')
    fixed = sum(FIXED[x] for x in active)
    saving = sum(SAVING[x] for x in active)
    saving += sum(v for pair, v in PAIR.items()
                  if set(pair) <= active)
    overhead = coordination if len(active) == 4 else 0
    total = fixed + n * (20 - saving) + overhead
    if total <= 0:
        raise ValueError('invalid cost model')
    return total

def arms(n=30, coordination=0):
    return {frozenset(f for f, bit in zip(FACTORS, bits) if bit):
            cost([f for f, bit in zip(FACTORS, bits) if bit],
                 n, coordination)
            for bits in product((0, 1), repeat=4)}

def main_effect(table, f):
    # Average cost reduction across all matched backgrounds.
    base = [s for s in table if f not in s]
    return sum(table[s] - table[s | {f}] for s in base) / len(base)

def interaction(table, a, b):
    # Positive: joint cost saving exceeds additive saving.
    base = [s for s in table if a not in s and b not in s]
    return sum(table[s | {a}] + table[s | {b}]
               - table[s] - table[s | {a, b}]
               for s in base) / len(base)

def label(s):
    return ''.join(f for f in FACTORS if f in s) or 'None'

t = arms()
empty, full = frozenset(), frozenset(FACTORS)
assert len(t) == 16
assert t[empty] == 600
assert t[full] == 374
assert t[frozenset('G')] == 540
assert t[frozenset('L')] == 545
assert t[frozenset('R')] == 534
assert t[frozenset('C')] == 570
assert isclose(interaction(t, 'G', 'L'), 45)
assert isclose(interaction(t, 'R', 'C'), -30)
assert isclose(interaction(t, 'G', 'R'), 0)
assert t[full] == min(t.values())
assert arms(n=1)[full] > arms(n=1)[empty]
assert min(arms(coordination=100), key=arms(coordination=100).get) != full
assert isclose(1-t[full]/t[empty], 226/600)
for s, c in sorted(t.items(), key=lambda x: (len(x[0]), label(x[0]))):
    print(label(s), c, round(30/c, 6))
print('Main effects:', {f: main_effect(t, f) for f in FACTORS})
print('Interactions:', {a+b: interaction(t,a,b)
                        for a,b in combinations(FACTORS,2)})
print('14 assertions passed')
```

## 10. Reading the numerical results

At N=30, the independent arm costs 600 and the full arm costs 374, tied with GLR. Under the stipulated equal utility of 30, the modeled cost reduction is 37.67% and the modeled productivity increase is 60.43%. These percentages are consequences of chosen assumptions, not empirical findings.

The G-L interaction contributes 45 units of additional savings; R-C overlap removes 30 units of otherwise additive savings. The other pair interactions are zero by construction. A positive interaction is not a proof of a general architectural synergy.

## 11. Factorial contrasts

For each factor, compare on versus off across eight matched backgrounds. For each pair, average the difference of differences across four backgrounds. Define signs so positive values indicate cost reduction. A full factorial design also permits three-way and four-way contrasts; this simple model sets them to zero except for the optional full-arm coordination penalty.

In a measured trial, estimate uncertainty across independent task families and runs. Do not treat correlated children from one Mother as independent replicates. Use paired comparisons or clustered resampling, report effect sizes and uncertainty intervals, and pre-register primary outcomes.

## 12. Counterexamples and interference

At one demand unit, fixed investment dominates. At thirty units, adding a synthetic coordination penalty of 100 to the full arm makes a smaller configuration preferable. A shared generator defect may amplify failures; a shared cache may propagate stale results; a reusable composition may impose inappropriate constraints. Include these cases in the runtime workload rather than assuming every reuse is beneficial.

## 13. Controlled Delta and evidence

Change one factor or one policy version at a time when diagnosing mechanisms. Preserve pinned task snapshots and unaffected qualified resources. Record actual dependencies. Where a shared cause and local cause interact, use joint interventions as in EX-006. An unknown impact is not an unaffected resource.

```yaml
feedback_id: FB-009-001
source_trial_ref: CL-009-001
candidate_target: production-policy@1
competing_explanations:
  - shared-generator-defect
  - resource-incompatibility
  - composition-overhead
  - evaluator-bias
qualification_status: not-evaluated
proposed_delta: compare-matched-factor-arms
```

## 14. Strong baselines

Compare independent implementation, conventional parameterized factories, shared libraries and caches, incremental build systems, workflow orchestration, and ordinary collaborative debugging. Provide each baseline with equivalent engineering effort and permitted resources. FIU terminology alone creates no advantage. The incremental research claim concerns coordinated qualification, generational feedback, and learnable production organization.

## 15. Collective contribution protocol

A contribution records identity, version, scope, source evidence, known limitations, dependencies, and permission to share. Registering a contribution is not qualification. A receiving community must establish compatibility and authorization independently. Preserve contributor provenance and avoid double-counting replicated evidence.

## 16. Learning the production policy

A Production Policy FIU may propose which factors to activate, at what granularity, and for which task families. Its inputs include expected demand, qualification risk, resource costs, and observed interactions. Its outputs are candidate configurations, not automatic deployment decisions. Learn on discovery workloads, validate on held-out families, and retain a conventional fallback. Limit recursion, budget, and policy authority.

## 17. MVP roadmap

M0 establishes strong baselines and a cost ledger. M1 introduces explicit IU/FIU contracts. M2 adds generation events and Mother–Child methods. M3 adds qualified resource reuse and Delta-aware recomputation. M4 adds cross-child feedback and controlled learning. M5 adds LLM and agent distillation where relevant. M6 evaluates collective production policies. Progress requires evidence, not completion of a naming scheme.

## 18. Proposed system-level tests

| ID | Acceptance condition |
|---|---|
| T01 | All admissible factor combinations have explicit manifests. |
| T02 | Task demand and acceptance contracts remain comparable. |
| T03 | Fixed shared costs are counted once. |
| T04 | Actual resource use is recorded. |
| T05 | Generation and differential lineage remain distinct. |
| T06 | Unqualified outputs contribute no qualified utility. |
| T07 | Hard violations cannot be offset by savings. |
| T08 | Shared defects are included in stress trials. |
| T09 | Factor interactions are estimated without double counting. |
| T10 | Held-out tasks are isolated from policy tuning. |
| T11 | Inadmissible factor combinations are explicitly excluded. |
| T12 | Learned policy is compared against fixed and conventional policies. |

These tests are proposed runtime conformance checks, not executed system tests.

## 19. Research boundaries and relay

The kernel demonstrates accounting, factorial enumeration, and sensitivity under stipulated assumptions. It does not implement autonomous method learning, distributed collective learning, CCC localization, or an independent runtime evaluator. H03–H07 and H10 remain research hypotheses. Future relays should replace each assumed coefficient with measured cost, add unequal utility and uncertainty, and examine transfer across independent communities and task families.

## 20. Related assets and release note

- [FIU-012 — Collective Generational Learning and Comparative Leverage](../papers/FIU-012-Collective-Generational-Learning-and-Comparative-Leverage.md)
- [SPEC-010 — Generational Feedback and Collective Learning](../specs/SPEC-010-Generational-Feedback-and-Collective-Learning.md)
- [SPEC-012 — Intelligence Productivity and MVP Evaluation](../specs/SPEC-012-Intelligence-Productivity-and-MVP-Evaluation.md)
- [Comparative Efficiency Framework](../research/COMPARATIVE-EFFICIENCY-FRAMEWORK.md)
- [EX-008 — Delta-Aware Recomputation and Resource Promotion](EX-008-Delta-Aware-Recomputation-and-Resource-Promotion.md)
- [EX-010 — LLM Implicit Mother Method Distillation Lab](EX-010-LLM-Implicit-Mother-Method-Distillation-Lab.md)

**Core principle:** Share qualified production capabilities, measure leverage against full lifecycle cost, and learn the organization of collective intelligence production only when comparative evidence supports improvement.

**Release note:** v0.1.0 introduces the synthetic factorial laboratory and a proposed measured evaluation protocol. Relative links refer to the planned repository structure and require release-time verification.
