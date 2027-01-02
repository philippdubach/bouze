---
title: Add a sitemap and robots.txt
description: Generate sitemap.xml and robots.txt, leave pages out, and set the values of a page.
liquid: false
---

The [`sitemap`](../reference/steps/sitemap.md) step writes `sitemap.xml` and `/robots.txt` automatically when `site.url` is configured.

## Default workflow (zero custom steps)

If your `bouze.yml` does not define `steps:`, setting `site.url` automatically enables the `sitemap` step:

```yaml title="bouze.yml"
site:
  url: https://example.com
```

Set `site.sitemap: false` if you want `site.url` without generating a sitemap.

## Custom workflow

Add a `sitemap` step after `layout` (or `links`) and add it to `write.needs`:

```yaml title="bouze.yml"
site:
  url: https://example.com

steps:
  pages:
    inputs: "_content/**"
    uses: frontmatter
  git:
    needs: pages
    uses: git
  permalink:
    needs: git
    uses: permalink
    with:
      root: _content
  markdown:
    needs: permalink
    uses: markdown
  layout:
    needs: markdown
    uses: layout
  sitemap:
    needs: layout
    uses: sitemap
    with:
      output: sitemap.xml
      robots: true
  write:
    needs: [layout, sitemap]
    uses: write
```

For a project site hosted under a subpath (such as `_content/my-docs/`), set `output: my-docs/sitemap.xml` and `robots: false`. If `site.url` has a path, such as `https://example.com/docs`, the step writes no `robots.txt`, because search engines read this file only at the root of a host.

## Excluding pages

Exclude individual pages or folders via front matter or folder data:

```yaml
---
title: Internal preview
sitemap: false
---
```

Pages with `noindex: true`, `robots: noindex`, `redirect:`, or named `404.html` / `404/index.html` are excluded automatically.

The option `skip` leaves pages out by their output path. Use it for pages from one template, such as the pages for tags:

```yaml title="bouze.yml"
  sitemap:
    needs: layout
    uses: sitemap
    with:
      skip: ["tags/**", "print/**"]
```

## Accurate `<lastmod>` dates

`sitemap` picks the first available date from `lastmod`, `updated`, `page.updated` (from [`uses: git`](../reference/steps/git.md)), or `date`. Adding `uses: git` gives every page an accurate commit timestamp in `sitemap.xml` without touching front matter.

## Change frequency and priority

```yaml title="_content/pricing.md"
---
title: Pricing
sitemap:
  changefreq: monthly
  priority: 0.8
---
```

To set the same values for all pages of a folder, write the key `sitemap` in the data file of the folder.

## Files and other addresses

The sitemap contains only HTML pages. To add a PDF file or an application on the same host, write a list in `_data/sitemap.yml`:

```yaml title="_data/sitemap.yml"
- /files/guide.pdf
- url: /app/
  changefreq: daily
```

## Related

- [`sitemap` step reference](../reference/steps/sitemap.md)
- [`git` step reference](../reference/steps/git.md)
- [GitHub Pages guide](../guide/github-pages.md)
