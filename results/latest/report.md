# MUI X Data Grid vs AG Grid vs TanStack Table vs Infinite Table — benchmark report

- Run: `ci` · 2026-12-14T14:33:02.499Z
- MUI X Data Grid 9.19.0 · AG Grid 37.0.0 · TanStack Table 9.3.1 · Infinite Table 12.1.1
- 1,000,000 rows (data checksum `1000000:19e5eebe`) × 20 columns, identical data for every grid
- Chrome 136.0.7103.25 · headless · CPU throttling 1× · viewport 1400×1000
- 5 measured runs per grid per scenario (+1 warmup, discarded), interleaved, fresh browser context per run
- Linux 7.0.0-1020-azure x64 · AMD EPYC 7763 64-Core Processor × 4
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
| Time to first rows painted (lower is better) | 808 ms (±21.5) | 743 ms (±16.2) | 775 ms (±13.1) | 565 ms (±40.5) | 0.70 × (0.60–0.72) **Infinite** | 0.76 × (0.65–0.79) **Infinite** | 0.73 × (0.62–0.76) **Infinite** |
| Time until settled (lower is better) | 808 ms (±21.5) | 841 ms (±10.7) | 775 ms (±13.1) | 565 ms (±30.4) | 0.70 × (0.63–0.72) **Infinite** | 0.67 × (0.60–0.69) **Infinite** | 0.73 × (0.65–0.76) **Infinite** |
| Main thread: scripting (lower is better) | 792 ms (±21.2) | 714 ms (±16.3) | 763 ms (±12.9) | 529 ms (±33.2) | 0.67 × (0.58–0.69) **Infinite** | 0.74 × (0.65–0.77) **Infinite** | 0.69 × (0.61–0.72) **Infinite** |
| Main thread: layout (lower is better) | 5.67 ms (±0.12) | 7.49 ms (±0.19) | 4.97 ms (±0.16) | 7.06 ms (±0.18) | 1.24 × (1.21–1.30) **MUI X** | 0.94 × (0.91–0.99) **Infinite** | 1.42 × (1.34–1.49) **TanStack** |
| Main thread: style recalc (lower is better) | 5.79 ms (±0.10) | 14.8 ms (±0.55) | 1.98 ms (±0.16) | 14.4 ms (±0.48) | 2.48 × (2.39–2.64) **MUI X** | 0.97 × (0.93–1.03) ≈ | 7.25 × (6.50–7.98) **TanStack** |
| Main thread: all tasks (lower is better) | 811 ms (±21.5) | 794 ms (±19.4) | 793 ms (±11.5) | 568 ms (±19.2) | 0.70 × (0.66–0.72) **Infinite** | 0.72 × (0.68–0.74) **Infinite** | 0.72 × (0.68–0.74) **Infinite** |
| Memory retained by grid: total (lower is better) | 145 MB (±0.00) | 202 MB (±0.00) | 302 MB (±0.00) | 90.7 MB (±0.41) | 0.62 × (0.62–0.62) **Infinite** | 0.45 × (0.44–0.45) **Infinite** | 0.30 × (0.30–0.30) **Infinite** |
| JS heap retained by grid (lower is better) | 145 MB (±0.00) | 202 MB (±0.00) | 287 MB (±0.00) | 90.7 MB (±0.41) | 0.62 × (0.62–0.62) **Infinite** | 0.45 × (0.44–0.45) **Infinite** | 0.32 × (0.31–0.32) **Infinite** |
| ArrayBuffers retained by grid (lower is better) | 0.03 MB (±0.00) | 0.06 MB (±0.00) | 15.3 MB (±0.00) | 0.00 MB (±0.00) | 0.15 × (0.15–0.15) **Infinite** | 0.07 × (0.07–0.07) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| WebAssembly memory (lower is better) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| DOM elements in grid (lower is better) | 530 (±0.00) | 634 (±0.00) | 352 (±0.00) | 609 (±0.00) | 1.15 × (1.15–1.15) **MUI X** | 0.96 × (0.96–0.96) **Infinite** | 1.73 × (1.73–1.73) **TanStack** |

## sort-string - 1,000,000 rows

