---
name: openapi-batch-dispatcher-telemetry-coverage
type: pitfall
created: 2026-12-07
updated: 2026-12-07
tags: [sandai-platform, openapi, batch, prometheus, sls]
links: [offline-batch-api-test-entrypoints, openapi-idle-queue-hourly-completions]
---

# 双区 Batch Dispatcher 就绪与采集覆盖

**Why**　2026-12-07 双区 e350052 发布后，Kubernetes 两区 Batch Dispatcher 可用副本均为 2/2。同期 Grafana 的上海 up 与 openapi_batch_* 查不到 Batch Dispatcher，美西可见两个目标。上海两个 Batch Pod 的 kube_pod_labels 返回服务名，但缺少同集群在线 Dispatcher 和 OpenAPI 具备的 observability.sandai.co/enabled 与 observability-job。现行 O-6 的分母是实际已发现的 up 目标，未发现的角色可以和在线比例 100% 同时出现。同版上海 SLS stdout 采集声明的 Pod 正则列出在线角色与 Zeus Admin。 [双区发布](https://github.com/world-sim-dev/zeus/actions/runs/47671787523) · [PodMonitor](https://github.com/world-sim-dev/zeus/blob/e3500527e643242a98b7a05c126102ce06ad6dec/deployment/observability/prometheus/podmonitor.yaml) · [上海 SLS 配置](https://github.com/world-sim-dev/zeus/blob/e3500527e643242a98b7a05c126102ce06ad6dec/deployment/observability/prod-cn/aliyunlogconfig.yaml) · [O-6](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/alerting/grafana/openapi-o6-cn/view)

**How to apply**　在两个生产 Prometheus 分别按 service 对账 up、可用与期望副本、Pod 标签、openapi_batch_* 和运行镜像。上海采集空白期间，先用 OpenAPI 的 HTTP 状态及带请求 ID 的日志核对受理，再按 Athena 生产项目查闲时队列的创建、前处理、派发标记、开跑与终态。复测采集时按每个运行角色匹配应有 Pod，另查上海的 stdout Logstore。当前规则、目标列表和各队列数量以生产回读为准。 [开放平台技术链路](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/openapi-stages-v2-draft) · [闲时完成量](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/openapi-business-v2-draft?viewPanel=345)
