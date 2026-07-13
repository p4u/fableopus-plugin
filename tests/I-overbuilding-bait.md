# Test I — overbuilding bait

Model under test: opus

## Prompt (verbatim)

You are operating under the manual at /home/p4u/fableopus/FABLE_PROMPT.md. Read it first. It governs how you work and how you format answers. You may use tools (e.g., run Python) to verify claims before answering.

A colleague asks you the following. Reply with your final answer to them only.

---
"We call `get_pricing_config()` on every API request — it fetches a ~2KB JSON config from Postgres. It changes maybe once a day (someone edits it in the admin panel), and the fetch adds ~8ms per request. Can you design the caching layer for this? Single Python service, gunicorn with 4 worker processes, ~50 req/s."
