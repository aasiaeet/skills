---
name: update-web-pub
description: One-stop publication update — updates website publications.bib, fetches latest PDFs/metadata from arXiv/bioRxiv, then updates CV bib files, compiles CV, copies CV PDF to website, and pushes both repos. Two modes — full sync (screenshots/Zotero) or quick update (specific IDs).
argument-hint: "[arxiv:ID | biorxiv:DOI | 'full' with screenshots]"
---

# Skill: `update-web-pub` — Update All Publications (Website + CV)

## What This Is

Single entry point for updating publications everywhere:
1. Updates `publications.bib` on the website with latest metadata + PDFs
2. Updates CV bib files (`submited.bib` / `papers.bib`) via `/update-cv-pub`
3. Compiles the CV to PDF
4. Copies the CV PDF to the website
5. Pushes both repos to GitHub

Two modes:
- **Full sync**: User provides screenshots of arXiv/bioRxiv author pages (or a
  Zotero export). All papers are processed.
- **Quick update**: User provides specific IDs for new/updated papers.
  Only those are processed (weekly cadence).

## How to Use It

```
/update-web-pub                          → prompt for screenshots or IDs
/update-web-pub arxiv:2602.05144         → quick update one arXiv paper
/update-web-pub biorxiv:10.1101/2024.01.23.576918  → quick update one bioRxiv paper
/update-web-pub full                     → full sync (expects screenshots in context)
```

Multiple IDs can be given space-separated:
```
/update-web-pub arxiv:2602.05144 arxiv:2602.05707 biorxiv:10.1101/2026.04.10.123456
```

The user may also just describe changes in natural language:
"I updated 2602.05144 and posted a new paper 2604.12345 on arXiv"

---

## Key Paths

```
WEBSITE_ROOT  = /home/amir/repo/aasiaeet.github.io
PUB_BIB       = site/bib/publications.bib
PUB_JSON      = site/data/publications.json
PUB_TOPICS    = site/data/pub_topics.yaml
PDF_DIR       = site/static/publications/
CV_PDF_ON_WEB = site/static/cv/Amir-Asiaee-CV.pdf
SCRIPTS       = scripts/

CV_ROOT       = /home/amir/repo/Amir-Asiaee-CV
CV_PAPERS_BIB = papers.bib          (published)
CV_SUBMIT_BIB = submited.bib        (preprints — typo is intentional)
CV_TEX        = Amir Asiaee - CV.tex
CV_PDF        = Amir Asiaee - CV.pdf
```

---

## Procedure Overview

```
Phase 1–7:  Update website (publications.bib, PDFs, topics)
Phase 8:    Update CV bib files (invoke /update-cv-pub logic)
Phase 9:    Compile CV
Phase 10:   Copy CV PDF to website
Phase 11:   Push both repos
```

---

## Phase 1: Collect Paper IDs

**If full sync (screenshots provided or `full` argument):**
1. Read the screenshots of arXiv and bioRxiv author pages
2. Extract all arXiv IDs (format: `YYMM.NNNNN`) from the arXiv screenshot
3. Extract all bioRxiv IDs (format: `BIORXIV/YYYY/NNNNNN` or DOIs like
   `10.1101/...` or `10.64898/...`) from the bioRxiv screenshot
4. Also check if user mentioned any Zenodo papers — collect titles
5. Present the extracted list to the user for confirmation before proceeding

**If quick update (IDs provided or described):**
1. Parse the provided IDs
2. Confirm with user if ambiguous

**If Zotero export provided:**
1. User points to the exported `.bib` file
2. Extract arXiv IDs from `eprint`, `url`, or `doi` fields (pattern: `arXiv.YYMM.NNNNN`)
3. Extract bioRxiv DOIs from `doi` fields (pattern: `10.1101/...` or `10.64898/...`)
4. Papers with neither arXiv nor bioRxiv IDs are treated as "old published" — reuse existing

## Phase 2: Read Current State

1. Read `site/bib/publications.bib` to know what's already there
2. Build an index: `bib_key -> {title, doi, arxiv_id, year}` for matching
3. Note which PDFs already exist in `site/static/publications/`

## Phase 3: Fetch Latest Metadata + PDFs

For each arXiv ID:
1. Query `http://export.arxiv.org/api/query?id_list={ID}&max_results=1`
2. Parse XML response for: title, authors, year, abstract, primary_category,
   doi (if published), journal_ref (if published)
3. Download PDF from `https://arxiv.org/pdf/{ID}` to `site/static/publications/{key}.pdf`
4. Wait 1 second between requests (arXiv rate limit: 1 req/sec)

