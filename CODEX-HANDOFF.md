# 拾光 2.4 · G7-A 给 Claude 的本机交接

本文件汇总项目 `AGENTS.md` 的交付规则和 `HANDOFF.md` 的最新有效状态。详细任务、八行状态矩阵与段 B/C 由 `LumeSift-G7A-R2.zip` 的 `TASK-NEXT.md` 定义。

- Claude 主导实现、容器内测试和补丁交付。Codex 核验基线、独立验收、运行 macOS 真机验证并按项目规则交付。此轮只做 REC-DONE，不放宽原始规格或将已有失败标为已解决。
- 源码以公开提交 `c5a6bc1b346ff24587b6e7a2b4c858f44112acba` 为准，GitHub REST tree 为 `93c11c2ea25b75149a0d2721bf3bcf1f1890f999`。R1 重建提交 `4b54b3f74e982f05ea72105d94848720d3fa165c` 的树相同，A0 查看重建仓库时工作树状态行数为 0。
- A0 裁决 `pass=true`，`problems=[]`，33 项本机复核。G6 比较 `same=1585,differ=0,missing=3,extra=33`，经 R2 已解释 3 对路径编码差异、20 个运行时缓存项与 10 个 ExifTool 夹具。A0 自测、裁决复跑、基线核对均退出 0，V1 基线探针按预期退出 1。
- V1 实际观测 `pick={text:"组内推荐已完成 · 0 / 6 组",state:"done",width:"100%"}`，失败断言 `Recommendation cannot be complete before any group is picked`。两份原探针和本机 A0 证据在 `G7A-impl-inputs.zip` 中。
- 本阶段仍执行 R2 第 3 节与第 6 节要求。最终交付须另行满足累计包可复核、Python/Node 全量和专项、原始 V4 指纹 `c5b637f0d5fcb881` 及 Chromium/WebKit 全界面、最终构建真实 macOS 鼠标键盘和故障场景、正式 App/DMG 核验及指定回退版保留。版本 2.3.1 build 2328 是指定回退版。
- 未观察到段 B 的累计补丁。正式应用、回退版本与公开源码仓库保持当前状态。此轮无需操作真实照片、生产任务数据、模型缓存或正式安装。

## 一次提交的附件

1. `LumeSift-G7A-R2.zip`
2. `G7A-impl-inputs.zip`
3. 本文件 `CODEX-HANDOFF.md`
4. 如果 Claude 无法拉取公开源码，再附同一发布页的三个 `.part-*` 分片和 `c5a6bc1.parts.sha256`。

把 `CLAUDE-PROMPT.md` 正文粘贴到 Claude。将其实际交付的 ZIP 和回复中给出的 SHA-256 一起交回 Codex。
