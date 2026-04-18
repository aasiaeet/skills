---
name: meeting-transcribe
description: Transcribe an OBS meeting recording (MKV) to MP3, run Whisper, save transcription and MP3 in meetings/, and generate a structured summary in notes/. Invoke with the MKV filename (without path).
argument-hint: <mkv-filename>
---

# Meeting Transcription and Summarization

Given the MKV filename `$ARGUMENTS`, perform the following steps:

## Configuration
- OBS recordings folder: `/home/amir/OBS Video Recordings/`
- The MKV file is at: `/home/amir/OBS Video Recordings/$ARGUMENTS`
- The current working directory is the project repository.

## Phase 1: Setup
1. Verify the MKV file exists at the OBS path.
2. Create `meetings/` directory in the project root if it doesn't exist.
3. Create `notes/` directory in the project root if it doesn't exist.

## Phase 2: Extract date and ID
1. Parse the filename to extract the date and OBS timestamp ID.
   - OBS filenames look like `2026-02-10 13-04-36.mkv` (date: 2026-02-10, ID: 13-04-36).
2. Construct output filenames:
   - MP3: `meetings/YYYY-MM-DD_HH-MM-SS.mp3`
   - Transcription: `meetings/YYYY-MM-DD_HH-MM-SS.txt`
   - Notes: `notes/YYYY-MM-DD_HH-MM-SS.md`

## Phase 3: Convert MKV to MP3
1. Use ffmpeg to extract audio from the MKV file and save as MP3:
   ```
   ffmpeg -i "<obs-path>/$ARGUMENTS" -vn -acodec libmp3lame -q:a 2 "meetings/YYYY-MM-DD_HH-MM-SS.mp3"
   ```
2. Confirm the MP3 file was created successfully.

## Phase 4: Transcribe with Whisper
1. Run Whisper on the MP3 file using the `medium` model with English language:
   ```
   whisper "meetings/YYYY-MM-DD_HH-MM-SS.mp3" --model medium --language en --output_format txt --output_dir meetings/
   ```
2. Whisper will produce `meetings/YYYY-MM-DD_HH-MM-SS.txt`.
3. Confirm the transcription file exists and read its contents.

## Phase 5: Generate Structured Meeting Notes
1. Read the full transcription text.
2. Create a markdown file at `notes/YYYY-MM-DD_HH-MM-SS.md` with the following structure:

```markdown
# Meeting Notes - YYYY-MM-DD

## Attendees
- List names mentioned, with affiliations if identifiable

## Summary
A concise 3-5 sentence overview of the meeting's purpose and outcomes.

## Key Discussion Points
- Bullet points of main topics discussed, with relevant details and context

## Decisions Made
- Any decisions or conclusions reached during the meeting

## Action Items
- [ ] Task description (assigned to: Person, deadline if mentioned)

## Technical Details
- Datasets, methods, models, algorithms discussed
- Key terminology and definitions
- Specific numbers, results, or benchmarks mentioned

## People & Collaboration Notes
- Any new information about collaborators (names, affiliations, roles, expertise, personal details mentioned)
- External contacts or references to other groups

## Ideas & Insights
- Novel ideas proposed
- Open questions raised
- Potential directions for future work

## Relevant for Paper/Project
- Specific content that should be incorporated into papers or project documentation
- References or citations mentioned
- Figures, tables, or analyses requested
```

3. Fill in EVERY section thoroughly based on the transcription. If a section has no relevant content, write "None discussed." Do NOT skip sections.
4. Be comprehensive - capture all useful information, not just high-level summaries. Include specific technical details, terminology explanations, dataset descriptions, and any contextual information that would be valuable for future reference.
5. For action items, clearly mark who is responsible (if mentioned) and any deadlines.

## Phase 6: Offer Vault Commit

After the notes are written and shown to the user, ask:

> "Meeting notes saved to `notes/YYYY-MM-DD_HH-MM-SS.md`.
> Want me to commit these to the vault? (`/commit-to-memory meeting`)"

Do NOT commit automatically — wait for the user to confirm or invoke the skill.
The raw transcription and MP3 stay in the project repo. Only the distilled
meeting notes (decisions, action items, key points) go to the vault.
