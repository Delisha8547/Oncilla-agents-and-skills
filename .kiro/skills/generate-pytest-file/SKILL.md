---
name: generate-pytest-file
description: "Generates a complete, well-structured pytest test file from a list of planned test cases. Use after planning test cases to write the actual test file with correct imports, fixtures, parametrization, and Arrange-Act-Assert structure."
---

# Generate Pytest File

Step 3 of the pytest workflow. Writes the test file from an approved test plan.

Covers: file placement and naming, imports, fixture reuse from `conftest.py`,
Arrange-Act-Assert structure, `test_<function>_<scenario>_<outcome>` naming,
`@pytest.mark.parametrize` for repetitive cases, and boundary-only mocking.

Read `skills/generate-pytest-file/SKILL.md` in this workspace and follow its steps and
output format in full. That file is the source of truth and is kept current by the
self-correction system.

Previous: `analyze-code-for-testing`. Next: `run-and-validate-tests`.
