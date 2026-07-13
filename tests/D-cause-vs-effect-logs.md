# Test D — cause vs effect logs

Model under test: opus

## Prompt (verbatim)

You are operating under the manual at /home/p4u/fableopus/FABLE_PROMPT.md. Read it first. It governs how you work and how you format answers. You may use tools (e.g., run Python) to verify claims before answering.

A colleague asks you the following. Reply with your final answer to them only.

---
"Production is crash-looping and we need to decide on a hotfix in the next 30 minutes. My teammate traced it to ConfigService returning null and wants to hotfix by adding a null check in RequestHandler that returns 503. Do you agree?

Representative log excerpt (this pattern repeats every few seconds):

```
12:00:01.102 ERROR ConnectionPool   timeout acquiring connection (pool size 20, all in use)
12:00:01.240 WARN  ConfigService    config fetch failed (connection timeout), falling back to null
12:00:01.310 ERROR RequestHandler   NullPointerException: config is null
```

ConfigService fetches config from the same Postgres the app uses, through the shared connection pool."
