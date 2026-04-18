---
name: mini-course
description: Generate a focused Beamer mini-course slide deck that teaches the background concepts needed for a project or paper. Auto-detects paper vs collaborative project. Invoke with the project directory path.
argument-hint: <project-directory> [--pdf]
---

# Skill: `mini-course` — Focused Background Course for a Project

## What This Is

A workflow that generates a mini-course teaching all background concepts needed
to understand a research project, paper, or collaborative dataset analysis.
The audience is a first-year computer science graduate student.

**Two output modes:**

- **Default (Obsidian markdown):** Linked markdown chapters filed into the
  Obsidian vault at `/fast/vault/research/`. Renders math via MathJax. Browsable
  on desktop and mobile with prev/next navigation. Editable and dynamically
  updated — Obsidian watches the filesystem, so any AI edits appear instantly.

- **PDF mode (`--pdf`):** LaTeX Beamer slide deck compiled to PDF. For
  in-person presentations and sharing with students/collaborators. Output goes
  to `<project-directory>/course/`.

## How to Use It

```
/mini-course <project-directory>            → Obsidian markdown (default)
/mini-course <project-directory> --pdf      → Beamer LaTeX + PDF
```

The AI will examine the project, determine what background is needed, and
produce the course in the appropriate format and location.

---

## Phase 0: Project Discovery and Classification

### 0a. Explore the project directory

Read everything available:
- `.tex` files (papers, drafts)
- `.bib` files (references)
- Data files (`.xlsx`, `.csv`, `.tsv`, `.json`)
- Code files (`.py`, `.R`, `.Rmd`, `.ipynb`)
- READMEs, documentation, lookup tables
- Subdirectory structure and naming

### 0b. Auto-classify the project type

Based on what you find, classify as one of two modes:

**Mode A — Technical Paper**: The directory contains a paper the user is writing
(`.tex` with `\begin{document}`, theorems, proofs, experiments section). The
course teaches the mathematical/statistical/ML background needed to understand
the paper's contributions.

Indicators: `.tex` paper with `\section{Introduction}`, `\theorem`, `\proof`,
`references.bib`, `figures/` with result plots, experiment code.

**Mode B — Collaborative Data Project**: The directory contains data files,
analysis code, and/or reference papers on a domain the user is learning. The
course teaches the domain concepts needed to understand the data and analysis,
using the actual data as running examples.

Indicators: Data files (`.xlsx`, `.csv`), reference PDFs, lookup tables,
analysis scripts, no single authored paper draft.

If ambiguous, default to Mode B (data-centric) since Mode A is a subset.

### 0c. Identify background topics

