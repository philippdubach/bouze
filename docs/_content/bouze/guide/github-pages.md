---
title: GitHub Pages
description: Build and deploy a Bouze site to GitHub Pages with GitHub Actions — the exact setup used by this documentation site.
---

Bouze deploys cleanly to GitHub Pages using GitHub Actions workflows (`build_type: workflow`), without committing generated HTML to your repository.

## Project-site URL layout

A GitHub Pages project site is served under `https://<user>.github.io/<repo>/`. To keep relative Markdown links, assets, search indices, and redirects aligned without URL rewriting:

1. Set `site.url` to your GitHub Pages origin (`https://<user>.github.io`).
2. Put your pages inside `_content/<repo>/` (so `_content/bouze/guide/index.md` becomes `/bouze/guide/index.html`).
3. Add a tiny `_content/index.html` meta-refresh redirect from `/` to `/<repo>/` for local `bouze serve` convenience.
4. Point `actions/upload-pages-artifact` at `docs/_site/<repo>` so GitHub Pages mounts it directly at `/<repo>/`.

## Example workflow

This is the exact pattern used by [`.github/workflows/docs.yml`](https://github.com/sebastienros/bouze/blob/main/.github/workflows/docs.yml) to publish the site you are reading:

```yaml
name: Documentation

on:
  push:
    branches: [main]
    paths:
      - "docs/**"
      - "*.blood"
      - "**/*.blood"
      - "package.blood"
      - "package.lock"
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: false

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          fetch-depth: 0

      - name: Setup Blood
        run: ./scripts/setup-blood.sh

      - name: Fetch Blood packages
        run: blood pkg fetch

      - name: Build bouze
        run: blood build -o ./bouze

      - name: Build docs
        run: ./bouze -s docs --no-cache --plain

      - uses: actions/configure-pages@v6

      - uses: actions/upload-pages-artifact@v5
        with:
          path: docs/_site/bouze

  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    needs: build
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v5
```

:::tip[Keep `fetch-depth: 0` for the `git` step]
Checking out full Git history lets `uses: git` compute accurate `page.updated` timestamps and `page.authors` contributor lists for every documentation page.
:::

## Repository Pages settings

In your repository's **Settings → Pages**:

1. Set **Source** to **GitHub Actions** (`build_type: workflow`).
2. Enable **Enforce HTTPS** (`https_enforced: true`).
3. Make sure your `docs.yml` workflow builds `docs/` with `check-markdown`, `check-code`, and `check-links` enabled — broken links or invalid code blocks fail the CI build before anything is deployed.
