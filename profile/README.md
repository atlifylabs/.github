<div align="center">

# Atlify Labs

**Rewriting SaaS for humans.**

Open-source, offline-first, peer-to-peer software written in Rust — built for distraction-free E-Ink phones, fast native desktops, and modern mobile devices over the [Iroh](https://www.iroh.computer/) protocol.

[atlify.com](https://atlify.com) · [Relay Status](https://status.atlify.com) · [Standards & RFCs](https://github.com/atlifylabs/standards) · [Roadmap](https://github.com/atlifylabs/standards/blob/main/ROADMAP.md)

[![Atlify Relays](https://status.atlify.com/api/badge.svg)](https://status.atlify.com)
[![US West](https://status.atlify.com/api/badge.svg?region=us-west-2)](https://status.atlify.com)
[![EU Central](https://status.atlify.com/api/badge.svg?region=eu-central-1)](https://status.atlify.com)

</div>

---

## Principles

- **Offline-first & local-first:** Your devices hold your data. Sync happens peer-to-peer over encrypted QUIC — never trapped in a proprietary cloud database.
- **No accounts, no telemetry:** Zero sign-in walls, zero analytics, zero tracking pixels, zero server-side plaintext.
- **Rust to the core:** Native 120 fps desktops (Zed GPUI), lean cross-platform mobile cores (BoltFFI), and distraction-free E-Ink interfaces (Mudita Mindful Design).
- **Transparent & self-hostable:** Every app, library, protocol spec, and relay cluster is open source and builds cleanly from source.

---

## Products

Human-facing Atlify apps carry short Norwegian names, paired with calm, plain-language interfaces:

| App | Meaning | What It Does | Status |
|---|---|---|---|
| **[skriv](https://github.com/atlifylabs/skriv)** | *write* | Minimal E-Ink SMS & MMS paired peer-to-peer over Iroh to a native GPUI desktop client with live Loro CRDT draft sync | Showcase |
| **[tavle](https://github.com/atlifylabs/tavle)** | *board* | Decentralized peer-to-peer workspace for humans and AI agents (causal-DAG sync, channels, threads, distributed task quorum) | Active |
| **[lytt](https://github.com/atlifylabs/lytt)** | *listen* | Offline-first music and podcast player with Iroh peer-to-peer library & playback sync | Rewriting for Iroh |
| **[gnist](https://github.com/atlifylabs/gnist)** | *spark* | Offline-first Bluetooth Low Energy Tesla phone key and E-Ink remote | Active |
| **[hvisk](https://github.com/atlifylabs/hvisk)** | *whisper* | E-Ink Signal encrypted messaging client (`GPL-3.0`) | Active |

See the full multi-wave SaaS-for-Humans vision (`kilde`, `ark`, `hvelv`, `brev`, `tid`, `folk`, `glimt`, `bil`) in **[standards/ROADMAP.md](https://github.com/atlifylabs/standards/blob/main/ROADMAP.md)**.

---

## Shared Platform & Infrastructure

| Repository | Description | License |
|---|---|---|
| **[sdk](https://github.com/atlifylabs/sdk)** | Shared Rust workspace (`atlify-net`, `atlify-identity`, `atlify-sync`, `atlify-gpui`, `atlify-updater`, `atlify-ffi`) | `Apache-2.0` |
| **[android](https://github.com/atlifylabs/android)** | Shared Android Compose libraries (`:core`, `:runtime`, `:scanner`, `:eink-ui`, `:ui`) | `Apache-2.0` |
| **[apple](https://github.com/atlifylabs/apple)** | Shared SwiftUI package (`AtlifyKit`) and BoltFFI XCFramework helpers | `Apache-2.0` |
| **[relay](https://github.com/atlifylabs/relay)** | Self-hosted dual-region Iroh 1.7 QUIC relay cluster + zero-inbound telemetry dashboard (`status.atlify.com`) | `Apache-2.0` |
| **[standards](https://github.com/atlifylabs/standards)** | Design specs (E-Ink, Desktop GPUI, Mobile), Protocol RFCs, versioning, branching, and agent workflow guides | `Apache-2.0` |
