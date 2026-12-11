# FIU Implementation — From Specifications to a Growing Intelligence Production MVP

**Research program:** Flow Intelligence Units (FIU)  
**Version:** v0.1.0  
**Status:** Proposed implementation roadmap; not a completed runtime.

[Repository overview](../README.md) · [Specifications and assets](../CONTENTS.md) · [Glossary](../GLOSSARY.md) · [Validation roadmap](../research/MVP-VALIDATION-ROADMAP.md)

## 1. Purpose and engineering strategy

The implementation effort investigates whether explicit organization of intelligence capabilities, method generation, shared resources and controlled learning improves qualified utility relative to total lifecycle cost. Start with independently testable mechanisms rather than a general-purpose agent platform. Preserve useful conventional algorithms, workflows and solvers as baselines and callable capabilities.

The first target is a reproducible, bounded Mother–Child FIU experiment. A generator produces a family of application methods; each child is independently qualified, bound and executed. Evidence is returned to a residual-localization procedure that may propose a child repair, generator repair or resource change. No candidate becomes active solely because its mother generated it.

## 2. Reference technology stack

- Python 3: deterministic reference algorithms, contracts, orchestration and experiment runners.
- SQLite: versioned object records, typed relations, evidence and dependency queries.
- JSON: portable manifests, fixtures and experiment outputs.
- Standard-library unittest: initial regression and counterexample tests.
- CLI: reproducible experiment execution before adding a service layer or GUI.

These are proposed defaults, not mandatory substrates. Pin actual dependency versions and record the execution environment when implementation begins. Keep external LLM and agent adapters optional; the deterministic kernel must run without network access or credentials.

## 3. Candidate implementation layout

The following is a future layout, not an inventory of existing files. This release introduces only this implementation README in this directory.

```text
implementation/
  README.md
  pyproject.toml
  src/fiu/
    contracts.py
    registry.py
    flow.py
    lineage.py
    resources.py
    qualification.py
    residuals.py
    delta.py
    learning.py
    metrics.py
    adapters/
    cli.py
  migrations/
  fixtures/
  tests/
  experiments/
  reports/
```

Add modules only when a bounded experiment requires them. Avoid premature distributed infrastructure, a universal workflow language or autonomous self-modification.

## 4. Specification-to-component mapping

| Component | Primary specification | Initial responsibility |
|---|---|---|
| Registry and contracts | [SPEC-001](../specs/SPEC-001-IU-Identity-and-Capability-Contract.md) | Stable identity, immutable versions, capability and scope |
| Flow runtime | [SPEC-002](../specs/SPEC-002-FIU-Structure-and-Flow-Semantics.md), [SPEC-003](../specs/SPEC-003-Recursive-Composition-and-Calling-Interfaces.md) | Flow instances, bounded calls and observable traces |
| Method factory | [SPEC-004](../specs/SPEC-004-Method-Generation-and-Application-Interfaces.md) | MG-FIU, AM-FIU and qualified artifact binding |
| Lineage | [SPEC-005](../specs/SPEC-005-Generational-Lineage-and-Mother-Child-Relations.md), [SPEC-006](../specs/SPEC-006-Multi-Plane-Organization-and-Indexing.md) | Typed events and three logical plane projections |
| Resources and Delta | [SPEC-007](../specs/SPEC-007-Shared-Resource-Contracts-and-Dependency-Management.md), [SPEC-008](../specs/SPEC-008-Delta-Aware-Reuse-and-Controlled-Evolution.md) | Version-pinned dependencies, impact and reuse decisions |
| Qualification and learning | [SPEC-009](../specs/SPEC-009-Qualification-Evidence-and-Residual-Interfaces.md), [SPEC-010](../specs/SPEC-010-Generational-Feedback-and-Collective-Learning.md) | Evidence gates, competing causes and feedback |
| Adapters | [SPEC-011](../specs/SPEC-011-Agent-Adapters-and-FIU-Interoperability.md) | Scoped delegation and observable distillation |
| Evaluation | [SPEC-012](../specs/SPEC-012-Intelligence-Productivity-and-MVP-Evaluation.md) | Qualified utility, lifecycle cost and comparisons |

## 5. Minimal data architecture

