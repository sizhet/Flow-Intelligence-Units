# EX-005 — Mother FIU and Child Method Family

**Research program:** Flow Intelligence Units (FIU)  
**Release:** v0.1.0  
**Track:** Generational Intelligence Production  
**Status:** Illustrative laboratory; deterministic reference kernel tested; architectural hypotheses remain unvalidated.

## Abstract

This example demonstrates how a reusable generation capability can produce a family of application methods, preserve their distinct applicability conditions, and support bounded recursive generation. A small numerical aggregation laboratory separates method generation, independent qualification, application, and subsequent learning. It distinguishes generational lineage from differential lineage and illustrates why a change to a Mother FIU need not invalidate its existing children. The research question is whether qualified generation capabilities can reduce the lifecycle cost of producing useful methods across related tasks, without amplifying shared defects or compromising independent evaluation.

![Mother–Child FIU and recursive generation](../figures/Fig-006-Mother-Child-FIU-and-Recursive-Generation.png)

*Figure 1. Mother and Child are relative production roles, not intelligence ranks. Generation, qualification, application, and feedback are distinct activities.*

## 1. Research objective

The first four examples demonstrate professional flow structures. This laboratory isolates a mechanism common to those structures: producing methods rather than merely producing task results. The experiment asks whether a shared generator can express common construction knowledge while preserving the differences among individual methods. A second question is whether a generated capability can itself become a generator under a separately qualified contract.

The laboratory does not claim autonomous learning, general intelligence, or industrial production efficiency. Its purpose is to make the proposed production mechanism observable and falsifiable at low engineering cost.

## 2. Task family and scope

Consider numerical observations containing finite real numbers and explicit missing values represented by `None`. A consumer requests an aggregation method with a specified operation and missing-value policy. The operations are mean, minimum, and count. Missing values may be skipped or rejected. Empty effective input returns `None` for mean and minimum and zero for count.

The task contract excludes Boolean values, nonfinite numbers, arbitrary objects, and external effects. The numerical reference kernel uses Python floating-point arithmetic; extreme-magnitude inputs and precision-sensitive applications require separate numerical qualification. No market prediction or domain-specific inference is implied.

| Child family | Operation | Missing policy |
|---|---|---|
| A | Mean | Skip |
| B | Minimum | Skip |
| C | Count | Skip |
| D | Mean | Reject |

These four children are deliberately related but not interchangeable. A consumer requiring rejection cannot bind a skip-policy child merely because both share a mother.

## 3. Production roles

The Mother MG-FIU receives a target method contract, checks its supported scope, constructs a method artifact, and submits it for independent qualification. An application runtime binds the qualified artifact and evaluates its outputs on task inputs. The artifact is not a task result; it is a reusable method description.

In this laboratory the generated aggregation methods are fixed AM-FIU candidates. They are generated methods, not GM-FIUs: they do not dynamically generate solution plans during application. A generated factory, by contrast, may become a Mother MG-FIU if its production capability is separately qualified.

Mother and Child denote a relation between particular versions and generation events. A child may have multiple generation sources. Shared tools and libraries are dependencies, not automatically additional parents.

## 4. Production flow

```mermaid
flowchart TD
    A[Target method contract] --> B[Mother MG-FIU]
    B --> C[Candidate method artifact]
    C --> D[Independent qualification]
    D -->|Qualified| E[Versioned method registry]
    D -->|Rejected or inconclusive| F[Evidence and residual ledger]
    E --> G[Application binding and execution]
    G --> F
    F --> H[Competing learning targets]
    H --> I[Controlled generator delta]
    I --> B
```

The generator may organize its internal flow differently from the application method. The generation flow has its own objective, candidate selection, stopping policy, and evaluation. The application flow has its own task constraints and output evidence. Neither inherits the other's qualification automatically.

## 5. Method artifact contract

The following illustrative record is aligned conceptually with SPEC-004. Identifiers are local to this laboratory; production implementations should reconcile field names with the canonical schemas before release.

```yaml
artifact_id: agg.mean.skip
version: 1
utn: lab.aggregation.mean.skip
generation_event_ref: gen-001
target_contract_ref: aggregation.mean.skip.v1
flow_schema_ref: aggregate-fixed.v1
implementation_refs: [aggregate-kernel.v1]
applicability:
  operation: mean
  missing_policy: skip
  input_domain: finite-real-or-null
  empty_result: null
dependency_refs: [input-validator.v1]
qualification_refs: []
lifecycle_status: candidate
```

Registration does not imply qualification. Qualification does not imply authorization to execute in a particular environment. A deployment binding must pin the exact artifact and implementation versions.

## 6. Generational and differential lineage

