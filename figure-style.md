---
name: figure-style
description: Enforce clean publication figure style. Use when generating or editing R/ggplot figures for academic papers. Strips annotations, enforces color palette, sizes to journal specs.
user-invocable: false
---

# Publication Figure Style Guide

When generating or editing figures (R/ggplot2), enforce these rules:

## Rule 1: Minimal annotation
Plots should NOT contain:
- Explicit numbers written on the plot (e.g., "Mean = 16.6%", "42.9% zero overlap")
- Explanations of the experiment
- Interpretation text
- Result summaries as text annotations

Instead:
- Use visual cues: reference lines (solid, dashed, colored) without text labels
- Use meaningful panel titles (bold, concise)
- Put ALL numbers, explanations, and interpretations in the figure CAPTION
- Caption should reference visual cues: "solid red line indicates the mean (16.6%)"

Exceptions (annotations ARE allowed when):
- Direct line-end labels replacing a legend (e.g., method names at line ends)
- Panel letter tags (a, b, c)
- Axis tick labels
- A single key number that IS the visual (e.g., "92.5%" as the focal point of a summary panel)

## Rule 2: Color palette
Use a warm orange / deep blue scheme:
```r
colors <- list(
  primary_blue = "#1B4F72",    # deep naval blue (EN, correct, primary)
  primary_orange = "#E67E22",  # bright warm orange (DSEN, tissue)
  light_blue = "#85C1E9",      # light blue (DSEN shared)
  red_accent = "#C0392B",      # red (leakage, loss, wrong)
  gray = "#7F8C8D",            # neutral gray
  light_gray = "#F2F3F4",      # background, not found
  dark = "#2C3E50"             # dark text, borders
)
```
Never use green for EN. Keep palette consistent across all figures.

## Rule 3: Typography and sizing
- Font: sans-serif (Helvetica, Arial, or "sans" fallback)
- Two-column figures: width = 183mm (7.2in)
- Single-column figures: width = 89mm (3.5in)
- Max height: 170mm (6.7in)
- Text sizes at 183mm width: axis text = 6-7pt, axis titles = 7-8pt, panel titles = 8pt
- In ggplot: `size = 2.2` to `size = 2.8` for annotations, `size = rel(0.8)` for axis text

## Rule 4: Panel layout
- Use patchwork for multi-panel figures
- Panel tags: bold lowercase letters (a, b, c) via `plot_annotation(tag_levels = "a")`
- Give each panel breathing room (adequate margins)
- Avoid cramming too many panels; prefer readable over comprehensive

## Rule 5: Visual clarity
- Gridlines: light gray, major only, no minor
- Background: white (not gray)
- Points: alpha = 0.5-0.7 for scatter plots with many points
- Lines: linewidth = 0.6-0.8 for data lines, 0.3-0.4 for reference lines
- Legends: prefer direct labels over legend boxes when feasible
- Diagonal reference lines: dashed, light gray

## Rule 6: Schematics/flowcharts
- Use clean rectangles with rounded corners if possible
- Consistent spacing between boxes
- Adequate margin inside boxes for text
- Arrow style: simple, thin, closed head
- Color-code by concept (red = wrong/leakage, blue = correct)

## Applying the style
When asked to generate or fix figures:
1. Read the current figure code
2. Identify violations of these rules
3. Fix: remove text annotations, fix colors, resize, clean up
4. Update the corresponding LaTeX caption to include the removed information
5. Regenerate and verify
