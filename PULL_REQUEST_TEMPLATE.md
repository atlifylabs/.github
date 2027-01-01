## Summary

- What changed and why?

## Testing

- [ ] Unit / integration tests pass (`cargo test --workspace` / `gradle testReleaseUnitTest`)
- [ ] Formatting & lints pass (`cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`)
- [ ] Tested on target hardware (e.g., Mudita Kompakt / desktop OS) if UI or platform code changed

## Hygiene Checklist

- [ ] Ran the privacy scan on outgoing commits and reviewed screenshots for sensitive information
- [ ] Maintainer verified author and committer identity and the absence of co-author trailers before integration
- [ ] No secrets, keystores, relay tokens, or local host paths committed
- [ ] No PII (message content, phone numbers, contacts) added to logs
- [ ] PR title follows Conventional Commits (`feat:`, `fix:`, `refactor:`, `docs:`, `chore:`)
