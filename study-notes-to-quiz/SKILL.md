---
name: study-notes-to-quiz
description: Create a study quiz from a person's supplied notes or learning material. Use when asked for practice questions, flashcards, or a self-test grounded in a specific source.
---

# study-notes-to-quiz

Test understanding of the supplied material without introducing unsupported answers.

## Inputs

Study notes, chapter, slides, or excerpt; desired difficulty, question format, number of items, and whether answers should be hidden initially.

## Workflow

1. Identify the key concepts and likely misconceptions in the supplied material.
2. Write questions that test recall, application, and distinctions at the requested difficulty.
3. Keep answers traceable to the source; mark gaps or contradictory notes instead of inventing a correct answer.
4. Separate the quiz from the answer key when the user wants a self-test.
5. Offer brief explanations for missed items and suggest what to review next.

## Decision checks

- Do not introduce facts from memory as though they came from the notes.
- Avoid trick questions or ambiguous wording that tests guessing rather than understanding.
- If source material is incomplete, limit the quiz to supported concepts.

## Output and connections

Return the requested quiz and an answer key with source references or explanations. No external service is required; pasted notes work in chat.
