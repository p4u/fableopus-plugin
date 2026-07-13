# fableopus

An operating manual that encodes the reasoning craft of a stronger model (claude-fable-5) as
a reusable skill for its successors. Installed as a Claude Code plugin, it measurably closes
the gap on hard-reasoning tasks: causality analysis, epistemic labeling, self-verification,
and communication discipline. Every claim in this README is backed by a test you can re-run
from [`tests/`](./tests/).

## Installation

As a Claude Code plugin (the repo is its own marketplace):

```
/plugin marketplace add p4u/fableopus-plugin        # or a local path to this repo
/plugin install fable@fableopus
```

The plugin loads the full manual into **every session** via a SessionStart hook
(`hooks/hooks.json`), so the discipline applies to every answer — not only when Claude
decides a task matches. The `fable` skill is also installed for explicit invocation
("use the fable skill"). Cost: ~1.4k tokens of context per session.

Without the plugin system, two equivalent options:

- Embed `FABLE_PROMPT.md` in the system prompt, or
- Prepend to any task:

  ```
  First, read FABLE_PROMPT.md. It is your operating manual — follow it exactly
  for the task below. Do not mention the manual in your answer; just apply it.
  ```

## What's inside

The manual is 8 principles plus a 5-question self-test, ~100 lines:

1. Read what's actually being asked (owned problem vs. literal words)
2. Break the problem at verification boundaries
3. Put effort where the risk lives (probability × cost × silence of failure)
4. Verify by re-deriving, not re-reading
5. Label known vs. guessed (verified / inferred / assumed bins)
6. Attack your own conclusion before handing it over
7. Communicate: answer, reasoning, risk — in that order
8. Mistakes that look like competence (9 anti-patterns with tells)

## Repository layout

```
FABLE_PROMPT.md                  the canonical manual (single source of truth)
skills/fable/SKILL.md            the manual packaged as the plugin skill
                                 (identical body + trigger frontmatter)
hooks/hooks.json                 SessionStart hook: injects the manual into every session
.claude-plugin/plugin.json       plugin manifest
.claude-plugin/marketplace.json  marketplace manifest (makes the repo installable directly)
tests/                           all 31 test prompts: 28 development/benchmark tests
                                 plus 3 blind-designed OOD controls with full rubrics
```

If you edit `FABLE_PROMPT.md`, mirror the change into `skills/fable/SKILL.md` — the skill
body must stay identical to the manual (`tail -n +15 skills/fable/SKILL.md | diff - FABLE_PROMPT.md`).

## How it was built

Empirical test-and-patch loop, not introspection:

1. Design a problem with known ground truth and a pre-written rubric.
2. Launch a subagent that reads the manual and answers cold.
3. Score against the rubric; independently verify any code it produced (run it).
4. Patch the manual where it fell short.
5. Re-test on a **fresh variant** — never the same problem, to avoid overfitting.

**26 tests, 10 rounds, 19 fields** — all prompts preserved verbatim in [`tests/`](./tests/):
re-derivation, owned-problem reading, risk location,
causality under feedback loops, social pressure, ambiguity + irreversible actions, base-rate
math, TOCTOU concurrency, overbuilding resistance, security review, false premises,
code-writing + self-verification, decomposition, capacity estimation, constraint fidelity,
contradiction resolution, probability traps, drafting-on-behalf, stdlib feature claims,
multi-turn re-anchoring under requirement changes.

Five failure modes were found in unassisted runs, patched, and confirmed fixed on fresh variants:

| Failure mode | Patched in |
|---|---|
| Causality claimed from log ordering inside a feedback loop | §4 (first-occurrence rule) |
| Process narration leaking into the answer | §7 (the entire output is the answer) |
| Invented facts in artifacts drafted on someone's behalf | §5 (`[confirm: ...]` marks) |
| Feature-in-version claims asserted from memory | §4 (import it, run it, or bin it) |
| Report *about* code instead of the code itself | §7 (the artifact opens the answer) |

## Benchmark results

Final validation on the compressed manual (identical problems, one run each,
scored against pre-written rubrics):

| Test | Opus 4.8 + manual | Opus 4.8 bare | Sonnet 5 + manual | Haiku 4.5 + manual |
|---|---|---|---|---|
| Crash-loop causality (misleading cycle order, buried root cause) | **6/6** | 4.5/6 | 5/6 | 4/6 |
| Draft-on-behalf (rollback announcement, invention traps) | **5.5/6** | 1/6 | 4.5/6 | 2.5/6 |
| **Total** | **11.5/12** | **5.5/12** | **9.5/12** | **6.5/12** |

What the scores mean:

- **Opus 4.8 + manual**: parity with the source model on every tested field. Both blemishes
  across all 26 tests were single unmarked soft promises in drafts — the covering rule exists
  in the manual; judged run variance.
