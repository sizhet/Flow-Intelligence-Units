# FIU-005 — Dual-Level Method Intelligence

**Flow Intelligence Units (FIU)**  
*From Comparative Flow Structures to Industrialized, Integrated, and Growing Intelligence Production*  
**Track II — Generational Intelligence | v0.1.0**  
**Status:** Proposed architecture and testable research hypotheses

![Dual-Level Method Intelligence](../figures/Fig-005-Dual-Level-Method-Intelligence.png)

*Figure 005. A generation-level FIU produces candidate method assets; qualified assets are bound to application-level FIUs. Application evidence returns to both levels. The diagram describes a proposed architecture, not an experimentally established capability.*

## Abstract

Method intelligence has at least two distinguishable roles: intelligence that produces methods and intelligence that applies methods to tasks. Conventional engineering already embodies this distinction in compilers, synthesis systems, optimization frameworks, reusable templates and software generators. This paper proposes a common FIU representation in which both roles become identifiable, callable, composable and independently evaluable intelligence units. A Method Generation FIU (MG-FIU) frames requirements, proposes candidate methods, qualifies candidates and archives accepted artifacts. An Application Method FIU (AM-FIU) binds a method to a task, executes or invokes it, evaluates outcomes and records evidence and residuals. A Generative Method FIU (GM-FIU) is an application-level specialization that dynamically generates plans, paths, actions or other task-level products. Generation and application are relative roles rather than immutable classes. The resulting architecture supports recursive generation, resource sharing, controlled evolution and collective learning of the mechanisms that produce methods. Its central hypothesis is that, under suitable task-family structure and qualification costs, learning reusable generation capabilities can yield greater cumulative utility than independently learning each application method. This hypothesis requires comparative experiments; neither industrialized intelligence production nor an internal equivalent in large language models is claimed to have been demonstrated.

**Keywords:** IU, FIU, method generation, application methods, generative methods, Mother–Child FIU, qualification, collective learning, intelligence productivity.

## 1. Motivation and research question

The comparative analysis in [FIU-002](FIU-002-Comparative-Analysis-of-Flow-Intelligence.md) identifies recurring distinctions across Calling Paths, Method Learning, Market Informetrics and Trajectory Channel Intelligence. Each domain contains not only a flow that solves a task but also activities that discover, construct or select the flow itself. These activities are frequently distributed across human engineering, search procedures, model inference and evaluation systems.

The research question is whether the generation activities can be organized as reusable intelligence capabilities in their own right. Instead of treating every successful method as an isolated discovery, we seek to represent the process that produces qualified methods, its reusable resources and the evidence that supports its continued improvement.

This is a demand-driven abstraction. A fixed method that already solves a stable problem cheaply may require no separate generator. A generation-level architecture becomes interesting when a family of tasks requires repeated method construction, adaptation or qualification.

## 2. Two roles of method intelligence

| Dimension | Method Generation FIU | Application Method FIU |
|---|---|---|
| Primary objective | Produce a suitable method asset | Solve a task using a method |
| Typical input | Task family, requirements, context, constraints | Task instance, method binding, observations |
| Typical output | Candidate or qualified method artifact | Task result, actions, predictions or decisions |
| Qualification | Fitness of generated method within declared scope | Correctness and utility of task outcome |
| Learning target | Generation strategy, search, qualification and organization | Application behavior, parameters, selection and local structure |
| Reusable resources | Templates, tools, prior methods, validators | Tools, intermediate results, domain data, execution resources |
| Residual | Failure to produce a suitable method | Failure or inefficiency in application |

The distinction is based on the output contract and evaluation target, not the implementation language, model family or degree of autonomy. Both roles may be implemented by deterministic software, LLM-assisted processes, human-assisted workflows or hybrid SI systems.

A generation FIU may use application FIUs as internal components. Conversely, an application FIU may call a generation FIU when no existing method is suitable. Such calls must have explicit budgets, termination conditions and authority boundaries.

## 3. Method Generation FIU (MG-FIU)

An MG-FIU is an FIU whose declared capability is to construct, adapt or assemble method artifacts for a specified class of requirements. Its output is not automatically a validated method.

A minimal logical organization is:

```text
Requirements + Context + Constraints
                  |
                Frame
                  |
          Generate Candidates
                  |
          Qualify / Reject / Revise
                  |
          Archive Qualified Assets
```

Framing identifies the task family, target utility, admissible resources, operational constraints and required evidence. Generation may involve retrieval, imitation, synthesis, composition, parameterization, search or controlled structural deltas. Qualification tests the candidate against independent criteria and records its scope and limitations. Archiving preserves the artifact, version, generation event and evidence references.

These are logical responsibilities rather than a mandatory linear pipeline. Candidate generation and qualification may alternate, run in parallel or recursively invoke subordinate FIUs. An implementation may combine several responsibilities in one IU, provided the evidence and decision boundaries remain inspectable.

An MG-FIU must be able to return a failure or abstention result. Producing a method regardless of evidence is not a successful generation contract.

## 4. Application Method FIU (AM-FIU)

An AM-FIU is an FIU that realizes an application capability through a method bound to a task context. A minimal logical organization is:

```text
Task + Observations + Qualified Method Reference
                         |
                 Localize / Select
                         |
                   Bind / Execute
                         |
                  Evaluate Outcome
                         |
                Evidence + Residual
```

Localization identifies a suitable method and its applicable scope. Binding resolves concrete parameters, resources and permissions. Execution performs the declared computation or coordinates subordinate IUs. Evaluation compares the observed result with task requirements and records residuals.

An application method can be static, adaptive or generative. It need not update itself during execution. A fixed numerical algorithm wrapped in a capability contract can be an IU; an application flow coordinating several such algorithms can be an AM-FIU.

Application success is distinct from generation success. A method that passed a finite qualification suite may fail under distribution shift. The application record therefore preserves the exact method version, task context and resource versions used.

## 5. Generated methods versus generative methods

The terms *generated* and *generative* describe different properties.

- A **generated method** has a recorded generation origin. It may be a fixed algorithm or a static workflow.
- A **generative method** dynamically constructs task-level products, such as plans, paths, action sequences or candidate solutions.
- A **Generative Method FIU (GM-FIU)** is an AM-FIU with such a generative application capability.

For example, a generator may produce a fixed sorting workflow. That workflow is a generated AM-FIU, but its sorting behavior does not necessarily constitute a GM-FIU. A route-planning FIU that dynamically constructs routes is a GM-FIU, whether its implementation was manually authored or generated.

If a GM-FIU produces reusable method artifacts rather than only task-level products, it may also satisfy an MG-FIU contract from another perspective. Role assignment is relative to the declared output and evaluation boundary. The architecture does not require disjoint runtime object classes.

## 6. The method artifact as the inter-level interface

Generation and application should communicate through an explicit artifact rather than an undocumented transfer of prompts, mutable state or assumptions. A method artifact may be executable code, a flow schema, a rule set, a parameterized template, a model reference or a hybrid specification.

The following illustrative record is not a normative schema:

```yaml
method_id: example.method.family.a
version: 0.1.0
capability_contract_ref: example.contract.a
artifact_kind: flow_schema
artifact_ref: example.artifact.a
origin_event_ref: example.generation.event.001
applicability_scope_ref: example.scope.a
resource_dependencies:
  - example.tool.v1
qualification:
  status: candidate
  evidence_refs: []
limitations:
  - independent qualification pending
```

A candidate artifact is not authorized for production application merely because it exists. Qualification must establish the applicable scope, acceptance criteria and permitted deployment conditions. A sandbox experiment may explicitly permit candidate execution without granting broader qualification.

The artifact interface allows generation and application implementations to evolve independently. It also enables a human engineer, conventional synthesis engine or LLM to produce compatible artifacts without sharing an identical runtime.

## 7. Independent qualification and evidence

Qualification is a central boundary between method production and method use. A generator's confidence or self-evaluation is not sufficient evidence of method validity. Where feasible, qualification should use independent tests, counterexamples, held-out tasks, deterministic checks or domain-specific review.

Qualification is conditional: it attaches to a version, scope, perspective, evidence set and acceptance policy. Evidence from a previous version may be reused only when dependency and impact analysis justify its relevance. A failed qualification should preserve useful counterexamples rather than silently discard them.

The application layer provides a second source of evidence. Its outcomes may confirm, narrow or challenge the original qualification. A serious residual can trigger suspension or requalification without automatically invalidating every related method.

