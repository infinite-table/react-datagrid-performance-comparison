# MUI X Data Grid vs AG Grid vs TanStack Table vs Infinite Table — benchmark report

- Run: `ci` · 2026-12-20T21:47:45.180Z
- MUI X Data Grid 9.20.0 · AG Grid 37.0.0 · TanStack Table 9.3.3 · Infinite Table 12.2.0
- 1,000,000 rows (data checksum `1000000:19e5eebe`) × 20 columns, identical data for every grid
- Chrome 136.0.7103.25 · headless · CPU throttling 1× · viewport 1400×1000
- 5 measured runs per grid per scenario (+1 warmup, discarded), interleaved, fresh browser context per run
- Linux 7.0.0-1018-aws x64 · Intel(R) Xeon(R) 6975P-C × 4
- Served from http://localhost:5560/
- Grid body: 757-758 px high, with the same number of rows in view in every grid (to get there, the setup made the boxes taller: MUI X +14 px, Infinite +22 px)

The "Infinite vs ..." columns compare Infinite Table with one other grid: the ratio of the medians (Infinite / other, so < 1 means Infinite has the lower value), its 95% bootstrap confidence interval, and the grid that does better. A grid is only named when the interval excludes 1; "≈" means no significant difference. When the other grid has zeros among its values (e.g. 0% blank samples) a ratio means nothing, so the difference of the medians (Infinite − other) and its interval are shown instead, and a grid is only named when that interval excludes 0.

# 1,000,000 rows

Scroll range - browsers cap element sizes (Chrome ~16.7M-33.5M px, depending on the version), so a grid has to map the scrollbar onto the rows when the content is taller than that. One that doesn't can't reach its last rows: its scrolling results are for the rows it can reach, and the same wheel gesture goes over fewer rows in it.

| | MUI X | AG Grid | TanStack | Infinite |
|---|---:|---:|---:|---:|
| Last row reachable with the scrollbar | **no** - stops at row 838,860 | yes (1,000,000) | **no** - stops at row 838,860 | yes (1,000,000) |
| Native scroll range | 33,553,620 px | 31,999,242 px | 33,553,632 px | 31,999,242 px |
| Content px per scrollbar px | 1.000 | 1.250 | 1.000 | 1.250 |

## mount - 1,000,000 rows

Mount the grid with all the rows (data already in memory). "Visible" = from setState to the end of the first frame committed with the whole viewport (first/last visible row and column) showing the right content. "Settled" = until the first frame committed after the grid's last DOM mutation. Memory = what the grid retains after GC: the JS heap and the ArrayBuffers it adds (after mount - before mount), plus all of the page's WebAssembly memory - nothing but a grid would use WebAssembly on these pages, so it is all the grid's, rows it copied before the mount included.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Time to first rows painted (lower is better) | 693 ms (±13.0) | 600 ms (±4.62) | 600 ms (±9.49) | 460 ms (±18.1) | 0.66 × (0.64–0.71) **Infinite** | 0.77 × (0.74–0.81) **Infinite** | 0.77 × (0.74–0.82) **Infinite** |
| Time until settled (lower is better) | 693 ms (±13.0) | 703 ms (±4.59) | 600 ms (±9.49) | 460 ms (±18.1) | 0.66 × (0.64–0.71) **Infinite** | 0.66 × (0.64–0.70) **Infinite** | 0.77 × (0.74–0.82) **Infinite** |
| Main thread: scripting (lower is better) | 680 ms (±13.0) | 577 ms (±4.60) | 590 ms (±9.50) | 434 ms (±17.8) | 0.64 × (0.62–0.68) **Infinite** | 0.75 × (0.73–0.80) **Infinite** | 0.74 × (0.71–0.78) **Infinite** |
| Main thread: layout (lower is better) | 4.53 ms (±0.50) | 6.54 ms (±0.66) | 4.00 ms (±0.41) | 4.60 ms (±0.07) | 1.02 × (0.85–1.05) ≈ | 0.70 × (0.63–0.82) **Infinite** | 1.15 × (0.96–1.23) ≈ |
| Main thread: style recalc (lower is better) | 4.29 ms (±0.04) | 10.0 ms (±0.10) | 1.38 ms (±0.17) | 9.16 ms (±0.19) | 2.13 × (2.08–2.20) **MUI X** | 0.91 × (0.89–0.94) **Infinite** | 6.62 × (5.36–7.22) **TanStack** |
| Main thread: all tasks (lower is better) | 696 ms (±13.2) | 609 ms (±5.55) | 602 ms (±9.52) | 490 ms (±14.8) | 0.70 × (0.68–0.74) **Infinite** | 0.81 × (0.78–0.84) **Infinite** | 0.81 × (0.78–0.85) **Infinite** |
| Memory retained by grid: total (lower is better) | 145 MB (±0.00) | 202 MB (±0.00) | 302 MB (±0.00) | 90.7 MB (±0.00) | 0.62 × (0.62–0.62) **Infinite** | 0.45 × (0.45–0.45) **Infinite** | 0.30 × (0.30–0.30) **Infinite** |
| JS heap retained by grid (lower is better) | 145 MB (±0.00) | 202 MB (±0.00) | 287 MB (±0.00) | 90.7 MB (±0.00) | 0.62 × (0.62–0.62) **Infinite** | 0.45 × (0.45–0.45) **Infinite** | 0.32 × (0.32–0.32) **Infinite** |
| ArrayBuffers retained by grid (lower is better) | 0.03 MB (±0.00) | 0.06 MB (±0.00) | 15.3 MB (±0.00) | 0.00 MB (±0.00) | 0.16 × (0.16–0.16) **Infinite** | 0.07 × (0.07–0.07) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| WebAssembly memory (lower is better) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| DOM elements in grid (lower is better) | 530 (±0.00) | 634 (±0.00) | 352 (±0.00) | 609 (±0.00) | 1.15 × (1.15–1.15) **MUI X** | 0.96 × (0.96–0.96) **Infinite** | 1.73 × (1.73–1.73) **TanStack** |

