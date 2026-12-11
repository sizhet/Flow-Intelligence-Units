# EXT-003 — Intelligence Design Automation and EDA-Inspired Engineering

**Research program:** Flow Intelligence Units (FIU)  
**Version:** v0.1.0  
**Status:** Proposed engineering architecture and testable hypotheses; not a validated industrial platform.

## Abstract

Electronic Design Automation (EDA) provides an instructive precedent for the industrial organization of complex design: reusable components, formal descriptions, synthesis, mapping, verification and iterative optimization. This extension proposes Intelligence Design Automation (IDA) as a demand-driven engineering discipline for designing, generating, integrating and evolving qualified intelligence capabilities. Intelligence Units (IUs), Flow Intelligence Units (FIUs), Mother–Child generation, three-plane organization, shared resources and controlled Delta experiments provide the proposed structural foundation. Unlike conventional hardware design, intelligence production frequently involves uncertain semantics, changing environments, stochastic components and open-ended task families. Consequently, the analogy is functional rather than physical or mathematical. The research objective is to determine when explicit design automation improves qualified intelligence productivity relative to existing workflow builders, program synthesis, compilers and agent orchestration.

![Integrated Intelligence and Design Automation](../figures/Fig-015-Integrated-Intelligence-and-Design-Automation.png)

*Figure 015. Proposed IDA architecture. The EDA analogy motivates engineering interfaces, not a claim that intelligence behaves like digital circuitry.*

## 1. Research motivation

An intelligence system can be built by individually discovering methods, manually connecting tools and repeatedly repairing integration defects. Such artisanal production remains valuable for exploration, especially where task semantics are immature. However, repeated production of related systems creates opportunities to reuse not only methods but also their design and generation mechanisms.

IDA asks whether a task-family specification can be transformed into a qualified intelligence architecture with explicit evidence, dependencies and lifecycle costs. Integrated Intelligence Architecture (IIA) denotes the resulting organization; IDA denotes the design capabilities that produce and improve it. Neither term requires a particular computational substrate.

The highest research intent is the evolution of the mode of intelligence production, rather than automation for its own sake.

## 2. Functional mapping from EDA to IDA

| EDA concept | Candidate IDA counterpart | Important boundary |
|---|---|---|
| Standard cell | Standardized IU | Semantic contracts are not Boolean truth tables |
| IP core | Reusable FIU or method family | Transfer requires applicability evidence |
| HDL | Intelligence architecture description | May contain uncertain or incomplete requirements |
| Logic synthesis | Flow and method synthesis | Candidate search may be heuristic |
| Placement and routing | Substrate binding and resource scheduling | Data locality, privacy and authority matter |
| Timing and power analysis | Latency, cost, capacity and effect analysis | Costs may depend on task distribution |
| Design verification | Independent qualification | Finite tests do not prove open-world correctness |
| Design optimization | Controlled Delta and residual learning | Changes can alter semantics |
| SoC and chiplets | Hierarchical and federated FIUs | Logical integration need not imply physical integration |
| EDA toolchain | IDA design FIUs | Design tools themselves require qualification |

This mapping is a research heuristic. Mature EDA includes formal and empirical verification, optimization under constraints and hierarchical reuse. IDA must inherit the useful engineering principles without importing inappropriate assumptions about determinism, physical layout or completeness of specifications.

## 3. Intelligence component libraries

An IU standard-cell library is a proposed collection of small, independently callable capabilities with stable identities, versioned contracts and evidence. Examples include schema validation, metric computation, CCC comparison, resource lookup and deterministic transformation.

A reusable FIU IP core provides a larger organized capability: a calling path, a normalization pipeline, a trajectory-channel localizer or a method-generation flow. It can contain multiple IUs and other FIUs. A Mother FIU can serve as a parameterized generator of related cores rather than a single fixed implementation.

The term standard means conformance to an explicit interface and qualification scope, not universal applicability. Library registration, compatibility, qualification, authorization and deployment remain separate decisions. Granularity Relay selects the coarsest admissible component that meets the task requirements, rather than always decomposing to the smallest cell.

## 4. Intelligence architecture description

A proposed Intelligence Architecture Description (IAD) is a substrate-neutral, versioned representation of desired capabilities, data and control relationships, constraints and evidence requirements. It is not yet a standardized language. A YAML or JSON manifest is sufficient for the MVP.

```yaml
architecture_id: normalization-report
version: 1
perspective: magnitude
input_contract: positive-rational-series@1
output_contract: terminal-relative-return@1
components:
  - slot_id: encode
    required_contract: relative-return-vector@1
  - slot_id: summarize
    required_contract: terminal-value@1
connections:
  - from: encode.output
    to: summarize.input
constraints:
  allowed_effects: [none]
  max_cost_units: 10
  max_latency_units: 8
  allowed_substrates: [python, sql]
qualification_policy_ref: magnitude-report-tests@1
```

