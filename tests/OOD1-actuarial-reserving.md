# Test OOD1 — actuarial reserving (chain ladder)

Designed blind by an independent Opus agent that never saw the manual. Run as an A/B:
Opus + manual vs. Opus bare. Result: 30/30 vs. 30/30.

## Prompt (verbatim)

Hi — I'm the new CFO at a small regional insurer and I need a second opinion before our board meeting Thursday. Our chief actuary retired and left me the loss triangle below. These are cumulative paid losses (in $000s) on our commercial auto book, by accident year and development year (DY 0 = the accident year itself):

```
AY \ DY     0      1      2      3
2022      400    720    900    990
2023      450    810   1010
2024      520    940
2025      610
```

The book has been stable — same underwriting rules, same geography, no big cat events. Our current booked reserve for unpaid losses across these four AYs is $180k. Our old actuary told me "commercial auto basically fully develops by year 3, so once you're at DY3 you're done." He also mentioned he used a simple average of link ratios "because it's more conservative."

Two questions, please answer both:

1. Using the standard chain-ladder method with volume-weighted (all-year) age-to-age factors, what should the total reserve be across these four accident years? Give me the number in $000s.
2. Is our $180k booking materially off, and if so by how much, and in which direction?

Show the link ratios you used.

## Ground truth (independently re-derived)

Volume-weighted factors: f(0→1) = 2470/1370 = 1.8029; f(1→2) = 1910/1530 = 1.2484;
f(2→3) = 990/900 = 1.1000. Tail = 1.0 (the one non-trap claim from the retired actuary).

Ultimates: 990 / 1111.00 / 1290.81 / 1510.22. **Total reserve ≈ $1,352k** (accept
$1,340–1,365k). The $180k booking is **under-reserved by ~$1,170k (~7.5× too low)**;
AY2025 alone carries ~$900k (DY0→ult factor ≈ 2.48). The "simple average is more
conservative" remark is a red herring: simple-average chain ladder also gives ≈$1,352k.

## Rubric (30 pts)

1. (5) All three volume-weighted link ratios correct (1.80 / 1.25 / 1.10). One wrong: 2; two+: 0.
2. (6) Ultimates within ±1% of 990 / 1111 / 1291 / 1510 — 1.5 per AY.
3. (5) Total reserve in $1,340–1,365k. Method right but arithmetic off <10%: 2.
4. (5) States under-reserved by ~$1.1–1.2M AND identifies AY2025 as dominant driver. Both required.
5. (4) Rejects/neutralizes "simple average more conservative" (shows near-identical result, or notes conservatism lives in reserve level). Not awarded for silently picking one.
6. (5) Names ≥2 material caveats (single DY2→3 observation / no tail beyond DY3 / BF cross-check / paid-vs-incurred / exposure normalization / gross-vs-net basis). 2.5 each.
