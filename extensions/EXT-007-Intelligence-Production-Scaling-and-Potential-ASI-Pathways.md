# EXT-007 — Intelligence Production Scaling and Potential ASI Pathways

**Research program:** Flow Intelligence Units (FIU)  
**Version:** v0.1.0  
**Status:** Proposed research extension; conditional models and deterministic reference experiment, not an empirical demonstration of ASI.

## Abstract

Scaling intelligence need not be restricted to increasing the capacity of a single computational substrate. This extension investigates whether the production, qualification, composition, reuse and learning of intelligence capabilities can themselves become scalable engineering activities. It connects Intelligence Units (IU), Flow Intelligence Units (FIU), Mother–Child FIU relations, shared resources, Intelligence Design Automation (IDA), Multi-substrate Technology Evolution (MTE), and Collective Learning. The central hypothesis is that qualified intelligence production may become more productive when its generation and organization mechanisms become explicit learning objects. This is a possible research pathway toward more capable intelligence systems, not a sufficient condition for artificial superintelligence (ASI). A bounded reference experiment illustrates qualification bottlenecks and lifecycle cost trade-offs.

![Intelligence stock, productivity and scaling](../figures/Fig-014-Intelligence-Stock-Productivity-and-Scaling.png)

*Figure 014. Intelligence stock and productivity are distinct scaling observables.*

![Growing intelligence production and MTE pathways](../figures/Fig-020-Growing-Intelligence-Production-and-MTE-Pathways.png)

*Figure 020. Candidate multi-substrate evolution pathways; arrows represent proposed mechanisms rather than established evolutionary laws.*

## 1. Research question

Can a system improve not only the methods with which it solves problems, but also the methods with which it produces, qualifies and organizes those methods? The question concerns the mode of intelligence production. A successful answer would require repeatable evidence of improved capability or productivity on future tasks, including the cost of maintaining the production system itself.

The industrial analogy is useful: standard components, reusable designs and automated design tools can change production economics. However, intelligence capabilities are often context-sensitive, stochastic and difficult to specify exhaustively. Industrial organization does not remove these differences.

## 2. Scaling dimensions and their boundaries

| Dimension | Scaling object | Required observation |
|---|---|---|
| Parameter | Model capacity and training resources | Capability versus compute and data |
| Language | Expressive and organizational use of language | Transfer and task coverage |
| Method | Qualified application methods | Nonredundant coverage and utility |
| Generation | Qualified method-producing capability | Yield on new task contracts |
| Composition | Coordinated IU/FIU architectures | Whole-flow utility and integration cost |
| Resource | Shared tools and intermediate results | Valid reuse and lifecycle savings |
| Qualification | Evaluation and counterexample capacity | Error detection and evaluation throughput |
| Collective learning | Distributed evidence and learning | Transfer across independent task families |
| Production organization learning | Policies governing the preceding activities | Future production improvement |

These are analytical lenses, not independent additive variables. Parameter and language scaling refine the substrate lens of FIU-014; method scaling measures a product-level outcome; production organization learning refines learning and organization across the original seven dimensions. No new normative taxonomy is required in SPEC-012.

Language Scaling is particularly relevant to LLM-mediated specification, proposal and coordination. More language output alone is not evidence of greater intelligence.

## 3. Intelligence stock, capability and productivity

Intelligence Stock is the inventory of qualified, versioned capabilities within a stated scope. Counting artifacts without accounting for duplication, expiry and applicability overstates stock. A stock report should distinguish active, restricted, suspended and superseded assets and report coverage of a defined task population.

Capability is measured through performance on tasks, including novelty, robustness, transfer, resource constraints and failure handling. Stock can increase while capability remains unchanged. Productivity can improve while capability remains unchanged, and capability can improve at greater cost.

Following SPEC-012, define `IP = U_qualified / C_lifecycle`, with positive lifecycle cost and a fixed evaluation horizon. Utility weights and qualification gates must be fixed before comparison. Mandatory safety or authorization failures are not compensable by higher utility elsewhere.

## 4. Production as a multi-plane organization

The Composition Plane describes components, interfaces and actual calls. The Generational Plane records generation events and Mother–Child relations. The Resource Plane records material dependencies, bindings and shared resources. Differential Lineage records version changes across these views.

The three planes allow a production residual to be localized at a child, a generator, a shared resource, an evaluator or a coordination policy. They do not establish causation by themselves. Actual dependency evidence and controlled interventions remain necessary.

