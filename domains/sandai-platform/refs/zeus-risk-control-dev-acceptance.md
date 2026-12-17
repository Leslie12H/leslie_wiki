---
name: zeus-risk-control-dev-acceptance
type: reference
created: 2026-12-17
updated: 2026-12-17
tags: [sandai, zeus, openapi, risk-control, testing]
links: [sandai-api-platform-development-entrypoints]
---

# Zeus 风控和错误映射的 Dev 验收入口

**Why:** 2026-12-17 验收 [Zeus #591](https://github.com/world-sim-dev/zeus/pull/591) 和 [Zeus #592](https://github.com/world-sim-dev/zeus/pull/592) 时，Dev 使用两个 PR 提交的联合镜像，管理端登录后可以读写规则，开放平台的组织鉴权仍需单独确认。管理端回读历史任务会用当前接口展示历史结果，不能当作联合版本上新提交的生成任务。

**How to apply:**

1. 从 [Magi Dev 联合部署作业](https://github.com/world-sim-dev/zeus/actions/runs/49972085742) 和 [联合提交](https://github.com/world-sim-dev/zeus/commit/d2d402db55d5e8f9e5a02804c27fc5bb02748ec6) 了解发布回执格式。每次核对实际部署 SHA 是否包含两个待测 head，并核对 Platform、OpenAPI 和 Task Dispatcher 的就绪回执。
2. 用 Dev Admin 在目标区域回读规则、目标模型和命中日志，用新建即停用、版本冲突、状态流转及停用回读验收规则管理。生效用例只匹配确认的 QA 组织与一次性安全标识，留出接口报告的规则传播时间。配套 UI 和权限目录见 [Zeus Admin #49](https://github.com/world-sim-dev/zeus-admin/pull/49)。
3. 在 [中文 Dev 开放平台](https://platform-cn-dev.sandaii.cn/app/keys/) 使用 QA 组织签发临时 Key。共享 Dev API origin 的旧页面路由在 2026-12-17 显示已退役。用临时 Key 发起受控生成，并对照任务终态、原模型与改派模型、退款状态及命中入口。最后回读规则停用并验证临时 Key 失效。
4. 方舟公网未知路径可能先在网关返回 403。应用错误映射应使用在服路由及对应的业务输入验证，核对响应里的 Request ID。先做匿名冒烟，再用已认证请求区分错误映射和鉴权前置结果。


## 2026-12-17 本地回归判读

本地派发与账务集成使用绑定回环地址的临时 MySQL、Redis 和专用测试库。退款过期用例同时依赖应用时间与数据库 UTC 时间，先对齐 JVM 与 MySQL 时区，再在同一环境用 Dev 基线提交复核剩余失败。

正则配置、规则编译、历史命中和当前版本数据面是不同层次的证据。发布验收中，如组合规则测试在不同轮次给出不同结果，保留失败回执，并增加当前 Dev 的匹配与未匹配对照。公开错误码沿联合提交的 V2、方舟错误分类器及任务失败投影回查。


## 2026-12-17 公网复验补记

Magi Dev 的 Batch Dispatcher 是独立发布目标。GitHub Actions 的 Dev 联合部署成功仅说明所选组件已经更新，验收 Batch 行级错误与风控前应回读该 Worker 标签或找到包含该 Worker 的最新发布回执。该次回查入口为 [在线联合发布](https://github.com/world-sim-dev/zeus/actions/runs/49972085742) 和 [当时可确认的 Batch Worker 发布](https://github.com/world-sim-dev/zeus/actions/runs/49543036780)。

Batch 的 `status=running` 可同时有 `pause.reason=insufficient_credits`。先看暂停原因、进度和截止时间，再解释结果接口的 HTTP 200 与空 JSONL。QA 余额紧张时先验证可退款任务，再验证净扣费任务。匹配与未匹配的只读账务对照可使用不会建单的测试素材请求，记录是否进入下游校验，避免额外生成消耗。完整验收同时保留公网响应、Admin 终态、余额前后和规则停用与 Key 失效回读。


## 2026-12-17 Batch Worker 升级复验

已有独立 Worker 时，Magi 部署可选择香港 Dev 的 Batch Dispatcher 单一角色。在 [该次独立发布](https://github.com/world-sim-dev/zeus/actions/runs/50009593541) 核对预检的工作负载、旧镜像、新镜像和就绪回执，再用 JSONL 区分整批 HTTP 状态、单行错误及无扣费终态。

线上规则漏拦可先按同一部署实例对齐请求 Trace、Admin 命中记录、规则版本和 Prometheus 求值错误指标。聚合指标观测到同窗口事件时，仍应读取与目标 Trace 对应的应用日志完成单请求归因。常规正反例通过只覆盖本轮样本。

## 2026-12-17 ApiService 异步失败矩阵验收

公网创建和建单后的回调会走不同的错误路径。Batch 有 `task_id=null` 的错误行时，可以记录行级准入结果，建单后的失败需要关联 Athena Job ID、平台 Task ID 和该行结果。

从 [Zeus #592](https://github.com/world-sim-dev/zeus/pull/592) 的 ApiService 上报矩阵逐行列出 `failed_stage`、`failed_pre_processor_type`、`failed_error_code` 和独立状态分支。用联合提交的隔离回放检查任务失败字段、退款原因与幂等、V2 查询、方舟查询和 Batch JSONL。外部依赖异常、截止时间和未知码可以用合成回执覆盖，另取真实 Dev 同任务回执验收上游上报与账务。案例表应记录每条证据的环境、产生阶段、版本及对应 ID。

## 2026-12-17 双区 Staging 规则数据与 SDK 入参

上线验收应同时回读规则列表、命中日志和规则快照。2026-12-17 的 [双区镜像发布](https://github.com/world-sim-dev/zeus/actions/runs/50025325472) 四个组件全就绪，已授权的目标模型目录和任务详情可读，两区规则列表及命中日志仍是 502。区域组件的快照加载报 BadSqlGrammarException，日志仅记录异常类和最后有效版本。用 [风控表迁移文件](https://github.com/world-sim-dev/zeus/blob/d2d402db55d5e8f9e5a02804c27fc5bb02748ec6/modules/domain/src/main/resources/db/migration/V20261216__risk_control_rules.sql) 对照两个目标库的迁移回执和只读表结构。创建结果未确认时用唯一规则名回查，再决定是否重试；测试规则初始停用并限定 QA 组织和一次性标识。

标识格式、保存回显和规则实际匹配分别验收。用同一不存在的 QA 资产对照标识校验和素材查询，并按 [方舟协议](https://github.com/world-sim-dev/zeus/blob/d2d402db55d5e8f9e5a02804c27fc5bb02748ec6/docs/openapi-ark.md) 验证方舟 SDK 的 null 省略语义。参考媒体异步失败需先从 QA 模型目录选支持参考输入的模型。用 Job ID 回读 Athena 阶段并区分自动规格冻结释放、固定时长实扣退款和主动风控的结算原因。

同一香港集群的数据库实例可能承载 Dev 与多个 Staging schema。补迁移前，从 [ACK 配置项](https://cs.console.aliyun.com/#/next/clusters/c4d615674e9994747af45004405e35503/configmaps?ns=default&region=cn-hongkong) 逐个读取目标环境的配置项，只提取 JDBC 主机与库名，解码 Java properties 对冒号的转义，并用配置正文的环境标记校验页面数据已切换。2026-12-17 两个 Staging 确认为同一实例上的不同 schema。DMS 登录成功后用选定库名、只读表结构与已发布 SQL 对照，再补单个已确认缺失的 DDL。PolarDB 审计搜索无结果时保留缺表未知。

## 2026-12-17 建表后复验与规则求值预算

两区建表后，规则读取、命中日志、写入和账务处置恢复。相同正则规则的首次常规 V2 测试在两区仍漏拦。通过公网 Trace ID 在香港 SLS 对齐到同请求的规则求值超过软预算后放行日志。Batch Worker 同窗也记录超预算，按 Batch 行归因仍需对应事件。批量验收给每条规则使用固定宽度、互不重叠的测试标识，入口样本按额度发出；否则前缀重叠和 429 会遮蔽规则实际命中。优先级允许通过同一请求对照拒绝、允许、停用允许后再次拒绝。

从 [规则求值器](https://github.com/world-sim-dev/zeus/blob/d2d402db55d5e8f9e5a02804c27fc5bb02748ec6/modules/domain/src/main/java/co/sandai/zeus/domain/risk/engine/LocalRiskPolicyEvaluator.java) 核对预算超限处置，从真实 Task 的 Admin 读回改派目标和计费，再用 V2 查终态、方舟查原请求模型。报告应把控制面恢复、已通过的业务动作、可复现的漏拦和仍待触发的上游错误分别记录。

## 2026-12-17 双区 Staging 异步补验

按任务创建时间区分新版回调写入与历史任务回读。方舟查询从已保存的失败证据计算错误码，历史送审台账可能有输入模态，已保存的失败记录仍可能走通用码。从 [方舟错误映射](https://github.com/world-sim-dev/zeus/blob/d2d402db55d5e8f9e5a02804c27fc5bb02748ec6/modules/openapi/src/main/java/co/sandai/zeus/openapi/compatible/ark/ArkErrors.java) 和当天补测报告对照。每个新用例需关联上游 Job、V2 和方舟回读、独立 Batch 行及退款。回读历史 QA 任务按组织限额发出，429 终态以冷却后的重查为准。

选择能上传成功、会在 Athena 预处理阶段被拒绝的普通媒体素材。提交 VP9 视频时资产上传已同步拒绝。使用标准 QuickTime MOV 容器、H.264 视频和 IMA4 音轨可覆盖本次参考媒体编解码异步错误，按两区 [Staging 发布记录](https://github.com/world-sim-dev/zeus/actions/runs/50025325472) 对照部署。工作区证据入口为 `.local/pr591-pr592-staging-20261217/PENDING-ASYNC-RECHECK.md`。

## 2026-12-17 正则软预算修复的双区复验

验收 [ACTIVE 规则求值修复](https://github.com/world-sim-dev/zeus/commit/d1cd3a9db09f2fe512152b869e43899c5103f8d9) 时先按提交祖先关系确认目标镜像包含修复，再从每个环境的发布日志读回所选角色和就绪镜像。默认的 [Magi 发布](https://github.com/world-sim-dev/zeus/actions/runs/50052021342) 包含三个基础角色，独立 Batch Worker 需要单独选择。已有两个就绪目标时，可按 [双区独立 Worker 发布回执](https://github.com/world-sim-dev/zeus/actions/runs/50053723357) 只补齐 Worker，使在线与 Batch 使用同一验收镜像。

每个入口用新规则的首条请求覆盖正则早期执行，再逐项检查全角归一化、大小写、提示词未命中与安全标识未命中。用本来就会在素材查询结束的普通 QA 请求隔离入口判断，检查不建单和余额。Batch 下载终态 JSONL 并按行核验。区分新规则的首条请求与新进程的首条流量。证据入口为工作区 `.local/pr591-pr592-staging-20261217/591-FIX-RECHECK.md`。