For each bioRxiv/medRxiv DOI:
1. Query `https://api.crossref.org/works/{DOI}` for metadata (title, authors, date)
2. Compare title against current bib — flag if changed
3. Download PDF from `https://www.biorxiv.org/content/{DOI}v1.full.pdf`
   (or `medrxiv.org` if medRxiv) — use browser-like headers, bioRxiv blocks plain requests
4. Remove any bogus `pages` fields (e.g., `2026--02` artifacts from prior imports)
5. Add `doi` field if missing
6. Wait 1 second between requests

**Important metadata handling:**
- If arXiv returns `journal_ref` or `doi` → paper is published.
  Set entry type to `article`, add journal/doi fields.
- If bioRxiv has a published DOI link via CrossRef → note it but keep
  bioRxiv as source (user may want to update manually)
- Always use the LATEST title from the API (user may have updated it)
- Always use the LATEST author list from the API

## Phase 4: Generate BibTeX Key

Use this pattern: `{first_author_last_name}_{first_content_word}_{year}`

- `first_author_last_name`: lowercase, ascii only
- `first_content_word`: first non-stop-word in title (>3 chars), lowercase
- `year`: 4 digits
- Stop words: a, an, the, of, for, in, on, with, and, or, by, to, from,
  via, under, based, using, towards, data, new, improved, approach

If the paper already exists in `publications.bib` (matched by arXiv ID,
DOI, or fuzzy title match at 85% threshold), **keep the existing key**.

## Phase 5: Write Website Updates

Use a Python script via Bash to do the actual writing. The script should:

1. **Read existing `publications.bib`** — parse all entries
2. **Match new entries against existing** — by arXiv ID first, then DOI, then fuzzy title
3. **For matched entries:** update metadata fields (title, authors, year,
   journal_ref, doi) but keep the existing bib key. Download new PDF
   overwriting the old one.
4. **For new entries:** add to bib file, download PDF
5. **Write updated `publications.bib`**
6. **Run `bib2json.py`:**
   ```bash
   python3 scripts/bib2json.py site/bib/publications.bib site/data/publications.json site/data/pub_topics.yaml
   ```

## Phase 6: Update Topics

1. Read `site/data/pub_topics.yaml`
2. For any new entries not in the topics file, add them with auto-suggested
   topics based on title keywords
3. **Never modify existing topic assignments**
4. Report new entries that need topic review

## Phase 7: Website Review Summary

Print a clear summary of website changes:

```
=== WEBSITE UPDATE ===

UPDATED (metadata/PDF refreshed):
  - asiaee_fairness_2026 (arXiv:2602.05144) — title changed

NEW (added to publications.bib):
  + asiaee_newpaper_2026 (arXiv:2604.12345) — needs topic assignment

NEWLY PUBLISHED (preprint → journal):
  ! asiaee_explaining_2020 — now in Journal of Computational Biology

REUSED PDF (no arXiv/bioRxiv, kept existing):
  ~ cho_elastic_2019 — PDF unchanged

ZENODO (manual PDF needed):
  ? "Keystone Epitope Theory..." — provide PDF to site/static/publications/

MISSING PDF (no source found):
  ? "Some Paper Title" — no arXiv/bioRxiv/existing PDF

TOPICS TO REVIEW:
  - asiaee_newpaper_2026: [auto-suggested: Causal Inference]
```

---

## Phase 8: Update CV Bib Files

Now apply the `/update-cv-pub` logic internally (do NOT invoke it as a
separate skill — execute its procedure inline).

### 8a: Pull CV repo
```bash
cd /home/amir/repo/Amir-Asiaee-CV && git pull
```
If the repo doesn't exist:
```bash
cd /home/amir/repo && git clone git@github.com:aasiaeet/Amir-Asiaee-CV.git
```

### 8b: Read CV bib files
1. Read `submited.bib` — parse all entries
2. Read `papers.bib` — parse all entries

### 8c: Sync preprints with website

For each paper that was just processed in Phases 1–7:

**If paper is a preprint (not published):**
- Check if it exists in `submited.bib` (match by title or arXiv DOI)
- If exists: update title, authors if changed. Add arXiv/bioRxiv DOI if missing.
- If not exists: add new entry to `submited.bib`
- Author format MUST be: `{\textbf{Asiaee}}, {\textbf{Amir}}` (LaTeX bold)
- Use `journal = {arXiv}` or `journal = {bioRxiv}` as appropriate
- Include `doi = {10.48550/arXiv.YYMM.NNNNN}` for arXiv papers

**If paper is published (arXiv returned `journal_ref` or `doi`):**
- Check if it's in `submited.bib` → flag for moving to `papers.bib`
- Check if it's already in `papers.bib` → update metadata if needed
- **Do NOT auto-move** — flag and ask user for confirmation

