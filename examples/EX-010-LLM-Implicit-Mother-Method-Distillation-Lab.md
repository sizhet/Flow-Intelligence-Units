# EX-010 — LLM Implicit Mother Method Distillation Lab

**Research program:** Flow Intelligence Units (FIU)  
**Release:** v0.1.0  
**Track:** Industrialized Intelligence Production  
**Status:** Proposed experimental protocol with executable synthetic reference kernel

## Abstract

This laboratory investigates whether observable method-generation behavior of a large language model (LLM) can be distilled into an explicit, reusable Mother Flow Intelligence Unit (FIU). Rather than collecting individual answers, the experiment seeks a transferable mapping from task contracts to candidate application methods. It separates behavioral evidence, functional distillation, and hypotheses about internal model mechanisms. A seven-stage protocol (G0–G6) combines task-family construction, method elicitation, abstraction, independent qualification, held-out transfer, comparative evaluation, and residual-driven generator revision. A deterministic reference kernel demonstrates the experimental mechanics without calling an LLM. Its results establish neither actual model transfer nor autonomous learning.

![Active Mother Method Distillation](../figures/Fig-017-Implicit-Mother-Method-and-Active-FIU-Distillation.png)

*Figure 017 — Proposed active distillation of observable method-generation capability into explicit, growing FIUs. See also Figure 016 for the broader research hypothesis.*

## 1. Research question and falsifiable claims

Can a reusable generator distilled from observed LLM outputs produce qualified methods for new tasks at lower lifecycle cost than repeated direct elicitation? The target is a functional capability, not a reconstruction of hidden reasoning. A successful experiment requires transfer beyond the demonstrations, preservation of hard constraints, and comparative evidence against strong conventional baselines.

H08a: observable outputs support extraction of a transferable method-generation policy. H08b: the explicit policy improves qualified production cost or reliability on held-out tasks. H08c: residual-driven revision improves subsequent transfer without unacceptable regressions. H08d: qualified external methods can improve later LLM-assisted production through explicit feedback. These are hypotheses, not established results. Negative or inconclusive findings must be retained.

## 2. Distillation object and intelligence levels

Define a candidate generator G(task, context, constraints) -> method artifact. A method artifact may contain an algorithm identifier, parameters, applicability conditions, dependencies, and a callable implementation reference. A generation FIU coordinates proposal, qualification, and registration; an application FIU executes a bound method. A generative application method may itself construct plans or actions at runtime. These roles are distinct.

Five functional learning levels motivate the experiment: knowledge, application methods, composition, generation, and generation organization. They are not claimed neural layers or an obligatory developmental sequence. The immediate target is generation; organization learning remains an extension.

## 3. Task family and independent reference contract

Use small integer procurement problems with two suppliers. A task specifies demand, capacities, unit prices, and nonnegative activation fees. An allocation (a,b) must satisfy a+b=demand and capacity limits. Its cost is a*unit_a+b*unit_b plus each used supplier's activation fee. Return the minimum feasible cost and a feasible allocation, or an explicit infeasible result. Ties need not return the same allocation.

For zero activation fees, cheapest-unit-first is optimal under this narrow contract. With activation fees, it may fail; exhaustive enumeration is a correct small-instance baseline. Negative costs, fractional quantities, uncertain demand, and larger supplier networks are outside the fixture scope. A real experiment should include distinct task families rather than extrapolate from this toy domain.

## 4. G0 — Frame and freeze the experiment

Before elicitation, freeze the task schema, hard constraints, reference evaluator, train/development/test partition, model configuration, budget, and acceptance criteria. Hold out entire structural families as well as new numeric instances. Keep final test cases inaccessible to the generator designer and model prompts. Use a separate development set for G6 revision; reserve a fresh final set for the revised policy.

```yaml
experiment_id: EX010-proposed-v1
teacher_model_ref: null
teacher_configuration_ref: null
contract_ref: procurement-integer-v1
partition_manifest_ref: null
qualification_policy_ref: independent-optimality-v1
allowed_effects: [pure_computation]
max_generation_attempts_per_task: 3
final_test_access: evaluator_only
status: planned
```

Null fields must be resolved before a real teacher experiment. Do not invent model identifiers or completed evidence.

## 5. G1 — Elicit individual methods

Ask the teacher for structured method proposals, not merely numerical answers. Record task ID, prompt version, model version, sampling configuration, candidate algorithm, assumptions, applicability, implementation, and observable execution evidence. Record failed proposals and abstentions too. Multiple samples from one model are correlated observations, not independent teachers.

Suggested prompt: Given the task contract, propose a callable method and state its applicability, constraints, failure conditions, and validation cases. Return an algorithm identifier and parameters. Do not assume unlisted capabilities or relax constraints. Provide a concise public rationale; hidden chain-of-thought is neither requested nor required.

