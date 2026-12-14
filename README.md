# Skill Harvest & Integration

把同一领域的多个 Agent Skill 整合成一个总控 Skill。提炼共用流程，保留各家有价值的差异，让 Agent 能按任务选择做法。

Find and evaluate Agent Skills in a domain, combine their shared steps, and preserve useful differences as selectable approaches.

## 状态 · Status

v1.0 为稳定版，方法已闭环，后续只在实际使用中发现问题时修订，不按日程添加功能。

v1.0 is stable and the workflow is complete, with future revisions limited to issues found in practice and no scheduled feature additions.

## 安装与使用 · Install and use

将根目录的 `SKILL.md`、`references/` 和 `LICENSE` 放到 Agent 的 Skill 目录下，子目录命名为 `skill-harvest-integration`。按该环境的方式启用或调用。也可以直接让支持读取文件的 Agent 读取 [SKILL.md](SKILL.md) 及其引用。导演案例可单独阅读和使用。

Place `SKILL.md`, `references/`, and `LICENSE` in a directory named `skill-harvest-integration` under your agent's skills location. You can also ask a file-capable agent to read [SKILL.md](SKILL.md). Local evaluation and integration work with files you provide. Live discovery and runtime checks use the tools available in your environment.

- 「找一些能做访谈提纲的 Skill，看看哪些适合我。」
- 「比较这三个分镜 Skill，提炼共同步骤，保留各自的质检方法。」
- 「盘点我的已装 Skill，列出重复项和保留建议。」

## 内容 · Contents

| 入口 | 用途 |
| --- | --- |
| [主 Skill](SKILL.md) | 盘点、搜索、筛选、安全检查、流程对齐、方案选择和验证 |
| [搜索和筛选](references/search-and-screen.md) | 查询扩展、合集仓扫描、可核对的筛选记录 |
| [整合模板](references/integration-patterns.md) | 公共流程、场景方案、来源版本和改版验证 |
| [导演案例](examples/director-master/SKILL.md) | 以 8 个上游 Skill 为参考，整理出 9 步导演流程和按场景选用的方案 |
| [回归用例](examples/director-master/references/benchmark-set.md) | 导演案例的固定输入、检查项和执行状态 |

## 许可 · License

本项目可授权的新增内容使用 [MIT](LICENSE)。第三方材料保留各自的许可，见[导演案例的来源表](examples/director-master/references/routing.md)和[风格档中的署名](examples/director-master/references/style-profiles.md)。
