# EXT-006 — From Agent Marketplaces to Intelligence Production Ecosystems

**Research program:** Flow Intelligence Units (FIU)  
**Version:** v0.1.0  
**Status:** Proposed extension and testable research hypotheses

## Abstract

Agent marketplaces make executable capabilities discoverable and commercially accessible. Their diversity can also provide evidence for the discovery of reusable intelligence structures. This extension investigates whether open IU/FIU contracts, Agent-to-FIU Distillation, generational production, shared resources, and independently qualified contributions can turn isolated application experience into durable collective production capability. The proposal preserves agent autonomy and existing marketplaces rather than assuming their replacement. It distinguishes the exchange of products from the exchange of means of production and from learning the organization of production itself. A bounded deterministic laboratory illustrates admission, reuse, and version-specific qualification. Economic and architectural advantages remain hypotheses requiring comparative evaluation.

![Agent-to-FIU and open collective learning](../figures/Fig-019-Agent-to-FIU-and-Open-Collective-Learning.png)

*Figure 19. Proposed transition from observable agent activity to reusable intelligence assets and collective learning. The diagram represents a research architecture, not a deployed ecosystem.*

## 1. Exploration as a source of intelligence

The Old Wild West analogy describes decentralized experimentation, not a judgment that contemporary agents lack engineering discipline. Agents, workflow builders, tool registries, and software marketplaces already implement useful forms of discovery, interoperability, specialization, and reuse. Their heterogeneous execution experience may expose task families, recurring calling paths, unexpected constraints, and counterexamples that a centrally designed system would miss.

The research question is whether this diversity can be preserved while reducing repeated rediscovery and integration. A marketplace transaction may solve a task without creating an independently reusable method. Conversely, a successful agent can already contain durable methods. The distinction is about what is retained and qualified, not about the label attached to the software.

## 2. Five coexisting ecosystem activities

| Activity | Principal exchange object | Additional obligation |
|---|---|---|
| Agent marketplace | Application or service | Service contract and accountability |
| Component ecosystem | IU or FIU | Capability and composition contracts |
| Generative ecosystem | Mother FIU and method family | Generator and child qualification |
| Integrated ecosystem | IIA and IDA capabilities | Whole-architecture qualification |
| Growing production ecosystem | Production and learning policies | Independent comparative evaluation |

These activities are not a maturity ranking. A direct agent service can remain the most economical solution for a rare task. A reusable component may be preferable for stable recurring demand. A generator becomes attractive only when its scope, qualification burden, and future demand justify investment.

## 3. Agent-to-FIU Distillation

Observable executions are candidate evidence, not access to private model reasoning. Distillation can operate at three granularities: an activity becomes a candidate IU; a recurring coordinated flow becomes a candidate FIU; a transferable method-generation pattern becomes a candidate Mother FIU. The D0–D8 protocol in FIU-019 frames demand, captures evidence, localizes structure, abstracts a candidate, implements it, qualifies it, integrates it, applies it, and learns from residuals.

A successful trace is insufficient for qualification. Negative cases, authorization, dependencies, state semantics, and failure behavior must be checked. An Agent Builder is a candidate MG-FIU only when its production contract and performance across a task family are established. Neither the builder's qualification nor its reputation automatically qualifies its products.

## 4. Open production architecture

```mermaid
flowchart TD
  A[Agent exploration] --> B[Authorized observable evidence]
  B --> C[Candidate IU FIU or Mother FIU]
  C --> D[Independent qualification]
  D -->|accepted| E[Federated asset registries]
  D -->|rejected or inconclusive| F[Residual records]
  E --> G[Contextual binding and composition]
  G --> H[Application outcomes]
  H --> F
  F --> I[Controlled learning experiments]
  I --> C
```

Registries need not share a single operator, storage engine, or commercial model. Federation requires resolvable identities, versioned contracts, evidence provenance, and explicit trust policies. A registry entry is a discovery opportunity, not an execution authorization. Local policy remains authoritative at the binding boundary.

## 5. Professional division of intelligence production

| Role | Contribution |
|---|---|
| Intelligence Explorer | Discover tasks, traces, and residuals |
| Application Specialist | Frame domain contracts and evaluate usefulness |
| IU/FIU Developer | Implement reusable capabilities |
| Generator Developer | Produce and improve method families |
| Resource Provider | Supply qualified tools, data, and intermediate results |
| Intelligence Integrator | Design and bind composite architectures |
| Qualification Provider | Produce independent evidence and counterexamples |
| Ecosystem Steward | Maintain governance, dispute resolution, and interoperability |

