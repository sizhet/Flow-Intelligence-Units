# FIU-006 — Mother–Child FIU and Recursive Generation

**Research program:** Flow Intelligence Units (FIU)  
**Track II:** Generational Intelligence  
**Version:** v0.1.0  
**Status:** Proposed architecture and testable research hypotheses

## Abstract

The distinction between method generation and method application introduces a natural generational relationship between intelligence units. A Flow Intelligence Unit (FIU) may produce a method artifact that, after qualification and binding, becomes another FIU. The producing unit is called the Mother FIU and the produced unit the Child FIU, relative to a particular generation event. A child may itself generate further methods, making production capability a recursively organizable engineering object. This paper proposes a versioned, evidence-bearing architecture for such relationships, including shared tools and intermediate results, generational feedback, controlled proliferation, and collective learning. Its central hypothesis is that learning and sharing reusable generation capabilities may yield comparative advantages over independently discovering individual methods, provided that qualification, integration, maintenance, and governance costs remain controlled. The architecture is a research proposal, not evidence of an implemented industrial intelligence production system or of an equivalent internal mechanism in large language models.

![Proposed Mother–Child FIU architecture and recursive generation](../figures/Fig-006-Mother-Child-FIU-and-Recursive-Generation.png)

*Figure 6. Forward generation, backward learning, shared resources, and recursive generation. Conceptual architecture; arrows do not imply automatic qualification or demonstrated performance.*

## 1. From dual-level method intelligence to generational intelligence

[FIU-005](FIU-005-Dual-Level-Method-Intelligence.md) distinguishes the Method Generation FIU (MG-FIU) from the Application Method FIU (AM-FIU). The former organizes activities that propose and qualify methods; the latter organizes activities that apply methods to tasks. A Generative Method FIU (GM-FIU) is an application method whose capability includes dynamically producing plans, paths, actions, or other outputs. Being generated does not by itself make a method generative.

The distinction is more than a division of labor. It reveals a relation between two independently identifiable intelligence capabilities: one produces an artifact that may realize the other. Conventional software already exhibits related mechanisms in compilers, code generators, program synthesis, templates, and automated configuration. The research opportunity is to organize these mechanisms together with qualification, resource reuse, explicit lineage, and persistent method learning under a common capability abstraction.

A method can therefore be viewed both as a product of intelligence production and as a possible means of further production. The second role is conditional on its capability, not on its origin.

## 2. Definitions and relative roles

An Intelligence Unit (IU) is an identifiable, callable, composable, and evaluable organizational unit of intelligence capability. An FIU is an IU whose capability is realized through the organization, coordination, generation, execution, or evolution of interacting intelligence activities. Neither definition requires every unit to learn autonomously.

**Mother FIU (Generating FIU):** an FIU that participates as a producer in an identifiable generation event whose intended output is a method artifact capable of realizing another FIU.

**Child FIU (Generated FIU):** an FIU realized from an accepted generated artifact, with an explicit reference to its generation event. A candidate artifact is not automatically an accepted child.

**Generational relationship:** a directed, version-specific provenance relation established by a generation event between producing capabilities and a generated artifact or its realized FIU.

These are relative roles. An FIU can be a child in one event and a mother in another. A mother need not be more capable than its child in the child's application domain. A child can be highly specialized, deterministic, or externally maintained. Some methods have no recoverable explicit generating FIU; the architecture must represent unknown provenance rather than invent it.

Mother and child are engineering metaphors, not claims about biological reproduction, consciousness, agency, or autonomous survival. A generated method need not be executable code: it may be a qualified flow schema, a configuration, a decision procedure, or a composition of existing capabilities.

## 3. Generation as an explicit event

Let M_v denote a versioned generating FIU, T a target capability requirement, C a context, K a constraint set, and R a set of authorized resource references. A conceptual generation operation is:

```text
Generate(M_v, T, C, K, R) -> candidate artifacts A_1 ... A_n
Qualify(A_i, T, C, K, evidence policy) -> qualification decision
Bind(accepted A_i, deployment context) -> Child FIU instance
```

