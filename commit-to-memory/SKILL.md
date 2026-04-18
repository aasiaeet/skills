---
name: commit-to-memory
description: Commit durable project memory into the Obsidian research vault on demand. Use only when the user explicitly asks to save something to long-term memory, register a decision, save paper understanding or review notes, file meeting notes, update project status, or register a project. Never trigger automatically.
argument-hint: "[type] [description]"
---

# Skill: `commit-to-memory` — Save to Research Vault

## What This Is

A skill that saves knowledge artifacts from the current conversation into the
user's Obsidian research vault at `/fast/vault/research/`. The vault is a
durable, linked, AI-maintainable memory system for all research projects.

The live source of truth is `/fast/vault/research/.vault-schema`. Read that
file every time before writing. If this skill and the schema ever diverge, the
schema wins.

## How to Use It

```
/commit-to-memory                                    → infer type from conversation context
/commit-to-memory progress                           → save a progress note
/commit-to-memory decision: switched to GNN          → save a decision with hint
/commit-to-memory understanding                      → save paper understanding
/commit-to-memory review                             → save review notes
/commit-to-memory meeting                            → save meeting notes
/commit-to-memory person Alice Chen                  → create/update person note
/commit-to-memory concept distribution shift         → create/update concept note
/commit-to-memory register                           → register current project in vault
/commit-to-memory register-sub paper1                → register a sub-project
/commit-to-memory status submitted                   → update project status
/commit-to-memory rename "New Title"                 → rename project (title + aliases)
```

The argument `$ARGUMENTS` is optional. If omitted, infer the note type and
content from the conversation context. If the user provides a type keyword,
use it. If the user provides additional text after the type, use it as a
content hint.

---

## Constants

```
VAULT_ROOT = /fast/vault/research
SCHEMA     = /fast/vault/research/.vault-schema
TEMPLATES  = /fast/vault/research/_templates
LOG        = /fast/vault/research/log.md
```

---

## Phase 0: Load the Canonical Protocol

Before writing:

1. Read `SCHEMA`.
2. Follow its filing rules, frontmatter rules, and link contracts.
3. Reuse the live templates in `TEMPLATES` when creating new notes.

This skill is guidance for how to apply the schema reliably. It does not
replace the schema.

---

## Phase 1: Discover Project Context

### 1a. Find the `.vault` bridge file

Starting from the current working directory, walk up the directory tree looking
for a `.vault` file. Read it to get:

```yaml
vault: /fast/vault/research
project_id: p-XXXXXX
vault_path: 01-Projects/p-XXXXXX
subprojects:            # optional
  - id: p-XXXXXX-paper1
    subpath: paper1/
```

If the current directory is inside a sub-project's `subpath`, use the
sub-project's ID instead of the main `project_id`.

If no `.vault` file is found by walking up:

- **Check for symlinks.** The current directory may be inside a temporary
  workspace (e.g., a rebuttal repo) that symlinks to the real project repo.
  Look for symlinks named `source`, `code`, or any symlink pointing outside
  the current repo. Follow the symlink target, then walk UP from that target
  looking for `.vault`. This handles the common case of rebuttal/coordination
  repos that point to original paper repos via symlinks.
- If `$ARGUMENTS` starts with `register`, proceed to the Registration flow.
- If the request is for a standalone paper, understanding note, review,
  meeting, person, or concept, proceed directly using the vault filing rules.
- Otherwise, tell the user the project is not registered yet and suggest
  `/commit-to-memory register`.

### 1b. Read the project's `_index.md`

For project-scoped writes, read `{VAULT_ROOT}/{vault_path}/_index.md` to get:

- current status, title, tags
- existing progress notes and decisions for linking
- collaborators, venue, deadline

### 1c. If writing a progress note, find the latest existing one

List files in `{VAULT_ROOT}/{vault_path}/_progress/` sorted by name and note the
last one. The new progress note's `prev:` field should link to it when one
exists.

---

## Phase 2: Determine Note Type

Parse `$ARGUMENTS` for a type keyword. If no argument is given, infer from the
conversation.

