---
name: openapi-client-queue-timeout-vs-task-state
type: pitfall
created: 2026-12-08
updated: 2026-12-08
tags: [sandai-platform, openapi, magi-2, zeus, queue, retry]
links: [inference-concurrency-dashboard-entrypoints]
---

# 开放平台调用方排队超时后的任务状态核验

**Why:** 调用方到达轮询等待上限时，已获任务 ID 的任务仍可能留在平台并继续派发。2026-12-08 17:25（北京时间）的国内生产样本中，按任务 ID 回读 34 条 MAGI-2：10 条成功、1 条执行中、23 条待处理。已派发的 11 条均在调用方标记排队超时后才派发。同一业务请求的首次调用与重试可以分别建单，两组的两次尝试均已成功。

**How to apply:** 用对应站点的任务详情逐条确认状态、模型和组织。再从 Zeus 按精确 `taskId` 对齐 `task_submitted` 与 `task_finished`，并与调用方的超时时间比较。原始请求和重试各保留独立任务 ID。`Pending` 与公开接口的 `queued` 可能存在差异，公开状态还需要核对派发尝试和未确认状态。容量、并发配额、平台侧过期时限需按任务归属另取证。 [开放平台任务管理](https://zeus-admin.sandaii.cn/tasks) · [上海 Zeus SLS](https://sls.console.aliyun.com/lognext/project/k8s-log-c9838d6fa878b43c59a6d37586f0c0747/logsearch/co_sandai_zeus_prod?slsRegion=cn-shanghai) · [公开状态映射](https://github.com/world-sim-dev/zeus/blob/338d36504de0c03654e92f60e6547df35a285816/modules/domain/src/main/java/co/sandai/zeus/domain/platform/generation/GenerationState.java#L19-L33)

## 2026-12-08 组织有效并发占满

17:29 北京时间，在国内生产管理台刷新同一批任务，组织并发覆盖值为空且有效值为 1。组织任务列表为 1 条执行中、41 条待处理，含原清单的 23 条待处理。相邻记录中，前一任务 17:24:02.491 成功，后一任务 17:24:02.670 提交 Athena。该样本等待的是 Zeus 的组织级执行槽位。配置与占用按事发时的管理台、组织任务列表和派发回执重查。 [组织配额](https://zeus-admin.sandaii.cn/organizations/876052659790853) · [派发前检查组织并发](https://github.com/world-sim-dev/zeus/blob/338d36504de0c03654e92f60e6547df35a285816/modules/domain/src/main/java/co/sandai/zeus/domain/task/dispatch/TaskDispatchWorker.java#L72-L79)
