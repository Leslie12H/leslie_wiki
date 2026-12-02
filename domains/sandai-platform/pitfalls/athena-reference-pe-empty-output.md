---
name: athena-reference-pe-empty-output
type: pitfall
created: 2026-12-02
updated: 2026-12-02
tags: [sandai-platform, athena, prompt-enhancement, inference]
links: [athena-reference-pe-rbac-denial, sandai-inference-concurrency-dashboard-entrypoints]
---

# Athena 参考提示词增强的空文本与纯标点输出

**Why**　同一增强环节可能导致公开任务失败，也可能生成一条成功但偏离原意的视频。上游 HTTP 状态只能证明调用是否完成，渲染出的文本和交给推理的内容决定如何归因。

- 2026-12-02 北京时间 01:01，任务 `876577164545157` 的原始提示词有 43 个字符。输入审核通过后，上游两次返回 HTTP 200。增强器两次记录 `reference PE output invalid` 与 `category=empty`，最终以 `INVALID_REFERENCE_PE_OUTPUT` 终止，未派发视频推理。[Athena Job 8170062](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-job-detail?var-job_id=8170062)
- 2026-12-01，任务 `876474262613189` 公开成功。增强产物渲染后只有标点和空白，其 SHA-256 与任务状态保存的提示词摘要一致。同秒的 `PE output accepted` 和 `Created 1 task chunks` 记录显示，实际派发片段也只有这些字符。原始请求有完整提示词，参考图与注册原件的 SHA-256 一致。成片抽帧保留了参考人物，所查画面没有呈现指定场景和动作。[Athena Job 7993930](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-job-detail?var-job_id=7993930)

**How to apply**　按公开任务 ID 对齐 Athena `jobs.request_id`。失败时读取 `failed_stage` 和 `failed_error_code`，再以 Job ID 查询上游 HTTP 状态、每次增强校验类别和派发记录。成功但画面偏题时，按原渲染规则还原 `reference_pe_result`，保留标点、空格和换行，计算 SHA-256 并核对 `state.prompt_sha256`。最后用实际派发片段的文本、原始请求和素材哈希判断内容在哪一步丢失。上游产生异常内容的具体原因还需提供方按模型请求 ID 回查。[Athena 前处理日志](https://sls.console.aliyun.com/lognext/project/k8s-log-c9838d6fa878b43c59a6d37586f0c0747/logsearch/inference-prod?slsRegion=cn-shanghai)

查模型方回执时，按 attempt 与应用时间对齐同一条 `PE model response received`。两次增强的 `model_request_id` 均取 SDK 从响应头 `x-request-id` 填入的字段，`model_response_id` 取响应体 `id`。Zeus 创建任务的 `requestId` 在入口请求日志中单独查。[Athena 生产版日志实现](https://github.com/world-sim-dev/athena-admin/blob/713aefcd4abb79fef77fafe0f9214ceb5b63628b/ApiService/prompt_enhancement/enhance_v2/clients/openai.py#L56-L62) · [SDK 请求 ID 定义](https://github.com/openai/openai-python#request-ids)
