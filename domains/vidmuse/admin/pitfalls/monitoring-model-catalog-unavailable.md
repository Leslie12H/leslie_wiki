---
name: monitoring-model-catalog-unavailable
type: pitfall
created: 2026-12-01
updated: 2026-12-01
tags: [vidmuse, monitoring, maxwell, model-catalog, runtime]
links: [monitoring-report-context-and-empty-projection, monitoring-thread-scan-pagination-exhaustion]
---

# Monitoring Agent 在模型目录不可用时耗尽重试

**Why:** 飞书调查失败卡会把某些 Maxwell 运行故障显示为 `runtime_error`。模型目录不可用时，首个推理节点可能一直无法解析主模型，即使 Admin 已正常投递且 Worker 已接管。这个阶段的失败不会产生取证工具调用或可验收报告。VidMuse 美西生产 Admin 的调查在本例中由 Maxwell 的 dev Worker 执行，按告警对象找 Worker 日志容易查错环境。

**How to apply:** 从飞书话题按事故 ID 对齐认领和失败消息，通过卡片的分析任务打开 Studio Trace，记录同一 Run 的失败节点和原始错误码。从生产 Admin SLS 核对事故与 Outbox/Run，再按 Admin 实际请求的 Maxwell 环境在 Worker SLS 按 Run ID 查 `model.primary.attempt_failed` 和 `model.primary.recovery.terminal`。先确认失败是否发生在 Provider 路由前，再用同副本、同窗的模型目录请求回执追查上游。当前目录可用性和历史 Run 恢复要分别验收。

## 2026-12-01 证据入口

- [飞书原话题](https://applink.feishu.cn/client/thread/open?open_chat_id=oc_a31e9e45e2594645c21954573619231f&open_thread_id=omt_18684856960f1ba4&thread_position=2)，事故 `sls-incident-d38caa93b48110d27ab0df4c4ebf70025a1aefe5`，Outbox 4335。[生产 Admin SLS](https://sls.console.aliyun.com/lognext/project/k8s-log-c7c0ede6c71484f8da34a829954c50cd9/logsearch/vidmuse-admin?slsRegion=us-west-1)。
- [原始 Run Trace](https://agent.sandaii.cn/threads?businessId=b020d1a5-f7c1-400b-8ade-f6132ebd5138&threadId=thr_01M8PVH3RRAMYS8EXT3HJR1K7C&tab=trace)，Run `run-d2287ec1254c7f64af0ba49a544cd9f2`，`llm_thinking` → `model_retry_exhausted` / `model_catalog_unavailable`。[Maxwell Worker SLS](https://sls.console.aliyun.com/lognext/project/k8s-log-c9838d6fa878b43c59a6d37586f0c0747/logsearch/maxwell-dev?slsRegion=cn-shanghai) 中同 Run 的终态记录 `gpt-6.1-terra`、`provider=unknown`、四次尝试，三次退避 30 秒、3 分钟、5 分钟。北京时间 02:40:14 Run 失败，02:41:16 Admin 发卡。
- 同一 Worker 上，另一条 VidMuse 调查 `run-a769dd090a867513b5ac262b7b53bf9d` 于北京时间 02:45:36 以同码结束。该日志库在北京时间 14:33:08 仍记录其他业务的同码失败，14:34:09 仍记录 VidMuse 的目录失败与重试。持续时间、实时恢复状态与各业务影响需要重新取数。
- [Maxwell 主模型重试与监控](https://github.com/world-sim-dev/maxwell-ai/blob/main/docs/operations/runtime-observability-metrics.md#主模型重试与监控)。上游目录请求的具体故障以原始 Provider 或模型服务回执为准，现有 Run 终态无法指向单一 Provider。
