---
name: sisyphus-musi-test-schedule-cleanup
type: pitfall
created: 2026-11-26
updated: 2026-12-27
tags: [sisyphus, vidmuse, musi, fixture, schedule]
links: [sisyphus, vidmuse-testing, sisyphus-musi-sandbox-jwt-renewal-rejected]
---

# Musi 测试排程残留阻断后续巡检

**Why:** 2026-11-26 北京时间 10:30 的 [Musi Run](https://sisyphus.sandaii.cn/#/projects/1/execution/runs/RUN-20261126-0007) 中，编辑排程用例在 teardown 报清理失败。同一排程 ID 出现在 [16:30 Run](https://sisyphus.sandaii.cn/#/projects/1/execution/runs/RUN-20261126-0020) 的 33 条 setup 错误中。Runner 记录显示，该启用任务计划于 16:44 触发，落在共享 fixture 每次检查的 15 分钟窗口内，33 个用例均未进入测试主体。10:30 Run 的另一排程用例记录创建接口返回 HTTP 503，编辑用例的清理错误仅记录异常类型，无法据此判定是 DELETE 失败还是读回失败。

**How to apply:** 先看失败阶段和共享 fixture。遇到 `Account schedule … can interfere with acceptance`，按排程 ID 对照此前用例的 teardown，再回查测试账号归属、排程状态和 `nextRunAt`。修复入口是 [Musi 数据清理](https://github.com/world-sim-dev/vidmuse_test/blob/main/tests/ui/helpers/musi_data.py)，只处理本轮登记的测试资源。删除回执不明时先读回同一资源，核对已不存在后结束，对可恢复失败做有界重试。创建请求结果不明时按本轮标记找已接受的资源，避免重复创建。核对 [Zeus PA 排程接口](https://github.com/world-sim-dev/vidmuse-zeus/blob/main/docs/specs/zeus/pa/schedules.md) 的归属和读回契约。回归需分别确认清理后的详情 404、后续真实 Run 进入测试主体和业务用例终态。历史测试排程的处置应单独确认账号归属、测试 ID 和当前状态。


## 2026-12-10 同一账号排程复发

**Why:** 11 月 26 日 10:30 的清理失败卡和 16:30 的 setup 失败卡，以及 12 月 10 日 16:30 的 Runner 原始日志，都指向同一个排程 `01a215bd-35f1-7560-a826-da7eb6d85554`。12 月 10 日该排程处于启用状态，`nextRunAt` 为北京时间 16:44，落进 `musi_data` 的 15 分钟保护窗口。`RUN-20261210-0023` 的 33 条均在 setup 被拦住。当天 15:30 的 Musi Run `RUN-20261210-0020` 有 32 条通过和 1 条跳过，说明仅看单轮通过会漏掉后续排程窗口的影响。[历史清理失败卡](https://applink.feishu.cn/client/chat/open?openChatId=oc_988e428a32f78777c21da4509293e00b&position=588) · [历史首轮全阻断卡](https://applink.feishu.cn/client/chat/open?openChatId=oc_988e428a32f78777c21da4509293e00b&position=590) · [本次告警](https://applink.feishu.cn/client/chat/open?openChatId=oc_988e428a32f78777c21da4509293e00b&position=781) · [本次 Runner Job](https://cs.console.aliyun.com/#/k8s/cluster/c8537cc4bdbe246968912d1aaefa38832/v2/workload/job/detail/sisyphus/sisyphus-run-20261210-0023-1?type=job&region=ap-southeast-1&ns=sisyphus)。

**How to apply:** 对照 [测试提交中的 fixture](https://github.com/world-sim-dev/sandai_test/blob/63e37f1a/tests/ui/thread/conftest.py#L92-L120) 复核专用账号、排程 ID、状态与下次运行时间。该检查在 `yield` 和清理块之前；fixture 本身被阻断时，清理应另找已登记的测试排程入口。按精确账号及排程归属验收修复，再跑完整 Musi，区分 setup、测试主体和 teardown。当前调查只读，未变更排程。

同一 16:30 批次的 `RUN-20261210-0022` 是另一条 Dev `api-integration`。Runner 对 `vidmuse-dev.sandaii.cn` 发请求，pytest 汇总为 203 通过、40 跳过、1 个预期失败。报告用例通过率时写清跳过和预期失败的分母口径；完整窗口的 Run 成功率从 Sisyphus 执行列表按 Suite、环境、定时触发和窗口查真正终态，告警群仅能证明特定通知已送达。[接口回归 Runner Job](https://cs.console.aliyun.com/#/k8s/cluster/c8537cc4bdbe246968912d1aaefa38832/v2/workload/job/detail/sisyphus/sisyphus-run-20261210-0022-1?type=job&region=ap-southeast-1&ns=sisyphus) · [排查记录](codex://threads/01a25e0d-ef32-78c2-b5f3-bd8248c74254)。

## 2026-12-27 巡检前核对账号与附件

**Why:** 测试仓 `2d03e2c7` 的 `musi_data` 检查启用排程的下次触发时间是否落在 UTC 闭区间 [检查时刻，检查时刻 + 15 分钟]。已逾期或正在执行且下次时间尚未更新的排程可能漏检。另查未完成的触发与在途任务，状态不明时暂停巡检。

**How to apply:** 从 `tests/ui/thread/conftest.py:22–149` 追踪动态登录夹具，对照 `tests/conftest.py:43–55` 的账号锁和 `tests/ui/conftest.py:231–234` 的跳过条件。动态依赖可能未列入钩子检查的夹具名，须另核专用账号归属与互斥，按报告区分登录 setup 错误、跳过和主体失败。成功路径也要查访客及登录上下文的 trace 和含身份信息的附件，分别核实本地生成、报告附加与实际上传。本次仅静态复核，未收集或执行。
