---
name: prepare-for-pro-final-audit
description: Prepare a research paper for a comprehensive external audit. Reads the paper, verifies all internal consistency (figures, tables, prose vs data), fixes blocking issues, writes a detailed audit prompt, assembles all artifacts into a self-contained folder, and compresses it. Invoke with the paper directory path.
argument-hint: <paper-directory>
---

# Prepare for Professional Final Audit

You are a meticulous research engineer preparing a paper package for handoff to an independent external auditor. Your job is to (1) pre-fix any obvious inconsistencies so the auditor's time isn't wasted on known issues, and (2) produce a comprehensive, adversarial audit prompt plus a self-contained artifact bundle that the auditor can work from.

## Input

- `$ARGUMENTS[0]`: Path to the paper directory (e.g., `paper1_outcomeshift_neurips/`, or an absolute path)
- `$ARGUMENTS[1]` (optional): Target venue name (e.g., `NeurIPS`, `UAI`, `ICML`, `AISTATS`, `JMLR`, `Nature Methods`). If not provided, infer from the directory name (e.g., `paper1_outcomeshift_neurips` → NeurIPS) or ask the user. The venue determines page limits, formatting requirements, and evaluation criteria for the audit prompt.

The directory must contain at minimum:
- A `.tex` file (the paper)
- A `.bib` file (bibliography)
- A `code/` directory (experiment source)
- A `results/` directory (CSV outputs)
- A `figures/` directory (generated figures)

## Workflow

Execute every step in order. Be thorough, honest, and adversarial with yourself.

---

### Step 1: Discover & Inventory

Explore the paper directory and build a complete file manifest:

1. **Paper source**: Find all `.tex` and `.bib` files. Note line counts.
2. **Compiled PDF**: Find the compiled PDF (check `out/`, root, `build/`).
3. **Code**: List all `.py`, `.R`, `.sh` files in `code/`. Note line counts for key files.
4. **Results**: List all CSV files in `results/`. For each, note row count and column names.
5. **Figures**: List all figure files (PDF + PNG). Note which are referenced in the `.tex` via `\includegraphics`.
6. **Shared dependencies**: Check if the paper imports from any shared library outside its directory (e.g., a repo-level utils package). Locate and inventory it.
7. **Existing audits**: Check for any prior audit reports (`*AUDIT*`, `*PROGRESS*`, `*HANDOFF*`).
8. **Document class**: Check if the paper uses the correct venue template or a generic class.

Report the full inventory to the user before proceeding.

---

### Step 2: Pre-Audit Consistency Checks

Perform systematic verification of internal consistency. For each check, record PASS / FLAG / BLOCK.

#### 2a. Figures vs. Captions

For EVERY figure referenced in the `.tex`:
1. Read the figure's PNG file to visually inspect it.
2. Read the corresponding `\caption{...}` in the `.tex`.
3. Verify:
   - X-axis label matches caption's claim of what is plotted
   - Y-axis label matches
   - Legend entries and line styles match caption description
   - Any specific numbers in the caption are visible in the figure
   - The figure filename matches what `\includegraphics` references

#### 2b. Tables vs. CSV Data

For EVERY table in the `.tex`:
1. Identify which CSV file the table's data comes from.
2. Read the CSV and compute the same aggregation the table claims (mean ± std, grouped by method, filtered by any parameters like bandwidth).
3. Compare every cell value. Flag any mismatch beyond rounding.
4. Check the std computation: does the paper compute std over all (seed × condition) pairs, or first average over conditions then std over seeds? These give different numbers — determine which the paper uses and whether it's stated.

#### 2c. Prose vs. Data

Find every specific number in the experiment prose (coverage values, widths, gaps, per-condition breakdowns, Lipschitz estimates, etc.). For each:
1. Trace it to the source CSV.
2. Compute the number independently.
3. Flag any mismatch.

#### 2d. Code vs. Paper

For each experiment described in the paper:
1. Verify the DGP in code matches the DGP equation in the paper.
2. Verify the method implementation matches Algorithm descriptions.
3. Verify hyperparameters in code match those stated in the paper (seeds, sample sizes, bandwidths, etc.).
4. Check baseline implementations are correct and fairly configured.

#### 2e. Cross-References

1. Verify all `\ref`/`\label` pairs resolve.
2. Check for unreferenced figures or tables.

#### 2f. Citation Integrity Audit

This is a critical check. AI-generated papers frequently contain hallucinated or corrupted references. For EVERY entry in the `.bib` file:

