## Development Fund Proposal

**Author:** Srikanth  
**Status:** Draft  
**Created:** 2026-03-11  

---

## Abstract

This proposal is for an open-source developer tool that gives Canton teams a clear pre-submission view of a transaction before they sign or submit it.

Developers currently lack a simple workflow for answering basic questions before submission: how large is the payload, what is the expected traffic or fee implication, who needs to sign, what parties are involved, and what a prepared transaction actually represents in human-readable form.

The proposed tool, **Canton Transaction Preflight Inspector**, will provide a CLI and lightweight report UI for prepared transaction inspection, cost and size reporting, and pre-submission validation.

---

## Specification

### 1. Objective

The objective is to remove blind submission workflows.

The intended outcome is a tool that can:

- inspect prepared transactions
- report payload size and cost-related fields where available
- summarize involved parties and signers
- validate request shape before submission
- produce a pre-submission report usable in CI or manual review

### 2. Implementation Mechanics

The project will be delivered as:

- a CLI: `canton-preflight`
- a lightweight report UI
- reusable examples for interactive submission workflows

Core commands:

- `canton-preflight prepare`
- `canton-preflight inspect`
- `canton-preflight validate`
- `canton-preflight report`

Out of scope:

- full transaction simulation
- ledger state replay
- hosted services
- wallet custody flows

### 3. Architectural Alignment

This work improves the developer experience around interactive submission and external signing flows without changing Canton protocol behavior.

### 4. Backward Compatibility

No backward compatibility impact.

This is an external inspection and reporting tool.

---

## Milestones and Deliverables

### Milestone 1: Prepared Transaction Inspection Core

- **Estimated Delivery:** 4 weeks  
- **Focus:** Pre-submission visibility  
- **Deliverables / Value Metrics:**  
  - `inspect` and `validate` commands  
  - human-readable prepared transaction summary  
  - stable machine-readable report format  
  - fixture-based tests

### Milestone 2: Cost, Size, and Preflight Reporting

- **Estimated Delivery:** 4 weeks  
- **Focus:** Decision support before submission  
- **Deliverables / Value Metrics:**  
  - size reporting  
  - cost-related reporting where available  
  - signers and party summary  
  - preflight report format for CI/manual review

### Milestone 3: Example Integrations, UI, and Docs

- **Estimated Delivery:** 4 weeks  
- **Focus:** Adoption readiness  
- **Deliverables / Value Metrics:**  
  - reference examples for interactive submission workflows  
  - lightweight report UI  
  - usage docs and troubleshooting guide  
  - short walkthrough

---

## Acceptance Criteria

The Tech & Ops Committee will evaluate completion based on:

- Prepared transactions can be inspected and summarized by the tool  
- The report format is stable and repeatable  
- The tool validates common malformed request conditions  
- Example integrations are provided  
- Documentation and knowledge transfer are complete  
- The project is released as open source

---

## Funding

**Total Funding Request:** 240,000 CC

### Payment Breakdown by Milestone

- Milestone 1: 90,000 CC upon committee acceptance  
- Milestone 2: 90,000 CC upon committee acceptance  
- Milestone 3: 60,000 CC upon final release and acceptance  

### Volatility Stipulation

If the project duration extends beyond 6 months due to Committee-requested scope changes, remaining milestones should be renegotiated for material CC/USD volatility.

---

## Co-Marketing

Upon release:

- announcement coordination  
- a short technical write-up  
- one developer-facing walkthrough

---

## Motivation

The ecosystem needs a practical preflight layer for prepared transactions and interactive submission. A smaller inspection-first tool is much more realistic than promising a full simulation platform.

---

## Rationale

This is the right scope because it targets visibility and validation, which are both high-value and achievable without trying to build a full Tenderly-equivalent system.
