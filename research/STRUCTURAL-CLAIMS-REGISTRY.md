# Structural Claims Registry

**Research program:** Flow Intelligence Units (FIU)  
**Subtitle:** From Comparative Flow Structures to Industrialized, Integrated, and Growing Intelligence Production  
**Version:** v0.1.0  
**Status:** Proposed research registry and versioning convention  
**Date:** 2026-12-10

## 1. Purpose

The FIU program treats intelligence capabilities, their composition, their generation and their evolution as identifiable research objects. The same principle can be applied to the claims made about those capabilities. A claim should be locatable, interpretable within a perspective, comparable with alternatives, traceable to evidence and revisable without destroying its history.

This registry is a proposed organization of research claims, not a declaration that the claims are true. It complements [Claims and Evidence](CLAIMS-AND-EVIDENCE.md), which owns the evidence ledger, and [Testable Hypotheses](TESTABLE-HYPOTHESES.md), which will own experimental protocols for H01–H10. The registry supplies stable structural identifiers and dependency relationships across these documents.

![Three-plane intelligence organization](../figures/Fig-009-Three-Plane-Intelligence-Organization.png)

*Figure 9. The proposed three-plane architecture provides an analogy for organizing research assets; claim dependencies are not themselves runtime FIU calls.*

## 2. Identity and classification

A Structural Claim (SC) is a versioned proposition or explicit design convention with a declared scope and interpretation. Its identity is distinct from its wording, supporting document, evidence and review decision. `SC-001@1` identifies the first revision of a claim; the repository release version is independent of that revision.

Use DEF, ARC, DER, EXP, HYP and OPN with the meanings established in the evidence ledger. A claim may have several classes, but a reference experiment supporting one mechanism does not validate the enclosing architecture. Definitions are evaluated for consistency and usefulness, not treated as empirical discoveries. Normative requirements are evaluated for conformance and their intended safety or utility outcomes separately.

The registry uses SC identifiers without replacing CE ledger identifiers, EV evidence identifiers, H01–H10 hypothesis identifiers or extension-local hypothesis identifiers. The mappings below are many-to-many. The evidence ledger remains authoritative for reported experimental outcomes.

## 3. Canonical structural claims

All entries begin at revision 1. The dependency column denotes conceptual prerequisites, not logical entailment. `—` means no prerequisite is registered here. A failure of a prerequisite triggers review, not automatic rejection of every dependent claim.

### Track A — Structural unification

| ID | Claim | Class | Prerequisites | Ledger / hypothesis | Source |
|---|---|---|---|---|---|
| SC-001 | An IU is an identifiable, callable, composable and evaluable capability unit; autonomous learning is optional. | DEF | — | CE-01 / H02 | FIU-003, SPEC-001 |
| SC-002 | An FIU is an IU realizing capability through organized interacting intelligence activities. | DEF | SC-001 | CE-02 / H01 | FIU-002–003, SPEC-002 |
| SC-003 | Step/transition, per-node and whole-flow intelligence are distinct analytical levels. | ARC | SC-002 | CE-03 / H01 | FIU-002, SPEC-002 |
| SC-004 | Flow schema, instance, execution trace and family are distinct objects. | DEF | SC-002 | CE-02 / H01 | SPEC-002 |
| SC-005 | Composition and granularity are recursive and perspective-relative. | ARC | SC-001, SC-002 | CE-04 / H02 | FIU-004, SPEC-003 |
| SC-006 | Capability identity is distinct from implementation, binding, execution and qualification identity. | DEF | SC-001 | CE-01, CE-17 / H02 | SPEC-001, EXT-004 |

**Scope and challenges.** Common flow vocabulary must preserve continuous geometry, event semantics, parallel joins and recursive execution rather than reduce every process to a linear list. A trace alone is not a reusable method. Whole-flow capability is not established by the success of its parts. Test whether the abstraction introduces adapters or loses domain-specific semantics relative to native representations. Granularity Relay is a candidate policy, not a universal optimum.

### Track B — Generational intelligence

