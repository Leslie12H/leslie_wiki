---
name: athena-reference-pe-rbac-denial
type: pitfall
created: 2026-12-01
updated: 2026-12-01
tags: [sandai-platform, athena, prompt-enhancement, rbac, libtv]
links: [sandai-inference-concurrency-dashboard-entrypoints, openapi-organization-task-volume]
---

# Athena 提示词增强上游 RBAC 403

**Why:** 2026-12-01，北京时间 11:28:54 至 11:33:14，国内 Athena 的 `test-magi-2-latest-prod` 参考提示词增强记下 1,539 个同类失败。Zeus 的终态阶段写为 `EXECUTION`，Athena 的真实失败阶段是 `preprocess`，错误码为 `PE_REQUEST_REJECTED`。按 Zeus 受理事件的组织归属逐个匹配，LibTV 有 1,505 个任务命中，11:32 分钟桶有 422 个。海外项目同窗也有 103 个同类失败。Athena 前处理的多个 Pod 调用相同的美西 Model Service VPC 入口，模型为 `gpt-6.1-sol`，抽查的六个上游响应均为 HTTP 403 和 `RBAC: access denied`。具体网关实例、命中的规则及触发变更待证。

**How to apply:** 按公开终态确定峰值，从 [上海 Zeus SLS](https://sls.console.aliyun.com/lognext/project/k8s-log-c9838d6fa878b43c59a6d37586f0c0747/logsearch/co_sandai_zeus_prod?slsRegion=cn-shanghai) 取 `task_finished`，用公开创建成功事件的组织 ID 关联归属，受理窗口覆盖峰值前已排队任务。按任务 ID 与 Athena `jobs.request_id` 对齐，读取前处理失败码和 `failed_error_details.http_status`。用 Job ID 在 [Athena 前处理 SLS](https://sls.console.aliyun.com/lognext/project/k8s-log-c9838d6fa878b43c59a6d37586f0c0747/logsearch/inference-prod?slsRegion=cn-shanghai) 对照 `Enhancing with provider` 与 `Managed provider attempt failed`，保留目标主机、模型、Pod 和原始拒绝签名。失败样本为 OpenAPI `876377416453445` / Athena `7806498`。鉴权规则沿网关访问日志的 [Envoy RBAC response code details](https://www.envoyproxy.io/docs/envoy/latest/configuration/http/http_filters/rbac_filter) 查证。恢复沿同一增强类型查 `pe_completed` 和公开成功事件，2026-12-01 恢复样本为 OpenAPI `876378506964293` / Athena `7809177`。
