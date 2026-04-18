---
name: vault-init
description: Safely populate the Obsidian vault from an existing project. Reads project artifacts (progress reports, decisions, meeting notes, Claude memory), previews what it will create, and writes to the vault. Never modifies or moves anything in the project repo. Safe to run on half-finished or messy projects.
argument-hint: <project-directory>
---

# Skill: `vault-init` — Populate Vault from Existing Project

## What This Is

A skill that reads an existing project directory, discovers all knowledge
artifacts, and ports them into the Obsidian vault at `/fast/vault/research/`.

**Safety guarantees:**
- NEVER modifies, moves, renames, or deletes anything in the project repo
- NEVER changes existing files in the repo (no renaming, no archiving)
- Only READS from the repo and WRITES to the vault
- Creates a `.vault` bridge file in the repo root (the only new file in the repo)
- Appends a vault reference block to CLAUDE.md/AGENTS.md if they exist (non-destructive)
- Shows a full preview of what it will create and asks for approval before writing
- Safe to run on half-finished, messy, or in-progress projects
- Idempotent: if a vault project already exists, it updates rather than duplicates

## How to Use It

```
/vault-init <project-directory>
/vault-init .                         → use current working directory
/vault-init ~/repo/causal-rl
/vault-init ~/repo/speciation
```

---

## Constants

```
VAULT_ROOT = /fast/vault/research
SCHEMA     = /fast/vault/research/.vault-schema
TEMPLATES  = /fast/vault/research/_templates
LOG        = /fast/vault/research/log.md
```

---

## Phase 1: Scan the Project

### 1a. Identify the project directory

Use `$ARGUMENTS` as the project directory path. If `.`, use the current
working directory. Resolve to an absolute path.

### 1b. Check if already registered

Look for a `.vault` file in the project root. If found, read it — the project
is already registered. Report the existing project ID and ask the user if they
want to update/re-scan (adding new artifacts found since last init) or abort.

### 1c. Scan for artifacts

Search the project directory for these artifact types. For each, note the
file path, approximate size, and a brief content summary (first few lines).

**PROGRESS.md files:**
```
Find: **/PROGRESS.md, **/progress.md
Read: Each one. Note dates mentioned, status, venue target.
```

**CLAUDE.md / AGENTS.md files:**
```
Find: CLAUDE.md, AGENTS.md at repo root or in subdirectories
Read: Extract project description, structure notes, conventions.
```

**Meeting notes:**
```
Find: **/meetings/*.md
Read: Extract dates, attendees, key decisions mentioned.
```

**Technical / standalone notes:**
```
Find: **/notes/*.md, **/notes/*.Rmd, **/_notes/*.md
Read: Each one. Classify as technical explainer, design rationale,
      derivation, or general note. Note the topic and any links to
      specific code or methodology.
```

**Claude Code memory files:**
```
Find: ~/.claude/projects/-{path-encoded}/memory/MEMORY.md
  where {path-encoded} is the project path with / replaced by - and leading -
  e.g., ~/repo/causal-rl → -home-amir-repo-causal-rl
Read: MEMORY.md index, then each referenced memory file.
Extract: project status, collaborator info, preferences, deadlines.
```

**Edit instruction files:**
```
Find: **/*INSTRUCTIONS*.md, **/*PROMPT*.md, **/*EDIT*.md
Note: These are reference artifacts — summarize but don't port in full.
```

**Paper directories (for sub-project detection):**
```
Find: Subdirectories containing .tex files with \begin{document}
Each one may be a separate paper/sub-project.
Also check for: paper1/, paper2/, doc/, etc. naming patterns.
```

**README or project description:**
```
Find: README.md, README, ABOUT.md
Read: Extract project purpose and description.
```

**Email correspondence:**
```
Find: **/emails/, **/emails.md, **/emails-*.md
Read: Each email file or directory. Note dates, sender/recipient,
      subject/topic, and any decisions or action items.
Emails are primary source material — they capture PI feedback,
reviewer comments, and strategic direction that shapes the project.
```

