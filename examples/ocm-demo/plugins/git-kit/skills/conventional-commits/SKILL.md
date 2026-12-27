---
name: conventional-commits
description: How to write Conventional Commits messages — types, scopes, subjects and bodies
---

# Conventional Commits

Format: `<type>(<optional scope>): <subject>`

- **Types:** `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `perf`.
- **Subject:** imperative mood ("add", not "added"), no trailing period,
  under 72 characters.
- **Body:** after one blank line — explain why, not what. The diff shows what.
- **Breaking changes:** add `!` after the type, and a `BREAKING CHANGE:` line.
