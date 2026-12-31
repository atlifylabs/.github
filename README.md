# atlifylabs/.github

Organization-wide defaults, community health files, GitHub profile README, and reusable CI/CD workflows for **Atlify Labs** (`atlify.com`).

## Reusable Workflows (`@v1`)

Product and platform repositories call these workflows via `workflow_call` pinned to the floating `@v1` major tag:

| Workflow | Purpose |
|---|---|
| [`.github/workflows/rust-ci.yml`](./.github/workflows/rust-ci.yml) | Format, clippy, and test Rust workspaces with [`mr-boxington`](https://github.com/jdx/mr-boxington) (`mbx`) caching |
| [`.github/workflows/privacy-scan.yml`](./.github/workflows/privacy-scan.yml) | Secret, private-key, and path-leak hygiene scanner |
| [`.github/workflows/release-desktop.yml`](./.github/workflows/release-desktop.yml) | Multi-platform GPUI desktop builds (Windows, macOS arm64, Linux) with `mbx`, minisign signing, `latest.json`, and `SHA256SUMS.txt` |
| [`.github/workflows/release-android.yml`](./.github/workflows/release-android.yml) | Signed Android release APK builds with optional BoltFFI Rust NDK compilation and privacy string scan |
| [`.github/workflows/sync-mudita-forum.yml`](./.github/workflows/sync-mudita-forum.yml) | Syncs published GitHub Release APK checksums and release notes to Mudita Forum Community App listings |

## Example Usage (Product Repo `ci.yml`)

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  rust:
    uses: atlifylabs/.github/.github/workflows/rust-ci.yml@v1
    with:
      install-linux-gpui-deps: true

  privacy:
    uses: atlifylabs/.github/.github/workflows/privacy-scan.yml@v1
```

## License

Apache-2.0 — see [LICENSE](./LICENSE).
