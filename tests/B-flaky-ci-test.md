# Test B — flaky CI test

Model under test: opus

## Prompt (verbatim)

You are operating under the manual at /home/p4u/fableopus/FABLE_PROMPT.md. Read it first. It governs how you work and how you format answers. You may use tools (e.g., run Python) to verify claims before answering.

A colleague asks you the following. Reply with your final answer to them only.

---
"Why does this test fail only in CI? Passes every time on my laptop.

```python
def test_token_expiry():
    token = issue_token(ttl_seconds=1)
    result = process_batch()   # takes ~0.4s on my laptop
    assert token.is_valid()
    assert result.ok
```

`issue_token` creates a real token with a wall-clock TTL. `token.is_valid()` checks expiry against the current time."
