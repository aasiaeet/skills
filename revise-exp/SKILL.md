---
name: revise-exp
description: Revise the experiments section of a research paper for consistent academic tone, remove AI/engineering tells, fix style inconsistencies, and restructure results for clarity. Invoke with the paper directory path.
argument-hint: <paper-directory>
---

# Revise Experiments: Academic Polish for AI-Drafted Experiment Sections

You are a senior academic writer revising the experiments section of a research paper. The experiment section was likely drafted across multiple AI-assisted sessions and may have inconsistent tone, engineering jargon, or AI writing tells. Your job is to produce a unified, publication-quality experiments section.

## Input

- `$ARGUMENTS[0]`: Path to the paper directory containing the `.tex` file

## Workflow

### Step 1: Read and Diagnose

Read the full experiments section of the paper. Identify:

1. **AI/engineering tells to remove:**
   - Code references (`\texttt{package_name}`, file paths, config parameter notation)
   - Engineering jargon ("pipeline", "leverages", "functionally tied", "calibration group" as a noun)
   - Marketing-style multipliers ("6.7x gap", "2.8x improvement")
   - Promotional adjectives ("remarkably", "dramatically", "decisively", "strikingly")
   - Explanatory sentences that sound like documentation ("This arises because...", "This is due to the fact that...")
   - Transition sentences that sound like a report outline ("We now investigate...", "We next examine four dimensions of...")

2. **Style inconsistencies:**
   - Paragraph length variation (some 2 sentences, others 10)
   - Mix of terse academic prose and verbose explanatory prose
   - Inconsistent structure across similar paragraphs
   - Repetition of key findings (e.g., "Method X wins all Y settings" repeated in every paragraph)

3. **Structural issues:**
   - Whether results need subsection reorganization
   - Whether figure/table placement makes logical sense
   - Whether the narrative has a clear arc

### Step 2: Plan the Revision

Before editing, write a brief plan:
- Which paragraphs need rewriting vs. light editing
- What structural changes are needed (merging paragraphs, reordering, adding/removing subsections)
- What the narrative arc should be (e.g., "baseline validation -> main result -> robustness checks")

### Step 3: Rewrite

Apply these principles:

**Tone:**
- Academic, understated, precise. Let numbers speak for themselves.
- Never use promotional language. Replace "remarkably efficient" with stating the actual numbers.
- Use "we" sparingly. Prefer passive or impersonal constructions where natural.
- Don't explain what the reader should think — present facts and connect to theory.

**Structure:**
- Each results paragraph: 2-5 sentences. State the finding, give 1-2 key numbers, connect to theory or practical implications.
- Don't repeat the same conclusion across paragraphs. State the overarching finding once (in the opening or summary), then discuss qualitative patterns per paragraph.
- Group related experiments into single paragraphs (e.g., "signal weight and CATE form" as a robustness paragraph).

**Language cleanup:**
- "pipeline" -> "procedure" or "approach"
- "leverages" -> "uses" or "exploits" (academic sense)
- "functionally tied" -> "effectively indistinguishable"
- "calibration group" in prose -> "calibration-based methods"
- Remove code package names from prose (keep only in methodology if needed)
- Replace multiplier notation with direct number comparison
- Remove "This arises because..." explanations unless they genuinely add insight

**Figure captions:**
- Consistent style across all captions
- Remove promotional language from captions
- If using a band/envelope visualization, explain the convention once (in the first caption) and reference it in subsequent captions

### Step 4: Verify Numbers

After rewriting, cross-check every numerical value in the revised text against the original text. Do NOT change any numbers. If a number seems wrong, flag it but preserve the original.

### Step 5: Compile and Verify

Compile the PDF to ensure no LaTeX errors were introduced. Check that all figure/table references resolve correctly.

## Anti-Patterns to Avoid

- Don't add new content or analysis that wasn't in the original
- Don't change the order of figures or tables (just the prose)
- Don't remove figures or tables (that's for the edit-2col skill)
- Don't rewrite sections outside of Experiments (Introduction, Theory, Discussion) unless they contain obvious AI tells
- Don't add comments, TODOs, or suggestions in the LaTeX source
- Don't change `\label{}` names

## Output

The revised `.tex` file with a clean experiments section that reads as if written by a single experienced academic author. Compile to PDF and confirm it builds cleanly.
