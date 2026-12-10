---
name: athena-unmatched-404-inference-alert
type: pitfall
created: 2026-12-10
updated: 2026-12-10
tags: [sandai-platform, athena, inference, alerting, sls]
links: [athena-admin-401-inference-alert, sandai-inference-concurrency-dashboard-entrypoints]
---

# Athena 未匹配路由的 404 触发推理 API 告警

**Why**　2026-12-10 北京时间 11:38:14，[上海推理 P2 原始告警](https://applink.feishu.cn/client/chat/open?openChatId=oc_8baec17ece7a9ebceffa89517b3a5b25&position=57775) 显示滚动一分钟约 121 次 HTTP 4xx。按原表达式回放，尖峰由 `handler=none` 的 404 构成，以 POST 为主。上海应用日志和 ALB 均记录到 WordPress 风格路径与 `index.php` 的 404，入口 Host 为 `athena-prod.sandai.cn`。同期 Athena 建单持续返回 2xx，国内开放平台公开成功交付量也保持稳定。全 API 4xx 告警同时覆盖未匹配路由、鉴权拒绝等不同类型的请求，需要按路由判断影响。

**How to apply**　从卡片打开 PromQL 原式，去掉阈值条件查看回落曲线，并保留原选择器按 `handler,method,status` 拆分。用 [上海 inference-prod SLS](https://sls.console.aliyun.com/lognext/project/k8s-log-c9838d6fa878b43c59a6d37586f0c0747/logsearch/inference-prod?slsRegion=cn-shanghai) 的 `http_response_started` 按整分钟、路径和状态复核，请求样本 Trace ID 为 `0575b021387b02379f62024c5fbc7cbd`。应用日志的 `remote_addr` 是直连对端，回查原始客户端应看 [上海 ALB SLS](https://sls.console.aliyun.com/lognext/project/k8s-log-c9838d6fa878b43c59a6d37586f0c0747/logsearch/alb_athena?slsRegion=cn-shanghai) 或更外层入口。同步核对 `POST /public/api/v1/jobs/` 的 2xx、非 2xx、全服务 5xx 和下游交付。通知时间与产生卡片数值的指标采样时刻可能错开，滚动分钟估算与应用日志整分钟计数分别引用。