Click the "code" column header (string column, unique-ish values) - first click sorts ascending (cold), second click descending. Measured from pointerdown to the end of the first frame committed with all visible rows sorted (and each row consistent: its cells belong to the same data row).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 5116 ms (±101) | 3613 ms (±86.6) | 4839 ms (±111) | 1961 ms (±33.6) | 0.38 × (0.37–0.40) **Infinite** | 0.54 × (0.53–0.56) **Infinite** | 0.41 × (0.39–0.42) **Infinite** |
| Ascending: click to settled (lower is better) | 5116 ms (±101) | 3613 ms (±86.6) | 4839 ms (±111) | 1984 ms (±29.2) | 0.39 × (0.38–0.40) **Infinite** | 0.55 × (0.54–0.57) **Infinite** | 0.41 × (0.40–0.42) **Infinite** |
| Descending: click to sorted rows painted (lower is better) | 5237 ms (±48.6) | 3533 ms (±53.9) | 4853 ms (±114) | 827 ms (±67.1) | 0.16 × (0.14–0.17) **Infinite** | 0.23 × (0.21–0.26) **Infinite** | 0.17 × (0.15–0.19) **Infinite** |
| Descending: click to settled (lower is better) | 5237 ms (±48.6) | 3533 ms (±53.9) | 4853 ms (±114) | 827 ms (±67.1) | 0.16 × (0.14–0.17) **Infinite** | 0.23 × (0.21–0.26) **Infinite** | 0.17 × (0.15–0.19) **Infinite** |
| Ascending: main thread scripting (lower is better) | 5102 ms (±99.1) | 3591 ms (±86.3) | 4828 ms (±110) | 1943 ms (±33.4) | 0.38 × (0.37–0.39) **Infinite** | 0.54 × (0.53–0.56) **Infinite** | 0.40 × (0.39–0.42) **Infinite** |
| Descending: main thread scripting (lower is better) | 5227 ms (±48.7) | 3517 ms (±53.8) | 4840 ms (±113) | 812 ms (±67.1) | 0.16 × (0.14–0.17) **Infinite** | 0.23 × (0.21–0.26) **Infinite** | 0.17 × (0.15–0.19) **Infinite** |

## sort-number - 1,000,000 rows

Click the "salary" column header (number column, unique-ish values) - first click sorts ascending (cold), second click descending. Measured from pointerdown to the end of the first frame committed with all visible rows sorted (and each row consistent: its cells belong to the same data row).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 2508 ms (±75.8) | 3078 ms (±91.7) | 4116 ms (±130) | 679 ms (±31.5) | 0.27 × (0.26–0.29) **Infinite** | 0.22 × (0.21–0.24) **Infinite** | 0.16 × (0.16–0.18) **Infinite** |
| Ascending: click to settled (lower is better) | 2508 ms (±75.8) | 3078 ms (±91.7) | 4116 ms (±130) | 701 ms (±33.6) | 0.28 × (0.26–0.30) **Infinite** | 0.23 × (0.21–0.24) **Infinite** | 0.17 × (0.16–0.18) **Infinite** |
| Descending: click to sorted rows painted (lower is better) | 3380 ms (±128) | 3213 ms (±84.3) | 4027 ms (±77.7) | 714 ms (±45.9) | 0.21 × (0.18–0.22) **Infinite** | 0.22 × (0.19–0.23) **Infinite** | 0.18 × (0.16–0.19) **Infinite** |
| Descending: click to settled (lower is better) | 3380 ms (±128) | 3213 ms (±84.3) | 4027 ms (±77.7) | 714 ms (±45.9) | 0.21 × (0.18–0.22) **Infinite** | 0.22 × (0.19–0.23) **Infinite** | 0.18 × (0.16–0.19) **Infinite** |
| Ascending: main thread scripting (lower is better) | 2493 ms (±76.0) | 3058 ms (±94.5) | 4106 ms (±130) | 663 ms (±31.0) | 0.27 × (0.25–0.29) **Infinite** | 0.22 × (0.20–0.23) **Infinite** | 0.16 × (0.15–0.17) **Infinite** |
| Descending: main thread scripting (lower is better) | 3369 ms (±128) | 3198 ms (±84.2) | 4017 ms (±78.0) | 699 ms (±45.6) | 0.21 × (0.18–0.22) **Infinite** | 0.22 × (0.19–0.23) **Infinite** | 0.17 × (0.15–0.18) **Infinite** |

## scroll-jump - 1,000,000 rows

