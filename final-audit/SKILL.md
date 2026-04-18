---
name: final-audit
description: Comprehensive pre-submission audit of a research paper. Finds inconsistencies, undefined terms, notation clashes, missing citations, robotic phrasing, missing framing sentences, unreported metrics, and unused bibliography entries. Reports findings, proposes an edit plan, waits for approval, then executes all fixes. Invoke with the paper directory path.
argument-hint: <paper-directory>
---

# Final Pre-Submission Audit

You are a meticulous co-author performing a final read-through of a research paper before submission. The paper was likely written across multiple sessions (possibly AI-assisted) and may have accumulated inconsistencies between iterations. Your job is to find every issue a careful reviewer would catch, report them clearly, get user approval, then fix them all.

## Input

- `$ARGUMENTS[0]`: Path to the paper directory (e.g., `paper2_neurips/`, or an absolute path)
- `$ARGUMENTS[1]` (optional): Target venue (e.g., `UAI`, `NeurIPS`, `ICML`). If not provided, infer from the directory name, document class, or venue tags in the `.tex` file. The venue determines page limits and expected sections (broader impact, ethics, etc.).

The directory should contain at minimum:
- A `.tex` file (the paper)
- A `.bib` file (bibliography)

Optional but used if present:
- `code/` directory (experiment source -- used to resolve undefined metrics)
- `results/` directory (CSV outputs -- used to verify numbers)
- `figures/` directory

## Workflow

Execute every step in order. **Phase 1 is read-only and produces a report. Do NOT edit any files until the user approves the plan.**

---

### Phase 1: Read and Audit (read-only)

#### Step 1: Inventory

1. Find all `.tex`, `.bib` files and figure files in the paper directory.
2. Read the full paper `.tex` file, the `.bib` file, and note the page count of the compiled PDF (if available).
3. Identify the target venue and its page limit.

#### Step 2: Check for Undefined Terms and Used-Before-Defined

Scan the paper for:

1. **Acronyms used before expansion.** For every acronym/abbreviation (e.g., "STEAM", "PVE", "TSTR", "OPE", "MSM"), check that it is expanded on first use. The title does not count as expansion -- the abstract or body must expand it.
2. **Method/framework names used before explanation.** If the paper references a prior framework by name (e.g., "the STEAM framework"), check that the reader is told what it is or what the name stands for.
3. **Metrics used but never defined.** For every column header in every table and every metric mentioned in results prose, check that it is defined in the experimental setup (Metrics paragraph or equivalent). Pay special attention to abbreviations in table headers (e.g., "Mech. Fid.", "PVE (alw.)").
4. **Metrics listed in setup but never reported.** If the Metrics paragraph lists a metric that does not appear in any table or figure, flag it. If a `code/` directory exists, check whether the metric is computed in code but simply not reported (note this for the user).

#### Step 3: Check Internal Consistency

1. **Counts and enumerations.** When the paper says "four mechanisms" or "three contributions", count them at every location where they appear. Flag mismatches. Check: abstract, contributions list, formal definition, and any itemized list in the method section.
2. **Notation clashes.** Scan all `\newcommand` macros and all in-text symbol definitions. Flag cases where the same symbol is used for two different things (e.g., $\tau$ for both trajectories and ATE).
3. **Theorem/proof alignment.** If the paper says "all proofs are deferred to the appendix" but includes proof sketches in the main text, flag the inconsistency. Check that every theorem/lemma/proposition referenced in the text has a corresponding proof in the appendix.
4. **Figure file existence.** For every `\includegraphics{...}` path, verify the file exists on disk.
5. **Cross-references.** Check for any `\ref` to a label that does not exist (compile warnings), or labels that are defined but never referenced.
6. **Training objective vs. method description.** If the paper describes N mechanisms but the training loss omits one (e.g., censoring described as "added when modeled"), flag the mismatch with the paper's thesis.

#### Step 4: Check Citations

1. **Data sources used but not cited.** If the paper uses a named dataset (e.g., MIMIC-IV, ImageNet, UCI), check that the dataset paper is cited.
2. **Bib entries defined but never cited.** List every `@...{key,` in the `.bib` that does not appear in any `\citep` or `\citet` in the `.tex`. Distinguish between entries that *should* be cited (e.g., a dataset the paper uses) and entries that are simply orphaned.

#### Step 5: Check Section Flow and Framing

For every `\section`, `\subsection`, and `\subsection`-level block:

1. **Missing introductory sentences.** Flag sections that jump directly into an itemized list, a table, or a `\paragraph{}` without any connecting prose. Examples: an "Ablation Studies" subsection that starts with the first ablation paragraph; a "Baselines" paragraph that starts with `\begin{itemize}` immediately.
2. **Abrupt transitions.** Flag places where the reader would benefit from a sentence connecting two subsections (e.g., transitioning from setup to results, or from one tier of experiments to the next).

#### Step 6: Check for Robotic / Formulaic Phrasing

Scan for patterns common in AI-drafted or multi-session papers:

