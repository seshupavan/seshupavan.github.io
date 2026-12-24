# Pavan's website

Open dist/index.html in a browser after building. To rebuild locally, run `node build.mjs` with Node 22 or newer. No npm install. The site is plain HTML and CSS, with automatic dark mode. The included Marked 17.0.5 parser runs only at build time. Its license is in vendor/LICENSE.md.

## Write an essay

Create a file like posts/my-first-essay.md in GitHub. Use lowercase letters, numbers and hyphens for the filename. Paste this template, then replace the sample text.

```md
---
title: My first essay
date: 2026-12-24
---

Write the first paragraph here.

## A second thought

Keep writing in **Markdown**.
```

Only include trusted writing. Markdown allows raw HTML. All files in posts are published, including future dates. Keep drafts elsewhere. Blog lists posts by date, newest first. Existing summary fields are optional.

## Add a project

Create a file like `projects/my-project.md`. Its filename becomes the URL, so use lowercase letters, numbers and hyphens. Keep the filename unchanged when updating an existing project.

```md
---
title: My project
date: 2025-01-15
---

Describe the project here.

## What I did

Explain your contribution and link to the work.
```

Use a full date in YYYY-MM-DD format. Projects lists the newest first and displays the month and year. Each title opens the corresponding Markdown page. Use headings starting at `##` in the body since the title is already the main heading.

## Edit the profile and pages

Edit pages/home.md for the name and tagline, and replace avatar.jpg with a square JPEG for the profile image. The contact links and navigation live in build.mjs. Keep the heading in pages/favourites.md even when the list is empty. Use style.css for colours and typography.

## First migration to GitHub Pages

This is a separate local project. The original article and About text were imported from seshupavan/seshupavan.github.io. Keep posts/speech-therapy-apps.md under its current filename to preserve its URL. The Now and Favourites pages are drafts. Hugo tag archives, search and RSS feeds are not included.

Run `node build.mjs --publish` to check the migration. Review the changes on a branch. Replace .github/workflows/cd.yaml with .github/workflows/pages.yml in the same change so the two workflows never deploy together. Once merged, commits to main rebuild and deploy automatically. Never edit dist directly.
