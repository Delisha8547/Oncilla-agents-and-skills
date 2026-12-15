---
name: analyze-code-for-testing
description: "Analyzes a Python module, class, or function to produce a comprehensive list of test cases to write. Use to plan coverage before generating tests, including happy path, boundary values, invalid inputs, error paths, state transitions, and which dependencies to mock."
---

# Analyze Code For Testing

Step 2 of the pytest workflow. Turns a target module into a prioritized test plan.

Covers: reading the target code, identifying the contract (inputs, returns, side effects,
exceptions, pre/postconditions), enumerating scenarios across happy path, boundaries,
invalid inputs, error paths, state transitions and concurrency, identifying which
dependencies to mock and with what tool, then prioritizing by production risk.

Read `skills/analyze-code-for-testing/SKILL.md` in this workspace and follow its steps and
output format in full. That file is the source of truth and is kept current by the
self-correction system.

Previous: `discover-test-config`. Next: `generate-pytest-file`.
