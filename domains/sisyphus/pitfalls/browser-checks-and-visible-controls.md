---
name: sisyphus-browser-checks-and-visible-controls
type: pitfall
created: 2026-12-17
updated: 2026-12-25
tags: [sisyphus, playwright, ci, frontend, accessibility]
links: [sisyphus, sisyphus-frontend-gzip-budget-toolchains]
---

# Sisyphus 浏览器验收要核对跳过项与控件是否可操作

**Why**　2026-12-17 复核 [Sisyphus #152](https://github.com/world-sim-dev/sisyphus/pull/152) 时，[Linux 质量作业](https://github.com/world-sim-dev/sisyphus/actions/runs/49850095625)全部成功，浏览器日志里仍有只在本机后端或 macOS 下运行的测试。按各自条件补跑，发现真实变更分析页的断言沿用旧文案、工作台截图夹具遗漏上线待办接口。主干原图能通过比对，窄屏的目录按钮却仍遮挡「新建用例」。检查整页没有横向溢出，也发现不了两个按钮彼此覆盖。

**How to apply**　复核同一次交付时，分别回答下列问题。

1. **哪些检查实际运行了？** 对照 PR 的精确提交与每个分片的日志，分别统计通过、失败、跳过。检查仓内测试的环境开关。无模型的变更分析和场景维护要用独立的本机 Go 服务，持久化上线单还要有隔离 MySQL 与有权限的空项目。把首次空项目缺失和配置完成后的重跑分别记录。
2. **画面使用什么数据？** 按[视觉回归说明](https://github.com/world-sim-dev/sisyphus/blob/Leslie12H/quality-1216-architecture/docs/design/visual-regression.md)选定相同系统、浏览器修订、视口、时钟、主题和夹具。在锁定的主干和候选上分别禁用基线更新，核查未匹配路由、意外错误态和真实返回的含义。最后一次提交与直接父版本同图，不能排除更早的集成改动。
3. **人能操作吗？** 取按钮与内容的实际边界，逐项检查焦点、点击命中、抽屉开闭、最末一行和最末一个页签。小屏内容高于滚动区时，逐项滚动到标题、负责人、结果和选择框，确认能看、能点且结果有变化。不要把「元素已挂载」当作「用户看得见」。
4. **差异是否确实来自设计调整？** 先修真实的遮挡、缺少的夹具和过时断言。保留原始对比，逐张确认有意变更，限定更新范围。固定新图后再用原阈值关闭更新重复验证。把浏览器夹具与真实后端验收分别列出。

## 脚本能点到，用户却滚不到

2026-12-17 在[整合提交的洞察页](https://github.com/world-sim-dev/sisyphus/blob/5dc18a2bf824a83ee09c3967751cc21d93054730/frontend/src/app/composition/ApplicationComposition.tsx#L488)复现过一次。覆盖图表占满可用高度，下面的上线单列表又被共同父容器裁掉。用滚轮和触屏无法到达。按 Tab 聚焦链接或让脚本把元素滚入视窗，隐藏容器的位置却会改变。此时能成功回到原单，只证明这条链接有效。

从新打开的页面分别验三次。第一轮在可见的内容区滚动鼠标，第二轮模拟手指滑动，第三轮按键盘顺序查找、打开并返回。前两轮在定位器点击或聚焦之前，先测文字所在行的实际矩形与视口交集，再用命中点和坐标点击验证目的地。跨行链接取可见行内的一点，整段包围框的中心可能刚好落在行间空隙。准备空项目和有真实长度的备注、失败历史及上线清单的示例项目，分别检查第一行与最后一项操作。

## 按下时按钮移位，整页没有横滚却发生叠字

2026-12-17 在手工计划详情中复现过一次。操作列的固定背景和卡片字段名都使用 `::before`。指针移入后，固定列样式将标签改为绝对定位，标签不再占据网格位置。备注按钮随之换行，按下时落点变成单元格。即使 DOM 上有列名，伪元素读取了不同的属性，屏幕上也可能看不到字。

检查[备注与历史用例](https://github.com/world-sim-dev/sisyphus/blob/e5150959f5201f7444ccd27b0e4535d44a555ee5/frontend/e2e/plan-detail-scroll.spec.ts#L54-L99)时，在卡片模式逐格比较列名和 `getComputedStyle(td, "::before").content`。滚动到按钮后记录中心，分别用触屏点按、鼠标移入再按下。检查原坐标命中的元素、弹窗内容和关闭后可达的历史行。排查漂移时保留移入前后两个矩形，用[局部样式](https://github.com/world-sim-dev/sisyphus/blob/e5150959f5201f7444ccd27b0e4535d44a555ee5/frontend/src/domains/test-plans/ui/testPlanDrawers.css#L553)让标签继续占位。

双栏页面还要看列的边界。在同一次场景页复验中，768 像素宽时，长场景名越过左栏 78 像素，挡住右侧验证点，整页仍然没有横向滚动。沿用[场景回归用例](https://github.com/world-sim-dev/sisyphus/blob/e5150959f5201f7444ccd27b0e4535d44a555ee5/frontend/e2e/quality-scenarios.spec.ts)，用真实长度的名称，对照按钮、每行文字和所属栏位的矩形。把单栏与双栏切换点前后的宽度都纳入检查。

## 手势指令返回后还要量实际位移

2026-12-17 在 [Linux 第 3 分片](https://github.com/world-sim-dev/sisyphus/actions/runs/49863688352/job/153656017014)中，375 和 390 像素两个用例各调用了 21 次 `Input.synthesizeScrollGesture`。两份轨迹各自最后 20 帧的图片摘要完全相同，面板停在顶部。同版 Chromium 在 macOS 上能滚动。现有证据只说明这次的指令没有引起可见位移，无法确定浏览器内部原因。

可参照[计划详情测试](https://github.com/world-sim-dev/sisyphus/blob/7b348b91c5abe4f08a4c6267fa7289b25c360353/frontend/e2e/plan-detail-scroll.spec.ts#L19-L46)。先求滚动面板和视口的交集，用命中点确认手势从面板内开始。通过 `Input.dispatchTouchEvent` 按帧发送按下、移动、抬起，记录前后的 `scrollTop` 和方向。检查位移下限时要考虑离边界的剩余距离。最后仍要检验按钮能点、弹窗带回原备注、两条历史均可到达。保留原始失败分片，修订后对照同一选集，区分桌面 Chromium 模拟触摸和实体手机测试。

## 按键返回页首后，先确认滚动已经停止

2026-12-17 复核[洞察页的 Linux 第 2 分片](https://github.com/world-sim-dev/sisyphus/actions/runs/49865874875/job/153663798035)时，390 像素的有单和空项目在第二次按 End 后都停在页首。原检查只测目标按钮的中心能不能点。本机对照时，Home 返回途中，面板距顶部还有 101 或 105 像素就已满足条件。可确认的是测试过早允许下一次输入，轨迹无法说明浏览器内部怎样处理了按键。

按[洞察页回归用例](https://github.com/world-sim-dev/sisyphus/blob/719ba457cd56730bd65e1817329b7a6086181432/frontend/e2e/coverage-delivery-scroll.spec.ts#L4-L38)，先找出真正滚动的面板，在输入前监听它的 `scrollend`。轮流按 End、Home、End，每次核对焦点、目标所在边界和连续两帧的位置，再检查目标完全可见、中心命中、按坐标打开的单据正确。如果内容不足一屏或已经在目标边界，可能没有新的滚动事件。此时仍要发送按键并检查位置、命中和跳转。保留空数据和长列表两种情况，分开记录滚轮与键盘结果。

## 分页显示数量后，虚拟树仍可能没展开

2026-12-17，[套件选择器的单测](https://github.com/world-sim-dev/sisyphus/actions/runs/49868685447/job/153673861080)看到「已加载 50 / 共 302 条」就查找第一个复选框，在 Linux 上遇到节点不存在。[组件](https://github.com/world-sim-dev/sisyphus/blob/69674673b07bb797e81c4ac0c3f71f09bd56f16a/frontend/src/domains/suites/ui/PagedSuiteCasePickerDialog.tsx#L85-L113)根据分页结果显示数量，展开键在后续 effect 中更新。本机用 React Profiler 分别观察首条用例和嵌套目录，两次都能采到数量已显示、目标输入框尚未挂载的中间状态。

在[测试](https://github.com/world-sim-dev/sisyphus/blob/69674673b07bb797e81c4ac0c3f71f09bd56f16a/frontend/src/domains/suites/ui/PagedSuiteCasePickerDialog.test.tsx#L38-L58)中，按目标节点值等待复选框出现并启用，把唯一一次点击放在等待函数外。先保持统计请求未完成，验证此时目录禁选、单个用例可选、翻页后选择仍在。再返回统计，检查目录启用和提交时新旧选择共存。做负例时维持页大小与总数，只移除目标用例，验证仍然报缺失。

## 按下和松开时要核对同一个节点

2026-12-17，修正首次等待后，[同组 Linux 测试](https://github.com/world-sim-dev/sisyphus/actions/runs/49870772117/job/153681053049)又有三例选中数停在 244。本机复查发现，Arco 展开目录时会先画出位于 `aria-hidden` 子树的过渡副本，稍后换成正式控件。旧引用可能已脱离页面。仅让测试避开副本，仍会漏掉真实用户按住鼠标时控件恰好被替换的情况。

用 Chromium 挂载实际弹窗，固定接口数据和坐标，记录 `pointerdown`、`pointerup` 命中的复选框身份及随后的 `click`、`change` 和提交参数。按住约 100 毫秒，六次跨过替换时刻的操作都没产生点击。提前松开或延后按下的四次对照均能保存。[只关闭分页树的展开动画](https://github.com/world-sim-dev/sisyphus/blob/5cc04951001f163d9ef4fc33c40ebe0141a2c9ae/frontend/src/domains/suites/ui/PagedSuiteCasePickerDialog.tsx#L108)后，同样十次均保存 245 项，新选和原有的页外用例都在。

[首次按压用例](https://github.com/world-sim-dev/sisyphus/blob/5cc04951001f163d9ef4fc33c40ebe0141a2c9ae/frontend/src/domains/suites/ui/PagedSuiteCasePickerDialog.test.tsx#L38-L63)要检查第一个能点到的控件，包括过渡副本。让统计在按压期间返回，再核对目标身份、勾选和提交内容。其他功能用例按值重新查找常驻控件，只点击一次。故意移除或点错目标时，断言仍应失败。

相关入口见[变更验证说明](https://github.com/world-sim-dev/sisyphus/blob/8ef869cf6acb496b05cefab48c548ed892a268f0/docs/operations/quality-agent.md)、[本机试用](https://j0yswlgboxz.feishu.cn/wiki/KrwkwARkHi7D25kDYPlc2UMCnvf)和[前端预算工具链对照](frontend-gzip-budget-toolchains.md)。

## 扫描日志已连接时，正文可能还没出现

**Why**　2026-12-22 [主线 Frontend quality](https://github.com/world-sim-dev/sisyphus/actions/runs/51013185254/job/157497732700) 失败在 [CaseIndexLiveLogPanel.test.tsx 第 57 行](https://github.com/world-sim-dev/sisyphus/blob/611a98854251d127f0508a5c65082b7cc866f933/frontend/src/domains/automation-cases/ui/CaseIndexLiveLogPanel.test.tsx#L49-L65)。面板已经挂载、连接状态已显示时，首包可能还没到，或界面还没同步正文。等待面板标签后立即同步查询进度文本会读到中间状态。

**How to apply**　2026-12-22 本地隔离实验每轮只改变一个条件，分别仅延迟首包 80 ms、仅延迟界面同步 80 ms，原测试两组各失败 20/20。改为异步等待原文 `Receiving objects: 42%` 出现，保留 41% 已消失、工具栏、非弹窗和订阅等断言，两组各通过 20/20。80 ms 只用于注入延迟。实验说明两条路径都能触发失败，无法据此确定 Linux 当次自然触发路径，也未证明修复已上线。

## 2026-12-25 · 控件可见性和过渡中间帧要分开验证

**Why**　[服务登记脚本](https://github.com/world-sim-dev/sisyphus/blob/5d12fcc06416922cd9fe7bbe5ddbeea1b2a56890/frontend/scripts/version-joint.mjs#L89-L125)使用旧入口名称，未覆盖[管理员手动填写折叠区](https://github.com/world-sim-dev/sisyphus/blob/5d12fcc06416922cd9fe7bbe5ddbeea1b2a56890/frontend/src/pages/releases/versions/RegisteredTargets.tsx#L158-L175)。脚本找不到按钮并不能说明后端拒绝。另一次侧栏候选版验收中，起点和终点截图正常，展开的第一帧却出现标志压住正文、分组标题竖排。单看整页横向滚动宽度也查不到。

**How**　先按真实可见名称操作，核对选项标签、折叠状态、合法与不合法输入，再刷新并由后端断言登记关系。替换了浏览器驱动就单列验证范围。过渡测试从编译后的页面读取网格和侧栏的 CSS 动画，暂停在相同进度，分别测量标志边缘、侧栏宽度、正文起点、图标纵坐标和整页溢出。收起和展开要分开测。根据当时可用宽度显示文字，保持图标位置稳定。再查系统减弱动效、个人偏好和小屏切换。逐帧取样能检查布局，不能用来报告实际帧率。
