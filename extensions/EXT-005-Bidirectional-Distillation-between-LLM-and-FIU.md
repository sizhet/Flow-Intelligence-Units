# EXT-005 — Bidirectional Distillation between LLM and FIU

**Research program:** Flow Intelligence Units (FIU)  
**Version:** v0.1.0  
**Status:** Proposed architecture, executable synthetic fixture, and testable research hypotheses

## Abstract

This extension investigates bidirectional transfer between the implicit capabilities of large language models (LLMs) and the explicitly organized capabilities of Intelligence Units (IUs) and Flow Intelligence Units (FIUs). Its central question is whether transferable intelligence extends beyond knowledge and individual application methods to composition, method generation, and the organization of intelligence production itself. We propose active behavioral distillation, independently governed qualification, versioned generational lineage, and controlled feedback across computational substrates. The objective is complementary evolution rather than representational identity. A deterministic reference laboratory illustrates the distinction between extracting individual methods and extracting a reusable generation policy. It does not constitute an empirical LLM experiment or evidence about neural mechanisms.

![LLM as a potential intelligence production pioneer](../figures/Fig-016-LLM-as-a-Potential-Intelligence-Production-Pioneer.png)

*Figure 016. Hypothesized functional intelligence-production capabilities of LLMs and their relationship to explicit FIU organization.*

## 1. Motivation and research continuity

Conventional knowledge distillation commonly transfers predictive behavior from a teacher to a student. The present research uses a broader engineering notion of distillation: extracting a capability into a target realization that preserves a qualified contract within a declared scope. This may involve model training, but it may also involve symbolic abstraction, program synthesis, workflow extraction, retrieval, or tool integration. These mechanisms must be distinguished in experimental reports.

FIU-016 proposes that LLMs may be pioneers of implicit intelligence production. EXT-004 establishes the separation between capability identity and implementation identity. EXT-005 connects these propositions through a concrete research protocol. The objective is not to assert that a transformer internally implements an FIU graph. It is to test whether observable behavior supports useful explicit abstractions and whether those abstractions subsequently improve model-assisted production.

## 2. Five functional levels of distillation

| Level | Transfer object | Example | Qualification target |
|---|---|---|---|
| D1 | Knowledge | Missing-value semantics | Correct concepts and scope |
| D2 | Application method | Missing-aware mean | Task contract |
| D3 | Composition intelligence | Validate, filter, aggregate, report | Whole-flow behavior |
| D4 | Generative intelligence | Factory producing aggregation methods | Held-out method families |
| D5 | Production organization | Policy selecting generators, resources and evaluators | Future production utility and lifecycle cost |

These levels are analytical categories, not neural layers or mandatory developmental stages. D4 differs from D2 because the product is a method rather than a task result. D5 concerns how production is organized, not merely how many methods are generated. A single experiment may involve several levels, but evidence must be attributed separately.

## 3. Two directions and three feedback mechanisms

LLM-to-FIU distillation converts observable candidate methods, flow structures, and generation policies into explicit, versioned assets. FIU-to-LLM transfer supplies qualified methods, structured evidence, constraints, and production policies to model-assisted computation.

Three reverse mechanisms must be reported independently:

- In-context guidance: temporary prompts or examples, with no persistent model update.
- External capability integration: retrieval, registries, tools, and callable FIUs, with persistence outside the model.
- Parameter learning: an authorized training procedure producing a new model or adapter version, followed by fresh evaluation.

Improved tool-assisted behavior is not proof of parameter learning. Persistent external memory is not equivalent to persistent internal learning. A successful transfer need not be reversible or symmetric.

```mermaid
flowchart LR
    L[LLM observable behavior] --> P[Candidate extraction]
    P --> Q[Independent qualification]
    Q --> F[Versioned IU and FIU assets]
    F --> R[Retrieval, tools or training data]
    R --> L2[Model-assisted execution or new model version]
    L2 --> E[Application evidence and residuals]
    E --> P
    E --> R
```

## 4. Capability identity across the two substrates

