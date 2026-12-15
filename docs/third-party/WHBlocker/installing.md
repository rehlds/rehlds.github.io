---
id: whblocker-install
title: "WHBlocker: Installation"
sidebar_label: "Installation"
sidebar_position: 2
description: "Install and verify WHBlocker on an isolated server."
slug: /whblocker/install
---

# Installation

## 1. Choose the archive

Use the [WHBlocker listing on HLDS.run](https://hlds.run/resources/31/) for the community-distributed 1.5.697 package. Keep its configuration and platform binary from the same package. Review [version history and provenance](./history.md) before running historical native code. Install first on a disposable test server, not directly on production.

## 2. Register it with Metamod

In your mod directory (for example, cstrike or valve), place config.ini and the matching binary side by side under addons/whblocker/. Keep any directory layout needed by your package.

| Platform | File in addons/whblocker/ |
| --- | --- |
| Linux x86 | whblocker_mm_i386.so |
| Windows x86 | whblocker.dll |

Back up addons/metamod/plugins.ini and register only the line for your server:

```text
linux addons/whblocker/whblocker_mm_i386.so
win32 addons\whblocker\whblocker.dll
```

## 3. Verify and roll back

1. Restart the test server. In the **server** console, run meta list and confirm WHBlocker reports RUN and the expected version.
2. Connect two ordinary clients without cheats. Check player transitions at corners, sound, round and map changes, spectator transitions, and bots or HLTV if you use them. Compare with the same server without WHBlocker and check the server log for errors.
3. If loading fails, check that the binary architecture matches the server, Metamod reads the intended plugins.ini, and config.ini is alongside the binary. If a gameplay regression appears, remove the entry and restart; revert any configuration edits from your backup.

The author documents manual loading/unloading for the 1.5 series, with a map change or restart after loading and limitations with some other modules. Use a full restart for a repeatable first test and rollback; live reload is not a compatibility test.