Programmatic jumps to 10 far-away scroll positions (like dragging the scrollbar thumb). Measured from setting scrollTop to the end of the first frame committed with the first and last visible rows showing the right content, at the right position.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Jump to rows painted (median of jumps) (lower is better) | 28.4 ms (±1.44) | 45.2 ms (±0.66) | 14.8 ms (±0.43) | 45.2 ms (±0.44) | 1.59 × (1.51–1.73) **MUI X** | 1.00 × (0.98–1.02) ≈ | 3.05 × (2.91–3.14) **TanStack** |
| Jump to rows painted (worst jump) (lower is better) | 54.0 ms (±0.96) | 90.3 ms (±14.6) | 44.0 ms (±3.83) | 67.5 ms (±1.42) | 1.25 × (1.19–1.27) **MUI X** | 0.75 × (0.57–0.82) **Infinite** | 1.54 × (1.39–1.72) **TanStack** |
| Jump to settled (median of jumps) (lower is better) | 28.4 ms (±1.44) | 45.2 ms (±0.66) | 14.8 ms (±0.43) | 45.2 ms (±0.44) | 1.59 × (1.51–1.73) **MUI X** | 1.00 × (0.98–1.02) ≈ | 3.05 × (2.91–3.14) **TanStack** |
| Main thread scripting (all jumps) (lower is better) | 205 ms (±8.13) | 332 ms (±26.1) | 102 ms (±2.82) | 279 ms (±4.84) | 1.36 × (1.28–1.43) **MUI X** | 0.84 × (0.75–0.89) **Infinite** | 2.74 × (2.62–2.84) **TanStack** |

## scroll-vertical - 1,000,000 rows

Wheel-scroll down 24000px at 8000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 50.0 % (±0.12) | 48.9 % (±0.23) | 50.3 % (±0.32) | 71.2 % (±1.06) | 1.42 × (1.38–1.44) **Infinite** | 1.46 × (1.41–1.47) **Infinite** | 1.42 × (1.37–1.44) **Infinite** |
| Frames presented without main-thread update (lower is better) | 49.2 % (±0.12) | 48.0 % (±0.13) | 49.4 % (±0.32) | 28.8 % (±1.21) | 0.59 × (0.56–0.63) **Infinite** | 0.60 × (0.57–0.64) **Infinite** | 0.58 × (0.56–0.63) **Infinite** |
| Frames dropped (lower is better) | 0.83 % (±0.23) | 3.13 % (±0.33) | 0.28 % (±0.64) | 0.00 % (±0.27) | 0.00 × (0.00–0.72) **Infinite** | 0.00 × (0.00–0.19) **Infinite** | 0.00 × (0.00–2.15) ≈ |
| Main thread frame rate (rAF) (higher is better) | 59.4 fps (±0.27) | 56.8 fps (±0.36) | 60.0 fps (±0.74) | 51.9 fps (±1.14) | 0.87 × (0.86–0.91) **MUI X** | 0.91 × (0.90–0.95) **AG Grid** | 0.87 × (0.85–0.90) **TanStack** |
| p95 rAF frame interval (lower is better) | 16.8 ms (±0.04) | 33.2 ms (±7.01) | 16.7 ms (±0.05) | 33.3 ms (±2.23) | 1.98 × (1.69–1.99) **MUI X** | 1.00 × (0.85–1.66) ≈ | 1.99 × (1.70–2.00) **TanStack** |
| Worst rAF frame interval (lower is better) | 33.3 ms (±0.08) | 33.4 ms (±9.09) | 16.8 ms (±29.8) | 117 ms (±9.11) | 3.50 × (3.49–4.01) **MUI X** | 3.49 × (2.33–3.99) **AG Grid** | 6.95 × (1.40–7.94) **TanStack** |
| rAF intervals > 25ms (lower is better) | 1.09 % (±0.46) | 5.68 % (±0.35) | 0.00 % (±0.60) | 7.45 % (±1.34) | 6.86 × (4.55–15.2) **MUI X** | 1.31 × (0.95–1.62) ≈ | +7.45 (+5.39 to +8.86) **TanStack** |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±1.89) | 0.00 ms (±0.00) | 0.00 ms (±0.88) | 0.00 (0.00 to +1.97) ≈ | 0.00 (-4.23 to +1.97) ≈ | 0.00 (0.00 to +1.97) ≈ |
| Main thread: scripting (lower is better) | 811 ms (±26.4) | 1097 ms (±22.8) | 508 ms (±14.4) | 1034 ms (±35.7) | 1.27 × (1.24–1.36) **MUI X** | 0.94 × (0.91–1.00) ≈ | 2.04 × (1.93–2.17) **TanStack** |
| Main thread: layout (lower is better) | 78.0 ms (±3.13) | 126 ms (±3.08) | 109 ms (±3.60) | 137 ms (±7.98) | 1.75 × (1.59–1.88) **MUI X** | 1.08 × (0.98–1.16) ≈ | 1.25 × (1.14–1.34) **TanStack** |
| Main thread: style recalc (lower is better) | 112 ms (±3.64) | 523 ms (±9.43) | 58.9 ms (±3.80) | 360 ms (±19.8) | 3.20 × (3.00–3.52) **MUI X** | 0.69 × (0.65–0.75) **Infinite** | 6.11 × (5.45–6.71) **TanStack** |
| Main thread: all tasks (lower is better) | 1842 ms (±42.5) | 2270 ms (±41.7) | 1225 ms (±35.0) | 2188 ms (±96.0) | 1.19 × (1.16–1.30) **MUI X** | 0.96 × (0.94–1.05) ≈ | 1.79 × (1.70–1.95) **TanStack** |

