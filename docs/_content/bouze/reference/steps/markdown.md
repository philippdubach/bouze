---
title: markdown
description: Converts Markdown files to HTML with GFM extensions, asides, tabs, diagrams, charts, MathML, and relative link rewriting.
liquid: false
---

`uses: markdown` converts `.md` files to `.html`. Bouze has its own Markdown parser for CommonMark, the extensions of GitHub, and the extensions below. The options are in the top-level [`markdown:` section](../configuration.md#markdown) of `bouze.yml`.

| | |
| --- | --- |
| Shape | map (parallel) |
| Default `match` | `**/*.md` |
| Default workflow | yes, as `markdown` (after `render`, before `layout`) |

## What it does

For each matching non-binary file:

1. **Per-page opt-out** — if `markdown` resolves to `false` (front matter, folder data, or site data), the file remains untouched and keeps its `.md` path.
2. **Markdown and extensions** — handles:
   - CommonMark + GFM tables, task lists, strikethrough, and autolinks. HTML in the text stays as it is, also `<script>`, `<style>`, and `<iframe>`.
   - Footnotes (`[^id]` and `[^id]: ...`), numbered in the order of their first references and collected into a `<div class="footnotes">` block at the end of the page. The text in `{% markdown %}`, in `{% slot %}`, and in the body of a shortcode has its own notes and its own block. See [Footnotes](../../guide/markdown.md#footnotes).
   - Custom containers (`:::note[Title]`, `:::tip`, `:::caution`, `:::danger`) and GitHub alert blockquotes (`> [!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]`, `[!CAUTION]`).
   - Synced tabs (`::::tabs[Group]` / `:::tab[Label]`), injecting `tabs.css` and `tabs.js` once per page that uses tabs.
   - Inline SVG rendering for `mermaid` (`mermaid: true`), `dot`/`graphviz` (`graphviz: true`), and YAML `chart` (`charts: true`) fences.
   - Build-time LaTeX-to-MathML conversion for `$...$`, `$$...$$`, and `math` fences when `markdown.math` is enabled, injecting the math stylesheet once per page that uses math.
   - Code fence metadata preservation: info strings after the language (such as `title="bouze.yml" {1,3-5}`) are stored in `data-meta="..."` on `<code>` for downstream [check-code](check-code.md) and [highlight](highlight.md) steps.
3. **Relative link rewriting** — when an upstream [collect](collect.md) step published `collections:sources`, relative links to `.md` files and assets become the addresses of these files. See [Links](#links).
4. **Extension rename** — changes the virtual file path from `.md` to `.html` so downstream HTML steps (`headings`, `check-code`, `highlight`, `layout`, `links`) match it.
5. **Conditional asset emission** — if at least one page used tabs and `markdown.tabs.output` is set, emits `tabs.css` and `tabs.js`; if at least one page used math and `markdown.math.output` is set, emits `math.0257f140.css`, `stix-two-math.03f1adf3.woff2`, and `stix-two-math.LICENSE.txt`.

A Markdown page whose `permalink` produced a non-`.md` path (such as `/feed.xml`) is not matched by `**/*.md` and skips conversion automatically.

## Links

If a [collect](collect.md) step is before this step, `markdown` decodes each relative address, finds the file, and writes the address of the file in the output. The query and the fragment stay the same. Without a `collect` step, the addresses stay the same, and the build gives no message about broken links.

| In the page `_content/docs/a.md` | Result |
| --- | --- |
| `[x](b.md#install)` | `/docs/b/#install` |
| `[x](zürich.md)` | `/docs/z%C3%BCrich/` |
| `[x](<two words.md>)` or `[x](two%20words.md)` | `/docs/two%20words/` |
| `[x](c%23.md)` for the file `c#.md` | `/docs/c%23/` |
| `![x](<my photo.png>)` | `/docs/my%20photo.png` |
| `[x](plain.md)`, if `plain.md` has `markdown: false` | `/docs/plain/index.md` |

In HTML, the step changes `href`, `src`, `poster`, `data-src`, and each address in `srcset`. It also changes the HTML of tags, shortcodes, and included files. All addresses start from the folder of the page, also in an included file.

These addresses stay the same: paths from the root (`/a.png`), addresses with a scheme or a host (`mailto:`, `//host/a.png`), fragments (`#part`), folders (`../usage/`), and paths with a backslash.

### Broken links

A relative link to a `.md` file stays the same if the file does not exist or has no page. The build gives a warning:

```text
warn: markdown: /_content/docs/a.md: broken link 'none.md': '/_content/docs/none.md' does not exist
```

With [`broken-links: fail`](../configuration.md#markdown), the build stops:

```text
error: markdown: 1 broken link(s):
/_content/docs/a.md: broken link 'none.md': '/_content/docs/none.md' does not exist
```

For a link in a tag such as `{% markdown %}`, the message has the place of the tag if the page is an HTML page or has `markdown: false`, for example `/_content/b.html(4,1)`.

If the workflow has a [check-links](check-links.md) step, the `markdown` step gives no warning. `check-links` reports these links, and also links to images and other files that do not exist.

## Errors and warnings

The build stops if Bouze cannot read a formula, or if no line closes a formula block. The message has the line in the source file:

```text
error: markdown: /_content/a.md(9): formula: unknown command '\fracc'
/_content/a.md(14): formula: the block is not closed by a line that ends with $$
```

An aside with an unknown name and a second footnote with the same label give a warning:

```text
warn: markdown: /_content/a.md(5): unknown aside kind 'info'; rendered as 'note'
warn: markdown: /_content/a.md(12): a footnote before this one has the label '1', too; the page shows the first one
```

If the text is in a tag such as `{% markdown %}`, the message is from the [liquid](liquid.md) step and has the place of the tag.

## Options

The `markdown` step takes no `with:` options of its own — all rendering settings live under the top-level [`markdown:`](../configuration.md#markdown) section of `bouze.yml`.

## Example

```yaml title="bouze.yml"
markdown:
  extensions: [pipetables, footnotes, tasklists, autolinks, alerts, customcontainers]
  aside:
    kinds: [note, tip, caution, danger]
  tabs:
    output: assets/tabs
  math:
    output: assets/math
  mermaid: true
  graphviz: true
  charts: true

steps:
  pages:
    inputs: "_content/**"
    uses: frontmatter
  permalink:
    needs: pages
    uses: permalink
    with:
      root: _content
  collections:
    needs: permalink
    uses: collect
  render:
    needs: [permalink, collections]
    uses: liquid
  markdown:
    needs: render
    uses: markdown
  layout:
    needs: markdown
    uses: layout
  write:
    needs: layout
    uses: write
```

## Related

- [Markdown guide](../../guide/markdown.md)
- [Diagrams and math guide](../../guide/diagrams-and-math.md)
- [Configuration: `markdown`](../configuration.md#markdown)
- [check-markdown](check-markdown.md), [headings](headings.md), [highlight](highlight.md)
