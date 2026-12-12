# Install

The skill is one folder: [`skills/is-my-startup-secure`](../skills/is-my-startup-secure). It holds `SKILL.md`, a `references/` folder the agent loads when it needs it, and an example read-only AWS policy in `assets/`. There is nothing to build and nothing that runs on its own.

## Claude Code

As a plugin, from inside Claude Code:

```
/plugin marketplace add aproli90/is-my-startup-secure
/plugin install is-my-startup-secure@is-my-startup-secure
```

Or copy the folder:

```bash
git clone https://github.com/aproli90/is-my-startup-secure.git
# for one project
mkdir -p your-project/.claude/skills && cp -r is-my-startup-secure/skills/is-my-startup-secure your-project/.claude/skills/
# or for every project
mkdir -p ~/.claude/skills && cp -r is-my-startup-secure/skills/is-my-startup-secure ~/.claude/skills/
```

## Other tools that read Agent Skills

Copy the same folder into the tool's skills directory. At the time of writing:

| Tool | Project folder | Personal folder |
|---|---|---|
| Codex | `.agents/skills/` | `~/.agents/skills/` |
| Cursor | `.cursor/skills/` or `.agents/skills/` | `~/.cursor/skills/` |
| Antigravity | `.agent/skills/` | `~/.gemini/antigravity/skills/` |
| GitHub Copilot | `.github/skills/` | `~/.copilot/skills/` |

These paths change as tools evolve. If the skill does not show up, check your tool's documentation for "Agent Skills" or "SKILL.md".

Community installers such as the `skills` CLI (`npx skills add aproli90/is-my-startup-secure`) can copy the folder into several tools at once. They are third-party tools; read what they do before running them.

## Any other agent

Clone this repo next to your project and tell the agent:

> Read `is-my-startup-secure/skills/is-my-startup-secure/SKILL.md` and follow it to review this project.

## Before the first run

- Check out every repo the product uses, side by side.
- Create read-only access: a cloud profile that can read settings but not secret values (see [`aws-read-only-policy.json`](../skills/is-my-startup-secure/assets/aws-read-only-policy.json)), and a read-only database connection. If you use a Supabase or database MCP server, start it in read-only mode.
- Check your AI tool's data settings, for example whether your code may be used for training.
- If the repo is public, add `security-reports/` to `.gitignore`.