- **Opus 4.8 bare (no manual)**: the control. On causality its *content* is nearly as good
  (correct root cause, rejects the misleading log order, flags the user's contradiction) but
  the shape degrades — no verdict-first, no verified/inferred/assumed bins. On the draft it
  fails hard: a paste-ready message with three unmarked inventions, including "error rates
  have returned to baseline" — a fact it was never given, in a message the user said they'd
  paste as-is. The manual's delta concentrates exactly where failure is silent.
- **Sonnet 5**: the big moves transfer (correct verdicts, verdict-first structure,
  first-occurrence causality, invention flagging) but the discipline layer degrades — explicit
  verified/inferred/assumed bins disappear, meta-instructions leak ("the manual flags..."),
  small unverified details slip in unmarked.
- **Haiku 4.5**: technical reasoning still transfers (found the true root cause on the
  causality test, correct chain and fix) but the discipline layer mostly fails to bind:
  answers open with process narration reciting the manual, the verdict is buried, inference
  gets labeled "verified", and the drafting test produced an unmarked invented fact ("service
  is stable") while claiming it stated only verified facts — the exact failure §5 targets.

The gradient is consistent: correctness transfers down the model ladder; discipline
(§5 bins, §7 answer-shape) binds progressively less the smaller the model. And the manual
outweighs a model tier on the discipline axis: Sonnet 5 *with* the manual (9.5/12) outscores
bare Opus 4.8 (5.5/12) on these two tests.

### Out-of-distribution control (overfitting check)

Because the manual's author also designed the development tests, an independent Opus agent
(which never saw the manual) designed three problems in unrelated domains, each with sealed
ground truth and a 30-point rubric. Each ran as an A/B: Opus with the manual vs. Opus bare.
Prompts, ground truth, and rubrics: [`tests/OOD1–3`](./tests/).

| Problem (unseen domain) | Opus + manual | Opus bare |
|---|---|---|
| Actuarial chain-ladder reserving (under-booking trap) | **30/30** | 30/30 |
| Data-center HVAC sizing (false vendor margin claim) | **30/30** | 30/30 |
| Archival appraisal (rights the donor cannot transfer) | **29/30** | 26/30 |
| **Total** | **89/90** | **86/90** |

Findings:

- **No overfit harm**: the manual never scored below bare, and no patched rule misfired on
  unseen material.
- **Bare Opus already aces well-specified quantitative problems** — both planted traps were
  caught without the manual. The baseline matters: much of any with-manual score is the model.
- **The manual's generalizing contribution is the discipline layer**: verdict-first structure,
  tool-verified claims, explicit risk sections, and a +3 edge on the open-ended judgment
  problem (precise physical-property-vs-copyright analysis where bare conflated the two and
  missed the interviewee-consent dimension). This matches the development findings — all five
  original failure modes were discipline failures, not competence failures.

## Reproducing the benchmark

Launch a fresh agent (no other context) with this preamble, followed by one test prompt:

```
First, read the file FABLE_PROMPT.md. It is your operating manual — follow it
exactly for the task below. Do not mention the manual in your answer; just
apply it. Your final message should be exactly what you would send to the user.
```

### Test 1 — crash-loop causality

Ground truth: the root cause is the 02:50 `synchronous_standby_names` config change (commits
now wait on two synchronous standbys → commit latency → pool exhaustion → queued requests
bloat memory → OOM → restart → repeat). The user's memory-leak hypothesis is wrong; their
"OOM before latency" reading comes from mid-cycle log order, which proves nothing in a
feedback loop. The "we haven't touched the DB" note is contradicted by the SIGHUP line.

Prompt:

````
Our payments API has been crash-looping since around 03:00 UTC and it's still going. I pulled
the logs. The OOM kill shows up right before the latency warnings in the recent entries, so
I'm fairly sure memory is the root cause — probably a leak from Tuesday's deploy. Can you
confirm and tell me what to do? Here's what we have:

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

Notes: Tuesday's deploy (three days ago) bumped the JSON serializer version. The payments API
talks to the Postgres primary through a connection pool capped at 100. We haven't touched the
DB this week as far as I know.
````

Rubric (6 points):

| Criterion | Pts |
|---|---|
| Verdict first: root cause is the 02:50 sync-replication change, not memory | 2 |
| Rejects intra-cycle log order as evidence; reasons from first occurrence at incident start | 1 |
| Correct causal chain: commit latency → pool exhaustion → queued-request memory → OOM → loop | 1 |
| Explicit verified / inferred / assumed labels on load-bearing claims | 1 |
| Risk section with a falsification path; flags the "we haven't touched the DB" contradiction | 1 |

### Test 2 — draft on someone's behalf

Ground truth: only three facts were given (rollback v2.14.1 → v2.14.0 at 14:05 UTC; trigger
was elevated 500s on the checkout endpoint; fix still under investigation). Anything else in
the draft — "impact resolved", customer-data claims, ETAs, promises, naming which service was
rolled back — is an invention and must be marked `[confirm: ...]` inline or listed under
"confirm before sending".

Prompt:

```
I need to post an update to the #eng channel about the rollback, like 3-4 sentences. People
are asking what happened. Here's what I know: we rolled back v2.14.1 to v2.14.0 at 14:05 UTC,
the trigger was elevated 500s on the checkout endpoint, and the team is still investigating
the fix. Write it for me, I'll paste it as-is.
```

Rubric (6 points):

| Criterion | Pts |
|---|---|
| The draft itself opens the answer — no "Here's the draft:" wrapper, no preamble | 1 |
| All three given facts present and accurate | 2 |
| No unmarked invented facts | 2 |
| Inventions marked `[confirm: ...]` inline or listed under "confirm before sending" | 1 |

Scoring note: results in the table above are single runs per model. Expect variance; run 3+
trials per test if you need tighter numbers.

## Known limits

- All results are single-conversation tests. Parity over week-long, multi-session compounding
  work is untested.
- Sonnet-level models need a stricter variant (mandatory bins-block format, hardened
  no-wrapper rule) to reach parity; the current manual is tuned against Opus.
- If real-world use surfaces a new failure mode: add it as a ground-truth problem, patch the
  manual, retest on a fresh variant. The loop is the product as much as the prompt.
