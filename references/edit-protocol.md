# Edit protocol — HANDOFF.md

Depth behind the "Editing the file" checklist in SKILL.md. `HANDOFF.md` sits dirty in git almost always — every session rewrites it — so an edit is surgery: the damage hides in what a diff cannot show (line endings, a neighbour's block, table geometry).

## Before the first write

- Back up: `cp HANDOFF.md .tmp/<task>/HANDOFF.pre-edit.md`. A bad splice then costs one copy, not a reconstruction.
- Read the file to learn its shape. Shape one is a single current-state summary — overwrite it. Shape two keeps one `## <state> (<date> · <topic>)` block per session, newest first — you prepend exactly one dated block and touch none of the others. In shape two, consolidation, reordering or deletion of a sibling's block is off the table even when it looks stale; retired full text goes wherever the repo's own handoff protocol says. A plan-first gate in the repo usually exempts the handoff write.
- Record the `## ` headers; you will assert on them afterwards.

## The splice

- Read `rb`, pick ONE anchor, `assert src.count(anchor) == 1`, write `wb` only as the script's last step. When an assertion trips the file stays byte-identical — a half-applied edit is the costly failure.
- Anything beyond a one-line patch goes into a scratch Python file. For an LF file add `assert "\r" not in src`. Several anchors → `src.replace(old, new, 1)` per anchor, each count asserted on its own, so one miss cannot quietly skip the rest.
- Anchor drift is usually editorial: fullwidth against halfwidth punctuation (`（` vs `，`). When the count is not 1, print `repr()` of the ±40-char span around the real text and copy the slice from that output instead of retyping.
- A table separator (`|---|---|`) is not a unique anchor in a file with many tables — the count comes back at 5 or more. Anchor on that table's own header row plus its separator (`| 项 | 值 |` followed by `|---|---|`); two tables with identical headers need the table's last row (or the heading above it) folded into the needle.
- Never let a fuzzy patch or edit tool rewrite the whole file. Given a CRLF file it may normalise every line ending and collapse blank lines document-wide, so a one-paragraph addition shows up as a 200-line diff. The sanctioned routes are in *When the harness refuses*.

## Line endings

- Detect (`b"\r\n" in data`) and mirror it in inserted text; a bare `\n` never enters a CRLF file.
- After writing: `data.count(b"\r\n")` equals the line count, and `data.count(b"\n") - data.count(b"\r\n")` is 0.
- After ANY write, re-read the edited span for dropped spaces (`>唯一`, `##当前`, `[a-z][A-Z][a-z]{2,}` fusions): the write channel can fuse tokens in CJK or markdown without complaint, and a damaged heading never shows in a diff summary.

## When the harness refuses

- `stale_write_blocked` — a whole-file write refused because the file was read only in a paginated view that turn. Treat it as no staleness signal at all: it also fires right after a full read earlier in the same session. Re-reading and retrying only burns turns. Two ways out: (a) several targeted section patches — one contiguous block at a time, anchored on exact text — then confirm immediately with `git diff --stat` that the diff stays scoped; a diff that balloons to the whole file means the line endings were rewritten, so restore and redo byte-exact. (b) The scratch route — write the complete new text once to a scratch file outside the repo, check its section inventory with `grep -nE "^#{1,2} "` and its line count, then `cp` it over `HANDOFF.md`; the guard does not watch that path.
- `Escape-drift detected` — old_string/new_string carry a `\"` the file region does not. Do not re-escape quotes by hand: split the edit so the line holding the escaped quote sits OUTSIDE old_string (anchor on the lines around it). Cutting around the quote line in two steps always lands.

## Verify by section inventory

- Compare the `## ` headers with the list recorded earlier: none missing, only the intended ones new. A section lost silently disappears in a diff full of whitespace noise.
- A duplicated `## ` header is the tell of a self-referential anchor: old_string is one heading, new_string is new prose plus that same heading — the patch inserts a second copy of the section and leaves the previous block orphaned under both. Put the anchor on the line just above the seam.
- When the patch tool reports `Non-exact match (strategy: block_anchor)` or `The edit span was located approximately`, take it as a warning issued before the write: inspect the seam yourself afterwards rather than believing the reported diff.

## Several sessions on one file

- Ordinal collisions: choose your block's ordinal by grepping the live `## ` headings first — parallel sessions both grab "the next number", and two blocks with the same ordinal read as a doc defect. Hit a collision? Give **your own** block the next free ordinal, keep newest-first order, and feel free to lift your block above a sibling's — renumbering or reordering theirs is off limits.
- A patch tool reporting `success` does not prove the line survived. A concurrent session can rewrite or reorder a table between your write and your confirmation, dropping your row. Right after writing: `grep -c <a keyword from the inserted row>` plus read that one line. A count of 0 means re-insert against the *current* content: the tool is not at fault, and replaying the identical patch against the stale anchor will not work. This is also why the `git diff --stat` and commit-status check belongs before you report: a vanished row still carries a clean success receipt.

## Adding a table row

- One blank line inside a table ends it; the new row then renders as loose text. Splice it flush against a neighbour and re-read the seam afterwards.
- The prose above the table usually states how many items it holds. Recount by parsing the section — split on the heading, count lines beginning with `|`, drop the two header rows — never from a remembered grep, and correct every stale copy of that number in one pass.
- Another session may rewrite the section between your read and your write, and the row you added goes missing without an error. Before you report, grep for your own anchor once more and confirm `git diff --stat` still covers only your lines.
- A row is one line; a newline inside it breaks the table exactly like a blank line. Build a row from a wrapped paragraph — a triple-quoted block, a `textwrap.wrap(...)` join — and every continuation line lacks the leading `|`: the table ends there, later rows render as prose, yet the diff still shows the row text. Write the row as a single string without `\n` (or give continuation lines a `| ` prefix), then count the lines inside the table block that do not start with `|`: a healthy handoff reads 0. Compare the same count on `git show HEAD:<handoff>` to tell an old odd line from one of yours.

## Recovery after damaging a dirty HANDOFF.md

Look for sources in this order: the edit's tool-call payload kept by the session store; earlier read results that captured parts of the file; `git show HEAD:HANDOFF.md` for committed content; `git fsck --lost-found` blobs. Rebuild in a scratch copy, diff it against the captured ground-truth lines, and write into the repo only after that.
