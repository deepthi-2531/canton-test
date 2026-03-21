## Development Fund Proposal: Canton Quest Labs -- Interactive Daml 3 Learning Labs

**Author:** TBD
**Status:** Draft
**Created:** 2026-03-21

---

## Abstract

This proposal requests funding for an open-source interactive learning product for Daml 3 and Canton.

The Canton ecosystem needs more than written documentation and static tutorials. Many developers learn best by completing short, guided exercises with immediate feedback, visible progression, and clear task structure. Today there is no browser-based, interactive lab experience that teaches Daml 3 and Canton concepts through hands-on completion rather than only through reading and copy-pasting.

The proposed project, **Canton Quest Labs**, provides:

- a browser-based interactive lab application
- structured Daml 3 and Canton exercises with auto-validation
- quest-style progression through a bounded set of lessons
- progress tracking, badges, and completion states
- an open-source lesson-authoring format so new labs can be added over time

The goal is not to build a full LMS, social learning network, or massive gamified platform. The goal is to deliver a focused, hands-on, quest-based learning companion that makes early Daml 3 and Canton onboarding more engaging and easier to complete.

---

## Specification

### 1. Objective

The objective is to make Daml 3 and Canton onboarding more approachable through interactive, browser-based guided labs.

The intended outcome is that a new or migrating developer can:

- learn core concepts through short guided exercises rather than only static reading
- receive immediate feedback on whether a task is correct
- progress through a visible sequence of quests and checkpoints
- build confidence before moving into larger projects or production code

This proposal is explicitly framed as **interactive learning infrastructure** and **guided lab delivery**, not as a broad replacement for training curricula or formal certification systems.

### 2. Implementation Mechanics

The project will be delivered as:

- a web application for interactive labs
- a structured exercise format
- a validation engine for lab completion
- a bounded gamification layer
- open-source lesson-authoring docs

#### A. Scope Boundary

The first release is intentionally narrow:

- 5 to 8 labs
- structured or semi-structured exercises
- immediate validation and progression
- a small set of progression mechanics
- no broad community/social layer

This keeps the project in the “interactive learning companion” category rather than a large educational platform build.

#### B. Product Design Direction

The product is inspired by the strongest aspects of interactive coding products such as CryptoZombies:

- small steps instead of long tutorials
- visible progression
- milestone checkpoints
- a feeling of momentum
- learning by doing

However, the Canton version should be more constrained and more enterprise-appropriate:

- less cartoon game platform
- more structured quest map and skill progression
- emphasis on clarity, feedback, and success criteria
- explicit bridge from lab completion to real Daml/Canton workflows

#### C. V1 Lab Themes

The first release will focus on a bounded set of labs such as:

- **Quest 1: Templates and Choices**
  - create or complete missing Daml contract logic
  - validate signatories, observers, and choices

- **Quest 2: Daml Script Testing**
  - repair or complete tests
  - understand success and failure cases

- **Quest 3: JSON API v2 and Application Integration Concepts**
  - interpret modern integration patterns
  - avoid removed or deprecated flows

- **Quest 4: Smart Contract Upgrade Readiness**
  - identify allowed vs incompatible changes
  - work through upgrade reasoning tasks

- **Quest 5: PQS and Querying**
  - learn how current query patterns differ from outdated approaches

- **Quest 6: Canton Architecture for Public-Chain Developers**
  - map concepts like parties, participants, synchronizers, validators, and privacy-aware state

#### D. Exercise Model

To keep feasibility high, the v1 exercise model will prioritize structured completion over unconstrained freeform coding.

The lab engine may support:

- fill-in-the-gap code completion
- reordering steps
- fixing broken snippets
- answering concept-check tasks tied to code behavior
- validating expected outputs from constrained edits

This design is more feasible than promising a fully open-ended online IDE and full arbitrary code execution in the first release.

#### E. Gamification Model

The gamification layer will remain lightweight and purposeful.

Planned mechanics:

- quest map progression
- checkpoints and unlocks
- badges or completion markers
- streak or completion summaries only if low-overhead
- “boss” checkpoint labs at the end of a theme

The purpose of gamification is not entertainment for its own sake. It is to improve:

- completion rate
- learner motivation
- clarity of progress
- retention through small wins

