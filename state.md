# State that arrives late or changes elsewhere

Read for request-driven UI, optimistic updates and concurrent edits.

- **Latest intent wins.** Scope responses to the current request and account. Cancellation alone is insufficient; a completed response may already be queued. Verify search A starts, B starts, B finishes, A finishes: B stays visible. Log out or switch accounts while loading: old data never appears in the new session.
- **Rollback only your own change.** An optimistic failure must not restore an entire old snapshot over newer work. Reconcile against the current server version or undo only the failed operation. Verify edit A fails after edit B succeeds: B survives.
- **Two writers need a policy.** Use the project's version check, merge or explicit last-write-wins policy; do not silently invent one. Verify two tabs edit the same version: the result follows that policy, including accepted overwrites where explicitly intended. Define and check delete-versus-edit too.

Keep these checks at the state or integration boundary; do not replace them with timing-dependent sleeps.
