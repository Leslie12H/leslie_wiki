---
name: sisyphus-schema-cleanup-ledger-and-json-checks
type: pitfall
created: 2026-12-17
updated: 2026-12-17
tags: [sisyphus, mysql, migrations, schema-cleanup, json-constraints]
links: [sisyphus, sisyphus-project-isolation-and-historical-evidence, sisyphus-queued-runs-utc-lifecycle-and-log-integrity]
---

# Sisyphus 旧表清理、历史迁移账本与 JSON 物理校验

**Why:** 2026-12-17 的旧表清理复核与隔离升级验证表明，原地升级的数据库验收存在三类容易混同的边界：

1. **旧表名会被新表复用：** 切库升级时旧表常先加归档前缀或沿用原名，新表随后复用部分历史表名。仅凭表名相同无法推断迁移序号、表结构、主键或业务行一致；按旧清单重跑清理会误删在用新表。数据库控制台的快照与时间点库表目录只证明表名与数量，不能替代逐行对账、读写验证、迁移账本内容或恢复演练；审计查询权限不足也不能作为从未恢复的依据。
2. **旧原生账本回执与空库升级路径不同：** 空库从头执行迁移不会经过历史切换（归档、回填、清理）写入的原生账本回执（`cutover:v3_archive_done`、`cutover:v3_backfill_done`、`cutover:v3_archive_pruned`）。空库升级通过无法证明存量升级与重启不触发未知账本拒绝；且 `schema_migrations` 仅含版本与时间、无签名或来源摘要时，仅靠表行也无法识别结构一致的伪造记录。
3. **真实 JSON 物理检查与业务契约是两层事实：** 应用层接口校验、静态 SQL 文本或无约束测试无法证明 MySQL 物理层 `CHECK` 约束处于 `ENFORCED='YES'`、历史约束在连续升级与重启后未漂移，也无法区分二进制存储限长（`JSON_STORAGE_SIZE`）与序列化文本字节长（`LENGTH(CAST(... AS CHAR CHARSET utf8mb4))`）。反过来，数据库物理限长与外键巡检无发现，也不代表应用契约（如密文绑定、422 拒绝、跨版本回读）通过。

**How to apply:**

| 核对维度 | 可复用验收方法 | 边界与禁止事项 |
|---|---|---|
| 旧表清理与同名复用 | 取切换前、切换中、清理后及当前多时点库表目录逐名比对，区分原名、归档前缀名、持续保留表与后续新增表；另核迁移账本与原清理作业回执。 | 禁止按旧表名清单重删；不要把同采样窗内的新增表归因于清理作业；不要凭控制台目录宣称已完成逐行对账或恢复演练。 |
| 存量账本与升级路径 | 在隔离 MySQL 用原生切换脚本构造“仅归档、已回填未清理、已回填已清理、回执写入中断”起点，升级至目标版本后测重启、重入与离线备份恢复；并测缺前置版本、伪后缀、单独清理和清理后残表四类负例。 | 核验回填依赖归档与核心租户表、清理依赖回填且无残表。最后 `DROP` 与写回执间中断时，不得推断已清理或手工补写账本，须停写核查版本与可见表后从匹配备份离线恢复重试。 |
| JSON 物理检查与契约分离 | 物理层在真实 MySQL 核对 `information_schema.table_constraints` / `check_constraints` 生效状态、全量 JSON 列限长、外键与升级重启后的约束留存；契约层单独经服务入口验收 422 拒绝、历史密文绑定/轮换撤销与多租户跨版本回读。 | 不能用静态结构扫描替代真实 MySQL 物理约束测试，也不能把物理限长通过等同于接口与业务契约通过。 |

**合成验证不等于上线验收：** 隔离 MySQL、合成补丁回放和离线架构检查仅证明该候选提交在隔离库的升级与代码逻辑，不能据此授权真实切换或推断线上已部署；真实权限、对象存储、旧镜像凭据回退、后续新编号迁移及线上业务链路须按实际目标版本单独验收。

## 查证入口

- 源码与脚本路径（以目标分支/PR 为准）：`docs/architecture/data-architecture-v3.md`、`backend/internal/platform/db/upgrade_ledger.go`、`backend/internal/platform/db/json_limits.go`、`backend/internal/platform/db/history18.go`、`backend/internal/platform/db/v3_credential_import.go`、`scripts/ci/verify_history_0018.sh`、`scripts/ci/history_v3_cases.sh`、`scripts/ci/verify.sh`。
- 现有作业与文档指针：[旧表清理作业](https://github.com/world-sim-dev/sisyphus/actions/runs/49508632601/job/152417250762)、[Sisyphus 平台](../README.md)、[项目隔离与历史证据验证](project-isolation-and-historical-evidence.md)。
