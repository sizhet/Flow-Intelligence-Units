# Comparative Efficiency Framework

**Research program:** Flow Intelligence Units (FIU)  
**Release:** v0.1.0  
**Status:** Proposed evaluation framework and executable synthetic accounting demonstration; not empirical system validation.

## 1. Purpose

The research object is not merely the efficiency of executing an intelligence method, but the lifecycle productivity of producing, qualifying, integrating, applying, maintaining and learning intelligence capabilities. This document operationalizes SPEC-012 and FIU-012–014, with EX-009 as its numerical reference. It asks where organized intelligence production helps, where conventional mechanisms suffice, and where organization creates additional cost.

![Four collective learning leverage mechanisms](../figures/Fig-012-Four-Collective-Learning-Leverage-Mechanisms.png)

*Figure 12. Generation, learning, resource and composition leverage are potentially coupled mechanisms, not additive guarantees.*

## 2. Units of comparison and perspectives

Freeze a demand cohort D, task contracts, acceptance policy, permitted effects, workload distribution, time horizon and accounting boundary. A task request is not necessarily a new method: distinguish demand for execution, adaptation, new method generation and production-system improvement. Record each separately. Compare cold-start construction, warm operation, changed environments and retirement. A method family, generator family or organization may be the statistical unit when requests share a common dependency.

Evaluate at three perspectives: application productivity (solving tasks), production productivity (delivering qualified capabilities), and production-learning productivity (improving future production). Do not add the same downstream utility across these perspectives. Intermediate assets may have separate inventory measures, but their estimated future utility is not realized task utility.

## 3. Qualified utility and hard gates

For task i, define a predeclared nonnegative weight w_i, bounded utility u_i and acceptance indicator q_i. The aggregate is

```text
U = sum_i(w_i * q_i * u_i)
IP = U / C_lifecycle
```

Unsolved, rejected and abstained requests remain in the demand denominator; record their categories separately. Partial utility is admissible only if the frozen contract permits it. Report coverage, quality, latency, failure severity and uncertainty with IP. Mandatory semantic, safety and authorization conditions are separate deployment gates. A hard violation cannot be purchased away by aggregate savings. A missing gate decision is not a pass.

For positive costs and baseline utility, relative productivity is `(U_t/C_t)/(U_b/C_b)-1`. Cost savings are `1-C_t/C_b`. These quantities differ even at equal utility. If baseline productivity or a denominator is zero, report the underlying observations rather than an undefined ratio. Use noninferiority on utility and coverage before asserting cost advantage; where no common utility or cost scale is defensible, report Pareto comparisons.

## 4. Lifecycle accounting

| Cost category | Included work |
|---|---|
| Generation | Proposal, synthesis, unsuccessful candidates |
| Qualification | Tests, counterexamples, independent evaluation |
| Integration | Adapters, bindings, composition, migration setup |
| Execution | Actual application computation and effects |
| Organization | Indexing, discovery, scheduling, coordination |
| Learning | Feedback, controlled experiments, training and policy revision |
| Maintenance | Version upkeep, invalidation, incident repair and retirement |
| Governance | Authorization, oversight, auditing and containment |

Use mutually exclusive activity records. For example, a test performed during learning is charged once, under the declared accounting rule, not to both learning and qualification. Record labor, compute, tokens, energy and latency separately where available. Monetary or normalized cost conversions require explicit rates. Shared infrastructure is allocated once across the declared cohort; transfers between participants are not additional system-wide resource consumption. Report participant-level costs separately to expose distributional effects. Sunk assets, future investments and amortization assumptions must be visible. Count failed proposals and abandoned experiments, not just successful deliveries.

## 5. Four leverage interventions

