# 雾钟镇：狼人杀智能体项目

一名真人与十一名 DeepSeek AI，在 Phaser 钟楼广场完成十二人文字对局。当前可玩世界为雾钟镇；Wiki 提供导航，正式需求、规则与验收证据以仓库文档及对应 Issue / PR 为准。

## 当前状态（2026-10-25）

| 项目 | 状态与入口 |
| --- | --- |
| 最新公开版本 | [v0.5.0 雾钟镇](https://github.com/nhh37740-glitch/langrensha-agent/releases/tag/v0.5.0) |
| 主线新增交付 | 轻量中文语义 RAG 已合入并验收，文档归档 v0.6.0；尚未打 tag 或创建 Release。见 [RAG 说明](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/开发/RAG语义检索说明.md)与 [版本说明](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/版本/v0.6.0/版本说明.md) |
| 本轮部署验收 | [#14](https://github.com/nhh37740-glitch/langrensha-agent/issues/14) 已按用户调整为 Codex 本地部署验收并完成；RAG 实际容器、浏览器及权限复测见 [#45](https://github.com/nhh37740-glitch/langrensha-agent/pull/45)。用户服务器生产部署尚未执行 |
| 下一大版本 | **群星渡海**（拟 v0.7.0），DSH leader 与三名原生队员已分工并行推进调研和必要实现；尚未交付或发布。最新团队任务见 [#52](https://github.com/nhh37740-glitch/langrensha-agent/issues/52)，仓库规则同步中。见 [版本路线](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/版本/v0.7.0/版本说明.md) |
| 开发自动化余项 | [#36](https://github.com/nhh37740-glitch/langrensha-agent/issues/36)：DSH 开发与 PR 链路已验证，Codex 原生定时任务尚未创建；GitHub Actions 调度保持停用 |

## 从哪里开始

- **使用与部署**：[README 快速启动](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/README.md)、[完整运行与安装包](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/开发/完整可玩版运行与部署.md)、[HTTPS 与备份恢复](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/开发/HTTPS部署与备份恢复.md)。
- **任务进度**：[GitHub Project 看板](https://github.com/users/nhh37740-glitch/projects/2)（同步进度见 [#50](https://github.com/nhh37740-glitch/langrensha-agent/issues/50)，当前写权限受限时以 Issue 为准）、[开放 Issue](https://github.com/nhh37740-glitch/langrensha-agent/issues)、[GitHub Actions](https://github.com/nhh37740-glitch/langrensha-agent/actions)。受阻事项以 Issue 标签与讨论为准，已关闭不等同于已发布。
- **项目与规则**：[项目说明](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/项目说明.md)、[开发流程与协作规范](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/规范/开发流程与协作规范.md)、[需求基线](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/需求/需求分析.md)、[完整实施规格](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/详细设计/首个可玩版本/完整可玩版实施规格.md)。
- **看懂源码**：[新手源码讲解](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/版本/v0.5.1/新手源码讲解.md)、[RAG 检索流程与图源](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/版本/v0.6.0/版本说明.md)、[代码架构管理方案](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/架构/代码架构管理方案.md)。
- **开发分工与运行事实**：[DSH 无人值守开发与调度现状](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/开发/DeepSeek无人值守开发与验收.md)。DSH 负责开发及修正，监督者负责核查、验收与推进；工作规则统一引用正式规范。

## 最近完成与排队

- 已完成：[#38 Issue 正文长度文档规则](https://github.com/nhh37740-glitch/langrensha-agent/issues/38)、[#43 轻量语义检索](https://github.com/nhh37740-glitch/langrensha-agent/issues/43)、[#44 诗意版本命名](https://github.com/nhh37740-glitch/langrensha-agent/issues/44)、[#46 验收与审查节奏](https://github.com/nhh37740-glitch/langrensha-agent/issues/46)。规则内容以正式规范为准。
- 团队推进：[#39 海伯利安](https://github.com/nhh37740-glitch/langrensha-agent/issues/39)、[#40 三体](https://github.com/nhh37740-glitch/langrensha-agent/issues/40)、[#41 原创「潮汐档案馆」](https://github.com/nhh37740-glitch/langrensha-agent/issues/41)。按用户最新要求由三名队员独立工作区、独立 Issue/PR 并行处理；leader 协调，审查通过后合并，监督者做大版本验收。研究使用可核验公开或授权材料，未取用授权未明的小说全文。

## 历史交付资料

- [完整功能 PR #13](https://github.com/nhh37740-glitch/langrensha-agent/pull/13)、[暗牌呈现补丁 PR #16](https://github.com/nhh37740-glitch/langrensha-agent/pull/16)、[HTTPS 与备份恢复 PR #18](https://github.com/nhh37740-glitch/langrensha-agent/pull/18)。
- [完整可玩版验收记录](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/验收/完整可玩版验收.md)、[HTTPS 与恢复验收记录](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/验收/HTTPS部署与恢复验收.md)。历史真实对局与本轮本地验收分别留证，不混用范围。
- [v0.1.0 内核演练](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/版本/v0.1.0/版本说明.md)、[v0.2.0 DeepSeek 演练](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/版本/v0.2.0/版本说明.md)。
