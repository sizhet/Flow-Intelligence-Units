# EXT-001 — Intelligence Unit Scaling and Composition Laws

**Research program:** Flow Intelligence Units (FIU)  
**Version:** v0.1.0  
**Track:** Theoretical Extensions  
**Status:** Proposed research framework and testable hypotheses; no empirically established scaling law.

## Abstract

The accumulation of Intelligence Units (IUs) and Flow Intelligence Units (FIUs) creates opportunities for scaling intelligence through composition, generation, resource sharing, and collective learning. Yet population growth, capability growth, organizational complexity, and intelligence productivity are distinct quantities. This extension proposes a framework for studying their relationships under explicit task distributions, qualification contracts, resource constraints, and computational substrates. It develops candidate composition principles, conditional bounds, counterexamples, and experiments rather than asserting a universal power law. Particular attention is given to recursive granularity, Mother–Child generation, correlated defects, and the possibility of learning the organization of intelligence production itself.

![Intelligence stock, productivity and scaling](../figures/Fig-014-Intelligence-Stock-Productivity-and-Scaling.png)

*Figure 014 — Research dimensions of intelligence stock, productivity and scaling. The relationships are proposed research objects, not measured universal laws.*

## 1. Research question

How does a population of individually identifiable and callable intelligence capabilities become a more capable collective system? Adding a unit may introduce a new operation, improve an existing operation, provide redundancy, or merely duplicate existing capability. Connecting units may unlock a task that neither can solve alone, or introduce coordination failures. Generating additional units may reduce production cost while increasing correlated risk.

The relevant question is therefore not simply how many units exist, but which qualified capabilities become available, under what organization, at what cost, and with what evidence. The organization and its production mechanism are themselves potential learning objects.

## 2. Objects and measurement boundaries

An IU is an identifiable, callable, composable and evaluable organizational unit of intelligence capability. An FIU realizes capability through the organization, coordination, generation, execution or evolution of a flow of interacting intelligence activities. Neither definition requires autonomous learning.

Distinguish a contract identity, an implementation version, a binding, an execution, and a qualification record. Counting executions as new units artificially inflates population. Counting versions as independent capabilities can similarly exaggerate growth. Report both unique capability identities and active qualified versions, with the counting perspective explicitly fixed.

An IU may be a component at one granularity and a composite system at another. A scaling study must fix its counting granularity or report a hierarchical inventory without double counting nested capabilities.

## 3. Six scaling dimensions

| Dimension | Observable quantity | Important confounder |
|---|---|---|
| Population | Number of distinct registered IU identities | Duplicate identities and inactive versions |
| Capability | Qualified task coverage and utility | Changing task distributions |
| Composition | Qualified composite capabilities and coordination quality | Counting candidate graphs as working systems |
| Generational | Qualified child production per budget | Correlated defects and verification backlog |
| Learning | Improvement on future tasks per learning budget | Memorization and evaluation leakage |
| Productivity | Qualified utility per lifecycle cost | Omitted maintenance and governance |

These six analytical dimensions complement, rather than replace, the seven engineering scaling dimensions in FIU-014 and SPEC-012: substrate, generation, qualification, composition, resource, learning and collective scaling. Substrate and qualification capacity are cross-cutting constraints; resource and collective organization influence several of the six observables.

## 4. A task-relative capability measure

Let T be a fixed evaluation task set with nonnegative weights w(t), summing to one. For architecture A and budget B, define q(A,t,B) as one only when mandatory qualification gates are satisfied and zero otherwise. Let u(A,t,B) be normalized task utility in [0,1].

```text
Coverage(A,B) = sum_t w(t) q(A,t,B)
Utility(A,B)  = sum_t w(t) q(A,t,B) u(A,t,B)
IP(A,B)       = Utility(A,B) / LifecycleCost(A,B)
```

The cost denominator must be positive. Coverage and utility are not intrinsic scalar measures of general intelligence. They depend on the task distribution, evaluation contract, budget, environment and observation period. For stochastic execution, estimate expectations and uncertainty across repeated trials. Report severe violations separately; a high aggregate score cannot compensate for prohibited effects.

Intelligence stock is the inventory of qualified assets and their applicability, not the sum of all generated artifacts. Stock can grow while utility remains unchanged on a particular task distribution.

## 5. Candidate principle C1 — Conditional monotonicity

If a new unit is added to an architecture without removing existing options, and the original execution remains feasible under the same budget and constraints, the best achievable utility cannot decrease: the original policy remains available.

This is a conditional statement about an ideal feasible policy set, not a guarantee about an implemented selector. Mandatory integration overhead, routing mistakes, resource contention, changed authorization, or reduced evaluation capacity can violate its assumptions. Observed utility may decrease after expansion.

