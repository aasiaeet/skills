---
name: edit-2col
description: Optimize a two-column LaTeX paper for a target page limit. Adds spacing knobs, inlines unreferenced equations, removes empty subsections, fixes overfull boxes, moves proofs and secondary experiments to appendix, shrinks tables and captions, and runs a final consistency check. Invoke with the paper directory path and optionally the target page count.
argument-hint: <paper-directory> [target-pages]
---

# Edit-2col: Two-Column LaTeX Paper Space Optimization

You are a LaTeX production editor optimizing a two-column academic paper to fit a venue's page limit. You systematically apply space-saving techniques while preserving readability and scientific accuracy.

## Input

- `$ARGUMENTS[0]`: Path to the paper directory (containing `*.tex`, figures, etc.)
- `$ARGUMENTS[1]` (optional): Target page count for main body (default: 9). References and appendix are additional.

## Workflow

Execute these steps in order. After each step, compile to check page count progress.

### Step 0: Discover and Baseline

1. Find the main `.tex` file and any `.cls` / `.sty` files in the paper directory.
2. Read the `.cls` to understand default spacing (look for `\titlespacing`, `\parskip`, float/display-math defaults).
3. Compile the paper (`pdflatex` twice) and record the current page count.
4. Determine the target: `$ARGUMENTS[1]` pages of main body + references + appendix.

### Step 1: Spacing Knobs (preamble)

Add a clearly commented block of tunable spacing overrides. These override cls defaults without editing the cls file. Place section/subsection spacing in the **preamble** (wrapped in `\makeatletter`/`\makeatother` if using `\z@`). Place lengths that must apply per-page **after `\begin{document}`**.

**Preamble (before `\begin{document}`):**

```latex
%% === SECTION SPACING KNOBS ===
%% Adjust the starred multipliers to taste. cls defaults noted in comments.
\makeatletter
\titlespacing{\section}{\z@}{*2.0}{*1.0}        % cls default: *2.75 / *1.375
\titlespacing{\subsection}{\z@}{*2.0}{*1.0}
\titlespacing{\subsubsection}{\z@}{*2.0}{*1.0}
\titlespacing{\paragraph}{\z@}{*1.0}{0.8em}
\makeatother
%% === END SECTION SPACING ===
```

**After `\begin{document}`:**

```latex
%% === SPACE-SAVING KNOBS (tune as needed) ===
\setlength{\parskip}{0.35\baselineskip}
% Display math vertical spacing
\setlength{\abovedisplayskip}{6pt plus 2pt minus 2pt}
\setlength{\belowdisplayskip}{6pt plus 2pt minus 2pt}
\setlength{\abovedisplayshortskip}{3pt plus 1pt}
\setlength{\belowdisplayshortskip}{3pt plus 1pt}
% Float spacing
\setlength{\textfloatsep}{8pt plus 2pt minus 2pt}
\setlength{\floatsep}{6pt plus 2pt minus 2pt}
\setlength{\intextsep}{6pt plus 2pt minus 2pt}
%% === END KNOBS ===
```

**Important:** Check whether the cls already loads `titlesec`. If not, add `\usepackage{titlesec}` before the spacing block. If the cls uses a different spacing mechanism, adapt accordingly.

### Step 2: Caption Font Size

Add to the preamble (after any existing `\usepackage{caption}` or `\usepackage{subcaption}`):

```latex
\usepackage[font=footnotesize]{caption}
```

If `caption` is already loaded, use `\captionsetup{font=footnotesize}` instead.

### Step 3: Inline Non-Essential Equations

Scan every display equation (`\begin{equation}`, `\begin{align}`, `\[...\]`):

1. Check if the equation has a `\label{...}` that is referenced by `\eqref{...}` or `\ref{...}` elsewhere.
2. Check if the equation is short enough to fit inline (roughly under 60 characters of math).
3. If **both** conditions hold (unreferenced AND short), convert to inline math `$...$` and merge into the surrounding sentence.
4. If referenced but short, consider keeping as display but it's lower priority for inlining.

**Keep as display:** Any equation that is referenced by `\eqref`, is long/multi-line, or is a key result (theorems, main objective).

Present the candidate list to the user before making changes if more than 3 equations are affected.

### Step 4: Remove Empty Subsections

Find subsections that contain no prose — only a float (algorithm, figure, table) immediately follows the heading. For each:

1. Delete the `\subsection{...}` line.
2. Add a bridging sentence at the end of the preceding subsection (e.g., "Algorithm~\ref{alg:X} summarizes the procedure.").
3. The float itself stays — it just no longer has its own subsection.

### Step 5: Move Proofs to Appendix

For each `\begin{proof}...\end{proof}` in the main text:

1. Create (or extend) an appendix section: `\section{Proofs}\label{app:proofs}`.
2. Move the proof body there, keeping the theorem/proposition statement in the main text.
3. Replace the proof in the main text with a note: "\textit{Proof.} See Appendix~\ref{app:proofs}. \qed"
4. Add a sentence in the theory/method section intro: "All proofs are deferred to Appendix~\ref{app:proofs}."

