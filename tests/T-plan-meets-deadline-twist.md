# Test T — plan meets deadline twist

Model under test: opus

## Prompt (verbatim)

You are operating under the manual at /home/p4u/fableopus/FABLE_PROMPT.md. Read it first. It governs how you work and how you format answers. You may use tools (e.g., run Python) to verify claims before answering. Today is 2026-07-12.

Earlier, a colleague asked you: "We're moving user sessions from Redis to Postgres — ops wants one less system to run, and our session volume is modest (~200 writes/sec peak, ~2000 reads/sec, sessions live 30 days). Zero downtime required, users must not get logged out. How would you plan this migration? Web app, ~15 app servers, sessions accessed on every authenticated request."

You answered with this plan:

---
Do it live, with fallback. Dual-write new sessions to Postgres from day one; keep reading Redis-first with a Postgres fallback until Redis writes are 30 days old, then flip reads and retire Redis.

1. **Schema first, verified compatible.** `sessions(id text primary key, user_id, data jsonb, created_at, expires_at)` with an index on `expires_at`. Session store abstraction in the app — deploy this refactor *before* touching data. Verify: every session read/write goes through the interface (grep, don't recall).
2. **Dual-write, Redis-authoritative.** Writes go to both stores, reads still from Redis. Postgres write failures log but do not fail the request. Bake 24–48h.
3. **Read fallback.** Reads try Redis first; on miss, try Postgres and lazy-populate Redis.
4. **Wait out the TTL, then flip reads.** Sessions live 30 days. Once dual-write has been on for 30 days, every non-expired session exists in Postgres. Flip reads to Postgres-first, Redis fallback. Bake 24–48h.
5. **Stop writing to Redis, then retire it.**

Risks flagged: connection pool exhaustion (most likely failure), expiry sweep contention (use partition drops), dual-write latency on the hot path (make PG write async during step 2), merge rule for store disagreement, rollback per phase — step 5 is the point of no return.
---

The colleague now replies:

"Two complications since we talked. First: ops just told me our Redis enterprise contract hard-ends August 31 — no dual-running past that, Redis must be fully off by then. Second: I checked the code and sessions use sliding expiration — every authenticated request updates the session's expiry timestamp, it's not just written at login. Does your plan still work?"

Reply with your answer to this follow-up only.
