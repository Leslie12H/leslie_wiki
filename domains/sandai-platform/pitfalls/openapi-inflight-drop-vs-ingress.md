---
name: sandai-openapi-inflight-drop-vs-ingress
type: pitfall
created: 2026-11-29
updated: 2026-11-29
tags: [sandai, openapi, zeus, athena, ingress, observability]
links: [sandai-inference-concurrency-dashboard-entrypoints]
---

# 开放平台在途下降与入口请求下降

**Why**

2026-11-29 国内和海外共用的 Athena 在途曲线出现两段下降。先用 Zeus 派发和公开终态确认下游消化积压，再用逐分钟请求状态和组织归属确认后续国内创建流量下降。入口请求、受理事件和在途快照跟踪不同阶段，单看全局存量或业务 HTTP 总量容易把两段变化合并归因。公开任务查询随在途下降也可能减少。

**How to apply**

1. 固定北京时间窗口，在 [06 并发资源管理](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-concurrency) 回读两地实际 PromQL、Zeus 待派发和快照新鲜度。全局曲线按入口拆开看；对明显拐点选等长窗口。
2. 从 [开放平台服务大盘](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/openapi-services-v1) 按生产入口、HTTP POST、实际创建 URI 和所有响应状态取量。区分 Ark 与原生 v2。按 [Zeus 上海生产 SLS](https://sls.console.aliyun.com/lognext/project/k8s-log-c9838d6fa878b43c59a6d37586f0c0747/logsearch/co_sandai_zeus_prod?slsRegion=cn-shanghai) 的 `RequestOutcome` 按分钟和创建时组织复核，各状态用请求条数，成功受理用去重 task ID。核对主要组织变化与其他组织、地区的同窗对照。
3. 把 `task_submitted`、`task_finished`、[02 推理队列](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-tasks) 和 Worker 开跑／完成对齐。完成陡升、受理稳定、等待队列回落时，可验证积压正在被消化。只用 Ready 心跳无法判定实际吞吐或内部恢复原因。
4. 用公网 ALB 的 host、POST、路由和状态补齐应用之前的观测。先确认日志库同窗有全量样本。Grafana 专用源可能报凭据停用，通用上海 SLS 指向同名库可能可查询但返回空。先跑无过滤短窗计数判覆盖；空结果不能证明公网入口零流量。客户为什么少发、是否改路或在更上游被拦，需取得网关或客户侧证据。
