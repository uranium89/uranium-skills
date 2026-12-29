# Uranium Skills

Uranium gives coding agents a workflow for making focused changes. The agent checks the code before making assumptions, preserves unrelated work, and reports what it verified. When a decision needs technical review, the guidelines explain when to involve a second model.

## Choose how to use Uranium

| When you want the guidelines | What to install |
| --- | --- |
| By default across a repository | [Project instructions](#project-instructions) |
| For selected tasks, or alongside existing project rules | [On-demand skill](#on-demand-skill) |
| Evidence-driven workflow, testing, and design-pattern skills | [astack skills](#astack-skills) |

Both `AGENTS.md` and `uranium-guidelines` contain the same guidelines. Choose one per project to avoid loading them twice.

## On-demand skill

Copy the entire [`uranium-guidelines` folder](skills/uranium-guidelines/) into your project at the path for your tool. Keep the `references/` directory alongside `SKILL.md` because it contains the full instructions.

| Tool | Destination relative to your project root |
| --- | --- |
| [Cursor](https://cursor.com/docs/context/skills) | `.agents/skills/uranium-guidelines/` |
| [Google Antigravity](https://antigravity.google/docs/skills/) | `.agents/skills/uranium-guidelines/` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/uranium-guidelines/` |

Open a new agent session in the target project and look for `uranium-guidelines` in the `/` menu. The agent can select the skill when relevant, or you can invoke it directly.

```text
/uranium-guidelines Fix the bug that drops the last row of a CSV without
a trailing newline. Reproduce it first, then add a regression test and
report which checks passed.
```

## astack skills

This repository also vendors the five skills from [uranium89/astack](https://github.com/uranium89/astack) (synced from commit `79f5ccb`). Copy the folders into the same skills directory for your tool (`.agents/skills/` for Cursor and Google Antigravity, `.claude/skills/` for Claude Code). Keep all five folders side by side and preserve each `references/` directory because `astack` links to the other four skills.

| Skill | Purpose |
| --- | --- |
| [`astack`](skills/astack/) | Phase loop (`Frame -> Recon -> Contract -> Design -> Build -> Verify`) with artifact gates |
| [`codebase-truth`](skills/codebase-truth/) | Evidence order and recon recipe for establishing current behavior from code and tests |
| [`test-confidence`](skills/test-confidence/) | Phase checks, confidence ladder, bug/refactor protocols, and verify report format |
| [`test-types`](skills/test-types/) | 20-type test matrix, thresholds, and `TEST_PLAN.md` format |
| [`design-patterns`](skills/design-patterns/) | Object and architecture pattern catalogs selected by smells and forces |

## Project instructions

Copy [`AGENTS.md`](AGENTS.md) to the root of your repository. If you already have one, merge the sections you want and keep your project-specific commands and conventions.

[Cursor](https://cursor.com/docs/context/rules) and [Google Antigravity](https://antigravity.google/docs/rules/) discover the root file automatically.

[Claude Code](https://code.claude.com/docs/en/memory#agentsmd) supports direct loading from version 2.1.277, or 2.1.281 for some setups such as Amazon Bedrock or sessions with telemetry disabled. By default, project files named `CLAUDE.md`, `.claude/CLAUDE.md`, or `CLAUDE.local.md` in the working directory or its parents take precedence. If you already have a root `CLAUDE.md`, add `@AGENTS.md` on its own line there to include the shared guidelines.

## How technical review works

The **worker** starts with the least expensive suitable model available. It owns the task from investigation through implementation and verification. Routine changes stay with the worker.

The **reviewer** helps resolve consequential decisions, such as a change that could break a public API or put data at risk. The worker also requests review after two distinct debugging attempts fail. It sends the evidence and a focused question, then resumes work after the review.

The [escalation policy](AGENTS.md#1-model-routing-and-escalation) allows one step up and at most two reviewer consultations per task. Installing Markdown files does not enable model switching. If the tool cannot route to another model, the worker should disclose that limitation and continue whatever work it can safely complete.

## Updating the guidelines

Edit the root `AGENTS.md` first. From this repository's root, refresh the copy distributed with the skill and check that both files match.

```sh
cp AGENTS.md skills/uranium-guidelines/references/agent-guidelines.md
cmp AGENTS.md skills/uranium-guidelines/references/agent-guidelines.md
```

Projects that installed a copy need to copy the updated file or skill folder again.
