# Jeffery King – ePortfolio (Quarto website starter)

Built with **Quarto** (`project: type: website`, rendered output goes to `docs/`), the same setup your classmates
Adrian Sayvongsa (asayvongsalaflare.github.io) and Bridger Hastings (bridgerhastings.github.io) used.

## Pages
| File | Page |
|---|---|
| `index.qmd` | Home / About me (photo + short intro) |
| `projects.qmd` | Projects listing (auto-lists everything in `posts/`) |
| `posts/leipzig-2/index.qmd` | Leipzig 2.0 project page (skeleton with the teammates' section headings) |
| `resume.qmd` | Resume (embeds `files/resume.pdf`) |
| `_quarto.yml` | Site title, navbar, theme, footer |

Red dashed **PLACEHOLDER** boxes mark everything that still needs your content.

## Preview / build locally
    quarto preview      # live preview in browser
    quarto render       # builds the site into docs/

(Quarto is not installed system-wide on the bot's box; a copy is at /home/box/tools/quarto-1.11.9/bin/quarto.)

## Publish to GitHub Pages (standard Quarto "render to docs" method)
1. Create a **public** GitHub repo named exactly `<your-github-username>.github.io`.
2. Put these files in it, add an empty `.nojekyll` file at the repo root, run `quarto render`.
3. Commit and push to `main`.
4. On GitHub: repo **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: main, folder: /docs → Save**.
5. After a minute or two the site is live at `https://<your-github-username>.github.io/`.
6. Submit that link to the Blackboard "e-Portfolio Link (Submission)" item.
