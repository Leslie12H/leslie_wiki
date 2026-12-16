---
name: release-quality-attempt
type: reference
created: 2026-12-15
updated: 2026-12-16
tags: [sisyphus, release, ci]
links: [sisyphus]
---

# Sisyphus 发布质量证据与重试定位

**Why:** 同一发布工作流可以先失败再重试成功。按 run ID 读取最新状态会遗漏第一次失败的位置，PR 合并校验的提交也可能与 main 的最终 SHA 不同。

**How to apply:** 按 run ID 和 attempt 定位日志，核对同仓 main 的 push 或 schedule、完整 SHA、策略指纹、门禁结果、回执和前端产物摘要。对照发布中的依赖审计与完整 fallback；记录等待墙钟和消耗的 runner 分钟。参考 [2026-12-15 发布第一次尝试](https://github.com/world-sim-dev/sisyphus/actions/runs/49496278417/attempts/1)、[来源检查实现](https://github.com/world-sim-dev/sisyphus/blob/main/scripts/ci/resolve-quality-proof.mjs) 与[质量回执](https://github.com/world-sim-dev/sisyphus/blob/main/scripts/ci/quality-receipt.mjs)。

## Runner 镜像为何重复构建

质量工作流的试构建、发布时按 Runner 目录树查找已有镜像、BuildKit 层缓存分别判断。下载缓存清单成功不代表层命中。核对两条工作流同一 SHA 的时间线及缓存 scope，检查仓库缓存配额、分支可见范围和索引是否存在，再对照实际 CACHED 行与 apt 的 Fetched 耗时。缺索引且接近配额只能说明存在驱逐风险。区分 30 分钟超时与新主线提交触发的并发取消。

对照 [2026-12-16 主线构建](https://github.com/world-sim-dev/sisyphus/actions/runs/49709127765/job/153127882737)、[官方源隔离构建](https://github.com/world-sim-dev/sisyphus/actions/runs/49699752620/job/153093904091) 和[流程优化 PR](https://github.com/world-sim-dev/sisyphus/pull/150)。冷构建比较相同依赖批次，热构建另验树标签和层缓存。保留发布摘要与运行时复核。
