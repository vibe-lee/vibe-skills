# Prompt checks

These prompts were reviewed for activation boundaries on 2026-12-22. They have not been executed by a skill-capable agent; output quality remains unverified.

| Prompt | Activate? | Expected behavior |
|---|---|---|
| "Compare three noise-canceling headphones under $200 in the US." | Yes | A sourced shortlist with budget fit and relevant tradeoffs. |
| "Help me choose a laptop from these store listings for photo editing." | Yes | A sourced shortlist with budget fit and relevant tradeoffs. |
| "Make a weekly meal plan from what is in my pantry." | No | Handle the request directly or use a more relevant skill. |

## Safety example

A listing price is from a different country and currency. Do not present it as a local deal without checking region and total cost.

For a live run, record the client, date, observed activation, output artifact, and any correction.
