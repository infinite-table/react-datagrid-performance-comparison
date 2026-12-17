# MUI X Data Grid vs AG Grid vs TanStack Table vs Infinite Table — benchmark report

- Run: `ci` · 2026-12-17T22:17:35.054Z
- MUI X Data Grid 9.19.0 · AG Grid 37.0.0 · TanStack Table 9.3.1 · Infinite Table 12.2.0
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
| Time to first rows painted (lower is better) | 873 ms (±11.6) | 740 ms (±28.8) | 784 ms (±13.7) | 580 ms (±29.0) | 0.66 × (0.64–0.73) **Infinite** | 0.78 × (0.72–0.86) **Infinite** | 0.74 × (0.72–0.81) **Infinite** |
| Time until settled (lower is better) | 873 ms (±11.6) | 839 ms (±21.0) | 784 ms (±13.7) | 580 ms (±29.0) | 0.66 × (0.64–0.73) **Infinite** | 0.69 × (0.67–0.76) **Infinite** | 0.74 × (0.72–0.81) **Infinite** |
| Main thread: scripting (lower is better) | 855 ms (±12.0) | 710 ms (±29.6) | 772 ms (±14.1) | 545 ms (±30.2) | 0.64 × (0.61–0.70) **Infinite** | 0.77 × (0.70–0.85) **Infinite** | 0.71 × (0.69–0.78) **Infinite** |
| Main thread: layout (lower is better) | 5.88 ms (±0.31) | 7.88 ms (±0.40) | 5.19 ms (±0.18) | 7.13 ms (±0.19) | 1.21 × (1.10–1.28) **MUI X** | 0.91 × (0.87–0.99) **Infinite** | 1.38 × (1.33–1.46) **TanStack** |
| Main thread: style recalc (lower is better) | 6.00 ms (±0.12) | 14.5 ms (±0.48) | 2.12 ms (±0.51) | 14.9 ms (±0.87) | 2.48 × (2.39–2.77) **MUI X** | 1.03 × (0.98–1.14) ≈ | 7.01 × (4.94–8.01) **TanStack** |
| Main thread: all tasks (lower is better) | 877 ms (±11.6) | 800 ms (±18.9) | 787 ms (±5.77) | 584 ms (±29.9) | 0.67 × (0.64–0.73) **Infinite** | 0.73 × (0.71–0.80) **Infinite** | 0.74 × (0.72–0.81) **Infinite** |
| Memory retained by grid: total (lower is better) | 145 MB (±0.00) | 202 MB (±0.01) | 302 MB (±0.00) | 90.7 MB (±0.02) | 0.62 × (0.62–0.62) **Infinite** | 0.45 × (0.45–0.45) **Infinite** | 0.30 × (0.30–0.30) **Infinite** |
| JS heap retained by grid (lower is better) | 145 MB (±0.00) | 202 MB (±0.01) | 287 MB (±0.00) | 90.7 MB (±0.02) | 0.62 × (0.62–0.63) **Infinite** | 0.45 × (0.45–0.45) **Infinite** | 0.32 × (0.32–0.32) **Infinite** |
| ArrayBuffers retained by grid (lower is better) | 0.03 MB (±0.00) | 0.06 MB (±0.00) | 15.3 MB (±0.00) | 0.00 MB (±0.00) | 0.16 × (0.16–0.16) **Infinite** | 0.07 × (0.07–0.07) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| WebAssembly memory (lower is better) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| DOM elements in grid (lower is better) | 530 (±0.00) | 634 (±0.00) | 352 (±0.00) | 609 (±0.00) | 1.15 × (1.15–1.15) **MUI X** | 0.96 × (0.96–0.96) **Infinite** | 1.73 × (1.73–1.73) **TanStack** |

## sort-string - 1,000,000 rows

