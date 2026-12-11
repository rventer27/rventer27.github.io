---
layout: case-study
title: "Inventory Aging and Allocation"
tool: sql
platform: "SQL"
order: 2
summary: "Turn stock movements into age buckets and order coverage estimates."
objective: "Help a mock inventory analyst notice slow-moving stock while explaining the allocation assumptions."
expected_outcomes:
  - "Age buckets reconcile to current stock for each test product."
  - "Partial fulfillment, returns, and negative adjustments have documented handling."
approach:
  - "Load synthetic receipts, issues, and adjustments into an event table."
  - "Build SQL views that calculate age and coverage with explicit ordering and window rules."
  - "Compare the results against a manual walkthrough for several boundary cases."
work_samples:
  - "DDL, transformation SQL, and seeded test data."
  - "Reconciliation worksheet and sample decision query outputs."
---
