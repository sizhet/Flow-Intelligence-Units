# Claims and Evidence

**Research program:** Flow Intelligence Units (FIU)  
**Subtitle:** From Comparative Flow Structures to Industrialized, Integrated, and Growing Intelligence Production  
**Version:** v0.1.0  
**Status:** Research evidence ledger — proposed architecture and bounded reference verification  
**Review date:** 2026-12-10

## 1. Purpose

This ledger separates what the FIU research program defines, proposes, derives, demonstrates in finite reference experiments, and leaves open. It is intended to prevent an attractive architecture from being mistaken for an established empirical result, while preserving research openings for collective learning and independent replication.

![FIU research architecture](../figures/Fig-001-Flow-Intelligence-Units-Research-Architecture.png)

*Figure 1. Research architecture; arrows express proposed relationships, not demonstrated causal effects.*

The current release is specification-first. Its reference kernels illustrate engineering mechanisms rather than constitute a deployed intelligence production platform. The ledger complements the structural claims registry, hypothesis registry, comparative efficiency framework, and MVP roadmap.

## 2. Evidence vocabulary

| Class | Meaning | Admission criterion |
|---|---|---|
| DEF | Structural definition | Explicit terminology and scope; internal consistency |
| ARC | Proposed architecture | Identifiable interfaces, responsibilities and boundaries |
| DER | Mathematical derivation | Stated assumptions and reproducible reasoning |
| EXP | Executed reference experiment | Identifiable executable artifact, inputs, checks and observed result |
| HYP | Testable hypothesis | Comparator, measurable outcome and possible falsifier |
| OPN | Open research question | Explicit unresolved mechanism or boundary |

These are evidence types, not a linear confidence ranking. A definition is not empirically proven by adopting it. A correct derivation does not establish that its premises describe real workloads. An executed example may support feasibility within its fixture domain without supporting comparative superiority.

Use the following separate review states: proposed, derived-under-assumptions, fixture-verified, independently-replicated, system-validated, inconclusive, contradicted, and superseded. The current review assigns no system-validated or independently-replicated status to the integrated FIU architecture.

## 3. Review scope and reproducibility

The review inventoried 20 papers, 12 specifications, 12 examples and 8 extensions (52 Markdown files) in the available working directory. The Python blocks of all 20 example and extension documents were rerun in the local Python environment. EX-001 required materializing the corrected function as `stats.py` and its tests as a separate module; EX-002 required concatenating its three sequential blocks. Running their dependent blocks alone produced import/name errors; the assembled tests passed. The remaining 18 documents each contained a standalone Python block that exited successfully.

This is a same-reviewer rerun, not independent replication. The review did not execute all prose algorithms, validate every cross-reference, inspect a complete Git release tree, benchmark production systems, or audit every line of every paper. No real LLM, live agent, financial feed or distributed governance service was used in these reference reruns. SQLite was actually exercised in EXT-004. Figures are planned repository assets and their links require release-time verification.

## 4. Structural and architectural claims

The identifiers below are local ledger identifiers, not a replacement for the canonical H01–H10 hypothesis identifiers or the forthcoming structural registry. The scope column is essential to interpreting each claim.

