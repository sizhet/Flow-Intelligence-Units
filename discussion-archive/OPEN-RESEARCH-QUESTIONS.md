# Open Research Questions

**Research program:** Flow Intelligence Units (FIU)  
**Archive:** 2026-12-10 Research Discussion  
**Version:** v0.1.0  
**Provenance:** RECONSTRUCTED / SYNTHESIS  
**Status:** Open research questions; not validated conclusions

## 1. Purpose and reading contract

This document preserves the deeper questions opened by the FIU discussion, from comparative flow structures to the evolution of the mode of intelligence production. It complements the formal [Open Residuals and Relay registry](../research/OPEN-RESIDUALS-AND-RELAY.md), rather than replacing it. The registry organizes actionable engineering residuals; this archive preserves intellectual uncertainty, alternative explanations and opportunities for conceptual reframing.

The questions below are retrospective formulations based on available discussion context and the resulting research architecture. They are not verbatim historical quotations. Their identifiers use the archive namespace `archive:open-questions`; they do not supersede H01–H10 or OR-001–OR-028. All questions remain open at this release. Proposed discriminating experiments are future work.

## 2. Structural universality

### OQ-01 — How universal is a Flow Intelligence Unit?

Calling paths, method-generation frameworks, market informetrics and trajectory channels exhibit common organizational features. But does their shared structure justify a common executable abstraction, or merely a common descriptive vocabulary? Continuous geometry, stochastic processes and asynchronous events may require irreducibly different semantics. Compare native implementations with typed FIU adapters on semantic fidelity, integration cost and task utility. A negative result may justify a narrower abstraction rather than abandoning structural comparison. Related: H01, H02; FIU-002–004.

### OQ-02 — Where should intelligence reside?

An intelligent node, transition, subflow or whole flow can each be a learning object. Which allocation minimizes coordination and localization costs without sacrificing adaptability? A powerful centralized controller may outperform distributed local decisions; distributed decisions may instead improve reuse or resilience. Compare centralized and distributed implementations under matched resources and explicit failure scenarios. Related: H02; SPEC-003.

### OQ-03 — Can granularity selection itself be learned?

The coarsest sufficient callable capability is a useful starting heuristic, not a universal optimum. Finer granularity can expose residuals and reusable components but increase orchestration overhead. Can a policy learn when to split, merge or retain a capability? Compare fixed granularities with adaptive selection on held-out task families, charging the cost of selection and structural change. Related: H10; FIU-004.

## 3. Generational intelligence

### OQ-04 — When is a Mother FIU a distinct learning object?

A generator may be a template, compiler, search procedure, learned policy or composite FIU. When does explicit mother-child organization provide benefits beyond ordinary software factories and parameterized methods? Compare against competent conventional generators, not only independent hand-written methods. Separate generation throughput from qualified child utility and maintenance cost. Related: H03; FIU-005–006.

### OQ-05 — Can generational causes be localized reliably?

Repeated child failures can arise from the mother, a shared resource, a common evaluator, environmental drift or correlated local defects. Shared lineage is a search clue, not causal proof. Can controlled interventions discriminate these explanations with fewer experiments than strong debugging baselines? Include successful siblings, independent controls, joint defects and masked defects. Related: H04; EX-006.

### OQ-06 — Is there an optimal generational depth?

A generator of generators may amortize design costs across multiple families, but additional layers may amplify defects and qualification burdens. Is there a task-dependent depth beyond which direct production is preferable? Compare flat, two-level and deeper production under equal quality constraints, including migration and governance costs. Recursion is an opportunity, not an obligation. Related: H03, H10; EXT-002.

## 4. Resource and composition intelligence

### OQ-07 — When does kinship predict reusable resources?

Related children may share tools and intermediate results, yet unrelated children can also share qualified resources. Can generational lineage improve resource discovery beyond semantic contracts and dependency indexes alone? Compare lineage-assisted retrieval with content-addressed caches and conventional registries. Require compatibility and authorization independently of kinship. Related: H05; EX-007.

### OQ-08 — Can Delta-aware reuse outperform mature incremental computing?

Cross-plane dependency information may improve impact localization, but maintaining that information costs resources. Compare FIU reuse with strong incremental build or memoization systems, including unknown dependencies, stale evidence and changing qualification requirements. Measure incorrect reuse separately from savings. Related: H06; EX-008.

### OQ-09 — Can resource promotion and specialization be learned?

A locally useful resource may deserve family-wide promotion, or its apparent generality may conceal domain-specific assumptions. Can evidence guide promotion, specialization and retirement better than fixed rules? Evaluate on unseen consumers and include permission, lifecycle and coordination costs. Related: H05, H10; FIU-011.

## 5. Collective learning

### OQ-10 — When does sharing generation capability beat sharing methods?