**Datasets documentation:**
```
Find: **/datasets.md, **/data_dictionary.md
Note: Reference only, don't port.
```

### 1d. Detect sub-projects

Look for signs of multiple papers in one repo:
- Multiple directories with `.tex` files (paper1/, paper2/)
- Multiple PROGRESS.md files in different subdirectories
- Claude memory mentioning multiple papers
- Directory names like `paper1`, `paper2`, `doc/paper_a`

If detected, note each sub-project with its subdirectory path.

### 1e. Infer project metadata

From all scanned artifacts, infer:
- **Title**: Best human-readable description of the project
- **Aliases**: The repo folder name, any short names found in docs, any names
  used in Claude memory
- **Status**: Current status from PROGRESS.md or Claude memory
- **Venue**: Target venue/journal from PROGRESS.md or Claude memory
- **Deadline**: Any mentioned deadlines
- **Collaborators**: Names mentioned in meeting notes, PROGRESS.md, memory
- **Submission history**: Any mentions of rejections, revisions, resubmissions
- **Domain tags**: Infer 1-3 domain tags from content (e.g., causal-inference,
  synthetic-data, immunology)

---

## Phase 2: Present the Plan

### 2a. Show the scan results

Present to the user:

```
## Scan Results for ~/repo/{project-name}

### Detected Identity
- **Suggested title:** {title}
- **Suggested aliases:** {list}
- **Current status:** {status}
- **Venue:** {venue}
- **Collaborators:** {names}

### Sub-Projects Detected
- paper1/ → "{paper 1 title}" (from its .tex or PROGRESS.md)
- paper2/ → "{paper 2 title}"
  (or: "No sub-projects detected — single project")

### Artifacts Found
- PROGRESS.md (N files, date range: YYYY-MM to YYYY-MM)
  → Will create: N progress notes in vault
- Meeting notes (N files)
  → Will create: N meeting notes in vault
- Claude memory (N files)
  → Will integrate into project _index.md
- Decisions detected in PROGRESS.md (approximately N)
  → Will create: N decision notes in vault
- Technical / standalone notes (N files)
  → Will create: N notes in vault
- Email correspondence (N files/directories)
  → Will create: N email notes in vault (verbatim, with key points extracted)

### What Will Be Created in Vault
1. 01-Projects/{project-slug}/_index.md — Project hub
2. 01-Projects/{project-slug}/{paper-slug}/... — Sub-projects NESTED inside parent
3. 01-Projects/{project-slug}/{paper-slug}/_progress/YYYY-MM-DD-slug.md × N
4. 01-Projects/{project-slug}/{paper-slug}/_decisions/YYYY-MM-DD-slug.md × N
5. 07-Meetings/YYYY-MM-DD-slug.md × N
6. 01-Projects/{project-slug}/notes/{slug}.md × N (technical notes)
7. 04-People/{name}.md × N (new collaborator stubs)
8. .vault file in repo root

### What Will NOT Be Touched
- All existing files in the repo remain untouched
- PROGRESS.md stays where it is (not moved, not archived)
- Meeting notes stay where they are
- Claude memory files stay in ~/.claude/
```

### 2b. Ask for approval and corrections

Ask the user:
1. Does the title look right? Any corrections?
2. Are the sub-projects correctly identified?
3. Any artifacts to skip?
4. Should I proceed?

**Wait for explicit approval before writing anything.**

If the user says "just register, don't port" — only create the project hub
and `.vault` file, skip artifact porting.

---

## Phase 3: Register the Project

### 3a. Generate project ID and choose folder name

Generate `p-{6 random hex chars}` — stored in frontmatter only, NOT in the
folder name.

Choose a **human-readable folder slug** from the project title:
- `speciation-portfolio`, `drug-response-prediction`, `ovb-generalization`
- Lowercase, hyphenated, 2-4 words
- This is what the user sees in Obsidian's sidebar — it MUST be meaningful

### 3b. Create vault project directory

```
{VAULT_ROOT}/01-Projects/{project-slug}/
  _index.md
  progress/
  decisions/
  notes/
```

### 3c. Write `_index.md`