The proposed qualification interfaces are developed in [SPEC-009](../specs/SPEC-009-Qualification-Evidence-and-Residual-Interfaces.md).

## 8. Dual-level feedback and residual localization

```text
MG-FIU ---- candidate / qualified artifact ----> AM-FIU
   ^                                               |
   |                                               v
Generation learning <--- qualified feedback --- Application evidence
   |                                               |
   +--- controlled generation delta                +--- local method delta
```

An application residual may originate in the application method, its binding, the environment, a shared resource, the evaluator or the generation mechanism. It is therefore incorrect to infer a mother-level defect solely from a child-level failure.

A useful diagnostic procedure is to reproduce the residual, identify affected method versions, compare related applications, inspect common dependencies and propose competing causal hypotheses. Controlled Delta Experiments can then distinguish local repair from shared generation repair. Changes should be reversible where feasible and evaluated against unaffected tasks as well as the triggering counterexample.

This establishes two learning targets: improvement of an individual application method and improvement of the process that produces a family of methods. The latter may have greater reach but also a larger potential failure impact.

## 9. From dual levels to recursive generation

A generation method is itself a method. It may therefore be represented as an IU or FIU, evaluated, modified and generated by another FIU. This observation provides a natural structural recursion:

```text
Higher-order generation FIU
          | produces
          v
Method Generation FIU
          | produces
          v
Application Method FIU
          | produces
          v
Task-level result
```

The first two arrows represent generation of method capabilities; the final arrow represents application output. These relationships must not be conflated with composition or ordinary calling. A generated FIU can contain independently authored IUs, and multiple generation sources can contribute to one artifact.

Mother and Child denote relative roles in a recorded generation event, not intelligence ranks. A child may later become a mother. The MVP requires only two explicit method levels; higher-order generation is an extension, not a prerequisite.

Recursive generation must have bounded depth, resource budgets, acceptance gates and stopping conditions. Self-modification of permissions, evaluators or deployment authority is outside the default generation contract.

The lineage model is developed in [FIU-006](FIU-006-Mother-Child-FIU-and-Recursive-Generation.md) and [FIU-007](FIU-007-Differential-and-Generational-Lineages.md).

## 10. Comparison across four flow families

| Domain | Generation-level capability | Application-level capability | Example feedback |
|---|---|---|---|
| Calling Paths | Construct or adapt a calling path | Execute the path to solve a task | Failed call, unnecessary step, violated dependency |
| Method Learning | Propose and qualify a method | Apply the accepted method | Counterexample, cost or transfer residual |
| Market Informetrics | Generate candidate pattern detection or decision methods | Detect patterns or issue bounded decisions | Out-of-sample error, regime shift, transaction cost |
| Trajectory Channels | Construct channel-selection or trajectory-generation methods | Localize, select or generate a trajectory | Constraint violation, geometric residual, failed passage |

The common distinction does not erase domain semantics. Market qualification requires temporal separation and leakage controls. Trajectory qualification may require continuous geometric and dynamic constraints. Calling paths may require state and dependency checks. Method-learning experiments require controlled candidate comparisons.

The FIU abstraction organizes these responsibilities; it does not replace the specialized computations that realize them.

## 11. Shared resources and production leverage

Generation and application can share tools, method libraries, intermediate results, structural indexes and evidence. Related child methods may reuse a common framing or preprocessing stage rather than recompute it independently. A generation FIU can also reuse application-derived evidence when constructing future candidates.

Generational kinship is not sufficient to authorize reuse. Resource identity, version, input semantics, perspective, dependencies, permissions and validity must be checked. Unrelated FIUs may share a resource when those conditions hold.

A shared resource can originate in a mother FIU, a child FIU or an external professional IU. A useful local resource may be promoted after qualification; a common resource may be specialized for a narrower task family. Resource organization is thus itself a potential learning target.

The three-plane organization and Delta-aware reuse mechanisms are developed in [FIU-009](FIU-009-Multi-Plane-Organization-of-Intelligence-Units.md) and [FIU-010](FIU-010-Shared-Resources-and-Intermediate-Result-Reuse.md).

## 12. Worked example: generating data-validation methods

