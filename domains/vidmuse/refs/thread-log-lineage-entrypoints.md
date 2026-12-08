---
name: vidmuse-thread-log-lineage-entrypoints
type: reference
created: 2026-12-08
updated: 2026-12-08
tags: [vidmuse, thread, runner, logs, trace, aion]
links: [vidmuse-aion, vidmuse-access-log-entrypoints, runner-log-scope-and-error-count, free-canvas-draw-video-chain, magi2-generation-lineage-entrypoints, monitoring-trace-context-correlation]
---

# 从 VidMuse Thread ID 串起日志

**Why:** Thread 包含多轮用户操作，每轮可能有多个任务、供应商尝试和 Trace。聊天、自由画布直抽及模型受理后的回写由不同服务负责。用业务 ID 逐跳核对，可以区分发起、执行、派发和展示状态。

**How to apply:** 从同环境的 VidMuse 产品记录查 `agent_thread.id → aion_thread_id`。以 AION Thread 回查消息、Runner 日志和任务，按待查操作的北京时间取证。核对实际目标环境、任务 ID 和 Trace，再串到模型提交及结果回写。用时间定位候选，用持久化 ID 或同次请求回执确认关联。

## 查询入口

1. **产品与会话。** 有网页链接就用域名确认 VidMuse 环境；用同环境的 VidMuse Zeus 项目记录或授权数据源确认 ID 映射。请求尚未进入 AION 时，以网站入口/ALB 和产品 Zeus 的 host、请求路径、Trace 或请求 ID 回查。见[访问日志入口](access-log-entrypoints.md)和[产品 relay](https://github.com/world-sim-dev/vidmuse-zeus/blob/e8df7a6dd8f2fff0160412a6bc34c3458180352a/modules/domain/src/main/java/co/sandai/zeus/domain/agent/service/AgentService.java#L2919)。
2. **会话执行。** 在对应 Admin 的 `/playground/thread/{aion_thread_id}` 看 Chat 和 Workflow & Logs。需要当前 Runner 文件时请求 `GET /admin/public/api/v1/threads/{aion_thread_id}/logs?full=true`，核对 `X-Log-Mode: full`、首尾时间和轮转范围。有 Manager 网关读权限时，可用 `GET /manager/api/v2/execution-logs?thread_id={id}&limit=200&offset=0` 按 total 分页，针对已知 `task_id` 或 `trace_id` 再精查结构化记录。日志库保留及采集按现场核验。见[Runner 日志范围](../pitfalls/runner-log-scope-and-error-count.md)、[Admin 日志接口](https://github.com/world-sim-dev/vidmuse-admin/blob/24662a3f66adb363edbd40173ca2afad9b33c286/apps/admin/controller/public/thread_logs.py)和[Manager 执行日志接口](https://github.com/world-sim-dev/aion/blob/3853f949e87591100614bd5ad07403628edea59d/apps/manager/controller/manager/execution_log.py)。
3. **工具与画布。** 从精确的 tool call ID 或 RTC task ID 查 Manager、VidMCP、VidFlow。RTC 可用 Admin 的 `GET /admin/public/api/v1/threads/{id}/tasks/rtc`。自由画布用 `documents/free_canvas` 的节点及保存的任务 ID 对齐，直接抽卡从 RTC、outbox 和 VidFlow 查询。按短窗从业务 ID 找实际提交 Trace 和回写 Trace；回写 Trace 可以和提交不同。SLS 如有索引可用 `traceId:"<TRACE_ID>"`，也可按原始字段配置搜索；结果需核对完整字段和来源。见[自由画布 draw-video 链路](free-canvas-draw-video-chain.md)和[复合 Trace 字段](../admin/pitfalls/monitoring-trace-context-correlation.md)。
4. **模型与下游。** 优先按任务 `data.model_request_id` 读取 `model_api_requests.id`，也可按精确 `remote_tool_task_id` 或 Admin `by-tool-call` 回查，保留扇出和重试。按实际出站 host 确定提供方与区域，再用上游任务 ID 查受理、执行和终态。走 `sandai_open` 时，以验证过的 generation ID 查 OpenAPI Zeus 的持久化 `infer_job_id` 或 `task_submitted taskId=... jobId=...`，再按 Job ID 查 Athena API、Worker 与平台终态。超时或无 ID 时先用实际提交 Trace 查 `RequestOutcome` 和创建回执。见[Magi-2 任务关联](magi2-generation-lineage-entrypoints.md)和[AION 模型请求](https://github.com/world-sim-dev/aion/blob/3853f949e87591100614bd5ad07403628edea59d/apps/manager/database/model/model_api_request.py)。
5. **回到产品结果。** 核对供应商结果经 Manager 落盘或轮询、VidFlow/Manager 任务终态、Chat 消息或画布文档版本，以及当前素材能否访问。需要归因时记录最后确认成功的阶段、第一个可证失败的阶段、各次尝试及可见结果。按同一任务的原始字段关联，记录日志时间范围、轮转、分页或权限造成的证据缺口。

2026-12-08 核对本地仓库保存的上游源码指针与已有 Wiki 记录。目标部署和当前 Logstore 索引以查询现场为准。

## 2026-12-08 国内 Beta 建单返回 503

**Why:** 同一 Trace 下，上游 HTTP 状态和 AION 适配器错误可能不同。2026-12-08 14:08:59.440（北京时间），Beta Manager 对 `api-staging-cn.sandaii.cn` 的 `POST /v2/generations` 收到 `503 Service Temporarily Unavailable`，随后路由器记录 `502 / provider_submission_unknown`。模型记录的 `upstream_task_id` 为空，积分预扣撤销成功。在香港预发布的应用日志中用同一 Trace、AION 请求号与故障短窗回查，未找到可关联的 generation ID。受理结果仍待证实。 [关联模型请求](https://beta-admin.vidmuse.cn/playground/thread/c65d902d-d8bc-4703-a911-728838d1cc52?tab=model-requests&activity_task=e4f511c7-8945-4aba-8314-f4a3c22ba936)

**How to apply:** 从 Manager 按 AION 请求 ID 找提交 Trace，再在同一 Trace 下核对 `httpx` 的实际目标域名、路径和原始 HTTP 状态。样本 Trace 为 `fefbf48340e508edbb3187c7a21ec30c`。到该域名对应的 OpenAPI 应用查创建回执、`RequestOutcome` 和持久化记录。仅用受理回执或明确关联的记录确认 generation ID。入口归因要查访问日志的转发状态和后端地址。集群 ALB Controller 日志记录控制面事件，逐请求回查需要确认访问日志的实际投递位置。 [上海 Beta Manager 日志](https://sls.console.aliyun.com/lognext/project/k8s-log-c9838d6fa878b43c59a6d37586f0c0747/logsearch/vidmuse-cn-staging-manager?slsRegion=cn-shanghai) · [香港预发布 Zeus 应用日志](https://sls.console.aliyun.com/lognext/project/k8s-log-c4d615674e9994747af45004405e35503/logsearch/co_sandai_zeus_dev?slsRegion=cn-hongkong)
