# MUI X Data Grid vs AG Grid vs TanStack Table vs Infinite Table — benchmark report

- Run: `ci` · 2026-12-22T14:23:30.275Z
- MUI X Data Grid 9.20.0 · AG Grid 37.0.0 · TanStack Table 9.3.6 · Infinite Table 12.2.0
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
| Time to first rows painted (lower is better) | 817 ms (±11.4) | 743 ms (±12.7) | 605 ms (±13.4) | 586 ms (±14.0) | 0.72 × (0.69–0.74) **Infinite** | 0.79 × (0.76–0.82) **Infinite** | 0.97 × (0.93–1.00) **Infinite** |
| Time until settled (lower is better) | 817 ms (±11.4) | 836 ms (±19.0) | 605 ms (±13.4) | 586 ms (±14.0) | 0.72 × (0.69–0.74) **Infinite** | 0.70 × (0.67–0.73) **Infinite** | 0.97 × (0.93–1.00) **Infinite** |
| Main thread: scripting (lower is better) | 800 ms (±11.0) | 714 ms (±11.7) | 585 ms (±12.6) | 551 ms (±15.4) | 0.69 × (0.66–0.71) **Infinite** | 0.77 × (0.74–0.80) **Infinite** | 0.94 × (0.90–0.97) **Infinite** |
| Main thread: layout (lower is better) | 5.58 ms (±0.22) | 7.46 ms (±0.23) | 8.09 ms (±3.04) | 6.99 ms (±0.19) | 1.25 × (1.20–1.34) **MUI X** | 0.94 × (0.88–0.98) **Infinite** | 0.86 × (0.48–0.99) **Infinite** |
| Main thread: style recalc (lower is better) | 5.73 ms (±0.11) | 14.2 ms (±1.38) | 3.68 ms (±0.73) | 14.7 ms (±0.34) | 2.56 × (2.44–2.64) **MUI X** | 1.04 × (0.86–1.06) ≈ | 4.00 × (3.11–5.36) **TanStack** |
| Main thread: all tasks (lower is better) | 821 ms (±11.4) | 784 ms (±17.0) | 607 ms (±12.8) | 590 ms (±14.2) | 0.72 × (0.69–0.74) **Infinite** | 0.75 × (0.72–0.78) **Infinite** | 0.97 × (0.93–1.00) **Infinite** |
| Memory retained by grid: total (lower is better) | 145 MB (±0.00) | 202 MB (±0.01) | 169 MB (±0.00) | 90.7 MB (±0.02) | 0.62 × (0.62–0.62) **Infinite** | 0.45 × (0.45–0.45) **Infinite** | 0.54 × (0.54–0.54) **Infinite** |
| JS heap retained by grid (lower is better) | 145 MB (±0.00) | 202 MB (±0.01) | 153 MB (±0.00) | 90.7 MB (±0.02) | 0.62 × (0.62–0.62) **Infinite** | 0.45 × (0.45–0.45) **Infinite** | 0.59 × (0.59–0.59) **Infinite** |
| ArrayBuffers retained by grid (lower is better) | 0.03 MB (±0.00) | 0.06 MB (±0.00) | 15.3 MB (±0.00) | 0.00 MB (±0.00) | 0.16 × (0.16–0.16) **Infinite** | 0.07 × (0.07–0.07) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| WebAssembly memory (lower is better) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| DOM elements in grid (lower is better) | 530 (±0.00) | 634 (±0.00) | 352 (±0.00) | 609 (±0.00) | 1.15 × (1.15–1.15) **MUI X** | 0.96 × (0.96–0.96) **Infinite** | 1.73 × (1.73–1.73) **TanStack** |

## sort-string - 1,000,000 rows

