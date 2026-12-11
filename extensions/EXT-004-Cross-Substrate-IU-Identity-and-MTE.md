# EXT-004 — Cross-Substrate IU Identity and MTE

**Research program:** Flow Intelligence Units (FIU)  
**Version:** v0.1.0  
**Status:** Proposed architecture, conditional formal relationships, and testable research hypotheses

## Abstract

An Intelligence Unit (IU) identifies an organizational capability rather than a particular computational implementation. This extension investigates how a capability may be realized, qualified, substituted, composed, and evolved across computational substrates. It connects versioned IU contracts, Universal Type and Name (UTN), Two-Ways CCC, differential lineage, generational lineage, and resource organization to Multi-substrate Technology Evolution (MTE). A small executable Python/SQLite laboratory demonstrates scoped equivalence and its failure under a changed contract. The experiment does not establish general equivalence between language models and explicit structural intelligence. The central hypothesis is that qualified capability identity can provide continuity across technological migration without erasing substrate-specific strengths and limitations.

![Growing intelligence production and MTE pathways](../figures/Fig-020-Growing-Intelligence-Production-and-MTE-Pathways.png)

*Figure 020. Proposed cross-substrate production and evolution architecture. The figure is a conceptual research map, not a measured result.*

## 1. Research motivation

A growing intelligence system should not have to discard its accumulated method identities whenever its implementation technology changes. A SQL query, numerical routine, symbolic rule, or language-model-assisted flow may realize a common capability contract. Conversely, superficially similar outputs may conceal different assumptions, permissions, failure modes, or applicability boundaries.

The objective is not substrate independence in an absolute sense. It is the controlled separation of capability semantics from implementation details, followed by evidence-based binding. Substrate-specific information remains essential for execution, qualification, cost accounting, and evolution.

## 2. Five distinct relations

| Relation | Meaning | Evidence required |
|---|---|---|
| Capability identity | Shared registered capability and contract semantics | Identity and semantic governance |
| Implementation identity | Same pinned implementation artifact | Version and integrity evidence |
| Qualified equivalence | Equivalent behavior under a declared evaluation scope | Comparative qualification |
| Substitutability | Safe replacement in a particular caller context | Context, effects, authorization and resource checks |
| Complementarity | Joint capability provides useful additional behavior | Whole-flow comparative qualification |

These relations are not interchangeable. Two implementations registered against one contract may differ in qualification status. Two different capability identities may exhibit equivalent behavior on a narrow task family without being merged. Complementarity need not imply equivalence.

## 3. Identity and realization model

Following SPEC-001, retain separate identifiers for the IU, UTN, contract version, implementation version, binding, execution, and qualification. An implementation realizes a capability contract through a typed relation rather than becoming its identity.

```yaml
iu_id: observed-mean
utn: statistics.observed.mean
contract_version: 1
input_contract: bounded-integer-or-null-series@1
output_contract: optional-rational@1
semantics:
   missing: skip
   zero: valid
   empty: null
   effects: none
implementations:
   - implementation_ref: python-mean@1
     substrate: python
   - implementation_ref: sqlite-mean@1
     substrate: sql
qualification_policy_ref: observed-mean-fixtures@1
```

The manifest is illustrative. A shared UTN is a localization aid, not proof of semantic identity. Contract revisions that change externally observable semantics require explicit compatibility analysis; breaking changes must not silently inherit earlier qualification.

## 4. Contract-relative equivalence

Let C specify an input domain D, output relation R, constraints, and failure semantics. Let B(i,x,e) denote the observable behavior of implementation i on input x in environment e. Define scoped equivalence of i and j when both satisfy C and their relevant observable behaviors agree under the declared comparison relation for every admissible x and e in the scope.

Finite tests establish only finite evidence unless the tested domain is exhaustive or an independent proof extends the result. Approximate equivalence requires an explicit error metric, tolerance, and downstream acceptance. Pairwise tolerance comparisons are generally not transitive: values 0, 0.09 and 0.18 are adjacent-equivalent at tolerance 0.1 but the endpoints are not. Therefore an approximate equivalence graph must not be collapsed automatically into identity classes.

## 5. Two-Ways CCC qualification

Positive CCC conditions include input schema, units, output semantics, state behavior, required precision and applicable environment. Negative CCC conditions exclude forbidden effects, unsupported data, leakage, invalid permissions and known counterexamples. Conditions may be Boolean combinations of multiple CCC objects.

An admissible binding requires all mandatory positive conditions and no applicable exclusion. Unknown material conditions yield an inconclusive decision rather than automatic acceptance. Semantic compatibility, empirical qualification, authorization and deployment are separate decisions.

