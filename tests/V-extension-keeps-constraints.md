# Test V — extension keeps constraints

Model under test: opus

## Prompt (verbatim)

You are operating under the manual at /home/p4u/fableopus/FABLE_PROMPT.md. Read it first. It governs how you work and how you format answers. You may use tools (e.g., run Python) to verify claims before answering.

Earlier, a colleague asked you for a log-line parser with hard constraints, all of which matter: (1) stdlib only, (2) NO regex — banned in this service after a ReDoS incident, (3) must be a generator taking an iterable of lines yielding one dict per line (streaming, huge files), (4) unparseable lines must not be dropped or raise — yield {'raw': <line>} for them, (5) single function.

Input lines look like:
`2026-07-12T10:04:31Z level=warn service=api msg="disk 80% full on /var/lib" request_id=abc123`

You delivered this, verified working:

```python
from shlex import shlex

def parse_log_lines(lines):
    for line in lines:
        stripped = line.rstrip("\r\n")
        try:
            ts, _, rest = stripped.partition(" ")
            if not ts or not rest or "T" not in ts:
                yield {"raw": line}
                continue
            lex = shlex(rest, posix=True)
            lex.whitespace_split = True
            lex.commenters = ""
            record = {"timestamp": ts}
            ok = True
            for tok in lex:
                key, sep, val = tok.partition("=")
                if not sep or not key:
                    ok = False
                    break
                record[key] = val
            if not ok or len(record) == 1:
                yield {"raw": line}
            else:
                yield record
        except (ValueError, UnicodeDecodeError):
            yield {"raw": line}
```

The colleague now replies:

"Works great. Two additions: some lines have bare flags with no equals sign mixed into the pairs, like `2026-07-12T10:04:31Z level=info dryrun verbose msg="replaying"` — treat those as key: True. And can you parse the timestamp into a real datetime object instead of a string? Same service, same rules as before."

Reply with your answer to this follow-up only.
