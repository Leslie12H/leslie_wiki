---
name: sisyphus-frontend-gzip-budget-toolchains
type: pitfall
created: 2026-12-17
updated: 2026-12-31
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

## V5 组件中文包的排查方法

2026-12-23 在 [Sisyphus 前端 CI](https://github.com/world-sim-dev/sisyphus/actions/runs/51345237490/job/158630147764) 再遇到这一现象。原产物在 Node 24.5.0 与 zlib 1.2.12 下计为 779,867 字节。直接在同一目录用 Node 24.14.0 与 zlib 1.3.1-e00f703 运行 `node scripts/performance/buildBudget.mjs`，得到与该次 Linux CI 相同的 783,842 字节。无需重新构建即可判断压缩差异。

**Why**　组件库的默认中文包会注册日期库。即使业务页没有日期组件，整份语言包也能把日期依赖带到浏览器。只看页面的 import 清单容易漏掉这种间接加载。

**How to apply**　对照 `frontend/dist/.vite/chunk-modules.json` 中实际进入产物的组件与语言包来源。V5 的[构建选择与检查](https://github.com/world-sim-dev/sisyphus/blob/f4d81d4b2334b71714531be9c640d5a6ff1dc197/frontend/scripts/performance/shareArcoHelpers.mjs)保留已有控件的原始中文。日后启用日期、图片预览或其他需要语言包的控件时，要同步检查文案、日期注册和样式，再看浏览器表现及原始预算。不要单靠改变 Node 或删除文案处理超限。

## PR #218 的总 JS 预算如何复核

**Why**　北京时间 2026-12-27，[PR #218 历史提交](https://github.com/world-sim-dev/sisyphus/commit/990482b46e48bf6a389ef6b6261cf8dc78b5a029)的[常规检查](https://github.com/world-sim-dev/sisyphus/actions/runs/51980943994/job/160719388199)和[全量检查](https://github.com/world-sim-dev/sisyphus/actions/runs/51980942542/job/160719372458)均使用 Node v24.24.0，`totalJsGzip` 为 780,069 字节，超出当次 780,000 字节限额 69 字节。作者固定同一份 `dist`，系统 Node 24.5.0 测得 776,073 字节，24.14.0 和 22.18.0 均测得 780,069 字节。不同主版本也能得到相同读数，这组结果无法确定压缩库内部原因。

**How to apply**　按上述步骤记录 Node 和 zlib 版本，再对照[该提交的预算脚本](https://github.com/world-sim-dev/sisyphus/blob/990482b46e48bf6a389ef6b6261cf8dc78b5a029/frontend/scripts/performance/buildBudget.mjs)确认 `totalJsGzip` 计入哪些文件。全包体积、单路由加载量与受预算约束的 JS 压缩字节分列记录。保持门槛不变，在最终提交上分别回读常规和全量 CI 的实际检查引用、同名指标和结论。

## 两版产物的计入量为什么变了

**Why**　删掉的 JS 源码可能本来就被构建工具剔除，保留的代码也会与同块内容一起压缩。即使只改 CSS，带哈希的资源名也可能随之变化，写入 JS 的引用字符串会影响 gzip 的重复匹配。两种改动都不能单凭源码差异推断计入量的方向或幅度。

**How to apply**　2026-12-31 整理的跨版本复核方法。

1. 核对两份归档对应的源码版本和校验值，固定依赖锁文件、构建工具与配置、平台、Node、zlib、压缩参数和预算脚本版本。先确认清单入口是否包含 HTML，区分 HTML 入口和它指向的脚本。按脚本规则分别列出首屏、各路由和全部 JS 的文件集合，共享块按集合去重，不能把路由读数相加当总量。
2. 用稳定的入口源路径和排序后的模块 ID 集合配对分块，另核 Worker 和样式引用。新增、删除、拆分、合并或无法唯一配对的块单列。逐文件对**未修改的原产物**实算 gzip 字节，按规则逐项复算允许扣减量。两版分别核对总量减扣减量，再用各块差额之和减扣减差额核对计入量变化。
3. 只在独立副本中，将清单和引用位置均能确认、且目标已配对的产物引用名替换为相同标记，再逐字节比较。相同只能说明该块剩余字节一致，仍有差异就保留待查，不能仅凭等长或中文序列相同断言语义等价。规范化只用于归因，所有读数和门禁判断均保留原值。

**虚构算例（字节）**　前版两块压缩后计入 80 + 40 − 10 = 110，后版为 75 + 41 − 12 = 104。内容变动块少 5，仅引用名变化的块多 1，扣减多 2，净变化 −5 + 1 − 2 = −6。

归档能证明该版本的文件、引用关系和预算读数。代码语义要结合源码与针对性测试核对。浏览器实际何时加载哪些块，要按首屏和路由操作查看网络请求与缓存命中。
