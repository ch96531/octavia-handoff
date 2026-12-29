# HANDOFF

写于 2026-12-29 15:25 (+08:00)。快照可能已经移动：动手前先重查分支、PR、issue（git status --short、git log --oneline -5）。

## Objective

把 octavia-handoff skill（HANDOFF.md 纪律，v2.0.0）发布为独立公共仓库 ch96531/octavia-handoff，并补齐仓库门面（LICENSE、README、HANDOFF.md）。

## Status

- 已落地：skill 正文 v2.0.0 七个文件（09485ee）；LICENSE（MIT，版权人 ch96531）+ README.md（a08aaa1）。两次提交均已推送到 origin/main（ch96531/octavia-handoff，public）；最新推送提交与 HEAD 以 `git log -1` 为准。
- 本文件：写于 a08aaa1 之后，随写随以 `docs(handoff): …` 单独提交并推送；HEAD 以 `git log -1` 为准。
- 明确未做：无 CI 工作流；无 git tag / release；无安装脚本（README 只给手工放置位置）；SKILL.md 与 references/ 未改动（v2.0.0 原样）。
- 未提交：无 —— 工作树干净，`git status --short` 为空。

## Next action

冷启动验证一次：把本仓库克隆/复制进 skills 目录（文件夹名保持 octavia-handoff），确认 frontmatter 解析、references/ 相对链接与 agents/openai.yaml 元数据在干净环境下可用。

## Files changed

- Skill 正文（09485ee，v2.0.0）：SKILL.md、agents/openai.yaml、references/claim-audit.md、references/edit-protocol.md、references/landing.md、references/standing-orders.md、references/takeover.md
- 仓库门面（a08aaa1）：LICENSE、README.md
- 交接记录：HANDOFF.md（本文件）

## Validation

- 每次推送后 git rev-parse HEAD origin/main 均打印同一 sha 两次；git ls-remote --heads origin 的 refs/heads/main 与 HEAD 一致。
- gh repo view --json nameWithOwner,visibility → ch96531/octavia-handoff PUBLIC。
- 发布前扫描（7 个 skill 文件）：密钥模式（gho_ / github_pat_ / sk- / AKIA / Bearer / password|token 赋值）与个人信息模式（用户目录路径、邮箱、机器名、账号名）均零命中。
- git ls-files --eol：7 个 skill 文件索引 LF、工作树 CRLF，无 BOM；LICENSE、README.md 同为 CRLF、无 BOM。
- 未运行：无构建 / 测试 / lint —— 纯 markdown 仓库，无 package.json、无测试脚本。

## Risks, blockers, open questions

- 无 CI、无自动链接 / 标题 / frontmatter 检查：SKILL.md 的坏改动只能靠下一次加载它的会话暴露。
- LICENSE 版权人取 ch96531（与本机其他公共仓库一致），SKILL.md frontmatter 仍写 author: Octavia；frontmatter 未动。
- 本仓库与已安装副本（<skills-dir>/octavia-handoff）是两份拷贝：改 SKILL.md 或 references/ 后需手动同步；README/LICENSE 不属于 skill 载荷，无需同步。
- 到 github.com 的网络偶发 TLS 握手失败（本回合 push 重试一次成功）；推送后务必用 git rev-parse HEAD origin/main 双打印验证。

## Suggested skills

- octavia-handoff（本仓库正文）—— 任何要改 HANDOFF.md 的会话先加载。
- writing-files-safely —— 编辑本文件时。
- git-commit-splitting —— 若一次改动跨多个关注点。