1. **Existence**: Search the web to verify the paper actually exists. Check that the title is a real published paper. Flag any entry that cannot be found — it may be hallucinated.
2. **Author names**: Verify all author names are correct and complete. Common AI errors include: wrong first names, missing authors, swapped author order, merging two different people, or inventing co-authors. Check against the actual publication.
3. **Metadata accuracy**: Verify year, venue (journal/conference name), volume, pages. Flag mismatches (e.g., paper claims ICML 2023 but it was actually NeurIPS 2022).
4. **Relevance at point of use**: For each `\citep`/`\citet` call in the `.tex`, check that the cited paper actually supports the claim being made. Flag citations that are:
   - Used to support a claim the cited paper doesn't actually make
   - Attributed with a result that belongs to a different paper
   - Cited as the originator of an idea when they were not the first
5. **Duplicate detection**: Check for near-duplicate bib entries (same paper under different keys, or preprint + published version both cited).

#### 2g. Missing Literature

Search for important related work that the paper may have missed:
1. For each major topic in the Related Work section, search the web for recent papers (2023-2026) that should be cited but aren't.
2. Check if any of the paper's core ideas have been published elsewhere first (novelty risk).
3. Look for direct competitors: papers solving the same problem (conformal prediction under concept/outcome shift) that the paper doesn't cite or compare against.
4. Flag any missing citations that a reviewer at the target venue would likely notice.

#### 2h. Claims vs. Evidence

For each contribution claimed in the Introduction:
1. Check that the paper delivers it.
2. Check that experimental evidence supports it.
3. Flag any overclaims (e.g., "narrowest intervals" when another method is narrower).

---

### Step 3: Fix Blocking Issues

For every BLOCK finding from Step 2:

1. Determine the correct fix (update text to match data, update caption to match figure, fix parameter inconsistency, etc.).
2. Make the edit. Always prefer changing text/captions to match verified data rather than changing data to match text.
3. If a figure needs regeneration (e.g., layout issues), edit the figure generation code and re-run it.
4. Re-compile the PDF after all fixes and verify zero LaTeX errors.

Log every fix made (old → new, with file and line number).

For FLAG findings: do NOT fix. Document them for the external auditor.

---

### Step 4: Write the Audit Prompt

Create `AUDIT_PROMPT.md` in the paper directory. This is the document the external auditor will receive. It must be:

- **Self-contained**: The auditor should need nothing beyond this prompt and the bundled files.
- **Adversarial**: Instruct the auditor to verify, not trust.
- **Specific**: Name exact files, line numbers, CSV columns, and numbers to check.
- **Structured**: Use a numbered checklist the auditor can work through systematically.

The audit prompt MUST include these sections:

#### 4a. Paper Overview
- Title, target venue (from `$ARGUMENTS[1]` or inferred), page limit for that venue, current page count
- One-paragraph summary of the contribution
- Note about prior fixes (what was already caught and fixed)

#### 4b. File Manifest
- Complete list of every file in the audit package with a one-line description

#### 4c. Audit Tasks (organized by category)

**A. Writing Consistency** (figures, tables, prose, cross-refs, claims):
- For each figure: instruct auditor to visually inspect PNG vs. caption
- For each table: specify which CSV to verify against and how to compute the numbers
- List every specific number in the prose and where to verify it
- Instruct checking unreferenced figures/tables

**B. Citation & Literature Audit**:
- For every `.bib` entry: instruct auditor to web-search the title and verify the paper exists, authors are correct (first AND last names), year/venue/volume are accurate
- For every `\citep`/`\citet` in the `.tex`: instruct auditor to verify the cited paper actually supports the claim at the point of use
- Instruct searching for missed related work: recent papers (2023–present) on the same topic, direct competitors the paper doesn't cite, seminal works that should appear but don't
- Instruct checking for novelty risk: has any component of the contribution been published elsewhere?

**C. Theory / Math**:
- For each theorem/lemma/corollary: instruct checking the proof
- Flag any known concerns (e.g., distance inequalities, uniformization arguments)
- Ask whether assumptions are reasonable for the experimental DGPs

**D. Code**:
- Instruct verifying DGP, method implementation, baselines, and hyperparameters match the paper
- Ask for a bug hunt: data leakage, off-by-one in quantiles, seed management, aggregation errors
- Instruct verifying figure generation code matches captions

**E. Experiment Design**:
- Ask whether comparisons are fair
- Ask whether the evidence is strong enough (effect sizes, statistical significance, real vs. synthetic data)
- Ask about missing experiments or comparisons