A common mother may transfer improvements across many children, whereas sharing individual methods may preserve greater diversity and local fit. Which strategy is preferable under heterogeneous task distributions, sparse feedback and different validation costs? Compare results sharing, method sharing, family sharing and generator sharing with matched budgets. Related: H07; FIU-012.

### OQ-11 — How do the four leverage mechanisms interact?

Generation, Learning, Resource and Composition Leverage may reinforce each other, overlap or impose additional coordination costs. The synthetic EX-009 model demonstrates possible interactions but does not measure their real magnitude. Can production policies learn the best admissible combination for a changing demand distribution? Use meaningful factorial or conditional ablations, independent utility gates and full lifecycle accounting. Related: H03–H07, H10; COMPARATIVE-EFFICIENCY-FRAMEWORK.

### OQ-12 — How can collective learning preserve diversity?

A shared generator can accelerate improvement but also create correlated errors and premature convergence. Could multiple competing mothers, independent evaluators and federated contributions improve robustness enough to justify duplication? Compare centralized and federated learning with distribution shifts, correlated defects and contribution costs. Preserve negative findings and minority alternatives. Related: H07; FIU-020.

## 6. Industrialized intelligence production

### OQ-13 — What constitutes a change in the mode of intelligence production?

Program synthesis, compilers, workflow engines and AutoML already automate parts of production. Does FIU provide a genuinely useful integration of these mechanisms, or simply a new vocabulary for existing practices? A discriminating comparison should identify specific additional capabilities and measurable lifecycle benefits. Historical analogy alone cannot establish novelty. Related: FIU-013; BASELINES-AND-RELATED-WORK.

### OQ-14 — Can intelligence productivity become a stable learning objective?

Qualified utility divided by lifecycle cost is a candidate metric, not a complete measure of intelligence. Utility weights, time horizons, risk and maintenance assumptions can change rankings. Can a production policy improve future productivity without gaming the evaluator or reducing task coverage? Freeze mandatory constraints, report multiple metrics and test on unseen workloads. Related: H10; SPEC-012.

### OQ-15 — Can Intelligence Design Automation become practical?

The EDA analogy suggests reusable components, architecture descriptions, synthesis, binding and verification. Intelligence capabilities differ from physical circuits in semantic variability and uncertain behavior. Which parts of design automation transfer productively, and which require different methods? Start with bounded architecture selection and independently qualified component contracts. Related: EXT-003; FIU-015.

### OQ-16 — Can production architecture itself become a learning object?

Learning a method, a generator, a production organization and an architecture-design method are distinct targets. Does higher-order learning produce durable benefits beyond competent fixed architecture search? Compare fixed, manually revised and learned production policies, charging the full cost of experimentation. Avoid assuming that every higher level is beneficial. Related: H10; FIU-017.

## 7. LLM and implicit method intelligence

### OQ-17 — Do LLMs exhibit transferable implicit mother-method capability?

A model may generate related methods across tasks. This could reflect memorized templates, retrieval, compositional generalization, in-context adaptation or an implicit transferable generation policy. The G0–G6 active distillation protocol should compare these behavioral explanations on unseen task combinations and independently evaluated outputs. Behavioral success cannot establish a specific internal neural architecture. Related: H08; EX-010.

### OQ-18 — Can explicit FIUs improve LLM method production?

Distillation may extract a reusable generator from observable LLM behavior, and explicit qualified methods may then support the model through tools or retrieval. Does this bidirectional process improve utility or cost relative to direct prompting, retrieval and strong tool-using baselines? Distinguish persistent external asset learning from changes in model parameters. Related: H08; EXT-005.

### OQ-19 — Which kind of scaling explains rapid intelligence production?

Parameter scaling, Language Scaling, inference-time search, method reuse and generation organization may all contribute. Training speed, inference throughput, in-context adaptation and persistent learning are different measurements. Can controlled experiments separate their contributions? Avoid treating the LLM production-pioneer hypothesis as an established explanation of model scaling. Related: FIU-016; EXT-007.

## 8. Agent ecology and MTE

### OQ-20 — Is agent exploration a productive source of durable intelligence?

The exploratory agent ecology may discover useful activity and flow patterns, but traces can also encode accidental choices, environment-specific workarounds and failures. Can Agent-to-FIU distillation produce durable capabilities that generalize beyond the originating agent? Compare extraction against conventional workflow engineering and direct agent execution. Related: H09; EX-011.

### OQ-21 — Can heterogeneous substrates preserve IU identity?

A capability may be realized by an LLM, SQL query, numerical solver or symbolic procedure. Which semantic, numerical and effect constraints must remain invariant across bindings? Compare qualified cross-substrate realizations with native implementations, including transfer and verification costs. Shared identity does not imply identical internal computation. Related: EXT-004; FIU-017.

### OQ-22 — Can open ecosystems share production capability without excessive centralization?

