# MUI X Data Grid vs AG Grid vs TanStack Table vs Infinite Table — benchmark report

- Run: `ci` · 2026-12-22T23:19:52.712Z
- MUI X Data Grid 9.20.0 · AG Grid 37.0.0 · TanStack Table 9.3.7 · Infinite Table 12.2.0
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
| Time to first rows painted (lower is better) | 697 ms (±10.6) | 614 ms (±5.17) | 327 ms (±3.91) | 498 ms (±32.7) | 0.71 × (0.68–0.79) **Infinite** | 0.81 × (0.78–0.92) **Infinite** | 1.52 × (1.46–1.72) **TanStack** |
| Time until settled (lower is better) | 697 ms (±10.6) | 717 ms (±5.19) | 327 ms (±3.91) | 498 ms (±32.7) | 0.71 × (0.68–0.79) **Infinite** | 0.70 × (0.66–0.79) **Infinite** | 1.52 × (1.46–1.72) **TanStack** |
| Main thread: scripting (lower is better) | 684 ms (±10.7) | 591 ms (±5.86) | 308 ms (±4.01) | 472 ms (±34.0) | 0.69 × (0.66–0.77) **Infinite** | 0.80 × (0.76–0.91) **Infinite** | 1.53 × (1.46–1.74) **TanStack** |
| Main thread: layout (lower is better) | 4.54 ms (±0.07) | 5.92 ms (±0.14) | 7.79 ms (±0.80) | 4.96 ms (±0.14) | 1.09 × (1.05–1.14) **MUI X** | 0.84 × (0.80–0.87) **Infinite** | 0.64 × (0.52–0.66) **Infinite** |
| Main thread: style recalc (lower is better) | 4.80 ms (±0.11) | 11.1 ms (±0.88) | 3.05 ms (±1.13) | 10.6 ms (±1.11) | 2.22 × (2.10–2.68) **MUI X** | 0.96 × (0.82–1.16) ≈ | 3.49 × (2.10–4.22) **TanStack** |
| Main thread: all tasks (lower is better) | 700 ms (±10.6) | 646 ms (±12.1) | 427 ms (±4.54) | 503 ms (±32.7) | 0.72 × (0.69–0.80) **Infinite** | 0.78 × (0.74–0.88) **Infinite** | 1.18 × (1.12–1.33) **TanStack** |
| Memory retained by grid: total (lower is better) | 145 MB (±0.00) | 202 MB (±0.02) | 137 MB (±0.00) | 90.8 MB (±0.02) | 0.62 × (0.62–0.62) **Infinite** | 0.45 × (0.45–0.45) **Infinite** | 0.66 × (0.66–0.66) **Infinite** |
| JS heap retained by grid (lower is better) | 145 MB (±0.00) | 202 MB (±0.02) | 122 MB (±0.00) | 90.8 MB (±0.02) | 0.63 × (0.62–0.63) **Infinite** | 0.45 × (0.45–0.45) **Infinite** | 0.75 × (0.75–0.75) **Infinite** |
| ArrayBuffers retained by grid (lower is better) | 0.03 MB (±0.00) | 0.06 MB (±0.00) | 15.3 MB (±0.00) | 0.00 MB (±0.00) | 0.16 × (0.16–0.16) **Infinite** | 0.07 × (0.07–0.07) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| WebAssembly memory (lower is better) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| DOM elements in grid (lower is better) | 530 (±0.00) | 634 (±0.00) | 352 (±0.00) | 609 (±0.00) | 1.15 × (1.15–1.15) **MUI X** | 0.96 × (0.96–0.96) **Infinite** | 1.73 × (1.73–1.73) **TanStack** |

## sort-string - 1,000,000 rows

