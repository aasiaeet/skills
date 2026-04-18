---
name: visit
description: Record a project visit in the Obsidian vault. Run this when you finish a meaningful interaction with a project. Lightweight — just appends a timestamp to the project's visits list. No note creation, no synthesis.
argument-hint: "[project-slug]"
---

# Skill: `visit` — Record a Project Visit

## What This Is

A lightweight skill that records "I visited this project" in the vault.
Run it when you finish a meaningful interaction — you discussed something,
made progress, reviewed results, had a conversation. One visit = one session
of engagement, regardless of how many questions were asked.

## How to Use It

```
/visit              → record visit for current project (reads .vault)
/visit paper2       → record visit for a specific sub-project
```

## Procedure

1. Find `.vault` in the current directory (walk up if needed, follow symlinks)
2. Determine the project/sub-project from cwd and `.vault` subprojects
3. Read the project's `_index.md` in the vault
4. Append today's date AND current time to `visits:` as `YYYY-MM-DD HH:MM`:
   ```yaml
   visits: [2026-04-01 09:00, 2026-04-03 14:30, 2026-04-05 10:15, 2026-04-12 16:45]
   ```
   Including the time allows multiple visits per day to be distinguished.
5. Update `last_touched` to today
6. Report ONE line: "Visit recorded for {title} (today: {n}, 7d: {n}, 30d: {n})"

## Important

- Do NOT create any notes, progress reports, or decisions
- Do NOT read or synthesize conversation context
- Do NOT update status or any other fields
- ONLY append to `visits:` and update `last_touched`
- This should be FAST and CHEAP — minimal token usage
