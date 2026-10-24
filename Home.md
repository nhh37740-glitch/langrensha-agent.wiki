# 雾钟镇：狼人杀智能体项目

首个完整可玩版 v0.3.1 已交付应用与部署包：一名真人、十一位 DeepSeek 旅人，完整十二人预女猎白规则、全部身份技能、警长与平票、死亡触发、自爆和胜负，连接 Phaser 场景/人物/可见能力动画。真人与 AI 先按权限检索，再使用工具或获得有来源的札记建议。

## 直接使用

- [v0.3.1 下载与发布说明](https://github.com/nhh37740-glitch/langrensha-agent/releases/tag/v0.3.1)
- [完整运行、wheel 与容器部署](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/开发/完整可玩版运行与部署.md)
- [完整验收及桌面/手机/结局截图](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/验收/完整可玩版验收.md)
- [v0.3.1 版本与交互架构图](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/版本/v0.3.1/版本说明.md)

- [主线完整安装包与网页验收附件](https://github.com/nhh37740-glitch/langrensha-agent/actions/runs/40051480922/artifacts/12543642006)（登录 GitHub 后下载）

## 正式依据

- [项目说明](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/项目说明.md)
- [需求基线](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/需求/需求分析.md)
- [完整实施规格与规则裁定](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/详细设计/首个可玩版本/完整可玩版实施规格.md)
- [开发流程与协作规范](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/规范/开发流程与协作规范.md)

## 交付与后续

- [完整功能 PR #13](https://github.com/nhh37740-glitch/langrensha-agent/pull/13)：已合并；126 项 Python、3 项实际浏览器交互、完整发行包独立启动、容器和 Archify 图检查通过，GitHub Codex 复审完成。两次真实 DeepSeek 完整局及札记另有验收记录。
- [中文 Project 看板](https://github.com/users/nhh37740-glitch/projects/2)：首版功能 Issue #1～#6 已全部 Done；早期内核与 DeepSeek 接入也已 Done。
- [暗牌呈现补丁 PR #16](https://github.com/nhh37740-glitch/langrensha-agent/pull/16)：补充专属提示与放弃记录隔离，实际亮牌仍公开；已通过审查合并。
- [用户服务器部署 #14](https://github.com/nhh37740-glitch/langrensha-agent/issues/14)：尚缺 SSH 连接、部署账号及 HTTPS 域名；应用可运行、发行包可安装不等于已在用户服务器上线。
- [GitHub Actions](https://github.com/nhh37740-glitch/langrensha-agent/actions)

## 历史版本

- [v0.1.0 最小内核](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/版本/v0.1.0/版本说明.md)
- [v0.2.0 DeepSeek 演练](https://github.com/nhh37740-glitch/langrensha-agent/blob/main/文档/版本/v0.2.0/版本说明.md)

Wiki 只作导航；正式决定、裁定与验收边界以仓库文档及关联 PR 为准。历史内核演练保留兼容，完整游戏入口为 langrensha-web。当前只有雾钟镇一个世界，增加其他世界时再验收视觉切换。
