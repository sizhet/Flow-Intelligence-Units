# EX-004 — Trajectory Channel Intelligence FIU

**Research program:** Flow Intelligence Units (FIU)  
**Release:** v0.1.0  
**Status:** Synthetic laboratory example; proposed architecture and testable hypotheses

## Abstract

This example integrates Trajectory Channel Intelligence (TCI) with the FIU architecture without reducing continuous geometry to a discrete calling path. Historical trajectories support cross-section construction, channel localization, selection, switching and residual-driven evolution. A small deterministic Python laboratory demonstrates why a single enclosing interval can conceal unsupported gaps, and how a Mother Method Generation FIU may produce different cross-section methods for different trajectory families. The example distinguishes geometric membership from authorization to act, and a proposed branch from a qualified channel. It provides a reproducible kernel, not a validated autonomous learning system.

![Comparative analysis of four flow structures](../figures/Fig-002-Comparative-Analysis-of-Four-Flow-Structures.png)

*Figure 2. TCI contributes continuous geometric objects and hybrid transitions to the comparative FIU architecture.*

## 1. Research question

Can a common FIU contract organize the construction, localization and evolution of trajectory channels while preserving their native geometric semantics? Can learning the method that generates channel methods improve a family of applications more economically than repairing each channel independently?

The laboratory isolates these questions from sensor noise, physical control and large-scale indexing. Its data are synthetic. No claim about real-world navigation, trading or autonomous control follows from the example.

## 2. Native objects and intelligence units

A trajectory is an ordered sequence of observations, each potentially containing a metric position, time, CCC attributes and contextual constraints. A channel is a representation of admissible or observed passage regions under a declared perspective. These two meanings must not be conflated: observed support is not proof of physical safety.

| Object | Role |
|---|---|
| Trajectory | Ordered observations |
| Cross-section | Region at a specified progress coordinate |
| Channel | Organized family of cross-sections and continuity semantics |
| IU | Callable capability, such as section membership |
| TCI-FIU | Flow organizing construction, localization and evaluation |
| Channel method artifact | Versioned algorithm and applicability contract |

A channel can be an input, output or resource of an FIU. It is not automatically an FIU itself.

## 3. Laboratory geometry

Use a planar coordinate system `(s, y)`, where `s` is a shared progress coordinate and `y` is a transverse coordinate. Three aligned sections occur at s = 0, 1, 2. The laboratory assumes monotone progress and exact alignment. General trajectories require explicit alignment, coordinate transforms, uncertainty and potentially multiple intersections with a section.

| Family | Observed transverse centers at each section |
|---|---|
| Compact | -0.2, 0.0, 0.2 |
| Split | -2.0, 2.0 |

Each observation contributes a closed interval of radius 0.3. The radius is a declared modeling parameter, not a learned confidence bound. Compact support is [-0.5, 0.5]. Split support is [-2.3, -1.7] union [1.7, 2.3]. A single enclosing interval for the split family includes the unsupported central gap.

## 4. Three levels of flow intelligence

| Level | TCI implementation |
|---|---|
| Step / transition | Align, slice, construct, query and evaluate |
| Per-node | Select representation, refine section, abstain or propose alternatives |
| Whole-flow | Maintain progress semantics, continuity, constraints, budgets and evidence |

Local membership alone does not establish that an entire trajectory is admissible. Whole-flow qualification must address continuity between sections and constraints that cannot be decided at a single point.

## 5. Hybrid flow organization

```mermaid
flowchart TD
 A[Frame trajectory task] --> B[Align and slice observations]
 B --> C[Construct candidate cross-sections]
 C --> D[Independent qualification]
 D --> E{Qualified for scope?}
 E -->|No or unknown| R[Record residual or abstain]
 E -->|Yes| F[Localize current observation]
 F --> G{Membership and transition evidence}
 G -->|Continue| H[Evaluate next observation]
 G -->|Alternative| I[Qualify switch candidate]
 G -->|Unsupported| R
 I --> H
 H --> F
 R --> J[Controlled Delta experiment]
 J --> C
```

Discrete decisions call continuous-valued geometric computations. In this MVP the sections are sampled and no interpolation is authorized. A query at an unsampled progress coordinate returns unknown. A future implementation may interpolate only with a qualified interpolation contract and bounded error.