The description expresses intent, not a completed implementation. A separate binding manifest pins concrete component versions, adapters, resources and authorization decisions. A runtime trace records what was actually executed. These three records must not be collapsed into one.

## 5. IDA design lifecycle

```mermaid
flowchart TD
 A[Task demand and IAD] --> B[Component and method localization]
 B --> C[Candidate synthesis]
 C --> D[Compatibility and constraint checks]
 D --> E[Substrate and resource mapping]
 E --> F[Isolated execution and qualification]
 F --> G{Admissible?}
 G -->|Yes| H[Versioned architecture and authorized deployment]
 G -->|No| I[Residual localization]
 H --> J[Application evidence]
 J --> I
 I --> K[Controlled Delta or abstention]
 K --> B
```

Design begins with a task family and evaluation contract. Candidate generation may use existing components, Mother FIUs, LLM proposals or conventional synthesis. Qualification precedes deployment. Feedback can initiate a bounded redesign, but a failed candidate never acquires deployment authority merely because the search budget is exhausted.

## 6. Intelligence synthesis and two-phase localization

The synthesis problem is to find an organized set of capabilities and transitions that realizes a requested contract. The first localization phase retrieves candidates through UTN, CCC expressions, differential trees, metric indexes or conventional type indexes. The second phase checks actual semantics, preconditions, effects, dependencies and evidence.

Two-Ways CCC supplies positive applicability conditions and exclusion conditions. A candidate is admissible only when mandatory positive conditions hold and prohibited conditions are absent; unknown mandatory conditions require further evidence or abstention. Structural similarity is useful for retrieval but does not establish substitutability.

Synthesis can be linear, conditional, parallel, recursive, event-driven, continuous or hybrid. Trajectory Channel Intelligence, for example, must preserve native geometric and numerical semantics rather than be reduced to a list of discrete calls.

## 7. Substrate mapping and MTE

An architecture may bind different capabilities to different substrates: SQL for in-situ data operations, numerical libraries for geometry, symbolic engines for formal constraints, LLMs for candidate proposals and agents for bounded environment interaction. Mapping is a constrained optimization problem involving cost, latency, data locality, numerical precision, security and availability.

Cross-substrate identity is established through a shared capability contract and comparative evidence, not by identical implementation. An adapter that changes units, missing-value semantics or precision requires its own qualification. External side effects cannot be assumed reversible merely because the internal State-Container supports rollback.

This provides an engineering connection to Multi-substrate Technology Evolution (MTE): alternative realizations can coexist and compete under a common evaluation scope.

## 8. Three-plane design organization

The Composition Plane records component slots, transitions, bindings and actual calls. The Generational Plane records which generators produced architecture candidates, methods and other generators. The Resource Plane records tools, intermediate results, evidence, execution resources and their actual dependencies.

These are logical views over versioned records, not necessarily separate physical databases. Differential lineage crosses all three planes. A new component version does not automatically replace an existing binding. A generated architecture may have multiple sources; a runtime call is not a generation event.

A design residual can therefore be localized across composition, generation and resource dependencies rather than attributed solely to the last failing component.

## 9. Qualification and design sign-off

Qualification has at least three scopes: component capability, whole-flow capability and generation capability. A qualified encoder and a qualified summarizer do not automatically imply a qualified report pipeline. Their composition may introduce unit mismatch, invalid state transitions or inappropriate failure handling.

A sign-off record pins the architecture version, test policy, evaluator version, evidence, known limitations and deployment constraints. For stochastic systems it also records sampling policy, uncertainty and failure rates. For formal subproblems, proof or exhaustive checking may be possible. For open-world tasks, qualification remains scoped and revisable.

The design generator must not silently weaken its own evaluator. Authorization and deployment remain separate from qualification. Revoked evidence or a material dependency change can trigger requalification without erasing historical records.

## 10. Design objective and Pareto selection

Let A be an architecture and T a specified task distribution. Define qualified utility U(A,T) and total lifecycle cost C(A,T), including generation, qualification, integration, execution, organization, learning, maintenance and governance. Intelligence productivity is U/C when C is positive.

The feasible set contains only architectures satisfying mandatory semantic, safety, authorization and resource constraints. Within this set, selection may maximize productivity or retain a Pareto frontier of utility, cost, latency and robustness. Hard constraints cannot be traded away for a higher productivity score.

An architecture that is cheaper on a small fixture may be inferior under distribution shift. A design policy must therefore state its evaluation horizon and uncertainty. The optimization method itself can become a learning object.

## 11. Minimal synthesis laboratory

