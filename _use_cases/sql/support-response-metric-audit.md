---
layout: case-study
title: "Support Response Metric Audit"
tool: sql
platform: "SQL"
order: 3
summary: "Rebuild first-response metrics from ticket events and compare competing definitions."
objective: "Demonstrate how seemingly small SQL choices can change what a support performance report says."
expected_outcomes:
  - "The review identifies which definition changes the measured response time and why."
  - "A set of test tickets demonstrates behavior for reopened, bot-only, and missing responses."
approach:
  - "Model mock ticket events with timestamps and actor type."
  - "Write separate SQL definitions for first human response and first recorded response."
  - "Reconcile known tickets and document eligible denominators, excluded events, and data limitations."
work_samples:
  - "Reproducible SQL scripts and labeled event fixtures."
  - "Side-by-side metric comparison and a definition decision brief."
---
