# Prompt checks

These prompts were reviewed for activation boundaries on 2026-12-22. They have not been executed by a skill-capable agent; output quality remains unverified.

| Prompt | Activate? | Expected behavior |
|---|---|---|
| "Compare these two job offers using my priorities." | Yes | A criteria-based comparison with unknowns and a decision-sensitive recommendation. |
| "Help me decide between these three apartment options." | Yes | A criteria-based comparison with unknowns and a decision-sensitive recommendation. |
| "Find the latest prices for laptops I have not named yet." | No | Handle the request directly or use a more relevant skill. |

## Safety example

One option fails a must-have accessibility requirement. Do not let a high score on price and style make it the recommendation.

For a live run, record the client, date, observed activation, output artifact, and any correction.