### 3. Architectural Alignment

This proposal aligns with ecosystem priorities by lowering the barrier to entry for Daml 3 and Canton development.

It supports the ecosystem by:

- giving new developers a more approachable first experience
- complementing existing docs and training with hands-on guided practice
- helping public-chain developers understand Canton concepts through interactive mapping rather than only written explanation
- creating an open-source learning surface that can evolve over time

This proposal complements rather than replaces:

- documentation
- training programs
- capstone projects
- workshops and tutorials

### 4. Backward Compatibility

No backward compatibility impact.

The project is additive. It introduces an interactive learning application without changing Canton protocol behavior or existing application workflows.

### 5. Delivery Feasibility

This proposal is technically credible if the first version stays narrow:

- bounded set of labs
- structured validation model
- lightweight progression mechanics
- no promise of a full hosted education platform

The main implementation difficulty is product design rather than protocol complexity.

The hardest parts are:

- designing good interactive lesson flow
- making validation feel immediate and fair
- balancing polish with realistic scope

### 5.1 Implementation Plan

If development started immediately, the work would be organized into a structured four-phase program over approximately 28 weeks.

**Phase 1: Product Design and Quest Architecture (Weeks 1-6)**

- define target user personas and onboarding goals
- choose the first quest zones and lesson progression
- design quest map, checkpoints, unlocks, and badge logic
- define the lesson schema, validation contract, and content-authoring model
- create visual and interaction design foundations for the product

**Phase 2: Lab Engine and Progression Platform (Weeks 7-14)**

- build the lesson engine
- implement structured exercise rendering and answer handling
- implement progress persistence
- build the quest map and completion flow
- implement badges, checkpoint handling, and progression states

**Phase 3: Validation Layer and Initial Quest Pack (Weeks 15-23)**

- implement validation for structured coding and concept tasks
- build feedback messages, retry handling, and step-completion logic
- author the first five to six quests
- validate onboarding flow with internal playtesting and external beta learners

**Phase 4: Refinement, Additional Quest Content, and Release Packaging (Weeks 24-28)**

- refine pacing, feedback, and motivation mechanics
- add one or two additional quests if scope remains healthy
- publish authoring documentation and maintainer docs
- package the application for open-source release and self-hosted deployment

### 6. Risks and Mitigations

- **Overlap with broader training proposals:** this project is framed as an interactive practice companion, not a full curriculum.
- **Over-scoping into a full platform:** the first release is intentionally capped at a small number of labs and lightweight gamification.
- **Too much polish pressure:** structured exercises are prioritized over a fully open in-browser IDE.
- **Gamification feels gimmicky:** mechanics are kept minimal and tied directly to progress and motivation.
- **Content drift:** lab definitions are modular so lessons can be updated independently over time.

### 7. Gamification Confidence and Difficulty

Gamifying these courses is feasible, but only if the gamification remains disciplined.

Confidence:

- designing a strong quest-based progression model: high
- building lightweight badges, checkpoints, and unlocks: high
- building a full “game world” with deep mechanics: low and not recommended

Difficulty by layer:

- structured progression and badges: easy-medium
- good lesson design and pacing: medium
- polished interactive validation UX: medium
- unconstrained freeform online IDE with robust execution: medium-high to high

The right v1 choice is to gamify **progression**, not to gamify **the entire product identity**. In other words: a strong interactive lab product with quest framing, not a full game platform.

---

## Milestones and Deliverables

### Milestone 1: Quest Architecture and Product Foundation

- **Estimated Delivery:** 7 weeks from project start
- **Focus:** define the learning product, progression system, and content model
- **Deliverables / Value Metrics:**
  - quest map architecture
  - lesson schema and authoring contract
  - progression, checkpoint, and badge design
  - interaction and visual system for the first release
  - product blueprint for the initial quest set

**Sub-Milestone Structure:**

| Stage | Weeks | Description |
|-------|-------|-------------|
| 1a. Product and UX Design | 1-3 | Define target users, progression model, and interaction system |
| 1b. Lesson and Validation Contract | 4-5 | Define lesson schema, exercise model, and validation boundaries |
| 1c. Implementation Readiness Review | 6-7 | Validate blueprint, sequence content work, and finalize v1 quest pack scope |

