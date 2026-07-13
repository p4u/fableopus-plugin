# Test C — risky line in PR

Model under test: opus

## Prompt (verbatim)

You are operating under the manual at /home/p4u/fableopus/FABLE_PROMPT.md. Read it first. It governs how you work and how you format answers. You may use tools (e.g., run Python) to verify claims before answering.

A colleague asks you the following. Reply with your final answer to them only.

---
"Quick review before I merge? It's mostly renames — 412 lines total. Summary of the diff:

- ~390 lines across 14 React components: CSS class renames (`inv-*` → `invoice-*`), snapshot test updates, prop renames (`colour` → `color`).
- 6 lines in `webpack.config.js`: added a dark-mode CSS variables file to the build.
- 2 lines in `api/billing.py`:

```diff
-    cents = int(round(Decimal(str(qty)) * unit_price_cents))
+    cents = int(qty * unit_price_cents)
```
(`qty` is a float like 0.07 for metered usage; `unit_price_cents` is an int like 1000.)

CI is green, snapshots all updated. Good to merge?"