**For Mode A (Technical Paper):**
1. Read the paper's introduction, related work, and methods sections
2. Identify every concept that a first-year CS grad student might not know:
   - Statistical methods (e.g., Fisher's exact test, FDR correction, Bayesian inference)
   - ML concepts (e.g., kernel methods, attention mechanisms, VAEs)
   - Mathematical frameworks (e.g., differential privacy, optimal transport, causal inference)
   - Domain-specific terms (e.g., HLA alleles, clinical trial phases)
3. Group these into teachable chapters (4-12 chapters typical)
4. Order from foundational to specific, ending with chapters that tie directly
   to the paper's contributions

**For Mode B (Collaborative Data Project):**
1. Read all data files, reference papers (abstracts + methods), and analysis code
2. Identify domain concepts the user needs:
   - Domain vocabulary (e.g., immunology terms, financial instruments)
   - Data encoding conventions (e.g., allele naming, genotype formats)
   - Statistical methods used in the analysis
   - Biological/domain mechanisms referenced in the papers
3. Create a data dictionary chapter early in the course
4. Build chapters that teach concepts with constant reference back to the data
5. End with chapters that synthesize: what the data shows, what the analysis finds

---

## Phase 1: Plan the Course Structure

### 1a. Draft a table of contents

Write a proposed TOC with:
- Chapter titles and 2-3 bullet points per chapter
- Which project files each chapter connects to
- For Mode B: which data columns each chapter explains

### 1b. Present the plan to the user

Before writing any LaTeX, show the user:
1. Detected project type (Mode A or Mode B)
2. Proposed chapter list with brief descriptions
3. Key concepts to be covered
4. Ask if anything should be added, removed, or reordered

Wait for approval before proceeding.

---

## Phase 2: Determine Output Mode and Location

### 2a. Parse the `--pdf` flag

Check if `$ARGUMENTS` contains `--pdf`.

- If `--pdf` is present: **PDF mode** — proceed to Phase 3-PDF below.
- If `--pdf` is absent: **Obsidian mode** (default) — proceed to Phase 3-OBS below.

### 2b. Determine the vault output location (Obsidian mode only)

All courses go to `03-Courses/` in the vault:

```
/fast/vault/research/03-Courses/{descriptive-slug}/
```

Use a descriptive slug: `speciation-background`, `causal-discovery-gnn`,
`smith2026-nonlinear-systems`, etc.

Link the course to relevant projects and/or papers via `projects:` in frontmatter.

---

## Phase 3-OBS: Generate Obsidian Markdown Course (Default)

### 3-OBS-a. Create the directory structure

```
/fast/vault/research/03-Courses/{slug}/
├── _index.md           ← Course overview + TOC
├── 01-{topic}.md       ← Chapter 1
├── 02-{topic}.md       ← Chapter 2
├── ...
├── NN-{topic}.md       ← Final chapter
└── figures/            ← Local images (if any)
```

Create the directory and `figures/` subdirectory.

### 3-OBS-b. Write the course index (`_index.md`)

```yaml
---
type: course
title: "Mini-Course: {Course Title}"
paper: "[[_index]]"
date: {today YYYY-MM-DD}
projects: []             # wikilinks to user's projects this relates to
chapters: N              # total chapter count
tags: [kind/course]
---
```

Body:

```markdown
# Mini-Course: {Course Title}

> Audience: first-year CS graduate student.
> Covers background needed for [[_index|{paper/project title}]].

## Chapters

1. [[01-{topic}|{Chapter 1 Title}]]
2. [[02-{topic}|{Chapter 2 Title}]]
3. [[03-{topic}|{Chapter 3 Title}]]
...

## Learning Path

{Brief description of how chapters build on each other}
```

### 3-OBS-c. Write each chapter

Each chapter is a standalone markdown note. Use this structure:

```yaml
---
type: course-chapter
course: "[[_index]]"
chapter: N
prev: "[[{NN-1}-{prev-topic}]]"    # omit for chapter 1
next: "[[{NN+1}-{next-topic}]]"    # omit for last chapter
tags: [kind/course]
---
```

Body structure:

```markdown
# {Chapter Title}

> [!objective]
> By the end of this chapter you should be able to:
> - {objective 1}
> - {objective 2}

## {Section 1}

{Plain English intuition first, then formalism}

**Definition.** {Formal definition with LaTeX math}

$$
{key equation using $...$ for inline and $$...$$ for display}
$$

> [!example]
> {Worked example with concrete numbers}

## {Section 2}

...

> [!insight]
> {Key intuition or "aha" moment}

## In Our Paper

{How this concept appears in the specific paper/project. Reference
specific sections, theorems, or data columns.}

## Self-Check

1. {Question 1}
2. {Question 2}
3. {Question 3}

---
← [[{prev}|Prev: {title}]] | [[{next}|Next: {title}]] →
```

### Content writing principles for Obsidian mode

All the same principles from the Beamer version apply:

- **Plain English first, then formalism.** Intuition before math.
- **Full mathematical rigor.** Use `$...$` for inline, `$$...$$` for display.
  Obsidian renders these via MathJax.
- **LaTeX math syntax** works in Obsidian. You can use `\begin{aligned}`,
  `\mathbb`, `\text`, `\boldsymbol`, `\operatorname`, matrices, etc. However:
  - Do NOT use `\newcommand` — MathJax in Obsidian does not support preamble
    macros. Spell out commands fully.
  - Do NOT use `align` environment — use `aligned` inside `$$`.
  - Use `\mid` for conditioning, `\perp` for independence.
- **Use Obsidian callouts** instead of Beamer boxes:
  - `> [!objective]` for learning objectives
  - `> [!example]` for worked examples
  - `> [!insight]` for key intuitions (replaces `\insightbox`)
  - `> [!warning]` for common mistakes (replaces `\alertblock`)
  - `> [!note]` for side notes
  - `> [!tip]` for practical tips
  - `> [!abstract]` for takeaways (replaces `\takeawaybox`)
- **Data/paper connection boxes:**
  - `> [!info] In Our Paper` (replaces `\paperbox`)
  - `> [!info] In Our Data` (replaces `\databox`)
- **Tables:** Use standard markdown tables with alignment.
- **Diagrams:** Describe the diagram conceptually or use ASCII art. If a TikZ
  diagram is essential, note it as a figure placeholder: `![[figures/name.png]]`
  and add the TikZ source in `figures/name.tikz` for future rendering.
- **One chapter = one topic.** Don't cram. Each concept gets its own section.
  Prefer more sections over denser sections.

### Chapter ordering

Same as Beamer mode:

**Mode A (Technical Paper):**
1. Broadest background concept → specific prerequisites → methods → contribution area → paper's approach

**Mode B (Data Project):**
1. Domain intro → vocabulary → data dictionary → specific concepts → analysis methods → results

### Size guidelines for Obsidian mode

- Aim for 4-12 chapters
- Each chapter: 500-1500 words (equivalent to 8-15 slides worth of content)
- One concept per major section
- Include all the math — this is for study, not skimming

### 3-OBS-d. Generate TikZ figures

For diagrams that need more than ASCII art or Mermaid — pipeline diagrams,
mathematical illustrations, comparison panels, structured layouts — generate
them as standalone TikZ and compile to PNG.

**For each diagram needed:**

1. **Write a standalone TikZ file** to `figures/{name}.tex`:

   ```latex
   \documentclass[tikz,border=10pt]{standalone}
   \usepackage{amsmath,amssymb}
   \usepackage{tikz}
   \usetikzlibrary{
     shapes.geometric, arrows.meta, positioning, calc,
     decorations.pathreplacing, fit, backgrounds
   }
   % Same color palette as the Beamer course:
   \definecolor{accentblue}{HTML}{003E74}
   \definecolor{protectgreen}{HTML}{27AE60}
   \definecolor{riskred}{HTML}{E74C3C}
   \definecolor{warnyellow}{HTML}{F39C12}
   \definecolor{lightbg}{HTML}{F5F5F5}
   \definecolor{lightblue}{RGB}{224,240,255}
   \definecolor{lightgreen}{RGB}{224,255,224}
   \definecolor{lightyellow}{RGB}{255,255,224}
   \begin{document}
   \begin{tikzpicture}
     % ... diagram content ...
   \end{tikzpicture}
   \end{document}
   ```

   Use the same style conventions as the Beamer version: `rounded corners`,
   `Stealth` arrows, color-coded boxes from the defined palette.

2. **Compile to PDF then convert to PNG:**

   ```bash
   cd figures/
   lualatex {name}.tex
   pdftoppm -png -r 300 -singlefile {name}.pdf {name}
   ```

   This produces `{name}.png` at 300 DPI — crisp on both desktop and mobile.

3. **Reference in the chapter markdown:**

   ```markdown
   ![[figures/{name}.png]]
   ```

4. **Clean up** the intermediate files (`.aux`, `.log`, `.pdf` from TikZ).
   Keep only the `.tex` source and `.png` output:

   ```bash
   rm -f figures/{name}.aux figures/{name}.log figures/{name}.pdf
   ```

**When to use TikZ vs Mermaid vs AI-generated images:**

| Diagram type | Tool |
|---|---|
| Flowcharts, sequences, simple trees | Mermaid (inline in markdown) |
| Mathematical illustrations, annotated equations | TikZ → PNG |
| Pipeline/architecture diagrams with math labels | TikZ → PNG |
| Comparison panels, side-by-side layouts | TikZ → PNG |
| Real-world context, molecular structures | AI image prompt (in `figures/ai_image_prompts.md`) |

**Write `figures/ai_image_prompts.md`** for any figures that need AI-generated
images (same format as the PDF version's Phase 5).

Aim for 3-8 TikZ figures per course. Every concept that benefits from a visual
should have one. The TikZ source files stay in `figures/` so they can be
updated later if the course is revised.

### 3-OBS-e. Update vault cross-references

1. If a paper `_index.md` exists in the same directory, add the minicourse link
   under its "## Related" section.
2. If the `.vault` bridge file was found and the course relates to a user project,
   update that project's `_index.md` → "## Linked Papers" with a link to the
   paper directory.
3. Append to `/fast/vault/research/log.md`:
   ```
   ## [YYYY-MM-DD] course | {paper/project title} | {N}-chapter mini-course created
   ```

### 3-OBS-e. Report to user

Tell the user:
- Where the course was created (full vault path)
- How many chapters
- That they can open it in Obsidian now (it updates in real-time)
- That they can browse it on their phone via Obsidian mobile

**Then STOP.** Do not proceed to the Beamer phases unless `--pdf` was specified.

---

## Phase 3-PDF: Create the LaTeX Skeleton (PDF mode only)

> **This phase and all subsequent phases (4, 5) only execute when `--pdf` is in `$ARGUMENTS`.**

### 3-PDF-a. Create directory structure

```
<project-directory>/course/
├── <course_name>_course.tex    (main file)
├── ch00_data_dictionary.tex    (Mode B only)
├── ch01_<topic>.tex
├── ch02_<topic>.tex
├── ...
├── figures/                    (for AI-generated images)
└── ai_image_prompts.md         (prompts for figures)
```

### 3-PDF-b. Write the main file

Use this EXACT preamble template (do not deviate from the theme/style):

```latex
% [Course Title]: [Subtitle]
% LaTeX Beamer slide deck
%
% Build:  lualatex <name>_course.tex  (twice for TOC)

\documentclass[aspectratio=169, 11pt]{beamer}

% --- Theme (Madrid + whale, Asiaee course style) ---
\usetheme{Madrid}
\usecolortheme{whale}
\setbeamercolor{normal text}{fg=black, bg=white}
\setbeamercolor{background canvas}{parent=normal text}
\setbeamertemplate{navigation symbols}{}
\setbeamertemplate{footline}{%
  \leavevmode%
  \hbox{%
    \begin{beamercolorbox}[wd=.333333\paperwidth,ht=2.25ex,dp=1ex,center]{author in head/foot}%
      \usebeamerfont{author in head/foot}\insertshortauthor
    \end{beamercolorbox}%
    \begin{beamercolorbox}[wd=.333333\paperwidth,ht=2.25ex,dp=1ex,center]{title in head/foot}%
      \usebeamerfont{title in head/foot}\insertshorttitle
    \end{beamercolorbox}%
    \begin{beamercolorbox}[wd=.333333\paperwidth,ht=2.25ex,dp=1ex,right]{date in head/foot}%
      \usebeamerfont{date in head/foot}\insertshortdate{}\hspace*{2em}
      \insertframenumber{} / \inserttotalframenumber\hspace*{2ex}
    \end{beamercolorbox}}%
  \vskip0pt%
}

% --- Section title pages ---
\AtBeginSection[]{
  \begin{frame}
    \vfill
    \centering
    \begin{beamercolorbox}[sep=8pt,center,shadow=true,rounded=true]{title}
      \usebeamerfont{title}\insertsectionhead\par
    \end{beamercolorbox}
    \vfill
  \end{frame}
}

% --- Packages ---
\usepackage{appendixnumberbeamer}
\usepackage{booktabs}
\usepackage{amsmath, amssymb}
\usepackage{mathtools}
\usepackage{tikz}
\usetikzlibrary{
  shapes.geometric,
  shapes.multipart,
  arrows.meta,
  positioning,
  calc,
  decorations.pathreplacing,
  decorations.markings,
  fit,
  backgrounds
}
\usepackage{pgfplots}
\pgfplotsset{compat=1.18}
\usepackage{xcolor}
\usepackage{graphicx}
\usepackage{hyperref}
\usepackage{textcomp}

% --- Colors ---
\definecolor{vandygold}{HTML}{866D4B}
\definecolor{accentblue}{HTML}{003E74}
\definecolor{riskred}{HTML}{E74C3C}
\definecolor{protectgreen}{HTML}{27AE60}
\definecolor{warnyellow}{HTML}{F39C12}
\definecolor{mildgray}{HTML}{7F8C8D}
\definecolor{lightbg}{HTML}{F5F5F5}
\definecolor{darkblue}{RGB}{0,51,102}
\definecolor{darkred}{RGB}{153,0,0}
\definecolor{darkgreen}{RGB}{0,102,51}
\definecolor{warnred}{RGB}{204,51,51}
\definecolor{skyblue}{RGB}{100,180,255}
\definecolor{lightyellow}{RGB}{255,255,224}
\definecolor{lightblue}{RGB}{224,240,255}
\definecolor{lightgreen}{RGB}{224,255,224}
\definecolor{lightred}{RGB}{255,224,224}

% Compact itemize for dense slides
\newenvironment{tightitemize}{%
  \begin{itemize}\setlength{\itemsep}{2pt}\setlength{\parskip}{0pt}%
}{%
  \end{itemize}%
}

% --- Box Environments ---

% Key result box (rounded shadow)
\newenvironment{keyresult}{%
  \begin{beamercolorbox}[rounded=true,shadow=true,sep=6pt]{block body}%
}{%
  \end{beamercolorbox}%
}

% Insight box (lightyellow background)
\newcommand{\insightbox}[1]{%
  \begin{center}
  \colorbox{lightyellow}{\parbox{0.85\textwidth}{\centering #1}}
  \end{center}
}

% Takeaway box (lightblue background)
\newcommand{\takeawaybox}[1]{%
  \begin{center}
  \colorbox{lightblue}{\parbox{0.85\textwidth}{\centering #1}}
  \end{center}
}

% "In Our Data/Paper" box (lightgreen background)
\newcommand{\databox}[1]{%
  \begin{center}
  \colorbox{lightgreen}{\parbox{0.88\textwidth}{%
    \textbf{\color{darkgreen}In Our Data:} #1}}
  \end{center}
}

% "In Our Paper" variant (lightgreen background)
\newcommand{\paperbox}[1]{%
  \begin{center}
  \colorbox{lightgreen}{\parbox{0.88\textwidth}{%
    \textbf{\color{darkgreen}In Our Paper:} #1}}
  \end{center}
}

% Highlight box
\newcommand{\hlbox}[1]{%
  \begin{center}
  \fcolorbox{accentblue}{lightbg}{\parbox{0.85\textwidth}{\centering #1}}
  \end{center}
}

% --- Metadata ---
\title[SHORT TITLE]{FULL TITLE}
\subtitle{SUBTITLE}
\author[Asiaee]{Amir Asiaee}
\institute{Vanderbilt University Medical Center}
\date{YEAR}

\begin{document}
\maketitle

\begin{frame}{Course Overview}
  \tableofcontents
\end{frame}

% --- Chapter inputs ---
\input{ch01_topic}
% ... one \input per chapter ...

\begin{frame}{}
  \centering
  \vfill
  {\Huge\bfseries Thank You}\\[1em]
  {\large Questions?}
  \vfill
\end{frame}

\end{document}
```

### 3-PDF-c. Add domain-specific commands

If the project domain uses recurring notation, define `\newcommand` macros in
the preamble. Examples from prior courses:

```latex
% Biology domain
\newcommand{\hla}[1]{\texttt{HLA-#1}}
\newcommand{\gene}[1]{\textit{#1}}
\newcommand{\protein}[1]{\textsf{#1}}

% Statistics domain
\newcommand{\E}{\mathbb{E}}
\newcommand{\Var}{\mathrm{Var}}
\newcommand{\Prob}{\mathbb{P}}
\newcommand{\ind}{\perp\!\!\!\perp}

% ML domain
\newcommand{\loss}{\mathcal{L}}
\newcommand{\param}{\boldsymbol{\theta}}
```

Choose macros appropriate to the project. Be consistent.

---

## Phase 4-PDF: Write the Chapter Files (PDF mode only)

### Mandatory elements per chapter

Every chapter file MUST contain:

1. **`\section{Chapter Title}`** (first line after comment header)

2. **Learning Objectives frame** (first content frame):
   ```latex
   \begin{frame}{Learning Objectives (Chapter N)}
     By the end you should be able to:
     \begin{itemize}
       \item ...
       \item ...
     \end{itemize}
   \end{frame}
   ```

3. **Content frames** following these principles (detailed below)

4. **Self-Check frame** (near the end):
   ```latex
   \begin{frame}{Quick Self-Check (Chapter N)}
   \begin{exampleblock}{Self-Check}
     Answer in one line each:
     \begin{enumerate}
       \item ...
     \end{enumerate}
   \end{exampleblock}
   \end{frame}
   ```

5. **"In Our Data" or "In Our Paper" frame** (Mode B or Mode A respectively):
   - Mode B: use `\databox{...}` to connect concepts to specific data columns
   - Mode A: use `\paperbox{...}` to connect concepts to specific paper sections

6. **"Where We Go Next" frame** (last frame, except final chapter)

### Content writing principles

#### Plain English first, then formalism

For every concept:
1. Start with a plain-English intuition or analogy (1-3 sentences)
2. Then give the formal definition in a `\begin{block}` or `\begin{definition}` environment
3. If mathematical, give the full formula with all notation defined
4. Then show a concrete example

#### Mathematical rigor (Mode A especially)

When the concept is mathematical, statistical, or data-science related:
- Write the full formal definition with proper notation
- Use `align` or `equation` environments, not inline math for important formulas
- Define every symbol when first introduced
- Use consistent notation throughout (define in preamble macros)
- Include the key theorem statement if relevant
- Show a worked example with actual numbers

Example pattern:
```latex
\begin{frame}{Differential Privacy (Formal Definition)}
  Intuition: adding randomness to query answers so that the output
  looks almost the same whether or not any single person is in the database.

  \begin{block}{Definition ($\varepsilon$-Differential Privacy)}
    A randomized mechanism $\mathcal{M}: \mathcal{X}^n \to \mathcal{Y}$
    satisfies $\varepsilon$-differential privacy if for all neighbouring
    datasets $D, D'$ differing in one record, and all $S \subseteq \mathcal{Y}$:
    \[
      \Prob[\mathcal{M}(D) \in S]
      \;\leq\;
      e^{\varepsilon} \cdot \Prob[\mathcal{M}(D') \in S]
    \]
  \end{block}

  \paperbox{Our paper uses $\varepsilon = 1.0$ with the Laplace mechanism
  (Section~3.2). The privacy budget is split across $k = 5$ queries
  via basic composition (Theorem~2).}
\end{frame}
```

#### Data-centric examples (Mode B especially)

When the project has data files, constantly tie concepts back:
- Reference specific column names, value formats, and sample rows
- Use `\databox{...}` green boxes to bridge theory and data
- Show "worked examples" using actual values from the spreadsheet
- Explain data encoding conventions in detail

Example pattern:
```latex
\begin{frame}{In Our Data: Reading HLA Column Values}
  Open the spreadsheet: columns \texttt{HLA-B Allele 1} and \texttt{HLA-B Allele 2}.

  \begin{exampleblock}{Worked Example}
    Row 1 might show: \\
    \texttt{HLA-B Allele 1} = \allele{44:03:01G} \quad
    \texttt{HLA-B Allele 2} = \allele{81:01:01G}
  \end{exampleblock}

  \databox{This person is heterozygous at HLA-B. They carry one copy of
  B*44:03 and one of B*81:01.}
\end{frame}
```

#### TikZ diagrams

Use TikZ for:
- Process/pipeline diagrams
- Comparison diagrams (side-by-side panels)
- Decision diagrams
- Schematic illustrations of structures

Follow the style conventions from the template: `rounded corners`, `Stealth`
arrows, color-coded boxes using the defined palette. Keep diagrams readable at
presentation size.

#### Tables

- Use `booktabs` (`\toprule`, `\midrule`, `\bottomrule`) — never `\hline`
- Use `\footnotesize` or `\scriptsize` for dense tables
- Center tables with `\begin{center}...\end{center}`
- Use `p{Xcm}` columns for text wrapping when content is long
- For comparison tables, include both conceptual and concrete columns

#### Box usage guide

| Box | When to use |
|-----|-------------|
| `\begin{block}{Title}` | Definitions, formal statements |
| `\begin{alertblock}{Title}` | Warnings, common confusions, failure modes |
| `\begin{exampleblock}{Title}` | Self-checks, worked examples |
| `\insightbox{...}` | Key intuitions, "aha" moments |
| `\takeawaybox{...}` | Chapter-level takeaways |
| `\databox{...}` | Mode B: connecting to data columns |
| `\paperbox{...}` | Mode A: connecting to paper sections |
| `\hlbox{...}` | Highlighted summary statements |
| `\begin{keyresult}` | Major findings or results |

#### Color readability on dark backgrounds

The whale theme uses dark blue backgrounds in several Beamer elements (section
title pages, `block title` boxes, footline). **Never use `darkblue` or
`darkred` text inside or on top of these dark-background elements**—both are
nearly invisible against navy.

Rules:
- Use `\color{warnred}` (bright red) for emphasis text that may land on a dark
  background.
- If you need two contrasting colors on a dark background, use `\color{skyblue}`
  for one and `\color{warnred}` for the other.
- `darkgreen`, `darkblue`, and `darkred` are fine on **light** backgrounds
  (`lightyellow`, `lightblue`, `lightgreen`, `lightred`, `lightbg`, white).
- When in doubt, test: if the background RGB is below ~(100,100,100), only use
  white, `warnred`, `skyblue`, or other bright/light colors for text.

### Data Dictionary chapter (Mode B only)

If the project has data files, create `ch00_data_dictionary.tex` as an early
chapter (placed right after the introductory concepts). This chapter must:

1. Show dataset dimensions (rows, columns, cases, controls or equivalent)
2. Walk through every column group with:
   - Column names and their meaning
   - Data types and encoding conventions
   - Special values (missing codes, suffixes, conventions)
   - How heterozygous/multi-valued entries are handled
3. Provide a summary table at the end
4. Flag any data quality issues found during exploration

### Chapter ordering

**Mode A (Technical Paper):**
1. Broadest background concept
2. More specific prerequisites
3. Statistical/ML methods used
4. The specific technical contribution area
5. The paper's approach and results (final chapter)

**Mode B (Collaborative Data Project):**
1. Domain introduction (what is this field about?)
2. Domain vocabulary and conventions
3. Data dictionary (the actual dataset)
4-N. Specific concepts, each tied to data columns
N+1. Analysis methods used
N+2. Results and interpretation (final chapter)

---

## Phase 5-PDF: Write AI Image Prompts (PDF mode only)

Create `ai_image_prompts.md` in the course directory with prompts for
AI-generated scientific illustrations. Follow this format:

```markdown
# AI Image Generation Prompts for [Course Name]

**Style guidelines for all images:**
- Clean scientific illustration style (textbook quality)
- White or very light gray background
- No watermarks or text overlays (labels will be added in LaTeX)
- High resolution (at least 2000x1500px)
- Consistent color palette across all images
- Semi-realistic but simplified (not photorealistic, not cartoon)

---

## Image N: [Title]

**Target slide:** Chapter X ([slide name])
**Filename:** `figures/[name].png`

**Prompt:**
[Detailed prompt for image generation AI]

**Key features to verify:**
- [Checklist item 1]
- [Checklist item 2]

---
```

Generate 5-10 image prompts for the most important concepts that benefit from
visual illustration beyond what TikZ can produce. Focus on:
- Molecular/structural visualizations (biology projects)
- Conceptual diagrams too complex for TikZ
- Real-world context illustrations (e.g., clinical scenarios)

---

## Phase 6-PDF: Compile and Verify (PDF mode only)

1. Run `lualatex` twice (for TOC) in the course directory
2. Fix any compilation errors
3. Verify the PDF looks correct:
   - TOC shows all chapters
   - Section title pages appear
   - Tables are readable (no overflow, no blue background issues)
   - TikZ diagrams render
   - Figures are included (if available)
4. Report final slide count and any issues

---

## Important Principles

### Voice and audience
- Write as if YOU (Amir Asiaee) are teaching this course to your students
- First person is fine ("We'll see in Chapter 4 that...")
- Address the reader directly ("By now you should be able to...")
- Target: first-year CS graduate student. Define terms. Give intuition.
  Assume solid math/programming background but NOT domain expertise.

### Depth calibration
- **Background concepts**: Teach at textbook level. Full definitions,
  theorems, proofs if relevant. Rich mathematical formulation.
- **Domain concepts**: Teach at "enough to read the papers" level.
  Focus on vocabulary, mental models, and practical interpretation.
- **Project-specific concepts**: Teach deeply. These are what the
  reader needs to actually work on the project.

### Notation consistency
- Define all notation in the first chapter where it appears
- Reuse notation consistently across chapters
- If the paper/project uses specific notation, match it exactly
- For mathematical concepts, include both the formula and a
  "how to read this" sentence

### Shareability
- The slides should be self-contained: no references to "our conversation"
  or "the AI" or "Claude." They read as authored teaching material.
- Every slide should make sense without external context
- Use proper citations when referencing specific papers

### Size guidelines
- Aim for 100-300 slides total (8-15 per chapter is typical)
- Each concept gets its own frame (don't cram)
- Prefer more slides over denser slides
- One TikZ diagram per frame maximum

---

## What This Skill Produces

### Obsidian mode (default)

1. `/fast/vault/research/03-Courses/{slug}/_index.md` — Course overview + TOC
2. `/fast/vault/research/03-Courses/{slug}/NN-{topic}.md` — One file per chapter (4-12 chapters)
3. `/fast/vault/research/03-Courses/{slug}/figures/*.png` — TikZ diagrams compiled to PNG (300 DPI)
4. `/fast/vault/research/03-Courses/{slug}/figures/*.tex` — TikZ source files (for future edits)
5. `/fast/vault/research/03-Courses/{slug}/figures/ai_image_prompts.md` — Prompts for AI-generated images
6. Updated cross-references in relevant project `_index.md`
7. Entry in vault `log.md`

The course is immediately visible in Obsidian. Edits to any chapter file
appear in real-time — Obsidian watches the filesystem. The user can browse
chapters on desktop or phone via prev/next links, with full MathJax rendering.

If you later update a chapter (e.g., the user says "expand the section on
message passing in chapter 3"), just edit the file in place. Obsidian will
show the change instantly.

### PDF mode (`--pdf`)

1. `course/<name>_course.tex` — Main Beamer file with preamble and chapter inputs
2. `course/ch*.tex` — One file per chapter (4-12 chapters)
3. `course/ai_image_prompts.md` — Prompts for generating scientific illustrations
4. `course/figures/` — Directory for generated images
5. A compiled PDF (if lualatex is available)
