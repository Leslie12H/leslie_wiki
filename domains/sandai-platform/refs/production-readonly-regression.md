---
name: sandai-platform-production-readonly-regression
type: reference
created: 2026-12-06
updated: 2026-12-06
tags: [sandai-platform, production, regression, postman, openapi]
links: [sandai-api-platform-postman-entrypoints, openapi-organization-task-volume]
---

# 开放平台上海和美国生产只读回归入口

**Why:** 2026-12-06 要求双区通用回归，并减少实际生成。用测试组织已有的成功任务和素材可以验证两种查询入口与鉴权。沿用旧冒烟报告的 Ark 短路径时，两个地区出现不同状态码。固定同一账号、任务和主机后，更换为当时生产兼容路径，两区都通过。

**How to apply:** 从 API 开放平台工作区 `postman/reports/prod-dual-regression-20261206/` 查只读集合、测试参数口径和脱敏双区回执。先用公开描述及 [Ark GET 路由查证](openapi-organization-task-volume.md) 复核入口，再按区使用同一测试组织的 Key、历史任务和素材 ID。原生与 Ark 任务查询都断言 ID 与终态一致，并分别验证缺 Key、匿名访问的拒绝结果。

控制台的登录方式和匿名访问可以独立验证。登录后的资料、Key、用量和账单需对应地区的现有测试账号会话。生成提交和实际扣费需另有运行回执。认证与 GET 副作用见 [Postman 接口工作区入口](postman-interface-workspace.md)。