## sort-string - 1,000,000 rows

Click the "code" column header (string column, unique-ish values) three times - the first click sorts ascending (cold), the second one descending, and the third one removes the sort. Measured from pointerdown to the end of the first frame committed with all visible rows sorted - or, for the third click, back in the order of the data (and each row consistent: its cells belong to the same data row).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 3719 ms (±98.6) | 3231 ms (±96.0) | 4301 ms (±137) | 1459 ms (±26.3) | 0.39 × (0.38–0.41) **Infinite** | 0.45 × (0.42–0.47) **Infinite** | 0.34 × (0.33–0.36) **Infinite** |
| Ascending: click to settled (lower is better) | 3719 ms (±98.6) | 3231 ms (±96.0) | 4301 ms (±137) | 1465 ms (±25.1) | 0.39 × (0.38–0.42) **Infinite** | 0.45 × (0.43–0.47) **Infinite** | 0.34 × (0.33–0.36) **Infinite** |
| Descending: click to sorted rows painted (lower is better) | 3754 ms (±128) | 3174 ms (±54.1) | 4316 ms (±134) | 629 ms (±32.7) | 0.17 × (0.16–0.18) **Infinite** | 0.20 × (0.19–0.21) **Infinite** | 0.15 × (0.14–0.16) **Infinite** |
| Descending: click to settled (lower is better) | 3754 ms (±128) | 3174 ms (±54.1) | 4316 ms (±134) | 629 ms (±32.7) | 0.17 × (0.16–0.18) **Infinite** | 0.20 × (0.19–0.21) **Infinite** | 0.15 × (0.14–0.16) **Infinite** |
| Unsort: click to unsorted rows painted (lower is better) | 371 ms (±3.75) | 174 ms (±4.46) | 12.7 ms (±0.41) | 350 ms (±30.9) | 0.94 × (0.87–1.09) ≈ | 2.01 × (1.86–2.33) **AG Grid** | 27.5 × (25.5–31.9) **TanStack** |
| Unsort: click to settled (lower is better) | 371 ms (±3.75) | 174 ms (±4.46) | 12.7 ms (±0.41) | 645 ms (±32.0) | 1.74 × (1.69–1.92) **MUI X** | 3.71 × (3.62–4.09) **AG Grid** | 50.8 × (49.3–56.0) **TanStack** |
| Ascending: main thread scripting (lower is better) | 3709 ms (±99.0) | 3220 ms (±95.9) | 4293 ms (±137) | 1444 ms (±26.3) | 0.39 × (0.38–0.41) **Infinite** | 0.45 × (0.42–0.46) **Infinite** | 0.34 × (0.32–0.35) **Infinite** |
| Descending: main thread scripting (lower is better) | 3745 ms (±128) | 3162 ms (±54.1) | 4309 ms (±134) | 615 ms (±31.7) | 0.16 × (0.15–0.18) **Infinite** | 0.19 × (0.18–0.21) **Infinite** | 0.14 × (0.14–0.15) **Infinite** |
| Unsort: main thread scripting (lower is better) | 358 ms (±4.11) | 162 ms (±4.72) | 4.46 ms (±0.17) | 336 ms (±29.8) | 0.94 × (0.88–1.09) ≈ | 2.07 × (1.93–2.41) **AG Grid** | 75.4 × (70.4–87.6) **TanStack** |

## sort-number - 1,000,000 rows