A source model, a prompt, an explicit program, and a callable FIU are distinct implementation objects. A shared capability identifier may be assigned only with a declared semantic contract. The identity record follows SPEC-001: IU ID, UTN, contract version, implementation ID/version, binding ID, execution ID, and qualification ID.

Matching outputs on observed examples are insufficient to establish equivalence. Approximate similarity is not necessarily transitive. Substitution additionally requires contextual compatibility, authorization, resource feasibility, and appropriate evidence. A source model may be useful outside the extracted scope; the extracted FIU may be more reliable inside it. Neither relationship establishes global superiority.

## 5. Active distillation rather than passive imitation

Passive extraction records methods already produced. Active distillation deliberately varies tasks, constraints, perspectives, and counterexamples to identify stable generation behavior. It asks the model for public artifacts: executable methods, typed contracts, decision tables, test cases, and concise explanations of observable design choices. Private reasoning traces are neither required nor assumed available.

For example, varying missing-value policy independently of aggregation operation may reveal a compositional generation rule. Varying both simultaneously without controls makes attribution difficult. The experiment should include successful examples, failures, ambiguous requests, and out-of-scope tasks. An abstention can be a qualified response when the requested contract is unsupported.

## 6. Implicit Mother Method hypothesis

Let G map a task description, context, and constraints to a candidate method. An LLM may exhibit transferable behavior approximated by an explicit G over a task family. The hypothesis is behavioral: a compact generator extracted from observed outputs may produce qualified methods for unseen combinations more efficiently than independent extraction.

The alternative explanations include memorization, prompt scaffolding, a conventional template supplied by the researcher, evaluator leakage, and ordinary compositional generalization. An explicit generator that performs well does not demonstrate that the LLM internally represents that generator. The experiment must compare against a hand-written factory and direct model generation, not merely an intentionally weak baseline.

## 7. G0–G6 active distillation protocol

![Active FIU distillation](../figures/Fig-017-Implicit-Mother-Method-and-Active-FIU-Distillation.png)

*Figure 017. Proposed behavioral extraction and qualification of implicit generation capability.*

| Stage | Procedure | Required artifact |
|---|---|---|
| G0 | Freeze task family, splits, contracts and validators | Preregistered manifest |
| G1 | Elicit individual methods under controlled prompts | Candidate methods and execution evidence |
| G2 | Abstract competing Mother Method candidates | Explicit generation rules and scope |
| G3 | Implement candidates as MG-FIUs | Versioned generator and lineage |
| G4 | Generate methods for unseen task combinations | Held-out qualification records |
| G5 | Compare direct LLM, conventional factory and FIU-assisted production | Matched-budget measurements |
| G6 | Localize residuals, apply controlled Delta, repeat on fresh tasks | New version and fresh evaluation |

The development set may be used for repair; the final holdout may not. After inspecting a holdout failure, that case becomes development evidence and a fresh holdout is required. Freeze model identifiers, settings, tool access, prompt versions and evaluation rules before each comparative run.

## 8. Proposed task family and prompt interface

Use bounded integer sequences with missing observations, operations mean/minimum/count, and policies skip/reject. Zero is valid. Empty mean and minimum return null; empty count returns zero. Reject policy produces a distinct rejection status when missing observations occur. Unsupported operations must abstain.

Discovery combinations may include mean/skip, minimum/reject, and count/skip. Reserve mean/reject, minimum/skip, and count/reject for compositional transfer evaluation. A separate development set can expose zero-handling defects before a fresh final evaluation. This split tests recombination, not generalization to unrelated domains.

Suggested public prompt template:

```text
Given the capability contract and allowed operations, produce a candidate
method artifact with input/output semantics, missing-value policy,
implementation, applicability limits, and public test cases.
Do not assume an unsupported operation. Return an explicit abstention.
```

For G2, provide only discovery artifacts and ask for a parameterized generation policy, its assumptions, and counterexamples. Do not supply final holdout answers. Run generated code in an isolated environment with no external effects and bounded resources.

