# MUI X Data Grid vs AG Grid vs TanStack Table vs Infinite Table — benchmark report

- Run: `ci` · 2026-12-22T00:50:13.141Z
- MUI X Data Grid 9.20.0 · AG Grid 37.0.0 · TanStack Table 9.3.4 · Infinite Table 12.2.0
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
| Time to first rows painted (lower is better) | 663 ms (±14.9) | 602 ms (±8.20) | 408 ms (±15.2) | 457 ms (±12.5) | 0.69 × (0.66–0.71) **Infinite** | 0.76 × (0.73–0.79) **Infinite** | 1.12 × (1.04–1.16) **TanStack** |
| Time until settled (lower is better) | 663 ms (±14.9) | 704 ms (±8.26) | 408 ms (±15.2) | 457 ms (±12.5) | 0.69 × (0.66–0.71) **Infinite** | 0.65 × (0.63–0.67) **Infinite** | 1.12 × (1.04–1.16) **TanStack** |
| Main thread: scripting (lower is better) | 651 ms (±15.2) | 580 ms (±7.65) | 389 ms (±15.4) | 432 ms (±11.7) | 0.66 × (0.63–0.69) **Infinite** | 0.75 × (0.72–0.77) **Infinite** | 1.11 × (1.03–1.15) **TanStack** |
| Main thread: layout (lower is better) | 4.41 ms (±0.19) | 6.08 ms (±0.58) | 8.14 ms (±2.45) | 4.60 ms (±0.09) | 1.04 × (0.96–1.08) ≈ | 0.76 × (0.71–0.93) **Infinite** | 0.56 × (0.38–0.82) **Infinite** |
| Main thread: style recalc (lower is better) | 4.27 ms (±0.08) | 9.94 ms (±0.36) | 2.67 ms (±0.87) | 8.89 ms (±1.09) | 2.08 × (2.04–2.65) **MUI X** | 0.89 × (0.85–1.14) ≈ | 3.33 × (2.09–4.24) **TanStack** |
| Main thread: all tasks (lower is better) | 666 ms (±14.8) | 611 ms (±9.78) | 471 ms (±12.1) | 484 ms (±14.5) | 0.73 × (0.69–0.75) **Infinite** | 0.79 × (0.75–0.81) **Infinite** | 1.03 × (0.96–1.06) ≈ |
| Memory retained by grid: total (lower is better) | 145 MB (±0.00) | 202 MB (±0.00) | 169 MB (±0.00) | 90.7 MB (±0.00) | 0.62 × (0.62–0.62) **Infinite** | 0.45 × (0.45–0.45) **Infinite** | 0.54 × (0.54–0.54) **Infinite** |
| JS heap retained by grid (lower is better) | 145 MB (±0.00) | 202 MB (±0.00) | 153 MB (±0.00) | 90.7 MB (±0.00) | 0.62 × (0.62–0.62) **Infinite** | 0.45 × (0.45–0.45) **Infinite** | 0.59 × (0.59–0.59) **Infinite** |
| ArrayBuffers retained by grid (lower is better) | 0.03 MB (±0.00) | 0.06 MB (±0.00) | 15.3 MB (±0.00) | 0.00 MB (±0.00) | 0.16 × (0.16–0.16) **Infinite** | 0.07 × (0.07–0.07) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| WebAssembly memory (lower is better) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| DOM elements in grid (lower is better) | 530 (±0.00) | 634 (±0.00) | 352 (±0.00) | 609 (±0.00) | 1.15 × (1.15–1.15) **MUI X** | 0.96 × (0.96–0.96) **Infinite** | 1.73 × (1.73–1.73) **TanStack** |

## sort-string - 1,000,000 rows

