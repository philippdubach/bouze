---
title: Getting started
description: Install Blood, build Bouze from source, and preview your first site locally.
---

Bouze is written in pure Blood (`0.0.24`) and compiles directly to a standalone native binary on Linux (`x86-64`, `arm64`) and macOS (`arm64`).

## Prerequisites

- **Blood `0.0.24`** — installed via the official release archive or the repository's [setup-blood.sh](https://github.com/sebastienros/bouze/blob/main/scripts/setup-blood.sh) script.
- **Clang** — used as the native linker by Blood (`sudo apt-get install clang` on Ubuntu/Debian; Xcode Command Line Tools on macOS).
- **Git** — optional, used by the `git` step when reading commit timestamps and contributor history.

## Install Blood and build Bouze

::::tabs[Setup]
:::tab[Linux / macOS]
```bash
git clone https://github.com/sebastienros/bouze.git
cd bouze

# Install pinned Blood 0.0.24 with SHA-256 verification
./scripts/setup-blood.sh
export PATH="$HOME/.blood/bin:$PATH"

# Verify, test, and build the native ./bouze binary
./scripts/build.sh
```
:::
:::tab[Manual blood commands]
```bash
blood pkg fetch
blood check
blood test
blood build -o ./bouze
./bouze --version
```
:::
::::

`./scripts/build.sh --docs` also builds this documentation site into `docs/_site/` as a full end-to-end verification.

## Create a minimal site

A Bouze site needs no configuration file to start. Put content in `_content/` and layouts in `_includes/`:

```text
my-site/
├── _content/
│   ├── index.md
│   └── about.md
└── _includes/
    └── base.html
```

Create `_includes/base.html`:

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>{{ title }}</title>
</head>
<body>
  <main>{{ content | raw }}</main>
</body>
</html>
```

Create `_content/index.md`:

```markdown
---
title: Hello from Bouze
layout: base.html
---

Welcome to my static site built with **Bouze**.
```

Build the site into `my-site/_site/`:

```bash
./bouze -s my-site
```

## Preview with the built-in server

Run `bouze serve` to build the site and serve the output directory over HTTP (including drafts by default):

```bash
./bouze serve -s my-site --port 8080
```

Or preview this documentation site directly from the Bouze repository:

```bash
./bouze serve -s docs --port 8080
# Open http://localhost:8080/bouze/
```

:::tip[Inspect the default workflow]
Run `./bouze -s my-site --print-workflow` to print the exact YAML workflow Bouze inferred for your site. You can save that output as `douze.yml` and customize individual steps whenever you outgrow the defaults.
:::

## Next steps

- Learn how steps and data scopes flow in [Workflows](workflows.md).
- Explore [Markdown](markdown.md) extensions and [Liquid templates](liquid.md).
- Configure automated builds in [GitHub Pages](github-pages.md).
