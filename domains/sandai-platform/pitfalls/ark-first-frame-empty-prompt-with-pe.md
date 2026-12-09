---
name: ark-first-frame-empty-prompt-with-pe
type: pitfall
created: 2026-12-09
updated: 2026-12-09
tags: [sandai, zeus, athena, ark, magi-2, prompt-enhancement]
links: [sandai-api-platform, magi2-cn-native-production-entrypoints]
---

# 方舟单首帧开启提示词增强时的空文本提交失败

**Why**　2026-12-09 北京时间，国内 `magi-2` 的两笔 `1080p / 16:9 / 4 秒` 方舟任务 `879257743746053`、`879259254563781` 创建均 HTTP 200，Zeus 随即记 `SUBMISSION` 失败。持久化派发结果为 `PERMANENT_REJECTION / INVALID_REQUEST / HTTP 422`，`infer_job_id=0`，公开查询为 `generation_failed`。两笔保存的 `prompt` 和 `enhanced_prompt` 长度均为 0，均启用参考 PE v7.1。两次实际命中的 [Athena 生产发布版](https://github.com/world-sim-dev/athena-admin/blob/039fbb1ae4eca1db844bc6ec8ac2a7c0759ef6f1/ApiService/validators/reference.py#L101-L103) 和 [灰度版](https://github.com/world-sim-dev/athena-admin/blob/6f87f5e07c947f985bf000998f9cf38b366bfca3/ApiService/validators/reference.py#L129-L131) 均拒绝参考 PE 的空文本，日志保留了 422，单次响应明细只留到 `body`。5 秒对照单 `879260177302469` 持久化原提示词 27 字符，完成于 [Athena Job 11702918](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-job-detail?var-job_id=11702918)。用户称原请求使用同一提示词，客户端原始 HTTP 请求体未留存于本次证据，文本在哪一步变空未确认。

**How to apply**　先用 [上海 Zeus SLS](https://sls.console.aliyun.com/lognext/project/k8s-log-c9838d6fa878b43c59a6d37586f0c0747/logsearch/co_sandai_zeus_prod?slsRegion=cn-shanghai) 区分建单返回与实际派发。以 DMS `task.attributes.dispatch_control.last_error` 和 `infer_job_id` 核对下游拒绝，只查实际 `prompt`、`enhanced_prompt` 的长度，不复制客户正文。用派发 Trace `35f49aaac15b04e832f2b8e91f2f0725`、`762a80e49884ff56f8f0d1a4723a0f4a` 核对 Athena API 访问状态及镜像。按 `model_config` 的 `durationRange` 核对固定时长，`durations` 可单列自动时长哨兵。4 秒同组合生产对照为 [Athena Job 11699476](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-job-detail?var-job_id=11699476)，Zeus 确认为国内方舟 `magi-2` 入口，Athena 确认 `1080p / 16:9`、唯一 `first_frame`、参考 PE v7.1 开启且成功交付。公开契约见[国内方舟文档](https://platform.sandai.cn/docs/ark-generations/)。