Click the "code" column header (string column, unique-ish values) three times - the first click sorts ascending (cold), the second one descending, and the third one removes the sort. Measured from pointerdown to the end of the first frame committed with all visible rows sorted - or, for the third click, back in the order of the data (and each row consistent: its cells belong to the same data row).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 3638 ms (±246) | 3073 ms (±320) | 3010 ms (±226) | 1460 ms (±68.3) | 0.40 × (0.36–0.43) **Infinite** | 0.48 × (0.40–0.51) **Infinite** | 0.49 × (0.43–0.52) **Infinite** |
| Ascending: click to settled (lower is better) | 3638 ms (±246) | 3073 ms (±320) | 3010 ms (±226) | 1477 ms (±69.9) | 0.41 × (0.36–0.44) **Infinite** | 0.48 × (0.41–0.52) **Infinite** | 0.49 × (0.44–0.53) **Infinite** |
| Descending: click to sorted rows painted (lower is better) | 3704 ms (±272) | 3157 ms (±293) | 2961 ms (±240) | 631 ms (±63.4) | 0.17 × (0.14–0.19) **Infinite** | 0.20 × (0.16–0.22) **Infinite** | 0.21 × (0.17–0.23) **Infinite** |
| Descending: click to settled (lower is better) | 3704 ms (±272) | 3157 ms (±293) | 2961 ms (±240) | 631 ms (±63.4) | 0.17 × (0.14–0.19) **Infinite** | 0.20 × (0.16–0.22) **Infinite** | 0.21 × (0.17–0.23) **Infinite** |
| Unsort: click to unsorted rows painted (lower is better) | 372 ms (±30.1) | 180 ms (±13.3) | 12.6 ms (±0.39) | 378 ms (±45.5) | 1.02 × (0.80–1.14) ≈ | 2.10 × (1.66–2.35) **AG Grid** | 29.9 × (23.7–33.6) **TanStack** |
| Unsort: click to settled (lower is better) | 372 ms (±30.1) | 180 ms (±13.3) | 12.6 ms (±0.39) | 678 ms (±54.2) | 1.82 × (1.56–2.00) **MUI X** | 3.76 × (3.30–4.22) **AG Grid** | 53.6 × (47.1–58.9) **TanStack** |
| Ascending: main thread scripting (lower is better) | 3628 ms (±246) | 3057 ms (±320) | 3002 ms (±226) | 1446 ms (±70.6) | 0.40 × (0.35–0.43) **Infinite** | 0.47 × (0.40–0.51) **Infinite** | 0.48 × (0.43–0.52) **Infinite** |
| Descending: main thread scripting (lower is better) | 3696 ms (±271) | 3145 ms (±293) | 2954 ms (±240) | 618 ms (±64.4) | 0.17 × (0.14–0.18) **Infinite** | 0.20 × (0.15–0.22) **Infinite** | 0.21 × (0.17–0.23) **Infinite** |
| Unsort: main thread scripting (lower is better) | 361 ms (±25.7) | 169 ms (±12.0) | 4.51 ms (±0.27) | 365 ms (±45.7) | 1.01 × (0.79–1.14) ≈ | 2.17 × (1.69–2.44) **AG Grid** | 81.0 × (63.2–91.1) **TanStack** |

## sort-number - 1,000,000 rows

Click the "salary" column header (number column, unique-ish values) three times - the first click sorts ascending (cold), the second one descending, and the third one removes the sort. Measured from pointerdown to the end of the first frame committed with all visible rows sorted - or, for the third click, back in the order of the data (and each row consistent: its cells belong to the same data row).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 1910 ms (±18.1) | 3051 ms (±106) | 2430 ms (±89.1) | 537 ms (±15.1) | 0.28 × (0.27–0.29) **Infinite** | 0.18 × (0.17–0.19) **Infinite** | 0.22 × (0.20–0.23) **Infinite** |
| Ascending: click to settled (lower is better) | 1910 ms (±18.1) | 3051 ms (±106) | 2430 ms (±89.1) | 545 ms (±14.8) | 0.29 × (0.28–0.30) **Infinite** | 0.18 × (0.17–0.19) **Infinite** | 0.22 × (0.21–0.23) **Infinite** |
| Descending: click to sorted rows painted (lower is better) | 2590 ms (±137) | 3041 ms (±81.3) | 2401 ms (±142) | 534 ms (±10.1) | 0.21 × (0.19–0.21) **Infinite** | 0.18 × (0.17–0.18) **Infinite** | 0.22 × (0.20–0.23) **Infinite** |
| Descending: click to settled (lower is better) | 2590 ms (±137) | 3041 ms (±81.3) | 2401 ms (±142) | 534 ms (±10.1) | 0.21 × (0.19–0.21) **Infinite** | 0.18 × (0.17–0.18) **Infinite** | 0.22 × (0.20–0.23) **Infinite** |
| Unsort: click to unsorted rows painted (lower is better) | 366 ms (±32.0) | 168 ms (±1.33) | 12.7 ms (±0.79) | 328 ms (±21.3) | 0.90 × (0.75–0.99) **Infinite** | 1.96 × (1.83–2.15) **AG Grid** | 25.8 × (24.7–29.7) **TanStack** |
| Unsort: click to settled (lower is better) | 366 ms (±32.0) | 168 ms (±1.33) | 12.7 ms (±0.79) | 629 ms (±15.1) | 1.72 × (1.44–1.81) **MUI X** | 3.75 × (3.69–3.95) **AG Grid** | 49.4 × (48.6–56.8) **TanStack** |
| Ascending: main thread scripting (lower is better) | 1899 ms (±17.9) | 3034 ms (±106) | 2422 ms (±89.1) | 521 ms (±14.6) | 0.27 × (0.26–0.28) **Infinite** | 0.17 × (0.16–0.18) **Infinite** | 0.22 × (0.20–0.22) **Infinite** |
| Descending: main thread scripting (lower is better) | 2581 ms (±137) | 3029 ms (±80.2) | 2394 ms (±141) | 521 ms (±10.6) | 0.20 × (0.18–0.21) **Infinite** | 0.17 × (0.16–0.18) **Infinite** | 0.22 × (0.20–0.23) **Infinite** |
| Unsort: main thread scripting (lower is better) | 353 ms (±25.3) | 157 ms (±1.24) | 4.53 ms (±0.06) | 314 ms (±23.7) | 0.89 × (0.77–0.98) **Infinite** | 2.00 × (1.86–2.21) **AG Grid** | 69.4 × (64.6–76.8) **TanStack** |

