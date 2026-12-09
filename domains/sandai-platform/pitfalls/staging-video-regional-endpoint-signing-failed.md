---
name: staging-video-regional-endpoint-signing-failed
type: pitfall
created: 2026-12-09
updated: 2026-12-09
tags: [sandai, zeus, staging, openapi, magi, oss, testing]
links: [magi-adaptive-pe-validation, zeus-dev-release-image-tag-drift, athena-shared-oss-access-denied]
---

# Staging 成片生成成功后，解析 OSS 公网端点失败会导致详情 503

**Why**　2026-12-09，北京时间 21:23 起，在 CN `test-magi-2` 和 Global `magi-2` 各提交 10 条用例，覆盖方舟自动时长、自动画幅、双自动、固定档对照以及 v2 双自动，每组均跑 PE 开和关。两区后台任务均成功并存有成片元数据。公开详情尝试为成片签名时返回 503，后台预览返回 `PREVIEW_UNAVAILABLE`，当日先前已下载验过的成片在后台也无法预览。两区 OpenAPI 日志记录 `generation_delivery_failed`、`SIGNING_FAILED`，异常来自 `OssClient.regionalEndpoint()` 无法解析产物 bucket 的公网 OSS 端点。当前证据定位到签名阶段，尚未确认 `GetBucketLocation` 的具体失败原因。

**How to apply**　用同一 Task ID 对齐公开详情、后台 `executionStatus`、请求 PE、选出的时长和画幅、成片元数据以及 OpenAPI 日志。CN `879354712776389`、Global `879354714074053` 可作为样例。固定档和早先成功任务可用来核对是否同样影响取链。后台 `Success` 和元数据用于确认生成结果，公开详情返回和实际 MP4 测量用于验收交付。恢复后复用原 Task ID 查询 Ark 和 v2 详情并下载成片测量，保留回包规格和实测像素、时长。

- [两区 Staging 部署记录](https://github.com/world-sim-dev/zeus/actions/runs/48249194074)
- [OSS bucket 地域解析与签名](https://github.com/world-sim-dev/zeus/blob/b8335a40db314cc4b7ace8e62b4aa389bcbfd19c/modules/infra/src/main/java/co/sandai/zeus/infra/oss/OssClient.java#L519-L555)
- [生成详情签名失败的错误映射](https://github.com/world-sim-dev/zeus/blob/b8335a40db314cc4b7ace8e62b4aa389bcbfd19c/modules/openapi/src/main/java/co/sandai/zeus/openapi/v2/generations/GenerationQueryService.java#L69-L92)
- [Magi 自动规格和 PE 验收入口](../refs/magi-adaptive-pe-validation.md)
