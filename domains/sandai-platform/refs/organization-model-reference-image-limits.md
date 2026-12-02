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

## 数量、单文件大小与成片分别验收

**Why**　同一模型的素材数量和单文件字节数是独立字段。模型感知的上传、通用上传、客户端前置校验及 Athena 审核有各自的输入条件。配置回读或建单成功只证明相应阶段可用。

**How to apply**　在有授权的测试组织读取完整 `overrides`，带 `expected` 更新单项，等待配置传播后以同一素材比较前后结果。大小验证选择位于旧、新上限之间的单张图，并并列验证带模型的上传和后续生成。在恢复点比对管理端覆盖和账号模型目录。输入审核失败时用 Athena 的失败素材位置与审核供应商回执核对。[图片审核接口文档](https://www.alibabacloud.com/help/zh/content-moderation/latest/image-review-enhanced-api)

- 2026-12-02 国内生产的数量边界、同一 PNG 的上传对照、两笔任务终态及回滚回执保存在 API 工作区 `.local/api-reference-image-policy-override-20261202/`。数量样本成功出片，数量与大小组合样本已入 Athena，超出原上限的参考图在输入审核阶段报错。

## 后端全字段与三入口测试

**Why**　字段逐项可生效与一组配置可一次保存是两个验收点。管理请求可能在审计阶段提前返回错误，路由回执和持久化回读需要一起判断。对已受理的请求，只有核对 Athena、审核和实际下载解码后才能判定交付。

**How to apply**　从当前配置枚举全部字段，对每个字段用只违反该项的合成请求并核对无任务 ID；同时尝试多字段保存、过期 expected、不合法时长区间、另一模型回读与恢复。每种入口提交少量有效请求，用 task ID 对齐 Athena 输入数量、成功终态及 MP4 完整解码。逐字段验证不能代替一次批量保存测试。

2026-12-02 国内生产结果、任务和可复现回执在 API 工作区 `.local/api-reference-image-policy-override-20261202/PR544-生产验收.md`。
