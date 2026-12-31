<div align="center">

# Atlify Labs

**The interconnected OS for humans.**

Calm, open-source software written in Rust for E-Ink phones, fast native desktops, mobile devices, and your own always-on home node over [Iroh](https://www.iroh.computer/).

[atlify.com](https://atlify.com) · [Relay Status](https://atlify.com/status) · [Standards & RFCs](https://github.com/atlifylabs/standards) · [Roadmap](https://github.com/atlifylabs/standards/blob/main/ROADMAP.md)

[![Atlify Relays](https://atlify.com/api/badge.svg)](https://atlify.com/status)
[![US West](https://atlify.com/api/badge.svg?region=us-west-2)](https://atlify.com/status)
[![EU Central](https://atlify.com/api/badge.svg?region=eu-central-1)](https://atlify.com/status)

</div>

---

## Principles

- **Offline-first:** Local SQLite, Loro CRDTs, and causal logs hold your data on your own devices.
- **No accounts, no telemetry:** Zero sign-in walls, zero analytics, zero server-side plaintext.
- **Iroh as the network:** Pair once by QR code so devices sync directly over encrypted QUIC, with an optional Local-only mode.
- **Optional home node:** Run [Heim](https://github.com/atlifylabs/heim) on a Raspberry Pi or Lightsail instance so devices catch up while others sleep.

---

## Apps

Human-facing Atlify apps carry short Norwegian names, paired with quiet, plain interfaces:

| App | Meaning | What It Does | Webpage | License |
|---|---|---|---|---|
| **[skriv](https://github.com/atlifylabs/skriv)** | *write* | Minimal E-Ink SMS & MMS paired directly to a native GPUI desktop client with live Loro draft handoff | [atlify.com/skriv](https://atlify.com/skriv) | `Apache-2.0` |
| **[tavle](https://github.com/atlifylabs/tavle)** | *board* | Peer-to-peer workspace for humans and AI agents with channels, threads, tasks, and a scriptable CLI | [atlify.com/tavle](https://atlify.com/tavle) | `Apache-2.0` |
| **[lytt](https://github.com/atlifylabs/lytt)** | *listen* | Cross-device music and podcast player for desktop and phone with synced queues, playlists, and playback handoff over Iroh | [atlify.com/lytt](https://atlify.com/lytt) | `Apache-2.0` |
| **[heim](https://github.com/atlifylabs/heim)** | *home* | Always-on encrypted personal home node for Raspberry Pi or Lightsail storing blind replicas and blobs while your devices sleep | [atlify.com/heim](https://atlify.com/heim) | `Apache-2.0` |
| **[gnist](https://github.com/atlifylabs/gnist)** | *spark* | Offline-first Bluetooth Low Energy Tesla phone key and E-Ink remote | [atlify.com/gnist](https://atlify.com/gnist) | `Apache-2.0` |
| **[hvisk](https://github.com/atlifylabs/hvisk)** | *whisper* | Quiet monochrome E-Ink Signal client (GPL-3.0 due to upstream `libsignal` and `RingRTC`) | [atlify.com/hvisk](https://atlify.com/hvisk) | `GPL-3.0` |

See the multi-wave roadmap (`kilde`, `ark`, `hvelv`, `brev`, `tid`, `folk`, `glimt`, `bil`) in **[standards/ROADMAP.md](https://github.com/atlifylabs/standards/blob/main/ROADMAP.md)**.

---

## Shared Platform & Infrastructure

| Repository | Description | License |
|---|---|---|
| **[sdk](https://github.com/atlifylabs/sdk)** | Shared Rust workspace (`atlify-net`, `atlify-identity`, `atlify-sync`, `atlify-gpui`, `atlify-updater`, `atlify-ffi`) | `Apache-2.0` |
| **[android](https://github.com/atlifylabs/android)** | Shared Android Compose libraries (`:core`, `:runtime`, `:scanner`, `:eink-ui`, `:ui`) | `Apache-2.0` |
| **[apple](https://github.com/atlifylabs/apple)** | Shared SwiftUI package (`AtlifyKit`) and BoltFFI XCFramework helpers | `Apache-2.0` |
| **[relay](https://github.com/atlifylabs/relay)** | Self-hosted dual-region Iroh 1.7 QUIC relay cluster and Rust zero-inbound telemetry pusher ([atlify.com/status](https://atlify.com/status)) | `Apache-2.0` |
| **[standards](https://github.com/atlifylabs/standards)** | Design specs (E-Ink, Desktop GPUI, Mobile, SolidJS Web), Protocol RFCs, versioning, branching, and agent workflow guides | `Apache-2.0` |
| **[web](https://github.com/atlifylabs/web)** | Official website (`atlify.com`) built with SolidJS + Vite and RFC-0003 release router | `Apache-2.0` |
