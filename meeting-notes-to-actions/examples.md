# Prompt checks

These prompts were reviewed for activation boundaries on 2026-12-22. They have not been executed by a skill-capable agent; output quality remains unverified.

| Prompt | Activate? | Expected behavior |
|---|---|---|
| "Turn these team meeting notes into owners and next steps." | Yes | A reviewable decisions-and-actions list with missing owners and dates marked clearly. |
| "Extract decisions and unanswered questions from this transcript." | Yes | A reviewable decisions-and-actions list with missing owners and dates marked clearly. |
| "Write a new agenda for next week's meeting." | No | Handle the request directly or use a more relevant skill. |

## Safety example

A participant suggests Alex could own a task, but nobody confirms it. List the owner as unassigned and flag the proposal.

For a live run, record the client, date, observed activation, output artifact, and any correction.
