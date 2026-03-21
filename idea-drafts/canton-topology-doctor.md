## Development Fund Proposal

**Author:** Srikanth (Bitdynamics)  
**Implementing Entity:** Bitdynamics  
**Status:** Draft  
**Created:** 2026-03-14  

---

## Abstract

This proposal requests funding for a focused open-source diagnostics tool that explains Canton topology and hosting state in a way application teams and operators can actually use.

In Canton environments, many practical failures are not application bugs at all. They come from hidden or poorly explained topology conditions:

- a party is not hosted where the developer expects
- a target synchronizer is not reachable
- a participant is connected but not usable for the intended workflow
- onboarding appears complete, but the resulting topology state is not sufficient for the next step

Today, diagnosing those issues often requires operator knowledge, CLI familiarity, or manual interpretation of multiple interfaces.

The proposed tool, **Canton Topology Doctor**, will provide a read-only CLI that inspects topology-relevant state and produces human-readable diagnostics and recommended next steps.

---

## Specification

### 1. Objective

The objective is to make Canton topology problems easier to detect, explain, and communicate.

The intended outcome is a tool that can answer practical questions such as:

- where is this party hosted
- which synchronizers are reachable from this environment
- which participant relationships are visible or missing
- why would a planned action fail from a topology perspective
- what specific configuration or hosting gap is likely blocking progress

This proposal intentionally focuses on **diagnostics and explanation**, not topology mutation.

### 2. Implementation Mechanics

The project will be delivered as:

- a CLI: `canton-topology`
- a machine-readable diagnostics format
- human-readable doctor reports with suggested next actions

#### Core Commands

- `canton-topology inspect`
- `canton-topology explain`
- `canton-topology doctor`
- `canton-topology export`

#### What the tool will do

The tool will collect topology-relevant state from supported Canton interfaces and produce:

- party hosting summaries
- reachable synchronizer summaries
- participant relationship visibility summaries
- topology-aware failure explanations
- reproducible diagnostic output for CI or support workflows

Representative doctor checks include:

- party not hosted on expected participant
- synchronizer not reachable from the selected environment
- hosting state incomplete for the intended workflow
- environment topology drift between expected and observed state
- unsupported execution path caused by missing or mismatched topology conditions

#### Relationship to Existing Tooling

This proposal is designed to complement broader admin and wallet efforts:

- it does **not** perform topology writes
- it does **not** replace admin consoles
- it does **not** provide a wallet or onboarding UI
- it does **not** attempt to be a full network explorer
- it does provide a topology-focused diagnostics layer that multiple teams can use

#### Explicitly Out of Scope

To keep the project realistic and non-overlapping, this proposal does **not** include:

- topology write operations
- admin workflow orchestration
- a web-based admin console
- wallet or signing flows
- hosted infrastructure

### 3. Architectural Alignment

This work improves the operator and developer experience around Canton topology without changing protocol behavior.

It aligns well with the fund because it is:

- a shared diagnostics tool
- useful for both application teams and operators
- strongly Canton-specific rather than generic DevOps tooling
- easy to verify through deterministic doctor output

The value here is not a new protocol feature. It is making existing Canton topology state understandable and actionable.

### 4. Backward Compatibility

No backward compatibility impact.

This is an external read-only diagnostics tool. Teams can adopt it incrementally.

---

## Milestones and Deliverables

### Milestone 1: Topology Inspection Core

- **Estimated Delivery:** 4 weeks  
- **Focus:** Gather and normalize topology-relevant state  
- **Deliverables / Value Metrics:**  
  - working `inspect` command  
  - normalized machine-readable inspection output  
  - party hosting summaries  
  - synchronizer reachability summaries  
  - fixture-based tests  

### Milestone 2: Doctor Checks and Failure Explanations

- **Estimated Delivery:** 4 weeks  
- **Focus:** Turn topology state into useful diagnostics  
- **Deliverables / Value Metrics:**  
  - `doctor` and `explain` commands  
  - human-readable failure explanations  
  - categorized pass / warning / fail output  
  - suggested next-step guidance for common topology issues  
  - automated tests for representative failure modes  

### Milestone 3: Export, Docs, and Adoption Hardening

- **Estimated Delivery:** 3 weeks  
- **Focus:** Make the tool practical for real teams  
- **Deliverables / Value Metrics:**  
  - exportable report format  
  - troubleshooting guide  
  - short end-to-end walkthrough  
  - release artifacts and usage documentation  
  - one example support/debug workflow showing reproducible diagnosis  

---

## Acceptance Criteria

The Tech & Ops Committee will evaluate completion based on:

- the tool can inspect and summarize topology-relevant state from supported environments
- doctor output correctly identifies representative topology failure conditions
- repeated runs against the same environment produce stable output
- explanations are clear enough for a non-specialist Canton application team to follow
- documentation and knowledge transfer are provided
- the project is released as open source

Project-specific acceptance conditions:

- the project must remain read-only and diagnostics-focused
- the tool must not expand into a full admin console in this proposal
- doctor output must distinguish observed state from inferred recommendations clearly

---

## Funding

**Total Funding Request:** 330,000 CC

### Payment Breakdown by Milestone

- Milestone 1 _(Topology Inspection Core)_: 120,000 CC upon committee acceptance  
- Milestone 2 _(Doctor Checks and Failure Explanations)_: 130,000 CC upon committee acceptance  
- Milestone 3 _(Export, Docs, and Adoption Hardening)_: 80,000 CC upon final release and acceptance  

### Volatility Stipulation

If the project duration extends beyond 6 months due to Committee-requested scope changes, remaining milestones should be renegotiated for material CC/USD volatility.

No recurring maintenance funding or hosted-service budget is requested in this proposal.

---

## Co-Marketing

Upon release, the implementing entity will collaborate with the Foundation on:

- announcement coordination
- a short technical write-up
- one developer/operator walkthrough or demo

Specific commitments:

- publish a practical topology-debugging walkthrough
- publish example doctor output for representative failure cases

---

## Motivation

Topology is one of the most Canton-specific and least self-explanatory parts of the developer experience. When hosting, synchronizer, or participant conditions are wrong, teams often discover the problem only after confusing downstream failures.

This proposal addresses that gap with a reusable diagnostics tool that makes topology state visible, explainable, and easier to act on.

---

## Rationale

This is the right scope because it treats topology diagnostics as its own problem rather than hiding it inside a broader admin or wallet product.

Why this version is strong:

1. it addresses a real and very Canton-specific pain point
2. it avoids heavy overlap with admin consoles by staying read-only
3. its outputs are objective and easy to review
4. it is modestly scoped and realistically priced

The result is a practical public-good tool that can help multiple teams immediately.