One participant may perform multiple roles, but conflicts of interest must be visible. Independent qualification requires meaningful separation of incentives and authority, not merely different function names in a program. Small projects may use external review or reproducible tests as intermediate safeguards.

## 6. Three-plane organization

The Composition Plane records actual and declared calling relationships. The Generational Plane records versioned production events and their sources. The Resource Plane records tools, observations, intermediate results, and actual dependencies. Shared Resource Plane resources are a subset of the Resource Plane, not automatically public assets.

Differential lineage crosses all three planes. A new version can change a capability, generator, resource, or integration policy without erasing history. These planes are logical views of typed records, not a requirement for three physical databases. Cross-plane localization helps distinguish a local defect from a shared generator or resource defect.

## 7. Contribution and admission contract

A contribution should contain enough information to reproduce its claim without requiring unrestricted disclosure of its source data. The following illustrative manifest is a candidate, not a qualified asset.

```yaml
contribution_id: contribution-001
source_execution_refs: [trace-101, trace-102]
extraction_level: flow
candidate_artifact_ref: inventory-summary@1
capability_contract_ref: inventory-summary-contract@1
observed_dependency_refs: [parser@2]
qualification_refs: []
known_limitations: [finite-input-domain]
sharing_scope: local
authorization_ref: null
```

Admission checks identity, integrity, rights, provenance, compatibility, qualification, and authorization separately. Missing evidence remains unknown. A candidate can be discoverable without being deployable. Revocation or expiry affects future admissibility; historical execution records remain pinned to their original versions. A contribution manifest is not a license or a grant of access.

## 8. Collective learning beyond artifact exchange

CL1 shares observations and outcomes. CL2 shares application methods. CL3 shares method families. CL4 shares generation capability. CL5 shares the capability to learn and improve generation. These levels identify different exchange objects and can coexist.

The highest level does not require a centralized learning controller. Multiple organizations can run independent experiments and exchange qualified abstractions or counterexamples. Raw traces, customer data, credentials, and proprietary assets need not leave their original trust boundary. Sharing an abstraction still requires appropriate rights and privacy review.

## 9. Four leverage mechanisms

Generation leverage amortizes generator construction across qualified children. Learning leverage transfers evidence across tasks and families. Resource leverage avoids redundant production of compatible intermediate results. Composition leverage reuses qualified organization patterns.

The effects may interact. Shared resources can reduce the marginal benefit of composition reuse; a better generator may increase the value of cross-child feedback. Measure combinations against strong baselines rather than summing independent percentage savings. EX-009 provides a synthetic factorial design; it does not establish empirical ecosystem effects.

## 10. Incentives and contribution accounting

An ecosystem should distinguish discovery credit, implementation credit, qualification credit, maintenance responsibility, and downstream usage. Attribution can follow generation, differential, and resource lineage without assuming that every ancestor caused the final utility. Commercial terms may include service fees, licensing, maintenance agreements, or open contributions; no particular payment mechanism is required by FIU.

Downloads and invocation counts are weak proxies for value. A useful contribution may prevent failures without being called frequently. A popular generator may also propagate correlated defects. Candidate ranking should therefore consider qualified utility, applicability, evidence freshness, total cost, and uncertainty. Avoid incentives that reward artifact proliferation or self-issued qualification.

## 11. Federated trust and governance

Participants should be able to select qualification authorities and reject incompatible policies. Trust is scoped to a contract, version, evidence domain, and time interval. A signature can establish origin and integrity but cannot establish semantic correctness. Cross-registry imports require local authorization and compatibility checks.

Untrusted traces and manifests must not become executable instructions. Least privilege, scoped credentials, isolation, bounded budgets, and explicit effect permissions are necessary. External effects cannot generally be undone by restoring internal state. Revocation propagation, reconciliation, and dispute handling require explicit operational policies. EXT-008 develops these governance questions further.

## 12. Minimal deterministic reference laboratory

The following standard-library example models two consumers, two versions of a method, a separate reference evaluator, and a local admission registry. It deliberately uses a tiny inventory aggregation contract: a tuple of nonnegative integers, including zero; output is the total and count. Boolean and negative values are invalid. The defective version drops zero observations. The second version preserves them. No real agent, marketplace, payment system, or autonomous distillation is involved.

