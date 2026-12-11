---
layout: case-study
title: "Lead Routing Sandbox"
tool: n8n
platform: "n8n"
order: 2
summary: "Deduplicate synthetic leads and route them with explainable business rules."
objective: "Demonstrate how a sales operations team could standardize lead intake before connecting a live CRM."
expected_outcomes:
  - "Duplicate leads produce a single intake record and preserve the latest validated information."
  - "Every simulated assignment includes a reason such as region, segment, or fallback queue."
approach:
  - "Create a sandbox intake webhook and validate the payload."
  - "Normalize company domains, deduplicate records, and apply a routing table."
  - "Replay repeated, malformed, and boundary-case events and inspect the audit trail."
work_samples:
  - "Redacted workflow export and routing rules."
  - "Before-and-after records and a replay test report."
---