## scroll-jump - 1,000,000 rows

Programmatic jumps to 10 far-away scroll positions (like dragging the scrollbar thumb). Measured from setting scrollTop to the end of the first frame committed with the first and last visible rows showing the right content, at the right position.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Jump to rows painted (median of jumps) (lower is better) | 20.6 ms (±0.27) | 29.5 ms (±0.59) | 11.1 ms (±0.19) | 30.8 ms (±0.70) | 1.49 × (1.46–1.57) **MUI X** | 1.04 × (1.00–1.08) ≈ | 2.76 × (2.70–2.92) **TanStack** |
| Jump to rows painted (worst jump) (lower is better) | 40.3 ms (±3.66) | 65.9 ms (±0.29) | 29.0 ms (±2.29) | 46.6 ms (±1.95) | 1.16 × (0.96–1.18) ≈ | 0.71 × (0.65–0.72) **Infinite** | 1.61 × (1.42–1.74) **TanStack** |
| Jump to settled (median of jumps) (lower is better) | 20.6 ms (±0.27) | 29.5 ms (±0.59) | 11.1 ms (±0.19) | 30.8 ms (±0.70) | 1.49 × (1.46–1.57) **MUI X** | 1.04 × (1.00–1.08) ≈ | 2.76 × (2.70–2.92) **TanStack** |
| Main thread scripting (all jumps) (lower is better) | 142 ms (±3.32) | 221 ms (±9.01) | 72.8 ms (±1.08) | 189 ms (±3.96) | 1.34 × (1.28–1.38) **MUI X** | 0.86 × (0.79–0.88) **Infinite** | 2.60 × (2.54–2.69) **TanStack** |

## scroll-vertical - 1,000,000 rows

Wheel-scroll down 24000px at 8000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 50.3 % (±0.06) | 50.1 % (±1.96) | 63.5 % (±25.4) | 61.5 % (±0.55) | 1.22 × (1.20–1.23) **Infinite** | 1.23 × (1.13–1.23) **Infinite** | 0.97 × (0.61–1.23) ≈ |
| Frames presented without main-thread update (lower is better) | 49.4 % (±0.06) | 49.4 % (±1.94) | 36.5 % (±25.2) | 38.5 % (±0.55) | 0.78 × (0.77–0.80) **Infinite** | 0.78 × (0.77–0.85) **Infinite** | +2.02 (-11.1 to +38.8) ≈ |
| Frames dropped (lower is better) | 0.28 % (±0.12) | 0.28 % (±0.12) | 0.00 % (±0.25) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (-0.55 to 0.00) ≈ |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.15) | 60.0 fps (±0.15) | 60.0 fps (±0.29) | 57.4 fps (±0.58) | 0.96 × (0.95–0.97) **MUI X** | 0.96 × (0.95–0.97) **AG Grid** | 0.96 × (0.95–0.97) **TanStack** |
| p95 rAF frame interval (lower is better) | 16.8 ms (±0.04) | 16.7 ms (±0.05) | 16.7 ms (±0.04) | 16.8 ms (±0.05) | 1.00 × (0.99–1.01) ≈ | 1.01 × (0.99–1.01) ≈ | 1.01 × (1.00–1.01) ≈ |
| Worst rAF frame interval (lower is better) | 16.8 ms (±7.38) | 16.8 ms (±7.38) | 16.8 ms (±14.8) | 100 ms (±27.4) | 5.95 × (2.98–6.95) **MUI X** | 5.95 × (2.98–6.95) **AG Grid** | 5.95 × (2.00–6.95) **TanStack** |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.24) | 0.00 % (±0.24) | 0.00 % (±0.24) | 1.69 % (±0.24) | +1.69 (+1.15 to +2.22) **MUI X** | +1.69 (+1.15 to +2.22) **AG Grid** | +1.69 (+1.15 to +2.22) **TanStack** |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Main thread: scripting (lower is better) | 465 ms (±23.5) | 672 ms (±16.5) | 284 ms (±22.9) | 652 ms (±15.6) | 1.40 × (1.34–1.54) **MUI X** | 0.97 × (0.93–1.02) ≈ | 2.29 × (2.18–2.66) **TanStack** |
| Main thread: layout (lower is better) | 52.7 ms (±1.94) | 84.9 ms (±1.25) | 65.6 ms (±3.81) | 81.8 ms (±5.26) | 1.55 × (1.47–1.72) **MUI X** | 0.96 × (0.91–1.07) ≈ | 1.25 × (1.11–1.38) **TanStack** |
| Main thread: style recalc (lower is better) | 76.1 ms (±2.25) | 337 ms (±3.91) | 33.9 ms (±1.72) | 211 ms (±7.57) | 2.77 × (2.66–2.97) **MUI X** | 0.63 × (0.60–0.66) **Infinite** | 6.23 × (5.95–6.84) **TanStack** |
| Main thread: all tasks (lower is better) | 1209 ms (±43.3) | 1519 ms (±26.0) | 769 ms (±28.9) | 1421 ms (±46.1) | 1.18 × (1.14–1.28) **MUI X** | 0.94 × (0.91–0.99) **Infinite** | 1.85 × (1.79–1.99) **TanStack** |

