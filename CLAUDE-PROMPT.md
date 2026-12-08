我在继续拾光（LumeSift）2.4 的 G7-A。请以附件 `LumeSift-G7A-R2.zip` 内的 `TASK-NEXT.md` 和 `GATE0-RULING.md` 为准，直接完成第 5 节段 B 的 REC-DONE 修复，并给 Codex 一份按顺序可执行、可验收的段 C 清单。原验收标准和八行状态矩阵保持不变。

你此前已按原标准第二分支裁决 Gate 0。Codex 的本机 A0 自测、裁决复跑、基线核对均退出 0。V1 已在同一基线复现缺陷，按预期退出 1。评分已恢复而推荐阶段仍为 `grouped`、进度为 0/6 时，界面错误显示「组内推荐已完成 · 0 / 6 组」和 100%。请据此继续实现，并在你可执行的环境独立重验。附带的 `CODEX-HANDOFF.md` 汇总了本机验证数据与项目交付边界。

先解包 `G7A-impl-inputs.zip`，检查其 `SHA256SUMS`。公开基线固定为 `DHT2211236/lumesift` 提交 `c5a6bc1b346ff24587b6e7a2b4c858f44112acba`，树为 `93c11c2ea25b75149a0d2721bf3bcf1f1890f999`。若收到三个 `c5a6bc1.tar.gz.part-*`，先用 `c5a6bc1.parts.sha256` 校验，再按 `aa → ab → ac` 拼接。整包 SHA-256 应为 `9b48b46c30ee143e897e2599d2008f3b37ef41f0a5c2701af395f05a90bdc51d`。按 R1 工具重建，预期补丁基线提交为 `4b54b3f74e982f05ea72105d94848720d3fa165c`。源码可从固定公开提交读取：https://github.com/DHT2211236/lumesift/tree/c5a6bc1b346ff24587b6e7a2b4c858f44112acba 。如果基线树不符或复现证据矛盾，请返回具体证据和所缺材料。

验收重点是推荐未开始、进行中、真正结束、跨阶段恢复和任务切换。完成只在推荐流程自身结束、总数大于零且完成数等于总数时显示。原有 100 张夹具的 27 个连拍组和推荐 60/60 必须通过。只完成 REC-DONE，保留其余 V4、归档、恢复、DMG 及真机验收门禁。请运行环境支持的测试，把 macOS 或其他本机才能执行的检查明确交还 Codex。

请产出实际可下载的 `G7A-REC-DONE.zip`，含相对重建基线的 `0001-*.patch`、`CHANGES.tsv`（路径、前后 SHA-256、前后 blob OID、mode）、`regress/`、原始测试日志及退出码、`SHA256SUMS`、HANDOFF 增量和 Codex 段 C 操作清单。在回复中另列 ZIP 的完整 SHA-256、通过/失败/未运行的结果，以及任何需要补传的准确文件名。若无法交出有效补丁，请给可下载的 `G7A-REC-DONE-BLOCKED.md`，写明失败证据、恢复条件和最小补件。
