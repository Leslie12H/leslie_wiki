---
name: sandai-api-key-digest-staging-entrypoints
type: reference
created: 2026-12-02
updated: 2026-12-04
tags: [sandai-platform, api-key, staging, migration]
links: [sandai-api-platform-development-entrypoints, sandai-api-platform-postman-entrypoints]
---

# API Key 摘要迁移的 Staging 验收入口

**Why**　验证票据要跨越旧读、双写和摘要读三个状态。首次签发仅存摘要的 Key 或清空任一条存量明文后，旧鉴权或掩码读路径即无法完整服务。全表清理工具按主键扫描，不能把它理解为只清理测试组织。清理前的逐行核验依赖明文，之后应以真实 Bearer 鉴权和展示回归确认服务配置。

**How to apply**　从 [Zeus PR #549](https://github.com/world-sim-dev/zeus/pull/549) 的发布回执和 [API Key 发布手册](https://github.com/world-sim-dev/zeus/blob/dev/docs/api-key-management.md) 回读切换顺序、Secret 归属、扩表及收尾脚本。检查实际分支的 CN、Global staging 清单与数据库关联，按数据库确认 Secret 版本及全部实例的读取模式。用 [Postman 接口入口](postman-interface-workspace.md) 核对控制台、两区 OpenAPI 入口与各自认证。先作旧 Key 基线和双写样本，再在回填、影子对比、切读、首次仅存摘要时用同一组 Key 核对可用性。清理及删列在获准的测试库演练，期间复核旧新 Key、停用与删除、用量及 CSV 的原 API Key ID 归属，并用新旧 Key 并行交接模拟客户轮换。使用聚合计数、脱敏元数据和任务 ID 留证。

## 生产回归

**Why**　生产可以在保留旧灰度开关的版本上完成摘要切换。清理旧逻辑的 PR 状态、生产签发模式和历史明文是否已删，是三条需要独立核对的证据。旧测试 Key 返回 401 时，先核实样本是否仍启用并属于本区，已有测试任务可以用来确认同一把旧 Key 仍可正常鉴权。

**How to apply**　从 [双区生产环境卡](https://github.com/world-sim-dev/zeus/blob/dev/deployment/magi/targets.json) 找到各自 ACK 和对应的 `zeus_magi` 库。先看 Platform 和 OpenAPI 的部署就绪数、实际模式及同区 HMAC Secret 引用。再通过当前有权的 DMS 查询 `information_schema.columns`，检查明文列 `value` 是否存在，以及摘要、版本、掩码三列是否为非空。若明文列仍存在，只统计非空数和其中启用且未删除的数量。按创建时间聚合比较最近实际签发的记录与摘要完整数。最后用迁移前签发、近期确认可用的两地测试 Key，各查询一条原有测试任务，并以同一请求不带令牌的 401 作对照。库的当前状态需重新查询。删列后，备份和 binlog 仍按配置的保留周期退出。回退限制和版本能力沿 [迁移 PR #549](https://github.com/world-sim-dev/zeus/pull/549) 与 [收尾 PR #557](https://github.com/world-sim-dev/zeus/pull/557) 复核。
