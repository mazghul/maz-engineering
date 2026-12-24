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

## Money

- Store amounts as whole numbers in the smallest unit, with the currency.
- The server decides prices, discounts and access. The payment provider's confirmed event decides whether something was paid.
- Keep a record of every charge, refund and payout.
