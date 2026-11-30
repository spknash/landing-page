---
# Copy this file to `issue-NNN.md` (no leading underscore) to publish an issue.
# Files starting with `_` are ignored by the content collection.
# The filename is the issue's URL, and the URL is how Buttondown tells issues
# apart: don't rename a published issue's file, or subscribers get it again.
title: "Issue title"
issue: 1
pubDatetime: 2026-10-05T12:00:00-04:00
description: "One line teaser for the index and link previews."
author: "Sahil"
# Optional. A second writer with their own section at the end. The page then
# stops signing the letter for you: sign each part with `<Signoff name="..." />`
# (see issue-003.mdx).
# coauthor: "Suhaas"
# Required. Keep it next to the issue's other images.
heroImage: "../../assets/newsletters/issue-NNN/headline.jpg"
heroAlt: "What the headline image shows"
# Optional credit line under the headline image.
# heroCredit: "Photographer or source"
# heroCreditUrl: "https://..."
# While true, the issue is hidden on the live site and left out of the email
# feed, but still renders in `npm run dev` and on Vercel preview deployments.
draft: true
---

Write the issue here, as plain prose. Use `## Subheads` to break it up.

Images: put them in `src/assets/newsletters/issue-NNN/` and reference them
relatively, e.g. `![What this shows](../../assets/newsletters/issue-001/photo.jpg)`.

In an `.mdx` issue, wrap two images (or a video and an image) in
`<div class="media-pair">` to show them side by side; see issue-001.mdx.
A line worth setting apart goes in `<PullQuote by="Who said it">...</PullQuote>`;
see issue-003.mdx.

The personal "Other" section goes last, wrapped in
`<details class="section-fold" open><summary>Other</summary> ... </details>` (needs
an `.mdx` file). It is collapsible on the site and left out of the email; see
`.cursor/rules/newsletters.mdc` and issue-005.mdx.
