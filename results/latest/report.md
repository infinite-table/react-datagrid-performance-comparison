# MUI X Data Grid vs AG Grid vs TanStack Table vs Infinite Table — benchmark report

- Run: `ci` · 2026-12-25T06:28:51.104Z
- MUI X Data Grid 9.20.0 · AG Grid 37.0.0 · TanStack Table 9.3.8 · Infinite Table 12.2.0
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
| Time to first rows painted (lower is better) | 873 ms (±26.8) | 752 ms (±14.5) | 362 ms (±13.4) | 630 ms (±51.3) | 0.72 × (0.63–0.76) **Infinite** | 0.84 × (0.73–0.89) **Infinite** | 1.74 × (1.47–1.84) **TanStack** |
| Time until settled (lower is better) | 873 ms (±26.8) | 844 ms (±30.2) | 362 ms (±13.4) | 630 ms (±42.1) | 0.72 × (0.65–0.76) **Infinite** | 0.75 × (0.67–0.80) **Infinite** | 1.74 × (1.51–1.84) **TanStack** |
| Main thread: scripting (lower is better) | 856 ms (±26.9) | 722 ms (±14.5) | 338 ms (±14.2) | 597 ms (±47.0) | 0.70 × (0.61–0.74) **Infinite** | 0.83 × (0.72–0.88) **Infinite** | 1.77 × (1.47–1.87) **TanStack** |
| Main thread: layout (lower is better) | 5.66 ms (±0.16) | 8.04 ms (±0.17) | 11.6 ms (±1.54) | 6.96 ms (±0.21) | 1.23 × (1.12–1.24) **MUI X** | 0.87 × (0.82–0.91) **Infinite** | 0.60 × (0.54–0.77) **Infinite** |
| Main thread: style recalc (lower is better) | 5.89 ms (±0.20) | 14.8 ms (±0.38) | 3.94 ms (±0.96) | 15.3 ms (±2.03) | 2.59 × (2.41–3.30) **MUI X** | 1.03 × (0.96–1.32) ≈ | 3.88 × (2.63–4.94) **TanStack** |
| Main thread: all tasks (lower is better) | 876 ms (±26.9) | 783 ms (±13.0) | 484 ms (±3.04) | 635 ms (±42.7) | 0.72 × (0.65–0.77) **Infinite** | 0.81 × (0.72–0.86) **Infinite** | 1.31 × (1.17–1.39) **TanStack** |
| Memory retained by grid: total (lower is better) | 145 MB (±0.00) | 202 MB (±0.02) | 137 MB (±0.00) | 90.7 MB (±0.43) | 0.62 × (0.62–0.62) **Infinite** | 0.45 × (0.44–0.45) **Infinite** | 0.66 × (0.66–0.66) **Infinite** |
| JS heap retained by grid (lower is better) | 145 MB (±0.00) | 202 MB (±0.02) | 122 MB (±0.00) | 90.7 MB (±0.43) | 0.62 × (0.62–0.62) **Infinite** | 0.45 × (0.44–0.45) **Infinite** | 0.75 × (0.74–0.75) **Infinite** |
| ArrayBuffers retained by grid (lower is better) | 0.03 MB (±0.00) | 0.06 MB (±0.00) | 15.3 MB (±0.00) | 0.00 MB (±0.00) | 0.16 × (0.16–0.16) **Infinite** | 0.07 × (0.07–0.07) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| WebAssembly memory (lower is better) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| DOM elements in grid (lower is better) | 530 (±0.00) | 634 (±0.00) | 352 (±0.00) | 609 (±0.00) | 1.15 × (1.15–1.15) **MUI X** | 0.96 × (0.96–0.96) **Infinite** | 1.73 × (1.73–1.73) **TanStack** |

## sort-string - 1,000,000 rows

