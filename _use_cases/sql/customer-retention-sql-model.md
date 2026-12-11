---
layout: case-study
title: "Customer Retention SQL Model"
tool: sql
platform: "SQL"
order: 1
summary: "Calculate repeat-purchase retention with transparent cohort and denominator rules."
objective: "Produce a reusable SQL model that analysts can audit before connecting it to a dashboard."
expected_outcomes:
  - "Sample cohorts match hand-calculated results for enrollment, counts, and repeat rates."
  - "Customers who are not yet eligible for later periods are excluded with a documented rule."
approach:
  - "Define the event grain and construct a clean first-purchase lookup."
  - "Calculate cohort periods and eligible customers using joins and window functions."
  - "Validate a small fixture with repeated events, null IDs, and incomplete cohorts."
work_samples:
  - "Versioned SQL, synthetic purchase fixtures, and expected outputs."
  - "Metric notes and a reconciliation against a hand-calculated sample."
---
