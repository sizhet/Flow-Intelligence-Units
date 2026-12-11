# EX-003 — Market Informetrics Method Generation FIU

**Research program:** Flow Intelligence Units (FIU)  
**Release:** v0.1.0  
**Status:** Proposed bottom-up laboratory; synthetic data only  
**Dependencies:** FIU-005, FIU-006, FIU-008, SPEC-004, SPEC-007–010, SPEC-012

## Abstract

This example integrates Market Informetrics and Structural Intelligence (MI-SESI), market curve normalization, CCC Encoding, and controlled method learning proliferation into a small Flow Intelligence Unit laboratory. A Mother Method Generation FIU (MG-FIU) proposes application methods for distinct market observation tasks. Child Application Method FIUs (AM-FIUs) encode and localize observations, evaluate candidate patterns, and return evidence and residuals. A controlled experiment distinguishes a local method defect from a shared generation-policy defect. The laboratory deliberately uses synthetic curves rather than historical returns. Its purpose is to expose the organization of intelligence production, not to demonstrate profitable trading or predictive validity.

![Comparative analysis of four flow structures](../figures/Fig-002-Comparative-Analysis-of-Four-Flow-Structures.png)

*Figure 2. Market informetrics is one of four flow structures motivating FIU. The common organization does not eliminate domain-specific semantics.*

## 1. Research question

Can a reusable generation capability produce appropriately scoped market observation methods, and can evidence from multiple children improve that capability at lower lifecycle cost than independent repair? The answer is an empirical question. A conventional feature pipeline, nearest-neighbor classifier, or fixed normalization rule may be more economical for stable tasks.

The example separates the production of a method from the production of an observation result. It also separates descriptive pattern similarity, predictive evidence, and permission to take an external action. None implies the next.

## 2. Laboratory scope

Use short synthetic price-like trajectories with integer observation times. Two task families are defined:

| Family | Required invariance | Required retained information |
|---|---|---|
| Shape | Positive affine changes of the value axis | Relative curve shape |
| Magnitude | Positive multiplicative changes of the value axis | Relative return magnitude |

Both families use a fixed, equally spaced observation grid in the executable kernel. The laboratory assumes positive finite values and at least two observations. Irregular sampling, missing observations, corporate actions, execution costs, and market impact are outside the kernel and must be handled before any real-data extension.

## 3. Three levels of flow intelligence

| Level | Example |
|---|---|
| Step / Transition | Frame, normalize, encode, retrieve, evaluate, archive |
| Per-Node | Choose normalization, select candidate granularity, branch on residual, abstain |
| Whole-Flow | Preserve task semantics, temporal boundaries, evidence integrity, and budget |

A successful normalization step does not establish whole-flow correctness. A whole-flow evaluator must check whether the representation preserves the information needed by the declared task.

## 4. Dual-level method intelligence

The MG-FIU accepts a task-family contract and proposes a versioned method artifact. The AM-FIU binds a qualified artifact to a concrete observation and returns descriptive results. A GM-FIU, as a subtype of AM-FIU, may dynamically generate alternative candidate windows or localization paths during application. The deterministic encoders below are generated methods, not themselves generative methods.

```mermaid
flowchart TD
  F[Task family framing] --> G[Mother MG-FIU]
  G --> A[Candidate method artifact]
  A --> Q[Independent qualification]
  Q -->|qualified and authorized| C[Child AM-FIU]
  C --> E[Encode and localize]
  E --> V[Evaluate and archive]
  V --> R[Residual localization]
  R --> D[Controlled Delta experiment]
  D --> G
  Q -->|rejected or inconclusive| R
```

The return edge represents feedback, not automatic modification. Historical generation records remain immutable.

## 5. X/Y normalization as independent method objects

For observation times t_i and values y_i, candidate X-axis methods include elapsed time, normalized phase, and event-aligned coordinates. Candidate Y-axis methods include min-max scaling, base-relative return, and training-window standardized values. X and Y choices have independent contracts and may interact. Normalized phase can erase duration information; min-max scaling can erase amplitude information. Neither loss is universally acceptable.