A common capability contract could support independent producers, evaluators and integrators. Alternatively, registry governance, trust and interoperability overhead may outweigh benefits. Compare federated and centralized arrangements with real contributions, version conflicts, permission boundaries and independent review. Related: H07, H09; FIU-020.

## 9. Governance and recursive growth

### OQ-23 — Can qualification intelligence scale with generation intelligence?

Increasing candidate throughput may merely create a validation backlog. Can evaluator selection, counterexample generation and evidence reuse improve qualified throughput without weakening mandatory standards? Compare learned and fixed qualification methods under frozen requirements and adversarial regression fixtures. Measure false admission as well as cost. Related: EXT-007–008; SPEC-009.

### OQ-24 — How can governance methods learn without self-authorization?

A governance FIU may propose better policies or enforcement methods. It must not acquire authority merely by proposing or evaluating them. Can bounded learning improve governance while preserving independent review, explicit authorization and reliable stopping? Test revocation, conflicting permissions, exhausted budgets and uncertain external effects. Related: EXT-008; RESEARCH-BOUNDARIES-AND-GOVERNANCE.

### OQ-25 — What are the limits of recursive intelligence production?

Recursive generation and learning may increase productive capability, but correlated failures, resource scarcity and verification costs can limit growth. Can bounded production systems identify when to stop, specialize or simplify? Compare depth and breadth policies under explicit resource and safety constraints. No result from a bounded MVP establishes an inevitable path to ASI. Related: EXT-002, EXT-007–008.

## 10. Cross-cutting research questions

### OQ-26 — Can research method intelligence itself be inherited?

The discussion moved from comparing concrete flows to identifying conceptual residuals and proposing new learning objects. Can this process be represented and learned without confusing a retrospective narrative with the actual causal process of discovery? Collect prospective, consented research records; compare alternative research strategies on held-out problems; measure useful discoveries and rejected hypotheses rather than concept count. Related: [Concept Evolution](CONCEPT-EVOLUTION.md).

### OQ-27 — Can relay selection improve collective research productivity?

A research community must choose among many unresolved questions. Can relevance-weighted information gain, cost, feasibility and available expertise guide that choice better than fixed priority lists? Compare selection policies prospectively, preserve uncertainty and avoid treating a single numerical score as a substitute for research judgment. Related: [Open Residuals and Relay](../research/OPEN-RESIDUALS-AND-RELAY.md).

## 11. Research dependency and branching

```mermaid
flowchart TD
    A[Structural semantics and contracts] --> B[Generational and resource mechanisms]
    B --> C[Comparative collective learning]
    B --> D[LLM and agent distillation]
    C --> E[Production organization learning]
    D --> E
    E --> F[Architecture design and MTE]
    G[Independent qualification and governance] -.-> B
    G -.-> C
    G -.-> D
    G -.-> E
    F -. New residuals .-> A
```

This is a candidate dependency map, not a mandatory sequence or a causal history. Local investigations can proceed independently when their prerequisites are satisfied. The M0–M6 roadmap remains the engineering reference. Prioritize bounded tests of mother-child production, shared resources, generational diagnosis and real LLM/agent distillation before attempting higher-order production learning.

## 12. Question record and evidence transition

```yaml
namespace: archive:open-questions
question_id: OQ-17
version: 0.1.0
status: open
provenance: RECONSTRUCTED
related_hypotheses: [H08]
competing_explanations:
  - memorized_template
  - compositional_generalization
  - transferable_generation_policy
proposed_test: held_out_task_family_active_distillation
mandatory_constraints: independent_evaluation_and_matched_budget
evidence_refs: []
resolution_scope: null
```

A question may be refined, branched, supported, challenged or resolved within a specified scope. Evidence must be linked to the formal claims and residual registries before changing their status. Preserve prior versions and negative results. A successful experiment may resolve one interpretation while leaving others open. Do not infer a historical discovery sequence from this retrospective archive.

## 13. Closing perspective

The central open question is not whether intelligence can be generated at increasing scale alone, but whether the means of producing intelligence can themselves become qualified, reusable, learnable and governable intelligence assets. FIU offers a candidate organization for investigating that question. Its value depends on comparative evidence, not on the breadth of its terminology.

Preserve the intellectual high-water marks, but preserve equally the questions that could overturn them. Collective learning requires both inheritance and criticism.

## Navigation

- [Archive README](README.md)
- [Research Discussion](2026-12-10-RESEARCH-DISCUSSION.md)
- [Concept Evolution](CONCEPT-EVOLUTION.md)
- [Key Insights and Consensus](KEY-INSIGHTS-AND-CONSENSUS.md)
- [Testable Hypotheses](../research/TESTABLE-HYPOTHESES.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)
- [Research Boundaries and Governance](../research/RESEARCH-BOUNDARIES-AND-GOVERNANCE.md)
