---
name: athena-shared-oss-access-denied
type: pitfall
created: 2026-12-09
updated: 2026-12-09
tags: [sandai, inference, athena, oss, production, grafana]
links: [sandai-api-platform, athena-role-drain-terminal-dip]
---

# Athena 共享 OSS 拒绝访问造成推理集群同步降产

**Why**　2026-12-09 北京时间，16:48:52 起，生产 `test-magi-2-latest-prod` 的 Worker 和 Athena 前处理对上海 `athena-artifacts-stagging` 的请求出现 `403 AccessDenied`，OSS 回执指出 bucket ACL。8 个告警集群各取一单，均可在 Worker 日志中核实原视频或缩略图上传被同桶拒绝。分离式 Publisher 的协调器将该问题记录为 `PUBLISH_FAILED`，部分单体 Worker 的终态记录没有结构化失败码。按 I-2b 规则回放 16:42–16:52，8 组成功 3,157 单、系统失败 966 单，占同口径终态的 23.4%；国内项目系统失败 597 单、海外项目 369 单。16:50–16:55 的逐分钟完成数据两区均无成功，16:56 再次看到两区成功，16:57 分钟桶合计成功 233 单、系统失败 1 单。同期开放平台创建请求 5xx 由独立的入口规则统计，不要将其与已受理 Job 的失败数相加。

**How to apply**　从 [I-2b 规则](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/alerting/grafana/inf-v2-cluster-success-10m/view) 取评估时间和实际排除码。按原时间窗复算生产模型终态；对无结构化失败码的任务，用 [Worker SLS](https://sls.console.aliyun.com/lognext/project/k8s-log-c9838d6fa878b43c59a6d37586f0c0747/logsearch/athena?slsRegion=cn-shanghai) 按 Job ID 对齐 `output_original.mp4`、`thumbnail.jpg`、OSS `HostId` 和请求 ID，分离式部署再核对协调器终态回执。样例 [大同 11740230](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-job-detail?var-job_id=11740230) 的原视频上传请求 ID 为 `6B1915FF00A1C2313442B0D2`，另见 [海光 11742170](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-job-detail?var-job_id=11742170)。同桶控制面日志位于 `inference-prod` Logstore。区分权限拒绝与实际触发权限变化，使用 Bucket 所属账号的 [上海 ActionTrail 事件查询](https://actiontrail.console.aliyun.com/cn-shanghai/events) 核对 OSS 管控操作，本次登录身份读取上海事件列表时收到权限不足，实际变更项、操作人和恢复动作未确认。恢复用两区逐分钟真实成功产出与告警状态回读。
