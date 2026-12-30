---
name: sisyphus-scheduled-dispatch-verification
type: pitfall
created: 2026-12-26
updated: 2026-12-31
tags: [sisyphus, schedule, runner]
links: [sisyphus, sisyphus-repository-name-breaks-suite-dispatch]
---

# Sisyphus 定时派发后，如何确认任务实际执行

**Why:** 派发回执、可见运行和测试请求分别回答计划是否触发、平台是否创建运行、测试实际访问了哪里。回执可能在创建后批量更新，按更新时间统计会把旧派发算进新窗口。当前配置只能说明现在能否完成解析，历史失败原因还需要当时的配置和日志。

**How to apply:** 只读核查，执行状态或请求目标未查清时不要直接重放任务。

1. 固定项目、时区和左闭右开的时间窗。按回执创建时间筛选，逐页沿游标读到窗口末端，按回执 ID 去重。检查每页尾条与下一页首条是否衔接，再用游标回查窗口首尾及相邻记录，确认没有漏页或越界。
2. 分页查全项目可见运行，用项目 ID 和回执原运行号关联。旧号直接按原值查，只有适用版本的回执才用 `TriggerRunNo` 交叉验证。列表未命中时再查详情，即使返回 404 也只记为未找到可见运行，仍可能有软删除。
3. `leased` 无法证明租约仍有效或作业正在执行。HTTP 201 后继续查对应运行的尝试记录。只有 `queued` 就记为已创建、排队中。用 Worker 心跳和日志核实是否启动，用用例结果和报告核实实际执行及完成范围。
4. 按计划 ID 分开核查，同一套件可被多个计划引用。沿计划、套件和运行核对执行池与解析后的环境 ID。查测试仓库 ID 是否指向项目内启用的仓库，ID 未绑定时核对 `runner_spec` 中的名称能否[匹配内部仓库名](repository-name-breaks-suite-dispatch.md)。计划名和环境覆盖字段只作线索，最终用对应尝试的请求日志确认目标主机与路径。缺少真实请求证据时标为目标未核实。

复验入口见 Orca 事项 173 和 Sisyphus 验收提交 `bb20ba5d997c296498075691902ee01495c75e09`，重点对照运行号生成、创建运行前的仓库解析和运行可见性过滤。

## 创建前如何只读核对套件和定时计划

**Why:** 2026-12-27 核对 `70a7abda` 时，创建计划的 HTTP 请求没有 `enabled` 字段，服务固定启用。传入 `enabled=false` 无法让计划以停用状态创建，后续暂停前已有触发窗口。不要在在线或共享实例先建再停。需要验证初始停用时，仅在隔离夹具中预置停用记录并回读。

**How to apply:** 对照创建契约、更新逻辑与已有记录，源码指针除特别注明外均相对 `backend/internal/modules/plans/`。

1. 创建用 `filter`，PATCH 与兼容回读用 `filter_overrides`。计划 PATCH 不能更换 `target_id` 或 `suite_id`，覆盖项按键合并，省略或传空不能删除旧键，顶层 `env_name` 最后覆盖同名键。按 ID 核对目标、环境和完整键集。见 `types.go:339–350`、`http_triggers.go:171–222`、`trigger_service.go:76–80`、`http_triggers_v19.go:70–118`、`store_sql_triggers.go:83–99`。
2. 套件 PATCH 继承仓库、默认环境、变更标志和 `runner_spec`。更新 `case_items` 可派生节点，不能保证清除旧目录和额外参数。GET 顶层 `default_command` 可能由目录、节点或默认 pytest 合成。查 `runner_spec.default_command` 原值、选点参数和已有 Job 的最终命令。见 `http.go:278`、`http_suites_compat.go:22–114`。
3. 手工运行直接调用 `ExecuteSuiteRun`，触发器运行入口走 webhook，均不能证明 cron 到期逻辑。单独核对计划绑定、覆盖传递及同一时隙去重证据。缺证据时标为定时未验证。见 `backend/internal/workflows/http.go:169–188`、`http_triggers.go:37–38`、`trigger_service.go:230–235,335–360`。

## 旧版 bb20ba5d 回执已领取，更新时间变化却没有运行

**Why:** 上述版本在仓库 ID 为 0 且旧名非空时，按名称精确查找项目内启用的仓库。未命中会在领取回执后、创建运行前返回 `ErrNotFound`，定时调用方忽略该错误。后续对账仍可刷新 `updated_at`，但不会因此创建运行。

**How to apply:** 先查当时的仓库名、大小写和启用状态。2026-12-26 独立临时 MySQL 对照中，仓库不存在、已停用或仅大小写不同均复现，同名且启用则能创建运行。ID 为 0 且名称为空会跳过这层查找，不能仅凭零 ID 判错，也不能据此归因全部历史事件。复验见上述提交的 `backend/internal/workflows/run_dispatch.go:158–174` 和 `backend/internal/modules/plans/trigger_service.go:374–377`。

