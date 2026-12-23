---
name: sealed-plan-manual-round
type: pitfall
created: 2026-12-23
updated: 2026-12-23
tags: [sisyphus, plans, mysql, acceptance]
links: [manual-plan-live-projection, sisyphus-verdict-and-close-transaction-evidence, github-receipt-and-deployment-evidence]
---

# 封版后按执行轮次记录手工结果

2026-12-23 在隔离 MySQL 8.0.18 的四个运行账号下，用 VidMuse Blog #440 到 #441 的变更做本地回放。Orca 任务 136 的 e3675 记录审查和选例，e3677 保留执行截图、报告与脱敏关联表。GitHub 回调和读取使用本地夹具，文章和链接由浏览器实际打开。该次范围只有两条手工用例。

**Why**　计划封版后，原有的编辑检查会把提交执行结果也挡住。首轮返回 409。改为检查执行成员后，对只允许读取和按列插入的执行头使用排他锁又触发了 1142。若只用有管理权限的数据库账号测，容易漏掉这一层。最后沿用同一执行，核对两条判定与两条事件，报告显示两条都通过，封版时间、定义快照和备注摘要未变。

**How to apply**　先记录项目、计划、执行、计划项和当前用户权限，保留一次真实提交的状态，失败后查落库再继续。检查以下入口。

1. 查 `backend/internal/modules/plans/project_guard.go`、`service.go` 和 `execution_sql.go`。核对执行创建和判定都先取得同一个项目写守卫，且在首次一致性读取前取得相容的计划锁。只有这些条件成立时，才可在该事务里普通读取不可变的执行头。保留可变成员的锁、授权及同轮检查，不能为调通流程给账号加权。
2. 查 `manual_verdict.go` 和 `execution_history.go`。旧链接缺轮次时让用户明确选择。多条判定共用选择前，须由服务端证实它们属于同一轮且都是待办手工成员。执行事件通过判定号关联手工历史，不能只读事件的结果列。
3. 将执行回执、明细和报告中的分子分母逐一对照。查看 `http_plan_reports.go` 与 `http_compat.go`，区分计划门槛、报告阈值和实测通过率。保留旧快照的差异，检查新报告是否从同一计划取值。在本地观察到提交成功之后，生产接入、自动化执行和通知送达仍须分别取证。

相关说明见[未封版计划的实时投影](manual-plan-live-projection.md)与[部署依据的选取](github-receipt-and-deployment-evidence.md)。

## 报告保存与查询的错误语义

**Why**　2026-12-23 用已关闭的隔离 SQL 连接复现，写入失败时创建接口返回 201，列表查询失败返回空数组，详情、更新和删除把不可用误判成 404。正常数据库里能读到一次报告，无法排除这些异常分支。此次问题来自隔离实验，未在生产制造故障。

**How**　先核对创建响应中的有效报告 ID，再按同项目回读详情，将报告快照和执行成员、判定历史对齐。读取失败时明确提示不可用，区分无记录与未取得数据。更新影响零行时回读同一条，分清同值、冲突和已删除。最小复现和修复见 [报告错误处理与回归](https://github.com/world-sim-dev/sisyphus/commit/f4bd234ba4239c98bbf2663382613164b6e27623)，业务原件见 Orca 118 的 e3696。
