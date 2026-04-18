---
name: eda-rmd
description: Exploratory Data Analysis via R Markdown. Two-pass workflow that explores a dataset and produces a polished RMD report with rationale, code, and interpretations. Invoke with dataset path, research question, and context.
argument-hint: <dataset-path> <research-question>
---

# Skill: `eda-rmd` — Exploratory Data Analysis via R Markdown

## What This Is

A reusable workflow for exploring a dataset and producing a polished,
human-readable R Markdown report. The output reads as if a careful analyst
examined each result before deciding what to do next — because that's
literally what happens via a two-pass process.

## How to Use It

Invoke with:

```
/eda-rmd <dataset-path> <research-question>
```

Or provide more context:

```
Dataset: [path to data file(s)]
Question: [the research or analytical question]
Context: [any background — who asked, what domain, what's expected, prior work]
Output: [desired filename, e.g., analysis_report.Rmd]
```

The AI will:
1. Read and understand the data and question
2. Write an RMD following the structure below (Pass 1)
3. Knit it to HTML
4. Read the HTML output, fill in all interpretations (Pass 2)
5. Re-knit the final document

---

## The Two-Pass Workflow

### Pass 1: Explore & Compute

Write the full RMD with:
- **Rationale** before every code chunk (why are we doing this?)
- **Code** that produces tables, figures, or printed output
- **Interpretation placeholders** (`<!-- INTERPRET: [what to look for] -->`) after every output
- **Decision point placeholders** (`<!-- DECISION: [what should we do next?] -->`) at section boundaries

Then **knit to HTML** to run all code. Fix any errors. Do NOT interpret results yet.

### Pass 2: Observe & Narrate

Read the rendered HTML. For every placeholder:
- Replace `<!-- INTERPRET: ... -->` with specific observations (cite numbers, describe figures)
- Replace `<!-- DECISION: ... -->` with reasoning about what to do next

Then:
- Write the Executive Summary (now that all results are known)
- Write the final Conclusions section
- Re-knit

This produces a document that authentically reads as gradual discovery.

---

## RMD Structure

### 0. YAML Header

```yaml
---
title: "[Descriptive Title]"
subtitle: "[Context — who asked, what study, what domain]"
author: "[Analyst name]"
date: "`r format(Sys.Date(), '%B %d, %Y')`"
output:
  html_document:
    theme: flatly
    toc: true
    toc_float:
      collapsed: false
    toc_depth: 3
    number_sections: true
    code_folding: hide
    fig_width: 9
    fig_height: 6
    df_print: kable
---
```

### 1. Executive Summary (filled in Pass 2)

- Bottom line (1–2 bold sentences)
- Key numbers table
- What it means for the question

### 2. The Problem

- **Background**: Domain context. Enough that someone unfamiliar with the
  field can understand why this analysis matters. Include relevant biology,
  clinical context, business logic, etc.
- **The Question**: State the specific analytical question as a blockquote.
- **Why It's Hard**: What makes this non-trivial? (sample size, data structure,
  confounders, assumptions, etc.)

### 3. The Data — Raw Inspection

**This section is critical. Do ALL of the following before any analysis:**

#### 3a. Loading and First Look
- Load the data file(s)
- Print `dim()`, `str()`, and `head()` (first 10–20 rows)
- Show column names and types
- If multiple files need merging, show each one separately first

#### 3b. Completeness and Missingness
- Count NAs per column: `colSums(is.na(df))`
- Visualize missingness pattern (e.g., heatmap or summary table showing % missing per variable)
- Check for **implicit missing values**: empty strings `""`, whitespace `" "`, special codes (`-1`, `999`, `NA` as string). These are common data traps.
- Report the number of **complete cases** vs total rows

