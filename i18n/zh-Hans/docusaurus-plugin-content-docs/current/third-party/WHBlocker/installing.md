---
id: whblocker-install
title: "WHBlocker: 安装"
sidebar_label: "安装"
sidebar_position: 2
description: "在隔离测试服务器上安装和验证 WHBlocker。"
slug: /whblocker/install
---

# 安装

## 1. 选择归档

[HLDS.run 社区资源页](https://hlds.run/resources/31/)列出 1.5.697。配置与二进制文件应来自同一套归档。先阅读[版本历史与来源](./history.md)，然后在独立测试服务器上试用，不要直接安装到生产服务器。

## 2. 注册到 Metamod

在游戏模组目录（如 cstrike 或 valve）的 addons/whblocker/ 内并排放置 config.ini 和所用平台的二进制文件。

| 平台 | addons/whblocker/ 内的文件 |
| --- | --- |
| Linux x86 | whblocker_mm_i386.so |
| Windows x86 | whblocker.dll |

备份 addons/metamod/plugins.ini，只添加对应平台的一行：

```text
linux addons/whblocker/whblocker_mm_i386.so
win32 addons\whblocker\whblocker.dll
```

## 3. 验证与回滚

1. 重启测试服务器，在服务器控制台执行 meta list，确认 WHBlocker 为 RUN，且版本符合预期。
2. 使用两个未运行作弊工具的正常客户端。检查转角处玩家的显示、声音、轮次和地图切换、旁观状态，以及你实际使用的机器人或 HLTV。与未安装插件的同一环境比较，并查看运行日志。
3. 若无法加载，核对二进制架构、实际使用的 plugins.ini 和与二进制文件并排的 config.ini。若游戏行为出现异常，移除上述配置行并重启，必要时恢复备份。

作者记录了 1.5 系列的手动加载与卸载，并说明加载后需要切换地图或重启，与某些其他模块共用时也有限制。首次验证和回滚建议完整重启。
