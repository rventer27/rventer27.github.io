---
layout: case-study
title: "Service Request Digest"
tool: power-automate
platform: "Power Automate"
order: 3
summary: "Send a concise operations digest with aging, owners, and next actions."
objective: "Provide a repeatable daily handoff for a support team using a mock request backlog."
expected_outcomes:
  - "The digest highlights overdue and unassigned cases with totals the coordinator can reconcile."
  - "A missing data source produces a failure record and a visible alert in the test environment."
approach:
  - "Define service windows and calculate business-day aging for mock tickets."
  - "Build a scheduled flow that groups open work by owner and exception."
  - "Record the run, prevent duplicate digests, and test empty and failed runs."
work_samples:
  - "Rendered digest and flow export with sample inputs."
  - "Run history showing successful, empty, and failed cases."
---