Click the "code" column header (string column, unique-ish values) three times - the first click sorts ascending (cold), the second one descending, and the third one removes the sort. Measured from pointerdown to the end of the first frame committed with all visible rows sorted - or, for the third click, back in the order of the data (and each row consistent: its cells belong to the same data row).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 5386 ms (±202) | 3809 ms (±154) | 5259 ms (±210) | 2108 ms (±81.7) | 0.39 × (0.36–0.40) **Infinite** | 0.55 × (0.51–0.58) **Infinite** | 0.40 × (0.37–0.43) **Infinite** |
| Ascending: click to settled (lower is better) | 5386 ms (±202) | 3809 ms (±154) | 5259 ms (±210) | 2121 ms (±82.2) | 0.39 × (0.36–0.40) **Infinite** | 0.56 × (0.51–0.59) **Infinite** | 0.40 × (0.37–0.43) **Infinite** |
| Descending: click to sorted rows painted (lower is better) | 5518 ms (±180) | 3683 ms (±132) | 5023 ms (±237) | 850 ms (±18.7) | 0.15 × (0.15–0.16) **Infinite** | 0.23 × (0.22–0.24) **Infinite** | 0.17 × (0.16–0.17) **Infinite** |
| Descending: click to settled (lower is better) | 5518 ms (±180) | 3683 ms (±132) | 5023 ms (±237) | 850 ms (±18.7) | 0.15 × (0.15–0.16) **Infinite** | 0.23 × (0.22–0.24) **Infinite** | 0.17 × (0.16–0.17) **Infinite** |
| Unsort: click to unsorted rows painted (lower is better) | 513 ms (±33.6) | 206 ms (±8.78) | 15.7 ms (±0.85) | 463 ms (±66.1) | 0.90 × (0.77–1.17) ≈ | 2.25 × (1.91–2.76) **AG Grid** | 29.5 × (25.1–35.6) **TanStack** |
| Unsort: click to settled (lower is better) | 513 ms (±33.6) | 206 ms (±8.78) | 15.7 ms (±0.85) | 778 ms (±69.1) | 1.52 × (1.35–1.88) **MUI X** | 3.77 × (3.37–4.24) **AG Grid** | 49.4 × (44.1–55.1) **TanStack** |
| Ascending: main thread scripting (lower is better) | 5371 ms (±203) | 3787 ms (±155) | 5249 ms (±210) | 2091 ms (±81.2) | 0.39 × (0.36–0.40) **Infinite** | 0.55 × (0.51–0.58) **Infinite** | 0.40 × (0.37–0.43) **Infinite** |
| Descending: main thread scripting (lower is better) | 5507 ms (±180) | 3665 ms (±132) | 5013 ms (±237) | 836 ms (±19.4) | 0.15 × (0.14–0.16) **Infinite** | 0.23 × (0.21–0.24) **Infinite** | 0.17 × (0.15–0.17) **Infinite** |
| Unsort: main thread scripting (lower is better) | 497 ms (±34.4) | 192 ms (±8.77) | 6.67 ms (±0.72) | 450 ms (±66.5) | 0.91 × (0.77–1.19) ≈ | 2.35 × (1.99–2.92) **AG Grid** | 67.5 × (57.1–83.2) **TanStack** |

## sort-number - 1,000,000 rows

Click the "salary" column header (number column, unique-ish values) three times - the first click sorts ascending (cold), the second one descending, and the third one removes the sort. Measured from pointerdown to the end of the first frame committed with all visible rows sorted - or, for the third click, back in the order of the data (and each row consistent: its cells belong to the same data row).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 2694 ms (±62.6) | 3208 ms (±92.7) | 4214 ms (±128) | 709 ms (±22.0) | 0.26 × (0.25–0.27) **Infinite** | 0.22 × (0.21–0.23) **Infinite** | 0.17 × (0.16–0.17) **Infinite** |
| Ascending: click to settled (lower is better) | 2694 ms (±62.6) | 3208 ms (±92.7) | 4214 ms (±128) | 731 ms (±26.8) | 0.27 × (0.25–0.28) **Infinite** | 0.23 × (0.21–0.24) **Infinite** | 0.17 × (0.16–0.18) **Infinite** |
| Descending: click to sorted rows painted (lower is better) | 3634 ms (±120) | 3274 ms (±82.8) | 4182 ms (±185) | 757 ms (±60.7) | 0.21 × (0.18–0.22) **Infinite** | 0.23 × (0.20–0.24) **Infinite** | 0.18 × (0.15–0.19) **Infinite** |
| Descending: click to settled (lower is better) | 3634 ms (±120) | 3274 ms (±82.8) | 4182 ms (±185) | 757 ms (±60.7) | 0.21 × (0.18–0.22) **Infinite** | 0.23 × (0.20–0.24) **Infinite** | 0.18 × (0.15–0.19) **Infinite** |
| Unsort: click to unsorted rows painted (lower is better) | 498 ms (±57.3) | 196 ms (±2.11) | 16.5 ms (±0.76) | 474 ms (±18.9) | 0.95 × (0.80–1.04) ≈ | 2.42 × (2.27–2.51) **AG Grid** | 28.7 × (26.5–29.7) **TanStack** |
| Unsort: click to settled (lower is better) | 498 ms (±57.3) | 196 ms (±2.11) | 16.5 ms (±0.76) | 778 ms (±19.7) | 1.56 × (1.31–1.70) **MUI X** | 3.97 × (3.79–4.06) **AG Grid** | 47.1 × (43.6–49.3) **TanStack** |
| Ascending: main thread scripting (lower is better) | 2680 ms (±62.6) | 3193 ms (±92.1) | 4203 ms (±127) | 693 ms (±21.6) | 0.26 × (0.25–0.27) **Infinite** | 0.22 × (0.21–0.23) **Infinite** | 0.16 × (0.15–0.17) **Infinite** |
| Descending: main thread scripting (lower is better) | 3624 ms (±120) | 3261 ms (±82.6) | 4172 ms (±186) | 744 ms (±60.6) | 0.21 × (0.17–0.21) **Infinite** | 0.23 × (0.19–0.24) **Infinite** | 0.18 × (0.15–0.19) **Infinite** |
| Unsort: main thread scripting (lower is better) | 480 ms (±57.4) | 181 ms (±0.89) | 7.02 ms (±0.56) | 457 ms (±18.2) | 0.95 × (0.80–1.05) ≈ | 2.53 × (2.38–2.64) **AG Grid** | 65.1 × (57.1–71.1) **TanStack** |