Use the template from `{TEMPLATES}/project-index.md`. Fill in all fields from
the scanned metadata:

```yaml
---
id: p-{id}
type: project
title: "{title}"
aliases: ["{repo-folder-name}", "{any other aliases}"]
status: {inferred status}
attention: medium
priority: 5
venue: {venue if known}
deadline: {deadline if known}
submissions:             # populate if rejection/resubmission history found
  - venue: ICML 2026
    status: rejected
    preprint: false        # true for arXiv, bioRxiv, medRxiv, etc.
    date: 2026-01-15
    notes: "{brief reason if known}"
collaborators: []        # will be filled with wikilinks as people notes are created
repo: {absolute repo path}
children: []             # will be filled if sub-projects are created
last_touched: {today}
next_review: {today + 7 days}
waiting_on: []
visits: [{today}]
tags: [kind/project, state/{status}, {domain-tags}]
---
```

Fill in the body sections from the scanned artifacts with FULL DEPTH:
- **Summary**: 2-3 paragraphs synthesized from README, CLAUDE.md, and PROGRESS.md.
  Include enough mathematical/technical detail that the user can reload context
  after weeks away.
- **Current State**: From the latest PROGRESS.md or Claude memory. Include key
  result numbers, tables, "do we have a win?" assessments.
- **Next Action**: From the latest PROGRESS.md "Next Steps"
- **Blockers**: With technical explanation of WHY things are blocked
- **Open Questions**: From PROGRESS.md if mentioned

### 3d. Create `.vault` bridge file in the repo

Write `{project-dir}/.vault`:

```yaml
vault: /fast/vault/research
project_id: p-{id}
vault_path: 01-Projects/{project-slug}
```

If sub-projects were detected, include:
```yaml
subprojects:
  - id: p-{id}-paper1
    subpath: paper1/
    vault_subpath: paper1-{description-slug}
  - id: p-{id}-paper2
    subpath: paper2/
    vault_subpath: paper2-{description-slug}
```

### 3e. Update repo's CLAUDE.md

If the repo has a `CLAUDE.md`, append the vault reference block:

```markdown

## Long-Term Memory (Vault)
This project's knowledge base: see .vault for path and ID.
Do NOT write to the vault unless explicitly asked.
When asked, read /fast/vault/research/.vault-schema for procedures.
Trigger: "commit to memory", "save to vault", "register this decision"
```

If no `CLAUDE.md` exists, create a minimal one with just this block plus a
one-line project description.

Similarly for `AGENTS.md` if it exists.

### 3f. Register sub-projects (if detected)

Sub-projects are NESTED inside the parent folder, not siblings:

For each sub-project:
1. ID: `p-{parent-id}-{label}` (e.g., `p-a1b2c3-paper1`) — in frontmatter only
2. Choose a human-readable folder name: `{label}-{short-description}`
   - e.g., `paper1-interventional-sparsification`, `paper2-mediator-localization`
   - The label part (paper1, paper2) stays copy-paste friendly
3. Create NESTED under parent:
   `01-Projects/{parent-slug}/{label}-{description}/` with `_index.md`,
   `progress/`, `decisions/`
4. `_index.md` gets `parent:` field linking to parent `_index`
5. Parent's `_index.md` gets updated `children:` list with wikilinks
   using relative paths: `[[{label}-{description}/_index|Paper 1: Title]]`
6. `.vault` in repo gets updated `subprojects:` list with `vault_subpath:`

---

## Phase 4: Port Artifacts

### 4a. Port PROGRESS.md files

For each PROGRESS.md found:

1. Read the entire file.
2. Split into sections by date. PROGRESS.md files typically have entries
   separated by date headers (`**Date:** YYYY-MM-DD` or `## YYYY-MM-DD` or
   `# ... — Progress Report` with a date field).
3. For each date-section, create an atomic progress note:
   - Location: `01-Projects/p-{id}/_progress/YYYY-MM-DD-{slug}.md`
   - Slug: derive from the section's main topic (2-4 words)
   - Frontmatter: `type: progress`, `project:`, `date:`, `prev:` (link to
     chronologically previous note)
   - Content: Restructure into the progress note template sections
     (What Happened, What Was Learned, Decisions Made, Next Steps)
