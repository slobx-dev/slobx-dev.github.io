# Vine Games website

Static site for vinegames.com, served by GitHub Pages from the `main` branch. Every push to `main` goes live on its own, usually within a minute.

- Plain HTML and CSS, no build step. Shared styles are in `assets/style.css`.
- Pages: home, `games/mutate/`, `games/mutate/test/` (tester sign-up; short link `/test/`; `/mutate/...` paths are taken by the mutate repo's own Pages site), `privacy/`, `terms/`, `support/`, `delete-data/`, `404.html`.
- This repository is public, so never put keys, passwords or private notes in it.

## Tester sign-up links

The Google Group and Discord links on `games/mutate/test/index.html` are set in the `LINKS` block near the top of that file. Leave a link empty until it exists; its button then reads "Link coming soon". Set `founder: true` once the Founder reward is in a test build.