| ID | Claim | Class | Prerequisites | Ledger / hypothesis | Source |
|---|---|---|---|---|---|
| SC-007 | Method Generation FIU and Application Method FIU express distinct responsibilities. | DEF, ARC | SC-002, SC-006 | CE-05 / H03 | FIU-005, SPEC-004 |
| SC-008 | Generative Method FIU is an application method that dynamically generates plans, paths or actions; generated does not imply generative. | DEF | SC-007 | CE-05 / H03 | FIU-005 |
| SC-009 | Mother and Child are relative generation roles, not intelligence ranks; multi-source generation is allowed. | DEF | SC-007 | CE-06 / H03 | FIU-006, SPEC-005 |
| SC-010 | Differential derivation and generational production are distinct provenance relations. | ARC | SC-006, SC-009 | CE-07 / H04 | FIU-007, SPEC-005 |
| SC-011 | Cross-child residuals can guide competing causal experiments. | ARC, EXP | SC-009, SC-010 | CE-08 / H04 | FIU-008, EX-006 |
| SC-012 | Learning a shared generator may improve multiple children more efficiently than independent repairs. | HYP | SC-009, SC-011 | CE-08, CE-12 / H03, H04 | FIU-008, FIU-012, EX-005 |

**Scope and challenges.** Generation does not confer qualification. A new Mother version does not automatically invalidate or replace old children. Provenance does not establish causality: shared resources, evaluators, environments and local defects are competing explanations. A generator repair can cause regressions or amplify correlated errors. Compare child repair, generator repair, resource repair and evaluator replacement under controlled Delta experiments.

### Track C — Organization and collective leverage

| ID | Claim | Class | Prerequisites | Ledger / hypothesis | Source |
|---|---|---|---|---|---|
| SC-013 | Composition, Generational and Resource planes are distinct logical views of related records. | ARC | SC-005, SC-010 | CE-09 / H02, H04 | FIU-009, SPEC-006 |
| SC-014 | Shared Resource Plane enables resource reuse across related or unrelated units subject to qualified compatibility. | ARC, EXP | SC-006, SC-013 | CE-10 / H05 | FIU-010, SPEC-007, EX-007 |
| SC-015 | Delta-aware reuse requires valid dependencies and evidence of unaffected computation. | ARC, EXP | SC-010, SC-014 | CE-10 / H06 | SPEC-008, EX-008 |
| SC-016 | Resource promotion and specialization preserve versioned identity and require scope-specific qualification. | ARC | SC-014, SC-015 | CE-11 / H05, H06 | FIU-011, EX-008 |
| SC-017 | Generation, Learning, Resource and Composition leverage may interact rather than add independently. | ARC, DER | SC-012, SC-014, SC-005 | CE-12 / H07 | FIU-012, EX-009 |
| SC-018 | Sharing generation and production-learning capability may yield collective leverage beyond sharing results or methods. | HYP | SC-012, SC-017 | CE-12, CE-19 / H07 | FIU-012, FIU-020 |

**Scope and challenges.** The three planes need not be separate physical databases. Differential evolution cuts across all three. Kinship is neither necessary nor sufficient for reuse. Unknown dependencies cannot justify a claim of unaffected computation. Promotion does not confer access rights. Collective evidence must distinguish observation counts from independent task and family counts. Negative interactions, duplicated effort and coordination costs can erase leverage.

### Track D — Industrialized production and MTE

| ID | Claim | Class | Prerequisites | Ledger / hypothesis | Source |
|---|---|---|---|---|---|
| SC-019 | Intelligence production capability can itself be a product and a learning object. | ARC | SC-007, SC-009 | CE-13 / H03, H10 | FIU-013, EXT-002 |
| SC-020 | Qualified utility divided by full lifecycle cost is a conditional productivity measure. | DEF, DER | — | CE-14 / H03, H07, H10 | FIU-014, SPEC-012 |
| SC-021 | Generation-only scaling cannot increase expected qualified throughput above a fixed qualification bottleneck under the stated homogeneous model. | DER | SC-020 | CE-14 / H10 | EXT-001, EXT-007 |
| SC-022 | Integrated Intelligence Architecture and Intelligence Design Automation distinguish architecture products from design capabilities. | ARC | SC-005, SC-019 | CE-15 / H10 | FIU-015, EXT-003 |
| SC-023 | LLM behavior may contain transferable implicit method-generation and organization capability. | HYP | SC-007, SC-019 | CE-16 / H08 | FIU-016, EX-010, EXT-005 |
| SC-024 | Cross-substrate substitution requires scoped qualification beyond observed output equality. | ARC, EXP | SC-006 | CE-17 / H02, H08 | EXT-004, SPEC-009 |
| SC-025 | Bidirectional LLM–FIU distillation may preserve complementary capabilities through independently qualified transfer. | HYP | SC-023, SC-024 | CE-16, CE-17 / H08 | EXT-005 |
| SC-026 | Production learning may target products, generators, organization and production design. | ARC, HYP | SC-019, SC-022 | CE-13, CE-15, CE-17 / H10 | FIU-017, EXT-002 |
| SC-027 | MTE includes migration, specialization, coexistence and hybridization. | ARC | SC-024 | CE-17 / H02, H10 | FIU-017, EXT-004 |

