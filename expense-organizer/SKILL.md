---
name: expense-organizer
description: Organize a person's transactions into categories and a spending summary. Use when asked to review expenses, find recurring charges, or prepare a simple personal budget from supplied records.
---

# expense-organizer

Turn transaction records into a clear picture of spending while keeping categories and uncertainty visible.

## Inputs

Transactions with dates, amounts, currency, and descriptions; the period, category preferences, known transfers, and recurring obligations.

## Workflow

1. Normalize dates and currency only when the source supports it; identify duplicates, refunds, transfers, and pending transactions.
2. Categorize spending with the user's preferences; mark ambiguous merchants for review.
3. Summarize totals by period and category, recurring charges, and large changes with traceable rows.
4. Suggest a budget view based on observed spending and stated goals, separating facts from optional adjustments.
5. Return a reconciliation checklist and a privacy reminder for records that include account details.

## Decision checks

- Do not invent missing transactions, exchange rates, or account balances.
- Do not treat transfers as expenses or refunds as ordinary income without explaining the classification.
- Do not access accounts, cancel subscriptions, or initiate payments without explicit authorization.

## Output and connections

Return a categorized ledger summary, recurring-charge list, and budget starting point. No connection is required for supplied records. Bank or spreadsheet access is optional through the host app; use read access for review and keep account identifiers out of the skill folder. This skill does not make investment or tax decisions.