For this kernel X is the identity on the common grid. Y methods are:

- Shape: (y_i - min(y)) / (max(y) - min(y)); constant curves map to zero.
- Magnitude: y_i / y_0 - 1.

Window-local normalization is allowed only after the observation window has closed. It must not be used to simulate decisions made earlier inside that window. A population-fitted transformation must use training data only and preserve its fitted version.

## 6. CCC Encoding and two-phase localization

A CCC representation may retain curve coordinates, normalization identity, observation window, event references, task perspective, and provenance. The kernel uses a vector as a simplified metric representation, not a complete CCC implementation.

Phase 1 retrieves candidates by Euclidean distance within a compatible representation. Phase 2 checks structural and task-specific conditions, including the required invariances, time grid, missing-data policy, and counterexamples. A distance score is not a qualification decision. Differential trees may organize multi-granularity candidate families in later implementations; exhaustive retrieval is sufficient for this laboratory.

## 7. Synthetic observations and expected distinctions

| ID | Curve | Interpretation |
|---|---|---|
| A | 100, 110, 120 | Reference rising curve |
| B | 100, 105, 110 | Same normalized shape, lower return magnitude |
| C | 200, 220, 240 | Multiplicatively scaled A |
| D | 100, 120, 110 | Different shape |
| E | 100, 100, 100 | Constant observation |

Under the shape perspective A, B, and C coincide. Under the magnitude perspective A and C coincide but B differs. This is an intentional representational collision under one perspective and an unacceptable loss under another. It is not evidence of a market regime or a trading signal.

## 8. Executable reference kernel

Save the following block as `market_fiu_lab.py` and run with Python 3. No third-party packages are required. The policy revision is manually specified to isolate the effect of a generation-policy Delta; it is not autonomous learning.

```python
import math

CURVES = {
    'A': (100, 110, 120), 'B': (100, 105, 110),
    'C': (200, 220, 240), 'D': (100, 120, 110),
    'E': (100, 100, 100),
}


def encode(values, method):
    if len(values) < 2 or any(not math.isfinite(v) or v <= 0 for v in values):
        raise ValueError('unsupported observation')
    if method == 'shape-v1':
        lo, hi = min(values), max(values)
        return tuple((v-lo)/(hi-lo) if hi != lo else 0.0 for v in values)
    if method == 'return-v1':
        return tuple(v/values[0]-1 for v in values)
    raise ValueError('unknown method')


def distance(a, b):
    if len(a) != len(b):
        raise ValueError('incompatible grids')
    return math.dist(a, b)


def propose(family, mother):
    if family not in ('shape', 'magnitude'):
        return None
    if mother == 'G1':
        return 'shape-v1'
    if mother == 'G2':
        return {'shape': 'shape-v1', 'magnitude': 'return-v1'}[family]
    raise ValueError('unknown generator')


def evaluate(family, method, curves):
    a, b, c, d = (encode(curves[k], method) for k in 'ABCD')
    checks = {'scale_invariance': distance(a, c) < 1e-9,
              'shape_discrimination': distance(a, d) > 1e-9}
    checks['family_semantics'] = (distance(a, b) < 1e-9 if family == 'shape'
                                  else distance(a, b) > 1e-9)
    return checks


if __name__ == '__main__':
    for mother in ('G1', 'G2'):
        for family in ('shape', 'magnitude'):
            method = propose(family, mother)
            checks = evaluate(family, method, CURVES)
            passed = all(checks.values())
            print(mother, family, method, passed, checks)
            assert passed == (mother == 'G2' or family == 'shape')
    assert encode(CURVES['E'], 'shape-v1') == (0.0,)*3
    assert propose('unknown', 'G2') is None
    # Separate synthetic fixture: not used in the first evaluation.
    held_out = {'A': (50, 60, 70), 'B': (50, 55, 60),
                'C': (150, 180, 210), 'D': (50, 70, 60)}
    for family in ('shape', 'magnitude'):
        assert all(evaluate(family, propose(family, 'G2'), held_out).values())
    print('Kernel assertions passed')
```

