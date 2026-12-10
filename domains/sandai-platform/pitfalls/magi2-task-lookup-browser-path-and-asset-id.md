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

## 2026-12-10 修复与飞书验收

从原工作区的 `scripts/local_service.py` 回看后台 PATH 组装。以不含用户命令目录的原启动 PATH 重启，验证新进程实际能找到 `ego-browser`，并确认飞书事件流就绪。生产查单无法关联 Athena Job 时，复用区域 Zeus 查询，以原始 SLS `content` 中同条 Digest 的完整 `assetId`、上传路由及成功状态确认素材。仅按解析后的消息字段查路由曾返回空结果。保留生成事件的优先级，素材回执只说明上传状态，浏览器命令缺失时直接报告启动错误。

飞书验收在原工作项发送两笔已知素材号和一笔独立的真实生成号。确认机器人实际调用三次生产查单，回帖给出两个 HTTP 200 上传回执，以及真实生成任务的 Athena Job、Zeus 终态和提示词审核错误码。直接工具回放用于验收取数，飞书消息回读取证接单到交付。[飞书验收回帖](https://applink.feishu.cn/client/thread/open?open_chat_id=oc_e72652f2ea66de761414938b8b7f66ba&open_thread_id=omt_187fc0cbcf4f1b9a&openchatid=oc_e72652f2ea66de761414938b8b7f66ba&openthreadid=omt_187fc0cbcf4f1b9a&thread_position=5)
