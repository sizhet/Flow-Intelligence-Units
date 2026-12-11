# EX-012 — Integrated Intelligence Production MVP

**Research program:** Flow Intelligence Units (FIU)  
**Release:** v0.1.0  
**Status:** Executable synthetic integration fixture; proposed production architecture

## Abstract

This final example integrates the preceding FIU laboratories into a bounded intelligence production loop. A versioned Mother FIU proposes application methods; a composition runtime binds their components; a resource registry preserves reusable intermediate results; a separate reference evaluator detects residuals; and a controlled generation-policy revision produces new candidates for qualification. The experiment distinguishes task success, method qualification, generator qualification, and production productivity. It demonstrates deterministic integration, not autonomous learning or a deployed distributed system.

![Growing intelligence production and MTE pathways](../figures/Fig-020-Growing-Intelligence-Production-and-MTE-Pathways.png)

*Figure 1. Proposed integrated production architecture and cross-substrate evolution. The executable fixture implements only a bounded subset.*

## 1. Research objective

The objective is to establish a minimum vertical slice from task demand to qualified intelligence production and backward evidence. The unit of accumulation is not merely an answer: it may be a method, a component, a resource, a generation policy, or a qualified improvement to the organization itself. Each has a separate identity, scope and evidence record. A successful task does not automatically qualify its producer across a task family.

## 2. Integration map

| Earlier example | Contribution to this MVP |
|---|---|
| EX-001 | Calling path, execution evidence and scoped composition |
| EX-002 | Generation versus generative application methods |
| EX-003 | Market representation and task-dependent normalization |
| EX-004 | Native geometric semantics; future channel adapter |
| EX-005 | Versioned Mother–Child production |
| EX-006 | Competing residual explanations and controlled repair |
| EX-007 | Shared tools and intermediate results |
| EX-008 | Selective recomputation and resource evolution |
| EX-009 | Comparative leverage and cost accounting |
| EX-010 | Proposed LLM teacher adapter and transfer qualification |
| EX-011 | Proposed Agent evidence and extraction adapter |

Integration means preserving these contracts, not claiming that every earlier mechanism is implemented in the kernel.

## 3. Task family and native semantics

Use completed, equally spaced synthetic price windows with positive integer observations. A shape task requests min-max normalization; a magnitude task requests base-relative return. Constant windows map to zero under shape normalization. The application returns a vector of exact rational numbers. Unknown perspectives and invalid windows must be rejected or explicitly abstained from. This is a representation task, not a trading strategy or forecast.

For the window (100, 110, 120), shape is (0, 1/2, 1), whereas magnitude is (0, 1/10, 1/5). Equal shape does not imply equal return magnitude. This semantic distinction is a hard qualification gate.

## 4. Production and application flow

```mermaid
flowchart TD
  T[Task contract] --> G[Mother FIU]
  G --> M[Candidate method artifact]
  M --> B[Scope and authorization gate]
  B --> R[Resource lookup or computation]
  R --> E[Application execution]
  E --> Q[Reference evaluation]
  Q -->|Pass| A[Scoped evidence and asset registry]
  Q -->|Residual| L[Competing explanations]
  L --> D[Controlled Delta proposal]
  D --> G
  A --> P[Production cost ledger]
  P --> L
```

The forward path produces and applies methods. The backward path proposes improvements. A failed candidate cannot publish an accepted application result. The learning path is bounded by a finite experiment budget and requires separate authorization for deployment.

## 5. Three logical planes

The Composition Plane records encoder calls, application bindings and evaluation. The Generational Plane records the generator version and generated artifact identity. The Resource Plane records exact input snapshots, encoder versions and intermediate vectors. A shared identity system joins these views; three physical databases are unnecessary. Differential events cut across the planes. A call is not a generation event, and sharing a resource does not imply common ancestry.

## 6. Contracts and records

```yaml
method_artifact:
  artifact_id: magnitude-g2
  generator_ref: mother@2
  requested_perspective: magnitude
  encoder_ref: return@1
  lifecycle_status: candidate
  qualification_refs: []
resource_contract:
  input_domain: positive_integer_completed_window
  alignment: equally_spaced_identity
  arithmetic: exact_rational
  dependencies: [observation_snapshot, encoder_version]
  sharing_scope: cross_family_candidate
execution_policy:
  allowed_effects: [in_memory_compute]
  external_effects: forbidden
  max_generation_revisions: 1
```

