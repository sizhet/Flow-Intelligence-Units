# EXT-002 — Recursive Production of Intelligence Production Capability

**Research program:** Flow Intelligence Units (FIU)  
**Version:** v0.1.0  
**Status:** Proposed architecture, conditional analytical relationships, and testable research hypotheses.

## Abstract

An intelligence production system may produce not only application methods but also the capabilities that produce those methods. A generated Flow Intelligence Unit (FIU) may itself become a generating FIU. This extension develops a bounded, evidence-governed architecture for recursive production of intelligence production capability. It distinguishes generational depth from composition depth and learning level, introduces dual-level qualification at every production boundary, and examines the economic conditions under which generator production may outperform direct method production. A deterministic reference laboratory illustrates generator-of-generators construction, cross-child residual localization, immutable lineage, and controlled repair. It does not establish autonomous recursive self-improvement or empirical scaling laws.

![Growing intelligence production and MTE pathways](../figures/Fig-020-Growing-Intelligence-Production-and-MTE-Pathways.png)

*Figure 020. Proposed growing intelligence production architecture across computational substrates; the recursive production mechanism is a research extension, not an experimentally established property of all intelligence systems.*

## 1. Research motivation

FIU-005 distinguishes method generation from method application. FIU-006 introduces relative Mother–Child roles. FIU-013 treats a qualified generator as a means of intelligence production. This extension closes the conceptual loop: a means of production may itself be a product of another production process.

The engineering question is not whether arbitrary recursion is possible in software. Factories, higher-order functions, compilers, program synthesis and workflow builders already provide important precedents. The question is whether recursive generation, qualification, resource sharing, lineage and residual-driven learning can be organized into a reusable intelligence production architecture with measurable comparative advantages.

## 2. Production objects and relative roles

| Object | Product | Example |
|---|---|---|
| Application execution | Task outcome | Normalized observation vector |
| Method production | Application method | Shape encoder |
| Generator production | Method generator | Perspective-aware encoder factory |
| Higher-order production | Generator generator | Factory constructor for different observation domains |

Mother and Child describe a particular generation event, not permanent classes or ranks. A generated generator can be a Child relative to its origin and a Mother relative to its products. A manually authored generator need not have a recorded Mother. Unknown origin must remain explicit.

A higher-order generator is not necessarily more capable than a specialized application method. Its value depends on the scope, quality, cost and usefulness of the products it can generate.

## 3. Formal production relation

Let `A` denote a versioned intelligence artifact, `C` a production contract, `R` pinned resources, and `E` observable evidence. A production event may be represented as