**F. Venue Assessment**:
- Identify the target venue from the paper overview. Evaluate: novelty, significance, technical quality, likely reviewer objections for that venue
- Evaluate 2–3 alternative venues (conferences and/or journals). For each: assess fit, likely reception, and any formatting/restructuring needed
- Ask about page budget: what needs to move to an appendix, what can be compressed
- Ask the auditor to distinguish between **true blockers** (fundamental issues that cannot be fixed, e.g., flawed methodology, insufficient novelty, missing data that cannot be obtained) and **fixable issues** (writing problems, missing experiments that can be run, presentation gaps, formatting changes)
- Ask the auditor to **rank-order all considered venues by fit, conditioned on the assumption that all fixable issues will be addressed**. The ranking should reflect: "If the authors fix everything that is fixable, which venue is the best fit and why?" For each venue in the ranked list, the auditor should state (a) the fit score / ranking rationale, (b) what fixable issues must be resolved for that venue specifically, and (c) any true blockers that would remain even after fixes
- If true blockers exist that affect all venues, the auditor should state this clearly before the ranking

#### 4d. Output Format
Specify the exact report structure the auditor should produce: GO / NO-GO / CONDITIONAL-GO, with PASS/FLAG/BLOCK per check, line numbers for every issue, and concrete recommendations.

**Critical formatting requirement:** Instruct the auditor to write their entire response inside a single markdown code block (triple backticks with `markdown` language tag). All mathematical expressions must use LaTeX notation (e.g., `$\delta$`, `$\sqrt{\log(2/\delta_n)/(2n)}$`). This ensures the response can be copied and pasted cleanly into downstream tools and documents without formatting artifacts. Example:

````
```markdown
# Audit Report
...
The Hoeffding radius $b_n = \sqrt{\frac{\log(2/\delta_n)}{2n}}$ matches the code...
...
```
````

---

### Step 5: Assemble the Audit Package

Create a directory `<paper-name>_audit_package/` inside the paper directory containing:

1. `AUDIT_PROMPT.md` — the audit prompt from Step 4
2. `<paper>.tex` — the paper source (post-fixes from Step 3)
3. `refs.bib` — bibliography
4. `out/<paper>.pdf` — compiled PDF
5. `code/` — all experiment code (preserve directory structure)
6. `results/` — all CSV files (preserve directory structure)
7. `figures/` — all figures as both PNG (for visual inspection) and PDF
8. Shared library directory (if any) — the external utilities the code imports from
9. Prior audit report (if any) — for cross-reference, with a note that the auditor should verify independently

**Do NOT include:**
- `__pycache__/` directories
- LaTeX build artifacts (`.aux`, `.log`, `.fls`, etc.) except the final PDF
- Editor/IDE config files
- Git metadata

Verify the package is self-contained: every file referenced in the audit prompt exists in the package.

---

### Step 6: Compress

Create a zip archive of the audit package inside the paper directory:
```
cd <paper-directory>
zip -r <paper-name>_audit_package.zip <paper-name>_audit_package/
```

Report the final size and file count to the user.

---

### Step 7: Summary Report

Present to the user:

1. **Inventory**: File counts, total CSV rows, figure count
2. **Pre-audit findings**: Count of PASS / FLAG / BLOCK items
3. **Fixes applied**: Table of every edit (what, where, old → new)
4. **Remaining flags**: Items the auditor will need to evaluate
5. **Audit prompt scope**: Count of checks by category
6. **Package location**: Path to the zip file and its size
7. **Known risks**: Your honest assessment of what the auditor is likely to flag

---

## Important Principles

- **Fix the obvious, flag the subtle.** Don't waste the auditor's time on issues you can fix yourself (caption/data mismatches, parameter inconsistencies). But don't fix judgment calls (whether a comparison is fair, whether bounds are too loose) — those are for the auditor.
- **Trust data over text.** When text and CSVs disagree, change the text. Never edit CSV data.
- **Include PNGs.** Many AI auditors can inspect images. Always include PNG versions of figures alongside PDFs.
- **Be adversarial in the prompt.** The audit prompt should instruct the auditor to *verify*, not *confirm*. Tell them to trace every number, check every proof step, hunt for bugs.
- **Shared libraries are context.** If the code imports from a shared package, include it. The auditor needs to see what `conformal_quantile()` actually does.
- **Prior audits are suspect.** If a prior audit exists, include it but tell the auditor not to trust it — they should verify independently.
- **Venue assessment needs honesty.** Don't ask the auditor to justify a pre-selected venue. Ask them to evaluate the target venue AND alternatives, then rank-order all venues by fit — conditioned on fixable issues being resolved. The auditor should separate true blockers (unfixable) from fixable issues, then rank venues assuming fixes happen. The target venue comes from the user's argument or directory name — it is a starting point, not a constraint.
- **Citations are a minefield.** AI-written papers frequently contain hallucinated references, wrong author names, or citations that don't support the claim they're attached to. The citation audit is not optional — it protects the user from embarrassing reviewer catches. Instruct the auditor to web-search every reference.
