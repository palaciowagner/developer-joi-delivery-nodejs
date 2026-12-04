---
name: notes-to-prompt
description: Turn my written observations and live discussion notes into a ready-to-run prompt for the next phase (assess, story, or build), using the prompt template. Use whenever the discussion notes change, before starting any phase, or when asked to create, update, or prepare a prompt from the notes.
---

# Notes to prompt

Goal: convert my raw notes into a precise prompt that triggers the right skill, without inventing anything.

## Inputs (read only, never edit)
- `docs/observations/observations.md`
- `docs/observations/notes/*.md` (the most recent entries and the "Current focus" section decide the phase)

## Steps
1. Read both files. Extract by tag: requirements, constraints, decisions, out of scope, open questions.
2. Decide the phase from "Current focus": assess, story, or build. If it is unclear, ask me.
3. Fill `skills/notes-to-prompt/templates/prompt.template.md` using only what is in the notes and the code. Mark gaps as UNKNOWN and list them under Open questions.
4. If a note contradicts an earlier note or the code, list the conflict under Open questions. Do not resolve it yourself.
5. Save the result to `docs/prompts/<NN>-<phase>.md` (increment NN each time, never overwrite).
6. Show me the prompt and a 3-line summary of what changed since the previous one.

## Rules
- Use my wording for requirements and decisions. Do not rephrase their meaning.
- Keep the prompt short enough to read in under a minute.
- Do not run the prompt. Stop and wait for my approval.
