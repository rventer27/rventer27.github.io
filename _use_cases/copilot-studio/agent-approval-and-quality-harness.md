---
layout: case-study
title: "Agent Approval and Quality Harness"
tool: copilot-studio
platform: "Copilot Studio"
order: 3
summary: "Design a sample agent with an approval checkpoint and measurable scripted tests."
objective: "Show that an operational agent can perform a narrow sandbox task under clear controls and can be re-tested after changes."
expected_outcomes:
  - "The proposed action is visible to the reviewer before execution in the sandbox."
  - "A regression suite covers correct routing, rejection, missing data, and cases where the agent should hand off."
approach:
  - "Define the action contract, test inputs, and approval requirements."
  - "Route the proposed action through a test approval and log the outcome."
  - "Replay scripted scenarios after changing a topic and compare pass rates and errors."
work_samples:
  - "Agent architecture and a sample approval record."
  - "Regression matrix and logs from approved, rejected, and escalated sessions."
---
