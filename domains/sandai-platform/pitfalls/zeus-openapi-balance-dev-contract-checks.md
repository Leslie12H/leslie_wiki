---
name: zeus-openapi-balance-dev-contract-checks
type: pitfall
created: 2026-12-10
updated: 2026-12-10
tags: [sandai-platform, zeus, openapi, dev, api-testing]
links: [sandai-api-platform-development-entrypoints]
---

# Zeus Dev 余额接口验收分开核对网关与应用状态

**Why**　2026-12-10 在香港 Dev 验证 [Zeus PR #575](https://github.com/world-sim-dev/zeus/pull/575)。OpenAPI 的旧文档与 Swagger 路径公网均为 403，直连当时 Ready Pod 的应用端口均为 404。Platform 的现有 Swagger 界面与规范仍可读。同一 QA 组织用 API Key 查询的余额与控制台读数一致。GET 带 JSON 请求体仍返回 200，与 PR 接口文档的请求限制不一致。Dev QA 组织触及 50 枚 Key 上限后，即使已禁用上一枚临时 Key，也无法立即签发下一枚。

**How to apply**　先用 ACK 就绪副本镜像标签对齐 PR head。在公网对照 API Key、错误结构、`WWW-Authenticate`、`Allow` 和 `Cache-Control`。Swagger 下线验收需用同一组路径分别查公网 OpenAPI、OpenAPI Pod 应用端口和 Platform 控制台服务，先用无 Key 的余额 401 确认直连的是正确应用。GET 请求体有差异时，用本机接收器核对 Postman 有没有发送真实字节。余额语义用同一组织的控制台用量摘要对账。限流验证把同一窗口内的前置成功请求计入组织桶，并在复核完成后禁用临时 Key、回读状态及验证 401。可重放断言与现场证据位于 API 工作区 `.local/pr575-dev-20261210/`。[接口契约](https://github.com/world-sim-dev/zeus/blob/0a598ce6c00e1fc1e19637057ddf2eb6e8c6f0fa/docs/openapi-v1-balance.md)
