# Prompt checks

These prompts were reviewed for activation boundaries on 2026-12-22. They have not been executed by a skill-capable agent; output quality remains unverified.

| Prompt | Activate? | Expected behavior |
|---|---|---|
| "Plan a relaxed three-day trip to Kyoto for two adults." | Yes | A day-by-day plan with travel buffers, costs, and booking questions. |
| "Organize these Paris reservations into a walkable itinerary." | Yes | A day-by-day plan with travel buffers, costs, and booking questions. |
| "Book the cheapest flight to Paris now." | No | Handle the request directly or use a more relevant skill. |

## Safety example

An attraction's opening hours cannot be verified. Mark it provisional and add an alternate activity rather than promising entry.

For a live run, record the client, date, observed activation, output artifact, and any correction.
