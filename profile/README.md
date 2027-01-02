# <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/atlifylabs/standards/main/assets/logos/atlify-dark.svg"><img src="https://raw.githubusercontent.com/atlifylabs/standards/main/assets/logos/atlify-light.svg" width="40" height="40" align="center" alt=""></picture> Atlify

> **The interconnected OS for humans.** Calm, open-source software written in Rust for E-Ink phones, fast native desktops, mobile devices, and always-on home nodes over [Iroh](https://www.iroh.computer/).

[atlify.com](https://atlify.com) · [x.com/atlify](https://x.com/atlify) · [Relay Status](https://atlify.com/status) · [Standards & RFCs](https://github.com/atlifylabs/standards) · [Roadmap](https://github.com/atlifylabs/standards/blob/main/ROADMAP.md)

[![Atlify Relays](https://atlify.com/api/badge.svg)](https://atlify.com/status)
[![US West](https://atlify.com/api/badge.svg?region=us-west-2)](https://atlify.com/status)
[![EU Central](https://atlify.com/api/badge.svg?region=eu-central-1)](https://atlify.com/status)

---

## Principles

- Keep work available offline on the device. Apps use local storage, event logs or CRDTs according to their needs.
- Skriv, Lytt and Tavle can connect peers directly over encrypted QUIC. Relays carry encrypted traffic when a direct connection is unavailable. See the [relay dashboard](https://www.atlify.com/status) for aggregate service health.
- Gnist uses local Bluetooth. Hvisk connects to Signal and requires a Signal account. SMS and MMS use the carrier network.
- [Heim](https://github.com/atlifylabs/heim) provides a self-hosted replica server for encrypted records. [Preview builds](https://github.com/atlifylabs/heim/blob/feat/atlify-home/clients/README.md) add home management on Android and Windows. Lytt, Skriv and Ark can leave encrypted changes for another device to pick up later. Direct sync stays available.

## Applications and services

| App | Summary | Webpage | License |
|---|---|---|---|
| **[Skriv (Write)](https://github.com/atlifylabs/skriv)** | Minimal E-Ink SMS & MMS paired peer-to-peer to a native GPUI desktop client with live Loro draft sync | [atlify.com/skriv](https://atlify.com/skriv) | `Apache-2.0` |
| **[Tavle (Board)](https://github.com/atlifylabs/tavle)** | Peer-to-peer collaboration workspace for humans and AI agents with channels, threads, tasks, and a CLI | [atlify.com/tavle](https://atlify.com/tavle) | `Apache-2.0` |
| **[Lytt (Listen)](https://github.com/atlifylabs/lytt)** | Cross-device music and podcast player with synced queues, playlists, and playback handoff over Iroh | [atlify.com/lytt](https://atlify.com/lytt) | `Apache-2.0` |
| **[Heim (Home)](https://github.com/atlifylabs/heim)** | Self-hosted storage for client-encrypted records and blobs on Raspberry Pi or Linux | [atlify.com/heim](https://atlify.com/heim) | `Apache-2.0` |
| **[Gnist (Spark)](https://github.com/atlifylabs/gnist)** | Offline-first Bluetooth Low Energy Tesla phone key and E-Ink remote | [atlify.com/gnist](https://atlify.com/gnist) | `Apache-2.0` |
| **[Hvisk (Whisper)](https://github.com/atlifylabs/hvisk)** | Quiet monochrome E-Ink Signal client (`GPL-3.0` due to upstream `libsignal` and `RingRTC`) | [atlify.com/hvisk](https://atlify.com/hvisk) | `GPL-3.0` |

See the multi-wave roadmap (`kilde`, `ark`, `hvelv`, `brev`, `tid`, `folk`, `glimt`, `bil`) on [atlify.com](https://atlify.com/#roadmap) and in [`standards/ROADMAP.md`](https://github.com/atlifylabs/standards/blob/main/ROADMAP.md).

## Shared Platform & UI Libraries

| Repository | Shared UI / Layer | License |
|---|---|---|
| **[sdk](https://github.com/atlifylabs/sdk)** | Rust identity, networking, sync, FFI, GPUI and update crates | `Apache-2.0` |
| **[android](https://github.com/atlifylabs/android)** | Kotlin Compose components (`com.atlify:eink-ui`, `com.atlify:ui`, `:core`, `:runtime`, `:scanner`) | `Apache-2.0` |
| **[apple](https://github.com/atlifylabs/apple)** | Swift palette, ticket format checks, diagnostic redaction and XCFramework helper | `Apache-2.0` |
| **[web](https://github.com/atlifylabs/web)** | SolidJS UI library (`@atlify/ui`), [atlify.com](https://atlify.com), `/status`, and release router | `Apache-2.0` |
| **[relay](https://github.com/atlifylabs/relay)** | Dual-region Iroh 1.7 QUIC relay cluster and Rust zero-inbound telemetry pusher | `Apache-2.0` |
| **[.github](https://github.com/atlifylabs/.github)** | Shared workflows, issue templates and contribution guidelines | `Apache-2.0` |
| **[standards](https://github.com/atlifylabs/standards)** | Design specs (E-Ink, GPUI, Mobile, Web, README), Protocol RFCs, and agent rules | `Apache-2.0` |
