---
name: sisyphus-shared-suite-scope-and-evidence-freshness
type: pitfall
created: 2026-12-16
updated: 2026-12-26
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

## 2026-12-21 选用例前先核对仓库、分支和副作用

**Why**　在[生产发布 50785941474](https://github.com/world-sim-dev/sisyphus/actions/runs/50785941474)对应的版本中，前端[列表](https://github.com/world-sim-dev/sisyphus/blob/8a8fb01844ca084c210f38afd776b6eb15ff11eb/frontend/src/domains/automation-cases/api/automationCasesApi.ts#L272-L284)和[选例器](https://github.com/world-sim-dev/sisyphus/blob/8a8fb01844ca084c210f38afd776b6eb15ff11eb/frontend/src/domains/automation-cases/api/caseSelectionApi.ts#L33-L68)会传仓库和分支。[列表读取](https://github.com/world-sim-dev/sisyphus/blob/8a8fb01844ca084c210f38afd776b6eb15ff11eb/backend/internal/modules/assets/http_case_index_compat.go#L25-L115)与[选例读取](https://github.com/world-sim-dev/sisyphus/blob/8a8fb01844ca084c210f38afd776b6eb15ff11eb/backend/internal/modules/assets/http_case_selection_compat.go#L11-L113)按项目取候选，没有按所传仓库、分支收窄。选例元数据还会回显请求参数并返回固定修订号。两个入口的总数相等依然可能混入同项目其他仓、其他分支与无归属记录。扫描状态走[另一个查询](https://github.com/world-sim-dev/sisyphus/blob/8a8fb01844ca084c210f38afd776b6eb15ff11eb/backend/internal/modules/assets/store_revision.go#L86-L109)，不能由列表反推扫描成功。

**How to apply**

1. 固定项目，在两个已登记测试仓和不同分支间分别只改一个条件。翻完列表、选例和[项目自动化明细](https://github.com/world-sim-dev/sisyphus/blob/8a8fb01844ca084c210f38afd776b6eb15ff11eb/backend/internal/modules/assets/http_cases.go#L32-L53)的游标。按用例 ID 核仓库 ID、引用、状态，再按节点及参数核对选例，保留同名记录的数量。明细含历史行时显式区分已删除项。
2. 对应到同仓同引用的成功扫描修订与实际检出提交，分支和提交的关系以扫描证据为准。缺少对应关系时列为待核。列表范围错误、实际创建的计划选错、Runner 执行错要分别核实。隔离回归至少覆盖空仓、同名节点、已停用仓、无归属、翻页、切仓、重扫和历史选集。
3. 逐条核对准备、目标请求、断言与清理。[线程列表](https://github.com/world-sim-dev/sandai_test/blob/0ac44ce5150bf41490307ac10dcaa1721d7e0802/tests/api/integration/thread/test_threads.py#L51-L61)只验证基础响应和列表类型。[线程详情](https://github.com/world-sim-dev/sandai_test/blob/0ac44ce5150bf41490307ac10dcaa1721d7e0802/tests/api/integration/thread/test_threads.py#L137-L176)包含创建前置数据。目标请求为 GET 仍需按写入场景安排隔离数据。缺失文档的回退语义要有专门断言。
4. 从[业务场景和功能用例](https://github.com/world-sim-dev/sisyphus/blob/8a8fb01844ca084c210f38afd776b6eb15ff11eb/backend/internal/workflows/center_coverage.go#L82-L149)核对变更路径、配置键、有效关联与可检验的预期。另验[生成计划](https://github.com/world-sim-dev/sisyphus/blob/8a8fb01844ca084c210f38afd776b6eb15ff11eb/backend/internal/modules/plans/change_selection.go#L103-L137)的轨道和执行记录，区分待人工回归、自动化候选、实际执行和验证通过。

## 2026-12-26 · 分开核对项目绑定、分支脚本与同版执行

**为什么**　[主线的脚本范围判断](https://github.com/world-sim-dev/sisyphus/blob/0d52880e4beaacd3c5a0e266bd6c3f5bdefa68bf/backend/internal/modules/assets/case_scope.go#L47-L71)已区分项目范围和仓库分支范围。指定仓库与分支时，只取[成功扫描修订包含的成员](https://github.com/world-sim-dev/sisyphus/blob/0d52880e4beaacd3c5a0e266bd6c3f5bdefa68bf/backend/internal/modules/assets/case_scope.go#L133-L158)。功能用例即使已绑定自动化节点，该分支仍可能没有可列出的脚本。项目范围有记录也不能证明该版本跑过。

**怎么核**　用同一项目、同一节点分别请求项目清单和指定仓库分支的清单。记录仓库、分支、扫描修订及节点是否属于该次扫描，再独立检查执行报告的修订。没有成功修订时保留接口返回的缺失状态，提示核对分支和扫描记录。不要改用项目总数填充分支列表，也不要自动发起扫描。带实际 Go 处理器、隔离 MySQL 和合成数据的对照见 Orca 任务 136 的 e4186。
