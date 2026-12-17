# Skill Harvest & Integration

[English](README.md) · 如两版有差异，以英文版为准。

查找、评估同一领域的多个 Agent Skill，并将它们整合成一个总控 Skill。提炼共用流程，保留各家有价值的差异，让 Agent 能按任务选择做法。

## 状态

从 v1.0.1 起，可用 GitHub CLI 一键安装。方法仍为 v1.0 稳定版，只修订实际使用中发现的问题。

## 安装与使用

### GitHub CLI（推荐）

在目标 Git 仓库中运行以下命令，默认取最新 Release。使用其他 Agent 时，将 `codex` 换成表中对应的 `--agent` 值。

```sh
gh skill install stan270/skill-harvest-integration skill-harvest-integration --agent codex --scope project
```

- `--scope project` 安装到当前 Git 仓库。
- `--scope user` 安装到用户主目录，供多个项目使用。

### 兼容性

2026-12-14 · `gh` 2.102.0 · 每项安装均用 `--from-local` 在独立 Git 项目中实测。运行时标为「未验」表示本机缺少对应的 CLI 或账号。

| Agent | `--agent` | 项目级落点 | `gh` 安装 | 运行时触发 |
| --- | --- | --- | --- | --- |
| Claude Code | `claude-code` | `.claude/skills/skill-harvest-integration/` | 通过 | 未验 |
| Codex | `codex` | `.agents/skills/skill-harvest-integration/` | 通过 | 通过¹ |
| Gemini CLI | `gemini-cli` | `.agents/skills/skill-harvest-integration/` | 通过 | 未验 |
| GitHub Copilot | `github-copilot` | `.agents/skills/skill-harvest-integration/` | 通过 | 未验 |
| Cursor | `cursor` | `.agents/skills/skill-harvest-integration/` | 通过 | 未验 |
| OpenCode | `opencode` | `.agents/skills/skill-harvest-integration/` | 通过 | 未验 |

¹ 提示词未点名本 Skill，Codex 0.177.1 自动选中它并读取 `SKILL.md`，完成了三个分镜 Skill 的只读对比。

### 手动安装或直接读取

将整个 [`skills/skill-harvest-integration/`](skills/skill-harvest-integration/) 文件夹复制到项目的 `.claude/skills/` 或 `.agents/skills/` 下，最终路径见上表。也可以让能读文件的 Agent 直接读取 [SKILL.md](skills/skill-harvest-integration/SKILL.md) 及其引用。

### 使用示例

- 「找一些能做访谈提纲的 Skill，看看哪些适合我。」
- 「比较这三个分镜 Skill，提炼共同步骤，保留各自的质检方法。」
- 「盘点我的已装 Skill，列出重复项和保留建议。」

## 内容

| 入口 | 用途 |
| --- | --- |
| [主 Skill](skills/skill-harvest-integration/SKILL.md) | 盘点、搜索、筛选、安全检查、流程对齐、方案选择和验证 |
| [搜索和筛选](skills/skill-harvest-integration/references/search-and-screen.md) | 查询扩展、合集仓扫描、可核对的筛选记录 |
| [整合模板](skills/skill-harvest-integration/references/integration-patterns.md) | 公共流程、场景方案、来源版本和改版验证 |
| [导演案例](examples/director-master/SKILL.md) | 以 8 个上游 Skill 为参考，整理出 9 步导演流程和按场景选用的方案 |
| [回归用例](examples/director-master/references/benchmark-set.md) | 导演案例的固定输入、检查项和执行状态 |

## 许可

本项目可授权的新增内容使用 [MIT](LICENSE)。第三方材料保留各自的许可，见[导演案例的来源表](examples/director-master/references/routing.md)和[风格档中的署名](examples/director-master/references/style-profiles.md)。
