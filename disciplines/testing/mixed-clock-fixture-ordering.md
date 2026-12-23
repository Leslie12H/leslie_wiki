---
name: mixed-clock-fixture-ordering
type: pitfall
created: 2026-10-30
updated: 2026-12-23
tags: [testing, go, python, ci, clock, cancellation, subprocess]
links: [evolve-candidate-version-and-edit-proof, release-quality-attempt]
---

# 模拟未来时间与真实清理时钟不能混用

**Why:** 2026-10-30 EVOLVE 跨页取消轮询测试将执行开始时间逐条推进到未来，却让清理函数取真实当前时间；快机器可能在模拟开始之前完成清理，触发生产端“结束早于开始”校验。云端原失败与本地旧实现重复通过可以同时成立，不能据此删除时间校验或声称本地红绿已复现。

**How to apply:** 同一时序夹具给创建、取消意图和清理使用一致的显式时钟，让清理时间晚于原模拟事件；保留原跨页、防饥饿及时间合法性断言。分别记录云端原失败、本地旧实现未复现、修复后重复 race 和包回归。不要把测试时钟修复称为生产性能或业务质量提升。

源码入口：Maxwell `services/evolve-server/internal/modules/evolve/application/evaluation/live_capacity_test.go`。本轮证据沿集成工作区 `.tmp/cancel-clock-*-20261030.*` 和根目录 `output/evolve-unified-20261019/final-engineering-review-20261030.md` 回查；当前 CI 与发布状态以具体 PR HEAD 为准。

## 2026-10-30 异步回执测试不要与机器速度竞赛

**Why:** 同日另一云端失败来自异步取消测试：模拟第三次读取才返回终态，生产轮询间隔累计约400ms，但测试给出650ms真实期限；落盘和CI调度也消耗期限，能让正常模拟回执被判超时。这与生产超时配置是否合理是两件事。

**How to apply:** 对完全受控的模拟Transport时序使用Go `testing/synctest`虚拟时间，保留真实生产轮询代码及原期限，精确验证确认时刻、期限到达、持久化ACK和重启不重复POST。不要单纯延长生产期限或删除取消未确认断言；真实网络和业务执行仍独立验收。云端旧失败、本地修复后重复race与完整包回归分别留证。

源码入口：Maxwell `services/evolve-server/internal/app/integration/maxwellexecutor/cancel_recovery_test.go`；证据沿集成工作区 `.tmp/async-stop-clock-*-20261030.log`、`.tmp/pr389-ci-4944f75-evolve-failure-20261030.json` 回查。

## 2026-12-23 Python 模拟时钟要与真实子进程隔离

**Why**　Sisyphus [PR #190 首轮 CI](https://github.com/world-sim-dev/sisyphus/actions/runs/51250968144/job/158310002478) 的签名切换测试报 `stale observation`。检查既拒绝过期观测，也拒绝来自未来的观测。旧夹具直接替换了共享 `time` 模块的函数。Python 等待 OpenSSL 退出时可能短暂休眠，模拟时钟也随之推进。隔离复验中只加一次 1 毫秒等待，下一份观测就比取整后的当前秒多了 0.001 秒，足以被拒绝。原 CI 日志未记录具体等待时长。

**How to apply**　只替换受测模块引用的时钟，真实子进程继续使用系统时钟。用相同输入对照有无短等待，确认外部等待不推进模拟时间，再核对模拟轮询仍满足完整观察窗口。保留真实签名、篡改和过期拒绝用例，不放宽生产时间限制。参见[夹具与回归用例](https://github.com/world-sim-dev/sisyphus/commit/f40e5003b21f0a5afcc889bad4495462761100fe)、[修正后 CI](https://github.com/world-sim-dev/sisyphus/actions/runs/51252350128/job/158314513273)和[按提交复核 CI](../../domains/sisyphus/refs/release-quality-attempt.md)。
