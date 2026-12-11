# EX-011 — Agent-to-FIU Extraction and Reuse Lab

**Research program:** Flow Intelligence Units (FIU)  
**Release:** v0.1.0  
**Status:** Proposed experimental architecture; executable synthetic reference fixture

## Abstract

This laboratory investigates how observable agent activities can become durable, callable and independently evaluable intelligence assets. It distinguishes activity extraction, flow extraction and generational extraction, and connects them to recursive composition, shared resources and residual-driven learning. A deterministic document-record processing fixture illustrates extraction and reuse without requiring a live agent, network access or model credentials. The fixture tests a manually specified extraction and qualification procedure; it does not demonstrate autonomous distillation or establish superiority over existing workflow systems.

![Agent-to-FIU and open collective learning](../figures/Fig-019-Agent-to-FIU-and-Open-Collective-Learning.png)

*Figure 019. Observable agent activities can supply evidence for candidate intelligence assets. Qualification, authorization and deployment remain separate decisions.*

## 1. Research question

Can exploratory agent executions contribute more than individual task results? In particular, can a community accumulate reusable capabilities from these executions without suppressing exploratory diversity or treating every successful trace as a general method?

An agent is an acting entity; an IU is an organizational unit of capability. An FIU realizes capability through interacting intelligence activities. These distinctions are functional rather than mutually exclusive implementation categories. An agent can call an FIU, an FIU can delegate to an agent, and a qualified agent capability can be encapsulated as an IU.

The central hypothesis is that extraction, qualification and reuse can improve qualified utility per lifecycle cost over repeated exploration. This is conditional on task recurrence, transferability, qualification expense and governance overhead.

## 2. Three extraction levels

| Level | Candidate product | Required evidence |
|---|---|---|
| Activity | IU | Stable local input/output and effect contract |
| Flow | FIU | Coordination, branching, state and failure semantics |
| Generational | MG-FIU | Transferable method generation across a task family |

These are alternative extraction targets, not compulsory maturity stages. A single trace may support activity extraction while being insufficient for flow or generational extraction. A repeated flow may still be better implemented as an ordinary deterministic function.

## 3. Experimental task family

An exploratory agent processes synthetic inventory records. Each record contains an identifier and a nonnegative integer quantity. Two input formats are supported: comma-separated `id,quantity` and pipe-separated `id|quantity`. A task requests the total quantity and optionally the count of valid records.

Malformed records, negative quantities, duplicate identifiers and unknown formats must be rejected. No partial result is published after a rejection. Empty batches are valid and produce zero. The laboratory uses ASCII identifiers and decimal digits only. This deliberately narrow contract makes independent reference evaluation feasible.

The agent has no external effects in this fixture. Real agents may need additional effect receipts, authorization, reconciliation and sandboxing.

## 4. Observable evidence and extraction boundary

Record the task contract, tool identities and versions, input and output references, observed calls, branch outcomes, errors and externally visible effects. A trace is an execution observation, not a complete specification of the method that produced it.

Do not require private model reasoning. Explanations supplied by an agent may be useful proposals but are not authoritative execution evidence. Untrusted tool content must never grant additional authority.

The synthetic demonstrations below are authored fixtures, not captured LLM or agent executions. Their purpose is to exercise the proposed extraction interface before connecting a real agent runtime.

## 5. D0–D8 extraction lifecycle

```mermaid
flowchart TD
 D0[Frame task family] --> D1[Capture observable evidence]
 D1 --> D2[Localize recurring activities]
 D2 --> D3[Abstract candidate contracts]
 D3 --> D4[Implement candidate IU or FIU]
 D4 --> D5{Independent qualification}
 D5 -->|pass| D6[Register and authorize integration]
 D5 -->|fail or unknown| D2
 D6 --> D7[Apply to new tasks]
 D7 --> D8[Collect residuals and learn]
 D8 --> D2
```

Each transition has its own budget and stopping condition. Qualification failure is evidence, not permission to weaken the evaluator. Registration does not grant execution authority. Integration requires a separately authorized binding.

## 6. Activity and flow extraction

The demonstration traces contain a recurring sequence: parse, validate, aggregate, publish. The parse and aggregate activities are candidate IUs. The coordinated sequence with rejection semantics is a candidate FIU. A format-dependent parser selection policy is a candidate MG-FIU only if it generates a reusable method artifact with an explicit applicability contract.

