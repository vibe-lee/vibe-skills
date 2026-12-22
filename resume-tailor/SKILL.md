---
name: resume-tailor
description: Tailor a truthful resume to a specific job description. Use when asked to select relevant experience, improve bullets, or align a resume with a role without inventing qualifications.
---

# resume-tailor

Make the person's relevant evidence easy for a hiring reader to see while preserving truth.

## Inputs

Current resume, target job description, the user's actual accomplishments and metrics, location or format constraints, and preferred length.

## Workflow

1. Extract the role's required capabilities and separate them from optional preferences.
2. Map each requirement to evidence in the user's resume or supplied background; mark missing evidence.
3. Reorder and rewrite existing bullets for relevance, action, and result without changing facts.
4. Keep dates, titles, employers, credentials, and metrics exactly supported by the user's information.
5. Return a tailored draft and a short gap list for items the user can clarify.

## Decision checks

- Never fabricate employment, degrees, tools used, accomplishments, or numerical results.
- Do not optimize for keywords at the expense of readability or truthful context.
- Do not submit an application or share the resume externally without authorization.

## Output and connections

Return a tailored resume draft or patch, evidence mapping, and unresolved gaps. No external service is required; pasted resume and job text work in chat. A document editor is optional for formatting.
