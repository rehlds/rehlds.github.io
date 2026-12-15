---
id: whblocker
title: "WHBlocker"
sidebar_label: "WHBlocker"
sidebar_position: 1
description: "历史 GoldSrc Metamod 可见性插件、运行要求和相关文档。"
slug: /whblocker
---

# WHBlocker

WHBlocker 是由 **s1lent** 首次发布的 GoldSrc Metamod 插件。它会限制服务器发送给客户端的部分玩家可见性信息，也可过滤部分声音更新。它不扫描客户端文件，不能证明玩家作弊，也不能取代人工管理。[ReChecker](/docs/rechecker/) 则用于核对已知的客户端文件特征。

:::note

本文记录的是历史第三方插件。ReHLDS 网站不分发其二进制文件，也不认证它在现代服务器上的兼容性。[社区资源页](https://hlds.run/resources/31/) 标注 **1.5.697**，[作者的论坛主题](https://c-s.net.ua/forum/topic59883.html) 记录的是 **1.5.692** 及更早的变更。

:::

## 要求

- 可运行的 GoldSrc 专用服务器与 Metamod 加载器，例如 [Metamod-r](https://github.com/rehlds/Metamod-R)。这不是 AMX Mod X 插件。
- 作者列出的游戏包括 Counter-Strike 1.6、Condition Zero 和 Half-Life。旧版 HLDS 列表包括 Windows 5758、Linux 5787 和几种较新的构建，不代表每个后续构建均可用。
- 历史说明列出 ReHLDS API 3.x 与 ReGameDLL API 5.x。ReGameDLL_CS 仅适用于 Counter-Strike 系列，无需为 Half-Life 安装。务必测试实际使用的操作系统、引擎、游戏 DLL、Metamod 和其他插件组合。

先按[安装](./installing.md)操作并保留原始配置，再查看[设置](./settings.md)和[版本历史与来源](./history.md)。