## scroll-horizontal - 1,000,000 rows

Wheel-scroll right/left over all columns, 4 sweeps at 4000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 51.1 % (±0.10) | 66.9 % (±5.23) | 80.3 % (±0.00) | 88.6 % (±5.17) | 1.73 × (1.67–1.89) **Infinite** | 1.33 × (1.14–1.45) **Infinite** | 1.10 × (1.06–1.20) **Infinite** |
| Frames presented without main-thread update (lower is better) | 47.1 % (±0.10) | 31.5 % (±5.40) | 19.0 % (±0.00) | 11.4 % (±4.98) | 0.24 × (0.08–0.31) **Infinite** | 0.36 × (0.11–0.57) **Infinite** | 0.60 × (0.19–0.78) **Infinite** |
| Frames dropped (lower is better) | 1.76 % (±0.19) | 1.79 % (±0.70) | 0.70 % (±0.00) | 0.00 % (±0.58) | 0.00 × (0.00–0.73) **Infinite** | 0.00 × (0.00–0.72) **Infinite** | 0.00 × (0.00–1.83) ≈ |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.21) | 60.0 fps (±0.22) | 60.0 fps (±0.00) | 60.0 fps (±0.66) | 1.00 × (0.98–1.01) ≈ | 1.00 × (0.98–1.01) ≈ | 1.00 × (0.98–1.00) ≈ |
| p95 rAF frame interval (lower is better) | 16.7 ms (±0.04) | 16.8 ms (±0.05) | 16.8 ms (±0.04) | 16.7 ms (±0.05) | 1.00 × (0.99–1.01) ≈ | 0.99 × (0.99–1.01) ≈ | 0.99 × (0.99–1.00) ≈ |
| Worst rAF frame interval (lower is better) | 16.8 ms (±7.38) | 16.8 ms (±7.38) | 16.8 ms (±0.00) | 16.8 ms (±7.42) | 1.00 × (0.50–1.99) ≈ | 1.00 × (0.50–1.99) ≈ | 1.00 × (1.00–1.99) ≈ |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.36) | 0.00 % (±0.36) | 0.00 % (±0.00) | 0.00 % (±1.13) | 0.00 (-0.80 to +2.52) ≈ | 0.00 (-0.81 to +2.52) ≈ | 0.00 (0.00 to +2.52) ≈ |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Main thread: scripting (lower is better) | 501 ms (±22.3) | 334 ms (±12.7) | 196 ms (±9.89) | 224 ms (±24.6) | 0.45 × (0.42–0.55) **Infinite** | 0.67 × (0.64–0.83) **Infinite** | 1.15 × (1.06–1.42) **TanStack** |
| Main thread: layout (lower is better) | 54.5 ms (±2.49) | 83.0 ms (±3.54) | 54.9 ms (±3.52) | 14.9 ms (±3.49) | 0.27 × (0.25–0.41) **Infinite** | 0.18 × (0.16–0.27) **Infinite** | 0.27 × (0.25–0.41) **Infinite** |
| Main thread: style recalc (lower is better) | 28.8 ms (±1.24) | 54.3 ms (±2.05) | 16.1 ms (±1.05) | 65.1 ms (±5.26) | 2.26 × (2.16–2.66) **MUI X** | 1.20 × (1.14–1.41) **AG Grid** | 4.04 × (3.74–4.75) **TanStack** |
| Main thread: all tasks (lower is better) | 970 ms (±38.8) | 942 ms (±40.8) | 510 ms (±32.2) | 632 ms (±42.3) | 0.65 × (0.62–0.74) **Infinite** | 0.67 × (0.63–0.76) **Infinite** | 1.24 × (1.13–1.41) **TanStack** |

## correctness-vertical - 1,000,000 rows

