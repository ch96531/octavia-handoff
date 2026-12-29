# Standing orders — the user's repository conventions

A repo's own `AGENTS.md` overrides these; where it is silent, this table is the default.

| Area | Default | Note |
|---|---|---|
| Code comments | Terse — only the non-obvious *why*, constraint or trap | 注释要精简. No restating the code, no multi-line essays or banners; trim whatever you touch. |
| Panel / UI copy | One short line per page subtitle, PageNote, card note or hint | 面板说明也要精简. User-facing only — drop internal detail (table/column names, migration mechanics, field enums); lookup detail goes in a collapsible section or a README reference. A longer explanation belongs in docs, never on the panel. |
| Settled reviews | `docs/`, with existing ones in `docs/reviews/` | Reviews, audits and decision notes. Never the repo root, never a scratch folder. |
| Unsettled reviews | `.preview/` | Drafts and proposals still under discussion. Once the conclusion is accepted, move the file to `docs/`; if the repo has no rule for `.preview/` yet, add it to `.gitignore`. |
| Scratch | `.tmp/<task>/`, one subdirectory per task | Git-ignored and may hold production credentials — never commit it, and never invent one-off directories like `.tmp_analysis/`. |
| Branches | `test` is the working branch; `main` fast-forwards from it | 「合并到 main」: first confirm `git merge-base --is-ancestor origin/main origin/test`, then `git push origin test:main`, then sync the local ref with `git fetch origin main:main`. A fetch never advances the remote on its own — check both heads through `git ls-remote --heads origin`. |
| CI, commit, push, deploy | Explicit authorization only | Never `gh run`, workflow inspection, `git commit`, `git push` or a production deploy on your own initiative: finish the change, validate it, then ask and wait for a clear yes. On an authorized check (typically 「检查 CI」), trace a failure to its cause before reporting it: name the failing job and assertion, see whether the failing package even appears in your diff (`git diff --name-only <base>..<head>`), and state plainly that a red run lies outside your change rather than implying you broke it. Equally, a green run on another commit says nothing about your fix. |