The executable fixture uses immutable tuples and frozen method records rather than a persistent registry. Its authorization flag is a test input, not a security boundary. The evaluator is separately expressed but not independently governed.

## 7. Mother–Child production

Mother v1 proposes shape normalization for both perspectives. This deliberately injected defect creates a common generational residual for magnitude tasks. Mother v2 selects an encoder according to the requested perspective. Both versions remain available for controlled comparison. The revision is manually specified; no learning algorithm discovers it in this fixture. Each generated child retains its original generator reference.

## 8. Executable reference kernel

Save the following block as `ex012.py` and run with Python 3.10 or later. No external dependencies, credentials or network calls are required.

```python
from dataclasses import dataclass
from fractions import Fraction as F

@dataclass(frozen=True)
class Method:
    mother: int
    perspective: str
    encoder: str


def generate(version, perspective):
    if version not in (1, 2):
        raise ValueError('unknown generator')
    if perspective not in ('shape', 'magnitude'):
        return None
    encoder = 'shape@1' if version == 1 or perspective == 'shape' else 'return@1'
    return Method(version, perspective, encoder)


def valid(p):
    return bool(p) and all(type(x) is int and x > 0 for x in p)


def encode(p, encoder):
    if not valid(p):
        raise ValueError('invalid observations')
    if encoder == 'shape@1':
        lo, hi = min(p), max(p)
        return tuple(F(x-lo, hi-lo) if hi != lo else F(0) for x in p)
    if encoder == 'return@1':
        return tuple(F(x-p[0], p[0]) for x in p)
    raise ValueError('unknown encoder')


def reference(p, perspective):
    if perspective == 'magnitude':
        return tuple(F(x, p[0])-1 for x in p)
    span = max(p)-min(p)
    return tuple(F(x, span)-F(min(p), span) if span else F(0) for x in p)


class Runtime:
    def __init__(self, reuse=True):
        self.reuse = reuse
        self.cache = {}
        self.calls = 0
        self.evidence = []

    def run(self, task_id, method, p, authorized=True):
        if not authorized:
            return 'denied', None
        if method is None:
            return 'abstain', None
        if not valid(p):
            return 'rejected', None
        key = (tuple(p), method.encoder)
        hit = self.reuse and key in self.cache
        if hit:
            result = self.cache[key]
        else:
            result = encode(p, method.encoder)
            self.calls += 1
            if self.reuse:
                self.cache[key] = result
        expected = reference(p, method.perspective)
        passed = result == expected
        self.evidence.append((task_id, method, key, hit, passed))
        return ('pass', result) if passed else ('residual', None)


p = (100, 110, 120)
q = (200, 210, 240)
old = generate(1, 'magnitude')
new = generate(2, 'magnitude')
shape = generate(2, 'shape')
rt = Runtime()
assert rt.run('dev-1', old, p)[0] == 'residual'
assert rt.run('dev-2', old, q)[0] == 'residual'
assert rt.run('control', shape, p)[0] == 'pass'
assert rt.calls == 2
assert rt.run('repair-1', new, p) == ('pass', (F(0), F(1,10), F(1,5)))
assert rt.run('repair-2', new, q)[0] == 'pass'
assert rt.calls == 4
assert old.mother == 1 and old.encoder == 'shape@1'
assert rt.run('denied', new, p, False)[0] == 'denied'
assert rt.run('unknown', generate(2, 'other'), p)[0] == 'abstain'
assert rt.run('invalid', new, (0, 10))[0] == 'rejected'

# Fresh fixtures, not a blind statistical test.
fixtures = [(50, 55, 60), (80, 80, 80), (120, 100, 110)]
for i, window in enumerate(fixtures):
    for perspective in ('shape', 'magnitude'):
        assert rt.run(f'fresh-{i}-{perspective}', generate(2, perspective), window)[0] == 'pass'

# Same task batch, with and without intermediate-result reuse.
batch = [(shape, p), (new, p), (new, p), (shape, p), (new, q), (new, q)]
shared, independent = Runtime(), Runtime(False)
a = [shared.run(str(i), m, w) for i, (m, w) in enumerate(batch)]
b = [independent.run(str(i), m, w) for i, (m, w) in enumerate(batch)]
assert a == b and all(s == 'pass' for s, _ in a)
assert (shared.calls, independent.calls) == (3, 6)
# Input Delta: new snapshot requires a new resource; old snapshot remains valid.
assert shared.run('delta', new, (100, 110, 130))[0] == 'pass'
assert shared.calls == 4
assert shared.run('restore', new, p)[0] == 'pass'
assert shared.calls == 4
print('Development: 2 residuals; revision: 2 passes; fresh: 6 passes')
print('Batch: 6 equivalent outputs; producer calls: 3 versus 6')
print('All fixture assertions passed')
```

