# Security Policy

Security, privacy, and cryptographic transparency are foundational to every project in Atlify Labs.

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues.**

Instead, use **GitHub Private Vulnerability Reporting** on the affected repository (`Security -> Advisories -> Report a vulnerability`).

Please include:
- Affected repository and version/commit
- Reproduction steps or proof of concept
- Expected impact (e.g., key exposure, peer auth bypass, local storage leak, relay abuse)

We aim to acknowledge reports within 48 hours and coordinate a fix and disclosure timeline with you.

## Security Commitments

- **End-to-end encryption:** Relays (`relay-*.atlify.com`) forward TLS 1.3 / QUIC encrypted traffic only and never store user payloads or collect PII.
- **Verifiable releases:** Desktop releases are signed with version-bound `minisign` signatures (`latest.json.minisig` + `SHA256SUMS.txt.minisig`). Android releases publish reproducible SHA-256 checksums.
- **Reproducible, path-stripped builds:** Official Rust and C/C++ builds strip local host paths (`--remap-path-prefix`, `-ffile-prefix-map`) and are scanned in CI for leaked tokens or secrets.
- **No telemetry:** Atlify apps never phone home with device IDs, contact lists, or message metadata.