Use one SQLite database initially. Composition Plane, Generational Plane and Resource Plane are logical views, not three required databases. Differential Lineage is cross-cutting; it is not a fourth plane. Shared Resource Plane is a shared-scope subset of Resource Plane.

Start with the logical records defined by SPEC-006: `object_versions`, `relation_records`, `generation_events`, `differential_events`, `execution_calls`, `resource_dependencies`, `qualification_records` and `projection_checkpoints`. Extend only through explicit migrations. Record evidence and residual identities as required by SPEC-009 and SPEC-010.

Enforce foreign keys, immutable historical versions, transactional event writes, pinned bindings and explicit unknown dependency states. Historical derivation must be acyclic; runtime calls and feedback may form bounded cycles. Distinguish declared, observed and inferred dependencies. Projections are rebuildable from authoritative records and must expose their freshness.

## 6. Minimal execution and production loop

```mermaid
flowchart TD
    A[Frame task family] --> B[MG-FIU proposes child method]
    B --> C[Independent qualification]
    C -->|Qualified| D[Bind AM-FIU and resources]
    C -->|Rejected or inconclusive| G[Record evidence and residual]
    D --> E[Bounded execution]
    E --> F[Evaluate observed outcome]
    F --> G
    G --> H[Localize competing learning targets]
    H --> I[Propose controlled Delta]
    I --> J[Requalify candidate and affected dependencies]
    J -->|Admitted| K[Versioned activation]
    J -->|Not admitted| L[Retain baseline and evidence]
    K --> B
```

The MG-FIU generates method artifacts. An AM-FIU applies a qualified method. A GM-FIU is an AM-FIU whose application dynamically generates plans, paths or actions. Generated and generative are different properties. Mother and Child denote relative generation roles, not ranks of intelligence.

Each iteration must have explicit task scope, resource budget, termination conditions and qualification policy. Activation is a separate authorized decision; rejected or inconclusive candidates remain available as research evidence without being deployed.

## 7. Resource reuse and controlled Delta

Begin with shared tools and intermediate results. Record input snapshots, method versions, parameter values, upstream dependencies, freshness and authorization. Reuse requires compatibility, dependency validity, qualification, authorization, freshness and integrity. Unknown material dependencies block an unsupported reuse decision.

For a proposed Delta, classify impacted objects as affected, demonstrated unaffected or unknown. Recompute affected outputs; reuse only qualified unaffected outputs; investigate unknowns or conservatively recompute. A generator update does not automatically replace existing children. Compare retention, patching and selective regeneration before considering whole-family regeneration.

Use CDE-style isolated candidate state and reversible internal changes where applicable. External side effects require explicit reconciliation or compensation; internal rollback does not undo them.

## 8. Generational residual localization

A common failure across children is a signal, not proof of a defective mother. Test competing causes: child-local logic, generator logic, shared resource, input data, evaluator, environment and localization policy. Include successful children, independent task families and controlled comparisons. Do not count correlated child failures as independent evidence.

Promote a local repair into a shared method or resource only after its broader scope is qualified. Specialize shared assets when evidence supports distinct applicability conditions. Preserve original versions, dependencies and qualification records.

## 9. Bottom-up implementation milestones

| Stage | Deliverable | Admission criterion |
|---|---|---|
| M0 | Frozen fixtures and conventional baselines | Reproducible outcomes and comparable budgets |
| M1 | IU/FIU registry and bounded flow execution | Contract, identity and trace tests pass |
| M2 | Mother–Child generation and dual lineages | Independent child qualification and provenance tests |
| M3 | Shared resources and Delta-aware reuse | Dependency, invalidation and reuse counterexamples pass |
| M4 | Residual-driven method learning | Competing causes tested; repair evaluated on held-out tasks |
| M5 | Real LLM and agent adapters | Observable evidence, scoped permissions and matched comparisons |
| M6 | Collective production evaluation | Qualified utility, full cost and governance measured |

Stages are proposed research gates, not claims of completed implementation. Revisit earlier stages when new evidence invalidates assumptions.

## 10. Recommended first experiments

