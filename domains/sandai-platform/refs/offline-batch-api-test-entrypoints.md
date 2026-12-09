---
name: offline-batch-api-test-entrypoints
type: reference
created: 2026-12-06
updated: 2026-12-09
tags: [sandai, zeus, openapi, athena, batch, testing]
links: [sandai-api-platform-development-entrypoints, openapi-video-scheduling-tiers, v2-creation-preparation-timeout]
---

# 离线 Batch API 验收入口

**Why:** 2026-12-06 梳理 Magi Dev Batch API 验收。JSONL 受理、闲时执行、计费结算和 OSS 增量交付由不同组件完成。只核对创建回包或在线生成基线会漏掉结果丢行、重复结算、超时及在线隔离问题。

**How to apply:** 先核对实际 Dev OpenAPI、独立 Batch Dispatcher 和 Athena 的运行版本。以对应版本的契约和 Dev 配置确定限额、完成窗口、签名策略、队列规则及逐行价格。由同一组 `batch ID → custom_id → Task ID → Athena Job ID` 串起进度、下载清单和组织流水。依次验证运行中的部分结果、终态输入与结果行唯一对应、重传与重复回调只结算一次，以及四类互相独立的证据：白名单与组织归属、余额暂停续跑、到期取消退款、在线与离线隔离。