The fixture evaluator is intentionally separate from the proposal function, but it is not an independently governed production evaluator. The held-out fixture is a second illustrative case, not a statistical generalization study.

## 9. Method artifact and generation event

```yaml
artifact_id: market-magnitude-encoder
version: 1
utn: market.encoding.relative-return
status: candidate
flow_schema_ref: market-encoding-flow@1
generation_event_ref: generation-G2-magnitude-001
target_contract_ref: magnitude-observation@1
implementation_ref: return-v1
applicability:
  grid: equal-spacing
  values: positive-finite
  window: completed
qualification_refs: []
```

The generation event records G2, its version, the task contract, resource versions, and the produced artifact. G1 to G2 is a differential lineage; G2 to the new artifact is a generational lineage. Selecting an existing implementation is recorded as assembly or binding, not falsely described as invention of a new algorithm.

## 10. Two-Ways CCC qualification

Forward conditions include required invariance, input compatibility, and retained task information. Reverse conditions include prohibited information loss, future-data leakage, incompatible time grids, and unsupported input domains. Unknown conditions remain unknown. For example, the absence of an observed leak in a synthetic fixture does not establish the absence of leakage in a historical data pipeline.

The kernel checks only three declared semantic properties. It cannot qualify predictive accuracy, robustness under distribution shift, or trading performance. Those require separate contracts and evidence.

## 11. Residual records and competing explanations

```yaml
residual_id: residual-magnitude-collision-001
subject_ref: magnitude-child-G1@1
observation_refs: [curve-A, curve-B]
expected: distinct-relative-magnitude
observed: identical-encoded-vector
category: representation-information-loss
candidate_causes:
  - child-normalization-binding
  - mother-family-selection-policy
  - incorrect-task-framing
  - evaluator-defect
status: open
```

A collision is a residual only relative to a task that requires the lost information. Multiple collisions do not independently establish a mother defect if they share the same input fixture or evaluator. Preserve successful shape children as counterevidence against a universal replacement policy.

## 12. Controlled Delta experiments

| Branch | Change | Diagnostic purpose |
|---|---|---|
| B0 | G1 unchanged | Control |
| B1 | Repair one magnitude child | Local repair |
| B2 | G2 family-aware selection | Shared generation-policy repair |
| B3 | Replace evaluator with independent semantic oracle | Test evaluator explanation |

Keep observation snapshots, task contracts, and budgets fixed within each comparison. B2 must preserve the shape family. B3 is a proposed experiment, not implemented by the kernel. Evaluate additional unseen task families and negative controls before claiming transferable generation capability. A failed branch remains useful evidence; no change is an admissible outcome.

## 13. Shared resources and Delta-aware reuse

The resource plane stores observation snapshots, grid descriptors, normalization implementations, encoded vectors, and evidence. A cache key must include the observation digest, grid version, encoder version, parameters, and relevant fit-window identity. Task-specific qualification is separate from numerical cache compatibility.

A change to a distance threshold can reuse encoded vectors if their dependencies remain valid. A change from min-max to relative-return encoding invalidates affected vectors and dependent distance results, but not the original observations. A mother policy revision does not automatically invalidate all previously qualified children. Actual dependency records determine the impact scope.

## 14. Three-plane organization

| Plane | Laboratory objects |
|---|---|
| Composition | Framing, encoding, retrieval, evaluation and archive calls |
| Generation | G1/G2, child artifacts, generation events and feedback |
| Resource | Curves, grids, encoder implementations, cached vectors, evidence |

These are logical views of linked versioned records. A relational implementation may use one database. Differential lineage crosses the planes; it is not a fourth mandatory plane.

## 15. Controlled proliferation and market intervention

A generator may propose combinations of X/Y normalization, event alignment, distance metric, and localization granularity. Do not exhaustively proliferate combinations without a task requirement. Deduplicate equivalent candidates, bound search cost, and prioritize residual-driven alternatives. Stop on exhausted budget or sufficient qualified evidence.