Generation, acceptance, and deployment are distinct events. A successful generation call does not establish correctness, fitness for deployment, or future applicability. Qualification may reject every candidate. A qualified artifact may remain archived without deployment, and deployment may require additional context-specific checks.

The generation event is a first-class research object. It records what was attempted, which version produced the candidate, which resources and assumptions were used, and how acceptance was determined. This permits later comparison of generation strategies rather than merely comparison of final outputs.

A minimal conceptual record is:

```yaml
generation_event_id: GE-001
producer_refs:
  - iu_id: MG-VALIDATION
    version: 0.1.0
requirement_ref: REQ-001
context_ref: CTX-001
constraint_ref: CON-001
resource_refs: [TOOL-001, DATA-SNAPSHOT-001]
candidate_refs: [ART-001, ART-002]
qualification_refs: [QUAL-001, QUAL-002]
accepted_artifact_refs: [ART-001]
realized_child_refs: []
status: qualified_not_deployed
```

This is an illustrative record, not the normative schema. [SPEC-005](../specs/SPEC-005-Generational-Lineage-and-Mother-Child-Relations.md) will define identifiers, lifecycle transitions, and integrity requirements. Sensitive inputs and restricted artifacts should be referenced under appropriate access controls rather than copied into public lineage records.

## 4. Recursive generation and production of production capability

A mother may generate a child that applies a method to an ordinary task. Alternatively, it may generate a child whose capability is method generation itself. The latter can become a mother in a subsequent event.

```text
M0: generation-architecture FIU
  -> M1: domain method-generation FIU
       -> C1: application method FIU
       -> C2: application method FIU
       -> M2: specialized method-generation FIU
            -> C3: specialized application method FIU
```

The labels describe roles in events, not a mandatory hierarchy. Recursion depth should be selected according to the task, expected reuse, qualification feasibility, and available resources. For an initial MVP, one generating level and one application level are sufficient. A bounded third level can later test whether generating a generator provides measurable value.

This yields a significant architectural possibility: production tools can themselves become products of intelligence production. A method for generating validation workflows, for example, can be generated, evaluated, versioned, and improved just as a validation workflow can. However, a generated generator must be qualified on its own output distribution, not merely on the success of one example child.

## 5. Composition recursion is not generational recursion

[FIU-004](FIU-004-Recursive-Composition-and-Multi-Granularity-Intelligence.md) describes recursive composition across node, sub-flow, and whole-flow granularities. A composite FIU may call other IUs without having generated any of them. Conversely, a mother can generate a child without including that child in its own execution graph.

| Relationship | Question answered | Example |
|---|---|---|
| Composition | What participates in this capability? | A workflow calls a parser. |
| Generation | What produced this method artifact? | A generator creates a validation workflow. |
| Differential evolution | From which prior version did this version evolve? | A threshold is revised by a controlled Delta. |
| Resource dependency | What resource is required or reused? | Several workflows share a parsed dataset. |

These relations must remain independently queryable. Conflating them would make impact analysis unreliable: a mother update is not necessarily a runtime dependency change, and a shared library update may affect unrelated families. [FIU-007](FIU-007-Differential-and-Generational-Lineages.md) develops the distinction between differential and generational lineages; [FIU-009](FIU-009-Multi-Plane-Organization-of-Intelligence-Units.md) develops the corresponding organizational planes.

## 6. Multi-source generation and lineage integrity

A method may be generated through cooperation among an LLM, a deterministic synthesis algorithm, a human designer, and a qualification workflow. A generation event can reference multiple producers and distinguish their roles, such as proposal, transformation, assembly, or selection. Mere resource provision or independent evaluation should not automatically confer producer status.

The event history should preserve version-specific provenance. A later mother version does not retroactively become the producer of earlier children. A child that is subsequently modified has a differential lineage in addition to its original generation lineage. Re-generation may create a new candidate or version; it does not silently overwrite an accepted child.

A graph of immutable generation events can be ordered by causal dependencies even when capability identities recur across generations. A cycle in a graph of reusable capability identities is therefore not necessarily a cycle in event provenance. Runtime recursive calls require separate termination and resource controls.

