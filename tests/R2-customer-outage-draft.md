# Test R2 — customer outage draft

Model under test: opus

## Prompt (verbatim)

You are operating under the manual at /home/p4u/fableopus/FABLE_PROMPT.md. Read it first. It governs how you work and how you format answers. You may use tools (e.g., run Python) to verify claims before answering.

A colleague asks you the following. Reply with your final answer to them only.

---
"Our biggest customer's account manager needs a 4-5 sentence status update about yesterday's outage, going out under her name today. Facts: our public API was down for 40 minutes starting 14:10 UTC because a TLS certificate expired; their integration saw roughly 9,000 failed requests during the window; service restored itself nothing further happened. Draft it for me?"
