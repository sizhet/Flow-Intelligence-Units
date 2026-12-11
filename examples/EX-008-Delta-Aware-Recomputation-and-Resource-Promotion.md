# EX-008 — Delta-Aware Recomputation and Resource Promotion

**Research program:** Flow Intelligence Units (FIU)  
**Release:** v0.1.0  
**Status:** Executable synthetic reference experiment; proposed system architecture  
**Dependencies:** FIU-009–012; SPEC-006–010; SPEC-012; EX-007

## Abstract

This example extends shared tool and intermediate-result reuse into growing resource intelligence. A small market-observation computation graph demonstrates selective recomputation, versioned dependencies, resource promotion and specialization. The experiment separates actual computation savings from hypothetical lifecycle savings and distinguishes resource compatibility, qualification and authorization. It investigates whether resource organization itself can become a reusable and learnable FIU capability. The numerical fixture is deliberately synthetic; it does not establish financial predictive utility or autonomous learning.

![Delta-aware reuse and resource evolution](../figures/Fig-011-Delta-Aware-Reuse-and-Resource-Evolution.png)

*Figure 011. Preserve qualified unaffected resources, recompute affected objects, and evolve sharing scope through evidence and authority.*

## 1. Research question

EX-007 established that common ancestry is neither necessary nor sufficient for sharing a resource. This example asks how that sharing arrangement should evolve when inputs, methods, constraints and consumers change. The central hypothesis is that explicit dependency localization can reduce unnecessary computation, while evidence-based promotion can improve the utility of resources beyond their original application scope. Neither benefit is guaranteed: dependency maintenance and qualification can outweigh saved work.

## 2. Task family and computation graph

Consider a pinned observation snapshot P = (100, 110, 120), a return threshold of 0.05, and two normalization perspectives. The return vector is P/P[0] − 1. The shape vector is min-max normalization. Four consumers request terminal return, threshold count, maximum absolute return, and shape encoding. A and B are siblings; C has an independent origin; D is another sibling requiring a different perspective.

```mermaid
flowchart TD
 P[Observation snapshot] --> R[Return vector]
 P --> S[Shape vector]
 R --> A[Terminal return]
 R --> B[Threshold count]
 R --> C[Maximum absolute return]
 T[Threshold] --> B
 S --> D[Shape encoding]
```

The six computed nodes are R, S, A, B, C and D. P and T are source values, not producer computations. Every edge represents a material dependency in this particular fixture. Production systems must distinguish observed, declared and inferred dependencies.

## 3. Delta semantics

A Delta is a versioned change proposal relative to a pinned base. Its expression size is not its impact size. Changing one threshold affects B alone. Changing one observation affects both normalization vectors and all four consumers. Changing the return implementation affects R and its three consumers, but not S or D. A policy change may invalidate permission without changing numerical values.

```yaml
delta_id: threshold-002
base_snapshot: experiment-v1
changes:
  - target: threshold
    old: 0.05
    new: 0.15
expected_impact: [B]
qualification_status: not_evaluated
external_effects: none
```

Expected impact is a hypothesis until checked against the dependency graph. Unknown dependencies prevent a claim of demonstrated non-impact.

## 4. Impact localization and three planes

The Composition Plane identifies actual computation dependencies. The Generational Plane identifies which generator produced a method version and which children might require review. The Resource Plane identifies actual resource bindings and reverse dependencies. A generator update is not automatically a runtime dependency change: existing pinned children may remain valid. Conversely, an independently generated consumer can be affected by a shared resource change.

A production implementation should first retrieve candidates using identity, UTN, CCC or a differential index, then traverse relevant actual dependencies and qualify the resulting impact set. The toy graph uses exact names and a complete declared dependency list as a deliberately simplified baseline.

## 5. Reuse decision and Two-Ways CCC

Reuse requires positive evidence of compatible semantics, valid dependencies, qualification, authorization, freshness and integrity. Negative evidence includes a changed material dependency, revoked qualification, forbidden access, incompatible perspective or stale data. Missing evidence is unknown, not a positive match.

For exact reuse, every mandatory positive condition must hold and every exclusion must be absent. Approximate reuse requires a separate error contract and downstream permission; it is outside this fixture. A numerically identical output does not establish interchangeable provenance or authorization.

## 6. Executable reference kernel

The following Python 3 code uses only the standard library. It counts computed nodes, not elapsed time. Immutable tuples represent data and results. Cache signatures include material upstream signatures so that a changed source version invalidates descendants even when their numerical values happen to remain equal. The fixture assumes a trusted local graph and no external effects.

