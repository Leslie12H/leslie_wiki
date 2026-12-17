---
name: sisyphus-review-delivery-and-approval-concurrency-verification
type: pitfall
created: 2026-12-17
updated: 2026-12-17
tags: [sisyphus, mysql, concurrency, locking, grants, notifications, regression]
links: [sisyphus, sisyphus-verdict-and-close-transaction-evidence, sisyphus-project-isolation-and-historical-evidence, sisyphus-scenario-archive-and-runtime-observation-verification]
---

# Sisyphus 审查实际投递、批准并发删除锁序与最小列读授权

**Why:** 2026-12-17 的历史代码离线回放与并发复核揭示了三类容易掩盖缺陷的验收盲区：

1. **HTTP 202 与旧断言通过不等于实际投递：** 同一事件进入 Webhook 后，接口返回 202、数据库落记录且旧检查通过，但实际状态可能是 `skipped/skipped` 且零主卡发出；此外，若线程子回复未严格绑定实际返回的主卡 ID，业务会落为 `completed/failed`。
2. **事务外预读无法确定批准与并发软删的先后：** 若批准引用运行证据时只在写事务外预读，读完后至批准落盘前被并发软删，审批仍会返回 200 生效，留下“已批准却引用已删除运行”的矛盾状态。
3. **四池受限连接下原子性与权限最小化须同时满足：** 批准锁定与场景持久化必须在**同一个资产写事务**内完成，不能换连接池另开事务；但资产写池默认无运行表读权，需要最小列读授权而不是放开整表读权或写权。

**How to apply:**

1. **用逐字节相同事件对照核验审查通知实际投递：**
   - 在独立 MySQL 与白名单回环桩上，经真实 HTTP 路由与真实定时处理循环（`ProcessDueTasks` 的 `start` → `poll` → `send`）对历史旧版（如 `a86d0e77`）与修复版（如 `d092a5cb`）执行三组对照：① 旧版配旧检查（复现“202 且旧检查通过但实得 `skipped/skipped`、零主卡”）；② 旧版配强化检查（断言 `completed/sent` 并捕获 `skipped` 失败）；③ 修复版配强化检查（经实际处理到达 `completed/sent`）。
   - 独立回读数据库中的项目、绑定、通知、运行、收件者、主卡 UUID 及按收件请求原文哈希生成的消息 ID，确认主卡包含运行链接与审查标记、线程子回复准确引用返回的主卡 ID，且同事件重放仍只产生一条记录、一张主卡与一条子回复。回环桩仅放行匹配实际主卡 ID 的子路径，避免固定路径误报或漏报。
   - 将三组真实封存结果依次入库后，核对场景比较缺口为空，且换场景、换案例的草稿请求均返回 409。
2. **在真实 SQL 同库核验批准与并发软删的同事务定序：**
   - 内存库不模拟 SQL 行锁，须在真实 SQL 同库且满足运行号唯一不可重用的前提下执行。
   - 资产写事务先按版本争用场景，再将**同一事务**传入运行锁接口（`runs.LockEvidenceRuns` / `LockScenarioRuns`），按固定运行号顺序以全局唯一键逐个 `FOR SHARE`，核对项目、精确运行号与未删除状态，直至事务提交或回滚才释放，并在获锁后再检查建议到期时间；失败不返回伪生效结果，锁超时（1205）与死锁（1213）回滚后按 409 处理，不在旧读上自动重试。
   - 必测五类并发反例：① **读后软删**（单条与多条证据）：读完证据后注入软删，审批返回 409，草稿、历史与场景版本不变且撤销成功；② **锁后软删竞态**：在批准持锁后启动软删，实查 `performance_schema` 等待关系再放行审批，软删随后完成后另开连接读到批准生效且版本递增、仍可撤销（保护先后顺序，批准后仍允许软删，不撤改存量历史）；③ **双审批并发**：同过预读仅一例生效；④ **反序请求加 `NOWAIT`**：证明按固定运行号顺序加锁；⑤ **真实 InnoDB 死锁环路**：增加阻塞方权重使审批成为牺牲者（不同主机需核对实际回滚方），确认 409、草稿不变且再批成功。
3. **核验受限四池的最小列读授权与集成接点：**
   - 单条与多条证据批准均传入同一资产写事务，**禁止换池另开事务**。
   - 仅向资产写池补充 `runs` 表 `(business_line_id, run_no, deleted_at)` 三列 `SELECT`，经授权生成器重建签名与精确授权断言，保留严格授权校验。用独立临时受限账号实测：授权前原锁 SQL 被拒；授予三列 `SELECT` 后原锁 SQL 成功；而查 `id`、全行、执行计划、尝试表以及对运行表的增删改均被拒绝。
   - 合入集成时，在已有场景持久化事务（`persistScenario`）的生效分支落决定前经 `scenario_results.go` 接入锁接口；若授权模板有新变动，仅移植此三列授权并重跑生成器，不覆盖其他变更、不移植旧分支对知识表的更新、不授予额外写权。
4. **已证明范围与未证项：**
   - 2026-12-17 的离线回放与审批并发复核基于基准 `c2ac3f2f0e029744e78ab6c4113b759271cb1264`、历史提交 `a86d0e77` / `d092a5cb`、并发候选子提交 `19ef70185dbe5dd91ad672d637435ba46d5969cd` 及四池提交 `d12bbc40ac33ad8b18c22a34ddbc0c6e487a6587` 的只读对照，在独立 MySQL 与回环桩完成。
   - **仅证明本地受控样本与独立候选逻辑，绝不代表已合入、现场投递或生产生效；** 单样本不可推断线上投递率或覆盖率，未验证真实外部系统（GitHub/Maxwell/飞书）、完整四池应用联调、全量 CI、执行明细全表锁或其他域对历史行的任意篡改。

## 查证入口

- 源码与接点指针（以目标分支/PR 为准）：`runs.LockEvidenceRuns`、`LockScenarioRuns`、`persistScenario`、`scenario_results.go`、`runtime_grants.go`。
- 相关页面：[Sisyphus 平台](../README.md) · [手工记录与地区结单的事务边界](verdict-and-close-transaction-evidence.md) · [项目隔离与历史证据验证](project-isolation-and-historical-evidence.md) · [场景归档约束与三路运行时观测核验](scenario-archive-and-runtime-observation-verification.md) · [决策记录](https://j0yswlgboxz.feishu.cn/wiki/PXQFwEsrriUH0gkCJwzclxrTn2f)。