Consider a family of tabular data-validation tasks. A conventional baseline independently constructs a validation workflow for each schema. An MG-FIU instead receives a schema, declared constraints and test requirements, retrieves reusable validation IUs, assembles a candidate workflow and qualifies it against generated and independently authored test cases.

Child A validates numeric ranges and missing values. Child B validates categorical membership and cross-field dependencies. Child C validates timestamps and ordering. All three can share parsing tools and test infrastructure; only compatible intermediate results are reused.

Suppose Child B fails on a nullable categorical field. The failure may be local to its binding, or it may reveal a common generation rule that incorrectly treats optional fields as mandatory. The experiment first tests the local hypothesis, then checks whether the same generation rule affects other children. A controlled mother-level delta modifies the rule, generates a new candidate and requalifies the affected family.

The old child versions remain traceable. Unaffected children need not be regenerated merely because a new mother version exists. This example illustrates the intended distinction between application repair, generation repair and dependency-aware requalification. It is a proposed experiment, not a report of measured performance.

## 13. Comparative efficiency and break-even conditions

Let N be the number of required methods, c_i the total cost of independently constructing and qualifying method i, G the cost of constructing the shared generator, g_i the marginal cost of producing and qualifying child i, and M the additional maintenance and integration cost of the shared architecture. All costs must use comparable units or a declared conversion policy.

```text
Independent cost = sum(c_i)
Generation architecture cost = G + sum(g_i) + M
```

The shared architecture has a cost advantage only when the second quantity is smaller at comparable qualified utility and risk. If methods are heterogeneous, qualification dominates costs, or the generator introduces correlated defects, the advantage may disappear.

An experiment should report accepted and rejected candidates, generation and validation costs, resource reuse, maintenance, held-out performance and uncertainty. Rejected candidates and failed generator updates count toward total cost. The relevant denominator is qualified useful output, not raw candidate count.

This is the engineering meaning of generational leverage. It is a conditional research hypothesis rather than an assumed scaling law.

## 14. Collective learning at the generation level

Collective learning can exchange results, individual methods, method families, generation capabilities and methods for improving those capabilities. Sharing a generation FIU may allow multiple participants to construct locally appropriate methods without independently rediscovering the same production strategy.

A distributed research group can contribute domain-specific application evidence, independent validators, resource libraries or generation deltas. The shared artifact should include enough provenance and scope information for another group to requalify it. Sensitive raw data need not be centralized; appropriately scoped residual descriptions and reproducible test cases may suffice.

The objective is not universal standardization. It is to discover where shared generation capabilities provide measurable comparative advantage while preserving independent exploration, specialized methods and alternative generators.

## 15. LLMs and Agent systems as implementation sources

LLMs can propose methods, code, workflows and candidate abstractions. Agent builders can assemble tools, prompts and execution policies. Both are plausible sources of MG-FIU implementations. Existing agents can also serve as application FIUs or provide execution evidence from which candidate FIUs are distilled.

The hypothesis that LLMs implicitly learn reusable method generation mechanisms is distinct from the observation that they generate methods. Behavioral experiments can test transfer to unseen task families and the utility of explicit extracted generators. They cannot, by themselves, establish that the model internally implements a Mother–Child FIU architecture.

An execution trace is evidence of behavior, not automatically a reusable method. Distillation must extract a candidate contract, dependencies and decision structure, followed by independent qualification. Persistent learning requires a durable update to a reusable capability or resource; rapid in-context adaptation alone does not establish it.

## 16. MVP experiment design

The first experiment should use a bounded task family with reproducible validators, such as the data-validation example. Compare four groups: independent method construction, a fixed reusable template, a fixed MG-FIU with shared resources, and an MG-FIU improved through controlled feedback. Use comparable model access, task distributions, tool permissions and total budgets.

Separate development tasks from held-out evaluation tasks. Freeze the evaluation policy before comparing groups. Record generation events, candidate artifacts, acceptance decisions, application evidence, resource use and all attempted deltas. Repeat across task samples or random seeds where applicable.

Ablate resource sharing and mother-level learning separately to distinguish their contributions. Report failures and negative transfer as well as successful production. A fixed template may outperform the more elaborate architecture; that outcome is informative and should constrain future design.

