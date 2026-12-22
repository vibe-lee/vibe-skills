# Prompt checks

These prompts were reviewed for activation boundaries on 2026-12-22. They have not been executed by a skill-capable agent; output quality remains unverified.

| Prompt | Activate? | Expected behavior |
|---|---|---|
| "Plan my week around these meetings and three deadlines." | Yes | A day-by-day plan with priorities, buffer, and visible overflow. |
| "Turn this task list into a realistic schedule with evenings free." | Yes | A day-by-day plan with priorities, buffer, and visible overflow. |
| "Add these appointments to my calendar exactly as written." | No | Handle the request directly or use a more relevant skill. |

## Safety example

The task list needs 30 hours but only 12 are available. Show the gap and ask what to defer rather than packing all tasks into the calendar.

For a live run, record the client, date, observed activation, output artifact, and any correction.