## scroll-horizontal - 1,000,000 rows

Wheel-scroll right/left over all columns, 4 sweeps at 4000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 80.1 % (±5.68) | 100 % (±0.00) | 80.3 % (±8.82) | 89.0 % (±5.10) | 1.11 × (1.08–1.32) **Infinite** | 0.89 × (0.86–0.97) **AG Grid** | 1.11 × (0.89–1.20) ≈ |
| Frames presented without main-thread update (lower is better) | 19.1 % (±5.45) | 0.00 % (±0.00) | 19.0 % (±8.50) | 11.0 % (±4.82) | 0.58 × (0.15–0.67) **Infinite** | +11.0 (+3.42 to +12.9) **AG Grid** | -7.98 (-15.6 to +11.0) ≈ |
| Frames dropped (lower is better) | 0.71 % (±0.30) | 0.00 % (±0.00) | 0.70 % (±0.31) | 0.00 % (±0.56) | 0.00 × (0.00–1.76) ≈ | 0.00 (0.00 to +1.25) ≈ | -0.70 (-0.70 to +0.55) ≈ |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ |
| p95 rAF frame interval (lower is better) | 16.7 ms (±0.04) | 16.8 ms (±0.05) | 16.7 ms (±0.05) | 16.7 ms (±0.05) | 1.00 × (0.99–1.01) ≈ | 0.99 × (0.99–1.01) ≈ | 1.00 × (0.99–1.01) ≈ |
| Worst rAF frame interval (lower is better) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Main thread: scripting (lower is better) | 279 ms (±11.3) | 202 ms (±9.76) | 129 ms (±10.4) | 150 ms (±4.27) | 0.54 × (0.50–0.56) **Infinite** | 0.74 × (0.67–0.76) **Infinite** | 1.16 × (1.09–1.37) **TanStack** |
| Main thread: layout (lower is better) | 35.9 ms (±1.92) | 49.1 ms (±2.51) | 37.2 ms (±2.88) | 10.6 ms (±0.92) | 0.29 × (0.25–0.32) **Infinite** | 0.22 × (0.18–0.23) **Infinite** | 0.28 × (0.25–0.33) **Infinite** |
| Main thread: style recalc (lower is better) | 20.3 ms (±0.95) | 34.2 ms (±1.03) | 11.3 ms (±0.99) | 40.7 ms (±1.11) | 2.00 × (1.88–2.15) **MUI X** | 1.19 × (1.11–1.22) **AG Grid** | 3.62 × (3.26–4.20) **TanStack** |
| Main thread: all tasks (lower is better) | 633 ms (±21.1) | 619 ms (±22.9) | 343 ms (±22.3) | 451 ms (±11.7) | 0.71 × (0.68–0.75) **Infinite** | 0.73 × (0.67–0.75) **Infinite** | 1.32 × (1.24–1.49) **TanStack** |

## correctness-vertical - 1,000,000 rows

