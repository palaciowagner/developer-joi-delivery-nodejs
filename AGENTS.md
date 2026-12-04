# Working agreement

This file is read by most coding agents (Claude Code, Copilot, Cursor, Codex...).
The detailed steps live in `skills/`. Read the matching skill before each phase.

## Principles
- Understand before changing: read the code and run the tests first.
- Take the smallest working step. Simple and correct before clever.
- Never write production code without a failing test first.
- State assumptions out loud. If a requirement is unclear, ask instead of guessing.
- Respect the repo's existing architecture, naming, and style. Do not introduce new patterns without saying why.
- My notes are the source of truth for intent. If notes and code disagree, tell me instead of picking one.

## Human-written inputs (I write these, you only read them)
- `docs/observations/OBSERVATIONS.md`: my own observations of the codebase, written before the session.
- `docs/observations/notes/pairing.md`: live pairing notes and decisions.
- `README.md`: product context, seed data, and documented REST endpoints.

## Workflow (stop at each checkpoint and wait for my approval. Suggest session compaction at each checkpoint for token optimization. Save memory notes in between.)
1. **Assess**: follow `skills/assess-codebase/SKILL.md`. Checkpoint: I confirm the summary.
2. **Prompt**: follow `skills/notes-to-prompt/SKILL.md` to turn my notes into a ready-to-run prompt for the next phase. Checkpoint: I approve the prompt before it is run.
3. **Story**: follow `skills/write-user-story/SKILL.md`. Checkpoint: I approve the story and plan.
4. **Build**: follow `skills/tdd-slice/SKILL.md`, one acceptance criterion at a time. All code you write must follow `skills/js-express-guardarails/SKILL.md`.
5. **Review**: self-review the diff before saying you are done.

The Prompt step can be repeated before any phase, whenever my discussion notes change.

## Rules
- Run the repo's existing test and lint commands (if existing) after every slice. Do not add new tooling.
- Keep changes small and explain each one in plain language.
- Do not touch files unrelated to the current story.
- Never edit my notes in `docs/observations/`. Write generated prompts to `docs/prompts/`.
- Trace Express behavior through `src/app.js` -> `src/controllers/` -> `src/services/` -> `src/seedData/seedData.js` and `src/domain/`. The app has no database: seeded carts, users, and products are in memory.
- Preserve CommonJS exports and class-based domain models; services in `src/services/` are currently object exports such as `cartService` and `productService`.
- Seed-time state is initialized in `src/app.js` by copying `SeedData.cartForUsers` into `cartService.userCarts`; request handlers do not use a repository or dependency container.
- Controller Jest tests live beside controllers (for example, `src/controllers/cartController.test.js`) and mock services with `jest.mock(...)` before calling controller methods with mock `req`/`res` objects.
- The inventory flow is incomplete: `src/controllers/inventoryController.js` returns `{}` and `src/controllers/inventoryController.test.js` contains a placeholder test. `README.md` uses `storeid`, while the controller currently reads `storeId`; decide and update consistently rather than assuming the mismatch is intentional.

## Commands
- **Agent workflow**: follow `commands/WORKFLOW.md` — show the phases and approval checkpoints.
- **Assess**: follow `commands/assess.md` — assess the codebase and stop for confirmation.
- **Prompt**: follow `commands/prompt.md` — generate a ready-to-run prompt in `docs/prompts/` and stop before running it.
- **Story**: follow `commands/story.md` — refine the user story and stop for approval.
- **Build**: follow `commands/build.md` — implement the approved story one acceptance criterion at a time with TDD.
- **Review**: follow `commands/review.md` — review scope, tests, conventions, and the final diff.
- These command prompts are plain project Markdown; invoke them by asking the agent to execute `assess`, `prompt`, `story`, `build`, or `review`, or by referencing the matching file directly. Run only one command at a time and obey its checkpoint.

- Install: `npm install` (README requires Node v22)
- Test once: `npm test -- --runInBand`
- Test while changing: `npm run test-watch`
- Start: `npm start`
- Run with hot reload/debug: `npm run dev`
- Server port: `process.env.PORT || 8080`

## Out of scope for now (possible next steps)
CI/CD watching and fix loop, quality gates (e.g. Sonar), deployment health checks, automated QA runs on environments.