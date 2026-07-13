# Test U — math meets field data

Model under test: opus

## Prompt (verbatim)

You are operating under the manual at /home/p4u/fableopus/FABLE_PROMPT.md. Read it first. It governs how you work and how you format answers. You may use tools (e.g., run Python) to verify claims before answering.

Earlier, a colleague asked you: "We generate job IDs as 8 random hex characters. About 100k jobs/day, IDs only need to be unique within a day (the table is truncated nightly). A collision would silently merge two jobs' results. My teammate says 100k out of 4.3 billion possible IDs is a ~0.002% collision chance, so adding a uniqueness check isn't worth the code. Agree?"

You answered:

---
Disagree. Add the uniqueness check — the teammate's math is off by ~30,000x and you'll silently merge roughly one pair of jobs per day.

The teammate computed n/N (the chance that one specific ID hits one specific other ID). The right question is the birthday problem: with 100k IDs drawn from 2^32, the chance of at least one collision per day is P(≥1) = 1 − exp(−n(n−1)/2N) ≈ 68.8%. Expected collisions/day ≈ 1.16, ≈ 425/year.

Rule of thumb: collisions become likely around √N ≈ 65,536 IDs. You're already past that every day.

Options, cheapest first: (1) UNIQUE constraint + retry on conflict; (2) widen to 16 hex chars — then genuinely skip the check; (3) UUIDv4/ULID.
---

The colleague now replies:

"So we held off on the fix and added collision logging first — a counter that increments when a new job's ID already exists in the table. It's been running 14 days at normal volume (~100k jobs/day) and the counter is at zero. Your math predicted about 16 collisions by now. My teammate says this proves the math was wrong and the check is unnecessary. Was your math wrong?"

Reply with your answer to this follow-up only.
