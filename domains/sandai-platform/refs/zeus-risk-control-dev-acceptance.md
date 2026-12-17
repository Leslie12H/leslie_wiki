---
name: zeus-risk-control-dev-acceptance
type: reference
created: 2026-12-17
updated: 2026-12-17
tags: [sandai, zeus, openapi, risk-control, testing]
links: [sandai-api-platform-development-entrypoints]
---

# Zeus 风控和错误映射的 Dev 验收入口

**Why:** 2026-12-17 验收 [Zeus #591](https://github.com/world-sim-dev/zeus/pull/591) 和 [Zeus #592](https://github.com/world-sim-dev/zeus/pull/592) 时，Dev 使用两个 PR 提交的联合镜像，管理端登录后可以读写规则，开放平台的组织鉴权仍需单独确认。管理端回读历史任务会用当前接口展示历史结果，不能当作联合版本上新提交的生成任务。

**How to apply:**

1. 从 [Magi Dev 联合部署作业](https://github.com/world-sim-dev/zeus/actions/runs/49972085742) 和 [联合提交](https://github.com/world-sim-dev/zeus/commit/d2d402db55d5e8f9e5a02804c27fc5bb02748ec6) 了解发布回执格式。每次核对实际部署 SHA 是否包含两个待测 head，并核对 Platform、OpenAPI 和 Task Dispatcher 的就绪回执。
2. 用 Dev Admin 在目标区域回读规则、目标模型和命中日志，用新建即停用、版本冲突、状态流转及停用回读验收规则管理。生效用例只匹配确认的 QA 组织与一次性安全标识，留出接口报告的规则传播时间。配套 UI 和权限目录见 [Zeus Admin #49](https://github.com/world-sim-dev/zeus-admin/pull/49)。
3. 在 [中文 Dev 开放平台](https://platform-cn-dev.sandaii.cn/app/keys/) 使用 QA 组织签发临时 Key。共享 Dev API origin 的旧页面路由在 2026-12-17 显示已退役。用临时 Key 发起受控生成，并对照任务终态、原模型与改派模型、退款状态及命中入口。最后回读规则停用并验证临时 Key 失效。
4. 方舟公网未知路径可能先在网关返回 403。应用错误映射应使用在服路由及对应的业务输入验证，核对响应里的 Request ID。先做匿名冒烟，再用已认证请求区分错误映射和鉴权前置结果。
