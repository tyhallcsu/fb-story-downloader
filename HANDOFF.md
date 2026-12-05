# HANDOFF: fb-story-downloader

## 2026-12-04

**What it is:** a userscript (`story-downloader-bulk.user.js`) for Facebook and Instagram stories. It can download a single slide, or download every slide in a reel as its own file. It is a GPL-3 fork of oscar370's Story Downloader and is published on GreasyFork (script 587245).

**Where it stands (origin/main `c18410b`):**
- v2.4.0 (PR #1, 2026-07-16) added single and bulk download.
- PR #2 (2026-11-27) gitignored the Playwright MCP snapshot directory.
- There are no open PRs or issues. `CHANGELOG.md` and `DESCRIPTION.md` (the GreasyFork text) sit next to the script.

**Next steps:**
1. If Facebook or Instagram story markup changes, re-check media detection (React-fiber video props, CDN images) and the Next-slide advance.
2. On each release, bump `@version`, update `CHANGELOG.md`, and re-publish to GreasyFork (manual).

**Ownership:** `.github/CODEOWNERS` default `* @tyhallcsu @essremodel`.
