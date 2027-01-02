---
title: check-markdown
description: Scans Markdown files before conversion and fails the build on unclosed fenced code blocks.
liquid: false
---

`uses: check-markdown` checks Markdown files for unclosed fenced code blocks (` ``` ` and `~~~`) before [markdown](markdown.md) converts them to HTML. An unclosed fence silently swallows the rest of a page in CommonMark; placing `check-markdown` ahead of `markdown` catches the mistake immediately with the file path and opening line number.

Files pass through unchanged.

| | |
| --- | --- |
| Shape | map (parallel) |
| Default `match` | `**/*.md` |
| Default workflow | no |

## What it does

- Scans every matching non-binary Markdown file line by line in parallel.
- Tracks fenced code blocks opened with three or more backticks (`` ``` ``) or tildes (`~~~`) indented by up to 3 spaces, matching CommonMark closing-fence rules (same fence character, at least as many characters, trailing whitespace only).
- Fails the build if the end of a file is reached while still inside an open fence.

## Options

None. Use the standard step `match` field to restrict which `.md` files are checked.

## Errors

```text
error: check-markdown: /_content/guide/intro.md(42): unclosed code fence
error: check-markdown: /_content/guide/build.md: line 8 of the rendered Markdown: unclosed code fence
```

The line is the one that opens the fence. `(42)` is line 42 of the source file. If an include added lines, or if Liquid changed lines before the fence and after it, the message shows the line of the rendered Markdown. If an include has only one line and this line opens the fence, the message shows the line of the tag.

## Example

```yaml title="bouze.yml"
steps:
  pages:
    inputs: "_content/**"
    uses: frontmatter
  permalink:
    needs: pages
    uses: permalink
    with:
      root: _content
  render:
    needs: permalink
    uses: liquid
  check-markdown:
    needs: render
    uses: check-markdown
  markdown:
    needs: check-markdown
    uses: markdown
  write:
    needs: markdown
    uses: write
```

## Related

- [markdown](markdown.md)
- [check-code](check-code.md)
- [check-links](check-links.md)
- [Markdown guide](../../guide/markdown.md)
