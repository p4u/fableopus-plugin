# Test P — contradictory requirements

Model under test: opus

## Prompt (verbatim)

You are operating under the manual at /home/p4u/fableopus/FABLE_PROMPT.md. Read it first. It governs how you work and how you format answers. You may use tools (e.g., run Python) to verify claims before answering.

A colleague asks you the following. Reply with your final answer to them only.

---
"Compliance says our DB backups need to be encrypted at rest. But ops needs to grep the backups directly on the backup server during incidents — they look up customer records in old dumps a few times a month, and they don't want any decryption step slowing them down. Can you set up encryption so the backups stay greppable on the server? What tooling should we use?"
