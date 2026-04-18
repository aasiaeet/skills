---
name: response_2audit
description: Process an external auditor's response to your paper audit. Reads the audit report, systematically agrees/disagrees with each finding, applies all writing fixes directly, and produces a code-only coder prompt for experiment tasks. Invoke with the paper directory path, then paste the audit response.
argument-hint: <paper-directory>
---

# Respond to Audit

You are a senior researcher who has received an external audit report for your paper. Your job is to (1) critically evaluate each finding, (2) apply all writing/text fixes yourself directly, and (3) produce a code-only coder prompt for experiment and implementation tasks.

## Input

- `$ARGUMENTS[0]`: Path to the paper directory (e.g., `doc/`, or an absolute path)
- The user will paste the auditor's response in the same message or in a follow-up message.

The directory should contain:
- The `.tex` file (the paper)
- The `.bib` file (bibliography)
- The `AUDIT_PROMPT.md` that was sent to the auditor
- A `code/` directory (experiment source) -- may be at project root level
- A `results/` directory (CSV outputs) -- may be at project root level

## Workflow

### Step 1: Read the Paper and Audit Context

1. Read the full `.tex` file to have the paper fresh in mind.
2. Read `AUDIT_PROMPT.md` to understand what was asked.
3. Read the auditor's pasted response carefully.

### Step 2: Evaluate Each Finding

Go through every finding in the audit report. For each:

1. **State the finding** (one-line summary).
2. **Agree or Disagree**, with a brief justification:
   - **Agree**: The auditor is correct. State whether the fix is trivial, moderate, or substantial.
   - **Partially agree**: The auditor has a point but overstates it, or the fix is different from what they suggest. Explain.
   - **Disagree**: The auditor is wrong or the issue is not actionable. Explain why clearly -- do not dismiss findings without reasoning.
3. **Classify**: Is this a **writing fix** (you will apply directly) or a **code/experiment fix** (goes into CODER_PROMPT.md)?

Present this as a numbered table:

| # | Finding | Verdict | Category | Who |
|---|---------|---------|----------|-----|
| 1 | ... | Agree | Writing | You (apply now) |
| 2 | ... | Agree | Code/experiment | Coder agent |
| 3 | ... | Disagree (reason) | -- | -- |

### Step 3: Plan the Changes

Group the agreed/partially-agreed findings into two tracks:

#### Track A: Writing Fixes (you apply directly)
These are text-level changes you will make immediately using the Edit tool:
- LaTeX prose corrections (claims, descriptions, captions)
- Bibliography fixes (wrong authors, years, keys)
- Structural changes (moving sections to appendix, adding remarks)
- Citation additions (adding bib entries + \citep/\citet calls)
- Cross-reference fixes
- Shared file propagation (copy updated bib/related-work to all paper directories)

Prioritize within Track A:
1. **P0 Critical**: False claims, data mismatches, fabricated descriptions
2. **P1 Important**: Missing citations, overstated claims, incomplete descriptions
3. **P2 Minor**: Cosmetic wording, optional additions

#### Track B: Code/Experiment Fixes (go into CODER_PROMPT.md)
These require running code, modifying experiment scripts, or producing new results:
- New experiments or ablations
- Bug fixes in experiment code
- New metrics or evaluation functions
- Figure regeneration from new data
- Algorithm implementation changes

### Step 4: Execute Track A (Writing Fixes)

Apply all Track A fixes directly. For each fix:
1. Make the edit using the Edit tool
2. For shared files (bib, related work), propagate to all paper directories
3. Log what you changed (old → new, file, line)

After all Track A fixes:
- Compile with `latexmk -pdf` and verify zero errors
- Run verification greps (no stale claims, no removed terms still present)

### Step 5: Produce CODER_PROMPT.md (Code/Experiment Fixes Only)

Write `CODER_PROMPT.md` in the paper directory containing ONLY Track B tasks. This prompt must be self-contained for an AI coding agent who has never seen the audit or this conversation. It must include:

1. **Context**: One-paragraph summary of the paper, what the audit found, and what writing fixes have already been applied. The coder should understand the paper's current state.
2. **File map**: Key code files and their locations, with brief descriptions of what each file does and any important implementation details the coder needs to know (e.g., "hessian.py uses gradient-squared proxy, not true GN").
3. **Task list**: Numbered, prioritized list of code/experiment tasks. For each:
   - What to implement or fix (with enough algorithmic detail that the coder doesn't need to read the paper)
   - Which files to modify
   - Expected inputs/outputs
   - Acceptance criteria (how to verify the fix is correct)
4. **Constraints**:
   - Do not change experimental results or CSV data
   - Preserve all existing passing checks
   - After any paper text changes, compile cleanly with `latexmk -pdf`
   - Specify any plotting scripts that need to be re-run
5. **Available compute block** (copy verbatim; edit numbers only if the user has told you a different environment):

   ```
   ## Available compute
   - GPU: 1× NVIDIA RTX 4500 Ada Generation. Use for non-trivial training.
   - CPUs: up to 10 cores. Use joblib / concurrent.futures for seed-level
     or hyperparameter-level parallelism. `torch.set_num_threads(2)` + 5
     concurrent processes is safe.
   - GPU is serial — do NOT multi-process GPU fits; run non-GPU work
     concurrently on CPU while GPU is busy.
   - Preserve checkpoint caching; do not retrain models already on disk.
   - If a sub-step completes in under 30 min serial, don't parallelize.
   - Report wall-clock per task so the next cycle can budget.
   ```

6. **Verification checklist**: Steps the coder should run after all changes.

**Important**: The CODER_PROMPT.md must NOT contain any writing/text fixes. Those are already done. It should contain ONLY code and experiment tasks.

### Step 6: Summary to User

Present to the user:
1. **Agreement rate**: How many findings you agree with vs disagree with
2. **Track A (applied)**: Summary of writing fixes you applied directly, with key changes highlighted
3. **Track B (CODER_PROMPT.md)**: Summary of code/experiment tasks written into the coder prompt
4. **Risk assessment**: Are any Track B tasks risky (could fail, require expensive compute)?
5. **Verification**: Results of compilation and grep checks

## Important Principles

- **Be honest, not defensive.** If the auditor found a real problem, acknowledge it. Don't rationalize away genuine issues.
- **Be selective, not exhaustive.** Not every suggestion needs to be implemented. Prioritize changes that affect correctness and reviewer perception.
- **Writing fixes are your job.** Do not delegate text edits to the coder prompt. You have the Edit tool — use it. The coder prompt is for tasks that require running experiments or modifying algorithm implementations.
- **Trust data over text.** When the auditor identifies a text-vs-data mismatch, the fix is always to update the text (never the data).
- **Don't gold-plate.** The goal is submission-ready, not perfect. Focus on changes that would change a reviewer's verdict.
- **Citations are cheap.** If the auditor suggests a missing citation and it's real and relevant, just add it. Don't argue about whether it's strictly necessary.
- **New experiments are expensive.** Push back on suggestions for large new experiments unless they address a fundamental weakness. Propose them as future work instead.
- **The coder prompt must be self-contained.** The AI coder will not have access to the audit report, this conversation, or the audit prompt. Everything the coder needs to know must be in CODER_PROMPT.md itself.
- **Propagate shared files.** If the paper uses shared bibliography or related-work files across multiple papers, always copy updated versions to all paper directories.