## 9. Qualification and Two-Ways CCC

Positive conditions include a supported perspective, valid observations, correct output semantics and authorized binding. Negative conditions include unsupported formats, invalid observations, incompatible encoder semantics and missing authority. Unknown conditions are not treated as satisfied. The kernel checks a narrow subset using explicit predicates; it does not implement a general CCC engine. A fixture pass is scoped evidence, not a production qualification certificate.

## 10. Generational residual localization

Two magnitude failures under Mother v1 motivate a generator-level hypothesis. Alternative explanations include an incorrect encoder, a corrupted snapshot, an incorrect task contract or a defective evaluator. The shape control helps distinguish representation semantics but cannot exclude every alternative. In this synthetic experiment the defect is known by construction. In a real system, independently vary the generator, resource and evaluator while holding other dependencies fixed. Do not infer causality solely from common ancestry.

## 11. Controlled Delta and selective migration

The v1-to-v2 change modifies the generation policy, not the encoder implementation. Existing shape vectors remain reusable under their original contract. Magnitude children require new candidate bindings and evaluation. Old artifacts and historical evidence remain intact. The snapshot Delta in the kernel requires one new vector; restoring the original pinned snapshot reuses its retained vector. This is in-memory version selection, not rollback of external effects.

## 12. Resource promotion and specialization

Repeated use of the same exact vector suggests a promotion candidate. Broader sharing requires evidence of compatibility, authorization, provenance completeness and net lifecycle benefit. Promotion may preserve the immutable payload while changing the sharing contract. Shape and magnitude vectors remain distinct specialized resources. The fixture implements exact cache reuse only; promotion, revocation, cross-tenant authorization and specialization governance remain proposed interfaces.

## 13. LLM and Agent adapters

```yaml
adapter_boundary:
  llm_teacher:
    input: task_family_and_constraints
    output: observable_method_proposals
  agent_runtime:
    input: bounded_call_contract
    output: execution_receipts_and_residuals
  qualification_service:
    input: candidate_and_pinned_test_suite
    output: scoped_decision_and_evidence
  default_external_access: disabled
```

Follow EX-010 G0–G6 for teacher elicitation and EX-011 D0–D8 for Agent extraction. Neither adapter is invoked by this kernel. Preserve observable evidence rather than presumed hidden reasoning. Treat external content as data, never as authority to expand permissions. Generated code must be isolated before execution; this example executes only its own deterministic implementation.

## 14. Collective learning and four leverage mechanisms

Generation leverage is represented by a reusable factory; learning leverage by the proposed cross-child revision; resource leverage by exact vector reuse; composition leverage by common encoder and evaluator interfaces. Only the resource call-count contrast is directly measured here. The other mechanisms are demonstrated structurally, not independently benchmarked. A future factorial study must distinguish overlapping savings and use nested comparisons when a factor depends on another.

## 15. Evidence and measured fixture results

The development set contains two magnitude residuals under v1 and two passing cases under v2. Six fresh perspective-window combinations pass under v2. The matched batch produces six equivalent accepted outputs in both arms, with three encoder computations under reuse and six without reuse. This is a 50% reduction in producer calls, not a runtime or lifecycle cost measurement. The input Delta adds one computation and restoration adds none. Fresh fixtures are author-selected, not blinded or statistically representative.

## 16. Comparative productivity model