The laboratory kernel below uses authored synthetic demonstrations instead of actual LLM outputs. They test the pipeline, not the teacher hypothesis.

## 6. G2 — Abstract candidate Mother Methods

Group observed methods by structural task conditions rather than answer similarity. Use two-phase localization: inexpensive feature matching first, followed by structural qualification of candidate conditions. In SI terms, CCC representations and differential trees may support candidate retrieval; Two-Ways CCC tests required positive conditions and excludes disqualifying conditions.

A candidate rule is: if all activation fees are zero, select greedy; otherwise select enumeration. An alternative overly broad rule is to select greedy for every feasible task. Compare these against a memorized task-to-method table and an always-enumerate baseline. The abstraction must be recorded as a proposed policy with provenance, not as the teacher's actual internal algorithm.

## 7. G3 — Materialize an explicit Mother FIU

```yaml
artifact_id: procurement-mother
version: 1
role: MG-FIU
contract_ref: procurement-integer-v1
flow_schema: [frame, select_candidate, qualify, register]
policy: uniform_greedy
origin: authored_synthetic_fixture
qualification_refs: []
lifecycle_status: candidate
```

Each generated child records its exact generator version, task contract, algorithm, and resource dependencies. Registration does not imply qualification or deployment. The application executor is separate from the generator. The qualification evaluator is separately implemented and must not accept a candidate merely because its parent was qualified.

```mermaid
flowchart TD
  A[G0 Frozen task family] --> B[G1 Observable teacher proposals]
  B --> C[G2 Candidate abstraction]
  C --> D[G3 Explicit Mother FIU]
  D --> E[G4 Held-out qualification]
  E --> F[G5 Comparative evaluation]
  F --> H[G6 Residual localization]
  H --> I[Controlled generator revision]
  I --> J[Fresh held-out evaluation]
  J --> K[Retain or reject revision]
```

## 8. G4 — Transfer and qualification

Evaluate generated methods against the frozen reference contract. Separate feasibility, optimality, applicability, and execution status. An abstention is not a qualified solution, but is preferable to an unauthorized or unsupported action. Count it explicitly. Compare allocation costs rather than requiring identical tie-breaking.

Use development cases to reveal failures and fresh held-out cases to test revisions. Report performance by task family, not only pooled accuracy. A generator that succeeds on familiar numeric variations but fails on new structural conditions has limited transfer. In a real study, ensure that the teacher and the abstraction process cannot see final labels.

## 9. G5 — Comparative architecture arms

| Arm | Architecture |
|---|---|
| A | Direct LLM method elicitation per task |
| B | Conventional deterministic solver or parameterized factory |
| C | Retrieved individual qualified methods with fallback |
| D | Explicit distilled Mother FIU with independent qualification |
| E | D plus controlled residual-driven generator revision |

Match task access, tools, evaluation, budgets, and deployment constraints. Include a strong conventional baseline even when it outperforms all model-based arms. For small procurement tasks enumeration may be the simplest sufficient method. The scientific question is transferable production capability, not whether FIU can outperform a trivial solver by definition.

## 10. G6 — Residual-driven generator learning

A failure may originate in task framing, a child implementation, a shared resource, the generator's selection rule, or the evaluator. Similar failures do not establish common causation. Use controlled interventions with pinned tasks and implementations. Compare child-only repair, generator revision, resource repair, and evaluator checks where meaningful.

The synthetic example revises uniform greedy to a fee-aware selection policy. This is a manually authored Delta, not autonomous learning. Preserve G1 and its children, register G2 as a new version, and independently qualify new candidates. A generator revision does not retroactively change historical provenance or automatically authorize replacement of existing children.

## 11. Executable synthetic reference kernel

The following Python 3 code uses only the standard library. It exercises a narrow task contract, an authored demonstration set, two candidate generator policies, and a separately expressed reference evaluator. No LLM API, network, or external data is required.

