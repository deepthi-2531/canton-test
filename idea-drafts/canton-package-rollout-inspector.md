## Development Fund Proposal

**Author:** Srikanth  
**Status:** Draft  
**Created:** 2026-03-11  

---

## Abstract

This proposal is for a focused open-source developer and operator tool that makes DAR and package rollout visible across Canton environments.

Today, teams often know that a DAR was uploaded somewhere, but they still do not have a clean answer to practical questions like: which participant or validator has the package, whether it is vetted, which version is preferred, and whether an application rollout is actually safe to proceed. The result is manual checks, brittle scripts, and rollout-time confusion.

The proposed tool, **Canton Package Rollout Inspector**, will provide a CLI and a lightweight web view for package lineage, vetting state, preferred package visibility, and rollout readiness reports.

---

## Specification

### 1. Objective

The objective is to remove the operational blind spot between `daml build` / DAR upload and real application readiness.

The intended outcome is a tool that can answer, in one place:

- which packages are present on each target environment
- which packages are vetted
- which package version is currently preferred
- whether a rollout manifest is fully satisfied
- what changed between two package states

### 2. Implementation Mechanics

The project will be delivered as:

- a CLI: `canton-rollout`
- a lightweight web report view
- a rollout manifest format for CI use

Core commands:

- `canton-rollout inspect`
- `canton-rollout diff`
- `canton-rollout readiness`
- `canton-rollout export`

The tool will collect package and preference information from supported Canton admin and application-facing interfaces and normalize it into a single report.

Out of scope:

- DAR upload itself
- contract deployment orchestration
- a full node admin console
- hosted infrastructure

### 3. Architectural Alignment

This work improves the contract-to-application rollout layer without changing Canton protocol behavior. It is a shared public-good tool for teams managing package rollout and application upgrades.

### 4. Backward Compatibility

No backward compatibility impact.

This is an external inspection and reporting tool.

---

## Milestones and Deliverables

### Milestone 1: Package Inspection Core

- **Estimated Delivery:** 4 weeks  
- **Focus:** Collect and normalize package, vetting, and preferred-version information  
- **Deliverables / Value Metrics:**  
  - working `inspect` command  
  - normalized machine-readable output  
  - support for comparing environments  
  - fixture-based tests

### Milestone 2: Rollout Readiness and Diff Reports

- **Estimated Delivery:** 4 weeks  
- **Focus:** Turn raw package state into rollout decisions  
- **Deliverables / Value Metrics:**  
  - `diff` and `readiness` commands  
  - rollout manifest format  
  - human-readable readiness report  
  - failure conditions for missing package or preference state

### Milestone 3: Web Report View, Docs, and CI Example

- **Estimated Delivery:** 3 weeks  
- **Focus:** Make the tool easy to adopt in real teams  
- **Deliverables / Value Metrics:**  
  - lightweight report UI  
  - CI example  
  - migration and usage docs  
  - short end-to-end walkthrough

---

## Acceptance Criteria

The Tech & Ops Committee will evaluate completion based on:

- The tool can inspect and report package state across target environments  
- The readiness report correctly flags missing or inconsistent rollout conditions  
- Repeated runs against the same environment produce stable output  
- Documentation and knowledge transfer are provided  
- The project is released as open source

---

## Funding

**Total Funding Request:** 400,000 CC

### Payment Breakdown by Milestone

- Milestone 1: 150,000 CC upon committee acceptance  
- Milestone 2: 150,000 CC upon committee acceptance  
- Milestone 3: 100,000 CC upon final release and acceptance  

### Volatility Stipulation

If the project duration extends beyond 6 months due to Committee-requested scope changes, remaining milestones should be renegotiated for material CC/USD volatility.

---

## Co-Marketing

Upon release:

- announcement coordination  
- a short technical write-up  
- one developer-facing walkthrough or demo

---

## Motivation

Package rollout state is still too opaque for something so central to Canton application delivery. This proposal addresses a real operational gap with a tool that is easy to verify and broadly reusable.

---

## Rationale

This is the right scope because it stays focused on visibility, reporting, and readiness instead of expanding into a full deployment platform.
