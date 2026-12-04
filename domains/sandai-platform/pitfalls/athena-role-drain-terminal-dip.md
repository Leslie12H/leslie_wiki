---
name: athena-role-drain-terminal-dip
type: pitfall
created: 2026-12-04
updated: 2026-12-04
tags: [sandai, inference, worker, grafana, athena]
links: [sandai-inference-concurrency-dashboard-entrypoints]
---

# 执行组退出与双区成功率下降

**Why**　2026-12-04 北京时间，[11:50–11:55 终态面板](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inf-business-preview-v1/53eeac2?viewPanel=7&from=1796355600000&to=1796357100000) 的开放平台国内、海外是 Athena 项目归属。双区失败 299 单，其中同一 machine_id 的 210 单写 ROLE_DRAINED、19 单写 ROLE_SHUTDOWN，生产 Worker 注册指向海光 hygon-bw1000。同组协调器对两区 Job 有失败上报，62 单另有明确策略拒绝。群内有计划 12:00 滚动升级的[预告](https://applink.feishu.cn/client/thread/open?open_chat_id=oc_0d19c3545bfd03bea5bd4d9bba23a1dc&open_thread_id=omt_1877b09fc6cf9b46)，实际触发操作需控制面审计印证。

**How to apply**　用已发布的 Grafana SQL 固定终态桶与分母，将已完成任务的项目、错误和 machine_id 对账，用 Worker 注册映射逻辑组。按 Job ID 在 [Worker SLS](https://sls.console.aliyun.com/lognext/project/k8s-log-c9838d6fa878b43c59a6d37586f0c0747/logsearch/athena?slsRegion=cn-shanghai) 查退出信号、排空和协调器回报。国内样例 [9398595](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-job-detail?var-job_id=9398595)，海外样例 [9397204](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-job-detail?var-job_id=9397204)。以相邻桶和 Zeus 首次公开结果分别核对技术故障增量与客户影响，审核拒绝独立归类。
