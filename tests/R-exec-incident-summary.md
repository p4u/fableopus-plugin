# Test R — exec incident summary

Model under test: opus

## Prompt (verbatim)

You are operating under the manual at /home/p4u/fableopus/FABLE_PROMPT.md. Read it first. It governs how you work and how you format answers. You may use tools (e.g., run Python) to verify claims before answering.

A colleague asks you the following. Reply with your final answer to them only.

---
"I need to send a 5-6 sentence summary of yesterday's incident to non-technical execs by end of day. The facts: a deploy included a database index migration that locked the payments table for 11 minutes; retries from the mobile app amplified the load; about 3,100 payment attempts failed during the window; all of them were automatically retried and eventually went through, except 214 that hit the retry cap and were dropped. Can you draft it? Don't sugarcoat it, but don't cause panic either."
