# 按任务选择工具

先确认用户需要哪种产物，再使用当前环境中能完成它的工具。Markdown 表格可承载规划、分镜、锁定表和评审记录。下表的外部工具和上游技能均可按需选用。

| 任务 | 所需能力 | 缺少对应能力时的交接产物 |
|---|---|---|
| 规划、分镜、镜头设计、提示词审阅 | 按[流程详版](workflow-9-steps.md)与[分镜卡](shot-card-and-lock-table.md)起草和检查 | 直接交付相应的文本和表格 |
| 定妆、关键帧或风格样帧 | 图像生成与查看，或使用用户提供的样帧 | 逐镜说明样帧内容、参考素材和检查条件 |
| 视频生成或编辑 | 用户选定且当前可调用的工具，支持所需端点与素材格式 | 分段提示词、素材绑定、时序，以及生成后的检查项 |
| 代码视频 | 项目使用的渲染器，例如 Remotion 或浏览器 | 时间线、镜头卡及渲染和验收说明 |
| 成片审查 | 媒体播放、原尺寸抽帧或元数据读取，按[终检清单](qc-checklist.md)使用 | 记录可从素材或计划确认的事项，其他标为未验证 |
| 剪辑与技术交付 | 剪辑器或转码工具，支持用户要求的画幅、帧率和输出格式 | 带时间码的剪辑表、音频方案与导出参数 |
| 图文笔记 | P8 的选题、风格和版式规划，按需使用图像、排版工具 | 给出视觉母版说明、逐页内容和发布文案 |

需要目标模型语法时，按可用资料核查引用格式、时长、输入类型和输出限制。没有模型资料时交付通用提示词并标注尚待核实的参数。

## 来源钉版（2026-12-02 读取时各仓 HEAD，复查更新先比此表，没变的仓不重读）

| 来源仓 | 提交 | 提交日期 | 上游许可 |
|---|---|---|---|
| [wuwangzhang1216/DirectorSKILL](https://github.com/wuwangzhang1216/DirectorSKILL/tree/c65ae0d144) | c65ae0d144 | 2026-08-31 | MIT |
| [smixs/visual-skills](https://github.com/smixs/visual-skills/tree/61a60d317f) | 61a60d317f | 2026-11-06 | CC BY 4.0 |
| [memoryoffish/film-director-skill-plugin](https://github.com/memoryoffish/film-director-skill-plugin/tree/9b03472402) | 9b03472402 | 2026-11-24 | Apache-2.0 |
| [win4r/video-director](https://github.com/win4r/video-director/tree/4ea7a14f5e) | 4ea7a14f5e | 2026-12-01 | MIT |
| [Vincentwei1021/video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft/tree/28c4648da7) | 28c4648da7 | 2026-11-29 | Apache-2.0 |
| [liyue-aigc/seedance-2-5-video-director](https://github.com/liyue-aigc/seedance-2-5-video-director/tree/ad0e68ba6c) | ad0e68ba6c | 2026-08-26 | MIT |
| [AustinZ21/cinematic-skills](https://github.com/AustinZ21/cinematic-skills/tree/0e5b3fe575) | 0e5b3fe575 | 2026-11-13 | MIT |
| [ziguishian/xhs-visual-director-skill](https://github.com/ziguishian/xhs-visual-director-skill/tree/5c730c688f) | 5c730c688f | 2026-07-03 | MIT |
