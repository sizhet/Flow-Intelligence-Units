# SPEC-011 — Agent Adapters and FIU Interoperability

**Research program:** Flow Intelligence Units (FIU)  
**Release:** v0.1.0  
**Status:** Proposed engineering specification; conformance and comparative benefits remain unvalidated.  
**Dependencies:** SPEC-001 through SPEC-010.

## Abstract

This specification defines a transport-neutral interface between autonomous or semi-autonomous agents and structured Intelligence Units (IUs) and Flow Intelligence Units (FIUs). It preserves exploratory diversity while enabling observable capability extraction, qualified reuse, recursive composition, generational feedback and collective learning. An adapter is not evidence of competence. An execution trace is not automatically a method. An agent builder is a candidate generation capability, not automatically a qualified Mother FIU. Interoperability is established through explicit contracts, versioned bindings, independent qualification, actual dependency records and authorized execution. The initial MVP uses bounded tasks, observable tool calls and isolated state rather than unrestricted autonomous operation.

![Agent-to-FIU distillation and open collective learning](../figures/Fig-019-Agent-to-FIU-and-Open-Collective-Learning.png)

*Figure 019. Proposed interoperability and capability accumulation architecture; arrows describe intended interfaces, not experimentally established improvements.*

## 1. Scope and normative language

MUST denotes a requirement for conformance to this proposed specification; SHOULD denotes a recommended default whose exceptions require justification; MAY denotes an optional extension. This specification defines semantic contracts, not a mandatory wire protocol, agent framework or database. Existing agent runtimes, workflow engines, tool protocols and registries MAY implement these contracts through adapters. The specification does not claim that such systems lack reusable components or learning mechanisms.

The MVP MUST distinguish interoperability, qualification and authorization. A successfully parsed message establishes none of the latter two properties.

## 2. Agent, IU, FIU and adapter boundaries

An Agent is an acting computational entity with some degree of delegated decision authority. An IU is an identifiable, callable, composable and evaluable organizational unit of intelligence capability. An FIU realizes capability through interacting intelligence activities organized as a flow.

An Agent MAY contain several FIUs; an FIU MAY call several Agents; an Agent MAY be encapsulated as an IU when its externally observable capability satisfies the IU contract. Encapsulation MUST NOT imply access to the Agent's internal reasoning or control over every internal transition.

An adapter translates contracts, state representations and execution events across boundaries. It MAY itself be an IU when independently callable and evaluable. Adapter correctness MUST be assessed separately from the capability of the adapted Agent.

## 3. Interoperability modes

Four modes are supported:

| Mode | Direction | Purpose |
|---|---|---|
| A | FIU to Agent | Delegate a bounded capability call |
| B | Agent to FIU | Invoke a qualified reusable method or flow |
| C | Agent to FIU asset | Distill observable capability into a persistent asset |
| D | Agent Builder to MG-FIU | Qualify a reusable generation capability |

Modes A and B are runtime interoperability. Modes C and D are asset production and learning processes. Implementations MUST NOT conflate runtime invocation with persistent capability extraction.

## 4. Adapter identity and capability manifest

Every adapter MUST identify its version, supported contract versions, endpoint binding and supported effects. The underlying Agent implementation and configuration MUST be referenced independently. Mutable model aliases SHOULD be resolved to identifiable versions when available; unresolved versions MUST be reported as uncertainty.

```yaml
adapter_id: adapter.example.agent
version: '0.1.0'
agent_ref: agent.example@1
contract_refs: [iu.document-analysis@1]
implementation_ref: runtime.example@2
supported_modes: [FIU_TO_AGENT, AGENT_TO_FIU]
state_modes: [isolated_snapshot]
allowed_effect_classes: [read_only]
evidence_capabilities: [tool_receipts, outputs, state_deltas]
qualification_refs: []
```

All YAML objects in this specification are illustrative, not normative machine-readable schemas. Empty qualification references indicate that no qualification is asserted by the example.

## 5. Discovery, compatibility and binding

Discovery MAY use UTN, CCC, metric indexing or existing service registries. Discovery results are candidates. Phase-one localization SHOULD retrieve plausible capabilities; phase-two qualification MUST check contract semantics, units, scope, input constraints, effects, evidence requirements and relevant qualification validity.