4. If only one date is present (single-entry PROGRESS.md), create one note.
5. If the PROGRESS.md is very large with many dates, create one note per date
   entry. Chain them with `prev:` links.

**If a PROGRESS.md belongs to a sub-project** (e.g., found in `paper1/`),
file the notes under the sub-project, not the parent.

### 4b. Extract decisions

While reading PROGRESS.md files, identify decisions — statements where:
- A choice was made between alternatives
- A methodology/approach was selected
- A direction was changed
- Something was dropped or added with rationale

For each decision found:
1. Create a decision note in `01-Projects/p-{id}/_decisions/YYYY-MM-DD-{slug}.md`
2. Link it to the progress note where it was found
3. Fill in: Decision, Context, Options Considered (if mentioned), Rationale
4. Add the decision link to the progress note's "## Decisions Made" section

Don't over-extract. Only create decision notes for genuinely significant
choices. Minor implementation details are not decisions.

### 4c. Port meeting notes

For each meeting note found:

1. Read the file.
2. Create a meeting note in `06-Meetings/YYYY-MM-DD-{slug}.md`
3. Frontmatter: `type: meeting`, `date:`, `attendees:` (wikilinks to people),
   `projects:` (wikilink to the vault project)
4. Content: Restructure into Key Points, Decisions, Action Items, Notes
5. If decisions were made in the meeting, create separate decision notes and
   link to them.
6. If meeting notes mention specific people, check if they already have notes
   in `03-People/`. If not, create stubs.

### 4d. Port email correspondence

For each email file or email directory found:

1. Read all email content (individual `.md` files, or date-organized
   subdirectories like `emails/2026-03-12/`).
2. Create email notes in `01-Projects/{project-slug}/emails/YYYY-MM-DD-{slug}.md`
   - Slug: derive from sender + topic (2-4 words), e.g., `elizabeth-agep-latency`
   - Group emails from the same date/thread into a single note when they form
     a coherent exchange.
3. Frontmatter:
   ```yaml
   type: email
   date: YYYY-MM-DD
   from: "[[person-name]]"
   to: ["[[person-name]]"]
   project: "[[_index]]"
   source: "{relative path in repo}"
   tags: [kind/email]
   ```
4. Content: Preserve the full email text (these are primary sources — do NOT
   summarize away the original words). Add a brief `## Key Points` section
   at the top extracting: decisions made, action items, and any PI feedback
   that shapes the project direction.
5. If the email contains a significant decision or direction change, also
   create a decision note in `decisions/` and cross-link.
6. If the email mentions people not yet in `04-People/`, note them for stub
   creation.
7. Link all email notes from `_index.md` under a "## Correspondence" section
   (most recent 5, with a note "See emails/ for full history").

**Emails are primary source material.** Unlike progress notes (which are
synthesized), emails preserve the exact words of PIs, collaborators, and
reviewers. Keep them verbatim in the vault.

### 4e. Create collaborator stubs

For each collaborator identified during scanning:

1. Check if `03-People/{firstname}-{lastname}.md` already exists.
2. If not, create a stub with: name, role (if known), institution (if known),
   and a link to the current project.
3. If it exists, update its `projects:` list to include this project.

### 4f. Port technical / standalone notes

For each technical or standalone note found in `**/notes/`, `**/_notes/`:

1. Read the file.
2. Create a note in `01-Projects/{project-slug}/notes/{slug}.md`
   (or under the appropriate sub-project if the note lives inside a
   sub-project directory).
3. Frontmatter:
   ```yaml
   type: note
   title: "{title from first heading or filename}"
   project: "[[_index]]"
   date: {file date from git or filesystem}
   source: "{relative path in repo}"
   tags: [kind/note, {topic tags}]
   ```
4. Content: Synthesize the note into a clean vault note. Preserve
   mathematical content and technical depth. Restructure for clarity
   but do NOT strip substance. Keep LaTeX math blocks intact.
