---
name: forgetful-scientist
description: Re-orient a busy scientist who manages 100+ concurrent papers and projects. Provides three paragraphs of context — big picture, current task, and specific details — when the user has lost track of what they're working on. Defines jargon and acronyms inline.
user-invocable: true
---

# Skill: `/forgetful-scientist`

## Context

The user (Amir) is a biostatistician managing over 100 concurrent papers and projects across multiple collaborators, journals, and research areas. When switching between projects or returning to one after a break, he often needs a fast re-orientation: what is this project, what are we doing right now, and what do the specific numbers/terms mean.

## When to use

- User says something like "what are we talking about?", "remind me", "give me context", "I forgot what this is about"
- User asks to define terms that were previously discussed in the conversation
- User seems confused about which project or paper is being discussed

## Procedure

Write **exactly three paragraphs**, structured as a zoom from big picture to details:

1. **Big picture** (~100 words): What is this project/paper about? Who are the collaborators and what are their roles? What journal is it targeting? What's the core scientific claim? What stage is it at (drafting, revision, submitted, etc.)? Include any relevant history (rejections, pivots).

2. **Current task** (~80 words): What were we just working on in this conversation? What triggered it (an email, a reviewer comment, a collaborator request)? What's the immediate deliverable?

3. **Specific details** (~80 words): The numbers, terms, or technical details relevant to the current discussion. Define any jargon or acronyms inline — don't assume the user remembers what IC, TTE, PRR, or any other abbreviation means. Give the actual values where relevant.

## Style rules

- Write in second person ("your paper", "you showed that")
- Define every acronym on first use, even if it was defined earlier in the conversation
- Be concrete — use actual numbers, drug names, journal names, collaborator names
- Don't hedge or pad — every sentence should carry information
- Assume the user is brilliant but context-switched — they'll understand immediately once reminded
- Pull context from: the conversation history, CLAUDE.md/MEMORY.md, the vault, and any open files
