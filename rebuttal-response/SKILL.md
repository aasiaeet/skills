---
name: rebuttal-response
description: Process author rebuttals to your peer review. Transcribes rebuttal screenshots into a local markdown file, evaluates each response point-by-point against the original review, drafts a rebuttal acknowledgement, and optionally suggests a follow-up response. Invoke with the paper directory path.
argument-hint: <paper-directory>
---

# Skill: `rebuttal-response` --- Evaluating Author Rebuttals

## What This Is

A workflow for handling author rebuttals during the discussion phase of peer
review. It:

1. **Transcribes** rebuttal screenshots into a clean local markdown file
2. **Evaluates** each response point-by-point against your original review
3. **Drafts** a rebuttal acknowledgement for the venue's form
4. **Optionally suggests** a follow-up message to the authors
5. **Recommends** whether to adjust your rating

## How to Use It

```
/rebuttal-response <paper-directory>
```

The directory should already contain:
- `review_local.md` (your original review)
- `private_notes.md` (your private notes)
- One or more screenshots of the author rebuttal (PNG/JPG), provided by the
  user in the conversation (not necessarily saved to disk)

---

## Phase 0: Gather Inputs

### 0a. Read the original review and private notes

Read `<paper-directory>/review_local.md` and `<paper-directory>/private_notes.md`
to understand what concerns were raised.

### 0b. Read the rebuttal screenshots

Read every screenshot the user provides. These are screenshots from OpenReview
(or CMT, HotCRP, etc.) showing the authors' rebuttal text.

### 0c. Transcribe the rebuttal

Create `<paper-directory>/rebuttal.md` with a faithful transcription of the
authors' response. Preserve:
- The structure and numbering the authors used
- All math (use standard single-backslash LaTeX, same as `review_local.md`)
- Tables, if any (use markdown tables)
- Emphasis and formatting

Use this format:

```markdown
# Author Rebuttal: [Paper Title]

**Paper ID**: [if known]
**Venue**: [if known]
**Rebuttal date**: [from the screenshot metadata if visible]
**Transcribed**: [today's date]

---

[Full rebuttal text, preserving the authors' structure]
```

If any text in the screenshots is unclear or cut off, mark it with
`[unclear: ...]` or `[truncated]`.

---

## Phase 1: Point-by-Point Evaluation

For each concern the authors address, evaluate whether their response is:

- **Fully resolved**: The response directly addresses the concern with
  evidence, analysis, or a convincing argument. No further action needed.
- **Partially resolved**: The response addresses some aspect but leaves
  gaps, or the new evidence is suggestive but not conclusive.
- **Not resolved**: The response misunderstands the concern, sidesteps it,
  or provides insufficient evidence.

### Evaluation criteria

For each point:

1. **What was the original concern?** (brief recap)
2. **What did the authors say?** (brief summary of their response)
3. **Is this convincing?** Assess:
   - Did they provide new experiments/analysis, or just arguments?
   - Do new results actually address the concern or a different one?
   - Are claimed fixes verifiable from the rebuttal text alone?
   - Did they acknowledge limitations honestly?
4. **Verdict**: Fully resolved / Partially resolved / Not resolved
5. **Residual concern** (if any): What remains unaddressed?

### What counts as a good rebuttal response

- New experiments or analysis that directly test the reviewer's concern
- Quantitative evidence (not just "we believe" or "we will add")
- Honest acknowledgement of limitations with a clear plan
- Pointing to existing results the reviewer may have missed (with
  specific references to sections/tables)

### What does NOT resolve a concern

- Promises to add things in the camera-ready without evidence
- "We agree and will revise the text" for substantive technical concerns
  (fine for minor writing issues)
- Responding to a different question than what was asked
- Hand-waving arguments without supporting data

---

## Phase 2: Write the Evaluation Document

Create `<paper-directory>/rebuttal_evaluation.md`:

```markdown
# Rebuttal Evaluation: [Paper Title]

**Paper ID**: [if known]
**Venue**: [if known]
**Date**: [today]
**Reviewer**: Amir Asiaee

## Overall Assessment of Rebuttal

[2-3 sentences: Did the rebuttal change your view of the paper? Did the
authors engage substantively with your concerns?]

**Rating change recommendation**: [No change / Raise by 1 / Lower by 1 /
Raise by 2 / etc., with brief justification]

**Original rating**: [from review_local.md]
**Recommended new rating**: [same or adjusted]

---

## Point-by-Point Evaluation

### [Concern label from rebuttal, e.g., "Q1 (multi-step cascades)"]

**Original concern**: [1-2 sentence recap]

**Authors' response**: [Brief summary of what they said]

**Verdict**: [Fully resolved / Partially resolved / Not resolved]

**Assessment**: [Why you reached this verdict. Be specific.]

**Residual concern**: [If any, what remains. If fully resolved, omit.]

---

[Repeat for each point]

---

## Minor Issues

**Addressed**: [List which minor issues the authors agreed to fix]
**Not addressed**: [Any that were ignored or dismissed]

---

## Summary

| Concern | Verdict | Impact on Assessment |
|---------|---------|---------------------|
| [label] | [verdict] | [brief note] |
| ... | ... | ... |

**Concerns fully resolved**: X of Y
**Concerns partially resolved**: X of Y
**Concerns not resolved**: X of Y
```

---

## Phase 3: Draft the Venue Acknowledgement

Different venues have different rebuttal acknowledgement forms. Adapt to
whatever the user describes or shows in screenshots.

### ICML-style (three options)

ICML asks reviewers to select one of:
- **(a) Fully resolved** -- concerns adequately addressed, consider adjusting
  score
- **(b) Partially resolved** -- follow-up questions for authors
- **(c) Partially resolved or unresolved** -- remaining concerns affect core
  tenets; significant update needed

**Selection logic:**
- Choose **(a)** only if ALL major concerns are fully resolved and you are
  raising your score
- Choose **(b)** if some concerns are resolved but you have specific
  follow-up questions
- Choose **(c)** if major concerns remain unresolved and they affect your
  fundamental assessment
- When in doubt between (a) and (b), prefer (b) --- it is the most common
  and leaves room for discussion

**Reasons field:** Write a SHORT response (one paragraph, 2-5 sentences)
**addressed directly to the authors** as a natural conversation. Think of
it as a brief reply in a discussion thread, not a structured report.

**Tone and style rules:**
- Use second person ("your clarification", "you showed") not third person
  ("the authors clarified", "they showed")
- **Do NOT use shorthand labels** like "Q1", "W2", "Concern 3" to refer
  back to your original review. Humans don't do this in conversation.
  Instead, refer to the substance ("your clarification about cascades",
  "the sensitivity sweep")
- **Minimize numbers**: citing one key number from the rebuttal is fine,
  listing many is not. Pick the single most convincing data point if any.
- **Minimize math**: avoid math notation unless it is essential to the
  point. Prefer plain English ("acceptance rate" not "$\mathbb{E}[p_e]$")
- **Do NOT enumerate every concern**: only mention what actually changed
  your mind or what remains unresolved. Skip concerns that were minor or
  where you simply agree.
- **Keep it to one paragraph** for option (a). Option (b) may need a
  second short paragraph for follow-up questions. Option (c) may need
  2-3 sentences explaining what remains.
- A brief "thank you for your response" is sufficient; no need for
  elaborate praise

The response should:
- State briefly what convinced you (if anything changed)
- If (b): pose the specific follow-up question(s) directly
- If (a): mention the new score in one sentence at the end
- If (c): state plainly which core issue remains

### Other venues

- **NeurIPS**: Similar to ICML but may have different option labels. Adapt.
- **AAAI/IJCAI**: May not have structured forms; just a free-text response.
- **Journals**: Typically no rebuttal form. Skip this phase.
- **Unknown**: Ask the user what format the venue expects.

### Formatting rules for OpenReview text fields