```python
from dataclasses import dataclass
from itertools import product

@dataclass(frozen=True)
class Task:
    demand: int
    cap: tuple
    unit: tuple
    fee: tuple

    def valid(self):
        return (len(self.cap) == len(self.unit) == len(self.fee) == 2
                and all(type(x) is int and x >= 0 for x in
                        (self.demand, *self.cap, *self.unit, *self.fee)))

@dataclass(frozen=True)
class Method:
    algorithm: str
    mother_version: int

def generate(t, version):
    if not t.valid() or version not in (1, 2):
        return None
    algorithm = 'greedy' if version == 1 or not any(t.fee) else 'enumerate'
    return Method(algorithm, version)

def cost(t, a, b):
    return a*t.unit[0] + b*t.unit[1] + (t.fee[0] if a else 0) + (t.fee[1] if b else 0)

def execute(t, m):
    if m is None:
        return None
    if t.demand > sum(t.cap):
        return None
    if m.algorithm == 'greedy':
        i, j = sorted(range(2), key=lambda k: t.unit[k])
        x = [0, 0]
        x[i] = min(t.cap[i], t.demand)
        x[j] = t.demand - x[i]
        return tuple(x)
    if m.algorithm == 'enumerate':
        lo = max(0, t.demand - t.cap[1])
        hi = min(t.cap[0], t.demand)
        return min(((a, t.demand-a) for a in range(lo, hi+1)),
                   key=lambda x: cost(t, *x))
    raise ValueError('unknown algorithm')

def oracle(t):
    # Independent expression: enumerate the entire capacity rectangle.
    values = [sum(q*p + (f if q > 0 else 0)
                  for q,p,f in zip(x,t.unit,t.fee))
              for x in product(*(range(c+1) for c in t.cap))
              if sum(x) == t.demand]
    return min(values) if values else None

def qualified(t, result):
    if not t.valid():
        return False
    expected = oracle(t)
    if result is None:
        return expected is None
    return (len(result) == 2 and sum(result) == t.demand
            and all(type(q) is int and 0 <= q <= c
                    for q,c in zip(result,t.cap))
            and cost(t,*result) == expected)

# Authored demonstrations, not teacher responses.
demos = [Task(3,(4,4),(1,3),(0,0)),
         Task(4,(2,5),(1,2),(0,0))]
dev = [Task(3,(4,4),(1,3),(10,0)),
       Task(4,(4,4),(2,3),(9,0))]
# Fresh fixture cases, illustrative rather than statistically held out.
test = [Task(5,(3,5),(1,2),(0,0)),
        Task(2,(4,4),(1,4),(12,0)),
        Task(5,(5,5),(2,3),(10,0)),
        Task(0,(2,2),(1,2),(4,5)),
        Task(7,(2,3),(1,2),(0,0)),
        Task(2,(2,4),(3,1),(0,8))]

def score(tasks, version):
    return sum(qualified(t, execute(t, generate(t,version))) for t in tasks)

assert score(demos,1) == 2
assert score(dev,1) == 0
assert score(dev,2) == 2
assert score(test,2) == 6
assert score(test,1) == 3
assert generate(test[0],2).algorithm == 'greedy'
assert generate(test[1],2).algorithm == 'enumerate'
assert generate(Task(-1,(1,1),(1,1),(0,0)),2) is None
assert generate(test[0],99) is None
assert execute(test[4],generate(test[4],2)) is None
assert execute(test[3],generate(test[3],2)) == (0,0)
assert not qualified(test[0],(5,0))
assert not qualified(test[1],None)
old = generate(dev[0],1)
new = generate(dev[0],2)
assert old.mother_version == 1 and new.mother_version == 2
print('Fixture checks: 14/14')
print('Development G1/G2:',score(dev,1),score(dev,2))
print('Fresh fixture G1/G2:',score(test,1),score(test,2))
```

## 12. Interpretation of fixture results

The authored G1 policy succeeds on both demonstrations but fails both activation-fee development cases. G2 selects enumeration when activation fees are present. On the six fresh fixtures, G1 qualifies three and G2 qualifies six, including correct infeasibility handling. These are deliberately constructed deterministic checks, not statistical estimates of transfer. The fresh cases are visible in this document and must not serve as a confidential final benchmark.

The kernel uses an independent expression of the reference calculation but shares the task contract and runs in the same process. Organizational independence, security isolation, and evaluator governance remain unimplemented. The exhaustive oracle is suitable only for small capacities.

## 13. Evidence and lineage records

```yaml
residual_id: EX010-dev-001
observed_task_ref: dev-fee-case-1
child_method_ref: greedy-from-mother-v1
expected_cost: 9
observed_cost: 13
candidate_explanations: [generator_selection, child_implementation, evaluator]
controlled_delta: fee_aware_selection
new_generator_ref: procurement-mother@2
qualification_scope: synthetic_fixture_only
```

The generation event connects the mother version to the child artifact. A differential event connects the two mother versions. Actual resource dependencies connect each execution to the solver and evaluator versions. Do not confuse a shared solver with a shared generational origin. Evidence must retain failed and successful cases, including the cost of unsuccessful proposals.

## 14. Bidirectional distillation

LLM-to-FIU distillation extracts observable transferable capability into explicit contracts and methods. FIU-to-LLM feedback can provide qualified methods, counterexamples, tool interfaces, or structured evidence through retrieval and context. These operations need not change model parameters. Parameter training is a separate experiment requiring data rights, training controls, and fresh evaluation. Neither direction establishes neural isomorphism.