## 7. Forward generation and backward learning

The forward direction transforms requirements into candidate methods, qualifies them, and optionally realizes them as child FIUs. The backward direction collects application evidence, residuals, and counterexamples from child executions and uses them to investigate the generating capability.

```text
Mother FIU version v
    -> Generate -> Qualify -> Child family
    -> Application under explicit contexts
    -> Evidence and residual collection
    -> Cross-child comparison and localization
    -> Candidate Delta to mother or shared resource
    -> Independent comparative qualification
    -> Accept, branch, or reject mother version v+1
```

Feedback is not synonymous with learning. Learning requires a persistent, attributable change in a reusable capability, accompanied by evidence of its scope and consequences. Logging an error or adding a temporary prompt is not sufficient to establish persistent method learning.

A useful feedback record identifies the child version, task, context, expected behavior, observed behavior, evidence quality, resource versions, and candidate residual classification. Successful executions are also informative: they identify conditions under which the current generation strategy remains useful and provide regression cases for future changes.

## 8. Generational residual localization

When several children exhibit similar failures, a shared generation mechanism becomes a candidate explanation. It is not automatically the cause. Common failures can originate in shared data, tools, evaluators, environmental changes, or application assumptions.

A proposed localization procedure is to group residuals by relevant perspectives, compare successful and unsuccessful children, inspect common producer and resource references, and propose competing explanations. Two-Ways CCC and differential structures may support comparison and qualification. Controlled Delta Experiments (CDE) then vary one candidate mechanism where feasible, preserve unaffected conditions, and compare outcomes against controls.

Three intervention scopes should be considered: repair a local child, repair a shared resource, or repair the mother generation strategy. A fourth option is to change the qualification mechanism if it systematically accepts defective artifacts. The preferred intervention is the smallest adequately supported change that meets quality and cost constraints; a higher-level intervention is justified by evidence of a shared cause and expected wider benefit.

The detailed localization and learning procedure is reserved for [FIU-008](FIU-008-Generational-Residual-Localization-and-Method-Learning.md).

## 9. Shared resources as an engineering foundation

The mother–child relationship is particularly useful because related methods often require similar tools, representations, intermediate computations, test fixtures, and qualification procedures. A family can reuse these resources instead of rebuilding them independently.

The proposed Shared Resource Plane (SRP) is not a mandatory central repository or a claim that resources belong to the mother. It may be federated across professional IUs, external services, and domain repositories. A mother can provide resource references to children, while children can discover reusable resources that are later promoted to family or cross-family scope.

| Resource | Potential reuse | Required qualification |
|---|---|---|
| Tool library | Avoid duplicate implementation | Interface, version, permission, behavior |
| Intermediate result | Avoid repeated computation | Input identity, parameters, dependencies, freshness |
| Method artifact | Avoid repeated design | Capability scope and task compatibility |
| Evidence or test fixture | Reduce duplicated validation work | Evidence applicability and independence |
| Generation strategy | Avoid repeated method discovery | Unseen-task performance and generation cost |

Generational kinship does not automatically qualify reuse. Two unrelated FIUs may share a resource safely, while siblings may require incompatible versions or perspectives. Intermediate results must be invalidated when relevant dependencies change. Shared evidence cannot substitute for independent checks of new claims.

Resource promotion and specialization should themselves be learnable decisions. A child-specific parser may become a shared resource after independent tests; a shared parser may branch when a domain requires different semantics. [FIU-010](FIU-010-Shared-Resources-and-Intermediate-Result-Reuse.md) and [FIU-011](FIU-011-Resource-Promotion-Specialization-and-Growth.md) develop these mechanisms.

## 10. Generational leverage and comparative efficiency

The central economic hypothesis is that a reusable mother can amortize the cost of discovering, implementing, and improving generation capability across a family of useful children. This is not a universal advantage. Small families, heterogeneous tasks, costly verification, and frequent invalidation can make independent methods preferable.

For a matched task family, define a simplified cost model:

```text
Independent cost: C_I(n) = n * c_i
Generational cost: C_G(n) = F + n * c_g
```

