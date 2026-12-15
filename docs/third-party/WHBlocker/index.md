---
id: whblocker
title: "WHBlocker"
sidebar_label: "WHBlocker"
sidebar_position: 1
description: "Historical GoldSrc Metamod visibility plugin, requirements and documentation."
slug: /whblocker
---

# WHBlocker

WHBlocker is a GoldSrc Metamod plugin originally published by **s1lent**. It limits some player visibility information sent to clients and can filter selected server sound updates. It acts on the server: it does not scan client files, prove that a player cheated, or replace moderation. It serves a different purpose from [ReChecker](/docs/rechecker/), which checks known client file signatures.

:::note

This is documentation for a historical, third-party plugin. The ReHLDS site does not distribute its binaries or certify them on current servers. The [community listing](https://hlds.run/resources/31/) identifies version **1.5.697**; the [author’s forum thread](https://c-s.net.ua/forum/topic59883.html) documents **1.5.692** and earlier changes. Those are different kinds of evidence.

:::

## Requirements

- A working GoldSrc dedicated server and a Metamod loader, such as [Metamod-r](https://github.com/rehlds/Metamod-R). This is not an AMX Mod X plugin.
- The author lists Counter-Strike 1.6, Condition Zero and Half-Life. The historical HLDS list starts at Windows build 5758 and Linux build 5787 and names specific later builds; this is not a promise that every newer build works.
- Historical documentation lists ReHLDS API 3.x and ReGameDLL API 5.x. ReGameDLL_CS only applies to the Counter-Strike family; it is not required for a Half-Life server. Test the exact OS, engine, game DLL, Metamod loader and other plugins you plan to use.

Start with [Installation](./installing.md), keep the archive’s configuration as a baseline, then use [Settings](./settings.md). See [Version history and provenance](./history.md) before treating an archived build as compatible.
