# Skill Harvest & Integration

把同一领域的多个 Agent Skill 整合成一个总控 Skill。提炼共用流程，保留各家有价值的差异，让 Agent 能按任务选择做法。

Find and evaluate Agent Skills in a domain, combine their shared steps, and preserve useful differences as selectable approaches.

## 状态 · Status

从 v1.0.1 起，可用 GitHub CLI 一键安装。方法仍为 v1.0 稳定版，只修订实际使用中发现的问题。

Starting with v1.0.1, you can install the skill with one GitHub CLI command. The v1.0 workflow remains stable, with revisions limited to issues found in practice.

## 安装与使用 · Install and use

### GitHub CLI（推荐 · Recommended）

在目标 Git 仓库中运行以下命令，默认取最新 Release。使用其他 Agent 时，将 `codex` 换成表中对应的 `--agent` 值。

Run this command in your Git repository to install the latest release. Replace `codex` with the `--agent` value for your agent below.

```sh
gh skill install stan270/skill-harvest-integration skill-harvest-integration --agent codex --scope project
```

- `--scope project` 安装到当前 Git 仓库。 / Installs in the current Git repository.
- `--scope user` 安装到用户主目录，供多个项目使用。 / Installs in your home directory for use across projects.

### 兼容性 · Compatibility

2026-12-14 · `gh` 2.102.0 · 每项安装均用 `--from-local` 在独立 Git 项目中实测。运行时标为「未验」表示本机缺少对应的 CLI 或账号。

Each `gh` install used `--from-local` in a separate Git project. “Untested” means the required CLI or account was unavailable on this machine.

| Agent | `--agent` | 项目级落点 · Project path | `gh` 安装 · Install | 运行时触发 · Runtime trigger |
| --- | --- | --- | --- | --- |
| Claude Code | `claude-code` | `.claude/skills/skill-harvest-integration/` | 通过 / Passed | 未验 / Untested |
| Codex | `codex` | `.agents/skills/skill-harvest-integration/` | 通过 / Passed | 通过 / Passed¹ |
| Gemini CLI | `gemini-cli` | `.agents/skills/skill-harvest-integration/` | 通过 / Passed | 未验 / Untested |
| GitHub Copilot | `github-copilot` | `.agents/skills/skill-harvest-integration/` | 通过 / Passed | 未验 / Untested |
| Cursor | `cursor` | `.agents/skills/skill-harvest-integration/` | 通过 / Passed | 未验 / Untested |
| OpenCode | `opencode` | `.agents/skills/skill-harvest-integration/` | 通过 / Passed | 未验 / Untested |

¹ 提示词未点名本 Skill，Codex 0.177.1 自动选中它并读取 `SKILL.md`，完成了三个分镜 Skill 的只读对比。 / Given a prompt that didn’t name this skill, Codex 0.177.1 automatically selected it, read `SKILL.md`, and completed a read-only comparison of three storyboarding skills.

### 手动安装或直接读取 · Manual install or direct use

将整个 [`skills/skill-harvest-integration/`](skills/skill-harvest-integration/) 文件夹复制到项目的 `.claude/skills/` 或 `.agents/skills/` 下，最终路径见上表。也可以让能读文件的 Agent 直接读取 [SKILL.md](skills/skill-harvest-integration/SKILL.md) 及其引用。

Copy the entire [`skills/skill-harvest-integration/`](skills/skill-harvest-integration/) folder into your project's `.claude/skills/` or `.agents/skills/` directory to match the path above. If your agent can read files, you can also ask it to read [SKILL.md](skills/skill-harvest-integration/SKILL.md) and its references directly.

### 使用示例 · Example prompts

- 「找一些能做访谈提纲的 Skill，看看哪些适合我。」 / “Find skills for drafting interview outlines and recommend a few that fit my needs.”
- 「比较这三个分镜 Skill，提炼共同步骤，保留各自的质检方法。」 / “Compare these three storyboarding skills. Combine their shared steps and keep each one’s quality checks.”
- 「盘点我的已装 Skill，列出重复项和保留建议。」 / “Audit my installed skills, flag duplicates, and suggest which ones to keep.”

## 内容 · Contents

| 入口 | 用途 |
| --- | --- |
| [主 Skill](skills/skill-harvest-integration/SKILL.md) | 盘点、搜索、筛选、安全检查、流程对齐、方案选择和验证 |
| [搜索和筛选](skills/skill-harvest-integration/references/search-and-screen.md) | 查询扩展、合集仓扫描、可核对的筛选记录 |
| [整合模板](skills/skill-harvest-integration/references/integration-patterns.md) | 公共流程、场景方案、来源版本和改版验证 |
| [导演案例](examples/director-master/SKILL.md) | 以 8 个上游 Skill 为参考，整理出 9 步导演流程和按场景选用的方案 |
| [回归用例](examples/director-master/references/benchmark-set.md) | 导演案例的固定输入、检查项和执行状态 |

## 许可 · License

本项目可授权的新增内容使用 [MIT](LICENSE)。第三方材料保留各自的许可，见[导演案例的来源表](examples/director-master/references/routing.md)和[风格档中的署名](examples/director-master/references/style-profiles.md)。