**Scope and challenges.** The EDA analogy is a research heuristic, not a claim of physical equivalence or mature automation. Approximate equivalence is not generally transitive. Context guidance, tool integration and parameter learning are different mechanisms. Human-authored generator demonstrations do not establish actual LLM learning. Production productivity, stock and task capability must be reported separately. Potential ASI pathways remain open research questions; none of these claims implies ASI or unbounded recursive improvement.

### Track E — Open ecosystems and governance

| ID | Claim | Class | Prerequisites | Ledger / hypothesis | Source |
|---|---|---|---|---|---|
| SC-028 | Observable Agent activity can supply candidate IU, FIU and Mother FIU assets through qualified extraction. | ARC, HYP | SC-002, SC-007, SC-006 | CE-18 / H09 | FIU-018–019, SPEC-011, EX-011 |
| SC-029 | Open ecosystems may support federated professional specialization and shared production learning. | ARC, HYP | SC-018, SC-028 | CE-19 / H07, H09 | FIU-020, EXT-006 |
| SC-030 | Registration, compatibility, qualification, authorization and deployment are distinct admission decisions. | ARC | SC-006 | CE-20 / H02, H09 | SPEC-009, SPEC-011 |
| SC-031 | Recursive production requires bounded resources, delegation, independent qualification and termination controls. | ARC, EXP | SC-009, SC-030 | CE-20 / H06, H10 | EXT-008, SPEC-003 |
| SC-032 | Governance methods may learn, but cannot authorize their own relaxation of mandatory constraints. | ARC, HYP | SC-026, SC-030, SC-031 | CE-20 / H10 | EXT-008 |

**Scope and challenges.** Agent traces are observable artifacts, not privileged access to internal reasoning. Agent Builder is only a candidate Mother FIU. Sharing abstractions does not imply permission to share source data. Local admission checks are not a distributed security proof. State rollback does not reverse external effects. Governance authority remains distinct from governance intelligence; mandatory restrictions cannot be traded away for productivity.

## 4. Evidence and review state

The registry does not promote a claim merely because its source contains executable code. For SC-011, SC-014, SC-015, SC-024 and SC-031, the ledger records bounded mechanism demonstrations in EX-006, EX-007, EX-008, EXT-004 and EXT-008 respectively. SC-021 is a conditional derivation. All architecture-wide comparative advantages remain proposed or hypothetical. No integrated architecture claim is assigned independently-replicated or system-validated status here.

A claim record may reference several evidence records with different scopes and outcomes. Evidence can support, challenge, delimit or be irrelevant to a particular revision. An inconclusive result must not be silently converted into support. A failed implementation test may challenge an implementation rather than the structural claim; this distinction must be justified, not assumed.

## 5. Claim relation vocabulary

| Relation | Meaning |
|---|---|
| REQUIRES | Conceptual prerequisite or explicit premise |
| REFINES | More specific proposition with a declared scope |
| CONTRASTS_WITH | Alternative framing or competing proposition |
| SUPPORTED_BY | Evidence supporting a scoped aspect |
| CHALLENGED_BY | Evidence or counterexample challenging a scoped aspect |
| DERIVES_FROM | Differential revision of a proposition |
| PROPOSED_BY | Research activity or contributor proposing a claim |
| TESTED_BY | Experimental protocol or hypothesis identifier |
| SUPERSEDES | Explicitly approved replacement within a stated scope |

REQUIRES is not a proof relation. DERIVES_FROM records revision history and must be acyclic. A new claim proposed by a research FIU may have generational provenance, but this is not identical to revision history. Feedback and debate can form cycles without making the historical revision graph cyclic. Contradictory claims can coexist as candidates.

```mermaid
flowchart LR
  C[Claim revision] -->|REQUIRES| P[Premise revision]
  C -->|TESTED_BY| H[Hypothesis protocol]
  C -->|SUPPORTED_BY| E[Scoped evidence]
  C -->|CHALLENGED_BY| R[Counterexample or residual]
  R --> D[Candidate claim Delta]
  D --> V[Independent review]
  V --> N[New revision or competing claim]
  N -->|DERIVES_FROM| C
```

## 6. Candidate record contract

