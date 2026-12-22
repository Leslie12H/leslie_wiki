---
name: manual-plan-live-projection
type: pitfall
created: 2026-12-22
updated: 2026-12-22
tags: [sisyphus, plans, testing]
links: [sisyphus]
---

# 手工用例移入回收站前核对未封版计划

2026-12-22 生产核对中，手工用例移入回收站后，关联计划项的 ID 和执行结果仍在，详情的 snapshot 字段却变成空对象。按原导图批次恢复后，内容重新可见，定义版本累计增加两次。没有直接核查数据库中的历史值。

**Why:** 已完成的计划仍可能未封版。查 backend/internal/modules/plans/service.go 的 ListPlanItemsProjectedScoped、service_project.go 和 dual_track.go 的 ProjectPlanItem。未封版时读取实时资产，查不到时回退到计划项自己的快照，旧数据的快照可能为空。另查 execution_sql.go 对活跃来源的要求。

**How to apply:** 变更前分页枚举计划和用例，逐项核对 functional_case_id、sealed_at、快照、版本和结果。未证实可脱离源用例的引用先保留。恢复时查 assets/http_mindmap_restore.go，按原 moduleId、nodeKey 和 deletionBatchId 核整棵子树，校验当前 revision。回收站视图可能只有首页，须分页比对节点和用例。恢复后逐项比较版本与内容，不能只看数量或结果。
