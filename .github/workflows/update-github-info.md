---
name: update-github-info
description: Update Mona's GitHub information page with current official GitHub news.
intent: Keep Mona's GitHub Info page current with concise, practical updates from official GitHub sources.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
strict: true
model-routing: false
model: gpt-5.6-luna
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - awesome-copilot.github.com
    - github.blog
    - github.com
tools:
  edit:
  web-fetch:
safe-outputs:
  create-pull-request:
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and follow its editorial guidance.

Use web fetch to read:

- https://github.blog/latest/
- https://github.blog/changelog/
- https://awesome-copilot.github.com/workflows/

Update `site/content/github-info.md` with concise, practical GitHub news that
helps developers learn GitHub faster. Keep summaries short, mention the source
for every GitHub Blog or Changelog update, and preserve Mona's existing
editorial angle.

Open a pull request for Mona to review. Use the configured
`create-pull-request` safe output, and only change
`site/content/github-info.md`.

If the available evidence does not support a meaningful update, call `noop`
with a brief reason instead of opening a pull request.
