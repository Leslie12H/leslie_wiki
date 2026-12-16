---
name: sisyphus-shared-suite-scope-and-evidence-freshness
type: pitfall
created: 2026-12-16
updated: 2026-12-16
tags: [sisyphus, sandai-test, regression, evidence, release]
links: [sisyphus, sisyphus-change-validation-architecture-review, runner-job-checkout-and-scan-attempt]
---

# 共享测试仓的选集边界与证据时效

**Why**　2026-12-16 在 Sisyphus 与 sandai_test 的隔离联验中，专用验证节点能正常执行，同仓旧套件却可能因保存了默认命令或参数而被拒绝。不同类型的工作负载也可能恰好共用一个数字 ID。验收专用能力时，需要同时检查原有业务能否照常工作。

**How to apply**　按三个问题复查，每个问题都保留一对可以区分结果的样例。

1. **执行的对象是否相同。** 在同一项目、同一测试仓里，分别运行普通路径套件、带参数的旧 CI 套件和专用验证节点。加入与套件同号的单个自动化用例。核对对象类型、扫描修订、实际节点及参数，普通入口不得把专用节点当普通用例执行。
2. **历史结果如今是否仍适用。** 保留原始计划和当次知识快照。解绑、撤销或过期后，历史应可读。重新预检、首次启动和再次执行都要核对当前权限、签认时效与仍然有效的关联。用真实仓库扫描结果校验提交版本，避免分支名夹具掩盖实际不匹配。
3. **这份结果能证明哪个地区的候选。** 同一服务分别登记两地，给其中一地提供匹配的运行回执，另一地保持缺证。分别比对实际产物、配置版本、数据库迁移版本和观察窗口。区分部署登记受理、回归结果及巡检结论。个人配置只有在独立证据能排除共享影响时才适用仅审计策略。

复查时先读[变更验证与架构审计入口](../refs/change-validation-architecture-review.md)和[运行版本与采集重试](runner-job-checkout-and-scan-attempt.md)。[平台改动](https://github.com/world-sim-dev/sisyphus/pull/151)、[测试仓对照](https://github.com/world-sim-dev/sandai_test/pull/90)与[实施验收目录](https://j0yswlgboxz.feishu.cn/wiki/BpVxwbJ5Vi4ZjDkQrlscHQW1ndc)用于定位版本及复验步骤。隔离回放只能证明对应输入下的行为，实际启用情况另查发布记录、现场挂载及业务采集方回执。
