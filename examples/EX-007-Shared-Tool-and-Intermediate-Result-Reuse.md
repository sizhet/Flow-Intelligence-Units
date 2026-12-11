# EX-007 — Shared Tool and Intermediate Result Reuse

**Research program:** Flow Intelligence Units (FIU)  
**Release:** v0.1.0  
**Status:** Executable synthetic example and proposed system-level validation  
**Dependencies:** FIU-009–012; SPEC-006–009, SPEC-012; EX-005–006

## Abstract

This example investigates Resource Leverage in an intelligence production system. A collection of application FIUs uses a common numerical preprocessing tool and, where qualified, shares its intermediate results. The experiment distinguishes tool reuse from result reuse, generational kinship from compatibility, and resource registration from actual consumption. A small deterministic Python kernel demonstrates exact reuse across related and unrelated method families, selective recomputation under changed requirements, and rejection of incompatible or unauthorized bindings. The purpose is not to establish that caching or software libraries are new inventions. It is to examine how existing resource-sharing mechanisms can become explicit, evidence-bearing, and potentially learnable components of a growing FIU architecture.

![Shared resources and intermediate result reuse](../figures/Fig-010-Shared-Resources-and-Intermediate-Result-Reuse.png)

*Figure 10. Shared Resource Plane connecting multiple intelligence units through qualified resource contracts and actual dependency records.*

## 1. Research question

Can a family of intelligence units reduce duplicated construction and execution without weakening its application contracts? Can the same infrastructure support reuse across unrelated families? The hypothesis is conditional: sharing is beneficial only when avoided work exceeds discovery, qualification, storage, coordination, maintenance, and governance costs. H05 concerns resource leverage; H06 concerns selective recomputation; H10 concerns learning the production organization itself.

## 2. Experimental task family

Use synthetic positive price observations `(100, 110, 120)` at three aligned sampling positions. The task is retrospective feature computation, not forecasting or trading. Three application methods consume a base-relative return vector:

| Consumer | Family | Application |
|---|---|---|
| A | Market observation | Terminal return |
| B | Market observation | Threshold exceedance count |
| C | Independent diagnostic family | Maximum absolute return |
| D | Market observation | Min-max shape encoding |

A and B share a generation origin. C has an independent origin. D shares the origin of A and B but requires a different numerical perspective. A shared tool supports both perspectives; a shared result is valid only for an identical qualified computation contract. All inputs are synthetic and dimensionless outputs are fractions, not percentages.

## 3. Two distinct forms of reuse

Tool reuse means invoking an existing implementation rather than constructing another implementation. Each invocation may still require fresh computation. Intermediate-result reuse means binding a previously produced immutable result to a new consumer without repeating its producer computation. The two forms may coexist but must be measured separately. A tool's identity alone cannot identify its output: input snapshot, configuration, version, numerical semantics, and relevant execution context also matter.

## 4. Three-plane organization

```mermaid
flowchart TD
  G[Mother FIU] --> A[Child A]
  G --> B[Child B]
  G --> D[Child D]
  H[Independent origin] --> C[FIU C]
  A --> R[Qualified return vector]
  B --> R
  C --> R
  D --> S[Qualified shape vector]
  R --> T[Shared normalization tool]
  S --> T
```

The generation edges belong to the Generational Plane. The application calls and coordination belong to the Composition Plane. The resource bindings and observed dependencies belong to the Resource Plane. The diagram simplifies runtime relations; a cache hit consumes a result, not a new tool invocation. These are logical projections over versioned records, not a requirement for three separate databases.

## 5. Resource identity and contract

The following illustrative contract follows SPEC-007 concepts. Production identifiers and digests must be resolved by the registry rather than copied from this example.

```yaml
resource_id: normalization-tool
utn: numerical.normalization
version: '1'
category: tool
contract_version: '1'
sharing_scope: cross-family
scope:
  input_schema: positive-finite-price-vector
  axis: y
  modes: [return, shape]
  missing_policy: reject
  output_units: dimensionless-fraction
  constant_shape_policy: zero-vector
  fit_window: supplied-observation-window
qualification_refs: [fixture-tool-check-v1]
access_policy_ref: synthetic-lab-policy
lifecycle_status: active
```

A fixture reference is not an independent production qualification. In a deployed system, qualification evidence, authority, freshness and integrity must be resolved before binding. The synthetic kernel below deliberately uses a simplified policy.

## 6. Intermediate-result identity

