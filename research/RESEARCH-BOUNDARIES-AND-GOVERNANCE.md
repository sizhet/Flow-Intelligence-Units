# Research Boundaries and Governance

**Research program:** Flow Intelligence Units (FIU)  
**Subtitle:** From Comparative Flow Structures to Industrialized, Integrated, and Growing Intelligence Production  
**Release:** v0.1.0  
**Status:** Proposed research boundaries and governance architecture; not a safety certification  
**Date:** 2026-12-10

## 1. Purpose

FIU investigates whether intelligence capabilities can be expressed, composed, generated, qualified, reused and improved as durable assets. Its long-term vision is an evolution in the mode of intelligence production. That vision creates two obligations: epistemic discipline concerning what has actually been established, and operational discipline concerning what a production system may do.

![Growing intelligence production and MTE pathways](../figures/Fig-020-Growing-Intelligence-Production-and-MTE-Pathways.png)

*Figure 20. Proposed research pathways. Neither their inclusion in the architecture nor their integration constitutes evidence of safe scaling or artificial superintelligence.*

This document is the research-level companion to EXT-008. It connects the evidence ledger, structural claims registry, hypotheses, comparative efficiency framework, open residuals and MVP roadmap to a common governance boundary. It does not replace the operational contracts in SPEC-001 through SPEC-012.

## 2. Epistemic boundaries

| Research object | Permissible conclusion at the present stage | Unsupported extrapolation |
|---|---|---|
| IU/FIU definitions | A proposed vocabulary and organization contract | All intelligence necessarily has this structure |
| Four comparative flow families | Shared structural features worth testing | A lossless universal flow representation |
| Mother–Child FIU | A candidate organization for generation and learning | Every method has an explicit mother or all children inherit qualification |
| Three-plane organization | A candidate way to organize composition, generation and resources | Three physical databases are required or sufficient |
| Reference laboratories | Bounded executable demonstrations under specified fixtures | Production readiness or universal correctness |
| Cost derivations | Conditional results under declared assumptions | Measured real-world productivity gains |
| LLM and Agent distillation | Testable behavioral transfer mechanisms | Established internal neural mechanisms or persistent learning |
| IIA, IDA and MTE | Proposed integration and design research directions | Equivalence to semiconductor production or proven cross-substrate superiority |
| ASI pathways | Conditional long-term research possibilities | An inevitable trajectory, demonstrated ASI or guaranteed safe scaling |

Retain the DEF, ARC, DER, EXP, HYP and OPN evidence classes in [Claims and Evidence](CLAIMS-AND-EVIDENCE.md). They are categories, not a confidence ladder. Evidence review state, operational qualification and authorization are separate fields. A supported research claim is not a deployment permission.

## 3. Reference experiments and comparative claims

The evidence ledger records local reruns of the twenty example and extension laboratories. Those reruns establish only the reported checks within their specified inputs and environments. They are not independent replication. Human-authored generators, injected defects, synthetic costs and simulated agents must remain identified as such.

In particular, the governance kernel in EXT-008 demonstrates bounded admission decisions under trusted fixture inputs. It does not establish secure distributed accounting, trustworthy identity, concurrent revocation, external effect recovery or adversarial robustness. A production system must validate those mechanisms independently.

H01–H10 remain testable hypotheses. Comparative claims require strong relevant alternatives, matched task contracts, comparable qualification requirements and full lifecycle costs. Report negative results, uncertainty, exclusions and failed trials. Preserve the original evidence when revising a claim. Do not silently substitute a weaker comparator or lower the qualification threshold after observing results.

## 4. LLM, Agent and substrate boundaries

An observable LLM output may support a functional hypothesis about transferable method generation. It cannot by itself establish a particular internal representation, a Mother FIU inside the model, consciousness, or a change to model parameters. Distinguish training, in-context adaptation, retrieval-assisted behavior, external method updates and persistent parameter learning.

The G0–G6 active distillation protocol should use documented model versions, task-family partitions, independent evaluation and held-out tasks. Record prompt, tool and retrieval conditions when permitted; do not require private internal reasoning as evidence. A manually authored correction is not autonomous learning.

Agent-to-FIU distillation uses authorized observable traces, contracts and outcomes. A recurring path is a candidate method, not automatically a reusable or qualified FIU. An Agent Builder is a candidate generator, not automatically a qualified MG-FIU. An adapter does not confer authority to access every tool available to its underlying agent.