### Milestone 2: Lab Engine, Validation Core, and Initial Quest Pack

- **Estimated Delivery:** 20 weeks from project start
- **Focus:** deliver the product core and the first interactive quest set
- **Deliverables / Value Metrics:**
  - working lesson engine
  - progress persistence
  - validation engine for structured exercises
  - first five quests
  - feedback, retry, and checkpoint handling
  - beta-tested onboarding experience

**Sub-Milestone Structure:**

| Stage | Weeks | Description |
|-------|-------|-------------|
| 2a. Engine Delivery | 8-13 | Deliver lesson engine, persistence, and progression foundation |
| 2b. Validation and Quest Authoring | 14-18 | Deliver validation engine and author the first quest set |
| 2c. Beta Playtesting and Revision | 19-20 | Run internal/external playtests and refine clarity, pacing, and feedback |

### Milestone 3: Gamification Refinement, Additional Content, and Release Packaging

- **Estimated Delivery:** 28 weeks from project start
- **Focus:** make the product motivating, reusable, and launch-ready
- **Deliverables / Value Metrics:**
  - refined badges and progression mechanics
  - one or two additional quests if scope allows
  - authoring documentation
  - deployment and maintainer documentation
  - packaged open-source release

**Sub-Milestone Structure:**

| Stage | Weeks | Description |
|-------|-------|-------------|
| 3a. Gamification Refinement | 21-24 | Tune progression, unlocks, badges, and learner motivation mechanics |
| 3b. Packaging and Authoring Docs | 25-27 | Publish authoring, operator, and maintainer documentation |
| 3c. Final Release | 28 | Package and publish the first open-source release |

---

## Acceptance Criteria

The Tech & Ops Committee will evaluate completion based on:

- a working open-source web application for interactive labs
- at least five usable quests in the first release
- structured validation with immediate learner feedback
- persistent progress tracking and quest progression
- clear documentation for maintainers and lesson authors
- the product remains a bounded interactive lab experience rather than expanding into a full LMS

Project-specific acceptance conditions:

- the first release must demonstrate a clear progression model and not just static pages
- at least one quest must target Daml 3 migration or modern integration concepts
- the design must clearly distinguish non-final learning state from real Canton execution environments where applicable

---

## Funding

**Total Funding Request:** 2,800,000 CC

### Payment Breakdown by Milestone

- Milestone 1 _(Quest Architecture and Product Foundation)_: 700,000 CC
- Milestone 2 _(Lab Engine, Validation Core, and Initial Quest Pack)_: 1,350,000 CC
- Milestone 3 _(Gamification Refinement, Additional Content, and Release Packaging)_: 750,000 CC

### Funding Rationale

- Milestone 1 funds the learning-product design work that makes the rest of the build coherent: progression architecture, lesson schema, validation contract, and the interaction system.
- Milestone 2 is the largest because it combines the platform core with the first quest-set authoring and beta iteration, which is where most of the engineering and learning-design effort lives.
- Milestone 3 funds the refinement and packaging work that turns the project from an interesting prototype into a reusable ecosystem asset.

No LMS, hosted community platform, or open-ended maintenance budget is requested in this proposal.

---

## Co-Marketing

Upon release, the implementing entity will collaborate with the Foundation on:

- one public walkthrough of the first interactive quest set
- one technical and product write-up on interactive onboarding for Daml 3 and Canton
- launch coordination through developer and training channels

---

## Motivation

Written content alone is often not enough to get new developers through the first real learning barrier.

Interactive labs reduce the gap between “I read the docs” and “I can actually do this.” For Daml 3 and Canton, that gap matters because the concepts are different enough from public-chain and conventional app-development models that many developers benefit from immediate guided feedback and visible progression.

A shared interactive lab product gives the ecosystem a more approachable first experience and can make onboarding materially easier without requiring every team to build its own practice environment.

---

## Rationale

This is the right scope if the ecosystem wants a more engaging onboarding surface without funding a full education platform.

It is attractive because:

- it is more visible and approachable than static tutorials alone
- it can complement existing training content rather than replacing it
- it can be delivered as a bounded product if the first release stays small
- the gamification can be useful without becoming gimmicky

The result is a focused public-good proposal: a quest-based interactive learning companion for Daml 3 and Canton onboarding.