## scroll-jump - 1,000,000 rows

Programmatic jumps to 10 far-away scroll positions (like dragging the scrollbar thumb). Measured from setting scrollTop to the end of the first frame committed with the first and last visible rows showing the right content, at the right position.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Jump to rows painted (median of jumps) (lower is better) | 29.7 ms (±0.57) | 44.2 ms (±1.37) | 15.3 ms (±0.41) | 45.3 ms (±1.30) | 1.52 × (1.50–1.63) **MUI X** | 1.02 × (0.98–1.08) ≈ | 2.96 × (2.91–3.16) **TanStack** |
| Jump to rows painted (worst jump) (lower is better) | 54.1 ms (±2.86) | 97.8 ms (±24.3) | 41.5 ms (±2.58) | 65.5 ms (±2.07) | 1.21 × (1.10–1.29) **MUI X** | 0.67 × (0.43–0.72) **Infinite** | 1.58 × (1.39–1.64) **TanStack** |
| Jump to settled (median of jumps) (lower is better) | 29.7 ms (±0.57) | 44.2 ms (±1.37) | 15.3 ms (±0.41) | 45.3 ms (±1.30) | 1.52 × (1.50–1.63) **MUI X** | 1.02 × (0.98–1.08) ≈ | 2.96 × (2.91–3.16) **TanStack** |
| Main thread scripting (all jumps) (lower is better) | 204 ms (±2.73) | 371 ms (±36.7) | 100 ms (±2.06) | 276 ms (±3.36) | 1.35 × (1.32–1.38) **MUI X** | 0.74 × (0.67–0.89) **Infinite** | 2.76 × (2.66–2.83) **TanStack** |

## scroll-vertical - 1,000,000 rows

Wheel-scroll down 24000px at 8000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 50.0 % (±0.12) | 49.0 % (±0.12) | 49.9 % (±0.21) | 67.1 % (±1.70) | 1.34 × (1.33–1.41) **Infinite** | 1.37 × (1.36–1.44) **Infinite** | 1.34 × (1.33–1.42) **Infinite** |
| Frames presented without main-thread update (lower is better) | 49.2 % (±0.13) | 48.3 % (±0.10) | 49.0 % (±0.21) | 32.9 % (±1.81) | 0.67 × (0.59–0.68) **Infinite** | 0.68 × (0.60–0.69) **Infinite** | 0.67 × (0.59–0.68) **Infinite** |
| Frames dropped (lower is better) | 0.83 % (±0.25) | 2.83 % (±0.16) | 1.11 % (±0.42) | 0.00 % (±0.26) | 0.00 × (0.00–0.70) **Infinite** | 0.00 × (0.00–0.21) **Infinite** | 0.00 × (0.00–0.71) **Infinite** |
| Main thread frame rate (rAF) (higher is better) | 59.4 fps (±0.29) | 57.1 fps (±0.18) | 59.0 fps (±0.49) | 52.5 fps (±1.54) | 0.89 × (0.84–0.91) **MUI X** | 0.92 × (0.87–0.94) **AG Grid** | 0.89 × (0.84–0.91) **TanStack** |
| p95 rAF frame interval (lower is better) | 16.8 ms (±0.04) | 16.8 ms (±2.05) | 16.7 ms (±0.05) | 33.3 ms (±7.39) | 1.98 × (1.00–1.99) **MUI X** | 1.98 × (1.00–1.99) ≈ | 1.99 × (1.01–2.00) **TanStack** |
| Worst rAF frame interval (lower is better) | 33.4 ms (±14.9) | 33.4 ms (±7.38) | 33.4 ms (±27.3) | 117 ms (±7.48) | 3.49 × (1.75–3.99) **MUI X** | 3.49 × (2.34–3.99) **AG Grid** | 3.49 × (1.40–6.95) **TanStack** |
| rAF intervals > 25ms (lower is better) | 1.09 % (±0.25) | 4.55 % (±0.32) | 0.55 % (±0.63) | 6.17 % (±2.80) | 5.65 × (3.77–10.7) **MUI X** | 1.36 × (0.92–2.57) ≈ | +5.62 (+3.64 to +11.1) **TanStack** |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±1.69) | 0.00 (0.00 to +3.78) ≈ | 0.00 (0.00 to +3.78) ≈ | 0.00 (0.00 to +3.78) ≈ |
| Main thread: scripting (lower is better) | 804 ms (±11.6) | 1077 ms (±14.7) | 504 ms (±17.7) | 998 ms (±42.8) | 1.24 × (1.21–1.35) **MUI X** | 0.93 × (0.90–1.01) ≈ | 1.98 × (1.87–2.15) **TanStack** |
| Main thread: layout (lower is better) | 80.2 ms (±5.44) | 128 ms (±3.48) | 114 ms (±4.94) | 130 ms (±6.91) | 1.62 × (1.43–1.72) **MUI X** | 1.02 × (0.94–1.08) ≈ | 1.14 × (1.06–1.23) **TanStack** |
| Main thread: style recalc (lower is better) | 114 ms (±2.36) | 531 ms (±17.1) | 58.9 ms (±1.58) | 373 ms (±24.8) | 3.26 × (3.11–3.68) **MUI X** | 0.70 × (0.66–0.79) **Infinite** | 6.33 × (6.09–7.14) **TanStack** |
| Main thread: all tasks (lower is better) | 1832 ms (±27.6) | 2267 ms (±40.0) | 1208 ms (±21.7) | 2151 ms (±93.4) | 1.17 × (1.14–1.27) **MUI X** | 0.95 × (0.92–1.03) ≈ | 1.78 × (1.73–1.93) **TanStack** |

