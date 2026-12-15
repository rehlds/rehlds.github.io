---
id: whblocker-settings
title: "WHBlocker: 设置"
sidebar_label: "设置"
sidebar_position: 3
description: "WHBlocker 配置项、诊断和兼容性说明。"
slug: /whblocker/settings
---

# 设置

在二进制文件旁编辑 addons/whblocker/config.ini，保留原始备份。下表来自 [s1lent 的 1.5.692 说明](https://c-s.net.ua/forum/topic59883.html)，不是对 1.5.697 每项设置的验证。若归档中注释不同，以实际配套配置为准。

| 配置项 | 历史范围 | 用途 |
| --- | --- | --- |
| debug | 0–3 | 调试详细程度。重现问题时可临时调高，完成后恢复。 |
| esp | 0 或 1 | 声音相关过滤。调整后验证正常的脚步声和枪声。 |
| smooth / smoothout | 1–10 / 0–10 | 控制玩家进入或离开视野时的过渡。可在转角及常见网络延迟下测试。 |
| blockent | 0 或 1 | 启用配置文件中 [Block Entities] 的实体类列表。扩展前验证对玩法关键的实体。 |
| fov | 0 或 1 | 将视角纳入检查。对比常用地图下的可见性与性能。 |
| solid | 0–20 | 可见性检测能穿过的透明物体数量上限。值越高可能带来更多开销，在有玻璃的地图上测试后再调整。 |
| hlfix | 0 或 1 | Half-Life 的 Gauss 与 Egon 特效处理，不是 Counter-Strike 设置。 |

每次只修改一个设置，重启测试服务器并记录地图及结果。报告问题时说明操作系统、引擎构建、游戏 DLL、Metamod 和 WHBlocker 版本，并附去除密钥的简短日志片段。
