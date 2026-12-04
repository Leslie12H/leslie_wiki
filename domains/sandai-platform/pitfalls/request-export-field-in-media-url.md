---
name: request-export-field-in-media-url
type: pitfall
created: 2026-12-04
updated: 2026-12-04
tags: [sandai, openapi, request-export, reference-media, e2e]
links: [sandai-api-platform, sandai-api-platform-v2-input-validation-entrypoints]
---

# 请求导出中出现空字段名和素材路径异常

**Why:** 2026-12-04 核对一份只含请求体的 JSONL 时，一条记录同时出现空字段名和图片路径异常，路径末尾夹有合法请求字段名。原路径返回 HTTP 403。仅去除插入的字段名后，候选图片地址返回 HTTP 200，内容类型为 PNG。按 Zeus v2 严格字段校验，空字段名会在受理阶段触发 HTTP 400。原始提交时的请求体和响应仍需调用方记录确认。 [字段白名单与未知字段校验](https://github.com/world-sim-dev/zeus/blob/488a41b94b395556afaf11f0b131b1125343929f/modules/generation-api/src/main/java/co/sandai/zeus/openapi/v2/generations/GenerationRequestDeserializer.java#L193-L204) · [校验异常映射](https://github.com/world-sim-dev/zeus/blob/488a41b94b395556afaf11f0b131b1125343929f/modules/generation-api/src/main/java/co/sandai/zeus/openapi/v2/error/ApiErrors.java#L87-L91)

**How to apply:** 保留收到的原始请求体，检查顶层字段名和素材 URL 路径。对明显的路径拼写差异可做只读 HTTP 对照，记录复测时点。以客户端响应的 HTTP 状态、Zeus `X-Request-Id`、发起时间和调用入口核对受理前失败。对已受理任务，按 Zeus Task ID 和 Athena Job ID 对齐公开终态、排队与 GPU 事件。附件只有生成参数时，记录请求规格，同时将实际终态和 E2E 标为待查。参考视频总时长可读输入文件或 Athena 参考素材元数据，生成请求的 `duration` 用于标注目标时长。 [原生 v2 字段级响应回查](ark-reference-image-url-503.md#原生-v2-字段级-503-与调用方-trace-对账) · [参考视频时长边界](athena-reference-video-duration-boundary.md)