Click the "salary" column header (number column, unique-ish values) three times - the first click sorts ascending (cold), the second one descending, and the third one removes the sort. Measured from pointerdown to the end of the first frame committed with all visible rows sorted - or, for the third click, back in the order of the data (and each row consistent: its cells belong to the same data row).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 2092 ms (±116) | 3103 ms (±125) | 3546 ms (±137) | 551 ms (±22.1) | 0.26 × (0.24–0.28) **Infinite** | 0.18 × (0.17–0.19) **Infinite** | 0.16 × (0.14–0.17) **Infinite** |
| Ascending: click to settled (lower is better) | 2092 ms (±116) | 3103 ms (±125) | 3546 ms (±137) | 563 ms (±20.7) | 0.27 × (0.24–0.29) **Infinite** | 0.18 × (0.17–0.19) **Infinite** | 0.16 × (0.15–0.17) **Infinite** |
| Descending: click to sorted rows painted (lower is better) | 2841 ms (±154) | 3170 ms (±83.9) | 3526 ms (±151) | 542 ms (±17.3) | 0.19 × (0.18–0.21) **Infinite** | 0.17 × (0.16–0.18) **Infinite** | 0.15 × (0.14–0.16) **Infinite** |
| Descending: click to settled (lower is better) | 2841 ms (±154) | 3170 ms (±83.9) | 3526 ms (±151) | 542 ms (±17.3) | 0.19 × (0.18–0.21) **Infinite** | 0.17 × (0.16–0.18) **Infinite** | 0.15 × (0.14–0.16) **Infinite** |
| Unsort: click to unsorted rows painted (lower is better) | 380 ms (±21.8) | 168 ms (±3.07) | 13.5 ms (±1.23) | 349 ms (±36.0) | 0.92 × (0.80–1.06) ≈ | 2.07 × (1.80–2.38) **AG Grid** | 25.7 × (22.2–29.8) **TanStack** |
| Unsort: click to settled (lower is better) | 380 ms (±21.8) | 168 ms (±3.07) | 13.5 ms (±1.23) | 645 ms (±36.4) | 1.70 × (1.57–1.89) **MUI X** | 3.83 × (3.64–4.23) **AG Grid** | 47.6 × (43.2–55.2) **TanStack** |
| Ascending: main thread scripting (lower is better) | 2081 ms (±116) | 3086 ms (±125) | 3539 ms (±137) | 536 ms (±22.3) | 0.26 × (0.23–0.28) **Infinite** | 0.17 × (0.17–0.19) **Infinite** | 0.15 × (0.14–0.16) **Infinite** |
| Descending: main thread scripting (lower is better) | 2833 ms (±154) | 3158 ms (±84.0) | 3519 ms (±151) | 530 ms (±17.0) | 0.19 × (0.17–0.20) **Infinite** | 0.17 × (0.16–0.17) **Infinite** | 0.15 × (0.14–0.16) **Infinite** |
| Unsort: main thread scripting (lower is better) | 367 ms (±21.0) | 158 ms (±3.11) | 5.25 ms (±0.90) | 335 ms (±36.1) | 0.91 × (0.79–1.06) ≈ | 2.12 × (1.84–2.46) **AG Grid** | 63.8 × (49.3–77.9) **TanStack** |

## scroll-jump - 1,000,000 rows

Programmatic jumps to 10 far-away scroll positions (like dragging the scrollbar thumb). Measured from setting scrollTop to the end of the first frame committed with the first and last visible rows showing the right content, at the right position.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Jump to rows painted (median of jumps) (lower is better) | 20.4 ms (±0.50) | 30.5 ms (±0.65) | 10.9 ms (±0.28) | 30.4 ms (±0.28) | 1.49 × (1.45–1.55) **MUI X** | 1.00 × (0.96–1.03) ≈ | 2.78 × (2.66–2.85) **TanStack** |
| Jump to rows painted (worst jump) (lower is better) | 42.5 ms (±1.49) | 66.8 ms (±1.83) | 28.8 ms (±1.87) | 49.3 ms (±3.91) | 1.16 × (1.11–1.34) **MUI X** | 0.74 × (0.68–0.85) **Infinite** | 1.71 × (1.53–1.98) **TanStack** |
| Jump to settled (median of jumps) (lower is better) | 20.4 ms (±0.50) | 30.5 ms (±0.65) | 10.9 ms (±0.28) | 30.4 ms (±0.28) | 1.49 × (1.45–1.55) **MUI X** | 1.00 × (0.96–1.03) ≈ | 2.78 × (2.66–2.85) **TanStack** |
| Main thread scripting (all jumps) (lower is better) | 144 ms (±3.61) | 229 ms (±3.88) | 72.8 ms (±0.46) | 193 ms (±5.41) | 1.34 × (1.30–1.42) **MUI X** | 0.84 × (0.81–0.88) **Infinite** | 2.65 × (2.57–2.76) **TanStack** |

## scroll-vertical - 1,000,000 rows

