---
id: whblocker-settings
title: "WHBlocker: Settings"
sidebar_label: "Settings"
sidebar_position: 3
description: "WHBlocker configuration, diagnostics and compatibility notes."
slug: /whblocker/settings
---

# Settings

Edit addons/whblocker/config.ini next to the library. Keep an unmodified copy. The ranges below come from [s1lent’s 1.5.692 notes](https://c-s.net.ua/forum/topic59883.html), not an exhaustive audit of the 1.5.697 binary. Follow the comments in your package if they differ.

| Setting | Historical range | What you are changing |
| --- | --- | --- |
| debug | 0–3 | Diagnostic verbosity. Increase temporarily when reproducing a server issue, then restore your baseline. |
| esp | 0 or 1 | Toggles WHBlocker’s sound-related filtering. After a change, verify ordinary footsteps and weapon sounds. |
| smooth / smoothout | 1–10 / 0–10 | Controls the transition when a player enters or leaves view. Test at corners and at ordinary player latency. |
| blockent | 0 or 1 | Enables the class list in [Block Entities] in the configuration. Validate gameplay-critical entities before expanding the list. |
| fov | 0 or 1 | Includes view-angle checks. Compare visibility and performance on your maps. |
| solid | 0–20 | Limits how many transparent objects a visibility check can traverse. Higher values can increase work; test on maps with glass before adjusting. |
| hlfix | 0 or 1 | Half-Life-specific handling for Gauss and Egon effects. Not a Counter-Strike setting. |

Change one setting at a time, restart the test server, and record the map and result. If you ask for help, include OS, engine build, game DLL, Metamod version, WHBlocker version, and a short log excerpt with secrets removed. Start with the shipped values rather than borrowing a configuration from a different version.
