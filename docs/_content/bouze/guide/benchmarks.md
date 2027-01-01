---
title: Benchmarks
description: Measured build speed, CPU scaling, memory usage, and binary size — Bouze vs. Douze (C# Native AOT) vs. Hugo.
---

Bouze was benchmarked directly against [Douze](https://github.com/sebastienros/douze) `v0.8.0` (C# .NET 11 Native AOT with Satori GC) and Hugo `0.174.0+extended` across three suites: Zach Leatherman's Markdown blog benchmark, a TextMate-highlighted docs-heavy benchmark, and Douze's own full workflow benchmarks (`synthetic-4000` and `blog-2000`).

## Hardware and methodology

- **Machine:** Linux x86-64, 4 vCPUs (`Intel Xeon @ 2.30 GHz`), 15 GiB RAM.
- **Runs:** 3 clean builds per generator and scale (`--no-cache`, fresh output directory each run). Both fastest and median wall times are reported alongside median CPU time, core utilization, and peak RSS.
- **Binaries:**
  - **Bouze:** compiled from Blood `0.0.30` (`blood build -o bouze`) with bundled pure-Blood TextMate grammars and themes, stripped.
  - **Douze `v0.8.0` (C# AOT):** .NET 11 Native AOT release publish with Satori GC.
  - **Hugo:** `0.174.0+extended` Linux amd64 release binary.

## Binary size

<div class="bench-chart" role="img" aria-label="Stripped x86-64 binary size in MiB, smaller is better: Bouze 7.74 MiB, Hugo 61.40 MiB, Douze C# AOT 91.72 MiB">
  <p class="bench-title">Stripped Linux x86-64 executable size (smaller is better)</p>
  <div class="bench-row" data-generator="bouze"><span class="bench-label">Bouze (Blood)</span><span class="bench-bar" style="--value: 0.084"></span><span class="bench-value">7.74 MiB</span></div>
  <div class="bench-row" data-generator="hugo"><span class="bench-label">Hugo 0.174</span><span class="bench-bar" style="--value: 0.669"></span><span class="bench-value">61.40 MiB</span></div>
  <div class="bench-row" data-generator="douze"><span class="bench-label">Douze (C# AOT)</span><span class="bench-bar" style="--value: 1"></span><span class="bench-value">91.72 MiB</span></div>
</div>

| Generator | Exact size (bytes) | Size (MiB) | Relative |
| --- | --- | --- | --- |
| **Bouze (Blood)** | `8,112,544` | **7.74 MiB** | **1.0×** |
| Hugo `0.174.0+extended` | `64,381,088` | 61.40 MiB | 7.9× |
| Douze `v0.8.0` (C# Native AOT + Satori GC) | `96,173,424` | 91.72 MiB | 11.9× |

## Benchmark 1: Zach Leatherman's Markdown blog (250–4,000 posts)

Clean builds of Markdown blog posts with front matter, layouts, prev/next collection navigation, and output writing (`250` to `4,000` posts).

<div class="bench-chart" role="img" aria-label="4,000 Markdown posts median build time in seconds, lower is better: Bouze 0.571, Douze C# AOT 1.010, Hugo 1.318">
  <p class="bench-title">4,000 Markdown posts, clean build, median of 3 runs (lower is better)</p>
  <div class="bench-row" data-generator="bouze"><span class="bench-label">Bouze (Blood)</span><span class="bench-bar" style="--value: 0.433"></span><span class="bench-value">0.571 s</span></div>
  <div class="bench-row" data-generator="douze"><span class="bench-label">Douze (C# AOT)</span><span class="bench-bar" style="--value: 0.766"></span><span class="bench-value">1.010 s</span></div>
  <div class="bench-row" data-generator="hugo"><span class="bench-label">Hugo 0.174</span><span class="bench-bar" style="--value: 1"></span><span class="bench-value">1.318 s</span></div>
</div>

### Fastest wall time (seconds)

| Posts | Bouze (Blood) | Douze (C# AOT) | Hugo 0.174 |
| --- | --- | --- | --- |
| 250 | **0.039 s** | 0.137 s | 0.140 s |
| 500 | **0.079 s** | 0.142 s | 0.212 s |
| 1,000 | **0.146 s** | 0.302 s | 0.364 s |
| 2,000 | **0.262 s** | 0.352 s | 0.626 s |
| 4,000 | **0.562 s** | 0.919 s | 1.296 s |

### Median wall time (seconds)

| Posts | Bouze (Blood) | Douze (C# AOT) | Hugo 0.174 |
| --- | --- | --- | --- |
| 250 | **0.043 s** | 0.228 s | 0.145 s |
| 500 | **0.079 s** | 0.159 s | 0.216 s |
| 1,000 | **0.153 s** | 0.388 s | 0.364 s |
| 2,000 | **0.286 s** | 0.375 s | 0.717 s |
| 4,000 | **0.571 s** | 1.010 s | 1.318 s |

### Median peak RSS (MB)

| Posts | Bouze (Blood) | Douze (C# AOT) | Hugo 0.174 |
| --- | --- | --- | --- |
| 250 | **11.3 MB** | 99.6 MB | 58.0 MB |
| 500 | **16.9 MB** | 106.4 MB | 65.4 MB |
| 1,000 | **27.1 MB** | 118.8 MB | 87.7 MB |
| 2,000 | **46.8 MB** | 129.0 MB | 118.3 MB |
| 4,000 | **86.7 MB** | 173.4 MB | 179.6 MB |

## Benchmark 2: Docs-heavy site (1,000–16,000 pages)

Documentation pages combining Markdown prose, tables, headings + TOC extraction, full TextMate syntax highlighting (`tm-grammars` + `tm-themes` on both Bouze and Douze; Chroma on Hugo), sidebar navigation, and HTML layouts.

<div class="bench-chart" role="img" aria-label="16,000 docs-heavy pages fastest build time in seconds, lower is better: Douze C# AOT 15.242, Bouze 32.215, Hugo 35.610">
  <p class="bench-title">16,000 docs-heavy pages, clean build, fastest of 3 runs (lower is better)</p>
  <div class="bench-row" data-generator="bouze"><span class="bench-label">Bouze (Blood)</span><span class="bench-bar" style="--value: 0.905"></span><span class="bench-value">32.215 s</span></div>
  <div class="bench-row" data-generator="douze"><span class="bench-label">Douze (C# AOT)</span><span class="bench-bar" style="--value: 0.428"></span><span class="bench-value">15.242 s</span></div>
  <div class="bench-row" data-generator="hugo"><span class="bench-label">Hugo 0.174</span><span class="bench-bar" style="--value: 1"></span><span class="bench-value">35.610 s</span></div>
</div>

### Wall time (fastest / median)

| Pages | Bouze (Blood) | Douze (C# AOT) | Hugo 0.174 |
| --- | --- | --- | --- |
| 1,000 | 2.189 s / 2.213 s | **0.902 s** / 1.421 s | 2.089 s / 2.112 s |
| 4,000 | 8.221 s / 8.245 s | **3.175 s** / 3.244 s | 8.048 s / 8.337 s |
| 16,000 | 32.215 s / 33.104 s | **15.242 s** / 15.286 s | 35.610 s / 36.688 s |

### CPU time, core utilization, and peak RSS

| Pages | Bouze CPU (util) | Bouze RSS | Douze C# CPU (util) | Douze C# RSS | Hugo CPU (util) | Hugo RSS |
| --- | --- | --- | --- | --- | --- | --- |
| 1,000 | 8.166 s (3.69×) | **133.7 MB** | 3.546 s (2.50×) | 190.2 MB | 7.521 s (3.56×) | 354.9 MB |
| 4,000 | 31.135 s (3.78×) | **330.4 MB** | 10.335 s (3.19×) | 332.6 MB | 29.573 s (3.55×) | 1,232.4 MB |
| 16,000 | 125.525 s (3.79×) | 1,109.4 MB | 42.915 s (2.81×) | **903.5 MB** | 133.262 s (3.63×) | 4,324.6 MB |

## Benchmark 3: Full Douze workflow suites (`synthetic-4000`, `blog-2000`)

Douze's own full-pipeline suites exercise Liquid layouts, `render` partials, sidebar navigation filters (`nav_*`), pagination, taxonomy archives (`group_by`, `terms`), `related` posts, cached `excerpt`, `reading_time`, RSS/Atom/JSON feeds, links, sitemaps, and search indexing — verifying byte-for-byte HTML parity between Bouze and Douze `v0.8.0`.

<div class="bench-chart" role="img" aria-label="Full Douze workflow suites median build time in seconds, lower is better: synthetic-4000 Bouze 0.641 vs Douze 1.083; blog-2000 Bouze 0.534 vs Douze 0.551">
  <p class="bench-title">synthetic-4000 (4,301 output files), clean build, median of 3 runs (lower is better)</p>
  <div class="bench-row" data-generator="bouze"><span class="bench-label">Bouze (Blood)</span><span class="bench-bar" style="--value: 0.592"></span><span class="bench-value">0.641 s</span></div>
  <div class="bench-row" data-generator="douze"><span class="bench-label">Douze (C# AOT)</span><span class="bench-bar" style="--value: 1"></span><span class="bench-value">1.083 s</span></div>
  <p class="bench-title">blog-2000 (3,191 output files), clean build, median of 3 runs (lower is better)</p>
  <div class="bench-row" data-generator="bouze"><span class="bench-label">Bouze (Blood)</span><span class="bench-bar" style="--value: 0.968"></span><span class="bench-value">0.534 s</span></div>
  <div class="bench-row" data-generator="douze"><span class="bench-label">Douze (C# AOT)</span><span class="bench-bar" style="--value: 1"></span><span class="bench-value">0.551 s</span></div>
</div>

| Suite | Output files | Bouze wall (min / med) | Bouze CPU (util) | Bouze RSS | Douze wall (min / med) | Douze CPU (util) | Douze RSS |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `synthetic-4000` | 4,301 | **0.559 s** / **0.641 s** | 1.527 s (2.38×) | **134.8 MB** | 0.826 s / 1.083 s | 2.582 s (2.38×) | 260.6 MB |
| `blog-2000` | 3,191 | **0.494 s** / **0.534 s** | 0.841 s (1.58×) | **100.9 MB** | 0.519 s / 0.551 s | 1.444 s (2.62×) | 171.2 MB |

## Caveats and fair comparison notes

> [!NOTE]
> Both Bouze and Douze `v0.8.0` run full TextMate grammar and theme tokenization (`tm-grammars` + `tm-themes`), while Hugo runs Chroma. Bouze executes TextMate entirely in pure Blood with zero C/FFI regex dependencies — keeping the stripped executable to **7.74 MiB** (7.9× smaller than Hugo and 11.9× smaller than Douze C# Native AOT) and beating Hugo by **1.11×** with **3.9× less peak RAM** on 16,000 highlighted docs pages, while Douze's .NET regex engine remains ~2.1× faster on highlighting-dominated workloads. On Markdown blogs (`250–4,000` posts, up to **1.77× faster than Douze** and **2.31× faster than Hugo** at 4,000 posts with half the peak RAM) and full Liquid/taxonomy/navigation workflow suites (`synthetic-4000`, `blog-2000`), Bouze leads both wall time and memory usage. Douze C# also ships an incremental disk cache (`BuildCache`) for sub-second rebuilds on subsequent runs, whereas Bouze runs full parallel builds from source every time.