A useful experiment compares optional registration, mandatory routing, and adaptive selection while preserving the original policy as a control. Measure the cost of discovering and selecting the added capability.

## 6. Candidate principle C2 — Complementarity and redundancy

For fixed tasks, define the independently qualified coverage sets S(A) and S(B). The coverage of a selector that can choose either unit, assuming free correct selection and unchanged execution conditions, is the weighted measure of their union.

```text
coverage_union = coverage_A + coverage_B - coverage_intersection
```

Overlap is not necessarily waste: redundancy can improve availability, robustness or comparative verification. Its value must be evaluated under an explicit failure model.

A composed flow can additionally solve tasks outside the union. Define a composition surplus relative to a declared baseline selector:

```text
Surplus(A,B) = Utility(compose(A,B)) - Utility(select(A,B))
```

The surplus may be positive, zero or negative. The comparison must include equal resource budgets and actual coordination costs. A positive surplus does not establish consciousness, general intelligence or an unexplained emergent mechanism; it establishes a task-relative benefit of the tested organization.

## 7. Candidate principle C3 — Combinatorial opportunity versus qualified composition

With n distinct units, there are n(n-1) ordered pairs of different units. With unrestricted repetition, there are n^k ordered sequences of length k. These counts are opportunities for candidate generation, not counts of useful FIUs.

Contracts, state transitions, data semantics, permissions, timing, numerical tolerances and effect constraints eliminate many candidates. Independent whole-flow qualification eliminates further candidates. Even compatible edges do not establish global correctness.

Define a candidate funnel:

```text
Enumerated -> Structurally compatible -> Authorized for testing
           -> Executed -> Qualified -> Retained
```

Measure each transition, including rejected and inconclusive candidates. An efficient composition method should reduce unnecessary exploration without silently eliminating valuable alternatives. Differential trees, CCC localization and typed interfaces are candidate mechanisms for this reduction; compare them with ordinary typed search and workflow synthesis.

## 8. Candidate principle C4 — Recursive granularity and organization cost

Hierarchical FIUs may encapsulate repeated subflows, reducing the number of interfaces exposed to a caller. A balanced tree with branching factor b and depth d can contain b^d leaves, but that identity does not imply exponential intelligence growth or logarithmic total execution cost.

A call that must visit every leaf still incurs work proportional to the visited leaves. Hierarchy can improve localization when relevant branches can be pruned, but it can also hide dependencies or introduce serialization overhead.

Granularity Relay should select the coarsest sufficient admissible capability, with finer localization triggered by residuals or contract mismatches. Compare flat search, fixed hierarchy and adaptive granularity using visited nodes, latency, missed candidates, qualification quality and maintenance cost. Learn the granularity policy only when future-task evidence supports improvement.

## 9. Candidate principle C5 — Whole-flow qualification

Per-node intelligence, transition intelligence and whole-flow intelligence have distinct responsibilities. A qualified node does not automatically qualify its composition. For example, two independently correct transforms may disagree on units, time alignment or missing-value semantics.

Under the special assumption of independent mandatory node successes with probabilities p_i, serial flow success is the product of p_i. Without independence this formula is not justified. Shared tools, common generators and common evaluators can induce strong dependence.

For ten independent mandatory nodes with success probability 0.99 each, serial success is approximately 0.9044. This illustrative calculation shows why composition length and qualification capacity matter. Redundancy, recovery, conditional paths and correlated failures require different models.

## 10. Candidate principle C6 — Generational leverage and correlated risk

A Mother FIU can produce a family of Child FIUs. The production benefit depends on how much of the generation mechanism transfers across tasks and how much qualification each child requires.

For N demanded children, compare independent production cost N*b with shared generation cost F + N*r + M(N), where F includes generator construction and qualification, r is marginal child production and qualification, and M includes additional coordination and maintenance. Shared generation is cheaper only when N*(b-r) exceeds F+M(N), at comparable qualified utility.

A shared generator may propagate a defect across many children. Preserve immutable generation events, actual resource dependencies and independent child qualification. A common failure signature motivates a generational hypothesis, but does not prove it. Compare mother, child, resource, evaluator and environment interventions before promoting a repair.

## 11. Candidate principle C7 — Resource and composition interactions

Resource reuse and composition reuse are different mechanisms. A shared intermediate result can serve unrelated methods; a reusable FIU may execute without sharing any intermediate results. Both can reduce the same cost, however, so their savings cannot always be added.

For two mechanisms X and Y, define the conditional cost interaction:

```text
I_XY = C_X + C_Y - C_none - C_XY
```

Positive values indicate extra joint savings; negative values indicate overlap or interference under the tested background. Use EX-009 for factorial designs covering generation, learning, resource and composition leverage. If a factor requires another factor, use a nested design instead of treating impossible configurations as valid observations.