Click the "code" column header (string column, unique-ish values) three times - the first click sorts ascending (cold), the second one descending, and the third one removes the sort. Measured from pointerdown to the end of the first frame committed with all visible rows sorted - or, for the third click, back in the order of the data (and each row consistent: its cells belong to the same data row).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 4179 ms (±77.1) | 3486 ms (±59.3) | 1390 ms (±52.2) | 1683 ms (±71.8) | 0.40 × (0.39–0.44) **Infinite** | 0.48 × (0.47–0.52) **Infinite** | 1.21 × (1.13–1.31) **TanStack** |
| Ascending: click to settled (lower is better) | 4179 ms (±77.1) | 3486 ms (±59.3) | 1390 ms (±52.2) | 1696 ms (±72.0) | 0.41 × (0.39–0.44) **Infinite** | 0.49 × (0.47–0.52) **Infinite** | 1.22 × (1.14–1.32) **TanStack** |
| Descending: click to sorted rows painted (lower is better) | 4375 ms (±111) | 3529 ms (±85.2) | 1454 ms (±81.4) | 681 ms (±43.8) | 0.16 × (0.13–0.16) **Infinite** | 0.19 × (0.17–0.20) **Infinite** | 0.47 × (0.40–0.50) **Infinite** |
| Descending: click to settled (lower is better) | 4375 ms (±111) | 3529 ms (±85.2) | 1454 ms (±81.4) | 681 ms (±43.8) | 0.16 × (0.13–0.16) **Infinite** | 0.19 × (0.17–0.20) **Infinite** | 0.47 × (0.40–0.50) **Infinite** |
| Unsort: click to unsorted rows painted (lower is better) | 412 ms (±20.8) | 154 ms (±5.46) | 13.6 ms (±1.12) | 402 ms (±49.5) | 0.98 × (0.78–1.09) ≈ | 2.61 × (2.06–2.83) **AG Grid** | 29.5 × (23.4–32.1) **TanStack** |
| Unsort: click to settled (lower is better) | 412 ms (±20.8) | 154 ms (±5.46) | 13.6 ms (±1.12) | 712 ms (±45.1) | 1.73 × (1.52–1.89) **MUI X** | 4.62 × (4.03–4.72) **AG Grid** | 52.3 × (44.5–53.7) **TanStack** |
| Ascending: main thread scripting (lower is better) | 4168 ms (±77.2) | 3470 ms (±61.6) | 1374 ms (±52.5) | 1669 ms (±71.0) | 0.40 × (0.39–0.43) **Infinite** | 0.48 × (0.46–0.52) **Infinite** | 1.21 × (1.13–1.31) **TanStack** |
| Descending: main thread scripting (lower is better) | 4366 ms (±111) | 3505 ms (±85.4) | 1446 ms (±81.4) | 666 ms (±44.1) | 0.15 × (0.13–0.16) **Infinite** | 0.19 × (0.16–0.20) **Infinite** | 0.46 × (0.39–0.49) **Infinite** |
| Unsort: main thread scripting (lower is better) | 400 ms (±20.0) | 142 ms (±1.99) | 5.81 ms (±0.43) | 387 ms (±49.6) | 0.97 × (0.76–1.08) ≈ | 2.73 × (2.15–2.98) **AG Grid** | 66.6 × (52.5–79.5) **TanStack** |

## sort-number - 1,000,000 rows

Click the "salary" column header (number column, unique-ish values) three times - the first click sorts ascending (cold), the second one descending, and the third one removes the sort. Measured from pointerdown to the end of the first frame committed with all visible rows sorted - or, for the third click, back in the order of the data (and each row consistent: its cells belong to the same data row).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 2234 ms (±46.8) | 2888 ms (±25.7) | 1044 ms (±9.45) | 534 ms (±12.4) | 0.24 × (0.23–0.25) **Infinite** | 0.18 × (0.18–0.19) **Infinite** | 0.51 × (0.50–0.53) **Infinite** |
| Ascending: click to settled (lower is better) | 2234 ms (±46.8) | 2888 ms (±25.7) | 1044 ms (±9.45) | 547 ms (±13.6) | 0.24 × (0.24–0.26) **Infinite** | 0.19 × (0.18–0.20) **Infinite** | 0.52 × (0.50–0.54) **Infinite** |
| Descending: click to sorted rows painted (lower is better) | 3249 ms (±33.1) | 3027 ms (±58.5) | 949 ms (±48.0) | 514 ms (±45.7) | 0.16 × (0.15–0.19) **Infinite** | 0.17 × (0.16–0.20) **Infinite** | 0.54 × (0.49–0.62) **Infinite** |
| Descending: click to settled (lower is better) | 3249 ms (±33.1) | 3027 ms (±58.5) | 949 ms (±48.0) | 514 ms (±45.7) | 0.16 × (0.15–0.19) **Infinite** | 0.17 × (0.16–0.20) **Infinite** | 0.54 × (0.49–0.62) **Infinite** |
| Unsort: click to unsorted rows painted (lower is better) | 434 ms (±24.6) | 153 ms (±6.76) | 13.7 ms (±0.58) | 412 ms (±45.0) | 0.95 × (0.76–1.08) ≈ | 2.70 × (2.16–2.80) **AG Grid** | 30.2 × (24.3–33.2) **TanStack** |
| Unsort: click to settled (lower is better) | 434 ms (±24.6) | 153 ms (±6.76) | 13.7 ms (±0.58) | 712 ms (±44.5) | 1.64 × (1.48–1.89) **MUI X** | 4.66 × (4.19–4.88) **AG Grid** | 52.1 × (46.8–57.3) **TanStack** |
| Ascending: main thread scripting (lower is better) | 2221 ms (±46.5) | 2877 ms (±25.6) | 1036 ms (±9.23) | 520 ms (±14.4) | 0.23 × (0.23–0.24) **Infinite** | 0.18 × (0.18–0.19) **Infinite** | 0.50 × (0.48–0.52) **Infinite** |
| Descending: main thread scripting (lower is better) | 3240 ms (±33.0) | 3015 ms (±57.9) | 936 ms (±27.4) | 498 ms (±46.0) | 0.15 × (0.15–0.18) **Infinite** | 0.17 × (0.16–0.19) **Infinite** | 0.53 × (0.50–0.62) **Infinite** |
| Unsort: main thread scripting (lower is better) | 421 ms (±24.3) | 141 ms (±5.33) | 5.05 ms (±0.38) | 397 ms (±44.4) | 0.94 × (0.75–1.07) ≈ | 2.81 × (2.22–2.90) **AG Grid** | 78.5 × (60.5–80.9) **TanStack** |

