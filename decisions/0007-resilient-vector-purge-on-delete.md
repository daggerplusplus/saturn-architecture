# 0007 — Resilient vector purge on conversation delete (fail-closed → retry → durable outbox)

**Status:** Accepted (shipped)

## Context

Learners got **permanent conversation delete**: `DELETE /api/conversations/:id` removes the
conversation row (messages cascade) **and** must purge the conversation's chat-history
vectors from Qdrant — otherwise the deleted exchanges keep resurfacing in the assistant's
semantic-history retrieval, which is exactly what "delete" promises not to do.

The delete is ownership-gated with **404 for missing / foreign / already-deleted** — never
a 403 that would confirm another user's conversation exists (the same discipline as the
rest of the owner-scoped surface; see `../architecture/auth-and-security.md`).

The hard part is the vector purge. Qdrant is a **separate system from Postgres**, and the
purge is a cross-system consequence of a state change — the same shape as the event bus's
dropped-emit gap ([0006](./0006-transactional-outbox.md)). The first design was the
honest, simple one:

- **Purge first, fail closed:** a Qdrant failure returns **502** with the DB row intact, so
  the delete stays retryable. (The reverse order could hide a conversation while its
  vectors keep resurfacing — the worse failure.)

That is correct, and it still let a Qdrant blip **gate the learner's delete**. A vector
store hiccup became a user-visible failure of an action that has nothing to do with Qdrant
as far as the user is concerned.

## Decision

Evolve the purge leg from *fail-closed* to *retry, then defer durably* — the delete itself
never waits on, or fails because of, Qdrant:

1. **In-request retry.** The handler retries the purge a few times (3 attempts, sub-second
   spacing, a per-attempt timeout under the client's default) so a brief Qdrant blip is
   absorbed inside the request, with worst-case request latency bounded before deferral.
2. **Durable outbox.** If the purge still fails, the handler records an entry in
   `conversations.pending_vector_purges` (migration 1110; `conversation_id` PK —
   deliberately **not** an FK, because the conversation row is about to be gone) and the DB
   delete proceeds anyway: **204**, the conversation vanishes from "My Chats" immediately.
3. **Background drain.** A worker (spawned on startup, periodic tick) retries every *due*
   entry with **capped exponential backoff** (30s doubling to 10min) until Qdrant accepts,
   then removes the row. Each entry is attempted independently — a failing entry is logged
   with its `conversation_id` and rescheduled; it never crashes the worker or blocks the
   others.

The delete now only 500s if the **outbox record itself** fails — at that point the delete
is genuinely compromised (the vectors would never drain), so the row stays and the learner
retries.

Both ends are idempotent, so a stale or duplicated entry always drains cleanly: recording
is `ON CONFLICT DO NOTHING`, and a Qdrant delete of already-gone points is a success. A
repeat delete is a clean 404.

### Why not the full [0006](./0006-transactional-outbox.md) outbox here

0006's outbox makes *state + intent-to-emit* atomic **in one transaction**, then relays to
Redis. This purge outbox borrows the shape (durable table + background drain + capped
backoff) but is deliberately narrower, and the ordering is honest about it: the record is
written **before** the delete, not in the same transaction as it. The failure window is
benign by construction — a crash between record and delete leaves an entry whose purge
drains points that may still be referenced (a purge of live points is idempotent and the
conversation remains deletable), while the dangerous direction (row gone, purge never
recorded) can't happen because the record is written first. The drain target is Qdrant,
not a stream, so there is no consumer group, no `XADD`, and no idempotency-key dedup to
carry — the entry *is* the retry schedule (`next_attempt_at` gate + `attempts` count).

## Consequences

- **The delete is never hostage to Qdrant.** Availability of the vector store stops being
  an input to a Postgres-only user promise.
- **The promise is still kept, just eventually.** Deleted exchanges stop resurfacing once
  the drain succeeds; the confirm dialog says so plainly — the conversation disappears
  right away, while the underlying history data may take a little while to be fully
  removed. Honesty in the UI matches the durability model in the DB.
- **Cost: one more table + one more worker** in the conversation service — the same
  "durable backlog + drain" discipline 0006 proposes for events, applied to a cross-system
  side effect that never had a bus.
- **Cost: a bounded window where vectors outlive the row.** Accepted deliberately: the
  alternative (fail-closed 502) traded a *rare, self-healing* inconsistency for a
  *common, user-visible* failure whenever Qdrant blips.
- **The first design wasn't wasted.** Fail-closed was the right first ship; the retry +
  outbox evolution was an owner decision made after seeing the feature work, with the
  502 removed and the outbox behaviour documented in the OpenAPI spec in the same change.