## 旧版 bb20ba5d 仓库解析通过后，如何判断封存是否超限

**Why:** 在 `bb20ba5d997c296498075691902ee01495c75e09`，`sealSuiteSubmission` 在 `persistRun` 和 `StageSecret` 之前检查封存内容，定时提交超过 65,000 字节即被拒绝。最终入库的 JSON 大小不能代替这一步的字节数。若仓库解析已拦截派发，就不能将后续上限列为该次失败原因。

**How to apply:** 以实际冻结的节点集合为准，回退选择改变节点时重新计算。核对计划是否保留原节点数组，Job 是否又内联了拼接后的节点和命令。按封存时的序列化方式计入各副本及 Base64 编码膨胀。已知部分的大小下限超过阈值即可判定该输入进入封存必然超限，低于或等于阈值时仍需核算完整内容。复验见 `runs/service.go:128–133`、`runs/suite_submission.go:50`，沿 `workflows/run_dispatch.go`、`k8s/job_builder.go` 和 `worker_dispatch.go` 核对各副本。

## 创建运行成功后，派发更新仍可能超限

**Why:** Go 紧凑 JSON 的字节数无法预测 MySQL 规范化文本的大小。内联私密内容替换为引用后要重新计量，派发时补写字段还会增加字节数。首次写入成功只说明当时满足数据库约束。

**How to apply:** 在隔离库核实 `ck_runs_execution_plan_json_utf8` 已启用及其上限。记录 Go 编码长度，用 `SELECT OCTET_LENGTH(CAST(CAST(? AS JSON) AS CHAR CHARACTER SET utf8mb4))` 分别测量替换引用后和补齐派发字段后的完整计划，再按真实表约束验证插入和更新。

2026-12-27，Sisyphus PR #217 审查使用的 MySQL Community 8.0.18 隔离实测（244 节点合成样本，单位为字节）：换成 46 字节私密引用后，Go 紧凑值为 33,736，MySQL 规范化后为 34,016。另一直接写库的临界样本从 64,999 增至 65,279，插入成功，但会被下述新版应用预检拒绝。分别补齐相同的四项派发字段，常规 36 字节 UUID 得到 65,472，更新通过。契约上限 128 字节 UID 得到 65,656，超过 65,535，更新报 3819。该对照仅说明夹具边界，不能推断生产发生过同类失败。

## PR #217 合入后，区分拒绝和提交结果未知

