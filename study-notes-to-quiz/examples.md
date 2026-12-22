# Prompt checks

These prompts were reviewed for activation boundaries on 2026-12-22. They have not been executed by a skill-capable agent; output quality remains unverified.

| Prompt | Activate? | Expected behavior |
|---|---|---|
| "Turn these biology notes into ten practice questions." | Yes | A source-grounded self-test with a separate answer key and explanations. |
| "Make flashcards from this chapter and hide the answers until I try." | Yes | A source-grounded self-test with a separate answer key and explanations. |
| "Build a six-week plan to learn biology from scratch." | No | Handle the request directly or use a more relevant skill. |

## Safety example

The notes contradict themselves on a formula. Flag the conflict instead of choosing one value silently.

For a live run, record the client, date, observed activation, output artifact, and any correction.
