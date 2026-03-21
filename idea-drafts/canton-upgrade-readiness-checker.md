## Development Fund Proposal

**Author:** Srikanth (Bitdynamics)  
**Implementing Entity:** Bitdynamics  
**Status:** Draft  
**Created:** 2026-03-14  

---

## Abstract

This proposal requests funding for a focused open-source operator and developer tool that checks whether a Canton application upgrade is actually safe to roll out across target environments.

Today, teams often know that a DAR was built and uploaded somewhere, but they still do not have a clean answer to practical release questions like:

- which package versions are present on each target environment
- whether required packages are vetted
- which versions are currently preferred
- whether an upgrade manifest is fully satisfied
- whether a rollout is blocked by missing package state, incompatible preferences, or incomplete environment readiness

The result is rollout-time confusion, brittle scripts, and manual operator checks.

The proposed tool, **Canton Upgrade Readiness Checker**, will provide a read-only CLI and CI-friendly report format for package, preference, and rollout readiness validation.

---

## Specification

### 1. Objective

The objective is to remove the operational blind spot between `daml build` / DAR upload and real application upgrade readiness.

The intended outcome is a tool that can answer, in one place:

- which packages are present on each target environment
- which packages are vetted
- which package version is currently preferred
- whether an upgrade manifest is fully satisfied
- what changed between two package states
- whether an application rollout should proceed, pause, or fail

This proposal intentionally focuses on **readiness checking**, not deployment automation.

### 2. Implementation Mechanics

The project will be delivered as:

- a CLI: `canton-upgrade`
- a machine-readable manifest format
- CI-friendly readiness and diff reports

#### Core Commands

- `canton-upgrade inspect`
- `canton-upgrade diff`
- `canton-upgrade readiness`
- `canton-upgrade export`

#### What the tool will do

The tool will collect package, vetting, and preference information from supported Canton admin and application-facing interfaces and normalize it into:

- machine-readable inspection output
- human-readable readiness reports
- environment comparisons
- manifest-based checks suitable for CI gating

The readiness checks will focus on rollout blockers such as:

- required package missing
- package present but not vetted
- preferred version mismatch
- environment drift between staging and target
- incomplete upgrade prerequisites described in the rollout manifest

#### Relationship to Existing Tooling

This proposal is intentionally narrower than broader admin, deployment, and package-management efforts:

- it does **not** upload DARs
- it does **not** orchestrate deployment
- it does **not** replace node admin tooling
- it does **not** provide a full operations console
- it does provide a reusable readiness layer for safer application upgrades

#### Explicitly Out of Scope

To keep the project realistic and clearly differentiated, this proposal does **not** include:

- DAR upload itself
- deployment orchestration
- package installation workflows
- topology write operations
- a full node admin console
- hosted infrastructure

### 3. Architectural Alignment

This work improves the contract-to-application rollout layer without changing Canton protocol behavior.

It aligns well with the fund because it is:

- a shared public-good operator tool
- useful across multiple teams and environments
- easy to verify objectively
- focused on safer upgrades and reduced operational ambiguity

This is precisely the kind of common-good infrastructure that reduces repeated internal tooling work across the ecosystem.

### 4. Backward Compatibility

No backward compatibility impact.

This is an external inspection and reporting tool. Teams can adopt it incrementally.

---

## Milestones and Deliverables

### Milestone 1: Package Inspection Core

- **Estimated Delivery:** 4 weeks  
- **Focus:** Collect and normalize package, vetting, and preferred-version information  
- **Deliverables / Value Metrics:**  
  - working `inspect` command  
  - normalized machine-readable output  
  - environment comparison support  
  - fixture-based tests for package and preference state  

### Milestone 2: Readiness Engine and Manifest Checks

- **Estimated Delivery:** 4 weeks  
- **Focus:** Turn raw package state into clear upgrade decisions  
- **Deliverables / Value Metrics:**  
  - `diff` and `readiness` commands  
  - rollout manifest format  
  - human-readable readiness report  
  - failure conditions for missing package, vetting, or preference state  
  - CI example for blocking unsafe upgrades  

### Milestone 3: Reporting, Documentation, and Hardening

- **Estimated Delivery:** 3 weeks  
- **Focus:** Make the checker easy to adopt in real teams  
- **Deliverables / Value Metrics:**  
  - exportable report formats  
  - migration and usage documentation  
  - short end-to-end walkthrough  
  - release artifacts and troubleshooting guide  

---

## Acceptance Criteria

The Tech & Ops Committee will evaluate completion based on:

- the tool can inspect and report package state across target environments
- the readiness report correctly flags missing or inconsistent rollout conditions
- repeated runs against the same environment produce stable output
- the manifest-based readiness check can be used in CI or scripted release gates
- documentation and knowledge transfer are provided
- the project is released as open source

Project-specific acceptance conditions:

- the tool must remain read-only and inspection-focused
- the project must not expand into deployment orchestration in this proposal
- the readiness report must clearly distinguish pass, warning, and fail conditions

---

## Funding

**Total Funding Request:** 340,000 CC

### Payment Breakdown by Milestone

- Milestone 1 _(Package Inspection Core)_: 110,000 CC upon committee acceptance  
- Milestone 2 _(Readiness Engine and Manifest Checks)_: 130,000 CC upon committee acceptance  
- Milestone 3 _(Reporting, Documentation, and Hardening)_: 100,000 CC upon final release and acceptance  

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

- publish a practical upgrade-readiness walkthrough
- publish at least one CI example showing readiness gating in action

---

## Motivation

Package and upgrade readiness is still too opaque for something so central to Canton application delivery. Teams should not need a mix of shell scripts, memory, and ad hoc checks to decide whether a rollout is safe.

This proposal addresses that gap with a tool that is easy to verify, broadly reusable, and valuable across both engineering and operations.

---

## Rationale

This is the right scope because it focuses on **visibility, reporting, and readiness** instead of expanding into a full deployment platform.

Why this version is strong:

1. it solves a real operational problem without trying to own the whole deployment workflow
2. it is distinct from broader admin-console and orchestration proposals
3. it has crisp, objective outputs that are easy to evaluate
4. it is priced like a focused infrastructure tool, not a platform rewrite

The result is a proposal with a clear public-good story and good approval odds.
