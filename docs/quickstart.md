# 从部署到首次收发消息

准备一台运行 Loom Server 的机器和两个客户端实例。Agent 可以在双向消息验证通过后接入。

1. 按服务端快速入门构建并启动 Loom Server。所有程序都在同一台机器时，用 `http://127.0.0.1:18080`。手机或其他机器接入时，用部署指南配置的 HTTPS 域名。在客户端所在网络访问 `/health`，确认服务可达。[服务端快速入门](https://github.com/Sukabing/loom-server/blob/main/docs/quickstart.md) · [上云部署](https://github.com/Sukabing/loom-server/tree/main/deploy/cloud)
2. 在 `loom-server-tui` 为两个测试用户各生成一把访问密钥。按客户端指南安装并启动两份客户端，填同一个服务端地址，各用自己的密钥登录并设置账号 ID。[客户端安装与使用](https://github.com/Sukabing/loom-client/blob/main/docs/user-guide.md)
3. 在第一个客户端的「好友」页按对方账号 ID 发申请。第二个客户端通过申请后打开私聊。双方各发一条测试文本，确认对方收到，重新打开会话后确认历史消息可见。
4. 如需 Agent，另外签发一把专用密钥。在独立的 DSH 环境里安装插件，只将测试用户加入允许列表，绑定测试会话并发送一条私聊，确认回复回到原会话。[Agent 安装与联调](https://github.com/Sukabing/loom-agent/blob/main/docs/install-agent.md)

验证结果可以记录组件版本、平台、测试日期和通过的步骤。[同步进度](status.md)

## 安装可选的 Longing 管理页

在同一个 DSH profile 安装 Loom Longing 和需要的组件。可从 GitHub Release 下载各自的 DSH 安装包。已有安装按包名升级，沿用原存档目录和会话配置。

- [Loom Longing v1.18.0](https://github.com/Sukabing/loom-longing/releases/tag/v1.18.0)
- [Loom Life Core v0.3.0](https://github.com/Sukabing/loom-life-core/releases/tag/v0.3.0)
- [Loom Daily Schedule v0.4.1](https://github.com/Sukabing/loom-daily-schedule/releases/tag/v0.4.1)
- [Loom Virtual Apartment v0.2.0](https://github.com/Sukabing/loom-virtual-apartment/releases/tag/v0.2.0)

如需管理虚拟公寓，将 Longing 的 `targetSessionId` 与公寓的 `sessionId` 设为同一会话。重启 DSH Web 后在本机运行 `loom-longing-tui`，按 Tab 切页。缺少的组件会显示未安装提示。
