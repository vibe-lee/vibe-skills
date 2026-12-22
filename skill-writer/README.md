# skill-writer

Create, review, and improve reusable AI agent skills from a topic, workflow, or existing SKILL.md. Use when someone asks to make a skill, turn repeated instructions into a skill, or fix a skill that triggers poorly or gives weak results.

This folder is one self-contained [Agent Skill](https://agentskills.io/specification) in the `vibe-skills` project. Its `SKILL.md` contains the instructions; any `references/`, `scripts/`, and `assets/` it needs live beside it. The instructions are model agnostic. Automatic discovery depends on the host app, its version, and your account settings.

## What you need

- Download or clone the `vibe-skills` repository, then use this skill's folder. Keep it together, including `SKILL.md` and any supporting files.
- For tools or services required by this particular skill, read `SKILL.md` and its linked references. Do not put API keys in the skill folder. `skill-writer` itself needs no API key or service; web access helps verify changing facts.
- Use the project path to share the skill with one code project, or the personal path to use it across your local projects. Replace `<name>` below with `skill-writer`.

## Install in coding agents

Place the **whole folder** at `<skills-directory>/skill-writer/SKILL.md`. For example, a project install for Codex is `.agents/skills/skill-writer/SKILL.md`. Downloading the files into `<skills-directory>` without the `skill-writer` folder will not give this layout.

| Platform | Project skills directory | Personal skills directory | Source |
|---|---|---|---|
| Claude Code | `.claude/skills/` | `~/.claude/skills/` | [Claude Code skills](https://code.claude.com/docs/en/skills) |
| Codex app and CLI | `.agents/skills/` | `~/.agents/skills/` | [OpenAI installation guide](https://developers.openai.com/api/reference/cli) |
| Cursor | `.cursor/skills/` or `.agents/skills/` | `~/.cursor/skills/` or `~/.agents/skills/` | [Cursor skill guidance](https://forum.cursor.com/t/cursor-agent-skills-in-agents-skills/161142) |
| Gemini CLI | `.gemini/skills/` or `.agents/skills/` | `~/.gemini/skills/` or `~/.agents/skills/` | [Gemini CLI skills](https://geminicli.com/docs/cli/skills/) |
| GitHub Copilot | `.github/skills/`, `.claude/skills/`, or `.agents/skills/` | `~/.copilot/skills/` or `~/.agents/skills/` | [GitHub Copilot skills](https://docs.github.com/en/copilot/concepts/customizations/agent-skills) |
| OpenCode | `.opencode/skills/` or `.agents/skills/` | `~/.config/opencode/skills/` or `~/.agents/skills/` | [OpenCode skills](https://opencode.ai/docs/skills/) |

For one shared project install, `.agents/skills/` is supported by Codex, Cursor, Gemini CLI, GitHub Copilot, and OpenCode according to the sources above. Claude Code's documented project path is `.claude/skills/`; place a copy or link there if you also use Claude Code. A link is useful only if your filesystem and client follow it. Product support can change, so use the linked documentation when a client does not discover the skill.

After copying the folder, start a new agent session in that project and ask for a task matching this skill's description. In Gemini CLI, `/skills list` checks discovery and `/skills reload` refreshes it. In Copilot CLI, `/skills reload` refreshes skills. In Claude Code, `/skill-writer` explicitly invokes the skill. Other clients may offer a skill picker or automatic matching; check their current docs.

## Install in chat apps

- **ChatGPT:** If Skills is available for your account or workspace, open **Plugins â†’ Skills â†’ Add â†’ Upload from your computer** and select the skill package. Availability and permissions vary by plan and workspace. See [OpenAI's Skills guide](https://help.openai.com/en/articles/20001066-skills-in-chatgpt).
- **Claude chat:** Package the `skill-writer` folder as a ZIP, then use the current **Skills/Plugins** upload flow in Claude. Ensure the ZIP contains the folder, with `SKILL.md` inside it. See [Claude's custom skills guide](https://support.claude.com/en/articles/12512180-use-skills-in-claude) and [packaging guide](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills).
- **Any other LLM chat:** If the app supports Agent Skills, use its documented import flow. Otherwise paste `SKILL.md` into the conversation and include any referenced files the task needs. This works as instructions for that chat, without automatic discovery or persistent installation. Scripts and external connections work only if that app provides the needed tools and access.

## Verify and update

1. Ask a request that should use the skill, then check whether the agent follows its workflow.
2. Ask a nearby request that should not use it. If routing is wrong, improve the `description` in `SKILL.md`.
3. To update, replace the installed folder with the new version and refresh or restart the client. Re-upload in chat apps when their UI requires it.

The instructions are portable across model providers; execution is limited by the tools and permissions of the app running the model. These setup paths were checked on 2026-12-21. See [the Agent Skills specification](https://agentskills.io/specification) for the shared format.
