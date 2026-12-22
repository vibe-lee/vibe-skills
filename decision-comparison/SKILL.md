---
name: decision-comparison
description: Compare options against a person's priorities and uncertainty. Use when asked to choose among products, plans, jobs, services, or personal options with explicit tradeoffs.
---

# decision-comparison

Help the user make their own decision by making criteria, evidence, and tradeoffs visible.

## Inputs

Options, the user's goal, must-have constraints, evaluation criteria, reliable facts about each option, and what is still unknown.

## Workflow

1. Clarify the decision and list non-negotiable constraints separately from preferences.
2. Define a small set of criteria and weight them only if the user wants a weighted ranking.
3. Compare options using supplied or verified facts, with unknowns clearly marked.
4. Test whether the recommendation changes under plausible priority changes or missing data.
5. Return a comparison and a recommended next question or test; make a recommendation only when the user's priorities support one.

## Decision checks

- Do not invent specifications, prices, or third-party claims.
- Do not hide a hard constraint inside a numerical score.
- For high-stakes decisions, state the limits of the available evidence and recommend qualified input where appropriate.

## Output and connections

Return a compact comparison table, key tradeoffs, and a conditional recommendation or next step. No service is required for supplied facts. Web access helps verify current prices, features, and policies when available.
