---
name: sisyphus-prototype-motion-acceptance
type: pitfall
created: 2026-12-25
updated: 2026-12-26
tags: [sisyphus, frontend, accessibility, motion]
links: [sisyphus, sisyphus-frontend-gzip-budget-toolchains]
---

# 复核原型动效时还要验操作含义和过程

**Why:** 2026-12-25 对比 2026-12-22 确认的 5e28 样品和 Sisyphus 99f3f2bf 的本地构建。样品左上操作能折叠侧栏，暂停动效在右上菜单。实装左上“Ⅱ”用于暂停页面动效。两者的用途、操作位置、过渡过程都不同。仅凭页面打开后的截图无法发现这些偏差。

**How to apply:** 先用 [设计协作记录](https://github.com/world-sim-dev/sisyphus/blob/99f3f2bf2a400d4335dd0702e7700c0764a8051b/docs/design/v5-collaboration.md) 确认原型版本。用 [AppShell](https://github.com/world-sim-dev/sisyphus/blob/99f3f2bf2a400d4335dd0702e7700c0764a8051b/frontend/src/app/layout/AppShell.tsx#L376-L378) 和对应样式追到实际事件。每次按以下步骤重测。

1. 同一视口和缩放下，从相同初始状态点击，分别记下操作的可访问名称、目标、过渡属性、起止尺寸和最终状态。收起侧栏后还要能靠图标和键盘继续导航。
2. 对页签、复选框和菜单同时验按下、变化中和完成三段。分别观察选中指示是否跟随、内容是否衔接、焦点是否正确。样品数据联动与真实业务写入能力分开验收。
3. 分别测系统默认、手动暂停、刷新恢复、系统减少动态效果、运行中切换系统偏好。手动选择和系统限制分开记录。按钮应能说明当前状态，系统减少动态效果时所有核心工作仍可完成。
4. 保存原型和实装的对照证据，标清本地、隔离或生产。另做的交互演示只能说明设计意图，不能算作产品已交付。

## 2026-12-26 · 侧栏折叠后的二级入口和提示位置

**Why**　桌面布局可以隐藏顶栏，折叠又能隐藏侧栏子项。两个条件相交时，用户失去二级入口。不同模块用导航或页签表达同一用途，检查单一角色会漏测。项目、导航、账户的提示即使共用相同 CSS，绝对定位的参照容器也可能不同。见 [Sisyphus 侧栏修订](https://github.com/world-sim-dev/sisyphus/pull/212)。

**How to apply**　用[导航回归用例](https://github.com/world-sim-dev/sisyphus/pull/212/files)对照当前断点，在断点前后各一像素和中间宽度分别展开、收起、打开移动抽屉。逐个验证设置、交付质量和工作台子项能获得焦点且能点击。鼠标和键盘分别触发项目、导航、账户提示，量提示框左缘到侧栏右缘的实际间隔，排除原生与自定义提示重叠。用带浮动控件的页面验证菜单层级，按 Esc 检查焦点归还。关闭动效后直接加载项目管理页，检查计算样式，区分实际复现和单靠静态导入顺序推测的风险。

## 2026-12-26 · 滚动定位与切换项目都要观测实际界面

**Why**　[导航实测修订](https://github.com/world-sim-dev/sisyphus/commit/c91033b1826094e624e5a2a9495e19dbb3977714)中，提示为了越过滚动容器边界而参照外侧栏定位。在 1024 × 450 像素的本地窗口，滚动 94 像素就让提示纵向偏离 94 像素。只量第一行会漏掉。另一次[切换项目检查](https://github.com/world-sim-dev/sisyphus/actions/runs/51818184515/job/160200817222)也显示，路由状态和界面更新可以有先后。同步观察路由发布的 8 次隔离对照里，发布当下仍然显示旧项目与旧筛选。

**How to apply**　把最后一项滚动至可见，确认滚动量非零，依次用键盘和鼠标触发，测图标与提示中心的纵向距离。检查项目切换时，[先让新项目的套件请求保持未返回](https://github.com/world-sim-dev/sisyphus/blob/c91033b1826094e624e5a2a9495e19dbb3977714/frontend/src/app/composition/QuickExecutionScope.test.tsx#L70-L99)，从项目按钮确认目标界面已出现，立刻核对旧筛选、Git 引用与用例值，再放开请求核对新数据。负例只在临时副本去掉快速执行表单的项目隔离，验证残留能被测试抓到，恢复后重跑。

## 2026-12-26 · 页面还未打开时如何区分功能失败与导航超时

**为什么会误判**　[运行选项用例](https://github.com/world-sim-dev/sisyphus/blob/0d52880e4beaacd3c5a0e266bd6c3f5bdefa68bf/frontend/e2e/ai-ui-runtime-options.spec.ts#L15-L24)先设置默认等待时限再打开页面。[浏览器配置](https://github.com/world-sim-dev/sisyphus/blob/0d52880e4beaacd3c5a0e266bd6c3f5bdefa68bf/frontend/playwright.config.ts)默认启动本地开发服务，多个用例可以同时请求开发模块。用例名称描述的是后续业务操作，不能从名称判断执行到了哪一步。

**如何核对**　对照[原失败作业](https://github.com/world-sim-dev/sisyphus/actions/runs/51823811312/job/160218752719)和[同提交重跑](https://github.com/world-sim-dev/sisyphus/actions/runs/51823811312/job/160223061928)。在追踪制品过期前校验摘要，再用同一时钟比较导航起止、脚本请求、首次业务接口及首次控件断言。超时后才发出的请求要单列，不能倒推为先前失败的原因。以同一提交、同一路由和相同模拟接口做开发服务与打包预览对照，分别记录页面加载和按钮出现时间。本机无法复现时保留未决原因，不能把开发服务超时换算为生产时延。详见 Orca 任务 136 的主线验收与浏览器启动对照。