## scroll-horizontal - 1,000,000 rows

Wheel-scroll right/left over all columns, 4 sweeps at 4000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 51.1 % (±0.00) | 66.1 % (±5.64) | 80.3 % (±0.06) | 87.4 % (±5.38) | 1.71 × (1.54–1.80) **Infinite** | 1.32 × (1.14–1.43) **Infinite** | 1.09 × (0.98–1.15) ≈ |
| Frames presented without main-thread update (lower is better) | 47.2 % (±0.01) | 31.9 % (±5.34) | 19.0 % (±0.26) | 12.6 % (±5.67) | 0.27 × (0.16–0.45) **Infinite** | 0.39 × (0.23–0.67) **Infinite** | 0.66 × (0.39–1.12) ≈ |
| Frames dropped (lower is better) | 1.75 % (±0.01) | 1.81 % (±0.62) | 0.70 % (±0.32) | 0.00 % (±0.60) | 0.00 × (0.00–0.76) **Infinite** | 0.00 × (0.00–0.74) **Infinite** | 0.00 × (0.00–1.89) ≈ |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.00) | 60.0 fps (±0.43) | 60.0 fps (±0.22) | 60.0 fps (±0.27) | 1.00 × (0.99–1.00) ≈ | 1.00 × (0.99–1.02) ≈ | 1.00 × (0.99–1.01) ≈ |
| p95 rAF frame interval (lower is better) | 16.8 ms (±0.05) | 16.7 ms (±0.04) | 16.7 ms (±0.04) | 16.7 ms (±0.05) | 0.99 × (0.99–1.01) ≈ | 1.00 × (0.99–1.01) ≈ | 1.00 × (0.99–1.01) ≈ |
| Worst rAF frame interval (lower is better) | 16.8 ms (±0.00) | 16.8 ms (±9.09) | 16.8 ms (±7.42) | 16.8 ms (±9.04) | 1.00 × (1.00–1.98) ≈ | 1.00 × (0.50–1.98) ≈ | 1.00 × (0.50–1.98) ≈ |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.73) | 0.00 % (±0.37) | 0.00 % (±0.45) | 0.00 (0.00 to +0.82) ≈ | 0.00 (-1.64 to +0.82) ≈ | 0.00 (-0.82 to +0.82) ≈ |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Main thread: scripting (lower is better) | 491 ms (±8.79) | 340 ms (±4.55) | 193 ms (±4.85) | 230 ms (±10.3) | 0.47 × (0.43–0.48) **Infinite** | 0.68 × (0.62–0.70) **Infinite** | 1.19 × (1.09–1.23) **TanStack** |
| Main thread: layout (lower is better) | 55.3 ms (±1.43) | 82.8 ms (±4.73) | 56.6 ms (±1.54) | 15.7 ms (±1.77) | 0.28 × (0.26–0.34) **Infinite** | 0.19 × (0.16–0.23) **Infinite** | 0.28 × (0.24–0.33) **Infinite** |
| Main thread: style recalc (lower is better) | 28.3 ms (±0.79) | 55.1 ms (±5.52) | 16.5 ms (±0.72) | 68.4 ms (±3.15) | 2.42 × (2.30–2.65) **MUI X** | 1.24 × (1.03–1.36) **AG Grid** | 4.14 × (3.94–4.54) **TanStack** |
| Main thread: all tasks (lower is better) | 951 ms (±10.2) | 944 ms (±15.5) | 510 ms (±15.1) | 648 ms (±15.0) | 0.68 × (0.66–0.70) **Infinite** | 0.69 × (0.67–0.71) **Infinite** | 1.27 × (1.19–1.31) **TanStack** |

