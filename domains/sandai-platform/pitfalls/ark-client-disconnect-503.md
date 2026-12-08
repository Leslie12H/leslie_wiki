---
name: sandai-ark-client-disconnect-503
type: pitfall
created: 2026-12-08
updated: 2026-12-08
tags: [sandai-platform, openapi, ark, 503, 499, sls]
links: [sandai-ark-reference-image-url-503, sandai-api-platform-development-entrypoints]
---

# 方舟创建在素材准备时断开，Zeus 记 503 而 ALB 记 499

**Why:** 2026-12-08 北京时间 16:46:20，[开放平台 CN 创建请求 5xx 告警](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/alerting/grafana/openapi-o2-cn/view) 的五分钟值为 16.73%。在卡片时间前五分钟，Zeus 按请求 ID 去重有 244 个 503，均属 LibTV 的 `magi-2` 方舟兼容创建请求，发生在 `INPUT_PREPARATION`，未记录任务 ID，耗时 P50 为 60.031 秒。同一波故障中，国内 ALB 同路径有 294 条 499，P50 为 60 秒，且没有上游响应状态。用当时故障 Pod 镜像 SHA 回读源码，样本栈 `GenerationMedia.runBatch:242` 对应 `ClientConnection.closed()`，Zeus 检测到调用连接已断开，取消仍在执行的素材准备并在应用指标记录 503。跨层取数未获得逐请求对应，应用 503 不能当成客户端收到的 HTTP 503。哪一层设置了 60 秒以及素材准备为何未在该时限内完成，当前证据无法确定。 [生产版本源码](https://github.com/world-sim-dev/zeus/blob/35323ab2ccdca9fd79d75ea4b1d60aa9cb8069dc/modules/domain/src/main/java/co/sandai/zeus/domain/platform/generation/GenerationMedia.java#L239-L258)

**How to apply:** 在 [技术链路创建响应面板](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/openapi-stages-v2-draft?viewPanel=3&from=1796718900000&to=1796720100000) 固定告警窗口，按 URI、状态及 Pod 拆分 Micrometer 计数。在 [上海 Zeus SLS](https://sls.console.aliyun.com/lognext/project/k8s-log-c9838d6fa878b43c59a6d37586f0c0747/logsearch/co_sandai_zeus_prod?slsRegion=cn-shanghai) 用 `httpStatus=503`、`stage=INPUT_PREPARATION` 和请求 ID 去重并核对 `elapsedMs`、任务 ID、栈行。用故障 Pod 的 `kube_pod_container_info.image_spec` 找对应版本，区分连接关闭、素材准备预算耗尽和素材依赖报错。在 [上海 ALB SLS](https://sls.console.aliyun.com/lognext/project/k8s-log-c9838d6fa878b43c59a6d37586f0c0747/logsearch/alb_athena?slsRegion=cn-shanghai) 对齐 `api.sandai.cn` 同一路径的 `status`、`upstream_status`、`request_time`。有 499 且没有上游响应时回查调用端和中间代理的超时。样本 Trace ID 为 `d8ac766c8bc0c3cca3c02612e0ffb098`。技术回查和脱敏结果在 API 工作区 `.local/cn-create-5xx-20261208/`。
