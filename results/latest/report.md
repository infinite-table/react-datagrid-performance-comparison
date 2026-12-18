# MUI X Data Grid vs AG Grid vs TanStack Table vs Infinite Table — benchmark report

- Run: `ci` · 2026-12-18T13:02:30.474Z
- MUI X Data Grid 9.20.0 · AG Grid 37.0.0 · TanStack Table 9.3.1 · Infinite Table 12.2.0
- 1,000,000 rows (data checksum `1000000:19e5eebe`) × 20 columns, identical data for every grid
- Chrome 136.0.7103.25 · headless · CPU throttling 1× · viewport 1400×1000
- 5 measured runs per grid per scenario (+1 warmup, discarded), interleaved, fresh browser context per run
- Linux 7.0.0-1020-azure x64 · INTEL(R) XEON(R) PLATINUM 8573C × 4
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
| Time to first rows painted (lower is better) | 854 ms (±12.4) | 758 ms (±17.2) | 787 ms (±11.2) | 607 ms (±20.1) | 0.71 × (0.69–0.75) **Infinite** | 0.80 × (0.77–0.85) **Infinite** | 0.77 × (0.74–0.81) **Infinite** |
| Time until settled (lower is better) | 854 ms (±12.4) | 861 ms (±17.4) | 787 ms (±11.2) | 626 ms (±21.5) | 0.73 × (0.69–0.76) **Infinite** | 0.73 × (0.68–0.76) **Infinite** | 0.80 × (0.75–0.82) **Infinite** |
| Main thread: scripting (lower is better) | 839 ms (±12.4) | 730 ms (±17.6) | 776 ms (±11.2) | 576 ms (±17.5) | 0.69 × (0.66–0.72) **Infinite** | 0.79 × (0.76–0.84) **Infinite** | 0.74 × (0.72–0.78) **Infinite** |
| Main thread: layout (lower is better) | 5.48 ms (±0.07) | 7.04 ms (±0.08) | 4.83 ms (±0.37) | 6.07 ms (±0.08) | 1.11 × (1.09–1.13) **MUI X** | 0.86 × (0.85–0.89) **Infinite** | 1.26 × (1.09–1.33) **TanStack** |
| Main thread: style recalc (lower is better) | 5.50 ms (±0.06) | 13.1 ms (±0.28) | 1.89 ms (±0.08) | 12.7 ms (±0.57) | 2.31 × (2.19–2.47) **MUI X** | 0.97 × (0.92–1.04) ≈ | 6.71 × (6.38–7.38) **TanStack** |
| Main thread: all tasks (lower is better) | 858 ms (±12.4) | 767 ms (±42.7) | 809 ms (±16.1) | 631 ms (±15.8) | 0.74 × (0.71–0.76) **Infinite** | 0.82 × (0.74–0.86) **Infinite** | 0.78 × (0.75–0.81) **Infinite** |
| Memory retained by grid: total (lower is better) | 145 MB (±0.00) | 202 MB (±0.02) | 302 MB (±0.00) | 90.7 MB (±0.42) | 0.62 × (0.62–0.62) **Infinite** | 0.45 × (0.44–0.45) **Infinite** | 0.30 × (0.30–0.30) **Infinite** |
| JS heap retained by grid (lower is better) | 145 MB (±0.00) | 202 MB (±0.02) | 287 MB (±0.00) | 90.7 MB (±0.42) | 0.62 × (0.62–0.62) **Infinite** | 0.45 × (0.44–0.45) **Infinite** | 0.32 × (0.31–0.32) **Infinite** |
| ArrayBuffers retained by grid (lower is better) | 0.03 MB (±0.00) | 0.06 MB (±0.00) | 15.3 MB (±0.00) | 0.00 MB (±0.00) | 0.16 × (0.16–0.16) **Infinite** | 0.07 × (0.07–0.07) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| WebAssembly memory (lower is better) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| DOM elements in grid (lower is better) | 530 (±0.00) | 634 (±0.00) | 352 (±0.00) | 609 (±0.00) | 1.15 × (1.15–1.15) **MUI X** | 0.96 × (0.96–0.96) **Infinite** | 1.73 × (1.73–1.73) **TanStack** |

## sort-string - 1,000,000 rows

