---
name: update-github-info
description: Keep Mona's GitHub information page current from official GitHub sources.
intent: Keep the GitHub information page concise, practical, and current for developers.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
strict: true
model: claude-sonnet-5
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  edit: true
  web-fetch: {}
safe-outputs:
  create-pull-request:
    title-prefix: "[github-info] "
    draft: false
    reviewers:
      - mona
    allowed-files:
      - "site/content/github-info.md"
---

# Update GitHub Information

Review the current GitHub information page and update it with noteworthy,
developer-focused information from official GitHub sources.

1. Read `notes/mona-notes.md` and follow Mona's editorial guidance.
2. Fetch `https://github.blog/latest/` and `https://github.blog/changelog/`.
3. Fetch `https://awesome-copilot.github.com/workflows/`.
4. Read `site/content/github-info.md`.
5. Update only `site/content/github-info.md` with concise, practical summaries.
6. Mention the source whenever a change comes from the GitHub Blog, GitHub
   Changelog, or Awesome Copilot workflows.
7. Preserve the existing page structure unless a change improves clarity.
8. Open a pull request for Mona to review. In the pull request body, summarize
   the updates and identify the sources consulted.

Do not invent facts or include information that is not supported by the fetched
pages. If the sources do not justify a meaningful update, use `noop` with a
brief explanation instead of opening a pull request.