## 12. Candidate principle C8 — Qualification-limited scaling

Let g be candidate production rate and v be qualification service capacity, both measured in comparable candidate units per time. In a simplified queue with no other exits, sustained g > v causes backlog growth at rate g-v. Qualified throughput cannot exceed v in that model, and can be lower because candidates fail.

Real qualification costs vary by artifact, risk and dependencies. Shared evidence may reduce repeated work only when its scope and provenance remain valid. Independent review, counterexamples, regression tests and authorization cannot be omitted merely to increase throughput.

Measure queue age, rejection rate, evidence reuse, correlated failures and qualified throughput alongside generation speed. Controlled proliferation should respect both production and qualification budgets.

## 13. Scaling forms as competing hypotheses

Possible empirical relationships include linear growth, diminishing returns, saturation, threshold effects, superlinear regions and negative returns. No single form is assumed.

A candidate power-law fit over a restricted regime is U(n)=a*n^alpha, with fixed task distribution and budget protocol. Since normalized utility is bounded by one, an increasing unbounded power law cannot hold globally. Compare it with saturating, piecewise and null models using held-out scales and uncertainty estimates. Report the observed range and sensitivity to task mix.

A superlinear region may reflect newly enabled combinations, reduced duplication or a changing task mix. These explanations must be separated experimentally. Do not infer a scaling exponent from combinatorial counts alone.

## 14. A minimal executable counterexample laboratory

The following standard-library model distinguishes population, coverage and composition. It uses manually specified task sets and qualification outcomes; it does not implement a general composition engine.

```python
from fractions import Fraction as F
from itertools import permutations
from math import isclose

TASKS = frozenset({'parse', 'validate', 'report', 'recover'})
A = frozenset({'parse', 'validate'})
B = frozenset({'validate', 'report'})
DUP = A

def coverage(tasks):
    return F(len(tasks & TASKS), len(TASKS))

def productivity(tasks, cost):
    if cost <= 0:
        raise ValueError('positive cost required')
    return coverage(tasks) / cost

selector = A | B
composite = selector | {'recover'}  # stipulated qualified fixture
assert coverage(A) == F(1, 2)
assert coverage(A | DUP) == coverage(A)
assert coverage(selector) == F(3, 4)
assert coverage(composite) - coverage(selector) == F(1, 4)
assert productivity(composite, 40) < productivity(selector, 20)
assert productivity(composite, 24) > productivity(selector, 20)
assert len(list(permutations(range(5), 2))) == 20
assert isclose(0.99**10, 0.9043820750088044)
assert 30*20 == 600
assert 120 + 30*10 == 420
assert F(600, 420)-1 == F(3, 7)
assert 120 + 12*10 == 12*20
print('12 assertions passed')
```

The same stipulated composition increases coverage from 75% to 100%. At cost 40 rather than 20, productivity falls; at cost 24, productivity rises. These are mathematical counterexamples to unconditional claims, not measured FIU performance. The assumed additional recovery capability must be independently established in a real experiment.

## 15. Three-plane scaling instrumentation

Composition Plane records actual calls, component bindings, transitions and whole-flow evidence. Generational Plane records generator versions, generation events and child families. Resource Plane records actual dependencies, reusable payloads and compatibility decisions. Differential lineage crosses these views rather than constituting an obligatory fourth plane.

A single versioned event registry can support all three projections in the MVP. Track counts at each granularity, deduplicate evidence by provenance, and distinguish shared ancestry from independent observations. Missing dependency records imply uncertainty, not independence.

```yaml
scaling_observation:
  experiment_id: scale-fixture-001
  architecture_ref: candidate-architecture-v1
  task_distribution_ref: frozen-task-set-v1
  granularity: callable_contract
  budget_ref: equal-budget-v1
  qualification_policy_ref: evaluator-v1
  population_count: null
  qualified_coverage: null
  qualified_utility: null
  lifecycle_cost: null
  evidence_refs: []
  status: planned
```

Null values are deliberately unmeasured, not zero. A production observation must pin actual implementation and resource versions.

## 16. Comparative experimental design

Use strong baselines: conventional modular software, typed workflows, parameterized factories, ordinary caches and established search methods. For LLM and Agent experiments include direct generation and mature orchestration under comparable tool access.

Vary population size, task diversity, composition depth, generator family size, resource sharing and qualification budget. Use both fixed total budget and fixed per-task budget regimes, clearly labeled. Hold evaluation contracts constant; use unseen task families or temporal splits when appropriate. Record all attempted tasks, including abstentions and failures.

Estimate marginal effects and interactions with repeated trials where stochasticity exists. Separate construction, execution, qualification, learning, maintenance, integration, organization and governance costs. Compare Pareto frontiers when utility, latency and risk cannot responsibly be collapsed into a single score.