Click the "code" column header (string column, unique-ish values) three times - the first click sorts ascending (cold), the second one descending, and the third one removes the sort. Measured from pointerdown to the end of the first frame committed with all visible rows sorted - or, for the third click, back in the order of the data (and each row consistent: its cells belong to the same data row).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 4815 ms (±132) | 3792 ms (±70.5) | 5444 ms (±213) | 1727 ms (±20.6) | 0.36 × (0.34–0.37) **Infinite** | 0.46 × (0.44–0.46) **Infinite** | 0.32 × (0.30–0.34) **Infinite** |
| Ascending: click to settled (lower is better) | 4815 ms (±132) | 3792 ms (±70.5) | 5444 ms (±213) | 1745 ms (±24.6) | 0.36 × (0.35–0.37) **Infinite** | 0.46 × (0.44–0.47) **Infinite** | 0.32 × (0.31–0.34) **Infinite** |
| Descending: click to sorted rows painted (lower is better) | 5066 ms (±134) | 3759 ms (±118) | 5375 ms (±150) | 660 ms (±55.0) | 0.13 × (0.13–0.15) **Infinite** | 0.18 × (0.17–0.21) **Infinite** | 0.12 × (0.12–0.14) **Infinite** |
| Descending: click to settled (lower is better) | 5066 ms (±134) | 3759 ms (±118) | 5375 ms (±150) | 660 ms (±55.0) | 0.13 × (0.13–0.15) **Infinite** | 0.18 × (0.17–0.21) **Infinite** | 0.12 × (0.12–0.14) **Infinite** |
| Unsort: click to unsorted rows painted (lower is better) | 492 ms (±27.6) | 185 ms (±3.05) | 15.6 ms (±0.59) | 504 ms (±69.2) | 1.03 × (0.81–1.12) ≈ | 2.73 × (2.17–2.96) **AG Grid** | 32.3 × (25.4–35.3) **TanStack** |
| Unsort: click to settled (lower is better) | 492 ms (±27.6) | 185 ms (±3.05) | 15.6 ms (±0.59) | 811 ms (±76.0) | 1.65 × (1.43–1.76) **MUI X** | 4.38 × (3.79–4.68) **AG Grid** | 52.0 × (44.7–55.5) **TanStack** |
| Ascending: main thread scripting (lower is better) | 4801 ms (±132) | 3773 ms (±70.7) | 5434 ms (±213) | 1712 ms (±20.2) | 0.36 × (0.34–0.36) **Infinite** | 0.45 × (0.44–0.46) **Infinite** | 0.31 × (0.30–0.34) **Infinite** |
| Descending: main thread scripting (lower is better) | 5056 ms (±134) | 3744 ms (±118) | 5364 ms (±151) | 645 ms (±54.1) | 0.13 × (0.12–0.15) **Infinite** | 0.17 × (0.16–0.20) **Infinite** | 0.12 × (0.12–0.14) **Infinite** |
| Unsort: main thread scripting (lower is better) | 478 ms (±27.7) | 171 ms (±3.20) | 6.68 ms (±0.53) | 491 ms (±68.9) | 1.03 × (0.81–1.12) ≈ | 2.88 × (2.27–3.13) **AG Grid** | 73.5 × (58.6–92.2) **TanStack** |

## sort-number - 1,000,000 rows

Click the "salary" column header (number column, unique-ish values) three times - the first click sorts ascending (cold), the second one descending, and the third one removes the sort. Measured from pointerdown to the end of the first frame committed with all visible rows sorted - or, for the third click, back in the order of the data (and each row consistent: its cells belong to the same data row).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 2625 ms (±55.7) | 3978 ms (±67.0) | 4795 ms (±174) | 637 ms (±7.52) | 0.24 × (0.24–0.25) **Infinite** | 0.16 × (0.16–0.16) **Infinite** | 0.13 × (0.13–0.14) **Infinite** |
| Ascending: click to settled (lower is better) | 2625 ms (±55.7) | 3978 ms (±67.0) | 4795 ms (±174) | 646 ms (±9.28) | 0.25 × (0.24–0.26) **Infinite** | 0.16 × (0.16–0.17) **Infinite** | 0.13 × (0.13–0.14) **Infinite** |
| Descending: click to sorted rows painted (lower is better) | 3689 ms (±72.3) | 3993 ms (±171) | 4677 ms (±117) | 657 ms (±44.0) | 0.18 × (0.16–0.19) **Infinite** | 0.16 × (0.15–0.18) **Infinite** | 0.14 × (0.12–0.15) **Infinite** |
| Descending: click to settled (lower is better) | 3689 ms (±72.3) | 3993 ms (±171) | 4677 ms (±117) | 657 ms (±44.0) | 0.18 × (0.16–0.19) **Infinite** | 0.16 × (0.15–0.18) **Infinite** | 0.14 × (0.12–0.15) **Infinite** |
| Unsort: click to unsorted rows painted (lower is better) | 478 ms (±13.1) | 187 ms (±1.58) | 14.7 ms (±0.60) | 480 ms (±72.0) | 1.01 × (0.84–1.23) ≈ | 2.57 × (2.13–3.14) **AG Grid** | 32.7 × (27.2–40.1) **TanStack** |
| Unsort: click to settled (lower is better) | 478 ms (±13.1) | 187 ms (±1.58) | 14.7 ms (±0.60) | 794 ms (±77.1) | 1.66 × (1.45–1.87) **MUI X** | 4.24 × (3.70–4.78) **AG Grid** | 54.1 × (47.3–61.0) **TanStack** |
| Ascending: main thread scripting (lower is better) | 2611 ms (±55.5) | 3959 ms (±65.9) | 4785 ms (±174) | 622 ms (±7.35) | 0.24 × (0.23–0.25) **Infinite** | 0.16 × (0.15–0.16) **Infinite** | 0.13 × (0.12–0.14) **Infinite** |
| Descending: main thread scripting (lower is better) | 3679 ms (±72.5) | 3977 ms (±171) | 4668 ms (±117) | 644 ms (±44.4) | 0.18 × (0.15–0.19) **Infinite** | 0.16 × (0.14–0.17) **Infinite** | 0.14 × (0.12–0.15) **Infinite** |
| Unsort: main thread scripting (lower is better) | 464 ms (±13.4) | 173 ms (±3.85) | 5.95 ms (±0.52) | 468 ms (±71.4) | 1.01 × (0.83–1.24) ≈ | 2.70 × (2.23–3.31) **AG Grid** | 78.5 × (65.0–96.5) **TanStack** |

