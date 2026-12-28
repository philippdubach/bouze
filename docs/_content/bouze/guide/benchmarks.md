---
title: Benchmarks
description: Measured build speed, CPU scaling, memory usage, and binary size — Bouze vs. Douze (C# Native AOT) vs. Hugo.
---

Bouze was benchmarked directly against [Douze](https://github.com/sebastienros/douze) `v0.7.0` (C# .NET 11 Native AOT with Satori GC) and Hugo `0.168.0+extended` across three suites: Zach Leatherman's Markdown blog benchmark, a TextMate-highlighted docs-heavy benchmark, and Douze's own full workflow benchmarks (`synthetic-4000` and `blog-2000`).

## Hardware and methodology

- **Machine:** Linux x86-64, 4 vCPUs (`Intel Xeon Platinum 8581C @ 2.10 GHz`), 15 GiB RAM.
- **Runs:** 3 clean builds per generator and scale (`--no-cache`, fresh output directory each run). Both fastest and median wall times are reported alongside median CPU time, core utilization, and peak RSS.
- **Binaries:**
  - **Bouze:** compiled from Blood `0.0.24` (`blood build -o bouze`) with bundled pure-Blood TextMate grammars and themes, stripped.
  - **Douze `v0.7.0` (C# AOT):** .NET 11 Native AOT release publish with Satori GC.
  - **Hugo:** `0.168.0+extended` Linux amd64 release binary.

## Binary size

<div class="bench-chart" role="img" aria-label="Stripped x86-64 binary size in MiB, smaller is better: Bouze 8.07 MiB, Hugo 59.68 MiB, Douze C# AOT 87.67 MiB">
  <p class="bench-title">Stripped Linux x86-64 executable size (smaller is better)</p>
  <div class="bench-row" data-generator="bouze"><span class="bench-label">Bouze (Blood)</span><span class="bench-bar" style="--value: 0.092"></span><span class="bench-value">8.07 MiB</span></div>
  <div class="bench-row" data-generator="hugo"><span class="bench-label">Hugo 0.168</span><span class="bench-bar" style="--value: 0.681"></span><span class="bench-value">59.68 MiB</span></div>
  <div class="bench-row" data-generator="douze"><span class="bench-label">Douze (C# AOT)</span><span class="bench-bar" style="--value: 1"></span><span class="bench-value">87.67 MiB</span></div>
</div>

| Generator | Exact size (bytes) | Size (MiB) | Relative |
| --- | --- | --- | --- |
| **Bouze (Blood)** | `8,464,800` | **8.07 MiB** | **1.0×** |
| Hugo `0.168.0+extended` | `62,578,816` | 59.68 MiB | 7.4× |
| Douze `v0.7.0` (C# Native AOT + Satori GC) | `91,926,240` | 87.67 MiB | 10.9× |

## Benchmark 1: Zach Leatherman's Markdown blog (250–4,000 posts)

Clean builds of Markdown blog posts with front matter, layouts, prev/next collection navigation, and output writing (`250` to `4,000` posts).

<div class="bench-chart" role="img" aria-label="4,000 Markdown posts median build time in seconds, lower is better: Bouze 0.375, Douze C# AOT 0.447, Hugo 0.770">
  <p class="bench-title">4,000 Markdown posts, clean build, median of 3 runs (lower is better)</p>
  <div class="bench-row" data-generator="bouze"><span class="bench-label">Bouze (Blood)</span><span class="bench-bar" style="--value: 0.487"></span><span class="bench-value">0.375 s</span></div>
  <div class="bench-row" data-generator="douze"><span class="bench-label">Douze (C# AOT)</span><span class="bench-bar" style="--value: 0.581"></span><span class="bench-value">0.447 s</span></div>
  <div class="bench-row" data-generator="hugo"><span class="bench-label">Hugo 0.168</span><span class="bench-bar" style="--value: 1"></span><span class="bench-value">0.770 s</span></div>
</div>

### Fastest wall time (seconds)

| Posts | Bouze (Blood) | Douze (C# AOT) | Hugo 0.168 |
| --- | --- | --- | --- |
| 250 | **0.024 s** | 0.087 s | 0.100 s |
| 500 | **0.045 s** | 0.120 s | 0.127 s |
| 1,000 | **0.086 s** | 0.144 s | 0.195 s |
| 2,000 | **0.148 s** | 0.314 s | 0.336 s |
| 4,000 | **0.374 s** | 0.400 s | 0.747 s |

### Median wall time (seconds)

| Posts | Bouze (Blood) | Douze (C# AOT) | Hugo 0.168 |
| --- | --- | --- | --- |
| 250 | **0.025 s** | 0.088 s | 0.102 s |
| 500 | **0.047 s** | 0.125 s | 0.136 s |
| 1,000 | **0.088 s** | 0.210 s | 0.214 s |
| 2,000 | **0.149 s** | 0.318 s | 0.342 s |
| 4,000 | **0.375 s** | 0.447 s | 0.770 s |

### Median peak RSS (MB)

| Posts | Bouze (Blood) | Douze (C# AOT) | Hugo 0.168 |
| --- | --- | --- | --- |
| 250 | **12.4 MB** | 96.6 MB | 61.4 MB |
| 500 | **18.4 MB** | 102.7 MB | 72.8 MB |
| 1,000 | **31.0 MB** | 112.8 MB | 90.2 MB |
| 2,000 | **56.2 MB** | 123.4 MB | 119.3 MB |
| 4,000 | **106.3 MB** | 166.1 MB | 184.3 MB |

## Benchmark 2: Docs-heavy site (1,000–16,000 pages)

Documentation pages combining Markdown prose, tables, headings + TOC extraction, full TextMate syntax highlighting (`tm-grammars` + `tm-themes` on both Bouze and Douze; Chroma on Hugo), sidebar navigation, and HTML layouts.

<div class="bench-chart" role="img" aria-label="16,000 docs-heavy pages fastest build time in seconds, lower is better: Douze C# AOT 7.122, Bouze 14.091, Hugo 24.811">
  <p class="bench-title">16,000 docs-heavy pages, clean build, fastest of 3 runs (lower is better)</p>
  <div class="bench-row" data-generator="bouze"><span class="bench-label">Bouze (Blood)</span><span class="bench-bar" style="--value: 0.568"></span><span class="bench-value">14.091 s</span></div>
  <div class="bench-row" data-generator="douze"><span class="bench-label">Douze (C# AOT)</span><span class="bench-bar" style="--value: 0.287"></span><span class="bench-value">7.122 s</span></div>
  <div class="bench-row" data-generator="hugo"><span class="bench-label">Hugo 0.168</span><span class="bench-bar" style="--value: 1"></span><span class="bench-value">24.811 s</span></div>
</div>

### Wall time (fastest / median)

| Pages | Bouze (Blood) | Douze (C# AOT) | Hugo 0.168 |
| --- | --- | --- | --- |
| 1,000 | 1.092 s / 1.114 s | **0.451 s** / 0.474 s | 1.368 s / 1.575 s |
| 4,000 | 3.700 s / 3.740 s | **1.594 s** / 1.983 s | 5.991 s / 6.229 s |
| 16,000 | 14.091 s / 15.298 s | **7.122 s** / 7.187 s | 24.811 s / 24.941 s |

### CPU time, core utilization, and peak RSS

| Pages | Bouze CPU (util) | Bouze RSS | Douze C# CPU (util) | Douze C# RSS | Hugo CPU (util) | Hugo RSS |
| --- | --- | --- | --- | --- | --- | --- |
| 1,000 | 4.000 s (3.59×) | **133.7 MB** | 1.526 s (3.22×) | 180.3 MB | 5.742 s (3.65×) | 365.8 MB |
| 4,000 | 14.035 s (3.75×) | **288.3 MB** | 5.704 s (2.88×) | 308.8 MB | 22.767 s (3.66×) | 1,197.4 MB |
| 16,000 | 57.315 s (3.75×) | 906.7 MB | 22.000 s (3.06×) | **802.3 MB** | 92.532 s (3.71×) | 3,942.6 MB |

## Benchmark 3: Full Douze workflow suites (`synthetic-4000`, `blog-2000`)

Douze's own full-pipeline suites exercise Liquid layouts, `render` partials, sidebar navigation filters (`nav_*`), pagination, taxonomy archives (`group_by`, `terms`), `related` posts, cached `excerpt`, `reading_time`, RSS/Atom/JSON feeds, links, sitemaps, and search indexing — verifying byte-for-byte HTML parity between Bouze and Douze `v0.7.0`.

<div class="bench-chart" role="img" aria-label="Full Douze workflow suites median build time in seconds, lower is better: synthetic-4000 Bouze 0.365 vs Douze 0.867; blog-2000 Bouze 0.352 vs Douze 0.475">
  <p class="bench-title">synthetic-4000 (4,301 output files), clean build, median of 3 runs (lower is better)</p>
  <div class="bench-row" data-generator="bouze"><span class="bench-label">Bouze (Blood)</span><span class="bench-bar" style="--value: 0.421"></span><span class="bench-value">0.365 s</span></div>
  <div class="bench-row" data-generator="douze"><span class="bench-label">Douze (C# AOT)</span><span class="bench-bar" style="--value: 1"></span><span class="bench-value">0.867 s</span></div>
  <p class="bench-title">blog-2000 (3,191 output files), clean build, median of 3 runs (lower is better)</p>
  <div class="bench-row" data-generator="bouze"><span class="bench-label">Bouze (Blood)</span><span class="bench-bar" style="--value: 0.741"></span><span class="bench-value">0.352 s</span></div>
  <div class="bench-row" data-generator="douze"><span class="bench-label">Douze (C# AOT)</span><span class="bench-bar" style="--value: 1"></span><span class="bench-value">0.475 s</span></div>
</div>

| Suite | Output files | Bouze wall (min / med) | Bouze CPU (util) | Bouze RSS | Douze wall (min / med) | Douze CPU (util) | Douze RSS |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `synthetic-4000` | 4,301 | **0.359 s** / **0.365 s** | 0.911 s (2.49×) | **143.3 MB** | 0.554 s / 0.867 s | 1.701 s (1.96×) | 259.2 MB |
| `blog-2000` | 3,191 | **0.321 s** / **0.352 s** | 0.580 s (1.65×) | **110.4 MB** | 0.349 s / 0.475 s | 0.959 s (2.02×) | 159.8 MB |

## Caveats and fair comparison notes

> [!NOTE]
> Both Bouze and Douze `v0.7.0` run full TextMate grammar and theme tokenization (`tm-grammars` + `tm-themes`), while Hugo runs Chroma. Bouze executes TextMate entirely in pure Blood with zero C/FFI regex dependencies — keeping the stripped executable to **8.07 MiB** (7.4× smaller than Hugo and 10.9× smaller than Douze C# Native AOT) and beating Hugo by **1.76×** with **4.3× less peak RAM** on 16,000 highlighted docs pages, while Douze's .NET regex engine remains ~2× faster on highlighting-dominated workloads. On Markdown blogs (`250–4,000` posts) and full Liquid/taxonomy/navigation workflow suites (`synthetic-4000`, `blog-2000`), Bouze leads both wall time and memory usage. Douze C# also ships an incremental disk cache (`BuildCache`) for sub-second rebuilds on subsequent runs, whereas Bouze runs full parallel builds from source every time.
