---
layout: post
title: "CodiMD Contribution: Slick Editing with Large Document"
category: [Programming]
tags: [JavaScript, OpenSourceContribution, PerformanceOptimization]
---

## Introduction

Writing documents is a vital process for a software engineer:
it not only records your work progress but also lets you express your thoughts
to others with the language and format of human beings. Taking
the history of man, we first use oral, then use writing on papers.
After the computer era, we write the documents by typing on keyboard with the help
of writing softwares, including Microsoft Word [^2].

As the emergence of Internet, we would like to write documents in
a collaborative way that we can get document render result at the moment we are
typing (called What You See Is What You Get, WYSIWYG [^3]) and
the same group of users can get the result almost at the same time while
they are editing the same document. As a result, there are plenty of 
projects served for this purpose, including CodiMD [^1]. CodiMD
is an open-source collaborative markdown notes that is well-known to the globe
for the simplicity of use: you solely type markdown and you will receive
a rich-text and format render to share to other users at the fly of editing.

Though CodiMD has been run for almost a decade, it still has some limitations
of rendering a large document with lagging of opening and editing. This blog
is to make the record of my contribution that we still can find the
optimizations that is benefitical to legacy system.

## Symptoms

I have a document that contains about 10k of nodes. While editing (especially
with IME), viewing, and switching mode on an Intel Core i5-3230M CPU, I always suffer with huge laggings.
Whereas for an Intel 7th CPU or Apple M1, I feel laggin much less or even none.

## Finding the Root Causes

I first suspect the lagging is related to the V8 engine, Chromium, or my 3rd Gen
Intel CPU. To locate the root causes, I need to profile the CodiMD document. For profiling
I use Flame Chart in Chrome DevTools Performance [^4]. After executing, I find
some main pitfalls:

1. Server-Side Authorship Span Merging & Compaction.
2. Client-Side Authorship Mapping & Marker Reconciliation.
3. Preview List Color Tag Styling.
4. Stripping Inline `on*` DOM Event Handlers.
5. Markdown Inline Regex Plugins.

All of them belong to a classic quadratic time complexity algorithm
problem. As my Intel Core 3rd CPU has relatively small L3
cache size, these issues make more pressure, thus all operations
lag more compared to my Intel Core 7th and Apple M1 CPU devices.

## Optimizations

To address these problems, I create a PR [^5] with the help
of Google Gemini as I have a little knowledge of Javascript.
The changes can be summarize as follows:

1. Exploit invariants you already have (`note.js` sorted spans early `break` + two-pointer compaction).
2. Don't hide `O(N)` work behind innocent-looking library APIs (CodeMirror's `posFromIndex`, `heightAtLine`,  `lineNo`; `Array.splice`; `markdown-it-regexp`'s `.slice()`; jQuery's `.find()` inside loops).
3. Precompute once & index with hash tables / binary search (`lineStarts[]` + binary search, `Map` for marker diffing, `Set` for `on*` event attributes and emoji names).

As the entire change is pretty long, you may see 
here: https://github.com/hackmdio/codimd/pull/1974/files.

## Benchmarks

### Environment

My benchmark environment depicts as follows:

- CPU: Intel(R) Core(TM) i5-3230M CPU @ 2.60GHz
  - L1d:                       64 KiB (2 instances)
  - L1i:                       64 KiB (2 instances)
  - L2:                        512 KiB (2 instances)
  - L3:                        3 MiB (1 instance)
- RAM: 16 GiB
- OS: Linux 7.0.0-48-generic
- browser: Chrome 143.0.7499.40 w/ Wayland

### Benchmark Results

As you can see, these optimizations provide a huge improvement
up to at least 10x on all viewing and editing actions on a 10k node document:

