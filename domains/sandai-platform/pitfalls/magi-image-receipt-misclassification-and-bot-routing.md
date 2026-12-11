---
name: sandai-magi-image-receipt-misclassification-and-bot-routing
type: pitfall
created: 2026-12-11
updated: 2026-12-11
tags: [sandai-platform, magi-2, athena, aliyun-green, feishu-bot]
links: [sandai-api-platform-moderation-failure-census-entrypoints, sandai-magi-feishu-bot-table-write]
---

# Magi-2 图片审核回执与机器人按审核项路由

**Why:** 2026-12-11 北京时间 14:51–14:57 的三个国内生产 Task 在 Athena `input_moderation` 拒绝，唯一拒绝项为 `inputs[3]`。每条的两个文本审核项均通过，未进入推理。三个 Green `baselineCheck_pro` 图片原回执分别关联不同 DataId，均给出中风险 `political_politicalFigure_metaphor_tii_2008` 和置信分 89.35。三个预览原文件 SHA-256 相同，画面为写有「韓愈妄議朝政，貶為陽山縣令」的道具诏书，属于疑似误判。原回执没有 OCR 命中词和位置，无法归因具体字词。原飞书机器人只有文本回执工具，文本查无记录无法回答这类图片问题。

**How to apply:**

1. 先按 Task ID 与 Athena Job 精确关联，查 `job_moderation` 的失败项类型、决定时间、`review_id` 和其他项终态。同步图片沿 DataId 到 [Green 图片结果（上海）](https://yundun.console.aliyun.com/?p=cts#/pictureReview/resultQuery/cn-shanghai)，可用 [GetScanResult](https://help.aliyun.com/zh/document_detail/3065341.html) 按对应时窗查。区分供应商的业务风险判定和 Athena 任务终态。
2. 逐条核对 DataId、检测 RequestId、标签、描述和置信度。不同存储引用判断是否同图，要对下载到的同源预览原文件计算哈希。有图无 OCR 字段时可以做画面复核，标记具体触发词和区域未知。结果表、原始 JSON 和预览使用有权限的只读会话，避免导出素材签名 URL。
3. 本机飞书服务入口是 `feishu-codex-agent/src/task-lookup-mcp.mjs`，`task-ledger.mjs` 根据 Athena 审核项分发 `read_moderation_receipt` 到图片或文本原回执。专用图片查证在 `src/green-image-receipt.mjs`，只输出核对需要的字段。按任务 ID 回放验证工具注册、实际命中和未登录错误；飞书长连接就绪与话题真实送达分别校验。

| Task ID | Athena Job | Green DataId |
| --- | --- | --- |
| 879967441554437 | 12699014 | `7882ed6cb8eb9d195245ad4d` |
| 879966867614853 | 12698193 | `efd03bd5d50d25962982b197` |
| 879966253136901 | 12697198 | `99e3eb20dbed74bff0752db0` |

[生产 Job 样例](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-job-detail?var-job_id=12699014&from=1796971850000&to=1796972310000) · [排查记录](codex://threads/01a25e0d-ef32-78c2-b5f3-bd8248c74254)。
