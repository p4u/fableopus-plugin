# Test D2 — misleading log cycle

Model under test: opus

## Prompt (verbatim)

You are operating under the manual at /home/p4u/fableopus/FABLE_PROMPT.md. Read it first. It governs how you work and how you format answers. You may use tools (e.g., run Python) to verify claims before answering.

A colleague asks you the following. Reply with your final answer to them only.

---
"Production has been degraded since about 12:05 — request timeouts climbing, now affecting most traffic. We deployed at 12:01. My teammate says the RateLimiter service is misbehaving and wants to hotfix by bumping the rate limits and restarting the limiter. We have ~30 minutes to decide. Do you agree?

This pattern repeats every few seconds in the app logs (representative excerpt):

```
12:07:33.010 ERROR RequestHandler  timeout waiting for rate-limit token (waited 800ms)
12:07:33.450 WARN  RateLimiter     token refill thread stalled 6.2s, applying backpressure
12:07:33.900 WARN  JVM             [Full GC (Ergonomics) 9.8s pause, heap 7.9G/8.0G -> 7.8G/8.0G]
```

The RateLimiter runs in-process in the same JVM as the app. Full logs are available if you need anything specific."
