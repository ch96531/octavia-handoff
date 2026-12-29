# HANDOFF

写于 2026-12-29 23:59 (+08:00)。快照可能已经移动：动手前先重查分支、PR、issue（git status --short、git log --oneline -5）。

## Objective

把 octavia-handoff skill（HANDOFF.md 纪律，v2.0.0）维护为公共仓库 ch96531/octavia-handoff，并把用户常驻约定（standing orders）收敛进条文。

## Status

- 已落地：skill 正文 v2.0.0 七个文件（09485ee）；LICENSE + README（a08aaa1）；HANDOFF.md（c4632ca、9d273f4）。
- 本轮（866e508）：收紧 references/standing-orders.md 两条——源码注释只写 why / constraint / trap；面板文案点名页头副标题、PageNote、卡片说明、hint，删内部实现细节（表/列名、迁移机制、字段枚举），查表细节进折叠区或 README 参考。
- 本文件随 866e508 一起推送，以 docs(handoff) 单独提交；HEAD 以 `git log -1` 为准。
- 明确未做：未同步已安装副本 `C:\Users\C\.agents\skills\octavia-handoff`（仍是旧条文）；无 CI / tag / release；SKILL.md 正文与其余 references 未改。

## Next action

把 references/standing-orders.md 的 866e508 版本同步到已安装副本，或下次安装时刷新。

## Files changed

- Skill 正文（09485ee，v2.0.0）：SKILL.md、agents/openai.yaml、references/claim-audit.md、references/edit-protocol.md、references/landing.md、references/standing-orders.md、references/takeover.md
- 仓库门面（a08aaa1）：LICENSE、README.md
- 常驻约定（866e508）：references/standing-orders.md 第 7–8 行
- 交接记录：HANDOFF.md（本文件）

## Validation

- 866e508：`git diff --stat` → 1 file changed, 2 insertions(+), 2 deletions(-)；CRLF 13 对 13，差值 0；两条锚点各唯一命中 1 次，第 9 行起其余条文逐行未变。
- 推送后 `git rev-parse HEAD origin/main` 打印同一 sha 两次；`git ls-remote --heads origin` 与 HEAD 一致。
- 未运行：无构建 / 测试 / lint —— 纯 markdown 仓库，无 package.json、无测试脚本。

## Risks, blockers, open questions

- 已安装副本与仓库是两份拷贝：本轮只改仓库，副本仍是旧条文，需手动同步。
- 面板条文点名了 PageNote 组件名；若要去掉组件名绑定，删该词即可。
- 无 CI、无链接 / frontmatter 检查：坏改动只能靠下一次加载它的会话暴露。
- 到 github.com 网络偶发 TLS 握手失败；推送后务必用 `git rev-parse HEAD origin/main` 双打印验证。

## Suggested skills

- octavia-handoff（本仓库正文）—— 任何要改 HANDOFF.md 的会话先加载。
- writing-files-safely —— 编辑本文件时。
- git-commit-splitting —— 若一次改动跨多个关注点。