An exact result key includes the immutable input snapshot, tool version, normalization mode, missing-value policy, axis and alignment version. The fixture uses the actual tuple of input values rather than a digest to avoid ambiguity. A production system should use canonical serialization and collision-resistant digests, with the underlying snapshot retained under appropriate access controls. A matching key is necessary but not sufficient: authorization and current qualification must still be checked.

```yaml
resource_id: return-vector-example
version: '1'
category: intermediate-result
provenance:
  producer_execution_ref: normalize-run-1
  input_snapshot_refs: [synthetic-window-1]
  implementation_ref: normalization-tool@1
  configuration_ref: return-reject-y-alignment1
  dependency_completeness: complete-for-fixture
scope:
  normalization: return
  output_units: dimensionless-fraction
  freshness_policy: immutable-snapshot
sharing_scope: cross-family
```

## 7. Two-phase localization and qualification

Phase one discovers candidate resources by UTN, structural descriptors, scope and, in a larger system, CCC or metric indexes. Phase two checks exact compatibility, positive requirements, exclusions, authorization, evidence status and dependency validity. Similarity is useful for discovery but cannot establish substitutability. For this exact-reuse experiment, the dictionary lookup is the minimal first phase and exact contract matching plus the fixture policy is the second. Unknown or incomplete evidence must not silently become acceptance.

## 8. Executable reference kernel

Save the following block as `ex007.py` and run with Python 3.10 or later. No third-party packages are required. The registry is local and single-threaded; it is not a production security boundary.

```python
from dataclasses import dataclass
from math import isfinite, isclose

@dataclass(frozen=True)
class Key:
    values: tuple
    mode: str = 'return'
    tool_version: str = '1'
    missing_policy: str = 'reject'
    axis: str = 'y'
    alignment: str = 'grid1'

class Lab:
    def __init__(self, reuse=True):
        self.reuse = reuse
        self.cache = {}
        self.calls = 0
        self.hits = 0
        self.dependencies = []
        self.revoked = set()

    def obtain(self, consumer, key, authorized=True):
        if not authorized:
            raise PermissionError('binding denied')
        if (key.tool_version != '1' or key.missing_policy != 'reject'
                or key.axis != 'y' or key.alignment != 'grid1'
                or key.mode not in ('return', 'shape')):
            raise ValueError('unsupported contract')
        if key in self.revoked:
            raise ValueError('qualification revoked')
        v = key.values
        if not v or any(not isinstance(x, (int, float)) or
                        isinstance(x, bool) or not isfinite(x) or x <= 0
                        for x in v):
            raise ValueError('invalid observations')
        if self.reuse and key in self.cache:
            result, producer = self.cache[key]
            self.hits += 1
            hit = True
        else:
            if key.mode == 'return':
                result = tuple(x / v[0] - 1 for x in v)
            else:
                lo, hi = min(v), max(v)
                result = tuple((x-lo)/(hi-lo) if hi != lo else 0.0
                               for x in v)
            if not all(isfinite(x) for x in result):
                raise ValueError('nonfinite result')
            self.calls += 1
            producer = f'normalize-run-{self.calls}'
            hit = False
            if self.reuse:
                self.cache[key] = (result, producer)
        # This fixture consumes the returned vector immediately.
        self.dependencies.append((consumer, key, producer, hit))
        return result

def apply(lab, consumer, key, threshold=0.05):
    v = lab.obtain(consumer, key)
    if consumer == 'A':
        return v[-1]
    if consumer == 'B':
        return sum(x > threshold for x in v)
    if consumer == 'C':
        return max(abs(x) for x in v)
    if consumer == 'D':
        return v
    raise ValueError('unknown consumer')

def cohort(lab):
    k = Key((100, 110, 120))
    return [apply(lab, c, k if c != 'D' else
                  Key(k.values, mode='shape')) for c in 'ABCD']

if __name__ == '__main__':
    baseline, shared = Lab(False), Lab(True)
    a, b = cohort(baseline), cohort(shared)
    assert a == b
    assert baseline.calls == 4
    assert shared.calls == 2
    assert shared.hits == 2
    assert isclose(b[0], .2) and b[1] == 2
    assert isclose(b[2], .2) and b[3] == (0., .5, 1.)
    assert len({d[2] for d in shared.dependencies[:3]}) == 1
    assert shared.dependencies[3][2] != shared.dependencies[0][2]
    k = Key((100, 110, 120))
    assert apply(shared, 'B', k, .15) == 1
    assert shared.calls == 2 and shared.hits == 3
    assert isclose(apply(shared, 'A', Key((100, 110, 130))), .3)
    assert shared.calls == 3
    for key, allowed, error in [
        (k, False, PermissionError),
        (Key(k.values, tool_version='2'), True, ValueError),
        (Key(k.values, alignment='grid2'), True, ValueError),
        (Key((0, 1)), True, ValueError),
        (Key((100, None)), True, ValueError),
    ]:
        before = (shared.calls, shared.hits, len(shared.dependencies))
        try:
            shared.obtain('probe', key, allowed)
        except error:
            pass
        else:
            raise AssertionError('expected rejection')
        assert before == (shared.calls, shared.hits, len(shared.dependencies))
    shared.revoked.add(k)
    try:
        shared.obtain('A', k)
    except ValueError:
        pass
    else:
        raise AssertionError('revoked result accepted')
    assert shared.calls == 3 and shared.hits == 3
    print('baseline:', baseline.calls, 'shared cohort: 2 calls, 2 hits')
    print('outputs:', b)
    print('all fixture checks passed')
```

