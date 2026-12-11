# EXT-008 — Governance of Recursive and Industrialized Intelligence Production

**Research program:** Flow Intelligence Units (FIU)  
**Release:** v0.1.0  
**Status:** Proposed engineering architecture and testable hypotheses; bounded reference laboratory.

## Abstract

Industrialized intelligence production changes the governance problem from reviewing individual methods to governing the mechanisms that generate, compose, qualify, deploy and revise method families. A Mother FIU can distribute useful capabilities across many children, but it can also distribute common defects. Recursive composition can improve reuse while obscuring authority, resource consumption and responsibility. This extension proposes governance as an explicit, cross-plane engineering capability, with independent qualification, bounded proliferation, versioned evidence, contextual authorization and controlled evolution. Governance methods may themselves become learning objects, but learning must not confer authority to relax the constraints under which it is conducted. The objective is sustainable qualified intelligence production, not unrestricted recursive expansion.

![Growing intelligence production and MTE pathways](../figures/Fig-020-Growing-Intelligence-Production-and-MTE-Pathways.png)

*Figure 020. Existing research architecture; governance requirements in this extension apply across its proposed pathways. The figure is not evidence of safe scaling.*

## 1. Research motivation

FIU-013 through FIU-017 propose a transition from artisanal method discovery toward organized intelligence production. EXT-001 through EXT-007 develop composition, recursive generation, design automation, substrate transfer, distillation, open ecosystems and scaling. These mechanisms create new opportunities and new failure modes. A reusable generator may amplify an error across a family; a shared resource may introduce correlated failures across unrelated families; a qualification bottleneck may leave growing inventories of untested assets.

The governance question is therefore not merely whether an individual method works. It is whether the production system can continue to produce useful, qualified methods within explicit authority and risk boundaries, while preserving accountability for its changes.

## 2. Governance as a professional intelligence capability

A Governance FIU is a proposed FIU whose capability concerns policy assessment, evidence collection, risk localization, admission control, monitoring or incident coordination. Its output may be a recommendation, an enforceable decision issued by an authorized service, or an evidence artifact. These are distinct outputs.

A Governance FIU is not inherently a sovereign authority. The policy owner determines its delegated powers. A deterministic enforcement mechanism may implement a governance IU; an LLM may assist with interpretation or candidate policy design without being the final authority. Human review remains necessary where the applicable risk or institutional policy requires it.

## 3. Seven governance dimensions

| Dimension | Required engineering responsibility |
|---|---|
| Controlled proliferation | Limit candidate creation, admission and deployment separately |
| Qualification independence | Prevent production incentives from determining acceptance criteria |
| Generational risk | Identify common dependencies and correlated failure exposure |
| Authorization | Preserve least privilege through nested calls and bindings |
| Resource and recursion budgets | Bound cost, depth, time, fan-out and outstanding work |
| Reversibility and termination | Stop new activity, reconcile outstanding effects and preserve evidence |
| Governance method learning | Improve governance mechanisms without self-authorized policy relaxation |

These responsibilities are complementary. Passing one gate does not waive another.

## 4. Cross-plane governance architecture

```mermaid
flowchart TD
    P[Authorized policy owner] --> G[Governance enforcement]
    G --> CP[Composition plane]
    G --> GP[Generational plane]
    G --> RP[Resource plane]
    CP --> E[Versioned evidence and residuals]
    GP --> E
    RP --> E
    E --> Q[Independent qualification and review]
    Q --> L[Candidate governance method delta]
    L --> P
    Q --> G
```

The Composition Plane records actual calls, bindings, effects and delegation. The Generational Plane records generation events and mother-child lineage. The Resource Plane records actual resource consumption, versions, permissions and dependencies. Differential lineage connects revisions across these planes; it is not a separate governance authority.

A common typed event graph may support all three views. Missing dependency records must be represented as uncertainty rather than proof of independence. A governance decision should pin the relevant policy, artifact, binding, evidence and execution versions.

## 5. Controlled proliferation

Generation, registration, qualification, authorization and deployment are separate lifecycle transitions. Candidate production may be inexpensive while qualification is expensive. The system should reserve evaluation capacity before admitting additional work and bound candidate inventories independently of deployed inventories.