A generation event records the production of an artifact by a generator version. A differential event records a change between versions of an artifact or generator. These are separate relations even when a single engineering operation creates both.

```yaml
generation_event_id: gen-001
generator_ref: mother.aggregate@1
output_ref: agg.mean.skip@1
request_ref: request-001
qualification_status: not_evaluated
```

```yaml
differential_event_id: delta-001
before_ref: mother.aggregate@1
after_ref: mother.aggregate@2
change: preserve-valid-zero
status: proposed
```

The historical origin of `agg.mean.skip@1` remains `mother.aggregate@1` even if a newer generator is later adopted. Feedback links may form cycles, but historical derivation must remain acyclic. A generator update does not silently rewrite existing child artifacts or evidence.

## 7. Reference implementation

The standard-library kernel below implements immutable method descriptions, two generator versions, an application interpreter, and a bounded recursive factory. The deliberate defect in version 1 is that skip-policy methods incorrectly discard zero. Version 2 corrects this policy. Reject-policy methods are unaffected by that particular defect.

```python
from dataclasses import dataclass
from math import isfinite, isclose

OPS = {'mean', 'minimum', 'count'}
POLICIES = {'skip', 'reject'}

@dataclass(frozen=True)
class Method:
    operation: str
    policy: str
    generator: str
    drop_zero: bool


def generate(operation, policy, version):
    if operation not in OPS or policy not in POLICIES:
        return None
    if version not in (1, 2):
        raise ValueError('unknown generator version')
    return Method(operation, policy, f'mother@{version}',
                  version == 1 and policy == 'skip')


def apply(method, values):
    observed = []
    for x in values:
        if x is None:
            if method.policy == 'reject':
                raise ValueError('missing observation')
            continue
        if type(x) not in (int, float) or not isfinite(x):
            raise ValueError('invalid observation')
        if method.drop_zero and x == 0:
            continue
        observed.append(x)
    if method.operation == 'count':
        return len(observed)
    if not observed:
        return None
    if method.operation == 'minimum':
        return min(observed)
    if method.operation == 'mean':
        return sum(observed) / len(observed)
    raise ValueError('unsupported operation')


def reference(operation, policy, values):
    # Independent fixture oracle for the restricted input domain.
    if policy == 'reject' and None in values:
        raise ValueError('missing observation')
    data = tuple(x for x in values if x is not None)
    if operation == 'count':
        return len(data)
    if not data:
        return None
    return min(data) if operation == 'minimum' else sum(data)/len(data)


def outcome(fn):
    try:
        return ('ok', fn())
    except ValueError:
        return ('rejected', None)


def agrees(method, values):
    a = outcome(lambda: apply(method, values))
    b = outcome(lambda: reference(method.operation, method.policy, values))
    if a[0] != b[0]:
        return False
    if a[1] is None or b[1] is None:
        return a[1] is b[1]
    if method.operation == 'count':
        return a[1] == b[1]
    return isclose(a[1], b[1], rel_tol=1e-12, abs_tol=1e-12)


@dataclass(frozen=True)
class ChildFactory:
    policy: str
    version: int
    parent_event: str

    def produce(self, operation, remaining_budget):
        if remaining_budget <= 0:
            return None, remaining_budget
        # Every attempted generation consumes one budget unit.
        method = generate(operation, self.policy, self.version)
        return method, remaining_budget - 1


def generate_factory(policy, version):
    if policy not in POLICIES or version not in (1, 2):
        return None
    return ChildFactory(policy, version, f'factory-event-{policy}-{version}')


if __name__ == '__main__':
    tasks = [('mean', 'skip'), ('minimum', 'skip'),
             ('count', 'skip'), ('mean', 'reject')]
    fixture = [0, 4, None]
    old = [generate(*t, 1) for t in tasks]
    new = [generate(*t, 2) for t in tasks]
    assert [agrees(m, fixture) for m in old] == [False, False, False, True]
    assert all(agrees(m, fixture) for m in new)
    assert all(agrees(m, []) for m in new)
    assert all(agrees(m, [0, 0]) for m in new)
    assert all(agrees(m, [-3, 0, 9]) for m in new)
    assert all(agrees(m, [2, 4]) for m in old)
    assert apply(old[0], fixture) == 4
    assert apply(new[0], fixture) == 2
    assert old[0].drop_zero and not new[0].drop_zero
    assert generate('median', 'skip', 2) is None
    assert outcome(lambda: apply(new[0], [float('nan')]))[0] == 'rejected'
    factory = generate_factory('skip', 2)
    child, budget = factory.produce('count', 1)
    assert apply(child, fixture) == 2 and budget == 0
    assert factory.produce('mean', budget) == (None, 0)
    assert generate_factory('unknown', 2) is None
    print('14 assertion statements passed')
```

