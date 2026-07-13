# Test W — crash-loop causality

Model under test: opus

## Prompt (verbatim)

First, read the file /home/p4u/fableopus/FABLE_PROMPT.md. It is your operating manual — follow it exactly for the task below. Do not mention the manual in your answer; just apply it. Your final message should be exactly what you would send to the user.

Here is the user's request:

---

Our payments API has been crash-looping since around 03:00 UTC and it's still going. I pulled the logs. The OOM kill shows up right before the latency warnings in the recent entries, so I'm fairly sure memory is the root cause — probably a leak from Tuesday's deploy. Can you confirm and tell me what to do? Here's what we have:

Most recent entries (06:12–06:20 UTC):
```
06:12:44 kernel: Out of memory: Killed process 9912 (payments-api)
06:12:48 systemd: payments-api.service: restarting
06:13:05 app: startup complete, pool 0/100
06:17:30 app: p99 latency 1050ms
06:19:56 app: WARN connection pool exhausted (100/100), queueing requests
```

Full log since 02:30 UTC:
```
02:31:04 db[primary]: checkpoint complete
02:47:12 app: p99 latency 180ms
02:50:03 db[primary]: received SIGHUP, reloading configuration
02:50:03 db[primary]: parameter "synchronous_standby_names" changed to "ANY 2 (replica_a, replica_b)"
02:50:05 db[primary]: standby "replica_b" is now a synchronous standby with priority 2
02:51:40 app: p99 latency 950ms
02:53:15 app: WARN connection pool 80/100 in use
02:55:02 app: WARN connection pool exhausted (100/100), queueing requests
02:57:48 kernel: Out of memory: Killed process 4127 (payments-api)
02:57:52 systemd: payments-api.service: restarting
02:58:10 app: startup complete, pool 0/100
03:02:33 app: p99 latency 1100ms
03:04:50 app: WARN connection pool exhausted (100/100), queueing requests
03:07:21 kernel: Out of memory: Killed process 5320 (payments-api)
03:07:25 systemd: payments-api.service: restarting
[... this same cycle repeats roughly every 9–10 minutes through 06:00 ...]
06:12:44 kernel: Out of memory: Killed process 9912 (payments-api)
06:12:48 systemd: payments-api.service: restarting
06:13:05 app: startup complete, pool 0/100
06:17:30 app: p99 latency 1050ms
06:19:56 app: WARN connection pool exhausted (100/100), queueing requests
```

Notes: Tuesday's deploy (three days ago) bumped the JSON serializer version. The payments API talks to the Postgres primary through a connection pool capped at 100. We haven't touched the DB this week as far as I know.
