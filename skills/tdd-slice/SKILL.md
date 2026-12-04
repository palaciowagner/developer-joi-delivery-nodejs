---
name: tdd-slice
description: Implement an approved user story using strict TDD (red, green, refactor), one acceptance criterion at a time, followed by a self-review. Use when implementing, coding, or extending a feature or story, or when asked to develop with tests first.
---

# TDD slice

Goal: implement the approved story in small, safe, test-first steps.

## For each acceptance criterion, in order
1. **Red**: write one failing test that expresses the criterion. Run it and confirm it fails for the right reason.
2. **Green**: write the minimum code to make it pass. Run the full test suite.
3. **Refactor**: clean up names and duplication while tests stay green. Apply `skills/js-express-guardrails/SKILL.md` (early returns, input validation, null/undefined guards, error handling). Follow the repo's existing patterns, if they exist. Otherwise, suggest to add but with approval checkpoints. Suggest refactors only if they are small and safe, and explain why they are worth it. Run the full test suite at the end.
4. Show me the diff for the slice in a short summary and pause briefly before the next criterion.

## Rules
- Never write production code before a failing test exists.
- One behavior per test. Name tests by behavior, not by method.
- Do not change existing tests to make new code pass unless the behavior truly changed. Say so if it did.
- Run lint and the test commands from AGENTS.md after every slice.

## Self-review before finishing
- [ ] Every acceptance criterion has a test and all tests pass.
- [ ] No unrelated changes in the diff.
- [ ] Follows existing architecture and naming.
- [ ] Passes the self-check in `skills/js-express-guardrails/SKILL.md`.
- [ ] No leftover debug code, TODOs, or commented-out code.
- [ ] Edge and error cases from the story are covered.
- [ ] I can explain every line of this diff.

Finish with a short summary: what changed, how it is tested, and any risks.