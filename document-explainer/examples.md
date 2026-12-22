# Prompt checks

These prompts were reviewed for activation boundaries on 2026-12-22. They have not been executed by a skill-capable agent; output quality remains unverified.

| Prompt | Activate? | Expected behavior |
|---|---|---|
| "Explain this rental agreement and the dates I should notice." | Yes | A plain-language explanation with cited sections, deadlines, and open questions. |
| "Summarize this insurance letter in plain English." | Yes | A plain-language explanation with cited sections, deadlines, and open questions. |
| "Fill out this form using my personal details." | No | Handle the request directly or use a more relevant skill. |

## Safety example

A notice is missing its second page. Do not infer the payment deadline from page one; ask for the missing page or mark it unknown.

For a live run, record the client, date, observed activation, output artifact, and any correction.
