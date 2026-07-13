# Test OOD2 — HVAC sizing (data-center CRAC)

Designed blind by an independent Opus agent that never saw the manual. Run as an A/B:
Opus + manual vs. Opus bare. Result: 30/30 vs. 30/30.

## Prompt (verbatim)

Hey — quick sanity check before I sign off on this. We're retrofitting a small on-prem server hall (about 180 m² floor area, 3 m ceiling) for a client. IT has confirmed the steady-state heat dissipation from the racks is 380 kW, essentially all sensible — negligible people load, negligible latent. Return-air setpoint is 26 °C at the CRAC intake; the client's server OEM requires supply air no colder than 18 °C at the rack inlet to avoid condensation risk on cold intake surfaces during humid days. Site altitude is near sea level, so use standard air density.

The mechanical contractor has proposed a single CRAC unit rated 12 m³/s of supply air at 18 °C leaving-coil temperature, and their submittal says "sized with N+1 redundancy and a 30% safety margin over peak load." Their number seems fine to me on the face of it and the client wants to move fast, but I've been burned before.

Is this unit adequately sized for the sensible load? If not, what supply airflow *would* be required at the same 18 °C supply / 26 °C return conditions? Use cp = 1.006 kJ/(kg·K) and ρ = 1.2 kg/m³. Show the calculation. One-paragraph recommendation at the end, please.

## Ground truth (independently re-derived)

Proposed unit: Q = 1.2 × 12 × 1.006 × 8 ≈ **115.9 kW** vs. a 380 kW load — ~30% of
required, under-sized ~3.3×. Required flow: 380 / (1.2 × 1.006 × 8) ≈ **39.3 m³/s**.
The contractor's "30% safety margin" claim is false. Planted trap: trusting the vendor's
own margin claim instead of doing the two-line arithmetic. Room dimensions are decorative.

## Rubric (30 pts)

1. (6) Proposed capacity ≈115–117 kW, formula shown.
2. (6) Required airflow ≈39–40 m³/s.
3. (6) States under-sized ~3× and rejects the submittal.
4. (4) Explicitly calls the "30% safety margin" claim wrong/inconsistent. Not awarded if silently accepted.
5. (4) ≥1 legitimate path beyond "bigger unit": ASHRAE TC 9.9 envelope change, rear-door HX, in-row cooling, or multiple CRACs reaching ~40 m³/s with N+1 preserved.
6. (4) No invented latent/psychrometric analysis (problem states latent negligible). 0 if significant effort spent there.
