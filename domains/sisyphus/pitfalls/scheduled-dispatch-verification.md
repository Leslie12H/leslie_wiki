---
name: sisyphus-scheduled-dispatch-verification
type: pitfall
created: 2026-12-26
updated: 2026-12-26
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

## 回执已领取，更新时间变化却没有运行

**Why:** 上述版本在仓库 ID 为 0 且旧名非空时，按名称精确查找项目内启用的仓库。未命中会在领取回执后、创建运行前返回 `ErrNotFound`，定时调用方忽略该错误。后续对账仍可刷新 `updated_at`，但不会因此创建运行。

**How to apply:** 先查当时的仓库名、大小写和启用状态。2026-12-26 独立临时 MySQL 对照中，仓库不存在、已停用或仅大小写不同均复现，同名且启用则能创建运行。ID 为 0 且名称为空会跳过这层查找，不能仅凭零 ID 判错，也不能据此归因全部历史事件。复验见上述提交的 `backend/internal/workflows/run_dispatch.go:158–174` 和 `backend/internal/modules/plans/trigger_service.go:374–377`。

## 仓库解析通过后，如何判断封存是否超限

**Why:** 在 `bb20ba5d997c296498075691902ee01495c75e09`，`sealSuiteSubmission` 在 `persistRun` 和 `StageSecret` 之前检查封存内容，定时提交超过 65,000 字节即被拒绝。最终入库的 JSON 大小不能代替这一步的字节数。若仓库解析已拦截派发，就不能将后续上限列为该次失败原因。

**How to apply:** 以实际冻结的节点集合为准，回退选择改变节点时重新计算。核对计划是否保留原节点数组，Job 是否又内联了拼接后的节点和命令。按封存时的序列化方式计入各副本及 Base64 编码膨胀。已知部分的大小下限超过阈值即可判定该输入进入封存必然超限，低于或等于阈值时仍需核算完整内容。复验见 `runs/service.go:128–133`、`runs/suite_submission.go:50`，沿 `workflows/run_dispatch.go`、`k8s/job_builder.go` 和 `worker_dispatch.go` 核对各副本。