```mermaid
flowchart TD
    D[Task demand] --> G[Method Generation FIU]
    G --> C[Candidate method family]
    C --> Q[Independent qualification]
    Q -->|admitted| A[Application FIU]
    Q -->|residual| R[Residual localization]
    A --> E[Application evidence]
    E --> R
    R --> L[Controlled production learning]
    L -->|candidate version| G
    S[Shared resource plane] --> G
    S --> A
    B[Budget and governance] --> Q
    B --> L
```

## 5. Generational scaling and controlled proliferation

A Mother FIU can generate multiple Child FIUs for related contracts. The generation relation is distinct from composition and differential derivation. A child may itself become a generator, subject to separate qualification and bounded authority.

A useful generator must produce admissible methods for previously unseen task combinations, not merely emit more candidates. Measure generation yield, qualification cost, diversity of valid coverage and correlated failures. Updating a mother does not automatically replace or invalidate all existing children. Selective regeneration, retention and repair must be justified by impact analysis.

## 6. Four collective learning leverage mechanisms

Generation leverage amortizes the cost of a reusable generator. Learning leverage allows qualified cross-child evidence to improve shared mechanisms. Resource leverage reduces repeated work through valid shared tools and intermediate results. Composition leverage reuses coordinated structures rather than rebuilding every flow.

Their effects may interact positively or negatively. A shared generator can amplify a common defect; shared caches can increase invalidation costs; composition can introduce coordination failures. EX-009 provides a factorial accounting framework. A real experiment should compare meaningful combinations under equal task and resource conditions rather than assume additive savings.

## 7. Qualification-limited scaling

Let G be candidate production capacity per interval, Q the number of candidates that can be evaluated to the required standard, and p the fraction of evaluated candidates that qualify. Under a simplified homogeneous steady-state model, qualified throughput is `T = p * min(G, Q)`.

This is an accounting approximation, not a universal scaling law. Selection bias, variable evaluation effort, queues, correlated defects and delayed evidence can change the yield. When G exceeds Q, more generation can create backlog without increasing qualified output. Candidate admission must be bounded; evaluation standards must not be weakened merely to increase throughput.

Qualification itself can be organized into FIUs for test selection, counterexample generation, evidence aggregation and residual diagnosis. Changes to these mechanisms require independent evaluation against stable external criteria.

## 8. Composition and granularity relay

A system may scale through larger flows, deeper recursive composition or more specialized components. Each creates additional interface and coordination obligations. A qualified node does not imply a qualified whole flow.

Granularity Relay selects the coarsest sufficient admissible capability, with finer localization when residuals demand it. The selection policy may itself be learned. Recursion depth, total calls, concurrency and resource use must remain bounded. Unknown effects or unresolved dependencies require abstention or escalation rather than uncontrolled continuation.

## 9. Resource scaling and Delta-aware reuse

Shared Resource Plane assets include tools, intermediate results, structural representations, methods, evidence and learning resources. Reuse is admissible only under compatible semantics, valid dependencies, current qualification, authorization, freshness and integrity.

A controlled Delta can preserve unaffected computations while invalidating affected results. Unknown impact must not be treated as demonstrated independence. Resource promotion and specialization allow scope to evolve without silently rewriting historical bindings. Measure the overhead of discovery, validation, storage and invalidation alongside avoided computation.

## 10. Production organization learning

Distinguish four functional learning targets: PL1 product methods; PL2 generation methods; PL3 production organization; PL4 production design methods. These are not obligatory stages or claims about internal neural layers.

PL3 may learn which generator to select, which evidence to collect, how to allocate evaluation capacity or when to reuse resources. PL4 may learn how to design such organization mechanisms through IDA. The improvement target must be future qualified production under fixed external objectives, not self-reported success. Every candidate policy remains subject to independent acceptance, versioning and rollback constraints.

## 11. LLM as a potential production pioneer

LLMs can propose methods, alternative representations and compositions through language. Whether they have learned transferable implicit Mother Methods or production organization mechanisms remains a behavioral research hypothesis. A fluent explanation or successful individual solution is insufficient evidence.

Use the G0–G6 protocol of EX-010: frame a task family, elicit observable methods, abstract competing generators, implement explicit FIUs, test unseen combinations, compare alternatives, and evaluate controlled residual-driven revisions. Distinguish in-context adaptation, external tool integration and persistent parameter learning. EXT-005 develops the bidirectional transfer mechanisms.

## 12. MTE and integrated intelligence

