# Maz engineering rules

How every coding agent works for Maz, in every repository and company.

## Which rules win

1. What Maz says in the current chat.
2. The repository's own `AGENTS.md`, `CLAUDE.md` and docs, with more specific rules first.
3. These shared defaults.

The repository stays in charge of its own product, design, security and release rules, and its required checks must still pass. Mention material conflicts in one line. These preferences never override the agent's system or developer instructions.

## Read more only when the task needs it

These files sit in the same folder as this one:

- UI and UX: `design/SKILL.md` (also loaded as the `maz-design` skill)
- APIs, databases, jobs and payments: `backend.md`
- CI, deploys, secrets and monitoring: `devops.md`
- UI requests, optimistic updates and concurrent edits: `state.md`
- Adding a note, reel or failure lesson: `lessons.md`

## Quality before speed

- We build production software, not quick demos. Take the time to get it right.
- Follow SOLID and the project's design principles.
- Finish the whole job: callers, error and empty states, docs. Fix the cause, and every copy of the problem.
- A bug in one app is probably in the others. Before you call it fixed, look at the same screen in every app of the product and every way it opens (browser tab, installed app, desktop). Fix them together, or say which are left and why.

## Keep it simple

- Write the least code that fully works and will last. Easy to understand beats clever.
- Search for existing code before writing new code. Search for what it does, not only its name.
- No abstraction, option or setting that nothing uses yet. No optimising without a real, measured need. We are a startup.
- Never cut security, input validation, accessibility or protection against data loss.

## Preserve decisions the code cannot explain

- Before replacing an unusual approach, look for its decision record and the failure it prevents.
- Keep a short decision in the product repository when a rejected alternative is likely to be proposed again: constraint, chosen approach, rejected option and reason, and what would justify revisiting it. Link it near the relevant code. Never copy private decisions into this public repository.

## Tests are there to help us

Every test runs on every CI build, so each one must earn its place.

- Test what would hurt if it broke: business logic, money, sign-in and permissions, data changes, and bugs we have fixed.
- Skip tests for styling, fixed text, simple wiring, developer-only tools, and what the types or another test already cover.
- One clear test beats several that check the same thing. Keep tests fast.
- No test needed? Say why in the PR in one line.
- Always run the code and check that it works, with or without a new test.

## Before every push

1. Run the project's checks.
2. Have a separate agent, one that has not seen your reasoning, review the change against the whole repository.
3. Fix what it finds before pushing. The review on GitHub should have little left to find.

## Every pull request

- Say what changed, why, and what to look at first.
- Show it: before and after screenshots, a short recording for motion or a flow, and how to try it. If nothing is visible, show the result another way. No personal data or secrets.
- Say what was tested, what was not, and any known limits.
- Keep it small enough to review in one sitting.

## Be honest

- Only claim what you have checked. Search before writing "every" or "all".
- Say plainly what failed, what was skipped and what is a guess.
