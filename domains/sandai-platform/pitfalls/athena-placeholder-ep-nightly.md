---
name: athena-placeholder-ep-nightly
type: pitfall
created: 2026-12-16
updated: 2026-12-16
tags: [athena, nightly, checkpoint, sls]
links: [athena-worker-sls-waterfalls-partial-scan]
---

# Athena 夜测在占位权重转换时停止

2026-12-16 北京时间，[4090 夜测](https://github.com/world-sim-dev/athena/actions/runs/49587317642)四次和 [Main Test](https://github.com/world-sim-dev/athena/actions/runs/49647991758) 五个 Pod 均进入 SR 的 EP4 转 EP1 后停止。[前一天成功样本](https://github.com/world-sim-dev/athena/actions/runs/49332565137/job/151874965481)没有转换记录。

**Why:** 在 [#1572](https://github.com/world-sim-dev/athena/pull/1572) 对应版本，SKIP_LOAD_MODEL 也会读占位权重。placeholder_gaga4_checkpoint 让各 rank 链接同一份分片，转换器按多个 rank 合并会展开重复数据。累计读取量不能作为内存或磁盘峰值，Killing 事件也不能单独证明驱逐原因。

**How to apply:** 按 Pod 对齐预检、权重读写、首个推理请求和停止时间。按[日志覆盖核验](athena-worker-sls-waterfalls-partial-scan.md)检查双日志库，逐次对照成功版本。先查原 Pod 的终止原因和节点压力事件，再解释替换 Pod 的调度失败。验证修复时分别覆盖占位分片、残留 EP1 和真实权重，确认进入首个用例。
