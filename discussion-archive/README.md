# FIU Research Discussion Archive

**Research program:** Flow Intelligence Units (FIU)  
**Subtitle:** From Comparative Flow Structures to Industrialized, Integrated, and Growing Intelligence Production  
**Release:** v0.1.0  
**Status:** Curated research history and open research material; not a verbatim conversation transcript.

## 1. Purpose

The Discussion Archive preserves the intellectual development of the FIU research program alongside its formal papers, specifications, examples, extensions, and evidence records. It records not only what was proposed, but also why a question arose, how alternative formulations were compared, which distinctions became necessary, and which questions remain unresolved.

The archive is intended to support Collective Learning and research Relay. A future contributor should be able to inherit a useful line of inquiry without having to accept every conclusion reached during its original development.

> Preserve the results of research, the evolution of the ideas that produced them, and the residuals that invite the next research contribution.

## 2. Archive navigation

| Document | Role |
|---|---|
| [README.md](README.md) | Archive purpose, reading guide, provenance rules, and contribution conventions. |
| [2026-12-10-RESEARCH-DISCUSSION.md](2026-12-10-RESEARCH-DISCUSSION.md) | Curated reconstruction of the December 10 research discussion, organized by intellectual transitions. |
| [CONCEPT-EVOLUTION.md](CONCEPT-EVOLUTION.md) | Evolution of terminology, distinctions, candidate architectures, and their motivations. |
| [KEY-INSIGHTS-AND-CONSENSUS.md](KEY-INSIGHTS-AND-CONSENSUS.md) | Consolidated research insights and working agreements, with their scope and evidence boundaries. |
| [OPEN-RESEARCH-QUESTIONS.md](OPEN-RESEARCH-QUESTIONS.md) | Questions inherited from the discussion and their prospective research Relay connections. |

The four companion documents are planned components of the v0.1.0 archive. Their inclusion in this index does not assert that they have already been generated or reviewed.

## 3. Relationship to the formal research corpus

The archive complements rather than replaces the formal corpus.

| Corpus | Primary responsibility |
|---|---|
| `papers/` | Research propositions, conceptual architectures, and arguments. |
| `specs/` | Candidate engineering contracts and interfaces. |
| `examples/` | Bounded demonstrations and reference laboratories. |
| `extensions/` | Further research directions and candidate mechanisms. |
| `research/` | Claims, evidence, hypotheses, baselines, comparative evaluation, residuals, and governance. |
| `discussion-archive/` | Intellectual provenance, concept evolution, and the context of research decisions. |

For a technical implementation, consult the relevant specification. For the evidence status of a proposition, consult the research ledger. A discussion agreement is not a substitute for either.

## 4. The central intellectual trajectory

The December 10 discussion began with a comparative question about four kinds of flow organization: Calling Paths, Method Learning and Generative Methods, Market Informetrics method generation, and Trajectory Channel Intelligence. The question was whether their common structural features could support a useful unified organization without erasing domain-specific semantics.

The inquiry developed through the following conceptual transitions. This is a thematic reconstruction, not a timestamped transcript or an assertion of exact conversational order.

| Transition | Intellectual development |
|---|---|
| T01 | Compare step, per-node, and whole-flow intelligence across four flow families. |
| T02 | Move from a possible Flow CCC formulation toward the complementary IU and FIU capability abstractions. |
| T03 | Distinguish recursive composition, granularity, and the organization of domain-specific flow semantics. |
| T04 | Separate Method Generation FIU from Application Method FIU; distinguish generated methods from generative methods. |
| T05 | Introduce Mother–Child FIU as relative generational roles rather than an intelligence hierarchy. |
| T06 | Distinguish differential lineage from generational lineage and localize residuals across both. |
| T07 | Recognize shared tools and intermediate results as resources with independent compatibility and qualification requirements. |
| T08 | Organize Composition, Generational, and Resource planes as complementary logical views. |
| T09 | Compare Generation, Learning, Resource, and Composition leverage, including interactions and costs. |
| T10 | Extend the inquiry from method discovery toward industrialized intelligence production, IIA, and IDA. |
| T11 | Formulate LLM implicit mother-method learning as a behavioral research hypothesis and propose active distillation. |
| T12 | Treat the Agent ecosystem as a source of exploratory intelligence and candidate reusable FIU assets. |
| T13 | Consolidate the need for qualification, governance, bounded recursion, and evidence-driven production learning. |