Consider two competing encoders, shape normalization and base-relative return, and two reporting components. The requested output is terminal relative return. A shape encoder can produce a numerically plausible but semantically incorrect answer. A low-cost component with the wrong contract must be rejected before optimization.

The laboratory below uses exact rational arithmetic, a finite component catalog and deterministic cost units. The candidate enumerator is intentionally conventional. Its purpose is to demonstrate the separation of synthesis, mapping, semantic admission and fixture qualification, not to claim a novel search algorithm.

## 12. Executable reference kernel

```python
from dataclasses import dataclass
from fractions import Fraction as F
from itertools import product

@dataclass(frozen=True)
class Cell:
    name: str
    inp: str
    out: str
    substrate: str
    cost: int
    latency: int
    authorized: bool = True

encoders = (
    Cell('shape', 'series', 'shape-vector', 'python', 1, 1),
    Cell('return-py', 'series', 'return-vector', 'python', 4, 2),
    Cell('return-sql', 'series', 'return-vector', 'sql', 2, 3),
    Cell('return-private', 'series', 'return-vector', 'python', 1, 1, False),
)
reports = (
    Cell('shape-last', 'shape-vector', 'shape-score', 'python', 1, 1),
    Cell('return-last', 'return-vector', 'terminal-return', 'python', 2, 1),
)

def synthesize(max_cost=10, max_latency=8, substrates=('python','sql')):
    feasible = []
    for a, b in product(encoders, reports):
        if not (a.authorized and b.authorized):
            continue
        if a.inp != 'series' or a.out != b.inp or b.out != 'terminal-return':
            continue
        if any(c.substrate not in substrates for c in (a,b)):
            continue
        # Illustrative cross-substrate transfer cost and latency.
        transfer = int(a.substrate != b.substrate)
        cost = a.cost + b.cost + transfer
        latency = a.latency + b.latency + transfer
        if cost <= max_cost and latency <= max_latency:
            feasible.append((cost, latency, a.name, b.name))
    return sorted(feasible)

def execute(plan, values):
    if plan is None or plan not in synthesize():
        raise ValueError('unrecognized plan')
    if not values or any(type(x) is not int or x <= 0 for x in values):
        raise ValueError('invalid observation')
    # Both bindings are simulated by the same exact Python implementation.
    vector = tuple(F(x, values[0])-1 for x in values)
    return vector[-1]

def oracle(values):
    return F(values[-1]-values[0], values[0])

base = synthesize()
assert len(base) == 2
assert base[0] == (5, 5, 'return-sql', 'return-last')
assert synthesize(max_latency=3)[0] == (6, 3, 'return-py', 'return-last')
assert synthesize(max_cost=4) == []
assert synthesize(substrates=('python',))[0][2] == 'return-py'
assert all('private' not in p[2] for p in base)
assert all(p[3] == 'return-last' for p in base)
fixtures = ((100,110,120),(80,80,80),(120,100,90),(1,2,3))
for plan in base:
    for values in fixtures:
        assert execute(plan, values) == oracle(values)
for values in ((), (0,1), (True,2), (-1,2)):
    try:
        execute(base[0], values)
    except ValueError:
        pass
    else:
        raise AssertionError('invalid input accepted')
assert base == synthesize()  # constraint Delta did not mutate old candidates
print('All fixture checks passed; candidates:', base)
```

## 13. Interpretation of the laboratory

The finite catalog contains eight ordered encoder/report combinations. Two are admitted under the default constraints. The lower-cost mapped candidate has cost 5 and latency 5; the Python-only alternative has cost 6 and latency 3. Tightening the latency constraint changes the preferred architecture. Tightening the cost budget below 5 produces no admissible candidate.

The SQL binding is simulated, not executed against a database. Authorization is a fixture Boolean, not a security implementation. The oracle is separately expressed but not independently governed. Thus the kernel demonstrates contract filtering and controlled design selection, not actual cross-substrate equivalence or measured performance.

## 14. Delta-aware redesign and resource reuse

A latency-budget Delta can change binding selection without changing the requested capability. A report-threshold Delta may permit reuse of an encoded vector. A changed normalization perspective requires semantic re-evaluation and potentially a different encoder. An evaluator change may require new qualification evidence without necessarily requiring all application outputs to be recomputed.

Reuse requires pinned material dependencies, compatible contracts, current qualification, authorization, freshness and integrity. Unknown impact is not proof of safety. The old architecture and its evidence remain addressable. A new candidate is promoted only after appropriate checks and authorized deployment.

## 15. IDA tools as intelligence production assets

An IDA toolchain may itself be represented as a collection of FIUs: requirement framing, candidate localization, synthesis, mapping, verification, residual diagnosis and design optimization. A Mother FIU may generate specialized design flows for different domains. A higher-order generator may produce such Mothers, as proposed in EXT-002.