An observed sequence alone does not reveal all possible branches. In particular, successful traces do not establish behavior for malformed input. Counterexamples must be introduced before qualification.

The first candidate supports comma records only. A subsequent controlled Delta introduces a pipe parser while preserving validation and aggregation. This is a manually designed differential evolution, not an autonomous learning result.

## 7. Contribution and adapter contracts

```yaml
contribution_id: ex011-flow-candidate-1
source_execution_refs: [synthetic-trace-comma-1, synthetic-trace-comma-2]
extraction_level: flow
candidate_artifact_ref: inventory-flow@1
applicability_ref: inventory-contract@1
observed_dependency_refs: [parser-comma@1, validator@1, aggregate@1]
qualification_refs: []
known_limitations: [synthetic evidence, comma format only]
sharing_scope: local
authorization_ref: null
```

A candidate must not be published as qualified merely because its contribution record exists.

```yaml
adapter_id: inventory-agent-adapter
version: 1
supported_modes: [agent_calls_fiu, agent_to_fiu_distillation]
allowed_effect_classes: [pure_computation]
state_modes: [immutable_input]
evidence_capabilities: [observed_calls, output, rejection]
qualification_refs: []
```

The adapter must enforce the caller's authority, input scope and remaining budget. A tool or agent cannot amplify privileges through delegation.

## 8. Executable reference kernel

The following Python 3 code requires only the standard library. It models synthetic evidence, candidate extraction, versioned method generation, qualification checks and authorized reuse. The reference evaluator is separately expressed but not independently governed.

```python
from dataclasses import dataclass
import re

@dataclass(frozen=True)
class Task:
    fmt: str
    rows: tuple
    count: bool = False

@dataclass(frozen=True)
class Method:
    version: int
    fmt: str
    delimiter: str
    count: bool

DEMO = (
    (Task('comma', ('a,2', 'b,3')), ('parse','validate','aggregate','publish')),
    (Task('comma', ('c,0',), True), ('parse','validate','aggregate','publish')),
)

def extract(traces):
    expected = ('parse','validate','aggregate','publish')
    if len(traces) < 2 or any(path != expected for _, path in traces):
        return None
    return {'activities': expected, 'formats': frozenset(t.fmt for t, _ in traces)}

def generate(task, version):
    formats = {1: {'comma': ','}, 2: {'comma': ',', 'pipe': '|'}}
    delim = formats.get(version, {}).get(task.fmt)
    return None if delim is None else Method(version, task.fmt, delim, task.count)

def execute(method, task):
    if method is None or (method.fmt, method.count) != (task.fmt, task.count):
        return ('abstain', None)
    seen, values = set(), []
    for row in task.rows:
        fields = row.split(method.delimiter)
        if len(fields) != 2:
            return ('reject', None)
        name, qty = fields
        if not re.fullmatch(r'[A-Za-z][A-Za-z0-9]*', name) or not re.fullmatch(r'[0-9]+', qty) or name in seen:
            return ('reject', None)
        seen.add(name)
        values.append(int(qty))
    return ('ok', (sum(values), len(values) if task.count else None))

def reference(task):
    sep = {'comma': ',', 'pipe': r'\|'}.get(task.fmt)
    if sep is None:
        return ('abstain', None)
    records = {}
    for row in task.rows:
        match = re.fullmatch(r'([A-Za-z][A-Za-z0-9]*)' + sep + r'([0-9]+)', row)
        if match is None or match[1] in records:
            return ('reject', None)
        records[match[1]] = int(match[2])
    return ('ok', (sum(records.values()), len(records) if task.count else None))

class Registry:
    def __init__(self):
        self.qualified = set()
        self.bindings = []
    def qualify(self, method, fixtures):
        if method is None or not fixtures:
            return False
        if any((t.fmt, t.count) != (method.fmt, method.count) for t in fixtures):
            return False
        if all(execute(method,t) == reference(t) for t in fixtures):
            self.qualified.add(method)
            return True
        return False
    def call(self, method, task, authorized, consumer):
        if not authorized or method not in self.qualified:
            return ('denied', None)
        result = execute(method, task)
        self.bindings.append((consumer, method, result[0]))
        return result

candidate = extract(DEMO)
assert candidate['formats'] == frozenset({'comma'})
assert extract(DEMO[:1]) is None
comma = Task('comma', ('x,4','y,0'), True)
pipe = Task('pipe', ('x|4','y|0'), True)
old = generate(comma, 1)
new = generate(pipe, 2)
assert execute(old, comma) == ('ok', (4,2))
assert generate(pipe, 1) is None
assert execute(new, pipe) == reference(pipe)
assert execute(old, pipe)[0] == 'abstain'
assert generate(Task('unknown', ()), 2) is None
assert generate(comma, 99) is None
fixtures = [pipe, Task('pipe', (), True), Task('pipe', ('a|-1',), True),
            Task('pipe', ('a|2','a|3'), True), Task('pipe', ('bad',), True)]
reg = Registry()
assert reg.call(new, pipe, True, 'agent-A')[0] == 'denied'
assert reg.qualify(new, fixtures)
assert reg.call(new, pipe, False, 'agent-A')[0] == 'denied'
assert reg.call(new, pipe, True, 'agent-A') == ('ok',(4,2))
assert reg.call(new, pipe, True, 'unrelated-agent-B') == ('ok',(4,2))
assert len(reg.bindings) == 2
assert all(execute(new,t) == reference(t) for t in fixtures)
assert execute(new, fixtures[2])[0] == 'reject'
assert execute(new, fixtures[3])[0] == 'reject'
assert execute(old, comma) == ('ok',(4,2))
print('18 assertions passed; 2 authorized cross-agent bindings recorded')
```