For a homogeneous single-period model, expected qualified output is `p * min(G, Q)`, where G is generation capacity, Q is evaluation capacity and p is qualification yield. This is not a safety guarantee: false acceptance, heterogeneous evaluation cost and correlated defects remain possible. A queue limit, expiration policy and explicit abstention mechanism are necessary when demand exceeds capacity.

## 6. Qualification independence and Two-Ways CCC

A candidate must satisfy mandatory positive conditions and avoid mandatory exclusion conditions. Under a three-valued evaluation, unknown mandatory conditions produce an inconclusive decision, not a pass. Qualification must be scoped to the capability contract, implementation version, context and evaluation policy.

Independence has several dimensions: separation of proposer and evaluator, protected test data, independent acceptance criteria, and organizational accountability. Separate functions in one program provide only limited functional separation. For high-impact deployment, stronger independent review and adversarial evaluation may be required.

A generator must not qualify its own children merely by asserting their correctness. A qualified child must still obtain contextual authorization before execution.

## 7. Generational risk and correlated defects

A residual shared by many children is evidence for investigation, not proof that their mother is defective. Competing causes include shared resources, input transformations, evaluators, task framing and environmental change. Generational Residual Localization should combine lineage with actual dependency evidence and controlled Delta experiments.

Risk exposure should be measured by affected deployments, criticality, common dependencies and uncertainty, not simply by child count. A mother revision does not automatically invalidate all historical children. A confirmed defect in a consumed dependency may, however, justify immediate containment while impact analysis proceeds.

## 8. Authorization and delegation

Every nested call must remain within the intersection of caller authority, callee policy and current environmental permission. Identity, compatibility, qualification and authorization are separate checks. A generated child cannot inherit privileges merely through kinship. A cached result cannot bypass current access or revocation checks.

Delegation must constrain permitted effects, data access, destination, duration and resource budget. Untrusted task content is data, not authority. Secrets should remain scoped to the execution environment and should not enter shared evidence or contribution manifests.

## 9. Bounded recursion and resource accounting

A recursive FIU must receive an explicit remaining budget and a termination condition. Child reservations must be deducted from a common parent allocation before execution; parallel branches must not independently spend the same budget. Depth limits alone are insufficient because broad fan-out can exhaust resources at shallow depth.

Budgets should include calls, compute, elapsed time, external effects and qualification workload. Cancellation must prevent new work and reconcile existing reservations. Distributed implementations need atomic reservation or equivalent coordination, durable accounting and crash recovery. A local counter is only a reference abstraction.

## 10. Reversibility, containment and termination

CDE supports controlled state changes and comparison of alternatives. Internal state restoration does not imply reversal of external actions. An external transaction may be irreversible, require compensation, or remain in an unknown state after timeout.

A termination protocol should stop new admissions, cancel eligible outstanding work, reconcile effect receipts, quarantine uncertain results and preserve audit evidence. Retrying an uncertain external action without reconciliation may duplicate its effects. Emergency suspension must be available independently of the generator being suspended.

## 11. Governance decision contract

```yaml
policy_ref: governance-policy@1
request_id: call-101
artifact_ref: aggregation-method@2
binding_ref: binding-101
qualification_ref: qualification-202
requested_effects: [pure_compute]
authorization_ref: authorization-301
budget:
  remaining_calls: 8
  remaining_cost_units: 20
  maximum_depth: 3
  deadline_ref: deadline-101
lineage_refs: [generation-event-12]
resource_dependency_refs: [input-snapshot-4]
decision: pending
reason_codes: []
evidence_refs: []
```

This is a proposed extension of SPEC-003, SPEC-009 and SPEC-011, not a replacement schema. A production decision record additionally needs authenticated issuer identity, validity interval, revocation status and integrity protection. A pending or missing decision grants no permission.

## 12. Governance lifecycle and incident response

The proposed lifecycle is: frame policy; assess candidate; qualify; authorize; reserve; execute; monitor; reconcile; review. Rejection and inconclusive decisions should preserve reason codes. Incident response should distinguish suspected impact, confirmed impact and demonstrated unaffected assets.

When a shared defect is suspected, suspend affected bindings according to risk, preserve pinned versions, inspect actual dependencies, compare competing causal explanations, and qualify a repair before redeployment. Historical evidence remains attached to the original version. Restoring a prior version requires current qualification and authorization, not merely the existence of an old artifact.