Click the "code" column header (string column, unique-ish values) three times - the first click sorts ascending (cold), the second one descending, and the third one removes the sort. Measured from pointerdown to the end of the first frame committed with all visible rows sorted - or, for the third click, back in the order of the data (and each row consistent: its cells belong to the same data row).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 5077 ms (±286) | 3598 ms (±80.7) | 3644 ms (±22.4) | 1949 ms (±13.9) | 0.38 × (0.34–0.39) **Infinite** | 0.54 × (0.52–0.55) **Infinite** | 0.53 × (0.53–0.54) **Infinite** |
| Ascending: click to settled (lower is better) | 5077 ms (±286) | 3598 ms (±80.7) | 3644 ms (±22.4) | 1962 ms (±17.9) | 0.39 × (0.34–0.39) **Infinite** | 0.55 × (0.53–0.56) **Infinite** | 0.54 × (0.53–0.55) **Infinite** |
| Descending: click to sorted rows painted (lower is better) | 5317 ms (±108) | 3581 ms (±38.6) | 3628 ms (±44.0) | 760 ms (±38.0) | 0.14 × (0.14–0.16) **Infinite** | 0.21 × (0.20–0.23) **Infinite** | 0.21 × (0.20–0.23) **Infinite** |
| Descending: click to settled (lower is better) | 5317 ms (±108) | 3581 ms (±38.6) | 3628 ms (±44.0) | 760 ms (±38.0) | 0.14 × (0.14–0.16) **Infinite** | 0.21 × (0.20–0.23) **Infinite** | 0.21 × (0.20–0.23) **Infinite** |
| Unsort: click to unsorted rows painted (lower is better) | 473 ms (±29.8) | 194 ms (±1.10) | 16.5 ms (±1.04) | 480 ms (±68.0) | 1.02 × (0.78–1.16) ≈ | 2.47 × (1.91–2.71) **AG Grid** | 29.2 × (22.1–32.1) **TanStack** |
| Unsort: click to settled (lower is better) | 473 ms (±29.8) | 194 ms (±1.10) | 16.5 ms (±1.04) | 776 ms (±70.2) | 1.64 × (1.40–1.85) **MUI X** | 3.99 × (3.40–4.34) **AG Grid** | 47.1 × (39.8–51.2) **TanStack** |
| Ascending: main thread scripting (lower is better) | 5063 ms (±286) | 3578 ms (±81.1) | 3634 ms (±22.6) | 1933 ms (±13.6) | 0.38 × (0.34–0.39) **Infinite** | 0.54 × (0.52–0.55) **Infinite** | 0.53 × (0.52–0.54) **Infinite** |
| Descending: main thread scripting (lower is better) | 5305 ms (±108) | 3565 ms (±39.0) | 3618 ms (±44.1) | 747 ms (±37.2) | 0.14 × (0.13–0.15) **Infinite** | 0.21 × (0.20–0.23) **Infinite** | 0.21 × (0.20–0.22) **Infinite** |
| Unsort: main thread scripting (lower is better) | 457 ms (±29.5) | 179 ms (±0.95) | 6.68 ms (±0.13) | 467 ms (±69.9) | 1.02 × (0.78–1.17) ≈ | 2.61 × (2.00–2.87) **AG Grid** | 69.9 × (53.5–77.0) **TanStack** |

## sort-number - 1,000,000 rows

Click the "salary" column header (number column, unique-ish values) three times - the first click sorts ascending (cold), the second one descending, and the third one removes the sort. Measured from pointerdown to the end of the first frame committed with all visible rows sorted - or, for the third click, back in the order of the data (and each row consistent: its cells belong to the same data row).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 2592 ms (±80.1) | 3128 ms (±81.5) | 3198 ms (±79.9) | 696 ms (±12.3) | 0.27 × (0.26–0.28) **Infinite** | 0.22 × (0.22–0.23) **Infinite** | 0.22 × (0.21–0.23) **Infinite** |
| Ascending: click to settled (lower is better) | 2592 ms (±80.1) | 3128 ms (±81.5) | 3198 ms (±79.9) | 713 ms (±13.9) | 0.27 × (0.26–0.29) **Infinite** | 0.23 × (0.22–0.24) **Infinite** | 0.22 × (0.22–0.23) **Infinite** |
| Descending: click to sorted rows painted (lower is better) | 3414 ms (±46.0) | 3197 ms (±87.6) | 2985 ms (±43.7) | 720 ms (±41.7) | 0.21 × (0.20–0.23) **Infinite** | 0.23 × (0.21–0.24) **Infinite** | 0.24 × (0.22–0.26) **Infinite** |
| Descending: click to settled (lower is better) | 3414 ms (±46.0) | 3197 ms (±87.6) | 2985 ms (±43.7) | 720 ms (±41.7) | 0.21 × (0.20–0.23) **Infinite** | 0.23 × (0.21–0.24) **Infinite** | 0.24 × (0.22–0.26) **Infinite** |
| Unsort: click to unsorted rows painted (lower is better) | 472 ms (±26.9) | 197 ms (±3.37) | 16.2 ms (±1.28) | 403 ms (±50.6) | 0.85 × (0.80–1.08) ≈ | 2.05 × (1.95–2.54) **AG Grid** | 24.8 × (21.9–30.8) **TanStack** |
| Unsort: click to settled (lower is better) | 472 ms (±26.9) | 197 ms (±3.37) | 16.2 ms (±1.28) | 710 ms (±53.9) | 1.50 × (1.43–1.75) **MUI X** | 3.61 × (3.46–4.12) **AG Grid** | 43.7 × (38.7–50.9) **TanStack** |
| Ascending: main thread scripting (lower is better) | 2578 ms (±81.8) | 3106 ms (±81.5) | 3189 ms (±80.0) | 679 ms (±12.7) | 0.26 × (0.25–0.27) **Infinite** | 0.22 × (0.21–0.23) **Infinite** | 0.21 × (0.20–0.22) **Infinite** |
| Descending: main thread scripting (lower is better) | 3403 ms (±46.4) | 3184 ms (±86.7) | 2975 ms (±43.5) | 708 ms (±42.4) | 0.21 × (0.19–0.22) **Infinite** | 0.22 × (0.20–0.24) **Infinite** | 0.24 × (0.22–0.26) **Infinite** |
| Unsort: main thread scripting (lower is better) | 456 ms (±29.5) | 182 ms (±3.29) | 6.54 ms (±0.57) | 389 ms (±50.1) | 0.85 × (0.78–1.08) ≈ | 2.14 × (2.04–2.67) **AG Grid** | 59.4 × (49.7–74.0) **TanStack** |