| Factor | Off | On | Principal attribution question |
|---|---|---|---|
| G | Independent proposal | Reusable scoped Mother FIU | Does generation reuse lower qualified method cost? |
| L | Local feedback | Qualified cross-task feedback and shared learning | Does learning improve future demand performance? |
| R | Independent resource production | Qualified shared resources and Delta-aware reuse | Does reuse save more than discovery, validation and upkeep cost? |
| C | Repeated assembly | Reusable composition contracts and subflows | Does composition reduce integration work without semantic loss? |

A frozen Mother FIU can provide G without L. Shared repair policies may provide L without G, but a particular implementation of mother learning may require G. R is not equivalent to C: a reusable schema does not imply a reusable intermediate result. Define each switch operationally before running the experiment. Conventional systems may already implement all four mechanisms; factor-off conditions are diagnostic ablations, not necessarily competitive baselines.

## 6. Comparative architectures

Inherit B0–B4 from [Baselines and Related Work](BASELINES-AND-RELATED-WORK.md): native independent execution; strong conventional architecture; conventional architecture plus IU/FIU contracts; generational organization; controlled growing intelligence. Use the strongest applicable conventional factory, typed workflow, incremental engine, adaptive system or solver. Give competitors equivalent tools, permitted data, model access and tuning opportunity. Report equal-budget utility and equal-utility cost comparisons separately. Include the costs of baseline construction and tuning as well as FIU construction and tuning.

The B-series is an architecture comparison; G/L/R/C is a mechanism attribution design. Do not equate a B-series arm with a factorial arm unless its actual intervention configuration is documented.

## 7. Factorial attribution

For four independently switchable binary mechanisms, enumerate 16 arms. Let K(S) be the total lifecycle cost of active set S at matched qualified utility. The conditional marginal saving of factor a is `K(S)-K(S union {a})`. Average over the eight backgrounds excluding a for its main effect. For two factors a,b, define the interaction in savings as

```text
I_ab(S) = K(S+a) + K(S+b) - K(S) - K(S+a+b)
```

Average over the four backgrounds excluding both. Positive interaction means additional joint saving; negative means overlap or additional overhead. Higher-order interactions may matter. Main effects are average conditional contrasts, not additive shares of the full-arm saving. For an optional additive attribution, use Shapley allocation over all admissible permutations when the full coalition game is defined; it distributes modeled savings, not proven causal responsibility. Do not impute impossible arms. Use nested or conditional designs when a mechanism requires another and report which contrasts cannot be identified.

## 8. Scale and break-even

For N comparable demand units, independent cost `N*b` and organized cost `F+N*r+M(N)` yield an advantage precisely when `N*(b-r)>F+M(N)` at matched utility and passed gates. F is initial investment; r is recurring marginal cost; M(N) includes additional maintenance and governance not already counted. With constant M and b>r, equality occurs at `(F+M)/(b-r)`; strict advantage requires a larger demand. If b<=r and fixed costs are nonnegative, no strict cost advantage exists in this model. Nonlinear M may create multiple crossings or eliminate the advantage. Estimate workload mix and demand uncertainty rather than assuming unlimited reuse.

For F=100, M=20, b=20, r=10, equality is at N=12. At N=30 costs are 600 and 420: 30% cost saving and 42.857% productivity gain at equal utility. These are conditional arithmetic, not observed FIU performance.

## 9. Qualification capacity and risk

In a homogeneous single-period model, expected qualified output is `p*min(G_cap,Q_cap)`, with generation capacity G_cap, evaluation capacity Q_cap and pass probability p. Distinguish these capacity variables from the G factorial switch. Real queues require arrival distributions, evaluation service times, backlog, expiry and heterogeneous task risk. Track false acceptance and rejection against independent evidence. Correlated defects from a mother, shared tool or evaluator may dominate average savings; report cluster-level failures, affected assets, containment cost and recovery time. Never increase apparent yield by weakening acceptance policy.

## 10. Executable accounting reference

The following standard-library kernel reproduces EX-009's synthetic assumptions and adds an exact Shapley allocation and a utility sensitivity check. All costs and outcomes are stipulated, not measured. It does not execute an FIU runtime.

