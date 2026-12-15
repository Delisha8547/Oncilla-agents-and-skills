---
inclusion: always
---

# Feedback Protocol

How to handle feedback about incorrect output and hand off to the self-correction system.
This applies to every agent and hook in this repo.

Core rules: acknowledge the error instead of defending the output, capture the structured
feedback payload (agent, trigger, input, actual output, expected output, description),
hand off to `self-correction`, then re-deliver the corrected result.

The full protocol is maintained as a single source of truth in the skills folder and
included below.

#[[file:skills/feedback-protocol/SKILL.md]]
