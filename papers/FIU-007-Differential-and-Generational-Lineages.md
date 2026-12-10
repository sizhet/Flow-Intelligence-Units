# FIU-007 — Differential and Generational Lineages

**Research program:** Flow Intelligence Units (FIU)  
**Track II:** Generational Intelligence  
**Version:** v0.1.0  
**Status:** Proposed architecture and testable research hypotheses

## Abstract

Growing intelligence requires more than a registry of useful methods. It requires an organization of how methods change, how they are produced, and how evidence from their applications can improve both processes. This paper distinguishes Differential Lineage, which records transformations of existing intelligence capabilities, from Generational Lineage, which records the production of new capabilities by generating FIUs. The two lineages are coupled through versioned intelligence units, generation events, qualification evidence, residuals, and controlled Delta experiments. Their separation enables different forms of localization, impact analysis, resource reuse, rollback, and collective learning. A versioned event graph is proposed as the authoritative provenance structure, with differential trees and generational views serving as task-oriented organizational projections. The central research hypothesis is that this organization can improve the efficiency and controllability of method evolution and method production relative to less structured alternatives. The architecture is specification-first; no empirical superiority is claimed.

![Differential and generational lineages](../figures/Fig-007-Differential-and-Generational-Lineages.png)

*Figure 7. Two distinct lineage relations connected through versioned FIUs, evidence, and feedback. Conceptual architecture; generation does not imply qualification, and lineage does not imply resource compatibility.*

## 1. Two questions about the origin of intelligence

[FIU-005](FIU-005-Dual-Level-Method-Intelligence.md) distinguishes the intelligence that generates a method from the intelligence that applies it. [FIU-006](FIU-006-Mother-Child-FIU-and-Recursive-Generation.md) makes their relationship explicit through Mother and Child FIUs. A second distinction is necessary when these capabilities evolve.

The first question is: **How did this method become another method or version?** The second is: **Which intelligence capability produced this method, under which requirements and conditions?**

The first concerns differential transformation. The second concerns generation. They may involve the same algorithms, artifacts, or human contributors, but their explanatory and computational roles differ. A patch to a normalization method and a generator producing a new normalization method may yield identical code; their provenance and the appropriate learning targets can nevertheless differ.

The distinction is particularly important when production capability itself becomes a product. A Mother FIU can evolve through a sequence of controlled Deltas while producing multiple generations of Child FIUs. Each child may evolve independently or become a mother in another generation event. A single untyped family tree would obscure these relationships.

## 2. Definitions and semantic boundaries

**Differential Lineage (DL):** the version-specific provenance of transformations of an existing IU, FIU, or method artifact, including edits, specializations, branches, merges, and other explicitly recorded Deltas.

**Generational Lineage (GL):** the version-specific provenance of generation events in which one or more producing capabilities participate in producing a candidate method artifact that may be qualified and bound as a Child FIU.

A Delta is a description of a change relative to a declared base, not necessarily a small textual edit. It may change a node, edge, constraint, resource binding, decision policy, or subflow. A generation event is a production operation with declared requirements, context, resources, and producing capabilities.

| Dimension | Differential Lineage | Generational Lineage |
|---|---|---|
| Primary relation | Transformation | Production |
| Starting point | Existing artifact or version | Generating capability and target requirement |
| Typical output | Revised or specialized artifact | Candidate child artifact |
| Main evidence | Delta, regression tests, change rationale | Generation context, candidate evidence, qualification |
| Learning target | Method and its transformation strategy | Method generation capability |
| Typical question | What changed and why? | What produced this and under what conditions? |

The relations are not mutually exclusive at the artifact level. A generator may produce a patch to an existing child. The generation event records the producer; the differential event records the base and resulting revision. Both should be retained when both are known. Neither relation implies superiority, correctness, or authorization.

## 3. Identity and versioning

Following [FIU-003](FIU-003-Intelligence-Units-and-Flow-Intelligence-Units.md), capability identity, implementation identity, and execution identity should remain distinguishable. A capability may have multiple implementations, and an implementation may have many executions. An execution trace is evidence about a particular execution, not automatically a new method version.

Lineage endpoints should reference immutable artifact versions or stable versioned capability records. A mutable name such as `latest` is useful for discovery but insufficient for reproducible provenance. UTN-based naming may assist discovery and alignment; it does not replace version identity or establish semantic equivalence.

A compatible revision may preserve capability identity while changing implementation version. A specialization that changes the public capability contract may require a new capability identity linked to its predecessor. The decision should be based on contract compatibility and qualification policy, not merely the magnitude of the code difference.

