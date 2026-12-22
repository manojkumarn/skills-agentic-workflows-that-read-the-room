---
name: update-github-info
description: Update Mona's GitHub information page from the latest GitHub Blog and Changelog.
intent: Keep Mona's GitHub Info website current with concise, practical updates from official GitHub sources.
on:
  schedule:
    - cron: "0 9 * * *"
  workflow_dispatch:
permissions:
  contents: read
  copilot-requests: write
strict: true
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
model-routing: false
engine:
  id: copilot
  copilot-sdk: true
tools:
  edit:
  web-fetch:
safe-outputs:
  create-pull-request:
    title-prefix: "[github-info] "
    draft: false
    allowed-files:
      - "site/content/github-info.md"
---

# Update GitHub Info

Keep Mona's GitHub Info page current by following the instructions below.

1. Read `notes/mona-notes.md` and apply its editorial guidance.
2. Read the current `site/content/github-info.md` to preserve Mona's existing editorial angle and themes.
3. Fetch the latest GitHub Blog news from `https://github.blog/latest/` and the latest GitHub Changelog entries from `https://github.blog/changelog/`.
4. Fetch the Awesome Copilot workflow catalog from `https://awesome-copilot.github.com/workflows/` for relevant workflow patterns and ideas.
5. Identify only recent, practical, developer-focused updates that fit Mona's website. Add concise summaries, preserve relevant existing information, and remove or revise stale details when a source supersedes them.
6. Mention the source for every update sourced from the GitHub Blog, GitHub Changelog, or Awesome Copilot workflows. Link to official GitHub sources and do not invent facts that are not supported by the fetched pages.
7. Update only `site/content/github-info.md`.
8. Create one pull request for Mona to review. Give the PR a clear title and summary of the notable changes.

Do not change other files, and do not write directly to `main`. If no meaningful update is supported by the fetched sources or the page would not improve, call `noop` with a brief reason instead of creating a pull request.