## 9. Executable synthetic reference laboratory

The following Python standard-library fixture is hand-authored. It simulates candidate extraction and a controlled Mother Method revision; no LLM is called. The generator produces immutable application-method objects. The oracle is separately expressed, but not independently governed. The finite domain is exhaustive only for sequences of length zero through three over the specified alphabet.

```python
from dataclasses import dataclass
from fractions import Fraction
from itertools import product

OPS = ('mean', 'minimum', 'count')
POLICIES = ('skip', 'reject')
DISCOVERY = [('mean','skip'), ('minimum','reject'), ('count','skip')]
HOLDOUT = [('mean','reject'), ('minimum','skip'), ('count','reject')]

@dataclass(frozen=True)
class Method:
    operation: str
    policy: str
    mother_version: int
    def run(self, xs):
        if self.policy == 'reject' and None in xs:
            return ('rejected', None)
        ys = [x for x in xs if x is not None]
        if self.mother_version == 1 and self.policy == 'skip':
            ys = [x for x in ys if x != 0]  # injected defect
        if self.operation == 'count':
            return ('ok', len(ys))
        if not ys:
            return ('ok', None)
        if self.operation == 'minimum':
            return ('ok', min(ys))
        return ('ok', Fraction(sum(ys), len(ys)))

def generate(op, policy, version):
    if op not in OPS or policy not in POLICIES or version not in (1,2):
        return None
    return Method(op, policy, version)

def oracle(op, policy, xs):
    if policy == 'reject' and any(x is None for x in xs):
        return ('rejected', None)
    observed = tuple(x for x in xs if x is not None)
    n = len(observed)
    result = {'count': n,
              'minimum': min(observed) if n else None,
              'mean': Fraction(sum(observed), n) if n else None}
    return ('ok', result[op])

fixtures = [xs for n in range(4)
            for xs in product((-2, 0, 3, None), repeat=n)]

def evaluate(version, pairs):
    return sum(generate(op,p,version).run(xs) == oracle(op,p,xs)
               for op,p in pairs for xs in fixtures)

old = generate('mean','skip',1)
assert len(fixtures) == 85
assert old.run((0,3)) == ('ok', Fraction(3))
assert generate('mean','skip',2).run((0,3)) == ('ok', Fraction(3,2))
assert evaluate(1, DISCOVERY) < 255
assert evaluate(1, HOLDOUT) < 255
assert evaluate(2, DISCOVERY) == 255
assert evaluate(2, HOLDOUT) == 255
assert old.mother_version == 1
assert generate('median','skip',2) is None
assert generate('mean','unknown',2) is None
assert generate('count','reject',2).run((None,)) == ('rejected',None)
assert generate('count','skip',2).run((0,)) == ('ok',1)
for v in (1,2):
    print(v, evaluate(v, DISCOVERY), evaluate(v, HOLDOUT))
```

The injected defect removes valid zeros in skip-policy methods. The revision is manually specified, not autonomously learned. The same finite input alphabet is used across discovery and held-out operation-policy combinations; therefore this is a compositional fixture, not a statistically independent final holdout. A real G6 experiment must use fresh cases and independent task families after repair.

## 10. Qualification at each transfer level

Use Two-Ways CCC to express mandatory positive conditions and exclusion conditions. A candidate is admissible only when all mandatory conditions are established and no exclusion is triggered. Unknown evidence must remain unknown, not silently pass.

For D2, evaluate application behavior and side effects. For D3, independently evaluate the complete flow, including error recovery and state transitions. For D4, evaluate generated methods and the generator's family-level coverage, cost, abstention and failure correlations. For D5, evaluate future production performance under frozen external criteria. A generator's qualification does not automatically qualify its products. The proposer must not unilaterally weaken the evaluator.

## 11. Generational residual localization

A shared failure among generated children can originate in the Mother Method, shared tool, input representation, prompt framing, evaluator, or environment. Similar residuals alone do not establish causation. Use controlled branches from the same pinned base: child repair, generator repair, resource replacement, evaluator audit, and joint interventions where justified.