Cross-substrate identity requires contextual semantic qualification. Equal outputs on a finite fixture set do not establish equivalence over all inputs, numerical precision, latency, state or external effects. MTE is a research direction for complementary substrates, not a claim that all implementations are interchangeable.

## 5. Industrialization and ASI boundaries

Industrialization here concerns repeatable, organized production of qualified intelligence capabilities. It does not imply physical manufacturing, economic inevitability or unrestricted autonomous growth. IIA and IDA borrow engineering analogies from integrated circuits and design automation; the analogies motivate research, not proofs of equivalent scaling laws.

A growing stock of methods can contain redundant, obsolete, incompatible or defective assets. Increased candidate throughput can overload qualification and maintenance. Higher measured productivity on a narrow task family does not establish general intelligence. Potential ASI pathways in EXT-007 are hypotheses about possible evolution, not a forecast or an implementation target for the initial MVP.

## 6. Co-growth of three capabilities

Production capability generates and integrates intelligence assets. Learning capability improves methods, generators and production organization. Governance capability evaluates evidence, bounds authority and manages risk. Their growth must be coordinated, rather than allowing production and learning to expand without adequate qualification and control.

```mermaid
flowchart TD
    P[Production capability] --> E[Candidate assets and execution evidence]
    E --> Q[Independent qualification and admission]
    Q --> A[Authorized application]
    A --> R[Outcomes and residuals]
    R --> L[Learning capability]
    L --> D[Candidate controlled Delta]
    D --> Q
    Q -->|approved version| P
    G[Governance capability] --> Q
    G --> A
    R --> G
    G -->|candidate policy improvement| V[Independent policy review]
    V -->|authorized policy version| G
```

Governance intelligence is not governance authority. A Governance FIU may recommend policy, collect evidence or enforce a delegated decision. The authority to adopt policy remains with the designated policy owner. A learned recommendation cannot authorize its own deployment or relax the conditions governing its evaluation.

## 7. Governance across the three planes

| Plane | Governance responsibilities | Example incident |
|---|---|---|
| Composition Plane | Call authority, nested budgets, state isolation, effects and termination | A nested agent attempts an unauthorized write |
| Generational Plane | Generator versions, family qualification, common-defect exposure and migration | A mother update introduces a defect across children |
| Resource Plane | Provenance, dependency validity, access, sharing scope and revocation | A cached result depends on a revoked or stale resource |

Differential evolution crosses all three planes. An incident may have multiple causes; lineage alone is not causal proof. Use actual execution dependencies, competing explanations and controlled Delta experiments. Preserve historical evidence and distinguish potential exposure from confirmed impact and demonstrated non-impact.

A minimal implementation may use one SQLite database with logical projections. Governance semantics do not require separate physical stores, but production-grade integrity, access control and concurrency must be qualified for the actual deployment.

## 8. Independent qualification and authority separation

Registration, compatibility, qualification, authorization and deployment are distinct decisions. A registered asset can be unqualified; a qualified asset can be unauthorized in a particular context; an authorized call can still fail. Qualification applies to an exact version and declared scope. A mother qualification does not automatically qualify children, and a child qualification does not establish the correctness of its generator.

Separate proposer, evaluator, policy owner and deployment authority as responsibilities. In a small MVP they may be implemented by a few people or deterministic services, but shared assumptions and conflicts of interest must be recorded. A separate function written by the same researcher is not institutionally independent validation. High-risk deployment requires stronger independent review appropriate to the domain.

For mandatory positive predicates P and exclusion predicates X, the Two-Ways CCC admission rule requires all mandatory P to be true and all X to be false. Unknown evidence is not equivalent to absence of a disqualifier. Return an inconclusive or denied decision where mandatory conditions cannot be established. Do not replace mandatory constraints with a weighted productivity score.

## 9. Controlled proliferation and qualification capacity

Bound candidate generation, qualification queues and deployment separately. A generator may produce candidates faster than they can be evaluated; unqualified candidates remain isolated from authorized execution. Establish explicit limits on family size, recursion depth, fan-out, outstanding work, elapsed time, resource cost and external effects. Reserve nested budgets atomically in concurrent implementations; reconcile actual consumption and unknown outcomes before retrying.

