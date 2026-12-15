---
name: plan-execution-receipt-verification
type: pitfall
created: 2026-12-15
updated: 2026-12-15
tags: [sisyphus, plans, runner, mysql]
links: [sisyphus]
---

# 计划执行的跨实例验收

2026-12-15，Sisyphus 的计划和组执行回归发现有效对象、无效对象都可能收到同一个成功回执。核查历史基线时，以业务仓库提交 `6edddc31` 的 `backend/internal/modules/plans/http_plan_extras.go` 与 `backend/internal/workflows/run_dispatch.go` 为入口。

**Why:** 接口响应和 Runner 的实际目标由不同代码生成。计划项、套件和自动化用例的数值 ID 可以相同，HTTP 受理或一条终态记录不足以证明目标正确。

**How to apply:** 在实例 A 通过正常 API 发起，在连接同一隔离数据库的实例 B 回读。逐项核对业务线、目标类型、用例 ID、run ID、attempt ID 和终态。把人工未判定、重复回调、旧 attempt 晚到、同号异类型、无效对象和空计划复制加入回归。对接 Runner 时比对 Go 构造的 Job 与 Python CLI 实际消费的字段，检查工作卷、产物和认证回调。测试仅使用离线仓库及本地替身。

历史复现数据见本机 `~/Downloads/sisyphus-qa-1215/回归报告.md` 与 `~/Downloads/sisyphus-qa-1215-v2/第二版回归报告.md`。当前实现与验收状态从业务仓库的 PR 和 CI 查询。