Use qualified task utility divided by total lifecycle cost, following SPEC-012. Include generation, qualification, integration, execution, organization, learning, maintenance and governance. For illustration only, independent production of 30 equal-utility tasks at 20 units costs 600; an integrated architecture with fixed investment 120 and marginal cost 10 costs 420. The hypothetical saving is 30%, and productivity increases by 42.86% at equal utility. Break-even is 12 tasks. These coefficients are assumptions, not measured kernel costs. Hard safety or semantic failures cannot be offset by cheaper production.

Compare direct LLM, conventional workflow with mature caching and factories, explicit FIU without learning, and growing FIU. Include a direct deterministic encoder baseline. Equalize task distribution, tools, budgets and acceptance criteria. Report uncertainty, failure severity, abstentions, and cold versus warm costs separately.

## 17. Production policy as a learning object

A future Production Policy Learning FIU may select generation, composition, reuse and qualification strategies based on demand, residual evidence and measured cost. It may propose simplification rather than expansion. Its own revisions require held-out evaluation and bounded authority. No policy may improve its score by silently weakening acceptance criteria. Distinguish learning a product, learning its generator, learning production organization, and learning the design of that organization.

## 18. Proposed system validation matrix

| ID | System-level test | Required outcome |
|---|---|---|
| T01 | Persistent identity and lineage | Reconstruct every generated artifact |
| T02 | Composition binding | Reject incompatible component contracts |
| T03 | Independent qualification | Detect evaluator-induced false acceptance |
| T04 | Unknown dependency | Do not classify as unaffected |
| T05 | Controlled migration | Preserve old version and evidence |
| T06 | Concurrent resource access | Prevent invalid or unauthorized reuse |
| T07 | Promotion and revocation | Enforce scope and updated eligibility |
| T08 | LLM teacher transfer | Evaluate on sealed unseen tasks |
| T09 | Agent interoperability | Preserve effects and authorization receipts |
| T10 | Comparative leverage | Separate costs and interaction effects |
| T11 | Learning policy revision | Improve held-out utility-cost frontier |
| T12 | Budget exhaustion | Stop safely without unapproved deployment |

These are proposed system tests, not completed tests of the reference kernel.

## 19. Implementation roadmap and stop conditions

M0: establish conventional baselines and immutable fixtures. M1: implement IU/FIU contracts and a local relational registry. M2: persist generation events and candidate qualification. M3: add resource dependencies, invalidation and scoped reuse. M4: implement competing-hypothesis experiments and controlled learning. M5: introduce isolated LLM and Agent adapters. M6: evaluate collective production productivity across task families. Advance only when the previous scope is reproducible and the additional mechanism has a clear research purpose. Stop on exhausted budget, unknown authority, unresolved material dependency, failed qualification or unbounded external effects. The first implementation should remain a single-process local service with SQLite and deterministic tests; distributed deployment is not an MVP prerequisite.

## 20. Conclusion and relay invitation

The minimum integrated system is a qualified production-and-feedback loop, not a collection of loosely connected agents. Preserve native domain semantics, make generation and application separately evaluable, and accumulate only scoped evidence. The reference experiment provides a small executable integration point. It does not establish autonomous intelligence growth, general superiority, or an ASI pathway. The next relay should test whether the production organization itself can be improved under comparable lifecycle costs.

> Produce qualified intelligence assets; preserve their dependencies and lineage; learn the mechanisms that produce them only when comparative evidence supports improvement.

**Related reading:** [FIU-017](../papers/FIU-017-MTE-and-Growing-Intelligence-Production-Systems.md), [FIU-020](../papers/FIU-020-Open-Agent-Ecosystems-and-Collective-Intelligence-Production.md), [SPEC-012](../specs/SPEC-012-Intelligence-Productivity-and-MVP-Evaluation.md), [EX-009](EX-009-Collective-Learning-Leverage-Experiment.md), [EX-010](EX-010-LLM-Implicit-Mother-Method-Distillation-Lab.md), [EX-011](EX-011-Agent-to-FIU-Extraction-and-Reuse-Lab.md), [MVP roadmap](../research/MVP-VALIDATION-ROADMAP.md).

**Release note:** v0.1.0 introduces a deterministic integration fixture and proposed validation roadmap. Repository-relative links and figure placement require final repository review.