For a simplified stationary model, let G be candidates generated per interval, Q be qualification capacity per interval, and p be the fraction passing qualification. With no prior backlog and comparable candidate complexity, qualified throughput is p min(G,Q), and new unprocessed backlog is max(0,G-Q). This is an illustrative capacity model, not a general queueing law. Existing backlog, heterogeneous costs, rework and correlated failures require richer models.

Admission control should throttle or stop generation when qualification or incident-response capacity is insufficient. Track correlated exposure by generator, evaluator, resource and shared implementation, rather than assuming each child is an independent risk unit.

## 10. Authorization, resources and external effects

Use least privilege, contextual authorization, immutable version references and explicit allowed effects. A nested call may not amplify the authority delegated by its caller or the applicable policy. Treat retrieved documents, agent traces and tool outputs as untrusted data, not policy instructions. Protect credentials and sensitive records; use scoped access and minimize retained data.

Shared resource reuse requires compatibility, dependency validity, qualification, authorization, freshness and integrity. Kinship is not permission. Resource promotion to a broader scope requires separate review, including privacy, intellectual property, licensing and maintenance responsibilities. Sharing an abstracted method does not imply permission to publish raw traces or confidential inputs.

Internal state rollback does not undo an external action. For consequential effects, require explicit authorization, effect receipts, reconciliation and where possible compensation. A timeout may leave an unknown external outcome. Do not claim exactly-once execution without a qualified mechanism. Keep irreversible or high-impact actions outside the initial autonomous MVP.

## 11. Controlled governance learning

Governance methods may themselves be learning objects: evaluator selection, risk localization, admission scheduling, evidence grouping and incident triage. The following lifecycle applies to a candidate governance Delta:

1. Record the observed residual and competing explanations.
2. Propose a versioned policy or implementation change without modifying the active authority boundary.
3. Evaluate it in an isolated environment against frozen mandatory requirements, adversarial fixtures and strong baselines.
4. Review regressions, correlated exposure, cost and uncertainty independently of the proposer.
5. Obtain explicit authorization from the policy owner before deployment; pin the approved version.
6. Monitor the bounded deployment, preserve the prior version and stop or roll back when required.

A change to mandatory policy requirements is a separate governance decision, not an optimization parameter. No recursive generator or learning FIU may approve its own privilege escalation, disable independent evaluation or remove termination controls.

## 12. Candidate governance decision record

The following YAML is illustrative, not an implemented security protocol. References are placeholders and must resolve to immutable records in a real registry.

```yaml
governance_decision_id: example-decision-001
asset_ref: child-example@2
policy_ref: policy-example@1
qualification_ref: null
request_ref: request-example-001
context_ref: sandbox-context@1
requested_effects: [read_fixture]
authorized_effects: [read_fixture]
budget:
  remaining_cost_units: 5
  maximum_depth: 2
  requested_cost_units: 1
  requested_depth: 1
mandatory_checks:
  compatibility: true
  qualification: unknown
  authorization: true
  dependency_validity: true
  budget_available: true
  termination_available: true
decision: inconclusive
execution_admitted: false
reason: qualification evidence missing
evidence_refs: []
review_authority_ref: null
supersedes: null
```

A production record should additionally capture trusted timestamps, identity, actual binding, policy version, evaluator version, decision provenance, consumption, effect receipts and incident references as applicable. An audit record must be protected against unauthorized alteration while respecting retention and deletion obligations. The record alone does not enforce the policy.

## 13. Incident containment and recovery

Stop new admissions when a critical constraint is violated or required evidence becomes unavailable. Suspend affected bindings, isolate candidates and preserve authorized evidence. Locate potentially affected descendants and resource consumers using the three planes. Reconcile in-flight work and external effects; revocation of future calls does not guarantee cancellation of work already running.

Compare local repair, shared resource repair, mother revision, evaluator correction and joint interventions. Retain unaffected versions when evidence establishes their admissibility. Requalify changed assets and affected compositions before authorized restart. Record unresolved exposure explicitly. Incident closure requires evidence of containment and a designated review decision, not merely disappearance of a reported residual.

## 14. Governance-aware productivity

The comparative efficiency framework includes governance and qualification in lifecycle cost. For a fixed qualified utility, a candidate production architecture with lower total cost may be preferable only if all mandatory requirements are satisfied. A rejected or inconclusive candidate cannot be made admissible by a favorable cost ratio.

