---
name: sisyphus-queued-runs-utc-lifecycle-and-log-integrity
type: pitfall
created: 2026-12-17
updated: 2026-12-31
tags: [sisyphus, utc, runner, k8s, log-archive, observability]
links: [sisyphus, sisyphus-schema-cleanup-ledger-and-json-checks, sisyphus-run-notification-utc, runner-job-checkout-and-scan-attempt, plan-execution-receipt-verification]
---

# Sisyphus 列表等待分层核对与日志归档完整性

**Why:** 2026-12-17 的执行列表核查与隔离复测显示，“列表空页/缺新记录/长期等待”以及“日志显示已归档”往往混杂多层独立问题：

1. **UI 分页筛选与 UTC 时间窗各自独立于执行队列：**
   - 列表仅加载首页并在已加载切片内筛选时，落在后续页的记录会表现为空页；计划列表汇总双轨计数与手工详情行数、无测试/无报告的扫描记录也各有独立口径，不能据此推断重复导入或自动化执行成功。
   - MySQL `DATETIME(6)` 不带时区；当驱动按 UTC 解释而服务端未强制会话时区、且写入依赖 `CURRENT_TIMESTAMP(6)` 时，非 UTC 会话写入的记录会在 UTC 相对时间窗中隐身。
2. **界面等待不等于未启动，基础设施退出也不等于用例失败：**
   - 依赖健康检查通过（进程/数据库/缓存就绪）无法证明调度、Runner、报告和回调正常。
   - Pod 可能已经启动并以非零退出码结束、Job 已达到失败上限，但由于容器在心跳前异常退出或未产生有效回调，界面仍停留在等待态。同一 Pod/Job 会产生多条状态审计事件，直接计数会失真；镜像摘要不能混同于 Git 提交；未读取批量配置来源时，也不能仅凭显式变量名推定容器内全部环境变量。
   - **准备期基础设施失败与正式测试轮次分属不同阶段：** 例如测试环境 Git CA 权限异常导致退出码 128、尚未进入 pytest 的运行，不能混入正式用例对照统计（如版本陈旧失败退出码 1、复验通过退出码 0），否则会扭曲用例结果。
3. **日志镜像/归档若无前置完整预期，会把残片误报为完整；且日志流关闭与完整原件可下载是两个独立事实：**
   - 瞬时日志流重启丢段后，若归档只在落盘时读取当下剩余分片，或对缺少预期字段的旧任务只在空流分支报错、校验时跳过未填预期，非空残片会被误标为已验证完成；附件或日志超过单页查询上限时，缺少唯一防重与精确查询也会引起漏查或重复入队。
   - **日志流关闭 ≠ 完整原件缺失：** 默认关闭实时日志流时，页面提示暂无流式日志，但执行结束后的完整日志原件（如 `runner.log`）与 JUnit 产物仍可归档并经 API 下载；反之，前端可见实时流也不能替代完整原件下载与摘要一致性核对。

**How to apply:**

1. **先拆 UI 分页与 UTC 写读路径：**
   - 核对列表问题时区分跨页全量加载与当前页前端筛选，分开核对计划双轨汇总、详情明细与扫描状态。
   - 验收 UTC 写入必须经真实服务入口（不用绕过应用的裸 SQL 探针），在隔离 MySQL 下对独立连接池（创建、触发、回调、查询）与多种会话时区分别验证首次连接、连接复用与空闲重连，确认 Run 与 Attempt 统一写入数据库 `UTC_TIMESTAMP(6)`（回调与心跳保持 UTC 且不改写 `created_at`），并覆验相对时间窗与跨年微秒边界。缺少可靠时区来源的历史行不得猜测或批量平移。
2. **分层对账 Pod 启动、实际退出、Job 终态与回调：**
   - 按唯一执行编号与尝试轮次对四层集合分别去重比对：① 列表等待记录；② Pod `Started` 事件；③ 容器实际退出状态与退出码；④ Job 终态失败条件（核对对象类型、Job 名、UID、重试上限）及 Runner 回调回执。
   - 对照 Pod 实际规格（只读根文件系统、可写工作/产物目录挂载、重启策略、显式变量与批量来源）与首轮启动时间线，避免把早于某次运维变更启动的失败归因于后续操作。
   - **准备期失败须单列核对：** 准备期基础设施失败（如 Git 鉴权或 CA 权限退出码 128、未运行测试体）不计入正式对照轮次，但在 K8s 回读中仍须按 Job 名与 UID 匹配 Pod `ownerReference`、确认唯一 Pod 与零重试策略，单列退出码、Job 终态及完整镜像摘要。
   - **缺容器错误栈不得断言唯一原因：** 未取得逐条容器标准错误、首个异常栈或回调访问回执时，不得把某单一配置缺口或代码路径定为整批失败的唯一原因。独立于回调补记 Job 基础设施失败时，只对身份、轮次与实际 UID 匹配且确已失败的任务记账，保留首个业务终态，不因资源已回收、查询失败或超时自动重派。
