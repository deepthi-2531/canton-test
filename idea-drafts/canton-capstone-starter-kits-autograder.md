## Development Fund Proposal: Canton Builder Capstone Kits and Autograder

**Author:** Srikanth (BitDynamics)
**Status:** Submitted
**Created:** 2026-03-21

---

## Abstract

This proposal requests funding for an open-source capstone and evaluation framework for Daml 3 and Canton learning programs.

If the Canton ecosystem wants to attract more application developers, it cannot stop at documentation and lecture-style training. Developers commit to an ecosystem when they can go from reading concepts to successfully shipping a realistic first project. Today that step is still too manual. Workshops, internal enablement efforts, hackathons, and training programs repeatedly rebuild the same starter repositories, acceptance checks, grading scripts, and instructor guidance.

The Canton ecosystem increasingly needs repeatable, hands-on project environments that let learners prove they can apply Daml 3 concepts in realistic workflows, and that let instructors, maintainers, and certification operators evaluate those outcomes consistently. A shared capstone layer reduces friction between learning and building, shortens time-to-first-useful-project, and makes it easier for new developers to stay engaged long enough to become real ecosystem contributors.

The proposed project, **Canton Capstone Starter Kits and Autograder**, provides:

- reusable starter repositories for guided Daml 3 and Canton capstone projects
- a deterministic autograder and validation harness
- machine-readable and human-readable scoring reports
- CI-friendly grading flows suitable for workshops, training programs, and certification support
- instructor and learner documentation for running, extending, and evaluating capstones

The goal is not to replace curriculum design or create a full LMS. The goal is to provide the missing execution and assessment infrastructure that makes hands-on learning, workshops, and future certification programs much easier to run.

---

## Specification

### 1. Objective

The objective is to make hands-on Daml 3 and Canton learning environments easier to launch, easier to evaluate, and easier to reuse across the ecosystem.

The broader ecosystem objective is to improve developer conversion: move more learners from passive familiarity to confident project delivery, and make high-quality hands-on learning assets reusable enough that every new program does not start from zero.

The intended outcome is that a Canton educator, DevRel team, workshop lead, or certification operator can:

- start from a working capstone repository instead of creating exercises from scratch
- evaluate learner submissions with deterministic checks instead of manual inspection alone
- generate reviewable score reports for learners and maintainers
- reuse the same kits across training cohorts, hackathons, and contributor enablement efforts
- evolve the capstones incrementally as Daml 3 and Canton patterns change

This proposal is explicitly framed as **assessment infrastructure** and **hands-on developer enablement tooling**, not as a training-content replacement.

### 2. Implementation Mechanics

The project will be delivered as:

- three to four reusable capstone starter repositories
- a Python CLI-based autograder and evaluator harness
- GitHub Action and CI integration examples
- instructor and learner guides

#### A. Starter Kit Scope

The first release will include a bounded set of capstone kits:

- **Foundations Capstone Kit**
  - basic multi-party Daml application
  - templates, choices, signatories, observers
  - Daml Script validation and starter tests

- **Application Developer Capstone Kit**
  - integration-oriented project using current Daml 3 application patterns
  - API-facing or service-facing project structure
  - realistic failure and validation paths

- **Migration Capstone Kit**
  - intentionally outdated or partially migrated project scaffold
  - learner must bring it to a current Daml 3-compatible state
  - checks for removed tooling and deprecated integration patterns

- **Architecture / Design Capstone Kit** (optional in v1, or included as a lighter track)
  - repo scaffold plus structured design deliverables
  - multi-synchronizer or privacy-aware design reasoning
  - rubric-based validation rather than full runtime grading

#### B. Autograder Model

The autograder will evaluate capstone submissions using a deterministic layered approach:

- repository structure checks
- build and test execution
- required artifact presence
- forbidden or deprecated pattern detection
- scenario-specific output validation
- rubric scoring and feedback generation

The first implementation will use a real Daml 3 SDK project setup rather than simulated repository structures, so the framework validates actual build, test, and migration workflows that developers will encounter in practice.

The evaluator output will be produced in:

- JSON for CI and automated processing
- Markdown or HTML for human review

#### C. Grading Philosophy

The grader is not intended to replace expert review entirely. It is designed to:

- reduce repetitive manual validation
- catch common technical mistakes early
- make pass/fail and rubric expectations more explicit
- create reusable baseline evaluation for workshops, trainings, and certification support

#### D. Safety and Scope Boundaries

The first release is intentionally constrained:

- no LMS platform
- no proctoring infrastructure
- no broad credential-issuance system
- no hosted grading service
- no requirement that every capstone be fully auto-gradable

This keeps the project focused on reusable developer infrastructure rather than broad education operations.

### 3. Architectural Alignment

