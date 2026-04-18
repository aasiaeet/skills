---
name: review-paper
description: Peer-review a research paper (PDF). Produces three markdown files — private notes, a locally-readable review, and a copy-pastable OpenReview review. Covers summary, strengths, weaknesses, questions, minor issues, and constructive feedback. Invoke with the paper directory path.
argument-hint: <paper-directory>
---

# Skill: `review-paper` — Structured Peer Review of a Research Paper

## What This Is

A workflow that reads a research paper (PDF), performs a rigorous but fair
peer review, and produces three markdown files:

1. **`private_notes.md`** — Detailed personal notes for the reviewer (Amir).
   Contains deep analysis, speculative concerns, cross-references to related
   work, and raw observations that may not belong in the official review.
2. **`review_local.md`** — A polished, structured review using standard LaTeX
   math (`$\alpha$` with single backslash) that renders correctly in local
   markdown editors (VS Code, Obsidian, Typora, etc.). This is the reviewer's
   reading copy.
3. **`review_openreview.md`** — The exact same review content as
   `review_local.md`, but with all math double-escaped for OpenReview's
   MathJax rendering (`$\\alpha$`). This file is for direct copy-paste into
   OpenReview (or similar platforms like CMT, HotCRP).

**`review_local.md` and `review_openreview.md` MUST mirror each other
exactly in text content.** The only difference is the math escaping.

The review is critical but constructive and fair — never dismissive or harsh.

## How to Use It

```
/review-paper <paper-directory>
```

The directory should contain:
- A PDF of the paper (the primary input)
- Optionally: supplementary material (appendix PDF, code archive, etc.)

---

## OpenReview Formatting Rules

All math in `review_openreview.md` MUST follow these rules for correct
rendering when pasted into OpenReview:

1. **Inline math**: `$...$` — e.g., `$\\alpha$`
2. **Display math**: `$$...$$` — e.g., `$$\\sum_{i=1}^{n} x_i$$`
3. **Double-escape all backslashes inside math**: Every `\` becomes `\\`
   - `$\alpha$` → WRONG. `$\\alpha$` → CORRECT
   - `$\mathbb{E}[X]$` → WRONG. `$\\mathbb{E}[X]$` → CORRECT
   - `$\frac{a}{b}$` → WRONG. `$\\frac{a}{b}$` → CORRECT
4. **Underscores at word boundaries**: Escape with `\_` outside math
5. **No `\emph`, `\textbf`, or text-mode LaTeX**: Use markdown `*italic*`,
   `**bold**` instead — MathJax only supports math-mode macros
6. **No images or inline HTML**: OpenReview follows CommonMark minus these
7. **Supported markdown**: Headers (`##`), bold, italic, ordered/unordered
   lists, tables, code blocks, links — all per CommonMark 0.29

In `private_notes.md` and `review_local.md`, use standard LaTeX math
(`$\alpha$` with single backslash) since these files are for local reading
only.

---

## Phase 0: Read the Paper

### 0a. Inventory the directory

1. Find the PDF file(s) in the paper directory.
2. Note any supplementary material (appendix, code, data).

### 0b. Read the paper thoroughly

Read the entire PDF. As you read, take structured notes on:

1. **Metadata**: Title, authors (if not blind), venue (if stated), page count.
2. **Problem statement**: What problem does the paper address? Is it clearly
   defined?
3. **Contributions**: What does the paper claim to contribute? (list them)
4. **Methodology**: What approach do they take? Is it novel or incremental?
5. **Theory**: Are there formal results (theorems, lemmas)? Are proofs
   provided or deferred? Do the proof sketches make sense?
6. **Experiments**: What datasets, baselines, and metrics? Are experiments
   sufficient to support the claims?
7. **Writing quality**: Clarity, organization, notation consistency.
8. **Related work**: Is it thorough? Are key references missing?

### 0c. Read supplementary material (if present)

If an appendix or supplementary PDF is available, read it. Note:
- Whether proofs are complete and correct
- Additional experiments or ablations
- Details that should have been in the main paper

---

## Phase 1: Deep Analysis (populates private_notes.md)

### 1a. Technical audit