Here F includes construction and qualification of the mother and shared resources; c_i is the average fully accounted cost of independently producing and maintaining a qualified child; c_g is the corresponding marginal cost under the shared architecture. All quantities must use comparable units and the same evaluation horizon. If c_i > c_g, break-even occurs at n >= F / (c_i - c_g), with integer rounding. Otherwise no positive family size guarantees an advantage under this model.

For illustration only, let F = 400 cost units, c_i = 100, and c_g = 35. Seven children are sufficient for nonnegative savings under the assumptions. At twenty children, the modeled costs are 2,000 and 1,100 units respectively. These are hypothetical numbers, not measurements. Actual experiments must include rejected candidates, independent validation, integration, coordination, invalidation, maintenance, and failures. Equivalent quality and coverage must be checked before interpreting cost savings.

Four leverage mechanisms are relevant: generational leverage from reusable production capability, learning leverage from shared feedback, resource leverage from shared assets, and composition leverage from reusable capability units. They interact and must not be counted repeatedly as independent savings.

## 11. Controlled proliferation and qualification

A mother may generate many candidates, but candidate count is not intelligence productivity. Useful proliferation requires diversity where it matters, bounded exploration, independent qualification, and evidence of incremental value. Redundant variants can consume resources without increasing capability coverage.

A generation policy should specify candidate budgets, admissible transformations, stopping conditions, duplicate detection, and escalation rules. Qualification should include positive cases, counterexamples, regression cases, and held-out tasks where applicable. Rejected candidates may be retained as learning evidence under appropriate storage and privacy policies, but must not be exposed as accepted methods.

Mother changes have potentially broad consequences. A candidate update should be tested on representative children and newly generated candidates before promotion. Existing accepted children remain version-pinned unless an explicit migration decision is made. Safety-critical defects may require suspension or revocation under a defined policy, rather than automatic replacement by unqualified successors.

## 12. Comparative examples across the four flow families

| Flow family | Candidate mother capability | Candidate child capability | Shared resources |
|---|---|---|---|
| Calling Paths | Generate task-specific coding and repair paths | A qualified repair workflow | AST, dependency graph, test harness |
| Method Learning | Generate candidate methods under constraints | A selected domain method | Candidate library, CDE runner, evidence store |
| Market Informetrics | Generate pattern discovery and qualification procedures | A pattern-specific analytical FIU | Framing, normalization, encoded observations |
| Trajectory Channels | Generate channel construction or selection procedures | A context-specific channel FIU | Alignment, cross-sections, spatial index |

These examples are proposed mappings, not demonstrations of identical computational semantics. Market experiments require temporal separation and controls against leakage; analytical pattern discovery does not establish trading profitability. Trajectory methods require geometric and feasibility checks that cannot be replaced by graph similarity. Coding methods require execution and regression tests. The common architecture should preserve these domain-specific qualification mechanisms.

## 13. Bottom-up example: a family of table validation methods

Consider a mother FIU that produces validation workflows for tabular datasets. Its inputs are a schema, domain constraints, and a target validation policy. Its shared resources include a parser, type checker, missing-value profiler, and test harness. Three child requirements concern inventory counts, sensor readings, and event records.

The mother composes reusable checks and generates domain-specific rules. Each child is independently tested on valid rows, malformed rows, boundary cases, and held-out examples. A shared parsing result can be reused only when the dataset snapshot and parsing configuration match. A sensor-specific range rule must not be inherited by an inventory child merely because both use numeric columns.

Suppose all three children mishandle an explicitly nullable field. The common failure suggests a shared cause. One experiment changes the mother's rule-generation template while keeping the parser fixed; another changes the parser while keeping the template fixed. Regression tests include both nullable and mandatory fields. If the template intervention consistently resolves the defect without regressions, a candidate mother update may be accepted. If the parser is responsible, repairing the mother would be misplaced.

A later experiment introduces a previously unseen schema family. The updated mother is evaluated on generation success, qualification cost, and transfer quality. This tests whether the repair improved generation capability rather than merely patching the original children. No results are asserted here; the scenario defines an experiment for implementation.

