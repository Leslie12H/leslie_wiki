---
name: sisyphus-project-isolation-and-historical-evidence
type: pitfall
created: 2026-12-17
updated: 2027-01-01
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

## 2026-12-22 报告与计划切换时，先让旧数据进入缓存

**Why**　请求被拒绝后，界面仍可能显示上一次成功加载的操作。2026-12-22 在 Sisyphus 本地候选 `1d8748081d` 上，用两个合成项目复现。第一次打开含异项目行的报告列表时，页面拒绝整页。先读正常列表、切到另一项目再返回，同样的拒绝却留下本项目旧报告及重命名、导出和删除入口。未显示异项目报告，未触发写操作。本例只证明本地界面沿用旧状态，不能据此推断线上数据泄露。

**How to apply**　每次只改变一个条件，同时核对请求、正文和当前可执行操作。

- 对比首次打开与缓存已有数据两种情况。使用不同项目的同号报告，再给正常列表混入一条错项目记录。拒绝后旧列表、批量选择和操作都应撤下。恢复时只重读当前对象。
- 先打开报告 A，再让 B 慢返回。等待期间回到 A，分别释放 B 的成功和拒绝响应。正文、错误提示、分享与导出入口都必须对应 A。退回列表时也要核对错误栏。
- 对同一计划分别打开列表预览和排期，核对项目、计划和全部子行后再筛失败。仅改变手工行外层用例号与内层用例号中的一个，两个入口应一致拒绝。其他轨道按各自契约验证。
- 定时任务提交后挂起回读，离开再进入，随后释放旧响应。分别测试同一主体重入与换主体。旧页面不得覆盖新数据，新页面要能重查未决状态。强制复用同一个缓存的反例不能替代真实登录流程。

查证入口为 `frontend/src/domains/test-plans/` 下的 `TestPlanPreview.tsx`、`TestPlanReports.tsx`、`useTestPlansController.ts`、`useTestPlanReportingController.ts`，以及 `frontend/src/domains/schedules/application/useSchedulesController.ts`。操作验证另见[浏览器验收与控件可操作性](browser-checks-and-visible-controls.md)。

## 查证入口