```python
from itertools import combinations, permutations, product
from fractions import Fraction as F

factors = ('G', 'L', 'R', 'C')
fixed = dict(G=60, L=35, R=24, C=30)
saving = dict(G=4, L=3, R=3, C=2)
pairs = {('G','L'): F(3,2), ('R','C'): -1}
empty = frozenset()
full = frozenset(factors)

def cost(s, n=30, overhead=0):
    s = frozenset(s)
    if not s <= full or n <= 0 or overhead < 0:
        raise ValueError('invalid model inputs')
    marginal = 20-sum(saving[x] for x in s)
    marginal -= sum(v for p,v in pairs.items() if set(p)<=s)
    return sum(fixed[x] for x in s)+n*marginal+(overhead if s==full else 0)

def table(n=30, overhead=0):
    return {frozenset(x for x,b in zip(factors,bits) if b):
            cost([x for x,b in zip(factors,bits) if b],n,overhead)
            for bits in product((0,1),repeat=4)}

def main(t,a):
    return sum(t[s]-t[s|{a}] for s in t if a not in s)/F(8)

def interaction(t,a,b):
    return sum(t[s|{a}]+t[s|{b}]-t[s]-t[s|{a,b}]
               for s in t if a not in s and b not in s)/F(4)

def shapley(t):
    out = dict.fromkeys(factors,F(0))
    for order in permutations(factors):
        s = empty
        for a in order:
            out[a] += (t[s]-t[s|{a}])/F(24)
            s = s|{a}
    return out

t = table()
assert len(t)==16
assert t[empty]==600 and t[full]==374
assert t[frozenset('GLR')]==374
assert main(t,'G')==F(165,2)
assert main(t,'L')==F(155,2)
assert main(t,'R')==51 and main(t,'C')==15
assert interaction(t,'G','L')==45
assert interaction(t,'R','C')==-30
assert all(interaction(t,a,b)==0 for a,b in combinations(factors,2)
           if (a,b) not in pairs)
assert sum(shapley(t).values())==226
assert table(1)[full]>table(1)[empty]
assert table(overhead=100)[full]>min(table(overhead=100).values())
assert F(30,374)/F(30,600)-1==F(113,187)
assert F(18,374)<F(30,600)
print('Main effects:', {a: str(main(t,a)) for a in factors})
print('Shapley savings:', {a: str(v) for a,v in shapley(t).items()})
print('14 assertions passed')
```

At N=30, full and GLR tie at cost 374 versus independent cost 600. The full arm saves 37.667% and increases productivity by 60.428% if both deliver 30 utility units. Main effects are G=82.5, L=77.5, R=51, C=15. GL synergy is 45; RC overlap is -30. In this pairwise model the Shapley allocation coincides with the main effects; their sum is 226. This coincidence is not a general property for higher-order interactions. Adding 100 units of full-arm coordination overhead makes the full arm nonoptimal. At N=1 it is more expensive than independent production. If the full arm delivers only 18 utility units, its productivity falls below the independent arm's even before any coverage gate is considered.

## 11. Experimental measurement and uncertainty

Preregister the workload, comparator, practical margin, noninferiority margin, budget, evaluator, stopping rule and uncertainty method. Pair workloads, randomize order, distinguish cold and warm caches, and repeat stochastic runs. Cluster by shared generator, resource, participant or task family where appropriate; repeated executions are not independent transfer evidence. Estimate uncertainty using a justified paired or cluster-aware procedure. Report all attempted arms, failed runs and missing observations. For exact finite arithmetic use exact contrasts, not artificial confidence intervals. Use held-out families and chronological batches for learning, and account for multiple confirmatory comparisons. Follow [Testable Hypotheses](TESTABLE-HYPOTHESES.md) for evidence decisions.

## 12. Production organization learning

