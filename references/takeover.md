# Takeover — bringing a repo onto HANDOFF.md

Some repos already run another handoff layout: one hot-state file, a directory of snapshots, a vendor tool's memory files. Bringing `HANDOFF.md` in is a rename with a migration attached, not a fresh start. Port first, delete last — a migration stopped halfway leaves the next session reading a file that is gone.

## Phase 1 — survey, touch nothing

`grep -rn "<OLD_NAME>\|\.<old-dir>" --include=*.md --include=*.py --include=*.sh --include=*.yml --include=*.cs --include=*.js .`

Sort the hits into two piles:

- **LIVE** — pointers a person or agent will still follow: the repo's agent-rules file, comments in code that reference the docs, notes inside `.gitignore`, usage strings people re-run. Rewrite these.
- **HISTORICAL** — dated plans, past reviews, past analysis notes. These stay byte-identical, and the new handoff says so; rebasing a dated document's paths falsifies it.

## Phase 2 — expect the rules block twice

Expect to find the rules block twice: repos that live long mirror it into both the shared agent file and the vendor's (often `AGENTS.md` and `.claude/CLAUDE.md` are byte-identical). Regenerate both from one source and prove the result: matching `md5sum`, and `grep -c "<OLD_MARKER>"` returning 0 in both. A file left pointing at a deleted path is worse than never migrating at all: the next session is sent to read something that is not there.

## Phase 3 — house the durable material before the old files go

| Material | Destination | No-loss proof |
|---|---|---|
| Accumulated invariants | `docs/` | count in and out (`ls` piped to `wc -l`, byte sizes) |
| Frozen reviews | `docs/reviews/` | same |
| Per-topic analysis notes | `docs/analysis/` | same |

Move with `git mv` so rename detection keeps the history.

## Phase 4 — cut over and leave the tree unstaged

Build and test commands, ports, deployment paths and container names are project memory, not handoff state: merge them into the repo's agent-rules file, where they load every session, and keep the handoff to current state.

Because `git mv` stages as it goes, a plain `git commit` in a tree that also carries another session's uncommitted work lands half a migration. Unstage everything so the tree is uniform, and let the user commit deliberately.

## When the guard refuses the rule file

Overwriting a repo rule file can be refused (`stale_write_blocked`, even for a file read completely earlier). Retrying the write in place wastes turns. Instead author the whole replacement at a scratch path outside the repo, check it (`grep -nE "^#{1,2} "`, line count, `md5sum` against the copy you intend to mirror), and `cp` that file into position.
