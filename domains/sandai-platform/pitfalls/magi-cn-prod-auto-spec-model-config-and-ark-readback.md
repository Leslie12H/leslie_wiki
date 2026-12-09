---
name: magi-cn-prod-auto-spec-model-config-and-ark-readback
type: pitfall
created: 2026-12-09
updated: 2026-12-09
tags: [sandai, openapi, magi, adaptive, ark, testing]
links: [magi-adaptive-pe-validation, sandai-api-platform-development-entrypoints]
---

# CN 生产 Magi 自动规格准入与方舟回传

**Why**　2026-12-09，上海生产 OpenAPI 运行提交已包含自动规格支持。公开模型 `magi-2` 的两个变体尚未配置自动时长和自动画幅，方舟与原生 v2 的合计四条自动请求均在创建时返回 400，没有任务 ID。代码发布、变体准入和 Athena 成片交付需要各自取证。

**How to apply**　先把线上 OpenAPI 镜像与 [发布版自动规格契约](https://github.com/world-sim-dev/zeus/blob/ac2dec57a8470d62f94f3e8ac6e6e8d3e672529a/docs/openapi-v2-generations.md#启用自动时长与画幅) 对齐，再只读核对目标模型变体的 `durations` 是否含 -1 和 `aspectRatios` 是否含 adaptive。创建成功后用同一个 Task ID 核对 Athena 选档、公开详情和实片。方舟固定档的 `resolution` 是请求档位，`ratio` 回传指定画幅。原生 v2 提供 `output.aspectRatio`、实际宽高和成片播放时长。

- 2026-12-09 六档 1080p 固定画幅均生成成功，方舟详情返回全部六档画幅，其中历史容易漏回的 21:9 也正确返回。该条成片实测 2206×946。复测步骤和逐单 Request ID 位于 API 工作区 `.local/prod-cn-magi-specs-20261209/REPORT.md`。 [方舟详情契约](https://github.com/world-sim-dev/zeus/blob/ac2dec57a8470d62f94f3e8ac6e6e8d3e672529a/docs/openapi-ark.md#查询视频任务)