## 9. Expected cohort results

| Consumer | Output | Producer computation under sharing |
|---|---|---|
| A | 0.2 (approximately) | New return vector |
| B | 2 | Reuse A's vector |
| C | 0.2 (approximately) | Reuse A's vector across families |
| D | (0, 0.5, 1) | New shape vector |

The non-sharing baseline invokes the same tool four times. The sharing arm invokes it twice and records two hits. Thus producer invocation count decreases by 50% in this cohort; this is not a measured wall-clock speedup or lifecycle cost saving. Both arms use the same implementation and application requirements.

## 10. Actual dependency records

```yaml
dependency_id: dep-B-1
consumer_execution_ref: application-B-1
resource_ref: return-vector-example@1
binding_ref: binding-B-1
relation: USES_RESOURCE
observation_status: observed
role: feature-input
consumption_status: consumed
```

The fixture records a dependency when a vector is handed to an immediately consuming application. A real asynchronous system must distinguish a requested binding, a resolved binding, a completed read, and actual use. Failed or cancelled operations must retain appropriate evidence without inventing consumption. Generation ancestry does not substitute for this record.

## 11. Controlled Delta experiments

Changing B's threshold from 0.05 to 0.15 changes its result from two exceedances to one. The return vector remains valid because the threshold is downstream of its producer. Changing the final price to 130 changes the input snapshot and requires a new vector. Changing alignment or tool version is rejected by this fixture because no compatible implementation has been registered. A deployed system could discover and qualify another implementation rather than reject the entire task.

| Delta | Resource decision |
|---|---|
| Downstream threshold | Reuse exact vector |
| Input snapshot | Recompute |
| Normalization mode | Separate result |
| Unsupported alignment/version | Abstain or resolve another tool |
| Revoked qualification | Reject reuse |

## 12. Two-Ways CCC interpretation

Positive requirements include identical material inputs, compatible implementation and configuration, current evidence and permitted use. Exclusion conditions include changed material dependencies, revoked qualification, incompatible units, unauthorized scope and unknown required provenance. A Boolean combination of these conditions defines exact reuse eligibility. This is a small deterministic analogue of Two-Ways CCC, not an implementation of the general structural comparison framework.

## 13. Resource promotion and specialization

A's return vector begins as a local result. B demonstrates family-level utility; C demonstrates a candidate cross-family use. Promotion requires evidence of broader applicability and permission to share; a successful lookup alone does not authorize promotion. D's shape vector is a specialization for a distinct perspective. It must not overwrite the return vector or inherit its qualification without checking its own contract. EX-008 develops these transitions further.

## 14. Cost and productivity model

Let independent execution cost per consumer be p, shared producer cost be p, per-consumer lookup and qualification overhead be h, and fixed registry cost be F. For N consumers requiring K distinct compatible results, simplified costs are Np and Kp + Nh + F. Sharing is favorable when (N-K)p > Nh + F. For N=4, K=2, p=10, h=1, F=4, the illustrative costs are 40 and 28, a 30% saving and a 42.9% productivity increase at equal qualified utility. These numbers are hypothetical, not measured. Include tool development, failed candidates, security, storage, maintenance and invalidation in a full SPEC-012 ledger. Tool construction savings must not be counted again as result reuse savings.