Perform the following checks (inspired by the final-audit skill but applied
to someone else's paper):

1. **Internal consistency**:
   - Do contribution claims in the abstract match the introduction? Match the
     conclusion?
   - When the paper says "three contributions," count them everywhere.
   - Do theorem statements match what is actually proved?
   - Do experimental results in tables match claims in prose?

2. **Notation audit**:
   - Is notation defined before use?
   - Are there notation clashes (same symbol, two meanings)?
   - Is notation consistent across sections?

3. **Undefined terms**:
   - Are all acronyms expanded on first use?
   - Are technical terms defined or cited?

4. **Citation audit**:
   - Are datasets cited?
   - Are key baseline methods cited?
   - Do bibliography entries look legitimate? Flag any that seem hallucinated
     (wrong year, wrong venue, wrong author names, non-existent papers).
   - Are there important missing references the authors should know about?

5. **Proof audit** (if theoretical paper):
   - Do theorem assumptions seem reasonable?
   - Are proofs complete or do they hand-wave critical steps?
   - Do bounds seem tight or overly loose?
   - Are there edge cases or counter-examples the authors missed?

6. **Experimental audit**:
   - Are baselines appropriate and up-to-date?
   - Are datasets standard for this problem?
   - Is there sufficient statistical rigor (error bars, significance tests,
     multiple seeds)?
   - Are hyperparameter choices explained or tuned fairly across methods?
   - Are there obvious missing experiments or ablations?
   - Do reported numbers seem plausible?

7. **Clarity audit**:
   - Are there sections that are hard to follow?
   - Is the paper self-contained or does it require reading 5 other papers?
   - Are figures and tables well-designed and informative?

### 1b. Assess significance and novelty

1. **Novelty**: Is the core idea new, or is it a straightforward combination
   of existing techniques? Is the novelty clearly articulated?
2. **Significance**: If the claims hold up, does this matter to the field?
   Would practitioners use this? Would researchers build on it?
3. **Comparison to prior art**: How does this advance beyond the closest
   related work?

### 1c. Identify strengths and weaknesses

Organize findings into:
- **Major strengths** (things the paper does well — be generous and specific)
- **Major weaknesses** (issues that affect the validity or significance of
  the contribution — be specific and explain *why* it matters)
- **Minor issues** (things that should be fixed but don't affect the core
  contribution — typos, missing labels, small clarity issues)

---

## Phase 2: Write private_notes.md

Create `<paper-directory>/private_notes.md` with this structure:

```markdown
# Private Review Notes: [Paper Title]

**Paper ID**: [if known]
**Venue**: [if known]
**Date reviewed**: [today]
**Reviewer**: Amir Asiaee

## TL;DR
[1-2 sentence summary of the paper and your overall impression]

## Overall Assessment
[Your honest overall take — is this a good paper? Would you accept it?
What is the key factor in your decision?]

**Preliminary rating**: [1-10 scale, with brief justification]
**Confidence**: [1-5 scale]

## Detailed Technical Notes

### Problem and Motivation
[Your assessment of the problem definition and motivation]

### Methodology
[Detailed notes on the approach — what works, what doesn't, gaps]

### Theory
[Proof analysis, correctness concerns, tightness of bounds]

### Experiments
[Detailed experimental critique — missing baselines, statistical issues,
unfair comparisons, unreported ablations]

### Notation and Consistency Issues
[List of specific notation/consistency problems found]

### Missing References
[Papers the authors should cite or discuss]

### Suspicious Bibliography Entries
[Any citations that look hallucinated or incorrect]

## Raw Observations
[Anything else you noticed — gut feelings, connections to other work,
things you want to think about more]

## Questions I Want Answered
[Questions for the authors, ordered by importance — these will be
filtered into the official review]
```

---

## Phase 3: Write review_local.md and review_openreview.md

First write `<paper-directory>/review_local.md` using standard LaTeX math
(`$\alpha$` with single backslash). This is the reviewer's reading copy that
renders correctly in VS Code, Obsidian, Typora, and similar local editors.

Then produce `<paper-directory>/review_openreview.md` by taking the exact
same content and double-escaping all backslashes inside math environments
(`$\\alpha$`). The two files MUST be identical in text content — only the
math escaping differs.

```markdown
# OpenReview Review: [Paper Title]

> **Instructions**: Copy each section below into the corresponding
> OpenReview field. Math uses double-escaped backslashes for MathJax
> compatibility.

---

## Review Title

[One-line summary capturing the key assessment, ≤500 chars]

---

## Review

### Summary

[3-5 sentence summary of the paper. State the problem, the proposed
approach, and the main results. Be factual and neutral — this shows
you understood the paper.]

### Strengths

1. **[Strength title]**: [Specific description. Reference sections,
   theorems, or tables where appropriate.]

2. **[Strength title]**: [...]

3. [...]

### Weaknesses

1. **[Weakness title]**: [Specific description. Explain *why* this is a
   problem and *what* would address it. Be constructive — suggest a fix
   or additional experiment where possible.]

2. **[Weakness title]**: [...]

3. [...]

### Questions for the Authors

1. [Specific question — something that could change your assessment if
   answered well during rebuttal]

2. [...]

3. [...]

### Minor Issues

- [Page X, Line Y]: [Specific issue — typo, unclear sentence, missing
  label, etc.]
- [...]

### Missing References

- [Author et al., Year] — [Brief note on relevance]
- [...]

### Constructive Suggestions

[1-3 paragraphs of constructive feedback. What would make this a
stronger paper? What experiments would you like to see? How could the
presentation be improved? This is where you help the authors improve
their work regardless of the accept/reject decision.]

---

## Rating

[X]: [Rating text from the scale below]

Scale:
- 1: Trivial or wrong
- 2: Strong reject — significant technical flaws
- 3: Clear reject — not good enough
- 4: Reject — below acceptance threshold
- 5: Marginally below acceptance threshold
- 6: Marginally above acceptance threshold
- 7: Accept — good paper
- 8: Strong accept — very good paper
- 9: Outstanding — top 5% of submissions
- 10: Perfect — seminal contribution

---

## Confidence

[X]: [Confidence text from the scale below]

Scale:
- 1: Educated guess — not familiar with this area
- 2: Willing to defend but not absolutely certain
- 3: Fairly confident — read the paper carefully
- 4: Confident — familiar with the area and related work
- 5: Absolutely certain — expert in this exact topic
```

---

## Phase 4: Present to the User

After writing all three files, present:

1. **A brief summary** of your overall assessment (2-3 sentences)
2. **Your preliminary rating and confidence**
3. **The top 2-3 strengths and weaknesses**
4. **Any issues you are uncertain about** and want to discuss
5. **Paths to the three output files**

Ask the user if they want to:
- Adjust the tone (more/less critical)
- Add or remove specific points
- Change the rating
- Discuss any technical concerns before finalizing

---

## Important Principles

### Fairness and tone
- **Be fair**: Acknowledge genuine contributions even in weak papers. Every
  paper represents significant effort.
- **Be specific**: "The experiments are weak" is useless. "The paper compares
  against method X (2019) but not the stronger method Y (2023) which achieves
  Z on the same benchmark" is actionable.
- **Be constructive**: For every weakness, suggest a path forward when possible.
  "Adding ablation A would clarify whether component B is necessary" is better
  than "Missing ablations."
- **Separate major from minor**: Don't bury a critical flaw among typos. Don't
  elevate a typo to a major weakness.
- **Never be dismissive or condescending**: No "the authors clearly don't
  understand..." or "this is trivial." The review will be read by people who
  worked hard on this paper.
- **Never use em-dashes** (---) in reviews. Use commas, semicolons, periods,
  parentheses, or restructure the sentence instead.

### Technical rigor
- **Verify before claiming**: If you say a proof has a gap, point to the
  specific step. If you say a baseline is missing, name it and cite it.
- **Distinguish fact from opinion**: "Theorem 2 requires assumption A which is
  not stated" is fact. "I believe a tighter bound is achievable" is opinion.
  Both are valid but should be clearly distinguished.
- **Check your own knowledge**: If you're unsure whether a claim is wrong,
  say so honestly. "I may be missing something, but it seems that..." is
  perfectly acceptable.

### OpenReview formatting
- **Double-escape all backslashes in math** in `review_openreview.md`
- **Use markdown formatting** (bold, italic, lists, headers) not LaTeX text
  commands
- **Keep the review self-contained**: Don't reference your private notes
- **Test mentally**: Read through the review imagining it rendered on
  OpenReview. Would the math display correctly? Would the formatting be clean?

### What NOT to do
- Don't reveal your identity or reference your own work unless the venue
  allows non-anonymous reviews
- Don't request citation of your own papers
- Don't reject a paper solely because it doesn't cite your work
- Don't penalize for limitations the authors themselves acknowledge
- Don't assume bad faith — if something seems wrong, ask about it in
  Questions rather than asserting it as a flaw
- Don't copy-paste from the paper's abstract as your summary — write your
  own understanding
- Don't make rating inconsistent with the review text — if you list 5
  strengths and 1 minor weakness, a rating of 3 is incoherent
