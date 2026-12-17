---
name: sisyphus-project-isolation-and-historical-evidence
type: pitfall
created: 2026-12-17
updated: 2026-12-17
tags: [sisyphus, mysql, project-isolation, evidence]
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

## 查证入口

- [Sisyphus 平台](../README.md) · [数据字典](https://j0yswlgboxz.feishu.cn/wiki/O5uCwsmaBircL6k9uaOcn9z9n3f) 核对项目键、迁移和留存边界。
- [系统设计](https://j0yswlgboxz.feishu.cn/wiki/T90VwleXUifVE0kfnUlcP7DhnVg) · [业务知识与 AI 取证](https://j0yswlgboxz.feishu.cn/wiki/DgfCwGdaNiSpDSkVvaqcYdJonNg) 核对关系代次、签认事件和取证职责。