Unknown origin, incomplete provenance, and externally imported artifacts must be representable. Missing evidence should remain missing rather than being filled by an inferred mother or an invented Delta.

## 4. An event graph rather than a universal tree

Let V denote immutable versioned artifact records, D differential events, and G generation events. The proposed provenance organization is a typed event graph:

```text
Differential: base version(s) -> Delta event -> revised version(s)
Generational: producer version(s) -> Generation event -> candidate artifact(s)
Qualification: candidate version -> qualification event -> scoped decision
Binding: accepted artifact + deployment context -> realized FIU instance
```

Event nodes support multiple inputs and outputs without forcing ambiguous pairwise parent links. A merge may have multiple differential bases; a generation event may involve several producing FIUs. Contributors, tools, templates, and resources can be referenced with distinct roles rather than all being labeled mothers.

The historical derivation projection should be acyclic: an event cannot depend on a version that has not yet been produced. Feedback and runtime recursion can form cycles in other graph projections without creating cycles in immutable historical derivation. Distributed records with unresolved causal order should be marked incomplete until their dependencies can be reconciled.

Differential trees remain valuable as localized search and comparison structures. A tree can be rooted at a selected version and organized by a particular Perspective, Delta type, or method family. It is a projection of relevant relations, not necessarily the complete provenance record. The same principle applies to generational family trees. Multi-parent merges and multi-source generation require the underlying graph to preserve additional edges.

## 5. Differential evolution and controlled Delta experiments

A differential event should record its base, proposed change, intended effect, affected dependencies, qualification requirements, and resulting artifact. The CDE approach provides a useful engineering pattern: isolate a change, evaluate it under controlled conditions, and retain or reject it according to evidence.

A proposed Delta may be tested in an isolated branch before promotion. A failed experiment remains valuable evidence even if its candidate is never deployed. Multiple alternative Deltas can coexist, and a later merge should explicitly identify its bases and conflict-resolution policy.

Rollback must distinguish artifact rollback from execution rollback. Restoring a previous version does not necessarily reverse external side effects, database writes, or already executed actions. Stateful systems require appropriate snapshots, compensating operations, or explicit acknowledgment that some effects cannot be reversed.

The differential lineage supports questions such as which change introduced a regression, which branch preserved a useful property, and which previously tested Delta might transfer to a related method. Structural similarity can suggest a candidate transfer, but it cannot substitute for qualification.

## 6. Generational provenance and production capability

A generation event should record the producing FIU versions, target capability requirements, context, constraints, resource bindings, candidate artifacts, and subsequent qualification references. For stochastic generators, reproducibility may additionally require model identifiers, sampling configuration, tool versions, and execution environment information. Even then, exact replay may not be possible.

The Mother FIU is identified relative to a generation event. A child can become a mother in another event, and a deterministic child may have no further generation capability. The architecture should not assume that every generated method is generative.

A candidate is not automatically an accepted child. Qualification and deployment binding remain distinct operations. A production system may generate many candidates but realize only a few qualified FIUs. Counting all candidates as useful intelligence would distort productivity measurement.

Generational provenance enables investigation of the production mechanism itself: which generator versions produce reliable children, which contexts lead to systematic failure, which generation strategies transfer across tasks, and which shared resources contribute to productivity.

## 7. Coupling the two lineages

Consider the following illustrative history:

```text
M@1 --Delta dM--> M@2
  |                 |
  G1                G2
  |                 |
  +--> A@1          +--> C@1
  +--> B@1          +--> D@1
       |
       Delta dB
       |
       B@2
```

M@1 produces A@1 and B@1. B@1 is locally revised to B@2. Independently, evidence motivates a change to M@1, producing M@2, which generates C@1 and D@1. The diagram does not assert that C and D are replacements for A and B. Existing children remain associated with their original generation events.

If M@2 later produces a revised B artifact using B@2 as a base, both a new generation event and a differential relation to B@2 can be recorded. This makes it possible to distinguish generator improvement from application-method improvement.

The two lineages create a useful division of learning targets: repair a particular child when the residual is local; investigate the mother when evidence suggests a recurring production defect. Neither route should be selected solely from graph proximity.

## 8. Relation to composition and resource organization

[FIU-004](FIU-004-Recursive-Composition-and-Multi-Granularity-Intelligence.md) distinguishes recursive composition from recursive generation. The dual lineages should also remain separate from resource dependencies.