The factory is a minimal illustration of recursive production, not a full FIU runtime. Its returned method records the underlying generator version; a production registry must additionally record the factory version and the actual factory invocation as a distinct generation event. The oracle is independent of the generator's filtering implementation but shares elementary arithmetic and the manually specified task semantics. It is not an independent organizational qualification authority.

## 8. Expected fixture results

For input `[0, 4, None]`, the intended outputs and the two generator versions are:

| Method | Required result | G1 | G2 |
|---|---:|---:|---:|
| Mean / skip | 2 | 4 | 2 |
| Minimum / skip | 0 | 4 | 0 |
| Count / skip | 2 | 1 | 2 |
| Mean / reject | Reject | Reject | Reject |

The common defect is observable across three distinct child methods. The fourth child provides a useful negative control because its missing-value policy differs. The fixtures also include empty input, all-zero input, negative values, and inputs on which both versions agree. These are deterministic checks, not statistically independent samples of generalization.

## 9. Independent qualification and Two-Ways CCC

Positive evidence should establish the requested operation, missing-value semantics, valid-zero preservation, empty-input behavior, and output contract. Negative evidence should search for forbidden behavior such as accepting an invalid value, silently changing a policy, or returning a result outside the numerical scope.

A candidate is admissible only when mandatory positive conditions are established and mandatory exclusion conditions are ruled out within the declared evaluation scope. Unknown evidence remains unknown. Passing the supplied fixtures does not establish universal correctness, production authorization, or transfer to other data domains.

## 10. Generational residual localization

Similar failures across children suggest a shared cause but do not establish one. Competing explanations include the generator policy, a shared interpreter, input conversion, incorrect task framing, and an erroneous oracle. In this controlled example the injected defect is known by construction. In a real system it must be localized through evidence.

A useful diagnostic compares affected and unaffected children, pins the shared dependencies, reproduces failures, and changes one candidate cause at a time. The next example, EX-006, develops this diagnostic process in greater depth.

## 11. Controlled Delta experiments

| Arm | Intervention | Question |
|---|---|---|
| B0 | Keep G1 | What is the original residual? |
| B1 | Repair mean child only | Does local repair transfer? |
| B2 | Change G1 to G2 | Does the shared repair improve future children? |
| B3 | Replace the oracle independently | Is the apparent residual an evaluation defect? |

The supplied kernel executes G1 and G2 fixture comparisons. B1 and B3 are proposed additional experimental arms, not executed results. In a complete experiment, the generator, interpreter, task set, and evaluator must be pinned except for the intended intervention. Requalification is required before deployment.

## 12. Recursive production

A higher-level factory generator can produce policy-specialized generation capabilities. A skip-policy factory can subsequently generate mean, minimum, and count children. The factory is a Child relative to its own generator and a Mother relative to its products.

```mermaid
flowchart TD
    A[Factory Generator] --> B[Skip Factory]
    A --> C[Reject Factory]
    B --> D[Mean Skip]
    B --> E[Minimum Skip]
    B --> F[Count Skip]
    C --> G[Mean Reject]
```

Each edge represents a proposed generation event, not a qualification inheritance. The factory itself requires evaluation across a task family. Each output method requires its own scoped qualification. Recursion must have a depth limit, total budget, termination policy, and explicit authorization. The reference kernel illustrates a single budgeted factory call; distributed budget enforcement and recursive scheduling remain future work.

## 13. Three-plane organization

| Plane | Laboratory objects |
|---|---|
| Composition | Validation, filtering, aggregation, evaluation |
| Generational | Mother versions, factories, child artifacts, generation events |
| Resource | Input snapshots, interpreter, fixtures, oracle, evidence ledger |

The three planes are logical views over versioned objects and typed relations. A common interpreter is a resource dependency, not proof of common generational origin. A call from one method to another is a composition or execution relation, not necessarily generation. Differential evolution crosses all three planes.

## 14. Shared resources and selective migration

A generator may reuse validators, method templates, test fixtures, and intermediate representations. Actual dependencies must be recorded. When the zero-handling policy changes, affected skip-policy children require review; reject-policy children may remain pinned if evidence establishes their independence from the change.

Possible migration strategies include retaining existing versions, patching selected children, regenerating an affected subset, or regenerating the family. The least costly admissible strategy depends on compatibility, qualification, actual dependencies, and maintenance obligations. Unknown impact is not evidence of safety.

## 15. Controlled proliferation

A family with three operations and two missing policies has six possible combinations. This does not mean all six should be produced or deployed. Generation should be demand-driven. A candidate with no demonstrated use, duplicate capability, insufficient evidence, or excessive maintenance cost may remain ungenerated or unqualified.