```python
from dataclasses import dataclass
from itertools import product

@dataclass(frozen=True)
class Method:
    version: int
    drop_zero: bool

def valid(xs):
    return isinstance(xs, tuple) and all(type(x) is int and x >= 0 for x in xs)

def reference(xs):
    if not valid(xs):
        return ('reject', None)
    return ('ok', (sum(xs), len(xs)))

def execute(method, xs):
    if not valid(xs):
        return ('reject', None)
    ys = tuple(x for x in xs if not method.drop_zero or x != 0)
    return ('ok', (sum(ys), len(ys)))

fixtures = [xs for n in range(4) for xs in product(range(3), repeat=n)]
fixtures += [(-1,), (True,), [1]]
old, new = Method(1, True), Method(2, False)

class Registry:
    def __init__(self):
        self.qualified = set()
        self.revoked = set()
        self.cache = {}
        self.events = []
        self.calls = 0
    def qualify(self, method):
        ok = all(execute(method, x) == reference(x) for x in fixtures)
        if ok:
            self.qualified.add(method)
        return ok
    def call(self, consumer, method, xs, authorized):
        if not authorized or method not in self.qualified or method in self.revoked:
            return ('denied', None)
        if not valid(xs):
            return ('reject', None)
        key = (method, xs)
        hit = key in self.cache
        if not hit:
            self.cache[key] = execute(method, xs)
            self.calls += 1
        self.events.append((consumer, method.version, xs, hit))
        return self.cache[key]

r = Registry()
assert len(fixtures) == 43
assert not r.qualify(old)
assert r.qualify(new)
assert r.call('agent-A', old, (0, 2), True)[0] == 'denied'
assert r.call('agent-A', new, (0, 2), True) == ('ok', (2, 2))
assert r.call('agent-B', new, (0, 2), True) == ('ok', (2, 2))
assert r.calls == 1 and len(r.events) == 2
assert r.events[1][-1] is True
assert r.call('agent-B', new, (0, 2), False)[0] == 'denied'
assert r.call('agent-B', new, (0, 3), True) == ('ok', (3, 2))
assert r.calls == 2
r.revoked.add(new)
assert r.call('agent-A', new, (0, 2), True)[0] == 'denied'
assert len(r.events) == 3 and old.drop_zero
print('13 assertions passed; 43 qualification fixtures; 2 producer calls')
```

## 13. Interpretation and limitations

The laboratory enumerates 40 valid sequences over {0,1,2} of length zero through three and three invalid inputs. The corrected version matches the reference on all 43 fixtures. Two authorized consumers reuse the same exact result; a changed input triggers another computation. Unauthorized and revoked calls are denied before cache access. Historical event records remain available.

The registry is in memory, the authorization decision is a supplied Boolean, and the evaluator is separately expressed but not independently governed. The cache key is sufficient only for this pure, immutable toy domain. A deployed system must include tenant boundaries, contract versions, dependency snapshots, freshness, integrity, and access policy. The laboratory does not demonstrate cross-tenant sharing safety, real extraction, or general correctness beyond its fixtures.

## 14. Comparative economics

Let N denote future qualified task demands, b the independent per-task lifecycle cost, r the marginal cost with shared production capability, F the initial extraction and integration investment, and M(N) additional maintenance and governance cost. With equal qualified utility:

$$C_{ind}=Nb,\qquad C_{eco}=F+Nr+M(N).$$

The ecosystem has a cost advantage only if N(b-r)>F+M(N). For an illustrative N=30, b=20, r=10, F=100, and M=20, costs are 600 and 420: 30% lower cost and 42.9% higher productivity at equal utility. These are hypothetical units, not measured marketplace economics. Include unsuccessful candidates, qualification, integration, execution, organization, learning, maintenance, and governance in real accounting. Network growth may increase coordination costs faster than reuse benefits.

## 15. Comparative experimental arms

| Arm | Architecture |
|---|---|
| A | Direct LLM or agent execution |
| B | Conventional agent marketplace and workflow/tool reuse |
| C | B plus qualified reusable IU/FIU contracts |
| D | C plus shared Mother FIU and resource reuse |
| E | D plus controlled cross-family production learning |

