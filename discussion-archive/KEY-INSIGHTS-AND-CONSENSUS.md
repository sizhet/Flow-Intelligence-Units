# Key Insights and Consensus — Intellectual High-Water Marks of FIU

**Research program:** Flow Intelligence Units (FIU)  
**Subtitle:** From Comparative Flow Structures to Industrialized, Integrated, and Growing Intelligence Production  
**Release:** v0.1.0  
**Discussion date:** 2026-12-10  
**Provenance:** RECONSTRUCTED / SYNTHESIS  
**Status:** Working research consensus and proposed hypotheses; not a transcript, independent validation, or community-wide consensus.

## 1. Purpose

This archive preserves the intellectual high-water marks of the FIU discussion: distinctions that became useful, design principles that emerged from engineering requirements, hypotheses that deserve controlled investigation, and questions that remain unresolved. It is intended to reduce the cost of restarting a research relay without suppressing disagreement or requiring later researchers to accept the current architecture.

The [research discussion](2026-12-10-RESEARCH-DISCUSSION.md) preserves the broader argument; [concept evolution](CONCEPT-EVOLUTION.md) preserves its conceptual transformations. This document extracts the reusable conclusions. It reconstructs the available discussion context and does not claim exact wording, complete coverage, precise chronology, or individual priority. The formal papers and specifications govern technical definitions. The formal [evidence ledger](../research/CLAIMS-AND-EVIDENCE.md) governs evidence status.

## 2. Status and identity conventions

| Status | Meaning |
|---|---|
| CC — Conceptual Consensus | A working distinction or organizing interpretation adopted in this research program. |
| EC — Engineering Consensus | A proposed design principle or engineering contract selected for investigation. |
| RH — Research Hypothesis | An empirical proposition requiring comparative evidence. |
| OQ — Open Question | An unresolved choice, mechanism, boundary, or competing explanation. |

These labels describe the role of a statement in the discussion, not its evidence class. A definition may be internally coherent without demonstrating usefulness. An engineering consensus may fail in implementation. A hypothesis may be challenged by a negative result. The identifiers KI-01 through KI-24 are local to `archive:key-insights`; they do not replace SC, CE, H, OR, or FIU-RP identifiers in the formal research registry.

## 3. Structural intelligence: from representation to capability

### KI-01 — Demand-driven unification (CC)

The four initial flow families were Calling Paths, method learning and generative methods, market informetrics method learning, and trajectory channels. Their common structure motivates a shared organizational vocabulary, not the erasure of their differences. The value of unification is reduced repeated engineering work and improved transfer while preserving native semantics. A trajectory channel retains geometric and continuous semantics; a calling path retains execution and transition semantics. A common interface that loses these properties is not a successful abstraction.

**Anchor:** T01–T03; FIU-002–004; H01.

### KI-02 — Three levels of flow intelligence (CC)

Step/transition intelligence, per-node intelligence, and whole-flow intelligence are distinct but interacting levels. Local decisions can involve localization, candidate generation, switching, branching, and controlled experiments. Whole-flow capability additionally depends on goals, cross-node coordination, constraints, recovery, and evidence. A collection of locally qualified components does not automatically establish a qualified global capability.

**Anchor:** FIU-002, FIU-004; SPEC-002–003.

### KI-03 — IU and FIU as organizational units (CC)

An Intelligence Unit (IU) is an identifiable, callable, composable, and evaluable organizational unit of intelligence capability, potentially supporting learning, adaptation, and evolution across computational substrates. A Flow Intelligence Unit (FIU) is an IU whose capability is realized through the organization, coordination, generation, execution, or evolution of a flow of interacting intelligence activities. A fixed algorithm can realize an IU; self-learning is not a prerequisite. CCC remains useful for representation, comparison, and localization; BU identifies professional architectural division; Agent denotes an acting entity. These are complementary perspectives rather than interchangeable labels.

**Anchor:** T02; FIU-003; SPEC-001; H02.

### KI-04 — Recursive composition and granularity relay (EC)

A node, transition, subflow, whole flow, or larger composite may be exposed as an IU/FIU at an appropriate granularity. A system at one level may be a component at another. Granularity is perspective-relative; the coarsest sufficient admissible representation is a useful starting policy, not a universal optimum. Selection of granularity can itself become a learning object. Flow schema, instance, execution trace, and family remain separate records; a trace is evidence, not automatically a reusable method.