| ID | Claim | Class / state | Primary source | Scope or missing evidence |
|---|---|---|---|---|
| CE-01 | IU is an identifiable, callable, composable and evaluable capability unit | DEF / proposed | FIU-003, SPEC-001 | Does not require autonomous learning |
| CE-02 | FIU realizes capability through organized interacting activities | DEF / proposed | FIU-002–004, SPEC-002 | Includes continuous and hybrid flows; not merely linear workflows |
| CE-03 | Step, per-node and whole-flow intelligence are distinct analytical levels | ARC / proposed | FIU-002, SPEC-002 | Whole-flow capability requires task evidence |
| CE-04 | Recursive composition supports perspective-relative granularity | ARC / proposed | FIU-004, SPEC-003 | No universal optimal granularity established |
| CE-05 | Method generation and application are separate responsibilities | DEF, ARC / proposed | FIU-005, SPEC-004 | Generated does not mean generative |
| CE-06 | Mother and Child are relative generation roles | DEF / proposed | FIU-006, SPEC-005 | Multi-source generation possible; no rank implication |
| CE-07 | Differential and generational lineages preserve different relations | ARC / proposed | FIU-007, SPEC-005 | Provenance is not causal proof |
| CE-08 | Cross-child residuals can guide competing causal tests | ARC, EXP / fixture-verified | FIU-008, EX-006 | Injected causes only; no general diagnostic accuracy claim |
| CE-09 | Composition, generation and resource views can share typed records | ARC / proposed | FIU-009, SPEC-006 | Logical views, not mandatory physical databases |
| CE-10 | Qualified compatibility, not kinship, determines reuse admissibility | ARC, EXP / fixture-verified | FIU-010, SPEC-007, EX-007 | Finite cache contract; no distributed safety proof |
| CE-11 | Promotion and specialization preserve versioned resource identity | ARC / proposed | FIU-011, EX-008 | Broader scope requires separate evidence and permission |
| CE-12 | Four leverage mechanisms can interact | ARC, DER / derived-under-assumptions | FIU-012, EX-009 | Synthetic cost model, not measured effects |
| CE-13 | Intelligence production can be organized as reusable production capability | ARC / proposed | FIU-013, EXT-002 | Industrialization is a research framing, not historical inevitability |
| CE-14 | Qualified utility per lifecycle cost is a productivity measure | DEF, DER / derived-under-assumptions | FIU-014, SPEC-012 | Utility and cost accounting must be comparable |
| CE-15 | IIA and IDA separate architecture products from design capability | ARC / proposed | FIU-015, EXT-003 | EDA analogy does not establish equivalent engineering maturity |
| CE-16 | LLM may provide transferable implicit generation capability | HYP / proposed | FIU-016, EX-010, EXT-005 | No live LLM experiment in current reference suite |
| CE-17 | MTE can include migration, specialization, coexistence and hybridization | ARC / proposed | FIU-017, EXT-004 | Cross-substrate equivalence is scoped |
| CE-18 | Agent exploration can supply reusable capability candidates | ARC / proposed | FIU-018–019, EX-011 | Simulated callers and human-authored traces only |
| CE-19 | Open ecosystems may share production capability and learning | ARC, HYP / proposed | FIU-020, EXT-006 | No federated deployment or network-effect evidence |
| CE-20 | Governance must constrain recursive production and learning | ARC, EXP / fixture-verified | EXT-008, SPEC-009 | Local admission checks only; not a security certification |

A mixed ARC/EXP entry means that a bounded mechanism was exercised, not that the full architecture was validated.

## 5. Mathematical claims and their assumptions

### 5.1 Comparative production economics

For N comparable demands, independent production costs `N*b`, and organized production costs `F + N*r + M(N)`. Under equal qualified utility and equivalent mandatory constraints, organized production is cheaper precisely when `N*(b-r) > F + M(N)`. If maintenance is constant M and b > r, the break-even demand is `(F+M)/(b-r)`; equality is not a strict advantage. If b <= r and overhead is nonnegative, this simple model gives no strict advantage.

Example: N=30, b=20, r=10, F=100, M=20 gives 600 versus 420 cost units, a 30% reduction and a 42.86% productivity increase at equal utility. These are arithmetic consequences, not measured savings. Nonlinear coordination, migration, failures and opportunity costs may reverse the comparison.

### 5.2 Qualification-limited throughput

Under homogeneous candidates, one evaluation per candidate, a single period, no initial backlog and fixed qualification yield p, expected qualified throughput is `p*min(G,Q)`. Increasing G above Q does not improve throughput under these assumptions. This is not a universal scaling law; correlated failures, evaluation errors, queueing, heterogeneous costs and changing candidate quality require richer models.

### 5.3 Approximate equivalence

At tolerance 0.1, values 0 and 0.09 match, as do 0.09 and 0.18, but 0 and 0.18 do not. Approximate pairwise equivalence is not generally transitive. This counterexample rules out unconditional identity merging through similarity chains; it does not establish the best clustering policy.

### 5.4 Qualification and reuse predicates

Mandatory positive conditions must hold and exclusion conditions must not hold. Unknown mandatory conditions do not justify admission. Compatibility, dependency validity, qualification, authorization, freshness and integrity are distinct checks. The logical rule is a proposed admission contract; its effectiveness depends on sound evidence and enforcement.

### 5.5 Factorial leverage

Generation (G), Learning (L), Resource (R) and Composition (C) leverage can be examined with up to 16 meaningful combinations. Main effects and interactions are conditional on the model, workload and design. In EX-009, the synthetic GLR and GLRC arms tie at 374 units versus 600 for the baseline. This is not evidence that all four mechanisms are always beneficial or that their effects add independently.

## 6. Executed example evidence

All rows below refer to the local rerun on the review date. A pass means the embedded checks completed, not that every proposed experiment in the document was performed.