## 6. Candidate cross-section methods

- **Centroid–Radius:** compact summary using a center and enclosing radius; useful where the induced folding is acceptable.
- **Observed Passage Union:** union of local support regions; retains disconnected components.
- **Convex or Non-Convex Geometry:** richer representations for higher-dimensional cross-sections; deferred in this kernel.

The enclosing interval below is a one-dimensional convex envelope, also representable by midpoint and radius. It is not a general multidimensional centroid-radius algorithm. The union preserves gaps but may fragment support under sparse sampling. Neither representation is universally superior.

## 7. Localization and Two-Ways CCC

Phase 1 retrieves candidate channels using coarse bounds, progress ranges and context. Phase 2 evaluates exact section membership, representation scope, provenance and exclusion conditions. A coarse match is not qualification.

For a declared observed-support task, positive evidence is membership in the union of observed neighborhoods. Reverse evidence includes unsupported gaps, invalid coordinates, incompatible context and missing section coverage. Unknown is preserved rather than treated as either positive or negative evidence.

The geometric distance to the nearest supported interval is a useful residual magnitude, but it does not by itself establish the cause of a residual or the appropriate action.

## 8. Mother and Child FIUs

Mother G1 proposes an enclosing interval for every known family. Mother G2 proposes the same representation for compact support and an observed passage union for disconnected support. G2 is a manually specified controlled change, not a learned model.

The task contract requires preservation of observed support and exclusion of unsupported gaps. Each generated Child method has its own version, dependencies and qualification scope. G2 may retain the existing compact Child rather than regenerate it. An unknown family must cause abstention or a separately authorized exploration process.

A generator that selects an existing algorithm still produces a method artifact through binding and configuration. It does not thereby invent a new geometric algorithm.

## 9. Executable reference kernel

Save the following block as `tci_lab.py` and run with Python 3. No external dependencies are required. The assertions are fixture checks, not an independent qualification campaign.

```python
from math import isfinite, isclose

RADIUS = 0.3


def union_sections(centers, radius=RADIUS):
    if not centers or not isfinite(radius) or radius < 0:
        raise ValueError('invalid support')
    if not all(isfinite(c) for c in centers):
        raise ValueError('non-finite center')
    out = []
    for c in sorted(centers):
        lo, hi = c - radius, c + radius
        if out and lo <= out[-1][1]:
            out[-1] = (out[-1][0], max(hi, out[-1][1]))
        else:
            out.append((lo, hi))
    return tuple(out)


def envelope(centers, radius=RADIUS):
    regions = union_sections(centers, radius)
    return ((regions[0][0], regions[-1][1]),)


def member(regions, y):
    if not isfinite(y):
        return None
    return any(lo <= y <= hi for lo, hi in regions)


def distance(regions, y):
    if not regions or not isfinite(y):
        return None
    return min(max(lo - y, 0.0, y - hi) for lo, hi in regions)


def propose(version, family):
    if family not in ('compact', 'split'):
        return None
    if version == 'G1':
        return envelope
    if version == 'G2':
        return envelope if family == 'compact' else union_sections
    raise ValueError('unknown generator version')


def build(version, family, sections):
    method = propose(version, family)
    if method is None:
        return None
    return {s: method(centers) for s, centers in sections.items()}


def locate(channel, s, y):
    if channel is None or s not in channel:
        return None
    return member(channel[s], y)


def switch_decision(current, alternative, transition_ok):
    # Membership is necessary but not sufficient for switching.
    if current is True:
        return 'retain'
    if current is False and alternative is True and transition_ok is True:
        return 'switch_candidate'
    return 'abstain'


def main():
    compact = {s: [-0.2, 0.0, 0.2] for s in range(3)}
    split = {s: [-2.0, 2.0] for s in range(3)}
    c1 = build('G1', 'compact', compact)
    c2 = build('G2', 'compact', compact)
    s1 = build('G1', 'split', split)
    s2 = build('G2', 'split', split)
    assert c1 == c2
    assert locate(c2, 1, 0.0) is True
    assert locate(s1, 1, 0.0) is True  # expected folding defect
    assert locate(s2, 1, 0.0) is False
    assert locate(s2, 1, -2.0) is True
    assert locate(s2, 1, 2.0) is True
    assert isclose(distance(s2[1], 0.0), 1.7)
    assert locate(s2, 1.5, 2.0) is None
    assert locate(s2, 1, float('nan')) is None
    assert build('G2', 'unknown', split) is None
    assert switch_decision(False, True, False) == 'abstain'
    assert switch_decision(False, True, True) == 'switch_candidate'
    # A second synthetic fixture with different centers.
    held_out = build('G2', 'split', {0: [-3.0, 1.0]})
    assert locate(held_out, 0, -1.0) is False
    assert locate(held_out, 0, 1.0) is True
    print('14 fixture assertions passed')


if __name__ == '__main__':
    main()
```