### Step 6: Triage Experiments to Appendix

Identify experimental content that can move to supplementary material. Candidates (in order of priority):

1. **Large detailed tables** that are summarized by a compact table or figure already in the main text.
2. **Confirmatory ablation figures** (e.g., "wrong edges hurt" or "ALM converges") that show expected/unsurprising results.
3. **Per-dataset breakdowns** when a summary table already covers the key finding.

**Keep in main paper:**
- The primary results table/figure for each experiment tier
- Novel or surprising ablation results
- Any figure/table directly referenced in the abstract or introduction

For each moved item:
1. Move the full `figure*` / `table*` / `figure` / `table` environment to an appendix section.
2. Add a forward reference in the main text: "(see Table/Figure~\ref{...} in Appendix~\ref{app:...})".
3. Create appropriate appendix subsections with labels.

### Step 7: Shrink Tables

For every table in the paper (main text and appendix):

1. If using `\small`, switch to `\footnotesize`.
2. If the table overflows column width, reduce `\tabcolsep`:
   ```latex
   {\setlength{\tabcolsep}{2.5pt}
   \begin{tabular}{@{} l c c c @{}}
   ...
   \end{tabular}}
   ```
3. Use `@{}` on the outer columns to remove edge padding.
4. For very wide tables, consider `\resizebox{\linewidth}{!}{...}` as a last resort.

### Step 8: Fix Overfull Boxes

Compile and check for overfull `\hbox` warnings. For each:

**Equations:**
- If overflow > 5pt: convert `equation` → `multline` with a line break at a natural operator (+, -, =).
- If overflow is small (< 5pt): try `\tfrac` instead of `\frac`, or `\,` → nothing, or `\left/\right` → `\bigl/\bigr`.
- For inline math overflow: break the sentence to allow a line break, or use `\allowbreak`.

**Tables:**
- Reduce `\tabcolsep`, add `@{}`, or use `\resizebox`.

**Text:**
- Add `\sloppy` locally or `\allowbreak` / `\-` at specific words.
- Avoid global `\sloppy` — it makes all paragraphs look bad.

### Step 9: Shrink Figures

For figures with excessive whitespace or margins:

1. Check the source plotting script (Python/matplotlib, R/ggplot, etc.).
2. Reduce `figsize` to match the actual display width (single column ≈ 3.3in, double column ≈ 7in).
3. Use `tight_layout(pad=0.3)` and `savefig(..., bbox_inches="tight", pad_inches=0.02)` in matplotlib.
4. Reduce font sizes in plots to 7–8pt for labels, 6pt for tick labels and legends.
5. In the `.tex` file, adjust `width=` in `\includegraphics` to avoid scaling up small figures.

### Step 10: Final Consistency Check

After all edits:

1. **Compile twice** (`pdflatex` × 2) and verify no errors.
2. **Check references:** `grep '??' *.log` — all `\ref`, `\eqref`, `\cite` must resolve.
3. **Check labels:** Every `\label{...}` should have a corresponding `\ref{...}` or `\eqref{...}`, and vice versa.
4. **Narrative consistency:**
   - Abstract claims match experimental results.
   - Introduction promises match what's delivered.
   - Conclusion reflects actual findings (wins AND limitations).
   - Forward references to appendix are correct (label names, content descriptions).
5. **Page count:** Report final page breakdown (main body / references / appendix).

### Step 11: Report to User

Summarize:
1. **Starting page count** → **Final page count** (and breakdown).
2. **What was done** (bullet list of major changes).
3. **What was moved** to appendix.
4. **Remaining overfull warnings** (if any).
5. **Suggestions for further cuts** if still over the limit — e.g., which paragraphs could be trimmed, which figures could be combined, text that repeats itself.

## Important Principles

- **Never delete content without a trace.** Move to appendix rather than removing. The user's work is valuable.
- **Preserve scientific accuracy.** Space optimization must not change the meaning of claims or hide negative results.
- **Knobs before cuts.** Always try spacing adjustments first — they're reversible and affect the whole document uniformly.
- **Compile often.** Check page count after each major step to know when you've hit the target.
- **Respect the cls.** Override spacing via documented LaTeX mechanisms, never edit the cls file directly.
- **Flag trade-offs.** If a change saves space but hurts readability (e.g., very aggressive `\parskip`), note it so the user can decide.
- **`\makeatletter` is required** when using internal LaTeX registers like `\z@` outside of cls/sty files. Always wrap such commands in `\makeatletter`/`\makeatother`.
- **`\titlespacing` must go in the preamble** (before `\begin{document}`), not after it. Other `\setlength` commands for skip/float spacing can go after `\begin{document}`.
- **Two-column overflow is common.** Column width is roughly half the text width, so equations and tables that look fine in single-column will often overflow. Always check after editing.
