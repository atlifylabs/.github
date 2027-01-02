# <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/atlifylabs/standards/main/assets/logos/atlify-dark.svg"><img src="https://raw.githubusercontent.com/atlifylabs/standards/main/assets/logos/atlify-light.svg" width="40" height="40" align="center" alt=""></picture> Atlify

> **The interconnected OS for humans.** Atlify makes offline-first apps for E-Ink phones and desktops. Keep your work on your devices and sync it peer to peer.

[atlify.com](https://atlify.com) · [@atlify](https://x.com/atlify) · [Relay Status](https://atlify.com/status) · [Standards & RFCs](https://github.com/atlifylabs/standards) · [Roadmap](https://github.com/atlifylabs/standards/blob/main/ROADMAP.md)

[![Atlify Relays](https://atlify.com/api/badge.svg)](https://atlify.com/status)
[![US West](https://atlify.com/api/badge.svg?region=us-west-2)](https://atlify.com/status)
[![EU Central](https://atlify.com/api/badge.svg?region=eu-central-1)](https://atlify.com/status)

---

## How your devices connect

- Skriv, Lytt and Tavle sync directly over encrypted connections. If a direct connection fails, the [Atlify network](https://atlify.com/status) can relay encrypted traffic.
- [Heim](https://github.com/atlifylabs/heim) can hold encrypted changes until your other devices come online. [Preview builds](https://github.com/atlifylabs/heim/blob/main/clients/README.md) support listening progress, message drafts and notes.
- Your carrier delivers SMS and MMS. Gnist pairs with compatible cars over Bluetooth. Hvisk requires an existing messaging account.

## Applications and services

| App | Summary | Webpage | License |
|---|---|---|---|
| **[Skriv (Write)](https://github.com/atlifylabs/skriv)** | Text from your E-Ink phone or desktop with peer-to-peer sync for SMS, MMS and drafts | [atlify.com/skriv](https://atlify.com/skriv) | `Apache-2.0` |
| **[Tavle (Board)](https://github.com/atlifylabs/tavle)** | A decentralized workspace where people and AI agents share conversations, files and tasks | [atlify.com/tavle](https://atlify.com/tavle) | `Apache-2.0` |
| **[Lytt (Listen)](https://github.com/atlifylabs/lytt)** | An offline-first music and podcast player that syncs playlists, queues and playback position across devices | [atlify.com/lytt](https://atlify.com/lytt) | `Apache-2.0` |
| **[Heim (Home)](https://github.com/atlifylabs/heim)** | A self-hosted node that keeps encrypted changes available when your devices are online at different times | [atlify.com/heim](https://atlify.com/heim) | `Apache-2.0` |
| **[Gnist (Spark)](https://github.com/atlifylabs/gnist)** | An offline Bluetooth phone key and E-Ink remote for compatible vehicles | [atlify.com/gnist](https://atlify.com/gnist) | `Apache-2.0` |
| **[Hvisk (Whisper)](https://github.com/atlifylabs/hvisk)** | Private messaging and voice calls in a minimalist interface for E-Ink Android phones | [atlify.com/hvisk](https://atlify.com/hvisk) | `GPL-3.0` |

Explore planned apps on [atlify.com](https://atlify.com/#roadmap) and in [`standards/ROADMAP.md`](https://github.com/atlifylabs/standards/blob/main/ROADMAP.md).

## Shared platform and tools

| Repository | Summary | License |
|---|---|---|
| **[sdk](https://github.com/atlifylabs/sdk)** | Rust libraries for device identity, peer-to-peer sync, desktop interfaces and signed updates across Atlify apps | `Apache-2.0` |
| **[android](https://github.com/atlifylabs/android)** | Shared Android components for E-Ink displays, phone and tablet layouts, QR scanning and background services | `Apache-2.0` |
| **[apple](https://github.com/atlifylabs/apple)** | Shared Swift tools for iOS and macOS apps, including themes, pairing ticket checks and log redaction | `Apache-2.0` |
| **[web](https://github.com/atlifylabs/web)** | The Atlify website, shared UI components, live network status and app downloads | `Apache-2.0` |
| **[relay](https://github.com/atlifylabs/relay)** | Self-hosted relays that carry encrypted traffic when devices on the Atlify network can’t connect directly | `Apache-2.0` |
| **[.github](https://github.com/atlifylabs/.github)** | Atlify’s organization profile, community guidelines and shared workflows for testing and releasing apps | `Apache-2.0` |
| **[standards](https://github.com/atlifylabs/standards)** | Design guidelines, protocol specifications, engineering practices and the Atlify roadmap | `Apache-2.0` |