$$G(A,C,R) \rightarrow (A',E).$$

Here the generating artifact `A` is callable under a production contract. The product `A'` may be an application method, a generator, or a composition containing both. Generation does not confer qualification.

For a declared family of contracts, define `P_0` as application methods and `P_(k+1)` as capabilities qualified to produce candidates in `P_k`. This is a relative functional classification, not a universal taxonomy: one artifact can satisfy multiple contracts. A generator may produce artifacts outside its declared target family only as unqualified candidates under a new contract.

The operational depth of a production chain is bounded independently of the functional classification of its products.

## 4. Three independent forms of recursion

| Dimension | Recursive relation | Termination concern |
|---|---|---|
| Composition | A FIU calls or contains another FIU | Call depth, state, effects |
| Generation | A FIU produces another generating FIU | Production depth, candidate budget |
| Learning | A learning FIU improves a learning method | Evaluation independence, experiment budget |

A deeply nested calling path need not produce any new methods. A generator-of-generators can be implemented with a shallow call stack. Learning a generator does not imply learning the mechanism that learns generators.

Differential evolution is a further relation crossing these dimensions. Replacing a generator version is not the same event as generating its children.

## 5. Recursive production architecture

```mermaid
flowchart TD
    D[Production demand and contract] --> H[Higher-order production FIU]
    H --> M[Candidate Mother FIU]
    M --> Q[Generator qualification]
    Q -->|qualified and authorized| G[Bound Mother FIU]
    G --> C[Candidate application methods]
    C --> V[Application qualification]
    V -->|qualified and authorized| A[Application execution]
    A --> E[Evidence and residuals]
    E --> L[Competing-cause localization]
    L --> X[Controlled Delta and requalification]
    X --> H
    X --> M
    X --> C
```

The feedback arrows represent new versioned experiments, not cycles in immutable historical derivation. Every production boundary may reject, abstain, or return an inconclusive result. No candidate is automatically deployed.

## 6. Production contracts and bounded execution

A higher-order production contract specifies the target product contract, admissible domain, allowed dependencies, permitted effects, resource budget, qualification policy and stopping criteria. The product must expose its own callable contract.

A minimal manifest could be:

```yaml
production_id: generator-construction-001
producer_ref: generator-builder@2
target_contract_ref: normalization-factory@1
requested_scope: [shape, magnitude]
input_resource_refs: [domain-schema@1]
limits:
  remaining_generation_depth: 2
  remaining_candidates: 8
  remaining_cost_units: 100
allowed_effects: [local_candidate_creation]
qualification_policy_ref: generator-evaluation@1
authorization_ref: sandbox-production-policy@1
product_status: candidate
```

Limits must be enforced by the runtime rather than trusted solely to generated code. Parallel branches must reserve shared budgets atomically in a production implementation. Unknown effects require reconciliation before retries. Local state rollback cannot undo arbitrary external actions.

## 7. Qualification at every production boundary

Product qualification asks whether a particular generated method satisfies its application contract. Generator qualification asks whether a generator produces suitable candidates across a declared task family at acceptable lifecycle cost. Higher-order qualification asks whether the produced generators satisfy their respective generation contracts across a declared family of generator requirements.

These judgments are separate from registration, compatibility, authorization and deployment. A successful child is evidence about its generator but cannot alone qualify it. A qualified generator cannot confer automatic qualification on new children. Qualification of a higher-order generator does not remove either lower-level gate.

Evaluation must include counterexamples, unseen task families where feasible, abstention behavior, resource limits, and correlated failures. A generator must not be permitted to weaken its own mandatory evaluation criteria.

## 8. Three-plane organization and historical lineage

The Composition Plane records callable dependencies and coordination. The Generational Plane records who produced which artifact under which contract. The Resource Plane records actual material dependencies, including shared schemas, tools, evidence and intermediate results.

A higher-order generator may produce two Mothers that share a resource without sharing the same application semantics. Conversely, unrelated Mothers may share a qualified tool. Kinship is a localization hint, not a compatibility proof.

Store immutable generation events separately from differential events. Each event records pinned producer and product versions, contract, resource bindings and evidence references. A new generator version must not silently rewrite historical children or their qualification records. The three planes can be projections of one typed event store rather than three separate databases.

## 9. Recursive generational residual localization

When several application methods fail, plausible causes include a local implementation, a shared Mother, a higher-order producer, a common resource, the task framing, or the evaluator. Similar residuals alone do not identify a common generational cause.

Use two-phase localization: retrieve candidate causes through structural and lineage indexes, then qualify competing explanations through controlled experiments. Include successful siblings and independently generated controls. Count independent families and observations rather than treating all descendants as independent evidence.

A higher-order repair is warranted only when evidence supports a defect shared across generators. Otherwise repair the affected child, Mother, resource or evaluator at the appropriate granularity.

## 10. Controlled Delta and migration

Create isolated branches from a pinned base. Compare a local child repair, Mother repair, higher-order repair, resource replacement and evaluator replacement as appropriate. Hold other material conditions constant; use factorial interventions if causes interact.

After qualification, choose among retaining existing children, patching selected children, regenerating selected families, or broader migration. The smallest textual Delta may have the largest downstream impact. Unknown dependency impact is not evidence of safety. Reuse requires compatibility, valid dependencies, qualification, authorization, freshness and integrity.

## 11. Reference laboratory

The following standard-library Python example uses exact rational arithmetic. An intentionally defective builder produces Mothers that ignore the requested magnitude perspective. Two independently scoped Mothers share this injected construction defect. A manually specified builder repair produces new Mothers while retaining old artifacts. The example is deliberately small: it demonstrates functional construction and known-cause repair, not automatic discovery of the cause.

```python
from dataclasses import dataclass
from fractions import Fraction as F

@dataclass(frozen=True)
class Method:
    mother: str
    mode: str
    def run(self, values):
        if not values or any(type(x) is not int or x <= 0 for x in values):
            raise ValueError('positive integer observations required')
        if self.mode == 'return':
            return tuple(F(x, values[0])-1 for x in values)
        lo, hi = min(values), max(values)
        return tuple(F(x-lo, hi-lo) if hi != lo else F(0) for x in values)

@dataclass(frozen=True)
class Mother:
    identity: str
    origin: str
    domain: str
    perspective_aware: bool
    def generate(self, perspective):
        if perspective not in ('shape', 'magnitude'):
            return None
        mode = 'return' if self.perspective_aware and perspective == 'magnitude' else 'shape'
        return Method(self.identity, mode)

@dataclass(frozen=True)
class Builder:
    version: int
    def produce(self, domain, depth):
        if depth < 1 or domain not in ('market', 'sensor') or self.version not in (1, 2):
            return None
        return Mother(f'{domain}@{self.version}', f'builder@{self.version}',
                      domain, self.version == 2)

# Independent fixture expectations, not generated by the builder.
fixtures = [
    ((100, 110, 120), 'shape', (F(0), F(1,2), F(1))),
    ((100, 110, 120), 'magnitude', (F(0), F(1,10), F(1,5))),
    ((80, 80, 80), 'magnitude', (F(0), F(0), F(0))),
    ((120, 100, 110), 'magnitude', (F(0), F(-1,6), F(-1,12))),
]

def evaluate(mother):
    return tuple(mother.generate(p).run(x) == expected for x,p,expected in fixtures)

old = [Builder(1).produce(d, 2) for d in ('market','sensor')]
new = [Builder(2).produce(d, 2) for d in ('market','sensor')]
assert all(evaluate(m) == (True,False,True,False) for m in old)
assert all(all(evaluate(m)) for m in new)
assert old[0].origin == 'builder@1'
assert new[0].origin == 'builder@2'
assert old[0].generate('magnitude').mode == 'shape'
assert new[0].generate('magnitude').mode == 'return'
assert Builder(2).produce('unknown',2) is None
assert Builder(2).produce('market',0) is None
assert Builder(3).produce('market',2) is None
assert new[0].generate('unknown') is None
assert old[0].generate('shape').run((80,80,80)) == new[0].generate('magnitude').run((80,80,80))
try:
    new[0].generate('shape').run((0,1))
except ValueError:
    pass
else:
    raise AssertionError('invalid observations accepted')
print('Reference checks passed; old:', [evaluate(m) for m in old],
      'new:', [evaluate(m) for m in new])
```

The two domains are labels in this fixture, not independently validated real-world domain transfers. The constant sequence masks the defect numerically, demonstrating why semantic qualification cannot rely on a single successful output. The depth parameter is a local admission check, not a complete recursive budget manager. No real authorization service or autonomous learning loop is implemented.

## 12. Comparative efficiency of higher-order production

Suppose `K` generator families are needed, each serving `N` application-method demands. Independent generator construction costs `f` per family; application production costs `r` per demand. A higher-order builder costs `F` to construct and qualify, with marginal generator construction and qualification cost `g` per family and additional lifecycle overhead `M(K,N)`.

$$C_{ind}=Kf+KNr$$
$$C_{recursive}=F+Kg+KNr+M(K,N)$$

Under equal qualified utility and identical application costs, higher-order production is cheaper precisely when

$$K(f-g)>F+M(K,N).$$

For example, let `K=10`, `N=5`, `f=30`, `g=12`, `r=4`, `F=100`, and `M=20`. Independent cost is 500; recursive cost is 440. The hypothetical saving is 12%, and productivity increases by approximately 13.64% at equal qualified utility. At `K=2` with the same overhead, recursive production is more expensive. These are assumed cost coefficients, not measured FIU performance.

The model must be expanded if higher-order production changes application quality, qualification burden, correlated failure risk or downstream maintenance. Benefits already counted at lower levels must not be counted again.

## 13. Recursive production and collective learning

A community can share application methods, generator families, higher-order builders and methods for improving those builders. Shared production capability may reduce repeated construction and allow qualified feedback from many independent users to improve future products.

The same concentration can amplify defects. Maintain independent generator families, alternative implementations, scoped deployment, provenance and revocation mechanisms. A federated architecture need not centralize either raw evidence or ownership. Share authorized abstractions and qualified assets rather than assuming permission to distribute execution logs.

## 14. Integrated Intelligence Architecture and IDA

Intelligence Design Automation (IDA) may generate compositions, generators or production architectures from declared contracts. EDA provides a useful analogy: reusable cells, IP blocks, synthesis, verification and technology mapping. The analogy does not establish physical or computational equivalence to integrated circuits.

A design tool can itself be a candidate product of a higher-order FIU. Its qualification must test the generated designs and its own production contract. A useful first experiment compares conventional templates and workflow builders with contract-driven generator construction, not unrestricted self-design.

## 15. LLM, Agent and MTE interfaces

LLMs may exhibit functional generation and organization capabilities that can be investigated through the G0–G6 protocol in EX-010. Agent Builders may be candidate Mothers under EX-011. Observable generated artifacts and transfer tests can support functional distillation; they do not establish an isomorphic hidden neural mechanism.

MTE permits different substrates to realize different production responsibilities: LLM proposal, explicit SI organization, SQL-backed evidence, numerical solvers, and agent execution. Cross-substrate identity and equivalence require qualified contracts. Retrieval or tool feedback is not parameter training.

## 16. Learning the production mechanism

Distinguish product learning (PL1), generator learning (PL2), production organization learning (PL3), and production design learning (PL4). These are functional learning targets, not obligatory stages. Higher-order production and higher-order learning are independent: a fixed builder may produce generators without learning anything.

Candidate learning objects include generator-family framing, production granularity, resource allocation, counterexample generation, migration policy and selection of the appropriate production depth. Learn the policy that selects a production architecture only against held-out comparative evidence.

## 17. Testable hypotheses and falsifiers

| ID | Hypothesis | Evidence against the hypothesis in its declared scope |
|---|---|---|
| RPP-H01 | Higher-order production reduces repeated generator construction cost | No lifecycle saving against a strong factory baseline |
| RPP-H02 | Cross-family evidence improves shared builder repair | Local repair performs equally or better on fresh families |
| RPP-H03 | Explicit lineage improves causal localization | No improvement over conventional provenance and debugging |
| RPP-H04 | Shared resources improve production efficiency | Qualification and coordination overhead erase savings |
| RPP-H05 | Adaptive production depth improves productivity | Fixed shallow production matches or exceeds held-out utility per cost |
| RPP-H06 | Bounded production controls correlated defects | Defect escape or resource violations exceed preregistered limits |

These local hypotheses extend H03–H10 without replacing the repository-wide registry. Define effect thresholds, sample sizes and uncertainty reporting before empirical experiments.

## 18. Experimental design and roadmap

Compare direct method production, conventional factory/template generation, explicit Mother FIU, higher-order FIU, and higher-order FIU with residual learning. Use matched tasks, tools, budgets and mandatory qualification gates. Include unseen families and distribution shifts. Record generation cost, qualification cost, integration, execution, maintenance, governance, defect escape and qualified utility. Report failures and abstentions rather than excluding them from denominators.

Start with immutable local records and deterministic fixtures; add SQLite lineage and resource indexes; introduce controlled cross-family interventions; then connect real LLM and Agent adapters. Only after these stages investigate autonomous production-policy learning. This extends M0–M6 rather than requiring a new implementation stack.

## 19. Governance and research boundaries

Recursive production must have explicit depth, time, candidate, cost and effect limits. Separate proposal from execution and qualification from deployment. Do not permit generated artifacts to expand their own privileges, modify mandatory evaluators, or create unbounded background work. Maintain human-authorized deployment and termination controls.

A generator producing another generator is neither proof of recursive self-improvement nor evidence of ASI. Sustainable improvement requires demonstrated utility, qualified transfer, lifecycle efficiency and controlled risk. The reference laboratory tests a manually authored deterministic construction mechanism only.

## 20. Conclusion and relay invitation

Produce qualified intelligence assets; produce the means of producing those assets when comparative evidence justifies the investment; and learn the production architecture only within independently governed evaluation boundaries.

Open relay questions include how to identify the appropriate production depth, how to localize shared defects across multiple generations, how to reuse qualification evidence without circularity, and how to measure the marginal value of higher-order production against mature conventional alternatives.

### Related documents

- [FIU-006 — Mother–Child FIU](../papers/FIU-006-Mother-Child-FIU-and-Recursive-Generation.md)
- [FIU-008 — Generational residual localization](../papers/FIU-008-Generational-Residual-Localization-and-Method-Learning.md)
- [FIU-015 — Integrated intelligence and design automation](../papers/FIU-015-Integrated-Intelligence-and-Design-Automation.md)
- [FIU-017 — MTE and growing production systems](../papers/FIU-017-MTE-and-Growing-Intelligence-Production-Systems.md)
- [SPEC-005 — Generational lineage](../specs/SPEC-005-Generational-Lineage-and-Mother-Child-Relations.md)
- [SPEC-012 — Productivity evaluation](../specs/SPEC-012-Intelligence-Productivity-and-MVP-Evaluation.md)
- [EX-012 — Integrated MVP](../examples/EX-012-Integrated-Intelligence-Production-MVP.md)
- [EXT-003 — Intelligence Design Automation](EXT-003-Intelligence-Design-Automation-and-EDA-Inspired-Engineering.md)

*Release note: v0.1.0 is a specification-first research extension. Proposed system capabilities and analytical assumptions are not empirical findings.*
