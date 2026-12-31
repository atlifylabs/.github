# Contributing to Atlify Labs

Thank you for helping build offline-first, open-source software for humans.

Before opening a pull request, read [`atlifylabs/standards`](https://github.com/atlifylabs/standards) for our design specs, protocol RFCs, and engineering rules.

## Workflow: Trunk-Based Development

- **`main` is the single trunk** and must always remain green and releasable.
- Branch fresh from `main` using short-lived topic branches (`feat/<slug>`, `fix/<slug>`, `refactor/<slug>`, `docs/<slug>`, `chore/<slug>`).
- Use **git worktrees** for parallel work so checkouts stay clean.
- Pull requests are **squash-and-merged** into `main` using [Conventional Commits](https://www.conventionalcommits.org/) (`feat(scope): summary`, `fix(scope): summary`, etc.).

## Fast Local Builds with `mr-boxington` (`mbx`)

All Rust repos standardize on [`jdx/mr-boxington`](https://github.com/jdx/mr-boxington) (`mbx`) to share compiled artifacts across worktrees and sibling `atlifylabs` checkouts:

```bash
mbx setup
cargo test --workspace
cargo clippy --workspace --all-targets -- -D warnings
```

For local cross-repo development against sibling `sdk/` or `android/` checkouts, see `standards/scripts/link-local.sh` and Gradle composite builds in `standards/AGENTS.md`.

## Privacy & Build Hygiene

- Never commit API keys, keystores, `.env.local` files, relay tokens (`ATLIFY_RELAY_TOKEN`), or personal paths.
- Never log user message bodies, phone numbers, contacts, or cryptographic secrets.
- Release builds must pass `--remap-path-prefix=$HOME=/build` (Rust) and `-ffile-prefix-map=$HOME=/build` (C/C++).

## Licensing

Unless a repository explicitly specifies otherwise (such as `hvisk` under `GPL-3.0`), all contributions to Atlify Labs repositories are licensed under the **Apache License, Version 2.0** (`Apache-2.0`).