```
    +------------------------------+------------------------+---------+------------------------+------------   
    +-------------------------+-----------------------+-----------------------+                                
    | Scenario                     |          Wall (B -> A) | Speedup |    Max Freeze (B -> A) | Long Tasks    
    |    JS FuncCall (B -> A) |  recalcStyle (B -> A) | Layout+Shape (B -> A) |                                
    +==============================+========================+=========+========================+============   
    +=========================+=======================+=======================+                                
    | 00 Initial Load (?both)      | 46,970.5 -> 7,857.3 ms |   5.98x | 31,508.4 -> 3,106.6 ms |    17 -> 9
    |  34,457.6 -> 2,871.6 ms |      953.4 -> 74.1 ms |   2,277.8 -> 610.7 ms |
    | 01 Mode Switch (?v->?e->?b)* | 18,363.2 -> 1,535.5 ms |  11.96x |    9,933.5 -> 260.9 ms |    12 -> 4
    |       790.1 -> 115.2 ms |    3,300.6 -> 54.9 ms |    3,687.3 -> 86.9 ms |
    | 02 Scroll View (?view)       |  3,741.7 -> 3,331.7 ms |   1.12x |      582.2 -> 137.3 ms |     6 -> 3
    |     1,149.3 -> 248.0 ms |     142.4 -> 134.1 ms |     32.8 -> 275.5 ms^ |
    | 03 Scroll Edit (?edit)       |  6,181.7 -> 4,482.9 ms |   1.38x |      490.3 -> 146.9 ms |   39 -> 10
    |     1,818.8 -> 814.4 ms |     416.1 -> 270.8 ms |     386.9 -> 265.0 ms |
    | 04 Scroll Both Sync (?both)  |  8,708.0 -> 7,153.5 ms |   1.22x |      743.8 -> 103.1 ms |    38 -> 5
    |     1,940.7 -> 873.8 ms |     284.7 -> 296.0 ms |    306.8 -> 542.5 ms^ |
    | 05 Typing Edit (?edit)       |  5,265.2 -> 4,595.9 ms |   1.15x |      106.4 -> 101.8 ms |   18 -> 18
    |   1,992.5 -> 1,814.7 ms |       53.6 -> 41.3 ms |       84.9 -> 66.8 ms |
    | 06 Typing Both Sync (?both)  | 12,902.5 -> 8,759.0 ms |   1.47x |    1,239.8 -> 927.9 ms |   32 -> 42
    |   9,157.9 -> 4,343.0 ms |     86.5 -> 204.6 ms^ |    203.2 -> 604.6 ms^ |
    +------------------------------+------------------------+---------+------------------------+------------
    +-------------------------+-----------------------+-----------------------+
    | Total (7 Scenarios)          |      102.13 -> 37.72 s |   2.71x |                     -- |  162 -> 91 
    | 51.31 -> 11.08 s (4.6x) | 5.24 -> 1.08 s (4.9x) | 6.98 -> 2.45 s (2.9x) |
    +------------------------------+------------------------+---------+------------------------+------------
    +-------------------------+-----------------------+-----------------------+
    * 01 Mode Switch includes 1,200 ms fixed sleeps (2 x 600 ms); active work dropped 17,163.2 -> 335.5 ms
    (51.2x).
    ^ Expected content-visibility: auto trade-off: deferred first-visit layout on scroll; total session
    layout is 2.85x lower.
```

To test whether my optimizations affect other common usages, I
create more test cases, from 100 to 100k elements of each document, for benchmarking.
The performance comparison table shows at least about 10% of improvement:

```
    +--------------+--------------------------+---------+--------------------------+------------------------
    -+--------------------------+--------------------------+------------------------+
    | Tier (#doc)  |   7-Scen Active (B -> A) | Speedup |    Init Load 00 (B -> A) | Mode Switch 01 (B -> A)
    | Split Typing 06 (B -> A) |        Total JS (B -> A) |     Listeners (B -> A) |
    +==============+==========================+=========+==========================+========================
    =+==========================+==========================+========================+
    | 100 (XS)     |    6,227.8 -> 5,731.4 ms |   1.09x |    3,114.1 -> 2,995.2 ms |       520.7 -> 296.5 ms
    |        774.4 -> 659.9 ms |    2,490.3 -> 1,833.6 ms |      617 -> 267 (2.3x) |
    | 1,000 (S)    |    9,887.9 -> 6,790.2 ms |   1.46x |    4,562.4 -> 3,365.6 ms |     1,348.9 -> 351.2 ms
    |    1,653.2 -> 1,014.5 ms |    6,252.6 -> 2,886.1 ms |    2,057 -> 267 (7.7x) |
    | 10,000 (M)   |  53,743.4 -> 12,508.1 ms |   4.30x |   27,176.1 -> 6,446.2 ms |    12,294.6 -> 671.5 ms
    |   10,333.5 -> 2,627.9 ms |   49,145.1 -> 8,748.5 ms |   6,352 -> 267 (23.8x) |
    | 50,000 (L)   | 580,363.1 -> 68,916.3 ms |   8.42x | 366,707.2 -> 51,319.2 ms | 139,237.5 -> 2,223.6 ms
    |   49,124.7 -> 9,752.6 ms | 566,530.6 -> 63,135.8 ms | 30,555 -> 267 (114.4x) |
    | 100,000 (XL) |  DNF (>180s) -> 204.71 s |     inf |  TIMEOUT -> 171,956.9 ms |       DNF -> 5,355.0 ms
    |       DNF -> 18,357.5 ms |      DNF -> 194,943.2 ms |      DNF -> 251 (O(1)) |
    +--------------+--------------------------+---------+--------------------------+------------------------
    -+--------------------------+--------------------------+------------------------+
```

