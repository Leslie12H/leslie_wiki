---
name: sandai-magi2-task-lookup-browser-path-and-asset-id
type: pitfall
created: 2026-12-10
updated: 2026-12-10
tags: [sandai, feishu, zeus, athena, task-lookup, assets]
links: [sandai-api-platform-development-entrypoints, sandai-platform-content-review-unavailable, sandai-inference-concurrency-dashboard-entrypoints]
---

# Magi-2 查单先核对后台浏览器路径与编号类型

**Why** 2026-12-10，Magi-2 飞书助手收到两个数字编号。话题执行记录显示普通查单反复返回 Athena 或 Zeus 回执不可用，文本审核查询返回关联未完成。读取实际后台进程的 PATH，再用同一查单函数复现，两次均报 `spawn ego-browser ENOENT`。该进程的 PATH 缺少已安装浏览器的命令目录，查询在启动浏览器前即终止。在单独进程补齐 PATH 后，原查单函数正常返回 Athena 无匹配。区域 Zeus SLS 按完整编号查到两条 `POST /v1/assets` 成功记录，字段为 `assetId`，HTTP 200。素材上传和生成受理分别产生标识。

**How to apply** 对比后台进程的实际 PATH 和浏览器命令的可执行位置，保持相同查单入口做对照回放。复核时保留启动失败、下游失败和成功空结果的区别，并用已知生成号验收 Athena/Zeus。按完整编号在区域 Zeus SLS 核对 `route`、`assetId`、`taskId`、`requestId` 和状态，再决定查素材、生成任务或未受理请求。拿到生成号后用 `jobs.request_id` 定位 Athena Job，按审核项关联 Green。仅有素材号时，须用任务内容中同一素材 ID 或原请求回执完成归属，时间接近只能筛选候选。机器人当前实现从本机 `feishu-codex-agent/src/task-ledger.mjs` 和 `src/task-lookup-mcp.mjs` 回看，单独回放与后台实际恢复分别验收。[开放平台日志面板](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/openapi-logs-v2-draft)
