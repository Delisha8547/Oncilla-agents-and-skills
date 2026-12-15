---
name: report-deploy-validation
description: "Formats the final validation report for a declarative deployment configuration, including a configuration summary and actionable fix suggestions. Use as the last step of deploy validation to present errors, warnings, info notes, and a VALID or INVALID verdict."
---

# Report Deploy Validation

Step 3 and final step of the deploy validation workflow.

Covers: grouping issues by severity, giving each error a field path, current value,
expected constraint, and a concrete corrected YAML or JSON snippet; the configuration
summary of key settings; and the final VALID / INVALID verdict with an error count.

Read `skills/report-deploy-validation/SKILL.md` in this workspace and follow its structure
and output format in full. That file is the source of truth and is kept current by the
self-correction system.

Previous: `validate-scheduled-lambda-schema`.