A possible production architecture combines LLM proposal and language mediation, SI structural localization, SQL in-situ data computation, numerical methods, symbolic verification and authorized Agent execution. These responsibilities are candidate professional divisions, not exclusive substrate boundaries.

Cross-substrate identity requires a stable capability contract and scoped qualification. Migration, coexistence, specialization and hybridization are all legitimate outcomes. IDA may help search and qualify alternative architectures; it must be compared with conventional synthesis, workflow and optimization tools.

## 13. Potential ASI pathways and non-implications

ASI is used here as a broad research notion of systems substantially exceeding human capabilities across a wide range of consequential cognitive tasks. No universally accepted threshold is assumed.

Candidate pathways include continued model scaling, specialized multi-substrate integration, growing method-generation systems and federated collective production. They may coexist or interact. FIU research primarily addresses the organization and production mechanisms of the latter three, while remaining compatible with model scaling.

None of the following implies ASI: a larger registry, faster candidate generation, recursive composition, successful local self-improvement, lower cost per task, or a large number of cooperating agents. Broad generalization, reliability, meaningful task coverage and independent evaluation would still be necessary. Physical resources, data availability, evaluation difficulty and diminishing returns may constrain all pathways.

## 14. Conditional lifecycle economics

For N comparable qualified demands, let independent production cost be `N*b`. Let organized production cost be `F + N*r + M(N)`, where F is setup and initial qualification, r is marginal lifecycle cost, and M is additional maintenance and governance not already counted in r.

At equal qualified utility, the organized architecture has a cost advantage only if `N*(b-r) > F + M(N)`. With F=100, b=20, r=10 and constant M=20, equality occurs at N=12. At N=30, costs are 600 and 420: a 30% reduction and a 42.86% productivity increase. These are illustrative units, not measured performance. Nonlinear coordination costs or lower qualification yield can eliminate the advantage.

## 15. Bounded reference laboratory

The following executable Python kernel demonstrates two accounting effects: qualification bottlenecks and conditional lifecycle savings. It does not implement a real generator, evaluator, LLM, Agent or autonomous learning loop. Candidate yield is imposed by a rational parameter; fractional throughput represents an expected rate, not a fractional admitted artifact.

```python
from fractions import Fraction


def throughput(g, q, p):
    if type(g) is not int or type(q) is not int or min(g, q) < 0:
        raise ValueError('invalid capacity')
    if not 0 <= p <= 1:
        raise ValueError('invalid yield')
    evaluated = min(g, q)
    return evaluated * p, g - evaluated


def costs(n, b=20, r=10, f=100, m=20):
    if n < 1 or min(b, r, f, m) < 0:
        raise ValueError('invalid cost input')
    return n*b, f+n*r+m


p = Fraction(4, 5)
assert throughput(50, 50, p) == (40, 0)
assert throughput(100, 50, p) == (40, 50)
assert throughput(100, 100, p) == (80, 0)
assert throughput(100, 100, Fraction(2, 5)) == (40, 0)
assert throughput(0, 100, p) == (0, 0)
assert throughput(100, 0, p) == (0, 100)
assert costs(1) == (20, 130)
assert costs(12) == (240, 240)
assert costs(30) == (600, 420)
a, b = costs(30)
assert Fraction(a-b, a) == Fraction(3, 10)
assert Fraction(a, b)-1 == Fraction(3, 7)
assert costs(30, m=250)[1] > costs(30, m=250)[0]
print('12 assertions passed')
```

| Scenario | G | Q | Yield | Qualified rate | Unevaluated candidates |
|---|---:|---:|---:|---:|---:|
| Balanced baseline | 50 | 50 | 0.8 | 40 | 0 |
| Generation-only scaling | 100 | 50 | 0.8 | 40 | 50 |
| Balanced capacity scaling | 100 | 100 | 0.8 | 80 | 0 |
| Lower-quality candidates | 100 | 100 | 0.4 | 40 | 0 |

Unevaluated candidates are counted for one interval only; no persistent queue is simulated. The experiment illustrates conditional arithmetic, not evidence of real intelligence scaling.

## 16. Comparative experimental architecture

| Arm | Architecture |
|---|---|
| A | Direct LLM or Agent with fixed task budget |
| B | Conventional workflow, retrieval, tools and parameterized factories |
| C | Qualified IU/FIU composition and reusable resources |
| D | C plus Mother FIU and cross-child feedback |
| E | D plus bounded production organization learning |

Include deterministic domain solvers wherever available. Use identical task distributions, evaluation policies, tool access and comparable total budgets. Separate development families from held-out families; account for shared ancestry when estimating uncertainty. Report failure rates, abstentions, qualification yield, lifecycle cost, tail latency and coverage. Record all failed candidates and human intervention costs. No arm should receive privileged access to held-out answers.