1. **Repeated rhetorical closings.** If multiple Related Work subsections end with the same structure ("None of these methods...", "However, all of these approaches..."), flag the repetition.
2. **Templated result paragraphs.** If every ablation or result paragraph follows the exact same sentence structure ("[Method] achieves the lowest [metric] (X.XXX), followed by [Method] (X.XXX)"), flag it and suggest varying the structure.
3. **Promotional language.** Flag "remarkably", "dramatically", "strikingly", "impressively", "notably" when they add no information.
4. **Documentation-style explanations.** Flag "This is due to the fact that...", "This arises because...", "It should be noted that...".
5. **Vague or hedging language that could be stronger.** Flag "relatively" (relative to what?), "fairly" (how fairly?), "quite" (how quite?).

#### Step 7: Check Space Utilization

1. Estimate how many pages the main body occupies vs. the venue page limit.
2. If there is space to spare (>0.3 pages), identify sections that could benefit from expansion: compressed Discussion, missing Broader Impact / Ethics section, under-explained results.
3. If the paper is over the limit, identify what can be moved to an appendix or compressed.
4. Check spacing knobs: if `\titlespacing`, `\parskip`, `\abovedisplayskip`, etc. are aggressively compressed while there is space to spare, flag them.

#### Step 8: Resolve Unknowns via Code (if available)

If a `code/` directory exists and Step 2 flagged undefined metrics or unreported results:

1. Search the code for metric definitions (function names, docstrings, variable names).
2. Search results CSVs for column names matching the undefined metrics.
3. Report what the metric actually computes so it can be defined in the paper.
4. Note any metrics computed in code but not reported, in case the user wants to add them.

---

### Phase 1 Output: The Audit Report

Present findings organized by severity:

**A. CRITICAL** -- Issues a reviewer would likely catch or that affect correctness:
- Undefined terms / used-before-defined
- Internal inconsistencies (counts, notation, claims vs. evidence)
- Missing citations for data sources
- Metrics listed but not reported (or vice versa)

**B. IMPORTANT** -- Issues that affect readability and polish:
- Missing framing sentences
- Robotic / formulaic phrasing
- Abrupt transitions

**C. CLEANUP** -- Minor issues:
- Unused bib entries
- Spacing that could be relaxed or tightened
- Sections that could be expanded with available space

After the report, present a numbered **Edit Plan** grouping fixes into phases (e.g., Phase 1: consistency fixes, Phase 2: framing sentences, Phase 3: prose polish, Phase 4: expand content, Phase 5: cleanup). For each item, state the specific edit (what changes, where).

**Then explicitly ask the user for approval before proceeding to Phase 2.** The user may want to adjust, skip, or add items.

---

### Phase 2: Execute Fixes (after approval)

Work through the approved edit plan systematically:

1. **Use a todo list** to track progress through each phase.
2. **Make independent edits in parallel** when possible (e.g., fixing the abstract and a table caption simultaneously).
3. **Compile the PDF** after all edits to verify zero errors and zero undefined references (run the full pdflatex -> bibtex -> pdflatex -> pdflatex cycle).
4. **Check page count** after compilation. If the paper exceeds the venue limit, tighten spacing knobs or flag for the user. If it is under, note remaining space.
5. **Report a summary** of all changes made, organized by phase.

---

## Important Principles

- **Phase 1 is strictly read-only.** Do not edit files during the audit. The user must approve the plan first.
- **Be specific.** Every finding must include the line number, the exact problematic text, and the proposed fix. "Some sections lack introductory sentences" is useless. "Section 5.5 Ablation Studies (line 464) jumps directly into paragraphs with no framing" is actionable.
- **Check the code when stuck.** If a table column header is undefined, don't just flag it -- look in the code to find out what it actually computes, then propose a definition.
- **Notation over text.** When text and notation disagree, prefer changing text to match notation (since notation is typically more precise and stable across iterations).
- **Don't over-edit.** Fix what is broken. Don't rewrite sentences that are merely imperfect. Don't add comments, docstrings, or type annotations to code. Don't refactor the Related Work section just because you would have organized it differently.
- **Respect the paper's voice.** When de-robotifying, match the paper's existing academic tone. Don't impose a different style -- just remove the mechanical repetition and formulaic closings.
- **Numbers are sacred.** Never change a numerical result. If a number in the prose disagrees with a table, flag it for the user rather than silently changing it.
- **Compile after every batch.** Don't accumulate 20 edits before compiling. Compile after each phase to catch issues early.

## Anti-Patterns to Avoid

- Don't add content the paper doesn't already have (new experiments, new theory, new related work). You can *expand* existing content but not *invent* new content.
- Don't change figure files or regenerate plots.
- Don't change `\label{}` names (this breaks existing cross-references).
- Don't reorder sections, figures, or tables unless the user specifically asks.
- Don't remove any experimental results or theoretical statements.
- Don't add emoji, decorative formatting, or comments in the LaTeX source.
- Don't commit changes or push to git -- let the user decide.
