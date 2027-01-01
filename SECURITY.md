# Security Policy

Security, privacy, and cryptographic transparency are foundational to every project in Atlify.

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues.**

Instead, use **GitHub Private Vulnerability Reporting** on the affected repository (`Security -> Advisories -> Report a vulnerability`).

Please include:
- Affected repository and version/commit
- Reproduction steps or proof of concept
- Expected impact (e.g., key exposure, peer auth bypass, local storage leak, relay abuse)

We aim to acknowledge reports within 48 hours and coordinate a fix and disclosure timeline with you.

## Scope and verification

- Iroh relays carry encrypted peer traffic. Operators can observe connection metadata and collect aggregate service metrics. Check [relay status](https://www.atlify.com/status) separately from application sync.
- Heim stores bytes and metadata. Clients are responsible for encrypting data and keeping keys private. Treat all authorized peers on a node as a single trust group.
- GitHub releases provide checksums. Signature formats and self-update support vary by application. Consult the product release notes and [release guide](https://github.com/atlifylabs/standards/blob/main/RELEASING.md) for the expected verification path. Keep the existing signing certificate or validated signing lineage on Android.
- Remove credentials, pairing tickets, QR codes, addresses, contact details and local paths from reports. Use synthetic examples when demonstrating a logging problem.