截至北京时间 2026-12-27 01:05，[PR #217](https://github.com/world-sim-dev/sisyphus/pull/217) 经隔离 MySQL 8.0.18 四权限池独审及全量检查（11/11）后合入 `70a7abda906d151855888a65f6d0ef9472184295`，尚未发布到生产。

**Why:** 新版将封存的提交和覆盖项以私密引用写入计划，旧版内联字节下限不能直接用于新版。提交丢失应答时运行可能已创建，误判失败后重发可能重复执行。

**How to apply:** 先核实部署版本。新版按替换引用后的 MySQL 规范化大小检查 65,000 字节上限，再核对派发补写。确定未提交的拒绝在历史接口查 `state=failed`，核对回执 `completed`、422/503 和 `Result.Code`。提交丢应答或同号冲突返回 `ErrDispatchUnknown` 时保留 `leased`，按原运行号对账，不重发。独审版本 `997d278a` 的复验入口为 `TestScheduleRejectionMySQL`、`TestScheduledPlanBoundsAndLostAck` 和 `TestScheduleLargeSuiteMySQL`。

## 不运行用例，如何核对普通定时的 pytest 收集范围

**Why:** 在 `bb20ba5d`、`e6be5106`、`70a7abda`，普通定时不会自动把页面清单转成 pytest 目标。若没有位置目标或其他筛选，pytest 可能从检出目录默认发现用例。静态检查只能界定候选范围。

**How to apply:** 只读核对以下三处，不调用 pytest 收集或试跑。

1. 从 `backend/internal/workflows/` 的 `trigger_reconciliation.go`、`run_dispatch.go`、`suite_selection.go` 追踪修订回退后的最终节点。按 `backend/internal/integrations/k8s/attempt_job.go` 的 `runnerCommandJSON` 还原命令、额外参数、标记、节点或备用目录。仅有分隔符不会限制收集，`job_builder.go` 的节点环境变量也不会再筛一次。
2. 在 `runner/sisyphus_runner/` 对照 `cli.py`、`repository.py`、`command.py`，确认实际仓库、修订和检出范围。Runner 将检出目录作为子进程工作目录。按该目录检查 pytest 配置、继承参数、外部插件和仓内收集钩子，缺少实际检出证据时注明假设。
3. 沿 `pytest_command.py` 检查插件启用条件。`pytest_allure_plugin.py` 和 `pytest_telemetry_plugin.py` 只负责报告和遥测。`ci_command.py`、`ci_pytest_plugin.py` 的冻结清单校验仅在 CI 路径收集后生效，套件并发设置不能证明普通定时启用了该校验。

## 2026-12-27 如何核对批准范围与完整 pytest 节点

**Why:** 在 Sisyphus `a5b94978`，裸函数名只用于定位源码。扫描记录完整的 `item.nodeid`，去掉参数后缀会改变成员哈希。见 `runner/sisyphus_runner/case_collection.py:41,70` 和 `backend/internal/modules/assets/execution_revision.go:71–84`。

**How to apply:** 固定成功且完整的扫描修订及提交，对每个批准的完整标识原样计算 SHA-256，核对该修订的 `case_scan_members.nodeid_hash`。扫描全集可含其他节点。成员未命中时，非空默认命令分支返回 `ErrInvalid`，空命令分支可能回退到 `SelectVersion`，须重新核对最终选择。见 `backend/internal/workflows/suite_selection.go:49–53`。

精确选点时，将批准清单、派发节点、最终命令中的位置目标和测试体执行前实际收集的节点按顺序逐项比对，保留所有参数后缀并核对重复次数。空选、增删或展开差异均停止放行。合成参数只能验证命令拼接。本次仅静态复核，未实际收集或执行。

## 2026-12-27 隔离复验同窗去重与跨窗互斥

**Why:** Sisyphus `a5b94978` 的普通 cron → suite 派发键含计划 ID 和到期秒。同窗复查沿用原键，下一时隙生成新键。即使回读策略为 `skip`，同窗去重也不能证明跨窗账号独占。见 `backend/internal/modules/plans/trigger_service.go` 的 `TriggerDueCronPolicies` 和 `trigger_dispatch.go` 的 `dispatchTriggerRun`、`TriggerRunNo`。

**How to apply:** 在隔离库显式设置并回读 `skip`、启用状态、目标、环境、时区和节拍。首窗按回执原号关联运行、尝试和假端收件。一组保持运行和尝试均为 `queued`，另一组用 `IngestEvent` 置为 `running` 后再用 `IngestHeartbeat` 模拟心跳，心跳本身不切换状态。只推进调度入参到下一时隙，前后按原号确认旧尝试仍未终态，再核对新键、新运行号、独立尝试和假端新增收件。

两项候选各覆盖两种前轮状态，4/4 组合均新增一次派发，新尝试均为各自运行的第 1 次。8 次同窗复查和停用回读后的 4 个到期窗均零新增。该合成反例只验证派发到假端，未启动 Runner，不能推断线上并行。要求串行时另核跨窗互斥、前轮终态和清理结果。

## 2026-12-27 如何识别 pytest 收集不完整

**Why:** 早期钩子看到的节点还可能被筛除，最终列表也可能只包含收集成功的部分。

**How to apply:** 在隔离的空函数样本上用 `--collect-only`，按最终 `session.items` 核对非空批准清单，同时要求收集错误数为零、会话退出状态和进程退出码均为零。两个反例均应拒绝：早期命中 1 项，经 `-k` 筛选后剩 0 项，退出码为 5；最终 1 项与批准列表一致，但另有 1 个收集错误，退出码为 2。这是隔离复验自行增加的检查，不能据此认定平台自带拦截或业务用例已执行。

## 2026-12-31 普通计划恢复时，队首有进展，队尾为何一直等

**Why:** 若每轮按相同顺序取首页，再由应用逐项拒绝，拒绝项仍符合下轮查询条件。以 `LIMIT 3` 为例，依次放入队首回执、三个拒绝项、普通项和已有失败回执。队首回执处理完后，三个拒绝项恰好占满首页。只要顺序和资格不变，重复轮询就始终看不到最后两项，连已有结果也无法对账。

**How to apply:** 在隔离夹具中固定排序，逐轮分别记录普通项的派发截获次数和已有回执的核对结果，同时确认拒绝项未被改写。

1. **短队列对照。** 将示例中的页长和拒绝项数同时改为 25，另设独立项目放可处理项。基线中队首回执和另一项目均正常，只有同项目尾部普通项和失败回执未处理。修订版两者均可达，25 个拒绝项保持原样。
2. **长队列与回卷。** 用 101 个同时间的拒绝项检验同值排序下是否漏项。修订版第 5 页触及普通项和回执，第 6 页回到新插入、排序更早的项。另一个项目逐轮累计处理 25、26、26 项，核对其进度独立且末轮没有重复处理。
3. **分开验证重启和并发。** 内存游标随进程重启归零。另测翻页中途重启，观察从首页重扫后能否再次到达队尾。报告只验证了两个服务实例按指定顺序重叠进入时仅截获一次派发。多线程竞态检测、跨进程并发争抢和真实 Runner 执行需分别验证。隔离结果不能证明线上存在积压或排除竞态。
4. **分开核算返回量和扫描量。** 隔离查询计划显示索引范围扫描，无额外排序。`LIMIT 25` 只限制返回候选数，范围内混入大量需过滤的手工项或部署项时，数据库可能检查更多行。比较不同混入比例下的实际检查行数和返回行数，不能用执行计划估算值代替实测。