**Anchor:** T03; FIU-004; SPEC-002–003.

## 4. Generational intelligence: from methods to method production

### KI-05 — Dual-level method intelligence (CC)

A method generation process is itself a method. MG-FIU frames, proposes, qualifies through appropriate evaluators, and archives candidate method artifacts. AM-FIU binds, selects, executes, and evaluates application methods. GM-FIU is the application-method subtype that generates plans, paths, or actions during use. Generated and generative are different properties. A generated method need not generate anything, and a generative method need not have a recorded mother.

**Anchor:** T04; FIU-005; SPEC-004.

### KI-06 — Mother and Child are relative roles (CC)

Mother FIU and Child FIU describe a generation relationship, not a ranking of intelligence. A child may become a mother in another generation event. Multiple sources may contribute to one generated artifact. Composition, generation, and learning recursion must be represented separately. Updating a mother neither automatically invalidates nor automatically upgrades its existing children. Qualification and deployment are separate decisions.

**Anchor:** T05; FIU-006; SPEC-005; EXT-002.

### KI-07 — Two lineages, not one version tree (EC)

Differential lineage records how an artifact changes into another version or variant. Generational lineage records how a capability produces another artifact. Both may apply to the same event history, but neither substitutes for the other. A typed, versioned event graph can support distinct lineage projections, with actual dependencies and qualification evidence attached. Historical derivation is acyclic; runtime calls and feedback can form cycles in their own relation types. Provenance is not proof of causation.

**Anchor:** T06; FIU-007; SPEC-005–006.

### KI-08 — Generational residual localization (EC)

Repeated child failures invite investigation of shared generational causes, but do not prove a mother defect. Competing targets include the child, mother, shared resource, evaluator, data, context, and the localization method itself. Successful siblings, independent controls, and controlled Delta experiments help distinguish these explanations. Learn locally when the residual is local; learn the mother when shared generational attribution is qualified; learn the diagnostic method when target selection repeatedly fails.

**Anchor:** FIU-008; EX-006; H04.

### KI-09 — Generational learning leverage (RH)

A qualified improvement to a common generator may benefit many future children, potentially reducing repeated learning cost. The same mechanism can amplify correlated defects. The advantage depends on task-family stability, generation and qualification costs, transfer coverage, and maintenance. Compare against competent conventional factories and independent repair, including all failed candidates and migration costs. H03 and H04 remain open empirical questions.

## 5. Shared resources and collective learning

### KI-10 — Resource sharing is an independent mechanism (EC)

Mother and child FIUs can share tools, intermediate results, structural representations, methods, evidence, learning resources, governance resources, and execution resources. Sharing is not limited to relatives and need not be centralized or mother-owned. Kinship creates opportunities; qualified compatibility and authorization determine admissibility. Resource promotion broadens a qualified sharing scope; specialization creates a narrower variant without overwriting existing bindings.

**Anchor:** T07; FIU-010–011; SPEC-007; EX-007.

### KI-11 — Delta-aware reuse (EC)

Reuse should be decided using actual material dependencies, semantic compatibility, qualification, authorization, freshness, and integrity. An unknown dependency is not evidence of independence. Small edits can have large impact. Preserve unaffected qualified results where justified; recompute or requalify affected or uncertain results. Internal rollback does not reverse external effects. Compare against mature caching and incremental computation rather than a deliberately wasteful baseline.

**Anchor:** SPEC-008; EX-008; H05–H06.

### KI-12 — Three complementary organizational planes (EC)

Composition Plane answers what is assembled and called. Generational Plane answers what produces what. Resource Plane answers what is consumed, shared, or reused. Shared Resource Plane is a resource-plane subset. These are logical views, not a requirement for three databases. Differential evolution crosses all three. A small implementation may use one SQLite database with typed relations, immutable versions, and evidence references.

**Anchor:** T08; FIU-009; SPEC-006.

### KI-13 — Four leverage mechanisms (RH)

Generation, Learning, Resource, and Composition Leverage are distinguishable contributors to potential productivity. A fixed generator may provide generation leverage without learning. Interactions may amplify, overlap, or cancel savings. EX-009 illustrates this with a synthetic factorial cost model; it is not a measurement of an operational system. Use meaningful ablations, matched utility, lifecycle accounting, and uncertainty analysis. The optimal combination can change with demand and coordination cost.

**Anchor:** T09; FIU-012; SPEC-012; EX-009; H03–H07, H10.