Wheel-scroll down 24000px at 8000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 50.3 % (±0.06) | 50.3 % (±0.08) | 100 % (±23.0) | 62.2 % (±0.72) | 1.24 × (1.23–1.26) **Infinite** | 1.24 × (1.23–1.26) **Infinite** | 0.62 × (0.62–1.24) ≈ |
| Frames presented without main-thread update (lower is better) | 49.4 % (±0.06) | 49.4 % (±0.07) | 0.00 % (±22.8) | 37.8 % (±1.04) | 0.76 × (0.72–0.77) **Infinite** | 0.76 × (0.72–0.77) **Infinite** | +37.8 (-11.7 to +38.2) ≈ |
| Frames dropped (lower is better) | 0.28 % (±0.12) | 0.28 % (±0.00) | 0.00 % (±0.18) | 0.00 % (±0.38) | 0.00 × (0.00–3.05) ≈ | 0.00 × (0.00–3.05) ≈ | 0.00 (-0.38 to +0.84) ≈ |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.14) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 57.1 fps (±0.65) | 0.95 × (0.95–0.97) **MUI X** | 0.95 × (0.95–0.97) **AG Grid** | 0.95 × (0.95–0.97) **TanStack** |
| p95 rAF frame interval (lower is better) | 16.7 ms (±0.05) | 16.7 ms (±0.04) | 16.8 ms (±0.04) | 16.8 ms (±0.04) | 1.01 × (1.00–1.01) ≈ | 1.01 × (1.00–1.01) ≈ | 1.00 × (0.99–1.01) ≈ |
| Worst rAF frame interval (lower is better) | 16.8 ms (±7.42) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 66.6 ms (±31.1) | 3.96 × (1.99–6.94) **MUI X** | 3.96 × (2.98–6.94) **AG Grid** | 3.96 × (2.98–6.94) **TanStack** |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.24) | 0.00 % (±0.00) | 0.00 % (±0.00) | 1.71 % (±0.80) | +1.71 (+1.17 to +3.39) **MUI X** | +1.71 (+1.66 to +3.39) **AG Grid** | +1.71 (+1.66 to +3.39) **TanStack** |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Main thread: scripting (lower is better) | 539 ms (±25.9) | 722 ms (±10.1) | 306 ms (±22.1) | 698 ms (±13.7) | 1.29 × (1.18–1.34) **MUI X** | 0.97 × (0.95–1.02) ≈ | 2.28 × (1.97–2.38) **TanStack** |
| Main thread: layout (lower is better) | 57.7 ms (±1.89) | 90.7 ms (±2.15) | 75.3 ms (±1.75) | 93.9 ms (±4.75) | 1.63 × (1.50–1.77) **MUI X** | 1.03 × (0.97–1.12) ≈ | 1.25 × (1.18–1.35) **TanStack** |
| Main thread: style recalc (lower is better) | 84.1 ms (±3.18) | 347 ms (±5.92) | 38.0 ms (±0.58) | 228 ms (±13.5) | 2.71 × (2.50–3.00) **MUI X** | 0.66 × (0.61–0.71) **Infinite** | 6.01 × (5.59–6.49) **TanStack** |
| Main thread: all tasks (lower is better) | 1325 ms (±36.8) | 1620 ms (±13.4) | 874 ms (±19.9) | 1558 ms (±92.4) | 1.18 × (1.09–1.30) **MUI X** | 0.96 × (0.92–1.07) ≈ | 1.78 × (1.69–1.98) **TanStack** |

## scroll-horizontal - 1,000,000 rows

Wheel-scroll right/left over all columns, 4 sweeps at 4000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 79.3 % (±5.45) | 100 % (±8.55) | 80.7 % (±8.72) | 88.1 % (±5.05) | 1.11 × (1.06–1.31) **Infinite** | 0.88 × (0.84–1.10) ≈ | 1.09 × (0.88–1.19) ≈ |
| Frames presented without main-thread update (lower is better) | 19.3 % (±5.43) | 0.00 % (±8.22) | 18.6 % (±8.41) | 11.9 % (±5.05) | 0.62 × (0.18–0.81) **Infinite** | +11.9 (-7.03 to +15.6) ≈ | -6.62 (-14.4 to +11.9) ≈ |
| Frames dropped (lower is better) | 1.32 % (±0.29) | 0.00 % (±0.44) | 0.70 % (±0.32) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 (-0.85 to 0.00) ≈ | -0.70 (-0.71 to 0.00) ≈ |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ |
| p95 rAF frame interval (lower is better) | 16.8 ms (±0.05) | 16.7 ms (±0.05) | 16.7 ms (±0.04) | 16.7 ms (±0.05) | 0.99 × (0.99–1.01) ≈ | 1.00 × (0.99–1.01) ≈ | 1.00 × (0.99–1.01) ≈ |
| Worst rAF frame interval (lower is better) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Main thread: scripting (lower is better) | 332 ms (±4.33) | 238 ms (±7.34) | 148 ms (±6.06) | 161 ms (±3.03) | 0.48 × (0.47–0.50) **Infinite** | 0.68 × (0.65–0.70) **Infinite** | 1.09 × (1.06–1.18) **TanStack** |
| Main thread: layout (lower is better) | 42.9 ms (±0.59) | 59.7 ms (±2.38) | 45.1 ms (±2.51) | 11.5 ms (±0.35) | 0.27 × (0.26–0.28) **Infinite** | 0.19 × (0.19–0.21) **Infinite** | 0.25 × (0.24–0.28) **Infinite** |
| Main thread: style recalc (lower is better) | 23.1 ms (±0.24) | 37.5 ms (±1.24) | 13.4 ms (±0.53) | 46.7 ms (±2.41) | 2.03 × (1.95–2.23) **MUI X** | 1.25 × (1.16–1.37) **AG Grid** | 3.48 × (3.34–3.83) **TanStack** |
| Main thread: all tasks (lower is better) | 710 ms (±5.90) | 693 ms (±8.37) | 394 ms (±15.2) | 487 ms (±5.73) | 0.69 × (0.68–0.70) **Infinite** | 0.70 × (0.69–0.72) **Infinite** | 1.24 × (1.19–1.33) **TanStack** |

