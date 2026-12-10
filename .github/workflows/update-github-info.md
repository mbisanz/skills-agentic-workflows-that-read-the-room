---
name: update-github-info
description: Propose concise, source-backed updates to the GitHub Info page for Mona's review.
intent: Keep the GitHub Info page practically useful to developers by surfacing verified, relevant updates from official GitHub sources.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
  pull-requests: read
strict: true
engine:
  id: copilot
  copilot-sdk: true
model-routing: false
tools:
  cli-proxy: false
  edit: true
  web-fetch: {}
  bash: false
network:
  allowed:
    - copilot
    - github.blog
    - github.com
    - awesome-copilot.github.com
safe-outputs:
  create-pull-request:
    max: 1
    draft: false
    reviewers: [mona]
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and `site/content/github-info.md`. Use web fetch to
read https://github.blog/latest/, https://github.blog/changelog/, and
https://awesome-copilot.github.com/workflows/.

Find only recent, verified updates that are useful to developers learning GitHub
and fit Mona's practical editorial angle. Keep summaries short, avoid repeating
existing content, and cite the official source with a link for every addition.
Preserve the page's existing structure and unrelated content.

If any source cannot be fetched or the available evidence is insufficient,
do not make changes; use `report_incomplete` with a brief reason. If there is no
useful, non-duplicative update, make no changes and use `noop` with a brief
reason.

When the page has meaningful changes, use the configured `create-pull-request`
safe output to propose only `site/content/github-info.md`. Open a
ready-for-review pull request and request Mona as a reviewer; summarize the
updates and link their sources so she can review them. Never write directly to
the default branch or use another write path.