I also test on CJK IME typing, showing the performance gain of
my optimization at least twice:

```
    +-------------------------------+-------------------------+---------+----------------------+------------
    ---------+----------------+---------------------+----------------------+
    | Scenario (?both unless noted) |           Wall (B -> A) | Speedup | Preedit p95 (B -> A) | Max Freeze
    (B -> A) |    OT Ops/Char |    Mid/Tot Previews | Server Auth (B -> A) |
    +===============================+=========================+=========+======================+============
    =========+================+=====================+======================+
    | IME-01 ASCII Control (?edit)  |  12,139.9 -> 6,000.0 ms |   2.02x |                   -- |   213.3 ->
    190.8 ms | 1.00x -> 1.00x |          0/0 -> 0/0 |   5,301.7 -> 11.9 ms |
    | IME-02 ASCII Control (?both)  |  15,364.9 -> 7,614.4 ms |   2.02x |                   -- |   254.0 ->
    196.5 ms | 1.00x -> 1.00x |        0/31 -> 0/14 |   5,504.5 -> 12.5 ms |
    | IME-02 ZH-CN Pinyin           | 63,962.7 -> 20,812.9 ms |   3.07x |     117.2 -> 19.3 ms |   894.3 ->
    213.0 ms | 4.04x -> 0.37x |      127/133 -> 0/1 |   21,685.2 -> 4.4 ms |
    | IME-02 ZH-TW Zhuyin           | 39,718.4 -> 16,357.8 ms |   2.43x |     117.2 -> 20.1 ms |   319.4 ->
    198.7 ms | 3.21x -> 0.40x |        85/88 -> 0/1 |   12,828.5 -> 4.6 ms |
    | IME-02 JA Romaji-Kanji        | 44,384.4 -> 18,897.8 ms |   2.35x |     115.1 -> 16.7 ms |   291.5 ->
    236.6 ms | 2.61x -> 0.19x |        84/90 -> 0/3 |   14,806.2 -> 2.3 ms |
    | IME-02 KO 2-Set Hangul        | 33,188.2 -> 17,936.3 ms |   1.85x |     111.5 -> 19.9 ms |   774.3 ->
    323.1 ms | 2.50x -> 1.00x |       57/67 -> 0/14 |  10,730.8 -> 12.9 ms |
    | IME-03a Heading + ToC JA      | 65,020.3 -> 19,660.7 ms |   3.31x |     123.1 -> 24.1 ms |   914.1 ->
    244.0 ms | 2.61x -> 0.19x |        85/91 -> 0/3 |   15,459.9 -> 3.3 ms |
    | IME-03b Table Cell ZH-CN      | 52,541.5 -> 20,918.0 ms |   2.51x |     117.4 -> 19.3 ms |   930.3 ->
    205.9 ms | 4.04x -> 0.37x |      103/110 -> 0/2 |   17,573.5 -> 3.7 ms |
    | IME-03c Trigger Line KO       | 36,636.1 -> 16,104.9 ms |   2.27x |     115.0 -> 17.0 ms |   908.0 ->
    193.5 ms | 2.50x -> 1.00x |       56/67 -> 0/13 |   11,755.8 -> 9.6 ms |
    | IME-05a Concurrent OT JA      | 42,588.1 -> 19,442.0 ms |   2.19x |     114.5 -> 21.4 ms |   259.1 ->
    256.0 ms | 2.61x -> 0.19x |        85/90 -> 0/3 |   15,543.4 -> 7.7 ms |
    +-------------------------------+-------------------------+---------+----------------------+------------
    ---------+----------------+---------------------+----------------------+
    | Total (All 22 Scenarios)      |     791.71 -> 350.84 s* |   2.26x |  111-123 -> 16-24 ms |
                     -- |   2,992 -> 746 | 1,096/1299 -> 0/135 |     275.01 -> 0.18 s |
    +-------------------------------+-------------------------+---------+----------------------+------------
    ---------+----------------+---------------------+----------------------+
    * Includes ~195 s fixed human pacing sleeps across all 22 scenarios; active non-sleep time dropped
    ~596.7 -> ~155.8 s (3.83x).
```

### Ablation Study

The following table shows the performance gain of each solution, yielding for at most 1000x:

