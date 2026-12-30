---
name: sisyphus-suite-scope-and-report-isolation
type: pitfall
created: 2026-12-30
updated: 2026-12-30
tags: [sisyphus, cli, pytest, runner, rollback]
links: [sisyphus-scheduled-dispatch-verification, sisyphus-scan-and-release-evidence]
---

# Sisyphus 套件选集与报告隔离验收

**Why:** 省略范围表示沿用套件配置。明确全量的套件可以跑全量，单节点套件仍只跑该节点。显式传入 `nodeids: []` 或 `paths: []` 表示没有有效目标，应拒绝创建运行。不要把空数组删掉再重试，也不要从这些实验推断 `null` 的语义。

## 混用版本时，在哪一步会失真

2026-12-30 的隔离对照使用[旧版 bb20ba5d](https://github.com/world-sim-dev/sisyphus/tree/bb20ba5d997c296498075691902ee01495c75e09)和本地 0029 移植候选 `309b57037`。以下各行分别定位不同环节。

| 对照 | 观察与判断 |
|---|---|
| 旧 CLI → 候选 API | 命令行省略 `--nodeid`，请求体实际含 `"nodeids":[]`，HTTP 422，CLI 退出码 6。排查流水线要看序列化后的字段。 |
| 旧 API → 两版 Runner | 套件目录为 `tests`，分别传两种空数组或未知环境名，旧 API 均返回 201，封存命令为 `python -m pytest -- tests`。抽取命令交给两版 Runner 都跑了两条。范围在封存前已扩大，单换 Runner 无法恢复原意。 |
| 候选 Worker → 旧 Runner | 单节点命令实跑一条，旧 Runner 却把预埋旧 JUnit 的另一条也写入 summary。候选 Runner 只报本轮一条。只核 pytest 退出码会漏掉污染。 |
| 同一修订切回旧 API | 模拟绑定运行失败且缺扫描回调，候选从运行终态推导失败，日志显示已完成，原有效索引仍有两项。旧 API 读回排队、未完成。先查[原运行和回调](scan-and-release-evidence.md)，避免按展示状态重复扫描。 |

## 如何验收同一轮执行

**How to apply:** 在隔离仓放两个节点，一个断言目标环境，另一个一旦执行就失败。预埋含第三个节点的旧 JUnit。第二个节点检出越界执行，第三个检出旧报告混入。

1. 固定项目、测试仓提交、扫描修订、套件和环境。分别测全量与单节点套件省略范围，再测显式空集、路径和节点同时指定、环境冲突及未索引节点。拒绝时查 HTTP 422 和运行、尝试、Job 零新增。定时还要查拒绝码和同槽重放次数，回执完成也可能表示拒绝已记录。
2. 对合法单选，从[定时历史](scheduled-dispatch-verification.md)定位运行号，再锁定尝试号。逐项对照批准节点、计划、Worker 解封后的 Job 命令、实选和实跑的完整 nodeid，保留参数后缀和重复次数。核对检出提交和实际环境，排除误跑另一个版本。
3. 按同一运行与尝试读回 case-results、归档 JUnit 和 summary。核对节点及结果，确认只含目标一条。若命令正确但实选不同，查收集与过滤。实跑正确但报告多项，查工作区残留、报告来源和归档绑定。

## 升级和回退都先停派

冻结手工、流水线和定时入口，排空在途 Job 与待领任务。未知回执按原号对账，无法确认时保持停派，不重放。核实实际镜像，隔离旧 API 写流量，升级发送空数组的客户端，配套切换 Worker 和 Runner。恢复前在隔离环境复验上述对照。

回退保留原对象、回执和历史记录，核对旧版可读性、封存解读及扫描展示。旧版能读历史不能证明能安全重放。若入口无法拦截空数组、双选及未知或冲突环境，或旧 Runner 无法保证每次尝试使用干净工作区，继续隔离对应入口。出现拒绝后建单、重复派发或历史漂移即停止。

## 证据边界

2026-12-30 [四项合入后的固定主线](https://github.com/world-sim-dev/sisyphus/commit/171f2ceb12ebf14e4be43b57b1363edeb29fe0ff)与[质量检查首轮 11/11](https://github.com/world-sim-dev/sisyphus/actions/runs/52726837029/attempts/1)单独查证。主线隔离复核使用真实 MySQL 四池、API、Worker、Node CLI、Python 扫描和 pytest，验证正常回调、二选一及报告读回。测试仓和时窗为合成输入，Kubernetes 请求由本地替身接收，对象存储为内存或离线替身。旧 API 扩围来自 0029 移植实验，其余混版反例来自独立复核。未验证跨版 Worker 双向解封、线上部署、真实 Pod、云端归档或浏览器展示。