## 15. Comparative efficiency and break-even

Let N be the number of future tasks, b the direct production cost per task, F the fixed distillation and qualification cost, r the assisted marginal lifecycle cost, and M(N) additional maintenance and governance cost. Distillation has a cost advantage at equal qualified utility only if N(b-r) > F+M(N). For an illustrative F=120, b=20, r=10, M=0, N=30, direct cost is 600 and distilled cost is 420: 30% lower cost and 42.86% higher utility per cost. Break-even is 12 tasks. These numbers are assumptions, not measurements.

Count teacher sampling, failed candidates, abstraction, qualification, integration, execution, feedback, maintenance, and governance. Hard constraint failures cannot be offset by cheap outputs. Compare quality-cost frontiers when utility differs. Record token usage and latency separately from human effort.

## 16. Experimental validity and statistical plan

Pre-register primary outcomes: qualified task rate, severe violation rate, and total lifecycle cost per qualified outcome. Use paired tasks and repeated model samples, cluster uncertainty by task family and teacher configuration, and report confidence intervals. Separate exploratory development from confirmatory testing. Include unseen structural families, changed constraints, and negative transfer cases. Do not count repeated calls on the same task as independent transfer evidence. Compare against always-enumerate, conventional factories, retrieval, and direct model proposals. If an arm cannot satisfy the contract, record the failure rather than silently relaxing it.

## 17. Growing production capability

Potential learning targets include feature selection, abstraction granularity, candidate generation, evaluator selection, residual grouping, and experiment allocation. Each is a distinct callable capability with its own qualification. Bound recursive generation by depth, cost, authorization, and stopping policy. Prefer the simplest adequate production architecture; a learned generator may not be economical for rare tasks. The production-policy FIU should learn when to distill, when to retrieve, and when to call the original model directly.

## 18. Proposed system-level tests

| ID | Test | Acceptance condition |
|---|---|---|
| T01 | Frozen partitions | No final labels in prompts or development |
| T02 | Teacher provenance | Model and prompt versions recorded |
| T03 | Structured proposal | Invalid contracts rejected |
| T04 | Independent qualification | Wrong feasible solutions rejected |
| T05 | Structural transfer | Fresh family results reported separately |
| T06 | Baseline fairness | Equal task and tool access |
| T07 | Residual localization | Competing causes tested |
| T08 | Controlled revision | Old versions and evidence preserved |
| T09 | Regression | Previously qualified scope rechecked |
| T10 | Cost accounting | Failed attempts and maintenance included |
| T11 | Feedback transfer | Context and parameter learning distinguished |
| T12 | Governance | Budget and authorization enforced |

These are proposed system tests, not completed experiments. The fourteen kernel assertions are a separate, limited validation layer.

## 19. MVP roadmap and relay questions

Start with a local registry of immutable task, method, generation, execution, and qualification records. Implement the deterministic kernel first, then add a teacher adapter and blinded evaluation. Extend from procurement to coding, market normalization, and trajectory-channel selection only after defining domain-specific contracts. Investigate whether abstractions transfer across substrates and whether multiple teachers improve diversity without excessive qualification cost. Retain negative results, including cases where direct LLM or ordinary software remains superior.

## 20. Conclusion and navigation

Distill observable capability rather than presumed hidden reasoning. Qualify the generated methods and their generator independently. Learn the production mechanism only when comparative evidence supports a shared improvement.

Related papers: [FIU-016](../papers/FIU-016-LLM-as-a-Potential-Pioneer-of-Intelligence-Production.md), [FIU-008](../papers/FIU-008-Generational-Residual-Localization-and-Method-Learning.md), [FIU-012](../papers/FIU-012-Collective-Generational-Learning-and-Comparative-Leverage.md).

Related specifications: [SPEC-004](../specs/SPEC-004-Method-Generation-and-Application-Interfaces.md), [SPEC-009](../specs/SPEC-009-Qualification-Evidence-and-Residual-Interfaces.md), [SPEC-010](../specs/SPEC-010-Generational-Feedback-and-Collective-Learning.md), [SPEC-012](../specs/SPEC-012-Intelligence-Productivity-and-MVP-Evaluation.md).

Previous: [EX-009](EX-009-Collective-Learning-Leverage-Experiment.md). Next: [EX-011](EX-011-Agent-to-FIU-Extraction-and-Reuse-Lab.md).

**Release note:** v0.1.0 establishes a proposed experimental protocol and synthetic executable reference kernel. Actual LLM elicitation, blinded transfer evaluation, autonomous learning, and empirical productivity measurement remain future work. Figure and repository-relative links require integration review.
