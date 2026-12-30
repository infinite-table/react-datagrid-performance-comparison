# MUI X Data Grid vs AG Grid vs TanStack Table vs Infinite Table — benchmark report

- Run: `ci` · 2026-12-30T19:45:25.418Z
- MUI X Data Grid 9.20.0 · AG Grid 37.0.0 · TanStack Table 9.3.8 · Infinite Table 12.2.1
- 1,000,000 rows (data checksum `1000000:19e5eebe`) × 20 columns, identical data for every grid
- Chrome 136.0.7103.25 · headless · CPU throttling 1× · viewport 1400×1000
- 5 measured runs per grid per scenario (+1 warmup, discarded), interleaved, fresh browser context per run
- Linux 7.0.0-1020-azure x64 · AMD EPYC 9V74 80-Core Processor × 4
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
| Time to first rows painted (lower is better) | 838 ms (±14.5) | 774 ms (±18.1) | 381 ms (±7.03) | 433 ms (±34.7) | 0.52 × (0.49–0.58) **Infinite** | 0.56 × (0.53–0.63) **Infinite** | 1.14 × (1.10–1.30) **TanStack** |
| Time until settled (lower is better) | 838 ms (±14.5) | 876 ms (±29.5) | 381 ms (±7.03) | 488 ms (±24.8) | 0.58 × (0.53–0.62) **Infinite** | 0.56 × (0.52–0.60) **Infinite** | 1.28 × (1.19–1.36) **TanStack** |
| Main thread: scripting (lower is better) | 821 ms (±14.5) | 745 ms (±17.9) | 354 ms (±6.18) | 420 ms (±23.2) | 0.51 × (0.49–0.55) **Infinite** | 0.56 × (0.53–0.61) **Infinite** | 1.19 × (1.13–1.28) **TanStack** |
| Main thread: layout (lower is better) | 5.54 ms (±0.08) | 7.33 ms (±0.12) | 9.83 ms (±4.89) | 5.94 ms (±0.22) | 1.07 × (1.04–1.15) **MUI X** | 0.81 × (0.79–0.87) **Infinite** | 0.60 × (0.30–0.75) **Infinite** |
| Main thread: style recalc (lower is better) | 6.00 ms (±0.18) | 13.8 ms (±0.81) | 3.88 ms (±0.40) | 13.4 ms (±0.52) | 2.23 × (2.15–2.40) **MUI X** | 0.97 × (0.86–1.04) ≈ | 3.44 × (2.93–3.87) **TanStack** |
| Main thread: all tasks (lower is better) | 842 ms (±14.4) | 848 ms (±13.0) | 506 ms (±4.91) | 539 ms (±18.2) | 0.64 × (0.61–0.66) **Infinite** | 0.64 × (0.61–0.66) **Infinite** | 1.06 × (1.01–1.10) **TanStack** |
| Memory retained by grid: total (lower is better) | 145 MB (±0.00) | 202 MB (±0.01) | 137 MB (±0.00) | 75.8 MB (±0.51) | 0.52 × (0.52–0.53) **Infinite** | 0.38 × (0.38–0.38) **Infinite** | 0.55 × (0.55–0.56) **Infinite** |
| JS heap retained by grid (lower is better) | 145 MB (±0.00) | 202 MB (±0.01) | 122 MB (±0.00) | 75.8 MB (±0.51) | 0.52 × (0.52–0.53) **Infinite** | 0.38 × (0.38–0.38) **Infinite** | 0.62 × (0.62–0.63) **Infinite** |
| ArrayBuffers retained by grid (lower is better) | 0.03 MB (±0.00) | 0.06 MB (±0.00) | 15.3 MB (±0.00) | 0.00 MB (±0.00) | 0.16 × (0.16–0.16) **Infinite** | 0.07 × (0.07–0.07) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| WebAssembly memory (lower is better) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| DOM elements in grid (lower is better) | 530 (±0.00) | 634 (±0.00) | 352 (±0.00) | 609 (±0.00) | 1.15 × (1.15–1.15) **MUI X** | 0.96 × (0.96–0.96) **Infinite** | 1.73 × (1.73–1.73) **TanStack** |

## sort-string - 1,000,000 rows