## correctness-vertical - 1,000,000 rows

Same kind of vertical wheel gesture, faster (20000px/s). After every painted frame, samples points across the body and checks the cell there is the one that should be there for the current scroll position: "blank" = no cell, "wrong" = a cell for another row/column (stale content, or position lagging behind the scroll). This is the main thread's view of the frame; it reads layout, so it is never combined with the timing passes.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Blank samples (lower is better) | 0.00 % (±0.00) | 2.06 % (±0.64) | 2.28 % (±1.11) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Wrong/stale samples (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 63.1 % (±2.13) | +63.1 (+59.3 to +64.6) **MUI X** | +63.1 (+59.3 to +64.6) **AG Grid** | +63.1 (+59.3 to +64.6) **TanStack** |
| Frames with any blank/wrong sample (lower is better) | 0.00 % (±0.00) | 10.3 % (±3.20) | 11.4 % (±5.55) | 83.7 % (±1.41) | +83.7 (+82.6 to +86.0) **MUI X** | 8.13 × (5.77–11.5) **AG Grid** | 7.34 × (4.66–32.6) **TanStack** |
| Worst frame: correct samples (higher is better) | 100 % (±0.00) | 80.0 % (±0.00) | 80.0 % (±0.00) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **MUI X** | 0.00 × (0.00–0.00) **AG Grid** | 0.00 × (0.00–0.00) **TanStack** |

## correctness-horizontal - 1,000,000 rows

Same kind of horizontal wheel gesture. After every painted frame, samples points across the body and checks the cell there is the one that should be there for the current scroll position: "blank" = no cell, "wrong" = a cell for another row/column (stale content, or position lagging behind the scroll). This is the main thread's view of the frame; it reads layout, so it is never combined with the timing passes.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Blank samples (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Wrong/stale samples (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Frames with any blank/wrong sample (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Worst frame: correct samples (higher is better) | 100 % (±0.00) | 100 % (±0.00) | 100 % (±0.00) | 100 % (±0.00) | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ |

## visual-blank-vertical - 1,000,000 rows

