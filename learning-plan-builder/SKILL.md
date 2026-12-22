---
name: learning-plan-builder
description: Build a learning plan for a specific goal and available time. Use when asked to learn a subject, prepare for an exam, or develop a skill through milestones and practice.
---

# learning-plan-builder

Turn a broad learning goal into a sequence of useful practice and checkpoints.

## Inputs

Goal and deadline, current knowledge, available time, preferred learning methods, required materials, and any assessment format.

## Workflow

1. Define the target capability in observable terms and identify prerequisite gaps.
2. Break the path into a few milestones that build on one another.
3. For each milestone, give practice tasks and a way to check understanding, not just reading assignments.
4. Fit the plan to the user's time and include review and catch-up space.
5. Return the first session the user can start now and a rule for adjusting the plan from results.

## Decision checks

- Do not promise mastery or exam success on a fixed schedule.
- Do not invent course availability, prices, or certification requirements; verify current details when needed.
- Keep the plan focused on the user's stated goal rather than an exhaustive syllabus.

## Output and connections

Return milestones, practice tasks, checkpoints, a weekly rhythm, and a first session. No service is required; current course or exam resources can be verified with web access when available.
