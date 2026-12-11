---
layout: case-study
title: "Daily Feed Health Monitor"
tool: n8n
platform: "n8n"
order: 1
summary: "Check a set of sample feeds and produce a single status report with actionable errors."
objective: "Make stale or malformed data feeds visible before they feed a reporting refresh."
expected_outcomes:
  - "The workflow distinguishes fresh, stale, missing, and malformed inputs."
  - "A simulated network interruption retries safely and produces a logged exception if retries run out."
approach:
  - "Connect test endpoints, validate timestamp and schema rules, and normalize status fields."
  - "Add bounded retries and route persistent errors to a test notification."
  - "Replay recorded responses and compare the report against the expected status for every feed."
work_samples:
  - "Workflow export and sample feed fixtures."
  - "Health report with error records and retry logs."
---
