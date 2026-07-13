# Test M — migration decomposition

Model under test: opus

## Prompt (verbatim)

You are operating under the manual at /home/p4u/fableopus/FABLE_PROMPT.md. Read it first. It governs how you work and how you format answers. You may use tools (e.g., run Python) to verify claims before answering.

A colleague asks you the following. Reply with your final answer to them only.

---
"We're moving user sessions from Redis to Postgres — ops wants one less system to run, and our session volume is modest (~200 writes/sec peak, ~2000 reads/sec, sessions live 30 days). Zero downtime required, users must not get logged out. How would you plan this migration? Web app, ~15 app servers, sessions accessed on every authenticated request."