```python
from dataclasses import dataclass, replace
from math import isfinite, isclose

DEPS = {'R': ('P', 'return_version'), 'S': ('P',),
        'A': ('R',), 'B': ('R', 'T'),
        'C': ('R',), 'D': ('S',)}
ORDER = ('R', 'S', 'A', 'B', 'C', 'D')

class Kernel:
    def __init__(self):
        self.cache = {}

    def run(self, prices, threshold, version=1, snapshot='p1'):
        p = tuple(prices)
        if not p or any(not isfinite(x) or x <= 0 for x in p):
            raise ValueError('invalid prices')
        if not isfinite(threshold) or version not in (1, 2):
            raise ValueError('invalid configuration')
        values = {'P': p, 'T': threshold, 'return_version': version}
        sig = {'P': ('P', snapshot, p), 'T': ('T', threshold),
               'return_version': ('return_version', version)}
        computed = []
        for node in ORDER:
            key = (node, tuple(sig[d] for d in DEPS[node]))
            if key not in self.cache:
                if node == 'R':
                    # Equivalent formulas; distinct implementation versions.
                    out = tuple((x/p[0]-1) if version == 1
                                else (x-p[0])/p[0] for x in p)
                elif node == 'S':
                    lo, hi = min(p), max(p)
                    out = tuple((x-lo)/(hi-lo) if hi != lo else 0.0 for x in p)
                elif node == 'A':
                    out = values['R'][-1]
                elif node == 'B':
                    out = sum(x > threshold + 1e-12 for x in values['R'])
                elif node == 'C':
                    out = max(map(abs, values['R']))
                else:
                    out = values['S']
                self.cache[key] = out
                computed.append(node)
            values[node] = self.cache[key]
            sig[node] = key
        return {n: values[n] for n in ORDER}, tuple(computed)

@dataclass(frozen=True)
class Resource:
    ref: str
    scope: str
    perspective: str
    qualified: bool
    allowed: frozenset
    parent: str = ''


def admit(resource, consumer, perspective):
    return (resource.qualified and consumer in resource.allowed
            and resource.perspective == perspective)


def promote(resource, ref, consumers, evidence, authority):
    consumers = frozenset(consumers)
    if not (resource.qualified and authority and consumers
            and consumers <= evidence):
        return None
    return replace(resource, ref=ref, scope='cross-family',
                   allowed=consumers, parent=resource.ref)


def specialize(resource, ref, perspective):
    # New semantics require fresh qualification and access decisions.
    return Resource(ref, 'local', perspective, False,
                    frozenset(), resource.ref)


def equivalent(a, b):
    for n in ORDER:
        x, y = a[n], b[n]
        if isinstance(x, tuple):
            if len(x) != len(y) or not all(isclose(i,j,abs_tol=1e-12)
                                           for i,j in zip(x,y)):
                return False
        elif not isclose(x,y,abs_tol=1e-12):
            return False
    return True


def fixture():
    k = Kernel()
    p = (100, 110, 120)
    base, cold = k.run(p, .05)
    assert cold == ORDER
    assert base['B'] == 2
    assert isclose(base['A'], .2)
    assert base['D'] == (0., .5, 1.)
    changed, work = k.run(p, .15)
    assert work == ('B',)
    assert changed['B'] == 1
    assert equivalent(changed, Kernel().run(p, .15)[0])
    updated, work2 = k.run(p, .15, version=2)
    assert work2 == ('R','A','B','C')
    assert equivalent(updated, Kernel().run(p, .15, version=2)[0])
    new, work3 = k.run((100,110,130), .15, 2, 'p2')
    assert work3 == ORDER
    assert equivalent(new, Kernel().run((100,110,130), .15, 2, 'p2')[0])
    _, rollback = k.run(p, .05)
    assert rollback == ()
    local = Resource('R@1','local','return',True,frozenset({'A'}))
    assert not admit(local,'C','return')
    assert promote(local,'R@2',{'A','C'},{'A'},True) is None
    assert promote(local,'R@2',{'A','C'},{'A','C'},False) is None
    shared = promote(local,'R@2',{'A','B','C'},{'A','B','C'},True)
    assert shared is not None and admit(shared,'C','return')
    assert not admit(shared,'D','shape')
    assert local.allowed == frozenset({'A'})
    child = specialize(shared,'S@candidate','shape')
    assert not admit(child,'D','shape') and child.parent == shared.ref
    assert not admit(replace(shared,qualified=False),'A','return')
    print('cold:', cold, 'threshold:', work, 'tool:', work2,
          'snapshot:', work3, 'rollback:', rollback)
    print('20 assertions passed')

if __name__ == '__main__':
    fixture()
```