For illustration, if independent production costs 600 units and organized production costs 420 before an additional incremental governance cost H, equal-utility cost advantage requires H < 180. At H = 60, total organized cost is 480, a 20% cost reduction and 25% productivity increase. This is a conditional derivation inherited from EXT-008, not measured evidence. The comparator must also include its own governance costs; H represents only additional cost not already counted. If the advantage disappears, retain mandatory controls and reconsider the production architecture.

## 15. MVP governance gates

| Stage | Minimum proposed gate |
|---|---|
| M0 | Frozen task contracts, evaluation criteria, budgets and reproducible evidence |
| M1 | Typed calls, scoped authority, explicit effects, bounded recursion and failure states |
| M2 | Versioned generation events, isolated candidates and independent child qualification |
| M3 | Actual dependencies, safe invalidation, authorization and reuse rejection tests |
| M4 | Competing-cause diagnosis, controlled repair, regression tests and rollback plan |
| M5 | Authorized trace collection, isolated real-model experiments, no automatic deployment |
| M6 | Matched comparative evaluation, federated contribution review and policy-owner approval |

Functional, comparative and governance qualification remain separate. A stage may yield useful negative research evidence without qualifying for deployment. The initial MVP should remain local, bounded and inspectable. Real financial trading, legal decisions, industrial control and other consequential deployments require additional domain-specific review and are not authorized by this roadmap.

## 16. Collective learning and research governance

Open research should preserve attribution, version history, counterexamples and negative results. A Relay contribution should identify its claim, scope, baseline, evidence, dependencies, license and unresolved risks. Independent contributors may propose alternative methods or challenge existing claims without accepting the entire FIU architecture.

Federation does not remove local authority. Each participant retains control of its data, resources and deployment decisions. Publish only authorized evidence or appropriately abstracted artifacts; assess whether abstraction still exposes sensitive information. Establish responsible reporting and remediation for discovered vulnerabilities before public release of details that could create avoidable harm.

## 17. Open governance research

Retain the GOV-H01–GOV-H07 hypotheses from EXT-008: overload admission, independent qualification of common defects, cross-plane incident localization, shared budgets, contextual authorization, containment and recovery, and governed policy learning. These are extension-level hypotheses, not replacements for H01–H10. Their experiments should compare established access control, provenance, scheduling, testing and incident-response mechanisms rather than weak uncontrolled systems.

Important unresolved questions include correlated qualification errors, revocation propagation across federated resources, reliable accounting under concurrent recursive calls, evaluation of higher-order generators, and selection of governance granularity. The open residual registry and FIU-RP-012 provide research entry points. No claim of safe recursive scaling follows from the current reference kernels.

## 18. Navigation and release boundary

- [Claims and Evidence](CLAIMS-AND-EVIDENCE.md)
- [Structural Claims Registry](STRUCTURAL-CLAIMS-REGISTRY.md)
- [Testable Hypotheses](TESTABLE-HYPOTHESES.md)
- [Baselines and Related Work](BASELINES-AND-RELATED-WORK.md)
- [Comparative Efficiency Framework](COMPARATIVE-EFFICIENCY-FRAMEWORK.md)
- [Open Residuals and Relay](OPEN-RESIDUALS-AND-RELAY.md)
- [MVP Validation Roadmap](MVP-VALIDATION-ROADMAP.md)
- [EXT-008 — Governance](../extensions/EXT-008-Governance-of-Recursive-and-Industrialized-Intelligence-Production.md)
- [SPEC-009 — Qualification](../specs/SPEC-009-Qualification-Evidence-and-Residual-Interfaces.md)
- [SPEC-011 — Agent Interoperability](../specs/SPEC-011-Agent-Adapters-and-FIU-Interoperability.md)
- [SPEC-012 — Productivity and MVP Evaluation](../specs/SPEC-012-Intelligence-Productivity-and-MVP-Evaluation.md)

This document adds research-level boundary and governance guidance, not a new executable security implementation or a certification. All proposed gates require implementation and evaluation. Figure placement and repository-relative links are subject to release review.

> Grow intelligence production, learning and governance together. Preserve the distinction between evidence and authority, and expand operational capability only within independently qualified and explicitly authorized boundaries.
