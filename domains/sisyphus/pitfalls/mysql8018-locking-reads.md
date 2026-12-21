---
name: mysql8018-locking-reads
type: pitfall
created: 2026-12-21
updated: 2026-12-21
tags: [sisyphus, mysql, grants]
links: [project-isolation-and-historical-evidence]
---

# MySQL 8.0.18 四池锁读 1142

**Why**：2026-12-21 在本地空库以 MySQL Community 8.0.18 和四个模板账号复现。app 可查、可追加 version_records，执行 SELECT FOR UPDATE 却返回 1142。原 TestFourPoolMatchedRepositoryDeliveryFreezeHTTPMySQL 在准备 SaveScenario 时也会因 assets 锁读 business_lines 被拒绝。本地 9.6 同一旧测试通过，不能据此推断线上状态。

**How**：沿 [P0 PR](https://github.com/world-sim-dev/sisyphus/pull/173) 的 backend/internal/bootstrap/version_mysql_test.go，在隔离库迁移后按 deploy/mysql/runtime-grants.sql 建号，设置 SISYPHUS_TEST_MYSQL_DSN 与四个独立运行 DSN，执行 go test -race -count=1 ./internal/bootstrap -run TestVersion。检查失败归属到测试准备还是业务请求。项目级追加用 app 自有 business_lines 行串行化，其他表在同事务普通一致性读，保留并发和拒权反例。不要用迁移账号代替运行账号。