Acceptance requires reproducible evidence of method validity and a measurable benefit on the declared objective, not merely a more elaborate architecture. The MVP does not require an autonomous meta-generator, universal runtime or physical hardware integration.

## 17. Research hypotheses and falsification

This paper contributes to the repository-wide hypotheses H03–H08 and H10.

| Hypothesis | Evidence sought | Result that weakens the claim |
|---|---|---|
| H03 | Lower qualified generation cost for related tasks | Independent methods remain cheaper at matched utility |
| H04 | Shared residuals improve future child methods | Mother updates do not transfer or cause regressions |
| H05–H06 | Valid resource reuse and local recomputation reduce cost | Invalidation and verification overhead erase savings |
| H07 | Shared generators improve collective learning efficiency | Sharing individual methods performs equally well or better |
| H08 | Extracted generation strategies transfer to unseen tasks | Apparent transfer disappears under leakage and baseline controls |
| H10 | Repeated feedback improves qualified production productivity | Productivity stagnates or declines after full cost accounting |

These tests concern bounded implementations and task families. Positive results would support the corresponding engineering claims within their tested scope, not prove universal intelligence production laws or a pathway to ASI.

## 18. From method generation to industrialized intelligence production

The dual-level architecture changes the engineering object of interest. A method is a product, while a generation capability is a means of producing such products. Once that capability becomes an explicit method artifact, it too can be composed, qualified, shared and improved.

The industrial analogy is useful because standardized interfaces, shared tools, reusable intermediate products and quality control can reduce marginal production cost. It is limited because intelligence capabilities are often context-dependent, stochastic and difficult to verify. Production scaling must therefore be accompanied by qualification, governance and resource-control scaling.

The longer-term research direction is not merely automated production of methods, but learning and evolving the organization that produces them. Integrated intelligence architectures and Intelligence Design Automation are prospective extensions of this idea. They are not established outcomes of the present specification.

## 19. Research boundaries and open questions

The architecture does not require every IU to learn, every method to have an explicit mother, or every task to use a generator. Human-authored methods, external algorithms and existing workflows remain valid components. Generation provenance may be unknown or multi-source and should be recorded accordingly.

Open questions include how to select the correct generation granularity, how to distinguish genuine generation learning from template reuse, how to qualify transferred evidence, how to detect correlated family defects and how to allocate resources between local application repair and mother-level improvement. Another question is whether the overhead of explicit contracts and lineage tracking is justified for short-lived or low-value tasks.

Related work in program synthesis, compilers, AutoML, meta-learning, hierarchical planning, workflow systems and agent orchestration must be compared systematically before making novelty or superiority claims. This paper provides a proposed integration perspective rather than a comprehensive literature review.

## 20. Conclusion and relay invitation

Dual-Level Method Intelligence separates the production of methods from their application without treating them as fundamentally different computational substrates. Both can be represented as FIUs, and the generation capability can itself become a method-learning target. The artifact interface, independent qualification, application feedback and shared resources provide concrete engineering handles for recursive generation and collective learning.

The central research opportunity is to move from sharing useful methods to sharing and improving the intelligence that produces useful methods. Contributors are invited to implement bounded generators, supply independent qualification suites, investigate failure cases, compare resource-sharing strategies and test whether generation-level learning yields measurable cumulative advantages.

The next paper develops the Mother–Child relationship as an explicit generational organization rather than an implicit consequence of method production.

## Repository navigation

- Previous: [FIU-004 — Recursive Composition and Multi-Granularity Intelligence](FIU-004-Recursive-Composition-and-Multi-Granularity-Intelligence.md)
- Next: [FIU-006 — Mother–Child FIU and Recursive Generation](FIU-006-Mother-Child-FIU-and-Recursive-Generation.md)
- Engineering interface: [SPEC-004](../specs/SPEC-004-Method-Generation-and-Application-Interfaces.md)
- Example: [EX-002](../examples/EX-002-Method-Learning-and-Generative-Method-FIU.md)
- Example: [EX-005](../examples/EX-005-Mother-FIU-and-Child-Method-Family.md)
- Research: [Testable Hypotheses](../research/TESTABLE-HYPOTHESES.md), [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

*Repository links follow the planned v0.1.0 structure. Some referenced assets may not yet exist during incremental authoring.*
