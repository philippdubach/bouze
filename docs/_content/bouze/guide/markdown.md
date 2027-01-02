---
title: Markdown
description: CommonMark, GFM tables, alerts, custom asides, synced tabs, footnotes, relative link rewriting, and live examples rendered by Bouze.
---

Bouze has its own Markdown parser for CommonMark, the extensions of GitHub, and the extensions on this page. Every example on this page is rendered live during the build of this site.

## Configuration

Configure extensions under the top-level `markdown:` key in `bouze.yml`:

```yaml title="bouze.yml"
markdown:
  extensions: [pipetables, footnotes, tasklists, autolinks, alerts, customcontainers]
  aside:
    kinds: [note, tip, caution, danger]
  tabs:
    output: assets/tabs
  mermaid: true
  graphviz: true
  charts: true
  math:
    output: assets/math
```

See [Configuration: `markdown`](../reference/configuration.md#markdown) and the [`markdown` step reference](../reference/steps/markdown.md) for all options.

## Alerts and custom asides

Bouze supports both GitHub-style alert blockquotes (`> [!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]`, `[!CAUTION]`) and fenced custom containers (`:::note[Title]`):

> [!NOTE]
> GitHub-style alert blockquotes map cleanly to semantic `<aside class="aside aside--note">` elements without extra JavaScript.

:::tip[Custom title]
Use `:::tip[Title]`, `:::note`, `:::caution`, or `:::danger` when you want custom headings or multiple blocks inside a callout.
:::

An alert starts in the first line of a quote. The text after `[!NOTE]` is its title.

A title can contain Markdown. `{#id}` after the title of a `:::` aside gives it an id. Asides and alerts can be in a list, in a quote, or in a different aside. The outer aside has more colons than the inner one:

```markdown
- Build the site:

  ::::note[Use `--drafts`] {#drafts}
  Without this option, drafts are not in the output.

  :::tip
  `bouze serve` includes drafts.
  :::
  ::::
```

If the name of an aside is not in `kinds`, the page shows the first kind of the list. The build then gives a warning.

Customize the HTML element (`tag`), base CSS class (`class`), allowed `kinds`, and default `titles` under `markdown.aside` in `bouze.yml`.

## Synced tabs

Wrap tab panels in `::::tabs[GroupName]` and `:::tab[Label]` (use more colons on the outer `::::tabs` container than on the inner `:::tab` panels). Bouze emits `tabs.css` and `tabs.js` into `markdown.tabs.output` only when at least one page actually uses tabs:

::::tabs[Package]
:::tab[bouze.yml]
```yaml
site:
  url: https://sebastienros.github.io
  output: _site
```
:::
:::tab[Front matter (YAML)]
```yaml
title: Hello Bouze
tags: [blood, ssg]
```
:::
:::tab[Front matter (TOML)]
```toml
title = "Hello Bouze"
tags = ["blood", "ssg"]
```
:::
::::

Tabs with the same group name stay synchronized across pages in `localStorage`. Tabs can also be in a list, in a quote, or in an aside.

## Relative links to pages and assets

When an upstream [`collect`](../reference/steps/collect.md) step runs after [`permalink`](../reference/steps/permalink.md), you can link directly to sibling `.md` files and co-located assets using relative paths:

```markdown
Read the [Workflows guide](workflows.md#step-fields) or inspect [built-in steps](../reference/steps/index.md).
```

Bouze changes relative addresses in `href`, `src`, `srcset`, `poster`, and `data-src` into the addresses of the files in the output. The query and the fragment stay the same. The links then work in source viewers like GitHub and on the built website.

If a name contains a space, put the address in angle brackets, or write `%20`:

```markdown
![The harbor](<my photo.png>)
![The harbor](my%20photo.png)
```

The build gives a warning for a link to a `.md` file that does not exist. See [Links](../reference/steps/markdown.md#links).

## Diagrams, charts, and math

Bouze renders Mermaid diagrams, Graphviz DOT graphs, declarative YAML charts, and LaTeX-to-MathML equations directly at build time with zero Node.js or client-side JavaScript. See [Diagrams & math](diagrams-and-math.md) for live rendered examples and configuration.

## Code fences and syntax highlighting

Fenced code blocks preserve info-string metadata (`title="..."`, line ranges `{1,3-5}`, `ins={2}`, `del={3}`, `collapse={4-8}`, `showLineNumbers`) for the TextMate [`highlight`](../reference/steps/highlight.md) step. See [Syntax highlighting](syntax-highlighting.md) for examples.

## Tables, task lists, and footnotes

Standard GitHub Flavored Markdown features work out of the box:

- [x] CommonMark + GFM pipe tables and autolinks
- [x] Task lists and footnotes[^1]
- [x] Automatic heading IDs and `toc` metadata via [`uses: headings`](../reference/steps/headings.md)
- [x] Dual light/dark TextMate syntax highlighting via [`uses: highlight`](../reference/steps/highlight.md)

[^1]: Footnote definitions are collected cleanly at the bottom of the rendered article.

### Footnotes

```markdown
Water boils at 100 °C[^1].

[^1]: At sea level. A note can contain **Markdown**, formulas, and references to other notes.

    The next paragraphs of the note start with four spaces.
```

- The label is a number or a text. The page shows numbers in the order of the references.
- `[^label]` without a note stays text. A note without a reference is not on the page.
- If two notes have the same label, the page shows the first one, and the build gives a warning.
- The body of a shortcode cannot refer to the notes of the page.

## HTML

HTML in a page stays as it is, also `<script>`, `<style>`, and `<iframe>`:

```markdown
The video: <iframe src="https://example.com/embed/1" title="Video"></iframe>
```

Bouze does not remove HTML. Use only pages from persons that you trust.

## Validation with `check-markdown` and `check-code`

Add [`uses: check-markdown`](../reference/steps/check-markdown.md) before `markdown` to catch unclosed fenced code blocks, and [`uses: check-code`](../reference/steps/check-code.md) after `markdown` (before `highlight`) to validate every `json`, `yaml`/`yml`, and `toml` fence on every build. Add `nocheck` to a fence's info string if a snippet is intentionally incomplete.