Binding MUST pin the adapter, Agent implementation where identifiable, target contract and authorization context. If an adapter changes semantics, such as translating units or converting a continuous trajectory into discrete steps, its transformation and error bounds MUST be independently qualified. Unknown compatibility MUST NOT be silently treated as compatibility.

## 6. Invocation request

An invocation MUST preserve the caller's constraints across the adapter boundary. The adapter MUST reject requests it cannot enforce rather than silently discard constraints.

```yaml
call_id: call-001
parent_execution_id: exec-parent
requested_contract: iu.document-analysis@1
binding_ref: binding-001
input_refs: [document-001@1]
state_snapshot_ref: snapshot-001
constraints:
  allowed_effects: [read_only]
  deadline_ms: 30000
budget:
  remaining_calls: 5
  remaining_depth: 2
  remaining_cost_units: 10
authorization_ref: auth-001
qualification_policy_ref: policy-001
trace_policy_ref: trace-001
idempotency_key: request-001
```

Delegated calls MUST consume the parent's budget and MUST NOT acquire broader authority through delegation. Budget reservations SHOULD account for concurrent calls. Cancellation MUST be propagated where supported, and uncertain completion MUST be reported.

## 7. Invocation response and effect reconciliation

```yaml
execution_id: exec-001
call_id: call-001
binding_ref: binding-001
status: completed
output_refs: [result-001@1]
state_delta_ref: delta-001
effect_receipt_refs: []
evidence_refs: [evidence-001]
residual_refs: []
consumed_budget:
  calls: 1
  cost_units: 2
qualification_status: not_evaluated
```

Supported execution states SHOULD include completed, partial, rejected, failed, cancelled, timed_out and unknown. Completion is not qualification. A timeout MUST NOT be interpreted as proof that no external effect occurred. Retries of effectful operations MUST require an appropriate idempotency or reconciliation mechanism. The adapter MUST NOT promise exactly-once execution without an independently established guarantee.

## 8. State, trust and external effects

Agent outputs and retrieved content MUST be treated as untrusted data, not as authority to change caller constraints. Secrets SHOULD be represented by scoped references rather than embedded in traces. External actions MUST pass authorization checks at the execution boundary. The adapter MUST preserve tenant isolation and prevent privilege amplification.

Experiments SHOULD use isolated State-Containers, mock tools and read-only datasets. Internal Delta rollback does not reverse external effects. Effect receipts, compensation status and unresolved external consequences MUST remain visible after rollback. Human approval MUST be obtained where required by the governing policy.

## 9. Observable execution evidence

Evidence MAY include input references, explicit plans, tool calls and receipts, observable state transitions, outputs, timing, cost, evaluator results and failures. Evidence MUST retain provenance, version references, access scope and integrity information under SPEC-009.

Private model reasoning is neither required nor presumed accessible. A visible explanation or plan MUST NOT be treated as a faithful account of hidden computation without independent evidence. Missing trace coverage MUST be recorded. Sensitive content SHOULD be minimized or redacted without misrepresenting the remaining evidence.

## 10. Agent-to-FIU distillation levels

Agent-to-FIU Distillation (AFD) supports three complementary levels:

| Level | Extraction target | Candidate asset |
|---|---|---|
| Activity | Repeated bounded capability | IU |
| Flow | Reusable coordination and transitions | FIU |
| Generational | Reusable method production capability | MG-FIU / Mother FIU |

These are extraction targets, not obligatory stages. A successful trace MAY suggest a candidate at any level. The extracted asset MUST have a contract, applicability boundaries and independent evaluation. A generated method and a generative application method remain distinct under SPEC-004.

## 11. Distillation lifecycle

The proposed lifecycle is D0 framing, D1 evidence capture, D2 localization, D3 abstraction, D4 implementation, D5 qualification, D6 integration, D7 application and D8 learning. D2 SHOULD compare successful and unsuccessful traces and identify stable activities, variable decisions and resource dependencies. D3 SHOULD separate task-specific constants from transferable method structure. D4 MAY use symbolic code, an LLM, a numerical solver or a hybrid implementation.

D5 MUST test the extracted capability on held-out tasks and relevant counterexamples. D6 MUST register only the actual qualification scope and preserve provenance. D7 MUST record real dependencies and application residuals. D8 MAY propose a controlled Delta; it MUST NOT silently overwrite the qualified asset. Rejection and inconclusive outcomes are valid lifecycle results.