3. **验证日志镜像、日志流开关与完整原件的可证完整性：**
   - 在瞬时源丢失前记录不可变的完整预期（条数、序号范围、序列摘要与内容摘要）；回读与镜像下载时解压逐行校验摘要，覆盖部分恢复、同条数改文、已归档对象损坏、超页查询与重复入队防重，并禁止覆盖已冻结原件。
   - **默认关流与启用日志流分组对照：** ① 默认关流时，分别确认页面提示暂无流式日志、同时经 API 下载完整日志与 JUnit 原件、逐件比对摘要且重启后仍可读；② 启用日志流时，确认页面可见实时用例名与测试结果、归档指针关联压缩归档且重启后可读，并同样核对完整原件下载。
   - 必测两类防误报反例：① **旧载荷缺预期字段但流非空**，应将无法证明完整的旧任务单列待核验，不能凭残片确认完成；② **首次摘要/入队前瞬时流已丢段**，需在源丢失前持久记录可信范围/条数/摘要或由上游提供可验证完整清单，避免预期被冻结在残缺值。
4. **严禁把合成验证当上线：** 隔离 MySQL、单节点 K3s 受控集群（如 2026-12-17 基于 Runner 候选提交 `aa06800b` 与本地受控 Git/对象接口的对照）、模拟调度、回环 HTTP 与内存流/内存对象存储的通过结果，只代表受控分支条件下的逻辑验证，不能替代同版迁移、跨项目、Job 无法回调、过期清理后下载、Redis 缺失、真实消息队列/对象存储及线上完整镜像验收，也不代表已合入或线上状态。

## 2026-12-31 原件重试与撤权（虚构示例）

对象写入、登记和下载权限可以各自变化。固定同一授权和尝试，在日志槽核对三次重试：完成前再次预留应冲突，重复写入 `AB` 应成功，重复完成应返回原编号且只有一行登记。改写同长的 `AC` 应冲突，再读仍为 `AB`，登记仍为一行。

另用空槽对照。静态上限为 8 字节时验 8 字节可读回、9 字节在事务前被拒。把持久化单槽额度降至 4 字节，验 4 字节可读回、5 字节在事务内被拒。两次拒绝均核对对象调用为零。

再让日志已登记、报告因缺对象而完成失败。补写报告后撤权，核对对象仍在、再次完成被拒、报告登记仍为零行。用无权身份访问两件原件及旧下载入口，检查响应不泄露内容或存储地址。隔离内存对象只能验证控制逻辑，不能证明云存储行为。

## 查证入口

- 文档与源码路径（以目标分支/PR 为准）：`docs/architecture/data-architecture-v3.md`、`backend/internal/modules/runs/queries/runs.sql`、`backend/internal/modules/runs/service.go`、`backend/internal/modules/runs/log_archive_outbox.go`、`backend/internal/modules/runs/log_archive_verify.go`、`backend/internal/modules/runs/log_archive_worker.go`、`backend/internal/workflows/run_dispatch.go`、`backend/internal/workflows/trigger_reconciliation.go`、`backend/internal/integrations/k8s/job_builder.go`、`runner/sisyphus_runner/cli.py`。
- 现有作业与文档指针：[发布作业参考 1](https://github.com/world-sim-dev/sisyphus/actions/runs/49525331741/job/152480454414)、[发布作业参考 2](https://github.com/world-sim-dev/sisyphus/actions/runs/49731327849/job/153209048271)、[Sisyphus 平台](../README.md)、[运行通知的 UTC 到期时间与独立读回](run-notification-utc.md)、[Runner Job 的 checkout 与采集重试](runner-job-checkout-and-scan-attempt.md)、[计划执行的跨实例验收](plan-execution-receipt-verification.md)。
