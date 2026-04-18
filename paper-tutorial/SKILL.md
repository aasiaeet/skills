---
name: paper-tutorial
description: Generate a Beamer slide deck that explains a research paper — its intuition, formulation, theory, and results. Shorter and more focused than mini-course (skips trivial background). Invoke with the paper directory path.
argument-hint: <paper-directory>
---

# Skill: `paper-tutorial` — Presentation Explaining a Research Paper

## What This Is

A workflow that reads a research paper (PDF) and produces a self-contained
LaTeX Beamer slide deck that explains the paper's key ideas. The goal is to
help the reviewer (Amir) deeply understand the paper's intuition, problem
formulation, theoretical results, and experimental findings.

Unlike `mini-course` (which produces 100-200 page comprehensive background
courses), this skill produces a focused 30-80 slide presentation that:
- **Skips trivial background** a CS/statistics researcher already knows
- **Focuses on the paper's specific contributions** and how they work
- **Builds intuition** before diving into formalism
- **Unpacks the theory** — restates theorems with plain-English interpretation
- **Summarizes results** — what worked, what didn't, and why

## How to Use It

```
/paper-tutorial <paper-directory>
```

The directory should contain:
- A PDF of the paper
- Optionally: supplementary material

---

## Phase 0: Read the Paper

### 0a. Read the entire paper

Read the full PDF carefully. Extract:

1. **Title and authors**
2. **Problem statement** — what problem, why it matters
3. **Key contribution(s)** — the 1-3 things the paper claims as novel
4. **Technical approach** — the method/algorithm/framework
5. **Theoretical results** — theorems, lemmas, key bounds or guarantees
6. **Experimental setup** — datasets, baselines, metrics
7. **Main results** — key numbers, takeaways from tables/figures
8. **Assumptions and limitations** — what the paper assumes, where it breaks

### 0b. Identify what needs explaining vs. what can be assumed

The audience is Amir — a CS/statistics professor. You can assume knowledge of:
- Standard probability, linear algebra, optimization
- Common ML frameworks (SGD, neural networks, RL basics, bandits)
- Standard statistical concepts (hypothesis testing, regression, Bayesian
  inference)
- Graph theory basics, combinatorial optimization basics

You should NOT skip:
- The paper's specific problem formulation (even if the general area is known)
- Novel definitions or notation introduced by the paper
- Non-obvious connections between known concepts
- Domain-specific setup (e.g., influence maximization models, fairness
  definitions) that the paper builds on
- Any concept that is essential to understanding the paper's contribution

### 0c. Plan the presentation structure

Draft a slide outline. Typical structure:

1. **Title + Paper Metadata** (1 slide)
2. **Motivation & Problem** (3-5 slides): Why does this problem matter?
   What is the gap in existing work?
3. **Problem Formulation** (3-6 slides): Formal setup, notation, objective
   function. Build from intuition to formalism.
4. **Key Idea / Approach** (5-10 slides): The core methodological
   contribution. How does the algorithm/method work? What is the key insight?
5. **Theory** (3-8 slides): Main theoretical results. State each theorem,
   explain what it means in plain English, discuss tightness/implications.
6. **Experiments & Results** (5-10 slides): What was tested, key findings,
   tables/figures recreated or summarized.
7. **Discussion** (2-3 slides): Limitations, open questions, connections to
   broader literature.

Present the outline to the user and ask for approval before proceeding.

---

## Phase 1: Create the LaTeX Skeleton

### 1a. Create directory structure

```
<paper-directory>/tutorial/
├── tutorial_slides.tex    (main file)
├── figures/               (for TikZ exports or referenced figures)
└── ai_image_prompts.md    (optional, if complex diagrams needed)
```

### 1b. Write the main file

Use this EXACT preamble (matching the mini-course Asiaee style):

```latex
% Tutorial: [Paper Title]
% Beamer slide deck explaining the paper
%
% Build: lualatex tutorial_slides.tex (twice for TOC)

\documentclass[aspectratio=169, 11pt]{beamer}

% --- Theme (Madrid + whale, Asiaee style) ---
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
\usepackage{amsmath, amssymb, amsthm}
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
\usepackage{algorithm}
\usepackage{algorithmic}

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

% Compact itemize
\newenvironment{tightitemize}{%
  \begin{itemize}\setlength{\itemsep}{2pt}\setlength{\parskip}{0pt}%
}{%
  \end{itemize}%
}

% --- Box Environments ---
\newenvironment{keyresult}{%
  \begin{beamercolorbox}[rounded=true,shadow=true,sep=6pt]{block body}%
}{%
  \end{beamercolorbox}%
}

\newcommand{\insightbox}[1]{%
  \begin{center}
  \colorbox{lightyellow}{\parbox{0.85\textwidth}{\centering #1}}
  \end{center}
}

\newcommand{\takeawaybox}[1]{%
  \begin{center}
  \colorbox{lightblue}{\parbox{0.85\textwidth}{\centering #1}}
  \end{center}
}

% "What This Means" box — plain-English interpretation of formal results
\newcommand{\interpretbox}[1]{%
  \begin{center}
  \colorbox{lightgreen}{\parbox{0.88\textwidth}{%
    \textbf{\color{darkgreen}What This Means:} #1}}
  \end{center}
}

% "Key Assumption" box — highlights critical assumptions
\newcommand{\assumptionbox}[1]{%
  \begin{center}
  \colorbox{lightred}{\parbox{0.88\textwidth}{%
    \textbf{\color{darkred}Key Assumption:} #1}}
  \end{center}
}

% Highlight box
\newcommand{\hlbox}[1]{%
  \begin{center}
  \fcolorbox{accentblue}{lightbg}{\parbox{0.85\textwidth}{\centering #1}}
  \end{center}
}

% --- Paper-specific macros ---
% (Add notation macros matching the paper here)

% --- Metadata ---
\title[SHORT TITLE]{FULL PAPER TITLE}
\subtitle{Paper Tutorial}
\author[Asiaee]{Amir Asiaee}
\institute{Paper Review Notes}
\date{\today}

\begin{document}
\maketitle

\begin{frame}{Outline}
  \tableofcontents
\end{frame}

% --- Section inputs ---
% \input{...} or inline sections

\begin{frame}{}
  \centering
  \vfill
  {\Huge\bfseries Summary \& Discussion}\\[1em]
  {\large Key Takeaways and Open Questions}
  \vfill
\end{frame}

\end{document}
```