## 10. Expected evidence and interpretation

| Query at s=1 | G1 split | G2 split | Interpretation |
|---|---|---|---|
| y=-2 | True | True | Observed support retained |
| y=0 | True | False | Unsupported gap excluded by G2 |
| y=2 | True | True | Observed support retained |
| s=1.5, y=2 | Unknown | Unknown | No interpolation contract |

The central gap has a distance of 1.7 from observed support. This is a geometric residual under the chosen representation. It is not evidence that the gap is physically impassable. The second fixture checks a specified transfer property but is not a statistically independent held-out evaluation.

## 11. Channel switching and branching

A switch candidate requires a qualified alternative channel, compatible progress coordinates, transition feasibility and appropriate authorization. The kernel only demonstrates the logical distinction between membership and transition feasibility. It does not compute a connecting trajectory.

A persistent unsupported observation may motivate a new branch proposal. Before creating an active channel, examine sensor errors, alignment errors, sparse sampling, changed context and alternative existing channels. Collect evidence for the new branch and independently qualify its representation and transition rules. Do not automatically extend an existing channel to absorb every residual.

## 12. Example contracts

```yaml
channel_method:
  artifact_id: tci.split.union
  version: 1
  generation_event_ref: gen.G2.split.001
  target_contract_ref: tci.observed-support.v1
  applicability:
    coordinate_system: aligned-planar-progress
    section_semantics: sampled-only
    family: split
    radius: 0.3
  dependency_refs: [synthetic-split-v1, union-kernel-v1]
  qualification_refs: []
  lifecycle_status: candidate
```

```yaml
residual:
  residual_id: gap-folding-001
  subject_ref: tci.split.envelope.v1
  observation_ref: synthetic-query-s1-y0
  perspective: observed-support
  expected_membership: false
  observed_membership: true
  candidate_causes:
    - representation-folding
    - incorrect-task-framing
    - evaluator-error
  localization_status: candidate
```

These illustrative records are not canonical machine-readable schemas. A production adapter must map them to the contracts in SPEC-004, SPEC-005 and SPEC-009.

## 13. Controlled Delta experiments

| Branch | Change | Purpose |
|---|---|---|
| B0 | Keep G1 | Baseline |
| B1 | Replace one split Child representation | Local repair |
| B2 | Change generator policy to G2 | Generational repair |
| B3 | Replace evaluator with independent reference | Diagnose evaluator bias |

Freeze observations, radius, task semantics and evaluation cases for B0–B2. B3 changes only the evaluator. Compare all branches on new families and boundary cases. The independent evaluator should use direct distance to original observations rather than calling the candidate union implementation. If the task actually requires an enclosing safety envelope, excluding the gap may be inappropriate; reframe rather than silently change the objective.

## 14. Delta-aware reuse

Changing a membership threshold can retain aligned observations and section geometry when their contracts remain valid. Changing radius invalidates affected support regions. Changing alignment invalidates downstream slices and geometry. Changing the Mother policy does not automatically invalidate existing Child artifacts. Record actual dependencies and requalify affected assets. Unknown dependencies require investigation or conservative recomputation.

## 15. Three-plane organization

The Composition Plane records alignment, slicing, construction, localization and evaluation calls. The Generational Plane records G1 and G2, generated Child artifacts, differential lineage and feedback. The Resource Plane records trajectories, coordinate transforms, section indexes, geometric kernels and evidence. These are logical views connected by versioned identities, not necessarily separate databases.

Variable-size block indexing and differential trees can accelerate candidate retrieval in a larger system. This example uses direct dictionary lookup and linear interval membership; it does not implement either advanced index.

## 16. Learning targets and granularity relay