## 17. Testable hypotheses

| ID | Hypothesis | Evidence against it |
|---|---|---|
| SCL-H01 | Typed reusable contracts reduce integration cost in repeated tasks | Equal or higher cost at matched utility |
| SCL-H02 | Adaptive granularity reduces localization work | No improvement or unacceptable missed candidates |
| SCL-H03 | Complementary composition expands qualified coverage | No additional qualified tasks after controlling budget |
| SCL-H04 | Shared generation improves family production efficiency above a threshold | Qualification and maintenance erase savings |
| SCL-H05 | Cross-child residual learning improves future generation | Held-out failures persist or increase |
| SCL-H06 | Delta-aware reuse reduces redundant work safely | Stale results or overhead erase benefit |
| SCL-H07 | Learning production policy improves future productivity | Fixed policies match or outperform it |
| SCL-H08 | Qualification capacity constrains useful proliferation | No bottleneck in the tested regime |

These local hypotheses refine the repository-wide H01–H10 program; they do not replace its identifiers. Register thresholds and evaluation protocols before testing.

## 18. Learning the scaling policy itself

A Production Policy Learning FIU may propose changes to population investment, composition depth, generator selection, resource promotion and qualification allocation. Its output is a candidate production policy, not automatic permission to modify the system.

Use controlled Delta experiments with pinned baseline versions, bounded budgets, independent evaluation and rollback of internal state. External effects require reconciliation or compensation; rollback is not a universal undo mechanism. Preserve successful old policies when a new policy is only locally beneficial.

The learning objective is future qualified utility per full lifecycle cost, subject to mandatory safety and authorization constraints. A policy that increases population but lowers future productivity is not automatically an improvement. Recursive policy learning must have explicit stopping criteria and oversight.

## 19. MTE, LLM and open collective scaling

Different computational substrates may support different scaling regimes. LLMs offer implicit proposal and abstraction capabilities; explicit FIU structures offer inspectable contracts, lineage and controlled evolution; SQL systems offer in-situ data operations; numerical and symbolic tools offer specialized calculation and verification. Cross-substrate identity is functional and scoped, not a claim of identical internal mechanisms.

Active distillation can investigate whether transferable generation capability exists in LLM behavior. Agent-to-FIU extraction can convert observable activities into candidate reusable assets. Both require independent transfer qualification. Sharing a generator or resource across an open ecosystem may increase collective leverage while also spreading common defects. Federated evidence, permissions and diversity of implementations remain important.

The analogy with integrated circuits motivates reusable components and intelligence design automation, but physical transistor scaling is not a demonstrated law of intelligence scaling. The possibility of industrialized intelligence production or future ASI pathways remains a research direction, not a consequence of these equations.

## 20. Relay invitation and conclusion

The first implementation should extend EX-012 with instrumentation rather than a large new architecture. Begin with a small task family and conventional baseline, add one mechanism at a time, then investigate interactions and held-out transfer. Publish negative results, cost ledgers, candidate rejection counts and reproducible configurations.

Open residuals include the appropriate granularity for counting intelligence, task-distribution sensitivity, composition surplus under fixed budgets, correlated qualification risk, cross-substrate transfer cost and the conditions under which production organization becomes a useful learning object.

**Core principle:** Scale qualified capability rather than artifact count; qualify composition rather than assume emergence; learn the organization of intelligence production only when comparative evidence supports improvement.

### Related repository assets

- [FIU-004 — Recursive Composition and Multi-Granularity Intelligence](../papers/FIU-004-Recursive-Composition-and-Multi-Granularity-Intelligence.md)
- [FIU-012 — Collective Generational Learning and Comparative Leverage](../papers/FIU-012-Collective-Generational-Learning-and-Comparative-Leverage.md)
- [FIU-014 — Intelligence Productivity and Generational Scaling](../papers/FIU-014-Intelligence-Productivity-and-Generational-Scaling.md)
- [SPEC-012 — Intelligence Productivity and MVP Evaluation](../specs/SPEC-012-Intelligence-Productivity-and-MVP-Evaluation.md)
- [EX-009 — Collective Learning Leverage Experiment](../examples/EX-009-Collective-Learning-Leverage-Experiment.md)
- [EX-012 — Integrated Intelligence Production MVP](../examples/EX-012-Integrated-Intelligence-Production-MVP.md)
- [Next extension — Recursive Production of Intelligence Production Capability](EXT-002-Recursive-Production-of-Intelligence-Production-Capability.md)

*Release note: v0.1.0 proposes conditional principles and experimental designs. The numerical laboratory is synthetic. No empirical universal scaling law, autonomous production-policy learning or ASI result is claimed. Repository-relative links and figure placement require final release verification.*