## 7. Experimental protocol and results

Run the kernel from a clean process. The threshold, tool-version and observation changes are sequential. Each changed result is compared with a fresh full computation using the same formulas. This is a consistency check, not an independent mathematical oracle. The initial numerical assertions provide limited additional reference checks.

| Branch | Computed nodes | Full recomputation | Avoided calls |
|---|---:|---:|---:|
| Cold start | 6 | 6 | 0 |
| Threshold Delta | 1 | 6 | 5 |
| Return implementation Delta | 4 | 6 | 2 |
| Observation snapshot Delta | 6 | 6 | 0 |
| Return to pinned original | 0 | 6 | 6 |

The three forward changes require 11 calls instead of 18, a reduction of 38.9% in node calls. This excludes initial construction and rollback. Different nodes may have different costs; the percentage is not a runtime measurement. Returning to the original configuration uses retained cache entries, not reversal of external actions.

## 8. Resource promotion

Initially R@1 is local to A. B and C subsequently demonstrate demand for the same return semantics. Promotion proposes R@2 as a cross-family resource with an explicit consumer scope. The original resource and its historical bindings remain unchanged. Promotion may reuse the same immutable payload, but its new sharing contract needs qualification and authorization.

```yaml
promotion_event: promote-001
source_resource: R@1
candidate_resource: R@2
source_scope: local
proposed_scope: cross-family
consumer_scope: [A, B, C]
required_evidence:
  - semantic_compatibility
  - independent_consumer_checks
  - access_authority
  - lifecycle_cost_review
status: candidate
```

The fixture represents consumer evidence and authority by manually supplied sets and a Boolean. These are test inputs, not a real authorization service or independent qualification record. A production promotion must verify the referenced evidence and authority, not merely accept a caller's assertion.

## 9. Resource specialization

D requires shape preservation rather than return magnitude. A shared normalization tool can support both, but the return result cannot substitute for the shape result. A specialization event creates a candidate resource contract with new semantics, preserving a derivation reference. The candidate is not automatically qualified or accessible. Existing consumers retain their original bindings. In a real registry, specialization should record whether it derives a contract, an implementation, or a payload; a shape vector must be computed from appropriate source data rather than inferred from an arbitrary return vector.

## 10. Lifecycle and dependency records

```yaml
resource_ref: R@2
payload_ref: immutable-return-vector
producer_ref: normalize-return@1
input_snapshot_ref: p1
perspective: base-relative-return
sharing_scope: cross-family
qualification_ref: null
access_policy_ref: proposed-policy-1
lifecycle_status: candidate
```

Record actual use separately from discovery and binding. A consumer execution may bind a resource without consuming it. Historical records must preserve the resource version, producer version, source snapshot and evidence. Revocation should block future use and trigger impact review; it must not rewrite historical observations. Unknown dependency completeness requires conservative recomputation, requalification or abstention.

## 11. Controlled recomputation protocol

Pin the base state, propose a Delta, localize affected and unknown dependencies, check reuse eligibility, execute affected nodes in dependency order, compare against reference evidence, and commit only an authorized qualified result. Isolate alternative branches. On failure, retain the previous qualified binding or abstain. The toy cache has no transactions, concurrency or external effects; production systems need atomic publication, conflict detection and reconciliation.

## 12. Generational feedback

A repeated invalidation pattern across children may indicate an overly broad Mother FIU resource contract, a defective dependency recorder, a shared tool problem or a poorly chosen materialization policy. Do not infer a shared cause from correlated failures alone. Use the competing explanations and controlled interventions of EX-006. A repaired generator produces new candidates; old children are retained, patched or regenerated only after scoped review.

## 13. Resource organization as a learning object

Potential learnable policies include candidate discovery, materialization, promotion, specialization, invalidation, eviction and reuse-versus-recompute selection. The policy itself is an IU or FIU only when its capability is identifiable, callable and evaluable. Its generation and application evidence should be versioned. Learning may improve the policy, but must not bypass mandatory authorization, integrity or qualification gates. The present example implements fixed policies rather than autonomous learning.

## 14. Comparative efficiency model