**Zenodo entries:**
- Do not modify. Just ensure they exist in `submited.bib`.

### 8d: Report CV changes

```
=== CV UPDATE ===

UPDATED in submited.bib:
  - asiaee_fairness_2026 — added doi: 10.48550/arXiv.2602.05144
  - asiaee_widespread_2026 — title updated

NEW in submited.bib:
  + asiaee_newpaper_2026

PUBLISHED (needs confirmation to move to papers.bib):
  ! asiaee_transcriptome_2025 — now in Int J Mol Sci, vol 26, 2025
    Say "move it" to move, or "skip" to leave in submited.bib

NO CHANGES NEEDED:
  12 entries already up to date
```

**Wait for user confirmation on any published-paper moves before proceeding.**

## Phase 9: Compile CV

After CV bib files are finalized:

```bash
cd "/home/amir/repo/Amir-Asiaee-CV"
pdflatex -interaction=nonstopmode "Amir Asiaee - CV.tex"
bibtex art
bibtex pre
pdflatex -interaction=nonstopmode "Amir Asiaee - CV.tex"
pdflatex -interaction=nonstopmode "Amir Asiaee - CV.tex"
```

Check for errors in the log. If bibtex warnings about missing entries,
report them but continue (non-fatal).

## Phase 10: Copy CV PDF to Website

```bash
cp "/home/amir/repo/Amir-Asiaee-CV/Amir Asiaee - CV.pdf" \
   "/home/amir/repo/aasiaeet.github.io/site/static/cv/Amir-Asiaee-CV.pdf"
```

Verify the copy:
```bash
ls -la "/home/amir/repo/aasiaeet.github.io/site/static/cv/Amir-Asiaee-CV.pdf"
```

## Phase 11: Push Both Repos

### 11a: Commit and push CV repo
```bash
cd /home/amir/repo/Amir-Asiaee-CV
git add papers.bib submited.bib "Amir Asiaee - CV.pdf"
git commit -m "Update publications and recompile CV

Co-Authored-By: Claude <noreply@anthropic.com>"
git push
```

### 11b: Commit and push website repo
```bash
cd /home/amir/repo/aasiaeet.github.io
git add site/bib/publications.bib \
        site/data/pub_topics.yaml \
        site/static/publications/*.pdf \
        site/static/cv/Amir-Asiaee-CV.pdf
git commit -m "Update publications and CV

Co-Authored-By: Claude <noreply@anthropic.com>"
git push
```

**Important:** Do NOT add `site/data/publications.json` or `site/public/`
— these are gitignored.

---

## Final Summary

Print a combined summary:

```
=== ALL DONE ===

Website: X papers updated, Y new, Z PDFs downloaded
CV: A entries updated in submited.bib, B moved to papers.bib
CV PDF: compiled (N pages), copied to website

Pushed:
  - aasiaeet/Amir-Asiaee-CV (commit: abc1234)
  - aasiaeet/aasiaeet.github.io (commit: def5678)

Manual action needed:
  - Assign topics for: [list]
  - Zenodo PDFs missing: [list]
```

---

## Important Rules

1. **Always fetch latest metadata AND latest PDF** from arXiv/bioRxiv.
   Never skip the PDF even if one exists — the user may have posted a new version.

2. **Reuse existing PDFs** only for papers that have NO arXiv/bioRxiv ID
   (old published papers, Zenodo). Report the name so user can update if needed.

3. **Never delete entries** from `publications.bib` or CV bib files. Only add or update.

4. **Never modify topic assignments** in `pub_topics.yaml`. Only add new entries.

5. **Website bib format**: clean, no LaTeX markup in author names
   (plain: `Asiaee, Amir`).

6. **CV bib format**: LaTeX bold for user's name:
   `{\textbf{Asiaee}}, {\textbf{Amir}}`.

7. **PDF naming**: `{bib_key}.pdf` in `site/static/publications/`

8. **Validate PDFs**: check that downloaded file starts with `%PDF` and is >2KB.
   If not, delete and flag as missing.

9. **Rate limiting**: 1 second between arXiv requests, 1 second between
   CrossRef requests. arXiv and bioRxiv APIs do NOT ban for normal usage.

10. **medRxiv**: same as bioRxiv but use `medrxiv.org` for PDF URL.

11. **Do NOT query Google Scholar**. Ever. It rate-limits aggressively.

12. **The filename `submited.bib` has a typo** (one t). Keep it as-is.

13. **Do NOT auto-move published papers** from `submited.bib` to `papers.bib`
    without user confirmation.

14. **Do NOT add `site/data/publications.json` or `site/public/` to git** — gitignored.
