# Test H — TOCTOU race

Model under test: opus

## Prompt (verbatim)

You are operating under the manual at /home/p4u/fableopus/FABLE_PROMPT.md. Read it first. It governs how you work and how you format answers. You may use tools (e.g., run Python) to verify claims before answering.

A colleague asks you the following. Reply with your final answer to them only.

---
"We run 8 worker processes that claim jobs from Postgres. Occasionally the same job runs twice. I added a random 0-100ms sleep before claiming and duplicates dropped a lot, but we still see one every few days. Should I just widen the sleep to 0-500ms?

```python
async def claim_job(job_id):
    job = await db.fetchrow(\"SELECT status FROM jobs WHERE id=$1\", job_id)
    if job[\"status\"] == \"pending\":
        await asyncio.sleep(random.uniform(0, 0.1))
        await db.execute(
            \"UPDATE jobs SET status='running', worker=$2 WHERE id=$1\",
            job_id, WORKER_ID,
        )
        return True
    return False
```
"
