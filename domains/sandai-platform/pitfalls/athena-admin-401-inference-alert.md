---
name: athena-admin-401-inference-alert
type: pitfall
created: 2026-11-30
updated: 2026-11-30
tags: [sandai, athena, inference, alerting, auth]
links: [sandai-inference-concurrency-dashboard-entrypoints, sandai-api-platform-development-entrypoints]
---

# Athena 管理接口 401 触发推理 API 4xx 告警

**Why:** 2026-11-30 的[上海推理 P2 原始告警](https://applink.feishu.cn/client/chat/open?openChatId=oc_8baec17ece7a9ebceffa89517b3a5b25&position=57253)按同一 API 服务的全部 4xx 计数。按 HTTP 路由拆分后，告警窗口的增量集中在项目列表管理接口的 401。SLS 整分与 Prometheus 滚动一分钟的边界和估算方式不同。应用访问日志里的两个对端地址也承载正常的建单、Worker 回报和审核回调，单靠对端地址无法定位最终调用者。

**How to apply:** 从告警卡打开原始表达式，保留服务和时间条件，按 handler、method、status、pod 分组复算，再在[上海 inference-prod SLS](https://sls.console.aliyun.com/lognext/project/k8s-log-c9838d6fa878b43c59a6d37586f0c0747/logsearch/inference-prod?slsRegion=cn-shanghai)按 http_response_started 的 path、status、remote_addr、User-Agent 和 Key 指纹的存在及去重数量复核，只取聚合及 Trace ID。项目列表使用[管理员认证入口](https://github.com/world-sim-dev/athena-admin/blob/1f110631751e7233a948e48cf960525afc38c7a7/ApiService/controllers/utils.py#L33-L44)，按缺少与不匹配区分。指纹大量变化时，继续沿同一 Trace 或时间、路径和请求头去上游入口查真实源，结合已登记的安全测试窗口确认性质。业务影响另看建单和回报接口的 2xx、4xx、5xx，恢复沿同一滚动窗口和原告警卡回查。该例可用 Trace ID `fb6cdc33785446b41c5a5a1444be6b52` 回查。
