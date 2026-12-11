---
layout: case-study
title: "Invoice Exception Queue"
tool: power-automate
platform: "Power Automate"
order: 1
summary: "Route unmatched invoices to the right reviewer and track the decision."
objective: "Reduce the manual handoffs involved in investigating invoice mismatches with synthetic invoice and purchase-order records."
expected_outcomes:
  - "Reviewers receive a single case with the reason for the mismatch and supporting fields."
  - "A simulated duplicate submission produces one case, and an overdue case appears in an exception report."
approach:
  - "Normalize invoice identifiers and classify mismatches against sample order data."
  - "Build an approval flow with role-based routing, deadlines, and a fallback queue."
  - "Replay duplicate, late, and reassigned approvals and reconcile the resulting case history."
work_samples:
  - "Flow diagram and export with connection details removed."
  - "Sample approval record, exception report, and test matrix."
---
