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

## 2026-12-09 晚间生产 PE 开关配对复测

**Why**　北京时间 21:38 回查时，生产 `magi-2` 的两个模型变体已开放自动时长和自适应画幅。公开模型、运行镜像、已生效的变体及实际 Athena 作业都可独立验证。前一轮 400 是配置开放前的历史观测。

**How to apply**　为单独自动时长、单独自适应画幅及双自动各准备一对输入，保持提示词、种子、分辨率和固定维度一致，只切换 PE。在方舟和原生 v2 分别运行。由公开 Task ID 查 Athena 作业的 `promptEnhancement`、`extra.expansionMode`、扩写存在性及选档值，再核对终态详情、签名文件可读性和 ffprobe 像素宽高。固定字段与提示词冲突时，以实际回传是否保留固定值判断。

- 本轮两入口共 12 条自动请求及一条方舟固定对照均出片。PE 开启的六条均有扩写，关闭的六条均完成选档，三种组合在每对中的选档一致。方舟回传 1080p，原生 v2 回传比例及实测宽高。逐单证据和可复用请求位于 API 工作区 `.local/prod-cn-magi-adaptive-pe-20261209/REPORT.md`。 [Magi 自动规格验收入口](../refs/magi-adaptive-pe-validation.md) · [查询字段契约](https://github.com/world-sim-dev/zeus/blob/ac2dec57a8470d62f94f3e8ac6e6e8d3e672529a/docs/openapi-v2-generations.md#查询)

## 2026-12-09 美西生产 PE 开关配对复测

**Why**　北京时间 21:59–22:01 在美西入口用同一套样本回归，模型标识是 `magi-2`，Athena 项目为 `magi-prod-global`。美西两个生产变体均允许自动时长与自适应画幅。13 个生成任务均受理并交付成片。

**How to apply**　用各区独立 QA 凭据、相同入参和 PE 配对进行复验。取证时先核对区域实际模型配置与 Athena 项目，再比较建单、选档、提示词是否扩写、公开查询与成片。2026-12-09 的两区样本逐条对齐，13 对终态、选定时长和画幅、接口规格及实片尺寸、播放时长均一致。方舟的 21:9 对照回传 1080p，成片为 2206×946。美西逐单回执和执行器在 API 工作区 `.local/prod-us-magi-adaptive-pe-20261209/REPORT.md`。 [方舟查询契约](https://github.com/world-sim-dev/zeus/blob/ac2dec57a8470d62f94f3e8ac6e6e8d3e672529a/docs/openapi-ark.md#查询视频任务)