## scroll-jump - 1,000,000 rows

Programmatic jumps to 10 far-away scroll positions (like dragging the scrollbar thumb). Measured from setting scrollTop to the end of the first frame committed with the first and last visible rows showing the right content, at the right position.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Jump to rows painted (median of jumps) (lower is better) | 25.2 ms (±0.55) | 37.4 ms (±1.25) | 14.0 ms (±0.31) | 38.8 ms (±0.49) | 1.54 × (1.49–1.59) **MUI X** | 1.04 × (0.98–1.07) ≈ | 2.77 × (2.75–2.91) **TanStack** |
| Jump to rows painted (worst jump) (lower is better) | 49.9 ms (±1.83) | 82.5 ms (±9.55) | 36.9 ms (±2.20) | 57.3 ms (±2.67) | 1.15 × (1.10–1.25) **MUI X** | 0.69 × (0.56–0.75) **Infinite** | 1.55 × (1.41–1.69) **TanStack** |
| Jump to settled (median of jumps) (lower is better) | 25.2 ms (±0.55) | 37.4 ms (±1.25) | 14.0 ms (±0.31) | 38.8 ms (±0.49) | 1.54 × (1.49–1.59) **MUI X** | 1.04 × (0.98–1.07) ≈ | 2.77 × (2.75–2.91) **TanStack** |
| Main thread scripting (all jumps) (lower is better) | 175 ms (±4.68) | 280 ms (±20.9) | 89.0 ms (±1.41) | 239 ms (±4.39) | 1.36 × (1.32–1.42) **MUI X** | 0.85 × (0.74–0.87) **Infinite** | 2.68 × (2.59–2.73) **TanStack** |

## scroll-vertical - 1,000,000 rows