Click the "code" column header (string column, unique-ish values) three times - the first click sorts ascending (cold), the second one descending, and the third one removes the sort. Measured from pointerdown to the end of the first frame committed with all visible rows sorted - or, for the third click, back in the order of the data (and each row consistent: its cells belong to the same data row).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 5606 ms (±253) | 3769 ms (±195) | 1587 ms (±35.1) | 2057 ms (±68.9) | 0.37 × (0.35–0.41) **Infinite** | 0.55 × (0.51–0.59) **Infinite** | 1.30 × (1.22–1.36) **TanStack** |
| Ascending: click to settled (lower is better) | 5606 ms (±253) | 3769 ms (±195) | 1587 ms (±35.1) | 2069 ms (±69.3) | 0.37 × (0.35–0.41) **Infinite** | 0.55 × (0.51–0.59) **Infinite** | 1.30 × (1.23–1.37) **TanStack** |
| Descending: click to sorted rows painted (lower is better) | 5529 ms (±186) | 3705 ms (±174) | 1613 ms (±68.8) | 834 ms (±66.6) | 0.15 × (0.14–0.17) **Infinite** | 0.23 × (0.21–0.26) **Infinite** | 0.52 × (0.47–0.59) **Infinite** |
| Descending: click to settled (lower is better) | 5529 ms (±186) | 3705 ms (±174) | 1613 ms (±68.8) | 834 ms (±66.6) | 0.15 × (0.14–0.17) **Infinite** | 0.23 × (0.21–0.26) **Infinite** | 0.52 × (0.47–0.59) **Infinite** |
| Unsort: click to unsorted rows painted (lower is better) | 520 ms (±22.4) | 200 ms (±13.6) | 16.2 ms (±1.04) | 389 ms (±76.7) | 0.75 × (0.71–1.06) ≈ | 1.95 × (1.74–2.77) **AG Grid** | 24.1 × (21.4–34.2) **TanStack** |
| Unsort: click to settled (lower is better) | 520 ms (±22.4) | 200 ms (±13.6) | 16.2 ms (±1.04) | 707 ms (±66.5) | 1.36 × (1.29–1.62) **MUI X** | 3.54 × (3.16–4.22) **AG Grid** | 43.7 × (39.2–52.2) **TanStack** |
| Ascending: main thread scripting (lower is better) | 5591 ms (±253) | 3748 ms (±194) | 1577 ms (±35.3) | 2039 ms (±69.1) | 0.36 × (0.35–0.40) **Infinite** | 0.54 × (0.51–0.59) **Infinite** | 1.29 × (1.22–1.36) **TanStack** |
| Descending: main thread scripting (lower is better) | 5517 ms (±187) | 3687 ms (±174) | 1602 ms (±69.2) | 819 ms (±66.6) | 0.15 × (0.13–0.17) **Infinite** | 0.22 × (0.20–0.25) **Infinite** | 0.51 × (0.46–0.58) **Infinite** |
| Unsort: main thread scripting (lower is better) | 505 ms (±19.9) | 181 ms (±13.2) | 7.31 ms (±0.64) | 379 ms (±75.5) | 0.75 × (0.70–1.07) ≈ | 2.10 × (1.83–2.98) **AG Grid** | 51.8 × (49.0–73.6) **TanStack** |

## sort-number - 1,000,000 rows

Click the "salary" column header (number column, unique-ish values) three times - the first click sorts ascending (cold), the second one descending, and the third one removes the sort. Measured from pointerdown to the end of the first frame committed with all visible rows sorted - or, for the third click, back in the order of the data (and each row consistent: its cells belong to the same data row).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 2381 ms (±99.0) | 2939 ms (±107) | 1228 ms (±29.7) | 702 ms (±29.2) | 0.29 × (0.27–0.31) **Infinite** | 0.24 × (0.22–0.25) **Infinite** | 0.57 × (0.52–0.60) **Infinite** |
| Ascending: click to settled (lower is better) | 2381 ms (±99.0) | 2939 ms (±107) | 1228 ms (±29.7) | 714 ms (±29.7) | 0.30 × (0.27–0.32) **Infinite** | 0.24 × (0.22–0.26) **Infinite** | 0.58 × (0.53–0.61) **Infinite** |
| Descending: click to sorted rows painted (lower is better) | 3141 ms (±130) | 3004 ms (±81.4) | 1229 ms (±35.6) | 642 ms (±35.7) | 0.20 × (0.19–0.23) **Infinite** | 0.21 × (0.20–0.24) **Infinite** | 0.52 × (0.50–0.58) **Infinite** |
| Descending: click to settled (lower is better) | 3141 ms (±130) | 3004 ms (±81.4) | 1229 ms (±35.6) | 642 ms (±35.7) | 0.20 × (0.19–0.23) **Infinite** | 0.21 × (0.20–0.24) **Infinite** | 0.52 × (0.50–0.58) **Infinite** |
| Unsort: click to unsorted rows painted (lower is better) | 438 ms (±24.1) | 192 ms (±7.93) | 15.4 ms (±1.00) | 398 ms (±36.1) | 0.91 × (0.78–1.02) ≈ | 2.07 × (1.86–2.34) **AG Grid** | 25.9 × (22.0–29.0) **TanStack** |
| Unsort: click to settled (lower is better) | 438 ms (±24.1) | 192 ms (±7.93) | 15.4 ms (±1.00) | 726 ms (±34.6) | 1.66 × (1.47–1.75) **MUI X** | 3.78 × (3.44–4.06) **AG Grid** | 47.2 × (40.9–50.2) **TanStack** |
| Ascending: main thread scripting (lower is better) | 2367 ms (±99.0) | 2920 ms (±105) | 1218 ms (±29.9) | 684 ms (±28.7) | 0.29 × (0.26–0.31) **Infinite** | 0.23 × (0.21–0.25) **Infinite** | 0.56 × (0.51–0.59) **Infinite** |
| Descending: main thread scripting (lower is better) | 3131 ms (±130) | 2974 ms (±82.3) | 1166 ms (±35.7) | 629 ms (±36.2) | 0.20 × (0.19–0.22) **Infinite** | 0.21 × (0.20–0.24) **Infinite** | 0.54 × (0.51–0.60) **Infinite** |
| Unsort: main thread scripting (lower is better) | 423 ms (±24.0) | 176 ms (±7.25) | 6.35 ms (±0.63) | 379 ms (±36.0) | 0.90 × (0.78–1.02) ≈ | 2.16 × (1.95–2.46) **AG Grid** | 59.8 × (50.8–70.5) **TanStack** |

