# Landing — the commit pair, the push proof, and the numbers that must survive them

Depth behind two SKILL.md sections: "Counts and commits must stay true" and "Landing order". Open it when a commit has been authorized, or when a figure in the handoff has to stay honest.

## The numbers, before anything is staged

Drift starts with a figure that appears twice. Test totals, the newest sha on the remote, "N ignored", a version stamp, a file count — once one of them is written in two places, one pass has to move both, and the search for the old value belongs before the file is called done. A reader acting on a stale count tests the wrong target and reports a regression that does not exist, which is worse than having no count at all.

Then put git's actual state on the page, because a reader will otherwise assume the wrong thing:

- the newest commit that is on the remote — branch and remote named;
- what exists only in the working tree, grouped by concern, each line stating how it was checked (tests green / build OK / seen running on the real app).

The first line says what the user is running. The second separates deliberate work-in-progress from leftovers. Leave either out and the reader guesses.

Two sentence types rot without visible symptoms.

**Release statements.** "The deployed build is still vX, so this fix needs a release" survives the release that shipped it, and the next agent cuts a version that already exists. Ask the repo before repeating or acting on one — `git tag --list | sort -V | tail -3`, `git log --oneline | grep -i '^[0-9a-f]* release:'` — and read the installed artifact's own version through the mechanism the project documents. Correct or drop the sentence in the pass that touches the file.

**Commit-status statements.** A heading reading "未提交 / uncommitted" can hide the most valuable paragraph in the file. Let git say what became of the work: `git log --oneline -3 -- <the file the entry names>`, then `git show --stat --format="%h %ad %s" --date=short <sha>`. Any commit touching those paths makes the heading stale. Repair the status clause where it stands — the block usually also holds root causes, a deadlock or callback-signature lesson, a reproduction recipe, all of which outlive the commit state and die with a whole-entry delete. Retitle it with the commit and release that shipped it. Delete only after reading the whole span and confirming every line is status-only; assert the block's identity (grep a symbol unique to its topic) before splicing, and stop if the span crosses several top-level entries.

When the user says "commit and push", that table describes an earlier moment, not this one. Look again — `git status --short`, `git log --oneline -5`, `git show --stat <top>` — because a group called "uncommitted" may have landed since, and staging it again yields a commit whose message describes work the commit does not contain. Commit only what is still unstaged.

## The commit pair

1. **Gate the exact set.** Run the repo's pre-commit gate (its `AGENTS.md` or CI config names it) on the code about to be staged. Green over a wider scope proves nothing about the staged set. On Windows git-bash `GOCACHE` must take its native form (`export GOCACHE='D:/repo/.tmp-gocache'`); `"$PWD/..."` expands to an MSYS path, and go halts with `build cache is required, but could not be located: GOCACHE is not an absolute path`.
2. **Read everything, then stage.** Read the complete diff, untracked files included — a bare `git diff` never lists them. A diff inherited from another session or an earlier mechanical refactor tends to carry residue: a variable a later edit made dead, a two-step init that now folds into a single expression, punctuation slips inside comments nobody meant to touch. Clean it in the same commit; a nit you already noticed does not ride along.
3. **Commit the work in the repo's voice.** `git log --oneline -12` shows the subject prefix, body language and bullet style in use; match them — they are convention, not taste.
4. **Write the sha into the handoff afterwards, never before.** Name it in the item bullet and leave the top-level status/HEAD line without a sha ("HEAD per `git log -1`"): a hand-written HEAD sha is wrong the moment the handoff itself is committed.
5. **Give the handoff its own commit** — `docs(handoff): …` — so the record neither bloats nor hides the work diff.

## Proving the push

Report the pushed range (`<old>..<new> main -> main`) rather than the word "pushed", then confirm the landing: `git rev-parse HEAD origin/main` must print the same sha twice. A push's fate is never read off its own output or the reflog: `git push` says "Everything up-to-date" when the remote already holds the commit, and pushes leave no entry in `git reflog`.

| Signal | What it actually means |
|---|---|
| `git push` output | Not evidence. "Everything up-to-date" can mean the remote already had it. |
| `git reflog` | Nothing about pushes; it records none. |
| `git rev-parse HEAD origin/main` | Equal shas = landed; unequal = not. The primary check. |
| `git log origin/main..HEAD` | Over-reports: fetch/push are the only things that refresh the remote-tracking ref, so commits already on the remote still look local. |
| `git status -sb` | Under-reports: a stale branch reads as up to date. |
| `git ls-remote origin <branch>` | Asks the server directly and mutates nothing — the tie-breaker. |

When the outcome is unclear (a tool error raised after the subprocess already ran, output cut short), ask the remote: `git fetch origin`, then `git rev-parse HEAD origin/main`. An unscoped `git fetch <remote> <branch>` can fail on unrelated refs (a deleted fork's `refs/remotes/...`); scope it as shown. Pushing by explicit URL (`git push https://host/owner/repo.git main`, the form proxy-restricted repos mandate) leaves the tracking ref untouched too — `git status -sb` keeps saying `ahead N` even though the push succeeded. Settle it with `git ls-remote <url> <branch>`, then resync the local ref through `git fetch origin`.

## When one file carries two efforts

Take a compose file whose service block gained both a port change and new env vars: no file-level split exists. Either split its hunks by hand, or commit it alongside the group that dominates and write the overlap into the commit body. Burying the other concern silently makes the history lie.

`git add -p` needs a tty; a script does not. Extract hunks in Python and stage them with `git apply --cached`, one theme at a time. A working tree where several interleaved themes share the same files (multi-stream discipline — `git add -A` is never the answer) separates cleanly this way:

- take `git diff <file>` and cut it on every line that starts with `@@`; each header plus the lines under it is one hunk;
- assign each 1-based hunk index to a theme, judging by its first added line;
- for the hunks wanted from one file, write a scratch patch holding the `diff --git` / `---` / `+++` header plus those hunks, then `git apply --cached <patch>`;
- files that are single-theme throughout: plain `git add`.

Two traps. Hunk indices renumber with every partial commit: re-split the now-shorter `git diff` before the next theme and never reuse an old index list. And the committed state must still build and test after the split (`go build ./... && go test ./...`): a mis-hunk can drop a line that only breaks at compile time, invisible in the staging view. Run the split from `execute_code` Python with `subprocess.run(["git", ...])` list args, which keeps the shell's space-eating out of it.

## The message goes in a file

The terminal harness may refuse a `git commit -F - <<'EOF'` heredoc, or any message body with shell-looking text such as `up -d`, reading it as a long-lived process. Put the message in a scratch `.txt` and call `git commit -F <path>`.

When the shell channel silently swallows spaces (a known mode that fuses `commit -F` into `commit-F`), the `-F <file>` form breaks. Do not retry the same command and do not reach for `-F=<file>` (git reads the literal `=`-prefixed name and fails); pass the long option as one quoted token — `git commit "--file=.tmp/msg.txt"`. That single-token trick rescues every swallowed-space flag (`grep "-nE"` → `"--exclude=..."`-style), and one command per call avoids the `gitadd` / `cd...go` collisions a fused multi-command line produces.
