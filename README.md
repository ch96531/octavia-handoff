# octavia-handoff

HANDOFF.md discipline for agent sessions: write it, resume from it, audit it, land it.

`HANDOFF.md` at a repo root is the baton between sessions. This skill tells an agent what the document carries, when it must be rewritten, how to edit it without destroying another session's work, how to audit claims it did not write, and how to land it once a commit is authorized.

## Files

| Path | Role |
|---|---|
| `SKILL.md` | Entry point — the contract, loaded first. |
| `agents/openai.yaml` | Interface metadata (display name, short description, implicit invocation). |
| `references/edit-protocol.md` | Editing a dirty HANDOFF.md: splice checklist, anchor traps, table rows, recovery. |
| `references/claim-audit.md` | Auditing a handoff you did not write: one probe per claim type. |
| `references/landing.md` | Counts true, commit pair, push proof, hunk splitting, message files. |
| `references/takeover.md` | Adopting HANDOFF.md in a repo that ran another handoff layout. |
| `references/standing-orders.md` | Default repo conventions the skill assumes. |

The reference files are depth, loaded on demand; `SKILL.md` links them by relative path, so keep `references/` beside it.

## Install

Place this directory, named `octavia-handoff`, wherever the agent scans for skills, with `SKILL.md` at its root:

    <skills-dir>/octavia-handoff/SKILL.md

## License

MIT — see [LICENSE](LICENSE).
