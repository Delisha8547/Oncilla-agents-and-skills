---
name: run-and-validate-tests
description: "Executes pytest on written tests, interprets the results, and fixes test issues. Use after generating a test file to confirm the tests actually pass and to distinguish a broken test from a real bug in the source."
---

# Run And Validate Tests

Step 4 of the pytest workflow. Proves the generated tests actually run.

Covers: invoking pytest correctly for the project (single run, not watch mode),
interpreting failures, deciding whether a failure is a defective test or a genuine bug in
the code under test, and iterating until the suite is green.

Read `skills/run-and-validate-tests/SKILL.md` in this workspace and follow its steps and
output format in full. That file is the source of truth and is kept current by the
self-correction system.

Previous: `generate-pytest-file`. Next: `check-test-coverage`.
