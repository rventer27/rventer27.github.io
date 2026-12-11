---
layout: case-study
title: "Governed Data Sharing Demo"
tool: snowflake
platform: "Snowflake"
order: 3
summary: "Expose a sample analytics dataset through a governed, role-aware interface."
objective: "Demonstrate how a data provider could publish curated records while retaining control over access and sensitive columns."
expected_outcomes:
  - "An analyst role can query approved fields and aggregates."
  - "Test identities demonstrate that restricted fields and out-of-scope records stay protected."
approach:
  - "Create synthetic customer and sales data with deliberately sensitive-looking test values."
  - "Design a minimum-access role model and publish a bounded view with masking or redaction rules."
  - "Run a role-by-role access matrix and record query results for permitted and denied cases."
work_samples:
  - "Role matrix, schema diagram, and SQL deployment scripts."
  - "Screenshots or query transcripts of permitted and denied scenarios."
---