The fixture's injected defect is known by construction. In a real experiment the causal source must be localized through evidence. Preserve successful children as controls. Count independent task families and generator families, not just repeated executions. Learn the localization policy itself only when its comparative diagnostic performance improves.

## 12. Three-plane organization and shared resources

The Composition Plane records actual calls and flow structure. The Generational Plane records source artifacts, extraction events and generated methods. The Resource Plane records prompts, datasets, validators, tools, intermediate results and their actual dependencies. Differential lineage records revisions across these planes.

A shared validator or prompt template may explain correlated errors across otherwise unrelated methods. A new Mother version does not automatically invalidate every existing child. Impact analysis must distinguish affected, demonstrated unaffected, and unknown assets. Reuse is permitted only with compatible contracts, valid dependencies, qualification, authorization, freshness and integrity. Preserve old evidence with its original version references.

## 13. FIU-to-LLM feedback packages

A feedback package may contain a qualified contract, method implementation, applicability limits, counterexamples, residual categories, and a versioned generator. Provide only authorized information; raw traces may contain private data or secrets and must not be exported merely because a derived abstraction is useful.

```yaml
transfer_id: transfer-example-001
level: D4
direction: FIU-to-LLM
mechanism: external-tool-integration
source_asset_ref: aggregation-mother@2
contract_ref: aggregation-family@1
qualification_refs: [fixture-evidence@1]
qualification_scope: bounded-synthetic-domain
model_ref: null
prompt_version: null
training_update: false
sharing_scope: local
limitations: [no-real-model-evaluation, no-independent-governance]
```

This illustrative manifest is not a deployment authorization. A real binding must pin model and tool versions, permission decisions, data provenance, and evaluation policy. Training data requires separate authorization and contamination controls.

## 14. Comparative experimental architecture

| Arm | Architecture |
|---|---|
| A | Direct LLM generation per task |
| B | LLM with conventional retrieval and reusable tools |
| C | Hand-written parameterized factory or program synthesis baseline |
| D | LLM-to-FIU extracted generator with independent qualification |
| E | D plus qualified FIU-to-LLM feedback and controlled generator learning |

Match task demand, access to information, execution budget, and qualification rules. Report both fixed investment and marginal cost. Separate prompt-only, retrieval/tool, and parameter-training subarms of E. Include ablations removing generator feedback, resource reuse, and composition reuse. Use multiple seeds where applicable and report uncertainty clustered by task family. A strong conventional factory may outperform FIU; such a result is informative.

## 15. Comparative intelligence productivity

Following SPEC-012, intelligence productivity is qualified utility divided by lifecycle cost. Count generation, qualification, integration, execution, organization, learning, maintenance and governance. Include failed proposals and abstentions in the cost denominator. Report coverage and rejection separately; do not inflate productivity by excluding difficult tasks.

For equal qualified utility, independent production costs N*b, while distillation-assisted production costs F+N*r+M. The latter is cheaper only when N*(b-r)>F+M. For illustrative values N=30, b=20, r=10, F=100 and M=20, costs are 600 and 420. The reduction is 30%, and productivity increases by approximately 42.9% under equal utility. These are assumed costs, not measured LLM or FIU performance. If utility differs, compare the full ratio and mandatory qualification constraints.

## 16. Production organization intelligence and D5

The highest proposed transfer level concerns policies that select a generator, choose granularity, allocate qualification resources, reuse intermediate results, and decide when to repair, specialize or abstain. These policies can themselves be expressed as FIUs and evaluated on future production demands.

A candidate Production Organization FIU may choose between direct LLM generation, a conventional factory, an extracted Mother FIU, or a hybrid architecture. Its decision must account for demand scale, uncertainty, fixed investment, correlated defects and qualification capacity. Recursive production of such policies is bounded by depth, budget and external approval. This connects EXT-002 and EXT-003 without assuming unlimited recursive self-improvement.

## 17. MTE and complementary evolution

