---
title: Troubleshooting
description: Common Bouze build errors, workflow validation mistakes, Liquid escaping gotchas, Git history warnings, and how to fix them.
liquid: false
---

When a build fails, Bouze prints the error to `stderr` prefixed with `error: ` and exits with code `1`. This page covers the most common issues and their fixes.

An error in the text of a file has a position:

| Position | Meaning |
| --- | --- |
| `bouze.yml(6,5)` | Line 6, column 5 of the workflow file. |
| `/_content/guide/intro.md(12,5)` | Line 12, column 5 of the source file. The lines of the front matter count. |
| `/_content/guide/intro.md(12)` | Line 12 of the source file. |
| `/_content/guide/intro.md: /_includes/card.html(3,1)` | Line 3, column 1 of an include or a layout that the page uses. |
| `/_content/guide/intro.md: line 8 of the rendered Markdown` | Line 8 of the text that the `liquid` step made from the page. Bouze uses this form if an include added the line, or if Liquid changed lines before it and after it. |

## Workflow and `bouze.yml` errors

### `steps form a cycle: markdown -> layout -> markdown`

Two or more steps depend on each other via `needs:`. In this example, `markdown` needs `layout`, and `layout` needs `markdown`. Run through each step's `needs:` list and ensure edges flow strictly forward (for example `pages` → `permalink` → `collections` → `render` → `markdown` → `layout` → `write`).

### `step '<name>' needs unknown step '<dep>'`

A step references a name in `needs:` that does not match any key under `steps:`. Remember that `needs:` takes the **step name** (the key under `steps:`), not the `uses:` built-in step ID (for example `needs: pages`, not `needs: frontmatter`).

### A page doesn't see `collections` or site data

[`data`](../reference/steps/data.md) and [`collect`](../reference/steps/collect.md) publish scopes without emitting files. Make sure your downstream step lists **both** the page-carrying step and the scope-publishing step in `needs:`, for example:

```yaml title="bouze.yml"
render:
  needs: [permalink, collections]
  uses: liquid
```

### `sitemap`, `search`, or `redirects` files are missing from `_site/`

`sitemap`, `minisearch`, and `redirects` emit only their own generated files. Make sure `write` lists them in `needs:`:

```yaml title="bouze.yml"
write:
  needs: [links, search, sitemap, redirects]
  uses: write
```

## Front matter and data errors

### `frontmatter: <path>: required key 'title' is missing`

Your `frontmatter` step has `require: [title]`, and the named file has no `title` in its front matter, folder data, or site data. Add `title:` to the page (or exclude non-page files from `pages.inputs` or `match`).

### `folder data file '<path>' must contain a mapping`

Every non-empty data file consumed by `uses: data` with `scope: folder` must have a YAML/JSON/TOML object at its root (not a list). Put list-shaped data files (such as `.csv` or `_data/redirects.yml`) in `_data/` with `scope: site` instead, or exclude them from `folder-data.inputs`.

### `write: output '<path>' is produced by both '<file>' and '<file>'`

Two files have the same output path, for example `README.md` and `index.md` in one folder, or two pages with the same `permalink`. Rename one of the files, or set its `permalink`. `permalink: false` removes the page from the site.

### Draft or future post is missing from `bouze build`

Pages with `draft: true` or a `date:` later than the build clock are dropped during `bouze build` unless you pass `--drafts` (or set `future: true` for future-dated pages). `bouze serve` includes drafts by default.

## Liquid template errors

### HTML is escaped as `&lt;p&gt;...&lt;/p&gt;`

Bouze HTML-encodes `{{ ... }}` expressions in HTML files by default. Pass trusted HTML variables through `| raw`:

```liquid
{{ content | raw }}
{{ toc | toc: class: "toc" | raw }}
```

### Inline `{{ ... }}` in Markdown prose causes a Liquid error

`uses: liquid` protects Markdown **fenced code blocks** (` ``` ` / `~~~`) automatically, but not inline backtick spans in prose. Either wrap inline Liquid examples in `{% raw %}...{% endraw %}`, or add `liquid: false` to the page's front matter if the page needs no Liquid evaluation at all.

### A wrong variable name shows nothing

An undefined variable is empty, and the build gives no message. To stop the build for an undefined variable, set `strict: true` on the [`liquid`](../reference/steps/liquid.md) step:

```yaml title="bouze.yml"
render:
  needs: paginate
  uses: liquid
  with:
    strict: true
```

```text
error: liquid: /_content/index.md(5,1): undefined variable 'titel'
```

`strict` has no effect on [layouts](layouts.md), and it does not report a wrong filter name: `{{ title | upcas }}` shows the title without a change.

## Markdown and code-check errors

### `markdown: <path>(<line>): formula: unknown command '...'`

Bouze cannot read the formula in this line. Correct the command. If the text is a price, write `\$` in place of `$`.

### `markdown: <path>(<line>): formula: the block is not closed by a line that ends with $$`

This line starts a formula with `$$`, but no line after it ends with `$$`. Write `$$` at the end of the formula. See [Blocks](diagrams-and-math.md#blocks).

### `check-markdown: <path>(<line>): unclosed code fence`

A fenced code block (` ``` ` or `~~~`) was opened without a matching closing fence. If you need to show a Markdown code block inside a code block, use four backticks (```` ````markdown ````) for the outer fence.

### `check-code: <path>: invalid yaml/json/toml fence`

[`check-code`](../reference/steps/check-code.md) parses every `yaml`/`yml`, `json`, and `toml` fence in HTML pages. Fix the syntax error in the snippet, or add `nocheck` after the language name (` ```yaml nocheck `) if the example is intentionally incomplete or pseudocode.

## Link checking and redirects

### `markdown: <path>: broken link '...'` or `<path>(line,column): broken link '...'`

The link leads to a `.md` file that does not exist or has no page. The address starts from the folder of the page, also for a link in an included file. Correct the link, or set [`broken-links`](../reference/configuration.md#markdown).

### `check-links: broken link '...'` or `broken anchor '#...'`

- Verify the target file is actually emitted by the build (for example, check that `redirects` or `search` is in `check-links`'s `needs:` if pages link to them).
- Verify [`headings`](../reference/steps/headings.md) runs before `links` if you link to heading `#fragments`.
- For relative `.md` links, make sure [`collect`](../reference/steps/collect.md) ran upstream of `markdown` so relative links are rewritten to their output URLs.

## Sitemap, feeds, and Git

### `step 'sitemap' needs 'site.url'` / `a feed needs absolute urls`

Add `site.url` to `bouze.yml` (or `url` to `_data/site.yml`):

```yaml title="bouze.yml"
site:
  url: https://example.com
```

### All pages show the same `page.updated` date in CI

CI runners default to shallow Git checkouts (`fetch-depth: 1`), so Git only sees the latest commit. Set `fetch-depth: 0` on `actions/checkout` so [`uses: git`](../reference/steps/git.md) reads full commit history.

## Related

- [CLI reference](../reference/cli.md)
- [Configuration (`bouze.yml`)](../reference/configuration.md)
- [Built-in steps reference](../reference/steps/index.md)