Fast vertical wheel gesture (20000px/s) while recording what the compositor actually displays (CDP screencast). Each frame is checked for blank areas: vertical runs of the body with no text where rows should be. Unlike the correctness probe, this also catches the compositor scrolling ahead of the main thread. Screencast capture skips frames under load and adds overhead - compare the grids, not absolute numbers.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Captured frames with blank rows (lower is better) | 0.00 % (±0.00) | 30.0 % (±3.65) | 4.69 % (±3.16) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Blank body area (avg over frames) (lower is better) | 0.00 % (±0.00) | 12.6 % (±0.73) | 1.77 % (±1.27) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Worst frame: blank rows (lower is better) | 0.00 rows (±0.00) | 18.0 rows (±0.00) | 11.0 rows (±6.96) | 0.00 rows (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Captured frames (higher is better) | 65.0 (±0.45) | 50.0 (±1.52) | 64.0 (±0.89) | 71.0 (±1.00) | 1.09 × (1.08–1.11) **Infinite** | 1.42 × (1.39–1.51) **Infinite** | 1.11 × (1.08–1.13) **Infinite** |

## updates-low - 1,000,000 rows

Live updates, low frequency. The grid shows the rows in the order of the data. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 563 ms (±8.18) | 105 ms (±1.67) | 484 ms (±8.13) | 455 ms (±18.3) | 0.81 × (0.76–0.84) **Infinite** | 4.33 × (4.06–4.52) **AG Grid** | 0.94 × (0.88–0.98) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 686 ms (±18.9) | 118 ms (±0.43) | 709 ms (±15.2) | 580 ms (±24.1) | 0.85 × (0.78–0.89) **Infinite** | 4.92 × (4.65–5.17) **AG Grid** | 0.82 × (0.77–0.86) **Infinite** |
| Update to settled (median of updates) (lower is better) | 563 ms (±8.18) | 105 ms (±1.67) | 484 ms (±8.13) | 455 ms (±18.3) | 0.81 × (0.76–0.84) **Infinite** | 4.33 × (4.06–4.52) **AG Grid** | 0.94 × (0.88–0.98) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 3.01 ms (±0.23) | 3.32 ms (±0.30) | 3.82 ms (±0.35) | 2.51 ms (±0.13) | 0.83 × (0.74–0.93) **Infinite** | 0.76 × (0.72–0.92) **Infinite** | 0.66 × (0.55–0.73) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 2.01 ms (±0.08) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.24 ms (±0.04) | 0.12 × (0.10–0.14) **Infinite** | +0.24 (+0.20 to +0.29) **AG Grid** | +0.24 (+0.20 to +0.29) **TanStack** |
| Main thread: all tasks (all updates) (lower is better) | 2975 ms (±56.2) | 682 ms (±8.04) | 2687 ms (±35.4) | 2392 ms (±83.0) | 0.80 × (0.77–0.85) **Infinite** | 3.51 × (3.36–3.70) **AG Grid** | 0.89 × (0.85–0.94) **Infinite** |

## updates-low-sorted - 1,000,000 rows

Live updates, low frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 2332 ms (±39.1) | 4270 ms (±68.7) | 4637 ms (±96.1) | 557 ms (±14.4) | 0.24 × (0.23–0.25) **Infinite** | 0.13 × (0.13–0.14) **Infinite** | 0.12 × (0.12–0.13) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 2817 ms (±117) | 4375 ms (±68.3) | 4949 ms (±150) | 726 ms (±19.3) | 0.26 × (0.24–0.28) **Infinite** | 0.17 × (0.16–0.17) **Infinite** | 0.15 × (0.14–0.15) **Infinite** |
| Update to settled (median of updates) (lower is better) | 2332 ms (±39.1) | 4270 ms (±68.7) | 4637 ms (±96.1) | 557 ms (±14.4) | 0.24 × (0.23–0.25) **Infinite** | 0.13 × (0.13–0.14) **Infinite** | 0.12 × (0.12–0.13) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 5.25 ms (±0.20) | 4.13 ms (±0.15) | 6.66 ms (±0.32) | 9.23 ms (±4.70) | 1.76 × (1.66–3.77) **MUI X** | 2.23 × (2.13–4.80) **AG Grid** | 1.39 × (1.26–2.98) **TanStack** |
| Main thread: style recalc (all updates) (lower is better) | 12.2 ms (±5.22) | 10.5 ms (±0.47) | 4.83 ms (±0.31) | 0.26 ms (±0.02) | 0.02 × (0.01–0.03) **Infinite** | 0.03 × (0.02–0.03) **Infinite** | 0.05 × (0.05–0.06) **Infinite** |
| Main thread: all tasks (all updates) (lower is better) | 12460 ms (±207) | 21525 ms (±304) | 23487 ms (±905) | 2952 ms (±78.9) | 0.24 × (0.23–0.25) **Infinite** | 0.14 × (0.13–0.14) **Infinite** | 0.13 × (0.12–0.13) **Infinite** |

## updates-low-filtered - 1,000,000 rows

Live updates, low frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 681 ms (±7.07) | 235 ms (±3.98) | 1558 ms (±23.0) | 289 ms (±3.20) | 0.43 × (0.41–0.43) **Infinite** | 1.23 × (1.19–1.25) **AG Grid** | 0.19 × (0.18–0.19) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 819 ms (±11.2) | 268 ms (±7.33) | 1867 ms (±34.5) | 395 ms (±3.25) | 0.48 × (0.47–0.49) **Infinite** | 1.47 × (1.42–1.52) **AG Grid** | 0.21 × (0.20–0.22) **Infinite** |
| Update to settled (median of updates) (lower is better) | 681 ms (±7.07) | 235 ms (±3.98) | 1558 ms (±23.0) | 289 ms (±3.33) | 0.43 × (0.41–0.43) **Infinite** | 1.23 × (1.20–1.25) **AG Grid** | 0.19 × (0.18–0.19) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 3.91 ms (±0.06) | 4.45 ms (±0.22) | 3.82 ms (±0.44) | 4.35 ms (±0.23) | 1.11 × (1.08–1.22) **MUI X** | 0.98 × (0.90–1.09) ≈ | 1.14 × (0.94–1.27) ≈ |
| Main thread: style recalc (all updates) (lower is better) | 3.21 ms (±0.10) | 1.77 ms (±0.08) | 1.17 ms (±0.13) | 0.44 ms (±0.02) | 0.14 × (0.13–0.15) **Infinite** | 0.25 × (0.23–0.26) **Infinite** | 0.37 × (0.30–0.40) **Infinite** |
| Main thread: all tasks (all updates) (lower is better) | 3538 ms (±27.5) | 1298 ms (±12.2) | 7646 ms (±117) | 1563 ms (±10.6) | 0.44 × (0.43–0.45) **Infinite** | 1.20 × (1.19–1.22) **AG Grid** | 0.20 × (0.20–0.21) **Infinite** |

## updates-low-grouped - 1,000,000 rows

Live updates, low frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 1856 ms (±20.1) | 829 ms (±6.58) | 0.45 × (0.44–0.45) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 2649 ms (±214) | 1019 ms (±7.00) | 0.38 × (0.33–0.39) **Infinite** |
| Update to settled (median of updates) (lower is better) | 1856 ms (±20.1) | 829 ms (±6.58) | 0.45 × (0.44–0.45) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 2.01 ms (±0.14) | 1.53 ms (±0.05) | 0.76 × (0.66–0.79) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 0.00 ms (±0.00) | 0.33 ms (±0.04) | +0.33 (+0.31 to +0.40) **TanStack** |
| Main thread: all tasks (all updates) (lower is better) | 10356 ms (±461) | 4356 ms (±192) | 0.42 × (0.38–0.45) **Infinite** |

## updates-high - 1,000,000 rows

Live updates, high frequency. The grid shows the rows in the order of the data. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 1239 ms (±142) | 149 ms (±22.7) | 645 ms (±69.8) | 486 ms (±110) | 0.39 × (0.27–0.52) **Infinite** | 3.26 × (2.23–3.95) **AG Grid** | 0.75 × (0.49–0.91) **Infinite** |
| Update delay, p95 (lower is better) | 331 ms (±5.16) | 92.0 ms (±0.94) | 625 ms (±9.02) | 354 ms (±24.9) | 1.07 × (0.97–1.16) ≈ | 3.85 × (3.47–4.16) **AG Grid** | 0.57 × (0.51–0.61) **Infinite** |
| Frames committed per second (higher is better) | 3.66 fps (±0.11) | 10.3 fps (±0.12) | 1.95 fps (±0.03) | 4.82 fps (±0.20) | 1.32 × (1.22–1.39) **Infinite** | 0.47 × (0.45–0.50) **AG Grid** | 2.48 × (2.38–2.64) **Infinite** |
| Gap between frames, p95 (lower is better) | 490 ms (±39.5) | 119 ms (±5.43) | 753 ms (±4.29) | 437 ms (±20.5) | 0.89 × (0.84–1.05) ≈ | 3.68 × (3.35–3.97) **AG Grid** | 0.58 × (0.55–0.63) **Infinite** |
| Longest gap between frames (lower is better) | 725 ms (±143) | 198 ms (±1.23) | 800 ms (±11.3) | 492 ms (±32.9) | 0.68 × (0.59–1.09) ≈ | 2.48 × (2.22–2.62) **AG Grid** | 0.62 × (0.55–0.65) **Infinite** |
| Long tasks: total blocking time (lower is better) | 4163 ms (±97.7) | 1975 ms (±31.5) | 4130 ms (±74.8) | 3793 ms (±115) | 0.91 × (0.86–0.96) **Infinite** | 1.92 × (1.82–1.99) **AG Grid** | 0.92 × (0.86–0.93) **Infinite** |
| Main thread: layout (lower is better) | 5.27 ms (±0.24) | 23.1 ms (±0.41) | 6.30 ms (±0.15) | 5.55 ms (±0.20) | 1.05 × (0.98–1.14) ≈ | 0.24 × (0.23–0.25) **Infinite** | 0.88 × (0.84–0.93) **Infinite** |
| Main thread: style recalc (lower is better) | 3.18 ms (±0.19) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.19 ms (±0.01) | 0.06 × (0.06–0.07) **Infinite** | +0.19 (+0.18 to +0.20) **AG Grid** | +0.19 (+0.18 to +0.20) **TanStack** |
| Main thread: all tasks (lower is better) | 5230 ms (±140) | 4122 ms (±24.1) | 4641 ms (±68.9) | 4467 ms (±109) | 0.85 × (0.83–0.91) **Infinite** | 1.08 × (1.05–1.11) **AG Grid** | 0.96 × (0.93–0.99) **Infinite** |

## updates-high-sorted - 1,000,000 rows

Live updates, high frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 2439 ms (±806) | 7461 ms (±593) | 4735 ms (±394) | 637 ms (±176) | 0.26 × (0.15–0.38) **Infinite** | 0.09 × (0.07–0.12) **Infinite** | 0.13 × (0.11–0.20) **Infinite** |
| Update delay, p95 (lower is better) | 1869 ms (±63.1) | 3875 ms (±161) | 4320 ms (±134) | 575 ms (±29.3) | 0.31 × (0.30–0.34) **Infinite** | 0.15 × (0.14–0.17) **Infinite** | 0.13 × (0.13–0.15) **Infinite** |
| Frames committed per second (higher is better) | 0.93 fps (±0.04) | 0.26 fps (±0.01) | 0.23 fps (±0.01) | 2.87 fps (±0.14) | 3.07 × (2.75–3.35) **Infinite** | 11.0 × (9.85–12.1) **Infinite** | 12.5 × (11.1–13.4) **Infinite** |
| Gap between frames, p95 (lower is better) | 2042 ms (±44.6) | 7317 ms (±427) | 4645 ms (±164) | 693 ms (±30.0) | 0.34 × (0.32–0.36) **Infinite** | 0.09 × (0.09–0.10) **Infinite** | 0.15 × (0.14–0.16) **Infinite** |
| Longest gap between frames (lower is better) | 2055 ms (±48.7) | 7718 ms (±460) | 4677 ms (±161) | 737 ms (±39.4) | 0.36 × (0.34–0.39) **Infinite** | 0.10 × (0.09–0.11) **Infinite** | 0.16 × (0.15–0.18) **Infinite** |
| Long tasks: total blocking time (lower is better) | 6068 ms (±760) | 11254 ms (±600) | 8600 ms (±394) | 4144 ms (±147) | 0.68 × (0.54–0.72) **Infinite** | 0.37 × (0.33–0.39) **Infinite** | 0.48 × (0.45–0.51) **Infinite** |
| Main thread: layout (lower is better) | 3.79 ms (±0.48) | 2.66 ms (±0.31) | 3.36 ms (±0.21) | 14.1 ms (±0.72) | 3.73 × (2.94–3.87) **MUI X** | 5.32 × (4.56–6.33) **AG Grid** | 4.21 × (3.55–4.34) **TanStack** |
| Main thread: style recalc (lower is better) | 7.27 ms (±0.99) | 6.82 ms (±0.85) | 2.43 ms (±0.14) | 0.21 ms (±0.02) | 0.03 × (0.02–0.03) **Infinite** | 0.03 × (0.03–0.04) **Infinite** | 0.09 × (0.07–0.10) **Infinite** |
| Main thread: all tasks (lower is better) | 6466 ms (±804) | 11442 ms (±593) | 8716 ms (±394) | 4626 ms (±172) | 0.72 × (0.56–0.76) **Infinite** | 0.40 × (0.37–0.43) **Infinite** | 0.53 × (0.50–0.57) **Infinite** |

## updates-high-filtered - 1,000,000 rows

Live updates, high frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 824 ms (±47.3) | 348 ms (±32.2) | 1626 ms (±70.7) | 438 ms (±78.1) | 0.53 × (0.36–0.61) **Infinite** | 1.26 × (0.85–1.48) ≈ | 0.27 × (0.18–0.30) **Infinite** |
| Update delay, p95 (lower is better) | 661 ms (±7.65) | 216 ms (±2.58) | 1610 ms (±47.7) | 276 ms (±12.6) | 0.42 × (0.40–0.44) **Infinite** | 1.28 × (1.21–1.36) **AG Grid** | 0.17 × (0.16–0.18) **Infinite** |
| Frames committed per second (higher is better) | 2.25 fps (±0.10) | 4.39 fps (±0.03) | 0.71 fps (±0.01) | 5.88 fps (±0.24) | 2.61 × (2.56–2.88) **Infinite** | 1.34 × (1.32–1.46) **Infinite** | 8.25 × (8.07–8.99) **Infinite** |
| Gap between frames, p95 (lower is better) | 750 ms (±7.52) | 262 ms (±2.98) | 1773 ms (±43.3) | 347 ms (±7.86) | 0.46 × (0.46–0.48) **Infinite** | 1.32 × (1.29–1.38) **AG Grid** | 0.20 × (0.19–0.21) **Infinite** |
| Longest gap between frames (lower is better) | 751 ms (±8.15) | 570 ms (±5.12) | 1820 ms (±50.8) | 395 ms (±12.4) | 0.53 × (0.51–0.55) **Infinite** | 0.69 × (0.67–0.72) **Infinite** | 0.22 × (0.21–0.23) **Infinite** |
| Long tasks: total blocking time (lower is better) | 4330 ms (±53.5) | 3355 ms (±31.3) | 5390 ms (±70.8) | 3528 ms (±55.0) | 0.81 × (0.79–0.83) **Infinite** | 1.05 × (1.02–1.07) **AG Grid** | 0.65 × (0.64–0.67) **Infinite** |
| Main thread: layout (lower is better) | 4.74 ms (±0.12) | 11.0 ms (±0.17) | 3.00 ms (±0.19) | 9.95 ms (±0.28) | 2.10 × (1.97–2.15) **MUI X** | 0.91 × (0.85–0.92) **Infinite** | 3.32 × (2.95–3.55) **TanStack** |
| Main thread: style recalc (lower is better) | 3.66 ms (±0.07) | 3.06 ms (±0.13) | 0.89 ms (±0.03) | 0.86 ms (±0.03) | 0.23 × (0.22–0.24) **Infinite** | 0.28 × (0.26–0.30) **Infinite** | 0.96 × (0.89–0.99) **Infinite** |
| Main thread: all tasks (lower is better) | 4880 ms (±101) | 4328 ms (±32.2) | 5608 ms (±70.7) | 4420 ms (±77.8) | 0.91 × (0.87–0.93) **Infinite** | 1.02 × (0.99–1.03) ≈ | 0.79 × (0.76–0.81) **Infinite** |

## updates-high-grouped - 1,000,000 rows

Live updates, high frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 3557 ms (±105) | 1475 ms (±50.9) | 0.41 × (0.39–0.44) **Infinite** |
| Update delay, p95 (lower is better) | 1869 ms (±36.2) | 825 ms (±11.8) | 0.44 × (0.42–0.45) **Infinite** |
| Frames committed per second (higher is better) | 0.53 fps (±0.01) | 1.82 fps (±0.14) | 3.43 × (3.10–3.79) **Infinite** |
| Gap between frames, p95 (lower is better) | 2048 ms (±30.1) | 1066 ms (±9.18) | 0.52 × (0.51–0.53) **Infinite** |
| Longest gap between frames (lower is better) | 2079 ms (±37.9) | 1116 ms (±12.6) | 0.54 × (0.52–0.54) **Infinite** |
| Long tasks: total blocking time (lower is better) | 7327 ms (±105) | 5116 ms (±50.8) | 0.70 × (0.68–0.71) **Infinite** |
| Main thread: layout (lower is better) | 1.64 ms (±0.24) | 1.70 ms (±0.05) | 1.04 × (0.79–1.09) ≈ |
| Main thread: style recalc (lower is better) | 0.00 ms (±0.00) | 0.20 ms (±0.04) | +0.20 (+0.16 to +0.25) **TanStack** |
| Main thread: all tasks (lower is better) | 7539 ms (±105) | 5457 ms (±50.9) | 0.72 × (0.71–0.74) **Infinite** |