In real markets, participants can alter the process being observed. Apparent pattern failure may arise from changing conditions, intervention, data artifacts, or ordinary uncertainty. A candidate intervention explanation is not causal evidence. Branching a method requires evidence distinguishing competing explanations; do not infer actor identity or intent from a curve alone.

## 16. Comparative evaluation

Compare A: direct LLM method proposal; B: conventional feature pipeline or agent; C: reusable IU/FIU; D: growing mother-child architecture. Use the same information, task distribution, acceptance criteria, tool permissions, and comparable budgets. Include a strong deterministic baseline using family-aware rules. Measure qualification rate, representation residuals, false matches, abstentions, total cost, and maintenance burden.

For real-data follow-up, use chronological train/validation/test splits, point-in-time data, and an untouched final test. Account for repeated search and selection bias. Any trading evaluation must separately account for execution assumptions, fees, slippage, and risk. This example does not perform that evaluation.

## 17. Illustrative productivity model

Assume 30 comparable tasks, independent cost 20 units each, shared generator setup 120 units, and marginal child application, validation and maintenance cost 10 units. Independent cost is 600; generational cost is 420. At equal qualified utility, illustrative cost savings are 30% and productivity improvement is 42.86%. Break-even is 12 tasks; strictly positive savings begin above 12. These are assumed accounting values, not measurements. Include failed proposals, governance, and additional requalification in an actual ledger.

## 18. Proposed validation matrix

| Test | Expected result | Status |
|---|---|---|
| T01 G1 shape | Pass fixture checks | Kernel assertion |
| T02 G1 magnitude | Detect collision | Kernel assertion |
| T03 G2 shape | Preserve shape | Kernel assertion |
| T04 G2 magnitude | Preserve magnitude | Kernel assertion |
| T05 Constant curve | Defined zero shape | Kernel assertion |
| T06 Unknown family | Abstain | Kernel assertion |
| T07 Second fixture | Both G2 families pass | Kernel assertions |
| T08 Incompatible grids | Reject binding | Proposed |
| T09 Future information | Reject leakage | Proposed |
| T10 Shared cache | Invalidate only affected results | Proposed |
| T11 Competing causes | Distinguish evaluator and generator | Proposed |
| T12 Comparative productivity | Report full cost and utility | Proposed |

Kernel assertions establish only the stated deterministic properties. They are not full FIU conformance tests.

## 19. Bottom-up implementation and relay

Start with the deterministic kernel, then add a SQLite artifact registry, immutable observation snapshots, an evidence ledger, and dependency-aware cache. Next add isolated Delta branches and an independently authored evaluator. Only then introduce LLM proposal generation and more complex CCC or differential-tree localization. Record all failed candidates and abstentions. The first relay should investigate whether task-family discovery can be learned rather than manually specified, and whether the additional learning cost is justified by transfer to new tasks.

## 20. Conclusion and navigation

Generate market observation methods as scoped assets, preserve the information required by each perspective, and learn the generator only when comparative evidence supports a shared improvement. Market pattern similarity is not market predictability; qualification of a representation is not authorization to trade.

Related documents:

- [Dual-Level Method Intelligence](../papers/FIU-005-Dual-Level-Method-Intelligence.md)
- [Generational Residual Localization](../papers/FIU-008-Generational-Residual-Localization-and-Method-Learning.md)
- [Method Generation Interfaces](../specs/SPEC-004-Method-Generation-and-Application-Interfaces.md)
- [Delta-Aware Reuse](../specs/SPEC-008-Delta-Aware-Reuse-and-Controlled-Evolution.md)
- [Qualification Interfaces](../specs/SPEC-009-Qualification-Evidence-and-Residual-Interfaces.md)
- [MVP Evaluation](../specs/SPEC-012-Intelligence-Productivity-and-MVP-Evaluation.md)
- [MI-SESI research repository](https://github.com/sizhet/Market-Informetrics-and-Structural-Intelligence)
- [Next example: Trajectory Channel Intelligence FIU](EX-004-Trajectory-Channel-Intelligence-FIU.md)

**Release note:** v0.1.0 laboratory design. No empirical market performance, autonomous learning, or production deployment is claimed. Repository links and full interface conformance remain subject to release review.
