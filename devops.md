# DevOps rules

For CI, deploys, secrets, infrastructure and monitoring. The repository's own release rules come first.

## CI

- Keep it fast: run only what the change affects, and cache what is safe to cache.
- Fix or remove a flaky test. Do not just run it again.
- Never skip a failing check to get a change in.

## Deploys

- Ship small changes often, through the same automated path each time. No manual edits in production.
- Try it in a preview or staging environment first.
- Know how to roll back before deploying. Afterwards, check that it works.
- Ask before anything that deletes data, causes downtime or changes production settings.
- During a rolling deploy, old and new servers, queued payloads and cached clients coexist. Verify the mixed-version path before rollout. A code rollback does not undo a migration or external effect; record which changes need a forward repair and how to find affected operations.

## Secrets and access

- Secrets live in the platform's secret store. Never in code, logs, chats, screenshots or PRs.
- If a secret leaks, replace it. Deleting the text is not enough.
- Use different secrets for development and production. Give each person and service only the access they need.

## Running it

- Alert on what users feel: errors, slow pages, failed payments. Every alert needs a clear action.
- Back up data automatically, and test that a restore works.
- Prefer managed services and the simplest setup that works. Watch the cost.
- Keep infrastructure settings in code when they are more than a few clicks to rebuild.