This proposal aligns with Canton ecosystem priorities because it creates reusable developer infrastructure rather than one-time content.

It supports the ecosystem by:

- making it easier for new developers to become productive builders rather than passive readers
- improving the practical usefulness of training and workshops
- making Daml 3 onboarding more hands-on and measurable
- creating repeatable assessment artifacts for future certification or enablement programs
- reducing duplicated work across teams building workshops, labs, and training tracks
- shortening the path from training investment to real application-building capacity

This proposal complements, rather than replaces:

- curriculum and training efforts
- workshops and hackathons
- Daml 3 migration guidance
- developer enablement initiatives

### 4. Backward Compatibility

No backward compatibility impact.

The project is additive. It introduces reusable starter kits and evaluation tooling without changing Canton protocol behavior or existing application workflows.

### 5. Delivery Feasibility

This proposal is intentionally practical and buildable:

- starter repositories are standard open-source deliverables
- the autograder is primarily CLI and CI tooling
- grading rules can be bounded to deterministic checks for v1
- the same infrastructure can support multiple programs without needing a custom platform

The hardest parts are not protocol work. They are:

- designing realistic capstones
- keeping checks deterministic
- balancing strict validation with good learner feedback

### 5.1 Implementation Plan

If development started immediately, the work would be organized into a structured four-phase program over approximately 24 weeks.

**Phase 1: Evaluation Framework and Capstone Blueprinting (Weeks 1-5)**

- finalize the first release scope for capstone kits
- define grading rubric categories and evaluation contract
- define JSON score schema, Markdown review output, and submission format
- design deprecated-pattern and migration-validation rule families
- define instructor workflow, learner workflow, and cohort reset flow

**Phase 2: Capstone Repository Production (Weeks 6-13)**

- build Foundations Capstone Kit
- build Application Developer Capstone Kit
- build Migration Capstone Kit
- optionally build a lighter Architecture / Design Kit if scope remains healthy
- add starter code, seed data, instructions, hidden and visible checks, and instructor guides

**Phase 3: Autograder and CI Pipeline Work (Weeks 14-19)**

- implement evaluator CLI
- implement deterministic rule engine
- execute build/test/structure/pattern checks
- emit JSON and Markdown grading reports
- publish GitHub Action integration and CI examples
- validate repeatability across multiple learner submission variants

**Phase 4: Trial Cohorts, Refinement, and Release Packaging (Weeks 20-24)**

- run internal rehearsal cohorts
- run external pilot validation with selected learners or instructors
- refine scoring feedback and grading tolerances
- publish release packaging, maintainer docs, and operator guides
- package artifacts for reuse in workshops, training, and certification-style programs

### 6. Risks and Mitigations

- **Capstones too broad:** the first release is limited to a small number of tightly scoped kits.
- **Autograder too brittle:** deterministic checks are prioritized over subjective evaluation in v1.
- **Too much overlap with curriculum proposals:** this project is framed as execution and assessment infrastructure, not a course rewrite.
- **Maintenance burden:** kits are modular and can be updated independently as Daml 3 patterns change.
- **Certification ambiguity:** the project supports certification-style evaluation but does not attempt to become a full certification platform in v1.

### 7. Implementation Readiness

The technical implementation is straightforward relative to protocol-facing proposals. The main design challenge is educational product quality rather than low-level systems feasibility.

Confidence in delivery:

- MVP starter kits and evaluator harness: high
- fully polished ecosystem-standard grading framework: medium-high

---

## Milestones and Deliverables

### Milestone 1: Evaluation Contract and Core Capstone Design

- **Estimated Delivery:** 6 weeks from project start
- **Focus:** define the capstone and grading foundation that all later work depends on
- **Deliverables / Value Metrics:**
  - evaluation specification and rubric schema
  - submission format and score-report contract
  - deprecated-pattern and migration-check catalog
  - full design blueprint for Foundations, Application, and Migration kits
  - instructor and learner workflow specification

**Sub-Milestone Structure:**

| Stage | Weeks | Description |
|-------|-------|-------------|
| 1a. Evaluation Contract | 1-2 | Define rubric, score schema, submission contract, and acceptance rules |
| 1b. Capstone Blueprinting | 3-4 | Finalize starter-kit scope, learner tasks, instructor workflow, and grading checkpoints |
| 1c. Validation Review | 5-6 | Internal dry-run review of grading design and finalization of implementation package |

### Milestone 2: Starter Kits and Autograder Core

- **Estimated Delivery:** 15 weeks from project start
- **Focus:** deliver the starter repositories and the first working grading infrastructure
- **Deliverables / Value Metrics:**
  - Foundations Capstone Kit
  - Application Developer Capstone Kit
  - Migration Capstone Kit
  - evaluator CLI with deterministic checks
  - JSON and Markdown grading outputs
  - repo structure, build/test, and forbidden-pattern validation

