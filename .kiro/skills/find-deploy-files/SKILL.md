---
name: find-deploy-files
description: "Locates declarative deployment configuration files in a repository that reference VZ Connect deployment pattern schemas. Use as the first step of deploy validation to discover .vzc deploy templates, parse them, and identify which schema and architecture each targets."
---

# Find Deploy Files

Step 1 of the deploy validation workflow.

Covers: searching the repository for deploy configs referencing
`schema.tools.vz-connect.net`, determining YAML vs JSON format, parsing each file and
verifying it is syntactically correct, and identifying the schema type and architecture
(ScheduledLambda, SimpleLambda, and so on).

Read `skills/find-deploy-files/SKILL.md` in this workspace and follow its steps and output
format in full. That file is the source of truth and is kept current by the self-correction
system.

Next in the chain: `validate-scheduled-lambda-schema`.
