---
name: zeus-staging-credit-grants-and-key-ip-acceptance
type: reference
created: 2026-12-14
updated: 2026-12-14
tags: [sandai, zeus, staging, admin, billing, api-key]
links: [sandai-platform-admin-balance-grant-entrypoints, zeus-dual-staging-generation-and-balance]
---

# Zeus 国内与海外 Staging 发放和 Key IP 白名单验收

**Why**　2026-12-14 双区区域服务由同一次 Zeus 发布更新，管理台则由香港管理入口分别路由到 `cn-staging` 和 `global-staging`。试用过期与实付撤销需要不同的站点权限。治理入口和组织归属正确、预览通过时，实付撤销仍可能因站点权限返回 403。 [双区 Zeus 发布](https://github.com/world-sim-dev/zeus/actions/runs/49255314553) · [管理台发布](https://github.com/world-sim-dev/zeus-admin/actions/runs/49238500428)

**How to apply**　先核对两区 QA 组织、币种和当前部署提交。对照 `/me` 与 `/sites` 核对目标站点的 `credit.grant`、`credit.expire` 和 `credit.revoke`，再用未分配的测试批次编号确认清理接口就绪。获得相应清理权限后才发放。试用写入后，以操作 ID、批次和入账／回收流水对账，最终比对精确余额。分类和组织筛选走站点级 `GET /credit-grants`，组织额度批次和流水使用各自的状态或方向参数。 [发放与账本契约](https://github.com/world-sim-dev/zeus-admin/blob/22aefab58eabd0dc850d999738c49cdc0c4d9289/docs/business-admin-api.md)

按门户会话验证目标 QA 组织后，为每区创建独立临时 Key。使用余额和已完成 QA 任务的 V2、Ark 查询验证拦截。用保留的文档网段测不命中，用服务实际回显的调用源地址测命中；确认清空后恢复、管理台读取规则、删除后请求返回 401。回执保留状态码和 Trace ID。完整 Key 与实际出口 IP 无需持久化。 [Key 接口与运行开关](https://github.com/world-sim-dev/zeus/blob/cb8341132a5d9c6175e5677de29e27f032b38052/docs/api-key-management.md) · [管理台显示](https://github.com/world-sim-dev/zeus-admin/pull/45)

2026-12-14 回执见 API 工作区 `.local/staging-credit-ip-dual-20261214/`。两区试用发放、重复提交、分类台账、人工过期和精确余额恢复通过。实付预览通过，站点 `credit.revoke` 权限缺失，实付入账与撤销留待有对应权限的身份补验。两区白名单规则保存、放行、拒绝与清空通过，管理台展示限制状态，超过两条时可打开完整详情。六枚临时测试 Key 均已删除。 [积分分类 PR](https://github.com/world-sim-dev/zeus-admin/pull/43) · [白名单鉴权 PR](https://github.com/world-sim-dev/zeus/pull/582)