## scroll-jump - 1,000,000 rows

Programmatic jumps to 10 far-away scroll positions (like dragging the scrollbar thumb). Measured from setting scrollTop to the end of the first frame committed with the first and last visible rows showing the right content, at the right position.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Jump to rows painted (median of jumps) (lower is better) | 21.7 ms (±1.08) | 35.7 ms (±0.70) | 12.1 ms (±0.19) | 34.3 ms (±0.27) | 1.59 × (1.47–1.67) **MUI X** | 0.96 × (0.96–1.01) ≈ | 2.83 × (2.79–2.90) **TanStack** |
| Jump to rows painted (worst jump) (lower is better) | 41.2 ms (±0.93) | 71.3 ms (±10.5) | 31.6 ms (±0.42) | 47.6 ms (±3.02) | 1.16 × (1.11–1.30) **MUI X** | 0.67 × (0.52–0.75) **Infinite** | 1.51 × (1.45–1.69) **TanStack** |
| Jump to settled (median of jumps) (lower is better) | 21.7 ms (±1.08) | 35.7 ms (±0.70) | 12.1 ms (±0.19) | 34.3 ms (±0.27) | 1.59 × (1.47–1.67) **MUI X** | 0.96 × (0.96–1.01) ≈ | 2.83 × (2.79–2.90) **TanStack** |
| Main thread scripting (all jumps) (lower is better) | 154 ms (±2.28) | 275 ms (±19.1) | 83.3 ms (±2.40) | 208 ms (±3.89) | 1.35 × (1.31–1.39) **MUI X** | 0.75 × (0.70–0.83) **Infinite** | 2.50 × (2.44–2.63) **TanStack** |

## scroll-vertical - 1,000,000 rows

Wheel-scroll down 24000px at 8000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 50.3 % (±0.08) | 50.1 % (±0.16) | 50.3 % (±0.00) | 63.6 % (±1.16) | 1.26 × (1.24–1.29) **Infinite** | 1.27 × (1.24–1.30) **Infinite** | 1.26 × (1.24–1.29) **Infinite** |
| Frames presented without main-thread update (lower is better) | 49.4 % (±0.08) | 49.3 % (±0.16) | 49.5 % (±0.00) | 36.4 % (±1.16) | 0.74 × (0.71–0.76) **Infinite** | 0.74 × (0.71–0.77) **Infinite** | 0.74 × (0.71–0.76) **Infinite** |
| Frames dropped (lower is better) | 0.28 % (±0.15) | 0.55 % (±0.32) | 0.27 % (±0.00) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.18) | 59.7 fps (±0.37) | 60.0 fps (±0.00) | 56.1 fps (±0.37) | 0.94 × (0.93–0.95) **MUI X** | 0.94 × (0.94–0.96) **AG Grid** | 0.94 × (0.93–0.95) **TanStack** |
| p95 rAF frame interval (lower is better) | 16.8 ms (±0.05) | 16.7 ms (±0.05) | 16.8 ms (±0.05) | 16.8 ms (±0.04) | 1.00 × (1.00–1.01) ≈ | 1.01 × (1.00–1.01) ≈ | 1.00 × (1.00–1.01) ≈ |
| Worst rAF frame interval (lower is better) | 16.8 ms (±9.06) | 33.4 ms (±7.41) | 16.8 ms (±0.00) | 117 ms (±0.05) | 6.95 × (3.49–6.95) **MUI X** | 3.49 × (3.49–6.95) **AG Grid** | 6.95 × (6.94–6.95) **TanStack** |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.30) | 0.54 % (±0.62) | 0.00 % (±0.00) | 2.30 % (±0.64) | +2.30 (+1.70 to +3.47) **MUI X** | +1.76 (+0.66 to +2.93) **AG Grid** | +2.30 (+1.70 to +3.47) **TanStack** |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Main thread: scripting (lower is better) | 649 ms (±10.8) | 881 ms (±7.12) | 375 ms (±7.62) | 781 ms (±14.3) | 1.20 × (1.17–1.24) **MUI X** | 0.89 × (0.86–0.90) **Infinite** | 2.09 × (2.03–2.16) **TanStack** |
| Main thread: layout (lower is better) | 65.3 ms (±3.29) | 105 ms (±4.99) | 83.2 ms (±5.51) | 97.7 ms (±6.93) | 1.50 × (1.34–1.70) **MUI X** | 0.93 × (0.85–1.06) ≈ | 1.17 × (1.03–1.34) **TanStack** |
| Main thread: style recalc (lower is better) | 93.6 ms (±1.04) | 401 ms (±8.80) | 44.8 ms (±2.46) | 261 ms (±3.74) | 2.78 × (2.73–2.86) **MUI X** | 0.65 × (0.62–0.67) **Infinite** | 5.81 × (5.19–5.96) **TanStack** |
| Main thread: all tasks (lower is better) | 1509 ms (±13.8) | 1844 ms (±12.6) | 900 ms (±8.67) | 1720 ms (±91.3) | 1.14 × (1.11–1.24) **MUI X** | 0.93 × (0.92–1.02) ≈ | 1.91 × (1.88–2.09) **TanStack** |