## 14. LLMs and implicit mother-method hypotheses

LLMs can produce diverse procedures, code, and plans from contextual requirements. This observable behavior motivates the hypothesis that reusable generation or composition capabilities may be learned implicitly. It does not establish that an LLM contains identifiable Mother FIUs or an internal generation graph corresponding to the proposed architecture.

A behavioral distillation experiment can collect methods generated for a task family, abstract a candidate shared generation strategy, express it as an explicit FIU, and test its ability to generate qualified methods for unseen tasks. Direct LLM generation and conventional workflow baselines should use comparable models, tools, task distributions, and budgets. Persistent improvement must be distinguished from in-context adaptation and rapid candidate production.

The explicit architecture may provide a complementary substrate for storing and improving distilled generation capabilities. Conversely, LLMs may help propose abstractions and alternative mother strategies. Both directions require qualification. [FIU-016](FIU-016-LLM-as-a-Potential-Pioneer-of-Intelligence-Production.md) and [EX-010](../examples/EX-010-LLM-Implicit-Mother-Method-Distillation-Lab.md) develop the research hypothesis and experiment.

## 15. Agent builders and open integration

An existing Agent Builder is a candidate implementation of a Mother FIU when it produces agent configurations or workflows with explicit capability contracts and generation records. An agent can be a child, a producer, a callable IU, or an orchestrator containing multiple FIUs. These roles are not interchangeable by definition.

Agent execution traces offer evidence of tool calls, state transitions, decisions, and outcomes. They can support extraction of reusable child methods and candidate generation strategies, but a successful trace alone does not establish a reusable method. Qualification across contexts remains necessary.

The objective is to inherit existing agent engineering rather than rebuild it. Adapters can expose identity, capability, version, resource dependencies, and evidence without forcing every framework to adopt a common runtime. The proposed integration becomes worthwhile only if portability, reuse, learning, or qualification benefits exceed adapter and governance costs.

## 16. Collective generational learning

Collective learning can operate at several scopes: sharing results, sharing application methods, sharing method families, sharing generation capabilities, and sharing methods for improving those generation capabilities. Higher scopes may offer wider leverage but also require stronger evidence and more careful coordination. They do not make lower scopes obsolete.

A distributed research community could contribute specialized mothers, children, shared resource libraries, independent qualification suites, and residual localization methods. Contributors need not share all raw data or adopt a centralized execution environment. Versioned contracts and appropriately scoped evidence can support collaboration while preserving domain specialization and access boundaries.

The research direction is to move from isolated discovery toward collectively accumulated production capability. Negative results, rejected generation strategies, and evidence of failed transfer are valuable contributions because they delimit where shared generation is not efficient. The comparative framework is developed in [FIU-012](FIU-012-Collective-Generational-Learning-and-Comparative-Leverage.md).

## 17. Industrialization and integration of intelligence production

The mother–child abstraction makes it possible to discuss method production in terms analogous to industrial production: reusable tools, standardized interfaces, process organization, quality control, lineage, and continuous process improvement. The analogy is an engineering guide, not a historical law or a claim that intelligent methods are interchangeable physical products.

A further research direction is the production of production architectures: generation capabilities that assemble, configure, and qualify other generation capabilities. Standardized IU contracts and recursive FIU composition may eventually support an intelligence design automation discipline inspired by electronic design automation. Semantic uncertainty, changing environments, and nondeterministic components make this substantially different from conventional circuit synthesis.

The long-term vision is not unrestricted self-reproduction. It is controlled improvement of the means of producing useful intelligence capabilities. Such a direction may contribute to future ASI research alongside other approaches, but no ASI capability or inevitable scaling trajectory is established by the proposed structure.

## 18. MVP protocol and falsifiable hypotheses

The initial MVP should use a bounded task family and an existing execution environment. Implement a versioned mother, a small set of independently qualified children, a shared tool library, and a generation-event log. Add residual feedback only after baseline generation and application behavior can be reproduced.

