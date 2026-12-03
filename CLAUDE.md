# Claude Code Instructions for orillusion

> **Mandatory:** read the web-nginx CLAUDE.md first and follow it. It lives at `../web-nginx/CLAUDE.md`, or at `../CLAUDE.md` when `../` is the web-nginx checkout itself. Its rules and skills apply to this repo. If neither path exists, stop and tell the user the web-nginx checkout is missing rather than continuing.

## PR, CI, and hook rules

The config files that gate a PR in this repo, and what each enforces. How to plan tickets
and PRs around these rules (keep the parts that need a person small and separate, so the
rest can auto-approve) is in the same section of the web-nginx `CLAUDE.md` named above.

**Please keep this up to date as you change this config.**

| File | What it enforces |
|---|---|
| `.github/workflows/pr-version-check.yml` | A PR into `resolve-releases` must bump `version` in `package.json`. |
| `.github/workflows/pack-and-test-web-nextjs.yml` | On every push: packs `@orillusion/core`, installs the tarball in web-nextjs and builds it. On `resolve-releases` it instead tags the version, creates a GitHub Release and opens the web-nextjs PR. |
| `.github/workflows/ci.yml` | Upstream's build and Electron tests, on pushes and PRs to `main` and `dev` only, so not on PRs into `resolve-releases`. |
| `.claude/settings.json` | A SessionStart hook that tells Claude to read web-nginx's `CLAUDE.md` first. |

No auto-approval policy: every PR needs a person. No PR template or git hooks.
