# uranium-skills

Reusable coding agent guidelines with two-level model escalation.

## Supported tools

The repository root `AGENTS.md` is the shared source of instructions. Cursor and Google Antigravity discover it automatically. Claude Code reads it when there is no project `CLAUDE.md` or `CLAUDE.local.md` in the working-directory ancestry; direct support requires Claude Code 2.1.277 or later. No tool-specific copies are needed for these defaults.

- [Cursor rules and `AGENTS.md`](https://cursor.com/docs/context/rules)
- [Google Antigravity rules](https://antigravity.google/docs/rules/)
- [Claude Code project memory and `AGENTS.md`](https://code.claude.com/docs/en/memory#agentsmd)

## Install as a skill

The portable skill bundle is in [`skills/uranium-guidelines`](skills/uranium-guidelines/). Copy the whole folder into the skill directory for the target tool:

- Cursor and Google Antigravity: `.agents/skills/uranium-guidelines/`
- Claude Code: `.claude/skills/uranium-guidelines/`

Then invoke `/uranium-guidelines`, or let the agent select it when relevant. The bundle includes the full guidelines under `references/agent-guidelines.md`.
