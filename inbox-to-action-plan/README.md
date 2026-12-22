# inbox-to-action-plan

Turn incoming messages into a manageable plan without sending replies or changing mailbox state unless asked.

## Use it

- "Triage these ten emails and tell me what I need to do today."
- "Sort this inbox export into replies, tasks, and waiting items."

## Inputs and access

A mail connection is optional for reading the live inbox. Pasted messages or an export work without it.

## What to provide

Message text or summaries, dates, sender context, the user's priorities, and any response deadlines.

## What you get

A prioritized action table with deadlines and optional reply drafts.

## How to judge the result

Each action and deadline is traceable to the supplied message, and no mailbox change is implied.

Read [SKILL.md](SKILL.md) for the complete workflow and decision checks.

## Install

Use the [repository installation guide](../README.md#install-a-skill). Keep this whole folder together; [SKILL.md](SKILL.md) is its entrypoint.

See [examples.md](examples.md) for prompt checks.