| Relation | Question answered |
|---|---|
| Composition | Which units participate in realizing this capability? |
| Generation | Which capabilities produced this artifact? |
| Differential evolution | Which artifact versions were transformed? |
| Resource dependency | Which resources does this operation actually require? |

These relations can share versioned identities without sharing semantics. A mother may generate a child without being called at runtime. Two unrelated children may use the same tool library. A composed sub-FIU may be replaced without changing the historical origin of the containing FIU.

The proposed three-plane organization in [FIU-009](FIU-009-Multi-Plane-Organization-of-Intelligence-Units.md) comprises Composition, Generational, and Resource planes. Differential evolution is a cross-cutting version and transformation mechanism, not a mandatory fourth organizational plane. Additional projections can be introduced when justified by engineering needs.

## 9. Multi-granularity localization and lineage views

A lineage can be inspected at node, subflow, whole-FIU, method-family, or production-system granularity. A useful query may start with a whole-flow failure and drill down to a changed node, or start with repeated node failures and relay upward to a common generation strategy.

CCC representations, metric encodings, and differential trees may assist candidate localization. A two-phase approach can first retrieve structurally or semantically similar versions and then qualify the relevant relationships using exact contracts, evidence, and dependency records. Similarity is a retrieval signal, not proof of ancestry.

Perspective-specific projections may organize changes by cost, accuracy, resource dependency, safety, or domain semantics. A projection should retain references to authoritative events so that its simplification does not destroy provenance. The preferred granularity is the coarsest sufficient for the current question under its quality and cost constraints.

## 10. Generational residual localization

A residual is an observed discrepancy between expected and actual behavior under a declared context. Repeated residuals among children may indicate a shared generation defect, but they may also originate from shared tools, data, validators, deployment conditions, or coincidental similarities.

A proposed diagnostic procedure is:

1. Record the residual and its observation context against the exact child version.
2. Localize the affected node, edge, or subflow using structural evidence.
3. Retrieve relevant differential bases, generation events, and resource dependencies.
4. Form competing explanations: local child defect, mother defect, shared resource defect, environmental change, or evaluator defect.
5. Select a controlled experiment that distinguishes these explanations at acceptable cost.
6. Record the result, uncertainty, and proposed repair target.
7. Qualify any resulting child, mother, or resource revision independently.

The lineage graph organizes candidate explanations; it does not establish causality. Controlled interventions, independent validation, and negative evidence are necessary to avoid attributing every correlated failure to a common mother.

This is the foundation for the generational learning loop developed in [FIU-008](FIU-008-Generational-Residual-Localization-and-Method-Learning.md).

## 11. Generational impact analysis and requalification

A change to a Mother FIU can affect future production without affecting already deployed children. A change to a shared runtime library can affect existing children even if their mother remains unchanged. These are different impact channels.

Impact analysis should traverse actual dependencies and applicable qualification policies. It may identify candidates for inspection, regeneration, regression testing, or deployment suspension. Historical descent alone is not sufficient to invalidate a child, and lack of descent does not guarantee immunity from a shared-resource defect.

Version pinning can preserve reproducibility while newer versions are evaluated. When a resource or validator is found defective, previous evidence may need to be marked stale or withdrawn within its affected scope. Historical records should remain available for audit; current eligibility is a separate state.

A mother update should not silently rewrite existing children or their provenance. Regeneration, migration, and promotion require explicit decisions and recorded evidence.

## 12. Shared resources and Delta-aware reuse

Mother and Child FIUs may share tool libraries, intermediate results, structural indexes, method templates, and qualification facilities. The lineage organization helps identify reuse candidates and understand how shared resources contributed to production.

Reuse requires compatibility checks on inputs, versions, context, Perspective, semantics, and access permissions. A cached intermediate result is reusable only when its validity conditions hold. A generation relationship does not automatically establish those conditions.

For a flow A -> B -> C -> D, a Delta to C may allow A and B to be reused while C and affected downstream results are recomputed. The actual dependency graph, including hidden state and side effects, determines the safe reuse boundary. In uncertain cases, conservative recomputation is preferable to an unjustified cache hit.

A useful child-specific resource may be promoted to family-level or cross-family sharing after qualification. Conversely, a shared resource may be specialized through a differential branch. Resource lineage and dependency records should preserve these changes without confusing them with method generation.

## 13. Illustrative event records

The following YAML is a conceptual record example, not a finalized schema or an implemented interface. Identifiers are illustrative; qualification decisions are hypothetical.

