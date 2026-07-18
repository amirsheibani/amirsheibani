# AGENTS.md

## Cursor Cloud specific instructions

This repository is a **GitHub profile README** (an "about me" page). The only tracked
source file is `README.md`; there is no application code, no dependency manifests, no
build step, and no services to run.

- There are no dependencies to install and nothing to compile. The update script is
  intentionally a no-op.
- There are no automated tests, lint config, or build config in this repo. If asked to
  "run/build/test", the meaningful check is that `README.md` renders correctly as
  GitHub-flavored Markdown.
- To preview the README the way GitHub renders it, use `grip` (GitHub Readme Instant
  Preview): `pip install grip` then `grip README.md 0.0.0.0:6419` and open the served
  page. `grip` calls GitHub's Markdown API, so live badge/stats images require network
  access; the core Markdown still renders without it.