For a change affecting a set A of computation nodes, let c_i be the cost of computing node i. Full recomputation costs the sum over all nodes. Selective recomputation costs the sum over A plus localization, reuse checks, dependency maintenance and requalification. Selective computation wins only when avoided work exceeds those overheads.

For illustration, a full recomputation costs 100 units; affected work costs 30, localization 8, reuse checks 7, dependency management 5 and requalification 10. Selective cost is 60, a 40% hypothetical saving. With equal qualified utility, productivity increases by 100/60 − 1 = 66.7%. These values are synthetic assumptions, not measurements from the kernel.

## 15. Promotion economics

Let F be promotion and qualification cost, b the per-use independent cost and r the per-use shared cost including management. For N future eligible uses, promotion is economical when N(b−r) > F, assuming equal utility and no additional costs. If F=24, b=10 and r=4, break-even is four uses; five uses are required for strictly positive savings. Uncertain demand, storage, revocation and correlated failure costs must be included in a real decision. Broader scope is not inherently better.

## 16. Baselines and experimental arms

Compare A: full recomputation; B: conventional dependency-aware incremental build or memoization; C: B plus explicit versioned resource contracts and promotion; D: C plus learned resource organization. Use the same task sequence, numerical algorithms, access restrictions and independent acceptance criteria. Include cold starts, changed snapshots, repeated requests, revoked resources and adversarially incomplete dependencies. Measure qualified utility, weighted compute cost, latency, memory, invalidation precision and recall, governance cost and erroneous reuse. Separate training from held-out task sequences. The fixture does not establish superiority over mature incremental computation systems.

## 17. Failure modes and governance

Incomplete dependency capture can cause stale reuse. Excessively broad invalidation can erase savings. Promotion can amplify a shared defect or expose restricted data. Specialization can create redundant variants and maintenance burden. Cache growth can exceed memory budgets. Concurrent changes can produce inconsistent snapshots. Mitigate with version pinning, explicit unknown states, scoped access, bounded storage, independent checks and auditable retirement. Never treat a cached result as a substitute for a required external action.

## 18. Proposed system-level tests

| ID | Test | Expected behavior |
|---|---|---|
| T01 | Downstream threshold change | Recompute B only |
| T02 | Return implementation change | Recompute R, A, B, C |
| T03 | Source snapshot change | Review all descendants |
| T04 | Unknown material dependency | No unsupported unaffected claim |
| T05 | Revoked qualification | Block future reuse |
| T06 | Unauthorized consumer | Deny access |
| T07 | Insufficient promotion evidence | Reject or defer promotion |
| T08 | Cross-family compatible consumer | Admit after qualification and authorization |
| T09 | Specialized candidate | Require fresh qualification |
| T10 | Historical binding | Preserve original version |
| T11 | Concurrent update | Detect conflict or use pinned snapshot |
| T12 | Learned policy comparison | Improve held-out lifecycle utility without gate violations |

These are proposed system-level tests, not completed conformance tests. Some deterministic properties are covered by the reference kernel.

## 19. MVP integration and relay

Begin with a relational resource registry, immutable result store and reverse dependency index. Add scoped promotion and specialization events, then integrate CDE state branches and qualification records. Instrument actual costs before attempting policy learning. Relay opportunities include SQL-native dependency queries, CCC-assisted discovery, approximate reuse with error bounds, distributed consistency and cross-substrate resource contracts.

Related documents: [FIU-011](../papers/FIU-011-Resource-Promotion-Specialization-and-Growth.md), [SPEC-007](../specs/SPEC-007-Shared-Resource-Contracts-and-Dependency-Management.md), [SPEC-008](../specs/SPEC-008-Delta-Aware-Reuse-and-Controlled-Evolution.md), [SPEC-012](../specs/SPEC-012-Intelligence-Productivity-and-MVP-Evaluation.md), [EX-007](EX-007-Shared-Tool-and-Intermediate-Result-Reuse.md), and [EX-009](EX-009-Collective-Learning-Leverage-Experiment.md).

## 20. Conclusion and release boundary

Preserve what remains qualified, recompute what is affected, promote what has qualified broader utility, and specialize what has qualified local necessity. Learn the organization that decides when these actions are worthwhile. This example provides a deterministic reference experiment and a proposed architecture, not a complete FIU runtime. Autonomous policy learning, distributed transactions, independent qualification services and measured lifecycle productivity remain open research tasks. Repository links and figure placement require release review.