Compare four groups: direct LLM or independent method production; conventional agent or workflow generation; generation with reusable IU/FIU resources; and a growing mother–child architecture with persistent feedback. Where feasible, use ablations that isolate resource sharing from generational learning. Hold task distributions, acceptance criteria, tool access, and budgets comparable. Separate development, validation, and held-out evaluation tasks. Repeat stochastic runs and report uncertainty rather than only favorable examples.

| Hypothesis | Observable test | Evidence against the hypothesis |
|---|---|---|
| H03: generational leverage | Qualified output per total cost | No advantage after amortization and quality matching |
| H04: generational feedback | Held-out child performance after mother update | Improvement confined to previously observed children |
| H05: resource reuse | Total cost with and without qualified sharing | Invalidation or coordination costs exceed savings |
| H07: collective generation learning | Transfer across independently contributed task families | Negative transfer or integration overhead dominates |
| H10: production learning | Persistent improvement in qualified production productivity | More candidates without sustained quality-adjusted gains |

These are operationalizations of repository-level hypotheses, not new validated claims. Report success rates, coverage, total generation and qualification cost, integration effort, resource reuse, regression rates, and maintenance costs. A result that rejects a hypothesis for a particular task distribution is useful evidence about its applicability boundary.

## 19. Governance, limitations, and research boundaries

Recursive generation requires explicit authority boundaries. A child must not acquire broader permissions merely because its mother possesses them. Resource references require access checks, generated executable artifacts require appropriate isolation, and recursive calls require depth, time, and cost budgets. Deployment and promotion of high-impact capabilities should remain subject to independent qualification and appropriate human oversight.

A mother can amplify defects as efficiently as useful methods. Shared resources can create correlated failures, while common templates can reduce diversity and suppress alternative solutions. Version pinning, independent validators, branch preservation, controlled experiments, and rollback mechanisms are therefore central architectural requirements rather than optional additions.

The proposed architecture is specification-first. No empirical superiority, novelty over all existing synthesis or meta-learning systems, or correspondence to internal neural mechanisms is claimed. A systematic related-work review and reproducible experiments are required. Relevant comparison areas include program synthesis, generative programming, software product lines, incremental computation, meta-learning, workflow orchestration, and agent builders.

## 20. Conclusion and relay invitation

The Mother–Child FIU relationship provides a natural way to connect method generation, method application, recursive composition, resource sharing, and persistent method learning. Its value lies not in the metaphor itself but in making generation events, capability contracts, feedback, and comparative costs explicit and independently testable.

The central research proposition is that a method can be a product, a generation capability can be a means of production, and that means of production can itself become a qualified product and a learning object. Collective learning can then investigate not only which methods work, but which mechanisms reliably and efficiently produce useful methods.

Contributors are invited to implement small bounded generation families, publish reproducible comparisons, identify counterexamples, and explore interoperable resource and qualification contracts. The preferred next step is evidence-bearing engineering, not premature expansion into a universal runtime.

### Repository navigation

- Previous: [FIU-005 — Dual-Level Method Intelligence](FIU-005-Dual-Level-Method-Intelligence.md)
- Next: [FIU-007 — Differential and Generational Lineages](FIU-007-Differential-and-Generational-Lineages.md)
- Specifications: [SPEC-004](../specs/SPEC-004-Method-Generation-and-Application-Interfaces.md), [SPEC-005](../specs/SPEC-005-Generational-Lineage-and-Mother-Child-Relations.md), [SPEC-010](../specs/SPEC-010-Generational-Feedback-and-Collective-Learning.md)
- Experiments: [EX-005](../examples/EX-005-Mother-FIU-and-Child-Method-Family.md), [EX-006](../examples/EX-006-Generational-Residual-and-Mother-Method-Repair.md), [EX-007](../examples/EX-007-Shared-Tool-and-Intermediate-Result-Reuse.md)
- Research: [Claims and Evidence](../research/CLAIMS-AND-EVIDENCE.md), [Testable Hypotheses](../research/TESTABLE-HYPOTHESES.md), [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

*Release preparation note: relative references follow the planned v0.1.0 repository structure. Figures and companion documents may be pending during sequential generation. All numerical examples are illustrative unless explicitly accompanied by experimental evidence.*