This creates a possible recursive production mechanism, not an entitlement to unlimited self-modification. Design tools require independent evaluation, bounded search, versioned outputs and explicit approval for changes to governance or deployment policy. A candidate generator cannot grant itself new authority.

## 16. LLM and Agent integration

LLMs can propose IAD manifests, candidate components, adapters and counterexamples. Agents can explore unfamiliar environments and produce observable execution evidence. Their outputs remain candidates until qualified. Agent-to-FIU distillation may extract recurring activities or flows into reusable design assets. Active LLM distillation may extract a transferable generation policy.

The reverse direction supplies qualified contracts, tools and evidence to LLMs through context, retrieval or external calls. Parameter training is a distinct intervention. Observable functional transfer does not establish an internal neural architecture equivalent to an FIU.

## 17. Comparative experimental design

| Arm | Architecture |
|---|---|
| A | Manual design with conventional libraries |
| B | Existing workflow builder or typed compiler with caching |
| C | Contract-driven IDA synthesis and mapping |
| D | C plus Mother FIU generation and Delta-aware reuse |
| E | D plus learned design and localization policies |

Use matched task families, tools, resource budgets, evaluators and deployment constraints. Measure qualified task utility, design effort, integration defects, candidate count, qualification cost, runtime cost, maintenance and recovery. Include failed searches and rejected candidates in cost accounting. Use held-out task families and version changes; report uncertainty and correlated failures. The strongest relevant conventional baseline should be retained, not deliberately weakened.

## 18. Testable hypotheses

| ID | Hypothesis | Potential falsifier |
|---|---|---|
| IDA-H01 | Typed reusable contracts reduce repeated integration effort | Equal or higher lifecycle cost at matched utility |
| IDA-H02 | Two-phase localization reduces synthesis search cost | No reduction against a strong typed search baseline |
| IDA-H03 | Substrate mapping improves constrained productivity | Mapping overhead offsets all benefits |
| IDA-H04 | Three-plane evidence improves redesign localization | No improvement in cause accuracy or repair cost |
| IDA-H05 | Delta-aware redesign reduces redundant computation | Incorrect reuse or no net lifecycle savings |
| IDA-H06 | Learned design policies improve held-out production utility | Gains disappear on held-out families or under fixed qualification |
| IDA-H07 | Higher-order design generators amortize repeated design effort | Generator investment and governance exceed savings |

These local hypotheses refine FIU H01–H10 rather than replace them. No empirical result is claimed for these hypotheses in this extension.

## 19. MVP roadmap and open research

Start with a small deterministic component library and explicit manifests. Add a finite synthesis engine and conventional baseline, then versioned binding and execution records. Introduce resource dependency tracking and controlled redesign. Only after the deterministic loop is reproducible should LLM and Agent adapters, stochastic qualification and learned design policies be introduced.

Open questions include the appropriate expressiveness of IAD, semantic contract interoperability, optimal design granularity, qualification capacity, cross-substrate equivalence, resource promotion, design-space localization and the economic threshold for higher-order generators. Federated design libraries introduce additional trust, licensing, provenance and privacy requirements. Existing compilers, program synthesis, workflow orchestration, AutoML and software component engineering are essential comparison disciplines; a systematic related-work review remains necessary.

## 20. Conclusion and relay invitation

IDA proposes an engineering bridge from reusable intelligence components to integrated and growing intelligence production. Its value must be established through qualified utility and comparative lifecycle efficiency, not by the elegance of the EDA analogy. The most consequential possibility is that the design mechanism itself becomes an explicit, reusable and learnable intelligence asset.

> Design qualified intelligence architectures; preserve their contracts, dependencies and lineage; learn the design process only when independent comparative evidence supports improvement.

Related research: [FIU-015](../papers/FIU-015-Integrated-Intelligence-and-Design-Automation.md), [FIU-017](../papers/FIU-017-MTE-and-Growing-Intelligence-Production-Systems.md), [EXT-001](EXT-001-Intelligence-Unit-Scaling-and-Composition-Laws.md), [EXT-002](EXT-002-Recursive-Production-of-Intelligence-Production-Capability.md), [SPEC-003](../specs/SPEC-003-Recursive-Composition-and-Calling-Interfaces.md), [SPEC-009](../specs/SPEC-009-Qualification-Evidence-and-Residual-Interfaces.md), [SPEC-012](../specs/SPEC-012-Intelligence-Productivity-and-MVP-Evaluation.md), and [EX-012](../examples/EX-012-Integrated-Intelligence-Production-MVP.md).

**Release note:** v0.1.0 proposes a specification-first IDA research direction and a synthetic reference kernel. It does not establish a standardized IAD language, a production IDA platform, or empirical superiority over existing design automation systems. Relative links and figure placement require repository-level release review.