These transitions preserve the research motivation. They do not establish priority over related work or demonstrate that the proposed architecture is superior to existing systems.

## 5. Intellectual provenance and archive integrity

The archive distinguishes five source classes:

| Class | Meaning |
|---|---|
| ORIGINAL | An authenticated original message, image, or other source artifact, retained without substantive alteration. |
| CURATED | An editorial summary of available source material. |
| RECONSTRUCTED | A retrospective account assembled from available context, summaries, and formal research artifacts. |
| SYNTHESIS | A later conceptual integration or interpretation that may not have appeared explicitly in the original discussion. |
| FORMAL | A proposition or contract recorded in a versioned research document. |

These are provenance categories, not evidence grades. An original statement can be mistaken; a later synthesis can be useful without being an original quotation.

The default classification of the planned December 10 discussion document is CURATED/RECONSTRUCTED. The archive does not claim that a complete original conversation export or all original images are available. Missing passages must remain missing unless an authentic source is recovered. Do not invent quotations, timestamps, speaker turns, or exact sequences to fill gaps.

Where attribution is uncertain, use neutral language such as “the discussion developed the following distinction.” Attribute a particular proposal to a participant only when supported by the available record. Human–AI collaboration does not establish independent authorship, legal ownership, or scientific priority by itself.

## 6. Working consensus versus established evidence

A working consensus records an agreed research direction, definition, design choice, or hypothesis. It is not automatically a validated scientific claim.

The archive preserves distinctions between:

- a conceptual definition and an empirical proposition;
- a proposed architecture and an implemented system;
- a bounded reference experiment and independent replication;
- an observed model behavior and an inferred internal learning mechanism;
- a possible intelligence-production scaling pathway and demonstrated ASI evolution.

Use the evidence classes and identifiers in [Claims and Evidence](../research/CLAIMS-AND-EVIDENCE.md), the SC identifiers in [Structural Claims Registry](../research/STRUCTURAL-CLAIMS-REGISTRY.md), and H01–H10 in [Testable Hypotheses](../research/TESTABLE-HYPOTHESES.md). Archive entries should link to those records rather than create conflicting scientific status labels.

## 7. Concept evolution as a research asset

The evolution of a concept is often as informative as its final definition. The transition from Flow CCC to IU/FIU, for example, motivates a distinction between structural representation and callable capability organization. It does not require abandoning CCC or replacing Brain Units and Agents with a single abstraction.

Similarly, Mother–Child terminology helps express generational relations, while differential lineage expresses transformations between versions. Neither relation alone establishes qualification, compatibility, causation, or authority.

A useful concept history preserves the initial formulation, the motivating residual, alternatives, the revised formulation, retained domain constraints, and remaining uncertainty. Rejected formulations should be retained when they illuminate a boundary or prevent repeated mistakes.

The archive can therefore serve as a source of candidate method-learning observations. A reconstructed discussion is not, however, an instrumented execution trace, a complete causal account of discovery, or evidence that a model has learned a persistent method.

## 8. Candidate research-discussion record

The following optional YAML convention supports future indexing. It is not a mandatory new FIU runtime contract.

```yaml
archive_record_id: DA-20261210-001
revision: 1
research_date: 2026-12-10
record_type: concept_transition
provenance_class: RECONSTRUCTED
source_refs: []
source_completeness: partial_or_unverified
verbatim: false
initial_question: Can common flow structures support reusable intelligence organization?
candidate_formulations:
  - Flow CCC
  - Intelligence Unit and Flow Intelligence Unit
working_resolution: Distinguish structural representation from capability organization.
formal_refs:
  - ../papers/FIU-003-Intelligence-Units-and-Flow-Intelligence-Units.md
  - ../specs/SPEC-001-IU-Identity-and-Capability-Contract.md
hypothesis_refs: [H01, H02]
evidence_status: proposed
open_residuals:
  - Determine whether the abstraction improves integration against strong baselines.
review_status: pending
supersedes: null
```

