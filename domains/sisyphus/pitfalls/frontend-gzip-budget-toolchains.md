---
name: sisyphus-frontend-gzip-budget-toolchains
type: pitfall
created: 2026-12-17
updated: 2026-12-17
tags: [sisyphus, frontend, ci, node, gzip]
links: [sisyphus, sisyphus-verdict-and-close-transaction-evidence]
---

# 同一份前端构建在本机和 CI 的 gzip 预算不同

**Why**　2026-12-17 核对 Sisyphus 的[前端质量检查](https://github.com/world-sim-dev/sisyphus/actions/runs/49846418115/job/153596730161)时，本机通过，Linux 同时超出首屏和总 JS 限额。两份 Vite 日志中对齐的脚本和样式名称与原始体积读数一致，多项压缩体积有差异。在本机固定同一个构建目录，只更换运行预算脚本的 Node，就能精确复现远端两项超限的字节数。相同的 Node 主版本可能使用不同的压缩库。一次对照能定位差异来自计量环境，不代表所有平台差异都能归因到同一个库。

**How to apply**　按下面的顺序区分构建差异、压缩差异和真实的体积回归。

1. 核对 PR 提交、CI 使用的合并引用、锁文件、pnpm、Vite、Node 及运行平台。用 `node -p 'JSON.stringify([process.version,process.platform,process.arch,process.versions.zlib])'` 记录实际进程，留意系统包管理器和官方分发的差别。
2. 在前端目录按仓内命令构建一次并保留产物。先用 `pnpm performance:check`，再用另一套已核实的 Node 对同一份产物执行 `scripts/performance/buildBudget.mjs`。两次间不要重建。对照入口、分片清单、未压缩字节与预算脚本的逐项读数。日志只显示舍入后的 kB 时，无法据此证明文件逐字节相同。
3. 以[仓内预算脚本](https://github.com/world-sim-dev/sisyphus/blob/7f541cfb28cdd1a59381e8367f7d28091dd55b7d/frontend/scripts/performance/buildBudget.mjs)的统计范围为准。不要把所有文件的 kB 简单求和来代替门禁。首屏与总量要分别看，异步拆分可能只减少首屏。
4. 缩减实际产物后，在两套环境保留余量，再核对原路由、交互、可访问性和新提交的 Linux 检查。汇总作业失败时先追到具体失败步骤，保留原记录方便对照。

本次验收入口见[平台变更](https://github.com/world-sim-dev/sisyphus/pull/152)和[试用手册](https://j0yswlgboxz.feishu.cn/wiki/KrwkwARkHi7D25kDYPlc2UMCnvf)。手工判定与地区结单的数据核验另见[事务边界](verdict-and-close-transaction-evidence.md)。