Click the "code" column header (string column, unique-ish values) three times - the first click sorts ascending (cold), the second one descending, and the third one removes the sort. Measured from pointerdown to the end of the first frame committed with all visible rows sorted - or, for the third click, back in the order of the data (and each row consistent: its cells belong to the same data row).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 5172 ms (±121) | 3971 ms (±23.2) | 1642 ms (±9.86) | 1210 ms (±39.6) | 0.23 × (0.22–0.24) **Infinite** | 0.30 × (0.29–0.32) **Infinite** | 0.74 × (0.71–0.76) **Infinite** |
| Ascending: click to settled (lower is better) | 5172 ms (±121) | 3971 ms (±23.2) | 1642 ms (±9.86) | 1223 ms (±42.0) | 0.24 × (0.22–0.25) **Infinite** | 0.31 × (0.30–0.32) **Infinite** | 0.74 × (0.72–0.78) **Infinite** |
| Descending: click to sorted rows painted (lower is better) | 5299 ms (±30.4) | 3973 ms (±35.9) | 1698 ms (±20.8) | 636 ms (±112) | 0.12 × (0.10–0.15) **Infinite** | 0.16 × (0.13–0.20) **Infinite** | 0.37 × (0.30–0.47) **Infinite** |
| Descending: click to settled (lower is better) | 5299 ms (±30.4) | 3973 ms (±35.9) | 1698 ms (±20.8) | 636 ms (±112) | 0.12 × (0.10–0.15) **Infinite** | 0.16 × (0.13–0.20) **Infinite** | 0.37 × (0.30–0.47) **Infinite** |
| Unsort: click to unsorted rows painted (lower is better) | 490 ms (±19.6) | 182 ms (±6.25) | 15.9 ms (±0.45) | 52.4 ms (±1.70) | 0.11 × (0.10–0.11) **Infinite** | 0.29 × (0.27–0.30) **Infinite** | 3.29 × (3.08–3.40) **TanStack** |
| Unsort: click to settled (lower is better) | 490 ms (±19.6) | 182 ms (±6.25) | 15.9 ms (±0.45) | 278 ms (±0.70) | 0.57 × (0.53–0.59) **Infinite** | 1.53 × (1.47–1.59) **AG Grid** | 17.5 × (16.8–17.9) **TanStack** |
| Ascending: main thread scripting (lower is better) | 5157 ms (±121) | 3956 ms (±25.4) | 1631 ms (±10.1) | 1191 ms (±37.7) | 0.23 × (0.22–0.24) **Infinite** | 0.30 × (0.29–0.31) **Infinite** | 0.73 × (0.70–0.76) **Infinite** |
| Descending: main thread scripting (lower is better) | 5289 ms (±30.5) | 3956 ms (±35.8) | 1688 ms (±20.7) | 610 ms (±110) | 0.12 × (0.10–0.15) **Infinite** | 0.15 × (0.13–0.20) **Infinite** | 0.36 × (0.30–0.46) **Infinite** |
| Unsort: main thread scripting (lower is better) | 475 ms (±20.2) | 167 ms (±6.19) | 6.42 ms (±0.43) | 37.6 ms (±1.08) | 0.08 × (0.07–0.08) **Infinite** | 0.22 × (0.21–0.24) **Infinite** | 5.86 × (5.22–6.23) **TanStack** |

## sort-number - 1,000,000 rows

Click the "salary" column header (number column, unique-ish values) three times - the first click sorts ascending (cold), the second one descending, and the third one removes the sort. Measured from pointerdown to the end of the first frame committed with all visible rows sorted - or, for the third click, back in the order of the data (and each row consistent: its cells belong to the same data row).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 2491 ms (±68.4) | 3374 ms (±65.9) | 1256 ms (±7.62) | 600 ms (±13.6) | 0.24 × (0.23–0.25) **Infinite** | 0.18 × (0.17–0.18) **Infinite** | 0.48 × (0.47–0.50) **Infinite** |
| Ascending: click to settled (lower is better) | 2491 ms (±68.4) | 3374 ms (±65.9) | 1256 ms (±7.62) | 620 ms (±14.5) | 0.25 × (0.24–0.26) **Infinite** | 0.18 × (0.18–0.19) **Infinite** | 0.49 × (0.48–0.51) **Infinite** |
| Descending: click to sorted rows painted (lower is better) | 3510 ms (±137) | 3493 ms (±83.3) | 1160 ms (±31.1) | 622 ms (±12.3) | 0.18 × (0.16–0.18) **Infinite** | 0.18 × (0.17–0.18) **Infinite** | 0.54 × (0.51–0.54) **Infinite** |
| Descending: click to settled (lower is better) | 3510 ms (±137) | 3493 ms (±83.3) | 1160 ms (±31.1) | 622 ms (±12.3) | 0.18 × (0.16–0.18) **Infinite** | 0.18 × (0.17–0.18) **Infinite** | 0.54 × (0.51–0.54) **Infinite** |
| Unsort: click to unsorted rows painted (lower is better) | 482 ms (±38.9) | 182 ms (±3.76) | 15.2 ms (±0.70) | 56.6 ms (±5.40) | 0.12 × (0.10–0.14) **Infinite** | 0.31 × (0.30–0.37) **Infinite** | 3.71 × (3.33–4.42) **TanStack** |
| Unsort: click to settled (lower is better) | 482 ms (±38.9) | 182 ms (±3.76) | 15.2 ms (±0.70) | 279 ms (±7.43) | 0.58 × (0.51–0.61) **Infinite** | 1.53 × (1.50–1.62) **AG Grid** | 18.3 × (16.8–19.4) **TanStack** |
| Ascending: main thread scripting (lower is better) | 2476 ms (±68.2) | 3359 ms (±65.3) | 1246 ms (±7.57) | 580 ms (±14.0) | 0.23 × (0.22–0.24) **Infinite** | 0.17 × (0.17–0.18) **Infinite** | 0.47 × (0.46–0.49) **Infinite** |
| Descending: main thread scripting (lower is better) | 3500 ms (±138) | 3477 ms (±78.2) | 1145 ms (±28.0) | 601 ms (±13.6) | 0.17 × (0.16–0.18) **Infinite** | 0.17 × (0.16–0.18) **Infinite** | 0.53 × (0.50–0.53) **Infinite** |
| Unsort: main thread scripting (lower is better) | 465 ms (±40.5) | 167 ms (±3.58) | 6.19 ms (±0.57) | 42.5 ms (±5.89) | 0.09 × (0.08–0.11) **Infinite** | 0.25 × (0.23–0.32) **Infinite** | 6.86 × (5.54–8.62) **TanStack** |

