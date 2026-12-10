---
name: sandai-zeus-pr576-dev-safety-identifier-output
type: reference
created: 2026-12-10
updated: 2026-12-10
tags: [sandai, zeus, openapi, ark, dev, api-testing]
links: [sandai-api-platform-development-entrypoints, zeus-openapi-balance-dev-contract-checks]
---

# Zeus PR #576 Dev 安全标识与输出规格验收

**Why** 2026-12-10 在香港 Dev 验证 [PR #576](https://github.com/world-sim-dev/zeus/pull/576)。ACK 两个角色的就绪副本运行同一提交，用 GitHub 比对确认含 PR head。原生 V2 和方舟交叉回读三笔 fake 生成，覆盖安全标识 1 与 64 字符、V2 显式 null 拒绝、方舟 null 省略、历史任务兼容及终态 seed 的 0 和 uint32 上限。Postman 29 请求 99 断言通过，Playground 历史同步回读输出。Batch 及 OpenAPI Schema 采用本地目标回归覆盖。

**How to apply** 先对比就绪镜像与 PR head 的提交祖先关系。生成端按 V2 202 与方舟 200 的各自创建契约验收，查询端按同一任务交叉观察状态及安全标识字段。选择 seed 为 0 的样本，防止业务代码把零值当作缺失。对安全标识校验同时核对公开错误码、字段归属和错误体不回显输入。QA Key 已满时，确认历史验收临时 Key 的归属和停用回执，再按已授权的清理范围软删除，保留历史用量。生成和清理沿 API 工作区 `.local/pr576-dev-20261210/REPORT.md` 回查。[待测契约](https://github.com/world-sim-dev/zeus/pull/576)