### KI-14 — Collective learning of production capability (RH)

Collective learning can share results, methods, method families, generation capability, and generation-learning capability (CL1–CL5). Sharing a qualified generator may enable distributed application and abstracted residual feedback without centralizing all execution or exposing raw data. The comparative advantage over sharing methods alone remains H07. A contribution is valuable only within its evidence, authorization, and applicability boundaries.

**Anchor:** FIU-012, FIU-020; SPEC-010.

## 6. Evolution of the mode of intelligence production

### KI-15 — From artisanal discovery to industrialized production (CC)

The central perspective transition is from discovering individual methods to organizing repeatable production of qualified intelligence capabilities. Industrialization of Method Generation is a near-term engineering direction; Industrialization of Intelligence Production is broader. A method can be a product, a generator a means of production, and a qualified generator itself a product and learning object. Existing synthesis, compilers, AutoML, and workflow systems already realize parts of this vision. FIU proposes an integration perspective, not a claim to have invented industrialized computation.

**Anchor:** T10; FIU-013.

### KI-16 — Intelligence productivity is not intelligence stock (EC)

Measure qualified utility together with full lifecycle cost: generation, qualification, integration, execution, organization, learning, maintenance, and governance. Stock, generation throughput, qualified throughput, and productivity are distinct. Hard semantic, safety, and authorization gates cannot be traded for aggregate utility. Synthetic break-even calculations illustrate conditions, not actual performance. Report negative and inconclusive comparisons as research results.

**Anchor:** FIU-014; SPEC-012; comparative efficiency framework.

### KI-17 — Integrated Intelligence Architecture and IDA (RH)

IIA describes an integrated intelligence architecture; Intelligence Design Automation (IDA) describes capabilities that help design such architectures. EDA offers useful analogies: standard cells, reusable IP, architecture descriptions, synthesis, binding, verification, and hierarchical integration. The analogy does not imply physical chip equivalence. Whether reusable IU/FIU libraries and qualified architecture generation improve design cost and quality over existing tools is an open comparative question.

**Anchor:** FIU-015; EXT-003.

### KI-18 — Production learning is itself a learning object (RH)

PL1 product learning, PL2 generator learning, PL3 production organization learning, and PL4 production design learning distinguish possible learning targets, not mandatory historical stages. Leverage selection, granularity selection, resource organization, and qualification strategy may become learnable policies. Their improvement must be evaluated on future tasks with fixed mandatory constraints. H10 asks whether learned production policy improves over a competent fixed policy.

**Anchor:** FIU-017; SPEC-012; H10.

## 7. LLM, Agent and cross-substrate evolution

### KI-19 — LLM as a potential production pioneer (RH)

LLMs may exhibit implicit knowledge, application-method, composition, generation, and generation-organization capabilities. These are functional hypotheses, not identified neural layers. Training learning speed, in-context adaptation, generation throughput, and persistent learning are different phenomena. An LLM's ability to propose a method is not proof that it has a transferable mother method or can autonomously improve it. H08 requires live comparative experiments.

**Anchor:** T11; FIU-016; EXT-005.

### KI-20 — Active bidirectional distillation (EC)

The proposed G0–G6 protocol frames a task family and independent evaluators, samples LLM methods, abstracts a candidate mother, implements an explicit FIU, tests unseen tasks, compares direct and FIU-assisted execution, and performs controlled residual-driven revision. Observable behavior may support a transferable functional abstraction without proving internal model mechanisms. Reverse transfer through context, retrieval, tools, external method assets, and parameter training must be distinguished. The current hand-authored fixtures do not demonstrate live LLM distillation.

**Anchor:** EX-010; EXT-005; H08.

### KI-21 — Agent exploration as an evidence source (RH)

The exploratory Agent ecology may supply diverse traces, tools, and real-world residuals from which durable IU/FIU assets can be distilled. The Old Wild West analogy is a metaphor for experimentation, not a judgment that existing agents lack structure. Preserve diversity and compare against mature orchestration, reusable workflows, and agent builders. An Agent Builder is only a candidate Mother FIU until its production capability is qualified across tasks. H09 remains open.

**Anchor:** T12; FIU-018–020; SPEC-011; EX-011.

### KI-22 — MTE and open intelligence production (RH)

