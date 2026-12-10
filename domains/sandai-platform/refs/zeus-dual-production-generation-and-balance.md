---
name: zeus-dual-production-generation-and-balance
type: reference
created: 2026-12-10
updated: 2026-12-10
tags: [sandai, zeus, openapi, production, ark, batch, api-testing]
links: [zeus-dual-staging-generation-and-balance, offline-batch-api-test-entrypoints, zeus-openapi-balance-dev-contract-checks]
---

# Zeus 双区生产余额与生成字段验收

**Why** 2026-12-10 验证 [PR #575](https://github.com/world-sim-dev/zeus/pull/575) 和 [PR #576](https://github.com/world-sim-dev/zeus/pull/576)。两区 OpenAPI 就绪镜像相同，美国发布范围未包含 Batch Dispatcher。两区余额查询、每组织前 20 次放行和第 21 次 429、V2 与方舟安全标识回显均通过。美国旧 OpenAPI 文档随发布由可用转为 404，国内旧规范 404、Swagger 入口 503。两区 GET 带 `{}` 均返回 200，复现此前的请求体契约差异。[国内发布](https://github.com/world-sim-dev/zeus/actions/runs/48551599538/job/149170288781) · [美国发布](https://github.com/world-sim-dev/zeus/actions/runs/48554579169/job/149180668885)

**How to apply** 离线验收同时核对 OpenAPI 与 Batch Dispatcher 的就绪镜像。用真 `magi-2` 的受支持分辨率提交一条 JSONL，下载终态结果并按 `task_id` 与 V2 查询对照。2026-12-10 国内清单含两字段，美国清单样本 `879709092739269` 生成成功却没有 `resolution` 和 `seed`，同任务的 V2 查询两字段齐全。美国另一个样本在 Batch 行校验时拒绝 `safetyIdentifier`。余额限流用独立 QA 组织确认完整窗口、首次拒绝和恢复。生产现场回执、样本 ID 及脚本在 API 工作区 `.local/pr575-pr576-prod-20261210/REPORT.md`。[目标版本的清单生成代码](https://github.com/world-sim-dev/zeus/blob/127606f3376f2866a7025c3f70f00e505d6d4656/modules/domain/src/main/java/co/sandai/zeus/domain/platform/batch/BatchResultFlusher.java#L140-L155)
