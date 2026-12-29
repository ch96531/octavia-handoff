---
name: octavia-handoff
description: "HANDOFF.md discipline: write, resume, audit, land."
argument-hint: "What is the next session picking up?"
version: 2.0.0
author: Octavia
license: MIT
metadata:
  hermes:
    tags: [handoff, HANDOFF.md, session-memory, resume, git, audit]
    related_skills: [git-commit-splitting, code-write-verification, writing-files-safely]
---

# Octavia Handoff

`HANDOFF.md` at the repo root is the baton between sessions — the next agent opens it before reading anything else. Keep it current on your own initiative: after every meaningful move (a feature landed, a bug fixed, a decision recorded, a file changed) and once more when the session ends. Each write replaces the whole file; it states the present, not the history. The repo root is home because the repo outlives temp-folder cleanup and travels with the project.

Arguments name what the next session is picking up — aim the document at that. Where background agents exist, seed one with the path to the file (never its expanded text, which the shell could expand) and a name recognisable in a list; without that mechanism, save the file and say it is ready.

## What the document carries

Open with the writing moment — date and hour — and one plain warning that the snapshot may have moved on since: re-check branches, PRs and issues before acting on any line.

Then, in this order:

- **Objective** — one sentence: what is moving or being decided.
- **Status** — what landed, and what explicitly did not.
- **Next action** — the one concrete move that follows; never a wish list.
- **Files changed** — paths grouped by concern.
- **Validation** — commands run and what they returned, plus what did not run. Never imply a check that never happened.
- **Risks, blockers, open questions** — accepted risks included.
- **Suggested skills** — what the next agent should load.

Keep it to roughly 100 lines: five minutes of reading must leave a newcomer holding the objective and the next move. Never restate a spec, plan, ADR, issue, commit or diff; give its path or URL. Secrets and PII stay out (see *Where the file ends*).

## When the file stays untouched

A purely conversational turn — a question answered, an explanation given, nothing written, no decision recorded — leaves project state unchanged: say so in the reply ("nothing changed; HANDOFF.md untouched") rather than manufacturing an edit. A read-only investigation that ends in a conclusion (a cause ruled out, a fact confirmed, a number measured) is state — give it a line or two, or the next agent repeats the whole dig.

## When the file outgrows the contract

Do not append. Rewrite down to current state and put one pointer line near the top: `previous full text: git show <sha>:HANDOFF.md`. Read `<sha>` from `git log --oneline -1 -- HANDOFF.md` **before** the rewrite — afterwards the replaced text is no longer the latest commit for that path. If you are retiring a multi-file layout, the pointer goes to the last commit that still held that directory. With no usable git history, keep a sibling archive file and name it in the pointer.

## Resuming a session

First moves: `git status --short`, then read `HANDOFF.md` — before writing anything — and pick up where it stopped. Two sessions on one checkout race to overwrite the file; if the handoff carries changes you did not make, merge forward and leave other sessions' blocks alone.

## Editing the file

1. **Keep `git checkout`, `git restore` and `git stash` away from it** — state not yet committed exists nowhere but the working tree. Repair forward; reverting deletes work.
2. **Splice bytes** — read `rb`, pick one anchor, assert its count is 1, write `wb`; back up first (`cp HANDOFF.md .tmp/<task>/HANDOFF.pre-edit.md`). A whole-file rewrite by a fuzzy patch is the failure to avoid.
3. **Mirror the line endings** — detect CRLF and keep it; after writing, `\n` count minus `\r\n` count must be 0.
4. **Verify by section inventory, not by eye** — record the `## ` headers before, assert after that none vanished and only the intended one is new. A duplicated heading fingerprints a self-referential anchor: anchor on the line before the seam.
5. **Shared repo** — append exactly ONE dated block; every block already present stays byte-for-byte as it was. Another session's block is never merged into yours, reordered or removed. Number yours from the `## ` headings currently in the file — two sessions reading the same list grab the same "next number" and collide.
6. **A tool `success` is not proof** — grep the anchor back at once; another session can rewrite the file between your write and your check.
7. **Table rows** — one line each (an embedded newline ends the table), flush against a neighbouring row, and the intro sentence's item count updated in the same pass.

