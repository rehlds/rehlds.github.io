---
id: whblocker-history
title: "WHBlocker: Version history"
sidebar_label: "Version history"
sidebar_position: 4
description: "Historical WHBlocker releases, public sources and verification limits."
slug: /whblocker/history
---

# Version history and provenance

The [author thread](https://c-s.net.ua/forum/topic59883.html) has the original setup, a historical changelog, and earlier attachments. Its heading identifies **1.5.692** and credits s1lent. The [HLDS.run community resource](https://hlds.run/resources/31/) lists **1.5.697** and credits the same author. We did not match the community archive byte-for-byte to an original 1.5.697 author attachment. No binary is redistributed by this website.

## Notable historical changes

| Version | What the author’s notes establish |
| --- | --- |
| 1.5.518 | Refactoring and visibility-processing changes. Do not copy the older camera or dying keys into newer configurations; the author marks them removed. |
| 1.5.595 / 1.5.664 | The former adds ReHLDS support. The latter records compatibility with ReHLDS API 3.x and ReGameDLL API 5.x and removes sndbuf. |
| 1.5.672 | Bot detection became automatic and the old bot setting was removed. |
| 1.5.684 | The author added the interp setting for movement prediction. |
| 1.5.690 / 1.5.692 | The author records entity, HLTV and sound fixes, followed by a bot-related crash fix. |
| 1.5.697 | Publicly listed by the community source. This guide does not infer a 1.5.697 changelog from the older author post or claim current server support. |

An archive's filename, checksums and a successful unpack establish different things. A checksum identifies the bytes you tested; it does not prove authorship or runtime compatibility. Keep the download source, archive hash, engine build, OS, Metamod and test outcome in your server records. See [Installation](./installing.md) for a smoke-test plan.