**Sub-Milestone Structure:**

| Stage | Weeks | Description |
|-------|-------|-------------|
| 2a. Starter Repo Delivery | 7-11 | Build and document the first three starter kits |
| 2b. Evaluator Delivery | 12-14 | Implement evaluator CLI, rule engine, and grading outputs |
| 2c. Internal Trial Validation | 15 | Run internal rehearsal against representative learner submissions |

### Milestone 3: CI Integration, Pilot Cohorts, and Release Packaging

- **Estimated Delivery:** 24 weeks from project start
- **Focus:** make the framework reusable and adoption-ready for real programs
- **Deliverables / Value Metrics:**
  - GitHub Action integration and CI examples
  - pilot cohort validation with instructors or learners
  - revised scoring tolerances and feedback quality improvements
  - maintainer docs, instructor guides, and release packaging
  - optional Architecture / Design Capstone Kit if scope remains healthy

**Sub-Milestone Structure:**

| Stage | Weeks | Description |
|-------|-------|-------------|
| 3a. CI and Packaging | 16-19 | Deliver GitHub Action, CI examples, and packaging model |
| 3b. Pilot Cohort and Revision | 20-22 | Run pilot use, collect feedback, refine grading clarity and kit ergonomics |
| 3c. Final Release | 23-24 | Publish final starter kits, evaluator, maintainer docs, and release artifacts |

---

## Acceptance Criteria

The Tech & Ops Committee will evaluate completion based on:

- starter kits are delivered as open-source repositories
- evaluator CLI produces deterministic grading outputs
- at least three capstone kits are available in v1
- grading reports are available in machine-readable and human-readable formats
- CI integration is documented and demonstrated
- the framework is usable without any proprietary hosted service

Project-specific acceptance conditions:

- the project must remain assessment infrastructure, not broaden into a full LMS
- at least one capstone must validate current Daml 3 migration or integration patterns
- the evaluator must detect at least a defined set of forbidden or deprecated patterns

---

## Funding

**Total Funding Request:** 1,800,000 CC

### Payment Breakdown by Milestone

- Milestone 1 _(Evaluation Contract and Core Capstone Design)_: 550,000 CC
- Milestone 2 _(Starter Kits and Autograder Core)_: 850,000 CC
- Milestone 3 _(CI Integration, Pilot Cohorts, and Release Packaging)_: 400,000 CC

### Funding Rationale

- Milestone 1 funds the educational systems design work that makes the rest of the project reusable rather than ad hoc: rubric contracts, submission formats, scoring rules, and capstone design blueprints.
- Milestone 2 is the largest because it includes both the capstone repository production work and the evaluator core, which together form the main engineering and content-delivery body of the proposal.
- Milestone 3 funds the adoption and hardening layer: CI integration, pilot cohorts, release packaging, and the documentation needed for outside teams to use the framework successfully.

No hosted-service budget or open-ended maintenance retainer is requested in this proposal.

---

## Co-Marketing

Upon release, the implementing entity will collaborate with the Foundation on:

- one workshop or walkthrough demonstrating how to use the capstone kits
- one technical write-up on reproducible assessment infrastructure for Daml 3 and Canton learning programs
- announcement coordination across training, DevRel, and contributor channels

---

## Motivation

Hands-on learning is where many ecosystem training efforts either become useful or fall apart.

Developers rarely choose an ecosystem because the documentation exists. They stay when the path from "I understand the concepts" to "I built something real" is clear, repeatable, and supported. For Daml 3 and Canton, that means the ecosystem needs not only written materials, but also credible capstone environments that simulate the kinds of projects developers will actually need to deliver.

Without reusable starter repositories and deterministic evaluation infrastructure, every workshop, internal enablement effort, or certification pilot must rebuild the same hands-on mechanics from scratch. That duplicated work raises delivery cost, lowers consistency, and makes it difficult to compare outcomes across cohorts.

A shared capstone and grading framework reduces that waste and gives the ecosystem a practical layer that can support multiple training and onboarding efforts over time. It also makes existing and future training investments more effective by turning educational content into repeatable builder workflows rather than one-off exercises.

---

## Rationale

This is the right scope because it provides reusable infrastructure rather than one-time educational content.

It is attractive for the ecosystem because:

- it helps convert training investment into durable developer capacity
- it is easier to verify than a broad training initiative
- it creates durable value across many cohorts and programs
- it gives future training and certification efforts a common execution layer
- it is relatively easy to implement compared with protocol or runtime work

The result is a practical public-good proposal: capstone infrastructure that makes Daml 3 and Canton learning more hands-on, more measurable, and more reusable.