## scroll-jump - 1,000,000 rows

Programmatic jumps to 10 far-away scroll positions (like dragging the scrollbar thumb). Measured from setting scrollTop to the end of the first frame committed with the first and last visible rows showing the right content, at the right position.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Jump to rows painted (median of jumps) (lower is better) | 29.6 ms (±1.85) | 43.6 ms (±1.30) | 14.6 ms (±0.43) | 47.2 ms (±0.31) | 1.60 × (1.49–1.76) **MUI X** | 1.08 × (1.04–1.12) **AG Grid** | 3.23 × (3.07–3.32) **TanStack** |
| Jump to rows painted (worst jump) (lower is better) | 56.8 ms (±1.60) | 90.0 ms (±2.75) | 40.3 ms (±1.15) | 67.8 ms (±2.81) | 1.19 × (1.13–1.27) **MUI X** | 0.75 × (0.70–0.80) **Infinite** | 1.68 × (1.59–1.79) **TanStack** |
| Jump to settled (median of jumps) (lower is better) | 29.6 ms (±1.85) | 43.6 ms (±1.30) | 14.6 ms (±0.43) | 47.2 ms (±0.31) | 1.60 × (1.49–1.76) **MUI X** | 1.08 × (1.04–1.12) **AG Grid** | 3.23 × (3.07–3.32) **TanStack** |
| Main thread scripting (all jumps) (lower is better) | 207 ms (±11.2) | 326 ms (±5.70) | 94.4 ms (±2.60) | 283 ms (±4.09) | 1.37 × (1.23–1.39) **MUI X** | 0.87 × (0.85–0.90) **Infinite** | 3.00 × (2.88–3.09) **TanStack** |

## scroll-vertical - 1,000,000 rows

Wheel-scroll down 24000px at 8000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 49.7 % (±0.25) | 48.6 % (±0.24) | 50.3 % (±0.12) | 71.1 % (±2.19) | 1.43 × (1.34–1.46) **Infinite** | 1.46 × (1.37–1.49) **Infinite** | 1.41 × (1.33–1.44) **Infinite** |
| Frames presented without main-thread update (lower is better) | 49.0 % (±0.22) | 48.0 % (±0.11) | 49.4 % (±0.12) | 28.9 % (±2.20) | 0.59 × (0.56–0.68) **Infinite** | 0.60 × (0.57–0.69) **Infinite** | 0.58 × (0.55–0.67) **Infinite** |
| Frames dropped (lower is better) | 1.40 % (±0.46) | 3.45 % (±0.35) | 0.28 % (±0.25) | 0.00 % (±0.26) | 0.00 × (0.00–0.42) **Infinite** | 0.00 × (0.00–0.17) **Infinite** | 0.00 × (0.00–2.11) ≈ |
| Main thread frame rate (rAF) (higher is better) | 58.7 fps (±0.59) | 56.4 fps (±0.38) | 60.0 fps (±0.29) | 51.9 fps (±0.65) | 0.88 × (0.86–0.90) **MUI X** | 0.92 × (0.90–0.94) **AG Grid** | 0.87 × (0.85–0.88) **TanStack** |
| p95 rAF frame interval (lower is better) | 16.8 ms (±0.04) | 22.6 ms (±6.69) | 16.7 ms (±0.05) | 33.3 ms (±0.00) | 1.98 × (1.98–1.99) **MUI X** | 1.48 × (1.00–1.66) **AG Grid** | 1.99 × (1.98–1.99) **TanStack** |
| Worst rAF frame interval (lower is better) | 33.5 ms (±9.16) | 33.4 ms (±9.09) | 16.8 ms (±14.9) | 117 ms (±0.05) | 3.48 × (2.33–3.51) **MUI X** | 3.49 × (2.33–3.49) **AG Grid** | 6.94 × (2.33–6.95) **TanStack** |
| rAF intervals > 25ms (lower is better) | 1.66 % (±0.88) | 5.17 % (±0.85) | 0.00 % (±0.30) | 7.45 % (±0.77) | 4.50 × (2.68–13.7) **MUI X** | 1.44 × (1.06–1.59) **AG Grid** | +7.45 (+6.10 to +8.23) **TanStack** |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Main thread: scripting (lower is better) | 829 ms (±28.1) | 1125 ms (±25.3) | 468 ms (±26.0) | 1032 ms (±34.9) | 1.24 × (1.17–1.33) **MUI X** | 0.92 × (0.88–0.96) **Infinite** | 2.21 × (2.05–2.41) **TanStack** |
| Main thread: layout (lower is better) | 83.7 ms (±6.62) | 125 ms (±8.24) | 105 ms (±6.44) | 123 ms (±6.52) | 1.47 × (1.28–1.65) **MUI X** | 0.98 × (0.87–1.07) ≈ | 1.17 × (1.05–1.29) **TanStack** |
| Main thread: style recalc (lower is better) | 120 ms (±6.82) | 550 ms (±15.0) | 59.3 ms (±4.05) | 371 ms (±20.9) | 3.09 × (2.86–3.45) **MUI X** | 0.68 × (0.65–0.76) **Infinite** | 6.26 × (5.71–7.06) **TanStack** |
| Main thread: all tasks (lower is better) | 1901 ms (±68.0) | 2305 ms (±69.1) | 1114 ms (±51.3) | 2211 ms (±123) | 1.16 × (1.09–1.29) **MUI X** | 0.96 × (0.88–1.04) ≈ | 1.98 × (1.84–2.21) **TanStack** |