## scroll-horizontal - 1,000,000 rows

Wheel-scroll right/left over all columns, 4 sweeps at 4000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 80.1 % (±8.43) | 90.8 % (±5.58) | 80.3 % (±0.00) | 88.8 % (±4.00) | 1.11 × (1.07–1.44) **Infinite** | 0.98 × (0.95–1.12) ≈ | 1.11 × (1.07–1.20) **Infinite** |
| Frames presented without main-thread update (lower is better) | 19.1 % (±7.90) | 8.33 % (±5.56) | 19.0 % (±0.00) | 11.2 % (±4.00) | 0.58 × (0.19–0.73) **Infinite** | 1.34 × (0.43–3.24) ≈ | 0.59 × (0.19–0.73) **Infinite** |
| Frames dropped (lower is better) | 0.71 % (±0.54) | 0.83 % (±0.86) | 0.70 % (±0.00) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 1.00 × (1.00–1.00) **Infinite** | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ |
| p95 rAF frame interval (lower is better) | 16.7 ms (±0.04) | 16.7 ms (±0.04) | 16.7 ms (±0.04) | 16.7 ms (±0.04) | 1.00 × (0.99–1.01) ≈ | 1.00 × (0.99–1.01) ≈ | 1.00 × (0.99–1.01) ≈ |
| Worst rAF frame interval (lower is better) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Main thread: scripting (lower is better) | 361 ms (±16.4) | 258 ms (±10.3) | 159 ms (±4.17) | 169 ms (±5.67) | 0.47 × (0.43–0.50) **Infinite** | 0.65 × (0.61–0.70) **Infinite** | 1.06 × (1.03–1.14) **TanStack** |
| Main thread: layout (lower is better) | 45.8 ms (±1.16) | 67.9 ms (±1.11) | 51.8 ms (±0.98) | 12.1 ms (±0.89) | 0.27 × (0.25–0.30) **Infinite** | 0.18 × (0.17–0.20) **Infinite** | 0.23 × (0.23–0.27) **Infinite** |
| Main thread: style recalc (lower is better) | 23.1 ms (±1.11) | 41.9 ms (±0.51) | 14.3 ms (±0.18) | 51.4 ms (±2.36) | 2.23 × (2.04–2.42) **MUI X** | 1.23 × (1.18–1.33) **AG Grid** | 3.58 × (3.45–3.90) **TanStack** |
| Main thread: all tasks (lower is better) | 740 ms (±32.3) | 763 ms (±23.9) | 420 ms (±12.1) | 509 ms (±17.4) | 0.69 × (0.64–0.73) **Infinite** | 0.67 × (0.63–0.71) **Infinite** | 1.21 × (1.16–1.30) **TanStack** |

## correctness-vertical - 1,000,000 rows