Use identical task distributions, tools, permissions, budgets, and independent evaluators. Include a conventional deterministic library or factory wherever appropriate. Measure qualified task utility, total lifecycle cost, integration time, defect propagation, recovery time, and evidence completeness. Cluster results by task and generator family to avoid treating correlated child outcomes as independent samples. Report negative results and uncertainty.

## 16. Testable hypotheses

| ID | Hypothesis | Potential falsifier |
|---|---|---|
| ECO-H01 | Open contracts reduce repeated integration effort | No reduction against typed adapters |
| ECO-H02 | Agent distillation yields transferable FIUs | Held-out tasks fail or costs exceed direct reuse |
| ECO-H03 | Shared generators improve production economics | Qualification and maintenance erase savings |
| ECO-H04 | Cross-family evidence improves residual localization | Incorrect attribution or no improvement over provenance baseline |
| ECO-H05 | Qualified resource reuse reduces redundant work | Stale or incompatible reuse violates contracts |
| ECO-H06 | Federated qualification preserves local trust boundaries | Unauthorized binding or unacceptable coordination overhead |
| ECO-H07 | Production learning improves future productivity | No held-out gain at equal qualification standards |

These hypotheses refine FIU H02–H10; they do not replace the repository-level registry.

## 17. MVP implementation sequence

M0 establishes conventional agent, library, and workflow baselines. M1 introduces versioned contracts and local registries. M2 adds candidate extraction and generation events. M3 adds dependency-aware resource reuse. M4 introduces controlled residual localization and versioned repairs. M5 tests real agent and LLM adapters under explicit authorization. M6 evaluates federated contributions and collective productivity.

Begin with Python and SQLite, a single trust domain, pure computations, and reproducible fixtures. Introduce federation only after local admission, revocation, and evidence handling work. No marketplace infrastructure or payment layer is required to test the initial scientific claims.

## 18. Failure modes and open residuals

Potential failures include incompatible semantic contracts, duplicate assets, qualification shopping, malicious contributions, stale evidence, correlated generator defects, excessive coordination, concentration of trust, and leakage through supposedly abstract traces. A growing registry may become less useful if discovery and maintenance fail to scale.

Research should investigate qualification capacity, contribution deduplication, provenance-aware ranking, safe evidence abstraction, portability of reputation, and exit from failed dependencies. An ecosystem must support abstention, retirement, migration, and competing implementations. It must not force all agents into one representation or require all capabilities to become FIUs.

## 19. Relay opportunities

A useful relay could compare two independent registries using a shared capability contract but different trust policies. Another could measure whether extracting a generator from several agent workflows reduces future method production cost relative to a conventional template factory. A third could study how shared-resource revocation affects multiple method families. Publish task definitions, versioned manifests, negative cases, and cost accounting with each contribution. Protect source data and obtain appropriate permission before sharing evidence.

The central research opportunity is not merely a larger marketplace, but a learnable organization of intelligence production. This opportunity remains conditional on evidence that the organization improves qualified outcomes rather than adding overhead.

## 20. Conclusion and navigation

Preserve exploration diversity; qualify reusable intelligence; share production capability where justified; and learn production organization under independent governance. Agent services and FIU assets can coexist, compete, and complement each other across substrates. The proposed ecosystem is a research direction, not an established industrial transition.

Related documents: [FIU-018](../papers/FIU-018-From-Agentic-Exploration-to-Structured-Intelligence-Production.md), [FIU-019](../papers/FIU-019-Agent-to-FIU-Distillation-and-Integration.md), [FIU-020](../papers/FIU-020-Open-Agent-Ecosystems-and-Collective-Intelligence-Production.md), [SPEC-011](../specs/SPEC-011-Agent-Adapters-and-FIU-Interoperability.md), [SPEC-012](../specs/SPEC-012-Intelligence-Productivity-and-MVP-Evaluation.md), [EX-009](../examples/EX-009-Collective-Learning-Leverage-Experiment.md), [EX-011](../examples/EX-011-Agent-to-FIU-Extraction-and-Reuse-Lab.md), [EX-012](../examples/EX-012-Integrated-Intelligence-Production-MVP.md), [EXT-008](EXT-008-Governance-of-Recursive-and-Industrialized-Intelligence-Production.md).

**Release note:** v0.1.0 introduces a proposed ecosystem architecture and a deterministic reference fixture. Empirical marketplace comparisons, autonomous extraction, distributed governance, and economic validation remain open research work.