#### 3c. Duplicates
- Check for duplicate rows: `sum(duplicated(df))`
- Check for duplicate IDs (if there's an ID column): `sum(duplicated(df$id))`
- If duplicates exist, show them and decide how to handle them

#### 3d. Variable Inspection
For each key variable:
- **Numeric**: range, mean, median, SD, histogram. Flag outliers (values beyond 3 SD or IQR fences). Check for impossible values (negative ages, times in the future, etc.)
- **Categorical**: unique levels, frequency table, check for near-duplicate levels (typos, case differences, trailing spaces — use `trimws()` and `tolower()` to check)
- **Dates/times**: range, check for impossible dates, compute derived variables (durations, gaps)

#### 3e. Cross-Variable Consistency
- If a variable appears in multiple sources, cross-tabulate them to check agreement
- Check logical constraints (e.g., if fully_delabeled == "no" then time_to_delabel should be NA or censored)
- Verify that factor levels match what the codebook says

#### 3f. Data Quality Summary
- A summary table: variable, type, n_missing, n_unique, range/levels, any flags
- A plain-English paragraph: "The data contains N rows and M columns. We found X issues that need attention before analysis: [list]. Complete cases: Y/N (Z%)."

**Decision point**: Are there data quality issues that affect downstream analysis? What cleaning is needed?

### 4. Data Preparation

- Apply any cleaning decisions from Section 3
- Recode variables, create factors, compute derived variables
- Show the final analysis-ready dataset dimensions

### 5. Exploratory Visualization

Before formal modeling, visualize the key relationships:
- Distribution of the outcome variable(s)
- Outcome by exposure/group (boxplots, bar charts, KM curves, etc.)
- Covariates by group (to assess balance/confounding)
- Any interaction or stratification patterns

### 6. Primary Analysis

The main statistical test or model addressing the question. Structure:

```
### Rationale
[WHY this method? What assumptions? What we expect.]

{r chunk-name}
[Code]

**What do we see?**
<!-- INTERPRET: [specific observations] -->

**Decision point:**
<!-- DECISION: [what should we do next?] -->
```

### 7. Diagnostics

Check assumptions of the primary analysis:
- Residual plots, goodness-of-fit tests
- Sensitivity to model specification
- Influence of outliers or high-leverage points

### 8. Secondary / Follow-Up Analyses

Questions that arise from the primary results:
- Subgroup analyses
- Alternative methods
- Sensitivity analyses
- Adjusted models

### 9. Summary of All Results

A single table showing every analysis, its result, and a one-line takeaway.
This should be generated programmatically from the results above (use inline R).

### 10. Conclusions (filled in Pass 2)

- What we found (answer the question)
- What it means (clinical/business/scientific interpretation)
- Caveats and limitations
- Recommendations (what to report, what to investigate further)
- Suggested language for a paper/report/presentation

---

## Section Template

Every analysis section follows this pattern:

```markdown
## [Section Title]

### Rationale

[2–4 sentences: WHY we are doing this. What question does it answer?
What method are we using and why? What do we expect to find? Include enough
statistical or domain context that a non-expert can follow. This is written
BEFORE seeing results.]

```{r chunk-name}
# [Well-commented R code]
# Produce tables (kbl), figures (ggplot2), or printed summaries
```

**What do we see?**

<!-- INTERPRET: [Pass 2 fills this in with specific numbers and observations.
"The HR is 2.54 (95% CI 2.00–3.21), indicating..." Never be vague — always
cite values from the output above.] -->

**Decision point:**

<!-- DECISION: [Pass 2 fills this in with reasoning about what to do next.
"The assumption test failed (p < 0.001), so we need to investigate..."
This creates the narrative thread of gradual discovery.] -->

---
```

---

## Style Guide

1. **Write as the analyst, not as an AI assistant.** The report must read as
   if the user (the analyst) wrote it themselves. This means:
   - Use first person ("I ran...", "we tested...") or impersonal ("the model
     gives..."), never third-person references to "the analyst" or "the AI."
   - Refer to collaborators **by name** (e.g., "Ant's HR" not "the
     collaborator's HR"). Use whatever names the user provides in the context.
   - Never use phrases like "the collaborator reported," "as provided by,"
     "the user asked" — these reveal a ghostwriter. Write as if you are the
     person doing the analysis and writing about your own work.
   - No disclaimers, no "I'm an AI," no hedging about your nature.
   - The goal: if the user emails this report to someone, it should be
     indistinguishable from something the user wrote themselves.

2. **Write for a smart non-expert.** Define terms on first use. Give intuition
   before formulas. Enough domain context that a reader outside the field can
   follow.

2. **Every code chunk must be motivated.** Never run code without explaining
   why. The reader should think "yes, that's the obvious next thing to check."

3. **Every output must be interpreted.** Never show a table or figure without
   saying what it means. Be specific — cite numbers, CIs, p-values.

4. **Show the analyst's thought process.** Decision Points create a narrative
   arc: "We expected X → we found Y → this tells us to check Z."

5. **Consistent formatting:**
   - Tables: `kbl()` + `kable_styling(bootstrap_options = c("striped", "hover"))`
   - Figures: `ggplot2` with a consistent `theme_report` defined in setup
   - Bold for key findings, blockquotes for interpretations
   - Cross-references: "As we saw in Section 3..."

6. **Data quality is not optional.** Section 3 is the most important section.
   Skip it and you build analysis on a foundation you haven't verified. Every
   "this can't happen" assumption should be checked.

7. **End with actionable conclusions.** Answer: (a) what did we find, (b) what
   does it mean, (c) what are the limitations, (d) what to report.

---

## Example Invocation

```
/eda-rmd data/patient_outcomes.xlsx "Is there a difference in readmission rates between treatment A and treatment B, adjusting for age and comorbidity score?"

Context: Retrospective cohort study, N ~ 500. Treatment was not randomized.
The primary concern is confounding by indication. Prior analysis used a
chi-square test but did not adjust for covariates.
Output: readmission_report.Rmd
```

---

## What This Skill Produces

1. `[name]_report.Rmd` — R Markdown source with rationale + code + interpretations
2. `[name]_report.html` — Rendered HTML (the deliverable)
3. The HTML should be something you can email to a collaborator and they
   understand every step without additional explanation
