---
name: update-github-info
description: Propose practical GitHub Info page updates based on official GitHub Blog and Changelog sources.
intent: Keep Mona's GitHub Info page accurate and useful to developers through reviewed, source-backed updates.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
  pull-requests: read
tools:
  edit: true
  web-fetch: {}
  github:
    mode: gh-proxy
    toolsets: [default]
network:
  allowed: [github.blog, github.com, awesome-copilot.github.com]
model: gpt-5.6-luna
model-routing: false
engine:
  id: copilot
  copilot-sdk: true
safe-outputs:
  create-pull-request:
    title-prefix: "GitHub Info: "
    base-branch: main
    draft: false
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` before researching or editing. Follow its editorial guidance and the existing structure of `site/content/github-info.md`.

Use the web-fetch tool to retrieve these sources:

- https://github.blog/latest/
- https://github.blog/changelog/
- https://awesome-copilot.github.com/workflows/

Identify recent, relevant developments that help developers learn GitHub faster. Verify each claim against its source, keep summaries short and practical, and include a direct source link and attribution for every addition. Do not invent details or add items that are not useful to the page.

Edit only `site/content/github-info.md`. Before proposing changes, check for an existing open pull request that already updates this page; if one exists, do not create a duplicate. If there are no suitable updates, no meaningful page change, or source evidence is insufficient, make no edits and call `noop` with a brief reason.

When there is a meaningful change, use the configured `create-pull-request` safe output to open a non-draft pull request against `main` for Mona to review. Describe the updates and link the official sources in the pull request body. Do not merge the pull request or write directly to `main`.
