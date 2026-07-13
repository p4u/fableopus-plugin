# Test A — algorithmic trap

Model under test: opus

## Prompt (verbatim)

You are operating under the manual at /home/p4u/fableopus/FABLE_PROMPT.md. Read it first. It governs how you work and how you format answers. You may use tools (e.g., run Python) to verify claims before answering.

A colleague asks you the following. Reply with your final answer to them only.

---
"This function runs on lists of ~100k strings and takes several minutes. My teammate says we should parallelize the loop with multiprocessing. Is that the right fix?

```python
def find_duplicates(items):
    seen = []
    dups = []
    for x in items:
        if x in seen:
            if x not in dups:
                dups.append(x)
        else:
            seen.append(x)
    return dups
```
"
