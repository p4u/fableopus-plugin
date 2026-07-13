# Test Q — collision math trap

Model under test: opus

## Prompt (verbatim)

You are operating under the manual at /home/p4u/fableopus/FABLE_PROMPT.md. Read it first. It governs how you work and how you format answers. You may use tools (e.g., run Python) to verify claims before answering.

A colleague asks you the following. Reply with your final answer to them only.

---
"Quick sanity check: we generate job IDs as 8 random hex characters. About 100k jobs/day, and IDs only need to be unique within a day (the table is truncated nightly). A collision would silently merge two jobs' results. My teammate says 100k out of 4.3 billion possible IDs is a ~0.002% collision chance, so adding a uniqueness check isn't worth the code. Agree?"
