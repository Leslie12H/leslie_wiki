---
name: ci-scope-and-indirect-gates
type: discipline
created: 2026-09-22
updated: 2026-12-30
tags: [ci, testing, dependency, sand-eval]
links: []
---

# 收窄 CI 时检查间接门禁

**Why:** 删除 workflow 中的文档 job 并不等于业务 CI 不再依赖文档：分类器可能读取文档清单以推导变更范围，生成物检查也可能通过依赖图先执行目录、预算等检查。只看 Actions job 数量会遗漏这些间接阻塞。

**How to apply:** 从路径分类默认值、job 条件、步骤条件和检查器依赖图四层核对。运行时生成物与文档生成物分开选择；工具自检由工具输入变化触发。为纯文档、普通业务、规则包、工具自身和未知路径保留样例，并验证选中的检查失败、取消或意外跳过仍导致聚合失败。并行 job 时长不可直接相加作为墙钟收益。

纯测试文件可以比生产源码窄，但判据必须由路径形状明确定义：叶子 `test_*.py` 或前端测试文件只跑自身/related 测试；`conftest.py`、共享 helper、fixture 与无法分类的路径回退全量。前端测试改动仍需全量 typecheck，因为类型关系跨文件；生产前端源码则跑分片测试、typecheck 与 Vite build。

旧提交被新提交取代不是测试失败。验证和镜像构建可以按 job + matrix shard 取消旧运行；部署必须保持串行且不可被取消。轮到部署时再次比较分支 tip：若已过期，记录摘要并成功跳过，不能用 `setFailed` 把正常淘汰制造成环境红灯。Collect 这类有负向依赖边界的套件，合并 workflow 时要先在未安装上游依赖的环境运行 shared boundary，再安装完整依赖跑其余用例，否则“合并成一个 job”会静默删除原保护。

实现与当前状态只查源：

- [Sand Eval CI 收窄 PR #1621](https://github.com/world-sim-dev/sandai-data-smith/pull/1621)。合并、检查结果与部署状态以 PR 和对应 run 为准。
- 仓库 `sand-eval/platform/scripts/select_tests.py`：路径、输入与检查选择。
- 仓库 `.github/workflows/sand-eval-platform-gate.yml`：步骤条件与最终结果聚合。
- 仓库 `sand-eval/scripts/ai_native/run_gates.py`：检查之间的依赖。
- 仓库 `sand-eval/platform/scripts/change-scope-contract.json`：文档、生产源码、叶子测试、共享测试 helper、规则、Collect、工具、未知路径与 Draft 的闭合样例。

本地 macOS 的 `/var` 与 `/private/var` 临时路径别名也可能让依赖 lexical 路径的结构夹具失败；先用规范化 TMPDIR 复核，再判断是否改坏业务代码。

## PR 事件与浅克隆的比较对象

**Why:** GitHub 的事件 base SHA 与稍后 checkout 的合并引用所用 base 可能不同。浅克隆即使包含合并提交的两个父提交，也不保证含事件中要比较的旧 base；路径检测可能在业务测试前以 `bad object` 失败。

**How to apply:** 对照事件中的 base/head、checkout 日志中的实际合并父提交和 fetch 深度；用事件给定的精确两个 SHA 补取比较对象，不以猜测加深若干层替代。以本地真实 Git 浅克隆验证缺失对象、成功补取和路径筛选，确认 push 事件仍保持原语义。CI report 成功不能覆盖上游变更检测失败，检查各必需 job 的实际状态。证据与修复指针：[Maxwell PR #355](https://github.com/world-sim-dev/maxwell-ai/pull/355) 及仓库 `docs/verification/2026-10-15-candidate-runner-handoff.md`；当前运行状态回到 PR 查询。

## 2026-12-30 · 首条结果能证明跑了哪份测试吗

**为什么**　计划声明了要跑什么，完成计数说明收到了多少结果，授权通过说明允许执行。三者都不能证明执行端检出了预期测试。分支会移动，不能用当前引用倒推历史。

**怎么复核**　把同一轮的证据按来源排开。

- 产品构建查制品对应的构建记录。工作流查本次运行实际载入的定义修订。两者都不能代填测试版本。
- 测试版本查选例时测试仓的成功扫描快照，确认用例属于该修订。预期取执行前冻结的仓库与修订组合，先与快照核对，不能拿结果反填。
- 按轮次和用例取首次尝试的原始回执，分别记录执行端报告的仓库、修订和判定。重试或改判另列，首条缺失就标未知。

**纯内存对照**　用 A、B 表示两个仓库，甲、乙表示两个修订。固定产品 A 甲、工作流、用例、授权、计数和首条判定，预期测试为 B 乙，报告仓库固定为 B。每次从同一份样本开始，只替换首条回执中的报告修订。

| 报告修订 | 版本核对结论 |
| --- | --- |
| 缺失 | 证据不足，不能判匹配 |
| 甲 | 与预期冲突，即使与产品修订相同 |
| 乙 | 自报与预期一致，允许产品与测试异仓异值 |

另从匹配样本只把报告仓库换成 A，保留乙。跨仓同值仍应判仓库不符。分别记录每组的实际判定与预期，若只看总数，各组无法区分。即使自报匹配，也要独立核对同次执行的检出记录与实际加载的测试内容。此对照只检验版本判断，不能据此正式放行。

**脚本复核（2026-12-30）**　zsh 可能把变量后的冒号解析为修饰符，拼接字符串用 `${label}:B`。Bash 的 `PIPESTATUS` 不适用于 zsh。显式选定解释器，在准备阶段前注册退出清理钩子，结束后独立回查残留，避免状态读取出错时跳过清理。
