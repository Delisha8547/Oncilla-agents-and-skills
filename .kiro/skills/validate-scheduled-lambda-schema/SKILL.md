---
name: validate-scheduled-lambda-schema
description: "Validates a declarative deployment configuration file against the VZ Connect ScheduledLambda deployment pattern schema. Reports errors, warnings, and best-practice suggestions with field paths and fix snippets."
---

# Validate ScheduledLambda Schema

Step 2 of the deploy validation workflow, and the heart of it.

Covers the full check set: structural, type, const (`architecture: ScheduledLambda`,
`pattern: vzc.deployment.pattern.lambda`), enum, numeric range, string pattern,
min/max constraint, cross-field consistency, and best-practice checks. Issues are
classified ERROR, WARNING, or INFO.

Template placeholders such as `${environment}`, `{{variable}}` and `{{{tripleVariable}}}`
are valid in string fields and must not be flagged.

Read `skills/validate-scheduled-lambda-schema/SKILL.md` in this workspace and follow its
rules and output format in full. That file is the source of truth and is kept current by
the self-correction system.

Previous: `find-deploy-files`. Next: `report-deploy-validation`.
