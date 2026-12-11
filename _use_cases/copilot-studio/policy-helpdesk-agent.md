---
layout: case-study
title: "Policy Helpdesk Agent"
tool: copilot-studio
platform: "Copilot Studio"
order: 1
summary: "Design a grounded agent that answers sample policy questions and escalates uncertainty."
objective: "Help a mock employee support team answer repeat questions from a bounded, versioned knowledge base."
expected_outcomes:
  - "For covered questions, answers cite the relevant mock policy section."
  - "For missing, ambiguous, or out-of-scope questions, the agent provides a clear next step and avoids inventing policy."
approach:
  - "Create a small synthetic policy library and label expected answers and escalation cases."
  - "Build an agent with grounded responses and an escalation path to a test queue."
  - "Evaluate citation accuracy, unsupported questions, and contradictory inputs with a defined test set."
work_samples:
  - "Agent flow diagram and test policy library."
  - "Test results and screenshots of a grounded answer and escalation."
---
