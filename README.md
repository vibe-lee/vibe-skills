# vibe-skills

Portable AI agent skills for everyday tasks and skill authoring. Each skill is a folder with its own `SKILL.md`, README, and any resources it needs. The instructions use the open [Agent Skills format](https://agentskills.io/specification); discovery and tool access depend on the app running the model.

## Skills

### Communication and meetings

| Skill | What it does |
|---|---|
| [message-rewriter](message-rewriter/README.md) | Clarify a draft while preserving facts and tone. |
| [difficult-conversation-planner](difficult-conversation-planner/README.md) | Prepare respectful talking points and boundaries. |
| [meeting-notes-to-actions](meeting-notes-to-actions/README.md) | Extract decisions, tasks, and open questions. |
| [inbox-to-action-plan](inbox-to-action-plan/README.md) | Turn supplied messages into prioritized actions. |

### Documents and decisions

| Skill | What it does |
|---|---|
| [document-explainer](document-explainer/README.md) | Explain a document in plain language. |
| [form-completion-guide](form-completion-guide/README.md) | Prepare accurate form answers from supplied facts. |
| [decision-comparison](decision-comparison/README.md) | Compare options against the user's priorities. |

### Planning and purchases

| Skill | What it does |
|---|---|
| [weekly-plan-builder](weekly-plan-builder/README.md) | Build a realistic week from commitments and tasks. |
| [purchase-comparison](purchase-comparison/README.md) | Compare products for a budget and use case. |
| [trip-itinerary-builder](trip-itinerary-builder/README.md) | Plan a trip around dates, pace, and logistics. |
| [expense-organizer](expense-organizer/README.md) | Categorize transactions and summarize spending. |

### Learning and career

| Skill | What it does |
|---|---|
| [learning-plan-builder](learning-plan-builder/README.md) | Build learning milestones and practice. |
| [study-notes-to-quiz](study-notes-to-quiz/README.md) | Create source-grounded study questions. |
| [resume-tailor](resume-tailor/README.md) | Align a truthful resume to a job. |
| [interview-practice](interview-practice/README.md) | Run a role-specific mock interview. |

### Skill authoring

| Skill | What it does |
|---|---|
| [skill-writer](skill-writer/README.md) | Creates, reviews, and improves reusable Agent Skills. |

Each skill README describes its inputs, output, optional connections, and chat fallback. Its `examples.md` includes two requests that should activate it, a nearby request that should not, and a safety example where needed. Examples are review cases, not claims of live client testing.

## Install a skill

### GitHub CLI

With [GitHub CLI 2.90.0 or later](https://cli.github.com/manual/gh_skill_install), install a skill directly from this repository. For example:

```bash
gh skill install vibe-lee/vibe-skills skill-writer/SKILL.md --agent codex --scope user
```

Replace `skill-writer` with another folder name from the table. Change `codex` to another [supported agent](https://cli.github.com/manual/gh_skill_install) and use `--scope project` to install only in the current project. This command installs from GitHub; it does not require a marketplace listing. `gh skill` is in preview, so the manual instructions below remain available.

### Manual installation

1. Download or clone this repository.
2. Choose a skill from the table above. Keep its complete folder together, including `SKILL.md` and any `references/`, `scripts/`, or `assets/` files.
3. Copy that folder into a skills directory for your platform. For example, a Codex project install of `skill-writer` ends at `.agents/skills/skill-writer/SKILL.md`.
4. Read the skill's README for its own prerequisites and example requests. Never put API keys inside a skill folder.

| Platform | One project | All local projects | Platform guidance |
|---|---|---|---|
| Claude Code | `.claude/skills/` | `~/.claude/skills/` | [Claude Code](https://code.claude.com/docs/en/skills) |
| Codex app and CLI | `.agents/skills/` | `~/.agents/skills/` | [OpenAI](https://developers.openai.com/api/reference/cli) |
| Cursor | `.cursor/skills/` or `.agents/skills/` | `~/.cursor/skills/` or `~/.agents/skills/` | [Cursor](https://forum.cursor.com/t/cursor-agent-skills-in-agents-skills/161142) |
| Gemini CLI | `.gemini/skills/` or `.agents/skills/` | `~/.gemini/skills/` or `~/.agents/skills/` | [Gemini CLI](https://geminicli.com/docs/cli/skills/) |
| GitHub Copilot | `.github/skills/`, `.claude/skills/`, or `.agents/skills/` | `~/.copilot/skills/` or `~/.agents/skills/` | [GitHub Copilot](https://docs.github.com/en/copilot/concepts/customizations/agent-skills) |
| OpenCode | `.opencode/skills/` or `.agents/skills/` | `~/.config/opencode/skills/` or `~/.agents/skills/` | [OpenCode](https://opencode.ai/docs/skills/) |

The `.agents/skills/` project directory is shared by Codex, Cursor, Gemini CLI, GitHub Copilot, and OpenCode in the cited guidance. Claude Code documents `.claude/skills/`; use a copy or supported link there if you also use it. Install the **skill folder** under the directory shown above, not just its files.

Start a new session after installation and ask for a task matching the skill's description. Gemini CLI can list skills with `/skills list` and refresh with `/skills reload`; Copilot CLI also has `/skills reload`. Claude Code can invoke a skill with `/<skill-name>`. Other clients may use a picker or automatic matching.

## Chat apps

- **ChatGPT:** Where Skills is available, use **Plugins > Skills > Add > Upload from your computer** and select the skill package. Plan and workspace settings can affect availability. See [OpenAI's Skills guide](https://help.openai.com/en/articles/20001066-skills-in-chatgpt).
- **Claude chat:** ZIP the skill folder with `SKILL.md` inside it, then use Claude's current Skills or Plugins upload flow. See [Claude's upload guide](https://support.claude.com/en/articles/12512180-use-skills-in-claude) and [packaging guide](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills).
- **Other LLM chats:** Use the app's Agent Skills import flow if available. Otherwise paste `SKILL.md` and any referenced material needed for the task into the conversation. That provides instructions for the current chat without persistent skill discovery. Scripts and connections require the app to provide the relevant tools and access.

## Check an installation or update

Ask one request that should activate the skill and one nearby request that should not. If routing is wrong, improve the `description` in its `SKILL.md`. To update, replace the installed skill folder and refresh or restart the client; re-upload in chat apps when required.

These paths were checked on 2026-12-21. Platform behavior may change; follow the linked vendor guidance if discovery or upload differs.