## 17. Testable hypotheses and falsification

| ID | Hypothesis | Evidence against the hypothesis |
|---|---|---|
| IPS-H01 | Qualified method stock improves task coverage | Added assets are redundant or coverage does not improve |
| IPS-H02 | Mother FIU improves lifecycle productivity | Setup and qualification costs outweigh marginal savings |
| IPS-H03 | Qualification scaling removes production bottlenecks | Error detection deteriorates or throughput does not improve |
| IPS-H04 | Composition and resource reuse improve constrained utility | Integration and invalidation costs dominate |
| IPS-H05 | Cross-child learning improves unseen-family performance | Gains disappear under independent controls |
| IPS-H06 | Multi-substrate integration improves comparative capability | Strong single-substrate baselines match or exceed it |
| IPS-H07 | Production organization learning improves future production | Policy changes fail held-out evaluation or increase risk |

These hypotheses refine the repository-wide H01–H10 research program. They do not constitute a test for ASI. Register effect sizes, uncertainty and stopping criteria before empirical trials.

## 18. Scaling governance and stopping conditions

Production and qualification must scale together. Separate proposal authority from acceptance and deployment authority. Use immutable versions, scoped credentials, explicit effect permissions and bounded resource budgets. No generated capability inherits authority simply because of its lineage. External effects may be irreversible even when internal state is restored.

Stop or suspend production when qualification capacity is exhausted, dependencies are unknown, authorization expires, correlated failures exceed agreed limits, or the system cannot reliably reconcile external effects. Preserve human oversight, incident reporting and independent review. Production learning must not modify its own mandatory acceptance standards or expand its permissions. EXT-008 develops these governance requirements in greater depth.

## 19. MVP roadmap and relay opportunities

M0 establishes strong baselines and a fixed evaluation contract. M1 implements IU/FIU identity and composition. M2 introduces bounded Mother–Child generation. M3 adds resource dependencies and Delta-aware reuse. M4 evaluates generational feedback. M5 evaluates LLM and Agent distillation. M6 measures collective production productivity and organization learning.

A practical first relay is to vary generation and qualification budgets independently on a small task family. A second is to measure cross-child repair versus independent repair with injected and naturally occurring defects. A third is to compare learned production policies with fixed scheduling and conventional optimization. Progress requires reproducible evidence, not increasing recursion depth for its own sake.

Open questions include how to measure nonredundant intelligence stock, estimate evaluation reliability under distribution shift, identify correlated generator defects, and determine when production organization learning ceases to provide marginal value.

## 20. Conclusion and research boundaries

The proposed direction is a transition from scaling intelligence products toward scaling the qualified production and learning of intelligence capabilities. Its possible value lies in making production mechanisms explicit, reusable, comparable and improvable. It is not a claim that industrialized intelligence production necessarily yields ASI, that FIU is a necessary architecture, or that recursive improvement is unbounded.

> Scale qualified capability, not merely candidate volume; learn production mechanisms only under independent comparative evidence and bounded governance.

### Related repository assets

- [FIU-014 — Intelligence Productivity and Generational Scaling](../papers/FIU-014-Intelligence-Productivity-and-Generational-Scaling.md)
- [FIU-017 — MTE and Growing Intelligence Production Systems](../papers/FIU-017-MTE-and-Growing-Intelligence-Production-Systems.md)
- [SPEC-012 — Intelligence Productivity and MVP Evaluation](../specs/SPEC-012-Intelligence-Productivity-and-MVP-Evaluation.md)
- [EX-009 — Collective Learning Leverage Experiment](../examples/EX-009-Collective-Learning-Leverage-Experiment.md)
- [EX-012 — Integrated Intelligence Production MVP](../examples/EX-012-Integrated-Intelligence-Production-MVP.md)
- [EXT-002 — Recursive Production](EXT-002-Recursive-Production-of-Intelligence-Production-Capability.md)
- [EXT-008 — Governance](EXT-008-Governance-of-Recursive-and-Industrialized-Intelligence-Production.md)
- [Research roadmap](../research/MVP-VALIDATION-ROADMAP.md)

**Release note:** v0.1.0 introduces a conditional scaling framework and a bounded arithmetic reference experiment. Empirical scaling laws, autonomous production learning, cross-domain generalization and ASI claims remain unvalidated. Related-work comparisons and repository-relative links require release review.
