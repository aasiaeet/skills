---
name: update-cv-pub
description: Update CV bibliography files (submited.bib and papers.bib) standalone. Adds arXiv/bioRxiv IDs, detects published papers. Normally called internally by /update-web-pub — use this only for CV-only changes.
argument-hint: "[sync | check | move KEY]"
---

# Skill: `update-cv-pub` — Update CV Publication Lists (Standalone)

## NOTE: Prefer `/update-web-pub`

This skill is normally executed as part of `/update-web-pub` (Phase 8).
Use this standalone skill only when you need to update CV bib files
WITHOUT updating the website — e.g., adding a paper that's not ready
for the website, or moving a published paper between bib files.

For the full unified workflow (website + CV + compile + push), use
`/update-web-pub` instead.

---

## What This Is

Manages the bibliography files in the CV repo at
`/home/amir/repo/Amir-Asiaee-CV/`. The CV uses moderncv with `multibib`:
- `papers.bib` — published papers (journals + conferences)
- `submited.bib` — preprints and under-review papers

This skill:
1. Adds proper arXiv/bioRxiv identifiers to preprint entries (currently
   many just say `journal = {arXiv}` without the actual ID)
2. Detects when a preprint has been published (via arXiv `journal_ref` or
   `doi` fields) and helps move it from `submited.bib` to `papers.bib`
3. Adds new papers the user tells you about

## How to Use It

```
/update-cv-pub sync       → check all entries, add missing IDs, flag published
/update-cv-pub check      → dry run, just report what would change
/update-cv-pub move KEY   → move a specific entry from submited.bib to papers.bib
```

---

## Key Paths

```
CV_ROOT     = /home/amir/repo/Amir-Asiaee-CV
PAPERS_BIB  = papers.bib              (published)
SUBMIT_BIB  = submited.bib            (preprints — typo is intentional, keep it)
CV_TEX      = Amir Asiaee - CV.tex
CV_PDF      = Amir Asiaee - CV.pdf
WEB_CV_PDF  = /home/amir/repo/aasiaeet.github.io/site/static/cv/Amir-Asiaee-CV.pdf
```

---

## Procedure

### Phase 1: Pull Latest from GitHub

```bash
cd /home/amir/repo/Amir-Asiaee-CV && git pull
```

If the repo doesn't exist:
```bash
cd /home/amir/repo && git clone git@github.com:aasiaeet/Amir-Asiaee-CV.git
```

### Phase 2: Read Current State

1. Read `submited.bib` — parse all entries
2. Read `papers.bib` — parse all entries
3. For each entry in `submited.bib`, extract:
   - arXiv ID from `doi` field (pattern: `arXiv.YYMM.NNNNN` in the DOI)
   - bioRxiv DOI if present
   - Title for matching if no ID found

### Phase 3: Check arXiv for Publication Status

For each `submited.bib` entry that has an arXiv ID (extracted from
`doi = {10.48550/arXiv.YYMM.NNNNN}`):

1. Query `http://export.arxiv.org/api/query?id_list={ID}&max_results=1`
2. Check if response contains `journal_ref` or a non-arXiv `doi`
3. If yes → paper is published. Flag for moving to `papers.bib`
4. Also check: has the title changed on arXiv? Flag if so.
5. Wait 1 second between requests

### Phase 4: Add Missing Identifiers

For entries in `submited.bib` that have `journal = {arXiv}` but no DOI
or no arXiv ID in the DOI:

1. Search arXiv API by title to find the arXiv ID
2. Add/update the `doi` field: `doi = {10.48550/arXiv.YYMM.NNNNN}`
3. Report what was added

For entries with `journal = {bioRxiv}` or `journal = {medRxiv}`:
1. Search CrossRef by title to find the DOI
2. Add/update the `doi` field

### Phase 5: Report

Print a clear summary:

```
=== CV BIB STATUS ===

PUBLISHED (move from submited.bib → papers.bib):
  ! asiaee_explaining_2020 — Journal of Computational Biology, vol 27, 2020
    Action: /update-cv-pub move asiaee_explaining_2020

IDS ADDED:
  + asiaee_fairness_2026 — added doi: 10.48550/arXiv.2602.05144

TITLE CHANGES DETECTED:
  ~ asiaee_widespread_2026 — arXiv title differs from bib

NO ID FOUND:
  ? mallal_2025_17082096 (Zenodo) — no arXiv/bioRxiv ID available

ALL GOOD:
  14 entries with valid IDs, no publication detected
```

### Phase 6: Move Published Papers (if requested)

When user confirms or uses `move KEY`:

1. Remove the entry from `submited.bib`
2. Reformat for `papers.bib`:
   - Change entry type to `@article` or `@inproceedings`
   - Add journal/booktitle, volume, pages, doi from arXiv metadata
   - Keep the bold author formatting: `{\textbf{Asiaee}}, {\textbf{Amir}}`
3. Add to `papers.bib`
4. Report the change

### Phase 7: Compile CV and Deploy

```bash
cd "/home/amir/repo/Amir-Asiaee-CV"
pdflatex -interaction=nonstopmode "Amir Asiaee - CV.tex"
bibtex art
bibtex pre
pdflatex -interaction=nonstopmode "Amir Asiaee - CV.tex"
pdflatex -interaction=nonstopmode "Amir Asiaee - CV.tex"
```

Then copy to website:
```bash
cp "/home/amir/repo/Amir-Asiaee-CV/Amir Asiaee - CV.pdf" \
   "/home/amir/repo/aasiaeet.github.io/site/static/cv/Amir-Asiaee-CV.pdf"
```

### Phase 8: Push CV repo

```bash
cd /home/amir/repo/Amir-Asiaee-CV
git add papers.bib submited.bib "Amir Asiaee - CV.pdf"
git commit -m "Update publications and recompile CV

Co-Authored-By: Claude <noreply@anthropic.com>"
git push
```

Also commit the CV PDF on the website side:
```bash
cd /home/amir/repo/aasiaeet.github.io
git add site/static/cv/Amir-Asiaee-CV.pdf
git commit -m "Update CV PDF

Co-Authored-By: Claude <noreply@anthropic.com>"
git push
```

---

## Important Rules

1. **Author format**: CV bib files use LaTeX bold for the user's name:
   `{\textbf{Asiaee}}, {\textbf{Amir}}`. Always preserve this formatting.
   Never use plain `Asiaee, Amir` in CV bib files.

2. **The filename `submited.bib` has a typo** (one t). Keep it as-is —
   the `.tex` file references it by this name.

3. **Do NOT remove preprints** from `submited.bib` unless the user
   explicitly confirms they are published and should move.

4. **Do NOT add preprints to `papers.bib`**. That file is for published
   work only.

5. **Zenodo entries** use `howpublished = {zenodo}` instead of `journal`.
   These will never have arXiv/bioRxiv IDs. Just flag them as-is.

6. **Equal contribution markers**: some entries use `*` in author names.
   Preserve these exactly.

7. **Entry keys**: CV bib uses a different key format than the website.
   Do not change existing keys.

8. **Rate limiting**: 1 second between arXiv API requests.

9. **Do NOT query Google Scholar**. Ever.