## 9. Interpreting the fixture

The initial extraction recognizes a recurring activity sequence. Version 1 abstains on pipe records; version 2 adds a supported parser. Both retain the same validation and aggregation semantics. The registry rejects an unqualified candidate and an unauthorized request. Two different consumers then use the same fixture-qualified method.

The qualification flag is a local test marker only. The fixture does not establish comprehensive correctness, actual identity authentication, independent authority, or production readiness. The demonstrations and new tasks were authored together, so they are not blind holdouts.

## 10. Two-Ways CCC and transfer qualification

Positive conditions include supported format, compatible output contract, valid input schema and bounded computation. Negative conditions include unsupported format, forbidden effects, duplicate identifiers, malformed records and missing authorization. Unknown conditions require abstention or further evidence.

A candidate can be retrieved using approximate structural similarity, but binding requires exact or explicitly qualified compatibility. A similar trace is not sufficient evidence of transferability.

## 11. Three-plane organization

The Composition Plane records parser, validator and aggregation calls. The Generational Plane records which generator produced each method version. The Resource Plane records actual tool and intermediate-result dependencies. Differential lineage records the version change separately from generation.

The fixture registry records consumer bindings but does not implement a complete three-plane database. A production implementation should distinguish a requested binding from actual resource consumption and preserve immutable execution records.

## 12. Controlled Delta and residual localization

The pipe-format residual may arise from task framing, parser selection, adapter serialization, a missing parser implementation or an evaluator error. The manually specified version change addresses one known cause. In a live system, compare parser-only, adapter-only and generator-policy interventions against the same pinned task set before attributing the residual to the mother.

Preserve the original method and its evidence. A new generator version does not automatically invalidate existing children. Requalification is required for newly generated artifacts and affected deployment scopes.

## 13. Generational extraction and Agent Builders

An Agent Builder may be a candidate Mother FIU if it produces reusable agents or methods across a defined task family. Qualification requires evidence about the generated artifacts and the generation capability itself. A builder that simply copies a fixed template should be compared with a conventional factory rather than assumed to possess learning intelligence.

A child generator can itself become a mother, subject to recursion budgets, independent qualification and explicit termination. The fixture does not implement this recursive production level.

## 14. Collective learning and contribution governance

A community may share observations, methods, method families, generation capabilities and generation-learning capabilities (CL1–CL5). Contributions must carry provenance, scope, version, evidence and limitations. Sharing a derived capability does not automatically authorize sharing raw traces, credentials or customer data.

Federated registries can preserve local custody while exchanging qualified contracts. Correlated contributions must not be counted as independent evidence merely because they arrive from different agents.

## 15. Comparative experimental arms

| Arm | Architecture |
|---|---|
| A | Direct LLM task execution |
| B | Conventional agent/workflow with mature libraries and cache |
| C | Agent with extracted reusable IU/FIU assets |
| D | C plus growing Mother FIU and residual learning |

