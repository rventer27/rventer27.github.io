---
layout: case-study
title: "Customer Data Import Controls"
tool: dataverse
platform: "Dataverse"
order: 3
summary: "Load synthetic customer records with duplicate checks and field validation."
objective: "Make a sample customer import repeatable and prove how rejected records get corrected and resubmitted."
expected_outcomes:
  - "A repeated import updates matching records instead of creating duplicate customers."
  - "Rejected rows stay traceable to their source and validation reason."
approach:
  - "Profile the mock source file, choose a reliable alternate key, and define mappings."
  - "Load clean and deliberately invalid records into a test environment."
  - "Correct and replay exceptions, then reconcile accepted, updated, and rejected totals."
work_samples:
  - "Source-to-target map, mock files, and import checklist."
  - "Success and rejection evidence plus a reconciliation summary."
---
