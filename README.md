# Pavan's website

Open dist/index.html in a browser after building. To rebuild locally, run `node build.mjs` with Node 22 or newer. No npm install. The site is plain HTML and CSS, with automatic dark mode. The included Marked 17.0.5 parser runs only at build time. Its license is in vendor/LICENSE.md.

## Write an essay

Create a file like posts/my-first-essay.md in GitHub. Use lowercase letters, numbers and hyphens for the filename. Paste this template, then replace the sample text.

```md
---
title: My first essay
date: 2026-12-24
summary: A short introduction for the homepage.
---

Write the first paragraph here.

## A second thought

Keep writing in **Markdown**.
```

Only include trusted writing. Markdown allows raw HTML. All files in posts are published, including future dates. Keep drafts elsewhere. The five newest posts appear on Home and all posts appear under Writing. Use the pages folder for other text and style.css for colours and typography.

## First migration to GitHub Pages

This is a separate local project. The original article and About text were imported from seshupavan/seshupavan.github.io. Keep posts/speech-therapy-apps.md under its current filename to preserve its URL. The Now and Favourites pages are drafts. Hugo tag archives, search and RSS feeds are not included.

Run `node build.mjs --publish` to check the migration. Review the changes on a branch. Replace .github/workflows/cd.yaml with .github/workflows/pages.yml in the same change so the two workflows never deploy together. Once merged, commits to main rebuild and deploy automatically. Never edit dist directly.
