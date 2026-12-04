---
name: monitoring-sls-timeout-execution-budget
type: pitfall
created: 2026-12-04
updated: 2026-12-04
tags: [vidmuse, monitoring, maxwell, mcp, sls, execution-budget]
links: [monitoring-model-catalog-unavailable, monitoring-report-preflight-budget]
---

# SLS 取证反复超时耗尽 Monitoring Agent 运行预算

**Why:** SLS 告警恢复和 Monitoring Agent 调查有独立的状态。告警指标跌回阈值内时，Admin 仍可对这次恢复事件发起回溯调查。若查询偶发成功但多次超时，Run 会持续消费执行预算，最终以 `runtime_budget_exhausted` 失败。飞书只显示通用的 `runtime_error`，与模型目录失败的卡片可能相同。

**How to apply:** 从触发和恢复各自的飞书话题按事故 ID 对齐 Admin Outbox/Run。按 Run ID 完整分页读取实际 Worker 日志，组合 `runtime_run_terminal`、`mcp_tool_call_failed`、`tool_operation_terminal` 与 `model_operation_terminal`，按 tool-call ID 计数。以原始调用的耗时、请求标识和服务端回执区分跨网段传输、代理和下游 SLS 查询。客户端的 `context deadline exceeded` 只能确定调用在期限内未返回。核对实际镜像的执行预算与同期来源响应后，再判断应该优化分页、降低重复调用还是修复依赖。

## 2026-12-04 证据入口

- [15:09 触发话题](https://applink.feishu.cn/client/thread/open?open_chat_id=oc_a31e9e45e2594645c21954573619231f&open_thread_id=omt_1877eff6c14f1a79&thread_position=2)，事故 `sls-incident-008fc0268aea335369e0bf96839f9268b18edafa`，Outbox 4599，Run `run-a5f31f4f228834e64ac936829d37fee5`。同 Run 终态为 `runtime_budget_exhausted`，18 次 MCP 调用超时中，16 次是 SLS 查日志，2 次是读取告警上下文。
- [15:14 恢复话题](https://applink.feishu.cn/client/thread/open?open_chat_id=oc_a31e9e45e2594645c21954573619231f&open_thread_id=omt_1877e0a2d64f1a57&thread_position=2)，事故 `sls-incident-33bb0a252cd135e06bb820108b50405e1d6fdbd4`，Outbox 4600，Run `run-7b2ea9fa65c6b35886698329f2dffe06`。北京时间 15:31:25 以同码结束，19 个 SLS 查询出现 `context deadline exceeded`，24 个 SLS 工具调用在 Runtime 层记为成功。该 Run 的 45 次主模型请求均成功，未观察到报告准备工具调用。
- [生产 Admin SLS](https://sls.console.aliyun.com/lognext/project/k8s-log-c7c0ede6c71484f8da34a829954c50cd9/logsearch/vidmuse-admin?slsRegion=us-west-1) 关联两个 Outbox；[Maxwell Worker SLS](https://sls.console.aliyun.com/lognext/project/k8s-log-c9838d6fa878b43c59a6d37586f0c0747/logsearch/maxwell-dev?slsRegion=cn-shanghai) 查同 Run 的工具和终态；[实际 Worker 镜像对应的预算逻辑](https://github.com/world-sim-dev/maxwell-ai/blob/960a4886b5eb3addb344e3d0c899d91eb092bb17/services/agent-server/internal/modules/runtime/core/nodes/execution_budget.go)。
- [生产 MCP 容器日志](https://cs.console.aliyun.com/#/k8s/cluster/c7c0ede6c71484f8da34a829954c50cd9/v2/workload/deployment/detail/vidmuse/vidmuse-monitoring-mcp?region=us-west-1&ns=vidmuse) 双副本在事故窗口共记录 62 次成功 SLS 查询，服务端耗时 6–148 毫秒。[生产 MCP 公网代理](https://cs.console.aliyun.com/#/k8s/cluster/c7c0ede6c71484f8da34a829954c50cd9/v2/workload/deployment/detail/vidmuse/vidmuse-monitoring-mcp-edge?region=us-west-1&ns=vidmuse) 同期记录同路径的部分请求以 HTTP 499 结束。失败项没有带同一 tool-call ID 的服务端回执，具体阻塞阶段未确认。
