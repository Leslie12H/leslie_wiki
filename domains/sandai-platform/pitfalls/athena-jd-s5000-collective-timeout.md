---
name: athena-jd-s5000-collective-timeout
type: pitfall
created: 2026-12-05
updated: 2026-12-05
tags: [sandai, inference, athena, jd-s5000, grafana]
links: [athena-role-drain-terminal-dip, sandai-inference-concurrency-dashboard-entrypoints]
---

# 京东中卫推理通信超时与执行副本失联

**Why**　北京时间 2026-12-05，京东中卫 `jd-s5000` 的 `cp16-prod-zw` 执行组发生分布式模型计算异常。16:04:32 和 16:04:40，至少两个 Job 在模型去噪时由 PyTorch `all_to_all_single` 抛出 `DistNetworkError: Connection timed out`。另有多单出现 MUSA kernel launch timeout。协调器随后把仍持有任务、心跳已过期的副本标为 `ROLE_LOST`。16:19:24–16:19:43，6 个 Worker 分别因约 900 秒没有进展触发 watchdog 重启，产生 1 单 `REQUEST_STUCK` 和 5 单 `ROLE_DRAINED`。节点、RoCE 链路或 rank 先失效的控制面证据仍待核实。上海 ACK 审计数据源本次返回 401，京东 Alchemy 节点事件未读到。[Worker SLS](https://sls.console.aliyun.com/lognext/project/k8s-log-c9838d6fa878b43c59a6d37586f0c0747/logsearch/athena?slsRegion=cn-shanghai) · [通信超时样例 9940329](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-job-detail?var-job_id=9940329) · [watchdog 样例 9940632](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-job-detail?var-job_id=9940632)

**How to apply**　从 [Grafana 规则和状态历史](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/alerting/grafana/inf-v2-cluster-success-10m/view) 取评估分钟并固定 SQL 截止时刻，用半开 10 分钟窗回查 Athena Job。规则用成功 Job 的 `machine_id` 为缺少 `inference_group` 的失败补归组，再排除内容审核与无效参考素材。分母不达 30 或系统失败不达 5 时规则返回 100，实际成功率要用原始分子和分母核对。用同一 Job 对照 Worker 堆栈、协调器心跳失联 / 排空时间和 Zeus `task_finished`，用告警状态历史核对恢复，用 Ready 采样核对容量。底层归因再查京东 Alchemy 的对应节点事件、容器退出原因以及 MCCL、RoCE、MUSA 运行记录。

## 2026-12-05 事件核对

- 16:19 评估窗口 16:09–16:19，成功 237，系统失败 13，成功率 94.8%。10 单为 `ROLE_LOST`，分别在 16:10:26 和 16:16:55 成批写终态。另 3 单在 Worker 记录 MUSA 执行超时后写成 `STAGE_FAILED`。13 单在 Zeus 均有 `EXECUTION` 失败终态，国内 8 单、海外 5 单。同期 `jd-s5000-jke` 同规则口径 107 单成功、0 单系统失败。[16:19 通知](https://applink.feishu.cn/client/chat/open?openChatId=oc_8baec17ece7a9ebceffa89517b3a5b25&position=57409) · [执行超时样例 9939532](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-job-detail?var-job_id=9939532)
- 16:20 回放窗口降到 237/256（92.6%），包含 watchdog 和排空新增的 6 单。16:22 规则恢复，16:26 以 261/275（94.9%）再次触发，其中 7 单为首轮仍在滑窗内的 `ROLE_LOST`，另含 6 单 watchdog 相关失败和 1 单 Qwen 特征出现非有限值。16:27 规则恢复。16:31 为 Normal，实际 282/283（99.6%），规则显示 100.0%。[16:26 通知](https://applink.feishu.cn/client/chat/open?openChatId=oc_8baec17ece7a9ebceffa89517b3a5b25&position=57411)
- 生产 Ready 采样从 16:00 的 312 降至 16:15 的 250，16:30 为 254。告警恢复后容量还低于事发前这一采样点。[执行组监控](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inf-stages-v2-draft/_?from=1796457300000&to=1796459580000&var-worker_group=jd-s5000)
