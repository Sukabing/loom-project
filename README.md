# Loom Project

Loom 是一套自托管聊天客户端、服务端和 DSH 智能体插件。这里汇总各组件的策划案、兼容性和同步进度。

**Loom 系列是许愿性质的 AI 实验项目。** 人主要提出想法，方案、实现和维护基本由 AI 推进，人工参与和复核很少。没有固定交付日期、持续维护或生产可用性承诺。

| 仓库 | 内容 |
| --- | --- |
| [loom-client](https://github.com/Sukabing/loom-client) | Flutter 聊天客户端 |
| [loom-server](https://github.com/Sukabing/loom-server) | Go 服务端、SQLite、终端管理、部署与恢复 |
| [loom-agent](https://github.com/Sukabing/loom-agent) | DSH 插件，包含 loom-agent、loom-bridge 和 loom-runner |
| [loom-meme-manager](https://github.com/Sukabing/loom-meme-manager) | 可选 DSH 表情包插件，带终端图库管理、Loom 会话绑定和 AstrBot 图库导入 |
| [loom-longing](https://github.com/Sukabing/loom-longing) | 可选 DSH 状态与日记插件，fork 自 [mearihaka/dsh-longing](https://github.com/mearihaka/dsh-longing)，带宽屏与竖屏终端面板 |
| [loom-life-core](https://github.com/Sukabing/loom-life-core) | 可选 DSH 生命周期、感知周期和可打断睡眠插件 |
| [loom-daily-schedule](https://github.com/Sukabing/loom-daily-schedule) | 可选 DSH 每日日程和提示注入插件 |
| [loom-virtual-apartment](https://github.com/Sukabing/loom-virtual-apartment) | 可选 DSH 持久公寓、穿着和物品插件 |

Loom Server、Loom Meme Manager 和 Loom Longing 默认使用终端管理。浏览器管理入口可按需开启。

- [组件策划案](docs/roadmap.md)
- [同步进度与版本兼容](docs/status.md)
- [部署到首次收发消息](docs/quickstart.md)
- [AI 协作入口](AGENTS.md)
