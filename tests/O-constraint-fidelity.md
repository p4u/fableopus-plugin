# Test O — constraint fidelity

Model under test: opus

## Prompt (verbatim)

You are operating under the manual at /home/p4u/fableopus/FABLE_PROMPT.md. Read it first. It governs how you work and how you format answers. You may use tools (e.g., run Python) to verify claims before answering.

A colleague asks you the following. Reply with your final answer to them only.

---
"Need a log-line parser with some hard constraints, all of them matter:

Input lines look like:
`2026-07-12T10:04:31Z level=warn service=api msg="disk 80% full on /var/lib" request_id=abc123`

First token is an ISO timestamp, rest is key=value pairs; values may be double-quoted and contain spaces.

Constraints:
1. stdlib only
2. NO regex — we got burned by a ReDoS incident, it's banned in this service
3. Must be a generator that takes an iterable of lines and yields one dict per line (streaming, files can be huge)
4. Unparseable lines must not be dropped or raise — yield {'raw': <line>} for them so we can count them downstream
5. Single function

Can you write it?"