```
    +---------------------------------------------------+--------------------------------------------+------
    ---------------------------------------------+---------------+
    | Layer / Isolated Optimization                     | Measurement Basis                          |
    Target Metric (Before -> After)                   |          Gain |
    +===================================================+============================================+======
    =============================================+===============+
    | Stage 0 -> 1: Rendering, Layout, Authorship, Sync | Commit b1188a56 -> 05266422 (7 scens)      | Wall
    102.13 -> 37.72 s; Load freeze 31.5 -> 3.1 s | 2.71x / 10.1x |
    |   (Mode Switch active non-sleep subset)           | Commit b1188a56 -> 05266422 (Scen 01)      |
    Active work 17,163.2 -> 335.5 ms                  |         51.2x |
    | Stage 1 -> 2: + CJK IME (P0-P4) & Server O(A)     | Commit 05266422 -> 6c2fb292 (22 scens)     | Wall
    791.71 -> 350.84 s (Active 596.7 -> 155.8 s) | 2.26x / 3.83x |
    |   (Linux perf stat total CPU task-clock)          | Commit 05266422 -> 6c2fb292 (22 scens)     |
    Task-clock 1,142.18 -> 412.06 CPU-s               |         2.77x |
    +---------------------------------------------------+--------------------------------------------+------
    ---------------------------------------------+---------------+
    | P1 Alone: Server Authorship O(A^2) -> O(A)        | ASCII control (OT 1.00x->1.00x, P0 off)    |
    Server auth 5,301.7 -> 11.9 ms (?edit)            |        445.5x |
    | P1 Alone: Server Authorship O(A^2) -> O(A)        | 100-op randomized fuzz equivalence test    |
    Per-op O(A^2) vs O(A) Note.updateAuthorship       |   320.4x / op |
    | P0: IME OT Coalescing + Mid-Comp Preview Defer    | All 22 IME scenarios (network & renders)   | OT
    ops 2,992 -> 746; Mid-comp previews 1,096 -> 0 | 4.01x / -100% |
    | P0 + P1 Combined: Server Authorship Total         | All 22 IME scenarios (4.01x ops x P1)      |
    Server authorship CPU 275.01 -> 0.18 s            |      1,535.5x |
    +---------------------------------------------------+--------------------------------------------+------
    ---------------------------------------------+---------------+
    | P3a: Restore Native String.prototype.trim         | V8 CPU Profiler (IME-02 ZH-CN, u.trim)     |
    Global u.trim self-time 4,494.3 -> 0.0 ms         |    eliminated |
    | P3b: Sticky /y RegExp + Set Emoji Plugins         | V8 CPU Profiler (IME-02 ZH-CN, o.parse)    |
    markdown-it-regexp slice 1,686.2 -> 0.0 ms        |    eliminated |
    | P4: ScrollSpy Debounce + getBoundingClientRect    | V8 CPU Profiler (IME-03a Heading JA)       |
    getScrollHeight+offset 4,001.6 -> 0.0 ms          |    eliminated |
    +---------------------------------------------------+--------------------------------------------+------
    ---------------------------------------------+---------------+
    | Pre-PR Live Probe: viewportMargin+CV+Gutters      | In-memory A/B on live HackMD (3,487 lines) | Mode
    switch 13,543.6 -> 3,681.8 ms (?edit 6.17x)  |         3.68x |
    +---------------------------------------------------+--------------------------------------------+------
    ---------------------------------------------+---------------+

```

### Optimization Comparision Animation

The following animation shows the comparision of viewing and editing
between baseline and my optimization:

![Optimization Comparison Animation](/assets/videos/2026/12/22/golden-10k-side-by-side.webp]

For my optimization, it shows a smooth actions compared to baseline.

## Conclusion

In this post, I mention the symptoms of lagging when viewing and editing
on a sufficient large document on CodiMD.Though the lagging reacts
less or even none on modern system, it still has the rooms of optimization
as it is a composition of programming in CodiMD application, which
acts as a gold mine of optimization.

I also show benchmark results with at most 10x speedup of interaction
on a 10k element document with a comparison animation to show the
smoothness of applying my contribution.

Kindly leave your comments on contributing your document services.

## References

[^1]: https://github.com/hackmdio/codimd

[^2]: https://en.wikipedia.org/wiki/Microsoft_Word

[^3]: https://en.wikipedia.org/wiki/WYSIWYG

[^4]: https://developer.chrome.com/docs/devtools/performance/reference

[^5]: https://github.com/hackmdio/codimd/pull/1974
