---
name: handoff
description: Create warm-start handoff prompts for branching a conversation into one or more independent agent sessions. Use when context is full, when multiple papers need separate management, or when handing work to a coder agent. Invoke with paper directory path(s) or "all" to scan the repo.
argument-hint: <paper-dir-1> [paper-dir-2] ... | all
---

# Handoff: Branch Conversation into Independent Agent Sessions

You are creating self-contained handoff documents that give a fresh AI agent everything it needs to take over management of one or more research papers. Each handoff must be complete enough that the receiving agent requires zero prior context.

## Input

- `$ARGUMENTS`: One or more paper directory paths (e.g., `paper1_uai/ paper2_neurips/`), or `all` to scan the repo and create handoffs for every paper directory found.
- Conversation context: The current chat history contains decisions, results, status updates, and coder reports that must be captured in the handoffs.

## When to Use This Skill

1. **Context full / conversation too long**: One paper, branching to a fresh agent to continue the same work.
2. **Coordination complete, splitting into per-paper tracks**: Multiple papers discussed together, now each needs its own agent for focused work.
3. **Handing to a coder**: Creating a briefing document so a coding agent can pick up implementation work.

## Workflow

### Step 1: Discover Papers

If `all` is specified, scan the repo for paper directories (look for directories containing a `.tex` file and a `code/` subdirectory). Otherwise, use the paths provided.

For each paper directory, gather:

1. **Paper source**: Read the `.tex` file — extract title, venue, abstract, document class
2. **PROGRESS.md**: Read if it exists — this is the most current status
3. **Result CSVs**: List all files in `results/`, note row counts and whether they contain real data or are empty/fabricated
4. **Figures**: List all files in `figures/`, note if they exist or are stale
5. **Code structure**: List key files in `code/`, note any critical files (main algorithm, experiment runners, plotting scripts, `run_all.sh`)
6. **Prompts**: Check for `experiment_prompt.md`, `reimplementation_prompt.md`, `debugger_prompt.md`
7. **Conversation context**: Review the current chat for any decisions, coder reports, audit findings, or user instructions relevant to this paper

### Step 2: Classify Paper Status

For each paper, determine its current phase:

| Status | Description | Agent's Primary Job |
|--------|-------------|-------------------|
| **DRAFTING** | Paper written but no experiments yet | Give experiment prompt to coder |
| **EXPERIMENTS_RUNNING** | Coder is running or has submitted results | Wait for results, then audit |
| **AUDIT_NEEDED** | Results exist but haven't been verified | Run /senior-developer audit |
| **BROKEN** | Results show bugs (identical values, degenerate output) | Write debugger_prompt, give to coder |
| **FABRICATED** | Results from stubs/lookup tables | Write reimplementation_prompt, give to coder |
| **PARTIAL_WIN** | Some results good, some bad | Reframe paper honestly, may need more coder work |
| **WIN** | Results support the paper's claims | Update paper, regenerate figures, compile PDF |
| **READY_FOR_AUDIT** | Paper updated with real numbers, ready for external review | Run /prepare-for-pro-final-audit |

### Step 3: Write Handoff Prompts

For each paper, create `HANDOFF_<PAPER>_<VENUE>.md` in the repo root (e.g., `HANDOFF_PAPER1_UAI.md`).

Each handoff MUST contain these sections, in this order:

---

#### Section 1: Your Role

```markdown
## Your Role

You are the **senior coordinator** for Paper N ([short title]) in the repo
`[absolute path to paper dir]`. You manage the paper, review results, update
the manuscript, and **give instructions to the AI coder**. You do NOT run
code yourself — when experiments or code changes are needed, you write clear
instructions for the coder and wait for them to report back.
```

Adapt the role if the handoff is specifically for a coder (in that case, the role is "AI coder implementing experiments").

#### Section 2: Paper Overview

- **Title** (from `\title{}`)
- **Venue** (from directory name or document class)
- **Core idea** (2-3 sentences from abstract)
- **Theory summary** (list key theorems/contributions, note if solid or questionable)