Same kind of vertical wheel gesture, faster (20000px/s). After every painted frame, samples points across the body and checks the cell there is the one that should be there for the current scroll position: "blank" = no cell, "wrong" = a cell for another row/column (stale content, or position lagging behind the scroll). This is the main thread's view of the frame; it reads layout, so it is never combined with the timing passes.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Blank samples (lower is better) | 0.00 % (±0.00) | 1.74 % (±0.57) | 2.03 % (±0.40) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Wrong/stale samples (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 61.6 % (±6.24) | +61.6 (+51.1 to +66.1) **MUI X** | +61.6 (+51.1 to +66.1) **AG Grid** | +61.6 (+51.1 to +66.1) **TanStack** |
| Frames with any blank/wrong sample (lower is better) | 0.00 % (±0.00) | 8.70 % (±2.87) | 10.1 % (±2.00) | 87.3 % (±0.89) | +87.3 (+86.0 to +88.1) **MUI X** | 10.0 × (7.42–15.5) **AG Grid** | 8.62 × (6.90–11.5) **TanStack** |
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
| Captured frames with blank rows (lower is better) | 0.00 % (±0.00) | 28.0 % (±1.62) | 4.23 % (±2.46) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Blank body area (avg over frames) (lower is better) | 0.00 % (±0.00) | 11.2 % (±0.93) | 0.33 % (±0.40) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Worst frame: blank rows (lower is better) | 0.00 rows (±0.00) | 18.0 rows (±0.00) | 2.00 rows (±2.61) | 0.00 rows (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Captured frames (higher is better) | 66.0 (±0.55) | 53.0 (±1.87) | 69.0 (±2.97) | 71.0 (±1.14) | 1.08 × (1.06–1.11) **Infinite** | 1.34 × (1.31–1.44) **Infinite** | 1.03 × (0.97–1.09) ≈ |

## updates-low - 1,000,000 rows

Live updates, low frequency. The grid shows the rows in the order of the data. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 508 ms (±12.4) | 105 ms (±1.42) | 352 ms (±5.94) | 378 ms (±21.2) | 0.74 × (0.70–0.82) **Infinite** | 3.61 × (3.43–3.96) **AG Grid** | 1.08 × (1.02–1.18) **TanStack** |
| Update to rows painted (worst update) (lower is better) | 640 ms (±11.8) | 116 ms (±1.83) | 449 ms (±21.8) | 498 ms (±23.5) | 0.78 × (0.74–0.83) **Infinite** | 4.29 × (4.07–4.59) **AG Grid** | 1.11 × (1.01–1.19) **TanStack** |
| Update to settled (median of updates) (lower is better) | 508 ms (±12.4) | 105 ms (±1.42) | 352 ms (±5.94) | 378 ms (±21.2) | 0.74 × (0.70–0.82) **Infinite** | 3.61 × (3.43–3.96) **AG Grid** | 1.08 × (1.02–1.18) **TanStack** |
| Main thread: layout (all updates) (lower is better) | 3.09 ms (±0.22) | 2.86 ms (±0.08) | 4.09 ms (±0.42) | 2.77 ms (±0.24) | 0.90 × (0.73–1.00) **Infinite** | 0.97 × (0.81–1.01) ≈ | 0.68 × (0.53–0.79) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 2.07 ms (±0.10) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.21 ms (±0.01) | 0.10 × (0.10–0.11) **Infinite** | +0.21 (+0.20 to +0.23) **AG Grid** | +0.21 (+0.20 to +0.23) **TanStack** |
| Main thread: all tasks (all updates) (lower is better) | 2738 ms (±36.8) | 667 ms (±8.46) | 1933 ms (±15.7) | 2109 ms (±68.2) | 0.77 × (0.74–0.80) **Infinite** | 3.16 × (3.00–3.28) **AG Grid** | 1.09 × (1.05–1.13) **TanStack** |

## updates-low-sorted - 1,000,000 rows

Live updates, low frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 2037 ms (±13.4) | 3748 ms (±65.5) | 2847 ms (±78.7) | 504 ms (±1.90) | 0.25 × (0.25–0.25) **Infinite** | 0.13 × (0.13–0.14) **Infinite** | 0.18 × (0.17–0.18) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 2416 ms (±28.5) | 3839 ms (±41.9) | 2980 ms (±93.8) | 650 ms (±9.53) | 0.27 × (0.26–0.27) **Infinite** | 0.17 × (0.17–0.17) **Infinite** | 0.22 × (0.21–0.23) **Infinite** |
| Update to settled (median of updates) (lower is better) | 2037 ms (±13.4) | 3748 ms (±65.5) | 2847 ms (±78.7) | 504 ms (±1.90) | 0.25 × (0.25–0.25) **Infinite** | 0.13 × (0.13–0.14) **Infinite** | 0.18 × (0.17–0.18) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 5.12 ms (±0.16) | 4.18 ms (±2.46) | 7.07 ms (±0.29) | 9.61 ms (±0.97) | 1.88 × (1.55–2.07) **MUI X** | 2.30 × (0.99–2.53) ≈ | 1.36 × (1.12–1.49) **TanStack** |
| Main thread: style recalc (all updates) (lower is better) | 11.4 ms (±0.81) | 12.0 ms (±3.31) | 5.01 ms (±0.45) | 0.21 ms (±0.02) | 0.02 × (0.01–0.02) **Infinite** | 0.02 × (0.01–0.02) **Infinite** | 0.04 × (0.03–0.05) **Infinite** |
| Main thread: all tasks (all updates) (lower is better) | 10812 ms (±77.5) | 19043 ms (±280) | 14314 ms (±386) | 2671 ms (±17.1) | 0.25 × (0.24–0.25) **Infinite** | 0.14 × (0.14–0.14) **Infinite** | 0.19 × (0.18–0.19) **Infinite** |

## updates-low-filtered - 1,000,000 rows

Live updates, low frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 682 ms (±9.07) | 237 ms (±4.83) | 940 ms (±37.1) | 295 ms (±14.1) | 0.43 × (0.41–0.46) **Infinite** | 1.24 × (1.17–1.31) **AG Grid** | 0.31 × (0.30–0.34) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 806 ms (±10.6) | 268 ms (±7.10) | 1625 ms (±48.8) | 378 ms (±22.4) | 0.47 × (0.45–0.52) **Infinite** | 1.41 × (1.35–1.57) **AG Grid** | 0.23 × (0.22–0.26) **Infinite** |
| Update to settled (median of updates) (lower is better) | 682 ms (±9.07) | 237 ms (±4.83) | 940 ms (±37.1) | 297 ms (±14.3) | 0.44 × (0.41–0.46) **Infinite** | 1.25 × (1.17–1.32) **AG Grid** | 0.32 × (0.30–0.34) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 4.06 ms (±0.05) | 4.65 ms (±0.27) | 4.05 ms (±0.19) | 3.97 ms (±2.21) | 0.98 × (0.95–2.21) ≈ | 0.85 × (0.81–1.93) ≈ | 0.98 × (0.93–2.21) ≈ |
| Main thread: style recalc (all updates) (lower is better) | 3.23 ms (±0.10) | 1.85 ms (±0.11) | 1.26 ms (±0.10) | 0.43 ms (±0.04) | 0.13 × (0.12–0.15) **Infinite** | 0.23 × (0.21–0.27) **Infinite** | 0.34 × (0.30–0.39) **Infinite** |
| Main thread: all tasks (all updates) (lower is better) | 3529 ms (±49.2) | 1289 ms (±32.5) | 5655 ms (±174) | 1635 ms (±75.2) | 0.46 × (0.43–0.48) **Infinite** | 1.27 × (1.17–1.33) **AG Grid** | 0.29 × (0.27–0.31) **Infinite** |

## updates-low-grouped - 1,000,000 rows

Live updates, low frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 1055 ms (±15.0) | 842 ms (±15.5) | 0.80 × (0.78–0.83) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 1189 ms (±57.6) | 1029 ms (±18.9) | 0.87 × (0.78–0.89) **Infinite** |
| Update to settled (median of updates) (lower is better) | 1055 ms (±15.0) | 842 ms (±15.5) | 0.80 × (0.78–0.83) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 2.10 ms (±2.20) | 1.67 ms (±0.10) | 0.79 × (0.24–0.87) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 0.00 ms (±0.00) | 0.33 ms (±0.01) | +0.33 (+0.32 to +0.35) **TanStack** |
| Main thread: all tasks (all updates) (lower is better) | 5465 ms (±68.0) | 4403 ms (±247) | 0.81 × (0.79–0.89) **Infinite** |

## updates-high - 1,000,000 rows

Live updates, high frequency. The grid shows the rows in the order of the data. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 1265 ms (±267) | 165 ms (±42.9) | 583 ms (±59.7) | 567 ms (±71.5) | 0.45 × (0.34–0.73) **Infinite** | 3.44 × (2.63–5.80) **AG Grid** | 0.97 × (0.74–1.13) ≈ |
| Update delay, p95 (lower is better) | 340 ms (±6.33) | 93.9 ms (±1.44) | 468 ms (±23.7) | 360 ms (±7.80) | 1.06 × (1.01–1.10) **MUI X** | 3.83 × (3.66–3.91) **AG Grid** | 0.77 × (0.74–0.86) **Infinite** |
| Frames committed per second (higher is better) | 3.62 fps (±0.09) | 10.1 fps (±0.14) | 2.63 fps (±0.03) | 4.79 fps (±0.19) | 1.32 × (1.24–1.38) **Infinite** | 0.48 × (0.45–0.50) **AG Grid** | 1.82 × (1.72–1.91) **Infinite** |
| Gap between frames, p95 (lower is better) | 491 ms (±30.0) | 119 ms (±1.43) | 550 ms (±14.0) | 457 ms (±12.3) | 0.93 × (0.86–1.03) ≈ | 3.85 × (3.67–3.96) **AG Grid** | 0.83 × (0.79–0.87) **Infinite** |
| Longest gap between frames (lower is better) | 761 ms (±124) | 204 ms (±1.83) | 645 ms (±31.3) | 474 ms (±13.1) | 0.62 × (0.58–0.95) **Infinite** | 2.32 × (2.19–2.37) **AG Grid** | 0.73 × (0.68–0.78) **Infinite** |
| Long tasks: total blocking time (lower is better) | 4175 ms (±219) | 1997 ms (±29.9) | 3928 ms (±53.3) | 3829 ms (±50.2) | 0.92 × (0.89–1.01) ≈ | 1.92 × (1.87–1.97) **AG Grid** | 0.97 × (0.95–0.99) **Infinite** |
| Main thread: layout (lower is better) | 5.47 ms (±0.24) | 23.4 ms (±0.57) | 8.56 ms (±0.21) | 5.60 ms (±0.22) | 1.02 × (1.00–1.13) **MUI X** | 0.24 × (0.23–0.26) **Infinite** | 0.65 × (0.62–0.71) **Infinite** |
| Main thread: style recalc (lower is better) | 3.25 ms (±0.13) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.20 ms (±0.01) | 0.06 × (0.06–0.07) **Infinite** | +0.20 (+0.20 to +0.22) **AG Grid** | +0.20 (+0.20 to +0.22) **TanStack** |
| Main thread: all tasks (lower is better) | 5257 ms (±190) | 4141 ms (±42.6) | 4564 ms (±54.9) | 4555 ms (±73.6) | 0.87 × (0.84–0.92) **Infinite** | 1.10 × (1.07–1.12) **AG Grid** | 1.00 × (0.97–1.01) ≈ |

## updates-high-sorted - 1,000,000 rows

Live updates, high frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 2474 ms (±981) | 7714 ms (±323) | 4437 ms (±432) | 849 ms (±106) | 0.34 × (0.18–0.38) **Infinite** | 0.11 × (0.08–0.11) **Infinite** | 0.19 × (0.14–0.20) **Infinite** |
| Update delay, p95 (lower is better) | 1841 ms (±57.5) | 3880 ms (±96.0) | 2711 ms (±131) | 587 ms (±26.7) | 0.32 × (0.31–0.35) **Infinite** | 0.15 × (0.15–0.16) **Infinite** | 0.22 × (0.20–0.23) **Infinite** |
| Frames committed per second (higher is better) | 0.95 fps (±0.06) | 0.26 fps (±0.01) | 0.36 fps (±0.06) | 2.68 fps (±0.31) | 2.82 × (2.63–3.47) **Infinite** | 10.5 × (9.86–12.9) **Infinite** | 7.53 × (5.52–9.27) **Infinite** |
| Gap between frames, p95 (lower is better) | 2040 ms (±62.5) | 7332 ms (±194) | 2918 ms (±127) | 689 ms (±31.3) | 0.34 × (0.32–0.37) **Infinite** | 0.09 × (0.09–0.10) **Infinite** | 0.24 × (0.22–0.26) **Infinite** |
| Longest gap between frames (lower is better) | 2064 ms (±59.0) | 7708 ms (±203) | 2936 ms (±126) | 750 ms (±37.7) | 0.36 × (0.35–0.39) **Infinite** | 0.10 × (0.09–0.11) **Infinite** | 0.26 × (0.24–0.28) **Infinite** |
| Long tasks: total blocking time (lower is better) | 6102 ms (±922) | 11503 ms (±321) | 8248 ms (±433) | 4302 ms (±83.0) | 0.71 × (0.55–0.73) **Infinite** | 0.37 × (0.35–0.38) **Infinite** | 0.52 × (0.48–0.54) **Infinite** |
| Main thread: layout (lower is better) | 3.82 ms (±0.56) | 2.64 ms (±0.14) | 5.37 ms (±0.29) | 13.8 ms (±0.31) | 3.62 × (2.75–3.71) **MUI X** | 5.23 × (4.96–5.75) **AG Grid** | 2.57 × (2.48–2.90) **TanStack** |
| Main thread: style recalc (lower is better) | 8.00 ms (±0.76) | 7.58 ms (±0.72) | 3.32 ms (±0.22) | 0.21 ms (±0.04) | 0.03 × (0.02–0.03) **Infinite** | 0.03 × (0.02–0.04) **Infinite** | 0.06 × (0.04–0.08) **Infinite** |
| Main thread: all tasks (lower is better) | 6498 ms (±981) | 11695 ms (±323) | 8418 ms (±432) | 4830 ms (±102) | 0.74 × (0.57–0.77) **Infinite** | 0.41 × (0.39–0.42) **Infinite** | 0.57 × (0.52–0.59) **Infinite** |

## updates-high-filtered - 1,000,000 rows

Live updates, high frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 843 ms (±44.6) | 376 ms (±48.0) | 1391 ms (±105) | 405 ms (±87.1) | 0.48 × (0.34–0.61) **Infinite** | 1.08 × (0.77–1.41) ≈ | 0.29 × (0.21–0.36) **Infinite** |
| Update delay, p95 (lower is better) | 658 ms (±5.42) | 218 ms (±4.93) | 1388 ms (±36.0) | 280 ms (±9.47) | 0.43 × (0.41–0.44) **Infinite** | 1.29 × (1.23–1.34) **AG Grid** | 0.20 × (0.19–0.21) **Infinite** |
| Frames committed per second (higher is better) | 2.28 fps (±0.08) | 4.36 fps (±0.05) | 0.93 fps (±0.02) | 6.47 fps (±0.41) | 2.84 × (2.47–3.06) **Infinite** | 1.48 × (1.29–1.51) **Infinite** | 6.95 × (6.04–7.21) **Infinite** |
| Gap between frames, p95 (lower is better) | 742 ms (±12.2) | 269 ms (±4.95) | 1518 ms (±30.1) | 355 ms (±15.2) | 0.48 × (0.45–0.50) **Infinite** | 1.32 × (1.24–1.38) **AG Grid** | 0.23 × (0.22–0.24) **Infinite** |
| Longest gap between frames (lower is better) | 747 ms (±15.4) | 572 ms (±6.26) | 1596 ms (±35.2) | 399 ms (±7.61) | 0.53 × (0.51–0.55) **Infinite** | 0.70 × (0.67–0.71) **Infinite** | 0.25 × (0.24–0.26) **Infinite** |
| Long tasks: total blocking time (lower is better) | 4347 ms (±51.7) | 3381 ms (±48.4) | 5103 ms (±105) | 3545 ms (±63.6) | 0.82 × (0.79–0.83) **Infinite** | 1.05 × (1.01–1.07) **AG Grid** | 0.69 × (0.66–0.70) **Infinite** |
| Main thread: layout (lower is better) | 4.76 ms (±0.11) | 11.2 ms (±0.17) | 3.70 ms (±0.15) | 9.63 ms (±0.31) | 2.03 × (1.92–2.13) **MUI X** | 0.86 × (0.82–0.89) **Infinite** | 2.61 × (2.44–2.74) **TanStack** |
| Main thread: style recalc (lower is better) | 3.71 ms (±0.09) | 3.08 ms (±0.19) | 1.14 ms (±0.06) | 0.74 ms (±0.06) | 0.20 × (0.20–0.23) **Infinite** | 0.24 × (0.23–0.29) **Infinite** | 0.65 × (0.61–0.76) **Infinite** |
| Main thread: all tasks (lower is better) | 4824 ms (±44.7) | 4357 ms (±48.0) | 5381 ms (±105) | 4392 ms (±86.2) | 0.91 × (0.89–0.94) **Infinite** | 1.01 × (0.98–1.03) ≈ | 0.82 × (0.78–0.83) **Infinite** |

## updates-high-grouped - 1,000,000 rows

Live updates, high frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 1426 ms (±125) | 1435 ms (±104) | 1.01 × (0.83–1.08) ≈ |
| Update delay, p95 (lower is better) | 1031 ms (±44.2) | 811 ms (±22.3) | 0.79 × (0.72–0.81) **Infinite** |
| Frames committed per second (higher is better) | 0.92 fps (±0.02) | 1.68 fps (±0.08) | 1.82 × (1.77–2.00) **Infinite** |
| Gap between frames, p95 (lower is better) | 1172 ms (±62.1) | 1067 ms (±20.9) | 0.91 × (0.83–0.94) **Infinite** |
| Longest gap between frames (lower is better) | 1193 ms (±74.5) | 1094 ms (±26.8) | 0.92 × (0.82–0.95) **Infinite** |
| Long tasks: total blocking time (lower is better) | 5146 ms (±124) | 5066 ms (±102) | 0.98 × (0.93–1.00) ≈ |
| Main thread: layout (lower is better) | 2.04 ms (±0.08) | 1.77 ms (±0.07) | 0.87 × (0.80–0.90) **Infinite** |
| Main thread: style recalc (lower is better) | 0.00 ms (±0.00) | 0.19 ms (±0.02) | +0.19 (+0.17 to +0.22) **TanStack** |
| Main thread: all tasks (lower is better) | 5408 ms (±125) | 5417 ms (±104) | 1.00 × (0.95–1.02) ≈ |