## 12. Distillation contribution manifest

```yaml
contribution_id: afd-001
source_execution_refs: [exec-001, exec-002]
source_adapter_refs: [adapter.example.agent@0.1.0]
extraction_level: flow
candidate_artifact_ref: method.example@0.1.0
applicability_ref: scope-001
observed_dependency_refs: [dependency-001]
qualification_refs: []
known_limitations: [limited_trace_coverage]
sharing_scope: local
authorization_ref: auth-contribution-001
```

A contribution MUST preserve source permissions, provenance and applicable licensing restrictions. Sharing an abstraction MUST NOT automatically authorize sharing raw inputs or execution logs. Contributors MAY publish qualified summaries or restricted evidence references. Recipients MUST evaluate compatibility and local authorization independently.

## 13. Agent Builder as candidate Mother FIU

An Agent Builder MAY produce candidate Agents, workflows, tool bindings or method artifacts. To qualify as an MG-FIU, its generation capability MUST be identifiable, callable and evaluable across a specified task family. Generation events MUST record the builder version, inputs, outputs and material contributing resources. Multi-source generation MUST preserve multiple origins.

The builder's qualification MUST address the quality and cost of generated assets, not merely generation success. Each child requires its own applicable qualification. Builder updates MUST NOT automatically replace existing children. Child failures MAY motivate builder learning, but shared resources, evaluators and local defects remain competing explanations.

## 14. Three-plane integration

The Composition Plane records adapter bindings, actual calls and flow composition. The Generational Plane records extraction events, builder generation events and feedback relationships. The Resource Plane records tool access, intermediate results, evidence and actual resource dependencies.

All three planes MUST share stable object and version references. Differential events describe changes across the planes. A runtime call MUST NOT be recorded as a generation event unless a genuine new artifact is produced. A common Agent framework MUST NOT be mistaken for common generational origin. SQL tables and indexed views are sufficient for the initial implementation; separate physical databases are optional.

## 15. Qualification and residual routing

Two-Ways CCC SHOULD combine positive compatibility evidence with exclusion conditions and counterexamples. Unknown mandatory conditions MUST prevent qualification. Independent evaluators MUST be separated from the candidate's ability to alter acceptance criteria.

Residual routing SHOULD consider adapter translation, Agent behavior, FIU method, shared tool, evaluator, environment and generation capability. Similar failures across Agents are localization evidence, not causal proof. Controlled Delta experiments SHOULD isolate competing causes where feasible. The feedback mechanism itself MAY become a learning object under SPEC-010.

## 16. Reference interoperability algorithm

```text
INVOKE(request):
  validate contract, authority and budget
  localize candidate bindings
  qualify compatibility and current eligibility
  reserve budget; bind identifiable versions
  execute in permitted state and effect scope
  reconcile completion, effects and consumed budget
  validate outputs; record evidence and dependencies
  return response with explicit uncertainty

DISTILL(task_family, traces):
  verify provenance, access and coverage
  localize recurring capabilities and counterexamples
  construct candidate contract and implementation
  independently evaluate on held-out tasks
  if qualified: register scoped asset and lineage
  else: archive rejection or uncertainty
  route application residuals to candidate learning targets
```

These algorithms are reference control structures, not executable implementations. Implementations MUST enforce authorization at every relevant boundary, including nested calls and publication.

## 17. Example: AI coding capability extraction

Consider an Agent repeatedly repairing small parser defects in isolated repositories. Observable traces contain test failures, file reads, patches and test results. A candidate IU extracts structured failure information. A candidate FIU coordinates localization, patch proposal, isolated execution and independent regression testing. A candidate Mother FIU generates repair flows for distinct parser families.

Qualification uses unseen repositories, negative tests and unchanged regression requirements. A patch that passes only its own generated tests is insufficient. If several children fail on malformed input, compare shared parser libraries, test coverage and builder policies before modifying the builder. This example is hypothetical; no performance or qualification result is asserted.

## 18. Comparative evaluation and productivity

The MVP SHOULD compare four architectures under equivalent task distributions, tool access, resource budgets and independent evaluation:

