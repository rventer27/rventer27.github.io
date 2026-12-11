---
layout: case-study
title: "Data Contract Change Control"
tool: github
platform: "GitHub"
order: 3
summary: "Use review and automated checks to manage changes to a sample reporting schema."
objective: "Show how a project maintainer could catch accidental schema drift before it breaks downstream analysis."
expected_outcomes:
  - "A proposed breaking schema change is detected and reported with a useful reason."
  - "A documented compatible change passes the checks and records the downstream impact."
approach:
  - "Define a schema contract and small valid and invalid data fixtures."
  - "Add pull request checks for column types and keys, and document change expectations."
  - "Run a compatible change and a breaking change through the review workflow."
work_samples:
  - "Schema file, validation workflow, and example pull requests."
  - "Check output and a short migration decision record."
---
