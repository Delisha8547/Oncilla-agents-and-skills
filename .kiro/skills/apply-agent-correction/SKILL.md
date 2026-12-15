---
name: apply-agent-correction
description: "Applies a diagnosed correction to an agent's markdown file in-place and appends an entry to its Learned Corrections log. Use after diagnosing an agent error to patch the agent so the mistake does not recur."
---

# Apply Agent Correction

Step 2 of the self-correction workflow. Makes the minimal patch.

Covers: applying the fix (add, edit, clarify, or restructure), appending a `# Learned
Corrections` entry recording the trigger and the change, verifying the file is still
well-formed with intact frontmatter, and marking uncertain diagnoses with
`<!-- LOW_CONFIDENCE -->`.

Read `skills/apply-agent-correction/SKILL.md` in this workspace and follow its steps and
output format in full. That file is the source of truth.

Leave the change uncommitted. The `correction-reviewer` hook is the gate that approves,
reverts, or amends it. Never patch `agents/self-correction.md` or
`agents/correction-reviewer.md`.

Previous: `diagnose-agent-error`.