| Evidence ID | Source | Observed result | Boundary |
|---|---|---|---|
| EV-EX01 | EX-001 | Six unittest cases passed for corrected mean | Manually assembled patch; no AI coding agent |
| EV-EX02 | EX-002 | Five worked cases passed for greedy and search | Finite allocation cases; manually specified selection |
| EV-EX03 | EX-003 | G1 shape passed, magnitude failed; G2 both passed | Synthetic curves, not market returns or trading performance |
| EV-EX04 | EX-004 | 14 fixture assertions passed | Sampled transverse geometry, not general continuous trajectory safety |
| EV-EX05 | EX-005 | 14 assertion statements passed | Injected generator defect and manual revision |
| EV-EX06 | EX-006 | 19 assertions passed; seven worlds by six branches | Known synthetic causes; evaluator masking and joint causes included |
| EV-EX07 | EX-007 | Four baseline versus two shared producer calls; two hits | In-memory exact reuse; no latency benchmark |
| EV-EX08 | EX-008 | 20 assertions passed; cold 6, threshold 1, tool 4, snapshot 6, rollback 0 recomputations | Explicit dependency fixture; not arbitrary dependency discovery |
| EV-EX09 | EX-009 | 14 assertions passed; all 16 cost arms computed | Assumed costs and interactions |
| EV-EX10 | EX-010 | 14 checks passed; development 0/2 to 2/2, fresh fixtures 3/6 to 6/6 | Human-authored demonstrations and generator revision; no live LLM |
| EV-EX11 | EX-011 | 18 assertions passed; two authorized caller bindings | Simulated agents, manually authored extraction |
| EV-EX12 | EX-012 | Two development residuals repaired; six fresh passes; six equivalent batch outputs, three versus six producer calls | Integrated local fixture, not full FIU deployment |

## 7. Executed extension evidence

| Evidence ID | Source | Observed result | Boundary |
|---|---|---|---|
| EV-EXT01 | EXT-001 | 12 assertions passed | Finite composition/scaling model |
| EV-EXT02 | EXT-002 | Reference checks passed; two old mixed-pass families versus two corrected all-pass families | Manually constructed higher-order generator |
| EV-EXT03 | EXT-003 | Two admissible designs at cost/latency (5,5) and (6,3); checks passed | Simulated substrate binding and costs |
| EV-EXT04 | EXT-004 | Correct SQL/Python matched 85/85 sequences; defective zero-dropping implementation mismatched 45 | Actual SQLite, finite integer/NULL domain |
| EV-EXT05 | EXT-005 | v1 discovery 165/255, held-out combinations 230/255; v2 both 255/255 | Synthetic method family, no actual bidirectional model distillation |
| EV-EXT06 | EXT-006 | 13 assertions passed; 43 qualification fixtures; two producer calls | Local registry and simulated identities |
| EV-EXT07 | EXT-007 | 12 assertions passed | Capacity and cost arithmetic, not empirical scaling laws |
| EV-EXT08 | EXT-008 | 13 assertions passed; ten admission decisions | Single-process governance gate, no distributed enforcement |

The number of assertion statements, test cases, task families, and independent observations must not be conflated. Exhaustive enumeration of a finite fixture domain is stronger than sampling within that domain, but says nothing automatically about a larger domain.

## 8. Canonical hypothesis crosswalk

| ID | Hypothesis | Current evidence | Required next test / falsifier |
|---|---|---|---|
| H01 | Common flow structure is useful across domains | ARC; EX-001–004 illustrations | Compare domain-specific and common representations; reject advantage if semantic loss or overhead dominates |
| H02 | IU/FIU contracts reduce integration cost | ARC; EX-011–012 | Measure repeated integration against typed conventional adapters; no savings falsifies claimed advantage in tested scope |
| H03 | Mother generation improves production efficiency | DER; EX-005, EX-009 | Compare with parameterized factories on unseen task families at equal quality; no net benefit challenges claim |
| H04 | Cross-child residuals improve mother learning | EX-006 | Blinded fault injection with competing causes; poor localization or regression challenges claim |
| H05 | Shared tools and intermediate results reduce total cost | EX-007 | Compare conventional caches and FIU-aware reuse including invalidation overhead; stale results or no savings challenge claim |
| H06 | Delta-aware reuse improves controlled proliferation | EX-008 | Randomized dependency changes, unknown edges and full recomputation oracle; unsafe reuse falsifies admissibility claim |
| H07 | Sharing generation capability improves collective learning | DER; EX-009 | Distributed task-family experiment against sharing methods; no future benefit after costs challenges claim |
| H08 | LLM exhibits transferable implicit generation/organization capability | OPN; synthetic EX-010, EXT-005 | Live model elicitation, competing abstractions, untouched tasks and strong baselines; failed transfer challenges functional hypothesis |
| H09 | Agent traces can be distilled into durable FIU assets | EX-011 | Real authorized traces, independent extraction and unseen applications; failure to transfer challenges claim |
| H10 | Intelligence production organization itself is learnable | ARC; EXT-002–003, EXT-007–008 | Compare frozen and learned production policies over future tasks; no improvement under fixed constraints challenges claim |

All ten remain research hypotheses. Fixture evidence narrows implementation uncertainty; it does not promote any of them to a general empirical law.

## 9. Evidence independence and competing explanations

