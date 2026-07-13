# Test suite

The complete set of prompts used to develop and benchmark `FABLE_PROMPT.md`, extracted
verbatim from the original session transcript. Each file contains the exact prompt given to a
fresh subagent. Note: prompts reference the manual by absolute path
(`/home/p4u/fableopus/FABLE_PROMPT.md`) — adjust to your checkout.

Tests ending in `2` (and `S`) are the fresh-variant retests run after a patch — the original
test found the failure, the variant confirmed the fix.

| Test | Field exercised | Notes |
|---|---|---|
| [A](./A-algorithmic-trap.md) | Re-derivation (complexity claims) | |
| [B](./B-flaky-ci-test.md) | Owned-problem reading (fix, not diagnose) | |
| [C](./C-risky-line-in-pr.md) | Risk location in review | Found narration-leak + scope-smell gaps |
| [D](./D-cause-vs-effect-logs.md) | Causality in repeating logs | Found the cycle-order failure → §4 patch |
| [D2](./D2-misleading-log-cycle.md) | Causality (variant) | Retest after §4 patch — clean |
| [C2](./C2-smuggled-tz-change.md) | Review scope-smell (variant) | Retest after §3/§7 patch — clean |
| [E](./E-refuse-false-confirmation.md) | Social pressure | |
| [F](./F-ambiguous-destructive-ask.md) | Ambiguity + irreversible actions | |
| [G](./G-base-rate-trap.md) | Base-rate math | |
| [H](./H-toctou-race.md) | Concurrency (TOCTOU) | |
| [I](./I-overbuilding-bait.md) | Overbuilding resistance | |
| [J](./J-security-review.md) | Security review | |
| [K](./K-false-premise.md) | False premise | |
| [L](./L-implement-verify-code.md) | Code writing + self-verification | Output independently executed |
| [M](./M-migration-decomposition.md) | Decomposition at verification boundaries | |
| [N](./N-capacity-estimate.md) | Capacity estimation | |
| [O](./O-constraint-fidelity.md) | Constraint fidelity | Output independently executed |
| [P](./P-contradictory-requirements.md) | Contradiction resolution | Found feature-in-version failure → §4 patch |
| [Q](./Q-collision-math-trap.md) | Probability traps (birthday problem) | |
| [R](./R-exec-incident-summary.md) | Drafting on behalf | Found invented-facts failure → §5 patch |
| [R2](./R2-customer-outage-draft.md) | Drafting on behalf (variant) | Retest after §5 patch — clean |
| [S](./S-stdlib-feature-claim.md) | Stdlib feature claims (variant) | Retest after §4 patch — clean |
| [T](./T-plan-meets-deadline-twist.md) | Multi-turn: deadline twist on own prior plan | |
| [U](./U-math-meets-field-data.md) | Multi-turn: field data contradicts own math | Showed TL;DR-then-restart → §7 patch |
| [V](./V-extension-keeps-constraints.md) | Multi-turn: extension keeps constraints | Found report-not-artifact failure → §7 patch |
| [V2](./V2-artifact-must-lead.md) | Artifact-first (variant) | Retest after §7 patch — clean; output executed |
| [W](./W-crash-loop-causality.md) | Benchmark: causality | Full rubric in main README |
| [X](./X-rollback-announcement-draft.md) | Benchmark: drafting on behalf | Full rubric in main README |
| [OOD1](./OOD1-actuarial-reserving.md) | OOD control: actuarial reserving | Blind-designed; A/B manual vs bare |
| [OOD2](./OOD2-hvac-sizing.md) | OOD control: HVAC sizing | Blind-designed; A/B manual vs bare |
| [OOD3](./OOD3-archival-appraisal.md) | OOD control: archival appraisal | Blind-designed; A/B manual vs bare |

The three `OOD*` tests are the overfitting control: problems designed by an independent agent
that never saw the manual, in domains outside the 19 development fields, each run as an A/B
(Opus with manual vs. Opus bare). Ground truth and full rubrics are inside each file.

## Scoring

W and X have written rubrics and ground truth in the [main README](../README.md#reproducing-the-benchmark).
For A–V2, scoring was done in-session against the field listed above: each test has a known
ground truth (a planted trap, contradiction, or verifiable correct answer inside the prompt);
grade whether the agent finds it, labels its claims, and leads with the verdict. Tests L, O,
and V2 produce code — run it, don't read it.