```yaml
artifacts:
  - id: mother-normalizer@1
  - id: mother-normalizer@2
  - id: child-window@1
  - id: child-window@2

events:
  - id: gen-001
    type: generation
    producers: [mother-normalizer@1]
    target: window-normalization-method
    candidates: [child-window@1]
    resources: [normalization-library@3]
    qualification_refs: [q-001]
  - id: delta-001
    type: differential
    bases: [child-window@1]
    outputs: [child-window@2]
    change: add-missing-value-policy
    evidence_refs: [res-001, q-002]
  - id: delta-002
    type: differential
    bases: [mother-normalizer@1]
    outputs: [mother-normalizer@2]
    change: generate-explicit-missing-value-policy
    evidence_refs: [res-001, res-002, q-003]
```

A production implementation would additionally require immutable artifact references, causal dependencies, authorization, event integrity, qualification scope, and explicit deployment state. The normative interfaces are deferred to [SPEC-005](../specs/SPEC-005-Generational-Lineage-and-Mother-Child-Relations.md) and [SPEC-008](../specs/SPEC-008-Delta-Aware-Reuse-and-Controlled-Evolution.md).

## 14. Bottom-up example: normalization method families

Consider a Mother FIU that generates normalization methods for different time-series windows. Its children use a common preprocessing library but differ in scaling and missing-data policies. This example is synthetic and is not a trading performance claim.

Two children fail on windows containing missing observations. One child is repaired locally by introducing an explicit missing-value policy. A diagnostic experiment then tests whether the shared generation template omitted the policy, whether the preprocessing library mishandled missing values, or whether the evaluator imposed an inconsistent requirement.

If controlled evidence supports a template defect, a differential update to the mother can introduce explicit missing-value policy generation. Newly generated children are tested on held-out window types. Previously deployed children remain pinned until a separate impact review determines whether migration is necessary.

The experiment records both lineages: local child repair, mother evolution, and new child generation. It also records shared resource versions. This separation permits comparison of local repair costs with the cost and benefit of improving production capability.

## 15. Comparative applications across four flow structures

| Domain | Differential event | Generational event | Useful shared evidence |
|---|---|---|---|
| Calling Paths / AI Coding | Replace a failing call or subflow | Produce a task-specific calling path | Tests, dependency analysis, execution traces |
| Method Learning | Revise a candidate selection policy | Generate a new application method | Counterexamples, qualification results |
| Market Informetrics | Revise framing or normalization | Generate a pattern-discovery method | Time-indexed observations, validation records |
| Trajectory Channel Intelligence | Change a channel selection or cross-section policy | Generate a navigation or channel-construction method | Geometric constraints, observed passages |

Common lineage semantics do not erase domain-specific requirements. Market experiments require temporal leakage controls; trajectory methods require geometric and physical validity; coding methods require execution and regression checks. The common architecture should preserve these differences through capability contracts and evidence policies.

## 16. LLM and Agent ecosystem integration

LLMs and agents can propose changes, generate methods, extract candidate flow structures, and assist in explaining residuals. Their observable artifacts and execution traces can be attached to explicit lineage events. An Agent Builder may serve as a candidate Mother FIU when its production capability is identifiable and independently evaluable.

An LLM-generated explanation of how a method originated is not authoritative provenance unless supported by records. A plausible inferred mother method should be labeled a hypothesis or a reconstructed candidate, not a historical fact. Agent traces may omit internal decisions or external state; their completeness should be documented.

Active distillation can test whether a candidate generation strategy extracted from LLM behavior produces useful methods on unseen tasks. Success would support the usefulness of the explicit strategy, not prove that the model internally uses the same lineage architecture. [FIU-016](FIU-016-LLM-as-a-Potential-Pioneer-of-Intelligence-Production.md) and [FIU-019](FIU-019-Agent-to-FIU-Distillation-and-Integration.md) develop these directions.

## 17. Collective learning and industrialized production

Dual lineages allow contributors to share not only a method but its transformation history, generation context, qualification evidence, and known residuals. This supports two complementary relay paths: improve an existing capability through differential evolution, or improve the capability that produces a family of methods through generational learning.

The four proposed leverage mechanisms are generation, learning, resource reuse, and composition. Lineage organization may reduce duplicated investigation, facilitate qualified reuse, and make production improvements transferable. It also imposes costs: record maintenance, indexing, evidence reconciliation, privacy protection, and coordination. The net advantage must be measured rather than assumed.

Industrial production analogies include engineering change records, bills of materials, process recipes, and product traceability. These are established engineering mechanisms, not inventions of FIU. The proposed research contribution is their integration with recursively generative intelligence capabilities and persistent method learning. Such integration may help turn isolated method discoveries into collectively improvable production processes.

