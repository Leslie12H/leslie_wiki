---
name: mixed-clock-fixture-ordering
type: pitfall
created: 2026-10-30
updated: 2026-12-30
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

## 2026-12-30 从首个存储错误验证批次取消

**Why:** [Sisyphus 原 CI](https://github.com/world-sim-dev/sisyphus/actions/runs/52741891801/job/163239229635) 只给出整段调用耗时 227.31 ms，无法拆出查询、准备、上传和取消各占多久。隔离注入 220 ms 查询延迟能让整段超限，即使取消及时也会误报。这证明旧计时可能误判，无法确定 CI 的唯一根因。先确认契约，若另有端到端预算，应单独验收。

**How to apply:** 用超过并发上限的批次，让一个上传返回指定存储错误，其余上传等待取消。

1. 首个进入上传桩的调用用 CAS 取得唯一报错权，等至少一名同伴已入桩且仍在途才放行。让同伴发就绪信号后等待上下文，避免固定行号、启动顺序或短暂休眠决定成败。没有同伴时由独立看门狗判失败。
2. 在返回存储错误前原子发布一次带单调时钟的 `time.Time`，禁止后续错误覆盖。批处理函数一返回就取结束时间，严格要求差值 **< 200 ms**，包含取消传播和等待退出。3 秒看门狗只防挂死。用 `errors.Is` 核对原错仍在错误链中，拒绝只返回取消错误。
3. 仅当同伴观察到首错时间已发布且收到 `context.Canceled` 才计入取消退出。返回时要求取消退出数等于上传调用数减一、在途数为零。预取消、遗漏取消、推迟取消 220 ms 或取消后拖延返回 220 ms 都应失败。准备期延迟 220 ms 应通过取消检查。
4. 在数据库桩识别到写操作后、查行和校验归属前就累计写尝试。失败批次要求尝试数为零。分别注入正常对象、越界 ID、错误业务线或空表写回，均应触发失败，即使影响行数为零。成功对照另查实际写回对象与内容。

**计数条件。** 入桩累计调用数，同时增加在途数并更新峰值，离桩递减在途数。本例上限为批量与 12 的较小值。峰值约束同时工作量。只有在所有上传均失败、每个工作协程遇错即退且不重试时，累计调用数才也受同一上限约束。隔离反例中峰值 4、累计 24 暴露了错误续取，峰值 24 则直接暴露并发超限。保留足量成功批次验证 `1 < peak <= 12`，防止快速取消掩盖超限或串行退化。

**证据边界。** 桩内清零无法排除尚未入桩或离桩后仍运行的协程，观察顺序也不能排除紧邻首错的外部取消。要证明全部退出需另查工作协程生命周期。失败时一起输出分段时间、原错和各计数，普通与竞态检测分别复验。上述候选仅在本地 darwin/arm64 Go 1.26.5 隔离验证，尚未在 Linux Go 1.25.0 CI 验证，也未确认进入主线。