Cross-substrate distillation may support migration, specialization, coexistence and hybridization. LLMs may contribute flexible proposals and language-mediated abstraction; explicit FIUs may contribute durable contracts, reproducible execution, structured evidence and controlled evolution. SQL, numerical and symbolic components can provide specialized computation and verification. These are candidate responsibilities, not exclusive substrate boundaries.

The four collective learning leverage mechanisms remain distinct: generation, learning, resource and composition. Bidirectional transfer may influence all four, but their effects can overlap or interfere. Factorial or nested ablations should estimate these interactions rather than count the same savings multiple times.

## 18. Testable hypotheses and falsification

| ID | Hypothesis | Evidence against the hypothesis |
|---|---|---|
| BDL-H01 | Extracted application methods preserve scoped capability | Systematic contract violations on fresh cases |
| BDL-H02 | Extracted composition improves whole-flow performance | No improvement over matched workflow baseline |
| BDL-H03 | Extracted Mother Methods generalize to unseen combinations | No advantage over direct generation or conventional factory |
| BDL-H04 | Qualified FIU feedback improves future model-assisted production | No improvement under matched budgets or increased failure rate |
| BDL-H05 | Cross-child residuals improve generator repair | Repair fails on fresh families or harms controls |
| BDL-H06 | Learned production policies improve lifecycle productivity | Gains disappear after full cost accounting |
| BDL-H07 | Bidirectional integration provides complementary leverage | Hybrid system is dominated by a single-substrate baseline |

These refine the FIU program's H08 and related H03–H07 and H10 hypotheses. They are proposed tests, not established results.

## 19. MVP roadmap and governance

Begin with the deterministic fixture and a conventional factory. Next, run G0–G5 with a pinned LLM and isolated execution harness. Add G6 controlled feedback with fresh evaluation. Introduce a persistent registry and three-plane dependency records only when the simpler experiment establishes a useful need. Extend to independent domains, agent extraction and production policy learning in subsequent relays.

Bound candidate counts, recursion depth, runtime and spending. Keep deployment authorization separate from qualification. Prevent untrusted model output from expanding permissions. Retain immutable versions, allow rollback of internal state, and reconcile external effects separately. Independent governance must control evaluation changes, training permissions, and release decisions. No recursive learning mechanism may approve its own unrestricted expansion.

## 20. Conclusion and relay invitation

The proposed research moves from sharing knowledge to sharing methods, then to sharing the intelligence that generates and organizes methods. Its strongest claim is a research question: can implicit and explicit intelligence substrates exchange qualified production capabilities while retaining complementary advantages?

The deterministic laboratory demonstrates only the mechanics of a parameterized generator, a manually introduced repair, and finite-domain comparison. Real LLM extraction, persistent model learning, cross-domain transfer, and production-organization learning remain open. Negative results and stronger conventional baselines are welcome contributions.

> Distill observable capability, not presumed internal structure; qualify each transfer independently; learn the mechanisms of transfer only when comparative evidence supports improvement.

### Related repository assets

- [FIU-016 — LLM as a Potential Pioneer](../papers/FIU-016-LLM-as-a-Potential-Pioneer-of-Intelligence-Production.md)
- [FIU-017 — MTE and Growing Intelligence Production Systems](../papers/FIU-017-MTE-and-Growing-Intelligence-Production-Systems.md)
- [EXT-004 — Cross-Substrate IU Identity](EXT-004-Cross-Substrate-IU-Identity-and-MTE.md)
- [EX-010 — Active Mother Method Distillation Lab](../examples/EX-010-LLM-Implicit-Mother-Method-Distillation-Lab.md)
- [SPEC-009 — Qualification, Evidence and Residual Interfaces](../specs/SPEC-009-Qualification-Evidence-and-Residual-Interfaces.md)
- [SPEC-012 — Intelligence Productivity and MVP Evaluation](../specs/SPEC-012-Intelligence-Productivity-and-MVP-Evaluation.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

*Release note: v0.1.0 proposes a behavioral transfer framework and synthetic reference experiment. Repository links and figure assets are subject to release integration review.*
