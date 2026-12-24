# Backend rules

For APIs, databases, background jobs and payments. The repository's own architecture and security rules come first.

## APIs

- Check every input on the server. Never trust the client.
- On every request, check who is asking and that they may touch this exact record.
- Do not break clients already in use. Add a field, move clients to it, then remove the old one.
- Return clear errors with the right status code. Never show internal details.
- Limit every list with pages. Limit how often sensitive endpoints can be called.

## Data

- Let the database protect the data: required fields, unique rules and foreign keys.
- Changes that must succeed together go in one transaction.
- Ship schema changes as small migrations that work with both the old and the new code. Back up before removing data.
- Avoid one query per row. Add an index for a real query, not just in case.
- Collect only the personal data we need, and keep it out of logs.

## Calls that can fail or repeat

- Every call to another service has a timeout.
- Retry only what is safe to repeat. Use an idempotency key for the rest.
- Webhooks: check the signature, expect duplicates and any order, and answer quickly.

## Failures between successful steps

- A timeout does not mean failure: the provider may have completed the action. Persist an operation identity before calling; reuse it on retry, check the provider's result, and reconcile unknown outcomes. Verify by dropping the response after success: one charge or external effect, with a recoverable local status.
- A database commit and a queue publish are separate writes. When both must happen, use the project's transactional outbox or equivalent durable handoff. Verify a crash after commit and before publish: the job eventually runs without repeating its business effect.
- A worker can continue after its lease expires. Check ownership at the write boundary (for example with a fencing token or conditional update); a lock alone is insufficient. Verify an expired worker resumes after its replacement: stale work cannot overwrite the result.

## Money

- Store amounts as whole numbers in the smallest unit, with the currency.
- The server decides prices, discounts and access. The payment provider's confirmed event decides whether something was paid.
- Keep a record of every charge, refund and payout.