Different substrates may contribute complementary capabilities: LLM proposals, SI organization, SQL in-situ data operations, numerical computation, symbolic verification, and Agent execution. Cross-substrate identity depends on preserved contract semantics and qualification, not identical implementation. Open contribution ecosystems may enable professional specialization and collective production learning. These are possible MTE directions, not a prediction of inevitable ASI or proof of superiority over model scaling.

**Anchor:** FIU-017, FIU-020; EXT-004, EXT-006–007.

## 8. Governance and unresolved research boundaries

### KI-23 — Co-growth without self-authorization (EC)

Production, learning, and governance capability should grow together. Governance method, policy, and authority are separate. Candidate governance methods may be learned under frozen mandatory constraints, but may not approve their own permission expansion or lower their own qualification standard. Independent evaluation, scoped authority, budgets, termination, incident containment, and versioned evidence apply throughout the MVP. Qualification capacity may constrain production throughput. The proposed architecture is not a safety certification.

**Anchor:** T13; EXT-008; research governance boundaries.

### KI-24 — The limits of unification and recursive production (OQ)

When does FIU abstraction cost more than native organization? What is the useful generational depth? When does shared learning amplify correlated errors? Which production policies transfer across task families and substrates? Can independent qualification scale economically? How should open contributions be governed without losing diversity? These questions remain unresolved and should guide future relay selection rather than be hidden behind broad claims of progress.

**Anchor:** OR registry; H01–H10; FIU-RP-001–012.

## 9. Integrated high-water mark

```mermaid
flowchart TD
 A[Comparative flow structures] --> B[IU and FIU contracts]
 B --> C[Recursive composition]
 B --> D[Method generation and application]
 D --> E[Mother Child and dual lineages]
 E --> F[Generational residual learning]
 C --> G[Three plane organization]
 E --> G
 R[Shared resources and Delta reuse] --> G
 F --> H[Collective production learning]
 G --> H
 H --> I[Qualified productivity and IDA]
 J[LLM and Agent evidence] --> H
 I --> K[Growing intelligence production]
 L[Independent qualification and governance] --> K
 K -. controlled feedback .-> H
```

The arrows represent proposed conceptual dependencies, not established historical or empirical causation. The highest-level research intent is the evolution of the mode of intelligence production. It does not supersede the need to qualify every local capability.

## 10. Handoff to collective learning

A relay can inherit a distinction without accepting its empirical promise. It can retain a contract while replacing its implementation. It can challenge a hypothesis without discarding the entire program. It should identify the exact insight, scope, formal claim, competing explanation, and evidence affected by a contribution. Preserve old versions and negative results. Use the formal [testable hypotheses](../research/TESTABLE-HYPOTHESES.md), [comparative efficiency framework](../research/COMPARATIVE-EFFICIENCY-FRAMEWORK.md), and [open residual registry](../research/OPEN-RESIDUALS-AND-RELAY.md) to design the next experiment.

```yaml
insight_id: archive:key-insights:KI-09
revision: 1
provenance: [RECONSTRUCTED, SYNTHESIS]
discussion_status: RH
formal_hypotheses: [H03, H04]
evidence_status: hypothesis_not_validated
scope: shared_generation_and_learning_for_task_families
competing_explanations:
  - conventional_factory_reuse
  - shared_resource_effect
  - evaluator_bias
next_action: controlled_comparison_with_qualified_utility_and_full_cost
supersedes: null
```

This example is an archive record, not a new qualification record or evidence result. Future revisions should cite concrete evidence and preserve the previous record.

## 11. Closing synthesis

The research object expanded from flow representation to callable capability, from application methods to method-producing capabilities, from generators to families and shared resources, and from collective production learning to the design and governance of production architectures. The intellectual value of this expansion is conditional on the usefulness of its distinctions and the results of future comparative investigations.

**Preserve the distinctions, test the advantages, inherit the qualified capabilities, and keep the unresolved residuals open for the next research relay.**

## 12. Navigation

- [Archive guide](README.md)
- [Research discussion](2026-12-10-RESEARCH-DISCUSSION.md)
- [Concept evolution](CONCEPT-EVOLUTION.md)
- [Open research questions](OPEN-RESEARCH-QUESTIONS.md) (planned companion at this drafting stage)
- [MVP validation roadmap](../research/MVP-VALIDATION-ROADMAP.md)
- [Research boundaries and governance](../research/RESEARCH-BOUNDARIES-AND-GOVERNANCE.md)

*Release v0.1.0 — reconstructed working consensus. No new empirical results are reported in this document.*
