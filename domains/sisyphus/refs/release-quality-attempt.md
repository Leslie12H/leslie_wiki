---
name: release-quality-attempt
type: reference
created: 2026-12-15
updated: 2026-12-15
tags: [sisyphus, release, ci]
links: [sisyphus]
---

# Sisyphus 发布质量证据与重试定位

**Why:** 同一发布工作流可以先失败再重试成功。按 run ID 读取最新状态会遗漏第一次失败的位置，PR 合并校验的提交也可能与 main 的最终 SHA 不同。

**How to apply:** 按 run ID 和 attempt 定位日志，核对同仓 main 的 push 或 schedule、完整 SHA、策略指纹、门禁结果、回执和前端产物摘要。对照发布中的依赖审计与完整 fallback；记录等待墙钟和消耗的 runner 分钟。参考 [2026-12-15 发布第一次尝试](https://github.com/world-sim-dev/sisyphus/actions/runs/49496278417/attempts/1)、[来源检查实现](https://github.com/world-sim-dev/sisyphus/blob/main/scripts/ci/resolve-quality-proof.mjs) 与[质量回执](https://github.com/world-sim-dev/sisyphus/blob/main/scripts/ci/quality-receipt.mjs)。
