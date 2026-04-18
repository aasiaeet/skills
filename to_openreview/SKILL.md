---
name: to_openreview
description: Extract title, keywords, TL;DR, and abstract from a LaTeX paper, formatted for copy-pasting into OpenReview submission forms. Converts LaTeX math to MathJax with double-escaped backslashes.
argument-hint: <paper-directory>
---

# To OpenReview

Extract submission metadata from a LaTeX paper and format it for copy-pasting into OpenReview's submission form.

## Input

- `$ARGUMENTS[0]`: Path to the paper directory (e.g., `doc/`, or an absolute path)
- Find the main `.tex` file in that directory

## Workflow

### Step 1: Read the .tex file

Read the full `.tex` file. Extract:
- **Title** from `\title{...}`
- **Abstract** from `\begin{abstract}...\end{abstract}`
- **Paper topic/content** (skim the section headings, intro, and experiments to understand the paper)
- **Preamble macros** from `\newcommand`, `\def`, `\DeclareMathOperator`, etc.

### Step 2: Format each field

#### Title
- Strip all LaTeX commands: `\textbf{X}` -> `X`, `\emph{X}` -> `X`
- Inline math: `$X$` -> keep as-is (OpenReview renders MathJax in title)
- Remove `\\`, `~`, `\,` and other spacing commands
- Output as plain text

#### Keywords
- Extract 5-8 comma-separated keywords that capture the paper's core topics
- Use lowercase except for proper nouns/acronyms
- Prioritize terms a reviewer would search for
- Format: `keyword1, keyword2, keyword3, ...`

#### TL;DR (One-sentence summary)
- One sentence, max ~150 characters
- Should be punchy and accessible -- imagine a busy reviewer skimming a list
- No math, no citations, no jargon that requires context
- Style: "[Method/Framework] does [what] for [domain/problem], achieving [key result]."

#### Abstract (OpenReview MathJax format)
Apply these conversions to the LaTeX abstract:

1. **Math delimiters**: `$...$` -> `$...$` (keep as-is; OpenReview renders MathJax)
2. **Backslash escaping inside math**: Every `\` inside math environments must be doubled:
   - `$\alpha$` -> `$\\alpha$`
   - `$\mathbb{R}$` -> `$\\mathbb{R}$`
   - `$\ge$` -> `$\\ge$`
   - `$\sim\!100$` -> `$\\sim\\!100$`
   - `$\E[X]$` -> `$\\E[X]$` (or `$\\mathbb{E}[X]$` if `\E` is a custom macro -- expand it)
3. **Display math**: `\[...\]` or `$$...$$` -> `$$...$$` with doubled backslashes inside
4. **Text formatting**: `\textbf{X}` -> `**X**`, `\emph{X}` or `\textit{X}` -> `*X*`
5. **Citations**: `\citep{key}` or `\citet{key}` -> remove entirely, or replace with `(Author, Year)` if critical to meaning
6. **Custom macros**: Expand any `\newcommand` / `\def` macros to their definitions before converting. Common ones to watch for:
   - `\cM` -> `\\mathcal{M}`
   - `\cI` -> `\\mathcal{I}`
   - `\E` -> `\\mathbb{E}`
   - `\defeq` -> `\\triangleq` or `\\coloneqq`
   - Check the preamble for the actual definitions
7. **LaTeX-only commands**: Remove `\noindent`, `~`, `\,`, `\!`, `\\`, `\smallskip`, etc.
8. **Tildes**: `~` between words -> regular space
9. **Dashes**: `---` -> em-dash, `--` -> en-dash
10. **Footnotes**: `\footnote{...}` -> drop entirely

### Step 3: Present output

Display the result in clearly labeled, fenced code blocks that the user can copy-paste directly into OpenReview fields:

```
## Title
```
<title text>
```

## Keywords
```
<comma-separated keywords>
```

## TL;DR
```
<one sentence>
```

## Abstract
```
<converted abstract>
```
```

Each block should be independently copy-pasteable with no extra whitespace or formatting artifacts.

### Step 4: Verify

- Confirm no raw single-backslash LaTeX commands remain in the abstract (no `\command` outside `$...$`; inside math all backslashes are doubled)
- Confirm all custom macros from the preamble are expanded
- Confirm math would render correctly in MathJax (mentally parse it)
- Confirm no `\citep`, `\citet`, `\cite` commands remain
- Flag any issues to the user

## Important Notes

- Do NOT change the meaning or content of the abstract -- only convert formatting
- When in doubt about a macro, read the preamble to find its definition
- The abstract should read identically to the PDF version, just in OpenReview-compatible markup
- Keep the abstract as a single block of text (no line breaks mid-paragraph) for clean pasting