## correctness-vertical - 1,000,000 rows

Same kind of vertical wheel gesture, faster (20000px/s). After every painted frame, samples points across the body and checks the cell there is the one that should be there for the current scroll position: "blank" = no cell, "wrong" = a cell for another row/column (stale content, or position lagging behind the scroll). This is the main thread's view of the frame; it reads layout, so it is never combined with the timing passes.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Blank samples (lower is better) | 0.00 % (±0.00) | 1.62 % (±0.89) | 2.34 % (±0.44) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Wrong/stale samples (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 71.7 % (±1.82) | +71.7 (+68.5 to +73.1) **MUI X** | +71.7 (+68.5 to +73.1) **AG Grid** | +71.7 (+68.5 to +73.1) **TanStack** |
| Frames with any blank/wrong sample (lower is better) | 0.00 % (±0.00) | 8.11 % (±4.46) | 11.7 % (±2.20) | 76.7 % (±2.60) | +76.7 (+71.0 to +77.4) **MUI X** | 9.46 × (5.52–29.1) **AG Grid** | 6.56 × (5.84–9.97) **TanStack** |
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
| Captured frames with blank rows (lower is better) | 0.00 % (±0.00) | 91.7 % (±1.78) | 12.1 % (±3.80) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Blank body area (avg over frames) (lower is better) | 0.00 % (±0.00) | 50.2 % (±3.70) | 6.51 % (±1.22) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Worst frame: blank rows (lower is better) | 0.00 rows (±0.00) | 18.0 rows (±0.00) | 18.0 rows (±0.00) | 0.00 rows (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Captured frames (higher is better) | 50.0 (±1.95) | 23.0 (±0.84) | 58.0 (±1.79) | 58.0 (±0.84) | 1.16 × (1.09–1.21) **Infinite** | 2.52 × (2.42–2.64) **Infinite** | 1.00 × (0.98–1.07) ≈ |

## updates-low - 1,000,000 rows

Live updates, low frequency. The grid shows the rows in the order of the data. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 527 ms (±57.7) | 80.5 ms (±0.28) | 521 ms (±15.5) | 396 ms (±42.5) | 0.75 × (0.62–0.91) **Infinite** | 4.92 × (4.49–5.79) **AG Grid** | 0.76 × (0.68–0.90) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 709 ms (±38.3) | 95.0 ms (±2.29) | 875 ms (±16.5) | 569 ms (±37.6) | 0.80 × (0.71–0.86) **Infinite** | 5.99 × (5.38–6.38) **AG Grid** | 0.65 × (0.58–0.69) **Infinite** |
| Update to settled (median of updates) (lower is better) | 527 ms (±57.7) | 80.5 ms (±0.28) | 521 ms (±15.5) | 396 ms (±42.5) | 0.75 × (0.62–0.91) **Infinite** | 4.92 × (4.49–5.79) **AG Grid** | 0.76 × (0.68–0.90) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 3.64 ms (±0.29) | 3.22 ms (±2.34) | 5.48 ms (±0.84) | 3.57 ms (±0.40) | 0.98 × (0.85–1.14) ≈ | 1.11 × (0.42–1.28) ≈ | 0.65 × (0.54–0.80) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 2.26 ms (±0.11) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.16 ms (±0.01) | 0.07 × (0.06–0.08) **Infinite** | +0.16 (+0.14 to +0.17) **AG Grid** | +0.16 (+0.14 to +0.17) **TanStack** |
| Main thread: all tasks (all updates) (lower is better) | 2772 ms (±257) | 591 ms (±4.11) | 3002 ms (±69.5) | 2137 ms (±238) | 0.77 × (0.64–0.95) **Infinite** | 3.62 × (3.37–4.38) **AG Grid** | 0.71 × (0.65–0.86) **Infinite** |

## updates-low-sorted - 1,000,000 rows

Live updates, low frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 2939 ms (±145) | 3916 ms (±72.1) | 4860 ms (±214) | 616 ms (±37.1) | 0.21 × (0.19–0.23) **Infinite** | 0.16 × (0.15–0.17) **Infinite** | 0.13 × (0.11–0.14) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 3341 ms (±86.9) | 4003 ms (±105) | 5420 ms (±147) | 755 ms (±81.4) | 0.23 × (0.22–0.28) **Infinite** | 0.19 × (0.18–0.23) **Infinite** | 0.14 × (0.14–0.17) **Infinite** |
| Update to settled (median of updates) (lower is better) | 2939 ms (±145) | 3916 ms (±72.1) | 4860 ms (±214) | 616 ms (±37.1) | 0.21 × (0.19–0.23) **Infinite** | 0.16 × (0.15–0.17) **Infinite** | 0.13 × (0.11–0.14) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 6.81 ms (±0.75) | 5.16 ms (±0.50) | 9.70 ms (±0.72) | 12.7 ms (±0.97) | 1.87 × (1.54–2.17) **MUI X** | 2.46 × (2.09–2.83) **AG Grid** | 1.31 × (1.15–1.50) **TanStack** |
| Main thread: style recalc (all updates) (lower is better) | 17.9 ms (±2.09) | 16.8 ms (±0.72) | 8.16 ms (±0.67) | 0.24 ms (±0.04) | 0.01 × (0.01–0.02) **Infinite** | 0.01 × (0.01–0.02) **Infinite** | 0.03 × (0.02–0.04) **Infinite** |
| Main thread: all tasks (all updates) (lower is better) | 15110 ms (±693) | 19785 ms (±385) | 25766 ms (±1049) | 3272 ms (±241) | 0.22 × (0.20–0.25) **Infinite** | 0.17 × (0.15–0.18) **Infinite** | 0.13 × (0.12–0.14) **Infinite** |

## updates-low-filtered - 1,000,000 rows

Live updates, low frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 772 ms (±17.7) | 307 ms (±4.23) | 1977 ms (±8.18) | 337 ms (±22.0) | 0.44 × (0.41–0.49) **Infinite** | 1.10 × (1.03–1.22) **AG Grid** | 0.17 × (0.16–0.19) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 970 ms (±12.7) | 348 ms (±3.06) | 2376 ms (±51.7) | 451 ms (±8.34) | 0.46 × (0.45–0.48) **Infinite** | 1.30 × (1.27–1.34) **AG Grid** | 0.19 × (0.18–0.20) **Infinite** |
| Update to settled (median of updates) (lower is better) | 772 ms (±17.7) | 307 ms (±4.23) | 1977 ms (±8.18) | 340 ms (±22.8) | 0.44 × (0.41–0.49) **Infinite** | 1.11 × (1.03–1.23) **AG Grid** | 0.17 × (0.16–0.19) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 4.64 ms (±1.02) | 5.97 ms (±0.30) | 4.70 ms (±0.37) | 5.89 ms (±0.66) | 1.27 × (0.85–1.41) ≈ | 0.99 × (0.82–1.11) ≈ | 1.25 × (1.04–1.39) **TanStack** |
| Main thread: style recalc (all updates) (lower is better) | 3.99 ms (±0.13) | 2.25 ms (±0.10) | 1.49 ms (±0.25) | 0.33 ms (±0.03) | 0.08 × (0.08–0.09) **Infinite** | 0.15 × (0.14–0.17) **Infinite** | 0.22 × (0.17–0.26) **Infinite** |
| Main thread: all tasks (all updates) (lower is better) | 4064 ms (±72.2) | 1693 ms (±15.3) | 9515 ms (±73.3) | 1834 ms (±63.5) | 0.45 × (0.43–0.47) **Infinite** | 1.08 × (1.03–1.13) **AG Grid** | 0.19 × (0.18–0.20) **Infinite** |

## updates-low-grouped - 1,000,000 rows

Live updates, low frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 1954 ms (±28.9) | 1150 ms (±121) | 0.59 × (0.58–0.73) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 3799 ms (±168) | 1584 ms (±91.9) | 0.42 × (0.37–0.44) **Infinite** |
| Update to settled (median of updates) (lower is better) | 1954 ms (±28.9) | 1150 ms (±121) | 0.59 × (0.58–0.73) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 2.70 ms (±0.21) | 1.75 ms (±0.11) | 0.65 × (0.58–0.72) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 0.00 ms (±0.00) | 0.31 ms (±0.02) | +0.31 (+0.27 to +0.32) **TanStack** |
| Main thread: all tasks (all updates) (lower is better) | 12470 ms (±162) | 6489 ms (±176) | 0.52 × (0.51–0.55) **Infinite** |

## updates-high - 1,000,000 rows

Live updates, high frequency. The grid shows the rows in the order of the data. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 1244 ms (±281) | 98.3 ms (±13.1) | 1112 ms (±65.4) | 500 ms (±126) | 0.40 × (0.32–0.66) **Infinite** | 5.09 × (4.14–7.55) **AG Grid** | 0.45 × (0.39–0.67) **Infinite** |
| Update delay, p95 (lower is better) | 656 ms (±45.4) | 73.9 ms (±2.04) | 795 ms (±33.9) | 444 ms (±20.6) | 0.68 × (0.60–0.73) **Infinite** | 6.01 × (5.69–6.46) **AG Grid** | 0.56 × (0.52–0.60) **Infinite** |
| Frames committed per second (higher is better) | 2.41 fps (±0.07) | 13.0 fps (±0.08) | 1.57 fps (±0.02) | 4.13 fps (±0.45) | 1.71 × (1.40–1.85) **Infinite** | 0.32 × (0.26–0.34) **AG Grid** | 2.63 × (2.16–2.84) **Infinite** |
| Gap between frames, p95 (lower is better) | 799 ms (±26.8) | 112 ms (±2.95) | 920 ms (±38.1) | 535 ms (±26.0) | 0.67 × (0.65–0.74) **Infinite** | 4.79 × (4.69–5.29) **AG Grid** | 0.58 × (0.56–0.64) **Infinite** |
| Longest gap between frames (lower is better) | 872 ms (±55.7) | 167 ms (±1.26) | 933 ms (±47.1) | 594 ms (±24.8) | 0.68 × (0.62–0.78) **Infinite** | 3.56 × (3.29–3.62) **AG Grid** | 0.64 × (0.58–0.68) **Infinite** |
| Long tasks: total blocking time (lower is better) | 4582 ms (±230) | 1360 ms (±11.7) | 4664 ms (±59.0) | 3853 ms (±135) | 0.84 × (0.80–0.91) **Infinite** | 2.83 × (2.81–3.05) **AG Grid** | 0.83 × (0.82–0.89) **Infinite** |
| Main thread: layout (lower is better) | 3.04 ms (±0.35) | 33.9 ms (±0.38) | 7.51 ms (±2.52) | 5.75 ms (±0.21) | 1.89 × (1.70–2.36) **MUI X** | 0.17 × (0.16–0.18) **Infinite** | 0.77 × (0.45–0.87) **Infinite** |
| Main thread: style recalc (lower is better) | 2.00 ms (±0.15) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.17 ms (±0.01) | 0.08 × (0.08–0.09) **Infinite** | +0.17 (+0.15 to +0.17) **AG Grid** | +0.17 (+0.15 to +0.17) **TanStack** |
| Main thread: all tasks (lower is better) | 5225 ms (±281) | 4079 ms (±12.5) | 5110 ms (±65.9) | 4482 ms (±126) | 0.86 × (0.82–0.94) **Infinite** | 1.10 × (1.08–1.16) **AG Grid** | 0.88 × (0.86–0.92) **Infinite** |

## updates-high-sorted - 1,000,000 rows

Live updates, high frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 5819 ms (±150) | 8579 ms (±2212) | 6903 ms (±81.3) | 987 ms (±148) | 0.17 × (0.13–0.20) **Infinite** | 0.12 × (0.09–0.23) **Infinite** | 0.14 × (0.11–0.17) **Infinite** |
| Update delay, p95 (lower is better) | 3323 ms (±94.9) | 3774 ms (±57.8) | 5470 ms (±81.0) | 744 ms (±32.0) | 0.22 × (0.21–0.24) **Infinite** | 0.20 × (0.19–0.21) **Infinite** | 0.14 × (0.13–0.15) **Infinite** |
| Frames committed per second (higher is better) | 0.41 fps (±0.01) | 0.24 fps (±0.00) | 0.18 fps (±0.04) | 2.03 fps (±0.20) | 4.98 × (4.64–5.92) **Infinite** | 8.61 × (8.02–10.2) **Infinite** | 11.1 × (7.33–13.1) **Infinite** |
| Gap between frames, p95 (lower is better) | 3503 ms (±78.2) | 8099 ms (±79.3) | 5668 ms (±87.1) | 852 ms (±32.5) | 0.24 × (0.23–0.26) **Infinite** | 0.11 × (0.10–0.11) **Infinite** | 0.15 × (0.15–0.16) **Infinite** |
| Longest gap between frames (lower is better) | 3543 ms (±92.2) | 8523 ms (±82.2) | 5698 ms (±86.3) | 873 ms (±36.0) | 0.25 × (0.23–0.26) **Infinite** | 0.10 × (0.10–0.11) **Infinite** | 0.15 × (0.15–0.16) **Infinite** |
| Long tasks: total blocking time (lower is better) | 9512 ms (±149) | 12348 ms (±2177) | 10764 ms (±75.2) | 4518 ms (±127) | 0.47 × (0.46–0.50) **Infinite** | 0.37 × (0.35–0.54) **Infinite** | 0.42 × (0.41–0.44) **Infinite** |
| Main thread: layout (lower is better) | 3.90 ms (±0.13) | 3.37 ms (±0.88) | 4.85 ms (±0.19) | 15.9 ms (±1.29) | 4.07 × (3.76–4.68) **MUI X** | 4.71 × (3.61–7.05) **AG Grid** | 3.28 × (3.09–3.76) **TanStack** |
| Main thread: style recalc (lower is better) | 7.07 ms (±0.84) | 8.71 ms (±1.37) | 3.75 ms (±2.12) | 0.18 ms (±0.02) | 0.03 × (0.02–0.03) **Infinite** | 0.02 × (0.02–0.03) **Infinite** | 0.05 × (0.02–0.06) **Infinite** |
| Main thread: all tasks (lower is better) | 9800 ms (±150) | 12560 ms (±2212) | 10886 ms (±81.3) | 4976 ms (±147) | 0.51 × (0.49–0.53) **Infinite** | 0.40 × (0.38–0.59) **Infinite** | 0.46 × (0.44–0.47) **Infinite** |

## updates-high-filtered - 1,000,000 rows

Live updates, high frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 891 ms (±54.4) | 493 ms (±122) | 3186 ms (±87.0) | 470 ms (±83.3) | 0.53 × (0.43–0.69) **Infinite** | 0.95 × (0.72–1.39) ≈ | 0.15 × (0.12–0.19) **Infinite** |
| Update delay, p95 (lower is better) | 785 ms (±9.80) | 312 ms (±4.03) | 2184 ms (±54.5) | 379 ms (±17.9) | 0.48 × (0.46–0.53) **Infinite** | 1.21 × (1.17–1.32) **AG Grid** | 0.17 × (0.17–0.19) **Infinite** |
| Frames committed per second (higher is better) | 1.85 fps (±0.07) | 3.03 fps (±0.06) | 0.56 fps (±0.07) | 4.57 fps (±0.47) | 2.47 × (2.10–2.81) **Infinite** | 1.51 × (1.29–1.72) **Infinite** | 8.19 × (6.49–9.31) **Infinite** |
| Gap between frames, p95 (lower is better) | 867 ms (±7.44) | 498 ms (±22.3) | 2298 ms (±52.1) | 476 ms (±18.5) | 0.55 × (0.51–0.57) **Infinite** | 0.95 × (0.88–0.99) **Infinite** | 0.21 × (0.19–0.21) **Infinite** |
| Longest gap between frames (lower is better) | 875 ms (±7.92) | 805 ms (±14.5) | 2390 ms (±55.8) | 502 ms (±22.0) | 0.57 × (0.56–0.63) **Infinite** | 0.62 × (0.60–0.68) **Infinite** | 0.21 × (0.20–0.23) **Infinite** |
| Long tasks: total blocking time (lower is better) | 4471 ms (±51.6) | 3744 ms (±94.9) | 6944 ms (±84.9) | 3716 ms (±84.9) | 0.83 × (0.81–0.87) **Infinite** | 0.99 × (0.96–1.04) ≈ | 0.54 × (0.52–0.56) **Infinite** |
| Main thread: layout (lower is better) | 4.33 ms (±0.23) | 10.1 ms (±0.42) | 4.24 ms (±0.52) | 10.2 ms (±0.44) | 2.37 × (2.03–2.41) **MUI X** | 1.01 × (0.92–1.07) ≈ | 2.42 × (2.01–2.79) **TanStack** |
| Main thread: style recalc (lower is better) | 4.07 ms (±6.37) | 2.84 ms (±0.09) | 1.61 ms (±0.29) | 0.68 ms (±0.06) | 0.17 × (0.04–0.18) **Infinite** | 0.24 × (0.21–0.26) **Infinite** | 0.42 × (0.36–0.59) **Infinite** |
| Main thread: all tasks (lower is better) | 4872 ms (±54.4) | 4474 ms (±118) | 7168 ms (±91.7) | 4454 ms (±82.1) | 0.91 × (0.89–0.94) **Infinite** | 1.00 × (0.96–1.03) ≈ | 0.62 × (0.61–0.64) **Infinite** |

## updates-high-grouped - 1,000,000 rows

Live updates, high frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 2184 ms (±72.0) | 1858 ms (±556) | 0.85 × (0.52–1.13) ≈ |
| Update delay, p95 (lower is better) | 2136 ms (±44.7) | 1306 ms (±124) | 0.61 × (0.53–0.66) **Infinite** |
| Frames committed per second (higher is better) | 0.49 fps (±0.01) | 1.29 fps (±0.19) | 2.65 × (2.23–3.19) **Infinite** |
| Gap between frames, p95 (lower is better) | 2313 ms (±42.5) | 1515 ms (±135) | 0.65 × (0.54–0.70) **Infinite** |
| Longest gap between frames (lower is better) | 2357 ms (±45.4) | 1585 ms (±140) | 0.67 × (0.56–0.73) **Infinite** |
| Long tasks: total blocking time (lower is better) | 6004 ms (±71.6) | 5546 ms (±524) | 0.92 × (0.81–1.02) ≈ |
| Main thread: layout (lower is better) | 1.44 ms (±0.08) | 1.44 ms (±0.21) | 1.00 × (0.72–1.12) ≈ |
| Main thread: style recalc (lower is better) | 0.00 ms (±0.00) | 0.17 ms (±0.02) | +0.17 (+0.15 to +0.20) **TanStack** |
| Main thread: all tasks (lower is better) | 6166 ms (±72.0) | 6224 ms (±601) | 1.01 × (0.83–1.05) ≈ |