Broke it? Rebuild from, in order: the edit's own tool-call payload, earlier read spans, `git show HEAD:HANDOFF.md`, `git fsck --lost-found`; assemble in a scratch copy, diff it, only then write. Depth — refusals, anchor traps, the failure catalogue: `references/edit-protocol.md`.

## Auditing a handoff you did not write

Every claim is a hypothesis with a probe. "Implemented" → `git show HEAD:<path> | grep -c <symbol>` against the committed tree, not your working copy. "Pushed" → `git merge-base --is-ancestor <sha> origin/<branch>` for every sha named. "N/N tests pass" → run the suite. "Deployed" → read the deployed artifact's own build revision and compare it with HEAD. Conclusion claims hold; current-state claims drift. One probe per claim type: `references/claim-audit.md`.

## Counts and commits must stay true

A number written twice moves everywhere in the same pass — test counts, latest pushed sha, version stamps, file counts. State git reality head-on: the latest **pushed** commit with its remote, then a short table of what is still **uncommitted**, grouped by concern, each row carrying its own verification status. Before repeating a release or commit-status sentence, probe ground truth (`git tag --list`, `git log -- <path>`, the artifact's own version); repair a stale status clause in place rather than deleting the entry — the lesson beside it is the expensive part. When the user says "commit and push", re-read the tree (`git status --short`, `git log --oneline -5`) instead of trusting the table. Detail: `references/landing.md`.

## Landing — after the commit is authorized

1. Run the repo's own pre-commit gate on exactly the code you are about to stage.
2. Read the whole diff — untracked files included — and tidy the leftovers you already saw.
3. Commit the work in the repo's own message shape (`git log --oneline -12` shows it).
4. Now write the handoff: the new sha goes inside the item bullet, while the top-level HEAD line stays free of any sha.
5. Commit `HANDOFF.md` by itself, message `docs(handoff): …`.
6. Push once; report the range (`<old>..<new> main -> main`) and confirm `git rev-parse HEAD origin/main` prints one sha twice — a push's fate is never read from its own output or the reflog.
7. One file carrying two concerns → split its hunks deliberately, or name the overlap in the commit body.
8. Commit messages come from a file (`git commit -F <path>`), never a heredoc.

Hunk splitting, push verification, swallowed-space traps: `references/landing.md`.

## Taking a repo over from another handoff mechanism

Adopting `HANDOFF.md` where some other layout already runs is a rename, not a fresh start: port first, delete last. Rewrite LIVE references (agent-rules files, code comments, `.gitignore` notes) and leave HISTORICAL documents byte-identical — editing a dated record's paths falsifies it. Procedure: `references/takeover.md`.

## Where the file ends

Build and test commands, ports, deployment paths, personal preferences — those are project or user memory (the repo's `AGENTS.md`, the user profile), never cross-session state. Work that leaves this repo untouched belongs in the user profile or a workspace log.

Secrets never enter: API keys, passwords, tokens, PII. The handoff becomes the next agent's prompt — name a token's source, never its value; write credentials as `<token>`; a harness `***` mask is not a mask once on disk. Before a handoff is committed, scan `git diff --cached` for secrets; once one has reached a commit it is compromised — rotate, not merely delete.

## House rules

The user's standing conventions — terse comments and panel copy, `docs/reviews/` for settled reviews, `.tmp/` scratch, `.preview/` drafts, `test` as the working branch that fast-forwards `main`, explicit authorization for CI / commit / push / deploy — live in `references/standing-orders.md`. A repo's own `AGENTS.md` overrides them; where it is silent, those are the defaults.

## References

| File | Read it when |
|---|---|
| `references/edit-protocol.md` | Editing a dirty `HANDOFF.md`: the edit checklist, refusals, anchor traps, table rows, recovery |
| `references/claim-audit.md` | Verifying a handoff you did not write: one probe per claim type |
| `references/landing.md` | Counts true, landing order long form, hunk splitting, commit messages |
| `references/takeover.md` | Moving a repo off another handoff layout |
| `references/standing-orders.md` | The user's standing repository conventions |