## sort-value-getter - 1,000,000 rows

Click the "code" column header (string column computed with each grid's valueGetter / accessorFn, unique-ish values) three times - the first click sorts ascending (cold), the second one descending, and the third one removes the sort. Measured from pointerdown to the end of the first frame committed with all visible rows sorted - or, for the third click, back in the order of the data (and each row consistent: its cells belong to the same data row).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 4529 ms (±64.3) | 4093 ms (±80.3) | 1617 ms (±14.9) | 1216 ms (±38.1) | 0.27 × (0.25–0.27) **Infinite** | 0.30 × (0.28–0.30) **Infinite** | 0.75 × (0.71–0.76) **Infinite** |
| Ascending: click to settled (lower is better) | 4529 ms (±64.3) | 4093 ms (±80.3) | 1617 ms (±14.9) | 1229 ms (±41.2) | 0.27 × (0.25–0.28) **Infinite** | 0.30 × (0.28–0.31) **Infinite** | 0.76 × (0.71–0.78) **Infinite** |
| Descending: click to sorted rows painted (lower is better) | 4747 ms (±146) | 4169 ms (±128) | 1651 ms (±12.1) | 792 ms (±61.4) | 0.17 × (0.14–0.17) **Infinite** | 0.19 × (0.16–0.20) **Infinite** | 0.48 × (0.41–0.50) **Infinite** |
| Descending: click to settled (lower is better) | 4747 ms (±146) | 4169 ms (±128) | 1651 ms (±12.1) | 792 ms (±61.4) | 0.17 × (0.14–0.17) **Infinite** | 0.19 × (0.16–0.20) **Infinite** | 0.48 × (0.41–0.50) **Infinite** |
| Unsort: click to unsorted rows painted (lower is better) | 128 ms (±1.36) | 176 ms (±1.49) | 15.8 ms (±0.84) | 52.3 ms (±1.14) | 0.41 × (0.40–0.42) **Infinite** | 0.30 × (0.29–0.31) **Infinite** | 3.31 × (3.09–3.56) **TanStack** |
| Unsort: click to settled (lower is better) | 128 ms (±1.36) | 176 ms (±1.49) | 15.8 ms (±0.84) | 279 ms (±0.30) | 2.17 × (2.16–2.22) **MUI X** | 1.58 × (1.57–1.60) **AG Grid** | 17.6 × (16.5–19.0) **TanStack** |
| Ascending: main thread scripting (lower is better) | 4517 ms (±63.9) | 4076 ms (±79.5) | 1599 ms (±17.6) | 1193 ms (±36.9) | 0.26 × (0.25–0.27) **Infinite** | 0.29 × (0.28–0.30) **Infinite** | 0.75 × (0.70–0.77) **Infinite** |
| Descending: main thread scripting (lower is better) | 4736 ms (±146) | 4154 ms (±128) | 1638 ms (±12.5) | 769 ms (±60.8) | 0.16 × (0.14–0.17) **Infinite** | 0.19 × (0.16–0.19) **Infinite** | 0.47 × (0.40–0.49) **Infinite** |
| Unsort: main thread scripting (lower is better) | 110 ms (±2.02) | 161 ms (±1.41) | 6.86 ms (±0.65) | 37.8 ms (±0.90) | 0.34 × (0.34–0.36) **Infinite** | 0.23 × (0.23–0.24) **Infinite** | 5.50 × (5.33–6.71) **TanStack** |

## scroll-jump - 1,000,000 rows

Programmatic jumps to 10 far-away scroll positions (like dragging the scrollbar thumb). Measured from setting scrollTop to the end of the first frame committed with the first and last visible rows showing the right content, at the right position.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Jump to rows painted (median of jumps) (lower is better) | 27.5 ms (±0.89) | 43.6 ms (±1.06) | 15.0 ms (±0.37) | 43.5 ms (±0.89) | 1.58 × (1.48–1.66) **MUI X** | 1.00 × (0.97–1.05) ≈ | 2.90 × (2.88–3.09) **TanStack** |
| Jump to rows painted (worst jump) (lower is better) | 54.6 ms (±2.04) | 90.1 ms (±8.17) | 38.3 ms (±2.11) | 62.0 ms (±3.03) | 1.14 × (1.06–1.21) **MUI X** | 0.69 × (0.59–0.76) **Infinite** | 1.62 × (1.45–1.71) **TanStack** |
| Jump to settled (median of jumps) (lower is better) | 27.5 ms (±0.89) | 43.6 ms (±1.06) | 15.0 ms (±0.37) | 43.5 ms (±0.89) | 1.58 × (1.48–1.66) **MUI X** | 1.00 × (0.97–1.05) ≈ | 2.90 × (2.88–3.09) **TanStack** |
| Main thread scripting (all jumps) (lower is better) | 199 ms (±7.69) | 339 ms (±17.8) | 90.8 ms (±2.43) | 262 ms (±3.92) | 1.32 × (1.25–1.38) **MUI X** | 0.77 × (0.74–0.84) **Infinite** | 2.89 × (2.76–2.96) **TanStack** |

## scroll-vertical - 1,000,000 rows

Wheel-scroll down 24000px at 8000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 50.1 % (±0.35) | 49.0 % (±0.20) | 50.1 % (±0.16) | 67.1 % (±2.31) | 1.34 × (1.30–1.41) **Infinite** | 1.37 × (1.33–1.44) **Infinite** | 1.34 × (1.30–1.41) **Infinite** |
| Frames presented without main-thread update (lower is better) | 49.3 % (±0.35) | 48.4 % (±0.21) | 49.3 % (±0.16) | 32.9 % (±2.51) | 0.67 × (0.58–0.70) **Infinite** | 0.68 × (0.59–0.71) **Infinite** | 0.67 × (0.58–0.70) **Infinite** |
| Frames dropped (lower is better) | 0.55 % (±0.70) | 2.56 % (±0.39) | 0.55 % (±0.32) | 0.00 % (±0.27) | 0.00 × (0.00–1.10) ≈ | 0.00 × (0.00–0.24) **Infinite** | 0.00 × (0.00–1.10) ≈ |
| Main thread frame rate (rAF) (higher is better) | 59.7 fps (±0.80) | 57.4 fps (±0.43) | 59.7 fps (±0.37) | 51.6 fps (±2.03) | 0.86 × (0.82–0.91) **MUI X** | 0.90 × (0.85–0.94) **AG Grid** | 0.86 × (0.82–0.91) **TanStack** |
| p95 rAF frame interval (lower is better) | 16.7 ms (±0.04) | 16.8 ms (±0.00) | 16.7 ms (±0.05) | 33.3 ms (±9.06) | 1.99 × (1.01–2.00) **MUI X** | 1.98 × (1.00–1.99) ≈ | 1.99 × (1.00–2.00) **TanStack** |
| Worst rAF frame interval (lower is better) | 33.3 ms (±20.3) | 33.4 ms (±7.42) | 33.4 ms (±13.9) | 117 ms (±11.7) | 3.50 × (1.75–6.95) **MUI X** | 3.49 × (2.33–3.99) **AG Grid** | 3.49 × (2.33–6.95) **TanStack** |
| rAF intervals > 25ms (lower is better) | 0.54 % (±0.72) | 4.52 % (±0.64) | 0.54 % (±0.39) | 6.25 % (±1.73) | +5.71 (+3.18 to +8.01) **MUI X** | 1.38 × (0.92–2.08) ≈ | +5.71 (+3.63 to +8.01) **TanStack** |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Main thread: scripting (lower is better) | 727 ms (±46.1) | 1051 ms (±42.3) | 411 ms (±11.1) | 927 ms (±22.0) | 1.27 × (1.13–1.33) **MUI X** | 0.88 × (0.84–0.94) **Infinite** | 2.25 × (2.15–2.34) **TanStack** |
| Main thread: layout (lower is better) | 78.7 ms (±3.18) | 127 ms (±5.52) | 106 ms (±9.41) | 110 ms (±7.18) | 1.40 × (1.27–1.54) **MUI X** | 0.86 × (0.79–0.94) **Infinite** | 1.04 × (0.88–1.14) ≈ |
| Main thread: style recalc (lower is better) | 113 ms (±3.66) | 490 ms (±12.8) | 55.9 ms (±4.36) | 300 ms (±10.7) | 2.64 × (2.48–2.81) **MUI X** | 0.61 × (0.59–0.66) **Infinite** | 5.36 × (4.71–5.76) **TanStack** |
| Main thread: all tasks (lower is better) | 1741 ms (±91.2) | 2208 ms (±68.4) | 1048 ms (±35.2) | 2073 ms (±56.0) | 1.19 × (1.08–1.23) **MUI X** | 0.94 × (0.89–0.99) **Infinite** | 1.98 × (1.85–2.05) **TanStack** |

## scroll-horizontal - 1,000,000 rows

Wheel-scroll right/left over all columns, 4 sweeps at 4000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 58.0 % (±5.60) | 86.7 % (±6.99) | 80.3 % (±3.35) | 95.1 % (±5.96) | 1.64 × (1.31–1.85) **Infinite** | 1.10 × (0.97–1.27) ≈ | 1.19 × (1.05–1.31) **Infinite** |
| Frames presented without main-thread update (lower is better) | 40.5 % (±5.85) | 11.7 % (±6.70) | 19.0 % (±3.10) | 4.17 % (±6.08) | 0.10 × (0.09–0.44) **Infinite** | 0.36 × (0.18–1.34) ≈ | 0.22 × (0.16–0.83) **Infinite** |
| Frames dropped (lower is better) | 1.69 % (±0.37) | 1.56 % (±0.43) | 0.70 % (±0.25) | 0.00 % (±0.31) | 0.00 × (0.00–0.41) **Infinite** | 0.00 × (0.00–0.44) **Infinite** | 0.00 × (0.00–0.99) **Infinite** |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 1.00 × (1.00–1.00) **Infinite** | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ |
| p95 rAF frame interval (lower is better) | 16.7 ms (±0.00) | 16.7 ms (±0.04) | 16.7 ms (±0.05) | 16.7 ms (±0.04) | 1.00 × (1.00–1.01) ≈ | 1.00 × (0.99–1.01) ≈ | 1.00 × (0.99–1.01) ≈ |
| Worst rAF frame interval (lower is better) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Main thread: scripting (lower is better) | 396 ms (±8.36) | 282 ms (±8.41) | 153 ms (±3.35) | 187 ms (±8.27) | 0.47 × (0.44–0.50) **Infinite** | 0.66 × (0.62–0.70) **Infinite** | 1.22 × (1.14–1.30) **TanStack** |
| Main thread: layout (lower is better) | 49.4 ms (±1.06) | 69.9 ms (±0.84) | 49.3 ms (±0.85) | 12.3 ms (±0.50) | 0.25 × (0.23–0.26) **Infinite** | 0.18 × (0.17–0.18) **Infinite** | 0.25 × (0.24–0.27) **Infinite** |
| Main thread: style recalc (lower is better) | 26.5 ms (±0.60) | 47.5 ms (±0.64) | 14.4 ms (±1.76) | 53.4 ms (±1.68) | 2.01 × (1.92–2.11) **MUI X** | 1.12 × (1.07–1.17) **AG Grid** | 3.70 × (2.93–3.87) **TanStack** |
| Main thread: all tasks (lower is better) | 843 ms (±9.05) | 847 ms (±13.6) | 426 ms (±5.34) | 562 ms (±14.2) | 0.67 × (0.63–0.68) **Infinite** | 0.66 × (0.63–0.68) **Infinite** | 1.32 × (1.26–1.35) **TanStack** |

## correctness-vertical - 1,000,000 rows

Same kind of vertical wheel gesture, faster (20000px/s). After every painted frame, samples points across the body and checks the cell there is the one that should be there for the current scroll position: "blank" = no cell, "wrong" = a cell for another row/column (stale content, or position lagging behind the scroll). This is the main thread's view of the frame; it reads layout, so it is never combined with the timing passes.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Blank samples (lower is better) | 0.00 % (±0.00) | 2.00 % (±1.23) | 2.53 % (±0.73) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Wrong/stale samples (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 73.8 % (±1.78) | +73.8 (+71.6 to +75.5) **MUI X** | +73.8 (+71.6 to +75.5) **AG Grid** | +73.8 (+71.6 to +75.5) **TanStack** |
| Frames with any blank/wrong sample (lower is better) | 0.00 % (±0.00) | 10.0 % (±6.17) | 12.7 % (±3.65) | 78.8 % (±2.90) | +78.8 (+75.0 to +81.8) **MUI X** | 7.88 × (3.47–11.6) **AG Grid** | 6.22 × (4.79–12.4) **TanStack** |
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
| Captured frames with blank rows (lower is better) | 0.00 % (±0.00) | 88.0 % (±3.66) | 14.5 % (±2.62) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Blank body area (avg over frames) (lower is better) | 0.00 % (±0.00) | 46.6 % (±2.36) | 7.91 % (±1.81) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Worst frame: blank rows (lower is better) | 0.00 rows (±0.00) | 18.0 rows (±0.00) | 18.0 rows (±2.68) | 0.00 rows (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Captured frames (higher is better) | 51.0 (±1.00) | 25.0 (±0.45) | 61.0 (±1.30) | 57.0 (±2.17) | 1.12 × (1.08–1.20) **Infinite** | 2.28 × (2.19–2.44) **Infinite** | 0.93 × (0.90–1.00) ≈ |

## updates-low - 1,000,000 rows

Live updates, low frequency. The grid shows the rows in the order of the data. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 508 ms (±3.39) | 89.5 ms (±0.83) | 256 ms (±5.15) | 61.1 ms (±1.14) | 0.12 × (0.12–0.12) **Infinite** | 0.68 × (0.67–0.70) **Infinite** | 0.24 × (0.23–0.24) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 702 ms (±9.01) | 107 ms (±3.03) | 498 ms (±8.24) | 72.5 ms (±2.94) | 0.10 × (0.10–0.11) **Infinite** | 0.68 × (0.64–0.73) **Infinite** | 0.15 × (0.14–0.16) **Infinite** |
| Update to settled (median of updates) (lower is better) | 508 ms (±3.39) | 89.5 ms (±0.83) | 256 ms (±5.15) | 61.1 ms (±1.14) | 0.12 × (0.12–0.12) **Infinite** | 0.68 × (0.67–0.70) **Infinite** | 0.24 × (0.23–0.24) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 3.89 ms (±0.21) | 3.56 ms (±0.08) | 5.04 ms (±0.68) | 2.99 ms (±0.35) | 0.77 × (0.69–0.93) **Infinite** | 0.84 × (0.76–1.02) ≈ | 0.59 × (0.46–0.72) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 2.34 ms (±0.06) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.12 ms (±0.02) | 0.05 × (0.05–0.07) **Infinite** | +0.12 (+0.12 to +0.15) **AG Grid** | +0.12 (+0.12 to +0.15) **TanStack** |
| Main thread: all tasks (all updates) (lower is better) | 2812 ms (±10.7) | 657 ms (±8.49) | 1588 ms (±12.6) | 472 ms (±10.0) | 0.17 × (0.16–0.17) **Infinite** | 0.72 × (0.70–0.74) **Infinite** | 0.30 × (0.29–0.31) **Infinite** |

## updates-low-sorted - 1,000,000 rows

Live updates, low frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 2508 ms (±10.3) | 4209 ms (±67.2) | 1402 ms (±5.76) | 273 ms (±1.15) | 0.11 × (0.11–0.11) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.19 × (0.19–0.20) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 2937 ms (±48.8) | 4251 ms (±88.4) | 1826 ms (±63.7) | 532 ms (±43.5) | 0.18 × (0.16–0.19) **Infinite** | 0.13 × (0.11–0.13) **Infinite** | 0.29 × (0.26–0.32) **Infinite** |
| Update to settled (median of updates) (lower is better) | 2508 ms (±10.3) | 4209 ms (±67.2) | 1402 ms (±5.76) | 273 ms (±1.15) | 0.11 × (0.11–0.11) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.19 × (0.19–0.20) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 6.68 ms (±0.09) | 5.36 ms (±0.48) | 9.45 ms (±0.25) | 12.0 ms (±0.95) | 1.80 × (1.70–2.08) **MUI X** | 2.24 × (1.87–2.60) **AG Grid** | 1.27 × (1.21–1.47) **TanStack** |
| Main thread: style recalc (all updates) (lower is better) | 15.9 ms (±0.83) | 15.8 ms (±0.64) | 7.62 ms (±0.67) | 0.16 ms (±0.03) | 0.01 × (0.01–0.01) **Infinite** | 0.01 × (0.01–0.01) **Infinite** | 0.02 × (0.02–0.03) **Infinite** |
| Main thread: all tasks (all updates) (lower is better) | 13339 ms (±38.0) | 20944 ms (±258) | 7381 ms (±70.1) | 1636 ms (±43.4) | 0.12 × (0.12–0.12) **Infinite** | 0.08 × (0.07–0.08) **Infinite** | 0.22 × (0.21–0.23) **Infinite** |

## updates-low-filtered - 1,000,000 rows

Live updates, low frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 823 ms (±6.32) | 318 ms (±8.44) | 396 ms (±12.1) | 140 ms (±2.31) | 0.17 × (0.17–0.18) **Infinite** | 0.44 × (0.42–0.46) **Infinite** | 0.35 × (0.34–0.37) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 1017 ms (±5.60) | 363 ms (±3.57) | 671 ms (±13.0) | 232 ms (±5.52) | 0.23 × (0.22–0.24) **Infinite** | 0.64 × (0.62–0.66) **Infinite** | 0.35 × (0.34–0.36) **Infinite** |
| Update to settled (median of updates) (lower is better) | 823 ms (±6.32) | 318 ms (±8.44) | 396 ms (±12.1) | 143 ms (±2.38) | 0.17 × (0.17–0.18) **Infinite** | 0.45 × (0.43–0.47) **Infinite** | 0.36 × (0.35–0.37) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 4.78 ms (±0.08) | 5.61 ms (±0.20) | 4.98 ms (±0.76) | 5.52 ms (±0.44) | 1.16 × (1.06–1.32) **MUI X** | 0.98 × (0.90–1.12) ≈ | 1.11 × (0.85–1.26) ≈ |
| Main thread: style recalc (all updates) (lower is better) | 4.12 ms (±0.06) | 2.13 ms (±0.19) | 1.58 ms (±0.30) | 0.39 ms (±0.03) | 0.09 × (0.09–0.11) **Infinite** | 0.18 × (0.16–0.21) **Infinite** | 0.25 × (0.18–0.28) **Infinite** |
| Main thread: all tasks (all updates) (lower is better) | 4317 ms (±33.6) | 1777 ms (±24.9) | 2340 ms (±8.85) | 921 ms (±7.75) | 0.21 × (0.21–0.22) **Infinite** | 0.52 × (0.51–0.52) **Infinite** | 0.39 × (0.39–0.40) **Infinite** |

## updates-low-grouped - 1,000,000 rows

Live updates, low frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 897 ms (±3.88) | 718 ms (±17.3) | 0.80 × (0.79–0.84) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 1162 ms (±24.5) | 948 ms (±24.4) | 0.82 × (0.78–0.86) **Infinite** |
| Update to settled (median of updates) (lower is better) | 897 ms (±3.88) | 718 ms (±17.3) | 0.80 × (0.79–0.84) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 2.51 ms (±0.20) | 1.60 ms (±0.07) | 0.64 × (0.57–0.71) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 0.00 ms (±0.00) | 0.24 ms (±0.02) | +0.24 (+0.24 to +0.28) **TanStack** |
| Main thread: all tasks (all updates) (lower is better) | 4761 ms (±21.5) | 3868 ms (±45.1) | 0.81 × (0.80–0.82) **Infinite** |

## updates-high - 1,000,000 rows

Live updates, high frequency. The grid shows the rows in the order of the data. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 1449 ms (±250) | 138 ms (±11.0) | 319 ms (±38.2) | 120 ms (±12.3) | 0.08 × (0.07–0.12) **Infinite** | 0.87 × (0.76–1.01) ≈ | 0.38 × (0.29–0.44) **Infinite** |
| Update delay, p95 (lower is better) | 380 ms (±2.35) | 84.4 ms (±2.56) | 449 ms (±13.5) | 53.0 ms (±1.84) | 0.14 × (0.13–0.14) **Infinite** | 0.63 × (0.57–0.64) **Infinite** | 0.12 × (0.11–0.12) **Infinite** |
| Frames committed per second (higher is better) | 3.32 fps (±0.25) | 11.6 fps (±0.23) | 3.26 fps (±0.03) | 19.9 fps (±0.64) | 6.00 × (5.50–6.52) **Infinite** | 1.71 × (1.66–1.82) **Infinite** | 6.11 × (5.92–6.44) **Infinite** |
| Gap between frames, p95 (lower is better) | 593 ms (±49.1) | 121 ms (±7.99) | 538 ms (±10.6) | 67.9 ms (±8.54) | 0.11 × (0.10–0.15) **Infinite** | 0.56 × (0.49–0.67) **Infinite** | 0.13 × (0.12–0.15) **Infinite** |
| Longest gap between frames (lower is better) | 928 ms (±218) | 194 ms (±5.59) | 618 ms (±19.2) | 91.6 ms (±11.4) | 0.10 × (0.09–0.19) **Infinite** | 0.47 × (0.45–0.59) **Infinite** | 0.15 × (0.14–0.18) **Infinite** |
| Long tasks: total blocking time (lower is better) | 4457 ms (±249) | 1667 ms (±53.6) | 3550 ms (±41.7) | 200 ms (±40.7) | 0.04 × (0.04–0.06) **Infinite** | 0.12 × (0.10–0.16) **Infinite** | 0.06 × (0.05–0.07) **Infinite** |
| Main thread: layout (lower is better) | 5.88 ms (±0.09) | 33.2 ms (±0.87) | 12.4 ms (±0.32) | 44.6 ms (±1.07) | 7.59 × (7.31–7.82) **MUI X** | 1.34 × (1.30–1.41) **AG Grid** | 3.59 × (3.37–3.70) **TanStack** |
| Main thread: style recalc (lower is better) | 3.49 ms (±0.05) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.23 ms (±0.01) | 0.07 × (0.06–0.07) **Infinite** | +0.23 (+0.21 to +0.24) **AG Grid** | +0.23 (+0.21 to +0.24) **TanStack** |
| Main thread: all tasks (lower is better) | 5447 ms (±39.3) | 4120 ms (±11.7) | 4320 ms (±35.4) | 4099 ms (±12.9) | 0.75 × (0.74–0.76) **Infinite** | 0.99 × (0.99–1.00) **Infinite** | 0.95 × (0.94–0.96) **Infinite** |

## updates-high-sorted - 1,000,000 rows

Live updates, high frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 4066 ms (±52.8) | 5051 ms (±130) | 2147 ms (±58.1) | 586 ms (±136) | 0.14 × (0.10–0.17) **Infinite** | 0.12 × (0.08–0.14) **Infinite** | 0.27 × (0.19–0.32) **Infinite** |
| Update delay, p95 (lower is better) | 2388 ms (±19.9) | 3983 ms (±24.3) | 1645 ms (±55.5) | 341 ms (±42.2) | 0.14 × (0.13–0.18) **Infinite** | 0.09 × (0.08–0.11) **Infinite** | 0.21 × (0.19–0.26) **Infinite** |
| Frames committed per second (higher is better) | 0.75 fps (±0.00) | 0.22 fps (±0.00) | 0.65 fps (±0.01) | 5.24 fps (±0.19) | 7.03 × (6.61–7.31) **Infinite** | 23.7 × (22.3–24.9) **Infinite** | 8.03 × (7.56–8.35) **Infinite** |
| Gap between frames, p95 (lower is better) | 2638 ms (±7.90) | 8541 ms (±133) | 1808 ms (±50.5) | 439 ms (±30.3) | 0.17 × (0.16–0.19) **Infinite** | 0.05 × (0.05–0.06) **Infinite** | 0.24 × (0.23–0.27) **Infinite** |
| Longest gap between frames (lower is better) | 2676 ms (±14.0) | 8988 ms (±140) | 1872 ms (±58.4) | 540 ms (±51.6) | 0.20 × (0.17–0.21) **Infinite** | 0.06 × (0.05–0.06) **Infinite** | 0.29 × (0.24–0.31) **Infinite** |
| Long tasks: total blocking time (lower is better) | 7674 ms (±52.9) | 8888 ms (±140) | 5893 ms (±54.3) | 3665 ms (±132) | 0.48 × (0.45–0.49) **Infinite** | 0.41 × (0.39–0.42) **Infinite** | 0.62 × (0.59–0.64) **Infinite** |
| Main thread: layout (lower is better) | 5.36 ms (±0.29) | 2.36 ms (±0.54) | 9.63 ms (±0.23) | 32.7 ms (±0.90) | 6.10 × (5.50–6.44) **MUI X** | 13.9 × (9.19–14.7) **AG Grid** | 3.39 × (3.25–3.58) **TanStack** |
| Main thread: style recalc (lower is better) | 11.4 ms (±0.61) | 6.60 ms (±2.01) | 6.34 ms (±7.15) | 0.22 ms (±0.02) | 0.02 × (0.02–0.02) **Infinite** | 0.03 × (0.02–0.03) **Infinite** | 0.03 × (0.01–0.04) **Infinite** |
| Main thread: all tasks (lower is better) | 8125 ms (±50.4) | 9032 ms (±94.0) | 6129 ms (±58.1) | 4576 ms (±135) | 0.56 × (0.54–0.58) **Infinite** | 0.51 × (0.48–0.52) **Infinite** | 0.75 × (0.71–0.76) **Infinite** |

## updates-high-filtered - 1,000,000 rows

Live updates, high frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 1197 ms (±35.9) | 615 ms (±39.1) | 1077 ms (±33.2) | 157 ms (±38.4) | 0.13 × (0.10–0.18) **Infinite** | 0.26 × (0.20–0.35) **Infinite** | 0.15 × (0.11–0.20) **Infinite** |
| Update delay, p95 (lower is better) | 839 ms (±5.25) | 314 ms (±3.95) | 682 ms (±108) | 182 ms (±4.52) | 0.22 × (0.21–0.22) **Infinite** | 0.58 × (0.55–0.59) **Infinite** | 0.27 × (0.26–0.41) **Infinite** |
| Frames committed per second (higher is better) | 1.74 fps (±0.01) | 3.05 fps (±0.03) | 1.98 fps (±0.01) | 12.6 fps (±0.29) | 7.23 × (7.01–7.43) **Infinite** | 4.13 × (4.00–4.24) **Infinite** | 6.36 × (6.17–6.54) **Infinite** |
| Gap between frames, p95 (lower is better) | 916 ms (±6.24) | 501 ms (±4.52) | 796 ms (±39.9) | 175 ms (±9.23) | 0.19 × (0.18–0.21) **Infinite** | 0.35 × (0.33–0.38) **Infinite** | 0.22 × (0.20–0.24) **Infinite** |
| Longest gap between frames (lower is better) | 916 ms (±8.72) | 813 ms (±3.31) | 901 ms (±71.2) | 305 ms (±13.1) | 0.33 × (0.31–0.35) **Infinite** | 0.38 × (0.35–0.39) **Infinite** | 0.34 × (0.29–0.35) **Infinite** |
| Long tasks: total blocking time (lower is better) | 4682 ms (±37.4) | 3868 ms (±39.1) | 4519 ms (±38.2) | 2426 ms (±15.3) | 0.52 × (0.51–0.52) **Infinite** | 0.63 × (0.62–0.64) **Infinite** | 0.54 × (0.53–0.54) **Infinite** |
| Main thread: layout (lower is better) | 5.34 ms (±0.10) | 10.6 ms (±1.58) | 8.87 ms (±0.15) | 22.3 ms (±0.33) | 4.18 × (4.07–4.34) **MUI X** | 2.10 × (1.59–2.17) **AG Grid** | 2.52 × (2.45–2.59) **TanStack** |
| Main thread: style recalc (lower is better) | 4.51 ms (±0.09) | 2.82 ms (±0.07) | 2.04 ms (±0.06) | 1.10 ms (±0.10) | 0.25 × (0.21–0.27) **Infinite** | 0.39 × (0.34–0.43) **Infinite** | 0.54 × (0.46–0.60) **Infinite** |
| Main thread: all tasks (lower is better) | 5178 ms (±35.9) | 4596 ms (±39.1) | 5091 ms (±25.0) | 4139 ms (±37.6) | 0.80 × (0.79–0.81) **Infinite** | 0.90 × (0.89–0.92) **Infinite** | 0.81 × (0.80–0.82) **Infinite** |

## updates-high-grouped - 1,000,000 rows

Live updates, high frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 1636 ms (±62.9) | 1373 ms (±36.6) | 0.84 × (0.78–0.89) **Infinite** |
| Update delay, p95 (lower is better) | 941 ms (±19.5) | 747 ms (±7.10) | 0.79 × (0.79–0.83) **Infinite** |
| Frames committed per second (higher is better) | 1.07 fps (±0.01) | 2.06 fps (±0.15) | 1.93 × (1.75–2.11) **Infinite** |
| Gap between frames, p95 (lower is better) | 1102 ms (±17.4) | 857 ms (±10.9) | 0.78 × (0.76–0.80) **Infinite** |
| Longest gap between frames (lower is better) | 1163 ms (±19.5) | 963 ms (±14.4) | 0.83 × (0.80–0.85) **Infinite** |
| Long tasks: total blocking time (lower is better) | 5297 ms (±57.5) | 4946 ms (±38.2) | 0.93 × (0.92–0.95) **Infinite** |
| Main thread: layout (lower is better) | 2.77 ms (±4.69) | 2.07 ms (±0.03) | 0.75 × (0.16–0.79) **Infinite** |
| Main thread: style recalc (lower is better) | 0.00 ms (±0.00) | 0.21 ms (±0.02) | +0.21 (+0.18 to +0.23) **TanStack** |
| Main thread: all tasks (lower is better) | 5617 ms (±63.0) | 5355 ms (±36.6) | 0.95 × (0.93–0.97) **Infinite** |
