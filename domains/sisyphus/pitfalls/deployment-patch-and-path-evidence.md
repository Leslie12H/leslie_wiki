---
name: deployment-patch-and-path-evidence
type: pitfall
created: 2026-12-30
updated: 2026-12-30
tags: [sisyphus, github, deployment, cherry-pick]
links: [github-receipt-and-deployment-evidence]
---

# 换版核对时，如何找出未合入的补丁和被裁掉的路径

**Why:** 只看已合入的 PR 会漏掉提前移植的内容。只看补丁相似度又会把内容对应误当成审批。即使找对了来源，文件列表和下游选例还可能各漏一次。

**How to apply:** 先按[相邻部署核对方法](github-receipt-and-deployment-evidence.md)固定两端业务版本。逐提交列出直接关联 PR、补丁对应的源提交、审批所指版本与时间、目标分支实际合入时间。另存完整路径清单，与最终选例双向对账。

## 上海 #737 的四列证据

固定业务仓 world-sim-dev/vidmuse-zeus（1094864319），取[前后构建的业务提交](https://github.com/world-sim-dev/vidmuse-zeus/compare/ef2cb7083f8404848b13a058086e723a771fb8b3...e72b315d5e717aedfe5e2ea31a110d361fc37ed6)，左端不含、右端包含。用构建 #619 核终点。换版 #737 的工作流 SHA 只标识工作流。统一截在 #737 创建时刻 2026-12-24T07:27:16Z，部署完成和生效另查。后续运行与事后采样均不移动截点。

| 核对项 | 复算与判读 |
|---|---|
| 直接归属 | 逐个发布 SHA 查关联并核分页。快照中 20 条均为空，仍须查移植。 |
| 补丁内容 | 从终点沿第一父提交回溯到起点，核实本例 20 条均为单父。遇合并提交另列全部父项，明确相对哪一父项取差异。对发布和源提交分别取相对父项的差异，逐路径核状态、零上下文 patch-id 和实际增删行。原报告三行上下文 stable 仅 13/20 相符，零上下文和增删行均为 20/20。 |
| 审批 | 按截点核评审时间、状态和所指 SHA。四个 PR 的事后快照只见一条 COMMENTED，未见 APPROVED，无法证明当时授权。 |
| 实际合入 | 比较 main 的 mergedAt 与同一 UTC 截点。#796、#803、#806 路径并集覆盖 40/45。[#804](https://github.com/world-sim-dev/vidmuse-zeus/pull/804) 对应发布序号 17、18，涉及 9 条共享路径和 5 条独有路径，至 2026-12-25T14:42:56Z 才合入。 |

逐次触及 101 次，按两端净差异去重为 45 条。逐路径保留全部贡献者，避免共享路径掩盖未合入的改动。用《上海 #737 换版核对》配套 mapping.tsv 和 check.py 复核映射，交换同一 PR 内两个源 SHA、拿未配对的合并提交顶替、互换新增与修改状态，都应失败。离线包可复算表格，独立重算补丁仍需原始 Git 对象。

## Sisyphus 大区间的两次缩减

另一个样本见本地候选 `c69453c9d` 的《独立只读复审报告》§3.1 和 MySQL 交接记录 `large_300_gh`、`large_344_local`。以下为回放方法，合入与部署情况另查。

1. 同区间 GitHub 比较列表实见 300 条，本机完整树差异 344 条，少见的 44 条中有 16 条在 `scripts/release/`。按服务范围筛选后分别剩 198 和 214 条，两组最终都只保留 127 条。相同输出数无法证明输入完整。
2. 先分类再裁剪。把 `0030_delivery_ledger.up.sql`、`deploy/mysql/runtime-grants.sql`、`deploy/k8s/base/worker.yaml` 放在 140 个普通文件之后，验证迁移、授权和配置仍能进入报告与选例。直接取前 127 条会漏掉三者。授权同时核配置，兼含迁移时保留两类。用已知普通查询 `backend/internal/modules/deliveries/queries/ledger.sql` 作对照，DDL、触发器和未知 SQL 仍待迁移复核。
3. 对照 TraceRange、TraceDeployment 和落库选例。两组虽都保留了关键样例，候选对达到 300 条的输入仍标记 `incomplete_files`，裁剪另记 `partial_files`。让关键项自身超额再验 `partial_critical_files`。未见路径可能含其他风险，PR 缺证也须单查，不能因已知样例命中就解除 `hold`。
