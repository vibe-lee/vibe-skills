# skill-writer

Create, review, and improve reusable AI agent skills from a topic, workflow, or existing `SKILL.md`. Use it when you want to make a skill, turn repeated instructions into a skill, or fix a skill that triggers poorly or gives weak results.

See the [project installation guide](../README.md#install-a-skill) for coding agents and chat apps. Install this complete folder as `skill-writer`; its entrypoint is [SKILL.md](SKILL.md).

## Requirements

No API key or external service is required. Web access helps verify changing facts. In a chat without file tools, ask for each output file in a named code block.

## Example requests

- "Make a skill for turning support tickets into release notes."
- "Turn our deployment checklist into a skill other agents can follow."
- "Review this SKILL.md; it triggers for unrelated requests."

See [examples.md](examples.md) for prompt checks and [references/agent-skills.md](references/agent-skills.md) for format sources. The skill writes and tests skills; it does not publish them.
