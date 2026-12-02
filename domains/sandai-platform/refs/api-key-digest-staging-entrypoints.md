---
name: sandai-api-key-digest-staging-entrypoints
type: reference
created: 2026-12-02
updated: 2026-12-02
tags: [sandai-platform, api-key, staging, migration]
links: [sandai-api-platform-development-entrypoints, sandai-api-platform-postman-entrypoints]
---

# API Key 摘要迁移的 Staging 验收入口

**Why**　验证票据要跨越旧读、双写和摘要读三个状态。首次签发仅存摘要的 Key 或清空任一条存量明文后，旧鉴权或掩码读路径即无法完整服务。全表清理工具按主键扫描，不能把它理解为只清理测试组织。清理前的逐行核验依赖明文，之后应以真实 Bearer 鉴权和展示回归确认服务配置。

**How to apply**　从 [Zeus PR #549](https://github.com/world-sim-dev/zeus/pull/549) 的发布回执和 [API Key 发布手册](https://github.com/world-sim-dev/zeus/blob/dev/docs/api-key-management.md) 回读切换顺序、Secret 归属、扩表及收尾脚本。检查实际分支的 CN、Global staging 清单与数据库关联，按数据库确认 Secret 版本及全部实例的读取模式。用 [Postman 接口入口](postman-interface-workspace.md) 核对控制台、两区 OpenAPI 入口与各自认证。先作旧 Key 基线和双写样本，再在回填、影子对比、切读、首次仅存摘要时用同一组 Key 核对可用性。清理及删列在获准的测试库演练，期间复核旧新 Key、停用与删除、用量及 CSV 的原 API Key ID 归属，并用新旧 Key 并行交接模拟客户轮换。使用聚合计数、脱敏元数据和任务 ID 留证。