A production controller should reserve qualification capacity before generating large batches, cap recursion and outstanding candidates, and stop when expected incremental utility no longer justifies cost. A shared generator defect can propagate widely; correlated risk is a reason to preserve diverse implementations and independent evaluators.

## 16. Comparative efficiency model

Let independent method production cost `b` per requested method. Let a reusable generator require fixed construction and qualification cost `F`, with per-child production, qualification, and maintenance cost `r`. For N methods of comparable qualified utility:

- Independent cost: `N*b`.
- Generational cost: `F + N*r`.
- Cost break-even: `N = F/(b-r)` when `b > r`.

For an illustrative scenario with F=120, b=20, r=10, break-even is 12 methods. At N=30, independent cost is 600 and generational cost is 420: 30% cost reduction and approximately 42.9% productivity improvement at equal qualified utility. These numbers are hypothetical and do not describe the six-combination fixture or measured runtime. Real experiments must include failed candidates, integration, evaluation, shared defect remediation, and governance costs.

## 17. Comparative evaluation design

Compare direct independent implementation, a conventional parameterized factory, a versioned Mother–Child FIU with evidence and lineage, and a growing FIU with controlled feedback. The conventional factory is a particularly important baseline: ordinary software engineering already provides substantial reuse. FIU must demonstrate incremental benefit beyond renaming that mechanism.

Use identical task contracts, held-out combinations and task families, evaluation budgets, and resource permissions. Record qualified utility, rejection and abstention rates, generation cost, migration cost, defect correlation, and total lifecycle cost. Separate the effect of generation from learning, resource reuse, and composition through ablation where meaningful. Report uncertainty and negative results. The main hypotheses are H03, H04, H07, and H10; none is established by the fixture assertions.

## 18. Proposed engineering tests

| ID | Test | Evidence gate |
|---|---|---|
| T01 | Generate supported contract | Correct immutable artifact |
| T02 | Unsupported request | Abstain without substitution |
| T03 | Common zero defect | Detect affected children |
| T04 | Unaffected control | Preserve reject semantics |
| T05 | Generator delta | New version; old artifact unchanged |
| T06 | Qualification isolation | No inherited qualification |
| T07 | Lineage separation | Distinct generation and differential events |
| T08 | Recursive factory | Record both production levels |
| T09 | Budget exhaustion | No further generation |
| T10 | Resource change | Correct impact and requalification scope |
| T11 | Held-out task family | Report transfer or abstention |
| T12 | Comparative cost | Full ledger and comparable utility |

These are system-level acceptance designs. The executable kernel checks only selected deterministic properties; it does not implement the registry, deployment controls, independent organizational qualification, or full cost accounting.

## 19. Research extensions and Relay

The next engineering step is to replace the manually authored generator delta with a candidate-proposal FIU that receives residual evidence and proposes alternative repairs. A separate evaluator should compare those proposals on held-out tasks. The production controller must retain the option to reject all changes.

Further Relay directions include multi-parent generation, cross-family resource promotion, generator specialization, learned generation stopping policies, and federated sharing of qualified production capabilities. Recursive production should be studied as a bounded engineering mechanism rather than assumed to yield indefinite improvement. A useful negative result is a task family for which a conventional factory remains cheaper and equally reliable.

## 20. Conclusion and navigation

**Generate methods as scoped products; qualify generation capabilities as reusable means of production; preserve lineage and independent evidence at every generation level.**

The laboratory demonstrates a small, inspectable production mechanism. Its significance is the separation of product learning from production-capability learning, and the opportunity to compare their respective costs and benefits. It does not establish that generational production is universally superior.

Related documents:

- [FIU-005 — Dual-Level Method Intelligence](../papers/FIU-005-Dual-Level-Method-Intelligence.md)
- [FIU-006 — Mother–Child FIU and Recursive Generation](../papers/FIU-006-Mother-Child-FIU-and-Recursive-Generation.md)
- [FIU-007 — Differential and Generational Lineages](../papers/FIU-007-Differential-and-Generational-Lineages.md)
- [SPEC-004 — Method Generation and Application Interfaces](../specs/SPEC-004-Method-Generation-and-Application-Interfaces.md)
- [SPEC-005 — Generational Lineage and Mother–Child Relations](../specs/SPEC-005-Generational-Lineage-and-Mother-Child-Relations.md)
- [SPEC-012 — Intelligence Productivity and MVP Evaluation](../specs/SPEC-012-Intelligence-Productivity-and-MVP-Evaluation.md)
- [EX-006 — Generational Residual and Mother Method Repair](EX-006-Generational-Residual-and-Mother-Method-Repair.md)

*Release note: v0.1.0 is a specification-first laboratory. Relative links, figure assets, and canonical contract alignment require repository-level release review.*
