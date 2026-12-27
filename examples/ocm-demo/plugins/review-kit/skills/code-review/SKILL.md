---
name: code-review
description: A checklist for reviewing a change before it merges
---

# Code review checklist

1. **Correctness** — does it do what it claims? Edge cases, error paths.
2. **Security** — untrusted input, secrets, injection, unsafe defaults.
3. **Tests** — is the new behaviour covered, and would a regression fail?
4. **Readability** — names, dead code, comments that explain *why*.
5. **Scope** — does the change do only what it says?