A production policy may select a generator, granularity, resource binding, evaluation strategy, reuse/recompute decision or repair target. Compare a frozen policy with a candidate learned policy using the same future demand and independent acceptance rules. Charge policy learning, exploration, failed experiments and migration. Distinguish PL1 application improvement, PL2 generator improvement, PL3 organization improvement and PL4 production design improvement. A durable versioned policy change plus held-out advantage is necessary for a persistent learning claim. A policy that merely selects the cheapest synthetic arm is not evidence of autonomous intelligence learning.

```mermaid
flowchart TD
  A[Demand and independent contracts] --> B[Production policy]
  B --> C[Generation and composition]
  C --> D[Qualified resource binding and execution]
  D --> E[Independent evaluation and cost ledger]
  E --> F[Residual and leverage attribution]
  F --> G[Candidate policy Delta]
  G --> H[Held-out comparison and authorized review]
  H --> B
```

## 13. Measurement record and three-plane traceability

```yaml
trial_id: efficiency-001
protocol_version: 1
workload_ref: demand@1
architecture_arm: B3
factors: {G: true, L: false, R: true, C: true}
accounting_boundary: whole-cohort
qualification_policy_ref: acceptance@1
composition_trace_refs: []
generation_event_refs: []
resource_dependency_refs: []
cost_ledger_ref: null
qualified_utility: null
mandatory_gate_status: not_evaluated
status: proposed
```

Record pinned versions, actual consumption, evaluator independence, authorization, timing and cost provenance. Composition records explain integration and execution; generational records explain shared production and repair; resource records explain reuse and invalidation. Differential events connect before/after comparisons. Unknown dependencies remain unknown. Publish authorized abstractions when raw traces cannot be shared. A ledger entry is not itself qualification evidence.

## 14. Hypothesis and roadmap alignment

| Global hypothesis | Efficiency investigation | Milestone |
|---|---|---|
| H01–H02 | Representation and integration effort at semantic fidelity | M1 |
| H03 | Generator construction, marginal generation and break-even | M2 |
| H05–H06 | Resource reuse, impact localization and recomputation | M3 |
| H04 | Shared repair versus local repair and incorrect attribution | M4 |
| H08–H09 | Distillation investment and held-out reuse | M5 |
| H07, H10 | Collective leverage and learned production policy | M6 |

M0 establishes strong baselines and accounting instrumentation. Governance applies throughout. EX-005, EX-007, EX-010 and EX-011 remain priority implementation entries; EX-009 provides attribution arithmetic and EX-012 provides an integrated reference. Negative results should identify the scope, mechanism and competing explanation rather than discard the whole architecture.

## 15. Research boundaries and relay

This framework adds an accounting and attribution convention, not a universal scaling law. The synthetic demonstration cannot establish actual lifecycle costs, generalization, independent qualification, real agent behavior or ASI. Future work should measure heterogeneous workloads, shared defect costs, decentralized incentives, nonlinear coordination, qualification capacity and policy learning. Retain unsuccessful arms and counterexamples as research assets. Compare against mature systems that already implement equivalent mechanisms. Update the evidence ledger only with scoped, traceable results.

**Related documents:** [Claims and Evidence](CLAIMS-AND-EVIDENCE.md), [Structural Claims Registry](STRUCTURAL-CLAIMS-REGISTRY.md), [Testable Hypotheses](TESTABLE-HYPOTHESES.md), [Baselines](BASELINES-AND-RELATED-WORK.md), [SPEC-012](../specs/SPEC-012-Intelligence-Productivity-and-MVP-Evaluation.md), [EX-009](../examples/EX-009-Collective-Learning-Leverage-Experiment.md), [Open Residuals and Relay](OPEN-RESIDUALS-AND-RELAY.md), [MVP Validation Roadmap](MVP-VALIDATION-ROADMAP.md).

**Release principle:** Measure qualified utility and full lifecycle cost together; attribute leverage under controlled comparisons; learn production organization only when future evidence justifies the change.