| Keyword / Context | Note Type | Filing Location |
|---|---|---|
| `progress` or discussion of work done/results | progress | `{project}/_progress/` |
| `decision` or a choice was made with rationale | decision | `{project}/_decisions/` |
| `understanding` or private interpretation of a paper | understanding | `02-Papers/{slug}/` |
| `review` or assessment of a paper | review-private | `02-Papers/{slug}/` |
| `review-final` or polished review for submission | review-final | `02-Papers/{slug}/` |
| `meeting` or notes from a meeting/discussion | meeting | `06-Meetings/` |
| `person` + name | person | `03-People/` |
| `concept` + topic | concept | `04-Concepts/` |
| `paper` + reference info | paper | `02-Papers/{slug}/` |
| `register` | registration flow | — |
| `register-sub` + label | sub-project registration | — |
| `status` + new status | status update | — |
| `rename` + new title | rename flow | — |
| `comm` or email/collaborator communication | communication | `{project}/_comms/` |

If the type is still ambiguous and the choice materially affects the write,
ask one concise question.

---

## Phase 3: Generate the Note

### 3a. Determine filename

Use the filing rules from `.vault-schema`:

- **Progress / Decision / Communication / Meeting:**
  `YYYY-MM-DD-{slug}.md` where slug is 2-5 lowercase words joined by hyphens.
- **Paper index:** `{firstauthor}{year}-{slug}/_index.md`
- **Understanding / Review:** fixed filenames:
  `understanding.md`, `review-private.md`, `review-final.md`
- **Course:** `minicourse/_index.md` plus `NN-{topic}.md`
- **Person:** `{firstname}-{lastname}.md`
- **Concept:** `{slug}.md`

### 3b. Create necessary directories

If the target directory does not exist, create it.

Examples:

- a new paper directory under `02-Papers/`
- a missing `progress/` or `decisions/` directory for a project
- a `minicourse/` directory under a paper

### 3c. Build frontmatter

Use the required frontmatter fields from `.vault-schema` for the note type.

Always fill:

- `type`
- `date` when applicable
- `project` for project-scoped notes
- `tags`

Type-specific fields from the schema matter:

- Progress: `prev`
- Decision: `status`, `supersedes`
- Paper: `authors`, `year`, `venue`, `projects`
- Understanding: `paper`, `projects`
- Review: `paper`, `venue`
- Meeting: `attendees`, `projects`
- Person: `name`, `role`, `institution`, `projects`
- Concept: `title`, `aliases`, `projects`

Reuse existing domain tags when possible. Do not invent new domain tags
without checking what already exists in the vault.

### 3d. Build content

Synthesize from the conversation. Do not dump the raw chat transcript.

Use the section structure from the live templates in `TEMPLATES`.

The output should be useful to:

- the user's future self
- future AI sessions
- cross-project retrieval

### 3e. Add links

Follow the link contracts in `.vault-schema`.

In practice:

- Progress notes must point to the project hub and should link referenced or
  newly created decisions.
- Decision notes must link the project hub and the evidence that motivated the
  decision.
- Meeting notes must link all attendees and all discussed projects.
- Understanding notes must link the paper hub and should link relevant user
  projects.
- Paper hubs must include the relevant user projects in `projects:`.

When a durable decision is buried in a progress note or meeting summary,
strongly prefer extracting it into a separate decision note so it can be
resurfaced later.

---

## Phase 4: Write the Note

1. Write the note file to the correct location.

2. Update the project's `_index.md` when the note is project-linked:
   - add a wikilink in the appropriate section
   - update `last_touched` to today
   - do NOT modify `visits:` — visits are tracked separately via `/visit`
   - update `status` if the conversation clearly implies a real change
   - update `next_review`, `waiting_on`, or `attention` when the context
     clearly supports it

3. Append to `LOG` using the schema format:

   ```markdown
   ## [YYYY-MM-DD] {action} | {project title} | {note title}
   ```

4. Report back concisely:
   - what was saved
   - where it was saved
   - what it was linked to

---

## Special Flows

### Registration Flow (`/commit-to-memory register`)

Register the current project repo in the vault.

1. Generate a 6-character random hex ID: `p-XXXXXX` — stored in frontmatter only.
   Check `01-Projects/` for collisions.
2. Choose a **human-readable folder slug** from the project title:
   - e.g., `speciation-portfolio`, `drug-response-prediction`
   - Lowercase, hyphenated, 2-4 words — this is what the user sees in Obsidian
3. Gather or ask for the minimum missing metadata:
   - title
   - venue and deadline if relevant
   - aliases if useful