## scroll-jump - 1,000,000 rows

Programmatic jumps to 10 far-away scroll positions (like dragging the scrollbar thumb). Measured from setting scrollTop to the end of the first frame committed with the first and last visible rows showing the right content, at the right position.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Jump to rows painted (median of jumps) (lower is better) | 28.3 ms (±0.77) | 44.7 ms (±0.66) | 15.0 ms (±0.57) | 45.9 ms (±1.24) | 1.62 × (1.53–1.68) **MUI X** | 1.03 × (0.97–1.04) ≈ | 3.07 × (2.89–3.25) **TanStack** |
| Jump to rows painted (worst jump) (lower is better) | 54.9 ms (±1.57) | 89.2 ms (±10.8) | 43.8 ms (±1.25) | 63.8 ms (±2.54) | 1.16 × (1.12–1.24) **MUI X** | 0.72 × (0.56–0.76) **Infinite** | 1.46 × (1.39–1.56) **TanStack** |
| Jump to settled (median of jumps) (lower is better) | 28.3 ms (±0.77) | 44.7 ms (±0.66) | 15.0 ms (±0.57) | 45.9 ms (±1.24) | 1.62 × (1.53–1.68) **MUI X** | 1.03 × (0.97–1.04) ≈ | 3.07 × (2.89–3.25) **TanStack** |
| Main thread scripting (all jumps) (lower is better) | 203 ms (±6.00) | 331 ms (±21.8) | 102 ms (±1.72) | 274 ms (±4.89) | 1.35 × (1.30–1.42) **MUI X** | 0.83 × (0.73–0.86) **Infinite** | 2.69 × (2.62–2.77) **TanStack** |

## scroll-vertical - 1,000,000 rows