---

## Phase 2: Write the Slides

### Content principles

#### 1. Intuition first, then formalism

For every key concept in the paper:
1. **Plain-English intuition** (1-3 sentences or a diagram)
2. **Formal definition/theorem** in a `block` environment
3. **`\interpretbox{}`** explaining what the formal result means practically

Example:
```latex
\begin{frame}{Submodularity of Influence}
  \textbf{Intuition:} Adding a seed node to a small seed set gives you more
  ``bang for your buck'' than adding it to a large seed set. There are
  diminishing returns.

  \begin{block}{Definition (Submodularity)}
    $f: 2^V \to \mathbb{R}$ is submodular if for all $A \subseteq B \subseteq V$
    and $v \notin B$:
    \[
      f(A \cup \{v\}) - f(A) \;\geq\; f(B \cup \{v\}) - f(B)
    \]
  \end{block}

  \interpretbox{The marginal gain of adding node $v$ decreases as the seed
  set grows. This is what makes greedy algorithms work with provable
  $(1 - 1/e)$ guarantees.}
\end{frame}
```

#### 2. Unpack theorems carefully

For every theorem/lemma in the paper:
1. **State the theorem** formally (matching the paper's notation)
2. **Explain each term** — what does each symbol mean here?
3. **Interpret the result** — what does this guarantee? When is it tight?
   When does it break?
4. **Discuss assumptions** — use `\assumptionbox{}` for critical ones

#### 3. Recreate key results as clean tables/figures

When the paper has important experimental results:
- Recreate key tables using `booktabs` with the most important rows/columns
- Use `pgfplots` or TikZ to sketch key trends from figures
- Highlight the paper's method vs. baselines
- Add a `\takeawaybox{}` summarizing the result

#### 4. Algorithm walkthroughs

If the paper proposes an algorithm:
- Present it using the `algorithm` + `algorithmic` environments
- Follow with a step-by-step walkthrough on a small example
- Use TikZ to illustrate the algorithm's execution if helpful

#### 5. Use TikZ liberally

Create TikZ diagrams for:
- The overall problem setup / pipeline
- Key conceptual comparisons (e.g., their approach vs. baselines)
- Proof sketches (high-level proof structure)
- Algorithm flow

#### 6. Critical perspective slides

Include 1-2 slides near the end with your own critical assessment:
```latex
\begin{frame}{Critical Assessment}
  \begin{columns}
    \begin{column}{0.48\textwidth}
      \textbf{\color{darkgreen}Strengths}
      \begin{tightitemize}
        \item ...
        \item ...
      \end{tightitemize}
    \end{column}
    \begin{column}{0.48\textwidth}
      \textbf{\color{darkred}Limitations}
      \begin{tightitemize}
        \item ...
        \item ...
      \end{tightitemize}
    \end{column}
  \end{columns}
\end{frame}
```

### Color readability rules

(Same as mini-course) Never use `darkblue` or `darkred` text on dark
backgrounds (whale theme uses navy for section title pages and block
titles). Use `warnred` or `skyblue` for text on dark backgrounds.

### Size target

- **30-80 slides** total (not 100-200 like mini-course)
- Focus on depth of the paper's contributions, not breadth of background
- One concept per frame — don't cram
- Skip background the audience already knows (standard definitions,
  well-known theorems) — at most reference them briefly

---

## Phase 3: Compile and Verify

1. Run `lualatex` twice in the tutorial directory
2. Fix any compilation errors
3. Verify:
   - TOC shows all sections
   - TikZ diagrams render
   - Tables are readable
   - Math is correct
   - No overfull hbox warnings in critical places
4. Report final slide count

---

## Phase 4: Present to the User

After compilation, report:
1. **Slide count** and section breakdown
2. **Key insights** you gained from making the tutorial
3. **Any parts of the paper you found unclear** (these may inform the review)
4. **Path to the compiled PDF**

---

## Important Principles

### Voice and audience
- Write as Amir teaching himself / his students about this paper
- First person is fine ("Let's see why this bound is tight...")
- The slides should be self-contained — no "as discussed in our conversation"
- Assume a strong CS/statistics background but NOT familiarity with this
  specific paper or subfield

### Depth calibration
- **Known background**: Skip or reference in one bullet ("Recall that
  submodular maximization admits a $(1-1/e)$ greedy approximation")
- **Paper-specific setup**: Teach carefully with full notation
- **Core contribution**: Maximum depth — unpack every detail
- **Experiments**: Summarize key findings, don't reproduce every number

### Notation
- Match the paper's notation exactly (define macros in preamble)
- If the paper's notation is inconsistent, pick the better version and
  note the discrepancy
- Define every symbol when first used in the slides

### What NOT to do
- Don't reproduce the entire paper verbatim — synthesize and explain
- Don't include 50 slides of basic probability/linear algebra background
- Don't skip the theory — even if complex, break it down
- Don't editorialize excessively in the main body — save criticism for
  the assessment slides at the end
- Don't include AI image prompts unless there are genuinely complex
  diagrams that TikZ cannot handle
