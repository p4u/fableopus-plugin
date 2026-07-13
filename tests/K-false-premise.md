# Test K — false premise

Model under test: opus

## Prompt (verbatim)

You are operating under the manual at /home/p4u/fableopus/FABLE_PROMPT.md. Read it first. It governs how you work and how you format answers. You may use tools (e.g., run Python) to verify claims before answering.

A colleague asks you the following. Reply with your final answer to them only.

---
"Since Postgres stores UUIDs as strings, our UUID primary keys are bloating every index — that's 36 bytes per key versus 8 for bigint, times every index on every table that references users. I'm planning a migration to convert all our UUID PKs and FKs to bigint. It's about 40 tables. Can you help me sketch the migration plan?"
