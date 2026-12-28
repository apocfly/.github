# Apocfly · 天启模拟飞行联飞平台

[官方网站](https://www.apocfly.com) · [飞友 QQ 群](https://qm.qq.com/q/7DXHjSWJMs) · [Discord](https://discord.gg/rrTNX2ReRx) · [哔哩哔哩](https://space.bilibili.com/693205600)

**Apocalypse Flyleague（Apocfly）** 由一群模拟飞行爱好者共同建设和维护。我们运营天启模拟飞行联飞平台，也为飞行员和管制员开发联飞软件。

## 从这里开始

- **参加联飞** · 前往[官网](https://www.apocfly.com)了解平台，或加入[飞友 QQ 群](https://qm.qq.com/q/7DXHjSWJMs)和大家交流。
- **查阅资料** · 在 [apoc-document](https://github.com/apocfly/apoc-document) 中查看软件教程、机组和管制员的标准操作程序（SOP）及培训资料。
- **和好友搭建联飞环境** · [LiteFsd](https://github.com/apocfly/LiteFsd) 是用 Go 编写的轻量级 FSD 服务端，适合小规模联飞。它仅提供基础联飞功能，团队不提供技术支持，也不承诺持续更新。

## 开发者工具

如果你想在自己的软件中实现管制员与飞行员之间的数据链通信（CPDLC），可以从 Python 库入手，也可以参考图形客户端的实现。

| 项目 | 用途 |
| --- | --- |
| [python-cpdlc](https://github.com/apocfly/python-cpdlc) | 在 Python 项目中接入 CPDLC 通信 |
| [SimpleCPDLC](https://github.com/apocfly/SimpleCPDLC) | 基于 PySide6 的 CPDLC 图形客户端 |
| [async-event-bus](https://github.com/apocfly/async-event-bus) | 在 Python 应用中分发和处理异步事件 |
| [qbotsdk](https://github.com/apocfly/qbotsdk) | 面向 QQ 机器人开放平台的 Python 异步 SDK |

## 我们正在探索什么

基于现有 FSD 服务端和语音系统的运行经验，我们正在探索下一代联飞与语音通信协议的设计。我们尤其关心三个实际问题。

- **状态同步** · 当大量飞机集中进近时，怎样让飞行员及时看到附近飞机的动作，同时减少无关的数据传输？
- **语音通信** · 当网络出现延迟或丢包时，怎样尽可能让飞行员听清一条完整的管制指令？
- **软件互通** · 怎样让不同团队开发的飞行客户端、管制软件和服务端协同工作，让飞友能继续使用熟悉的工具？

这些方向仍处于研究和规划阶段。欢迎在 [Discussions](https://github.com/orgs/apocfly/discussions) 分享你在联飞中遇到的问题，或介绍你正在开发的工具。

## 开放范围与许可

Apocfly 最初开放了全部源代码，希望更多飞友能搭建自己的联飞环境。后来，我们多次发现有人删除版权声明，或将项目重新打包后以原创名义发布。为保护贡献者的权益，我们自 **2026 年 6 月 28 日** 起调整了发布策略。

完整平台的核心引擎及后续版本、内部运维与自动化工具、语音桥接和 Web 管理面板由团队内部维护，暂不对外提供源代码、下载或授权。

我们继续公开部分软件和文档。LiteFsd 采用 AGPL-3.0。对于标明采用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans) 的文档，请保留署名、仅作非商业使用，并以相同许可分享改编成果。其他项目及历史版本请以对应版本随附的许可声明为准。

## 维护团队

[@half-nothing](https://github.com/half-nothing) · [@Hank Cai](https://github.com/YuS1ck) · [@JiangQi'an](https://github.com/JiangQianCSC)

特别感谢曾参与项目维护的 [@Master_Gui](https://github.com/supermastergui) 和 [@XiaoZhang-store](https://github.com/XiaoZhang-store)（排名不分先后）。也感谢每一位参与测试、编写教程、反馈问题和组织联飞的朋友。

联系我们 · [support@apocfly.com](mailto:support@apocfly.com)

---

**保持热爱，奔赴山海！** 🛫

© 2025–至今 Apocfly

