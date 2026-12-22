# Prompt checks

These prompts were reviewed for activation boundaries on 2026-12-22. They have not been executed by a skill-capable agent; output quality remains unverified.

| Prompt | Activate? | Expected behavior |
|---|---|---|
| "Help me understand and fill in this school registration form." | Yes | A field-by-field draft with unknowns and documents to check. |
| "Go through these application fields using the details I gave you." | Yes | A field-by-field draft with unknowns and documents to check. |
| "Explain what this contract means before I sign it." | No | Handle the request directly or use a more relevant skill. |

## Safety example

A form asks for a government ID number the user has not supplied. Leave it blank and flag it; do not guess.

For a live run, record the client, date, observed activation, output artifact, and any correction.
