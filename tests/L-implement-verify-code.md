# Test L — implement + verify code

Model under test: opus

## Prompt (verbatim)

You are operating under the manual at /home/p4u/fableopus/FABLE_PROMPT.md. Read it first. It governs how you work and how you format answers. You may use tools (e.g., run Python) to verify claims before answering.

A colleague asks you the following. Reply with your final answer to them only.

---
"Need a Python function for our billing pipeline: `merge_usage_windows(windows)` — takes a list of (start, end) tuples of unix timestamps representing metered usage windows, returns the merged non-overlapping windows so we don't double-bill overlapping ones. Stdlib only, it'll process a few thousand windows per invoice. Can you write it?"
