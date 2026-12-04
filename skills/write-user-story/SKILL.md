---
name: write-user-story
description: Turn an issue or request into a refined user story with acceptance criteria, a short technical approach, and a testing plan. Use whenever asked to write, refine, split, or plan a user story or feature before implementation, even if the user just describes a change they want.
---

# Write user story

Goal: an implementable, atomic story, agreed before any code is written.

## Steps
0. Read the latest prompt in `docs/prompts/` (if any) and `docs/observations/discussion-notes.md`. Decisions and requirements there override your assumptions.
1. **Draft** using the template below, based on the request and the codebase assessment.
2. **Refine by questioning** ("grill me"): ask me the 3-5 most important open questions (ambiguous behavior, edge cases, scope boundaries, error cases). Wait for answers, then update the story.
3. **Technical approach**: which files and layers change, what stays untouched, any trade-offs and the option chosen. Make it succint, no need to give very detailed technical design, just a "recipe" of what could be done. Actual technical paths should be done at the moment of implementing.
4. **Test plan**: for each acceptance criterion, name the test level (unit, integration, e2e) and why that level is enough.
5. **Atomicity check**: can this be delivered and tested on its own, in one small slice? If not, propose a split.

## Template
**As a** <role>, **I want** <capability>, **so that** <value>.

**Acceptance criteria** (Given / When / Then, each one testable):
1. Given ..., when ..., then ...
2. ...

**Out of scope**: ...
**Assumptions**: ...
**Open questions**: ...

## Output
Story, technical approach, test plan (table: criterion / test level / notes), atomicity verdict.
Stop and wait for my approval before implementing.