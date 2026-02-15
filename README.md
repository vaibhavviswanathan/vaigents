# vaigents

A collection of reusable [Claude Code](https://docs.anthropic.com/en/docs/claude-code) custom agents.

## Quick Start

Clone this repo and symlink (or copy) the agents you want into your user-level agents directory:

```bash
git clone <repo-url> ~/vaigents

# Symlink all agents at once
ln -sf ~/vaigents/agents/*.md ~/.claude/agents/

# Or symlink a specific agent
ln -sf ~/vaigents/agents/some-agent.md ~/.claude/agents/
```

After linking, restart your Claude Code session (or run `/agents`) to pick up the new agents.

## How Claude Code Agents Work

Claude Code supports custom agents defined as **Markdown files with YAML frontmatter**. They live in one of two locations:

| Location | Scope |
|---|---|
| `~/.claude/agents/` | **User-level** - available in all projects on your machine |
| `.claude/agents/` | **Project-level** - scoped to that repo, sharable via git |

This repo targets the **user-level** path so agents are available everywhere.

### Agent File Format

Each agent is a `.md` file with YAML frontmatter and a Markdown body that becomes the agent's system prompt:

```markdown
---
name: my-agent
description: A short description of when Claude should delegate to this agent
tools: Read, Grep, Glob, Bash
model: sonnet
maxTurns: 30
---

You are a specialized agent that does X.

## Instructions

- Step one
- Step two
```

### Frontmatter Reference

| Field | Required | Description |
|---|---|---|
| `name` | Yes | Unique identifier (lowercase, hyphens) |
| `description` | Yes | When Claude should delegate to this agent |
| `tools` | No | Allowlist of tools (inherits all if omitted) |
| `disallowedTools` | No | Denylist of tools |
| `model` | No | `sonnet`, `opus`, `haiku`, or `inherit` (default: `inherit`) |
| `permissionMode` | No | `default`, `acceptEdits`, `delegate`, `dontAsk`, `bypassPermissions`, or `plan` |
| `maxTurns` | No | Max agentic turns before stopping |
| `skills` | No | Skills to preload into agent context |
| `mcpServers` | No | MCP servers available to this agent |
| `hooks` | No | Lifecycle hooks scoped to this agent |
| `memory` | No | Persistent memory scope (`user`, `project`, or `local`) |

### Invoking Agents

Agents can be triggered in several ways:

- **Automatic** - Claude delegates based on the `description` field when it matches the task
- **Explicit** - Ask Claude directly: *"Use the code-reviewer agent to review my changes"*
- **`/agents`** - Interactive menu to browse, create, edit, and delete agents

## Syncing Across Machines

The symlink approach above makes it easy to keep agents in sync:

1. Clone this repo on each machine
2. Symlink `agents/*.md` into `~/.claude/agents/`
3. `git pull` to get updates

Alternatively, if you manage dotfiles with a tool like `chezmoi`, `stow`, or bare git repos, you can integrate this repo into that workflow.

## Adding Your Own Agents

1. Create a new `.md` file in `agents/`
2. Add YAML frontmatter with at least `name` and `description`
3. Write the system prompt in the Markdown body
4. Restart Claude Code or run `/agents` to load it

See the existing agents in `agents/` for examples.

## License

MIT