4. Create `{VAULT_ROOT}/01-Projects/{project-slug}/`
5. Create `_index.md` from `{TEMPLATES}/project-index.md`
6. Create empty subdirectories: `progress/`, `decisions/`
7. Create `.vault` in the repo root with `vault_path: 01-Projects/{project-slug}`
8. Add the vault reference block to repo `CLAUDE.md` and/or `AGENTS.md` if
   appropriate
9. Append the registration to `LOG`
10. Report the project slug, ID, and created paths

### Sub-Project Registration (`/commit-to-memory register-sub <label>`)

Register a sub-project such as a paper inside a multi-paper repo.
Sub-projects are NESTED inside the parent folder.

1. Read the parent `.vault`
2. Use ID: `p-{parent-id}-{label}` — in frontmatter only
3. Choose a human-readable folder name: `{label}-{short-description}`
   - e.g., `paper1-interventional-sparsification`, `paper2-mediator-localization`
   - The label part (paper1, paper2) stays copy-paste friendly
4. Create NESTED: `01-Projects/{parent-slug}/{label}-{description}/` with
   `_index.md`, `progress/`, `decisions/`
5. Add `parent:` to the child linking to parent `_index`
6. Add the child to the parent's `children:` using relative wikilinks
7. Update `.vault` in the repo with `subprojects:` list including `vault_subpath:`
8. Append to `LOG`

### Status Update (`/commit-to-memory status <new-status>`)

1. Read `.vault`
2. Update `status:` in the project's `_index.md`
3. Update the corresponding `state/` tag if needed
4. Update `last_touched`
5. Append to `LOG`
6. Report the change

### Rename (`/commit-to-memory rename "New Title"`)

1. Read `.vault`
2. Move the old title into `aliases`
3. Set the new `title`
4. Update `last_touched`
5. Append to `LOG`
6. Report the change and remind the user the folder ID does not change

### Paper Artifacts (`understanding`, `review`, `review-final`, `paper`)

These live under `02-Papers/` rather than under a project folder.

1. Determine the paper identity from context
2. Reuse the existing paper directory if present
3. Otherwise create the paper directory and `_index.md` from the template
4. Write the requested artifact
5. Ensure the paper hub has `projects:` linking to relevant user projects
6. Update relevant project hubs under `## Linked Papers` when appropriate
7. Append to `LOG`

### Communications (`comm`, email, collaborator message, screenshot)

When the user pastes an email, a screenshot of a message, or describes a
collaborator communication:

1. File under `{project}/_comms/YYYY-MM-DD-{slug}.md`
2. Frontmatter:
   ```yaml
   ---
   type: communication
   project: "[[p-XXXXXX/_index]]"
   date: YYYY-MM-DD
   from: "[[firstname-lastname]]"
   tags: [kind/communication]
   ---
   ```
3. Body structure:
   - **Summary** (2-4 sentences distilling the key points and action needed)
   - **Original** (the full verbatim email/message text, preserved exactly)
4. If the communication changes project direction, also create a decision note
5. If the person doesn't have a note in `03-People/`, create a stub
6. If the user shares attachments (PDFs, figures, data files), save them to
   `01-Projects/p-{id}/_assets/` and link from the comm note:
   `![[assets/filename.pdf]]`. The assets folder lives inside the project
   folder so ownership is unambiguous.

### Meeting / Person / Concept Without a Registered Repo

These can be created directly in the vault even when no `.vault` file exists in
the current working directory.

Use the filing rules from `.vault-schema` and only ask a question when the
required project or paper links are truly ambiguous.

---

## Important Rules

1. **On-demand only.** Never trigger automatically.

2. **Synthesize, don't dump.** Distill the durable information from the
   conversation.

3. **Reuse existing tags.** Prefer consistency over novelty.

4. **Link generously.** The value of the vault is in retrieval and traversal.

5. **Do not duplicate repo contents.** Reference repo paths when needed.

6. **Keep filenames short.** The folder path already carries context.

7. **Create person and concept notes when they are clearly durable and likely
   to recur.** Do not create them for every fleeting mention.

8. **Decisions should usually become decision notes.** If one materially
   affects future work, do not leave it buried only in a progress note.

9. **Update the project hub on every project-linked write.** At minimum:
   add the link and update `last_touched`.

10. **Vault contents must remain plain markdown.** Avoid putting durable
    information only into plugin-specific formats.

11. **Respect the anti-patterns in `.vault-schema`.** Especially:
    - do not write unless asked
    - do not create giant notes
    - do not invent locations
    - do not use tags as the only structure
    - do not store raw emails