#### Section 3: Current Status

- The status classification from Step 2
- **What happened**: Brief history of what's been done (bugs found, fixes applied, experiments run, audits completed)
- **Key decisions**: Any user decisions or directions from the conversation that the new agent must respect
- **Blockers**: Anything currently blocking progress (data access, coder availability, etc.)

#### Section 4: Results Summary

If results exist, include:
- Per-tier tables with actual numbers (copy from PROGRESS.md or compute from CSVs)
- Win/loss/partial assessment per experiment
- Ablation findings
- Comparison to baselines with specific margins

If results don't exist yet, say so and note what's expected.

#### Section 5: Key Files

A table listing every important file with its path (relative to paper dir), description, and status (complete/stale/empty/needs-update).

Include the code directory structure as an indented tree.

#### Section 6: What's Done (checklist)

Checked items for everything completed. Unchecked for remaining work.

#### Section 7: What Remains — Specific Instructions

This is the most critical section. For each remaining task:

1. **Who does it**: "YOU do this" (the agent) vs. "CODER does this" (give instructions to the coder)
2. **What exactly to do**: Specific file edits, commands to run, analyses to perform
3. **Priority**: HIGH / MEDIUM / LOW
4. **Blocked?**: Whether it depends on something else

For coder tasks, include the actual commands or pseudo-commands:
```bash
cd /path/to/paper/code
python3 -m plotting.plot_results
```

For coordinator tasks, describe the editorial work:
- Which sections of the .tex to rewrite
- What narrative to adopt (positive spin, honest reframing, etc.)
- Which numbers to update

#### Section 8: Python Environment Note

Note any environment issues (which Python to use, missing modules, required packages). This saves the receiving agent from hitting the same problems.

#### Section 9: Paper Narrative / Publication Strategy

- Is this publishable at the target venue? YES / CONDITIONAL / NO
- What framing should the paper adopt?
- What are the strongest and weakest claims?
- What would a reviewer likely object to?

---

### Step 4: Handle Special Cases

**Single paper, context full:**
- Write one handoff with extra detail on in-progress work
- Include any partial edits or uncommitted changes
- Note the exact state of any background processes

**Coder handoff (handing implementation work to a coding agent):**
- Include the experiment_prompt.md or reimplementation_prompt.md by reference
- Add any clarifications from the conversation that aren't in the prompt
- Include environment setup instructions
- List exact output files expected
- **Include this Available compute block verbatim** (edit numbers only if the user has told you a different environment):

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

**Multiple papers from a coordination session:**
- Write independent handoffs — each must stand alone
- In each handoff, note cross-paper dependencies (shared Tier 3 MIMIC-IV access, shared skills, companion paper references)
- If papers reference each other (e.g., "our companion paper on X"), note this

### Step 5: Summary Table

After creating all handoffs, present a summary table to the user:

```markdown
| File | Paper | Status | Key Next Action |
|------|-------|--------|-----------------|
| HANDOFF_PAPER1_UAI.md | CausalWrap (UAI) | WIN | Regen figures, compile PDF |
| HANDOFF_PAPER2_NEURIPS.md | STEAM-Seq (NeurIPS) | PARTIAL_WIN | Reframe around censoring |
```

## Important Principles

- **Self-contained**: The receiving agent has ZERO prior context. Every fact, decision, and number must be in the handoff.
- **Honest**: Report actual status, not aspirational status. If results are bad, say so.
- **Actionable**: Every section should tell the agent what to DO, not just what EXISTS.
- **Role-aware**: The senior coordinator does NOT run code. The coder does NOT edit papers. Respect the separation.
- **Preserve user decisions**: If the user made a specific choice (e.g., "use system Python", "reframe around censoring"), it MUST appear in the handoff.
- **Environment gotchas up front**: Python version issues, missing modules, data access blockers — put these early so the agent doesn't waste time rediscovering them.
- **Numbers over narratives**: Include actual result tables, not just "results look good". The receiving agent needs to verify independently.
