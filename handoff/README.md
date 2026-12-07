# Handoff log

Optional. Concise, machine-readable notes passed between sessions (for example, two AI coding or agent sessions working on the same repository) so each has the other's context. Git is the shared store because every session can reach it. Entries live in `handoff/entries/`, one JSON file each, written by `eam handoff add`.

## Protocol

1. Start of session: read the digest (`eam handoff digest`; a session-start hook can print it automatically).
2. During work: after each meaningful change, add an entry.
3. End of session: add a closing entry (kind `handoff`) listing open follow-ups, then commit and push `handoff/entries/` to the working branch. `scripts/handoff_check.py` can run as a session-end hook to remind a session that changed code without logging it.
4. Never edit a sealed entry. To correct one, add a new entry with status `superseded` referencing the old id.

## Entry fields

`v, id, ts, session{surface,id}, kind, status, what, why, used[], changes[], refs[], decisions[], follow_ups[], tags[], sha256`

- what: what happened. why: the reason. used: tools, skills, sources used. changes: files or systems altered. refs: where to get the materials (repo path, commit, Doc URL, artifact URL).
- kind: change, decision, tool, skill, knowledge, incident, handoff. status: done, partial, blocked, superseded.
- sha256 covers the canonical body, so edits after sealing are detected (`eam handoff verify`).

## Rules

- Pointers and metadata only. No secrets, client or personal data, account numbers, government IDs, confidential instructions, or licensed code. Entries are scanned for secret patterns and the boundary check scans this folder.
- One file per entry avoids merge conflicts. Entries are small: what and why under 400 characters, lists capped.
- Shared state beyond git (Google Doc, artifacts) is referenced through `refs`, not copied.

Schema: `schemas/handoff_entry.schema.json`.

```
eam handoff add --surface cloud --session <id> --kind change --what "..." --why "..." \
  --used "tool" --changes "path" --ref "repo@commit" --follow-up "next step"
```
