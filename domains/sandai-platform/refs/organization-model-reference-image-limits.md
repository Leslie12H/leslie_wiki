---
name: sandai-organization-model-reference-image-limits
type: reference
created: 2026-12-02
updated: 2026-12-02
tags: [sandai-platform, zeus, openapi, reference-image, testing]
links: [sandai-api-platform-v2-input-validation-entrypoints, sandai-playground-account-generation-entrypoints]
---

# 按组织和模型核对参考图数量上限

**Why**　生成输入限制按调用组织和公开模型应用。公共契约描述环境默认值，当前账号的模型目录可用来核对控台看到的上限，原生 OpenAPI 的边界请求才直接验证该 Bearer 所属组织的受理行为。受理与 Athena 后续限制分开确认。

**How to apply**　沿 [Zeus PR #544](https://github.com/world-sim-dev/zeus/pull/544) 核对管理端的默认、覆盖和生效值，重点查看 `reference.image.maxCount`。按同一区域的登录 profile 确认组织，读取模型目录的对应素材计数，再用同组织 API Key 发送已知有效的合成素材边界请求。先测旧上限加一，一旦受理就按 Task ID 对齐 Athena Job 和原始参考图数量，再查终态。后台无权读取时，将线上生效值与配置是否已保存分别说明。用完临时 Key 后核对停用状态。

2026-12-02 的国内生产例证在 API 工作区 `.local/api-reference-image-policy-20261202/`，包含账号模型目录和原生创建接口的脱敏回执。
