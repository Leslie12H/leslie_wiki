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

## I-4 把闲时待放行计入卡住任务

**Why**　2026-12-07 00:46，北京时间，I-4 首次告警后用同 SQL 按队列复算。5,010 个命中里 5,000 个来自一批闲时 Job，4,996 个仍在前处理前等待放行。4 个已完成前处理，其中 2 个有推理派发标记。当时规则按状态阶段和更新时间超时判断，没有使用队列或闸门放行状态。 [I-4](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/alerting/grafana/inf-v2-stuck-jobs/view)

**How to apply**　以实时规则为准，在相同时间末端给查询补队列分类并保留既有过滤及阶段龄。对 idle 再按前处理已放行、前处理就绪、已标记推理派发和已开跑复算。结合策略版本的在途限制、空槽、Broker 心跳与真实开跑时间核对。排队龄和实际阶段停滞要分别查证，不能用 I-4 总数上报在线受影响量。 [控制面缓冲代码](https://github.com/world-sim-dev/athena-admin/blob/e6454730b1faec1bf642f4a4511a4ee3e3f590bf/ApiService/services/idle.py#L143-L164) · [闲时队列取数](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/openapi-business-v2-draft?viewPanel=345)

2026-12-07 00:56:58，北京时间，按用户要求在 I-4 的 SQL 增加 j.queue IS DISTINCT FROM 'idle'。同时间点生产回放由 5,011 条降至 11 条，空队列标签保留。00:57 下一次线上评估为 Normal，健康状态 OK。仍需沿闲时专属状态、缓冲和开跑记录衡量实际停滞。 [规则](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/alerting/grafana/inf-v2-stuck-jobs/view)
