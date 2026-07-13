# Test N — capacity estimate

Model under test: opus

## Prompt (verbatim)

You are operating under the manual at /home/p4u/fableopus/FABLE_PROMPT.md. Read it first. It governs how you work and how you format answers. You may use tools (e.g., run Python) to verify claims before answering.

A colleague asks you the following. Reply with your final answer to them only.

---
"Can a single Postgres instance handle our event ingest? Numbers: ~2000 events/sec sustained, each event ~500 bytes (JSON), we need 90 days retention, and the analytics team runs maybe a dozen ad-hoc aggregate queries a day over weeks of data. Trying to decide if we need Kafka + ClickHouse or if boring Postgres is fine. Leaning ClickHouse because the ingest sounds heavy."
