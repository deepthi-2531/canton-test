# CMWC Feasibility Prototype

This is a small Daml-only prototype used to test the riskiest claims in the
`Canton Multi-Party Workflow Choreography` proposal.

What it proves:

- A multi-party workflow can be decomposed into typed handoff stages with
  changing party sets.
- Privacy boundaries can be asserted directly in Daml Script by checking which
  parties can and cannot query the resulting contracts.
- Timeout handling is feasible, but it is not automatic. An explicit actor must
  exercise the timeout path after the deadline passes.
- A reusable choreography layer is technically plausible as a pattern library.

What it does not prove:

- A fully generic `WorkflowHandoff` primitive that can create arbitrary target
  template types. In Daml, target contracts remain static and authorization is
  local to the current choice context.
- A production-ready TypeScript runner.
- Multi-synchronizer choreography.

Run locally:

```bash
daml test
daml build
```

Project location:

- `/Users/srikanth/Downloads/canton-dev-fund/prototypes/cmwc-feasibility-prototype`
