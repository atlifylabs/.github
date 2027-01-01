# <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/atlifylabs/standards/main/assets/logos/atlify-dark.svg"><img src="https://raw.githubusercontent.com/atlifylabs/standards/main/assets/logos/atlify-light.svg" width="40" height="40" align="center" alt=""></picture> atlifylabs/.github

Organization-wide defaults, community health files, GitHub profile README, and reusable CI/CD workflows for **Atlify** (`atlify.com`).

## Reusable workflows

Callers can use `workflow_call` at the floating `@v1` tag. Changes on a topic branch or `main` do not affect that tag until a maintainer updates it. Verify the actual workflow and signing inputs in the product repository before cutting a release.

| Workflow | Purpose |
|---|---|
| [`.github/workflows/rust-ci.yml`](./.github/workflows/rust-ci.yml) | Format, clippy, and test Rust workspaces with [`mr-boxington`](https://github.com/jdx/mr-boxington) (`mbx`) caching |
| [`.github/workflows/privacy-scan.yml`](./.github/workflows/privacy-scan.yml) | Shared file, credential and commit identity checks |
| [`.github/workflows/release-desktop.yml`](./.github/workflows/release-desktop.yml) | Multi-platform GPUI desktop builds (Windows, macOS arm64, Linux) with `mbx`, checksums and optional minisign manifest generation |
| [`.github/workflows/release-android.yml`](./.github/workflows/release-android.yml) | Signed Android release APK builds with optional BoltFFI Rust NDK compilation and privacy string scan |
| [`.github/workflows/sync-mudita-forum.yml`](./.github/workflows/sync-mudita-forum.yml) | Syncs published GitHub Release APK checksums and release notes to Mudita Forum Community App listings |

## Maintaining the privacy check

The workflow checks out a pinned revision of [standards](https://github.com/atlifylabs/standards) separately from the caller and runs its scanner. For pull requests it checks the actual commits from base to head, excluding the temporary GitHub merge. For an explicit `ref` it checks the selected tree and tip commit. The local CI workflow exercises the reusable workflow before publication. Update the pinned revision deliberately after the scanner's own tests pass.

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
