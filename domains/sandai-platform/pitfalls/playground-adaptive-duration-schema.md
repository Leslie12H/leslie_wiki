---
name: sandai-platform-playground-adaptive-duration-schema
type: pitfall
created: 2026-12-08
updated: 2026-12-08
tags: [sandai, playground, model-catalog, adaptive-duration]
links: [sandai-api-platform-development-entrypoints, sandai-platform-content-review-unavailable]
---

# Playground 自动时长需要消费目录的特殊值

**Why:** 2026-12-08 Dev 隔离模型的目录里有 `duration.enum` 的 `-1`、`x-automaticHoldAmount` 和 `x-automaticMaxChargeCredits`。Playground 页面同一模型时长只列 4–15 秒，画幅以字面值 `adaptive` 展示，PE 开关可切换。控制台生成 API 能接受双自动，页面无法从时长下拉选到自动。前端目录解析对枚举应用了最小正整数过滤。

**How to apply:** 用同一登录组织核对目录响应和实际页面所选变体，分别检查默认值、自动选项、冻结提示及请求体。提交后按任务 ID 对照输入原值、选档规格和实际媒体字段。目录可用和带真实页面的流程应各有回执。接口与页面证据保存在 API 开放平台工作区 `.local/magi-artifact-dev-20261208/`。[前端时长枚举过滤](https://github.com/world-sim-dev/sandai-website/blob/81706f89513238076da9012bc600b2c432e01554/apps/platform/src/features/playground/capabilities.ts#L135-L164) · [Dev Playground](https://platform-cn-dev.sandaii.cn/app/playground/)