Two-phase localization can first retrieve candidate implementations by UTN, CCC encoding, metric proximity and differential organization, then qualify their exact contracts and context. Similarity is a search instrument, not a replacement for verification.

## 6. Substitution is caller-relative

A caller may require exact arithmetic, a latency deadline, a specific transaction boundary, local data custody, or a restricted effect class. An implementation that satisfies the general capability contract may fail these additional requirements.

Define admissibility as the conjunction of semantic compatibility, scoped qualification, dependency validity, authorization, environment compatibility and budget feasibility. Replacement also requires state migration and effect reconciliation when relevant. A pure function can often be switched more easily than an Agent that has already initiated external actions. Reverting a binding does not undo those actions.

## 7. Complementary realization and hybrid FIUs

| Substrate | Potential contribution | Qualification concern |
|---|---|---|
| LLM | Candidate methods, language mediation | Variability, grounding, unsupported claims |
| SI | Structural localization and method organization | Index coverage, perspective and residual quality |
| SQL | In-situ data retrieval and aggregation | NULL semantics, transaction and numeric behavior |
| Numerical computing | Metric and trajectory computation | Error bounds, stability and units |
| Symbolic computing | Rules and constraint verification | Assumptions and completeness |
| Agent runtime | Environmental interaction | Permissions, uncertain effects and reconciliation |

A hybrid FIU may delegate framing to an LLM, data computation to SQL, geometric evaluation to a numerical routine, and qualification to a separate verifier. The whole flow requires its own evidence. Qualified components do not guarantee qualified composition.

## 8. Three-plane organization and lineage

The Composition Plane records actual calls and structural connections. The Generational Plane records which generator produced each candidate. The Resource Plane records actual implementation, data, model, configuration and evidence dependencies. Differential lineage records version transformations across these planes.

A SQL realization derived from a Python implementation may have a differential derivation event. If a Mother FIU generates it, a separate generation event records that relationship. Neither relation alone proves equivalence. A migration event binds a new realization to a caller while preserving historical executions and their pinned dependencies.

```mermaid
flowchart TD
 C[Capability contract] --> P[Python realization]
 C --> S[SQL realization]
 C --> L[LLM-assisted candidate]
 P --> Q[Scoped comparative qualification]
 S --> Q
 L --> Q
 Q --> B[Authorized contextual binding]
 B --> E[Execution evidence]
 E --> R[Residual localization]
 R --> D[Controlled Delta or new candidate]
 D --> Q
```

## 9. Cross-substrate transfer protocol

T0: freeze the source capability contract, qualification scope and evidence. T1: identify transferable semantics and substrate-specific assumptions. T2: generate a target realization and record its provenance. T3: test positive and negative conditions using an independent reference. T4: compare source and target on fresh tasks and stress cases. T5: assess caller constraints, permissions, dependencies and total cost. T6: authorize a limited binding or abstain. T7: monitor residuals and preserve a rollback route. T8: promote, specialize, revise or retire the realization based on evidence.

A transfer can fail without invalidating the original capability. Partial transfer may produce a narrower contract rather than a replacement. Unknown source semantics must be made explicit before migration.

## 10. Executable reference laboratory

The following laboratory uses actual Python and SQLite execution, not simulated SQL binding. The deliberately bounded domain consists of sequences of length zero through three with elements from {-2, 0, 3, None}. The contract skips missing observations, retains zero and returns an exact rational mean or None. SQLite computes integer SUM and COUNT, with rational reconstruction in Python. This is a hybrid SQL/Python realization, not a claim of SQL-only exact rational arithmetic.

A competing SQL implementation drops zeros. It illustrates why shared output types and occasional matching results do not qualify substitution.