- [Sisyphus 平台](../README.md) · [数据字典](https://j0yswlgboxz.feishu.cn/wiki/O5uCwsmaBircL6k9uaOcn9z9n3f) 核对项目键、迁移和留存边界。
- [系统设计](https://j0yswlgboxz.feishu.cn/wiki/T90VwleXUifVE0kfnUlcP7DhnVg) · [业务知识与 AI 取证](https://j0yswlgboxz.feishu.cn/wiki/DgfCwGdaNiSpDSkVvaqcYdJonNg) 核对关系代次、签认事件和取证职责。

## 2026-12-22 自动化用例范围与计划冻结

**Why:** 同一逻辑用例可被多个分支复用。当前资产行的节点和分支会随新扫描变化，按该行过滤可能漏掉仍在另一分支上的成员。排队或失败的扫描也可能比最近成功扫描更新。

**How to apply:** 在同一项目构造双仓、大小写不同的分支、空扫描和跨分支复用 ID。按仓库与精确 ref 找成功修订，逐项比对成员、列表、计数、目录与选例，再重扫并核对计划回读及派发参数中的提交和节点。用实际运行池的授权清单复核 SQL 读取范围，尤其是仓库状态查询。参见 [PR #182](https://github.com/world-sim-dev/sisyphus/pull/182) 的 case_scope_test.go、scan_completion_test.go、scan_identity_mysql_test.go 和 backend/internal/platform/db/runtime_grants_gen.go。验证范围为本地隔离 MySQL 和模拟派发，部署状态另查。

## 2026-12-23 兼容报告里的阈值与明细范围

**为什么要分开核对**　报告快照与快照内嵌的计划可能各带一个通过率阈值。兼容报告保存时，两处取值可能来自不同的代码路径。若用同一个默认值生成演示数据，或用当前计划覆盖历史值，就会掩盖差异。计划的执行汇总还可能包含未写入报告明细的自动化结果，空数组无法单独证明没有执行。

**如何复验**　在同一个合成报告上，只改外层阈值，保持内嵌计划和实测通过率不变。用报告 80%、内嵌计划 100%、通过率 50% 做差异组，再将报告阈值调至 100% 做对照。另验每处单独缺失、合法零值及未包含单项计划的分组报告。分别检查正文、打印视图和 HTML 导出的来源、差异提示及实际通过率。历史值出现冲突时需回查生成依据，不据此推断准入结论。再用含自动化和手工执行的样本，将汇总、收录条数和可追溯的尝试分别核对。

查证从 `backend/internal/modules/plans/http_plan_reports.go` 的 `generatePlanReportCompat`、`http_compat.go` 的 `formatPlanListItemDTO` 和 `compat_state.go`、`compat_state_sql.go` 的快照保存路径开始，再检查 `frontend/src/domains/test-plans/ui/reports/TestPlanReports.tsx` 的正文和导出。上述差异由本地源码和脱敏样本确认，线上报告按实际版本另查。

## 2026-12-23 定时回执、原始尝试与失败分页

**Why**　调度器可以先预留运行号。只看回执顶层的单号，可能点到尚未创建的运行。派发成功后，首次失败和复验通过又可以共用同一运行号。详情默认取最新尝试时，首败会被复验结果覆盖。即使尝试选对了，先取一页再筛失败，仍可能把后页失败显示成零条。

**How to apply**　从当前项目、策略 ID 和已完成的派发响应确认目标。区分计划轮次与套件运行，核对响应中的运行号、尝试号和触发来源。缺少证据时保留回执并说明缺口，避免按套件名称或时间猜关联。无回执只能说明当前查询未返回记录。

- 用同一单号构造第 1 次失败、第 2 次通过，分别核对详情、用例结果、工件归属和刷新后的链接。另试不存在的第 3 次及同号异项目，确保不会回退到最新一次。
- 把 50 条通过放在前面，第 51、53 条设为失败，第 52 条设为错误。按项目、尝试和状态先过滤再取页。翻页核对游标、匹配总数和去重，合并失败与错误时对照原始明细。
- 复核入口在 Sisyphus 的 `backend/internal/modules/plans/store_sql_triggers.go`、`backend/internal/workflows/trigger_reconciliation.go`、`backend/internal/modules/runs` 与 `frontend/src/pages/trigger-policies/ScheduleHistory.tsx`。先核实目标版本的读接口。此次对照使用本机临时 MySQL 与合成数据，线上行为需按部署版本另验。

## 2026-12-23 运行来源与返回路径

**为什么会漏看**　运行列表按 `trigger_type` 精确筛选。同一个 Webhook 词在不同路径有不同含义。策略入口的 `kind=webhook` 在调度对账中匹配运行来源 `trigger`，仓库扫描的回调则写入 `webhook`。如果列表把两者都叫 Webhook，选择其中一种时就可能误判没有运行。查证入口见 `backend/internal/workflows/trigger_reconciliation.go` 的 `matchesTriggerSource`、`case_scan_dispatch.go` 和 `backend/internal/modules/runs/list_filter.go`。

**怎么验**　用独立项目同时检查来源菜单、地址栏、请求的 `trigger_type`、结果行和详情。新旧名称对照要落到实际值上。另设一个没有匹配记录的来源，刷新后保留选中值和空态，未知来源按原值呈现。合成数据只验证交互，生产来源及回调是否真的发生需核对实际记录。

从第二条定时任务或策略的回执进详情，切换尝试、刷新，再关闭。返回只在当前项目内按策略类型和编号恢复，原对象不在列表时提示重新选择。返回线索只用于导航，实际归属仍按回执与运行服务核对。抽屉里若有展开的选项菜单，按一次 Esc 应收起菜单并保留焦点，再按才关闭抽屉。用实际浏览器复查，单测模拟选择时还要断言真实选值和请求参数。

## 2026-12-23 V5 历史跨页排序与解绑确认

**Why**　多任务定时历史按时间倒序。较新记录的 ID 可能更小，Go 输出整秒或前端只比较毫秒都会把两条记录误判为同刻，进而按 ID 拒收合法整页。解绑也有类似的辨识问题。删除后按相同角色和环境重建，界面看起来没变，旧确认却可能删掉新关系。

**How to apply**　用本机 MySQL 和 Go 路由复跑，分别核对前端实际接收的顺序和数据库最终保留的关系。

- **历史**　同项目选两个任务，把两条记录放在相邻页的页尾和页首。完全同刻应按 ID 降序。再让小 ID 晚一微秒（同秒内 `.100002` 对 `.100001`），应由小 ID 在前。另将两行放在同页，验证正序接收、反转拒收。按项目和游标 ID 回查完整的 `(created_at, id)`，逐页拼接与全量排序比对，确保无漏重。检查 `backend/internal/modules/plans/` 下的 `schedule_history.go`、`store_sql_triggers.go` 和 `frontend/src/domains/triggers/api/triggersApi.ts`，从 `DATETIME(6)` 到 Go UTC RFC3339Nano 输出、前端补齐小数位比较和游标续查都须保留微秒。
- **解绑**　保留用户看到的关系版本，另一会话删除再同配置重建，另测只改环境。预读发现变化就停止并请用户重新核对。再把重建安排在预读之后，用原版本发 `If-Match` 到 `/confirmed`，在同一条 DELETE 中匹配项目、关系两端和包含绑定行 ID 的版本。旧确认应返回 409，回读新行及角色、环境仍在。禁止换用最新版本或回退到无条件删除。
- **逐入口验收**　从 `backend/internal/modules/assets/` 的 `http.go`、`http_bindings.go`、`binding_version.go` 反查调用方。分别检查关系面板 `CaseRelations.tsx` 与脑图抽屉 `ManualCaseMindDetailDrawer.tsx` 的实际请求。两处解绑均应携带原版本。兼容的旧 DELETE 仍可无条件删除重建行，需单独回放。
- **脑图绑定列表**　首读 500 曾同时显示错误和“未绑定”。在本机用 `ManualCaseMindDetailDrawer.test` 模拟 500、响应结构异常和合法空列表，只有最后一种能显示零条，未核实前禁用增删。另从一条绑定开始，让 DELETE 返回 204、随后 GET 失败，界面须分开提示“解绑成功，列表未核实”。点一次刷新后才返回空列表，核对零条提示此时出现，累计 GET 三次、DELETE 一次。延迟回读，分别切换项目和用例，确认旧响应不覆盖当前列表。组件桩验证请求与界面，真实服务的持久化结果需独立回读。
- **并发添加**　首读为空不能保证提交时仍为空。A 读空后，让 B 为同项目、同功能和脚本创建带非默认角色及环境的绑定。捕获真实组件点击添加的路径和请求体，在本机隔离库按相同前置条件分别回放。旧 `POST /bindings` 兼容更新，可返回 201 并覆盖角色、清空环境。两处添加都应走仅新增的 `POST /bindings/create`，冲突返回 409 后直接查库确认 B 的角色和环境均未变。界面须撤掉旧零条提示，刷新后显示已有关系，添加请求仍只有一次。
- **窄屏抽屉**　Ego Lite 中按钮能点时，固定 460px 的右侧抽屉在 390px 视口仍会从左侧裁掉 70px，连解绑结果都读不全。在主应用浮层容器下对照 320px、390px 和桌面宽度，量抽屉与添加、刷新按钮的左右边界，核对均在视口内。检查实际截图中的标题、提示和按钮文字，再点击验证。用长列表滚到底，核对滚动位置和末行可达性。视口模拟与真机结果分开记录。

## 2026-12-24 功能用例分页与场景引用

**为什么会漏用例**　目录记录总数，用例列表、场景列表各自分页。用首屏用例去匹配场景引用，会让后几页已有的用例在场景内消失。把这一屏当全量，还会让运行范围比使用者选中的目录小。导入的脑图可能只带节点路径，步骤为空不能推断没有验收内容。

**如何复核**　从[功能用例改版](https://github.com/world-sim-dev/sisyphus/pull/204)核对代码和合入状态，按以下顺序对照。

1. 先看 [manual-case-modules 的响应头](https://github.com/world-sim-dev/sisyphus/blob/4d66f5d0d1e06dfaa089aed452c88410d4e88105/backend/internal/modules/assets/http_compat.go#L288-L308)。项目总数取 `X-Total-Case-Count`，该列表各目录的 `case_count` 是直属数量，浏览子树时才逐层累加。搜索结果仅标当前加载的匹配数。其他树接口可能已聚合，不能套用这里的加总方式。
2. 按[场景引用的原顺序](https://github.com/world-sim-dev/sisyphus/blob/4d66f5d0d1e06dfaa089aed452c88410d4e88105/frontend/src/domains/manual-cases/ui/workspace/useScenarioOutline.ts)找出缺失编号，按项目分批补读。补读项只供浏览和定位，不写入分页游标或导出选集。把未找到、读取失败、筛选隐藏和真实空场景分开核对。
3. 用第二页场景、同一用例被多个场景引用、跨项目同号、深层子目录、超过一页的未分组用例做回归。发起整组执行时，若当前页没有加载到全部用例，按目录补齐编号，数量不符就让用户刷新。回到脑图确认路径与来源。待签数取[当前项目的场景页](https://github.com/world-sim-dev/sisyphus/blob/4d66f5d0d1e06dfaa089aed452c88410d4e88105/backend/internal/modules/assets/scenario_page.go#L82-L120)，展开详情才查证据。

## 2026-12-25 从服务变更定位用例时，区分匹配与实际覆盖

**Why**　同一个路径可能落在多个场景。上海专属场景也可能与美西共用一份代码。计费目录能匹配到积分用例，但不能推断它验证过发票渠道切换。把路径数或关联条数当作测试覆盖率，会把这些缺口掩盖掉。

**How**　以每个项目、服务和地区的前态及候选提交为一组，记录文件树两端的增删改。按 [directScope](https://github.com/world-sim-dev/sisyphus/blob/bb20ba5d997c296498075691902ee01495c75e09/backend/internal/modules/assets/scenario_context.go#L86-L118) 使用完整路径或带斜杠的目录边界匹配，再核仓库和环境。项目内按场景 ID 查关联用例，在同一服务的同组比较内对命中路径去重。单列环境不符、只有相邻业务用例和完全未关联的场景。离线路径比较没有执行运行时授权、配置键与依赖判断，正式审查以当次报告为准。

补用例时先按项目拆文件。[XMind 解析器](https://github.com/world-sim-dev/sisyphus/blob/bb20ba5d997c296498075691902ee01495c75e09/backend/internal/modules/assets/xmind.go#L36-L157) 只读取第一张工作表，未标记的叶子默认是 P1，标优先级的父节点也会成为用例。把前置、操作串成一条路径，末端写明用例标题和预期，优先级只标在末端。若把操作与预期画成两个叶子，预览会多出一条用例。在目标项目核对预览的目录、用例数、优先级和同名冲突。导入后还需单独核对场景关联与执行结果。

## 2026-12-25 快速执行切项目时，分开观察路由、表单和新数据

[首轮 CI](https://github.com/world-sim-dev/sisyphus/actions/runs/51705403221/job/159838677020) 在 [QuickExecutionScope.test.tsx](https://github.com/world-sim-dev/sisyphus/blob/224060aae8a028e464ef6b7c718ef78612e77403/frontend/src/app/composition/QuickExecutionScope.test.tsx#L84-L87) 第 85 行读到旧搜索词。该次日志没有记录当时的页面项目名。相同前端代码的本机隔离探针把项目 3 的套件响应挂起，观察到内存路由已变、页面仍标项目 1 的时段。项目 3 首次显示时旧表单已卸载，搜索词为空，新套件尚未返回。该探针能解释测试的时间差，没有证明生产环境发生串项。

**Why**　路由通知订阅者和 React 更新页面可以发生在不同时间。[快速执行页](https://github.com/world-sim-dev/sisyphus/blob/224060aae8a028e464ef6b7c718ef78612e77403/frontend/src/app/composition/ApplicationComposition.tsx#L436-L440) 通过项目与用户标识重建表单。只等路径变化可能读到旧页，只等新请求完成又会漏掉新页刚显示时的错误。

**How to apply**　取消切换时核原草稿。确认切换后挂起新项目的套件查询，同时记录首个目标项目标题、表单节点和请求归属。看到新项目名就检查旧表单已卸载、旧搜索词与选项已清空。最后放回新结果，再放回旧项目的迟到响应，确认选择和默认值始终属于新项目。

## 2026-12-25 · 三阶段验证没有计划，先查扫描成员和 CI 跳过项

**Why**　[三阶段集成测试](https://github.com/world-sim-dev/sisyphus/blob/5d12fcc06416922cd9fe7bbe5ddbeea1b2a56890/backend/internal/bootstrap/ci_runs_fourpool_mysql_test.go#L282-L315)在扫描后又手工写入同名用例，路径相同但 ID 与本次扫描成员不同。场景能匹配，计划仍会缺失。另一条测试直接使用空计划，掩盖了首个缺口。分权限账号或独立 MySQL socket 未提供时，相关测试会跳过，测试命令仍可成功退出。

**How to apply**　先对照 [场景成员解析](https://github.com/world-sim-dev/sisyphus/blob/5d12fcc06416922cd9fe7bbe5ddbeea1b2a56890/backend/internal/modules/assets/scenario_versions.go) 与页面实际读取的用例列表。固定项目、仓库、分支、提交和扫描修订，选择正确的成员 ID，核对绑定与报告缺口，再验证可执行计划、运行记录和业务结果。让第二次扫描排队、成功，分别验证新建与旧请求重放的运行号和落库提交。用 `go test -json` 核对必跑测试都有终态及其跳过原因，单列基础环境、分权限环境和历史样本结果。

## 2026-12-25 · 用旧写入器准备历史回放样本

**Why**　[历史回放](https://github.com/world-sim-dev/sisyphus/blob/5d12fcc06416922cd9fe7bbe5ddbeea1b2a56890/backend/internal/modules/runs/project_replay_mysql_test.go#L21-L56)只建到 0014 就调用新版写入代码，后者已依赖 [0024 的写入保护](https://github.com/world-sim-dev/sisyphus/pull/178)，会在准备数据时先报 1146。此时尚未开始升级。

**How to apply**　用[引入保护前的版本](https://github.com/world-sim-dev/sisyphus/commit/d39a3139b4f4d9c2b0df54e59ae21fcef518571c)在独立离线实例生成样本。先核对相同历史版本的迁移文件无差异，再用候选版本升级。含旧式对象链接的 0015 审查须验证预检拒绝、无迁移和原记录保留。0023 正例要验证重复升级零新增、两区结果回读、跨项目引用拒绝与旧制品仍未核验。保留保护表约束，不能为通过旧测试降低当前权限检查。

## 初始化前核对项目列表结构

**为什么**　同一项目的仓库列表和管线列表可能分别返回裸数组和带 `items` 的对象。同一路由带不带分页游标也可能改变结构。解码失败时默认返回空数组，会让初始化脚本重复创建已有资源。

**怎么核**　从已注册的路由找到实际处理器，逐组记录请求参数与实收结构。分别测裸数组、`{"items":[]}` 及两种结构的非空样本。只接受该组约定的结构，缺字段、值为 `null`、类型错误或行缺少匹配键时停止写入。读完全部分页再按项目和业务键匹配，零项才创建，唯一命中则复用，重复命中停下核对。启动时真实请求只证明当次返回，适配后的离线回放不证明重新启动已写入成功。