- 需求与产品口径从 [飞书 BatchAPI](https://j0yswlgboxz.feishu.cn/wiki/Z5elwDvBWiNxADkhZpBcl4RAnOg) 回查。Zeus 参考以 [Batch 契约和部署章节](https://github.com/world-sim-dev/zeus/blob/ff8130e714aee5b551eae1a5ba3616bb4bab48a4/docs/openapi-v2-batches.md) 定位，执行前再对齐实际镜像。PRD 的查询时超时与实现的后台扫描需要用无轮询场景裁决。
- Athena 的 deadline、UTC 完成时间、取消归因及未接单过期回执，沿同一 [Zeus 契约的启用与验证](https://github.com/world-sim-dev/zeus/blob/ff8130e714aee5b551eae1a5ba3616bb4bab48a4/docs/openapi-v2-batches.md#启用与验证) 回查。用迟到响应对照清单和账本，用独立在线样本观察共享资源影响。 [视频调度档位和闲时观测](openapi-video-scheduling-tiers.md)
- 单行素材故障按提交受理、素材准备、Athena 接单和清单刷出分别计时。历史在线 503 仅作为定位方法参考。 [在线生成素材准备超时](../pitfalls/v2-creation-preparation-timeout.md)

## 2026-12-06 用例表对照

**Why:** [BatchAPI 测试用例](https://j0yswlgboxz.feishu.cn/sheets/A8QLsysWPhpjngtQZCyco296n97) 依据 PRD 和评论展开。公开 Batch API、Athena Job、Worker 的状态和配置来自不同层，照搬同一字段、触发条件或通过标准会误判。

**How to apply:** 用 [Zeus Controller](https://github.com/world-sim-dev/zeus/blob/063540b82af0e5838ac75af202f808bbe718a92a/modules/openapi/src/main/java/co/sandai/zeus/openapi/v2/batches/BatchController.java) 对齐客户接口与签名链接边界。用终态清单和输入 ID 做双向校验，运行中分别观察结算进度和 OSS 发布延迟。用实际 parser 校验 BOM、CRLF、空行及非法行，分别构造 JSONL 外层无效和 v2 `body` 语义无效。用逐笔扣款、退款和最终交付情况对账，折扣和计量单位沿生效的产品模型价格回查。

- M3 的策略入口以 [Athena ApiService idle ADR](https://github.com/world-sim-dev/athena-admin/blob/4a4550b9f96b7312e3e700d66348669318310616/ApiService/docs/adr/0005-idle-queue-policy-snapshots.md) 和实际部署为准。测试版本发布和回滚、常规队列压力、可监听 idle 的新鲜心跳、预留槽位和无空槽时的派发。Redis broker 队列探针和 idle 策略版本是两种依赖。
- 未接单但回执不明的到期收尾要用真实配套版本联调。2026-12-06 在 [Zeus Athena 客户端](https://github.com/world-sim-dev/zeus/blob/063540b82af0e5838ac75af202f808bbe718a92a/modules/infra/src/main/java/co/sandai/zeus/infra/infer/dispatch/AthenaDispatchClient.java#L200-L230) 确认依赖 `expired_unaccepted` 回执，在 [当次核对的 Athena Job Controller](https://github.com/world-sim-dev/athena-admin/blob/4a4550b9f96b7312e3e700d66348669318310616/ApiService/controllers/job.py#L198-L215) 查到按请求 ID 查询，未见对应 expire 路由。运行时需核对 API 镜像、回执匹配和迟到提交处置，不能用普通 404 代替。

## 2026-12-06 首轮执行入口

**Why:** 本机 Postman CLI 1.77.0 在模拟环境中会输出 `pm.sendRequest` 子请求的完整 URL。把拿签名和下载放在同一个 Postman 脚本时，终端日志会包含可用签名。

**How to apply:** 从开放平台工作区 `docs/dev-batch-api-test-runbook-20261206.md` 进入。提交、同键重放、状态和权限走 `postman/collections/dev-batch-smoke/`。签名清单和视频回读走独立的 `postman/scripts/verify_dev_batch_manifest.py`，同一个 Batch ID 可继续查，输出只记录可用于对账的字段。执行时以实际 Dev 运行回执和账本为准。

## 2026-12-06 Dev 实测的凭据与协议分层

**Why:** 开放平台 Bearer Key、Athena 普通项目 `X-API-Key` 和 Athena Super Key 服务于不同鉴权边界。请求到底有没有修改状态，还需核对响应业务码和版本读回。

**How to apply:** Batch 准入从当前 Zeus 版本的 [组织白名单实现](https://github.com/world-sim-dev/zeus/blob/4e25298b3dc705b986c3827abba29645a38c43c2/modules/domain/src/main/java/co/sandai/zeus/domain/platform/modelaccess/OpenApiModelAccessService.java#L75-L85) 回查。Dev 组织通过 Bearer 鉴权仍可能在创建时被白名单以 `403 permission_denied` 拒绝。模型授权、配额和 Batch 准入各自核对，控制台域名与后端环境下拉框也要分别核对。2026-12-06 Dev 后台已核对的组织与配额页面未提供这个 Redis 集合的写入口。

- Athena 对同一类非法策略输入实测有两种回包：请求体 schema 拒绝为 HTTP 422，服务层拒绝可能为 HTTP 200 且业务 `status_code=422`。发布成功也可能是 HTTP 200、业务 `status_code=201`。以 `status/status_code/error`、`trace_id` 和版本回读共同判定。 [Athena 回包模型](https://github.com/world-sim-dev/athena-admin/blob/4a4550b9f96b7312e3e700d66348669318310616/ApiService/controllers/base.py)
- 2026-12-06 用专用 Dev 项目 Key 实发 `POST /jobs/by-request/{id}/expire?group=...` 返回路由 404，同请求 ID 的查询返回业务 404。对应实际结果与调度前置条件见 [测试用例表](https://j0yswlgboxz.feishu.cn/sheets/A8QLsysWPhpjngtQZCyco296n97?sheet=4cda9e&range=M108%3AO109)。上线前在当前版本重跑精确请求，已结算 Job 的普通查单不替代未接单过期回执。
- 按香港 ACK `default` 中 OpenAPI 与独立 Batch Dispatcher 各自镜像和就绪数冻结版本。2026-12-06 观察到滚动更新窗口两者使用不同版本。对照用例执行时间复核对应组件版本，部署就绪和完整 E2E 分别记录。

## 2026-12-06 香港 Dev Batch 准入与模型路由

**Why:** Zeus 的 Batch 组织准入和 Athena idle 的目标模型路由是两道独立前置条件。开放平台可以识别并校验 JSONL，但这一步还没有解析每行任务的推理模型。

**How to apply:** 先按 [Zeus Batch Controller](https://github.com/world-sim-dev/zeus/blob/4e25298b3dc705b986c3827abba29645a38c43c2/modules/openapi/src/main/java/co/sandai/zeus/openapi/v2/batches/BatchController.java) 验证准入和解析，再从香港 Dev 后台的模型详情逐项确认变体 `athenaModel` 及组织覆盖规则。目标 Athena 模型和默认池可接单后再开启短窗口。执行结果沿 [测试用例](https://j0yswlgboxz.feishu.cn/sheets/A8QLsysWPhpjngtQZCyco296n97?sheet=4cda9e&range=M113%3AO113) 回查。

- 香港 ACK 的临时内网 KubeConfig 需要到 API Server 的内网路由。优先用现有官方 ACK 工作负载终端访问需要验证的 Dev 组件。做单组织白名单变更前后回读成员，并用同一输入复测 HTTP 准入，检查应用侧缓存传播。
- 表中 [重复 `custom_id` 用例](https://j0yswlgboxz.feishu.cn/sheets/A8QLsysWPhpjngtQZCyco296n97?sheet=4cda9e&range=M21%3AO21) 可用 3 行 JSONL 检查准入后的同步解析。HTTP 400 回包应标出两处行号。完整 E2E 还需同一批的 10 行终态、Athena Job 和清单逐行一致。

- 对外 `magi-2` 名称沿用普通生成的名称。当前 Zeus 的在线和 Batch 共用模型解析，组织名单覆盖 `athenaModel` 会同时影响该组织对应模型变体的在线请求。Batch 的 `queue=idle` 在派发时添加。若要在同一对外名称下分别派到不同 Athena 模型，需在内部路由条件里显式区分 Batch。验收时分别核对客户请求名、Athena 实际模型和队列。 [共享模型解析](https://github.com/world-sim-dev/zeus/blob/4e25298b3dc705b986c3827abba29645a38c43c2/modules/domain/src/main/java/co/sandai/zeus/domain/platform/generation/OpenApiGenerationService.java#L69-L112) [Batch 队列赋值](https://github.com/world-sim-dev/zeus/blob/4e25298b3dc705b986c3827abba29645a38c43c2/modules/domain/src/main/java/co/sandai/zeus/domain/task/dispatch/TaskDispatchWorker.java#L322-L332)

## 2026-12-06 Dev 批次跨发布验收与回滚

**Why:** 2026-12-06 已受理的批次在测试中遇到香港 Dev OpenAPI 滚动更新。新镜像源码移除了公开 Batch Controller，独立 Dispatcher 当时仍保留上一版。应用对 Batch 路由返回 404，普通 v2 生成查询仍可用。Athena Dev 同时已经将 idle 预处理纳入同一窗口预算，窗口前所有审核步骤待处理属于可能的暂存状态。

**How to apply:** Batch 创建后继续记录状态、结果请求的 ID 及各 Pod 镜像。将 `API endpoint was not found` 与业务 `Batch not found` 分开定位。遇到滚动更新先核对公开 API 和独立 Dispatcher 的 Git 提交与实际路由，并通过同组织凭据比对普通 v2 接口。验收时保存 10 条 Task、Athena Job 和结果清单映射。临时组织路由、模型准入、Batch 准入与 Athena 策略分别还原，按各边界回读。 [Zeus 发布前后源码差异](https://github.com/world-sim-dev/zeus/compare/68361fea2f6f53c75a4dc2b9d97bc57be39e5f80...f76161d1f87a7f4b452b08613e9633821fd1208d) [飞书 E2E 实测](https://j0yswlgboxz.feishu.cn/sheets/A8QLsysWPhpjngtQZCyco296n97?sheet=4cda9e&range=M113%3AO113)

- 按 Athena 部署版本区分预处理等待和推理等待。新版本可在接单后把未预处理的 Job 留在库里，窗口开启后再按在线占用和闲时预算领预处理及推理任务。确认已入目标模型和 queue 后，在窗口前后分别记录 `_idle_ready_at`、`_inference_queued_at` 与实际终态。 [Athena 运行版 ADR](https://github.com/world-sim-dev/athena-admin/blob/4bbe9e8f920bf5819deddcd28b8b24b0ebb24e47/ApiService/docs/adr/0005-idle-queue-policy-snapshots.md)
- 从 Athena Dev PG 实查三个 idle 索引是否存在及有效，分别对到期扫描、就绪领取、在途统计执行 `EXPLAIN`。以实际数据库的索引和执行计划回读为验收依据。 [飞书 PG 索引实测](https://j0yswlgboxz.feishu.cn/sheets/A8QLsysWPhpjngtQZCyco296n97?sheet=4cda9e&range=M126%3AO126)

## 2026-12-06 路由恢复后的复测

**Why:** 公开路由恢复、已受理旧批次的终态对账、当前版本新建批次是三个独立验收点。旧批在推理任务全部成功之后仍可能显示运行中，签名可以正常下载空对象。两种情况的公开行为见 [同一条用例的两个批次对照](https://j0yswlgboxz.feishu.cn/sheets/A8QLsysWPhpjngtQZCyco296n97?sheet=4cda9e&range=M113%3AO113)。

**How to apply:** 记录创建、结束和复查时 OpenAPI、独立 Dispatcher 与 Athena 各自的部署版本。对跨发布旧批和新批各自取状态和 OSS 对象，并用同一份输入、Zeus Task、Athena Job 对账；记录最晚回查是否越过批次 deadline。确认真实组织频控前，检查既有 OpenApiSkipLimitWhitelist 成员。豁免测试组织正常回包不能证明第 21 次有 429。模型路由撤销后，通过后台配置修订读回初始版本，再核对 Redis 成员、移除后创建拒绝、历史查询与下载，最后停用临时 Key。

- 以 [Zeus 运行版 Batch 契约](https://github.com/world-sim-dev/zeus/blob/5b18904ebe8ed2218af6bf3b3e859454586a464a/docs/openapi-v2-batches.md) 对照提交已确认与结果未知的补查周期、组织并发边界，以及请求结果未知超过截止宽限后的 GET 404 结算分支。测试表仍使用旧的全局并发、统一两分钟补查、POST expire 预期时，保留契约差异并单独验证新版替代路径。
- 按 [Athena 运行版策略 schema](https://github.com/world-sim-dev/athena-admin/blob/fd7cd72b6890769b6f9cfef4f26230bd3b576149/ApiService/models/idle_policy.py) 验证新策略写入。旧策略历史可包含 queue_tag 或 idle_after_seconds；以实际校验响应和生效版本为准。对在途上限用同一时刻的数据库状态或计数，分别记录领取时间、实际 GPU 开跑和完成时间，避免把极短的时间戳重叠直接当成资源超限。

## 2026-12-06 跨版本回调结算漏写

**Why:** Athena 成功后，普通 Task 可以由一个不包含 Batch 结算逻辑的 Zeus Platform 版本写为成功终态。回到有 Batch 的版本后，收尾补查只捞 WAITING/SUBMITTED，已有 FINISHED 的任务会被跳过；结果写入器只消费已终结的批次行。因而仅重发终态、等待补查周期或读 OSS 都无法证明能修复存量不一致。

**How to apply:** 先从旧批次的 10 个 Task ID 在 [香港 Zeus Dev SLS](https://sls.console.aliyun.com/lognext/project/k8s-log-c4d615674e9994747af45004405e35503/logsearch/co_sandai_zeus_dev?slsRegion=cn-hongkong) 核对 task_finished 所在 Platform Pod 与时间，再查 [Platform 工作负载](https://cs.console.aliyun.com/#/k8s/cluster/c4d615674e9994747af45004405e35503/v2/workload/deployment/detail/default/dev-platform-zeus-deployment/pods?region=cn-hongkong&ns=default) 的历史版本。2026-12-06 的旧批 10 条成功日志均发生在 Platform 使用 f76161d1 的窗口。逐项对照该版本的终态处理和当前批次维护路径；条件允许时按同一组织与批次做只读 SELECT，核对 task.dispatch_status、batch_job_item.status、批次计数和追加偏移。无数据库权限时，区分现场日志与隔离复现；隔离 MySQL 可预置 FINISHED Task / DISPATCHED item 后执行到期补查与清单 flush，验证不消费这组行。 [现场用例备注](https://j0yswlgboxz.feishu.cn/sheets/A8QLsysWPhpjngtQZCyco296n97?sheet=4cda9e&range=M113%3AO113)

- [当时 Platform 终态处理](https://github.com/world-sim-dev/zeus/blob/f76161d1f87a7f4b452b08613e9633821fd1208d/modules/domain/src/main/java/co/sandai/zeus/domain/task/dispatch/TaskDispatchStateService.java) 与 [恢复版终态处理](https://github.com/world-sim-dev/zeus/blob/5b18904ebe8ed2218af6bf3b3e859454586a464a/modules/domain/src/main/java/co/sandai/zeus/domain/task/dispatch/TaskDispatchStateService.java) 可直接对照是否联动 batch ledger。 [恢复版的批次补查](https://github.com/world-sim-dev/zeus/blob/5b18904ebe8ed2218af6bf3b3e859454586a464a/modules/domain/src/main/java/co/sandai/zeus/domain/platform/batch/BatchDispatch.java) 在没有候选时提前返回，卡着的批次可能不产出 batch_expiry_unresolved。这条发布验收还应核对处理回调的 Platform，与对外 OpenAPI 和独立 Batch Dispatcher 分别确认。

## 2026-12-06 独立频控组织与单任务账务取证

**Why:** Batch 准入、请求频控豁免和平台登录准入是独立的名单。历史 QA 组织的 API Key 可在后台显示为启用，但完整 Key 只在当前组织的开放平台签发。通过新域名进入 Dev 门户后，要核对会话所属组织，避免给另一个组织误发 Key。

**How to apply:** 用香港 Dev 后台请求频控豁免与 Batch 白名单两个入口按组织 ID 定点回读。参考历史 QA Task 的组织归属验证用途，再通过 [新版 Global Dev 的 API Keys](https://platform-global-dev.sandaii.cn/app/keys/) 用 Key ID 核对当前会话。新账号走正式 Dev 邮箱准入，状态和请求号记在[用例表](https://j0yswlgboxz.feishu.cn/sheets/A8QLsysWPhpjngtQZCyco296n97?sheet=4cda9e&range=M12%3AO12)。

- 用组织用量接口按 Task ID 核对计费金额，用后台账单查实际 OUT 流水和时间，用香港 SLS 同一 Task 的 `task_submitted` 对齐 Athena Job 与提交时间。严格的一一对应由 `task_credit_settlement.charge_transaction_id` 关联 `user_credit_transaction.id` 确认。泳道和账务可以按同一组织、同一 Task 做一次只读查询。后台用量和流水的证据边界见 [原表账务用例](https://j0yswlgboxz.feishu.cn/sheets/A8QLsysWPhpjngtQZCyco296n97?sheet=4cda9e&range=M65%3AO65)。
- 配额写入、旧表单冲突和复原可在两个同时打开的同组织表单验证。操作后立即回读。由有查看权限的人员再按请求编号在中央审计核对操作原因。 [原表配额用例](https://j0yswlgboxz.feishu.cn/sheets/A8QLsysWPhpjngtQZCyco296n97?sheet=4cda9e&range=M62%3AO62)

## 2026-12-06 单邮箱 Dev 登录准入与频控实测

**Why:** Dev 邮箱免密码注册先检查登录准入，新账号再通过组织级 Batch 准入。对同一组织验证频控时，创建、状态查询和结果签发需要各自突破请求桶。全部发有效生成请求会混入活跃批次配额，并消耗算力。

**How to apply:** 用获得批准的香港 Dev 运维入口确认既有登录名单是非空 Set，只追加确切的规范化测试邮箱，回读成员、成员数量和原过期设置。名单不存在时先确认准入策略，创建首个成员会改变其他账号的登录行为。账号通过正式邮箱验证码注册，先确认新组织未命中频控豁免、有效请求上限与 Batch 准入。记录操作与请求号，凭据只保留在受保护的本地位置。

- 用一个 JSONL 结构有效、业务内容无效的合成行作状态和结果签发样本。其余创建请求各用不同幂等键和无效 completionWindow，确认触发频控前为参数错误。分别记录三个端点第 21 次的 429、跨端点计数独立性和窗口恢复后的下载。复查清单行没有 Task，证明实际推理资源没有消耗。 [香港 Dev 频控实测](https://j0yswlgboxz.feishu.cn/sheets/A8QLsysWPhpjngtQZCyco296n97)
- 逐 Task 查账时先核对 JDBC 实例和库名，Java properties 转义需要按加载规则还原。使用只读事务，以同一组织和同一 Task 查询泳道、结算映射和扣费流水主键，结束后回滚。将扣费时间与 SLS 的提交事件对齐，凭据不离开执行环境。 [原表只读对账](https://j0yswlgboxz.feishu.cn/sheets/A8QLsysWPhpjngtQZCyco296n97)

## 2026-12-06 未结束批次上限与拆单峰值

**Why:** 组织活跃批次上限和请求频控都可能返回 429。仅凭创建 202 不能判断下一次请求时仍有足够的批次处于运行状态。拆单缓冲也会随领取和行结算快速变化，终态查询无法看到运行中的峰值。

**How to apply:** 回读专用 Dev 组织的原始配额后设置目标覆盖。在受控窗口提交无业务生成字段的合成 JSONL，同时查询两个批次均处于 running，再发下一次创建。对比恢复 null、读回继承值、使用同一幂等键重试的结果。验证默认 10 时要准备足以维持同时在途的合成批次，在另一个请求窗口重试，避免频控干扰。

- 拆单采样应先于提交启动。用只读事务，以同一个 orgId 和幂等键读取游标与 PENDING+PREPARING 计数，每次取一个已提交快照。记录采样时间、峰值和游标回退数，再对比终态清单的唯一行数与 Task 关联。采样可验证观测期间的水位，同版本的锁和素材处理单测用于补足间隔内不变量与阶段边界。[原表实测](https://j0yswlgboxz.feishu.cn/sheets/A8QLsysWPhpjngtQZCyco296n97)
- 查询桶与创建桶独立。并发查单若自身限流，可按专用测试组织和确定的批次 ID 只读比对 create_time、finished_at 与创建回执时间，避免用稍晚的状态回包推断峰值。


## 2026-12-06 部分成功与截止窗口收尾

**Why:** 进度计数会先于清单发布。清单已经追加到全部行后，末次发布仍要核对文件和写备份，再更新 Batch 终态。对外的 `running` 可以短暂和 `progress.completed=total` 同时成立。

**How to apply:** 用本地 MySQL、真实 OpenAPI 和 Dispatcher 组件，以及模拟的 Athena 回复和 OSS 搭建可控批次。复现 20 条中 5 条按时成功，其余覆盖未拆分、已拆未提交和已被 Athena 接单的状态。推进测试截止时间，逐阶段检查清单能解析且 `custom_id` 唯一，并逐条核对最终 5 个成功链接、15 个 `error.code=batch_expired` 和 `finished / expired`。另测权威 `completed_at` 与截止时刻的比较，包括回调晚到和相等的边界。实际退款需核对同一 Task 的原扣费和退款流水。[用例与实测备注](https://j0yswlgboxz.feishu.cn/sheets/A8QLsysWPhpjngtQZCyco296n97?sheet=4cda9e)

- 有独立 Dispatcher 的环境逐一读出 OpenAPI、Platform 和 Dispatcher 的实际镜像。到期主动取消逻辑由 Dispatcher 的运行提交决定。等待 Athena 过期回调的代码变更见 [Zeus 过期对账修复](https://github.com/world-sim-dev/zeus/commit/a5de9e112d4b35b95175bed58885e34cf619cc0e)，按 [原表 BATCH-M8-006](https://j0yswlgboxz.feishu.cn/sheets/A8QLsysWPhpjngtQZCyco296n97?sheet=4cda9e) 的部署备注判断对应环境的可验收性。

- 验证到期退款时，用相同 Platform 版本的回调处理和本地真实 MySQL、Redis。先扣测试积分，把权威 `completed_at` 设在截止边界，再重放 `expired` 或迟到 `succeeded`。由同一 `task_credit_settlement` 核对 OUT/IN 流水金额相等、余额恢复、失败行没有交付资产且只有一次退款。阻断首次执行后，补偿审计本身应将 `PENDING` 推进为 `SUCCEEDED`，随后再重放验证幂等。[原表 BATCH-M4-008 至 M4-010](https://j0yswlgboxz.feishu.cn/sheets/A8QLsysWPhpjngtQZCyco296n97?sheet=4cda9e&range=M70%3AO72)


## 2026-12-06 常规在线冒烟与模型映射核对

**Why:** Dev 余额不足会在创建前返回 `insufficient_credits`。组织有模型准入、公开创建返回 202 后，配置中的 Athena 模型不存在仍可能导致派发阶段失败。失败状态与退款正常也不能代表在线视频生成正常。

**How to apply:** 用专用 Dev 组织先核对余额及对外模型的当前变体映射，按已授权的限时测试赠额完成一个真实短任务。沿公开 Trace、Task、Zeus 提交阶段日志、Athena 模型和作业、同组织的 OUT 与退款 IN 流水核对。没有 Athena 接单时要注明公开成功、派发失败、退款和在线/Batch 饱和隔离各自的验证边界。[飞书用例 BATCH-M3-009](https://j0yswlgboxz.feishu.cn/sheets/A8QLsysWPhpjngtQZCyco296n97?sheet=4cda9e&range=M52%3AO52)

- 处理默认模型失效时，分别核对默认 `athenaModel`、模型准入和 variant 的 `optionRules.athenaModel`。只有命中覆盖规则的组织才会换目标。把最早配置快照、临时覆盖回读和撤销后的 revision 串起来，并用历史成功 Task 的真实模型检查默认路由是否曾实测。2026-12-06 的香港 Dev 默认映射在首个可用快照即指向 Athena Dev 未注册的目标，临时路由移除后恢复相同 revision。[运行时解析](https://github.com/world-sim-dev/zeus/blob/7f9f620fcf01f87487aa238031069e8462116199/modules/domain/src/main/java/co/sandai/zeus/domain/modelconfig/ModelConfigService.java#L65-L78) [香港 Dev 模型配置](https://zeus-admin-dev.sandaii.cn/platform/models/8)
- 模型保存检查配置结构与内部模型名字符串。环境注册表需单独用 Athena 模型详情回读。追溯最初写入者用中央 Admin 的 `audit.read` 查询 `model-config.create` 和 `model-config.update`，并按站点、模型 ID 与时间核对。中央审计保存操作人与修订等摘要，完整映射值应从当时配置快照或变更记录确认。[后台审计契约](https://github.com/world-sim-dev/zeus-admin/blob/main/docs/business-admin-api.md#审计故障和性能)

- 2026-12-06 的单组织在线复测确认内部模型 `magi-2-idle` 也能承接普通在线任务。以 Athena 作业 `queue=normal` 且无 deadline、Zeus 公开模型名、视频实读和正常扣费作为证据。用临时组织集合和目标变体规则控制范围，测完删除成员及规则，以变更前后的相同 revision 验证恢复。[香港 Dev 在线复测备注](https://j0yswlgboxz.feishu.cn/sheets/A8QLsysWPhpjngtQZCyco296n97?sheet=4cda9e&range=M52%3AO52)

## 2026-12-06 用小样本验证在线槽位和真实到期账务

**Why:** 两条请求的最终状态都成功，无法判断在线和 Batch 是否共享并发槽。等待公开 Batch 的最短一小时窗口会拖慢本地回归，缩短共享环境截止时间会改变真实回调与补偿的时间边界。

**How to apply:** 先回读专用组织的在线与 Batch 并发覆盖，临时各设为 1 并等待缓存生效。用已注册且没有闲时策略的 CPU 测试模型承接同批的一条素材任务，使它由 Athena 接单后保持待调度。用既有 GPU 模型完成同批的一条正常任务。按任务 ID 读取在线和 Batch 各自的 Redis 槽位集合，记录两边同一时刻的成员与计数。在线任务执行时提交一条小 Batch，确认公开接口仍受理，待能力释放后分别核对 Athena `normal` 和 `idle` 队列。撤销临时路由、成员和覆盖值，回读 revision 和原值。保留专用真实账务样本自然到期。[原表在线隔离、到期和退款](https://j0yswlgboxz.feishu.cn/sheets/A8QLsysWPhpjngtQZCyco296n97?sheet=4cda9e)

- 需要即时回归时，在隔离 Athena/Postgres 中放置一个几秒后到期的合成 Job，用真实 Sweeper 捕获 `JOB_STATUS_UPDATED`。把原始 JSON 输入与 Dev 同版本的 Zeus 回调入口两次，以真实本地 MySQL/Redis 核对 `batch_expired`、原始扣款与等额退款唯一性。Java、MySQL 和测试连接统一使用 UTC，避免截止时间断言受本地时区影响。把隔离回放和自然到期结果分别记录。[Athena 发出的回调契约](https://github.com/world-sim-dev/zeus/blob/7367c38a4e2fd1e105d67305b9abb560a8f616d1/modules/infra/src/main/java/co/sandai/zeus/infra/infer/dto/JobStatusUpdated.java)

## 2026-12-06 发布后复验领取顺序和数据库索引

**Why:** Athena 策略 revision 描述策略文本，发布镜像另有自己的代码提交。数据库已经到目标 Alembic head 时，历史迁移预期创建的每个索引也仍需实查。

**How to apply:** 先读 Pod 镜像标签，与成功发布构建的 `headSha` 对照，再对 `models/job.py`、`services/idle.py`、`services/job.py` 和 `preprocess.py` 等高相关运行文件核对 SHA-256。在隔离 PostgreSQL 里安排相反的 ID 和截止顺序，分别观察待推理与待预处理的领取。现场使用只读事务获取 Alembic head、`pg_index.indisvalid`、`pg_index.indisready` 和不带 `ANALYZE` 的执行计划。区分 FIFO 功能、迁移图、索引存在性和关键查询采用的索引。[发布构建](https://github.com/world-sim-dev/athena-admin/actions/runs/47631418866) [原表 BATCH-M7-014 与 BATCH-M10-007](https://j0yswlgboxz.feishu.cn/sheets/A8QLsysWPhpjngtQZCyco296n97?sheet=4cda9e)

## 2026-12-06 `result_unavailable` 的退款验收口径

**Why:** 生成任务的执行成功和 Batch 可交付结果是两次判定。产物在刷清单前被删除会令清单行失败，但不会自动把原生成任务改成执行失败。退款验收以用户可交付结果和该行原扣费为准。

**How to apply:** 准备一条已扣费且执行成功的隔离任务，使输出资产在首次刷清单时不可读取。核对清单行错误为 `result_unavailable`，再按 Task 的扣款与退款交易关联查账。2026-12-06 确认 Q15 要求按原扣款全额退回。当前实现的账务差异以原表备注和回归证据为准。[原表 BATCH-M4-011](https://j0yswlgboxz.feishu.cn/sheets/A8QLsysWPhpjngtQZCyco296n97?sheet=4cda9e)

## 2026-12-06 上海和美国生产提交前检查

**Why:** Athena idle 策略匹配实际模型与池。Zeus 的 Batch 准入和 Athena 调度目标分别生效。一次生产部署工作流成功只证明本次所选工作负载完成滚动发布。

**How to apply:** 按目标地区读取本人控制台会话的组织身份、持有 Key、余额和模型变体，再回读 Zeus 组织路由及生效的 Athena idle 策略。分别核对公开入口、Platform 回调和独立 Batch Dispatcher 的运行版本。从上海和美国生产的发布回执读取角色选项与 Deployment 就绪记录，单独回读 Batch Dispatcher。每区保留独立输入摘要、幂等键和受理回执，再用只读状态查询核对接单数与处理进度。 [上海发布](https://github.com/world-sim-dev/zeus/actions/runs/47648566532) · [美国发布](https://github.com/world-sim-dev/zeus/actions/runs/47657127641) · [该版 Batch 契约](https://github.com/world-sim-dev/zeus/blob/7b3ae588246883b58fe09cdc013ca81b29dd04c6/docs/openapi-v2-batches.md)

- 2026-12-06 实查上海 `magi-prod` 和美国 `default` 的完整 Deployment 列表。两地均可见在线 `prod-task-dispatcher-zeus-deployment`，独立 `prod-batch-task-dispatcher-zeus-deployment` 的详情均返回 404。首次接入需要生成并创建独立 Deployment，常规发布更新已有工作负载。 [上海 ACK](https://cs.console.aliyun.com/#/k8s/cluster/c9838d6fa878b43c59a6d37586f0c0747/v2/workload/deployment/detail/magi-prod/prod-batch-task-dispatcher-zeus-deployment/pods?region=cn-shanghai&ns=magi-prod) · [美国 ACK](https://cs.console.aliyun.com/#/k8s/cluster/c7c0ede6c71484f8da34a829954c50cd9/v2/workload/deployment/detail/default/prod-batch-task-dispatcher-zeus-deployment/pods?region=us-west-1&ns=default)

## 2026-12-06 Athena 生产模型注册查证

**Why:** Zeus 的客户模型名、Athena 的注册模型、已发布 idle 策略和 Worker 心跳分别来自各自的记录。策略中的模型名可以用作注册表查询条件，接单和 Worker 证据仍需独立核对。

**How to apply:** 通过 Athena 生产 Grafana 的 PostgreSQL 只读数据源按准确名称查 `public.models` 的 ID、name 和 broker。再查 `public.idle_queue_policy_releases` 最新版本并匹配策略的 model，沿 `telemetry.worker_live` 查近期在线且就绪心跳。该心跳视图只核对在线和就绪，是否订阅 idle 需另查带 `idle_enabled` 的运行时心跳或单条派发。用同一生产 `public.jobs` 的两个开放平台项目交叉核对实际 model 和 queue。 [任务看板](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-tasks) · [Worker 看板](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-concurrency?viewPanel=1)

## 2026-12-06 上海生产 Batch 受理前鉴权探测

**Why:** 生产接口匿名 401 只能定位鉴权层。已发布版本在校验 Batch 组织准入后立即校验 `Idempotency-Key`，可用一次必定失败的请求验证路由和准入。

**How to apply:** 使用同一组织的正式 API Key 请求 `POST /v2/batches`，multipart 只放非法窗口且无文件，头部使用含空格的无效 `Idempotency-Key`。在对应版本核对 `403 permission_denied` 和 `400 invalid_parameter` 的顺序以及没有批次 ID 或 Location 的证据。临时 Key 结束后停用。模型准入从目标模型后台独立读回，独立 Dispatcher 的工作负载就绪后再发可受理输入。 [对应入口实现](https://github.com/world-sim-dev/zeus/blob/7b3ae588246883b58fe09cdc013ca81b29dd04c6/modules/openapi/src/main/java/co/sandai/zeus/openapi/v2/batches/BatchController.java#L60-L87)

## 2026-12-06 上海生产 Batch 上传完成异常

**Why:** 有效 5,000 行 JSONL 请求在上海生产完成 OSS 分片上传时返回 HTTP 500，Request ID 为 `15493977b5f947a2be9d742f2c3b83db`。OSS SDK 会原地排序 PartETag 列表，Zeus 在暂存上传里用 `List.copyOf` 冻结了列表，SDK 排序抛出 `UnsupportedOperationException`。应用调用顺序在完成输入上传之后才登记批次。

**How to apply:** 对照请求发生时的 OpenAPI 发布源码及同请求的 SLS 堆栈。在 SDK 边界传入可变的 PartETag 列表，用会原地排序的 SDK 行为覆盖暂存上传完成回归。上线后使用同一组织和原幂等键重试，按回执和工作负载分别验证受理与派发。 [上海日志入口](https://sls.console.aliyun.com/lognext/project/k8s-log-c9838d6fa878b43c59a6d37586f0c0747/logsearch/co_sandai_zeus_prod?slsRegion=cn-shanghai) · [受理实现](https://github.com/world-sim-dev/zeus/blob/7b3ae588246883b58fe09cdc013ca81b29dd04c6/modules/openapi/src/main/java/co/sandai/zeus/openapi/v2/batches/BatchController.java#L116-L153) · [OSS 上传实现](https://github.com/world-sim-dev/zeus/blob/7b3ae588246883b58fe09cdc013ca81b29dd04c6/modules/infra/src/main/java/co/sandai/zeus/infra/oss/BatchObjects.java#L105-L159)

- 同日香港 Dev 旧版 `7367c38a` 通过可变 `ArrayList` 直接完成分片，随后的 `531e87d6` 发布改走与生产报错版本一致的暂存路径。北京时间 23:15 对新 Dev 用一行无生成参数的 JSONL 复测，`500 internal_error` 的内部 Trace `865e146b5bf138faac8a9b054f2eb322` 在 SLS 命中相同的 SDK 原地排序堆栈。已有上传单测用 mock OSS 验证调用顺序，未执行 SDK 的排序。 [旧版上传](https://github.com/world-sim-dev/zeus/blob/7367c38a4e2fd1e105d67305b9abb560a8f616d1/modules/infra/src/main/java/co/sandai/zeus/infra/oss/BatchObjects.java#L39-L80) · [Dev 发布](https://github.com/world-sim-dev/zeus/actions/runs/47660077181) · [上传单测](https://github.com/world-sim-dev/zeus/blob/7b3ae588246883b58fe09cdc013ca81b29dd04c6/modules/infra/src/test/java/co/sandai/zeus/infra/oss/BatchObjectsTest.java#L20-L48)
- 引入变更属于 Zeus PR #561。原始提交 `d4ece03e` 引入暂存上传并增加 `List.copyOf(tags)`，合并提交为 `7b3ae588`。按原始提交 diff 和 PR 的合并快照核对后续修复。 [PR #561](https://github.com/world-sim-dev/zeus/pull/561) · [引入提交](https://github.com/world-sim-dev/zeus/commit/d4ece03e1cad40c3fdfa6c1b5e476c8d70097d5d)
- 修复 PR #567 在 SDK 边界传入 `new ArrayList<>(tags)`，保留暂存对象内部的不可变快照。用新回归用例模拟 OSS SDK 原地排序。单独还原旧入参时应受测失败并抛 `UnsupportedOperationException`，修复后再跑 `BatchObjectsTest` 和 `BatchControllerTest`。Dev 验收须另查实际 OpenAPI 镜像，并对同一批上传用例读回实际 HTTP。 [修复 PR #567](https://github.com/world-sim-dev/zeus/pull/567)

## 2026-12-07 上海生产 5,000 行重试验收

**Why:** 批次的 202、Zeus 逐行派发、Athena 接单、Worker 领取和清单写出分别可验证。重试 OSS 修复时应保留首次失败的幂等键。状态里的在途数包含排队任务，Worker 实际开跑需查 Athena 证据。

**How to apply:** 按上海发布回执核对 OpenAPI 和 Batch Dispatcher 的运行镜像。用同一组织、同一文件和原幂等键重试，核对 `202`、`totalCount` 与 `Location`。把这个批次的唯一截止时间与 Athena 生产项目、实际模型、`queue=idle` 一起匹配，计数按首个 Job 的索引界限查询。不要用全站最新 N 条截取整批数量。按原 Job ID 核对预处理、推理排队、`started_at`、Worker 会话和结果行。 [生产发布](https://github.com/world-sim-dev/zeus/actions/runs/47671787523) · [Athena 作业看板](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-tasks)

- 本次批次 `878337682030213` 返回 202（请求 ID `1c437b1f2b71446e84bf5a40cd881ade`）。现场记录了余额不足暂停后的同批续派，以及 Athena 5,000 条接单、两条进推理队列、零开跑与 `200` 空 NDJSON 的观察点。按头两条 Athena Job `10461496`、`10461497` 回查 Worker 领取。截止北京时间 2026-12-10 00:25:15.174。当前结果以同批查询为准。

## 2026-12-07 闲时窗口关闭与批次到期

**Why:** 上海生产策略 v2 的 `magi-2-idle` 每天北京时间 00:00–10:20 放行。批次 `878337682030213` 自己的截止时间是 2026-12-10 00:25:15.174。策略窗口按左闭右开判定。任务可在窗口内被 Athena 派发并在窗口外被 Worker 领取或开始运行。批次的 pending 和 running 任务满足 `deadline <= now` 时才进入过期扫描，并走 Athena 正常终态回调。Zeus 将过期行写为 `failed`、`error.code=batch_expired`。 [窗口判定](https://github.com/world-sim-dev/athena-admin/blob/751aa771b6c375312bc575c053ad4872623c2bbb/ApiService/models/idle_policy.py#L63-L69) · [过期扫描](https://github.com/world-sim-dev/athena-admin/blob/751aa771b6c375312bc575c053ad4872623c2bbb/ApiService/services/idle.py#L445-L485) · [Zeus 补查及结算](https://github.com/world-sim-dev/zeus/blob/e3500527/docs/openapi-v2-batches.md#L29-L34)

**How to apply:** 同时回读已发布策略版本及每个 Job 的 `deadline`。围绕窗口右端统计 `state._inference_queued_at`、`started_at` 和 `expired`，再从 Zeus 原批次读回累计成功和失败。2026-12-07 最后一次派发为 10:19:58.623，最后一次开跑为 10:20:14.078。10:21:27 时该批所有已派发推理的 1,384 条均成功，窗口右端之后的新派发和过期均为 0。10:21:34 的 Zeus 仍为 `RUNNING/DRAINING`，报成功 1,384、失败 0，未结算 3,616。终态下载前，需要等 Zeus 的清单备份及批次终态完成。 [Athena 作业看板](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-tasks)

- 同日 v3 在北京时间 10:52:44.695 发布，放行窗口改为 11:30–18:00，在途上限为 2。原批次跨版本首个新派发在 11:30:00.915，首个开跑在 11:30:10.538。10:20–11:30 实际新增派发为 0。按同批作业切半小时，12:00–12:30 派发 78 条、开跑 76 条、成功 76 条，12:30–13:00 派发 76 条、开跑 78 条、成功 78 条。折线有数时，使用策略版本的发布时间和事件发生时间对齐确认窗口是否有重新开放，再分派发、开跑、成功核对面板口径。

## 2026-12-07 Batch PUBLIC 配置和运行验收

**Why:** Zeus PR #569 给离线 Batch 创建入口增加 `zeus.openapi.batch.access-policy`。默认 `WHITELIST` 依次核对组织与已验证 owner 邮箱域名，显式 `PUBLIC` 时准入服务不查这两份名单。Bearer 鉴权、按组织归属查批次、逐行模型权限和配额各自验收。已部署 PR 分支镜像和配置已切换是独立条件。 [PR #569](https://github.com/world-sim-dev/zeus/pull/569) · [配置契约](https://github.com/world-sim-dev/zeus/blob/bfba5f4832583a27381e16e1626f217c19f3eb6c/docs/openapi-v2-batches.md#启用与验证)

**How to apply:** 先把 GitHub 发布回执中的镜像摘要与目标区域 OpenAPI Ready Pod 对上。在 ACK 对只读挂载的 `openapi.properties` 只回读该策略属性并核对配置更新后的滚动状态。优先用已确认在两份名单之外的授权测试组织执行鉴权后的创建准入负例。当前 Controller 在 Batch 白名单后检查幂等键格式，在限流、文件和批次持久化前拒绝非法键，因此可用该错误边界确认是否通过准入。按返回业务码核对原先的 403 与通过准入后的 400，避免提交生成任务。普通 GET 无 Key 的 401 只证明鉴权。 [创建入口](https://github.com/world-sim-dev/zeus/blob/bfba5f4832583a27381e16e1626f217c19f3eb6c/modules/openapi/src/main/java/co/sandai/zeus/openapi/v2/batches/BatchController.java#L90-L102)

2026-12-07 香港 Dev 发布日志确认 PR head 镜像就绪；ACK 登录到期，策略值未回读。国内、美西 OpenAPI 当时各 4 个 Ready Pod，实际镜像摘要与上一次双区部署的 `e3500527` 匹配。PR 源码的本地隔离定向测试 15/15，通过配置绑定、白名单和模型权限相关测试。Dev 现有 Postman 无 Key 用例返回 401。后续发布状态从同一入口重查。 [Dev 发布](https://github.com/world-sim-dev/zeus/actions/runs/47793082023/job/146540356306) · [双区生产发布](https://github.com/world-sim-dev/zeus/actions/runs/47671787523)

### 2026-12-07 香港 Dev PUBLIC 正向受理

香港 Dev 的 ConfigMap 与运行中的 OpenAPI 主容器 `/app/config/openapi.properties` 都已读回 `zeus.openapi.batch.access-policy=PUBLIC`，容器对应环境覆盖项为空。当前镜像与 PR head `bfba5f4` 发布摘要一致。本次沿用现场已有配置。已认证 Dev 测试组织先用非法幂等键验证进入参数校验并得到 400，再提交 1 条当前规格的 Batch，18:25 北京时间得到 HTTP 202，Batch ID `878603247936453`，详情和结果清单均回读 HTTP 200。清单最终为 1 行失败，报 `permission_denied`，明确指向 `magi-2-fake` 的模型访问权限。此前旧样例的 `parts[].type=prompt` 及该组合的 `720p` 分别被行校验拒绝。可复验参数为 `type=text`、4 秒、16:9、1080p。四把本次测试临时 Key 均已停用并回读。管理后台名单查询返回 401，验收证据来自运行配置、准入实现和实际受理。 [Dev 发布回执](https://github.com/world-sim-dev/zeus/actions/runs/47793082023/job/146540356306) · [Batch 受理契约](https://github.com/world-sim-dev/zeus/blob/bfba5f4832583a27381e16e1626f217c19f3eb6c/docs/openapi-v2-batches.md)

### 2026-12-07 双 Staging PUBLIC 部署与控制台入口

**Why:** PR #569 的海外、国内 Staging 分别发布 OpenAPI 与 Batch Dispatcher。必须同时核对创建入口的访问策略和独立派发工作负载。旧控制台地址仍响应 API 请求，但 UI 显示已退役，直接打开 API 域名无法完成登录。

**How to apply:** 在 ACK 的香港集群 `default` 命名空间查两套 OpenAPI Deployment 的实际 Pod 镜像，再回读各自 ConfigMap。海外于 2026-12-07 的检查还在 Ready Pod 中只读确认 `/app/config/openapi.properties` 的 `zeus.openapi.batch.access-policy=PUBLIC`。国内后续也在 Ready Pod 回读到相同值，对应环境变量未设置。按两份发布回执核对 OpenAPI、Dispatcher，以及本次共用的 PR head `bfba5f4`。重新验证时从 [环境映射](https://github.com/world-sim-dev/sandai-website/blob/main/packages/site-config/src/index.ts) 区分前端登录地址、带 Cookie Session 的控制台 API 和 Bearer OpenAPI，使用当前目标环境的测试组织。 [OpenAPI Staging 发布](https://github.com/world-sim-dev/zeus/actions/runs/47807321519) · [Batch Dispatcher Staging 发布](https://github.com/world-sim-dev/zeus/actions/runs/47810794819) · [海外 Staging 登录入口](https://platform-global-staging.sandaii.cn/app/login/)

同日国内 Staging 在组织 `866561660757189` 的认证会话中确认 `magi-2-fake` 已列出。创建准入探针以无效幂等键收到 `400 invalid_parameter`，随后提交 1 条文生视频测试行并收到 HTTP 202，Batch ID `878629849126789`，创建 Trace ID `94e560216e5e04e5a943fce67301eb16`。同组织查询 HTTP 200，20:16 北京时间仍为 `running`，1 行运行中。创建和查询使用的两把临时 Key 均已停用并回读。这次沿用 `PUBLIC`，没有添加名单条目。要核对旧名单中是否已有该组织或负责人域名，需另行回查旧名单快照或对应后台。

## 2026-12-08 大体积内联 Base64 的 EOF 回归

**Why**　[Zeus #571](https://github.com/world-sim-dev/zeus/pull/571) 记录两条美西大体积内联 Base64 批次行在 `BatchFeeder` 的 `inspect` 阶段因 Moshi 1.15.2 的 `JsonValueSource.discard` 抛出 `EOFException`，被当作 I/O 故障重新排队，最终耗完整个窗口。修复主动消费当前媒体值，保持流式输入。隔离对照中去掉该消耗后，跨 8 KiB、多媒体与跨 2 MiB 的三个新增回归均因 EOF 失败，恢复改动后通过。

**How to apply**　用真实格式的合成图片，生成与故障单行相近大小的内联 data URI。把文本与 `duration` 放在素材字段之后，提交一条合法行和一条 `duration=0` 的对照行。核对实际 Batch Dispatcher 的镜像，按 `custom_id` 回读终态和结果清单。行级参数错误证明扫描已读过大字段，模型权限拒绝证明已进入下一层。素材导入和 Athena 接单要用已开通模型的测试组织，再核对 `task_id` 与 Job 回执。

2026-12-08 香港 Dev 用两条约 4.56 MB 的合成行实测。批次 `878901707687557` 创建 `202`，首次查状态约 3 秒后两条已终态，清单 `200`。非法时长报 `invalid_parameter`，合法输入进入模型权限检查并报 `permission_denied`。临时 Key 已禁用。镜像和部署以 [Magi Dev 发布回执](https://github.com/world-sim-dev/zeus/actions/runs/48001414826/job/147257515977) 及实际 Batch Dispatcher Pod 为准。

### 2026-12-08 双 Staging 内联 Base64 回归

[双 Staging 发布](https://github.com/world-sim-dev/zeus/actions/runs/48011962717) 后，实际 OpenAPI 与 Batch Dispatcher Pod 镜像包含 #571。两区均提交两条约 4.56 MB 的合成 PNG 内联行，一条用正常业务字段，另一条在图像后写 `duration=0`。创建均返回 202，读取结果清单均返回 200，两个时长负例都返回 `invalid_parameter`。

CN 批次 `878919006915141` 的合法行达到 `running=1`。沿 `/api/v1/platform/credits/transactions?apiKeyId=…` 用提交时的 Key ID 匹配 Task `878919110457797`，用量明细为 `processing`，支持成功创建了生成任务。随后读批次仍在运行，结果清单暂只有非法时长行。Global 批次 `878921592391877` 两行很快到终态，合法输入行在模型角色校验报 `invalid_parameter`，错误指向不支持图片角色。该测试组织当次目录只列出文本 `magi-2-fake`，Global 的证据覆盖大字段扫描与行级错误处理。模型可用范围按实际目录和组织回读。

### 2026-12-09 指定模型下的 Batch 结果边界

CN 使用 `test-magi-2`、`1080p` 重跑两条同体积约 4.56 MB 的内联样本，批次 `879260914990405` 返回 202。合法行创建生成任务 `879261002292485`，用量明细在本次回查时为 `processing`。非法时长行快速得到 `invalid_parameter`。前一日相同大小的 CN 样本在本次回查已终态，合法行保留已创建的 Task `878919110457797`，结算错误为 `batch_expired`。按 Task ID 区分已通过解析与未在完成窗口内出片，不能只凭 `batch_expired` 反推发生了 EOF。

Global `magi-2` 在同日恢复可用后补测同一对 4.56 MB 内联行。批次 `879264288852933` 返回 202，非法时长行按预期返回 `invalid_parameter`，合法图片行进入 `running=1`，按提交 Key 的用量明细定位任务 `879264387537797`，回查为 `processing`。该正例覆盖内联素材导入和建单，成片终态继续沿 Batch 详情与结果清单回查。

## 2026-12-09 image_unavailable 的 Batch 行级归因

**Why:** 行级 image_unavailable 和空 task_id 可定位到生成建单前的图片准备。外链读取失败可直接映射为该错误，素材依赖异常在 Batch 重试耗尽后也可写成同一错误。用户回包不足以认定图片 URL 不可用。

**How to apply:** 按 custom_id、失败的毫秒时间与组织筛选生产 Batch 行账本。custom_id 的唯一键包含 batch_id。对齐同批任务号、原输入字节区间与行错误，再从逐行素材日志核对来源和步骤。只有同一行或同一 Trace 的回执能区分下载和写入 OSS。同期同组织的在线请求可用来比对故障模式。遇到结果 5 行同时失败的样例时，以 [共享 OSS 故障](../pitfalls/athena-shared-oss-access-denied.md) 做横向对照，并保留逐行未归因状态。可回查 [Batch 错误收敛逻辑](https://github.com/world-sim-dev/zeus/blob/90ce58dd95bb4dcabec9f0909976e68474d6d35d/modules/openapi/src/main/java/co/sandai/zeus/openapi/v2/batches/BatchFeeder.java#L142-L175)。

2026-12-09 结合事故时点的 Prometheus kube_pod_info，把 Batch Dispatcher Pod IP 与 [OSS 原始访问日志](https://sls.console.aliyun.com/lognext/project/oss-log-1552113873580453-cn-shanghai/logsearch/oss-log-store?slsRegion=cn-shanghai) 的 client_ip 对齐，并用 kube_pod_container_info 核对当时生效的镜像。OSS 的 time 字段是请求完成时间。以该字段核对三轮响应和账本完成时刻，并统计同一结算窗口内其他批次行，防止将同 Pod 的并发 PUT 逐条硬配给 custom_id。上海样例在最终失败同秒确认 Dispatcher 对共享桶 PutObject 403 AccessDenied，示例 OSS RequestId 为 6B191668144AF83334F36C33。应用记录的 15 秒和 30 秒退避与三轮 OSS 响应时间一致。Bucket 权限变化的具体事件仍沿归属账号 ActionTrail 取证。