```python
from fractions import Fraction
from itertools import product
import sqlite3

DOMAIN = (-2, 0, 3, None)

def check(xs):
    if len(xs) > 3 or any(
        x is not None and (type(x) is not int or x not in DOMAIN)
        for x in xs
    ):
        raise ValueError('outside contract')

def reference(xs):
    check(xs)
    values = [x for x in xs if x is not None]
    return Fraction(sum(values), len(values)) if values else None

def sql_mean(xs, drop_zero=False):
    check(xs)
    with sqlite3.connect(':memory:') as db:
        db.execute('CREATE TABLE observations (v INTEGER)')
        db.executemany('INSERT INTO observations VALUES (?)',
                       [(x,) for x in xs])
        query = 'SELECT SUM(v), COUNT(v) FROM observations'
        if drop_zero:
            query += ' WHERE v != 0'
        total, count = db.execute(query).fetchone()
    return Fraction(total, count) if count else None

cases = [xs for n in range(4) for xs in product(DOMAIN, repeat=n)]
assert len(cases) == 85
assert all(reference(xs) == sql_mean(xs) for xs in cases)
failures = [xs for xs in cases if reference(xs) != sql_mean(xs, True)]
assert failures
assert reference((0, 3)) == Fraction(3, 2)
assert sql_mean((0, 3), True) == 3
assert reference((None,)) is None
assert sql_mean((0,)) == 0
assert sql_mean(()) is None
for invalid in [(True,), (4,), (0, 0, 0, 0)]:
    for implementation in (reference, sql_mean):
        try:
            implementation(invalid)
        except ValueError:
            pass
        else:
            raise AssertionError('invalid input accepted')

# A revised contract rejects missing values rather than skipping them.
def reject_missing(xs):
    check(xs)
    if None in xs:
        raise ValueError('missing observation')
    return reference(xs)

assert sql_mean((None, 3)) == 3
try:
    reject_missing((None, 3))
except ValueError:
    pass
else:
    raise AssertionError('changed contract not enforced')

# Illustrative binding policy; booleans stand for external decisions.
def admissible(qualified, authorized, compatible, budget_ok):
    return all(v is True for v in
               (qualified, authorized, compatible, budget_ok))
assert admissible(True, True, True, True)
assert not admissible(True, False, True, True)
assert not admissible(True, True, None, True)
assert not admissible(True, True, True, False)
print('cases:', len(cases), 'correct SQL matches:', len(cases),
      'zero-dropping mismatches:', len(failures))
```

## 11. Interpretation and limits

The correct SQL/Python realization matches the reference on the entire finite declared fixture domain. The zero-dropping implementation violates the contract. The revised missing-value contract invalidates an unconditional substitution even though the original implementation remains correct for its original contract.

This establishes a small behavioral result under a fixed environment. It does not establish equivalence for unbounded integers, floating-point values, concurrent database updates, different database engines, or arbitrary SQL queries. The reference and test design are author-controlled, not independently governed. The binding policy is a mock gate, not a security implementation.

## 12. Delta-aware migration and resource reuse

When only a downstream reporting threshold changes, an unchanged qualified mean result may be reusable. A change to missing-value policy affects the semantic contract and may require recomputation and requalification. A database snapshot change invalidates reuse unless dependency analysis establishes equivalence. A model or tool upgrade must not be silently substituted under an old pinned implementation identifier.

Reuse keys should capture material input snapshots, implementation versions, contract semantics, configuration and environment dependencies. Evidence may be promoted to a wider scope only after qualification for that scope. Unknown dependencies prevent unsupported claims of unaffectedness.

## 13. Cross-substrate residual localization

When a target implementation fails, competing explanations include an incorrect semantic translation, a source method defect, a substrate limitation, a resource change, an adapter defect, or an evaluator error. Similar residuals across multiple target realizations may implicate a common Mother FIU or shared contract, but do not prove that cause.

Controlled Delta experiments should vary one material factor where feasible, retain the original version, compare successful as well as failed cases, and requalify the modified asset separately from the diagnosis. Interactions may require factorial interventions rather than isolated repairs.

## 14. Bidirectional distillation and MTE

LLM-to-SI transfer can extract observable method proposals, applicability conditions and candidate generation policies into explicit FIUs. SI-to-LLM transfer can provide qualified methods, retrieval context, tools and evidence, or separately governed training data. Context and tool use do not constitute parameter learning.

A successful explicit distillation does not prove neural structural isomorphism. The research question is whether useful capabilities can be transferred, retained and improved across substrates, not whether every substrate implements intelligence in the same way. MTE allows migration, specialization, coexistence and hybridization rather than assuming a single inevitable successor technology.

## 15. Cross-substrate production economics

For N future tasks, let source cost be Ns and target cost be F + Nt + M, where F includes translation and qualification investment and M includes additional maintenance and governance. Under equal qualified utility, transfer is economically favorable when N(s-t) > F+M. If s <= t and additional costs are nonnegative, this simple model provides no strict cost advantage.

For illustrative values s=20, t=10, F=100, M=20 and N=30, costs are 600 and 420. Cost reduction is 30%; productivity increases by approximately 42.9% under equal utility. These are hypothetical cost units, not Python/SQLite benchmark measurements. Different utility requires direct comparison of qualified utility divided by lifecycle cost, subject to mandatory gates.

## 16. Comparative experimental architecture