## 15. Comparative evaluation arms

A: independently implemented tools and results. B: common library with fresh computation. C: common library with conventional exact caching. D: C plus explicit FIU contracts, observed dependencies and resource governance. E: D plus a learned resource organization policy. The kernel compares B and the exact-cache portion of C/D only. Compare D and E against strong existing cache and provenance systems, not against a deliberately weak baseline. Hold tasks, output tolerances, permissions and budgets comparable. Report hit rates, avoided work, invalid reuse, qualification overhead and lifecycle utility. Use held-out task families and changed environments for transfer tests.

## 16. Learning the resource organization

Candidate learning objects include discovery order, result materialization, promotion scope, cache admission, eviction, invalidation granularity and the decision to recompute instead of reuse. Learning should optimize a measured cost-quality frontier subject to hard compatibility and authorization gates. It must not learn to bypass those gates. A Mother FIU may generate resource-aware child methods, but unrelated consumers should remain free to use independently qualified resources. Evidence from failed reuse is itself a potential learning resource, subject to appropriate access controls.

## 17. Governance and operational limits

A cache hit must not bypass access control. Shared resources may carry sensitive data, licensing restrictions or tenant-specific state. A result derived from restricted inputs may remain restricted even after abstraction. Mutable aliases must resolve to pinned versions. Revocation and dependency changes require impact analysis; historical records must remain attributable to the original versions. External effects cannot be replayed or skipped merely because a previous output is cached. Concurrent writers, atomic publication, integrity checks and effect reconciliation are outside this single-process fixture.

## 18. Proposed system-level tests

| ID | Test | Required observation |
|---|---|---|
| T01 | Common tool | Same qualified implementation used by distinct consumers |
| T02 | Exact result reuse | Identical compatible request avoids recomputation |
| T03 | Cross-family reuse | Unrelated consumer can bind with permission |
| T04 | Perspective mismatch | Different mode cannot consume wrong vector |
| T05 | Downstream Delta | Threshold change preserves producer result |
| T06 | Input Delta | Changed snapshot triggers recomputation |
| T07 | Version mismatch | No silent substitution |
| T08 | Authorization | Denied consumer cannot obtain cached data |
| T09 | Revocation | Invalid qualification blocks new reuse |
| T10 | Actual dependencies | Requested and consumed bindings distinguished |
| T11 | Concurrent publication | No partial or inconsistent shared result |
| T12 | Lifecycle comparison | Qualified utility and full cost measured against strong baselines |

These are proposed system-level tests, not claims of completed conformance. The local fixture covers selected deterministic properties only.

## 19. Evidence status and relay opportunities

The reference kernel is deliberately limited to immutable numerical vectors, exact matching, a fixed policy, and synthetic observations. It does not implement a distributed registry, general CCC indexing, independent qualification service, learned admission policy or real market evaluation. The principal open question is whether explicit resource organization and its learning improve lifecycle productivity beyond mature conventional mechanisms. Negative results should be retained. A useful next relay is to introduce multiple versions, actual reverse dependency indexes and controlled resource promotion under a fixed evaluation protocol.

## 20. Conclusion and navigation

> Share tools as qualified capabilities; share intermediate results only when their contracts and dependencies remain valid; learn the resource organization when comparative evidence justifies improvement.

Resource Leverage complements Generation, Learning and Composition Leverage. It is not contingent on common ancestry, and its benefit must be evaluated independently and in combination with the other mechanisms.

- Previous: [EX-006 — Generational Residual and Mother Method Repair](EX-006-Generational-Residual-and-Mother-Method-Repair.md)
- Next: [EX-008 — Delta-Aware Recomputation and Resource Promotion](EX-008-Delta-Aware-Recomputation-and-Resource-Promotion.md)
- Theory: [FIU-010 — Shared Resources and Intermediate Result Reuse](../papers/FIU-010-Shared-Resources-and-Intermediate-Result-Reuse.md)
- Contract: [SPEC-007 — Shared Resource Contracts and Dependency Management](../specs/SPEC-007-Shared-Resource-Contracts-and-Dependency-Management.md)
- Evaluation: [SPEC-012 — Intelligence Productivity and MVP Evaluation](../specs/SPEC-012-Intelligence-Productivity-and-MVP-Evaluation.md)

**Release note:** v0.1.0 is a specification-first research example. Repository links and figure assets require release-level integration checks. No market performance or production scalability is claimed.
