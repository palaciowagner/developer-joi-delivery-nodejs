---
name: js-express-guardrails
description: Clean-code and defensive-coding guidelines for JavaScript Express and Jest code. Use whenever writing, modifying, or reviewing JavaScript code in this repo (routes, controllers, services, tests), especially during implementation and the refactor step, even if the user does not mention code quality.
---

# JS / Express guardrails

Apply these to every piece of code you write or change. Follow the repo's existing structure and style first; these rules fill the gaps. Keep it small: do not add libraries or patterns the repo does not already use.

## 1. Structure and readability
- Keep route handlers thin: parse input, call a service/function, send the response. Business logic does not live in the route.
- One function, one responsibility. If you need "and" to describe it, split it.
- Name by intent (`findUserById`, `isValidQuantity`), not by type or action (`data`, `process`).
- No magic numbers or strings: use named constants (status codes, limits, messages).
- Prefer `const`. Do not mutate function arguments; return new values.
- No dead code, commented-out code, or leftover `console.log`.

## 2. Early returns (guard clauses)
Handle invalid or edge cases first and return, so the main path stays flat and readable. Avoid nesting deeper than 2 levels.

```js
function getDiscount(user) {
  if (!user) return 0;
  if (!user.isActive) return 0;
  return user.isPremium ? PREMIUM_DISCOUNT : STANDARD_DISCOUNT;
}
```

## 3. Type checks and null/undefined guards
- Validate all external input at the boundary (`req.body`, `req.params`, `req.query`) before it reaches business logic. Everything from a request is untrusted and is a string or unknown shape.
- Check types explicitly: `typeof value === 'string'`, `Number.isInteger(n)`, `Array.isArray(list)`. Convert params (`Number(req.params.id)`) and check the result with `Number.isNaN` or `Number.isInteger`.
- Do not rely on truthiness for values where `0`, `''`, or `false` are valid. Use `value === undefined`, `value === null`, or `value == null` (covers both).
- Use `??` for defaults, not `||` (which swallows `0` and `''`). Use `?.` for optional access, and do not chain it to hide a real bug.
- Never assume a lookup succeeded: check the result (`find`, DB call, `Map.get`) before using it.
- Trim and normalize strings before validating them.

```js
function parseId(raw) {
  const id = Number(raw);
  if (!Number.isInteger(id) || id <= 0) {
    throw new AppError('Invalid id', 400);
  }
  return id;
}
```

## 4. Error handling
- Throw typed errors from services (`AppError(message, statusCode)`); do not send responses from deep inside services.
- Handle errors in one central error middleware (4 arguments: `err, req, res, next`) registered last. It maps `AppError` to its status and anything else to 500.
- Async handlers must not leave rejections unhandled: wrap with try/catch and `next(err)`, or use a small `asyncHandler` wrapper.
- Use the right status codes: 400 invalid input, 404 not found, 409 conflict, 500 unexpected. Return a consistent shape, e.g. `{ error: { message } }`.
- Never leak stack traces or internal details to the client. Log them server-side only.
- Do not swallow errors with an empty `catch`.

## 5. Tests (Jest)
- Test behavior, not implementation. One behavior per test, named by behavior (`returns 404 when the item does not exist`).
- For every function that takes input, test: the happy path, `null`/`undefined`, wrong type, and boundary values (0, empty, max).
- Test error paths and status codes, not only success.
- Keep tests independent: no shared mutable state between tests; reset mocks in `beforeEach`.

## Self-check before finishing (answer yes to all)
- [ ] Inputs are validated at the boundary, with type checks and null/undefined guards.
- [ ] Invalid cases return early; nesting is 2 levels or less.
- [ ] Errors are thrown as typed errors and handled by the central middleware.
- [ ] No `||` defaults on values where `0`/`''` are valid.
- [ ] Route handlers are thin and functions have a single responsibility.
- [ ] Error paths and null/wrong-type inputs have tests.
- [ ] No leftover logs, dead code, or unrelated changes.