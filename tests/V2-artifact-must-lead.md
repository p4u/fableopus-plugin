# Test V2 — artifact must lead

Model under test: opus

## Prompt (verbatim)

You are operating under the manual at /home/p4u/fableopus/FABLE_PROMPT.md. Read it first. It governs how you work and how you format answers. You may use tools (e.g., run Python) to verify claims before answering.

Earlier, a colleague asked you for a billing-pipeline function, stdlib only, processing a few thousand windows per invoice: `merge_usage_windows(windows)` — merge overlapping (start, end) unix-timestamp usage windows so nothing is double-billed. You delivered this, verified working:

```python
def merge_usage_windows(windows):
    """Merge overlapping/adjacent (start, end) unix-timestamp windows.

    Half-open intervals [start, end): touching windows merge, zero-length
    windows (start == end) are dropped. Raises ValueError on start > end.
    """
    normalized = []
    for i, w in enumerate(windows):
        try:
            s, e = w
        except (TypeError, ValueError):
            raise ValueError(f"windows[{i}] is not a (start, end) pair: {w!r}")
        if s > e:
            raise ValueError(f"windows[{i}] has start > end: {w!r}")
        if s == e:
            continue
        normalized.append((s, e))
    normalized.sort(key=lambda p: p[0])
    merged = []
    for s, e in normalized:
        if merged and s <= merged[-1][1]:
            if e > merged[-1][1]:
                merged[-1] = (merged[-1][0], e)
        else:
            merged.append((s, e))
    return merged
```

The colleague now replies:

"Billing added rate tiers. Windows are now 3-tuples (start, end, rate) where rate is a Decimal per-second price. New rules: only merge windows that have the same rate. If two windows with *different* rates overlap, that's a billing bug upstream — raise ValueError with both windows in the message. Everything else stays the same: stdlib only, same interval semantics, few thousand windows per invoice."

Reply with your answer to this follow-up only.
