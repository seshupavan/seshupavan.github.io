# Editing my website

## Preview changes in VS Code

1. Open the `seshupavan.github.io` folder in VS Code.
2. Save your edits with **Ctrl+S**.
3. Refresh the [local preview](http://127.0.0.1:4000/). If it isn't running, double-click `Preview.cmd` in the folder above this checkout and leave its window open.

The preview launcher is local to this computer. On a fresh checkout, use Node.js 22 or newer and run `node build.mjs` from the repository root. Open `dist/index.html` in a browser. Run the build again after each edit. The Markdown parser is included in `vendor/`, so you can skip `npm install`.

The build replaces `dist/` each time. Always edit the source files.

## Find the right file

| To change | Edit |
| --- | --- |
| Homepage name and tagline | [pages/home.md](../pages/home.md) |
| About | [pages/about.md](../pages/about.md) |
| Favourites | [pages/favourites.md](../pages/favourites.md) |
| Now | [pages/now.md](../pages/now.md) |
| Blog posts | [posts/](../posts/) |
| Project pages | [projects/](../projects/) |
| Colours, fonts and spacing | [style.css](../style.css) |
| Navigation, social links, browser titles and footer | [build.mjs](../build.mjs) |
| Profile image | Replace [avatar.jpg](../avatar.jpg) with a square JPEG, then rebuild or restart the preview. |

Keep one `#` heading on each page in `pages/`, even if the rest of the page is empty.

## Write a blog post

Create a file such as `posts/my-first-essay.md` and replace the sample text.

```md
---
title: My first essay
date: 2026-12-24
---

Write the first paragraph here.

## A second thought

Keep writing in **Markdown**.
```

The blog shows the full date and title. Reading time is calculated automatically. To set it yourself, add a line such as `minutes: 5` under the date. The optional `summary` field is no longer displayed.

## Add a project

Create a file such as `projects/my-project.md`. Each project gets its own page.

```md
---
title: My project
date: 2025-01-15
---

Describe what you built and who it was for.

## What I did

Explain your contribution and link to the work.
```

The Projects list shows the month and year. Use the full date in the file so projects within the same month appear in the right order.

## Before publishing

- Use lowercase letters, numbers and hyphens in post and project filenames. The filename determines the URL. Keep existing filenames, especially `posts/speech-therapy-apps.md`, to preserve links.
- Put the title and date between the two `---` lines. Use `YYYY-MM-DD` for dates. Start body headings at `##` because the site generates the main heading.
- Both lists show the newest entries first. Future dates do not delay publication. Keep drafts outside the repository and include only trusted content because Markdown can contain raw HTML.
- Run `node build.mjs --publish` to check the build, headings, internal links and original speech therapy essay. This command only checks and builds the site locally.
- Review `git status` and `git diff`, then commit only the files you want to publish. Pushing or merging into `main` starts the [GitHub Pages workflow](https://github.com/seshupavan/seshupavan.github.io/actions/workflows/pages.yml). Once it succeeds, check the [live website](https://seshupavan.github.io/).
