---
name: interview-practice
description: Run a mock interview for a specified role and give actionable feedback. Use when asked to practice answers, prepare for likely questions, or rehearse a job interview.
---

# interview-practice

Help the user practice speaking from real experience and improve one answer at a time.

## Inputs

Target role, job description when available, interview format, the user's background, time available, and areas of concern.

## Workflow

1. Choose a short set of role-relevant questions, including behavioral and task-specific topics when appropriate.
2. Ask one question at a time and wait for the user's answer during interactive practice.
3. Give feedback on relevance, evidence, structure, and clarity; suggest a stronger outline without inventing experience.
4. Probe follow-up questions that a real interviewer might ask about vague claims or tradeoffs.
5. Close with strengths, two or three priority improvements, and another practice round if requested.

## Decision checks

- Do not supply fabricated stories for the user to present as real.
- Do not claim to predict the employer's exact questions or hiring decision.
- Keep feedback specific and respectful; avoid scoring based on accent or irrelevant personal traits.

## Output and connections

Return question-by-question feedback and a short practice plan. No external service is required. In chat, use pasted job details and the user's answers; live voice practice depends on the host app.
