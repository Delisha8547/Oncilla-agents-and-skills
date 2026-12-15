---
name: diagnose-agent-error
description: "Analyzes what an agent got wrong by comparing its output against the expected correct outcome, and identifies the root cause in the agent's instructions. Use when an agent produced incorrect output, before patching anything."
---

# Diagnose Agent Error

Step 1 of the self-correction workflow. Diagnosis only, no edits.

Covers: reading the agent's `.md` file to locate the section that produced the error,
classifying the cause as wrong value, missing rule, outdated knowledge, wrong logic, or
ambiguity, rating diagnosis confidence, and specifying the exact minimal change that
would fix it.

Read `skills/diagnose-agent-error/SKILL.md` in this workspace and follow its steps and
output format in full. That file is the source of truth.

Never diagnose against `agents/self-correction.md` or `agents/correction-reviewer.md`.

Next in the chain: `apply-agent-correction`.