The record is illustrative. Empty source references explicitly indicate that no authenticated source pointer is supplied. A later reviewer may add verified source references without silently changing the provenance of earlier revisions.

## 9. Archive maintenance and contribution

Contributors may submit a source correction, a concept-history clarification, a competing interpretation, a newly recovered original artifact, or a research Relay proposal.

A contribution should identify the affected record, explain the proposed change, state its source class, preserve the earlier revision, and link any affected formal claims or hypotheses. A new interpretation should be labeled as such rather than inserted into the historical account as if it were contemporaneous.

When a correction changes a formal proposition, submit the corresponding claim revision through the research registry and evidence process. Correcting a discussion summary does not automatically modify a specification or invalidate a qualified implementation.

Maintain a lightweight Markdown archive in v0.1.0. A searchable database, semantic index, differential concept graph, or automated research-history reconstruction may be investigated later if justified by actual research needs.

## 10. Privacy, publication, and AI collaboration

Only material appropriate for public research dissemination should enter the public archive. Do not publish credentials, private correspondence, personal identifiers, confidential datasets, proprietary traces, or third-party material without appropriate permission. A useful abstracted research record may be preferable to a raw conversation export.

Preserve authorized originals separately when available. A public curated archive is not a complete backup of a conversation, and it cannot guarantee restoration of lost messages or generated images. Record omissions or redactions without revealing the protected content.

AI-assisted drafting and reconstruction should be disclosed where relevant. Do not infer hidden model reasoning from a conversation, or claim that the archive captures private internal computation. Research attribution and publication metadata should follow the repository's reviewed authorship and citation policy.

## 11. From discussion to Collective Learning Relay

```mermaid
flowchart TD
    A[Research question and available source material] --> B[Curated discussion record]
    B --> C[Concept evolution and working consensus]
    C --> D[Formal claims and candidate contracts]
    C --> E[Open questions and competing explanations]
    D --> F[Comparative experiments and evidence]
    E --> G[Scoped research Relay]
    G --> F
    F --> H[Reviewed claim evolution]
    H --> I[New archive revision or new research record]
    I --> E
```

The loop is a candidate research organization, not a claim that scientific discovery follows a fixed linear process. Multiple lines of inquiry can coexist. Counterexamples, failed experiments, and better conventional alternatives are valuable contributions.

Consult [Open Residuals and Relay](../research/OPEN-RESIDUALS-AND-RELAY.md) for registered research opportunities and [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md) for implementation dependencies. The archive should help contributors understand why those tasks matter, without requiring them to reproduce the original discussion.

## 12. Recommended reading paths

For a new reader: start with [START-HERE](../START-HERE.md), then read the curated discussion and key insights when available.

For a conceptual researcher: follow the concept evolution document into the formal papers and structural claims registry.

For an engineer: use the discussion as motivation, then follow the specifications, examples, and MVP roadmap.

For an independent reviewer: prioritize the evidence ledger, testable hypotheses, [Baselines and Related Work](../research/BASELINES-AND-RELATED-WORK.md), and [Research Boundaries and Governance](../research/RESEARCH-BOUNDARIES-AND-GOVERNANCE.md).

For a Relay contributor: begin with an open question, identify its registered residual, select a strong baseline, and propose a bounded deliverable.

## 13. Release boundary

The v0.1.0 archive is a curated intellectual-history layer of a specification-first research program. It is not a complete historical transcript, an independent replication, a systematic literature review, or proof of the originality or practical superiority of FIU.

The objective is to make research ideas easier to inherit, examine, challenge, and extend while preserving uncertainty and source integrity.

Return to the [repository README](../README.md).