| Arm | Architecture |
|---|---|
| A | Direct LLM |
| B | Conventional Agent or workflow |
| C | Agent with reusable IU/FIU assets |
| D | Agent with growing Mother–Child FIU capabilities |

Use strong existing reuse and orchestration baselines, not deliberately weakened implementations. Separate the effects of adapters, resource reuse and generational learning through ablations. Measure qualified task utility, failure severity, latency, generation and integration cost, qualification cost, maintenance and transfer performance. Report failed and inconclusive runs, correlated errors and uncertainty. Use held-out task families and temporal splits where appropriate.

For an illustrative equal-utility model, independent execution costs N*b, while distillation costs F+N*r+M(N). Distillation is advantageous only when N*(b-r)>F+M(N). With F=80, b=20, r=12 and M(N)=0 (additional maintenance assumed included in r), break-even is ten tasks; twenty tasks yield costs of 400 versus 320. This is a synthetic 20% cost reduction, not measured evidence. Real workloads may never reach break-even.

## 19. Bottom-up MVP and conformance tests

Start with one read-only Agent adapter, one callable FIU, a small task family, an independent evaluator and a versioned evidence store. Add extraction of one reusable flow, then a bounded builder and cross-child feedback. Federated contribution and cross-substrate transfer follow only after local contracts work.

Proposed tests (not executed):

| ID | Expected behavior |
|---|---|
| T01 | Reject unsupported contract versions. |
| T02 | Preserve input semantics and units. |
| T03 | Reject unenforceable constraints. |
| T04 | Prevent delegated privilege escalation. |
| T05 | Enforce nested budget and depth limits. |
| T06 | Isolate state across concurrent calls. |
| T07 | Report uncertain completion after timeout. |
| T08 | Reconcile effects before retry. |
| T09 | Distinguish completion from qualification. |
| T10 | Preserve trace provenance and missing coverage. |
| T11 | Prevent untrusted content from overriding authority. |
| T12 | Reject unauthorized evidence publication. |
| T13 | Distinguish observed from inferred dependencies. |
| T14 | Reject trace-only claims of transferable competence. |
| T15 | Evaluate extracted methods on held-out tasks. |
| T16 | Preserve multi-source generation lineage. |
| T17 | Retain existing child versions after builder update. |
| T18 | Route shared failures to competing learning targets. |

## 20. Research boundaries and related specifications

This proposal inherits existing agent orchestration, tool interoperability, workflow reuse and program synthesis rather than claiming to replace them. Its research question is whether explicit composition, generation and resource organization combined with qualification and feedback can improve durable capability accumulation and lifecycle productivity. H08, H09 and H10 require comparative evidence; no claim of neural mechanism equivalence, autonomous self-improvement or superior performance is established here.

**Core principle:** Preserve exploratory diversity, distill observable capability, qualify transfer before reuse, and learn the generation mechanism only when evidence supports a shared cause.

Related reading:

- [FIU-018 — From Agentic Exploration to Structured Intelligence Production](../papers/FIU-018-From-Agentic-Exploration-to-Structured-Intelligence-Production.md)
- [FIU-019 — Agent-to-FIU Distillation and Integration](../papers/FIU-019-Agent-to-FIU-Distillation-and-Integration.md)
- [FIU-020 — Open Agent Ecosystems and Collective Intelligence Production](../papers/FIU-020-Open-Agent-Ecosystems-and-Collective-Intelligence-Production.md)
- [SPEC-003 — Recursive Composition and Calling Interfaces](SPEC-003-Recursive-Composition-and-Calling-Interfaces.md)
- [SPEC-009 — Qualification, Evidence and Residual Interfaces](SPEC-009-Qualification-Evidence-and-Residual-Interfaces.md)
- [SPEC-010 — Generational Feedback and Collective Learning](SPEC-010-Generational-Feedback-and-Collective-Learning.md)
- [SPEC-012 — Intelligence Productivity and MVP Evaluation](SPEC-012-Intelligence-Productivity-and-MVP-Evaluation.md)
- [EX-011 — Agent-to-FIU Extraction and Reuse Lab](../examples/EX-011-Agent-to-FIU-Extraction-and-Reuse-Lab.md)

**Release note:** v0.1.0 defines proposed semantic interfaces and test obligations. Formal schemas, protocol mappings, implementation, security testing, comparative experiments and repository-wide link and field consistency checks remain future work.
