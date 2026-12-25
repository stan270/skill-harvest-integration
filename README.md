# Skill Harvest & Integration

[![Dario HP and phase](https://stan270.github.io/mitnc-world-3d/art/badge.svg)](https://stan270.github.io/mitnc-world-3d/)

[简体中文](README.zh-CN.md) · If the versions differ, the English README takes precedence.

Find and evaluate Agent Skills in a domain, combine their shared steps into one master skill, and preserve useful differences so the agent can choose an approach for each task.

## Status

Starting with v1.0.1, you can install the skill with one GitHub CLI command. The v1.0 workflow remains stable, with revisions limited to issues found in practice.

## Install and use

### GitHub CLI (Recommended)

Run this command in your Git repository to install the latest release. Replace `codex` with the `--agent` value for your agent below.

```sh
gh skill install stan270/skill-harvest-integration skill-harvest-integration --agent codex --scope project
```

- `--scope project` Installs in the current Git repository.
- `--scope user` Installs in your home directory for use across projects.

### Compatibility

2026-12-14 · `gh` 2.102.0 · Each `gh` install used `--from-local` in a separate Git project. “Untested” means the required CLI or account was unavailable on this machine.

| Agent | `--agent` | Project path | `gh` install | Runtime trigger |
| --- | --- | --- | --- | --- |
| Claude Code | `claude-code` | `.claude/skills/skill-harvest-integration/` | Passed | Untested |
| Codex | `codex` | `.agents/skills/skill-harvest-integration/` | Passed | Passed¹ |
| Gemini CLI | `gemini-cli` | `.agents/skills/skill-harvest-integration/` | Passed | Untested |
| GitHub Copilot | `github-copilot` | `.agents/skills/skill-harvest-integration/` | Passed | Untested |
| Cursor | `cursor` | `.agents/skills/skill-harvest-integration/` | Passed | Untested |
| OpenCode | `opencode` | `.agents/skills/skill-harvest-integration/` | Passed | Untested |

¹ Given a prompt that didn’t name this skill, Codex 0.177.1 automatically selected it, read `SKILL.md`, and completed a read-only comparison of three storyboarding skills.

### Manual install or direct use

Copy the entire [`skills/skill-harvest-integration/`](skills/skill-harvest-integration/) folder into your project's `.claude/skills/` or `.agents/skills/` directory to match the path above. If your agent can read files, you can also ask it to read [SKILL.md](skills/skill-harvest-integration/SKILL.md) and its references directly.

### Example prompts

- “Find skills for drafting interview outlines and recommend a few that fit my needs.”
- “Compare these three storyboarding skills. Combine their shared steps and keep each one’s quality checks.”
- “Audit my installed skills, flag duplicates, and suggest which ones to keep.”

## Contents

| Entry | Purpose |
| --- | --- |
| [Main skill](skills/skill-harvest-integration/SKILL.md) | Inventory, search, screening, safety checks, workflow alignment, approach selection and verification |
| [Search and screening](skills/skill-harvest-integration/references/search-and-screen.md) | Query expansion, collection repository scans and auditable screening records |
| [Integration templates](skills/skill-harvest-integration/references/integration-patterns.md) | Shared workflow, scenario-specific approaches, source versions and verification after revisions |
| [Directing example](examples/director-master/SKILL.md) | A 9-step directing workflow and scenario-specific approaches drawn from 8 upstream skills |
| [Regression cases](examples/director-master/references/benchmark-set.md) | Fixed inputs, checks and execution status for the directing example |

## License

New contributions that this project can license are covered by the [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE), which grants MIT-style terms to everyone except Anthropic and Claude (excluded parties under Section 2). Third-party materials retain their respective licenses. See the [source table in the directing example](examples/director-master/references/routing.md) and the [style profile credits](examples/director-master/references/style-profiles.md).