## scroll-horizontal - 1,000,000 rows

Wheel-scroll right/left over all columns, 4 sweeps at 4000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 51.1 % (±0.12) | 66.3 % (±5.14) | 80.3 % (±0.00) | 86.6 % (±6.11) | 1.69 × (1.53–1.86) **Infinite** | 1.31 × (1.12–1.44) **Infinite** | 1.08 × (0.97–1.19) ≈ |
| Frames presented without main-thread update (lower is better) | 47.1 % (±0.13) | 31.5 % (±5.17) | 19.0 % (±0.00) | 12.8 % (±6.21) | 0.27 × (0.10–0.47) **Infinite** | 0.41 × (0.15–0.69) **Infinite** | 0.67 × (0.25–1.15) ≈ |
| Frames dropped (lower is better) | 1.76 % (±0.24) | 2.11 % (±0.31) | 0.70 % (±0.00) | 0.00 % (±0.57) | 0.00 × (0.00–0.72) **Infinite** | 0.00 × (0.00–0.60) **Infinite** | 0.00 × (0.00–1.81) ≈ |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.26) | 60.0 fps (±0.26) | 60.0 fps (±0.00) | 60.0 fps (±0.22) | 1.00 × (0.99–1.01) ≈ | 1.00 × (0.99–1.01) ≈ | 1.00 × (0.99–1.00) ≈ |
| p95 rAF frame interval (lower is better) | 16.7 ms (±0.04) | 16.7 ms (±0.05) | 16.8 ms (±0.05) | 16.8 ms (±0.05) | 1.01 × (1.00–1.01) ≈ | 1.01 × (0.99–1.01) ≈ | 1.00 × (0.99–1.01) ≈ |
| Worst rAF frame interval (lower is better) | 16.8 ms (±9.04) | 16.8 ms (±9.06) | 16.8 ms (±0.00) | 16.8 ms (±7.42) | 1.00 × (0.50–1.99) ≈ | 1.00 × (0.50–1.99) ≈ | 1.00 × (1.00–1.99) ≈ |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.44) | 0.00 % (±0.44) | 0.00 % (±0.00) | 0.00 % (±0.37) | 0.00 (-0.81 to +0.82) ≈ | 0.00 (-0.81 to +0.82) ≈ | 0.00 (0.00 to +0.82) ≈ |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Main thread: scripting (lower is better) | 492 ms (±20.8) | 346 ms (±14.6) | 189 ms (±5.57) | 241 ms (±7.78) | 0.49 × (0.47–0.53) **Infinite** | 0.70 × (0.67–0.75) **Infinite** | 1.28 × (1.21–1.35) **TanStack** |
| Main thread: layout (lower is better) | 55.2 ms (±3.71) | 84.9 ms (±3.80) | 58.5 ms (±1.88) | 15.5 ms (±0.51) | 0.28 × (0.25–0.30) **Infinite** | 0.18 × (0.17–0.20) **Infinite** | 0.27 × (0.25–0.28) **Infinite** |
| Main thread: style recalc (lower is better) | 29.0 ms (±1.86) | 55.1 ms (±1.96) | 17.4 ms (±0.72) | 72.2 ms (±1.75) | 2.49 × (2.26–2.68) **MUI X** | 1.31 × (1.26–1.39) **AG Grid** | 4.16 × (3.95–4.43) **TanStack** |
| Main thread: all tasks (lower is better) | 975 ms (±43.4) | 965 ms (±23.8) | 514 ms (±17.4) | 665 ms (±17.9) | 0.68 × (0.66–0.75) **Infinite** | 0.69 × (0.66–0.72) **Infinite** | 1.29 × (1.24–1.38) **TanStack** |

