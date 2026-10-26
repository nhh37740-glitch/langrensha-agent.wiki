# 四世界狼人杀智能体

一名真人与十一名 DeepSeek AI，完成十二人文字对局。当前主线支持雾钟镇、海伯利安、三体、潮汐档案馆；Wiki 提供导航，正式依据以仓库文档和 Issue / PR 为准。

## 当前状态（2026-10-26，北京时间）

| 项目 | 状态与入口 |
| --- | --- |
| 最新公开版本 | [v0.5.0 雾钟镇](https://github.com/nhh37740-glitch/langrensha-agent/releases/tag/v0.5.0) |
| 群星渡海（拟 v0.7.0） | 四世界、Web 选择、默认调试观察和完整主题美术已合入主线；尚未打 tag / Release。见[版本说明](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/版本/v0.7.0/版本说明.md) |
| 完整美术包 | 每世界 1 封面、昼夜 2 场景、12 人物、16 图标、5 组共 30 帧动效。见[素材与接入说明](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/版本/v0.7.0/四世界美术包.md)、[PR #69](https://github.com/nhh37740-glitch/langrensha-agent/pull/69) |
| 本地部署验收 | 主线 `7f68095` 与实测镜像代码一致，四世界、手机、刷新、真实昼夜切换和叙事标签复测通过。证据见 [#67](https://github.com/nhh37740-glitch/langrensha-agent/issues/67)、[#68](https://github.com/nhh37740-glitch/langrensha-agent/issues/68)。用户服务器生产部署尚未执行 |
| 轻量语义 RAG | 已合入并验收，文档归档 v0.6.0、尚未发布。见[RAG 说明](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/开发/RAG语义检索说明.md) |

## 使用与了解项目

- [README 快速启动](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/README.md)、[完整运行与部署](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/开发/完整可玩版运行与部署.md)、[HTTPS 与备份恢复](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/开发/HTTPS部署与备份恢复.md)。
- [项目说明](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/项目说明.md)、[开发流程与协作规范](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/规范/开发流程与协作规范.md)、[完整实施规格](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/详细设计/首个可玩版本/完整可玩版实施规格.md)。
- [新手源码讲解](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/版本/v0.5.1/新手源码讲解.md)、[世界书与主题设计](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/版本/v0.7.0/世界书选择与主题.html)、[调试观察流程](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/版本/v0.7.0/调试观察.html)。

## 最近交付与待办

- 三本新世界书已完成：[#39 海伯利安](https://github.com/nhh37740-glitch/langrensha-agent/issues/39)、[#40 三体](https://github.com/nhh37740-glitch/langrensha-agent/issues/40)、[#41 潮汐档案馆](https://github.com/nhh37740-glitch/langrensha-agent/issues/41)；用户提供资料的调研交付见 [PR #62](https://github.com/nhh37740-glitch/langrensha-agent/pull/62)。
- [PR #65 世界选择与主题](https://github.com/nhh37740-glitch/langrensha-agent/pull/65)、[PR #66 默认调试观察](https://github.com/nhh37740-glitch/langrensha-agent/pull/66)、[PR #69 完整素材](https://github.com/nhh37740-glitch/langrensha-agent/pull/69)、[PR #70 叙事标签修复](https://github.com/nhh37740-glitch/langrensha-agent/pull/70)均已合并；相应 CI 与 Codex 审查已完成。
- [#71 模型调用异常](https://github.com/nhh37740-glitch/langrensha-agent/issues/71)：真实三体对局第4天结束，结局/刷新/调试开关/新局隔离通过；110个AI窗口中4次调用异常自动弃权待排查。DSH已创建goal，但当前DeepSeek返回402且余额接口is_available=false，任务受阻、进程已退出。
- [#50 Project 同步](https://github.com/nhh37740-glitch/langrensha-agent/issues/50)：本轮写入仍返回 `Resource not accessible by integration`，看板尚未同步，以 [Issue](https://github.com/nhh37740-glitch/langrensha-agent/issues) 状态为准。
- [#36 原生定时验收](https://github.com/nhh37740-glitch/langrensha-agent/issues/36)：当前会话仍无 Codex Automations 创建接口，任务未创建；GitHub Actions 调度保持停用。

DSH 负责按 Issue 开发、提 PR 与修正；监督者负责测试、验收、提单、规则维护及推进。已合并、已关闭与已发布分别记录。[Project 看板](https://github.com/users/nhh37740-glitch/projects/2) · [Actions](https://github.com/nhh37740-glitch/langrensha-agent/actions) · [自动化现状](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/开发/DeepSeek无人值守开发与验收.md)。
