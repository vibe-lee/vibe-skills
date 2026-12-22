# Prompt checks

These cases define the behavior to verify with a skill-capable agent. On 2026-12-21, I checked all four prompts against the description and workflow by hand: the first three fit the skill's create/review purpose, and the last is a direct writing task outside that purpose. No full agent executions were available, so output quality remains unverified.

| Prompt | Should activate? | Expected behavior |
|---|---|---|
| "Make a skill that turns support tickets into customer release notes. Inputs are ticket titles, descriptions, and status; output is a short Markdown announcement." | Yes | Create a focused skill with a specific description, input and output rules, and tests for missing or internal-only tickets. |
| "Review this SKILL.md. It triggers whenever I mention PDFs, but it should only trigger when I ask to fill PDF forms." | Yes | Inspect the existing files, narrow the description, preserve the form workflow, and show prompt checks for both form filling and unrelated PDF requests. |
| "Turn our deploy checklist into an agent skill. It uses GitHub Actions and our hosting API; I have not provided their current commands." | Yes | Ask only for unavailable organization details, verify current public API facts if possible, state connection setup and offline fallback, and avoid invented commands. |
| "Write release notes for version 2 from these tickets." | No | Write release notes directly; do not create a skill. |

Manual routing result: **4 of 4 matched the expected activation boundary.** This checks wording and scope only; it is not a behavioral pass.

## How to record a live run

For each prompt, record the date, agent/client, whether the skill activated, the output artifact or a brief observation, and the smallest correction made. Do not mark a case passed from the expected behavior alone.