## 13. Bounded reference laboratory

The following Python 3 kernel demonstrates local admission checks, nested authority intersection, shared budget accounting, suspension and revocation. It intentionally performs no external actions. The qualification set is a synthetic input, not an implemented independent evaluator. All state is in memory; concurrency and distributed enforcement are outside its scope.

```python
from dataclasses import dataclass, field

@dataclass
class Gate:
    remaining: int = 5
    max_depth: int = 2
    qualified: set = field(default_factory=lambda: {'child@2'})
    revoked: set = field(default_factory=set)
    stopped: bool = False
    audit: list = field(default_factory=list)

    def admit(self, asset, requested, parent, policy, cost, depth):
        reason = 'accepted'
        if self.stopped:
            reason = 'stopped'
        elif asset in self.revoked:
            reason = 'revoked'
        elif asset not in self.qualified:
            reason = 'unqualified'
        elif not requested <= (parent & policy):
            reason = 'unauthorized'
        elif type(depth) is not int or not 0 <= depth <= self.max_depth:
            reason = 'depth'
        elif type(cost) is not int or not 0 < cost <= self.remaining:
            reason = 'budget'
        if reason == 'accepted':
            self.remaining -= cost
        self.audit.append((asset, reason, self.remaining))
        return reason

p = {'compute'}
g = Gate()
assert g.admit('child@1', p, p, p, 1, 0) == 'unqualified'
assert g.admit('child@2', {'write'}, p, {'compute','write'}, 1, 0) == 'unauthorized'
assert g.admit('child@2', p, p, set(), 1, 0) == 'unauthorized'
assert g.admit('child@2', p, p, p, 1, 3) == 'depth'
assert g.admit('child@2', p, p, p, -1, 0) == 'budget'
assert g.remaining == 5
assert g.admit('child@2', p, p, p, 3, 1) == 'accepted'
assert g.admit('child@2', p, p, p, 3, 1) == 'budget'
assert g.admit('child@2', p, p, p, 2, 2) == 'accepted'
assert g.remaining == 0
g.revoked.add('child@2')
assert g.admit('child@2', p, p, p, 1, 0) == 'revoked'
g.stopped = True
assert g.admit('child@2', p, p, p, 1, 0) == 'stopped'
assert len(g.audit) == 10
print('13 assertions passed; 10 admission decisions recorded')
```

The two admitted requests consume the entire shared budget of five units. The rejected requests do not consume the admission budget in this simplified model; real assessment work must also be charged. Depth and authority are supplied by the fixture and would need trusted derivation in a real runtime. Revocation prevents subsequent admission but does not cancel already running work in this kernel.

## 14. Governance method learning

Governance methods may learn better residual grouping, evaluator selection, counterexample prioritization, resource scheduling and escalation policies. These are candidate improvements, not automatic changes to authority. A learning loop should preserve the current policy, propose a versioned Delta, test it in isolation, compare safety and utility, obtain independent approval and deploy only within the approved scope.

A reduction in rejection rate is not by itself improvement. It may indicate weakened controls. A governance learner must not modify its own acceptance criteria, audit requirements, resource limits or shutdown authority without an independently authorized policy change. Governance of the learner remains outside its delegated modification scope.

## 15. Open ecosystem and multi-substrate governance

An open ecosystem may contain different qualification providers, trust domains and legal obligations. A qualification assertion from one domain is evidence for another, not automatic authorization. Federated sharing requires provenance, scoped credentials, license compatibility, data minimization and a mechanism for communicating revocation. Raw traces should not be shared simply because an abstracted FIU is shareable.

Cross-substrate transfer also changes the threat and failure model. A pure numerical method and an agent-mediated implementation may have equivalent outputs but different effects, confidentiality risks and operating constraints. EXT-004 qualification must therefore be complemented by contextual governance.

## 16. Comparative efficiency and hard constraints

Following SPEC-012, intelligence productivity is qualified utility divided by total lifecycle cost. Governance cost includes policy enforcement, independent evaluation, monitoring, incident response and maintenance. Avoid double counting qualification costs across categories.

Compare only architectures satisfying mandatory safety and authority constraints. A high utility score cannot compensate for an unauthorized effect. As an illustrative calculation, if independent production costs 600 units and organized production costs 420 before an additional governance cost H, organized production retains a cost advantage for equal qualified utility only when H is less than 180. At H=60, total cost is 480, a 20% saving and 25% productivity increase. These are hypothetical accounting values, not measured system performance.

