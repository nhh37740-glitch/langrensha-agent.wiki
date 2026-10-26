# 四世界狼人杀智能体

一名真人与十一名 DeepSeek AI，完成十二人文字对局。当前主线支持雾钟镇、海伯利安、三体、潮汐档案馆；Wiki 提供导航，正式依据以仓库文档和 Issue / PR 为准。

## 当前状态（2026-10-26，北京时间）

| 项目 | 状态与入口 |
| --- | --- |
| 最新公开版本 | [v0.5.0 雾钟镇](https://github.com/nhh37740-glitch/langrensha-agent/releases/tag/v0.5.0) |
| 群星渡海（拟 v0.7.0） | 四世界、Web 选择、默认调试观察和完整主题美术已合入主线；尚未打 tag / Release。见[版本说明](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/版本/v0.7.0/版本说明.md) |
| 完整美术包 | 每世界 1 封面、昼夜 2 场景、12 人物、16 图标、5 组共 30 帧动效。见[素材与接入说明](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/版本/v0.7.0/四世界美术包.md)、[PR #69](https://github.com/nhh37740-glitch/langrensha-agent/pull/69) |
| 本地部署验收 | 最新主线 `2468ee9` 已按正式Dockerfile部署，四世界×治疗/伤害共8项真实前后端技能操作、资源消耗、刷新与手机宽度检查通过；NPC由合法规则动作推进，未调用付费模型。三体技能图标视觉遗漏已提 [#83](https://github.com/nhh37740-glitch/langrensha-agent/issues/83)，不视为视觉全通过。用户服务器生产部署尚未执行 |
| 轻量语义 RAG | 已合入并验收，文档归档 v0.6.0、尚未发布。见[RAG 说明](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/开发/RAG语义检索说明.md) |

## 使用与了解项目

- [README 快速启动](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/README.md)、[完整运行与部署](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/开发/完整可玩版运行与部署.md)、[HTTPS 与备份恢复](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/开发/HTTPS部署与备份恢复.md)。
- [项目说明](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/项目说明.md)、[开发流程与协作规范](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/规范/开发流程与协作规范.md)、[完整实施规格](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/详细设计/首个可玩版本/完整可玩版实施规格.md)。
- [新手源码讲解](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/版本/v0.5.1/新手源码讲解.md)、[世界书与主题设计](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/版本/v0.7.0/世界书选择与主题.html)、[调试观察流程](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/版本/v0.7.0/调试观察.html)。

## 最近交付与待办

- 三本新世界书已完成：[#39 海伯利安](https://github.com/nhh37740-glitch/langrensha-agent/issues/39)、[#40 三体](https://github.com/nhh37740-glitch/langrensha-agent/issues/40)、[#41 潮汐档案馆](https://github.com/nhh37740-glitch/langrensha-agent/issues/41)；用户提供资料的调研交付见 [PR #62](https://github.com/nhh37740-glitch/langrensha-agent/pull/62)。
- [PR #65 世界选择与主题](https://github.com/nhh37740-glitch/langrensha-agent/pull/65)、[PR #66 默认调试观察](https://github.com/nhh37740-glitch/langrensha-agent/pull/66)、[PR #69 完整素材](https://github.com/nhh37740-glitch/langrensha-agent/pull/69)、[PR #70 叙事标签修复](https://github.com/nhh37740-glitch/langrensha-agent/pull/70)均已合并；相应 CI 与 Codex 审查已完成。
- [#71 模型调用诊断](https://github.com/nhh37740-glitch/langrensha-agent/issues/71)：[PR #77](https://github.com/nhh37740-glitch/langrensha-agent/pull/77)已合并，5项CI及Codex审查通过；监督者独立验证四世界异常分类、脱敏、降级与隔离通过。历史4次异常类别已无法回溯，仍保持未知。
- [#72世界书正文](https://github.com/nhh37740-glitch/langrensha-agent/issues/72)：[PR #80](https://github.com/nhh37740-glitch/langrensha-agent/pull/80)已合入，可直接查看[作者版四世界正文（含角色秘密）](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/世界书/四世界正文.md)与[正文—检索出处链路](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/世界书/正文与检索链路.md)。监督者真实本地语义检索、原文一致、跨世界与角色隔离专项通过。
- [#73 单人模式](https://github.com/nhh37740-glitch/langrensha-agent/issues/73)：[PR #75](https://github.com/nhh37740-glitch/langrensha-agent/pull/75)已合并，DSH默认启动配置禁用spawn/fork。DSH在PR #82更新后因新一次DeepSeek HTTP402退出；用户现明确授权一个Codex subagent接替，单人顺序完成#78→#83，不启动DSH团队。
- [#74 技能主题](https://github.com/nhh37740-glitch/langrensha-agent/issues/74)：[PR #81](https://github.com/nhh37740-glitch/langrensha-agent/pull/81)已合并，技能功能部署抽测通过；三体四技能图标仍需由独立[#83](https://github.com/nhh37740-glitch/langrensha-agent/issues/83)修正，透明新图集已交接。
- [#78 人物场景演出](https://github.com/nhh37740-glitch/langrensha-agent/issues/78)：[PR #82](https://github.com/nhh37740-glitch/langrensha-agent/pull/82)保持草稿；873b775五项CI通过，但真实姿态/表情及前排标签裁切尚待修复和验收。48个人物插画与144个三状态表情源图已生成；全身图的分帧仍有邻人碎片，接替代理正在整理，尚未作为游戏成品验收。
- [#76 代码配乐](https://github.com/nhh37740-glitch/langrensha-agent/issues/76)：既定清单为41首配乐及12条转场。用户最新授权由Codex用代码编曲、本地离线合成，替代Gemini；正在制作与核验，尚未接入游戏播放。Gemini网页自动化已取消，不恢复。
- [#50 Project 同步](https://github.com/nhh37740-glitch/langrensha-agent/issues/50)：本轮写入仍返回 `Resource not accessible by integration`，看板尚未同步，以 [Issue](https://github.com/nhh37740-glitch/langrensha-agent/issues) 状态为准。
- [#36 定时巡检核验](https://github.com/nhh37740-glitch/langrensha-agent/issues/36)：Codex目标已自动续跑并完成本轮巡检；固定每小时计划与跨休眠持续性仍待核验，GitHub Actions调度保持停用。

DSH 负责按 Issue 开发、提 PR 与修正；监督者负责测试、验收、提单、规则维护及推进。已合并、已关闭与已发布分别记录。[Project 看板](https://github.com/users/nhh37740-glitch/projects/2) · [Actions](https://github.com/nhh37740-glitch/langrensha-agent/actions) · [自动化现状](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/开发/DeepSeek无人值守开发与验收.md)。
