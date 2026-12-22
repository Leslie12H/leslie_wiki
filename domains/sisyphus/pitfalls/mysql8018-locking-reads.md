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

## 2026-12-21 只读项目源与域内互斥

**Why:** 原生 MySQL Community 8.0.18 的受限账号即使能向本域 guard 插入、更新，也会在自增 epoch 时因读取该列缺权报 1143。自检只证明实际授权符合模板，仍需逐池执行真实命令。只在事务外检查项目无法覆盖归档竞态。

**How to apply:** 复核 Sisyphus 修复分支的 deploy/mysql/runtime-grants.sql、backend/internal/modules/assets/queries/guard.sql 和 project_guard_mysql_test.go。仅向本域账号授予所需 epoch 列读取，保持 business_lines 只读。显式 RR 下先 INSERT SELECT 锁活动项目和本域互斥行，再读树快照。用双连接分别先归档、先写入，核对阻塞、提交和回滚。原生验证不能代替同核 PolarDB 隔离验证。

**归档并发反例（2026-12-21）**：本地 MySQL 8.0.18 上，客户端 250ms 超时返回后，排队的 autocommit UPDATE 仍在持锁事务释放后把项目改为 archived。验证写入先行时，改用隔离连接设置 innodb_lock_wait_timeout，断言服务端 1205 并回读 active，再单独测试归档先行，避免前一条排队语句污染后一组结果。

**单连接与归档排队（2026-12-21）**：原生 MySQL 8.0.18 上，事务内两个 goroutine 并发消费大结果集会交错使用同一连接，目录移动可稳定返回 500。按固定顺序读完并关闭上一结果集，复测双树大目录和并发互移。跨池也要看队列顺序。评审先持项目共享锁，归档排队请求排他锁，评审同步调用的另一个池再请求共享锁会等到 1205。用 performance_schema.data_lock_waits 确认归档已排队再发第三个请求。数据库看不到应用层同步等待，增大超时不能消除依赖。

**升级前检查（2026-12-21）**：MySQL 分条提交 DDL，残表即使形状正确也不能证明迁移完整。先逐字节核对发布目录和内嵌迁移链，再比对账本、全部预期表和索引，异常时在首条 DDL 前停止。回归入口见 Sisyphus 的 backend/internal/platform/db/project_guards_mysql_test.go 和 backend/internal/modules/assets/tree_http_guard_mysql_test.go。

**评审跨池断连验证（2026-12-21）**：同一项目的普通 Record 也会像归档一样排到两个共享锁之间。仅传递外层锁标记会在外层断连后失效，RR 快照无法证明当前仍持锁。保留 plans 自身的活动项目源锁，在任何计划写入前单独限制申请锁的时间，繁忙时让两个事务回滚并提示重试。验证时在专用空库的评审事务拿到项目锁后卡住 change_sync，观测普通写入进入等待，再放行评审。另在 plans 取锁后切断专用评审连接，确认外层已退出，归档仍须等待 plans 提交。两次提交之间的故障需按评估与选集核对孤立计划，项目已归档时不能假定重试会自动关联。入口见 Sisyphus 的 backend/internal/workflows/center_queue_mysql_test.go 与 center_handoff_mysql_test.go。

**套件目录与 JSON 夹具（2026-12-21）**：TestMySQLJSONBindingsAcrossAllModules 在两种 interpolateParams 下均报 CreateSuite invalid plan input 时，应先核查前置资源。历史夹具把同项目 manual_case 目录 ID 当成 suite 目录，尚未执行 JSON 绑定便被拒绝。保留错树拒绝对照，仅替换为同项目未删除的 suite 文件夹再执行原断言。旧错链可读，但保留原目录改名会失败。按项目和游标核对 suites.node_id 与 asset_nodes 的项目、树类型、节点类型及删除状态，缺行与越租户统一列为待核实，不自动改挂。入口见 Sisyphus 的 backend/internal/modules/plans/project_guard.go 和 backend/internal/bootstrap/mysql_integration_test.go。