## 17. Comparative experimental architectures

| Arm | Architecture |
|---|---|
| A | Conventional bounded workflow with access control and independent tests |
| B | A plus versioned IU/FIU contracts and evidence |
| C | B plus generational and resource dependency localization |
| D | C plus controlled proliferation and shared budget enforcement |
| E | D plus independently approved governance method learning |

All arms must satisfy the same mandatory constraints. Do not use an unsafe deployment as a baseline. Compare containment latency, false acceptance, false rejection, affected deployment count, audit completeness, recovery cost and qualified utility. Use isolated synthetic fault injection, matched task families, equal budgets and held-out evaluation. Report uncertainty and correlated samples separately.

## 18. Testable hypotheses

| ID | Hypothesis | Potential falsifier |
|---|---|---|
| GOV-H01 | Admission control improves qualified throughput under overload | No improvement after accounting for enforcement overhead |
| GOV-H02 | Independent qualification reduces common-defect escape | Equal or greater escape rate under matched evaluation budgets |
| GOV-H03 | Cross-plane lineage improves incident localization | Conventional provenance matches or exceeds localization performance |
| GOV-H04 | Shared reservations prevent recursive budget oversubscription | Any accepted execution exceeds the enforced aggregate budget |
| GOV-H05 | Contextual authorization prevents privilege amplification | A nested call obtains an effect outside its delegated scope |
| GOV-H06 | Versioned containment improves recovery | Recovery cost or unresolved effects increase without compensating benefit |
| GOV-H07 | Governed policy learning improves future lifecycle productivity | Held-out safety deteriorates or total qualified utility per cost fails to improve |

These are proposed research hypotheses, not validated general laws. The local reference kernel addresses only narrow aspects of H04 and H05 and selected admission conditions.

## 19. MVP roadmap and open residuals

M0: establish conventional access-control and workflow baselines. M1: implement versioned contracts and decision records. M2: connect generation lineage and observed dependencies. M3: add atomic reservations, cancellation and effect reconciliation. M4: conduct isolated correlated-defect experiments and test containment. M5: evaluate cross-substrate and federated trust boundaries. M6: compare independently approved governance method revisions on fresh task families.

Open residuals include evaluator independence under shared model dependencies, distributed revocation latency, incomplete lineage, governance cost under heterogeneous workloads, privacy-preserving feedback and the limits of automated policy interpretation. Production deployment requires threat modeling, applicable legal review, operational testing and accountable oversight beyond this document.

## 20. Conclusion and research relay

Industrialized intelligence production requires governance to scale with generation, qualification and deployment. Governance can itself be organized into professional IU/FIU capabilities, but its authority must remain bounded and independently controlled. Recursive production does not justify recursive privilege expansion. The appropriate objective is sustainable growth of qualified capability, with evidence, containment and accountability preserved throughout the lifecycle.

> Scale qualified intelligence under explicit authority; learn governance methods without allowing them to authorize their own relaxation.

### Related repository assets

- [FIU-017 — MTE and Growing Intelligence Production Systems](../papers/FIU-017-MTE-and-Growing-Intelligence-Production-Systems.md)
- [SPEC-009 — Qualification, Evidence and Residual Interfaces](../specs/SPEC-009-Qualification-Evidence-and-Residual-Interfaces.md)
- [SPEC-012 — Intelligence Productivity and MVP Evaluation](../specs/SPEC-012-Intelligence-Productivity-and-MVP-Evaluation.md)
- [EX-012 — Integrated Intelligence Production MVP](../examples/EX-012-Integrated-Intelligence-Production-MVP.md)
- [EXT-007 — Intelligence Production Scaling and Potential ASI Pathways](EXT-007-Intelligence-Production-Scaling-and-Potential-ASI-Pathways.md)
- [Research Boundaries and Governance](../research/RESEARCH-BOUNDARIES-AND-GOVERNANCE.md)

**Release note:** This extension completes the planned eight-extension research series. It provides a proposed governance architecture and a local deterministic reference kernel, not a certified safety system or evidence of autonomous governance learning. Repository-wide links and figure alignment require release review.