Same kind of vertical wheel gesture, faster (20000px/s). After every painted frame, samples points across the body and checks the cell there is the one that should be there for the current scroll position: "blank" = no cell, "wrong" = a cell for another row/column (stale content, or position lagging behind the scroll). This is the main thread's view of the frame; it reads layout, so it is never combined with the timing passes.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Blank samples (lower is better) | 0.00 % (±0.00) | 2.37 % (±0.40) | 2.28 % (±0.90) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Wrong/stale samples (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 77.3 % (±1.41) | +77.3 (+74.6 to +78.0) **MUI X** | +77.3 (+74.6 to +78.0) **AG Grid** | +77.3 (+74.6 to +78.0) **TanStack** |
| Frames with any blank/wrong sample (lower is better) | 0.00 % (±0.00) | 11.9 % (±2.00) | 11.4 % (±4.52) | 84.2 % (±2.11) | +84.2 (+79.5 to +84.6) **MUI X** | 7.10 × (5.47–8.00) **AG Grid** | 7.39 × (4.38–11.1) **TanStack** |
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
| Captured frames with blank rows (lower is better) | 0.00 % (±0.00) | 38.1 % (±5.05) | 10.3 % (±2.30) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Blank body area (avg over frames) (lower is better) | 0.00 % (±0.00) | 17.6 % (±2.06) | 2.53 % (±0.87) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Worst frame: blank rows (lower is better) | 0.00 rows (±0.00) | 18.0 rows (±0.00) | 11.0 rows (±4.32) | 0.00 rows (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Captured frames (higher is better) | 65.0 (±1.14) | 42.0 (±1.30) | 67.0 (±2.77) | 66.0 (±1.10) | 1.02 × (1.00–1.05) ≈ | 1.57 × (1.50–1.62) **Infinite** | 0.99 × (0.97–1.08) ≈ |

## updates-low - 1,000,000 rows

Live updates, low frequency. The grid shows the rows in the order of the data. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 423 ms (±12.9) | 74.0 ms (±1.52) | 230 ms (±6.37) | 310 ms (±17.9) | 0.73 × (0.68–0.79) **Infinite** | 4.19 × (3.87–4.52) **AG Grid** | 1.35 × (1.25–1.45) **TanStack** |
| Update to rows painted (worst update) (lower is better) | 567 ms (±12.7) | 89.5 ms (±1.17) | 413 ms (±8.86) | 431 ms (±20.2) | 0.76 × (0.72–0.81) **Infinite** | 4.81 × (4.58–5.13) **AG Grid** | 1.04 × (0.99–1.13) ≈ |
| Update to settled (median of updates) (lower is better) | 423 ms (±12.9) | 74.0 ms (±1.52) | 230 ms (±6.37) | 310 ms (±17.9) | 0.73 × (0.68–0.79) **Infinite** | 4.19 × (3.87–4.52) **AG Grid** | 1.35 × (1.25–1.45) **TanStack** |
| Main thread: layout (all updates) (lower is better) | 3.14 ms (±0.14) | 3.23 ms (±0.14) | 4.17 ms (±0.15) | 2.71 ms (±0.25) | 0.86 × (0.75–0.97) **Infinite** | 0.84 × (0.75–0.94) **Infinite** | 0.65 × (0.57–0.73) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 1.93 ms (±0.11) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.17 ms (±0.01) | 0.09 × (0.08–0.10) **Infinite** | +0.17 (+0.16 to +0.19) **AG Grid** | +0.17 (+0.16 to +0.19) **TanStack** |
| Main thread: all tasks (all updates) (lower is better) | 2363 ms (±30.7) | 534 ms (±1.78) | 1372 ms (±26.5) | 1761 ms (±83.8) | 0.75 × (0.67–0.77) **Infinite** | 3.30 × (2.97–3.36) **AG Grid** | 1.28 × (1.16–1.31) **TanStack** |

## updates-low-sorted - 1,000,000 rows

Live updates, low frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 2444 ms (±111) | 3907 ms (±140) | 1237 ms (±28.2) | 515 ms (±19.4) | 0.21 × (0.20–0.23) **Infinite** | 0.13 × (0.13–0.14) **Infinite** | 0.42 × (0.41–0.45) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 2801 ms (±68.7) | 3969 ms (±162) | 1629 ms (±134) | 680 ms (±35.1) | 0.24 × (0.22–0.26) **Infinite** | 0.17 × (0.16–0.19) **Infinite** | 0.42 × (0.39–0.50) **Infinite** |
| Update to settled (median of updates) (lower is better) | 2444 ms (±111) | 3907 ms (±140) | 1237 ms (±28.2) | 515 ms (±19.4) | 0.21 × (0.20–0.23) **Infinite** | 0.13 × (0.13–0.14) **Infinite** | 0.42 × (0.41–0.45) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 5.46 ms (±0.11) | 4.62 ms (±0.35) | 7.35 ms (±0.22) | 11.1 ms (±0.59) | 2.03 × (1.91–2.18) **MUI X** | 2.40 × (2.07–2.60) **AG Grid** | 1.51 × (1.40–1.61) **TanStack** |
| Main thread: style recalc (all updates) (lower is better) | 13.1 ms (±0.56) | 12.6 ms (±2.98) | 6.20 ms (±0.39) | 0.17 ms (±0.03) | 0.01 × (0.01–0.02) **Infinite** | 0.01 × (0.01–0.02) **Infinite** | 0.03 × (0.02–0.04) **Infinite** |
| Main thread: all tasks (all updates) (lower is better) | 12967 ms (±475) | 19639 ms (±625) | 6595 ms (±214) | 2741 ms (±152) | 0.21 × (0.21–0.24) **Infinite** | 0.14 × (0.14–0.16) **Infinite** | 0.42 × (0.41–0.46) **Infinite** |

## updates-low-filtered - 1,000,000 rows

Live updates, low frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 646 ms (±11.2) | 265 ms (±4.31) | 352 ms (±15.9) | 259 ms (±10.5) | 0.40 × (0.38–0.43) **Infinite** | 0.98 × (0.93–1.04) ≈ | 0.74 × (0.70–0.81) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 806 ms (±9.81) | 303 ms (±6.36) | 566 ms (±10.8) | 394 ms (±17.8) | 0.49 × (0.44–0.50) **Infinite** | 1.30 × (1.18–1.32) **AG Grid** | 0.70 × (0.63–0.72) **Infinite** |
| Update to settled (median of updates) (lower is better) | 646 ms (±11.2) | 265 ms (±4.31) | 352 ms (±15.9) | 261 ms (±9.95) | 0.40 × (0.39–0.43) **Infinite** | 0.99 × (0.94–1.04) ≈ | 0.74 × (0.70–0.81) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 4.15 ms (±0.12) | 4.77 ms (±0.15) | 4.46 ms (±0.32) | 4.80 ms (±0.31) | 1.16 × (1.04–1.25) **MUI X** | 1.01 × (0.90–1.08) ≈ | 1.07 × (0.97–1.19) ≈ |
| Main thread: style recalc (all updates) (lower is better) | 3.52 ms (±0.13) | 1.80 ms (±0.18) | 1.31 ms (±0.06) | 0.32 ms (±0.01) | 0.09 × (0.08–0.10) **Infinite** | 0.18 × (0.15–0.19) **Infinite** | 0.24 × (0.23–0.26) **Infinite** |
| Main thread: all tasks (all updates) (lower is better) | 3403 ms (±46.7) | 1474 ms (±8.58) | 2001 ms (±26.9) | 1443 ms (±59.1) | 0.42 × (0.40–0.45) **Infinite** | 0.98 × (0.92–1.02) ≈ | 0.72 × (0.68–0.76) **Infinite** |

## updates-low-grouped - 1,000,000 rows

Live updates, low frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 819 ms (±15.5) | 1001 ms (±21.7) | 1.22 × (1.17–1.24) **TanStack** |
| Update to rows painted (worst update) (lower is better) | 1027 ms (±17.5) | 1174 ms (±61.9) | 1.14 × (1.12–1.28) **TanStack** |
| Update to settled (median of updates) (lower is better) | 819 ms (±15.5) | 1001 ms (±21.7) | 1.22 × (1.17–1.24) **TanStack** |
| Main thread: layout (all updates) (lower is better) | 2.12 ms (±6.32) | 1.37 ms (±0.07) | 0.65 × (0.08–0.72) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 0.00 ms (±0.00) | 0.29 ms (±0.03) | +0.29 (+0.25 to +0.32) **TanStack** |
| Main thread: all tasks (all updates) (lower is better) | 4306 ms (±61.8) | 5551 ms (±52.2) | 1.29 × (1.26–1.31) **TanStack** |

## updates-high - 1,000,000 rows

Live updates, high frequency. The grid shows the rows in the order of the data. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 1158 ms (±170) | 99.5 ms (±13.1) | 283 ms (±73.4) | 414 ms (±109) | 0.36 × (0.22–0.49) **Infinite** | 4.16 × (2.46–5.72) **AG Grid** | 1.46 × (0.85–1.81) ≈ |
| Update delay, p95 (lower is better) | 307 ms (±8.68) | 67.6 ms (±4.35) | 345 ms (±8.05) | 367 ms (±26.7) | 1.20 × (1.09–1.33) **MUI X** | 5.43 × (4.76–6.01) **AG Grid** | 1.06 × (0.97–1.18) ≈ |
| Frames committed per second (higher is better) | 3.96 fps (±0.12) | 14.2 fps (±0.20) | 3.76 fps (±0.04) | 4.73 fps (±0.11) | 1.19 × (1.14–1.25) **Infinite** | 0.33 × (0.33–0.35) **AG Grid** | 1.26 × (1.23–1.31) **Infinite** |
| Gap between frames, p95 (lower is better) | 448 ms (±9.42) | 87.4 ms (±8.18) | 430 ms (±3.42) | 437 ms (±16.3) | 0.97 × (0.95–1.04) ≈ | 5.00 × (4.14–5.34) **AG Grid** | 1.01 × (0.99–1.08) ≈ |
| Longest gap between frames (lower is better) | 715 ms (±110) | 155 ms (±1.03) | 510 ms (±13.7) | 511 ms (±25.2) | 0.71 × (0.64–1.03) ≈ | 3.30 × (3.01–3.43) **AG Grid** | 1.00 × (0.91–1.04) ≈ |
| Long tasks: total blocking time (lower is better) | 4058 ms (±139) | 1124 ms (±44.2) | 3414 ms (±53.8) | 3666 ms (±102) | 0.90 × (0.86–0.97) **Infinite** | 3.26 × (3.02–3.38) **AG Grid** | 1.07 × (1.03–1.10) **TanStack** |
| Main thread: layout (lower is better) | 5.97 ms (±0.21) | 33.6 ms (±0.24) | 12.1 ms (±0.42) | 5.86 ms (±0.16) | 0.98 × (0.94–1.04) ≈ | 0.17 × (0.17–0.18) **Infinite** | 0.49 × (0.45–0.51) **Infinite** |
| Main thread: style recalc (lower is better) | 3.38 ms (±0.08) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.16 ms (±0.01) | 0.05 × (0.04–0.05) **Infinite** | +0.16 (+0.15 to +0.16) **AG Grid** | +0.16 (+0.15 to +0.16) **TanStack** |
| Main thread: all tasks (lower is better) | 5148 ms (±170) | 4068 ms (±15.7) | 4273 ms (±70.8) | 4403 ms (±110) | 0.86 × (0.82–0.91) **Infinite** | 1.08 × (1.04–1.11) **AG Grid** | 1.03 × (0.99–1.05) ≈ |

## updates-high-sorted - 1,000,000 rows

Live updates, high frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 3775 ms (±219) | 8036 ms (±304) | 1408 ms (±394) | 704 ms (±117) | 0.19 × (0.17–0.24) **Infinite** | 0.09 × (0.08–0.11) **Infinite** | 0.50 × (0.31–0.65) **Infinite** |
| Update delay, p95 (lower is better) | 2281 ms (±44.6) | 3768 ms (±44.9) | 1400 ms (±58.8) | 611 ms (±28.8) | 0.27 × (0.26–0.29) **Infinite** | 0.16 × (0.16–0.18) **Infinite** | 0.44 × (0.43–0.49) **Infinite** |
| Frames committed per second (higher is better) | 0.77 fps (±0.02) | 0.25 fps (±0.01) | 0.74 fps (±0.03) | 2.60 fps (±0.14) | 3.36 × (3.16–3.70) **Infinite** | 10.4 × (9.93–11.5) **Infinite** | 3.49 × (3.25–3.85) **Infinite** |
| Gap between frames, p95 (lower is better) | 2552 ms (±72.2) | 7490 ms (±276) | 1571 ms (±58.9) | 729 ms (±24.9) | 0.29 × (0.28–0.30) **Infinite** | 0.10 × (0.09–0.10) **Infinite** | 0.46 × (0.45–0.50) **Infinite** |
| Longest gap between frames (lower is better) | 2595 ms (±89.2) | 7862 ms (±307) | 1625 ms (±58.9) | 784 ms (±52.5) | 0.30 × (0.29–0.34) **Infinite** | 0.10 × (0.09–0.11) **Infinite** | 0.48 × (0.46–0.55) **Infinite** |
| Long tasks: total blocking time (lower is better) | 7402 ms (±218) | 11806 ms (±316) | 5157 ms (±362) | 4199 ms (±97.3) | 0.57 × (0.56–0.60) **Infinite** | 0.36 × (0.34–0.37) **Infinite** | 0.81 × (0.71–0.84) **Infinite** |
| Main thread: layout (lower is better) | 4.25 ms (±0.11) | 3.16 ms (±0.14) | 7.59 ms (±8.54) | 15.3 ms (±0.64) | 3.60 × (3.39–3.81) **MUI X** | 4.83 × (4.61–5.46) **AG Grid** | 2.01 × (0.57–2.17) ≈ |
| Main thread: style recalc (lower is better) | 8.40 ms (±0.45) | 8.08 ms (±0.85) | 4.95 ms (±0.66) | 0.16 ms (±0.02) | 0.02 × (0.02–0.02) **Infinite** | 0.02 × (0.02–0.02) **Infinite** | 0.03 × (0.02–0.04) **Infinite** |
| Main thread: all tasks (lower is better) | 7832 ms (±216) | 12017 ms (±304) | 5389 ms (±397) | 4686 ms (±115) | 0.60 × (0.59–0.63) **Infinite** | 0.39 × (0.38–0.41) **Infinite** | 0.87 × (0.75–0.91) **Infinite** |

## updates-high-filtered - 1,000,000 rows

Live updates, high frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 735 ms (±54.4) | 371 ms (±60.7) | 845 ms (±142) | 304 ms (±34.6) | 0.41 × (0.36–0.49) **Infinite** | 0.82 × (0.62–0.99) **Infinite** | 0.36 × (0.32–0.54) **Infinite** |
| Update delay, p95 (lower is better) | 664 ms (±5.83) | 255 ms (±3.64) | 668 ms (±74.0) | 288 ms (±11.0) | 0.43 × (0.41–0.45) **Infinite** | 1.13 × (1.06–1.18) **AG Grid** | 0.43 × (0.39–0.52) **Infinite** |
| Frames committed per second (higher is better) | 2.13 fps (±0.07) | 3.69 fps (±0.05) | 2.27 fps (±0.04) | 6.49 fps (±0.22) | 3.04 × (2.84–3.14) **Infinite** | 1.76 × (1.66–1.81) **Infinite** | 2.86 × (2.69–2.97) **Infinite** |
| Gap between frames, p95 (lower is better) | 719 ms (±12.6) | 377 ms (±29.6) | 727 ms (±51.7) | 353 ms (±9.32) | 0.49 × (0.47–0.51) **Infinite** | 0.94 × (0.82–1.00) ≈ | 0.49 × (0.46–0.54) **Infinite** |
| Longest gap between frames (lower is better) | 721 ms (±13.2) | 665 ms (±7.98) | 886 ms (±80.2) | 404 ms (±7.87) | 0.56 × (0.54–0.57) **Infinite** | 0.61 × (0.59–0.62) **Infinite** | 0.46 × (0.43–0.54) **Infinite** |
| Long tasks: total blocking time (lower is better) | 4218 ms (±59.5) | 3527 ms (±39.2) | 4241 ms (±119) | 3405 ms (±29.0) | 0.81 × (0.78–0.81) **Infinite** | 0.97 × (0.95–0.98) **Infinite** | 0.80 × (0.79–0.85) **Infinite** |
| Main thread: layout (lower is better) | 5.18 ms (±0.15) | 10.6 ms (±0.26) | 8.03 ms (±0.23) | 10.2 ms (±0.26) | 1.96 × (1.89–2.04) **MUI X** | 0.96 × (0.92–1.00) ≈ | 1.27 × (1.22–1.34) **TanStack** |
| Main thread: style recalc (lower is better) | 4.10 ms (±0.05) | 2.70 ms (±0.14) | 1.68 ms (±0.07) | 0.72 ms (±0.03) | 0.17 × (0.16–0.18) **Infinite** | 0.27 × (0.24–0.28) **Infinite** | 0.43 × (0.39–0.44) **Infinite** |
| Main thread: all tasks (lower is better) | 4976 ms (±81.7) | 4352 ms (±61.6) | 4826 ms (±147) | 4286 ms (±34.4) | 0.86 × (0.85–0.89) **Infinite** | 0.98 × (0.96–1.00) **Infinite** | 0.89 × (0.87–0.94) **Infinite** |

## updates-high-grouped - 1,000,000 rows

Live updates, high frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 1080 ms (±30.5) | 1419 ms (±253) | 1.31 × (0.91–1.42) ≈ |
| Update delay, p95 (lower is better) | 806 ms (±9.83) | 952 ms (±92.8) | 1.18 × (1.15–1.44) **TanStack** |
| Frames committed per second (higher is better) | 1.19 fps (±0.01) | 1.59 fps (±0.08) | 1.34 × (1.24–1.38) **Infinite** |
| Gap between frames, p95 (lower is better) | 961 ms (±12.0) | 1306 ms (±134) | 1.36 × (1.12–1.41) **TanStack** |
| Longest gap between frames (lower is better) | 1007 ms (±14.3) | 1381 ms (±151) | 1.37 × (1.12–1.44) **TanStack** |
| Long tasks: total blocking time (lower is better) | 4748 ms (±30.4) | 5100 ms (±251) | 1.07 × (0.99–1.10) ≈ |
| Main thread: layout (lower is better) | 2.38 ms (±0.11) | 1.32 ms (±0.05) | 0.55 × (0.53–0.60) **Infinite** |
| Main thread: style recalc (lower is better) | 0.00 ms (±0.00) | 0.13 ms (±0.04) | +0.13 (+0.09 to +0.19) **TanStack** |
| Main thread: all tasks (lower is better) | 5061 ms (±30.6) | 5413 ms (±48.2) | 1.07 × (1.06–1.09) **TanStack** |
