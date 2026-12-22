# Prompt checks

These prompts were reviewed for activation boundaries on 2026-12-22. They have not been executed by a skill-capable agent; output quality remains unverified.

| Prompt | Activate? | Expected behavior |
|---|---|---|
| "Categorize these transactions and show where my money went last month." | Yes | A reconciled spending summary with uncertain categories marked for review. |
| "Find recurring charges in this bank export and draft a simple budget." | Yes | A reconciled spending summary with uncertain categories marked for review. |
| "Recommend which stocks I should buy tomorrow." | No | Handle the request directly or use a more relevant skill. |

## Safety example

A transfer between the user's accounts appears as a debit. Mark it as a transfer, not spending, unless the records show otherwise.

For a live run, record the client, date, observed activation, output artifact, and any correction.