Same kind of vertical wheel gesture, faster (20000px/s). After every painted frame, samples points across the body and checks the cell there is the one that should be there for the current scroll position: "blank" = no cell, "wrong" = a cell for another row/column (stale content, or position lagging behind the scroll). This is the main thread's view of the frame; it reads layout, so it is never combined with the timing passes.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Blank samples (lower is better) | 0.00 % (±0.00) | 1.21 % (±1.89) | 2.11 % (±0.84) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | -1.21 (-5.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** |
| Wrong/stale samples (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 71.3 % (±1.08) | +71.3 (+69.5 to +72.5) **MUI X** | +71.3 (+69.5 to +72.5) **AG Grid** | +71.3 (+69.5 to +72.5) **TanStack** |
| Frames with any blank/wrong sample (lower is better) | 0.00 % (±0.00) | 6.06 % (±9.44) | 10.5 % (±4.20) | 74.1 % (±0.98) | +74.1 (+73.3 to +75.9) **MUI X** | +68.0 (+49.1 to +74.1) **AG Grid** | 7.04 × (3.85–8.14) **TanStack** |
| Worst frame: correct samples (higher is better) | 100 % (±0.00) | 80.0 % (±8.94) | 80.0 % (±0.00) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **MUI X** | 0.00 × (0.00–0.00) **AG Grid** | 0.00 × (0.00–0.00) **TanStack** |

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
| Captured frames with blank rows (lower is better) | 0.00 % (±0.00) | 95.2 % (±3.82) | 14.3 % (±4.02) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Blank body area (avg over frames) (lower is better) | 0.00 % (±0.00) | 63.2 % (±6.31) | 7.06 % (±1.32) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Worst frame: blank rows (lower is better) | 0.00 rows (±0.00) | 18.0 rows (±0.00) | 18.0 rows (±0.00) | 0.00 rows (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Captured frames (higher is better) | 47.0 (±2.30) | 21.0 (±0.89) | 55.0 (±1.22) | 57.0 (±2.70) | 1.21 × (1.12–1.32) **Infinite** | 2.71 × (2.48–2.95) **Infinite** | 1.04 × (1.00–1.13) ≈ |

## updates-low - 1,000,000 rows

Live updates, low frequency. The grid shows the rows in the order of the data. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 561 ms (±49.5) | 86.4 ms (±2.06) | 559 ms (±22.7) | 378 ms (±45.9) | 0.67 × (0.57–0.85) **Infinite** | 4.38 × (4.06–5.45) **AG Grid** | 0.68 × (0.63–0.84) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 742 ms (±56.2) | 101 ms (±1.53) | 902 ms (±18.6) | 519 ms (±47.3) | 0.70 × (0.62–0.83) **Infinite** | 5.14 × (4.96–6.20) **AG Grid** | 0.58 × (0.56–0.68) **Infinite** |
| Update to settled (median of updates) (lower is better) | 561 ms (±49.5) | 86.4 ms (±2.06) | 559 ms (±22.7) | 378 ms (±45.9) | 0.67 × (0.57–0.85) **Infinite** | 4.38 × (4.06–5.45) **AG Grid** | 0.68 × (0.63–0.84) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 3.90 ms (±0.60) | 3.95 ms (±0.34) | 5.12 ms (±0.69) | 3.54 ms (±0.36) | 0.91 × (0.70–1.07) ≈ | 0.90 × (0.75–1.03) ≈ | 0.69 × (0.54–0.79) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 2.56 ms (±0.26) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Main thread: all tasks (all updates) (lower is better) | 3005 ms (±232) | 635 ms (±7.68) | 3226 ms (±112) | 2104 ms (±252) | 0.70 × (0.60–0.87) **Infinite** | 3.31 × (3.04–4.08) **AG Grid** | 0.65 × (0.60–0.80) **Infinite** |

## updates-low-sorted - 1,000,000 rows

Live updates, low frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 3310 ms (±285) | 4243 ms (±284) | 5437 ms (±386) | 659 ms (±38.4) | 0.20 × (0.18–0.23) **Infinite** | 0.16 × (0.14–0.17) **Infinite** | 0.12 × (0.11–0.13) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 3779 ms (±140) | 4352 ms (±299) | 6127 ms (±518) | 819 ms (±63.4) | 0.22 × (0.20–0.25) **Infinite** | 0.19 × (0.17–0.22) **Infinite** | 0.13 × (0.12–0.15) **Infinite** |
| Update to settled (median of updates) (lower is better) | 3310 ms (±285) | 4243 ms (±284) | 5437 ms (±386) | 659 ms (±38.4) | 0.20 × (0.18–0.23) **Infinite** | 0.16 × (0.14–0.17) **Infinite** | 0.12 × (0.11–0.13) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 6.61 ms (±0.17) | 5.38 ms (±0.40) | 9.35 ms (±7.31) | 13.0 ms (±1.44) | 1.97 × (1.74–2.31) **MUI X** | 2.42 × (2.12–2.84) **AG Grid** | 1.39 × (0.51–1.63) ≈ |
| Main thread: style recalc (all updates) (lower is better) | 17.4 ms (±1.35) | 16.6 ms (±2.04) | 8.08 ms (±0.80) | 0.00 ms (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Main thread: all tasks (all updates) (lower is better) | 16910 ms (±1145) | 21753 ms (±1469) | 28383 ms (±1578) | 3543 ms (±208) | 0.21 × (0.20–0.24) **Infinite** | 0.16 × (0.15–0.18) **Infinite** | 0.12 × (0.12–0.14) **Infinite** |

## updates-low-filtered - 1,000,000 rows

Live updates, low frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 804 ms (±17.3) | 323 ms (±8.57) | 2007 ms (±28.2) | 333 ms (±10.7) | 0.41 × (0.39–0.43) **Infinite** | 1.03 × (0.96–1.06) ≈ | 0.17 × (0.16–0.17) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 995 ms (±7.48) | 365 ms (±14.1) | 2557 ms (±69.3) | 470 ms (±29.3) | 0.47 × (0.44–0.52) **Infinite** | 1.29 × (1.17–1.42) **AG Grid** | 0.18 × (0.17–0.20) **Infinite** |
| Update to settled (median of updates) (lower is better) | 804 ms (±17.3) | 323 ms (±8.57) | 2007 ms (±28.2) | 336 ms (±9.96) | 0.42 × (0.39–0.43) **Infinite** | 1.04 × (0.97–1.06) ≈ | 0.17 × (0.16–0.17) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 4.83 ms (±0.24) | 5.77 ms (±0.17) | 4.89 ms (±0.38) | 5.51 ms (±0.58) | 1.14 × (0.98–1.28) ≈ | 0.95 × (0.82–1.06) ≈ | 1.13 × (0.90–1.25) ≈ |
| Main thread: style recalc (all updates) (lower is better) | 4.25 ms (±0.16) | 2.36 ms (±0.25) | 2.00 ms (±0.32) | 0.25 ms (±0.01) | 0.06 × (0.05–0.06) **Infinite** | 0.11 × (0.09–0.11) **Infinite** | 0.12 × (0.11–0.17) **Infinite** |
| Main thread: all tasks (all updates) (lower is better) | 4212 ms (±54.8) | 1780 ms (±33.5) | 9860 ms (±170) | 1798 ms (±93.1) | 0.43 × (0.40–0.46) **Infinite** | 1.01 × (0.96–1.10) ≈ | 0.18 × (0.17–0.20) **Infinite** |

## updates-low-grouped - 1,000,000 rows

Live updates, low frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 2038 ms (±51.4) | 1131 ms (±11.6) | 0.56 × (0.54–0.57) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 3670 ms (±87.5) | 1440 ms (±143) | 0.39 × (0.37–0.46) **Infinite** |
| Update to settled (median of updates) (lower is better) | 2038 ms (±51.4) | 1131 ms (±11.6) | 0.56 × (0.54–0.57) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 2.58 ms (±0.12) | 1.93 ms (±2.37) | 0.75 × (0.60–2.75) ≈ |
| Main thread: style recalc (all updates) (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ |
| Main thread: all tasks (all updates) (lower is better) | 12647 ms (±159) | 6353 ms (±89.7) | 0.50 × (0.49–0.52) **Infinite** |

## updates-high - 1,000,000 rows

Live updates, high frequency. The grid shows the rows in the order of the data. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 1309 ms (±45.0) | 99.6 ms (±17.1) | 1184 ms (±223) | 648 ms (±193) | 0.49 × (0.32–0.72) **Infinite** | 6.51 × (4.12–9.49) **AG Grid** | 0.55 × (0.36–0.80) **Infinite** |
| Update delay, p95 (lower is better) | 748 ms (±103) | 81.2 ms (±2.01) | 834 ms (±42.6) | 490 ms (±41.4) | 0.65 × (0.53–0.77) **Infinite** | 6.03 × (5.56–6.86) **AG Grid** | 0.59 × (0.53–0.67) **Infinite** |
| Frames committed per second (higher is better) | 2.26 fps (±0.21) | 12.3 fps (±0.27) | 1.51 fps (±0.04) | 3.45 fps (±0.47) | 1.53 × (1.33–2.02) **Infinite** | 0.28 × (0.25–0.34) **AG Grid** | 2.29 × (2.02–2.79) **Infinite** |
| Gap between frames, p95 (lower is better) | 893 ms (±127) | 119 ms (±7.85) | 956 ms (±52.6) | 568 ms (±61.3) | 0.64 × (0.51–0.76) **Infinite** | 4.78 × (4.28–5.74) **AG Grid** | 0.59 × (0.53–0.70) **Infinite** |
| Longest gap between frames (lower is better) | 914 ms (±170) | 181 ms (±16.3) | 985 ms (±72.4) | 653 ms (±27.6) | 0.71 × (0.50–0.74) **Infinite** | 3.60 × (3.07–3.85) **AG Grid** | 0.66 × (0.57–0.69) **Infinite** |
| Long tasks: total blocking time (lower is better) | 4739 ms (±34.6) | 1518 ms (±57.9) | 4711 ms (±201) | 4053 ms (±221) | 0.86 × (0.81–0.93) **Infinite** | 2.67 × (2.42–2.90) **AG Grid** | 0.86 × (0.79–0.93) **Infinite** |
| Main thread: layout (lower is better) | 2.67 ms (±0.38) | 34.3 ms (±1.02) | 8.13 ms (±2.73) | 5.45 ms (±0.33) | 2.04 × (1.56–2.27) **MUI X** | 0.16 × (0.15–0.18) **Infinite** | 0.67 × (0.39–0.75) **Infinite** |
| Main thread: style recalc (lower is better) | 1.92 ms (±0.12) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Main thread: all tasks (lower is better) | 5290 ms (±45.2) | 4078 ms (±18.7) | 5182 ms (±230) | 4629 ms (±193) | 0.88 × (0.83–0.93) **Infinite** | 1.14 × (1.08–1.21) **AG Grid** | 0.89 × (0.84–0.97) **Infinite** |

## updates-high-sorted - 1,000,000 rows

Live updates, high frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 6219 ms (±838) | 4967 ms (±386) | 7307 ms (±322) | 1220 ms (±246) | 0.20 × (0.13–0.23) **Infinite** | 0.25 × (0.16–0.29) **Infinite** | 0.17 × (0.11–0.20) **Infinite** |
| Update delay, p95 (lower is better) | 3695 ms (±356) | 3936 ms (±179) | 5822 ms (±116) | 756 ms (±55.8) | 0.20 × (0.18–0.25) **Infinite** | 0.19 × (0.18–0.22) **Infinite** | 0.13 × (0.12–0.15) **Infinite** |
| Frames committed per second (higher is better) | 0.39 fps (±0.03) | 0.22 fps (±0.01) | 0.18 fps (±0.00) | 1.92 fps (±0.21) | 4.90 × (3.90–5.75) **Infinite** | 8.60 × (6.84–9.38) **Infinite** | 10.9 × (8.62–11.8) **Infinite** |
| Gap between frames, p95 (lower is better) | 3826 ms (±320) | 8450 ms (±378) | 6001 ms (±117) | 875 ms (±57.9) | 0.23 × (0.20–0.27) **Infinite** | 0.10 × (0.10–0.12) **Infinite** | 0.15 × (0.14–0.16) **Infinite** |
| Longest gap between frames (lower is better) | 3906 ms (±345) | 8892 ms (±399) | 6050 ms (±116) | 891 ms (±59.7) | 0.23 × (0.20–0.27) **Infinite** | 0.10 × (0.09–0.11) **Infinite** | 0.15 × (0.14–0.17) **Infinite** |
| Long tasks: total blocking time (lower is better) | 9905 ms (±833) | 8792 ms (±396) | 11164 ms (±322) | 4757 ms (±251) | 0.48 × (0.41–0.50) **Infinite** | 0.54 × (0.49–0.57) **Infinite** | 0.43 × (0.39–0.45) **Infinite** |
| Main thread: layout (lower is better) | 3.89 ms (±0.05) | 2.44 ms (±1.25) | 4.89 ms (±0.83) | 15.3 ms (±1.38) | 3.93 × (3.71–4.63) **MUI X** | 6.27 × (3.25–7.40) **AG Grid** | 3.13 × (2.28–3.69) **TanStack** |
| Main thread: style recalc (lower is better) | 7.62 ms (±0.89) | 7.51 ms (±3.16) | 3.14 ms (±0.65) | 0.00 ms (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Main thread: all tasks (lower is better) | 10200 ms (±838) | 8948 ms (±320) | 11290 ms (±322) | 5201 ms (±245) | 0.51 × (0.43–0.53) **Infinite** | 0.58 × (0.53–0.61) **Infinite** | 0.46 × (0.42–0.48) **Infinite** |

## updates-high-filtered - 1,000,000 rows

Live updates, high frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 1012 ms (±108) | 535 ms (±66.6) | 3464 ms (±137) | 396 ms (±54.0) | 0.39 × (0.33–0.47) **Infinite** | 0.74 × (0.65–1.03) ≈ | 0.11 × (0.10–0.14) **Infinite** |
| Update delay, p95 (lower is better) | 802 ms (±21.1) | 334 ms (±13.9) | 2227 ms (±75.1) | 354 ms (±15.0) | 0.44 × (0.41–0.46) **Infinite** | 1.06 × (0.99–1.16) ≈ | 0.16 × (0.15–0.17) **Infinite** |
| Frames committed per second (higher is better) | 1.80 fps (±0.04) | 2.88 fps (±0.12) | 0.54 fps (±0.01) | 5.48 fps (±0.31) | 3.04 × (2.74–3.15) **Infinite** | 1.90 × (1.67–1.96) **Infinite** | 10.2 × (9.18–10.5) **Infinite** |
| Gap between frames, p95 (lower is better) | 883 ms (±22.2) | 543 ms (±28.5) | 2383 ms (±66.3) | 439 ms (±20.6) | 0.50 × (0.46–0.52) **Infinite** | 0.81 × (0.76–0.91) **Infinite** | 0.18 × (0.17–0.19) **Infinite** |
| Longest gap between frames (lower is better) | 896 ms (±23.9) | 829 ms (±22.8) | 2441 ms (±73.6) | 484 ms (±15.3) | 0.54 × (0.51–0.56) **Infinite** | 0.58 × (0.55–0.61) **Infinite** | 0.20 × (0.18–0.21) **Infinite** |
| Long tasks: total blocking time (lower is better) | 4588 ms (±105) | 3837 ms (±78.8) | 7223 ms (±137) | 3611 ms (±66.0) | 0.79 × (0.76–0.81) **Infinite** | 0.94 × (0.92–0.98) **Infinite** | 0.50 × (0.49–0.52) **Infinite** |
| Main thread: layout (lower is better) | 4.41 ms (±0.25) | 10.2 ms (±0.38) | 4.07 ms (±0.16) | 10.2 ms (±0.34) | 2.31 × (2.09–2.43) **MUI X** | 1.00 × (0.96–1.08) ≈ | 2.51 × (2.40–2.69) **TanStack** |
| Main thread: style recalc (lower is better) | 4.03 ms (±0.13) | 3.00 ms (±0.10) | 1.78 ms (±0.29) | 0.51 ms (±0.03) | 0.13 × (0.12–0.14) **Infinite** | 0.17 × (0.16–0.19) **Infinite** | 0.28 × (0.27–0.42) **Infinite** |
| Main thread: all tasks (lower is better) | 4993 ms (±108) | 4516 ms (±66.7) | 7446 ms (±131) | 4383 ms (±52.8) | 0.88 × (0.86–0.91) **Infinite** | 0.97 × (0.96–1.00) ≈ | 0.59 × (0.58–0.61) **Infinite** |

## updates-high-grouped - 1,000,000 rows

Live updates, high frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 2815 ms (±93.1) | 2458 ms (±616) | 0.87 × (0.47–1.00) **Infinite** |
| Update delay, p95 (lower is better) | 2358 ms (±47.3) | 1302 ms (±133) | 0.55 × (0.50–0.65) **Infinite** |
| Frames committed per second (higher is better) | 0.44 fps (±0.01) | 1.09 fps (±0.13) | 2.46 × (1.95–2.76) **Infinite** |
| Gap between frames, p95 (lower is better) | 2535 ms (±41.4) | 1616 ms (±121) | 0.64 × (0.56–0.67) **Infinite** |
| Longest gap between frames (lower is better) | 2581 ms (±47.5) | 1712 ms (±138) | 0.66 × (0.56–0.69) **Infinite** |
| Long tasks: total blocking time (lower is better) | 6634 ms (±93.2) | 6126 ms (±589) | 0.92 × (0.76–0.98) **Infinite** |
| Main thread: layout (lower is better) | 1.73 ms (±0.21) | 1.63 ms (±0.19) | 0.94 × (0.72–1.24) ≈ |
| Main thread: style recalc (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ |
| Main thread: all tasks (lower is better) | 6796 ms (±93.1) | 6570 ms (±683) | 0.97 × (0.78–1.02) ≈ |