Include a deterministic parser baseline for this task. Match task distribution, available tools, budgets, evaluation rules and permitted effects. Compare cold-start and warm reuse separately. Use chronological and task-family holdouts; freeze extraction policies before blind evaluation. Record failures, abstentions, latency, human review and maintenance, not only successful outputs.

## 16. Comparative efficiency model

Let N be future eligible tasks, b the independent lifecycle cost per task, F the extraction and qualification investment, r the reuse lifecycle cost per task, and M(N) additional maintenance not already included in r.

Independent cost is N*b. Extracted production cost is F + N*r + M(N). Reuse is cheaper when N*(b-r) > F + M(N), assuming equal qualified utility.

For synthetic parameters F=80, b=20, r=12 and M(N)=0 (maintenance included in r), break-even is ten tasks. At twenty tasks, costs are 400 and 320: a 20% cost reduction and 25% productivity increase at equal utility. These are illustrative arithmetic, not measured agent performance. If utility differs, compare qualified utility divided by full lifecycle cost, with mandatory safety gates applied first.

## 17. Proposed system-level tests

| ID | Test |
|---|---|
| T01 | Capture complete observable execution evidence |
| T02 | Reject unsupported extraction from incomplete traces |
| T03 | Independently qualify activity and flow contracts |
| T04 | Detect malformed and duplicate records |
| T05 | Preserve historical method versions |
| T06 | Deny unqualified and unauthorized bindings |
| T07 | Reuse across unrelated agent families |
| T08 | Reconcile timeout and uncertain external effects |
| T09 | Reject privilege amplification and injected instructions |
| T10 | Distinguish generator, adapter and resource residuals |
| T11 | Evaluate transfer on blind task families |
| T12 | Compare full lifecycle productivity against strong baselines |

These are proposed integration tests, not completed system conformance tests. The Python assertions cover only a subset of their deterministic properties.

## 18. MVP implementation roadmap

First implement a local trace schema and immutable method registry. Next add an adapter for one real agent runtime, with synthetic and non-sensitive tasks. Add independent validators and explicit authorization checks before exposing reusable assets. Then introduce controlled Delta experiments, resource dependencies and cross-agent contribution exchange. Finally compare learned extraction and generation policies against fixed policies under equal budgets.

The extraction policy itself is a learning object: it can learn when to extract, at which granularity, how to generate discriminating counterexamples, and when direct agent execution is cheaper. Such learning must not change mandatory qualification standards without independent approval.

## 19. Research boundaries and relay

This lab does not claim that agent traces reveal hidden cognition, that all agents should become FIUs, or that explicit structure necessarily improves performance. Existing workflow engines, agent protocols, registries, program synthesis and software factories are essential baselines. The open research question is whether their integration with explicit generational learning and qualified collective accumulation yields transferable advantages.

Relay contributors are invited to replace synthetic traces with consented real execution evidence, implement independent validators, test cross-framework adapters, and publish negative results as well as improvements.

## 20. Navigation and release note

- [FIU-019 — Agent-to-FIU Distillation and Integration](../papers/FIU-019-Agent-to-FIU-Distillation-and-Integration.md)
- [FIU-020 — Open Agent Ecosystems](../papers/FIU-020-Open-Agent-Ecosystems-and-Collective-Intelligence-Production.md)
- [SPEC-011 — Agent Adapters](../specs/SPEC-011-Agent-Adapters-and-FIU-Interoperability.md)
- [SPEC-009 — Qualification and Evidence](../specs/SPEC-009-Qualification-Evidence-and-Residual-Interfaces.md)
- [SPEC-012 — Productivity Evaluation](../specs/SPEC-012-Intelligence-Productivity-and-MVP-Evaluation.md)
- [EX-010 — LLM Distillation](EX-010-LLM-Implicit-Mother-Method-Distillation-Lab.md)
- [EX-012 — Integrated Production MVP](EX-012-Integrated-Intelligence-Production-MVP.md)

**Core principle:** Preserve exploratory diversity, distill observable capability, qualify transfer before reuse, and learn the production mechanism only when comparative evidence supports improvement.

**v0.1.0:** Synthetic executable laboratory and proposed real-agent experimental protocol. No live-agent benchmark or autonomous extraction claim.
