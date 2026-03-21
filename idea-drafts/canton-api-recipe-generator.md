## Development Fund Proposal

**Author:** Srikanth  
**Status:** Draft  
**Created:** 2026-03-11  

---

## Abstract

This proposal is for a focused open-source developer tool that generates tested API interaction examples for Canton applications.

A recurring source of friction in Canton development is not the lack of APIs, but the difficulty of producing the right request shape quickly. Teams still spend time figuring out which fields are required, how to structure create and exercise calls, and how to extract contract identifiers from transaction responses.

The proposed tool, **Canton API Recipe Generator**, will generate working `curl`, Postman, and TypeScript examples from a DAR and a selected template or choice.

---

## Specification

### 1. Objective

The objective is to reduce API integration friction for common application tasks.

The intended outcome is a tool that can generate:

- create examples
- exercise examples
- query examples
- example response handling for contract IDs and events
- reusable collections and snippets for team onboarding

### 2. Implementation Mechanics

The project will be delivered as:

- a CLI: `canton-recipes`
- generated `curl` and TypeScript snippets
- Postman collection output

Core commands:

- `canton-recipes generate`
- `canton-recipes postman`
- `canton-recipes typescript`

Inputs:

- a compiled `.dar`
- selected template and choice names
- environment or endpoint configuration

Out of scope:

- a full client SDK
- transport abstractions
- wallet or signing flows
- hosted code generation services

### 3. Architectural Alignment

This proposal improves developer ergonomics at the application integration layer without changing Canton protocol behavior.

### 4. Backward Compatibility

No backward compatibility impact.

This is an external generator tool.

---

## Milestones and Deliverables

### Milestone 1: Curl and Template Recipe Generation

- **Estimated Delivery:** 3 weeks  
- **Focus:** Working request recipes for common flows  
- **Deliverables / Value Metrics:**  
  - generate command  
  - `curl` output for create, exercise, and query flows  
  - sample response-handling snippets  
  - fixture-based tests

### Milestone 2: Postman and TypeScript Output

- **Estimated Delivery:** 3 weeks  
- **Focus:** Developer adoption across workflows  
- **Deliverables / Value Metrics:**  
  - Postman collection output  
  - TypeScript snippet generation  
  - environment variable templates  
  - example repo integration

### Milestone 3: Docs, Cookbook, and Hardening

- **Estimated Delivery:** 3 weeks  
- **Focus:** Onboarding and repeatability  
- **Deliverables / Value Metrics:**  
  - task-oriented cookbook  
  - troubleshooting guide  
  - docs and walkthrough  
  - release artifacts

---

## Acceptance Criteria

The Tech & Ops Committee will evaluate completion based on:

- The generator produces working examples for the documented flows  
- Generated output is deterministic  
- The cookbook and reference examples are complete  
- Documentation and knowledge transfer are provided  
- The project is released as open source

---

## Funding

**Total Funding Request:** 160,000 CC

### Payment Breakdown by Milestone

- Milestone 1: 60,000 CC upon committee acceptance  
- Milestone 2: 50,000 CC upon committee acceptance  
- Milestone 3: 50,000 CC upon final release and acceptance  

### Volatility Stipulation

If the project duration extends beyond 6 months due to Committee-requested scope changes, remaining milestones should be renegotiated for material CC/USD volatility.

---

## Co-Marketing

Upon release:

- announcement coordination  
- a short developer integration write-up  
- one walkthrough or office-hours-style session

---

## Motivation

The ecosystem needs fewer blank pages and more working examples. This proposal turns common Canton API tasks into repeatable, generated recipes that developers can use immediately.

---

## Rationale

This is the right scope because it targets onboarding and application integration directly, while staying much smaller than a full SDK effort.
