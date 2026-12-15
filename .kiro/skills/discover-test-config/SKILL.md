---
name: discover-test-config
description: "Discovers and summarizes the test configuration, structure, and conventions of a Python project. Use before writing any tests, to find the test root, pytest config, conftest fixtures, available test libraries, and the project's existing test style."
---

# Discover Test Config

Step 1 of the pytest workflow. Run this before writing any tests so generated tests match
the project instead of introducing a new style.

Covers: locating the test directory, reading pytest config from `pyproject.toml` /
`pytest.ini` / `setup.cfg`, cataloguing `conftest.py` fixtures, checking test dependencies,
and sampling existing tests for naming, fixture, assertion, and mocking patterns.

Read `skills/discover-test-config/SKILL.md` in this workspace and follow its steps and
output format in full. That file is the source of truth and is kept current by the
self-correction system.

Next in the chain: `analyze-code-for-testing`.
