---
layout: case-study
title: "Retail Data Warehouse"
tool: snowflake
platform: "Snowflake"
order: 1
summary: "Turn synthetic sales, products, and returns into a tested reporting mart."
objective: "Create a warehouse that lets analysts compare weekly revenue and returns without rebuilding the same joins."
expected_outcomes:
  - "The reporting mart reconciles to the staged source by date and channel."
  - "An incremental replay leaves row counts and measures unchanged when the inputs are unchanged."
approach:
  - "Land sample source files into a raw layer and profile grain, keys, and nulls."
  - "Transform orders and returns into facts and dimensions with deterministic keys."
  - "Add reconciliation checks and run an incremental load twice to verify replay behavior."
work_samples:
  - "Schema diagram and versioned Snowflake SQL."
  - "Test queries, sample data, and warehouse usage notes."
---