```yaml
claim_id: SC-024
revision: 1
release_ref: v0.1.0
claim_type: [ARC, EXP]
statement: Cross-substrate substitution requires scoped qualification beyond observed output equality.
perspective: capability-contract
scope:
  applies_to: candidate cross-substrate implementations
  exclusions: [unqualified substitutions, unrestricted equivalence]
prerequisite_refs: [SC-006@1]
ledger_refs: [CE-17]
hypothesis_refs: [H02, H08]
evidence_refs: [EV-EXT04]
review_state: proposed
bounded_mechanism_state: fixture-verified
counterexample_refs: []
limitations:
  - finite integer and missing-value input domain in reference experiment
  - no universal substitution guarantee
previous_revision_ref: null
approval_ref: null
```

This is a proposed record format, not an existing registry service. The evidence identifier must resolve to the ledger before ingestion. A null approval reference means no independent approval is asserted. The broad review state and bounded mechanism state are intentionally separate.

## 7. Perspective, localization and counterexamples

Use UTN-like stable names and CCC-style structural descriptors to locate claims by capability, scope, assumptions, evidence class and research track. Candidate retrieval may use text or metric similarity; qualification must inspect the actual proposition, scope and exclusions. Similar wording does not establish identical meaning.

A counterexample record should identify the claim revision, input or environment, expected consequence, observed outcome, provenance, reproducibility, alternative explanations and the exact scope challenged. For example, tolerance-based similarity of 0 to 0.09 and 0.09 to 0.18 at tolerance 0.1 does not imply similarity of 0 to 0.18. This refutes unrestricted transitivity, not every possible identity policy.

For a scoped admission rule, use Two-Ways CCC: required positive conditions must hold and exclusion conditions must not hold. Unknown evidence is not positive evidence. Boolean combinations of conditions may be necessary. Do not reduce empirical truth to a registry admission predicate.

## 8. Differential claim evolution

A Claim Delta records changes to statement, scope, assumptions, dependencies, evidence links or review state. Preserve the old revision and its evidence. Typographical changes may be editorial; semantic narrowing, broadening or changed premises require a new revision and impact review. A fundamentally different proposition receives a new SC identity and an explicit relationship to the old one.

Example: SC-012@1 proposes conditional shared-generator learning leverage. A future revision might restrict the claim to families with demonstrated common causal mechanisms and sufficiently low requalification cost. Such narrowing requires evidence; it must not be represented as already approved. A contrary result on an in-scope workload should remain visible rather than be erased by retrospective scope changes.

Use CDE-style isolated candidate edits and compare implications before approval. Review dependent claims and hypothesis protocols; preserve original experiment records. Historical results remain attached to the versions actually tested.

## 9. Registry maintenance and Relay

A contributor can propose a new claim, supply a counterexample, clarify a premise, replicate an experiment or propose a competing architecture. Record contribution provenance and permitted sharing scope. Independent review should distinguish conceptual consistency, empirical support and authorization to change the canonical registry. No contributor or automated research FIU should silently promote its own claim to validated status.

A minimal implementation can use Markdown tables and versioned Git commits. A later SQLite registry could store claim versions, typed relations, evidence links and review decisions, with foreign keys and immutable historical revisions. Graph traversal can locate potentially affected claims, but cannot decide truth. Research organization itself may become a learning object only after comparative evaluation of retrieval accuracy, review cost and missed contradictions.

## 10. Release checklist and navigation

Before release, resolve all SC, CE, EV and H references; check dependency cycles, source filenames, figure paths and scope consistency; distinguish proposed protocols from executed experiments; preserve negative evidence; and record the review date and reviewer role. This document introduces 32 SC identifiers without renumbering existing claims or hypotheses.

- [Claims and Evidence](CLAIMS-AND-EVIDENCE.md)
- [Testable Hypotheses](TESTABLE-HYPOTHESES.md)
- [Baselines and Related Work](BASELINES-AND-RELATED-WORK.md)
- [Comparative Efficiency Framework](COMPARATIVE-EFFICIENCY-FRAMEWORK.md)
- [Open Residuals and Relay](OPEN-RESIDUALS-AND-RELAY.md)
- [MVP Validation Roadmap](MVP-VALIDATION-ROADMAP.md)
- [Research Boundaries and Governance](RESEARCH-BOUNDARIES-AND-GOVERNANCE.md)

**Release note:** v0.1.0 establishes a proposed structural claims registry. It does not establish empirical truth, independent replication, production readiness or ASI capability. Planned sibling documents and figures require final repository link verification.

> Organize claims so that evidence can change them, counterexamples can delimit them, and future researchers can inherit their history without inheriting unsupported certainty.
