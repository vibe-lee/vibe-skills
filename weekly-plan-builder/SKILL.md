---
name: weekly-plan-builder
description: Turn a person's commitments and priorities into a realistic weekly plan. Use when asked to schedule tasks around fixed events, deadlines, energy, and available time.
---

# weekly-plan-builder

Build a week the user can actually follow, with enough space for fixed commitments and uncertainty.

## Inputs

Fixed events, tasks and deadlines, estimated durations, available hours, priorities, energy preferences, and any protected time.

## Workflow

1. Separate fixed commitments from flexible tasks and estimate the capacity left in each day.
2. Identify deadlines and dependencies, then choose a small number of priority outcomes for the week.
3. Place work in realistic blocks, including travel, breaks, preparation, and buffer when relevant.
4. Show what does not fit and suggest a tradeoff or deferral rather than overfilling the plan.
5. Return a day-by-day plan plus a short review routine for adjusting when the week changes.

## Decision checks

- Do not silently move fixed events or assume the user can work outside stated hours.
- Treat duration estimates as provisional and protect essential rest or commitments the user named.
- Do not create calendar events without authorization.

## Output and connections

Return a weekly schedule, priority list, overflow items, and adjustment rule. Calendar access is optional; with no connection, use the user's supplied commitments and state assumptions.