Separate the producer, evaluator, policy authority and deployment decision wherever feasible. A separately written reference function is useful but is not organizational independence. Record common training sources, shared libraries, common evaluators and related task families. Repeated executions of one shared generator are not independent evidence of generator generality.

For generational diagnosis, retain successful children as controls. Test child, mother, shared resource, evaluator, task framing and environment changes separately, then test justified joint changes. A residual cluster is a localization clue, not proof of causation. Preserve baseline versions and avoid changing the oracle to make a candidate pass.

## 10. LLM, Agent and ASI boundaries

Observable output, public tool traces and reproducible behavior may support functional abstraction. They cannot establish hidden neural organization or the existence of a particular internal Mother Method. In-context guidance, external capability integration and parameter learning are different mechanisms. No reference experiment here trains a model or demonstrates persistent model-parameter learning.

The Agent marketplace discussion is an architectural and economic hypothesis, not a survey of current products. Existing workflow engines, registries, program synthesis and agent protocols must be treated as substantive baselines.

Potential ASI pathways are open research questions. More assets, higher throughput, lower cost, deeper recursion and greater task capability are distinct outcomes. No result in this release demonstrates ASI, inevitable progress toward ASI, or unbounded self-improvement.

## 11. Evidence record contract

```yaml
evidence_id: EV-EX07
claim_refs: [CE-10, H05]
artifact_ref: examples/EX-007-Shared-Tool-and-Intermediate-Result-Reuse.md
artifact_version: v0.1.0-draft
class: EXP
review_state: fixture-verified
execution_date: 2026-12-10
execution_scope: local-python-reference-kernel
comparison: independent-computation-vs-exact-shared-cache
observed_result:
  baseline_producer_calls: 4
  shared_producer_calls: 2
  cache_hits: 2
independent_replication: false
limitations:
  - synthetic-inputs
  - no-production-timing
  - single-process
release_commit: null
artifact_digest: null
```

The release commit and digest must be populated from the actual published artifact, not invented. Record environment, command, inputs, outputs, failed runs, evaluator version, permissions, and known dependencies when available. An evidence record may be superseded but historical observations must remain attributable to their original versions.

## 12. Reproduction procedure

Run reference code in an isolated environment without credentials or external effects. For EX-001 save the corrected second Python block as `stats.py`, save the third as `test_stats.py`, and run `python test_stats.py` in that directory. For EX-002 concatenate its Python blocks in document order and run the resulting script. For EX-003–012 and EXT-001–008 extract the standalone Python block and execute it. Do not use optimized Python mode because it disables assertions. Inspect code before running it. Preserve exit status and stdout/stderr. Record the Python and SQLite versions, artifact digests and any changes to the procedure. A nonzero exit must remain visible even if a subsequent corrected assembly passes.

## 13. Evidence promotion and release gates

A proposed claim may acquire fixture evidence after a reproducible run. Independent replication requires a separate reviewer or implementation with documented dependencies. System validation requires a predefined task distribution, meaningful baselines, independent evaluation, lifecycle accounting, uncertainty estimates and mandatory governance checks. Promotion is scoped to the tested capability and environment, not to the entire FIU program.

Before release: verify relative links and figure placement; freeze artifact versions and hashes; retain reference execution records; reconcile the structural and hypothesis registries; review all numerical claims for synthetic-versus-measured labeling; check related work; and ensure that no candidate is described as qualified beyond its evidence scope.

## 14. Open residuals and next research priorities

The most important remaining residuals are real cross-domain semantic preservation, robust generational diagnosis with unknown dependencies, comparative lifecycle cost, live LLM mother-method extraction, real agent interoperability, independent qualification at scale, and governed production-organization learning. Start with narrow task families and strong conventional baselines. Expand only when evidence supports expansion.

## 15. Navigation

- [Structural claims registry](STRUCTURAL-CLAIMS-REGISTRY.md)
- [Testable hypotheses](TESTABLE-HYPOTHESES.md)
- [Baselines and related work](BASELINES-AND-RELATED-WORK.md)
- [Comparative efficiency framework](COMPARATIVE-EFFICIENCY-FRAMEWORK.md)
- [Open residuals and relay](OPEN-RESIDUALS-AND-RELAY.md)
- [MVP validation roadmap](MVP-VALIDATION-ROADMAP.md)
- [Research boundaries and governance](RESEARCH-BOUNDARIES-AND-GOVERNANCE.md)
- [Productivity specification](../specs/SPEC-012-Intelligence-Productivity-and-MVP-Evaluation.md)
- [Integrated MVP](../examples/EX-012-Integrated-Intelligence-Production-MVP.md)

**Release principle:** Preserve the distinction between an idea, its formal expression, its bounded executable demonstration, and its independently established practical advantage. Evidence should guide the growth of intelligence production, not merely decorate its architecture.