1. [EX-005 — Mother FIU and Child Method Family](../examples/EX-005-Mother-FIU-and-Child-Method-Family.md): reproduce the generator's zero-handling defect and controlled repair.
2. [EX-007 — Shared Tool and Intermediate Result Reuse](../examples/EX-007-Shared-Tool-and-Intermediate-Result-Reuse.md): distinguish compatible reuse from incompatible transformations.
3. [EX-006 — Generational Residual and Mother Method Repair](../examples/EX-006-Generational-Residual-and-Mother-Method-Repair.md): test competing causal worlds.
4. [EX-008 — Delta-Aware Recomputation](../examples/EX-008-Delta-Aware-Recomputation-and-Resource-Promotion.md): compare selective and full recomputation.
5. [EX-012 — Integrated Intelligence Production MVP](../examples/EX-012-Integrated-Intelligence-Production-MVP.md): integrate the bounded mechanisms before introducing external agents.

Then extend [EX-010](../examples/EX-010-LLM-Implicit-Mother-Method-Distillation-Lab.md) and [EX-011](../examples/EX-011-Agent-to-FIU-Extraction-and-Reuse-Lab.md) to real LLM and agent experiments. Their reference fixtures do not establish live-model or agent performance.

## 11. Proposed CLI and test workflow

The commands below describe a candidate interface; they are not currently provided by this repository.

```bash
python -m unittest discover -s tests
python -m fiu.cli init --db run.sqlite
python -m fiu.cli experiment --id EX-005 --db run.sqlite --seed 42
python -m fiu.cli experiment --id EX-007 --db run.sqlite --seed 42
python -m fiu.cli report --db run.sqlite --output report.json
```

A run report should contain fixture hashes, environment, seed, baseline identity, task and family counts, contract versions, resource bindings, evidence references, qualification outcomes, costs, unresolved residuals and failures. Record nondeterministic model settings and repeated trials when external adapters are introduced.

## 12. Comparative evaluation

Use the B0–B4 ladder in [BASELINES-AND-RELATED-WORK](../research/BASELINES-AND-RELATED-WORK.md) and [COMPARATIVE-EFFICIENCY-FRAMEWORK](../research/COMPARATIVE-EFFICIENCY-FRAMEWORK.md). Compare strong conventional workflows and method factories, not only naive independent generation. Match tasks, data, tools, budgets and acceptance criteria.

Intelligence Productivity = qualified utility / total lifecycle cost. Include generation, qualification, integration, execution, organization, learning, maintenance and governance costs. Report utility and cost separately, alongside failures, uncertainty and hard constraint violations. Do not trade away mandatory qualification or authorization for throughput.

Study Generation, Learning, Resource and Composition leverage individually and jointly. Use meaningful ablations, account for interaction effects and avoid double-counting savings. Synthetic arithmetic examples are not measured production gains.

## 13. Governance and external adapters

Keep registration, compatibility, qualification, authorization and deployment separate. Enforce scoped permissions, bounded recursion, timeouts and resource budgets. Treat external content as data rather than authority. Do not log credentials or unnecessary personal data. Unknown external effects require reconciliation before retries.

Agent-to-FIU distillation uses observable actions, outputs, contracts and evidence, not inaccessible private reasoning. Candidate extracted capabilities require independent qualification. LLM-assisted generator learning remains a behavioral research hypothesis; successful transfer does not prove an internal neural Mother FIU.

## 14. Engineering definition of done

A mechanism is ready for comparative research when its contract and scope are documented, tests and counterexamples are reproducible, evidence is versioned, relevant dependencies are tracked, baseline comparisons are fair, and failure states are visible. A passing fixture is not system-level validation. Independent replication and governance review remain separate gates.

## 15. Implementation relay

Contributors may implement one component, reproduce a reference experiment, improve a baseline, expose a counterexample or propose a different substrate. Preserve the original experiment and document the Delta, affected claims, evidence and remaining residuals. See [RELAY-INVITATION](../RELAY-INVITATION.md) and [OPEN-RESIDUALS-AND-RELAY](../research/OPEN-RESIDUALS-AND-RELAY.md).

The longer-term objective is not merely to automate method execution. It is to investigate whether product learning (PL1), generator learning (PL2), production organization learning (PL3) and production design learning (PL4) can improve intelligence production itself, under bounded and independently qualified conditions.

**Release boundary:** v0.1.0 is a specification-first research baseline. This document proposes an implementation path; it does not certify an operational FIU platform, real-model distillation, production security or comparative superiority.