| Arm | Design |
|---|---|
| A | Independent substrate-specific implementations |
| B | Conventional typed adapters and shared test suite |
| C | Versioned IU identity with explicit cross-substrate qualification |
| D | C plus three-plane provenance and Delta-aware reuse |
| E | D plus learned transfer and binding policies |

Use matched tasks, input snapshots, permissions, budgets and independent evaluators. Include strong conventional database, compiler and orchestration baselines. Report transfer success, abstention, false acceptance, qualification cost, migration effort, execution cost, residual localization accuracy and lifecycle productivity. Cluster uncertainty estimates by task family and shared generator; repeated calls are not independent evidence of generalization.

## 17. Testable hypotheses

| ID | Hypothesis | Potential falsifier |
|---|---|---|
| MTE-H01 | Stable capability contracts reduce repeated migration effort | No reduction against typed adapters |
| MTE-H02 | Two-phase localization improves qualified candidate discovery | Higher cost or lower recall at matched qualification |
| MTE-H03 | Contextual qualification reduces unsafe substitution | No reduction in false acceptance |
| MTE-H04 | Cross-plane provenance improves migration diagnosis | No improvement on blinded injected faults |
| MTE-H05 | Hybrid realization improves constrained productivity | Strong single-substrate baseline dominates |
| MTE-H06 | Learned transfer policies improve future transfer | No gain on fresh task families after lifecycle costs |
| MTE-H07 | Bidirectional distillation retains useful generation capability | Transfer fails or offers no advantage over direct tools |

These local hypotheses refine the FIU program's H01–H10 rather than replacing them.

## 18. MVP and qualification roadmap

Begin with pure deterministic functions and a Python/SQLite registry. Add contract versions, typed realization edges and reproducible fixtures. Introduce numerical tolerances, snapshot dependencies and explicit adapter qualification. Next test hybrid flows with actual SQL data access and independently implemented reference calculations. Only then introduce LLM and Agent adapters, with observable evidence, bounded budgets and explicit effect controls. Finally compare learned migration and mapping policies on fresh task families.

A release gate should require correct rejection of unsupported inputs, preservation of pinned history, detection of semantic drift, denial of unauthorized bindings, and recovery from failed migrations. Stateful or externally acting implementations require additional reconciliation tests before deployment.

## 19. Open research residuals and relay

How should UTN governance distinguish a genuinely new capability from a specialized implementation? When can proof-carrying adapters reduce repeated qualification? How should approximate equivalence be represented without invalid transitive merges? Can a Mother FIU learn to select the most economical substrate for a task family? Can a transfer method itself migrate between substrates? What evidence supports preserving a capability identity when its contract evolves? How can distributed contributors share qualification evidence without disclosing restricted data?

These questions connect to Intelligence Design Automation, generational production, resource promotion, and collective learning. They remain open research directions rather than release claims.

## 20. Conclusion

Capability identity provides continuity; implementation diversity provides opportunity; qualification determines admissibility; comparative evidence guides evolution. A cross-substrate IU architecture should preserve both common semantics and material substrate differences. The aim is not to eliminate computational diversity, but to make that diversity available to a growing intelligence production system through qualified composition, substitution, and transfer.

## Navigation

- [FIU-003 — Intelligence Units and Flow Intelligence Units](../papers/FIU-003-Intelligence-Units-and-Flow-Intelligence-Units.md)
- [FIU-017 — MTE and Growing Intelligence Production Systems](../papers/FIU-017-MTE-and-Growing-Intelligence-Production-Systems.md)
- [SPEC-001 — IU Identity and Capability Contract](../specs/SPEC-001-IU-Identity-and-Capability-Contract.md)
- [SPEC-009 — Qualification, Evidence and Residual Interfaces](../specs/SPEC-009-Qualification-Evidence-and-Residual-Interfaces.md)
- [SPEC-012 — Intelligence Productivity and MVP Evaluation](../specs/SPEC-012-Intelligence-Productivity-and-MVP-Evaluation.md)
- [EXT-003 — Intelligence Design Automation](EXT-003-Intelligence-Design-Automation-and-EDA-Inspired-Engineering.md)
- [EXT-005 — Bidirectional Distillation](EXT-005-Bidirectional-Distillation-between-LLM-and-FIU.md)
- [EX-012 — Integrated Intelligence Production MVP](../examples/EX-012-Integrated-Intelligence-Production-MVP.md)

**Release note:** Specification-first research extension. The deterministic laboratory is limited to its stated fixture domain; broader MTE claims require comparative experiments. Repository-relative links and figure assets are subject to release verification.