## 18. MVP experiments and falsifiable hypotheses

A lightweight MVP can use immutable JSON or YAML records, a local graph index, versioned artifacts, and independent test scripts. It need not implement a distributed runtime or a universal lineage database.

Compare three record-organization conditions: ordinary version history and execution logs; explicit differential provenance; and coupled differential/generational provenance with resource references. Use the same generation mechanisms, task families, validators, and resource budgets to isolate the effect of organization. A separate ablation can evaluate resource reuse and mother learning.

| Repository hypothesis | Measurement | Evidence against expected advantage |
|---|---|---|
| H03 | Qualified child production cost across task families | Mother maintenance and qualification outweigh savings |
| H04 | Correct repair-target localization and held-out improvement | Shared residuals do not improve mother diagnosis |
| H05/H06 | Valid reuse rate, total recomputation and invalidation cost | Reuse overhead or stale results dominate |
| H07 | Cross-contributor transfer and integration effort | Lineage sharing adds cost without useful transfer |
| H10 | Quality-adjusted production productivity over successive rounds | No persistent improvement after total costs are counted |

Report diagnostic precision, missed impacts, false invalidations, time to locate a repair target, regression rates, storage and maintenance overhead, and qualified outputs per total cost. Use seeded defects with known causes for localization tests and held-out tasks for learning evaluation. Include cases where local repair is preferable to mother repair. No numerical performance results are reported in this paper.

## 19. Governance and limitations

Provenance may contain confidential prompts, proprietary code, personal information, or sensitive resource references. Collective learning should share only authorized artifacts and appropriately minimized evidence. A lineage reference is not an access grant. Child permissions must be independently constrained, and recursive production must have explicit termination and budget policies.

Event records can be incomplete, erroneous, or manipulated. Integrity checks and trusted evidence sources improve auditability but do not guarantee semantic truth. Corrections should preserve the original record where appropriate and append a superseding statement, subject to applicable deletion and retention requirements.

Relevant established comparison areas include version control, provenance graphs, build systems, incremental computation, software product lines, program synthesis, experiment tracking, and meta-learning. A systematic literature review remains necessary before making novelty claims. The architecture does not establish a unique path toward ASI or a correspondence to neural internal mechanisms.

## 20. Conclusion and relay invitation

Differential Lineage explains how an intelligence capability is transformed. Generational Lineage explains how an intelligence capability is produced. Their coupling allows a growing intelligence system to preserve both the history of its products and the history of its means of production.

The central principle is to preserve distinct relation semantics while enabling joint localization, qualification, resource reuse, and learning. A useful lineage architecture should help determine whether to repair a child, improve a mother, specialize a resource, or change an evaluator, without treating historical relationships as causal proof.

Contributors are invited to implement small versioned method families, test dual-lineage queries, introduce controlled defects, compare repair strategies, and publish counterexamples as well as successful results. The goal is not to accumulate provenance for its own sake, but to investigate whether provenance can become an active engineering resource for Collective Generational Learning and industrialized intelligence production.

### Repository navigation

- Previous: [FIU-006 — Mother–Child FIU and Recursive Generation](FIU-006-Mother-Child-FIU-and-Recursive-Generation.md)
- Next: [FIU-008 — Generational Residual Localization and Method Learning](FIU-008-Generational-Residual-Localization-and-Method-Learning.md)
- Specifications: [SPEC-005](../specs/SPEC-005-Generational-Lineage-and-Mother-Child-Relations.md), [SPEC-006](../specs/SPEC-006-Multi-Plane-Organization-and-Indexing.md), [SPEC-008](../specs/SPEC-008-Delta-Aware-Reuse-and-Controlled-Evolution.md), [SPEC-009](../specs/SPEC-009-Qualification-Evidence-and-Residual-Interfaces.md)
- Examples: [EX-005](../examples/EX-005-Mother-FIU-and-Child-Method-Family.md), [EX-006](../examples/EX-006-Generational-Residual-and-Mother-Method-Repair.md), [EX-008](../examples/EX-008-Delta-Aware-Recomputation-and-Resource-Promotion.md)
- Research: [Claims and Evidence](../research/CLAIMS-AND-EVIDENCE.md), [Testable Hypotheses](../research/TESTABLE-HYPOTHESES.md), [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

*Release preparation note: relative references follow the planned v0.1.0 repository structure. Figures and companion documents may be pending during sequential generation. All example records and scenarios are illustrative.*
