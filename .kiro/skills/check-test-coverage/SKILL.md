---
name: check-test-coverage
description: "Runs pytest coverage analysis and identifies untested code paths to improve test completeness. Use to find gaps after tests pass, and to report which branches, error handlers, and edge cases remain uncovered."
---

# Check Test Coverage

Step 5 and final step of the pytest workflow. Finds what the tests still miss.

Covers: running coverage against the correct source path, reading the report, separating
meaningful gaps from noise, and reporting uncovered branches, error handlers, and edge
cases with a recommendation for each.

Read `skills/check-test-coverage/SKILL.md` in this workspace and follow its steps and
output format in full. That file is the source of truth and is kept current by the
self-correction system.

Previous: `run-and-validate-tests`.