Same rules as `review_openreview.md`:
- Inline math: `$...$` with double-escaped backslashes (`$\\alpha$`)
- Display math: `$$...$$` with double-escaped backslashes
- Markdown: CommonMark (headers, bold, italic, lists, tables)
- No `\emph`, `\textbf` --- use `*italic*`, `**bold**`
- No images or inline HTML
- No em-dashes (---). Use commas, semicolons, or rephrase.

Create two files:
- `<paper-directory>/rebuttal_ack_local.md` --- locally readable version
  (single-backslash math)
- `<paper-directory>/rebuttal_ack_openreview.md` --- copy-pastable version
  (double-escaped math)

Both files should contain:
1. The recommended option (a/b/c or venue equivalent)
2. The reasons text

---

## Phase 4: Decide Whether to Respond to the Authors

Evaluate whether posting a follow-up response is worthwhile. Consider:

### Respond if:
- You have specific follow-up questions that could clarify remaining concerns
- The authors misunderstood your point and a brief clarification would help
- New information from the rebuttal changes the nature of a concern
- The discussion could genuinely influence the final decision (yours or
  other reviewers')
- You want to signal to the AC that you engaged seriously

### Do NOT respond if:
- All concerns are resolved (just acknowledge via the form)
- The remaining disagreements are matters of taste, not substance
- Your response would just restate the original concern without new insight
- The conversation has no further consequence (you have made your decision
  and further discussion will not change it or help the authors)
- The rebuttal was perfunctory and further engagement is unlikely to be
  productive

### If responding:

Draft a SHORT follow-up (100-250 words max, shorter is better). The tone
should be:
- Appreciative of the effort
- Specific about what was resolved and what remains
- Direct about any follow-up questions
- Constructive, not argumentative

Create:
- `<paper-directory>/followup_local.md` --- locally readable
- `<paper-directory>/followup_openreview.md` --- copy-pastable (double-escaped)

If NOT responding, explicitly say so and explain why. Do not create the
followup files.

---

## Phase 5: Present to the User

After writing all files, present:

1. **Rebuttal quality**: One-sentence overall assessment
2. **Verdict table**: The summary table from rebuttal_evaluation.md
3. **Recommended option**: (a), (b), or (c) with brief justification
4. **Rating change**: Whether to adjust and why
5. **Response recommendation**: Whether to post a follow-up and why
6. **Paths to all output files**

Ask the user:
- Do they agree with the assessment?
- Do they want to adjust the tone or content?
- Do they want to change the option selection?
- Should the follow-up be posted or suppressed?
- Is there anything from the rebuttal they want to discuss further?

---

## Important Principles

### Fairness
- Give the authors credit for effort and responsiveness
- If a concern is genuinely resolved, say so clearly. Don't hold grudges.
- If new experiments or analysis address the concern, that counts even if
  the results are imperfect
- Distinguish between "the authors didn't do what I asked" and "what they
  did doesn't address the concern." Sometimes authors address the spirit
  of a concern through a different approach than suggested.

### Intellectual honesty
- If the rebuttal reveals you were wrong about something, acknowledge it
- If the rebuttal makes a good point you hadn't considered, factor it in
- Don't move the goalposts: if the authors did exactly what you asked,
  don't invent new requirements
- If you are now less sure about a weakness, say so

### Calibration
- A rebuttal that resolves all concerns should lead to a score increase
- A rebuttal that resolves no concerns should not automatically lead to a
  score decrease (the paper is the same paper)
- Most rebuttals partially resolve concerns. A small score increase (e.g.,
  5 to 6, or 6 to 7) is appropriate if the overall picture improved
- Don't change scores dramatically based on rebuttals alone; the paper
  itself is the primary evidence

### Brevity
- The acknowledgement and any follow-up should be SHORT
- Reviewers who write walls of text in discussion phase signal insecurity
- A confident, concise response carries more weight with ACs
- If your assessment hasn't changed, a few sentences suffice

### No em-dashes
- Never use em-dashes (---) in any output. Rephrase using commas,
  semicolons, "namely", "specifically", "in particular", or split into
  two sentences.