5. If the note explains a methodology choice, also create a decision
   note and cross-link.
6. Link the note from `_index.md` under a new "## Notes" section.

**Synthesize, don't copy.** Restructure for vault conventions but
preserve all technical content. The original stays in the repo.

### 4g. Integrate Claude memory

For each Claude memory file found:

1. **User preference files** (`feedback_*.md`): These stay in Claude's memory
   system. Do NOT port them — they're tool-specific behavioral preferences.
2. **Project status files** (`project_*.md`): Extract key information and
   integrate it into the vault project's `_index.md`:
   - Status, deadline, venue → frontmatter
   - Current state description → "## Current State"
   - Companion papers or dependencies → "## Resources" or cross-project links
3. **Reference files** (`reference_*.md`): Extract useful pointers and add
   them to "## Resources" in `_index.md`.

### 4h. Update project `_index.md` with all links

After all artifacts are ported:

1. Add all progress note links to "## Recent Progress"
   (most recent 5, with a note "See progress/ for full history")
2. Add all decision note links to "## Key Decisions"
3. Add all people links to "## Linked People"
4. Update `collaborators:` in frontmatter with wikilinks to people notes
5. Ensure `last_touched:` is today's date

---

## Phase 5: Finalize

### 5a. Append to vault log

```markdown
## [YYYY-MM-DD] vault-init | {title} | p-{id} initialized from {repo-path}
  - {N} progress notes ported
  - {N} decision notes extracted
  - {N} technical notes ported
  - {N} meeting notes ported
  - {N} collaborator stubs created
```

### 5b. Report to user

```
## Vault Initialization Complete

**Project:** {title}
**Vault ID:** p-{id}
**Vault path:** /fast/vault/research/01-Projects/p-{id}/

### Created:
- Project hub: _index.md
- Progress notes: N
- Decision notes: N
- Technical notes: N
- Meeting notes: N
- Collaborator stubs: N
- Sub-projects: N (if any)

### Bridge file:
- {repo-path}/.vault

### Nothing in your repo was modified or moved.
PROGRESS.md, meeting notes, and all other files remain exactly where they are.

### Next steps:
- Open Obsidian and browse to 01-Projects/p-{id}/ to see the project
- Use /commit-to-memory from this project to add future updates
- The Dashboard will now show this project
```

---

## Important Rules

1. **NEVER modify repo files** (except creating `.vault` and appending to
   CLAUDE.md/AGENTS.md). This is the #1 safety guarantee.

2. **Preview before writing.** Always show the plan and wait for approval.

3. **Synthesize, don't copy.** Progress notes in the vault should be
   restructured into the standard template, not raw copies of PROGRESS.md
   sections. The original PROGRESS.md remains in the repo for reference.

4. **Don't over-extract decisions.** Only genuinely significant choices
   deserve their own decision note. "Fixed a typo in the loss function"
   is not a decision.

5. **Handle messy projects gracefully.** Many projects will have incomplete,
   inconsistent, or minimal documentation. That's fine — create what you can
   from what exists. A project with just a `_index.md` stub and a `.vault`
   file is still valuable.

6. **Reuse existing vault content.** If a collaborator already has a note in
   `03-People/`, link to it rather than creating a duplicate. If a concept
   already exists in `04-Concepts/`, link to it.

7. **Sub-projects inherit the parent's metadata.** If a sub-project's
   PROGRESS.md doesn't mention a venue, inherit from the parent.

8. **Idempotent on re-run.** If the user runs `/vault-init` on a project
   that's already registered, read the existing `.vault` file. Scan for
   NEW artifacts not yet in the vault (by comparing dates/filenames). Only
   create notes for new artifacts. Report what was added vs. what was
   already present.

9. **Date handling.** If a PROGRESS.md entry has no explicit date, use the
   file's git commit date or filesystem modification date. If neither is
   available, use a reasonable estimate from context (e.g., venue deadline
   minus typical lead time).

10. **Alias generously.** Add the repo folder name, any short names from
    docs, any names from Claude memory, and any obvious abbreviations as
    aliases. The user should be able to find the project by whatever name
    they remember.
