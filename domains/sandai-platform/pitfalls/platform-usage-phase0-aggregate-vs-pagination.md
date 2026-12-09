---
name: sandai-platform-usage-phase0-benchmark
type: pitfall
created: 2026-12-09
updated: 2026-12-09
tags: [sandai-platform, platform, usage, mysql, performance]
links: [sandai-api-platform-development-entrypoints, openapi-organization-task-volume]
---

# 平台大用量聚合提速后仍需单独验收状态分页

**Why**　2026-12-09，北京时间 11:48，[Zeus PR #574](https://github.com/world-sim-dev/zeus/pull/574) 的 `0848fdb101` 在香港 Dev Platform 就绪。Dev 测试组织共 228 条已计数明细，1、30、90 天概览和状态明细返回 HTTP 200。在隔离的 MySQL 9.6.0 实例中按 PR 披露的月度量级构建两个合成组织，含任务、结算和现行索引。旧版在 30 天 210 万条及 90 天 330 万条都触发 MySQL 3024，PR 版分别在 2.92–3.16 秒及 4.09–4.28 秒返回，经逐日独立计算校对金额。4 个不同窗口同时直查用时 4.33–6.95 秒，金额均一致，未经过应用缓存。本轮没有取得 LibTV 当期完整月度汇总，也没有在真实 Dev 组织装载百万级数据。 [Dev 发布](https://github.com/world-sim-dev/zeus/actions/runs/48223395794)

**Why**　同一仿真组织共 330 万条历史记录，旧版 `status=succeeded` 明细按创建时间索引倒扫。PR 的 `count` 使用覆盖状态索引，三类状态计数均与造数脚本一致。PR 的 `page` 同时走状态索引，索引列顺序无法直接提供查询要求的整体时间顺序，子查询出现 filesort。每页 15 条时，`offset=15000` 和 `offset=100000` 原版分别约 44、218 毫秒，PR 版均在约 3.03 秒触发 3024。隔离探针保留虚拟状态谓词，分页恢复时间索引倒扫，两处分别 52、296 毫秒且与原版返回相同记录。 [PR 分页 SQL](https://github.com/world-sim-dev/zeus/blob/0848fdb101445f99a831469db421254bc6c62adf/modules/domain/src/main/resources/mapper/PlatformUsageMapper.xml#L152-L170)

**How to apply**　生产相似规模验收同时看 `usageUnavailable`、每日金额和总额、余额、1/30/90 天首次查询和不同缓存键并发。概览聚合超时时 HTTP 200 可只保住余额，用量字段会置空。明细需分别测 `count` 与 `page`，覆盖首屏、深分页、单状态及 API Key 与状态联动。以生产同量级的 MySQL 版本、PolarProxy 读路由和 Redis 超时复验，MySQL 本地耗时仅作相同环境的对照。结果和复跑脚本保存在 API 工作区 `.local/pr574-usage-dev-20261209/`。 [Redis 等待的 PR 评审](https://github.com/world-sim-dev/zeus/pull/574#discussion_r4851309063)