Wheel-scroll down 24000px at 8000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 50.0 % (±0.14) | 48.7 % (±0.38) | 50.3 % (±0.08) | 67.4 % (±0.58) | 1.35 × (1.33–1.35) **Infinite** | 1.38 × (1.35–1.40) **Infinite** | 1.34 × (1.32–1.35) **Infinite** |
| Frames presented without main-thread update (lower is better) | 49.2 % (±0.14) | 48.1 % (±0.29) | 49.5 % (±0.08) | 32.6 % (±0.58) | 0.66 × (0.66–0.68) **Infinite** | 0.68 × (0.67–0.70) **Infinite** | 0.66 × (0.66–0.68) **Infinite** |
| Frames dropped (lower is better) | 0.83 % (±0.28) | 3.15 % (±0.67) | 0.27 % (±0.15) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Main thread frame rate (rAF) (higher is better) | 59.4 fps (±0.32) | 56.8 fps (±0.73) | 60.0 fps (±0.18) | 52.9 fps (±0.51) | 0.89 × (0.88–0.90) **MUI X** | 0.93 × (0.92–0.95) **AG Grid** | 0.88 × (0.87–0.89) **TanStack** |
| p95 rAF frame interval (lower is better) | 16.8 ms (±0.05) | 20.1 ms (±8.54) | 16.8 ms (±0.05) | 33.3 ms (±7.38) | 1.98 × (1.00–1.99) **MUI X** | 1.66 × (0.84–1.98) ≈ | 1.99 × (1.01–1.99) **TanStack** |
| Worst rAF frame interval (lower is better) | 33.4 ms (±0.05) | 49.9 ms (±9.09) | 16.8 ms (±9.06) | 117 ms (±11.8) | 3.49 × (3.00–3.99) **MUI X** | 2.34 × (2.01–3.49) **AG Grid** | 6.95 × (3.49–7.94) **TanStack** |
| rAF intervals > 25ms (lower is better) | 1.09 % (±0.55) | 5.08 % (±1.17) | 0.00 % (±0.30) | 6.10 % (±0.97) | 5.61 × (3.68–11.3) **MUI X** | 1.20 × (0.83–1.56) ≈ | +6.10 (+4.22 to +6.79) **TanStack** |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±0.71) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (-1.58 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Main thread: scripting (lower is better) | 794 ms (±21.0) | 1089 ms (±40.4) | 482 ms (±18.2) | 995 ms (±16.7) | 1.25 × (1.21–1.30) **MUI X** | 0.91 × (0.85–0.94) **Infinite** | 2.06 × (1.95–2.16) **TanStack** |
| Main thread: layout (lower is better) | 77.5 ms (±3.31) | 123 ms (±6.98) | 103 ms (±2.87) | 118 ms (±5.64) | 1.53 × (1.40–1.69) **MUI X** | 0.96 × (0.88–1.07) ≈ | 1.15 × (1.10–1.27) **TanStack** |
| Main thread: style recalc (lower is better) | 113 ms (±4.77) | 537 ms (±10.9) | 55.9 ms (±1.33) | 365 ms (±8.12) | 3.22 × (3.03–3.38) **MUI X** | 0.68 × (0.66–0.71) **Infinite** | 6.53 × (6.41–6.88) **TanStack** |
| Main thread: all tasks (lower is better) | 1785 ms (±40.7) | 2250 ms (±85.0) | 1117 ms (±23.8) | 2144 ms (±24.2) | 1.20 × (1.14–1.21) **MUI X** | 0.95 × (0.89–0.97) **Infinite** | 1.92 × (1.86–1.97) **TanStack** |

## scroll-horizontal - 1,000,000 rows

Wheel-scroll right/left over all columns, 4 sweeps at 4000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 51.1 % (±3.07) | 75.2 % (±8.62) | 80.3 % (±3.76) | 95.8 % (±4.71) | 1.88 × (1.65–1.88) **Infinite** | 1.27 × (1.14–1.64) **Infinite** | 1.19 × (1.08–1.33) **Infinite** |
| Frames presented without main-thread update (lower is better) | 47.2 % (±2.92) | 22.1 % (±8.80) | 19.0 % (±3.52) | 4.20 % (±4.38) | 0.09 × (0.09–0.27) **Infinite** | 0.19 × (0.10–0.59) **Infinite** | 0.22 × (0.16–0.67) **Infinite** |
| Frames dropped (lower is better) | 1.75 % (±0.24) | 1.80 % (±0.52) | 0.70 % (±0.24) | 0.00 % (±0.58) | 0.00 × (0.00–0.74) **Infinite** | 0.00 × (0.00–0.72) **Infinite** | 0.00 × (0.00–1.83) ≈ |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.00) | 60.0 fps (±0.22) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.01) ≈ | 1.00 × (1.00–1.00) ≈ |
| p95 rAF frame interval (lower is better) | 16.8 ms (±0.05) | 16.7 ms (±0.04) | 16.7 ms (±0.05) | 16.8 ms (±0.05) | 1.00 × (0.99–1.01) ≈ | 1.01 × (1.00–1.01) ≈ | 1.01 × (0.99–1.01) ≈ |
| Worst rAF frame interval (lower is better) | 16.8 ms (±0.00) | 16.8 ms (±7.38) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 1.00 × (1.00–1.00) ≈ | 1.00 × (0.50–1.00) ≈ | 1.00 × (1.00–1.00) ≈ |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.36) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (-0.81 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Main thread: scripting (lower is better) | 460 ms (±11.2) | 319 ms (±11.7) | 191 ms (±8.51) | 228 ms (±8.92) | 0.50 × (0.47–0.53) **Infinite** | 0.72 × (0.67–0.75) **Infinite** | 1.20 × (1.10–1.26) **TanStack** |
| Main thread: layout (lower is better) | 52.4 ms (±1.63) | 80.3 ms (±2.41) | 55.5 ms (±1.35) | 14.8 ms (±1.65) | 0.28 × (0.26–0.34) **Infinite** | 0.18 × (0.17–0.22) **Infinite** | 0.27 × (0.25–0.32) **Infinite** |
| Main thread: style recalc (lower is better) | 26.5 ms (±4.32) | 52.4 ms (±2.20) | 16.2 ms (±0.38) | 65.2 ms (±1.00) | 2.46 × (1.80–2.53) **MUI X** | 1.24 × (1.16–1.29) **AG Grid** | 4.01 × (3.91–4.20) **TanStack** |
| Main thread: all tasks (lower is better) | 920 ms (±20.6) | 912 ms (±20.3) | 498 ms (±17.9) | 614 ms (±10.3) | 0.67 × (0.66–0.70) **Infinite** | 0.67 × (0.65–0.70) **Infinite** | 1.23 × (1.16–1.28) **TanStack** |

## correctness-vertical - 1,000,000 rows

Same kind of vertical wheel gesture, faster (20000px/s). After every painted frame, samples points across the body and checks the cell there is the one that should be there for the current scroll position: "blank" = no cell, "wrong" = a cell for another row/column (stale content, or position lagging behind the scroll). This is the main thread's view of the frame; it reads layout, so it is never combined with the timing passes.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Blank samples (lower is better) | 0.00 % (±0.00) | 2.22 % (±0.82) | 1.52 % (±0.33) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Wrong/stale samples (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 72.1 % (±0.53) | +72.1 (+71.4 to +72.8) **MUI X** | +72.1 (+71.4 to +72.8) **AG Grid** | +72.1 (+71.4 to +72.8) **TanStack** |
| Frames with any blank/wrong sample (lower is better) | 0.00 % (±0.00) | 11.1 % (±4.11) | 7.59 % (±1.65) | 76.7 % (±1.23) | +76.7 (+74.2 to +77.4) **MUI X** | 6.90 × (3.83–7.48) **AG Grid** | 10.1 × (6.73–10.2) **TanStack** |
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
| Captured frames with blank rows (lower is better) | 0.00 % (±0.00) | 92.0 % (±3.14) | 18.3 % (±2.98) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Blank body area (avg over frames) (lower is better) | 0.00 % (±0.00) | 51.7 % (±9.29) | 6.92 % (±1.88) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Worst frame: blank rows (lower is better) | 0.00 rows (±0.00) | 18.0 rows (±0.00) | 16.0 rows (±2.61) | 0.00 rows (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Captured frames (higher is better) | 52.0 (±1.52) | 24.0 (±2.17) | 60.0 (±0.89) | 58.0 (±2.30) | 1.12 × (1.06–1.20) **Infinite** | 2.42 × (2.29–2.90) **Infinite** | 0.97 × (0.92–1.02) ≈ |

## updates-low - 1,000,000 rows

Live updates, low frequency. The grid shows the rows in the order of the data. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 493 ms (±9.44) | 82.1 ms (±1.88) | 359 ms (±8.72) | 368 ms (±23.2) | 0.75 × (0.68–0.80) **Infinite** | 4.48 × (4.05–4.74) **AG Grid** | 1.02 × (0.93–1.10) ≈ |
| Update to rows painted (worst update) (lower is better) | 677 ms (±19.1) | 96.9 ms (±1.84) | 586 ms (±7.68) | 494 ms (±27.6) | 0.73 × (0.69–0.82) **Infinite** | 5.10 × (4.93–5.72) **AG Grid** | 0.84 × (0.82–0.95) **Infinite** |
| Update to settled (median of updates) (lower is better) | 493 ms (±9.44) | 82.1 ms (±1.88) | 359 ms (±8.72) | 368 ms (±23.2) | 0.75 × (0.68–0.80) **Infinite** | 4.48 × (4.05–4.74) **AG Grid** | 1.02 × (0.93–1.10) ≈ |
| Main thread: layout (all updates) (lower is better) | 3.50 ms (±0.21) | 3.74 ms (±0.63) | 5.31 ms (±0.34) | 3.19 ms (±0.46) | 0.91 × (0.75–1.12) ≈ | 0.85 × (0.63–1.05) ≈ | 0.60 × (0.50–0.74) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 2.19 ms (±0.17) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.15 ms (±0.02) | 0.07 × (0.06–0.08) **Infinite** | +0.15 (+0.14 to +0.18) **AG Grid** | +0.15 (+0.14 to +0.18) **TanStack** |
| Main thread: all tasks (all updates) (lower is better) | 2710 ms (±50.4) | 605 ms (±8.60) | 2050 ms (±24.1) | 1987 ms (±107) | 0.73 × (0.68–0.78) **Infinite** | 3.28 × (3.03–3.49) **AG Grid** | 0.97 × (0.90–1.03) ≈ |

## updates-low-sorted - 1,000,000 rows

Live updates, low frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 2881 ms (±19.6) | 3986 ms (±66.3) | 3578 ms (±73.8) | 613 ms (±44.2) | 0.21 × (0.21–0.25) **Infinite** | 0.15 × (0.15–0.18) **Infinite** | 0.17 × (0.17–0.20) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 3382 ms (±92.1) | 4094 ms (±163) | 3855 ms (±151) | 862 ms (±95.3) | 0.25 × (0.23–0.30) **Infinite** | 0.21 × (0.19–0.25) **Infinite** | 0.22 × (0.20–0.26) **Infinite** |
| Update to settled (median of updates) (lower is better) | 2881 ms (±19.6) | 3986 ms (±66.3) | 3578 ms (±73.8) | 613 ms (±44.2) | 0.21 × (0.21–0.25) **Infinite** | 0.15 × (0.15–0.18) **Infinite** | 0.17 × (0.17–0.20) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 6.39 ms (±1.75) | 5.04 ms (±0.23) | 9.30 ms (±0.49) | 12.7 ms (±7.67) | 1.98 × (1.24–4.60) **MUI X** | 2.52 × (2.13–5.84) **AG Grid** | 1.36 × (1.15–3.16) **TanStack** |
| Main thread: style recalc (all updates) (lower is better) | 18.8 ms (±3.94) | 15.6 ms (±0.52) | 8.09 ms (±0.76) | 0.23 ms (±0.01) | 0.01 × (0.01–0.02) **Infinite** | 0.01 × (0.01–0.02) **Infinite** | 0.03 × (0.03–0.03) **Infinite** |
| Main thread: all tasks (all updates) (lower is better) | 15117 ms (±176) | 20149 ms (±438) | 17909 ms (±329) | 3393 ms (±291) | 0.22 × (0.21–0.25) **Infinite** | 0.17 × (0.16–0.19) **Infinite** | 0.19 × (0.18–0.21) **Infinite** |

## updates-low-filtered - 1,000,000 rows

Live updates, low frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 768 ms (±11.0) | 313 ms (±10.5) | 492 ms (±17.4) | 300 ms (±8.63) | 0.39 × (0.39–0.42) **Infinite** | 0.96 × (0.92–1.02) ≈ | 0.61 × (0.58–0.65) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 964 ms (±8.83) | 365 ms (±13.8) | 737 ms (±20.0) | 434 ms (±11.8) | 0.45 × (0.44–0.47) **Infinite** | 1.19 × (1.15–1.29) **AG Grid** | 0.59 × (0.56–0.61) **Infinite** |
| Update to settled (median of updates) (lower is better) | 768 ms (±11.0) | 313 ms (±10.5) | 492 ms (±17.4) | 303 ms (±7.09) | 0.39 × (0.39–0.42) **Infinite** | 0.97 × (0.93–1.02) ≈ | 0.62 × (0.59–0.65) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 4.59 ms (±0.09) | 5.61 ms (±0.21) | 5.03 ms (±0.31) | 4.96 ms (±2.05) | 1.08 × (1.06–2.10) **MUI X** | 0.88 × (0.87–1.72) ≈ | 0.99 × (0.92–1.92) ≈ |
| Main thread: style recalc (all updates) (lower is better) | 4.03 ms (±0.07) | 2.22 ms (±0.23) | 1.58 ms (±0.21) | 0.37 ms (±0.03) | 0.09 × (0.08–0.10) **Infinite** | 0.17 × (0.14–0.19) **Infinite** | 0.23 × (0.19–0.27) **Infinite** |
| Main thread: all tasks (all updates) (lower is better) | 4025 ms (±30.8) | 1732 ms (±48.1) | 2700 ms (±75.4) | 1667 ms (±74.3) | 0.41 × (0.41–0.45) **Infinite** | 0.96 × (0.92–1.05) ≈ | 0.62 × (0.58–0.67) **Infinite** |

## updates-low-grouped - 1,000,000 rows

Live updates, low frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 1090 ms (±24.2) | 1060 ms (±132) | 0.97 × (0.93–1.24) ≈ |
| Update to rows painted (worst update) (lower is better) | 1406 ms (±81.5) | 1569 ms (±128) | 1.12 × (0.91–1.16) ≈ |
| Update to settled (median of updates) (lower is better) | 1090 ms (±24.2) | 1060 ms (±132) | 0.97 × (0.93–1.24) ≈ |
| Main thread: layout (all updates) (lower is better) | 2.55 ms (±0.19) | 1.64 ms (±0.19) | 0.64 × (0.57–0.78) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 0.00 ms (±0.00) | 0.31 ms (±0.04) | +0.31 (+0.24 to +0.33) **TanStack** |
| Main thread: all tasks (all updates) (lower is better) | 5875 ms (±65.6) | 6052 ms (±212) | 1.03 × (1.02–1.11) **TanStack** |

## updates-high - 1,000,000 rows

Live updates, high frequency. The grid shows the rows in the order of the data. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 886 ms (±167) | 115 ms (±21.2) | 563 ms (±41.9) | 503 ms (±111) | 0.57 × (0.32–0.73) **Infinite** | 4.37 × (2.82–6.47) **AG Grid** | 0.89 × (0.58–1.04) ≈ |
| Update delay, p95 (lower is better) | 347 ms (±4.84) | 71.9 ms (±3.11) | 537 ms (±18.2) | 405 ms (±7.63) | 1.17 × (1.12–1.19) **MUI X** | 5.63 × (5.17–5.74) **AG Grid** | 0.75 × (0.71–0.78) **Infinite** |
| Frames committed per second (higher is better) | 3.70 fps (±0.13) | 13.1 fps (±0.18) | 2.42 fps (±0.02) | 4.88 fps (±0.38) | 1.32 × (1.12–1.39) **Infinite** | 0.37 × (0.32–0.38) **AG Grid** | 2.01 × (1.72–2.09) **Infinite** |
| Gap between frames, p95 (lower is better) | 530 ms (±40.5) | 106 ms (±8.29) | 644 ms (±20.0) | 487 ms (±13.4) | 0.92 × (0.84–1.03) ≈ | 4.59 × (4.30–5.33) **AG Grid** | 0.76 × (0.71–0.79) **Infinite** |
| Longest gap between frames (lower is better) | 689 ms (±170) | 166 ms (±27.1) | 686 ms (±31.1) | 537 ms (±26.1) | 0.78 × (0.56–1.04) ≈ | 3.23 × (2.38–3.39) **AG Grid** | 0.78 × (0.70–0.84) **Infinite** |
| Long tasks: total blocking time (lower is better) | 3870 ms (±171) | 1346 ms (±34.6) | 3957 ms (±40.3) | 3751 ms (±94.4) | 0.97 × (0.89–1.01) ≈ | 2.79 × (2.65–2.88) **AG Grid** | 0.95 × (0.92–0.97) **Infinite** |
| Main thread: layout (lower is better) | 5.63 ms (±2.91) | 34.2 ms (±0.85) | 9.21 ms (±0.46) | 6.25 ms (±0.24) | 1.11 × (0.56–1.15) ≈ | 0.18 × (0.17–0.19) **Infinite** | 0.68 × (0.60–0.70) **Infinite** |
| Main thread: style recalc (lower is better) | 3.41 ms (±6.61) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.17 ms (±0.02) | 0.05 × (0.01–0.06) **Infinite** | +0.17 (+0.14 to +0.20) **AG Grid** | +0.17 (+0.14 to +0.20) **TanStack** |
| Main thread: all tasks (lower is better) | 5069 ms (±48.0) | 4085 ms (±17.7) | 4565 ms (±42.3) | 4492 ms (±112) | 0.89 × (0.85–0.90) **Infinite** | 1.10 × (1.05–1.11) **AG Grid** | 0.98 × (0.94–1.01) ≈ |

## updates-high-sorted - 1,000,000 rows

Live updates, high frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 4755 ms (±251) | 7980 ms (±279) | 6519 ms (±1796) | 1098 ms (±297) | 0.23 × (0.16–0.30) **Infinite** | 0.14 × (0.10–0.18) **Infinite** | 0.17 × (0.12–0.38) **Infinite** |
| Update delay, p95 (lower is better) | 2664 ms (±89.4) | 3772 ms (±180) | 3748 ms (±179) | 713 ms (±43.8) | 0.27 × (0.24–0.28) **Infinite** | 0.19 × (0.17–0.20) **Infinite** | 0.19 × (0.17–0.21) **Infinite** |
| Frames committed per second (higher is better) | 0.69 fps (±0.02) | 0.25 fps (±0.01) | 0.28 fps (±0.01) | 2.46 fps (±0.13) | 3.59 × (3.22–3.76) **Infinite** | 9.82 × (8.81–10.2) **Infinite** | 8.95 × (8.03–9.35) **Infinite** |
| Gap between frames, p95 (lower is better) | 2921 ms (±106) | 7499 ms (±204) | 3924 ms (±196) | 850 ms (±27.4) | 0.29 × (0.27–0.31) **Infinite** | 0.11 × (0.11–0.12) **Infinite** | 0.22 × (0.21–0.24) **Infinite** |
| Longest gap between frames (lower is better) | 2938 ms (±106) | 7882 ms (±222) | 3976 ms (±210) | 919 ms (±47.1) | 0.31 × (0.29–0.33) **Infinite** | 0.12 × (0.11–0.12) **Infinite** | 0.23 × (0.21–0.26) **Infinite** |
| Long tasks: total blocking time (lower is better) | 8370 ms (±248) | 11737 ms (±282) | 10320 ms (±1765) | 4588 ms (±270) | 0.55 × (0.52–0.59) **Infinite** | 0.39 × (0.36–0.42) **Infinite** | 0.44 × (0.41–0.65) **Infinite** |
| Main thread: layout (lower is better) | 4.89 ms (±0.17) | 3.69 ms (±0.19) | 5.70 ms (±1.32) | 16.4 ms (±2.22) | 3.36 × (2.97–4.18) **MUI X** | 4.46 × (4.29–5.54) **AG Grid** | 2.88 × (2.20–4.06) **TanStack** |
| Main thread: style recalc (lower is better) | 9.97 ms (±0.96) | 9.95 ms (±1.01) | 3.70 ms (±1.34) | 0.18 ms (±0.01) | 0.02 × (0.02–0.02) **Infinite** | 0.02 × (0.01–0.02) **Infinite** | 0.05 × (0.03–0.06) **Infinite** |
| Main thread: all tasks (lower is better) | 8797 ms (±251) | 11961 ms (±279) | 10501 ms (±1796) | 5080 ms (±300) | 0.58 × (0.54–0.62) **Infinite** | 0.42 × (0.39–0.45) **Infinite** | 0.48 × (0.45–0.71) **Infinite** |

## updates-high-filtered - 1,000,000 rows

Live updates, high frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | MUI X median (sd) | AG Grid median (sd) | TanStack median (sd) | Infinite median (sd) | Infinite vs MUI X | Infinite vs AG Grid | Infinite vs TanStack |
|---|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 810 ms (±26.8) | 418 ms (±120) | 1422 ms (±75.2) | 342 ms (±96.3) | 0.42 × (0.33–0.63) **Infinite** | 0.82 × (0.49–1.22) ≈ | 0.24 × (0.18–0.36) **Infinite** |
| Update delay, p95 (lower is better) | 775 ms (±10.2) | 302 ms (±5.12) | 834 ms (±24.4) | 334 ms (±4.31) | 0.43 × (0.42–0.44) **Infinite** | 1.10 × (1.07–1.12) **AG Grid** | 0.40 × (0.38–0.41) **Infinite** |
| Frames committed per second (higher is better) | 1.88 fps (±0.01) | 3.18 fps (±0.08) | 1.67 fps (±0.02) | 5.35 fps (±0.25) | 2.85 × (2.82–3.13) **Infinite** | 1.68 × (1.66–1.86) **Infinite** | 3.21 × (3.19–3.53) **Infinite** |
| Gap between frames, p95 (lower is better) | 850 ms (±9.12) | 484 ms (±8.70) | 929 ms (±14.1) | 420 ms (±8.96) | 0.49 × (0.48–0.51) **Infinite** | 0.87 × (0.84–0.90) **Infinite** | 0.45 × (0.44–0.47) **Infinite** |
| Longest gap between frames (lower is better) | 855 ms (±9.57) | 780 ms (±15.3) | 1050 ms (±21.9) | 458 ms (±11.4) | 0.54 × (0.51–0.55) **Infinite** | 0.59 × (0.56–0.60) **Infinite** | 0.44 × (0.42–0.45) **Infinite** |
| Long tasks: total blocking time (lower is better) | 4294 ms (±26.7) | 3671 ms (±115) | 4918 ms (±82.4) | 3516 ms (±76.0) | 0.82 × (0.80–0.85) **Infinite** | 0.96 × (0.90–0.99) **Infinite** | 0.71 × (0.69–0.74) **Infinite** |
| Main thread: layout (lower is better) | 4.75 ms (±0.18) | 10.0 ms (±0.16) | 7.57 ms (±0.24) | 10.4 ms (±0.42) | 2.19 × (1.97–2.21) **MUI X** | 1.04 × (0.95–1.07) ≈ | 1.38 × (1.25–1.39) **TanStack** |
| Main thread: style recalc (lower is better) | 4.26 ms (±0.08) | 2.85 ms (±0.15) | 1.81 ms (±0.06) | 0.53 ms (±0.03) | 0.12 × (0.12–0.14) **Infinite** | 0.18 × (0.18–0.22) **Infinite** | 0.29 × (0.28–0.32) **Infinite** |
| Main thread: all tasks (lower is better) | 4791 ms (±26.8) | 4399 ms (±116) | 5403 ms (±75.2) | 4327 ms (±96.7) | 0.90 × (0.88–0.94) **Infinite** | 0.98 × (0.94–1.02) ≈ | 0.80 × (0.77–0.83) **Infinite** |

## updates-high-grouped - 1,000,000 rows

Live updates, high frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 1825 ms (±41.3) | 2070 ms (±248) | 1.13 × (0.83–1.16) ≈ |
| Update delay, p95 (lower is better) | 1170 ms (±24.4) | 1332 ms (±125) | 1.14 × (0.90–1.17) ≈ |
| Frames committed per second (higher is better) | 0.86 fps (±0.01) | 1.32 fps (±0.11) | 1.53 × (1.34–1.69) **Infinite** |
| Gap between frames, p95 (lower is better) | 1344 ms (±23.5) | 1468 ms (±119) | 1.09 × (0.89–1.13) ≈ |
| Longest gap between frames (lower is better) | 1391 ms (±31.3) | 1536 ms (±116) | 1.10 × (0.92–1.15) ≈ |
| Long tasks: total blocking time (lower is better) | 5543 ms (±41.5) | 5746 ms (±246) | 1.04 × (0.94–1.05) ≈ |
| Main thread: layout (lower is better) | 2.23 ms (±0.10) | 1.63 ms (±0.26) | 0.73 × (0.59–0.89) **Infinite** |
| Main thread: style recalc (lower is better) | 0.00 ms (±0.00) | 0.14 ms (±0.03) | +0.14 (+0.13 to +0.19) **TanStack** |
| Main thread: all tasks (lower is better) | 5806 ms (±41.3) | 6062 ms (±47.0) | 1.04 × (1.03–1.06) **TanStack** |
