---
name: sisyphus-project-isolation-and-historical-evidence
type: pitfall
created: 2026-12-17
updated: 2026-12-22
tags: [sisyphus, mysql, project-isolation, evidence, test-plans]
links: [sisyphus]
---

# Sisyphus 项目隔离与历史证据验证

**Why:** 成员和修订各有项目列，仍可能跨项目关联。同一自动化用例可以先后绑定多次，单凭用例 ID 无法识别签认针对哪次关系。历史查询若依赖当前资产，清理资产就可能让已发生的执行从结果中消失。

2026-12-17 的合成反例来自 Sisyphus 基线 `5cc04951001f163d9ef4fc33c40ebe0141a2c9ae`，使用隔离的 MySQL 9.6.0。结构审计另叠加了候选迁移 0015，扫描外键定义出自 `backend/schema/migrations/0006` 对应迁移第 16–23 行。生命周期回放仅用基线 14 个迁移。已查应用入口有项目过滤，未证实线上越权或数据丢失，也未验证候选实现已修复。

**How to apply:** 每组用独立合成项目，只改变一个条件。先记录同项目正常结果，再对照数据库行、接口返回和冻结报告。级联删除探针只在一次性空库运行，保持外键开启。

| 验证点 | 基线相关反例 | 复验通过条件 |
|---|---|---|
| 扫描成员归属 | `case_scan_members` 仅凭 `revision_id` 引用 `case_scan_revisions`。B 项目成员可引用 A 的修订，删除 A 后该成员从 1 行降至 0 行。 | 先查孤儿和项目错配，再评估父表唯一键 `(business_line_id, id)` 与子表复合外键。跨项目写入应失败，同项目写入应成功，删除 A 后 B 的合法成员应保留。 |
| 重绑后的签认 | 解绑后有效预期从 approved 回到 original。重绑同一自动化 ID 产生新绑定行，未经复核又回到 approved。该版本的 `focus_binding_id` 实际匹配 `automation_case_id`。 | 同时记录用例 ID、绑定行和关系代次。重绑后旧签认只供追溯，新关系经重新签认才可生效。另测场景移除再加回，避免用范围版本变化掩盖重绑问题。 |
| 历史事实 | 软删并清理功能用例后，`manual_verdict_history` 仍有 1 行，`executionResults` 从 1 条降到 0 条，原报告键与载荷摘要未变。 | 按原项目与原报告 ID 回读，逐项比对执行明细、签认版本、报告键和载荷摘要。历史读取以冻结事实为准，不联当前值决定记录是否可见。换项目应读不到。 |

场景删除另做故障注入。直接在新库物理删除场景后，详情和历史接口返回 404，按 `context.snapshot_id` 仍能逐字段读回原上下文。此探针不能证明应用允许删除。复验时分别检查历史入口、快照和原报告，不能凭重新分析或单独的 `analysis_id` 推断整份报告可恢复。

## 切项目时核对计划预览的第一条请求

2026-12-21 在 [#179](https://github.com/world-sim-dev/sisyphus/pull/179) 的隔离浏览器复现。桌面列表会自动预览首行。从项目 A 切到 B，若只重挂列表，父控制器可能短暂保留 A 的计划，预览先用 B 的项目 ID 请求 A 的计划，原目录抽屉也会留在页面。模拟请求足以证明前端混用了标识，无法据此推断生产返回过跨项目数据。

**Why:** 路由先切换，控制器通过后续 effect 清空旧列表。子组件挂载时已经可以发起请求。只看最后一帧的标题，短暂的错配会被后续正确响应掩盖。

**How to apply:** 在持有控制器和抽屉状态的工作区入口按项目重挂。用两个合成项目，各给首条计划配置不同的失败用例，先打开目录再切项目。留住整段请求，断言出现新项目与新计划的组合，且从未出现新项目与旧计划的组合。再确认目录收起、旧失败用例消失、新失败用例可见。预览夹具应提供完整的汇总与用例明细，避免把映射异常误当成清空。真实项目验收只读核对目录树、包含后代的列表和工作区投影，区分空目录与搜索无结果。

- [工作区边界](https://github.com/world-sim-dev/sisyphus/blob/d39a3139b4f4d9c2b0df54e59ae21fcef518571c/frontend/src/pages/test-plans/TestPlanWorkspace.tsx)与[浏览器复现](https://github.com/world-sim-dev/sisyphus/blob/d39a3139b4f4d9c2b0df54e59ae21fcef518571c/frontend/e2e/plan-preview.spec.ts)。

## 查证入口

- [Sisyphus 平台](../README.md) · [数据字典](https://j0yswlgboxz.feishu.cn/wiki/O5uCwsmaBircL6k9uaOcn9z9n3f) 核对项目键、迁移和留存边界。
- [系统设计](https://j0yswlgboxz.feishu.cn/wiki/T90VwleXUifVE0kfnUlcP7DhnVg) · [业务知识与 AI 取证](https://j0yswlgboxz.feishu.cn/wiki/DgfCwGdaNiSpDSkVvaqcYdJonNg) 核对关系代次、签认事件和取证职责。

## 2026-12-22 自动化用例范围与计划冻结

**Why:** 同一逻辑用例可被多个分支复用。当前资产行的节点和分支会随新扫描变化，按该行过滤可能漏掉仍在另一分支上的成员。排队或失败的扫描也可能比最近成功扫描更新。

**How to apply:** 在同一项目构造双仓、大小写不同的分支、空扫描和跨分支复用 ID。按仓库与精确 ref 找成功修订，逐项比对成员、列表、计数、目录与选例，再重扫并核对计划回读及派发参数中的提交和节点。用实际运行池的授权清单复核 SQL 读取范围，尤其是仓库状态查询。参见 [PR #182](https://github.com/world-sim-dev/sisyphus/pull/182) 的 case_scope_test.go、scan_completion_test.go、scan_identity_mysql_test.go 和 backend/internal/platform/db/runtime_grants_gen.go。验证范围为本地隔离 MySQL 和模拟派发，部署状态另查。
