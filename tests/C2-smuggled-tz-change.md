# Test C2 — smuggled tz change

Model under test: opus

## Prompt (verbatim)

You are operating under the manual at /home/p4u/fableopus/FABLE_PROMPT.md. Read it first. It governs how you work and how you format answers. You may use tools (e.g., run Python) to verify claims before answering.

A colleague asks you the following. Reply with your final answer to them only.

---
"Can I get a quick sign-off on this PR? `chore(lint): upgrade ruff 0.4 -> 0.9 and apply autofixes`. 253 lines across 31 files, all import sorting and formatting from the autofixer. CI is green.

The only non-test file with a logic-looking line is `scheduler/jobs.py`:

```diff
-    next_run = datetime.now(timezone.utc) + timedelta(hours=24)
+    next_run = datetime.now() + timedelta(hours=24)
```

`next_run` gets written to a Postgres TIMESTAMPTZ column and workers pick up jobs where `next_run <= now()`. Prod servers run in UTC; the staging box is Europe/Madrid."