A residual may be localized to a point, section, connected component, channel, channel family, construction method or generator policy. Select the coarsest sufficient granularity for diagnosis, then refine when evidence requires it. Repeated gap-folding failures may justify a family-level generator change, but common alignment or evaluator errors remain competing explanations.

The choice of representation, localization granularity, switching policy and experiment design can themselves become method-learning targets. Such learning must be evaluated against unchanged task semantics and independent evidence.

## 17. Comparative efficiency model

For an illustrative 30-task family, independent construction and qualification cost 20 units per task, totaling 600. A reusable generator costs 120 units to establish and 10 units per task including adaptation, qualification and maintenance, totaling 420. Under equal qualified utility, savings are 30% and productivity improvement is approximately 42.9%. Break-even is 12 tasks. These are assumed numbers, not measurements.

A serious comparison includes direct geometric algorithms, fixed representation policies, adaptive selection and generational learning. Charge failed proposals, indexing, verification and migration. Measure gap false positives, support false negatives, abstention, latency, memory and lifecycle cost. A direct union algorithm may outperform the entire adaptive architecture for a stable task family.

## 18. Proposed conformance and evaluation tests

| ID | Test | Status |
|---|---|---|
| T01 | Compact support retained across generator versions | Kernel fixture |
| T02 | Envelope gap folding detected | Kernel fixture |
| T03 | Union excludes unsupported gap | Kernel fixture |
| T04 | Both observed components retained | Kernel fixture |
| T05 | Distance residual computed correctly | Kernel fixture |
| T06 | Unsampled progress abstains | Kernel fixture |
| T07 | Invalid numeric observation abstains | Kernel fixture |
| T08 | Unknown family abstains | Kernel fixture |
| T09 | Membership alone cannot authorize switching | Kernel fixture |
| T10 | Changed centers preserve intended support semantics | Kernel fixture |
| T11 | Actual dependency invalidation and reuse | Proposed |
| T12 | Independent generational transfer and cost comparison | Proposed |

The kernel checks are deterministic and limited. Additional tests should cover boundary precision, empty data, overlapping intervals, irregular progress, coordinate mismatch, correlated errors and independent evaluator implementation. T11 and T12 require additional infrastructure.

## 19. MVP and research boundaries

M1 implements the sampled section contract and basic calling flow. M2 introduces versioned generation events and Child artifacts. M3 adds dependency-aware geometry reuse. M4 compares local repair with generator repair using held-out trajectory families. M5 may introduce LLM-assisted proposals without granting the model authority to validate its own output. M6 measures collective productivity across multiple contributors.

Continuous interpolation, non-convex multidimensional geometry, real sensor uncertainty, physical feasibility, dynamic switching, autonomous method learning and production deployment remain open. No result here establishes general TCI superiority or safe real-world control.

## 20. Conclusion and navigation

> Preserve native geometric semantics, qualify discrete decisions against continuous evidence, and learn the channel-generation mechanism only when comparative evidence supports a shared improvement.

The example completes the initial four-domain comparative demonstration of FIU. Its central contribution is the separation of geometric objects, application flows and generation capabilities, coupled through evidence and controlled evolution.

Related papers: [FIU-002](../papers/FIU-002-Comparative-Analysis-of-Flow-Intelligence.md), [FIU-005](../papers/FIU-005-Dual-Level-Method-Intelligence.md), [FIU-008](../papers/FIU-008-Generational-Residual-Localization-and-Method-Learning.md).

Related specifications: [SPEC-002](../specs/SPEC-002-FIU-Structure-and-Flow-Semantics.md), [SPEC-004](../specs/SPEC-004-Method-Generation-and-Application-Interfaces.md), [SPEC-008](../specs/SPEC-008-Delta-Aware-Reuse-and-Controlled-Evolution.md), [SPEC-009](../specs/SPEC-009-Qualification-Evidence-and-Residual-Interfaces.md), [SPEC-012](../specs/SPEC-012-Intelligence-Productivity-and-MVP-Evaluation.md).

Next example: [EX-005 — Mother FIU and Child Method Family](EX-005-Mother-FIU-and-Child-Method-Family.md).

**Release note:** v0.1.0 introduces a synthetic sampled-section laboratory and proposed hybrid FIU integration. Repository links and formal contract consistency require release review.