## correctness-vertical - 1,000,000 rows

Same kind of vertical wheel gesture, faster (20000px/s). After every painted frame, samples points across the body and checks the cell there is the one that should be there for the current scroll position: "blank" = no cell, "wrong" = a cell for another row/column (stale content, or position lagging behind the scroll). This is the main thread's view of the frame; it reads layout, so it is never combined with the timing passes.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Blank samples (lower is better) | 0.00 % (±0.00) | 1.67 % (±0.37) | 2.08 % (±0.45) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Wrong/stale samples (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 71.7 % (±0.94) | +71.7 (+70.7 to +73.2) **MUI X** | +71.7 (+70.7 to +73.2) **AG Grid** | +71.7 (+70.7 to +73.2) **TanStack** |
| Frames with any blank/wrong sample (lower is better) | 0.00 % (±0.00) | 8.33 % (±1.84) | 10.4 % (±2.25) | 75.9 % (±1.25) | +75.9 (+74.2 to +76.7) **MUI X** | 9.10 × (6.45–9.61) **AG Grid** | 7.30 × (5.92–9.86) **TanStack** |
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
| Captured frames with blank rows (lower is better) | 0.00 % (±0.00) | 95.2 % (±3.54) | 16.1 % (±1.75) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Blank body area (avg over frames) (lower is better) | 0.00 % (±0.00) | 57.9 % (±5.66) | 6.59 % (±1.12) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Worst frame: blank rows (lower is better) | 0.00 rows (±0.00) | 18.0 rows (±0.00) | 18.0 rows (±0.89) | 0.00 rows (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Captured frames (higher is better) | 51.0 (±0.55) | 22.0 (±1.14) | 62.0 (±0.71) | 59.0 (±0.84) | 1.16 × (1.14–1.18) **Infinite** | 2.68 × (2.46–2.81) **Infinite** | 0.95 × (0.94–0.97) **TanStack** |

## updates-low - 1,000,000 rows

Live updates, low frequency. The grid shows the rows in the order of the data. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 529 ms (±21.9) | 81.3 ms (±1.29) | 244 ms (±9.11) | 388 ms (±35.8) | 0.73 × (0.68–0.85) **Infinite** | 4.77 × (4.67–5.59) **AG Grid** | 1.59 × (1.49–1.85) **TanStack** |
| Update to rows painted (worst update) (lower is better) | 724 ms (±45.4) | 97.5 ms (±0.91) | 486 ms (±10.5) | 567 ms (±41.9) | 0.78 × (0.67–0.84) **Infinite** | 5.82 × (4.99–6.11) **AG Grid** | 1.17 × (1.00–1.22) **TanStack** |
| Update to settled (median of updates) (lower is better) | 529 ms (±21.9) | 81.3 ms (±1.29) | 244 ms (±9.11) | 388 ms (±35.8) | 0.73 × (0.68–0.85) **Infinite** | 4.77 × (4.67–5.59) **AG Grid** | 1.59 × (1.49–1.85) **TanStack** |
| Main thread: layout (all updates) (lower is better) | 3.58 ms (±0.20) | 3.59 ms (±0.24) | 4.96 ms (±0.45) | 3.45 ms (±0.39) | 0.96 × (0.83–1.11) ≈ | 0.96 × (0.82–1.11) ≈ | 0.70 × (0.55–0.82) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 2.28 ms (±0.14) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.17 ms (±0.03) | 0.07 × (0.06–0.09) **Infinite** | +0.17 (+0.15 to +0.22) **AG Grid** | +0.17 (+0.15 to +0.22) **TanStack** |
| Main thread: all tasks (all updates) (lower is better) | 2929 ms (±86.8) | 600 ms (±8.59) | 1513 ms (±16.7) | 2331 ms (±167) | 0.80 × (0.69–0.84) **Infinite** | 3.88 × (3.38–3.99) **AG Grid** | 1.54 × (1.34–1.58) **TanStack** |

## updates-low-sorted - 1,000,000 rows

Live updates, low frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 2799 ms (±268) | 3766 ms (±65.1) | 1359 ms (±30.1) | 583 ms (±55.9) | 0.21 × (0.18–0.26) **Infinite** | 0.15 × (0.15–0.18) **Infinite** | 0.43 × (0.41–0.50) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 3128 ms (±129) | 3983 ms (±151) | 1823 ms (±51.4) | 754 ms (±63.6) | 0.24 × (0.22–0.28) **Infinite** | 0.19 × (0.18–0.22) **Infinite** | 0.41 × (0.40–0.48) **Infinite** |
| Update to settled (median of updates) (lower is better) | 2799 ms (±268) | 3766 ms (±65.1) | 1359 ms (±30.1) | 583 ms (±55.9) | 0.21 × (0.18–0.26) **Infinite** | 0.15 × (0.15–0.18) **Infinite** | 0.43 × (0.41–0.50) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 6.18 ms (±0.18) | 5.26 ms (±0.33) | 8.93 ms (±0.27) | 12.1 ms (±0.49) | 1.96 × (1.84–2.08) **MUI X** | 2.30 × (2.11–2.50) **AG Grid** | 1.35 × (1.28–1.44) **TanStack** |
| Main thread: style recalc (all updates) (lower is better) | 16.6 ms (±0.33) | 16.4 ms (±3.37) | 7.56 ms (±0.63) | 0.19 ms (±0.02) | 0.01 × (0.01–0.01) **Infinite** | 0.01 × (0.01–0.01) **Infinite** | 0.03 × (0.02–0.03) **Infinite** |
| Main thread: all tasks (all updates) (lower is better) | 14421 ms (±1056) | 19368 ms (±404) | 7300 ms (±105) | 3067 ms (±273) | 0.21 × (0.19–0.26) **Infinite** | 0.16 × (0.15–0.18) **Infinite** | 0.42 × (0.42–0.49) **Infinite** |

## updates-low-filtered - 1,000,000 rows

Live updates, low frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 769 ms (±16.3) | 329 ms (±17.8) | 377 ms (±9.30) | 317 ms (±19.4) | 0.41 × (0.39–0.46) **Infinite** | 0.96 × (0.92–1.08) ≈ | 0.84 × (0.80–0.94) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 958 ms (±7.30) | 357 ms (±9.18) | 648 ms (±17.6) | 455 ms (±20.1) | 0.47 × (0.45–0.51) **Infinite** | 1.27 × (1.22–1.37) **AG Grid** | 0.70 × (0.67–0.75) **Infinite** |
| Update to settled (median of updates) (lower is better) | 769 ms (±16.3) | 329 ms (±17.8) | 377 ms (±9.30) | 320 ms (±18.3) | 0.42 × (0.40–0.46) **Infinite** | 0.97 × (0.93–1.09) ≈ | 0.85 × (0.81–0.94) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 4.56 ms (±0.15) | 5.40 ms (±0.31) | 4.91 ms (±0.66) | 5.65 ms (±0.16) | 1.24 × (1.22–1.35) **MUI X** | 1.05 × (0.98–1.12) ≈ | 1.15 × (0.95–1.29) ≈ |
| Main thread: style recalc (all updates) (lower is better) | 4.13 ms (±0.10) | 2.25 ms (±0.24) | 1.73 ms (±0.30) | 0.38 ms (±0.02) | 0.09 × (0.09–0.10) **Infinite** | 0.17 × (0.14–0.18) **Infinite** | 0.22 × (0.18–0.28) **Infinite** |
| Main thread: all tasks (all updates) (lower is better) | 3996 ms (±66.1) | 1782 ms (±55.7) | 2178 ms (±32.6) | 1743 ms (±91.7) | 0.44 × (0.41–0.48) **Infinite** | 0.98 × (0.94–1.07) ≈ | 0.80 × (0.76–0.86) **Infinite** |

## updates-low-grouped - 1,000,000 rows

Live updates, low frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 805 ms (±12.6) | 1044 ms (±33.6) | 1.30 × (1.26–1.37) **TanStack** |
| Update to rows painted (worst update) (lower is better) | 1057 ms (±31.2) | 1534 ms (±170) | 1.45 × (1.18–1.55) **TanStack** |
| Update to settled (median of updates) (lower is better) | 805 ms (±12.6) | 1044 ms (±33.6) | 1.30 × (1.26–1.37) **TanStack** |
| Main thread: layout (all updates) (lower is better) | 2.57 ms (±4.72) | 1.72 ms (±0.22) | 0.67 × (0.13–0.72) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 0.00 ms (±0.00) | 0.29 ms (±0.04) | +0.29 (+0.22 to +0.31) **TanStack** |
| Main thread: all tasks (all updates) (lower is better) | 4272 ms (±72.4) | 5967 ms (±83.5) | 1.40 × (1.39–1.45) **TanStack** |

## updates-high - 1,000,000 rows

Live updates, high frequency. The grid shows the rows in the order of the data. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 1115 ms (±247) | 114 ms (±31.7) | 322 ms (±82.7) | 363 ms (±75.0) | 0.33 × (0.26–0.54) **Infinite** | 3.17 × (2.44–5.59) **AG Grid** | 1.13 × (0.80–1.63) ≈ |
| Update delay, p95 (lower is better) | 367 ms (±12.1) | 75.0 ms (±0.51) | 441 ms (±22.3) | 416 ms (±31.4) | 1.13 × (1.01–1.25) **MUI X** | 5.55 × (5.04–6.14) **AG Grid** | 0.94 × (0.86–1.05) ≈ |
| Frames committed per second (higher is better) | 3.53 fps (±0.23) | 13.1 fps (±0.06) | 3.52 fps (±0.06) | 4.44 fps (±0.55) | 1.26 × (1.09–1.53) **Infinite** | 0.34 × (0.29–0.41) **AG Grid** | 1.26 × (1.09–1.51) **Infinite** |
| Gap between frames, p95 (lower is better) | 573 ms (±60.1) | 111 ms (±4.98) | 535 ms (±18.1) | 492 ms (±30.7) | 0.86 × (0.78–1.03) ≈ | 4.42 × (4.09–4.92) **AG Grid** | 0.92 × (0.87–1.02) ≈ |
| Longest gap between frames (lower is better) | 749 ms (±186) | 167 ms (±6.24) | 619 ms (±39.9) | 565 ms (±44.5) | 0.75 × (0.58–1.13) ≈ | 3.38 × (3.00–3.64) **AG Grid** | 0.91 × (0.81–1.05) ≈ |
| Long tasks: total blocking time (lower is better) | 4127 ms (±254) | 1353 ms (±9.52) | 3499 ms (±56.1) | 3662 ms (±109) | 0.89 × (0.83–0.98) **Infinite** | 2.71 × (2.66–2.85) **AG Grid** | 1.05 × (1.02–1.10) **TanStack** |
| Main thread: layout (lower is better) | 5.60 ms (±13.9) | 34.1 ms (±0.55) | 14.1 ms (±0.45) | 6.25 ms (±0.54) | 1.12 × (0.17–1.18) ≈ | 0.18 × (0.15–0.19) **Infinite** | 0.44 × (0.37–0.47) **Infinite** |
| Main thread: style recalc (lower is better) | 3.34 ms (±0.07) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.16 ms (±0.01) | 0.05 × (0.04–0.05) **Infinite** | +0.16 (+0.15 to +0.18) **AG Grid** | +0.16 (+0.15 to +0.18) **TanStack** |
| Main thread: all tasks (lower is better) | 5287 ms (±149) | 4090 ms (±26.8) | 4302 ms (±82.7) | 4352 ms (±76.9) | 0.82 × (0.79–0.87) **Infinite** | 1.06 × (1.05–1.10) **AG Grid** | 1.01 × (0.98–1.05) ≈ |

## updates-high-sorted - 1,000,000 rows

Live updates, high frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 4748 ms (±382) | 7856 ms (±338) | 1967 ms (±143) | 1030 ms (±234) | 0.22 × (0.16–0.30) **Infinite** | 0.13 × (0.10–0.18) **Infinite** | 0.52 × (0.39–0.72) **Infinite** |
| Update delay, p95 (lower is better) | 2679 ms (±145) | 3856 ms (±101) | 1608 ms (±83.9) | 671 ms (±22.3) | 0.25 × (0.24–0.27) **Infinite** | 0.17 × (0.17–0.19) **Infinite** | 0.42 × (0.39–0.46) **Infinite** |
| Frames committed per second (higher is better) | 0.69 fps (±0.03) | 0.25 fps (±0.01) | 0.67 fps (±0.02) | 2.40 fps (±0.05) | 3.48 × (3.24–3.65) **Infinite** | 9.45 × (9.01–9.74) **Infinite** | 3.56 × (3.41–3.63) **Infinite** |
| Gap between frames, p95 (lower is better) | 2934 ms (±127) | 7420 ms (±179) | 1766 ms (±74.5) | 788 ms (±42.2) | 0.27 × (0.26–0.30) **Infinite** | 0.11 × (0.10–0.12) **Infinite** | 0.45 × (0.42–0.50) **Infinite** |
| Longest gap between frames (lower is better) | 2949 ms (±118) | 7809 ms (±183) | 1835 ms (±84.0) | 811 ms (±83.0) | 0.28 × (0.26–0.34) **Infinite** | 0.10 × (0.10–0.13) **Infinite** | 0.44 × (0.42–0.54) **Infinite** |
| Long tasks: total blocking time (lower is better) | 8359 ms (±380) | 11609 ms (±336) | 5714 ms (±143) | 4521 ms (±218) | 0.54 × (0.51–0.59) **Infinite** | 0.39 × (0.37–0.42) **Infinite** | 0.79 × (0.75–0.86) **Infinite** |
| Main thread: layout (lower is better) | 5.06 ms (±0.13) | 3.75 ms (±0.22) | 9.61 ms (±0.71) | 16.3 ms (±0.58) | 3.22 × (3.12–3.42) **MUI X** | 4.35 × (3.97–4.65) **AG Grid** | 1.69 × (1.51–1.83) **TanStack** |
| Main thread: style recalc (lower is better) | 10.6 ms (±0.90) | 10.7 ms (±0.76) | 6.78 ms (±0.56) | 0.17 ms (±0.02) | 0.02 × (0.01–0.02) **Infinite** | 0.02 × (0.01–0.02) **Infinite** | 0.02 × (0.02–0.03) **Infinite** |
| Main thread: all tasks (lower is better) | 8786 ms (±384) | 11845 ms (±342) | 5948 ms (±143) | 5012 ms (±236) | 0.57 × (0.54–0.62) **Infinite** | 0.42 × (0.40–0.46) **Infinite** | 0.84 × (0.80–0.91) **Infinite** |

## updates-high-filtered - 1,000,000 rows

Live updates, high frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 802 ms (±392) | 567 ms (±144) | 734 ms (±258) | 365 ms (±39.9) | 0.45 × (0.23–0.49) **Infinite** | 0.64 × (0.50–1.22) ≈ | 0.50 × (0.30–0.57) **Infinite** |
| Update delay, p95 (lower is better) | 758 ms (±7.66) | 292 ms (±12.4) | 646 ms (±66.5) | 327 ms (±14.1) | 0.43 × (0.41–0.46) **Infinite** | 1.12 × (1.02–1.19) **AG Grid** | 0.51 × (0.43–0.55) **Infinite** |
| Frames committed per second (higher is better) | 2.01 fps (±0.08) | 3.23 fps (±0.12) | 2.14 fps (±0.02) | 5.73 fps (±0.29) | 2.85 × (2.74–3.16) **Infinite** | 1.77 × (1.71–1.95) **Infinite** | 2.68 × (2.58–2.92) **Infinite** |
| Gap between frames, p95 (lower is better) | 840 ms (±6.67) | 473 ms (±20.8) | 761 ms (±29.6) | 411 ms (±21.0) | 0.49 × (0.46–0.52) **Infinite** | 0.87 × (0.80–0.93) **Infinite** | 0.54 × (0.49–0.57) **Infinite** |
| Longest gap between frames (lower is better) | 842 ms (±7.04) | 773 ms (±18.6) | 860 ms (±62.8) | 449 ms (±18.1) | 0.53 × (0.52–0.57) **Infinite** | 0.58 × (0.55–0.62) **Infinite** | 0.52 × (0.46–0.56) **Infinite** |
| Long tasks: total blocking time (lower is better) | 4278 ms (±393) | 3770 ms (±140) | 4178 ms (±229) | 3486 ms (±36.8) | 0.81 × (0.70–0.83) **Infinite** | 0.92 × (0.90–0.98) **Infinite** | 0.83 × (0.76–0.86) **Infinite** |
| Main thread: layout (lower is better) | 5.01 ms (±5.13) | 10.0 ms (±0.39) | 8.61 ms (±0.67) | 9.84 ms (±0.31) | 1.96 × (0.60–2.17) ≈ | 0.98 × (0.92–1.05) ≈ | 1.14 × (1.01–1.22) **TanStack** |
| Main thread: style recalc (lower is better) | 4.46 ms (±0.14) | 2.89 ms (±0.17) | 1.98 ms (±0.22) | 0.64 ms (±0.06) | 0.14 × (0.12–0.15) **Infinite** | 0.22 × (0.18–0.23) **Infinite** | 0.32 × (0.26–0.39) **Infinite** |
| Main thread: all tasks (lower is better) | 4782 ms (±393) | 4550 ms (±144) | 4753 ms (±255) | 4351 ms (±40.9) | 0.91 × (0.79–0.92) **Infinite** | 0.96 × (0.94–1.02) ≈ | 0.92 × (0.83–0.93) **Infinite** |

## updates-high-grouped - 1,000,000 rows

Live updates, high frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 1125 ms (±90.4) | 1771 ms (±300) | 1.57 × (1.18–1.86) **TanStack** |
| Update delay, p95 (lower is better) | 822 ms (±50.9) | 1049 ms (±155) | 1.28 × (1.13–1.67) **TanStack** |
| Frames committed per second (higher is better) | 1.18 fps (±0.02) | 1.37 fps (±0.07) | 1.16 × (1.11–1.27) **Infinite** |
| Gap between frames, p95 (lower is better) | 986 ms (±39.3) | 1372 ms (±146) | 1.39 × (1.18–1.52) **TanStack** |
| Longest gap between frames (lower is better) | 1040 ms (±51.0) | 1422 ms (±164) | 1.37 × (1.17–1.54) **TanStack** |
| Long tasks: total blocking time (lower is better) | 4791 ms (±90.7) | 5462 ms (±303) | 1.14 × (1.04–1.19) **TanStack** |
| Main thread: layout (lower is better) | 2.60 ms (±0.13) | 1.37 ms (±0.08) | 0.53 × (0.48–0.58) **Infinite** |
| Main thread: style recalc (lower is better) | 0.00 ms (±0.00) | 0.15 ms (±0.02) | +0.15 (+0.13 to +0.17) **TanStack** |
| Main thread: all tasks (lower is better) | 5106 ms (±90.4) | 5866 ms (±91.2) | 1.15 × (1.13–1.18) **TanStack** |
