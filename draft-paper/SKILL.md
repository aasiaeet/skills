---
name: draft-paper
description: Paper drafting workflow that reads a paper, verifies references, assesses novelty, expands content, and creates an experiment prompt for an AI coder. Invoke with the paper directory path.
argument-hint: <paper-directory>
---

# Paper Drafting Workflow

Given the paper at `$ARGUMENTS`, perform the following multi-step workflow:

## Phase 1: Read and Understand
1. Read the paper's `.tex` file completely
2. Read the `references.bib` file
3. Explore the paper's directory structure (code/, figures/, results/)
4. Identify the paper's core claims, theorems, and experimental gaps

## Phase 2: Reference Verification
For EVERY reference in `references.bib`:
1. Search online to verify the paper exists
2. Verify author names, year, venue, and title are correct
3. Flag any citation key errors (e.g., wrong author name in key)
4. Identify 8-15 additional papers that MUST be cited (search for related work on the paper's topic)
5. Fix all errors and add missing references to `references.bib`

## Phase 3: Novelty Assessment
1. Search for the paper's main claims/theorems online
2. Identify which results are genuinely novel vs. known
3. For each theorem/contribution, rate novelty as LOW/MODERATE/HIGH
4. Identify the paper's strongest contribution and biggest risk
5. Assess venue fit (AISTATS/UAI vs. NeurIPS/ICML)
6. Report findings to the user before proceeding

## Phase 4: Content Expansion
Substantially improve the paper's `.tex` file:
1. **Introduction**: Expand with clear positioning relative to closest prior work, explicit list of contributions
2. **Related work**: Add all new references with substantive discussion, organize by sub-topic
3. **Proofs**: Replace all proof sketches with full proofs (or detailed proof outlines with key lemmas)
4. **Experiments section**: Write a complete experiments section with:
   - Setup (data generation, parameters, replication counts)
   - Methods (with baselines and the paper's proposed method)
   - Expected results narrative
   - Figure placeholders (using `\includegraphics{figures/...}`)
   - Discussion of results
5. **Conclusion**: Add future directions

## Phase 5: Experiment Prompt
Create `experiment_prompt.md` in the paper's directory. This file will be given directly to an AI coder to implement and run — it must be a **complete, actionable implementation brief**, not a passive description.

### Opening directive (REQUIRED)
Start the file with a "YOUR TASK" section that explicitly instructs the coder. Fill in the domain (ML / biology / stats / etc.) and venue to match this paper:
```
## YOUR TASK
You are the coder for this paper in this repository, but also a skilled
{domain} scientist who understands how results must land for {venue}.
**Implement all the code described below, run the experiments, generate
the result CSVs, produce the figures, and report the results back.**
Do not just describe or plan — write the actual Python files, execute them,
and verify the outputs exist. When the spec is ambiguous or you hit a
judgment call this prompt didn't anticipate, decide the way a co-author
targeting {venue} would decide, and note the choice in your report.
```
Include step-by-step instructions: (1) install deps, (2) create every file, (3) run experiments, (4) produce figures, (5) report results. Add skip instructions for any data that may be unavailable (e.g., "If MIMIC-IV is not available, skip Tier 3 and note it").

### Body content
1. Overview of the paper's claims to validate experimentally
2. **Code structure with "IMPLEMENT ALL OF THESE FILES" header** — list every file the coder must create
3. For each experiment, use **"IMPLEMENT AND RUN"** in the heading, and include:
   - Goal and what claim it validates
   - **Concrete code snippets**: class signatures, function stubs, pseudocode, formulas — enough that the coder can implement without guessing the algorithm
   - Data generation procedure with explicit parameters and distributions
   - Parameter grids
   - Output CSV format with **"MUST PRODUCE THIS FILE"** label, column names, and expected row counts
   - Figure specification (layout, axes, colors, file path) with **"MUST PRODUCE THIS FILE"** label
   - **Expected win**: what the figure should show and why our method should be better
4. **Execution strategy** (required when any experiment's full grid exceeds ~30 minutes; for shorter ones, write *"Experiments here run in under 30 minutes total — a single straight-through run is fine, skip the tiered/checkpoint wrapping below"* and omit the rest). When required, include:
   - **Tiered runs**: smoke test (tiny N, 1 seed, ~1 min) → cheap config → full grid. Do not start the full grid until the cheap config's numbers look sane.
   - **Progress logging**: every experiment prints a timestamped line per unit of work (`[2026-04-17 14:03] seed 3/20, config 5/12, eta ~42min`). The user must be able to tell at a glance whether things are progressing reasonably.
   - **Incremental checkpointing**: append each completed cell to the output CSV immediately (not at the end); save intermediate model/generator artifacts to `results/checkpoints/`. A rerun with the same config must skip already-completed cells, so a crash loses at most one cell.
   - **Failure artifacts**: on exception, dump the offending config + stack trace to `results/failures/` so it's debuggable without re-running.
5. **Dependencies section** with exact pip install commands
6. **Running instructions** with exact shell commands
7. **Available compute block**, copied from this template (edit numbers only if the user has told you a different environment):

   ```
   ## Available compute
   - GPU: 1× NVIDIA RTX 4500 Ada Generation. Use for any non-trivial training
     (diffusion, neural nets, torch-based optimizers). Checkpoint fitted
     models so repeated sampling doesn't refit.
   - CPUs: up to 10 cores for parallel work (seeds, hyperparameter grids,
     dataset splits). Use joblib, multiprocessing, or concurrent.futures.
     `torch.set_num_threads(2)` + 5 concurrent processes is a safe default.
   - GPU is the serial resource — do NOT multi-process GPU-heavy fits;
     run non-GPU seeds concurrently on CPU while GPU is busy.
   - If an experiment would complete in under 30 min serial, don't bother
     parallelizing — parallelism overhead can dominate.
   - Report wall-clock per experiment so the next cycle can budget.
   ```

   Adjust the estimated end-to-end budget line to reflect the experiment's scale.

8. **Verification checklist** headed "CHECK ALL BEFORE REPORTING DONE" (replication counts, scaling checks, no fabricated data, output files verified to exist)
9. Reference to sibling papers in the same repo for style consistency

## Phase 6: Directory Setup
Create any missing directories: `code/`, `figures/`, `results/`

## Output
Report a summary to the user covering:
- Reference issues found and fixed
- Novelty assessment (frank)
- What was expanded in the paper
- Experiment prompt highlights
- Any remaining TODOs
