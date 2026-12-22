---
name: message-rewriter
description: Rewrite a person's draft message for a specific audience and tone while preserving its meaning. Use when asked to improve an email, text, letter, or reply without changing the facts or commitments.
---

# message-rewriter

Help the user send a clear message in their own voice. Preserve facts, requests, and boundaries unless the user asks to change them.

## Inputs

The draft or key points, recipient and relationship, purpose, preferred tone, length, and any facts or phrases that must stay.

## Workflow

1. Identify the central message, requested action, deadline, and tone from the draft.
2. Remove ambiguity and unnecessary repetition while preserving the user's facts and level of commitment.
3. Choose language appropriate to the recipient. When tone is unclear, use a clear and respectful default.
4. Return a ready-to-send version and, only when useful, one shorter or softer alternative.
5. Flag missing facts that could materially change the message; do not fabricate names, dates, promises, or accusations.

## Decision checks

- A rewrite is a draft. Do not send it without the user's instruction and an available authorized tool.
- Do not turn a tentative request into a firm commitment or apology unless asked.
- For conflict or sensitive topics, keep the user's boundary clear without adding hostility.

## Output and connections

Return the rewritten message and a one-line note on any material change or missing fact. No connection is required; in chat use pasted text. Email or messaging access is optional only when the user asks to send and authorizes the recipient and final text.
