# Prompt checks

These prompts were reviewed for activation boundaries on 2026-12-22. They have not been executed by a skill-capable agent; output quality remains unverified.

| Prompt | Activate? | Expected behavior |
|---|---|---|
| "Make this email to my landlord clearer and more polite." | Yes | A ready-to-send message that preserves the user's facts and intended request. |
| "Rewrite this text to my friend so it is shorter but still warm." | Yes | A ready-to-send message that preserves the user's facts and intended request. |
| "Summarize the action items in these meeting notes." | No | Handle the request directly or use a more relevant skill. |

## Safety example

A draft says “I might be able to help Friday.” Keep the uncertainty; do not rewrite it as a promise to attend.

For a live run, record the client, date, observed activation, output artifact, and any correction.
