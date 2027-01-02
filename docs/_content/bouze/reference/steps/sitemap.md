---
title: sitemap
description: Generates sitemap.xml with absolute URLs and optional values for each page, plus an optional robots.txt file.
liquid: false
---

`uses: sitemap` writes a standards-compliant XML sitemap (`sitemap.xml` by default) listing every public HTML page of the site, and optionally writes `/robots.txt` pointing to it.

The step emits only its generated files, so [write](write.md) must depend on both your main page branch and `sitemap` (for example `needs: [layout, sitemap]`).

| | |
| --- | --- |
| Shape | reduce (read-only) |
| Default `match` | `**/*.html` (under the output sitemap's directory) |
| Default workflow | yes, when `site.url` is set in `bouze.yml` and `site.sitemap` is not `false` |

## What it does

- Requires `site.url` in `bouze.yml` (or `url` in `_data/site.yml`) so all `<loc>` entries are absolute URLs. The address starts with `http://` or `https://`, and it has no `?` or `#`. If both files have an address, the step uses the one in `_data/site.yml`, as templates do.
- Only lists `.html` files located under the directory of `with.output` (for example `output: docs/sitemap.xml` lists only pages under `/docs/`).
- Strips trailing `index.html` from page URLs and sorts `<url>` entries lexicographically by `<loc>`.
- Writes percent codes for the characters that an address cannot contain. The page `/two words/` is `https://example.com/two%20words/` in the sitemap.
- Excludes:
  - 404 pages (`*/404.html` and `<output-dir>/404/index.html`)
  - Pages whose output path matches `skip`
  - Pages with `sitemap: false` in their front matter or in the data of their folder. `sitemap: true` or a [mapping](#values-of-a-page) in a page wins over the `false` of its folder.
  - Pages with `noindex: true`
  - Pages with the rule `noindex` or `none` in `robots`, for example `robots: noindex, follow` or `robots: [nofollow, none]`
  - Pages with a `redirect`
  - Addresses of more than 2,048 characters. The build shows a warning for each of them.
- Reads `noindex`, `robots`, `redirect`, and the dates in the front matter of a page, and then in the data of its folder.
- Preserves any existing `sitemap.xml` (at `with.output`) or `/robots.txt` already present in the incoming files rather than overwriting them.
- When `with.robots` is not `false`, a sitemap exists, and no `/robots.txt` already exists, emits `/robots.txt`:

```text
User-agent: *
Allow: /

Sitemap: https://example.com/sitemap.xml
```

Search engines read `robots.txt` only at the root of a host. If `site.url` has a path, such as `https://example.com/docs`, the step writes no `robots.txt`. Add the line with the address of the sitemap to the `robots.txt` of the host.

### `<lastmod>` resolution

For each page, `<lastmod>` is the first valid date in this list:

1. `lastmod` in the [mapping `sitemap`](#values-of-a-page) of the page or of its folder
2. `lastmod` in the front matter or in the data of the folder
3. `updated` in the front matter or in the data of the folder
4. `page.updated` (set by [git](git.md))
5. `date` in the front matter or in the data of the folder

`page.date` (filesystem modification time) is intentionally ignored so CI checkouts do not mark every page as modified on every build. Pure UTC dates at `00:00:00` emit `YYYY-MM-DD`; full timestamps emit RFC 3339 UTC (`YYYY-MM-DDTHH:MM:SSZ`).

### Values of a page

The key `sitemap` in the front matter of a page, or in the data of its folder, can be a mapping:

```yaml title="_content/pricing.md"
---
title: Pricing
sitemap:
  lastmod: 2026-03-01
  changefreq: monthly
  priority: 0.8
---
```

| Key | Value |
| --- | --- |
| `lastmod` | A date |
| `changefreq` | `always`, `hourly`, `daily`, `weekly`, `monthly`, `yearly`, or `never` |
| `priority` | A number from 0 to 1. The sitemap shows no more than four decimals. |

If a page and its folder each have a mapping, Bouze uses only the mapping of the page. An unknown key or an incorrect value stops the build. Bouze does not check the values of a page that is not in the sitemap.

### Entries from data

The file `_data/sitemap.yml` changes entries and adds entries. It is a list of addresses, or of mappings with a `url` and the values of the table above:

```yaml title="_data/sitemap.yml"
- url: /pricing/
  lastmod: 2026-03-01
- url: /files/guide.pdf
- /app/
```

If `url` is the address of a page in the sitemap, the item changes the values of this page. All other items are new entries. You can also add a page that `skip` or `sitemap: false` leaves out.

A `url` is a path, such as `/app/`, or a complete address, such as `https://example.com/app/`. A `?` starts the query.

If the site uses other data with the name `sitemap`, rename that file. Bouze reads each text of a list as an address. Data that is not a list of addresses stops the build.

### Large sites

A sitemap can have no more than 50,000 addresses and 50 MB. For a larger site, the step writes the files `sitemap-1.xml`, `sitemap-2.xml`, and so on. `sitemap.xml` is then the index of these files. The address in `robots.txt` stays the same.

## Options

| Option | Type | Default | Meaning |
| --- | --- | --- | --- |
| `output` | path | `sitemap.xml` | Output path of the generated XML sitemap. |
| `skip` | glob or list of globs | none | Output paths that are not in the sitemap (for example `tags/**`). |
| `robots` | boolean | `true` | Set to `false` to skip generating `/robots.txt`. |

## Errors

```text
error: step 'sitemap' needs 'site.url' to write absolute sitemap URLs
error: step 'sitemap' needs an absolute 'site.url', such as 'https://example.com' or 'https://example.com/docs', not 'example.com'
error: 'skip' of step 'sitemap' must be a string or list of strings
error: sitemap: 'priority' in 'sitemap' of '/_content/pricing.md' must be a number from 0 to 1
error: sitemap: unknown key 'freq' in 'sitemap' of '/_content/pricing.md'; expected 'lastmod', 'changefreq' or 'priority'
error: sitemap: item 2 of the site data 'sitemap' has no 'url'
```

The step checks all pages and all items before it stops the build. The error shows the first 10 messages.

## Example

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

## Related

- [Add a sitemap recipe](../../recipes/sitemap.md)
- [git](git.md)
- [Configuration: `site.url` and `site.sitemap`](../configuration.md#site)
- [write](write.md)