Wheel-scroll down 24000px at 8000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 50.1 % (±0.10) | 49.6 % (±0.30) | 50.1 % (±0.10) | 64.5 % (±1.30) | 1.29 × (1.26–1.32) **Infinite** | 1.30 × (1.27–1.34) **Infinite** | 1.29 × (1.26–1.32) **Infinite** |
| Frames presented without main-thread update (lower is better) | 49.3 % (±0.10) | 48.7 % (±0.24) | 49.3 % (±0.10) | 35.5 % (±1.30) | 0.72 × (0.68–0.75) **Infinite** | 0.73 × (0.69–0.76) **Infinite** | 0.72 × (0.68–0.75) **Infinite** |
| Frames dropped (lower is better) | 0.55 % (±0.20) | 1.68 % (±0.52) | 0.55 % (±0.20) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Main thread frame rate (rAF) (higher is better) | 59.7 fps (±0.23) | 58.4 fps (±0.58) | 59.7 fps (±0.23) | 54.8 fps (±0.42) | 0.92 × (0.91–0.93) **MUI X** | 0.94 × (0.92–0.96) **AG Grid** | 0.92 × (0.91–0.93) **TanStack** |
| p95 rAF frame interval (lower is better) | 16.7 ms (±0.05) | 16.8 ms (±0.05) | 16.7 ms (±0.04) | 16.8 ms (±0.00) | 1.01 × (1.00–1.01) **MUI X** | 1.00 × (1.00–1.01) ≈ | 1.01 × (1.00–1.01) ≈ |
| Worst rAF frame interval (lower is better) | 33.3 ms (±11.7) | 33.4 ms (±7.42) | 33.3 ms (±7.38) | 117 ms (±7.46) | 3.50 × (2.33–6.95) **MUI X** | 3.49 × (2.33–3.49) **AG Grid** | 3.50 × (3.00–6.95) **TanStack** |
| rAF intervals > 25ms (lower is better) | 0.54 % (±0.24) | 2.76 % (±0.87) | 0.54 % (±0.38) | 4.14 % (±0.86) | +3.60 (+1.80 to +4.14) **MUI X** | 1.50 × (0.85–2.53) ≈ | +3.60 (+1.80 to +4.14) **TanStack** |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±3.39) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (-7.57 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Main thread: scripting (lower is better) | 636 ms (±19.2) | 918 ms (±20.7) | 435 ms (±17.8) | 830 ms (±22.3) | 1.30 × (1.29–1.40) **MUI X** | 0.90 × (0.87–0.96) **Infinite** | 1.91 × (1.81–2.02) **TanStack** |
| Main thread: layout (lower is better) | 68.1 ms (±1.75) | 111 ms (±1.79) | 93.1 ms (±4.53) | 105 ms (±2.79) | 1.55 × (1.46–1.60) **MUI X** | 0.95 × (0.90–0.98) **Infinite** | 1.13 × (1.03–1.17) **TanStack** |
| Main thread: style recalc (lower is better) | 103 ms (±2.83) | 442 ms (±6.25) | 49.2 ms (±1.80) | 290 ms (±4.53) | 2.82 × (2.72–2.92) **MUI X** | 0.66 × (0.64–0.67) **Infinite** | 5.89 × (5.64–6.20) **TanStack** |
| Main thread: all tasks (lower is better) | 1543 ms (±24.2) | 1979 ms (±29.7) | 1075 ms (±30.4) | 1857 ms (±37.4) | 1.20 × (1.17–1.24) **MUI X** | 0.94 × (0.92–0.97) **Infinite** | 1.73 × (1.64–1.78) **TanStack** |

## scroll-horizontal - 1,000,000 rows

Wheel-scroll right/left over all columns, 4 sweeps at 4000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 58.1 % (±10.6) | 76.2 % (±5.87) | 80.3 % (±0.00) | 89.0 % (±4.95) | 1.53 × (1.13–1.73) **Infinite** | 1.17 × (1.02–1.25) **Infinite** | 1.11 × (1.05–1.19) **Infinite** |
| Frames presented without main-thread update (lower is better) | 40.4 % (±10.2) | 21.8 % (±5.84) | 19.0 % (±0.00) | 9.68 % (±4.94) | 0.24 × (0.12–0.47) **Infinite** | 0.44 × (0.22–0.88) **Infinite** | 0.51 × (0.26–0.85) **Infinite** |
| Frames dropped (lower is better) | 1.52 % (±0.45) | 1.57 % (±0.35) | 0.70 % (±0.00) | 0.00 % (±0.58) | 0.00 × (0.00–0.85) **Infinite** | 0.00 × (0.00–0.82) **Infinite** | 0.00 × (0.00–1.83) ≈ |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.00) | 60.0 fps (±0.22) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.01) ≈ | 1.00 × (1.00–1.00) ≈ |
| p95 rAF frame interval (lower is better) | 16.8 ms (±0.05) | 16.8 ms (±0.05) | 16.8 ms (±0.05) | 16.8 ms (±0.04) | 1.00 × (0.99–1.01) ≈ | 1.00 × (1.00–1.01) ≈ | 1.00 × (0.99–1.01) ≈ |
| Worst rAF frame interval (lower is better) | 16.8 ms (±0.00) | 16.8 ms (±7.38) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 1.00 × (1.00–1.00) ≈ | 1.00 × (0.50–1.00) ≈ | 1.00 × (1.00–1.00) ≈ |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.37) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (-0.82 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Main thread: scripting (lower is better) | 406 ms (±23.3) | 285 ms (±5.05) | 176 ms (±6.71) | 200 ms (±5.19) | 0.49 × (0.46–0.55) **Infinite** | 0.70 × (0.66–0.72) **Infinite** | 1.13 × (1.07–1.18) **TanStack** |
| Main thread: layout (lower is better) | 52.6 ms (±3.01) | 74.6 ms (±3.87) | 53.8 ms (±2.59) | 13.6 ms (±0.71) | 0.26 × (0.24–0.29) **Infinite** | 0.18 × (0.16–0.19) **Infinite** | 0.25 × (0.22–0.27) **Infinite** |
| Main thread: style recalc (lower is better) | 26.3 ms (±0.67) | 44.9 ms (±3.40) | 15.2 ms (±0.48) | 59.1 ms (±2.86) | 2.24 × (2.06–2.36) **MUI X** | 1.32 × (1.13–1.38) **AG Grid** | 3.90 × (3.49–4.10) **TanStack** |
| Main thread: all tasks (lower is better) | 863 ms (±36.3) | 846 ms (±19.9) | 476 ms (±18.0) | 588 ms (±21.2) | 0.68 × (0.65–0.73) **Infinite** | 0.70 × (0.66–0.74) **Infinite** | 1.24 × (1.14–1.29) **TanStack** |

## correctness-vertical - 1,000,000 rows

Same kind of vertical wheel gesture, faster (20000px/s). After every painted frame, samples points across the body and checks the cell there is the one that should be there for the current scroll position: "blank" = no cell, "wrong" = a cell for another row/column (stale content, or position lagging behind the scroll). This is the main thread's view of the frame; it reads layout, so it is never combined with the timing passes.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Blank samples (lower is better) | 0.00 % (±0.00) | 1.89 % (±0.65) | 2.78 % (±0.46) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Wrong/stale samples (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 74.4 % (±0.46) | +74.4 (+73.6 to +74.9) **MUI X** | +74.4 (+73.6 to +74.9) **AG Grid** | +74.4 (+73.6 to +74.9) **TanStack** |
| Frames with any blank/wrong sample (lower is better) | 0.00 % (±0.00) | 9.43 % (±3.26) | 13.9 % (±2.28) | 79.4 % (±1.18) | +79.4 (+77.1 to +80.0) **MUI X** | 8.42 × (5.16–10.7) **AG Grid** | 5.70 × (4.42–6.27) **TanStack** |
| Worst frame: correct samples (higher is better) | 100 % (±0.00) | 80.0 % (±0.00) | 80.0 % (±0.00) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **MUI X** | 0.00 × (0.00–0.00) **AG Grid** | 0.00 × (0.00–0.00) **TanStack** |

## correctness-horizontal - 1,000,000 rows

Same kind of horizontal wheel gesture. After every painted frame, samples points across the body and checks the cell there is the one that should be there for the current scroll position: "blank" = no cell, "wrong" = a cell for another row/column (stale content, or position lagging behind the scroll). This is the main thread's view of the frame; it reads layout, so it is never combined with the timing passes.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Blank samples (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Wrong/stale samples (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.04) | 0.00 (0.00 to +0.08) ≈ | 0.00 (0.00 to +0.08) ≈ | 0.00 (0.00 to +0.08) ≈ |
| Frames with any blank/wrong sample (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.74) | 0.00 (0.00 to +1.65) ≈ | 0.00 (0.00 to +1.65) ≈ | 0.00 (0.00 to +1.65) ≈ |
| Worst frame: correct samples (higher is better) | 100 % (±0.00) | 100 % (±0.00) | 100 % (±0.00) | 100 % (±2.65) | 1.00 × (0.94–1.00) ≈ | 1.00 × (0.94–1.00) ≈ | 1.00 × (0.94–1.00) ≈ |

## visual-blank-vertical - 1,000,000 rows

Fast vertical wheel gesture (20000px/s) while recording what the compositor actually displays (CDP screencast). Each frame is checked for blank areas: vertical runs of the body with no text where rows should be. Unlike the correctness probe, this also catches the compositor scrolling ahead of the main thread. Screencast capture skips frames under load and adds overhead - compare the grids, not absolute numbers.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Captured frames with blank rows (lower is better) | 0.00 % (±0.00) | 73.3 % (±3.88) | 8.47 % (±3.25) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Blank body area (avg over frames) (lower is better) | 0.00 % (±0.00) | 30.4 % (±1.81) | 4.61 % (±1.03) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Worst frame: blank rows (lower is better) | 0.00 rows (±0.00) | 18.0 rows (±0.00) | 18.0 rows (±0.00) | 0.00 rows (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Captured frames (higher is better) | 56.0 (±0.89) | 31.0 (±1.14) | 59.0 (±1.64) | 67.0 (±2.28) | 1.20 × (1.16–1.25) **Infinite** | 2.16 × (2.03–2.26) **Infinite** | 1.14 × (1.07–1.19) **Infinite** |

## updates-low - 1,000,000 rows

Live updates, low frequency. The grid shows the rows in the order of the data. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 593 ms (±20.9) | 104 ms (±1.36) | 583 ms (±5.72) | 424 ms (±10.1) | 0.72 × (0.70–0.76) **Infinite** | 4.07 × (4.00–4.28) **AG Grid** | 0.73 × (0.72–0.77) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 755 ms (±18.9) | 119 ms (±1.71) | 853 ms (±11.8) | 579 ms (±18.6) | 0.77 × (0.73–0.80) **Infinite** | 4.86 × (4.65–5.08) **AG Grid** | 0.68 × (0.65–0.71) **Infinite** |
| Update to settled (median of updates) (lower is better) | 593 ms (±20.9) | 104 ms (±1.36) | 583 ms (±5.72) | 424 ms (±10.1) | 0.72 × (0.70–0.76) **Infinite** | 4.07 × (4.00–4.28) **AG Grid** | 0.73 × (0.72–0.77) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 3.21 ms (±0.24) | 3.38 ms (±0.36) | 4.50 ms (±0.30) | 2.82 ms (±0.33) | 0.88 × (0.80–1.17) ≈ | 0.83 × (0.70–1.03) ≈ | 0.63 × (0.55–0.77) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 1.96 ms (±0.14) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.21 ms (±0.02) | 0.10 × (0.09–0.12) **Infinite** | +0.21 (+0.19 to +0.23) **AG Grid** | +0.21 (+0.19 to +0.23) **TanStack** |
| Main thread: all tasks (all updates) (lower is better) | 3152 ms (±89.6) | 711 ms (±4.25) | 3197 ms (±22.1) | 2397 ms (±59.6) | 0.76 × (0.73–0.80) **Infinite** | 3.37 × (3.32–3.54) **AG Grid** | 0.75 × (0.74–0.79) **Infinite** |

## updates-low-sorted - 1,000,000 rows

Live updates, low frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 2613 ms (±62.0) | 5569 ms (±117) | 5435 ms (±88.2) | 603 ms (±22.2) | 0.23 × (0.21–0.24) **Infinite** | 0.11 × (0.10–0.11) **Infinite** | 0.11 × (0.10–0.11) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 3072 ms (±64.7) | 5693 ms (±122) | 6214 ms (±138) | 789 ms (±33.2) | 0.26 × (0.24–0.27) **Infinite** | 0.14 × (0.13–0.15) **Infinite** | 0.13 × (0.12–0.13) **Infinite** |
| Update to settled (median of updates) (lower is better) | 2613 ms (±62.0) | 5569 ms (±117) | 5435 ms (±88.2) | 603 ms (±22.2) | 0.23 × (0.21–0.24) **Infinite** | 0.11 × (0.10–0.11) **Infinite** | 0.11 × (0.10–0.11) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 6.06 ms (±0.21) | 4.79 ms (±0.13) | 8.28 ms (±0.18) | 11.6 ms (±1.19) | 1.92 × (1.70–2.19) **MUI X** | 2.43 × (2.19–2.77) **AG Grid** | 1.41 × (1.27–1.60) **TanStack** |
| Main thread: style recalc (all updates) (lower is better) | 14.1 ms (±0.50) | 13.0 ms (±0.42) | 6.91 ms (±0.47) | 0.24 ms (±0.03) | 0.02 × (0.02–0.02) **Infinite** | 0.02 × (0.02–0.02) **Infinite** | 0.04 × (0.03–0.04) **Infinite** |
| Main thread: all tasks (all updates) (lower is better) | 13821 ms (±186) | 27971 ms (±517) | 29234 ms (±754) | 3162 ms (±109) | 0.23 × (0.22–0.24) **Infinite** | 0.11 × (0.11–0.12) **Infinite** | 0.11 × (0.10–0.11) **Infinite** |

## updates-low-filtered - 1,000,000 rows

Live updates, low frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 812 ms (±3.97) | 282 ms (±4.32) | 1881 ms (±14.0) | 330 ms (±1.99) | 0.41 × (0.40–0.41) **Infinite** | 1.17 × (1.14–1.19) **AG Grid** | 0.18 × (0.17–0.18) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 993 ms (±5.86) | 329 ms (±8.04) | 2309 ms (±35.1) | 468 ms (±11.5) | 0.47 × (0.47–0.49) **Infinite** | 1.42 × (1.40–1.54) **AG Grid** | 0.20 × (0.20–0.21) **Infinite** |
| Update to settled (median of updates) (lower is better) | 812 ms (±3.97) | 282 ms (±4.32) | 1881 ms (±14.0) | 331 ms (±2.92) | 0.41 × (0.40–0.41) **Infinite** | 1.17 × (1.14–1.19) **AG Grid** | 0.18 × (0.17–0.18) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 4.29 ms (±0.10) | 5.12 ms (±0.26) | 4.41 ms (±0.41) | 4.84 ms (±0.55) | 1.13 × (1.05–1.37) **MUI X** | 0.95 × (0.88–1.15) ≈ | 1.10 × (0.99–1.36) ≈ |
| Main thread: style recalc (all updates) (lower is better) | 3.75 ms (±0.06) | 2.07 ms (±0.18) | 1.42 ms (±0.18) | 0.41 ms (±0.02) | 0.11 × (0.10–0.12) **Infinite** | 0.20 × (0.17–0.22) **Infinite** | 0.29 × (0.23–0.32) **Infinite** |
| Main thread: all tasks (all updates) (lower is better) | 4250 ms (±12.0) | 1588 ms (±22.2) | 9235 ms (±75.6) | 1813 ms (±23.3) | 0.43 × (0.42–0.43) **Infinite** | 1.14 × (1.12–1.17) **AG Grid** | 0.20 × (0.19–0.20) **Infinite** |

## updates-low-grouped - 1,000,000 rows

Live updates, low frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 1977 ms (±16.8) | 1017 ms (±7.56) | 0.51 × (0.51–0.52) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 3443 ms (±239) | 1269 ms (±32.2) | 0.37 × (0.35–0.44) **Infinite** |
| Update to settled (median of updates) (lower is better) | 1977 ms (±16.8) | 1017 ms (±7.56) | 0.51 × (0.51–0.52) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 2.30 ms (±0.22) | 1.62 ms (±0.07) | 0.70 × (0.58–0.74) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 0.00 ms (±0.00) | 0.36 ms (±0.02) | +0.36 (+0.34 to +0.40) **TanStack** |
| Main thread: all tasks (all updates) (lower is better) | 12131 ms (±417) | 5785 ms (±203) | 0.48 × (0.44–0.52) **Infinite** |

## updates-high - 1,000,000 rows

Live updates, high frequency. The grid shows the rows in the order of the data. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 825 ms (±357) | 165 ms (±30.8) | 1363 ms (±37.2) | 504 ms (±114) | 0.61 × (0.33–0.85) **Infinite** | 3.05 × (2.37–4.39) **AG Grid** | 0.37 × (0.29–0.52) **Infinite** |
| Update delay, p95 (lower is better) | 391 ms (±4.99) | 94.1 ms (±1.34) | 799 ms (±20.4) | 448 ms (±5.15) | 1.14 × (1.14–1.18) **MUI X** | 4.76 × (4.66–4.87) **AG Grid** | 0.56 × (0.55–0.59) **Infinite** |
| Frames committed per second (higher is better) | 3.33 fps (±0.12) | 10.1 fps (±0.15) | 1.50 fps (±0.01) | 3.84 fps (±0.25) | 1.15 × (1.07–1.33) **Infinite** | 0.38 × (0.36–0.42) **AG Grid** | 2.57 × (2.38–2.80) **Infinite** |
| Gap between frames, p95 (lower is better) | 539 ms (±39.6) | 131 ms (±7.23) | 942 ms (±6.94) | 553 ms (±7.67) | 1.03 × (0.89–1.06) ≈ | 4.22 × (3.87–4.49) **AG Grid** | 0.59 × (0.58–0.61) **Infinite** |
| Longest gap between frames (lower is better) | 567 ms (±133) | 209 ms (±1.90) | 988 ms (±3.78) | 580 ms (±6.59) | 1.02 × (0.69–1.05) ≈ | 2.77 × (2.70–2.79) **AG Grid** | 0.59 × (0.57–0.59) **Infinite** |
| Long tasks: total blocking time (lower is better) | 3941 ms (±298) | 2013 ms (±22.7) | 4916 ms (±37.5) | 3914 ms (±94.3) | 0.99 × (0.87–1.03) ≈ | 1.94 × (1.89–2.02) **AG Grid** | 0.80 × (0.77–0.83) **Infinite** |
| Main thread: layout (lower is better) | 4.73 ms (±2.55) | 24.9 ms (±0.64) | 6.39 ms (±0.26) | 5.30 ms (±0.22) | 1.12 × (0.51–1.22) ≈ | 0.21 × (0.21–0.23) **Infinite** | 0.83 × (0.77–0.89) **Infinite** |
| Main thread: style recalc (lower is better) | 2.97 ms (±0.18) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.20 ms (±0.02) | 0.07 × (0.06–0.08) **Infinite** | +0.20 (+0.19 to +0.24) **AG Grid** | +0.20 (+0.19 to +0.24) **TanStack** |
| Main thread: all tasks (lower is better) | 4814 ms (±379) | 4143 ms (±31.8) | 5362 ms (±41.0) | 4486 ms (±114) | 0.93 × (0.82–0.97) **Infinite** | 1.08 × (1.06–1.13) **AG Grid** | 0.84 × (0.82–0.87) **Infinite** |

## updates-high-sorted - 1,000,000 rows

Live updates, high frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 4151 ms (±577) | 7285 ms (±211) | 7597 ms (±486) | 1392 ms (±231) | 0.34 × (0.23–0.39) **Infinite** | 0.19 × (0.15–0.22) **Infinite** | 0.18 × (0.14–0.21) **Infinite** |
| Update delay, p95 (lower is better) | 2407 ms (±203) | 5174 ms (±84.3) | 5868 ms (±239) | 714 ms (±32.9) | 0.30 × (0.25–0.31) **Infinite** | 0.14 × (0.13–0.14) **Infinite** | 0.12 × (0.11–0.12) **Infinite** |
| Frames committed per second (higher is better) | 0.74 fps (±0.05) | 0.18 fps (±0.00) | 0.17 fps (±0.01) | 2.23 fps (±0.23) | 3.03 × (2.45–3.47) **Infinite** | 12.6 × (10.2–13.3) **Infinite** | 12.9 × (10.5–14.0) **Infinite** |
| Gap between frames, p95 (lower is better) | 2695 ms (±187) | 10636 ms (±212) | 6061 ms (±240) | 853 ms (±59.5) | 0.32 × (0.28–0.36) **Infinite** | 0.08 × (0.07–0.09) **Infinite** | 0.14 × (0.13–0.16) **Infinite** |
| Longest gap between frames (lower is better) | 2749 ms (±191) | 11192 ms (±223) | 6095 ms (±240) | 917 ms (±89.7) | 0.33 × (0.29–0.39) **Infinite** | 0.08 × (0.07–0.09) **Infinite** | 0.15 × (0.13–0.17) **Infinite** |
| Long tasks: total blocking time (lower is better) | 7769 ms (±578) | 11092 ms (±223) | 11457 ms (±486) | 4885 ms (±242) | 0.63 × (0.54–0.67) **Infinite** | 0.44 × (0.41–0.47) **Infinite** | 0.43 × (0.39–0.45) **Infinite** |
| Main thread: layout (lower is better) | 4.61 ms (±0.20) | 3.49 ms (±0.92) | 4.38 ms (±0.25) | 16.4 ms (±0.31) | 3.55 × (3.26–3.62) **MUI X** | 4.69 × (4.35–8.42) **AG Grid** | 3.73 × (3.46–3.96) **TanStack** |
| Main thread: style recalc (lower is better) | 9.21 ms (±0.78) | 10.4 ms (±4.21) | 3.45 ms (±0.53) | 0.21 ms (±0.04) | 0.02 × (0.02–0.03) **Infinite** | 0.02 × (0.01–0.04) **Infinite** | 0.06 × (0.04–0.10) **Infinite** |
| Main thread: all tasks (lower is better) | 8188 ms (±582) | 11289 ms (±167) | 11579 ms (±486) | 5380 ms (±228) | 0.66 × (0.57–0.69) **Infinite** | 0.48 × (0.45–0.50) **Infinite** | 0.46 × (0.43–0.48) **Infinite** |

## updates-high-filtered - 1,000,000 rows

Live updates, high frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 1255 ms (±88.1) | 369 ms (±102) | 3216 ms (±73.5) | 586 ms (±80.0) | 0.47 × (0.36–0.49) **Infinite** | 1.58 × (1.04–1.85) **AG Grid** | 0.18 × (0.14–0.19) **Infinite** |
| Update delay, p95 (lower is better) | 850 ms (±14.9) | 274 ms (±6.88) | 2112 ms (±48.0) | 403 ms (±22.2) | 0.47 × (0.46–0.52) **Infinite** | 1.47 × (1.40–1.60) **AG Grid** | 0.19 × (0.18–0.21) **Infinite** |
| Frames committed per second (higher is better) | 1.73 fps (±0.09) | 3.49 fps (±0.04) | 0.56 fps (±0.06) | 4.15 fps (±0.18) | 2.40 × (2.17–2.61) **Infinite** | 1.19 × (1.16–1.30) **Infinite** | 7.43 × (6.06–8.08) **Infinite** |
| Gap between frames, p95 (lower is better) | 936 ms (±21.8) | 430 ms (±18.4) | 2268 ms (±36.4) | 508 ms (±16.2) | 0.54 × (0.52–0.57) **Infinite** | 1.18 × (1.15–1.30) **AG Grid** | 0.22 × (0.22–0.24) **Infinite** |
| Longest gap between frames (lower is better) | 944 ms (±22.0) | 722 ms (±6.50) | 2320 ms (±52.3) | 539 ms (±32.9) | 0.57 × (0.53–0.63) **Infinite** | 0.75 × (0.70–0.82) **Infinite** | 0.23 × (0.22–0.25) **Infinite** |
| Long tasks: total blocking time (lower is better) | 4747 ms (±86.6) | 3574 ms (±78.7) | 6977 ms (±73.6) | 3872 ms (±54.6) | 0.82 × (0.79–0.82) **Infinite** | 1.08 × (1.04–1.10) **AG Grid** | 0.55 × (0.54–0.56) **Infinite** |
| Main thread: layout (lower is better) | 4.77 ms (±0.22) | 10.4 ms (±0.29) | 3.76 ms (±0.34) | 9.68 ms (±1.10) | 2.03 × (1.85–2.48) **MUI X** | 0.93 × (0.87–1.14) ≈ | 2.57 × (2.26–3.14) **TanStack** |
| Main thread: style recalc (lower is better) | 4.07 ms (±0.10) | 3.08 ms (±0.15) | 1.27 ms (±0.25) | 0.71 ms (±0.07) | 0.17 × (0.16–0.20) **Infinite** | 0.23 × (0.21–0.28) **Infinite** | 0.56 × (0.41–0.66) **Infinite** |
| Main thread: all tasks (lower is better) | 5237 ms (±88.1) | 4350 ms (±97.4) | 7197 ms (±73.9) | 4569 ms (±78.6) | 0.87 × (0.84–0.88) **Infinite** | 1.05 × (1.01–1.06) **AG Grid** | 0.63 × (0.61–0.64) **Infinite** |

## updates-high-grouped - 1,000,000 rows

Live updates, high frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 2618 ms (±24.5) | 2001 ms (±91.9) | 0.76 × (0.74–0.83) **Infinite** |
| Update delay, p95 (lower is better) | 2247 ms (±29.8) | 1172 ms (±29.4) | 0.52 × (0.50–0.54) **Infinite** |
| Frames committed per second (higher is better) | 0.45 fps (±0.00) | 1.18 fps (±0.14) | 2.60 × (2.51–3.27) **Infinite** |
| Gap between frames, p95 (lower is better) | 2428 ms (±26.3) | 1326 ms (±19.7) | 0.55 × (0.53–0.55) **Infinite** |
| Longest gap between frames (lower is better) | 2469 ms (±30.0) | 1375 ms (±37.8) | 0.56 × (0.54–0.58) **Infinite** |
| Long tasks: total blocking time (lower is better) | 6438 ms (±24.5) | 5690 ms (±90.4) | 0.88 × (0.87–0.91) **Infinite** |
| Main thread: layout (lower is better) | 1.33 ms (±0.09) | 1.63 ms (±0.16) | 1.22 × (1.03–1.35) **TanStack** |
| Main thread: style recalc (lower is better) | 0.00 ms (±0.00) | 0.21 ms (±0.02) | +0.21 (+0.19 to +0.23) **TanStack** |
| Main thread: all tasks (lower is better) | 6600 ms (±24.4) | 6469 ms (±254) | 0.98 × (0.90–1.00) ≈ |
