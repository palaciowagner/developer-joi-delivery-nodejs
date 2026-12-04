---
name: assess-codebase
description: Pre-assess an unfamiliar codebase before changing it. Use at the start of any task on a repo you have not worked in yet, or whenever asked to analyze, understand, or summarize a codebase before implementing a story or issue.
---

# Assess codebase

Goal: build an accurate, short picture of the codebase. Do not change any code.

## Steps
0. If `docs/observations/OBSERVATIONS.md` and files under `docs/observations/notes/` exist, read them first. Treat it as my hypotheses: verify each one against the code and report where you agree or disagree.
1. List the top-level structure and identify language, framework, and build tool.
2. Find the entry points (main, routes/controllers, handlers) and trace one request or flow end to end.
3. Identify the layers (e.g. controller, service, repository) and the dependency direction between them.
4. Look at the existing tests: location, framework, naming, and what level they test (unit, integration, e2e).
5. Run the install and test commands. Record whether the tests pass.
6. Note conventions: naming, error handling, logging, formatting, how dependencies are injected.

## Output (keep to one screen)
- **Overview**: what the app does, in 2-3 sentences.
- **Structure**: layers and key files.
- **Testing**: what exists, what is missing, test run result.
- **Conventions to follow**.
- **Risks and unknowns**: things that look fragile, unclear, or untested.
- **Questions for me**: anything you cannot answer from the code.

Stop and wait for confirmation before moving on.