**项目互斥表的主键与间隙锁（2026-12-21）**：Sisyphus 的结构门禁要求单列 id 主键。原生 MySQL 8.0.18 RR 下，给一项目一行的互斥表使用自增 id，按 business_line_id 二级唯一键冲突更新时，实测持有 PRIMARY 的 supremum X，另一个项目首次插入也等待。用 performance_schema.data_locks 与 data_lock_waits 核对被阻塞的索引、锁模式和记录。此类无独立生命周期的行可将项目数值同时赋给独立 id 主键与唯一业务线列，并用强制 CHECK 保证相等。回归须覆盖并发首建、错配的两种唯一键冲突、异项目首次写与同项目串行，不能只看结构报告。参考 backend/internal/platform/db/project_guards_mysql_test.go、backend/internal/modules/assets/project_guard_mysql_test.go。

## 发布后如何判断可以继续迁树

2026-12-21 的 [四池修复 #178](https://github.com/world-sim-dev/sisyphus/pull/178) 可按[生产发布作业](https://github.com/world-sim-dev/sisyphus/actions/runs/50767392013/job/156664287788)复核。受限池仍只读项目表，发布后首次获准的真实建目录请求通过，随后的独立查询核对了目录归属与用例总数。

**Why**　相同控制面镜像会跳过停写迁移。上一轮前端发布成功，或当前健康检查通过，都不能证明新运行池执行目录事务的结果。预检的 applied_migrations 表示升级前的账本位置。

**How to apply**　按[发布脚本](https://github.com/world-sim-dev/sisyphus/blob/fdaee1d05009227beffc1c39d133e684e0c6292e/scripts/release/deploy.sh)先核对合入提交、不可变镜像清单与部署环境，再检查升级前探针、迁移后四池精确授权回执、滚动状态和外部就绪响应。迁树前后翻完用例的游标页，对按 ID 排序的用例与标签组合计算摘要，另核对目录的父级和实际归属。由迁移负责人仅执行获批清单的首个业务动作，单独 GET 核对结果后再继续。遇到超时先查现状，避免重复创建。删除空目录出现 409 或 404 时，分别核查存量引用与父级路径，保留请求 ID，避免强删。

## 迁移文件没变，四池账号仍可能被重设

**Why**　2026-12-22 对比 [bc8b5bf7f 与 611a98854](https://github.com/world-sim-dev/sisyphus/compare/bc8b5bf7fb6d96b7c553bc5e2d41660db952f142...611a98854251d127f0508a5c65082b7cc866f933)，28 份上行迁移未变。[常规发布](https://github.com/world-sim-dev/sisyphus/blob/611a98854251d127f0508a5c65082b7cc866f933/.github/workflows/release.yml#L672)和[已有镜像部署](https://github.com/world-sim-dev/sisyphus/blob/611a98854251d127f0508a5c65082b7cc866f933/.github/workflows/deploy-existing.yml#L310)都调用 [deploy.sh](https://github.com/world-sim-dev/sisyphus/blob/611a98854251d127f0508a5c65082b7cc866f933/scripts/release/deploy.sh#L1069-L1144)。只有未强制迁移、控制面已部署、API 和 Worker 的镜像都匹配非空目标且副本数均为正，才跳过停写迁移。

**How to apply**　控制面镜像变更时，查实际作业是否进入迁移。[迁移入口](https://github.com/world-sim-dev/sisyphus/blob/611a98854251d127f0508a5c65082b7cc866f933/backend/internal/workflows/migrate_cli.go#L57-L93)在升级成功且有运行池口令时继续[配置四池](https://github.com/world-sim-dev/sisyphus/blob/611a98854251d127f0508a5c65082b7cc866f933/backend/internal/platform/db/runtime_provision.go#L67-L111)，已有账号也会重设认证、重授策略权限，发现额外授权时撤销并重新授权。[上次成功作业](https://github.com/world-sim-dev/sisyphus/actions/runs/50989676597/job/157419531989)的 `runtime_pools_ready: users=4 grants=exact` 只证明当次验收结果，不能据此断言发生过撤权或本次已执行。判断旧对象引用前先核实部署目标和库身份，再按全库范围核对引用。项目列表为空只说明当前查询没有可见项目，同名开发库不能代表生产库。
