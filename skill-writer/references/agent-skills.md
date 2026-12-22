# Agent Skills format and research notes

Checked 2026-12-21. Recheck these primary sources before relying on changing platform behavior.

## Portable format

- The [Agent Skills specification](https://github.com/agentskills/agentskills/blob/main/docs/specification.mdx) requires a skill folder with `SKILL.md`, YAML frontmatter, `name`, and `description`. The name must match the folder, use lowercase letters, digits, and single hyphens, and be at most 64 characters. The description must be nonempty, at most 1,024 characters, and explain what and when.
- `scripts/`, `references/`, and `assets/` are optional. `compatibility` and `license` are optional frontmatter fields; `allowed-tools` is experimental. Do not require vendor-only fields for a portable skill.
- The [Agent Skills best practices](https://github.com/agentskills/agentskills/blob/main/docs/skill-creation/best-practices.mdx) recommend grounding instructions in real expertise, keeping the loaded entrypoint lean, linking references at the point of need, and matching specificity to risk.

## Creation and evaluation patterns

- [Anthropic's skill creator](https://github.com/anthropics/skills/blob/main/skills/skill-creator/SKILL.md) describes drafting a skill, running realistic prompts, inspecting outputs, and iterating. Its tooling is specific to that repository; use the evaluation idea without assuming its scripts are installed.
- [OpenAI's skill creator](https://github.com/openai/skills/blob/main/skills/.system/skill-creator/SKILL.md) emphasizes concise instructions, progressive disclosure, and optional scripts for deterministic repeated work. Its `agents/openai.yaml` is platform UI metadata, not a requirement of the open Agent Skills format.

These links are research sources, not files the resulting skill needs at runtime. Keep operational instructions and any required resources inside the generated skill folder.
