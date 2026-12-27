# liquid

[![HOL Blood scan](https://img.shields.io/endpoint?url=https%3A%2F%2Fhol.org%2Fapi%2Fregistry%2Fbadges%2Fblood%2Fawesome-liquid)](https://hol.org/registry/blood-lang/awesome-liquid/trust)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](../../LICENSE)

A standalone, zero-dependency, zero-capability (`caps: []`) Liquid template engine written in pure [Blood](https://github.com/anomalyco/blood), modeled after [Fluid](https://github.com/sebastienros/fluid) and verified against the Golden Liquid test suite.

## Install

Add `liquid` directly from this repository using Blood's package manager:

```sh
blood pkg add github:sebastienros/bouze --path pkg/liquid
```

Or declare it in `package.blood`:

```blood
Package {
    name: "my_app"
    version: "0.1.0"
    deps: [
        Dep {
            name: "liquid"
            source: .Git {
                url: "https://github.com/sebastienros/bouze.git"
                path: "pkg/liquid"
                branch: "main"
            }
            caps: []
        }
    ]
}
```

## Quick Start

```blood
namespace my_app

pub fn greet() -> str fails { liquid.Error } {
    let data = liquid.Value.Object([
        liquid.Entry { key: "name", value: .Str("world") },
    ])
    liquid.render_str("Hello, {{ name | capitalize }}!", move data)?
}
```

### Reusable Parsed Templates, Options, Partials & Custom Filters

Parse once and render many times with full control over whitespace trimming, strictness, output encoding, resource budgets, partials, and custom filters:

```blood
namespace my_app

pub fn render_card() -> str fails { liquid.Error } {
    let tmpl = liquid.parse("Hello, {{ user.name }}!")?

    let opts = liquid.TemplateOptions.default()
    opts.encoder = .Html
    opts.strict_variables = true
    opts.max_steps = 10_000u64
    opts.max_output_size = 65_536u64

    let ctx = liquid.TemplateContext.with_options(move opts)
    ctx.set_value(
        "user",
        .Object([liquid.Entry { key: "name", value: .Str("<b>Ada</b>") }]),
    )
    liquid.render(tmpl, mut ctx)?
}
```

### Zero-Cost Host Embedding (`liquid.Host`)

Applications such as [Bouze](../../README.md) can provide a custom `shareable` layer for `liquid.Host` to supply zero-copy variable resolution, pre-parsed partial caches (`LoadedPartial.PlainText | Source | Parsed`), custom filters, output encoders, `on_assign` / `on_capture` / `on_undefined` hooks, and custom clocks/timezones across parallel worker threads. When unused, `Host.Default` compiles away via `@inline(always)`.

## Features

- **Zero dependencies & zero capabilities (`caps: []`):** Pure computation with no filesystem, network, process, or FFI access required at runtime.
- **Full Liquid language support:** `assign`, `capture`, `increment`, `decrement`, `echo`, `if`/`elsif`/`else`/`unless`, `case`/`when`, `for` (with `limit`, `offset`, `reversed`, `else`, `forloop`), `tablerow` (`tablerowloop`), `break`, `continue`, `cycle`, `include`, `render`, `raw`, `comment`, `liquid`, inline `#` comments, and greedy/non-greedy whitespace trimming (`{%-`, `-%}`, `{{-`, `-}}`).
- **Built-in filters:** O(1) enum-dispatched math (including `BigInt` overflow promotion), string/UTF-8, array, encoding (`escape`, `escape_once`, `url_encode`, `url_decode`, `base64_encode`, `base64_decode`, `base64_url_safe_*`), `default`, `raw`, and `date` (`strftime` + time zones).
- **Fluid-compatible options:** `ParserOptions` (`allow_liquid_tag`, `allow_parentheses`, `allow_trailing_question_mark`, `allow_string_escape_sequences`, `allow_functions`, `max_recursion_depth`, `track_statement_locations`, `TrimmingFlags`, `greedy`) and `TemplateOptions` (`strict_variables`, `strict_filters`, `max_steps`, `max_output_size`, `max_collection_size`, `max_recursion`, `encoder`, `time_zone`, `case_insensitive_keys`, globals).
- **Compliance test suites:** Passes **1,124 / 1,134** Golden Liquid test cases (`0` failures; 10 intentionally skipped matching Fluid's exact skip policy) plus ported Fluid compatibility suites and benchmarks.

## Running Tests

From the repository root (Blood `0.0.24`):

```sh
blood pkg fetch
blood test
```
