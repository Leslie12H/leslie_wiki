- 2026-12-22：[Docker Desktop 虚拟机停止后查询挂起](global/pitfalls/docker-desktop-stale-backend.md) — 核对套接字空响应、插件等待与进程组超时，附普通重启超时后的恢复实测。
- 2026-12-21：[Higgsfield 日内快照水位停滞](domains/sandai-platform/refs/higgsfield-sla-history.md#日内快照水位停滞) — 区分状态记录、日内快照与采集容器内存超限。
- 2026-12-21：[素材上传的文件名与扩展名错误](domains/sandai-platform/pitfalls/asset-upload-extension.md) — 区分 00200 和 00003，核对 multipart 文件名。
- 2026-12-23：[封版后按执行轮次记录手工结果](domains/sisyphus/pitfalls/sealed-plan-manual-round.md) — 同轮待办、四池实际权限、结果落库与报告门槛核对。附写库失败和零行更新的处理。
- 2026-12-22：[手工用例移入回收站前核对未封版计划](domains/sisyphus/pitfalls/manual-plan-live-projection.md) — 实时投影、空快照及批次恢复后的版本核验。
- 2026-12-22：[上线单只读同步的 403 排查](domains/sisyphus/pitfalls/feishu-release-read-errors.md) — 区分平台鉴权、项目配置与飞书读取失败。
- 2026-12-26：[Actions 发布参数和项目环境如何对齐](domains/sisyphus/pitfalls/action-environment-and-scenario-binding.md) — 区分复用参数、绑定环境和地区，再核服务地址、场景路径和运行绑定。附两套仓号的填法、分区预检字段，以及普通 dev 与上海 cn-dev 同名服务的辨别方法。
- 2026-12-25：[单环境草稿与矩阵的冲突复验](domains/sisyphus/pitfalls/environment-draft-and-matrix-conflicts.md) — 核对跨视图保存、同名变量和掩码凭据的判冲边界。
- 2027-01-02：[原型动效与操作含义的复核](domains/sisyphus/pitfalls/prototype-motion-acceptance.md) — 核对折叠断点、二级入口、滚动后的提示位置、项目切换、键盘、系统偏好，冷启动导航超时，双区上线单选中与悬停的差异，以及运行回执提示与项目切换。附[新建任务回执时序](domains/sisyphus/pitfalls/prototype-motion-acceptance.md#交换任务列表与创建回执的到达顺序)与[隐藏预览的请求计数与故障注入](domains/sisyphus/pitfalls/prototype-motion-acceptance.md#隐藏预览如何干扰故障注入)。
- 2027-01-01 补充 Sisyphus [取消首读后删除与错误恢复](domains/sisyphus/pitfalls/prototype-motion-acceptance.md#取消首读后删除与错误恢复)和[构建时生成的任务镜像绑定](domains/sisyphus/pitfalls/scan-and-release-evidence.md#构建时生成的任务镜像绑定)。
- 2027-01-02：[换版补丁归属与路径裁剪](domains/sisyphus/pitfalls/deployment-patch-and-path-evidence.md) — [直接关联为空时怎样核对拣选](domains/sisyphus/pitfalls/deployment-patch-and-path-evidence.md#直接关联为空时怎样核对拣选)、候选净改与最终内容的对照、审批与合入截点、比较列表与选例裁剪的缺口、全树复核、[GitHub 右树截断反例](domains/sisyphus/pitfalls/deployment-patch-and-path-evidence.md#如何证明反例命中了右树截断分支)、服务范围判空和停止读取的条件。
- 2026-12-26：[GitHub 事件受理、留档与部署的分层验收](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md) — 核对回执、运行制品、阶段性 PR、强推历史、跨仓提测、默认部署、首服务冒烟、高风险回执转存、换版采样、相邻部署差异与待核迁移、多环境回执逐项核验、同一代码树的测试范围与多服务部署、双区构建路由、共享镜像预检错区反例、运行摘要复核、CI 漏选、数据库条件跳过、独立冻结必测清单、同刻预检、工作负载反查、多容器和跨区异名登记冲突、动态任务的同标签多摘要核对、站点与分发渠道的发布证据、超时后逐服务核对换版与跨仓依赖、定时任务退出与业务结果、迟到更新与补收副作用、夜测执行和性能判定。 补充自审的 ACK 端点与目标地域、构建和前驱基线核对。
- 2026-12-31：[VidMuse 与模型开放平台的上线审查场景基线](domains/sisyphus/projects/release-review-high-risk-scenarios-baseline.md) — 15 项场景的服务边界、选例入口和覆盖缺口。 补充应测项、执行回执与阻断来源的核对方法。
- 2026-12-22：[变更审查的归档权限与选例依据](domains/sisyphus/pitfalls/change-center-archive-and-direct-trace.md) — 核对共享桶路径、旧档读取与逐场景命中，分开判定对账和建计划。
- 2026-12-21：[Athena 通知重试耗尽后同 ID 回调受阻](domains/sandai-platform/pitfalls/notification-order-retry.md) — 顺序键残留、隔离复现与回调吞吐口径。补充过期后同 ID 再投递验证。
- 2026-12-24：[上传失败的 trace 和原始错误](domains/sandai-platform/pitfalls/content-review-unavailable.md#上传失败的-trace-和原始错误) — 区分图片写入阶段与审核异常，追踪软删记录并核对数美 9101 权限错误。
- 2026-12-24：[灰度上传与生成审核交叉验证](domains/sandai-platform/pitfalls/content-review-unavailable.md#灰度上传与生成审核交叉验证) — 同账号切换与预上传对照，回收失败素材。
- 2026-12-21：[输入文本审核限流](domains/sandai-platform/pitfalls/content-review-unavailable.md#输入文本审核限流) — 核对 MAGI-2 内部错误与上游文本审核限流，区分任务和审核项。

- 2026-12-21：[开放平台终态量下降的判断边界](domains/sandai-platform/pitfalls/openapi-terminal-volume-alert.md) — 区分受理下降、交付停滞与入口不可达，补充云监控通知去重、创建及排队恢复线和卡住任务通知回放。

- 2026-12-14：[海光协调器换 Pod 后的分段恢复](domains/sandai-platform/pitfalls/athena-role-drain-terminal-dip.md#2026-12-14-海光协调器换-pod-后的分段恢复) — 按 Ready、入队、旧单补报和新单首个成功分别验恢复。

- 2026-12-17：[Zeus 风控和错误映射的 Dev 验收入口](domains/sandai-platform/refs/zeus-risk-control-dev-acceptance.md) — 核对在线镜像与 Batch Worker 独立发布、逐行错误和余额暂停，按 Trace 与求值指标区分漏拦证据，按 ApiService 上报矩阵核对异步回包和退款，补充双区 Staging 规则快照 SQL 异常、库名核对、标识协议和规则求值超预算的取证，并记录旧任务按模态回退与真实参考媒体异步编解码测试，含正则修复与 Staging 独立 Batch Worker 的复验。

- 2026-12-22：[MySQL 8.0.18 四池锁读 1142](domains/sisyphus/pitfalls/mysql8018-locking-reads.md) — 隔离复现、区分夹具和业务失败、项目行串行化、域内 guard 列权限与自增主键间隙锁、客户端超时后仍可能提交、单连接串读、归档与普通写入排队、跨池断连、套件目录夹具和迁移残表预检。 补充发布前后四池授权、首笔建目录与全量标签对账。核对停写迁移跳过条件和四池账号操作。
- 2026-12-30：[Sisyphus 套件选集与报告隔离验收](domains/sisyphus/pitfalls/suite-scope-and-report-isolation.md) — 区分省略与空数组，按同一次尝试核对命令、实选和归档，识别混版与回退风险。
- 2027-01-02：[Sisyphus 扫描排队与上线审查证据](domains/sisyphus/pitfalls/scan-and-release-evidence.md) — 从修订追到 Job 与回调，区分模拟时延和生产旁证，核对部署前驱、评估与证据修订、手工更正、同轮专项、授权和注销边界，补充历史平台角色、降权与目标回执分页。另列首报计时误差、登录夹具与成员行断言。 补充扫描排队时的同键回放、新键选版和节点移除核验。 见[部分回移时如何核对双端来源](domains/sisyphus/pitfalls/scan-and-release-evidence.md#部分回移时如何核对双端来源)、[旧回执的来源判定](domains/sisyphus/pitfalls/scan-and-release-evidence.md#脚本提交可解析时怎样核对应用来源)及[逐目标交存与首报计时](domains/sisyphus/pitfalls/scan-and-release-evidence.md#首报是否在十分钟内可查)。 另见[审查修订与部署替代](domains/sisyphus/pitfalls/scan-and-release-evidence.md#最新审查修订与在用部署)、[跨项目回执的 404 契约](domains/sisyphus/pitfalls/scan-and-release-evidence.md#跨项目读取回执为何返回-404)。
- 2026-12-25：[Sisyphus 项目隔离与历史证据验证](domains/sisyphus/pitfalls/project-isolation-and-historical-evidence.md) — 扫描成员、重绑签认、计划冻结、缓存与迟到回包、报告子行归属、双阈值、定时回执、首败与复验隔离、分页总数、运行来源与返回路径、V5 微秒跨页排序、解绑版本校验、绑定列表回读失败、并发添加与窄屏抽屉、功能用例跨页引用和整组执行范围、服务变更路径去重与跨区排除、XMind 叶子计数、快速执行切项目时的路由与表单时序、扫描成员身份、集成测试跳过与历史数据准备。附[初始化列表契约](domains/sisyphus/pitfalls/project-isolation-and-historical-evidence.md#初始化前核对项目列表结构)。

- 2026-12-15：[Sisyphus 发布质量证据与重试定位](domains/sisyphus/refs/release-quality-attempt.md) — 按执行尝试、实际检出与产物摘要核实发布，排查换基线后仍检出旧树、缓存失效和重复构建。附 Runner 配对材料的来源和比对方法。 附离线 OCI 导出名称、证明主体与同版恢复能力的判定。 含同版恢复、进程目录和退出回执核对。 补充同一提交审计转红、嵌套依赖与传输验证（2027-01-01）。

- 2026-12-14：[Zeus 国内与海外 Staging 发放和 Key IP 白名单验收](domains/sandai-platform/refs/zeus-staging-credit-grants-and-key-ip-acceptance.md) — 核对站点级撤销权限、分类台账与回收对账，以及三类 OpenAPI 入口的白名单生效和临时 Key 回收。
- 2026-12-14：[Dev 发放分类与财务对账字段的契约核对](domains/sandai-platform/refs/admin-balance-grant-entrypoints.md#dev-发放分类与财务对账字段的契约核对) — 对照实际镜像验证发放、撤销、台账及修订后的旧字段拒绝行为。

- 2026-12-22：[生产模型 Redis 待取消息核验](domains/sandai-platform/refs/inference-concurrency-dashboard-entrypoints.md#生产模型-redis-待取消息核验) — 区分旧样本、缺采和已清空。
- 2026-12-21：[按同批任务复核交付分位数](domains/sandai-platform/refs/inference-concurrency-dashboard-entrypoints.md#按同批任务复核交付分位数) — 区分分桶插值、归窗和跨系统计时差异。
- 2026-12-14：[参考图校验和提示词增强前的读图等待](domains/sandai-platform/refs/inference-concurrency-dashboard-entrypoints.md#参考图校验和提示词增强前的读图等待) — 按步骤 ID 和完整对象路径区分读图长尾与增强模型实际耗时。

- 2026-12-12：[用 preparationReason 核对创建超时](domains/sandai-platform/pitfalls/ark-client-disconnect-503.md#用-preparationreason-核对创建超时) — 用当前镜像与生产日志区分素材准备预算和调用连接提前关闭。

- 2026-12-12：[共享池 Ready 心跳与推理并发槽](domains/sandai-platform/refs/inference-concurrency-dashboard-entrypoints.md#共享池-ready-心跳与推理并发槽) — 对齐国内与海外在途、CP16 双节点宽度及同秒实际执行。

- 2026-12-12：[按参考视频时长复核生产 E2E P90](domains/sandai-platform/refs/inference-concurrency-dashboard-entrypoints.md#按参考视频时长复核生产-e2e-p90) — 按 Zeus 公开成功与 Athena 关联参考素材，逐单扣除推理排队后复算 P90。含 2026-12-14 单任务去噪计时与按参考视频时长分层的对照。

- 2026-12-12：[普通时长措辞命中 regional](domains/sandai-platform/refs/moderation-failure-census-entrypoints.md#2026-12-12-时长措辞命中-regional-标签) — 对齐 Green 原词、送审分段哈希和提示词的时长语境。

- 2026-12-11：[批量长任务的成片审核与耗时拆解](domains/sandai-platform/refs/athena-output-video-moderation-entrypoints.md#批量长任务的成片审核与耗时拆解) — 用 Green 原回执查画面命中标签和帧偏移，沿 Zeus、Athena 与 Worker 时间点核对主要耗时。

- 2026-12-11：[V2 长提示词后续分段被拒与素材审核状态](domains/sandai-platform/refs/green-text-direct-review.md#后续文本分段被拒时核对素材审核状态) — 按输入账本定位分段与参考图状态，再用 DataId 和正文哈希核对 Green 原始命中词。

- 2026-12-11：[同文回放的推理机器与 PE 生效值](domains/sandai-platform/refs/inference-concurrency-dashboard-entrypoints.md#同文回放的推理机器与-pe-生效值) — 按原始提示词重新计数，用实际执行组和 Worker 回执确认机器，结合生效开关与前处理核对 PE。

- 2026-12-11：[Magi-2 提高参考素材数量须贯通 Zeus、Athena API 和 Worker](domains/sandai-platform/pitfalls/magi-2-reference-count-limit-layers.md) — 核对组织模型限制、参考 PE 与自动规格准入、Worker VAE 数量限制及灰度顺序。

- 2026-12-11：[文本审核 Plus 的灰度验收方法](domains/sandai-platform/refs/text-moderation-plus-dev-verification.md) — 对齐部署镜像、供应商词库、多处滑窗边界、混合命中豁免和集成基线对照。

- 2026-12-10：[Zeus 双区生产余额与生成字段验收](domains/sandai-platform/refs/zeus-dual-production-generation-and-balance.md) — 核对余额 20 RPM、文档下线及在线字段，通过单条 Batch 对照识别美国离线清单缺字段。

- 2026-12-11：[源站误设 Content-Encoding 为 utf-8 导致参考图 URL 被拒](domains/sandai-platform/pitfalls/zeus-png-url-http-utf8-content-encoding.md) — 对照完整 GET、原始 PNG 字节、部署版本和下载错误映射。

- 2026-12-10：[美西方舟创建等待超时后的受理核对](domains/sandai-platform/pitfalls/ark-reference-image-url-503.md#美西方舟创建等待超时后的受理核对) — 比对原始提示词、配置和素材字节数，按应用起点、200 回执及公开终态排查创建超时。

- 2026-12-10：[Zeus 国内和美国 Staging 生成与余额验收](domains/sandai-platform/refs/zeus-dual-staging-generation-and-balance.md) — 双区回读安全标识、分辨率和种子，对账余额并在 Spring MVC 隔离复现 GET 请求体未校验。

- 2026-12-10：[Zeus PR #576 Dev 安全标识与输出规格验收](domains/sandai-platform/refs/zeus-pr576-dev-safety-identifier-output.md) — 对照 Dev 镜像与 PR head，跨 V2 和方舟核对安全标识、null 契约和 seed 边界。

- 2026-12-10：[Playground 提交结果待确认的查证](domains/sandai-platform/pitfalls/playground-submission-result-unknown.md) — 对照前端分支、Zeus 日志和任务记录，附真实模型目录的自适应画幅校验冲突复现。

- 2026-12-10：[Magi-2 查单先核对后台浏览器路径与编号类型](domains/sandai-platform/pitfalls/magi2-task-lookup-browser-path-and-asset-id.md) — 定位并修复后台浏览器路径，按 Zeus 路由区分素材上传编号与生成任务号，并验证真实飞书回帖。

- 2026-12-10：[Mac 查询 Athena Disagg 部署历史日志](domains/sandai-platform/refs/athena-disagg-logtail-macos.md) — 核对当前命令和只读鉴权，按部署标签分页导出 CI 或生产 SLS 日志。

- 2026-12-10：[Zeus Dev 余额接口验收分开核对网关与应用状态](domains/sandai-platform/pitfalls/zeus-openapi-balance-dev-contract-checks.md) — 对照公网和应用端口验证文档下线，复核 GET 请求体、余额和组织限流。

- 2026-12-10：[素材上传的预览审核](domains/sandai-platform/pitfalls/content-review-unavailable.md#素材上传的预览审核) — 按区域 Zeus 日志定位上传 503 的审核阶段，并用同组织回读确认内部素材 ID 的可访问性。

- 2026-12-10：[Athena 未匹配路由的 404 触发推理 API 告警](domains/sandai-platform/pitfalls/athena-unmatched-404-inference-alert.md) — 拆分 HTTP 状态和路由，沿 ALB 复核探测流量并对照建单与交付。

- 2026-12-09：[方舟单首帧开启提示词增强时的空文本提交失败](domains/sandai-platform/pitfalls/ark-first-frame-empty-prompt-with-pe.md) — 从受理后 422 回查持久化提示词及两版校验器，并用同组合生产成片验证 4 秒。

- 2026-12-09：[Staging 成片成功后详情 503 与 OSS 签名失败](domains/sandai-platform/pitfalls/staging-video-regional-endpoint-signing-failed.md) — 双区对齐后台选档、PE 和成片元数据，按 Task ID 追查公开详情取链失败。

- 2026-12-09：[CN 生产 Magi 自动规格准入与方舟回传](domains/sandai-platform/pitfalls/magi-cn-prod-auto-spec-model-config-and-ark-readback.md) — 对齐运行版本、模型变体、公开详情与实片，核对自动请求 400 和 21:9 回传。 含配置开放后的生产 PE 开关配对、选档和实片复测。 补充美西生产同一条件下的端到端回归与双区对照。

- 2026-12-09：[Athena 共享 OSS 拒绝访问造成推理集群同步降产](domains/sandai-platform/pitfalls/athena-shared-oss-access-denied.md) — 按终态复算、跨集群 Job 上传日志和权限审计对照，含双区恢复核对。

- 2026-12-09：[外链历史 503 复测需核对当次下载原因](domains/sandai-platform/pitfalls/ark-historical-503-dev-replay-pr559.md) — PR #559 Dev 验收，覆盖原始读流截断、DNS、TLS 对照与调用方断开。

- 2026-12-09：[Staging 指定模型与方舟 ratio 复验](domains/sandai-platform/pitfalls/zeus-dev-release-image-tag-drift.md#2026-12-09-指定模型复验与-ratio-修复) — CN 和 Global 真实模型六画幅回包，附模型恢复与双区发布后复验。

- 2026-12-11：[Magi-2 图片审核回执与机器人按审核项路由](domains/sandai-platform/pitfalls/magi-image-receipt-misclassification-and-bot-routing.md) — 按 Athena 失败项和 Green DataId 对齐古装文书图片回执、哈希和机器人线上回放。
- 2026-12-09：[Magi-2 飞书机器人填表接入](domains/sandai-platform/refs/magi-feishu-bot-table-write.md) — 核对话题工具、专用飞书 CLI、应用 scope 和目标表授权，附原生接口与视图内回填验收。

- 2026-12-09：[平台大用量聚合提速后仍需单独验收状态分页](domains/sandai-platform/pitfalls/platform-usage-phase0-aggregate-vs-pagination.md) — PR #574 的 Dev 冒烟、百万级聚合和状态深分页回归对照。

- 2026-12-09：[Musi 定时任务暂停与已读恢复验收入口](domains/vidmuse/refs/musi-schedule-inactivity-validation.md) — 用扫描 Job、同一批任务 ID 和真实前端已读回执核对暂停与恢复。

- 2026-12-09：[方舟模型校验 400 提前结束外链复测](domains/sandai-platform/pitfalls/ark-model-validation-before-media.md) — 用请求阶段核对素材下载，补充同一输入改用 1080p 的生产复测。

- 2026-12-09：[Worker 前处理失败后协调器无法回报](domains/sandai-platform/pitfalls/athena-worker-preprocess-error-orphan-no-token.md) — 关联 Worker 接单、素材 DNS 异常与协调器丢弃回执，定位 Athena 的 pending 状态滞留。

- 2026-12-08：[Batch 创建 429 与未结束批次上限](domains/sandai-platform/pitfalls/batch-create-429-active-limit-idle-window.md) — 用上海入口、组织历史批次数和实际模型闲时策略定位 429。

- 2026-12-08：[Playground 自动时长需要消费目录的特殊值](domains/sandai-platform/pitfalls/playground-adaptive-duration-schema.md) — 用目录与页面对照检查自动选项和冻结提示。
- 2026-12-08：[Dev fake 审核抽样与自适应规格验收](domains/sandai-platform/pitfalls/content-review-unavailable.md#2026-12-08-dev-fake-审核抽样与自适应规格验收) — 从选档、Dev 测试片与阿里云回执分别确认审核拒绝和规格。
- 2026-12-08：[Dev 自动画幅输出审核在旧 Worker 校验失败](domains/sandai-platform/pitfalls/content-review-unavailable.md#2026-12-08-旧后处理-worker-校验-auto-失败) — 用选档、审核账本和后处理 Pod 原始堆栈定位版本不一致。

- 2026-12-08：[开放平台飞书需求测试归档入口](domains/sandai-platform/refs/feishu-demand-test-archive.md) — 从迭代索引进入独立验收页、用例与遗留问题。 含每周归档规范、Project 上线单及线上问题回查入口。

- 2026-12-08：[开放平台调用方排队超时后的任务状态核验](domains/sandai-platform/pitfalls/openapi-client-queue-timeout-vs-task-state.md) — 逐 ID 对齐平台当前状态、实际派发与客户等待截止，核对同组重试的重复成功。 附组织有效并发为 1 时的排队和交接证据。

- 2026-12-08：[方舟创建在素材准备时断开，Zeus 记 503 而 ALB 记 499](domains/sandai-platform/pitfalls/ark-client-disconnect-503.md) — 用同一时窗对照应用与 ALB 状态，并按生产镜像核对断开分支。

- 2026-12-08：[双 Staging 内联 Base64 回归](domains/sandai-platform/refs/offline-batch-api-test-entrypoints.md#2026-12-08-双-staging-内联-base64-回归) — 对照后置字段错误、模型角色和从合法内联行到 Task ID 的执行边界。

- 2026-12-08：[VidMuse 国内与海外常用入口](domains/vidmuse/refs/site-and-operations-directory.md) — 前端、后台、SLS、监控与测试的飞书索引。
- 2026-12-08：[模型与开放平台国内与海外常用入口](domains/sandai-platform/refs/site-and-operations-directory.md) — 国内外门户、OpenAPI、后台、SLS、Grafana 和发布的飞书索引。

- 2026-12-08：[Staging CN 方舟 1080p 六画幅](domains/sandai-platform/pitfalls/zeus-dev-release-image-tag-drift.md#2026-12-08-staging-cn-的-1080p-六画幅) — 按真实成片尺寸与详情回包验收分辨率档位，记录 21:9 的 ratio 省略。

- 2026-12-08：[从 VidMuse Thread ID 串起日志](domains/vidmuse/refs/thread-log-lineage-entrypoints.md) — 产品到 AION 的 ID 映射、Runner 与结构化执行日志、RTC/模型/推理关联和结果回写查证。附国内 Beta 建单 503 的原始状态与 generation ID 回查。

- 2026-12-08：[Batch 大体积内联 Base64 的 EOF 回归](domains/sandai-platform/refs/offline-batch-api-test-entrypoints.md#2026-12-08-大体积内联-base64-的-eof-回归) — 用跨块真格式素材和字段负例验证派发解析，再按模型权限与 Task 回执判断覆盖范围。

- 2026-12-08：[Zeus Dev 验收从实际镜像标签追到源码](domains/sandai-platform/pitfalls/zeus-dev-release-image-tag-drift.md) — 对照工作流提交、手动镜像标签和 Pod 回读，以同一批历史任务验证重部署前后的方舟分辨率回包。

- 2026-12-08：[上传与生成引用的素材下限](domains/sandai-platform/refs/generation-input-limits-and-options.md#2026-12-08-上传与生成引用的素材下限) — 核对空文件、上传图片尺寸、音视频时长与组织模型覆盖的入口。

- 2026-12-07：[双 Staging Batch PUBLIC 部署与控制台入口](domains/sandai-platform/refs/offline-batch-api-test-entrypoints.md#2026-12-07-双-staging-public-部署与控制台入口) — 对照双环境 OpenAPI 与独立 Dispatcher 发布、海外容器挂载配置，定位旧前端退役后的登录入口，并补录国内指定组织单条 Batch 的 202/200 实测。
- 2026-12-07：[Batch PUBLIC 配置和运行验收](domains/sandai-platform/refs/offline-batch-api-test-entrypoints.md#2026-12-07-batch-public-配置和运行验收) — 对齐 PR 分支发布、Pod 镜像摘要、滚动后有效配置与普通组织的无生成准入验证。 附 Dev PUBLIC 的运行时配置、实际 202 和模型权限回读。

- 2026-12-07：[Magi War Room 推理缺陷登记与证据回查](domains/sandai-platform/refs/feishu-project-inference-defect-triage.md) — 缺陷导航启用、I-5 逐 Job 终态核对、I-6/I-8 节点证据及 JKE SLS 回查入口。 附 OPEN 状态下的分配限制、指定用户组授权和空间成员回读。

- 2026-12-07：[闲时任务混入在线 E2E 的尾延迟](domains/sandai-platform/pitfalls/openapi-idle-mixed-e2e-percentile.md) — 回放 06 的混合 P95、在线直方图与 Athena 队列状态，区分放行等待和执行异常。 附 06、08 与 Inference 业务和技术看板发布及双区回放。

- 2026-12-07：[Athena 输入文本审核汇总原因与 Green 原始标签](domains/sandai-platform/pitfalls/athena-text-moderation-multi-label.md) — 按文本切片、DataId 和哈希核对多标签回执及触发词语境。 补充文本中风险与阻断标签的判定口径。

- 2026-12-07：[Worker SLS 的补传、计数和扫描完整性](domains/sandai-platform/pitfalls/athena-worker-sls-timestamp-replay.md) — 用三个时间戳、逐角色对照和同窗 Scan 回读核对 JKE 与其他执行组，定位受影响的看板和告警。

- 2026-12-07：[Susu 初始化校验也会触发 ACK 告警](domains/sandai-platform/refs/higgsfield-sla-history.md#susu-初始化校验也会触发-ack-告警) — 从 Job owner 定位独立初始化任务和日报自动启用的边界。

- 2026-12-07：[双区 Batch Dispatcher 就绪与采集覆盖](domains/sandai-platform/pitfalls/openapi-batch-dispatcher-telemetry-coverage.md) — 用两区 Pod 标签、Prometheus 目标和 SLS 配置判断采集空白范围。 附 I-4 的旧告警回放及排除闲时后的上线验收。

- 2026-12-06：[Athena 前处理滚动发布时的素材租约冲突](domains/sandai-platform/pitfalls/athena-reference-lease-rollout-errors.md) — 用异常类型、Pod 批次和重试处理解释控制面回滚日志。

- 2026-12-06：[开放平台闲时队列完成量](domains/sandai-platform/refs/openapi-idle-queue-hourly-completions.md) — 双区每小时完成图、Athena 队列与 Zeus 公开终态口径和策略回查。 补充真实 Batch 受理批次、JSONL 行数与 Grafana idle Job 对账。

- 2026-12-06：[Higgsfield 盘中告警 Job 达到重试上限](domains/sandai-platform/refs/higgsfield-sla-history.md#盘中告警-job-达到重试上限) — 按同一轮次对齐 SLA 计算、通知状态与 Pod 日志，含飞书 10014 和独立定时任务的暂停回读。

- 2026-12-06：[开放平台上海和美国生产只读回归](domains/sandai-platform/refs/production-readonly-regression.md) — 复用历史测试任务和素材，核对双区鉴权与生产 Ark 兼容入口。

- 2026-12-07：[Idle Worker 消费后未开跑的环境核对](domains/sandai-platform/pitfalls/idle-worker-athena-endpoint-mismatch.md) — 按 Celery 回执、Athena Host 与业务码定位生产闲时作业未进入推理。 含 Alchemy 资源池、执行组与生产入口的核对方法。 含原作业重新排队与首个 MP4 全片下载验证。
- 2026-12-07：[闲时窗口关闭与批次到期](domains/sandai-platform/refs/offline-batch-api-test-entrypoints.md#2026-12-07-闲时窗口关闭与批次到期) — 用派发时间、开跑时间和过期数独立复验窗口边界。 含策略改版后中午恢复派发的查证。
- 2026-12-07：[上海生产 Batch 5,000 行重试验收](domains/sandai-platform/refs/offline-batch-api-test-entrypoints.md#2026-12-07-上海生产-5000-行重试验收) — 从幂等受理、余额暂停与续跑到全批接单、Worker 领取和清单回读。
- 2026-12-06：[离线 Batch API 验收入口](domains/sandai-platform/refs/offline-batch-api-test-entrypoints.md) — 按 Dev 运行版本与请求链路核对白名单、闲时队列、增量结果、过期和账本。含首轮执行入口、Athena 凭据和业务回包分层、未接单过期、香港 Dev 准入和模型路由的实测入口。含对外模型名、组织路由、Batch 队列、Dev 跨发布与 Athena 索引实测。 补充路由恢复后新旧批对账、组织频控豁免与配套契约分歧。 补充回调服务跨版本漏写批次账本和补查盲区。 补充独立频控组织、Dev 登录准入和单任务账务取证。 补充单邮箱准入和零推理频控验证。 补充未结束批次上限恢复和运行中拆单水位采样。 补充部分成功到期收尾与独立 Dispatcher 版本核对。 补充过期退款的流水对账和审计补偿。 补充在线冒烟的模型映射和失败退款核对。 补充默认模型与组织临时覆盖的历史辨认及审计路径。 补充单组织临时路由的普通在线队列验收证据。 补充独立槽位、短窗口退款测试和运行版本与 PostgreSQL 索引复验。 记录结果不可交付时的原扣原退验收。 补充双区生产的账号、实际模型路由与独立 Dispatcher 的发布、ACK 工作负载交叉核对。 补充 Athena 生产模型注册、策略版本和 Worker 心跳的只读入口。 补录生产不创建批次的鉴权探测。 补录生产 OSS 完成分片上传的 500、Dev 跨版本复现、引入 PR 和修复前后的 SDK 排序回归方法。 补 image_unavailable 的素材阶段、批次行及 OSS 横向对账。 含历史 Pod IP、OSS 真实请求时间与 Batch 重试对照。

- 2026-12-05：[Magi 自动规格与 PE 验收入口](domains/sandai-platform/refs/magi-adaptive-pe-validation.md) — 区分请求字段、提示词选档与 fake 媒体，回查 PE 关闭的拒绝层级。 补充关 PE 下发、画幅转发和固定时长区间的配置语义。

- 2026-12-05：[京东中卫推理通信超时与执行副本失联](domains/sandai-platform/pitfalls/athena-jd-s5000-collective-timeout.md) — 对齐分布式计算、执行副本心跳、终态窗口及 watchdog 重启，核实告警恢复和容量边界。

- 2026-12-04：[推理 Worker 重启丢任务告警](domains/sandai-platform/refs/inference-worker-restart-alert.md) — 日志计数口径、边界预览与线上评估回读。

- 2026-12-04：[Athena 成片宽高与输出档位](domains/sandai-platform/refs/v2-input-validation-entrypoints.md#athena-成片宽高与输出档位) — 核对 Worker 基础、超分和最终尺寸，并按地区、档位、画幅回读完整成片。 补充 Ark 查询字段与交付资产的对照。 补充开放平台只读 pytest 的独立扫描路径和迁移映射入口。

- 2026-12-04：[用 ALB 499 和 Zeus 503 确认关闭方向](domains/sandai-platform/pitfalls/v2-creation-preparation-timeout.md#用-alb-499-和-zeus-503-确认关闭方向) — 按同一请求对齐入口日志、应用 Trace 与素材登记，用 OSS 请求耗时回查慢传输。
- 2026-12-04：[用素材登记反查未受理的请求](domains/sandai-platform/pitfalls/v2-creation-preparation-timeout.md#用素材登记反查未受理的请求) — 用精确字节数、五组时间窗口和对象回读对齐建单前 503，并沿异常栈确认上游连接断开。

- 2026-12-04：[创建接口约 300 秒的素材准备超时](domains/sandai-platform/pitfalls/v2-creation-preparation-timeout.md) — 用状态日志、请求 ID 和相邻窗口核对受理前 503 的阶段、耗时与影响范围。

- 2026-12-04：[Monitoring Agent SLS 超时与运行预算](domains/vidmuse/admin/pitfalls/monitoring-sls-timeout-execution-budget.md) — Kubernetes/Worker 实证入口、恢复告警与调查终态、逐工具超时与预算归因。 补充 2026-12-08 复发及 Admin 诊断字段为空时的原始 Run 复核。 补充 2026-12-14 逐跳 TCP 复现、入口调度恢复、隔离节点复测、正式报告回执、目标抓包、Cilium 入站丢弃证据、源节点 chainer 差异、单节点扩容验收、Zeus 分步迁移、两台旧节点排空和 MCP/CoreDNS 替代端点验收。

- 2026-12-04：[请求导出中出现空字段名和素材路径异常](domains/sandai-platform/pitfalls/request-export-field-in-media-url.md) — 用字段校验与只读素材对照核实请求体异常，沿响应 ID 核对实际终态和 E2E。

- 2026-12-04：[执行组退出与双区成功率下降](domains/sandai-platform/pitfalls/athena-role-drain-terminal-dip.md) — 海光 229 单的退出时间、重投与终态拦截，升级预告、规则触发与退款通知归属核验。

- 2026-12-04：[用量查询 503 的请求日志与指标关联](domains/sandai-platform/refs/development-entrypoints.md#用量查询-503-的请求日志与指标关联) — 用同 Pod 计数和耗时核对仅含状态的完成日志。

- 2026-12-04：[生成任务审核与独立上传审核的边界](domains/sandai-platform/pitfalls/content-review-unavailable.md#生成任务审核与独立上传审核的边界) — 按运行镜像和双区 Athena Job 对账，核对命中的免审范围和仍由 Zeus 执行的上传审核。

- 2026-12-04：[原生 v2 字段级 503 与调用方 Trace 对账](domains/sandai-platform/pitfalls/ark-reference-image-url-503.md#原生-v2-字段级-503-与调用方-trace-对账) — 用 Zeus 响应请求 ID 归因参考图的下载、注册或写入失败，含按文件名匹配的 TLS 握手失败样本和复测边界。

- 2026-12-03：[参考视频略超单段时长上限](domains/sandai-platform/pitfalls/athena-reference-video-duration-boundary.md) — 按相邻窗口对照 Athena 素材失败原因，再关联 Zeus 验证组织与公开结果。

- 2026-12-02：[协调器接收循环刷屏与任务影响](domains/sandai-platform/pitfalls/inference-recv-loop-log-volume.md) — 按 Pod 和日志签名核对重复打印，关联 Job 终态和跨 Worker 重跑证据。

- 2026-12-02：[推理中台 Agent 数据网关 CLI 接入](domains/sandai-platform/refs/inference-data-gateway-cli.md) — 安装、一次性令牌恢复、上海网关身份与目标数据源权限核对。

- 2026-12-02：[参考 WAV 的接近 2 GiB 长度占位](domains/sandai-platform/refs/inference-concurrency-dashboard-entrypoints.md#参考-wav-的接近-2-gib-长度占位) — 对照实际块长度与 FFmpeg 严格解码，覆盖接近 2 GiB 的占位值。

- 2026-12-02：[每周线上问题与分钟级观测](domains/sandai-platform/refs/openapi-inference-dashboard-inventory.md#每周线上问题与分钟级观测) — 按复盘窗口回查主视频发布、重复 GPU 开跑与审核服务故障。

- 2026-12-02：[核对主视频发布 DNS 失败是否告警](domains/sandai-platform/refs/inference-concurrency-dashboard-entrypoints.md#核对主视频发布-dns-失败是否告警) — 对齐 Worker 尝试、成功终态与运维群实际收到的产量告警。

- 2026-12-02：[产物发布与失败状态回报均被拒绝](domains/sandai-platform/refs/inference-concurrency-dashboard-entrypoints.md#产物发布与失败状态回报均被拒绝) — 用 publisher 与状态回报日志解释最终取消的任务为何未交付。

- 2026-12-02：[按组织和模型核对参考图数量上限](domains/sandai-platform/refs/organization-model-reference-image-limits.md) — 核对配置作用域、账号模型目录与实际 API 边界。 补充限额回退、单文件大小与输入审核的对照。 补充 13 项配置边界、批量审计错误与三入口成片验收。 补充 Green 业务码和管理端同模型多字段保存的判定。 补充参考 PE 在服上限与关闭增强的测试口径。 补充默认 PE 调用如何验证组织提额。 含上海生产 20 图开启 PE 成片与三组批量保存复测。 补充组合输入建单 422 的派发追踪。 补充视频网格占用增强服务图片额度。 补充增强重试后的供应商核对。 补充供应商 400 与重试的关联。

- 2026-12-04：[API Key 摘要迁移和生产验收入口](domains/sandai-platform/refs/api-key-digest-staging-entrypoints.md) — 复核双区实际模式、旧明文删列和既有 Bearer 兼容性。

- 2026-12-01：[阿里云跨 VPC 访问 Redis 的路由与验证](global/refs/aliyun-vpc-peering-redis.md) — 应用实际源地址、双向生效路由、Tair 白名单及认证验证。

- 2026-12-01：[开放平台与 Inference 看板盘点入口](domains/sandai-platform/refs/openapi-inference-dashboard-inventory.md) — 双实例同 UID、逐面板数据源、任务时间桶、请求视频秒数和现有告警组的查证方法。 含四视角预览正式入口、时间窗和逐查询回读。 补充生产推理发布与故障报告入口、双告警组和独立零成功规则状态的查证。 附飞书跨团队评审稿及链路主备认领入口。 附五张独立预览板、分母与在途覆盖及复核回执。 含双区 Athena 受理与交付的自然分钟回放、严格与估算分母、水位。

- 2026-12-01：[开放平台参考图数量面板长窗口查询](domains/sandai-platform/pitfalls/openapi-reference-image-count-slow-query.md) — 用相同绝对时间对账 Athena JSON 参考素材分桶，并验证地区筛选。

- 2026-12-01：[批量抽样导出视频案例到 Excel](domains/sandai-platform/pitfalls/openapi-video-case-xlsx-export.md) — 合并两家组织候选池、关联 Athena 产物、保留 Excel 超长 JSON 全文。

- 2026-12-01：[Monitoring Agent 模型目录不可用](domains/vidmuse/admin/pitfalls/monitoring-model-catalog-unavailable.md) — 飞书通用错误码、原 Run 重试耗尽与 Maxwell Worker 日志回查。

- 2026-12-02：[区分成片生成与产物发布失败](domains/sandai-platform/refs/inference-concurrency-dashboard-entrypoints.md#区分成片生成与产物发布失败) — 按 Job 对齐已封装 MP4、缩略图登记异常及最终交付状态。

- 2026-12-02：[参考 WAV 长度占位导致严格解码失败](domains/sandai-platform/refs/inference-concurrency-dashboard-entrypoints.md#参考-wav-长度占位导致严格解码失败) — 以文件头修正前后同一份 PCM 的严格解码结果核对原因。 附入站字节与上游产物归属的核验。

- 2026-12-02：[Athena 参考提示词增强的空文本与纯标点输出](domains/sandai-platform/pitfalls/athena-reference-pe-empty-output.md) — 关联上游返回、渲染摘要与实际派发片段，区分前处理失败和生成偏题。 附模型请求与响应 ID 的来源。

- 2026-12-01：[Athena 提示词增强上游 RBAC 403](domains/sandai-platform/pitfalls/athena-reference-pe-rbac-denial.md) — 用 Zeus 组织归属、Athena 前处理与上游拒绝回执确认集中失败，并按同一增强类型复核恢复。

- 2026-11-30：[Zeus 限流告警与仅含摘要的镜像溯源](domains/vidmuse/admin/pitfalls/monitoring-digest-only-zeus-revision.md) — 按 OCI 摘要类型绑定部署提交，沿 Trace 核对限流与去重影响，保留正式报告验收边界。

- 2026-11-30：[Green 独立文本送审与回执核对](domains/sandai-platform/refs/green-text-direct-review.md) — 逐条审核原文、按数据 ID 核对同步回执，以及与平台生成审核的范围区别。 含生产长提示词的分段哈希关联与命中词回查。

- 2026-12-16：[Athena 夜测在占位权重转换时停止](domains/sandai-platform/pitfalls/athena-placeholder-ep-nightly.md) — 区分重复读取、容器停止和替换调度失败。
- 2026-11-30：[06 瀑布因 Worker 日志扫描不完整而空白](domains/sandai-platform/pitfalls/athena-worker-sls-waterfalls-partial-scan.md) — 通过 Job ID 交集、日志时间覆盖和短窗回查区分扫描不完整与日志缺失。 补充扫描截断和当前索引覆盖核验。 含 Worker 生命周期与模型分窗修复。

- 2026-11-30：[Athena 管理接口 401 触发推理 API 4xx 告警](domains/sandai-platform/pitfalls/athena-admin-401-inference-alert.md) — 用路由、鉴权指纹聚合和入口日志定位来源，单独核对业务影响和恢复。

- 2026-11-29：[开放平台在途下降与入口请求下降](domains/sandai-platform/pitfalls/openapi-inflight-drop-vs-ingress.md) — 同窗区分共享积压消化、国内 Ark 单组织降量及 ALB 日志覆盖。

- 2026-11-29：[国内 Magi-2 文生与单图参考生复验](domains/sandai-platform/refs/magi2-cn-native-production-entrypoints.md#2026-11-29-文生与单图参考生复验) — 逐条核对 Athena 路由、可下载成片与精确时长偏差。

- 2026-11-29：[美国生产模型变体改路由验收](domains/sandai-platform/refs/v2-input-validation-entrypoints.md#美国生产模型变体改路由验收) — 以配置 revision、两类请求和逐任务 Athena Job 核对内部模型切换。

- 2026-11-29：[Higgsfield 历史 SLA 的复算入口](domains/sandai-platform/refs/higgsfield-sla-history.md) — 按组织核对历史覆盖、实际成片分档、逐日长档占比与混合 P50。 含逐任务 P90 阶段拆解、小时回放及回调送达对账。 含共享机器与单租户在途并发的交叉对账、独享容量估算及硬件换算。 补充数据库首次公开终态、面板建单起点与日志接收时钟。含全平台并发、稳定扩容、混合 Worker、等效 5090 与高压分日超线阶段的复核入口。 补充按实际模型对账共享池 Ready，以及固定到达和持续在途的回放口径。 补充专用看板、自然日续算与美西 SLS 终态正控制。 含客户与全平台双区切换、实时查询与已核验归档的边界。 含区域原片与中央脱敏频数归档的部署前核验。 含[日报归档与权限核验](domains/sandai-platform/refs/higgsfield-sla-history.md#日报托管与汇总读取权限)。 含[SLS 分片正负控](domains/sandai-platform/refs/higgsfield-sla-history.md#校验-sls-插件返回的分片结果)。 [09:30 归档及 10:00 飞书投递](domains/sandai-platform/refs/higgsfield-sla-history.md#higgsfield-日报的定时归档与飞书投递)含隔离群图文、身份与按日回执核验。 含[盘中 SLA 越线告警](domains/sandai-platform/refs/higgsfield-sla-history.md#盘中-sla-越线告警)与恢复验收。 含[共享池心跳面板从指标迁移到明细库](domains/sandai-platform/refs/higgsfield-sla-history.md#共享池心跳面板从指标迁移到明细库)。 含[今日累计与告警状态的独立水位](domains/sandai-platform/refs/higgsfield-sla-history.md#今日累计与告警状态的独立水位)及字段统计索引、完整日选择验证。 含累计水位停滞与定时汇总恢复验证。 含总终态样本差额及故障短窗的分阶段复核。 含实际帧长及实时条款 B 对超 30 秒成片的统计口径。 含[从产出与受理两条时间轴确定故障时段](domains/sandai-platform/refs/higgsfield-sla-history.md#从产出与受理两条时间轴确定故障时段)。 含[按筛选时间查询 SLA 与补齐自然日趋势](domains/sandai-platform/refs/higgsfield-sla-history.md#按筛选时间查询-sla-与补齐自然日趋势)。 含[在途回落时核验积压与稳态 SLA](domains/sandai-platform/refs/higgsfield-sla-history.md#在途回落时核验积压与稳态-sla)。 含[单客户对外故障影响核验](domains/sandai-platform/refs/higgsfield-sla-history.md#单客户对外故障影响核验)。 含[所选完整自然日空表的复核](domains/sandai-platform/refs/higgsfield-sla-history.md#所选完整自然日明细返回空表)。 含[只向群发送每日早报](domains/sandai-platform/refs/higgsfield-sla-history.md#只向群发送每日早报)。 补充北京跨日后今日累计水位及汇总库读权限核验。 参见[所选时段暂空与今日累计水位停滞](domains/sandai-platform/refs/higgsfield-sla-history.md#所选时段暂空与今日累计水位停滞)。 参见[同一受理批次的积压与分位判定](domains/sandai-platform/refs/higgsfield-sla-history.md#同一受理批次的积压与分位判定)。 参见[分别估算旧单结束和全队列清空的时间](domains/sandai-platform/refs/higgsfield-sla-history.md#分别估算旧单结束和全队列清空的时间)。 补充未终态年龄约束下的分位回线笔数和旧单剔除对照。 参见[七个完整自然日与飞书日报的核验](domains/sandai-platform/refs/higgsfield-sla-history.md#七个完整自然日与飞书日报的核验)。 补充日报按看板合并超过 30 秒的成片及云端代码回读。 补充更换日报机器人时的测试群成员与图文回读验收。 补充群消息中 HTML 日报入口的核验。 补充机器人改名和头像发布后的回读。 补充资源组新增后对账等效 5090 的方法。 含[Grafana 完整自然日自动归档](domains/sandai-platform/refs/higgsfield-sla-history.md#grafana-完整自然日自动归档)及云端回放验收。 含[按峰值供给或实际 Ready 估算单客户并发](domains/sandai-platform/refs/higgsfield-sla-history.md#按等效-5090-估算-higgsfield-可放并发)。 补充保留或剔除 LibTV 的逐分钟并发余量。 含[按客户受理时在途核验高并发 SLA](domains/sandai-platform/refs/higgsfield-sla-history.md#按客户受理时的在途并发复核-sla)。 补充完整跨夜班次的逐分钟回算与降档补单规则。 补充 GPU 采集迁移日的设备加权与双区日均并发缺测核验。

- 2026-11-28：[OpenAPI 视频生成峰谷与优先级查证入口](domains/sandai-platform/refs/openapi-video-scheduling-tiers.md) — 请求级排队、配额等级及 Zeus / Athena 落地查证。含 Seedance 单条计价、资源包抵扣及方舟低优档与峰谷价查证入口。 补充接入点内同价优先、账号并发及额度内留槽与额外容量的查证。 含闲时档等待下限、期限准入与标准档保护方案。 补充以任务排队和采样覆盖筛选闲时。 补充七日 GPU 空闲卡时、成片秒卡耗和低优交付目标的查证入口。 含跨机并行、逐日满载产量及固定闲时接单量的核算法。 补充全天闲时的滚动期限和跨日额度回放。 含无逐卡遥测机组的正常任务占位反推。 [逐卡缺报时的全池利用率界限](domains/sandai-platform/refs/openapi-video-scheduling-tiers.md#逐卡缺报时界定全池利用率)。 [异构设备补测与产量余量](domains/sandai-platform/refs/openapi-video-scheduling-tiers.md#异构-gpu-补测任务占用与产量余量)。 [机器资源看板的卡时加权复算](domains/sandai-platform/refs/openapi-video-scheduling-tiers.md#按卡时复算机器资源看板的-gpu-利用率)。

- 2026-11-27：[分逻辑组耗时的统计切换](domains/sandai-platform/refs/inference-concurrency-dashboard-entrypoints.md#分逻辑组耗时的统计切换) — 用表格原生下拉原地切换 P95 和均值，核对同批样本及查询复用。

- 2026-11-27：[四阶段耗时的均值和图例](domains/sandai-platform/refs/inference-concurrency-dashboard-entrypoints.md#四阶段耗时的均值和图例) — 复用同一聚合和有效样本，核对图例隔离对新序列的影响。

- 2026-11-27：[Ark 参考图 URL 返回 ServiceUnavailable](domains/sandai-platform/pitfalls/ark-reference-image-url-503.md) — 双区按请求去重、素材下载与 OSS / Athena 注册归因、版本和重试生效查证。 含逐次读超时、共享素材预算与外链重试。 补充原生 v2 签名参考视频的 aws-chunked 响应头排查。 补充外链素材严格头识别的兼容品牌验收。 补充双区素材写入 403 映射创建 503 的对账。 补充 CDN 缓存命中与未命中时完整 GET 的截断对照。 含七牛请求 ID 复用与回源日志对账。 补充六笔 503 按三个图片对象归并和独立复现。

- 2026-11-27：[Athena 参考视频音轨的派发验收](domains/sandai-platform/refs/athena-reference-video-audio-verification.md) — 任务级开关、PE 配置、独立音频与拆轨来源的对照取证。含开放平台参数准入与模型变体查证。 补充 Ark 建单前音轨编码校验与不拆轨的适用边界。 补 PE 声音引用与派发素材分开验收。 含系统提示词与逐单拆轨映射冲突的查证。 补发布组合与 CN Staging 验收指针。

- 2026-11-27：[输出与参考视频的合计时长](domains/sandai-platform/refs/inference-concurrency-dashboard-entrypoints.md#输出与参考视频的合计时长) — 参考视频逐段准备及整单校验两条计时来源。

- 2026-11-27：[开放平台与推理中台离线排障 Skill](domains/sandai-platform/refs/offline-ops-diagnostics-skill.md) — 分享包、无账号断网验收、脱敏输入与仅 Task ID 的取数交接指针。

- 2026-11-27：[开放平台任务参数看板的任务量取数](domains/sandai-platform/refs/openapi-task-params-volume.md) — 用 Athena Job 复算任务量、请求时长五秒档位与累计占比，按 Zeus 受理日志归属海外组织。

- 2026-11-26：[开放平台成片来源和 API Key 归属查证](domains/sandai-platform/refs/openapi-video-provenance-and-key-attribution.md) — 用 MP4 隐式标识、产物和任务记录核对实际模型及用 Key 情况。 附 X 分发版与原始成片的 AIGC 读取对照。

- 2026-11-27：[开放平台在途任务配置看板](domains/sandai-platform/refs/openapi-task-config-dashboard.md) — 06 入口、双区 Prometheus 在途阶段、SLS 逐任务配置与覆盖校验。

- 2026-11-26：[历史并发估算与排队 P95](domains/sandai-platform/refs/inference-concurrency-dashboard-entrypoints.md#2026-11-26-历史并发估算与排队-p95-的核对) — 从机型折算原图定位基准和后续更正，按延迟档位复核并发。 含按入队时点核对历史 10 分钟档的方法。 含逐任务合并排队和生成及覆盖验证。 含由机器组吞吐核算客户并发和时效预期。 含双区公开成功按等效算力加权及日志切片边界复核。

- 2026-11-26：[Athena Worker 关停后任务长时间未重投](domains/sandai-platform/pitfalls/athena-worker-shutdown-delayed-redelivery.md) — 面板最大值溯源、关停恢复超时、Redis 重连先后与 Celery 同任务 ID 重投取证。

- 2026-11-26：[Athena 成片审核规则与耗时查证入口](domains/sandai-platform/refs/athena-output-video-moderation-entrypoints.md) — 从生产任务和 Green 配置回查规则、分区分位数、排队和送审受理前长尾。

- 2026-11-29：[开放平台 API Key 401 的入口与请求查证](domains/sandai-platform/pitfalls/openapi-invalid-api-key-correlation.md) — 用响应请求 ID 对齐双区鉴权日志，核对组织归属、域名、Key 启停状态和错误映射。

- 2026-11-26：[开放平台内容审核不可用的查证方法](domains/sandai-platform/pitfalls/content-review-unavailable.md) — 双区任务去重、Athena 审核异常关联及 Green 视频审核并发错误码核对。按最终审核决策归类，分辨成片拒绝与项目保留的并发错误。 含同窗创建错误、失败终态及素材关联核对。

- 2026-11-26：[开放平台生产信号告警接入](domains/sandai-platform/refs/openapi-production-signal-alerts.md) — 组织建单、首次公开终态、共享推理 Worker 和余额耗尽的告警入口及取数复核。含重点组织首笔拒单回放和固定余额阈值的币种口径。 含双区拒单规则、两群语音路由和 SLS 查询预览校验。 含生产 PolarDB 对账、双区受理量告警、Prometheus 底层 SLS 时序库、三条指标告警、真实通知回执、飞书卡片指标字段和语音静态接听组回查和 Grafana Webhook 接入。补充双区余额的数据库直读、只读账号类型、KMS 目录权限和告警连接授权。

- 2026-11-25：[参考 PE 空正文与派发前引号转换](domains/sandai-platform/refs/magi2-request-pe-control.md#2026-11-25-pe-结果渲染和派发前引号转换) — 逐 Job 原文和增强文引号、PE 产物、重试及推理派发证据。

- 2026-11-25：[双区启停故障演练](domains/sandai-platform/pitfalls/load-generator-readiness.md#2026-11-25-双区启停故障演练) — 首租约共同放行、部分停发回执、从原账本恢复在途查询。
- 2026-11-25：[核对在途峰值与固定速率窗口](domains/sandai-platform/pitfalls/load-generator-readiness.md#2026-11-25-核对在途峰值与固定速率窗口) — 回算峰值，核对 NAS、逐秒实发，以及日志写入失败后的线程退出与账本接管。
- 2026-11-25：[满账本下复核固定创建 QPS](domains/sandai-platform/pitfalls/load-generator-readiness.md#2026-11-25-满账本下复核固定创建-qps) — 双区真实 Pod、SQLite 持久账本、调度迟到与名额用尽的漏发归因。
- 2026-11-25：[双区共享 Athena 的在途压测](domains/sandai-platform/refs/performance-testing-entrypoints.md#2026-11-25-双区共享-athena-的在途压测) — 自然与测试流量去重、测试组织实际在途、固定创建 QPS、双区预算及原件回源地域的核验。

- 2026-11-25：[组织生成失败按终态和下游原因对账](domains/sandai-platform/refs/openapi-organization-task-volume.md#2026-11-25-组织失败按终态阶段和下游原因对账) — 批量关联 Zeus 与 Athena，核对审核拒绝、服务异常、素材、PE 和提交失败。

- 2026-11-25：[开放平台充值与赠送余额的扣减顺序](domains/sandai-platform/refs/admin-balance-grant-entrypoints.md#2026-11-25-生成扣费按可用批次到期时间排序) — 有效期和同到期批次的排序、跨批次以及双区源码验证。

- 2026-11-25：[Magi-2 素材入模、引用占位符和构图不一致](domains/sandai-platform/refs/magi2-reference-prompt-entrypoints.md#2026-11-25-素材已进入推理而正文引用未对应) — 单任务 Worker 参考图、最终提示词和结构化画幅的对照。

- 2026-11-25：[开放平台组织任务量看板查证](domains/sandai-platform/refs/openapi-organization-task-volume.md) — 组织归属、按公开终态分桶、在途推算及双区取数验收。 含名称与 ID 搜索及组织显示名查证。 含个人实名与企业认证状态查证。 含认证快照和成功率展示。 含双区 PE 开关全量取数、漏项补查及创建时间边界。 含按组织或关联用户核对 PE 的入口及建单前请求的覆盖边界。 含按入口维护组织显示别名。 含双区 Top 5 榜单名称映射。 含 Vidmuse 国内组织的显示别名。 含历史累计任务数据源查证。 含请求受理率和公开终态失败归因。 含失败分类、明细减负、双区数量对账和审核／执行细类的表内展示。 含执行失败字段覆盖核验。 含 Athena 同步校验与 Job 失败字段边界。 含按组织的 SLS 下游执行归因和条件上限。 含双区受理和完成口径、Top 5 与榜外组织按 ID 查询。 含北京跳跃视界、巨日录和网宿的双看板组织映射。 补充生成请求、受理任务与 HTTP 探针的计数口径。 补充任务参数面板按组织拆分 PE 开关的查证口径。 补组织生成失败及退款账本对账入口。 补充云监控创建响应 QPS 的方舟兼容路由覆盖。 补充方舟创建路由跨面板修正和验收。 补充方舟兼容任务查询的 GET 路由及双区验收。 补充数据源改名后的 UID 路由与双区展示验收。 补充全平台入口的双区聚合口径和验证。

- 2026-11-25：[Athena 预处理扩容和推理 Worker 接单查证](domains/sandai-platform/pitfalls/preprocess-scale-and-worker-acceptance.md) — 首尾帧与 PE 计时、共享 CI 流量、节点池调度容量和 Worker 多窗口接单对照。

- 2026-11-25：[ACK 节点池绑定下的 Worker 容量核算](domains/sandai-platform/pitfalls/ack-nodepool-pinned-worker-capacity.md) — 预后处理共享 hostname 反亲和、节点池硬绑定、分批手动扩容及补副本的查证入口。

- 2026-11-24：[VidMuse MAGI-2 专属积分包](domains/vidmuse/refs/magi-credit-package-dev-acceptance.md) — DEV 目录、Stripe 沙箱订单、到账批次、跨模型扣减和结算查证入口。含音频开启时报价缺失、购买拒绝回跳与套餐时长口径。

- 2026-11-24：[Ark 成片分辨率与计费档位](domains/sandai-platform/pitfalls/ark-output-resolution-pricing-key.md) — 生产任务入档 1080p、编码 2206×946 与查询字段的查证入口。

- 2026-11-23：[参考 MP4 音轨编码拒绝](domains/sandai-platform/refs/media-functional-acceptance-entrypoints.md#2026-11-23-参考-mp4-音轨编码拒绝) — Opus 触发 Zeus 同步报错、AAC 对照及建单前拒绝的请求 ID 查证。

- 2026-11-23：[产物水印、输出审核和 Worker 差值](domains/sandai-platform/refs/performance-testing-entrypoints.md#2026-11-23-产物水印输出审核和-worker-差值) — 完整 Celery ID、并行边界、输出审核秒表及 Worker 其他耗时公式。

- 2026-11-23：[Inference 并发资源看板查证入口](domains/sandai-platform/refs/inference-concurrency-dashboard-entrypoints.md) — Worker、最长排队、平台在途估算和低压力取数的查证入口。 补充等待计时失真、已派发快照和分阶段总览查证。 补充 E2E 长尾和阶段瀑布。 更新为实时阶段表并补充后处理边界。 核对 Zeus 状态停留与全链路计时的差异。 补充实时跨系统事件关联及 Athena 建单日志的复核方法。 补充线上瀑布、SLS 扫描和创建时组织归属。 补充执行顺序、P95 排行与 Worker 计时起止。 补充接单前后两层队列的长尾查证和上方 E2E 趋势。 补充快照切换与 Athena 全量批查的读放大风险。 补充组织筛选作用域及状态快照上线顺序。 补充 Zeus 非终态并发及美西 SLS 接入授权。 补充按开关区分榜单读放大和预计快照故障。 补充预计快照隔离及美西只读主体查证。 补充 Grafana 登录人与 SLS 凭据主体复用。 补充用集中服务审计定位 Grafana 凭据主体。 补充美西授权回读及密钥验证入口。 补充美西 SLS 接入和创建阶段采样边界。 补充海外生命周期检索和共享推理关联。 补充海外实时阶段、SLS 索引和长窗口验收。 补充海外高量窗口关联容量、显式子窗口和性能验收。 补充停止跨境投递和单任务查询入口。 含海外六小时阶段趋势的只读分桶复算。 预计并发补充状态与组织归因口径。 含 06 已发布的实时趋势面板入口和验收口径。 补充活跃配额滚动窗口、配置与 SQL 索引的查证。 含阶段趋势的上海 SLS 并行及日志预筛选。 含单任务提示词增强长尾的复核方法。 含成片放行的 Green 原始标签与模板查证。 含参考视频音轨校验和输入自定义词库的失败回查。 补充逐帧人物标签和视频整体风险级别的放行查证。 补 Grafana 单条日志陷阱与同 Worker GPU 交接取证。 含 Worker 编码阶段独立参考音频过短的查证。 含参考视频内短音轨抽取及解码样本查证。 补临近展示的全局实际超售比和同一时刻复算入口。 补充活跃预计并发的双区启用、同镜像重启及 06 验收。 补充 Zeus 待派发、Athena 在途与倍率口径。 补充 E2E 趋势缩短时间范围的建单样本截断。 补充 E2E 完成分桶和滚动窗口对照。 补充单组织待派发积压与实际占槽查证。 补充 libtv 待派发历史对照。 补充按原始提示词反查任务与脱敏 Key。 补充同文提示词的发起时段复核。 补充海外组织额度饱和与积压归属复算。 补充短窗口空白和阶段关联修复。 补充北京推理 Redis 消费断连与带宽查证。 补充推理 List、主从拓扑与跨分片消费约束。 补充节点带宽封顶及推理 broker 分流方案。 补充 Athena 排队趋势的分桶和阶段分母。 补充晚间 i35 素材 OSS 超时和取单断连回查。 补充北京 Tair 公网 TCP 重置与 Celery 订阅超时查证。 补充逐 Proxy 监控与复发时连接拒绝的定位。 补充从 GPU 日志估算共享池正在推理的 Worker。 补充模型执行实例状态的直接采集口径。 补充推理 Worker 估算的采样对齐。 补充多个 Proxy 依次发生连接骤降的查证。 含 06 正在推理 Worker 估算卡。 补充代理闪断的升级配置与支持记录回查。 补充 06 就绪和推理中差额的分组查证。 补充 i35 提交 GPU 前与执行器内部等待的对账方法。 补充 i35 双任务并行及预取和输入准备的区分。 补充 i35 开跑与成功回报背离时的 DNS 查证。 补充 i35 Worker 与外部探测对照及 DNS 修复验收。 补充 06 日志估算与逐 Worker GPU 实测的覆盖差异。 补充 i35 CoreDNS 上游超时与单域名转发恢复的复核。 补充 FIFO 最长等待告警的原始采样对时与任务回查。 补充 02 推理中任务的分钟存量回算的复核。 补充 北京 Redis 断连后的重复 GPU 开跑的复核。 含 Worker 组最终失败率、终态时间缺失与未归组失败的核对。 含全局 Athena 在途时间序列和双区同刻回读方法。 含在途与入口 P95 共用时间轴和成功样本数悬停验收。 含 E2E 摘要超出查询范围时空白和双区索引查证。 补充海外尖峰与已有组织积压的逐任务对账。 补充批量派发配置及按调度 Trace 复算吞吐。 补充扩 Dispatcher 前的领取约束和占槽对账。 补充 02 阶段合计与 06 在途跨系统对账。 补充同组织有界并行的吞吐回放与压测基线。 补充 Athena 终态 HTTPS 回调积压与 Zeus 在途偏高的查证。 补充 Athena 通知服务副本数估算。 补充成功任务 E2E 趋势平均值与 P95 切换验收。 补充后处理瀑布的分段均值与总时长对账。 补充 06 推理模型筛选与 Zeus 聚合标签边界。  补充单模型实际任务与组织共享配额的验收口径。 补充并发与 Ready 矩阵空格、整格和高压整列留出验证。 补充模型迁移的 GPU 归属、生产成功产出与持续在途受理吞吐的复核。 补充跨副本 Ready 瞬时高估与逐 Pod 退出信号核验。 补充成功任务 E2E 的 P50、P75、P90 与对照验收。 补充 E2E 汇总卡与趋势联动的验收口径。 补充 06 Athena 心跳落库的 Ready 和忙碌估算边界。 补充国内 E2E 断崖、长尾滑窗与 ALB 503 重试对账。 补充[Grafana 数据源来源地址与白名单核验](domains/sandai-platform/refs/inference-concurrency-dashboard-entrypoints.md#grafana-数据源来源地址与白名单核验)。 补充 Worker GPU 补计的采样时效和资源组覆盖。 补充单组织降额后的派发停顿、分档恢复和配置传播核验。 补充 02 创建趋势末桶与实际完成量的对照。 补充 06 E2E 空态和 SLS 鉴权回放。 补充双区 E2E 凭据的 RAM 回收站定位和恢复。 附 Grafana SLS 原位换凭据的交接与策略入口。 补充 06 E2E 的 Prometheus 备用取数及免密表单边界。 含 [02 创建窗口与 06 在途快照对账](domains/sandai-platform/refs/inference-concurrency-dashboard-entrypoints.md#对齐-02-的创建窗口与-06-的在途快照)。 补充[区域快照过期时的逐秒回放](domains/sandai-platform/refs/inference-concurrency-dashboard-entrypoints.md#区域任务快照过期时复查全局曲线)。 补充单任务原始提示词、PE 产物及素材的逐项对账。 补充 06 SLS 改名后的 UID 路由与展示验收。 补充 refresh-status 后单 Job 实际重跑、首轮日志中断与 cgroup 峰值的复核。
- 2026-12-01：[推理发布记录与可取队列的对账](domains/sandai-platform/refs/inference-concurrency-dashboard-entrypoints.md#推理发布记录与可取队列的对账) — 核对发布记录、实际取单和逐队列采样，识别状态回报滞后。补充私网 ACK 的 Workbench 实测与未确认消息对账。
- 2026-12-01：[按域名和任务尝试追查 DNS 与重投](domains/sandai-platform/refs/inference-concurrency-dashboard-entrypoints.md#按域名和任务尝试追查-dns-与重投) — 逐次区分状态读取、回报、OSS 和 Redis 恢复，并核对同任务再次领取。
- 2026-12-01：[CP16 分离式组的接单与产出核对](domains/sandai-platform/refs/inference-concurrency-dashboard-entrypoints.md#cp16-分离式组的接单与产出核对) — 用正向 Job 定位 coordinator、publisher 和计算节点，沿真实阶段回查。补充按节点去重停止信号、队列末次样本和首次滞留的对时。补充分离式已接单任务的终态与同 Pod 成功对照。补充 ACK 租户操作与 Tair 云侧历史的交叉核验。
- 2026-12-01：[跨集群 DNS 复发的逐跳查证](domains/sandai-platform/refs/inference-concurrency-dashboard-entrypoints.md#跨集群-dns-复发的逐跳查证) — 核对故障 Pod 的第一跳、转发上游与响应码，区分应用异常和 DNS 协议返回。 补充对照权威应答、CNAME 操作及 ALB 可用区事件。 补充核对 HTTP 出口和 DNS 出口。
- 2026-12-01：[DNS、ALB 固定响应与 WAF 的同窗核验](domains/sandai-platform/refs/inference-concurrency-dashboard-entrypoints.md#dnsalb-固定响应与-waf-的同窗核验) — 从源侧解析、ALB 规则 ID 和 WAF 防护对象核对未回源 403。
- [执行模型迁移后的有效算力](domains/sandai-platform/refs/inference-concurrency-dashboard-entrypoints.md#2026-11-29-执行模型迁移后的有效算力) — 从新鲜心跳、公开路由和交付记录核对在服资源及吞吐率的适用范围。

- 2026-11-23：[Reference PE 调用模型与网关 fallback 的取证](domains/sandai-platform/refs/performance-testing-entrypoints.md#2026-11-23-reference-pe-调用模型与网关-fallback-的取证) — Athena PE 调用、首轮校验、阶段耗时与实际出站路由的取证。

- 2026-11-23：[按机器和素材分层的推理计时](domains/sandai-platform/refs/performance-testing-entrypoints.md#2026-11-23-按机器和素材分层的推理计时) — 实际片长、Worker 输入计数、重复 Step1 标记的 VAE 编码配对与输出交付边界。

- 2026-11-23：[五日阶段和模型计时回查](domains/sandai-platform/refs/performance-testing-entrypoints.md#2026-11-23-五日阶段和模型计时回查) — Worker 阶段时区校准、Athena 建单索引补查和逐日样本口径。

- 2026-11-22：[聚合纯推理耗时](domains/sandai-platform/refs/performance-testing-entrypoints.md#聚合纯推理耗时) — GPU 起止配对、预热排除、精确 Job ID 补齐和 P95 复算入口。

- 2026-11-22：[拆解提示词增强和 GPU 推理长尾](domains/sandai-platform/refs/performance-testing-entrypoints.md#2026-11-22-拆解提示词增强和-gpu-推理长尾) — 对齐切片就绪、GPU 实际开跑、降噪计时与交付，附同规格对照、同 Pod 前后单 GPU 交接和客户端耗时差值的查证入口。

- 2026-11-22：[开放平台组织赠送余额的操作与回查](domains/sandai-platform/refs/admin-balance-grant-entrypoints.md) — 生产环境与组织归属、金额预览、运营赠送批次和流水的核对入口。 补赠额后并发出账的余额回查。 补批量开白时的工作簿定位、组织去重及既有赠额回查。 补唯一错赠批次的主库冲销、原入账保留及管理台回读。

- 2026-11-21：[按创建日统计双区任务量](domains/sandai-platform/refs/performance-testing-entrypoints.md#2026-11-21-按创建日统计双区任务量) — 当日创建边界、派发与终态补齐，以及日志去重统计的覆盖范围。

- 2026-11-21：[Worker 接单后的 GPU 等待](domains/sandai-platform/refs/performance-testing-entrypoints.md#2026-11-21-worker-接单后的-gpu-等待) — 按 Job 与 Pod 对齐接单及 GPU 开始事件，核对同 worker 长短任务和同池完片。

- 2026-11-21：[生成输入限制与请求覆盖查证入口](domains/sandai-platform/refs/generation-input-limits-and-options.md) — PR #518 的阈值分轮、账号隔离、ACK 重部署回读与 MP4 时长探测指针。 补 PR #519 / Athena #819 音轨对照和实际交付查证。 补方舟双区阈值与音轨实测。 补国内生产无声反馈的去音轨步骤与交付查证。 补双区生产发布及公开 Schema 回读边界。 补模型变体与 Playground 素材阈值的来源。 补 Athena 参考素材增强的数量校验、开关及预处理边界。 补 #850 发布与 10 图 5 视频 5 音频生产验收入口。

- 2026-11-21：[分镜生成与切点实测](domains/sandai-platform/refs/playground-account-generation-entrypoints.md#2026-11-21-分镜生成与切点实测) — 独立机位生成、轮轴匹配、屏内外连续帧和声画透视的成片验证。

- 2026-11-21：[单图短片的机身稳定性与切点验收](domains/sandai-platform/refs/playground-account-generation-entrypoints.md#2026-11-21-单图短片的机身稳定性与切点验收) — 用官网单图约束产品姿态，以成片切点和主体结构核对实际效果。

- 2026-11-20：[品牌短片参考素材与重生成回读](domains/sandai-platform/refs/playground-account-generation-entrypoints.md#2026-11-20-品牌短片参考素材与重生成回读) — 官方车型与配色参考、逐图绑定、替换版本与逐笔用量查证。

- 2026-11-20：[多镜头请求的分镜素材预检](domains/sandai-platform/refs/magi2-reference-prompt-entrypoints.md#2026-11-20-多镜头请求的分镜素材预检) — 对齐输出时长、分镜板、素材内容和逐镜音频要求，含外链媒体探测。

- 2026-11-20：[方舟兼容双区对外调用口径](domains/sandai-platform/refs/magi2-reference-prompt-entrypoints.md#2026-11-20-方舟兼容双区对外调用口径) — 双区在线规格、素材上传、SDK 透传和只读鉴权查证入口。

- 2026-11-20：[飞书文档表格中的内嵌视频回填](global/pitfalls/feishu-docx-table-video-preview.md) — 按目标块标识定位，处理本地附件部分成功，使用预览附件移动并回读验证。 补原表追加行、更新新单元格及原有行回读参照。

- 2026-11-20：[双区按创建时间统计 E2E 和生成阶段](domains/sandai-platform/refs/performance-testing-entrypoints.md#2026-11-20-双区按创建时间统计-e2e-和生成阶段) — 美西终态按任务 ID 回查、同一截止时间、看板滚动直方图、一分钟抓取边界和原生 Logstore SQL 的逐分钟验算与发布回读，含请求分段和平台派发等待。

- 2026-11-20：[VidMuse Magi-2 抽卡与 CLI 任务关联](domains/vidmuse/refs/magi2-generation-lineage-entrypoints.md) — 从 Thread 或 AION 请求 ID 串到 OpenAPI 与 Athena，核对派发持久化、实际路由、提示词版本和内部查询入口。

- 2026-11-20：[开放平台审核失败全量取数](domains/sandai-platform/refs/moderation-failure-census-entrypoints.md) — 对齐国内及海外的预发和生产任务、Zeus 终态、共享 Athena 审核决定、媒体 DataId、平台建单 Request ID 和供应商原回执。 含输入审核通过及提示词增强顺序的对照核验。 补两环境共用 Athena 文本审核的配置对照。 补参考音频槽位、原始文件与语音审核回执的关联。 补音频离线试听交付与浏览器验证。 补多分段命中与整单拒绝原因的对应查证、员工审核回执的任务授权及门户登录的复核入口。 补已知 Task ID 时直查 Athena 审核项、结构化日志及 Green DataId 回执的路径。 补 Green 命中词跨语义边界的回执核对。 补按图片 DataId、视频 TaskId 逐条查画面、语音切片及命中关键词。 补作战服标签下逐帧核对工业防护装备的案例。 补道具图、救援服、成片语音、中英文交界、组合词与多标签、文书图同名命中的审核复核样例。 补独立参考音频的 Green TaskId、切片转写、命中词以及古地图卷轴的跨任务图片复核。 补自定义联立词与单词拦截按任务去重的统计方法。 含 Grafana 关键词占比、回执覆盖率与持续取数边界。 补充命中附近脱敏原文的同回执查证及联立词定位。 补充审核通过后成片上传被 OSS 拒绝的权限归因。
- 2026-12-05：[审核素材 URL 回填及可访问性](domains/sandai-platform/refs/moderation-failure-census-entrypoints.md#2026-12-05-审核素材-url-的回填和可访问性) — 参考图素材关联、管理台短期签名、成片命中秒数、签名停用及飞书原件附件哈希回读。
- 2026-12-05：[文本审核命中词原文定位](domains/sandai-platform/refs/moderation-failure-census-entrypoints.md#2026-12-05-按命中词定位原文上下文) — 送审段摘要、跨标点与时间码及词级上下文。

- 2026-11-19：[Magi-2 与 Seedance 的多素材提示词引用](domains/sandai-platform/refs/magi2-reference-prompt-entrypoints.md) — 按素材类型核对提示词编号、请求数组顺序、Zeus 透传和 Athena 内部标签，附 Seedance 分版本规则。 补充方舟 Python SDK 分包与双图请求模拟验证。 补七张直链图的推理槽位与成片对照、视频和音频混传编号。

- 2026-11-18：[登录验证码测试通道评审](disciplines/testing/test-otp-login-review.md) — 多业务按项目接入、测试身份、取码权限、并发租约与业务会话回收的验收入口。

- 2026-11-18：[Magi-2 参考视频单段与累计时长边界](domains/sandai-platform/refs/magi2-cn-native-production-entrypoints.md#2026-11-18-参考视频单段与累计时长边界) — 两协议按素材哈希、Zeus 派发、Athena 校验与成片复核单段和累计边界，独立记录音频开关偏差。

- 2026-11-17：[Playground 任务成功但结果区无法播放](domains/sandai-platform/pitfalls/playground-success-video-unavailable.md) — 沿任务终态、管理台源站预览、原账号任务详情和播放器错误核对成片交付。

- 2026-11-17：[Magi-2 推理工作器关停与运行中状态](domains/sandai-platform/refs/magi2-cn-native-production-entrypoints.md#2026-11-17-推理工作器关停与运行中状态) — 串联任务、Job、推理请求、工作器关停和最后去噪进度，再回读终态。

- 2026-11-17：[国内方舟文档与生产版本核对](domains/sandai-platform/refs/magi2-cn-native-production-entrypoints.md#2026-11-17-方舟公开文档与生产版本核对) — 以在线静态资源和发布记录定位版本，分别核对创建参数与查询时长语义。

- 2026-11-17：[Reference PE 的结构化输出与本地值校验](domains/sandai-platform/pitfalls/reference-pe-structured-output-pattern.md) — 精确匹配压测台账，核对模型输出 Schema、实体 ID 正则，以及 Beta CN 的 `scene_ref`、素材占位符和 Athena 预处理终态（更新至 2026-11-19）。

- 2026-12-01：[Seedance 视频任务取消查证入口](domains/sandai-platform/refs/seedance-task-cancellation.md) — 按状态核对火山方舟取消、删除及 Sand.ai 兼容方法。

- 2026-11-17：[火山方舟 Seedance 2.5 提示词改写查证入口](domains/sandai-platform/refs/seedance-25-pe-entrypoints.md) — 视频生成 API 参数与 `sd25-pe` 调优技能的官方查证入口。

- 2026-11-17：[Magi-2 单次请求控制 PE](domains/sandai-platform/refs/magi2-request-pe-control.md) — 严格请求解析、任务快照覆盖、参考增强类型、素材校验及实际推理派发的查证入口。 补 PE 关闭却保留参考增强类型导致的请求体 422。 补 staging 三点边界实测、Athena 类型日志和管理台写入的查证入口。 补 Qwen3-8B token 路由迁移与 Worker 类型日志关联。

- 2026-11-16：[Playground 模型 Schema 不兼容](domains/sandai-platform/pitfalls/playground-catalog-schema-mismatch.md) — 目录 200 后的前端错误、线上构建与单模型复现、正则和枚举约束的回查入口。

- 2026-11-17：[Magi-2 推理完成后审核 worker 字段兼容错误](domains/sandai-platform/refs/magi2-cn-native-production-entrypoints.md#2026-11-17-推理完成后审核-worker-的字段兼容错误) — 按 Job ID 对齐推理完成、审核枚举校验和失败状态写回，核对 API 和后处理的独立发布 tag 及存量任务状态。

- 2026-11-17：[Magi-2 推理执行失败的 worker 查证](domains/sandai-platform/refs/magi2-cn-native-production-entrypoints.md#2026-11-17-推理执行阶段失败的-worker-取证) — 按任务与 Job ID 区分 worker 取数据超时和完成回报冲突。

- 2026-11-17：[文生视频变体调整后的双接口复验](domains/sandai-platform/refs/magi2-cn-native-production-entrypoints.md#2026-11-17-文生视频变体调整后的双接口复验) — 方舟与 v2 新任务、纯文本 I2FV 在生产版本中通过空输入约束，按 Zeus 裁剪参数修正后的实际 422、源码与复现分支。

- 2026-11-17：[Magi-2 失败比例与音频产物回查](domains/sandai-platform/refs/magi2-cn-native-production-entrypoints.md#2026-11-17-失败比例与音频产物回查) — 按完整创建窗口统计失败分母，沿原任务回执及成片探测核对音频开关。

- 2026-11-16：[国内生产 Magi-2 原生全链路验收入口](domains/sandai-platform/refs/magi2-cn-native-production-entrypoints.md) — 精确模型、素材回读、同步与异步参数边界，以及原任务到成片的查证。 含[纯文本任务提交校验](domains/sandai-platform/refs/magi2-cn-native-production-entrypoints.md#2026-11-16-纯文本任务提交校验)和模型变体配置回查。 补两档分辨率全画幅、显式水印对照和成片验收流程。

- 2026-11-16：[API 平台生产 ERROR 日志告警](domains/sandai-platform/refs/production-error-alerts-entrypoints.md) — 双区日志级别采集差异、应用错误文件去重、告警评估与飞书送达的回查入口。含运维群追加与双渠道回读。 补充美国 Dispatcher 槽位回查与触发、恢复对账。 补充 SQL 审计节点与返回行数的对账。 补充 Incident ID 复用时的新一轮告警核验。 补素材查询 429 计入 ERROR 时的查证方法。 补原始应用日志、ALB 与重试去重的查证。 补 OSS 删除被拒、Athena HTTP 200 与测试请求对账。 补异步生成失败的 INFO 终态回查。 补上传暂存对象删除失败的回查。 补日志晚到与实际事件时间核对。 补按域名拆分 HTTP 503、全文命中复核、素材阶段与下载重试取证。 补邮箱登录验证码 F002 和同 Pod 原始日志回查。 补香港国内预发下载超时、应用时间和请求去重入口。 补 Prometheus 抓取窗口和共享 ALB 503 归属核验。 补 Ark 外链图协议异常和 Grafana 精确 Trace 查证。 补首次终态失败分组、审核业务码和原片回报冲突查证。 补美国 Platform 会话查询缺表、同规则再触发与 Trace 对照。 补分享预览 404 触发错误日志告警的查证。 含美西 OpenAPI 限流依赖 503 与去重计数。 补 Redis 规格变更、实例运行日志和秒级连接监控的核验。

- 2026-11-16：[火山方舟 Seedance 音频开关与定价查证](domains/sandai-platform/refs/seedance-ark-audio-pricing-entrypoints.md) — 回查 2.0 与 2.5 的音频开关、输入视频和实际账单，1.5 Pro 历史有声/无声计价，以及 1.0 音频能力、计价和中国站 API 下线批次。

- 2026-11-16：[生产测试组织退役](domains/sandai-platform/pitfalls/test-organization-retirement.md) — 权限回收与业务数据清理分开验收，配额先恢复、完整 owner 预览、逐动作身份与来源核验、未知先读回及保留对象零写；补物理删除造成的后台查询与退款前置失败，以及生产外键须现场核验的边界。

- 2026-11-16：[开放平台模型定价查证入口](domains/sandai-platform/refs/model-pricing-entrypoints.md) — Zeus 费率、推理步数、双区折算、历史扣费与独立改价的核验路径。 [在线与 Batch 扣费及退款对账](domains/sandai-platform/refs/model-pricing-entrypoints.md#在线与-batch-的扣费和退款对账)。

- 2026-11-16：[美国视频单段及音视频累计时长](domains/sandai-platform/refs/media-functional-acceptance-entrypoints.md#2026-11-16-美国视频单段及音视频累计时长) — 补单段与三段边界实测、修复后的中美音视频累计触线与超限回归、Athena 历史 PR，以及工作器耗时和调用端超时的取证方法。

- 2026-11-16：[美国 V1 WAV 时长上限](domains/sandai-platform/refs/media-functional-acceptance-entrypoints.md#2026-11-16-美国-v1-wav-时长上限) — 音频上限上下和触线实测，以及实际错误码与契约差异。

- 2026-11-16：[裸 URL 与模型输入角色](domains/sandai-platform/refs/v2-input-validation-entrypoints.md#2026-11-16-裸-url-与模型输入角色的实测区分) — 对照实际响应字段，区分地址格式与模型角色准入。

- 2026-11-16：[压测观察值与推荐容量分界](domains/sandai-platform/pitfalls/load-capacity-observation-vs-recommendation.md) — 生产实际记录补录、续段与连续窗口、成功HTTP与交付、历史快照和当前路由、推荐起点与已验容量分栏，以及飞书原文与证据附件入口；报告正文保持关键实测、推荐值和下一步，细节移至附件。

- 2026-11-16：[中美生产 V1 Assets 独立上传准备](domains/sandai-platform/refs/media-functional-acceptance-entrypoints.md#2026-11-16-中美生产-v1-assets-独立上传准备) — 按指定飞书上传附件验收，留存公开页差异、单文件与完整 multipart 双边界、流式验证、实际上传回执、同素材复测、原组织回查和基础格式补跑。补上海素材注册 HTTP/1.1 EOF 与视频海报错误映射，附两区上传速率阶梯、大小分档、发压端漏发、滚动发布期间的上传 502 取证、大视频公网带宽核算、90 MB 短时及三分钟压测、TCP 发送缓冲定位。

- 2026-11-15：[素材注册 HTTP/2 断连与 503](domains/sandai-platform/pitfalls/asset-registration-http2-failures.md) — ARMS 深层异常、注册POST与OSS PUT分界、单次正文与连接重试、REFUSED_STREAM安全边界及ALB归因限制。

- 2026-11-16：[inline 压测准入与动态健康发现](domains/sandai-platform/pitfalls/inline-load-admission-and-discovery.md) — 源码/白名单/认证/真实生成分层，独立 QPS 与正文带宽口径、Ready Pod 发现、客户保护和原凭据就地接线；附大档 Request 正文复制、OOM 只读取证及预写意图对账边界；补完整20MB正文、分块发送及实际镜像内存验证；滚动更新/HPA 健康窗口、精确基线持久化、零发压启动恢复和内存/并发/实发 QPS 的区分。补路由与指标 URI 同步核验、ALB 503 与 UNKNOWN 证明边界、单条旧未知的精确前置豁免、历史年龄豁免及临时 RPM 恢复入口；附 fake 受理的容量边界、客户端在途名额和固定任务范围的只读对账；补单档总预算、预准备上限及固定 GET 采样口径。

- 2026-11-14：[停压后的连接池 CPU 空转](domains/sandai-platform/pitfalls/okhttp-pool-spin-after-load-stop.md) — 在途素材下载、OkHttp 清理调度的回环对照，以及双协议一键入口的实际部署和只读门控边界。 补失败 Pod/失效锁恢复和错误率各分支边界测试。
- 2026-11-16：[压测网络错误归因边界](domains/sandai-platform/pitfalls/load-test-network-error-attribution.md) — 固定台账、连接计时/cause及CPU/HPA/ALB关联；补正文带宽与节点能力、HTTP并发和建连超时、短突发采样、计时器批次及filter耗时边界，保留逐请求UNKNOWN。
- 2026-11-14：[多媒体压测素材与离线请求准备](domains/sandai-platform/refs/performance-testing-entrypoints.md#2026-11-14-多媒体压测素材与离线请求准备) — 不同大小图音视频、10图3视频3音频组合、分类累计时长、区域与组织绑定、输入字节与创建带宽分开，以及不自动切生产的准备入口。
- 2026-11-14：[临时遥测源与Pod重建](domains/sandai-platform/pitfalls/load-generator-readiness.md#2026-11-14-临时遥测源与pod重建) — 实际角色/副本/Jar核验、IP复用、真实HTTP窗口、源有效期与部分apply失败后的窄续办；采集健康不证明旧运行排空。
- 2026-11-14：[双协议压测看板口径](domains/sandai-platform/refs/performance-testing-entrypoints.md#2026-11-14-双协议压测看板口径) — v2/方舟v3真实URI、各自成功码、合计和分协议QPS、查询比例及长窗跨档平滑的验证入口。
- 2026-11-14：[开放平台多媒体功能验收](domains/sandai-platform/refs/media-functional-acceptance-entrypoints.md) — 音频、图片、视频格式与阈值素材包，含 multipart 精确字节、参考素材组合与端到端取证入口。 补生产边界回执、Athena 终态、共享模型队列、逐任务账务、10 图 3 视频 3 音频功能冒烟、清理及规范修订复核入口，附双区退款回查及 Athena 取消保留 NONE 的取证入口。 补[参考视频容器与后缀](domains/sandai-platform/refs/media-functional-acceptance-entrypoints.md#2026-11-18-参考视频扩展名与实际容器)的排查入口，含 MP4 文件头与 QuickTime 用户元数据冲突的逐字节复现及 #834 生产 Pod 复测。 补 JPEG 后缀与 MPO 实际格式校验。 补充 Ark 与 Athena 的内嵌音轨支持及生产版本查证。 补充 Seedance 参考视频音轨规格和格式归一化查证。

- 2026-11-14：[视频参数文档与压测覆盖对齐](domains/sandai-platform/refs/performance-testing-entrypoints.md#2026-11-14-视频参数文档与压测覆盖对齐) — 参数约定与部署分层；按用户确认收窄为现有档位的双协议生成/查询 QPS，参数与多模态专项不作为本次前置；有效受理、查询和积压分别计量。
- 2026-11-14：[发压器部署与真实就绪边界](domains/sandai-platform/pitfalls/load-generator-readiness.md) — 现有节点复用、镜像/NAS差异、持久化同步与时钟漏发、真实控制回执和回环/生产验收分层。 补逐窗口验收、持久化尾延迟、文件缓存/内存工作集及存储容量/创建权限的分层核验；新增存储前先审查调度与日志耦合。 补人工逐档、档间仅查询、动态时长、查询预算恢复和最终台账摘要的核验入口。 补镜像、代码包与执行配置三层核验，以及换模型后准入和契约证据不可继承的边界。

- 2026-11-14：[发压脚本反例审查](domains/sandai-platform/refs/performance-testing-entrypoints.md#2026-11-14-发压脚本反例审查入口) — 上传未知、任务失败率、阶段末漏发与迟到响应、组织Key绑定、查询续查及扣款凭证唯一性查证；审查与修复/上线分别验收。
- 2026-11-14：[双区生产建号、白名单与赠额](domains/sandai-platform/refs/performance-testing-entrypoints.md#2026-11-14-双区生产建号原生白名单与赠额) — 实际索引、PolarDB 主节点读、同身份意图转绑、原生清理幂等、CSRF 与赠额有效期/保留历史的查证入口。

- 2026-11-13：[受控数据初始化与配套清理](domains/sandai-platform/refs/performance-testing-entrypoints.md#2026-11-13-受控数据初始化与配套清理) — API-only 三表关系、凭据先备份、空主体和带载清理、公共/角色配置、UTC 回执与原生绑定预览、低档图文相位的核对入口。

- 2026-11-13：[多组织准备与成本控制决定](domains/sandai-platform/refs/performance-testing-entrypoints.md#2026-11-13-多组织准备与成本控制决定) — 测试身份与准备槽位、一用户一组织、退役批量 GET 的写入风险，以及推理侧成本控制与平台余额/非金额保护的核对入口。

- 2026-11-13：[Magi2 素材契约与冻结配对](domains/sandai-platform/refs/magi2-fixture-contract-entrypoints.md) — CN/US 网页、schema 与源码交叉核对；上传和 URL 约束、提示词分层及 image/prompt/hash/source 冻结的查证入口。

- 2026-11-13：[压测输入实物与配对能力核查](domains/sandai-platform/refs/performance-testing-entrypoints.md#2026-11-13-压测输入实物与配对能力核查) — 示例、设计与实际素材池分层；已补离线合成图文包、双区配置与验证入口；附 11 月 14 日开跑准备、预上传/观测工具及停压口径查证。

- 2026-11-12：[执行前只读补齐与证据时效](domains/sandai-platform/refs/performance-testing-entrypoints.md#2026-11-12-执行前只读补齐与证据时效) — 模型计费推导与原 OUT、目标组织和预算、合成素材带宽边界及源端遥测新鲜度的预检入口。

- 2026-11-12：[Magi2 压测脚本与中断续查](domains/sandai-platform/refs/performance-testing-entrypoints.md#2026-11-12-magi2-压测脚本与中断续查) — 双区离线计划、持久化请求意图、未知受理防重、存量查询及真实遥测和账务证据入口；本轮未发压。

- 2026-11-12：[香港 Dev 入口复压与派发积压](domains/sandai-platform/refs/performance-testing-entrypoints.md#2026-11-12-香港-dev-入口复压与派发积压) — 同口径复压回查，联合观察入口受理、每组织派发槽位和公开终态。

- 2026-11-12：[突发后的恢复负载](domains/sandai-platform/refs/performance-testing-entrypoints.md#2026-11-12-突发后的恢复负载) — 生成阶梯与五分钟峰值后的低流量观察、存量查询延续，以及按终态、队列和账本判断恢复的入口。
- 2026-11-12：[活跃窗口与生成峰值容量](domains/sandai-platform/refs/performance-testing-entrypoints.md#2026-11-12-活跃窗口与生成峰值容量) — 单组织低频验证与平台容量分开，五小时业务窗口、100 生成 QPS、在途轮询、字节和结算压力的方案回查入口。
- 2026-11-12：[双区实际配额和推理失败退费](domains/sandai-platform/refs/performance-testing-entrypoints.md#2026-11-12-双区实际配额和推理失败退费) — 生产管理台只读回查、组织覆盖、任务记录与扣费边界及逐任务退费验收。

- 2026-11-12：[Magi2 全模态 API 测试查证入口](domains/sandai-platform/refs/magi2-multimodal-api-test-entrypoints.md) — 双协议、素材边界、分层失败、真实成片和当前公开契约的核对方法。 附美国生产双协议的下游规格拒绝、派发与退款查证。 补国内方舟 403 与实名认证的回查。

- 2026-11-12：[三场景监控评审](domains/sandai-platform/refs/performance-testing-entrypoints.md#2026-11-12-三场景监控评审) — 上传后端签名与 PUT、URL/assetId、查询与文件下载分界，以及真实带宽资源、单位和输入准备采集的查证入口。

- 2026-11-12：[双生产 CMS 压测看板](domains/sandai-platform/refs/performance-testing-entrypoints.md#2026-11-12-双生产-cms-压测看板) — 区域单选、资产上传与运行资源增强、固定双区共享 ALB 下钻；空样本、Pod 网络和云产品切换边界，保存回读及真实查询沿证据回查。

- 2026-11-18：[EVOLVE 对话优先与 Benchmark 信息架构](domains/maxwell/projects/evolve-agent-first-benchmark.md) — Duet 式持续对话、按需产物、Agent 展示与版本规则、Session/任务边界及本地实现验证指针。当前视觉以 Maxwell 既有 token 为准，用同色系明暗与表面层次增加质感；用户已否定过花的紫杏环境色。保留完整方案、独立 Demo 与历次本地验证记录。 补聊天后布局研究及授权本地落地：工作/资料索引、轻量消息与单工具栏查看器；保留真实交互验证和 Duet/Codex 证据边界。 补 Benchmark 原位编辑、版本草稿与连续切换验证。 补方案正文编辑、对话续接与本地改名，附待确认的服务端保存契约。

- 2026-11-12：[API 平台国内与美国生产压测准备和收尾](domains/sandai-platform/refs/performance-testing-entrypoints.md#2026-11-12-国内与美国生产压测准备和收尾) — 两地执行稿、开跑表、负载算例、停压值守、任务账务与素材清理回执。

- 2026-11-11：[开放平台充值入账与对账查证入口](domains/sandai-platform/refs/recharge-settlement-entrypoints.md) — 支付渠道和 Zeus 提交边界、入账幂等、支付宝调度与 Stripe 漏单核对入口。附秒级调度主实例和成功轮次的生产只读查证。 补对公汇款漏通知、认款、退款和银行日账单健康查证。 含组织与已验证邮箱域名的充值准入验收。 附 DeepSeek 企业认证、对公充值与小额打款核验供应商查证。 补充 Stripe 回跳 303 与回调入账定位。

- 2026-11-10：[飞书研发 Agent 与跨渠道工作项](domains/maxwell/refs/feishu-engineering-agent.md) — 飞书上下文权限、Maxwell 渠道复用、公开原型执行归属、本地 Codex 执行器和工作项续跑入口。附源码对照的订阅、补读、授权和回复恢复。 补本机试点、CLI 版本与真实 Codex 续跑查证入口。 补跨 Codex 会话只读接续与通知边界。 补本机执行权限模式和实测入口。 补个人被提及的收件路径、云端执行和订阅 API 额度适用范围。 含 Maxwell 托管群提及过滤、主子预设与日志工具作用范围。 补本机单群只读预览的发起权限、数据源与验收入口。 附后台进程与飞书连接就绪回执。 补本机执行参数、实际模型与额度归属的查证入口。 附按消息排查群里无回复、中文查单与预览补回的查证入口。 附多群共用事件订阅、无号追问归属和慢单按 Worker 尝试对账。 补富文本消息原图获取、话题绑定和模型识读的两步验收。 补商务群线上查单权限、原编号与提供时间的验证。 含内部群授权生产查单及双区验证。 含真实群首问送达与同话题无号追问的验证。 含任务号后接审核问句、审核阶段和失败素材查证。 含内部群模型自行选择只读生产工具的接入和验收。 含开放平台源码只读工具和视频签名有效期查证。 含话题追问恢复原图、公开文档和逐条工具回执。 附内部群工作项、跨进程 Codex 续跑与原生话题补读。 补按所需证据复核、工具注册表和原始回执工具。 补长队列查单、空表识别与 Zeus 取证。 补接单表情、来源缓存和按任务用量明细查证。 补生产审核配置与单笔实扣工具。
- 2026-12-26：[飞书收件与 Orca 恢复边界](domains/maxwell/refs/feishu-engineering-agent.md#2026-12-26-飞书收件与-orca-恢复边界) — 按消息核对入队与交付，恢复前检查多群补读范围和授权。
- 2026-12-05：[飞书顶层提及漏接与多维表格](domains/maxwell/refs/feishu-engineering-agent.md#2026-12-05-顶层提及漏接与多维表格) — 群历史补读游标、接单回执和 Base 只读权限排查。
- 2026-12-04：[飞书话题 CSV 触发生产查单](domains/maxwell/refs/feishu-engineering-agent.md#2026-12-04-原话题-csv-和生产任务诊断) — 附件读取、话题续作、逐 Job 发布日志和实际扣退证据。

- 2026-11-10：[直接整改的待交接状态与自动回交](domains/sandai-data-smith/pitfalls/sandeval-direct-return-handoff-status.md) — 查证页面超时状态、单批回交回执及 Sand 复验任务的生产入口。

- 2026-11-10：[VidMuse 满意度卡片、快评与满意率](domains/vidmuse/refs/satisfaction-card-feedback-lineage.md) — 首次成片发卡、直接发消息后的卡片状态、未评分快评、评分文案来源和双端只读核验入口。

- 2026-11-09：[Maxwell 通用 A2A Adapter 与 Preset 生命周期](domains/maxwell/refs/evolve-maxwell-adapter-preset-lifecycle.md) — 普通执行、候选隔离、持久配置与入口切换的源码及授权边界。 附 Nextplay 两层 Thread、真实资源物化与保全后清理查证入口。 补通用 Runner 抽取与 Skill 绑定候选的最小方案。 补 Maxwell 源码归属与 Nextplay 三条消费路径。 附 EVOLVE Preset Runner 命名和目录建议。 用户修正为 Maxwell Agent 原生评测与调优。 补原生输入、冻结目录、运行隔离与恢复审查。 补临时 Preset 试跑租约和兼容验收方案。 补现有 CRUD 与 EVOLVE 持久租约的替代方案。 记录默认覆盖全部业务的 EVOLVE 系统身份方向。 补 2026-11-10 鉴权改动范围及原生判卷 Key 依赖。 补执行与判卷统一当前授权、凭据轮换、Nextplay 双向取证及历史绑定兼容。 补临时试跑存储归属、软删和实际回收的核验边界。 补 Nextplay 对标的首版回收范围。 确认首版保留正常 Thread、删除临时配置。 补首版目标、工作树与鉴权评审清单。 补原生试跑物化、归档回收及普通 Case 兼容验证。 补普通评测进入原生调优及归档重判验证。 补 Skill 发现语义、轮换后回收和实际归档重判。 补取消试跑取证与恢复回收。 补普通 Agent 结构化产物的归档与重判。 补临时资源创建响应丢失后的恢复与回收。 补判卷完成后继续后台回收。 补临时 Preset 复制前后的执行配置核对。 补原生执行与判卷单次调用内的凭据轮换。 补普通评测与隔离试跑的逐轮 A2A 结果、恢复与归档重判。 补真实管理 Handler、重复回收和复制后工具配置保留的回归入口。 补普通 A2A 多轮与历史归档原件的凭据轮换验证。 补 Worker 重启后已接纳任务的连接校验与历史快照兼容。 补逐资源回收回执和跨 Worker 续作验证。 补已受理判卷轮换与 Nextplay 下载器取证验证。 补历史 Preset 快照与隔离试跑的路径选择。 补正式 A2A 结果、Thread 留存和业务 Key 验收。 补主线工作区改版后的首版验收基线。 补原生调优权限、取消与恢复的审查入口。 补原任务配置读取授权修复和隔离试跑恢复入口。 补 EVOLVE 系统身份读取配置及发布顺序。 附首版合入 PR #424 的查证入口。 补 PR #424 Dev 发布、原会话真实重读与草稿校验边界。 补草稿入参错误到 Runtime 恢复动作的映射。 补 PR #427 的草稿错误、基线转交和旧会话重试修复入口。 补 #427 Dev 跨服务版本与新业务实跑验收。 补新业务默认判卷、指标目录入库和 Ask User 交互答案隔离。 补 PR #428 系统身份、隔离配置与 Dev 核验入口。 补新业务判卷温度对照、候选冻结清单、Ask User 实际字段与回收证据。 补同原件温度重判契约与调优 Agent 的逐题证据回读。 补共享调优 Agent 实际 SP/Skill、目标取证和资料引用置灰查证入口。 补对象分析入口和配置正文取证边界。

- 2026-11-09：[EVOLVE 使用手册与环境查证入口](domains/maxwell/refs/evolve-user-manual-entrypoints.md) — 首次建评测、单会话诊断、候选验证与 A2A 分流；按 Studio 实际构建和逐服务发布回执核对可用性。 2026-11-10 补充 Case 最小字段、批量导入权限及从试评到首个指标结果。 追加完整表单、三类型输出与计算方法入口。 补充七种方法的指标配置和本地证据验证。 补充证据字段来源与旧版配置入口。 补充从冻结试次查找评分字段、Studio 入口和接口复用边界。 补草稿入库、指标评分依据及 Benchmark 首跑卡查证入口。 补 PR #427 的会话工作台与任务资料引用查证入口。 补会话分析执行者、证据读取和自然验收的回查入口。 补任务工作台就绪详情、基线引用与评分提示的查证入口。 补 Agent 会话与评测进度、候选验证子任务归属的核对入口。 补重复报错、局部恢复和会话状态的查证路径。 补首次评测的对象与评分交接，以及报告下钻冻结范围查证。 补首跑草稿保留、冻结覆盖和报告原始判定分页。 补 PR #435 的 Dev Web 发布与实页复验入口。 补 Studio HTML 200 与 Dev API ALB 503 的故障分层查证。 补空业务 Dev 实跑、布尔指标判定与共享调优模型的查证。 补同任务隔离基线启动与独立候选测量的复现入口。 追加 C2 单轮答复真实回归。 追加隔离基线就绪修复和 C2 正式对照复验。 追加评测记录自动连接业务指标及切回整题判定的复验。 追加独立会话历史范围和无任务诊断来源关联。 补 PR #437 合入、指标范围重选及冻结评估计划与题集校验。 补 Dev 发布、共享资源同步与无任务会话缺读源工具的查证。 补调优目标确认时引用评测资产报错的查证与恢复。

- 2026-11-09：[冻结评分版本失联与准备任务重试](domains/maxwell/pitfalls/evolve-frozen-judge-version-and-preparation-retries.md) — 区分 Benchmark 修订和实际评分绑定，含派发前缺版预检、接纳复检及确定缺版退出重试。

- 2026-11-09：[API Dev 生成入口 503 与发压超时分流](domains/sandai-platform/refs/performance-testing-entrypoints.md#2026-11-09-生成入口-503-与发压超时分流) — 按 OpenAPI 部署行号核对准备线程池拒绝、客户端超时及秒精度取数。

- 2026-11-10：[API Dev 输入准备线程池看板口径](domains/sandai-platform/refs/performance-testing-entrypoints.md#2026-11-10-输入准备线程池看板口径) — 线程池拒绝实测、按 Pod 状态采样、运行配置与阿里云面板回读。

- 2026-11-09：[API Dev v2 图文连续升压](domains/sandai-platform/refs/performance-testing-entrypoints.md#2026-11-09-v2-图文连续升压与双口径对账) — 组织错峰、503 任务 ID 与部署日志对账、202 终态和飞书原文显示回查。

- 2026-11-09：[API Dev 三档报告与图文输入集](domains/sandai-platform/refs/performance-testing-entrypoints.md#2026-11-09-三档报告与图文输入集) — 实际 ALB 链路、档位 QPS、外部分布到首帧协议和素材来源的回查入口。

- 2026-11-09：[API Dev 阶梯压测异常响应与账本对账](domains/sandai-platform/refs/performance-testing-entrypoints.md#2026-11-09-阶梯压测异常响应与账本对账) — 客户端回执、后台副作用、停止条件、资源归因及独立对账的实测回查。

- 2026-11-05：[MAGI-2 Base 拒答题导入](domains/sandai-platform/refs/v2-input-validation-entrypoints.md#2026-11-05-base-拒答题导入) — 实时字段语义、文本去重抽样与按记录 ID 回读入口。

- 2026-11-05：[Dev 数美分层抽测](domains/sandai-platform/refs/v2-input-validation-entrypoints.md#2026-11-05-dev-数美分层抽测) — 拒答和非拒答按类别抽样、分批限流、请求 trace 与任务终态核对。

- 2026-11-05：[国内 Staging 生成与企业开票验收](domains/sandai-platform/refs/staging-cn-generation-invoice-verification.md) — 区分公开模型示例与部署配置、成功任务与实扣、同账号回读与历史消费月份。

- 2026-11-05：[Dev 数美路由复测](domains/sandai-platform/refs/v2-input-validation-entrypoints.md#2026-11-05-数美路由复测) — 固定同批样本，按任务 trace 确认实际供应商与终态。

- 2026-11-05：[Dev 逐项审核记录与数美路由](domains/sandai-platform/refs/v2-input-validation-entrypoints.md#2026-11-05-逐项审核记录与数美路由) — 汇总与逐项状态区分、审核请求号和账号到组织的路由配置入口。

- 2026-11-05：[Dev v2 文本审核抽样](domains/sandai-platform/refs/v2-input-validation-entrypoints.md#2026-11-05-dev-文本审核抽样) — 正负对照、字段级拒绝和任务终态核对，题库标签与产品策略分别判断。

- 2026-11-04：[媒体超时与工具配套](domains/maxwell/pitfalls/evolve-native-routing-vs-candidate-runner.md#2026-11-04-未生成的不同原因与工具配套) — 对齐冻结指令、源/生效工具和正式产物，区分未执行、已尝试超时与 Adapter 丢失。

- 2026-11-03：[v2 余额不足与失败记录](domains/sandai-platform/refs/v2-input-validation-entrypoints.md#2026-11-03-余额不足与失败记录) — 创建错误也可能返回任务编号，区分请求拒绝、失败记录和正式账本。

- 2026-10-28：[多租户压测与数据可信度分层](domains/sandai-platform/refs/performance-testing-entrypoints.md#2026-10-28-多租户负载与采集可信度分层) — 独立组织负载、有效受理、查询节流与终态发现时间、采集空窗的结论边界。

- 2026-11-03：[自述与真实编辑差异](domains/maxwell/pitfalls/evolve-self-authored-edit-claims.md) — 已读原件仍混淆父版本、复核搜索自写说明及未命中/重复匹配的恢复边界。 补充持久化原件正文对照、继承/执行边界与判断和保存分层验收。

- 2026-10-28：[API Dev ARMS 与只读 SQL 采集入口](domains/sandai-platform/refs/performance-testing-entrypoints.md#2026-10-28-dev-arms-与只读-sql-采集入口) — 双 Prometheus 来源、HTTP rpc 过滤、dburl 连接格式、快照健康与菜单持久化验收。

- 2026-10-28：[API 延迟、积压与 GPU 观测口径](domains/sandai-platform/refs/performance-testing-entrypoints.md#2026-10-28-延迟积压与-gpu-补齐的查证口径) — 入队时间与重试更新时间、P95/P99 聚合、实际模型集群的采集边界。

- 2026-10-27：[API Dev 采集接通与保存验收](domains/sandai-platform/refs/performance-testing-entrypoints.md#2026-10-27-已授权后的实际接通验收入口) — 既有实例复用、缺字段与 UP 区分、心跳新鲜度、CMS 保存后逐图回读及受限部署入口。

- 2026-11-18：[按组织拆解 Athena 排队与推理时长](domains/sandai-platform/refs/performance-testing-entrypoints.md#2026-11-18-按组织拆解-athena-排队与推理时长) — 任务号与 Job ID 对齐，核对分发至 worker 的等待、worker 实测时长和成功交付，附同池槽位占用、同 Pod 接力和跨环境组织归属查证。

- 2026-10-27：[API 平台阿里云看板入口](domains/sandai-platform/refs/performance-testing-entrypoints.md#2026-10-27-阿里云看板交付入口) — CMS 原生云看板、Grafana 权限、JSON 采集实施清单及云上验收边界。

- 2026-10-27：[EVOLVE 单次目标确认页](domains/maxwell/pitfalls/evolve-diagnostic-draft-scope.md#2026-10-27单次目标与长期授权的确认页须分别核验) — 原授权快照与本次冻结目标分别核对，工具计划卡片不等于审核可用。
- 2026-10-27：[EVOLVE 独立目标的单次人工许可](domains/maxwell/pitfalls/evolve-diagnostic-draft-scope.md#2026-10-27独立目标须绑定单次人工运行回执) — 只读计划、已审目标、事务复核与精确回执，保留自动 Grant 和根预算。
- 2026-10-27：[API 平台压测观测与飞书方案](domains/sandai-platform/refs/performance-testing-entrypoints.md#2026-10-27-飞书方案与观测核查) — ARMS/JSON/Prometheus 证据分层、调度字段语义及失败退款口径的回查入口。含 [预扣事务与异步退款恢复](domains/sandai-platform/refs/performance-testing-entrypoints.md#2026-11-16-生成预扣与失败退款恢复)、[双区退款对账](domains/sandai-platform/refs/performance-testing-entrypoints.md#2026-11-16-双区退款对账) 和 [退款流水与终态写入定位](domains/sandai-platform/refs/performance-testing-entrypoints.md#2026-11-16-退款流水与终态写入定位)。

- 2026-10-27：[API 平台压测方案入口](domains/sandai-platform/refs/performance-testing-entrypoints.md) — 配额、fake/真实模型、轮询放大、费用、故障恢复与压测准备清单的回查指针。

- 2026-10-27：[EVOLVE 来源复制的嵌套 JSON 脱敏](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-27-线上来源复制中的字符串化-json) — 内嵌工具正文共用结构预算、精度及幂等规则；历史材料与技术验收边界。
- 2026-10-27：[EVOLVE 配置准备原件失败恢复](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-27-派发前原件失败不能锁死准备状态) — 不可变意图在 pending CAS 前保留，存储故障可恢复而未知派发仍防重。
- 2026-10-27：[EVOLVE 归档容量与旧封装恢复](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-27-归档索引上限与封装升级后的恢复) — 流式索引内存上限、可选统计字段兼容及原件精确核验；源码与验收边界指针。

- 2026-10-26：[API 开放平台 Postman 工作区](domains/sandai-platform/refs/postman-interface-workspace.md) — 双认证集合、环境模板、接口索引与导入回读；含 Staging 国内/海外路由拆分、实际 Ingress 与 OpenAPI 描述交叉查证及 GET 副作用边界。

- 2026-10-26：[混合质检范围与失效确认](domains/sandai-data-smith/pitfalls/sandeval-transferred-author-handoff-and-mixed-qc-scope.md#2026-10-26-混合范围与失效确认) — 固定分组跨来源证明与派检保持一致，旧确认须本人重交，原链换版与原看板门禁同时核验；滚动版本兼容、运行与发布状态查修复记录。

- 2026-11-19：[阿里云成片审核明细查证](domains/sandai-platform/refs/aliyun-output-moderation-receipts.md) — 从平台任务对齐 Athena 回调与供应商 DataId，再查命中帧时间、标签分值及语音风险。

- 2026-11-21：[管理台任务 Prompt 与参考素材导出](domains/sandai-platform/pitfalls/admin-task-prompt-export.md) — 对照 CSV、视频视图和原始内容接口，核对历史模型、实际输入类型、客户 URL 与资产下载地址、生产 Trace 对账、稳定附件和单元格原图。

- 2026-11-20：[PE 滚动发布的时间与任务统计](domains/sandai-platform/pitfalls/pe-rollout-audit-window.md) — Deployment 审计、运行日志和任务归属的取证入口。

- 2026-10-26：[API 开放平台研发入口](domains/sandai-platform/refs/development-entrypoints.md) — sandai-website / zeus 双仓库、PRD 与首发 TODO、Codex 工作区及需求差异的回查方法；与 VidMuse Zeus 分开。 补充 Platform ERROR 告警和手机号登录业务拒绝查证。

- 2026-11-19：[开放平台个人账号的在线体验生成与回读](domains/sandai-platform/refs/playground-account-generation-entrypoints.md) — 国内生产账号的控制台会话、素材顺序与引用、任务终态及逐笔用量查证。 补充批次切换停发确认与防重复提交。 补充生产看板的入口归属、低流量分位数和错误率取证。 附 Playground 请求省略 seed 与历史记录生效值的核验入口。

- 2026-11-19：[在线体验提示词增强的请求覆盖](domains/sandai-platform/refs/playground-account-generation-entrypoints.md#2026-11-19-提示词增强的请求覆盖与作业回读) — 模型默认开关、原始请求、任务持久值和 Athena 前处理的回查方法。

- 2026-11-19：[Ark 任务的 PE 默认值变更查证](domains/sandai-platform/refs/playground-account-generation-entrypoints.md#2026-11-19-ark-任务的-pe-默认值变更查证) — 按实际镜像、入口解析、任务开关与数据库审计区分调用参数和模型默认值，附组织创建入口与失败请求覆盖的查证方法。

- 2026-11-19：[Athena Job 查询 QPS 溯源](domains/sandai-platform/refs/athena-query-traffic-attribution.md) — 访问日志指纹、按 Job 重复查询、连接对端与 Zeus 状态查询的对照方法。附 Athena 项目凭据与开放平台组织归属核对。
- [Sand.ai API 开放平台](domains/sandai-platform/README.md) — 业务归属与仓库导航。

- 2026-10-26：[EVOLVE 失败原件读取与重评边界](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-26-失败诊断必须有原件读取能力) — 文件目录、分段正文、跨阶段失败事件与自然根因判断分别验收，独立验证不等于采纳。

- 2026-10-26：[EVOLVE 历史目录评分覆盖](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-26-历史目录需要真实评分覆盖) — 授权后批量读取固定自动判定数量、过期摘要不冒充零值；自然选择与完整业务验收分别核对。

- 2026-10-26：[EVOLVE 失败诊断与原尝试绑定](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-26-失败诊断展示必须绑定原尝试) — 外层完成与内层失败、固定安全提示与旧结果不追写；技术和真实验收分开查证。

- 2026-10-26：[转派后原作者确认入口](domains/sandai-data-smith/pitfalls/sandeval-transferred-author-handoff-and-mixed-qc-scope.md#2026-10-26-原作者确认入口方案) — 保留当前持卡、本人确认绑定范围和答案版本；实现、只读候选与浏览器验收、PR及测试冲突沿实施记录分别核对。

- 2026-10-25：[EVOLVE 局部目录计数与模型参数实效](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-25-局部目录计数与模型参数实效) — 已读取 Run 并集与总数分开，模型请求参数、完成用量和自然结果分别核验。

- 2026-10-25：[EVOLVE 重评发现与比较来源](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-25重评子记录的发现和比较必须沿同一来源) — Agent绑定任务的评分子记录发现、权限分页和执行条件来源一致性；真实验收沿原记录查证。

- 2026-10-25：[转派后原作者提交入口与混合质检范围](domains/sandai-data-smith/pitfalls/sandeval-transferred-author-handoff-and-mixed-qc-scope.md) — 当前持卡/最新作者/明确交接/冻结原单分开核验，混合范围不可只靠原任务导航；三个案例和双副本只读证据指针。
- 2026-10-25：[EVOLVE 终态统计恢复与逐题质量解释](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-25-终态单次页恢复与逐题质量解释) — 单次页与工作区相邻恢复、可评分性与质量分开、自然结果和逐题回查指针。

- 2026-10-23：[短期发布凭证与恢复判据](domains/sandai-data-smith/pitfalls/sandeval-work-handoff-unsettled-occupancy.md#同日发布判据短期凭证与服务恢复分开核验) — 对齐签发、TTL与回滚时间线，独立核验服务健康，保留首次异常；过期候选不冒充发布根因。
- 2026-10-23：[批次新增漏送审答案的补检边界](domains/sandai-data-smith/pitfalls/sandeval-unsubmitted-scope-expansion.md) — 历史通过只覆盖冻结成员、正式代改与完全未送审的区别、真实全量补检和断点重试；PR #2820 与受限证据指针。

- 2026-10-23：[旧批次通过与当前来源扩大](domains/sandai-data-smith/pitfalls/sandeval-remediation-frozen-overlap-same-scope-version.md#2026-10-23-旧批次通过与当前来源扩大的区别) — 当前题数、历史通过与真实未完成复验分开核对；差集、正式代改和负责人报告的只读证据入口。
- 2026-10-23：[整改转交的SQL与内存复审](domains/sandai-data-smith/pitfalls/sandeval-work-handoff-unsettled-occupancy.md#同日性能复审先数核心sql再解释延迟) — 批量读取执行历史、仅缓存成员身份、长链补读成本与单次观测/P95边界；性能补充PR #2790。
- 2026-10-23：[评分等待与MySQL原件往返](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-23-评分等待与数据库-json-往返) — 精确租约让出、大JSON队列排序、封存分数精度恢复及真实验收边界。
- 2026-10-23：[整改转交的合法待定范围接续修复](domains/sandai-data-smith/pitfalls/sandeval-work-handoff-unsettled-occupancy.md#同日修复与隔离验证入口) — 复用正式整改版本链校验，保留历史和原事务责任审计；main PR #2788 与隔离验证入口。
- 2026-10-23：[正式待定排除后的整改转交范围冲突](domains/sandai-data-smith/pitfalls/sandeval-work-handoff-unsettled-occupancy.md#2026-10-23-正式待定排除后的整改转交范围冲突) — 同 scope 历史5条与当前4条触发成员一致性保护；双副本原生只读预检、责任唯一与无占用证据分开核验。
- 2026-10-23：[测试分支重建前置 Gate 与 Caption 路径忽略](domains/sandai-data-smith/pitfalls/sandeval-test-branch-recreation.md#2026-10-23-caption-提交与重建前置校验) — 同提交必需检查、隔离分支验证和生产 dispatch 的区别；主线检查失败时保留旧 test。
- 2026-10-23：[手动退回已登记但重检未生成](domains/sand-eval/pitfalls/quality-center-test-data.md#2026-10-23-手动退回已登记但重检未生成) — 旧通过报告、未结责任、真实后继检查与当前接收人资格分别核对；当前资格不能倒推历史初次失败原因。
- 2026-10-23：[EVOLVE 长程恢复、评分准入与性能证据](domains/maxwell/pitfalls/evolve-tuning-flexibility-review.md#2026-10-23-长程执行让出有效评分与原规则准入) — 持久边界让出与应答幂等、有效测量计数、新旧评分配置核验、固定性能门禁及隔离技能发布的回查方法。
- 2026-10-22：[可读资产目录与任务事件投影](domains/maxwell/pitfalls/evolve-tuning-flexibility-review.md#2026-10-22-可读资产目录不等于任务事件历史) — 精确 Work 归属与可读原件池分开，保留历史成员原件，不用创建时间截断或捏造采用事件；页面与真实评分沿验收记录分别核对。
- 2026-10-22：[自动调优阻塞与有效授权](domains/maxwell/pitfalls/evolve-tuning-flexibility-review.md#2026-10-22-自动调优阻塞与有效授权不能混为一谈) — 自动阶段与公共预算记账职责分开，显式合法候选、运行与证据恢复不被一并封死；修复与真实评分沿验收记录核对。
- 2026-10-22：[Skill 增量文件更新与凭据保留](domains/maxwell/pitfalls/evolve-tuning-flexibility-review.md#2026-10-22-skill-源码更新只发送变动文件) — 复用现有 dirty 文件补丁与原字节替换，未变环境文件省略；首次完整安装与源码增量更新分别核验。

- 2026-10-22：[整包接管预览修复与生产验收](domains/sandai-data-smith/projects/sandeval-package-return-takeover-review.md#2026-10-22-用户授权的-main-合并与生产复验) — 人工范围凭证与恢复版本分离、main PR #2760、自动发布及跨真实恢复轮询的确认前验证指针。

- 2026-10-22：[整包退回修复与生产接管开关](domains/sandai-data-smith/projects/sandeval-package-return-takeover-review.md#2026-10-22-用户授权后的生产开关启用验收) — 配置遗漏归因、用户授权后的 CAS 启用、逐执行器回读和真实配置预检；配置启用与具体业务退回分别验收。

- 2026-10-22：[PR #388 复审与旧回归遗漏](domains/maxwell/refs/evolve-benchmark-unified-plan-review.md#2026-10-22-pr-388-完整复审与旧回归遗漏) — 生命周期语义变更后的相邻断言、模块回归与 CI 证据边界指针；仅 review。

- 2026-10-22：[已派答题卡完成率与整包应交范围](domains/sandai-data-smith/pitfalls/sandeval-assigned-progress-vs-package-coverage.md) — 已派卡与整包覆盖口径、未知范围及任务/包控制的补派准入；原生完整性核验与 main PR #2757 实现、Gate 和发布回查入口。

- 2026-10-22：[来源快照与本次运行配置](domains/maxwell/pitfalls/evolve-tuning-flexibility-review.md#2026-10-22-来源快照与本次运行配置不能混作同一门禁) — 历史来源、实际配置与原件应用证明分开；连接声明清理顺序、远端终态保留与真实出分的核验指针。
- 2026-10-22：[新副作用授权与零调用恢复](domains/maxwell/pitfalls/evolve-tuning-flexibility-review.md#新副作用授权与零调用恢复的边界) — 派发/付费与结果回收分离、成功中间态恢复、可信零调用与原预留复用，以及受限候选各入口统一核对。

- 2026-10-22：[Benchmark 目录与 Split 运行入口](domains/maxwell/refs/evolve-benchmark-unified-plan-review.md#2026-10-22-目录恢复与-split-来源版本运行) — 归档隐藏、后台草稿、一键来源版本与精确修订定位；PR 和本地/真实验收边界指针。

- 2026-10-21：[自动候选授权与诊断准备边界](domains/maxwell/pitfalls/evolve-tuning-flexibility-review.md#自动候选授权范围与诊断意图的准备边界) — 精确路径提前筛选、replacement overlay、零调用恢复及配置 JSON 预检；当前执行结果沿验收记录核对。

- 2026-10-21：[旧包终止恢复回执](domains/sandai-data-smith/refs/sandeval-package-termination-validation.md#2026-10-21-明确授权后的旧包终止恢复) — 明确授权、数据库原身份排空、原生逐登记核销、未知结果保留、全字段摘要与独立管理列表回读；实际状态沿本地回执核验。

- 2026-10-20：[存量对账身份与优先级](domains/sandai-data-smith/refs/sandeval-package-termination-validation.md#2026-10-20-存量对账的身份缺口与优先级) — 随机准入token与业务幂等键分开、聚合完整性、无pending仅优先补证及保持open核销门槛。

- 2026-10-21：[Split 成员管理交互修正](domains/maxwell/refs/evolve-benchmark-unified-plan-review.md#2026-10-21-split-成员管理交互修正) — 直接成员查看、选题修订、运行传递及业务文件与诊断上传的边界指针。


- 2026-10-21：[Benchmark 配置准备恢复与 Split 入口](domains/maxwell/refs/evolve-benchmark-unified-plan-review.md#2026-10-21-配置准备恢复与-split-可见入口) — 逐份原件接续、重复正文引用、Split 可发现性与授权超时取证；当前发布/验收状态沿 PR #383 查证。

- 2026-10-21：[数据包历史待核对与处理中展示](domains/sandai-data-smith/refs/sandeval-package-termination-validation.md#2026-10-21-历史待核对与终止处理中展示) — 原操作与终止时间、持久登记/业务任务区分、SQL候选关联与原回执边界、主列表遗漏核对状态及只读证据入口。

- 2026-10-21：[Benchmark 补丁发布与受阻准备接续](domains/maxwell/refs/evolve-benchmark-unified-plan-review.md#2026-10-21-补丁发布与受阻准备的接续) — #382 rollout、远端捕获与平台读入的不同完成边界、split 修订冻结和原请求恢复指针；正式 Run/分数仍未取得。
- 2026-10-21：[Benchmark dev 发布与容量协商验收](domains/maxwell/refs/evolve-benchmark-unified-plan-review.md#2026-10-21-合并dev-发布与-json-文件协商验收) — 两仓库合并、首次迁移发布、在线 Adapter 回读和真实准备暴露的协商阻断；补丁与最终验收状态沿 PR/工作流查证。
- 2026-10-21：[调优原件读取与确认门禁](domains/maxwell/pitfalls/evolve-tuning-flexibility-review.md#原件读取确认门禁与受限模型诊断) — 隔离 Skill 文件缺失、业务权限误报、确认/冻结一致性、准备阶段转换及受限模型诊断的核查指针；补充隔离预设后端、完整基线及旧草稿权威边界，实际候选与发布状态沿验收记录核对。



# leslie_wiki 目录

- 2026-12-08：[Magi 自动规格联调与四入口冒烟](domains/sandai-platform/refs/magi-adaptive-pe-validation.md) — 按逐角色发布锁定版本，回读 PE 配对、固定维度优先级、参考视频拒单和逐单冻结。

- 2026-12-17：[EVOLVE 与 Commerce 同时解析数据库域名失败](domains/maxwell/pitfalls/evolve-commerce-postgres-dns.md) — 核对旧数据库入口、同实例私网连通和上海至北京 CEN 去回程，按实际配置引用验收服务与积压。 补充重叠网段下的私网替代方案。 附上海同 VPC 单库迁移、正式切换与结果落库验收。

- 2026-12-01：[创建批次滞留与 Worker 回报失败](domains/sandai-platform/refs/inference-concurrency-dashboard-entrypoints.md#创建批次滞留与-worker-回报失败)，用同一批 Job 核对实际执行、结果发布和状态回报。 含组织持槽与同一 GPU 节点接续产出的核对，以及原片接回后处理、失败终态释放和退款回读。 含同一快照核对公开失败、成片审核和原片登记。 含集中取消时的分区在途增减对账。 含按事件发生分钟核对局部错误与全局积压起点。 含生产推理集群一分钟零成功 P0、值守清单维护及 2026-12-02 低并发下的临时暂停记录。

- 2026-11-27：[告警调查 SLS 重读与 Runtime 预算](domains/vidmuse/admin/pitfalls/monitoring-sls-pagination-budget.md) — 精确错误取证、工具内归组、覆盖验收、历史日志回执、原文回读和上下文成本。

- 2026-11-21：[飞书项目发布组合与已有版本的关联](domains/sandai-platform/refs/feishu-project-model-release-combination.md) — 原生关联字段、版本类型筛选、流程模板升级和实例回读入口。

- 2026-11-14：[上传失败回执与暂存清理](domains/sandai-platform/pitfalls/upload-preparation-recovery.md) — 失败回执与真实资产、暂存删除权限、多媒体合同/计划承接、已受理追加对账、长探针结果留存及资产清理边界。

- 2026-11-05：[派工父账与整题覆盖](domains/maxwell/refs/evolve-usage-accounting.md#父-run-账单不能代替派工总账2026-11-05) — Native 子 Run 独立记账、父子身份核对、未知覆盖保留及原件不回填。

- 2026-11-04：[路线复审粒度与等待放大](domains/maxwell/pitfalls/evolve-route-review-granularity.md) — 实际父子派工、微小片段复审与整批交付、共享资源版本证据、超时取消，以及并发测试同步边界。

- 2026-10-29：[新 Key 十视频验收](domains/sandai-platform/refs/ten-video-key-acceptance-entrypoints.md) — Dev CN 共用入口、Key 鉴权与创建 403 分层；含旧/新 Key 同参对照、十视频及另一账号二十任务终态/账单验收的回查指针。

- 2026-10-28：[看答案的版本来源](domains/sandai-data-smith/refs/sandeval-view-answer-version.md) — 当前正文、原标注、质检保存与历史版本分层核对入口。

- 2026-10-27：[管理后台 RPM 修改与恢复](domains/sandai-platform/refs/admin-rpm-change-verification-entrypoints.md) — 独立飞书登录、组织归属、继承语义、真实阈值/恢复与费用；含 RPM 与并发同设六时的独立验收边界。
- 2026-10-27：[EVOLVE 显式草稿续改与磁盘恢复](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-27-显式草稿续改与磁盘故障恢复) — 历史快照保留资源、自然验收及无损依赖恢复指针。

- 2026-10-27：[失败分配残留与已验收整改冲突](domains/sandai-data-smith/pitfalls/sandeval-remediation-frozen-overlap-same-scope-version.md#2026-10-27-失败分配留下的送审批次与已验收整改冲突) — 无实际报告的重复普通送审记录仍参与分区；原复验验收、当前正式答案与整包交接分层核对，修复及回归沿 main PR #2892 查证；复审以正式占用代替可被重试覆盖的最近错误码。

- 2026-10-27：[管理员验收前查验题目入口](domains/sandai-data-smith/pitfalls/sandeval-manual-return-passed-status-handoff-gap.md#2026-10-27-管理员先看题再验收) — 待验收、质检内容只读查验与正式验收分开；实际账号权限、管理中心列表及分组独立核对。

- 2026-10-27：[评分队列与消费者恢复](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-27-评分-api-排队回执不证明消费者存活) — API 202、Worker 认领/心跳与实际得分分别查证；超时原记录保留，正式重评不算独立执行。

- 2026-10-27：[EVOLVE 关联测量进度与写入归属](domains/maxwell/pitfalls/evolve-linked-measurement-progress.md) — 独立验证目录、SSE 聚合和取消请求须分别核对；复用授权关联但不转移实际 Work。


- 2026-10-27：[隔离 Runtime 依赖恢复](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-27-本地-runtime-进程存活不代表依赖可消费) — 进程与协议健康分离、超时受理及取消后的迟到执行核查。

- 2026-10-27：[EVOLVE 跨业务目录分页漂移](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-27-跨业务权限目录分页不能把变化范围当完整快照) — offset 遍历中的 total 变化、完整范围与部分结果边界及回归指针。

- 2026-10-26：[v2 生成参数校验与 quota 权限](domains/sandai-platform/refs/v2-input-validation-entrypoints.md) — 漏传/非法值、同步报错与异步失败的专项证据；普通登录与配额管理员权限分开查证。 补充生产成片实际时长、整数秒显示与精确交付的查证指针。 含按组织选取 Athena 内部模型、旧配置回滚校验、dryRun 用量核对方法及 staging 六项路由回执。 补充 Ark 提示词增强默认值的生产查证入口。 补充指定模型临时准入、Athena 关联和实际编码帧数查证。 补充 Zeus 与 Athena 单类及总数量的双层上限。 补充原生 v2 与方舟兼容查询响应的时长取值口径。 补充按请求时长关联 Athena 和双区 Zeus 终态的推理与 E2E 复算方法。 补充同批任务的独立 PE 步骤计时和覆盖校核。 补充输出审核、后处理与可对账的全链路分布口径。 补充 Athena 执行区间和 Worker 模型推理的对账。

- 2026-10-26：[OpenAPI 频率、并发与 TPM](domains/sandai-platform/refs/openapi-quota-entrypoints.md) — 既有组织配额、后台任务占位与管理员配置入口；含创建 RPM、组织并发与 worker 执行并发的分层核对方法。含 [执行 Fail 后的占位验证及双向核对](domains/sandai-platform/refs/openapi-quota-entrypoints.md#2026-11-16-执行-fail-后的占位验证)。 补充任务详情查询 429 的组织桶、豁免与日志边界。 含跨站点豁免历史和缓存传播的核对方法。 补充组织并发审计的前后值及默认值继承核对。

- 2026-11-19：[开放平台组织任务排队与 GPU 启动查证](domains/sandai-platform/refs/openapi-quota-entrypoints.md#2026-11-19-组织任务排队与-gpu-启动的查证) — 组织配额、前序终态补位、Athena 接单和 GPU 启动的只读时间线。

- 2026-10-26：[API 开放平台 Dev Global 联调](domains/sandai-platform/refs/global-api-acceptance-20261026.md) — 正常可用接口、逐用例证据、fake 消费与清理的回查入口；区分参数拒绝、生成终态和真实业务验收。

- 2026-10-26：[数据包题目范围与下一步展示](domains/sandai-data-smith/pitfalls/sandeval-transferred-author-handoff-and-mixed-qc-scope.md#2026-10-26-数据包展示的低风险边界) — 明确未送审范围和待办人；使用现有返回值、保留原任务导航、不额外展开历史查询。

- 2026-10-26：[配对投影与调优解释同步](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-26配对投影必须同步系统提示词与真实视图) — SP、Skill、正式整轮决策与共同有效子集的范围对齐，日期明确与自动选择分别验收，长标识分栏布局的真实核查。

- 2026-10-26：[EVOLVE 配对重算与比较开销](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-26配对数量不能代替配对重算) — 共同有效子集、原始覆盖保留、每题身份复用及真实验证边界。

- 2026-10-25：[工具输入诊断与执行授权区分](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-25-工具联合类型与可修正输入) — 联合schema字段诊断、可修正错误分类与自然计划验收边界。

- 2026-10-25：[MCP 数值副本与历史读取兼容](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-25-mcp-数值等价副本与版本化读取) — 精确数值投影去重、原件与历史字节位置保留、真实请求回放和运行期生效分层核查。

- 2026-10-24：[EVOLVE 测量策略与预算预留边界](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-24-运行验收策略与指标比较预算预留与测量权限分离) — 区分运行验收门槛、指标身份、容量预留和人工单次测量；同根用量与真实采纳的核验入口。

- 2026-10-24：[EVOLVE 截止精度与权限往返](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-24-剩余截止精度与权限读取往返) — 精确授权时间、保守传输计量、权限链串行读放大与无缓存批量读取的验证边界。
- 2026-10-24：[EVOLVE 长任务租约与请求体截止](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-24-远端执行寿命与本地观察解耦) — 远端执行寿命预留、观察中断与已写入却保存失败的真实TCP复现和回查入口。

- 2026-10-24：[EVOLVE 比较兼容与真实结果变化](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-24-比较口径兼容不等于已证明结果变化) — 实际模型消费、工具返回、样本覆盖与目标结论分层核对；自然失败及修复加载边界指针。

- 2026-10-24：[EVOLVE 长运行目录与真实读取范围](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-24-长目录不能用局部片段代表当前任务) — 业务游标与归档分段分开、正式基线关联、自然汇总遗漏的复验指针。

- 2026-10-24：[EVOLVE 采纳恢复与预算预留](domains/maxwell/pitfalls/evolve-historical-baseline-and-async-acceptance.md#2026-10-24-采纳恢复预留与并发证明) — 旧失败后新验证、历史基线未耗预留、根usage epoch并发证明与独立轮次的复核指针。


- 2026-10-23：[联合退回闭环与当前送审范围](domains/sandai-data-smith/pitfalls/sandeval-repeated-correction-ancestor-blocker.md#2026-10-23-多轮标注退回的联合关闭责任遗漏) — 固定 related 责任与 ancestor 授权区分、封存验收恢复、旧推进重放，以及未覆盖范围不得隐藏当前复验；PR #2804 / #2806 与现场证据指针。

- 2026-10-23：[历史评分基线与异步接纳](domains/maxwell/pitfalls/evolve-historical-baseline-and-async-acceptance.md) — 历史测量与新配置分离、Agent/SP/Skill/MCP 声明一致性、异步接纳与真实回执、界面版本及时序核验指针；候选目录与原重评分详情的关联投影需分别核对。


- 2026-10-23：[EVOLVE 重评的跨任务证据归属](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-23-重评沿用原执行证据) — 候选准入与重新评分分离、累计预算与原Trial文件绑定、真实authorizer跨Work回归及逐题出分边界。

- 2026-10-23：[EVOLVE 大输入与终态恢复](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md) — 私有命令传输放大、远端终态先读、新会话计划与实际执行器继承、跨 Work 候选子集复用及 Worker 快照兼容；源码/真实验证及兼容回滚边界指针；含隔离Judge证据来源错位与200失败回执核对。

- 2026-10-22：[EVOLVE 从零准备与评分出站策略](domains/maxwell/pitfalls/evolve-tuning-flexibility-review.md#2026-10-22-从零准备日期接续与评分出站策略) — 无历史配置准备、日期接续身份、执行与评分计数及确定性网络拒绝的复核指针。

- 2026-10-22：[质检剩余 SQL 热点优化](domains/sandai-data-smith/refs/sandeval-db-pressure-20261022.md#2026-10-22-质检剩余热点优化入口) — 窄主键后宽读取、空候选跳过流水、19 组结果对照与 PR #2770 指针。
- 2026-10-22：[调优候选协议与确认边界](domains/maxwell/pitfalls/evolve-tuning-flexibility-review.md#2026-10-22-候选准备由执行协议决定) — Runner/资源 Provider 分流、旧回执恢复、评分纯编译和嵌套观察组件的复现与验收指针。

- 2026-10-22：[Sand Eval 上线后 CPU 复核](domains/sandai-data-smith/refs/sandeval-db-pressure-20261022.md#2026-10-22-上线后-cpu-验证入口) — 等长窗口、质检 CPU 核秒归属、同期容量核验、查询日志补齐和短窗口因果边界。
- 2026-10-22：[EVOLVE 采集边界与评分草稿一致性](domains/maxwell/pitfalls/evolve-tuning-flexibility-review.md#2026-10-22-流式采集异常与已发布任务原件) — 真实 HTTP 异常、精确任务交付原件、后采诊断及新内容配置声明校验的证据与实现入口。

- 2026-10-22：[EVOLVE 显式基线路径与证据终态分类](domains/maxwell/pitfalls/evolve-tuning-flexibility-review.md#2026-10-22-逻辑对象归组不能隐藏显式基线执行路径) — 逻辑目录归组、已接纳子运行回读，以及原件 hash 错误不按临时网络故障重试的源码核对入口。

- 2026-10-22：[整包进度降级与派题状态](domains/sandai-data-smith/pitfalls/sandeval-assigned-progress-vs-package-coverage.md#2026-10-22-进度降级与操作状态独立核验) — 未知分母不应抹掉已知操作状态，真实仓储到页面的历史任务回归入口。

- 2026-10-22：[Caption 标注草稿与机标回退取证](domains/sandai-data-smith/pitfalls/sandeval-saved-version-vs-browser-display.md#2026-10-22-caption-标注草稿与机标回退取证) — 规范化机标基线、保存前本机输入、结构操作before/after与两Pod原生读取分开；原浏览器定向备份及未确认根因指针。
- 2026-10-22：[EVOLVE 取消占位、证据与目标版本复核](domains/maxwell/pitfalls/evolve-tuning-flexibility-review.md#取消占位证据缺失与目标版本的复核边界) — 原子容量、取消公平性、权威缺失证明、实际候选路径与精确目标恢复；真实提分与发布沿验收记录核对。

- 2026-10-22：[调优长任务与工具目录证据](domains/maxwell/pitfalls/evolve-tuning-flexibility-review.md#2026-10-22-长任务等待工具目录与当前状态的证据) — 托管异步等待、模型实际工具目录、历史中断与当前状态，以及性能对照采样的核对入口。


- 2026-10-22：[冻结资源编辑与运行包完整同步](domains/maxwell/pitfalls/evolve-tuning-flexibility-review.md#2026-10-22-冻结资源编辑与运行包完整同步) — 历史画像与授权分离、不可变原件引用、编码下界与完整信封、Skill 缺包复现及真实质量边界指针。

- 2026-10-22：[EVOLVE 条件字段与原件贯通](domains/maxwell/pitfalls/evolve-tuning-flexibility-review.md#2026-10-22-模型条件字段与原件生产消费贯通) — 生成投影可选参数、原始信封到严格评分消费者、源退役证明与候选选择分离及真实阶段展示的核对指针。

- 2026-10-22：[调优大输入与中断原件链路](domains/maxwell/pitfalls/evolve-tuning-flexibility-review.md#2026-10-22-大输入接纳执行期限与中断原件) — 接纳/轮询、原请求期限、失败轨迹消费者及精确选题修订的核对指针；真实质量与发布状态沿验收记录查证。

- 2026-10-22：[灵活调优的续期、阶段刷新与文件字节边界](domains/maxwell/pitfalls/evolve-tuning-flexibility-review.md#2026-10-22-续期准入进度事件与实际配置字节) — 物化前新授权检查、精确回执恢复、内部事件指纹、实际 UTF-8 限额及技术回归与真实产物分层取证。

- 2026-10-21：[一句话合并说明与 dev 验收](domains/maxwell/refs/evolve-benchmark-unified-plan-review.md#2026-10-21-一句话合并说明与-dev-验收入口) — PR #387、expected-head squash、空正文回读，以及 Worker→API→Evolve→Web 和独立 Split 验收指针。
- 2026-10-21：[生成原件预留与准备读取范围](domains/maxwell/pitfalls/evolve-tuning-flexibility-review.md#生成原件预留与准备读取范围) — 输出预算与原件保存空间闭合、纯错误历史的复用判断、Case轻量投影及未知工具目录边界。

- 2026-10-21：[Preset 原生模式与冻结资产恢复](domains/maxwell/pitfalls/evolve-tuning-flexibility-review.md#preset-原生模式与冻结资产恢复) — Adapter 不发明模式、独立配置证据、无本地草稿目标的全生命周期及自然验收边界。

- 2026-10-21：[Benchmark PR 后复审与生命周期补测](domains/maxwell/refs/evolve-benchmark-unified-plan-review.md#2026-10-21-pr-后复审与生命周期补测入口) — 已接纳大回执与后续删除、检查器点击/焦点、隔离 PostgreSQL 和真实取分边界指针。
- 2026-10-21：[Benchmark 统一 PR 与正式组件验证](domains/maxwell/refs/evolve-benchmark-unified-plan-review.md#2026-10-21-统一-pr-与正式组件验证入口) — PR #387、指标来源/运行范围两轴、输入生产 provenance 与评分方法边界、技术截图与真实验收指针。

- 2026-10-21：[共同题集比较与来源展示](domains/maxwell/refs/evolve-benchmark-unified-plan-review.md#2026-10-21-共同题集比较与来源展示入口) — 冻结行为/评分与同样本差值、全局 selection 投影及设计/真实验收边界的接续指针。
- 2026-10-21：[被测系统变化与比较口径分开](domains/maxwell/pitfalls/evolve-tuning-flexibility-review.md#被测系统变化与比较口径分开) — 用户澄清 Tool/Skill/Prompt/模型/Preset 变化属于评测维度；实际执行溯源、历史基线复用与比较口径分别处理，尚非修复完成声明。

- 2026-10-21：[Benchmark 集中闭环与编排大正文](domains/maxwell/refs/evolve-benchmark-unified-plan-review.md#2026-10-21-集中闭环与编排大正文排查) — 同分支统一验收、Temporal 命令/回执大正文、A2A 错误 MIME 与精确 Attempt/Trace 取证入口。

- 2026-10-21：[调优计划往返与真实文件拓扑](domains/maxwell/pitfalls/evolve-tuning-flexibility-review.md#计划往返候选原件与存储拓扑核验) — 可选对象往返、冻结资源批量读取、本轮目标与历史身份、每计划检查及 NAS/本机目录分离的核验入口。

- 2026-10-21：[旧 PR 覆盖核查](disciplines/dev/pr-supersession-evidence.md) — 祖先、补丁和当前源码三层证据，移植提交逐项复核及关闭前身份校验。

- 2026-10-21：[Benchmark 最终复审与配套 PR](domains/maxwell/refs/evolve-benchmark-unified-plan-review.md#2026-10-21-最终复审与配套-pr-入口) — 迁移清单补充授权、Maxwell #381 与 Adapter #24、最终检查和发布验收边界指针。

- 2026-10-21：[Benchmark 候选交接修复](domains/maxwell/refs/evolve-benchmark-unified-plan-review.md#2026-10-21-候选交接与再次运行修复入口) — 冻结正文与实际回读、只读来源元数据、Runner 准备与历史恢复、再次运行及验证边界的核对指针。

- 2026-10-21：[Benchmark 整合后遗漏复审](domains/maxwell/refs/evolve-benchmark-unified-plan-review.md#2026-10-21-整合后候选交接与再次运行复审) — v3 候选资源组包与预准备职责、准备终态再次运行的复现入口；仅审查，当前状态沿实施记录核验。

- 2026-10-21：[Sand Eval 视频加载通用链路](domains/sandai-data-smith/refs/sandeval-video-loading-path.md) — 地址签发、预热限制、媒体传输与首帧解码的分段排查入口；源码机制与线上根因分开。

- 2026-10-21：[Benchmark 比较修复与整合](domains/maxwell/refs/evolve-benchmark-unified-plan-review.md#2026-10-21-比较修复与整合核对入口) — 完整查询的预算审计误报回归、两仓库 main 整合及 CI/迁移/真实验收分层核对指针。

- 2026-10-21：[Benchmark 三条链路与比较残留](domains/maxwell/refs/evolve-benchmark-unified-plan-review.md#2026-10-21-三条链路梳理与比较残留) — split、可视化和模型覆盖的源码入口；完整 Budget 比较误含选择审计的复现与补测指针。

- 2026-10-21：[Benchmark 审查问题修复](domains/maxwell/refs/evolve-benchmark-unified-plan-review.md#2026-10-21-专项审查修复入口) — 三项修复、封存失败恢复和测试证据沿实施记录核验；迁移登记及真实验收边界保留。

- 2026-10-21：[Benchmark 实施分支复审](domains/maxwell/refs/evolve-benchmark-unified-plan-review.md#2026-10-21-实施分支契约与完成时序复审) — 独立资源读写契约、证据封存与终态、轮询阅读连续性的源码及补测指针；仅审查。

- 2026-10-20：[Benchmark 实施与资产独立归属](domains/maxwell/refs/evolve-benchmark-unified-plan-review.md#2026-10-20-实施授权与资产独立归属修正) — 用户授权实施并确认资产不属于 Work；最小约束迁移及本地验证指针，发布与真实验收分别核对。

- 2026-10-21：[对话调优灵活性完整检查](domains/maxwell/pitfalls/evolve-tuning-flexibility-review.md) — 历史基线复用分类、资料与动作授权、实际题集一致性、方法/验收政策与必要安全边界，以及完整审查、授权查询 JIT 与短事务性能证据入口；补充模型工具Schema投影、缺失字段诊断与脱敏引用读取边界，以及锁内EXISTS与自然/辅助诊断区分。

- 2026-10-20：[Split 默认当前修订的已确认方案](domains/maxwell/refs/evolve-benchmark-unified-plan-review.md#2026-10-20-split-默认当前修订的已确认方案) — revision 可选、首次接纳冻结、同键恢复原版本；接口清单和验收条件已同步，仅方案。

- 2026-10-20：[Split 可编辑与历史冻结](domains/maxwell/refs/evolve-benchmark-unified-plan-review.md#2026-10-20-split-可编辑与历史冻结) — LangSmith 官方 split 编辑指针；澄清 split 可修订、已采用题集不追溯变化；仅修正文案。

- 2026-10-20：[Benchmark 补齐最终方案](domains/maxwell/refs/evolve-benchmark-unified-plan-review.md#2026-10-20-最终方案入口) — 统一 split、对象/preset/执行器与 Adapter 职责、接口/数据库清单及实施验收顺序；仅定稿，未实施。

- 2026-10-20：[Benchmark 必要性与落地门槛复审](domains/maxwell/refs/evolve-benchmark-unified-plan-review.md#2026-10-20-必要性与落地门槛复审) — 保留 split；核对普通评测准备、双端模型替换与真实业务展示，版本目录及任意历史恢复后移；未实施。

- 2026-10-20：[布尔比例与调优方向](domains/maxwell/pitfalls/evolve-boolean-rate-goal-direction.md) — 源方向与优化意图分开、创建和采纳共用规则、缺测及未知写恢复，以及正式用例与真实执行的证据边界。

- 2026-10-20：[整包退回的全量质检口径](domains/sandai-data-smith/projects/sandeval-package-return-takeover-review.md#最终口径仅整包退回触发供应商全量质检2026-10-20) — 供应商逐条全检、无旧报告首次任务、旧轮次恢复身份与普通抽检不变；验证与发布状态沿 PR #2671 核对。
- 2026-10-20：[EVOLVE 服务与工具目录发布分层](domains/maxwell/pitfalls/evolve-latest-main-integration-boundaries.md#2026-10-20服务发布与-agent-工具目录同步分别核验) — MCP 目录同步、Skill 目标协议、真实预算与外部维护围栏的核对指针。

- 2026-10-20：[Benchmark 补齐方案精简复审](domains/maxwell/refs/evolve-benchmark-unified-plan-review.md#2026-10-20-三表必要性复审与精简替代) — 撤销 Subject 三表与独立目录，复用接入对象、Work.target_ref、Variant/membership，列明最小接口与结构；未实施。
- 2026-10-20：[真实基线与发布探针容量边界](domains/maxwell/pitfalls/evolve-latest-main-integration-boundaries.md#2026-10-20整包-skill-响应与退出中-pod-的实际边界) — 区分读权限与整包响应超限，限制聚合快照及编码/元数据，发布探针排除退出中的旧 Pod。

- 2026-10-20：[判卷续跑测试的确定性中断](domains/maxwell/pitfalls/evolve-latest-main-integration-boundaries.md#2026-10-20恢复测试用事件控制中断而非赌毫秒级进度) — 用真实调用事件和既有租约时钟边界替代毫秒级进度假设，保留已完成记录与实际超时回归。

- 2026-10-20：[Sand撤销后重退的手动闭环](domains/sandai-data-smith/refs/sandeval-inspection-note-draft.md#2026-10-20-撤销后再次退回的端到端验收) — 固定退回编号、空复检授权与历史执行投影、逐题反馈及3图真实加载的单例验收入口；未发布代码。

- 2026-10-20：[候选提交回包与额度交接](domains/maxwell/pitfalls/evolve-continuous-admission-and-recovery.md#2026-10-20-结果提交回包丢失与原件额度交接复审) — 提交未知不丢已知响应、临时预留与正式逻辑额度只交接一次；隔离故障证据及未完成 Gate 沿审查记录核对。

- 2026-10-20：[Sand质检误退回与原设备备注恢复](domains/sandai-data-smith/refs/sandeval-inspection-note-draft.md#2026-10-20-误退回与原设备草稿核对入口) — 整批说明、逐题正式记录与本机草稿分层；同轮受控撤销条件及独立读回证据入口。

- 2026-10-20：[恢复线程关停与未知保留](domains/sandai-data-smith/refs/sandeval-package-termination-validation.md#2026-10-20-恢复线程关停与未知结果保留) — 主线引入与测试来源区分、detached/恢复排空缺口、持久回执与未知保护的取证指针。

- 2026-10-20：[整包退回接管未结复验方案复审](domains/sandai-data-smith/projects/sandeval-package-return-takeover-review.md) — 权限与责任接续缺口已修复，真实 API 完整流程及并发已回归，main PR #2669 与补充 #2670 沿链接核对；用户进一步明确整包退回不得要求人工报告，相关规则待修复，截图待补。

- 2026-10-20：[付费候选恢复与权限核对](domains/maxwell/pitfalls/evolve-continuous-admission-and-recovery.md#2026-10-20-付费候选原件与权限落库核对) — 调用前有限原件预留、双 Hash 留存、停止后收敛、部分 Put 与实际 Key 权限读回的证据边界。

- 2026-10-20：[来源引用与完整采纳证明](domains/maxwell/pitfalls/evolve-continuous-admission-and-recovery.md#2026-10-20-来源消息目标消费与完整采纳证明) — 冻结目标实际消费、来源水位、持久事件核对、跨路由派发及完整独立验证的取证边界。

- 2026-10-20：[整包退回的停止提示与未结责任](domains/sandai-data-smith/pitfalls/sandeval-completed-review-followup-round.md#整包退回的停止提示与未结责任2026-10-20) — 预检阻塞、父子整改闭环、真实复验与统一刷新提示的取证边界。

- 2026-10-20：[检查记录状态轮询与无空间通知](domains/sandai-data-smith/refs/sandeval-package-termination-validation.md#2026-10-20-检查记录状态轮询与无空间通知) — 精确历史/共享记录授权、无空间收件箱轮询停止、逐层拒绝取证及 main 修复指针。
- 2026-10-20：[Hologres迟到取消与历史未知核对](domains/sandai-data-smith/refs/sandeval-package-termination-validation.md#2026-10-20-查询完成边缘的取消隔离与历史核对) — 精确连接淘汰、正常连接复用、原生完成竞争证据与保持open的逐owner审计边界。

- 2026-10-20：[数据包终止的状态轮询与取消归因](domains/sandai-data-smith/refs/sandeval-package-termination-validation.md#2026-10-20-状态轮询与取消归因) — metadata-only 授权、局部基准边界与请求/数据库连接关联指针；取消来源和发布状态沿 PR 核验。

- 2026-10-20：[转派后旧质检仍留待办](domains/sandai-data-smith/pitfalls/sandeval-reassigned-answer-frozen-review-conflict.md#2026-10-20有效交付已排除旧批次旧检查仍留在待办) — 整批重叠、另一整改链已通过并交 Sand、有效分区排重与旧任务退役的区别，及原生换版阻断、单例撤回、真实待办验收及同类只读盘点清单指针。

- 2026-10-20：[稳态与业务拒绝取证](domains/sandai-data-smith/refs/sandeval-package-termination-validation.md#2026-10-20发布后的稳态混合分位数与业务拒绝) — 修复发布指针、成功状态与calls匹配、尾部分组保留、422与5xx分开判断，以及ARMS命中后的分段缺口。

- 2026-10-20：[完整候选与共享测试恢复](domains/sandai-data-smith/refs/sandeval-package-termination-validation.md#2026-10-20完整候选验收与共享测试恢复) — 原生精确候选入口、安装类验证、保留测试历史边界、恢复最新共享版本及main修复PR指针。

- 2026-10-20：[持续调优准入与恢复](domains/maxwell/pitfalls/evolve-continuous-admission-and-recovery.md) — 原件复用与回收协调、人工决策收尾、精确调优目标与StrictMode验收；当前代码与未完成Gate查执行记录。
- 2026-10-20：[撤销回执与新鲜检查](domains/sandai-data-smith/refs/sandeval-package-termination-validation.md#2026-10-20撤销回执不确定与新鲜检查读取) — 持久登记撤销前关闭本地准入、正常重新登记及GitHub缓存状态的交叉核验。

- 2026-10-20：[轮询隔离与大批次占用](domains/sandai-data-smith/refs/sandeval-package-termination-validation.md#2026-10-20轮询失败隔离与大批次占用) — 单包失败不能饿死正常包排空、大JSON服务端展开上限、完整payload CAS成本及测试模块/调用方一致性。

- 2026-10-20：[取消包装与检查回写阻塞](domains/sandai-data-smith/refs/sandeval-package-termination-validation.md#2026-10-20取消包装时限预算与检查回写阻塞) — 精确用户取消、语句超时预算、完成日志与必需检查矛盾时的发布边界。


- 2026-10-19：[持续调优准入与恢复边界](domains/maxwell/pitfalls/evolve-continuous-admission-and-recovery.md) — 全事务期限、根归属与原子许可、JSONB／原件容量、部分生成恢复和批量进度边界；整合与真实验收状态沿执行记录查询。

- 2026-10-19：[Sand 包装送审的待定声明遗漏](domains/sandai-data-smith/pitfalls/sandeval-sand-wrapper-deferred-declaration.md) — 冻结子批次待定证据、包装读取断点、SPACE_QC 覆盖缺口；测试 PR #2637、main PR #2641、合并后自动发布核验及影响复审入口。
- 2026-10-19：[嵌套写恢复与具名回归](domains/sandai-data-smith/refs/sandeval-package-termination-validation.md#2026-10-19被恢复逻辑捕获的嵌套写与测试选择口径) — 外层捕获不能抹去未知结果、令牌上界及 direct 选择不等于新增断言执行。
- 2026-10-19：[进度 CAS 取消与真实错误夹具](domains/sandai-data-smith/refs/sandeval-package-termination-validation.md#2026-10-19明确取消后的进度-cas-与错误夹具) — 有界版本重试、兄弟包并发、57014/XX000、驱动字段与原生取消/审计范围核验。
- 2026-10-19：[后台推进准备与未知写入](domains/sandai-data-smith/refs/sandeval-package-termination-validation.md#2026-10-19后台准备与未知写入取证) — 写准入边界、异常分类、control 池与 SQL 取消因果核验，修复和测试 PR 指针。

- 2026-10-19：[数据包终止性能与身份取证](domains/sandai-data-smith/refs/sandeval-package-termination-validation.md#2026-10-19数据库资源与入口身份取证) — Hologres 聚合口径、SQL 文本绑定、计划与运行证据边界，以及员工空间与显式平台管理员的区别。

- 2026-10-19：[Sand Eval 换版复验提交权限](domains/sandai-data-smith/pitfalls/sandeval-saved-version-vs-browser-display.md#2026-10-19-换版复验的只读来源与标注编辑权限) — 负责人只读来源与标注编辑权限分离、旧冻结计划历史责任接续、实际提交回读和未整改题当前责任链。

- 2026-10-19：[Benchmark 子集评测与调优](domains/maxwell/projects/evolve-benchmark-run-subset.md) — 精简方案获准实施与完整 Review 入口，CaseSet 常用子集首版保留；未执行环境迁移或发布。

- 2026-10-19：[运行发现与实验趋势分工](domains/maxwell/pitfalls/evolve-catalog-projection-and-external-adoption.md#2026-10-19-运行发现监控与实验趋势分工) — 业务内目录与跨业务进度、执行/评分区分、Benchmark 与候选曲线、官方产品研究指针；当前为建议。

- 2026-10-19：[候选验证与正式决策衔接](domains/maxwell/pitfalls/evolve-candidate-loop-decision-boundaries.md) — 独立验证 Work、Runner 无候选基线、原生指标待定语义、采纳可比性与回归门禁的审查指针。

- 2026-10-19：[EVOLVE 目录、关联与取消清理修复](domains/maxwell/pitfalls/evolve-catalog-projection-and-external-adoption.md#2026-10-19-main-发布与浏览器接续) — 统一 main 发布、499 与租约误报、NAS 跨节点文件锁失效、现有 Chrome 接续及真实验收入口。

- 2026-10-19：[Sand Eval 已检完却显示新一轮零进度](domains/sandai-data-smith/pitfalls/sandeval-completed-review-followup-round.md) — 同版本报告与整改衔接、审计恢复、SQL 一致性、慢读取后的凭证续取，以及有效分区、并行代改报告归属、已完成范围迁移回交、真实派单投影与整包退回闭环。

- 2026-10-19：[原生历史运行与工作台逐题差异](domains/maxwell/pitfalls/evolve-nextplay-archive-navigation-parity.md#2026-10-19-原生历史记录逐题配对取证入口) — 原生 Runs/Batch/Snapshot 配对、媒体阶段 SP 与 Skill 内容、三个模型角色、实际回复分支、初态/评分版本及最新运行状态边界。
- 2026-10-18：[EVOLVE 查询耗时与隐藏基线调优](domains/maxwell/pitfalls/evolve-query-latency-and-tuning-visibility.md) — 重复请求/串行读取、鉴权与 SQL 分层取证、锁采样边界、隐藏集与资源读取授权；PR #365 和真实调优/发布验收指针。

- 2026-10-18：[EVOLVE 与 Nextplay 原 Judge 取证一致性](domains/maxwell/pitfalls/evolve-nextplay-archive-navigation-parity.md) — runtime/persisted 归档导航、原工具正文校验、模拟用户上下文对齐与旧分数证据边界；附两仓库发布、冻结版本升级、媒体 SP、原判适用性、AskUser/goal 停止条件、冻结输入展示及原 Judge bundleHash 复验入口；另含模拟用户模型/采样差异及单侧实验比较边界。

- 2026-10-17：[新工作台十题双轮验收入口](domains/maxwell/refs/evolve-nextplay-ten-case-acceptance-20261015.md#2026-10-17-新工作台双轮验收入口) — #361/#22 发布、结构迁移确认、旧题默认续行语义、评分 Provider 版本升级与两轮冻结口径；含真实 Range 原件核验、恢复后状态基线、内嵌原评分、JSONB 资产身份与运行中比较缓存核验；实际进度及工作台观察查验收记录。

> 全库入口。每个 session 先读本文件,再按任务相关性 Read 具体 page。
> 维护规矩见 [CLAUDE.md](./CLAUDE.md)。

- 2026-10-24：[评分覆盖与应用回执分母](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-24-评分覆盖与实际应用回执分母) — 有分题回执、全计划覆盖与不同有效样本比较分开，重评分仍追溯原执行，验收状态沿记录核对。

## Domains(业务系统)

### vidmuse — [业务全景](domains/vidmuse/README.md)
- 2026-12-17：[VidMuse 多仓上线单与检查回填](domains/vidmuse/refs/feishu-project-release-order.md) — 从 Project 样单核对多需求、多版本、配置、迁移与分区验收。
- 2026-12-10：[默认 MV Runner 启动失败与告警覆盖](domains/vidmuse/pitfalls/mv-shared-skills-startup-and-alert-coverage.md) — 按生产 Plugin ID 复核业务终态、共享 Skills 启动失败及 HTTP 500 告警与定时执行的证据边界。
- [Beta 首页 MAGI-2 示例复跑与候选数量](domains/vidmuse/pitfalls/beta-homepage-magi-2-comparison.md) — 核对预填长提示词与原图、一次提交触发多候选、正式受理回读与逐候选验收。
- [Workflow Catalog、Thread 与 Plugin](domains/vidmuse/refs/workflow-catalog-thread-plugin.md) — 返回体限额、Git revision 发布、缓存/Job 重建验收、路径执行和字符串 null 过滤排查指针
- [aion](domains/vidmuse/systems/aion.md) — agent/runtime/media generation 后端平台
- [vidmuse-zeus](domains/vidmuse/systems/zeus.md) — Vidmuse 产品 REST API + AION relay
- [vidmuse.ai](domains/vidmuse/systems/vidmuse-ai.md) — 面向用户的 Web 前端
- [2026-07-02 Vidmuse 三仓库代码扫描](domains/vidmuse/refs/2026-07-02-repo-scan-aion-vidmuse-zeus-vidmuse-ai.md) — aion/vidmuse-zeus/vidmuse.ai 角色、入口和 V2 relay 链路
- [admin](domains/vidmuse/systems/admin.md) — 管理后台(多 release 工作树)
- [testing](domains/vidmuse/systems/testing.md) — 测试仓库群
- [admin 深入知识](domains/vidmuse/admin/README.md) — admin 子系统索引
- [2026-06 admin 知识地图](domains/vidmuse/admin/projects/2026-06-admin-knowledge-map.md) — 过去一个月 admin 主题索引
- [Test Center V2 MCP direct tool call](domains/vidmuse/admin/projects/test-center-v2-mcp-direct-tool-call.md) — mcp_tool_call case/job/run 闭环
- [Suno media_urls MCP 回归](domains/vidmuse/admin/refs/suno-media-urls-mcp-regression.md) — 分享/歌曲/音频三路 Case 与解码验收指针
- [Thread Analytics 读路径 3 秒体检 2026-09-02](domains/vidmuse/admin/projects/2026-09-02-thread-analytics-read-path-3s.md) — 五个病根(Python 逐行合并 JSON/五套完整性契约/全局 fail-closed 脏判断/ID map 进 JSON/对比 Tab 无聚合)+ 四阶段方向(日投影/统一发布契约)
- [2026-07-06 Test Center V2 全链路审查](domains/vidmuse/admin/projects/2026-07-06-test-center-v2-audit.md) — P0:dedupe migration MySQL 跑不过、credits 门控不对称、cancel_run 全量重算污染
- [VidMCP auth/runtime context](domains/vidmuse/admin/pitfalls/vidmcp-auth-runtime-context.md) — MCP_URL/token 与 X-Auth-* 不要混淆
- [CDN user-generated images](domains/vidmuse/admin/pitfalls/cdn-user-generated-images-video-cdn.md) — aion-user-base/assets/images 走 video CDN
- [报警 Problem 标题与当次报告](domains/vidmuse/admin/pitfalls/monitoring-problem-title-vs-incident-report.md) — 历史聚类标题不能代替当次结论，发送摘要前核对证据等级
- [日报定时失败诊断](domains/vidmuse/admin/pitfalls/monitoring-daily-brief-evidence-loss.md)：2026-09-12 JSON 输出失败、当天重试门禁及历史与复现证据边界。
- [监控大盘窗口与「天」的口径](domains/vidmuse/admin/pitfalls/monitoring-dashboard-window-and-day-semantics.md) — 三套时间基准 + 全量/窗口计数混用导致数字自相矛盾
- [Analytics 维护调度器历史重建压垮 PolarDB](domains/vidmuse/admin/pitfalls/analytics-maintenance-historical-rebuild-pressure.md) — 2026-09-07 三个放大器(30s 排水/审计也重写/replay 并发 16)+ 退役 5 阶段 + 冻结线 + 为何单独建库无用
- [admin 定时报表机制与死配置](domains/vidmuse/admin/pitfalls/admin-scheduled-report-mechanisms.md) — 外部 /cron、全局 owner 与独立日报调度、日级 guard 及失败重试边界（2026-09-17）
- [vidmuse-admin harness](domains/vidmuse/admin/refs/vidmuse-admin-harness.md) — Test Center V2 / VidMCP harness 指针

- [时间线预览时长与导出版本](domains/vidmuse/refs/timeline-preview-duration-and-export-version.md) — 轨道时长、分秒帧显示及历史混流版本核验指针
- [VidMuse 生成扣费与导出证据链](domains/vidmuse/pitfalls/thread-output-billing-and-export-evidence.md) — 模型产物、Zeus 实扣、DSL 成片、渲染任务和浏览器下载分开核验；99% 是时间估算上限

- [Kling 漏传分辨率导致 billing/500](domains/vidmuse/pitfalls/kling-billing-missing-resolution-20260909.md) — 2026-09-09 六次请求原始日志：价格 properties={}、未进入 Zeus 预扣费，I2V 输入缺图片/时长/分辨率

### maxwell — [业务全景](domains/maxwell/README.md)
- [EVOLVE 最新 main 整合边界](domains/maxwell/pitfalls/evolve-latest-main-integration-boundaries.md) — 构造器默认值、候选严格预检、迁移打包、Artifact 类型扩展不收窄、新版界面整合、跨分区数值校验、独立 Go 模块依赖及架构守卫
- [Nextplay 事务清理错误](domains/maxwell/pitfalls/nextplay-transaction-cleanup-errors.md) — 断连后回滚覆盖原错、真实驱动故障测试与同一结果重试边界
- [VidMuse Git 候选准备](domains/maxwell/projects/vidmuse-executor-candidates.md) — 独立候选 CLI、仅 DEV 发布隔离、执行账号与公共依赖版本核验指针
- [VidMuse Executor P1 实现入口](domains/maxwell/projects/vidmuse-executor-p1.md) — P1 实现、轻量适配器去数据库方向、创建重试与部署核验指针
- [EVOLVE v2.2 工作台](domains/maxwell/refs/evolve-workbench-v22.md) — 固定框架、行内判卷、设计与真实接口边界及验证入口
- [EVOLVE 已接收输出与未冻结证据集](domains/maxwell/pitfalls/evolve-received-evidence-before-run-freeze.md) — Attempt 输出与冻结证据的区别；SQL 审计定位 CAS，读写分离下的状态机一致性；修复 PR #276 与租约接管回归
- [EVOLVE 全流程稳定性审计](domains/maxwell/refs/evolve-evaluation-blockers-20260910.md) — 取消收敛、大证据引用、判卷重试、故障回归与 PR/DEV 发布验证指针
- [EVOLVE 重试状态转换](domains/maxwell/pitfalls/evolve-retry-state-transition.md) — 已接受任务后的重试、Worker 恢复与未评分展示口径
- [EVOLVE 抽屉完整展示](domains/maxwell/pitfalls/evolve-drawer-overflow.md) — 长编号/正文滚动/窄屏、刷新阅读连续性与评测作用域隔离的验收指针
- [EVOLVE 判卷解释与优化方法](domains/maxwell/refs/evolve-explainability-and-optimization.md) — PR、DEV 发布、统计口径与 review 回归、Prompt/Skill 同步核验入口
- [VidMuse A2A 执行器契约](domains/maxwell/refs/vidmuse-a2a-executor.md) — 独立仓库方案、现有 API 复用边界、Git 分支隔离与运行版本承载；2026-09-10 评估发现与 EVOLVE VariantManifest/receipt 合同冲突及对齐方式
- [EVOLVE 长程任务确认环节自动应答方案](domains/maxwell/refs/evolve-interactive-responder.md) — 2026-09-10 草案：input-required 现判失败、turns 是剧本、推荐 Responder Method + persona；分期与拍板点
- [Quality 域 eval/自迭代指针](domains/maxwell/refs/quality-eval.md) — eval schema/judge/optimizer/harness 代码位置 + 2026-07 机制要点
- [旧 Quality 退役核验](domains/maxwell/refs/quality-retirement-audit.md) — 主动入口退出与源码/建表残留、混合业务库删除边界
- [EVOLVE 原方案对象→当前实现映射](domains/maxwell/refs/evolve-original-design-vs-current.md) — 2026-09-07 index.html 的 workspace/ 目录 vs artifacts/表/Studio 页面;Base 缺失、Diagnosis/Metrics 有壳无方法、探索期右栏空白
- [EVOLVE 调优 Agent Preset 业务私有坑](domains/maxwell/pitfalls/evolve-agent-preset-business-scoped.md) — 2026-09-04 单 Preset 写死导致跨业务不可用;根因链 + 共享调优 Agent 方案指针
- [EVOLVE 调优 Agent 运行逻辑审计](domains/maxwell/pitfalls/evolve-tuning-agent-loop-audit-20260909.md) — 2026-09-09 main 审计：双冻结路径无通知、确认不校验 payload、产物形状对 Agent 不可见、context 混入被测输入等 8 点
- [EVOLVE 对 Maxwell 目标的调优接应](domains/maxwell/projects/evolve-maxwell-tuning-receiving.md) — 2026-09-09 进行中：分支/拍板点（基准由 EVOLVE 获取、level 由预检决定、不用累计 patch）/第二轮待追加项
- [EVOLVE 能力升级 P1–P4 实施](domains/maxwell/projects/evolve-capability-upgrade-20260910.md) — 2026-09-11 PR #281：5 项拍板、四阶段落地、评审三阻塞与 squash 基线前移的坑
- [EVOLVE errorPolicy=fail 把执行错误变成质量结论](domains/maxwell/pitfalls/evolve-error-policy-fail-breach.md) — 2026-09-15 破口：外部可设的聚合开关绕过协议/质量分层；不删枚举、只在 Run 准入拒绝、历史回放逐字节不变
- [EVOLVE 模型用量记账口径与落点](domains/maxwell/refs/evolve-usage-accounting.md) — 未知≠0/只记录不决策/不折算金额；判卷与非判卷两族指标；context 带外 Recorder 与冻结产物兼容锚点做法；执行原生账单的金额与整轮覆盖分离、多阶段中断与采集失败核验入口（2026-10-27）
- [EVOLVE v3 前端：任务→执行器映射与会话 N+1](domains/maxwell/pitfalls/evolve-v3-work-executor-mapping.md) — 2026-09-19 targetRef≠执行器 id（要读 TargetProfile.executorRef）；会话列表慢在前端逐条补读；sessions executorRef 参数实按 target_ref；v3 视觉须对齐 Studio tokens；2026-10-17 首屏辅助依赖、按需取消与性能证据边界
- [影游 Agent Benchmark 综合评测报告 9.19 对照入口](domains/maxwell/refs/nextplay-benchmark-report-20260919.md) — 2026-09-19 报告结论（D4/D5 集中失败、四模型互补、补分敏感）与下一轮协议清单；EVOLVE 三层对照（协议/评分/执行）

### sisyphus — [质量平台](domains/sisyphus/README.md)
- 2026-12-31：[定时派发后如何确认任务实际执行](domains/sisyphus/pitfalls/scheduled-dispatch-verification.md) — 创建前核对启用窗口、套件绑定和覆盖项，分开验收手工与定时运行。按回执原号追踪执行，核查仓库解析、封存大小、PR #217 拒绝与未知结果及完整 pytest 节点从扫描成员到实际收集的一致性。隔离复验同窗去重、跨窗互斥与收集错误。补充普通计划恢复的队尾饥饿、跨页回卷和扫描量验证。

- 2026-12-31 [上线单怎样对应各环境的实际版本](domains/sisyphus/refs/version-center-evidence.md) — 从项目登记和飞书候选追到作业与实际部署，核对地区继承、环境名、采集入账、镜像变体、同作业多镜像、运行证据缺口、观测过期、跨仓整单冲突、确认回执丢失及新旧页面与 API 的滚动兼容。 补充[服务绑定、跨提交审查与副本观测核对](domains/sisyphus/refs/version-center-evidence.md#2026-12-21-从服务绑定到实际部署审查)。 见[部署记录与目标观测分开验](domains/sisyphus/refs/version-center-evidence.md#2026-12-31-部署记录与目标观测分开验)。

- 2026-12-17：[Sisyphus 审查实际投递、批准并发删除锁序与最小列读授权](domains/sisyphus/pitfalls/review-delivery-and-approval-concurrency-verification.md) — 同事件对照核验实际投递（防范 202 掩盖 `skipped`）、同事务 `FOR SHARE` 定序批准与并发软删，以及受限四池的三列最小读授权。
- 2026-12-17：[Sisyphus 场景归档约束与三路运行时观测核验](domains/sisyphus/pitfalls/scenario-archive-and-runtime-observation-verification.md) — 核对零项归档空数组与物理约束、状态列覆盖旧 JSON，以及 `GRANTS`/`HEADS`/`OBSERVATIONS` 三路重启、撤权旧样本重放与跨批次 `batch_mismatch` 边界。
- 2027-01-02：[Sisyphus 旧表清理、历史迁移账本与 JSON 物理校验](domains/sisyphus/pitfalls/schema-cleanup-ledger-and-json-checks.md) — 核对同名表、存量账本与实际约束，区分 JSON 模型预算、UTF-8 文本和二进制存储的字节上限。 补充迁移账号对历史触发器的可见性、严格预检的对象写入和跨版本切换限制。 附 V5 升级时的镜像推送权限、保留运行账号及迁移回执丢失处理。 见[迁移清单的字节格式与摘要复算](domains/sisyphus/pitfalls/schema-cleanup-ledger-and-json-checks.md#迁移清单摘要如何按字节复算)、[混合迁移账本逐项核对](domains/sisyphus/pitfalls/schema-cleanup-ledger-and-json-checks.md#2026-12-31-混合迁移账本逐项核对)与[全新隔离库逐行对账](domains/sisyphus/pitfalls/schema-cleanup-ledger-and-json-checks.md#全新隔离库如何逐行核账)。
- 2026-12-17：[Sisyphus 列表等待分层核对与日志归档完整性](domains/sisyphus/pitfalls/queued-runs-utc-lifecycle-and-log-integrity.md) — 分开核对 UI 分页筛选、UTC 写入窗口、Pod 启动/退出/Job 终态及回调，单列准备期失败，区分日志流关闭与完整原件可下载，防范缺错误栈归因与日志残片误报完成。 补充原件重试、单槽额度与撤权核验。
- 2026-12-24：[飞书项目上线单与分区验收的联动核对](domains/sisyphus/refs/feishu-project-release-verification.md) — 企业插件按空间接入，按服务绑定、实际地区和候选版本审查发布，区分常驻服务、制品和单次任务。附流程图、架构图及开放平台跨空间接入方法，补充新建页多行核对与项目查单边界。
- 2026-12-25：[浏览器跳过项与控件可操作性](domains/sisyphus/pitfalls/browser-checks-and-visible-controls.md) — 复核远端分片与本机实测，用轨迹和滚动边界核实触屏、鼠标和键盘操作，排查按钮移位、卡片标签缺失、跨栏遮挡、分页树挂载延迟和按压过程中控件替换引起的漏选。补充日志首包、登记控件与侧栏过渡逐帧检查。
- 2026-12-27：[本机与 CI 的前端 gzip 预算差异](domains/sisyphus/pitfalls/frontend-gzip-budget-toolchains.md) — 固定同一产物切换 Node 复现 CI，按实际组件检查 V5 中文包与日期依赖，区分路由与总 JS 预算并复核常规和全量 CI。 含跨版本分块配对、引用名归因与原产物扣减复算。
- 2026-12-17：[手工记录与地区结单的事务边界](domains/sisyphus/pitfalls/verdict-and-close-transaction-evidence.md) — 双账号提交、历史快照、缺正文和跨日时区的对照方法。
- 2026-12-26：[共享测试仓的选集边界与证据时效](domains/sisyphus/pitfalls/shared-suite-scope-and-evidence-freshness.md) — 同仓既有套件对照、场景解绑后的重新预检、分区回执与单用户配置的适用条件，以及项目绑定、分支脚本与同版执行的区别。 补充[仓库与分支范围、扫描修订及用例前置写入核验](domains/sisyphus/pitfalls/shared-suite-scope-and-evidence-freshness.md#2026-12-21-选用例前先核对仓库分支和副作用)。
- 2026-12-16：[Sisyphus 变更验证与架构审计入口](domains/sisyphus/refs/change-validation-architecture-review.md) — 对照测试修订、候选目标与逐项证据，附现状、技术架构和团队评审三份飞书指针。
- 2026-12-15：[单仓部署公钥与采集凭据核验](domains/sisyphus/pitfalls/repository-deploy-key-checkout.md) — 对照密钥生成、引用归属、挂载、主机验证与冻结提交回执，核验跨页选仓和 SQL 提交后的确认重试。
- 2026-12-15：[计划执行的跨实例验收](domains/sisyphus/pitfalls/plan-execution-receipt-verification.md) — 从目标类型和逐项回执核对 Runner 实际终态。
- 2026-12-15：[脑图拖动前的坐标检查](domains/sisyphus/pitfalls/mind-map-drag-layout.md) — 画布重排时同时验证源和目标的坐标，再核对保存结果。
- 2026-12-15：[运行通知的 UTC 到期时间与独立读回](domains/sisyphus/pitfalls/run-notification-utc.md) — MySQL 双会话、通知重试与手动重发。
- 2026-12-15：[Runner Job 的 checkout 与采集重试](domains/sisyphus/pitfalls/runner-job-checkout-and-scan-attempt.md) — 四类入口、Git transport 和尝试级回调。 补充如何区分派发前凭据拦截、回执重试和索引仍在排队。
- 2026-12-15：[Runner 异常摘要的脱敏顺序](domains/sisyphus/pitfalls/runner-ci-phase-redaction.md) — 复现短环境值与终端颜色标记碰撞。
- 2026-12-11：[接口自动化的生产环境与覆盖率](domains/sisyphus/pitfalls/api-integration-production-environment-and-coverage.md) — 核对 Dev 定时与海外生产执行、同测试版本的权限跳过差异，以及生产定时策略和飞书通知回执的验收方法。
- 2026-12-06：[停止后继续对话的用例口径](domains/sisyphus/refs/vidmuse-playground-oss-entrypoints.md#2026-12-06-停止后继续对话的用例口径) — 普通追问、消息轮次与页面显示验收，附卡片 MDX、折叠过程消息误判及定时选版核对。
- 2026-12-04：[仓库内部名称变更导致套件无法派发](domains/sisyphus/pitfalls/repository-name-breaks-suite-dispatch.md) — 核对 GitHub 仓库身份、套件绑定和 Push Webhook 接收端匹配，保留仓库 ID 和索引。
- 2026-12-04：[Sisyphus 定时测试暂停和恢复范围](domains/sisyphus/refs/vidmuse-playground-oss-entrypoints.md#2026-12-04-暂停定时测试和恢复范围) — 按项目回读暂停，保留原启用集合，附 OSS 已恢复及后续回复确认码断言的现场证据。
- 2026-12-02：[pytest 全通过后产物上传被拒绝](domains/sisyphus/refs/vidmuse-playground-oss-entrypoints.md#2026-12-02-pytest-全通过后产物上传被拒绝) — 核对 Runner 原始日志、OSS Key 状态、发布密钥和同 Run 重试。
- 2026-11-21：[Musi SSE 心跳与 Sandbox JWT 续期拒绝](domains/sisyphus/pitfalls/musi-sandbox-jwt-renewal-rejected.md) — Sisyphus 原始流证据、AION 收件 401 与 ACS 凭据 PATCH 422 的核对入口。
- 2026-11-24：[Musi 队列满与跨区修复发布核对](domains/sisyphus/pitfalls/musi-sandbox-jwt-renewal-rejected.md#2026-11-24-按请求实际命中的镜像查跨区发布) — 原始 SSE、海外实际镜像与中国发布的核对入口，以及旧基线回补的消息准入回归。
- 2026-12-27：[Musi 测试排程残留阻断巡检](domains/sisyphus/pitfalls/musi-test-schedule-cleanup.md) — 按排程 ID 串联前轮 teardown 和后轮 15 分钟保护窗口，核对账号归属、删除读回及复跑。另查逾期与在途任务、专用账号互斥和成功路径附件。补充 12 月 10 日同一排程复发、ACK 初始证据及同时触发的 Dev API 结果。
- 2026-11-18：[VidMuse Playground OSS 配置查证入口](domains/sisyphus/refs/vidmuse-playground-oss-entrypoints.md) — 发布 Secret 映射、运行时引用、OSS 只读验证及凭证生效步骤。
- 2026-11-14：[VidMuse UI 全量回归的滑块重试和空提示词断言](domains/sisyphus/pitfalls/vidmuse-ui-full-captcha-and-empty-prompt.md) — 422/00102、备用会话与空输入的网络断言查证入口。
- [Sisyphus 质量平台](domains/sisyphus/README.md) — quality_dashboard 日投影/发版门禁、automation_triggers、Agent Token 与 project 边界；调度模型与 admin 不同
- [定时用例的 Admin 会话凭据过期](domains/sisyphus/pitfalls/scheduled-admin-jwt-expiry.md) — `event-tracking` setup 401 的时间线、Runner 凭据映射、Attempt 2 验证与账号池探测陷阱（2026-09-29）。补充 REST 与号池 MCP 凭据入口、环境变量明文边界以及 Job Secret 投影核对（2026-11-25）。 含 AI UI 创建权限与新注册 MCP 模式核对。 含长期凭据的有效期和轮换查证。 补跨发版验签查证。 补 GitHub Secret 保存与 Runner 生效边界。 补国内与海外签发入口。 含国内 Beta 列表 500 两层排查。

## Disciplines(职业知识)
- 2026-12-31：[React Router 的 Hash 导航与草稿离开保护](disciplines/testing/hash-router-draft-guard.md) — 对照原生跳转与路由导航，核对取消后的地址、页面和输入，以及多表单保存边界。
- 2027-01-02：[Go 离线测试如何证明请求命中了替身](disciplines/testing/go-offline-transport-verification.md) — 用路径对照、开库前两跳断言与拒绝用例核实替换，区分脱敏错误的来源，补充响应压缩边界、逐人请求与保密断言对照。 含 Go 构建事件与预期失败判读。 补充 JSON 字节过滤、历史重发和诊断白名单。 用比较表达式说明路径过滤与分层输出核验。 以前端模拟拒绝为例核对界面与日志里的动态编号。 用隔离 MySQL 告警说明模板核验和 redo 容量边界。 见[独立测试二进制的输出与清退](disciplines/testing/go-offline-transport-verification.md#独立测试二进制的输出与清退)与[套接字负例的权限拒绝判定](disciplines/testing/go-offline-transport-verification.md#套接字负例如何判定权限拒绝)。
- 2026-12-25：[AI 参与交付时的验收方法](disciplines/testing/ai-assisted-delivery-verification.md) — 分开验收 Agent 生成代码、生成反例和模型本身，核对重试口径、分组评测与灰度恢复。
- 2026-12-22：[对象写入幂等与索引恢复测试](disciplines/testing/object-write-idempotency.md) — 分别验证业务结果、写调用与持久索引。
- 2026-12-14：[Orca 项目分组与工作树依赖安装](disciplines/dev/orca-project-groups-and-worktree-setup.md) — 回读分组成员、核对文件夹工作区的跨仓范围及 Node 子目录的初始化脚本。
- 2026-12-22：[按组织和模型验收并发变更](disciplines/testing/model-concurrency-acceptance.md) — 七组对照实验、隔离资源、状态编排和放行证据。
- [CI 范围与间接门禁](disciplines/testing/ci-scope-and-indirect-gates.md) — 路径分类、步骤条件、检查依赖图、失败聚合，以及 PR 事件基线与浅克隆的核验方法（2026-10-15）。补充首条结果的跨仓版本对照与脚本清理复核（2026-12-30）。 增补参数化实例、跳过与筛除的分片对账及截图基线复核（2026-12-30）。 补充 pytest 逐项执行与 JUnit 转换核验（2026-12-30）。
- [testing](disciplines/testing/README.md) — 测试方法论 *(暂空)*
- [dev](disciplines/dev/README.md) — 开发实践 *(暂空)*

## Global(通用)
- [清理临时文件前核对对象身份](global/pitfalls/temp-file-identity.md) — 软链接、硬链接、大小写别名与权限恢复证据，Git 临时试验隔离与逐次留证。含父子进程写入与创建对照、隔离预检的主动尝试与未扫描判读，以及只读依赖下 Vite 创建 `.vite-temp` 失败的排查。附 [pnpm 离线复制后 esbuild 执行位核验](global/pitfalls/temp-file-identity.md#pnpm-离线复制后-esbuild-无法启动)。 另见[运行前二进制摘要不符时如何续验](global/pitfalls/temp-file-identity.md#运行前二进制摘要不符时如何续验)（2027-01-02）。
- [Bash 任务监督：失败后如何停住并返回非零](global/pitfalls/bash-failure-propagation.md) — 条件调用下的失败传播、退出清理与主入口验收。 补充 Python 返回值求值时机、部分完成判定与同入口自检，见[macOS 的 Python 入口与导入检查](global/pitfalls/bash-failure-propagation.md#macos-上如何核对-python-入口)。 补充管道就绪验证与逐轮退出核对。 补充主 Shell 的 wait 归属、切换计数与终止锁。
- 2026-12-21 [查询 MySQL 版本前先确认程序身份](global/pitfalls/mysql-server-wrapper-datadir.md) — 识别丢弃首参的包装脚本，隔离默认数据目录，按子测试核对实际实例和版本归属。附 [EXPLAIN 解析失配、复合索引与锁范围核验](global/pitfalls/mysql-server-wrapper-datadir.md#explain-能解码却找不到表节点)。
- [视频编码元数据与隐形水印的查证](global/pitfalls/video-codec-metadata-watermark-attribution.md) — 核对 MP4 box、H.264 SEI 实际载荷与 C2PA，说明 ffprobe 的检测范围。
- [GestaltX 尝试开启 Apple 智能](global/pitfalls/gestaltx-apple-intelligence-eligibility.md) — IPA 安装、本机缓存读写、签名和服务可用性的查证入口，含 USB 与历史配对识别
- [2026 年 9–10 月 OKR 照野责任范围](global/projects/2026-09-okr-zhaoye-scope.md) — O2 整体 owner、O1-KR4 独担、O1-KR1 / O3-KR3 共担，及跨团队阻塞的排期含义
- [飞书表格字段与合并行同步](global/pitfalls/feishu-sheet-header-and-merge-sync.md) — 表头映射、完整读取、状态优先级及幂等核验指针

---
*开新业务:`cp -r domains/_template domains/<新业务名>` 并在此加一节。*

- [Admin 服务 JWT 权限与有效期](domains/vidmuse/admin/pitfalls/service-jwt-permissions-and-expiry.md) — 部署鉴权、type 字段映射、权限范围与 WAF 假 200 的验证指针

- [Tool 日汇总状态与已有数据展示](domains/vidmuse/admin/pitfalls/tool-daily-updating-hides-existing-data.md) — HTTP 成功后的数据门禁、部分日误挡、独立 Worker 核验及 PR #878 本地回归/CI 边界（2026-09-14）


- Tool 指标发布实现与迁移检查：见 [tool daily 更新门禁](domains/vidmuse/admin/pitfalls/tool-daily-updating-hides-existing-data.md) 的本地实现指针（2026-09-11）。


- Tool 增量维护目标设计：见 tool-daily-updating-hides-existing-data 的 2026-09-11 设计指针；尚未实现。

- [生产 Admin 表退役审计](domains/vidmuse/admin/refs/prod-table-retirement-audit.md)：三张注册表候选、旧日汇总退役边界与生产只读核验入口（2026-09-11）。

- [监控代码源范围阻断认领](domains/vidmuse/admin/pitfalls/monitoring-code-scope-blocks-claim.md) — 安装权限扩展、节点网络、结果引用契约，PR 63/872 与恢复核验指针（2026-09-12）。

- 监控认领门禁修正：见 [代码源范围](domains/vidmuse/admin/pitfalls/monitoring-code-scope-blocks-claim.md) 的子集检查实现指针（2026-09-11）。

- [业务 Preset 接入 EVOLVE 评测](domains/maxwell/refs/evolve-preset-evaluation-entry.md) — Agent 管理页与执行器登记的区别、输入协议选择和最终结果验收指针（2026-09-12）。

- Nextplay 外层执行器角色和 JSON 文本 / A2A DataPart 边界：见 [业务 Preset 接入 EVOLVE](domains/maxwell/refs/evolve-preset-evaluation-entry.md) 的 2026-09-12 纠正记录。

- 外层执行器 Business AppKey 的获取、权限及托管凭据边界：见 [EVOLVE 接入记录](domains/maxwell/refs/evolve-preset-evaluation-entry.md)（2026-09-12）。

- Nextplay 评测业务与影游a2a 凭据归属、different origin 排查：见 [EVOLVE 接入记录](domains/maxwell/refs/evolve-preset-evaluation-entry.md) 的 2026-09-12 业务边界纠正。

- 外层实际 Candidate Runner 的输入与文件证据映射：见 [EVOLVE 接入记录](domains/maxwell/refs/evolve-preset-evaluation-entry.md) 的 2026-09-12 Prompt/Skill 核验指针。

- Nextplay 外层 Card 同源错误已定位 scheme/host 双差异；CDN/ALB 回源核验及五文件证据保存入口见 [EVOLVE 接入记录](domains/maxwell/refs/evolve-preset-evaluation-entry.md)（2026-09-12）。

- 同源失败的客户端缓存与重试边界：见 [EVOLVE 接入记录](domains/maxwell/refs/evolve-preset-evaluation-entry.md) 的部署版本 a158e6c1 核验指针（2026-09-12）。

- [监控 GitHub App 配置与 Secret 读取](domains/vidmuse/refs/monitoring-github-app-config.md) — App/installation 定位、生产凭据指针、指纹校验与 ACK 注解泄露防护（2026-09-12）。 补充生产镜像、ACK 数字 ID 和 GitHub App 元数据的交叉核对。 补充复用安装凭据时两种工具的授权范围。 附 GitHub 安装仓库的实时回读入口。

- 五文件内容可由业务 Adapter 放入 evidence.output 复用已有 CAS/冻结/Judge；见 [EVOLVE 接入记录](domains/maxwell/refs/evolve-preset-evaluation-entry.md) 的 2026-09-12 方案收窄。

- 外层将 probe 当成业务请求并 ask_user：见 [EVOLVE 接入记录](domains/maxwell/refs/evolve-preset-evaluation-entry.md) 的 2026-09-12 17:22 Trace 与预检分支核验。

- EVOLVE 连接检查与真实用例分离：A2A Card-only、HTTP 单次协议 POST、healthy unknown 可试跑与运行回执比较保护，见 [EVOLVE 接入记录](domains/maxwell/refs/evolve-preset-evaluation-entry.md) 的 2026-09-12 实现指针。

- EVOLVE PR #287 的 DEV 发布与原影游a2a 执行器连接复验：见 [EVOLVE 接入记录](domains/maxwell/refs/evolve-preset-evaluation-entry.md) 的 2026-09-12 发布指针；未进行 Nextplay 真实评测。


- Nextplay 首轮工作区、执行目标刷新与创作场景纠正：见 [EVOLVE 接入记录](domains/maxwell/refs/evolve-preset-evaluation-entry.md) 的 2026-09-12 19:20 核验指针；基准未选定，草稿修订与真实 Run 需分别验收。

- 判卷 endpoint 连带错误与托管业务凭据缺口：见 [EVOLVE 接入记录](domains/maxwell/refs/evolve-preset-evaluation-entry.md) 的 2026-09-14 核验，区分模型选择、Maxwell 业务 Key 与外部 A2A Token。

- [EVOLVE 判卷授权解耦修复](domains/maxwell/projects/evolve-judge-authorization-decoupling.md) — 2026-09-14：基于最新 main 的独立判卷准备入口、权限与回归指针；未部署。

- EVOLVE 判卷授权修复 PR #288 与 DEV 发布、Studio 196 入口核验见 [判卷授权解耦](domains/maxwell/projects/evolve-judge-authorization-decoupling.md)（2026-09-14）；未执行真实初评。

- 2026-09-14：首轮 Trial 远端交互阻断与评分状态误标的追溯入口见 [判卷授权后续核验](domains/maxwell/projects/evolve-judge-authorization-decoupling.md)。

- 2026-09-14：Nextplay 初评被 Candidate-only 包装规则阻断，现场证据见 [授权修复后续诊断](domains/maxwell/projects/evolve-judge-authorization-decoupling.md)。

- 2026-09-14：Runner 包源码评估与基准执行复用入口见 [判卷授权后续诊断](domains/maxwell/projects/evolve-judge-authorization-decoupling.md)。

- 2026-09-14：基准 Runner 正式迁至 nextplay-eval 源码修复，Maxwell 保留接入与 UI 修复，见 [双仓库实施记录](domains/maxwell/projects/evolve-judge-authorization-decoupling.md)。

- 2026-09-14：nextplay-eval 正式构建及线上 Skill/Prompt 更新见 [部署核验记录](domains/maxwell/projects/evolve-judge-authorization-decoupling.md)。

- [NextPlay 基准接入最终计划](domains/maxwell/projects/nextplay-benchmark-final-plan-20260914.md) — 复用现有 A2A Preset、共享执行能力、证据回读及 A/B/C 比较边界（2026-09-14）。

- [NextPlay 基准接入实施指针](domains/maxwell/projects/nextplay-benchmark-implementation-20260914.md) — 两仓草稿 PR、受控证据回读、复用 Maxwell 续答通道与实际验收边界。

- 发布核验：Nextplay benchmark 的 main 部署、Runner 和 Prompt 更新见 [实施指针](domains/maxwell/projects/nextplay-benchmark-implementation-20260914.md)。

- [EVOLVE 通用平台审查指针](domains/maxwell/refs/evolve-generic-platform-review.md) — PR #299 的证据/评分回归与 DEV 发布复验入口，含固定提交、版本化迁移和前后端发布顺序（2026-09-15）。

- [Nextplay Benchmark 导入与评分核验](domains/maxwell/refs/nextplay-benchmark-import-audit-20260915.md) — 转换契约、双层尺寸准入、评分证据、页面与跨 Work 复用检查入口（2026-09-15）。

- Nextplay 目标卡 unknown/回执不可用与真实 Trial 不一致：见 [导入与评分核验](domains/maxwell/refs/nextplay-benchmark-import-audit-20260915.md) 的能力卡诊断，区分 Card-only probe、能力声明和实际回执（2026-09-15）。

- [EVOLVE 迁移与 Agent 资源发布边界](domains/maxwell/refs/evolve-pr300-deployment-boundaries.md) — PR #300 同事务锁、程序回滚、独立资源同步与 DEV 只读预检入口（2026-09-15）。

- [EVOLVE 报告与结果语义审查](domains/maxwell/refs/evolve-pr302-review.md) — PR #302 的数组请求、共享 Agent 授权、阶段达标、统计缓存和配置诊断回归入口（2026-09-16）。

- PR #302 修复后的可执行回归入口见 [报告与结果语义审查](domains/maxwell/refs/evolve-pr302-review.md)，涵盖真实请求、运行状态与共享 Agent 授权（2026-09-16）。

- PR #302 合并后 main 的 DEV 发布与 Studio 子构建证据见 [报告与结果语义审查](domains/maxwell/refs/evolve-pr302-review.md)，强调发布 ref、SHA 与在线资源编号一致（2026-09-16）。

- [Nextplay Runner Thread 绑定与外层完成误读](domains/maxwell/pitfalls/nextplay-runner-thread-preset-binding.md)：HTTP 400 的跨仓库契约核验、D1–D5 资产与方法调用审计入口（2026-09-16）。

- 2026-09-16：Nextplay 导入向导与确认草稿/任务前置条件、隐藏题隔离、来源持久化和 Go 尺寸准入复验见 [导入与评分核验](domains/maxwell/refs/nextplay-benchmark-import-audit-20260915.md)。

- EVOLVE 截图能力误判的精确旧 Skill 哈希与业务 scope 证据见 [Runner 与目标判断排查](domains/maxwell/pitfalls/nextplay-runner-thread-preset-binding.md)（2026-09-16）。

- EVOLVE 共享 Agent 资源归属、10 Skills 与 Prompt 同步回读、Runner 修复包保留配置见 [Runner 与资源发布核验](domains/maxwell/pitfalls/nextplay-runner-thread-preset-binding.md)（2026-09-16）。

- Runner 绑定修复的真实 Thread/Run 证据与目标违反文字限定后停止的边界见 [线上回归记录](domains/maxwell/pitfalls/nextplay-runner-thread-preset-binding.md)（2026-09-16）。

- [Nextplay 评测与调优验收入口](domains/maxwell/refs/nextplay-evaluation-gates-20260916.md) — 真实运行、证据分类、D1–D5、方法产物与候选对比的核验指针

- [Judge 参数拒绝与恢复重判](domains/maxwell/pitfalls/evolve-judge-model-parameter-rejection.md) — 参数兼容性预检、错误透传和保存证据重判的验收方法

- [自由画布抽卡数据导出](domains/vidmuse/refs/free-canvas-generation-export.md) — 项目覆盖、初始与实际 prompt、DMS 长字段完整性和三用户飞书模板导出入口（2026-09-16）。

- [自由画布 draw-video 链路](domains/vidmuse/refs/free-canvas-draw-video-chain.md) — Zeus 转发、Manager outbox、Inngest/VidFlow、Model API、NAS 原件与浏览器版本回填的源码和海外生产发布核验入口，含空白创建、直接抽卡与 Agent 消息的 Runner 启动边界（2026-11-09）。

- [自由画布独立环境部署](domains/vidmuse/refs/free-canvas-independent-deployment.md) — 空库初始化、Asset Meta 前置、共享卷与媒体域名、Inngest 环境隔离及业务验收指针（2026-11-09，方案）。

- 自由画布当前展示版本与最终选片的区别、精确输出匹配及保留用户改名，见 [抽卡导出入口](domains/vidmuse/refs/free-canvas-generation-export.md)（2026-09-16）。

- [Analytics Worker 超大聊天 OOM](domains/vidmuse/admin/pitfalls/analytics-worker-oversized-history-oom.md) — 完整响应内存放大、崩溃重试循环、流式体积准入、生产发布与 RSS/cgroup 恢复验收指针（2026-09-16）。

- [Sand Eval SQL 与锁诊断入口](domains/sandai-data-smith/refs/sandeval-sql-lock-diagnosis.md) — 当前 SLS 日志库、热点 SQL 与接口映射、QPS/重扫描/慢写归因、全局 API p95 尖峰分层诊断、transaction_trace 前缀解析及服务端证据边界（2026-09-29）。

- [Sand Eval 本机启动入口](domains/sandai-data-smith/refs/sandeval-local-startup.md) — macOS 本机配置来源、Python/pnpm 依赖解析与页面验收指针（2026-09-17）。
- [Sand Eval 供应商任务与批次分类入口](domains/sandai-data-smith/refs/sandeval-supplier-task-grouping.md) — 供应商派题列表、明确发布关联、配置装配与质检分组参考指针（2026-09-26）。
- [Sand Eval 主任务发布与 Follower 误报不存在](domains/sandai-data-smith/pitfalls/sandeval-dispatch-follower-command-read.md) — 新建后发布 404、备题后题目包不存在、旧失败展示的 Leader/Follower 对照、外层权限检查与准备回调连接核验入口；原始引入 PR #1173/#1160 与后续 PR #1892 的 Git 历史，以及复制积压、近期 PR 部署时间/调用耗时与因果边界（2026-10-13）。

- [Sand Eval 概览未提交与 Sand 可分配](domains/sandai-data-smith/pitfalls/sandeval-overview-handoff-scope-mismatch.md) — 真实交接时间线、持久化分区与当前有效分区的差异，以及重复覆盖批次导致的概览误判核验入口与测试 PR #2559 / main PR #2560 修复指针（2026-10-16）。
- [Sand Eval 角色与两侧工作流](domains/sandai-data-smith/refs/sandeval-roles-and-workflow.md) — 角色节点、Sand 视角、成员权限与新旧质检链路的核验入口（2026-09-17）。
- [Sand Eval 换空间与个人派题核验](domains/sandai-data-smith/pitfalls/sandeval-space-membership-and-personal-distribution.md) — 单空间/单角色、同名账号、供应商下发与个人派题的分层核对及未派题批次改派入口（2026-10-10）。
- [Sand Eval 多轮退回的上游意见链](domains/sandai-data-smith/pitfalls/sandeval-repeated-return-feedback-lineage.md) — 整批意见须有父处置，逐题意见还须原报告、送审包与冻结计划（2026-09-28）。
- [Sand Eval 整改意见姓名的展示覆盖](domains/sandai-data-smith/pitfalls/sandeval-correction-reviewer-display-scope.md) — 原身份、账号昵称、部署 DTO 与状态分支覆盖；完整工作台刷新、草稿确认、稳定题目定位与跨单隔离修复及测试 PR #2241 / main PR #2246 指针；质检复验页上游 Sand 意见的身份边界、仲裁作者、署名/刷新修复、测试 PR #2266 / main PR #2267、基线冲突与 CI 验证边界；成功保存后的旧值回显、重复版本、leader/follower 对照及历史 SQL 实参确认的回执衔接缺口指针（2026-10-13）。
- [Caption Refine 跳过与待定阻断交卷](domains/sandai-data-smith/pitfalls/sandeval-caption-refine-skip-defer-handoff.md) — 定位限制历史与修复分支；待定排除须覆盖整包，跳过须保留固定作答上下文，交付状态另行核验；含全待定兄弟批次恢复后的整包资格，以及误点待定且已交卷、未分配质检时的受控管理撤回、完整保存内容读取和本人重新提交边界（2026-10-14）。
- [Sand Eval 质检员整改轮次与可编辑性核验](domains/sandai-data-smith/pitfalls/sandeval-inspector-rework-round-list-and-editability.md) — 源任务、标注员范围、当前/历史质检轮次与编辑权限的区分（2026-09-28）。
- [Sand Eval 退回标注员部分落库](domains/sandai-data-smith/pitfalls/sandeval-manual-return-partial-write.md) — 停止检查成功、整改进度条件更新失败、标注退回缺失的精确 SQL 实参和独立回读；普通负责人路线与直接整改的区分、受控个案恢复及可重放命令 main/测试 PR 指针（2026-10-15）。
- [Sand Eval 整批退回后的代改版本冲突](domains/sandai-data-smith/pitfalls/sandeval-stopped-review-amendment-conflict.md) — 上轮停止后代改继承的原因、main 修复 PR #2144 与生产验收边界（2026-09-28）。
- [Sand Eval Sand 退回前代改与空间复验版本冲突](domains/sandai-data-smith/pitfalls/sandeval-cross-stage-frozen-answer-superseded.md) — 上轮供应商已通过并交 Sand；Sand 代改退回后新空间轮次冻结旧答案的时间线、测试与 main PR 指针及验证边界（2026-09-29）。

- [Sand Eval 多角色验收与派题回读入口](domains/sandai-data-smith/refs/sandeval-e2e-acceptance.md) — 操作回执、卡、wave 与质检交接必须一起核验。

- Sand Eval 多角色自动化入口：见 [验收指针](domains/sandai-data-smith/refs/sandeval-e2e-acceptance.md)，包含分层运行和真实存储核验。

- [Sand Eval 质量中心测试数据](domains/sand-eval/pitfalls/quality-center-test-data.md) — 任务内质检与质量中心的边界、完整份数和批次契约、送审与验收入口；整包推进阻断与唯一负责人、Sand/供应商视角、历史标注退回未闭环、审计恢复与验收后汇总重试，以及“整包生成中”提示误判、逐题已保存但报告未提交的核验入口，含历史退回修复 main PR #2364、冻结范围重复与指定交接账号的同标签排查指针（更新至 2026-10-19）。
- [Sand Eval 质检分配进度冲突](domains/sand-eval/pitfalls/quality-allocation-progress-cas.md) — 2026-09-25 并行写回中断、单批“待处理”的状态来源、续跑至 37 批及质检员待办 800 与已提交 200 的口径。

- [Test / Prod 与短期验收候选](disciplines/dev/test-prod-short-lived-candidates.md) — 未采用的备选方案；当前规则见 Test/Main Cherry-pick 团队规范。

- Sand Eval 真实 HTTP E2E 与 UI 回归：见 [验收指针](domains/sandai-data-smith/refs/sandeval-e2e-acceptance.md)，区分用例定义、脚本缺口与真实运行回执。

- [Test/Main Cherry-pick 团队规范](disciplines/dev/team-test-main-cherry-pick-workflow.md) — 用户确定的 test 验收、cherry-pick 上线、main 普通 merge 回合及部署回归责任（2026-09-17）。

- Test/Main Cherry-pick 团队规范的飞书协作入口见 [规范页](disciplines/dev/team-test-main-cherry-pick-workflow.md)（2026-09-17 创建并回读）。

- Sand Eval 生产 E06/E07 复测与 CLI/页面入口差异：见 [验收指针](domains/sandai-data-smith/refs/sandeval-e2e-acceptance.md)。
- 2026-09-17：Nextplay 导入 400 的空任务 HTTP 复现、管理确认边界、原子写入与预检快照验收入口见 [导入与评分核验](domains/maxwell/refs/nextplay-benchmark-import-audit-20260915.md)。

- [云效多需求分支生成 release](disciplines/dev/yunxiao-release-branch-research.md) — Flow 分支管理器、AppStack 准入、GitHub 接入与现有 cherry-pick 流程的评估边界（2026-09-17）。 补充 ACK 发布前检查、人工审核和首批健康评估的入口（2026-12-04）。 含同类产品的发布审批对照及 CODING 退市入口。 补充 Zeus 私有库的上线门禁、首区验收和按角色回退核查。

- [Sand Eval 部署可用性](domains/sandai-data-smith/refs/sandeval-deployment-availability.md) — 测试站 ALB 503、调度队列证据、滚动发布/失败恢复修复入口及 PriorityClass 权限边界（2026-09-17）。

- Sand Eval 测试站 ALB 503 的现场请求、空 Endpoints 与调度等待时间线，见 [部署可用性诊断](domains/sandai-data-smith/refs/sandeval-deployment-availability.md)（2026-09-17）。

- Sand Eval 调度日志已定位入队/排队延迟及同窗离线任务大量调度失败，见 [部署可用性诊断](domains/sandai-data-smith/refs/sandeval-deployment-availability.md)（2026-09-17）。

- 2026-09-18：Sand Eval 的真实 HTTP / Playwright 分层验收、封存与下发统计及专属异步队列方法见 [验收指针](domains/sandai-data-smith/refs/sandeval-e2e-acceptance.md)。

- [Sand Eval 接口观测入口](domains/sandai-data-smith/refs/sandeval-api-observability.md) — 当前 SLS 日志库和生产 API 看板、离线生成器、覆盖口径及回退入口（2026-09-25）。

- 2026-09-18：质检分配首次异常与自动恢复的区别、测试过早断言的纠正见 [Sand Eval 验收指针](domains/sandai-data-smith/refs/sandeval-e2e-acceptance.md)。

- [高光题型素材备注验收](domains/sandai-data-smith/refs/sandeval-highlight-note-test.md) — 三条对照素材、任务下发与派题回读，以及预览和正式提交的证据边界（2026-09-18）。

- [Sand Eval 旧任务链接排查](domains/sandai-data-smith/refs/sandeval-retired-task-links.md) — HTTP 200 与前端 404 的区分、旧链接生成器和现行路由核验指针（2026-09-18）。

- Sand Eval 下发请求把页面前缀当 API 前缀的排查与 PR 指针，见 [旧链接与接口路由](domains/sandai-data-smith/refs/sandeval-retired-task-links.md)（2026-09-18）。

- Sand Eval 404 修复部署与总列表剩余入口见 [路由排查](domains/sandai-data-smith/refs/sandeval-retired-task-links.md)（2026-09-18）。

- [Sand Eval 新题型集成检查](domains/sandai-data-smith/refs/sandeval-question-type-integration.md) — seed、能力预期、声明预算及同步 Gate 证据入口（2026-09-18）。

- 2026-09-18：完整 24 条 API 串行重跑、脚本/环境/外部修改的归因边界，见 [Sand Eval 验收指针](domains/sandai-data-smith/refs/sandeval-e2e-acceptance.md)。

- [Sand Eval 返修与反馈场景](domains/sandai-data-smith/refs/sandeval-correction-fixtures.md) — 部分抽样、逐题判定字段及标注员页面验收指针（2026-09-18）。

- [Sand Eval 分支自动化核验入口](domains/sandai-data-smith/refs/sandeval-branch-automation.md) — 测试部署触发器、干净开发分支向 main 提 PR、共享祖先误判、草稿 Gate 分类失败及 Actions 权限的核验指针（更新至 2026-09-28）。

- [主任务题面预览与下发范围](domains/sandai-data-smith/refs/sandeval-dispatch-preview-scope.md) — 真实来源预览、本次配额及跨历史去重的代码核验入口（2026-09-19）。

- [日报模型通道失败与重试耗尽](domains/vidmuse/admin/pitfalls/monitoring-daily-brief-provider-timeout.md) — AWS 模型访问拒绝、PIP EOF/503、300 秒超时及未索引 log 字段的只读排查指针（2026-09-19）。

- 2026-09-19：新版质检登记、检查员权限与标注员退回页面的验收边界，见 [返修场景指针](domains/sandai-data-smith/refs/sandeval-correction-fixtures.md)。

- [MP4 附加轨道时长异常](domains/sandai-data-smith/pitfalls/mp4-extra-track-duration.md) — 12 秒画面夹带 35 分钟 SubtitleHandler 数据轨的定位与无重编码验证（2026-09-19）。

- [Sand Eval 质检布局与切号核验](domains/sandai-data-smith/refs/sandeval-review-layout-and-account-picker.md) — 深层容器宽度、账号分页及隐藏预览定位冲突入口（2026-09-19）。

- [Sand Eval 发题历史验收场景](domains/sandai-data-smith/refs/sandeval-dispatch-history-fixture.md) — 双供应商双题型、历史漏记回读与素材导入契约指针（2026-09-19）。

- 2026-09-19：Sand Eval 同名测试分支重建、自动回合与显式部署触发入口见 [分支自动化](domains/sandai-data-smith/refs/sandeval-branch-automation.md)。

- 2026-09-20：发题历史场景前次漏记结论已纠正；空间分类过滤与跨批次素材去重的核验见 [验收场景](domains/sandai-data-smith/refs/sandeval-dispatch-history-fixture.md)。

- [Caption 质检视频与正文滚动](domains/sandai-data-smith/refs/sandeval-caption-review-scroll.md) — 新题型样式覆盖、两种布局吸顶与顶部裁剪、PR #1447 验收入口（2026-09-20）。

- [Sand Eval 自动复验派回验收](domains/sandai-data-smith/refs/sandeval-auto-reinspection-verification.md) — 手动退回与正式报告的取人边界、复验必检题和补抽集合、整改回交接线，以及旧轮次只读与后继复验入口核验（更新至 2026-09-24）。

- [Caption 工作流上下文契约](domains/sandai-data-smith/refs/sandeval-caption-workflow-context.md) — 题目详情 500、modules 缺失与运行版本核验入口（2026-09-20）。

- 2026-09-20：Caption v6 modules 依赖的引入提交与 PR #1446 合入时间，见 [上下文契约排查](domains/sandai-data-smith/refs/sandeval-caption-workflow-context.md)。

- 2026-09-20：Caption v6 整题修复候选、真实服务上下文回归及验证边界见 [上下文契约排查](domains/sandai-data-smith/refs/sandeval-caption-workflow-context.md)。

- 2026-09-20：Caption v6 新派发约束确认存在生产存量不兼容，证据和发布边界见 [上下文契约排查](domains/sandai-data-smith/refs/sandeval-caption-workflow-context.md)。

- 2026-09-20：按用户要求移除 v6 新增派发限制并验证历史配置兼容，见 [上下文契约排查](domains/sandai-data-smith/refs/sandeval-caption-workflow-context.md)。

- 2026-09-20：Caption 退回后回交的自动执行缺口与手工复验入口区别，见 [复验核验](domains/sandai-data-smith/refs/sandeval-auto-reinspection-verification.md)。

- 2026-09-20：整改责任重叠和供应商直接验收后自动派回复验的修复候选与回归入口，见 [自动复验核验](domains/sandai-data-smith/refs/sandeval-auto-reinspection-verification.md)。

- [质检详情与质量中心取数不一致](domains/sandai-data-smith/refs/sandeval-inspection-detail-source-mismatch.md) — 新版报告通过与旧详情空批次的核查入口（2026-09-21）。

- 2026-09-21：新旧质检兼容方案及“新版改答案让旧详情非空”的逐条证据，见 [取数差异](domains/sandai-data-smith/refs/sandeval-inspection-detail-source-mismatch.md)。

- 2026-09-21：概览与答题卡分析的真实质检数据、全量读取瓶颈及分页方案，见 [质检详情取数兼容](domains/sandai-data-smith/refs/sandeval-inspection-detail-source-mismatch.md)。

- 2026-09-21：高光片段待标注场景和发题范围校验入口见 [高光验收](domains/sandai-data-smith/refs/sandeval-highlight-note-test.md)。

- [切片标注验收入口](domains/sandai-data-smith/refs/sandeval-slice-fixtures.md) — 题面字段、逐片段媒体映射与真实播放核验（2026-09-21）。

- [公共岗位与私人进度隔离](global/pitfalls/public-jobs-private-applications.md) — 平台角色、自由文本隐私与直接接口回归入口（2026-09-21）。

- 2026-09-21：构图待质检场景与标注批次主动交接门禁，见 [质量中心验收](domains/sand-eval/pitfalls/quality-center-test-data.md)。

- 2026-09-23：负责人“代交接”500、运行时服务名装配遗漏、`QualityError code` 未产生及恢复已完成批次直接分配的口径，见 [质量中心验收](domains/sand-eval/pitfalls/quality-center-test-data.md)。

- 2026-09-24：分配计划、真实检查任务、当前提交链和本人工作台的数量必须分层核对，见 [质量中心验收](domains/sand-eval/pitfalls/quality-center-test-data.md)。

- 2026-09-24：整包“待提交”但按钮禁用时，回读 `inspection_advancement` 的真实阻断码，并核对多负责人验收与 `return_recipient_id`，见 [质量中心验收](domains/sand-eval/pitfalls/quality-center-test-data.md)。

- 2026-09-22：多进程质检恢复、共享连接与 pool_wait 计时边界见 [SQL 与锁诊断入口](domains/sandai-data-smith/refs/sandeval-sql-lock-diagnosis.md)。

- [整包提交与重新分批重复范围](domains/sandai-data-smith/refs/sandeval-handoff-duplicate-scope.md) — 当前批次的 key/version 口径、负责人直接分配边界，以及整包交接范围、重复报告读取超时和多人验收接收人阻断的修复与生产核验指针（2026-09-24）。

- 整包重复范围案例的转出再转回审计、历史与当前范围边界，见 [整包提交排查](domains/sandai-data-smith/refs/sandeval-handoff-duplicate-scope.md)（2026-09-22）。

- 2026-09-22：PR #1673 后续复核发现整包持久化前仍使用未过滤批次集合；四个检查点与 `SOURCE_SCOPE_CHANGED` 入口见 [整包提交排查](domains/sandai-data-smith/refs/sandeval-handoff-duplicate-scope.md)。

- 2026-09-23：最新主线的正式交接执行校验仍使用未过滤批次，导致 `SOURCE_SCOPE_CHANGED`；统一 live batch owner、后续 Sand 批次与成果资格的修复指针见 [整包提交排查](domains/sandai-data-smith/refs/sandeval-handoff-duplicate-scope.md)。

- [VidMuse 访问日志入口](domains/vidmuse/refs/access-log-entrypoints.md) — runtime sidecar、网站网关与 ALB/SLS 的覆盖边界，含 CN 生产、beta 预发布和 Dev 的生成取证入口，覆盖开放平台 Trace 关联、提交回执未知的文案归属、香港预发布建单查证、Athena Job 映射 skill、提示词审核分段、阿里云 `regional` 标签、对比生成失败回写及 AION 提交前的 Green 文本审核、命中词回查和积分预扣网络错误，含无 Request ID 时匹配 Athena 审核回执，以及供应商命中词与送审正文的核对（更新至 2026-12-25）。 补新加坡 staging 与上海 Beta 的入口、Manager 和 OpenAPI 下载超时对账，含正常动作语境的跨词边界命中核对。 补 Athena 参考提示词增强后派发失败与终态重试查证。补上海生产监听的请求规则与日志采集标签核对。
- 2026-11-26：[VidMuse Magi-2 批量调用查证](domains/vidmuse/pitfalls/magi-bulk-account-attribution.md) — 建单事件去重、按 Trace 核对扣费账号，以及头部突发、分散增长和入口来源取证。

- [Sand Eval 检查读取与保存性能](domains/sandai-data-smith/refs/sandeval-review-performance.md) — 整包报告、提交链、质检员列表 live 与 summary 路径、单人整改重复读取与批量读取的自动提交校验边界、默认样本展开及 Hologres 查询日志/计划证据边界（更新至 2026-09-29）。

- 2026-09-24：Sand 质检批量定位的查询边界、无关组损坏隔离、循环引用错误顺序及仓内实现 Note，见 [检查读取与保存性能](domains/sandai-data-smith/refs/sandeval-review-performance.md)。；含提交阶段、恢复 attempts 与 SLS 通配覆盖核验
- 2026-09-24：Leader 详情与 live 逐包进度、重复来源范围读取、当前页并发及连接等待的核验入口，见 [检查读取与保存性能](domains/sandai-data-smith/refs/sandeval-review-performance.md)。；含提交阶段、恢复 attempts 与 SLS 通配覆盖核验

- [Sand Eval 派题性能证据](domains/sandai-data-smith/refs/sandeval-assignment-performance-evidence.md) — 2026-09-25：loop_stall 与同 worker 排队、五类分块及 Redis 检查、快照复核和测试库内存实验的核验入口。

- [并行浏览器测试的代登录会话冲突](global/pitfalls/browser-impersonation-concurrent-tests.md) — 共享 profile 切号影响其他标签页；后台计时必须验证实际 visibility 状态（2026-09-26）。

- [Ant Design 两字中文按钮的测试选择器](disciplines/testing/antd-button-accessible-name.md) — 可访问名称插空格、存在性假阴性与 PR #1976 分页测试核验指针（2026-09-26）。
- [Ant Design 延迟布局与浏览器 mock 清理](disciplines/testing/antd-deferred-layout-browser-mocks.md) — 只重置用例自己的 API mock，避免清空 matchMedia 后迟到布局读取 undefined（2026-10-19）。

- 2026-09-26：质检员 page-index 无搜索词的 SQL 参数缺口与 SQLite 测试覆盖差异，见 [检查读取与保存性能](domains/sandai-data-smith/refs/sandeval-review-performance.md)。

- [质检核对方案旧页面 404](domains/sand-eval/pitfalls/bulk-allocation-stale-client-404.md) — 删除 preview API 与已打开旧页面的兼容断裂、生产日志及整页刷新边界（2026-09-26）。

- [Sand Eval 流程消息验收](domains/sand-eval/refs/workflow-notification-acceptance.md) — 正向单接收人、逆向全链路及Sand排除、兼任角色消息跳转、未读状态的实际验收入口（2026-09-27）。

- [Sand Eval 压测与认证请求归因](domains/sandai-data-smith/refs/sandeval-api-load-and-auth-diagnosis.md) — load_run/deploy 分层、app→edge 499 对账、focus 触发与任务矩阵/发布/整改/流式分配的诊断指针（2026-09-27）。
- 2026-09-27：单卡 page 的派生 UUID 全表反查、应用 CPU 阻塞与 SQL span 间隙证据，见 [压测与认证请求归因入口](domains/sandai-data-smith/refs/sandeval-api-load-and-auth-diagnosis.md)。

- [Sand 待复验提前展示](domains/sand-eval/pitfalls/sand-reinspection-premature-status.md) — 上级 processing、嵌套整改验收接续、连续退回与部分写入恢复、回交及真实后继轮次的核验边界（2026-09-27）。

- 2026-09-27：整包负责人配置受控恢复、报告摘要保全及指定负责人本人提交权限核验指针，见 [质量中心验收](domains/sand-eval/pitfalls/quality-center-test-data.md)。

- 2026-09-27：PR #1792 负责人兜底的实际选人、当前提交权限与“整包生成中”误报的复核路径，见 [质量中心验收](domains/sand-eval/pitfalls/quality-center-test-data.md)。

- [Sand Eval 结算明细性能](domains/sandai-data-smith/refs/sandeval-settlement-performance.md) — 生成与读取放大、快照缓存/P0 评审，以及九月生成 500 的数据库内存异常、作答统计失败坐标和 QueryID 身份核验边界（更新至 2026-10-15）。

- [Sand Eval 单题质检判断修正](domains/sandai-data-smith/refs/sandeval-single-judgment-correction.md) — 原备注保全、单题正式保存及独立有效判定回读入口（2026-09-27）。

- [质检分配撤销与退回](domains/sand-eval/refs/quality-allocation-withdrawal.md) — 原责任人退回、分配占用、生产撤销审计及真实身份验收指针（2026-09-28）。

- [搬迁后的 Git worktree 指针修复](disciplines/dev/relocated-git-worktree-repair.md) — Claude 会话旧路径、双向 Git 指针修复及 rebase 前后保全核验入口（2026-09-28）。

## 2026-09-28 同步补入的专题入口

- [自由画布下载与生成版本关联](domains/vidmuse/refs/free-canvas-download-attribution.md) — 下载者、版本、任务、实际入参的精确关联及开始下载/最终采用边界
- [Problem 认领触发历史告警回复](domains/vidmuse/admin/pitfalls/monitoring-problem-claim-replies-to-historical-alerts.md) — 弱聚类、来源话题绑定与旧卡刷新、PR #881 及生产回读边界（2026-09-15）
- [Tool Errors 启动与 Analytics 内存](domains/vidmuse/admin/pitfalls/tool-errors-bootstrap-and-analytics-memory.md) — JS MIME、Web/Worker 内存证据、异步客户端原循环与 PR #881 回归入口（2026-09-15）
- [日报滚动部署启动交接](domains/vidmuse/admin/pitfalls/monitoring-daily-brief-startup-handoff.md) — 循环缺失、旧镜像自动补跑、周末窗口对账与历史补偿缺口、PR #878 发布验收及卡片统计口径（2026-09-14）
- [Executor 声明与执行实证](domains/maxwell/pitfalls/executor-declaration-vs-execution-evidence.md) — 声明/连接/真实回执分开，历史配置绑定、内存克隆与 CAS 保留核验指针
- [VidMuse 无库 Adapter 实施](domains/maxwell/projects/vidmuse-stateless-adapter-implementation.md) — 普通 Thread 等价性硬要求、AION #1760 / Zeus #525 回退与本地保留、DEV Manager/固定 Runner 分别核验；文件/账号迁移、捕获影响及公共 SQL 审核指针（2026-09-14）
- [EVOLVE PR 281 DEV 发布证据](domains/maxwell/refs/evolve-pr281-dev-deployment-20260911.md) — 2026-09-11，0007 迁移、API/Worker 与 Studio 188 发布和验收指针。
- [QA Case Agent 正式使用资源](domains/maxwell/projects/qa-case-agent-usage-resources.md) — Prompt/Skills/知识分工、测试样例隔离与实际交付验证入口。
- 长任务预算、恢复与多轮编排验收边界：见 [QA Case Agent 正式使用资源](domains/maxwell/projects/qa-case-agent-usage-resources.md)。
- Agent 配置归属与实际绑定核验：见 [QA Case Agent 正式使用资源](domains/maxwell/projects/qa-case-agent-usage-resources.md)。
- 调优资源同步与 PR #282 DEV 验证：见 [QA Case Agent 正式使用资源](domains/maxwell/projects/qa-case-agent-usage-resources.md)。
- 新 Skill 试用、知识工具契约与 Case 版本/预算启动阻塞：见 [QA Case Agent 正式使用资源](domains/maxwell/projects/qa-case-agent-usage-resources.md)。
- 默认免填预算、业务审查模型接入与工具契约分层排障：见 [QA Case Agent 正式使用资源](domains/maxwell/projects/qa-case-agent-usage-resources.md)。
- 真实用户评测路径、一次确认准备与首页旧 Run 状态坑：见 [QA Case Agent 正式使用资源](domains/maxwell/projects/qa-case-agent-usage-resources.md)。
- 启动摘要层级、结果加载语义与交互验收：见 [QA Case Agent 正式使用资源](domains/maxwell/projects/qa-case-agent-usage-resources.md)。
- 启动摘要统一现有 Tag、Collapse 与设计 tokens：见 [QA Case Agent 正式使用资源](domains/maxwell/projects/qa-case-agent-usage-resources.md)。
- 结果摘要、维度布局和侧栏一致性：见 [QA Case Agent 正式使用资源](domains/maxwell/projects/qa-case-agent-usage-resources.md)。
- PR #284 DEV 发布与真实评测边界：见 [QA Case Agent 正式使用资源](domains/maxwell/projects/qa-case-agent-usage-resources.md)。
- 日报 JSON 格式本地修复与验证：见 [日报失败诊断](domains/vidmuse/admin/pitfalls/monitoring-daily-brief-evidence-loss.md) 的 2026-09-12 修复指针。
- 日报结构化返回与 Chat 复制交互：见 [日报修复指针](domains/vidmuse/admin/pitfalls/monitoring-daily-brief-evidence-loss.md) 的 2026-09-12 后续修复。
- Chat Shift 连选及 Esc 清空验证指针：见 [Chat 与日报修复记录](domains/vidmuse/admin/pitfalls/monitoring-daily-brief-evidence-loss.md)。
- [Admin PR #875](https://github.com/world-sim-dev/vidmuse-admin/pull/875)：日报格式与 Chat 多选复制统一交付，见 [修复记录](domains/vidmuse/admin/pitfalls/monitoring-daily-brief-evidence-loss.md)。
- [Nextplay 真实 Case 演示讲稿](domains/maxwell/refs/evolve-demo-runbook-20260914.md) — 25 分钟操作路线、真实预演与同口径候选比较的验收边界（2026-09-14）。
- [Nextplay 真实评测契约复核](domains/maxwell/pitfalls/nextplay-real-run-contract-review-20260914.md) — 执行声明、固定文件根目录、回执配置、轨迹大小、首个真实基准通过与候选验收指针（2026-09-14）。
- [Maxwell 知识库大文件上传限制](domains/maxwell/pitfalls/knowledge-upload-limits.md) — 上传解压预算、分块总量、导入前置校验、PR #295 及 CI 浅克隆基线排查（2026-09-14）。
- [分镜标签同步与视觉核验](domains/vidmuse/pitfalls/storyboard-label-sync-without-visual-verification.md) — 文本批量一致不等于素材语义一致；封面、播放、时长与导出版本的复验边界（2026-09-16）。
- [Runner 日志范围与错误计数](domains/vidmuse/pitfalls/runner-log-scope-and-error-count.md) — tail/full 与轮转边界、重复异常归并、精确帧输出校验及恢复核验方法（2026-09-16）。
- [监控报告与聊天输出分离](domains/vidmuse/admin/pitfalls/monitoring-report-vs-chat-output.md) — 双协议报告、PR 883/64、脱敏与恢复边界、生产发布与工具同步、发布后 OOM 和严格回放验收指针（2026-09-16）；2026-09-17 补充严格报告接收与真实卡片回调分层验收边界；补缺少 Pod 注解绑定、fresh-evidence 恢复、大文件分段读取与发布后源码脱敏字节边界；补正式 preset 切换和数字占位兼容。
- [修复尝试独立于告警认领](domains/vidmuse/admin/pitfalls/monitoring-repair-is-separate-from-claim.md) — 修复按钮、独立任务与写入身份、来源话题和 Draft PR 完成边界（2026-09-16）。
- [Runtime 托管业务 Judge 评审方案](domains/maxwell/projects/evolve-runtime-judge-review-20260916.md) — Nextplay 业务判卷包、逐题配置、冻结证据、版本更新与通用平台改造的飞书评审入口（2026-09-16）。
- [候选需可编辑基线，证据重判需同口径比较](domains/maxwell/pitfalls/evolve-candidate-editable-baseline-and-regrade-comparison.md) — Nextplay 候选真实应用、同证据判卷波动、live/evidence-only 对照、Scorecard usage 修复部署与正式决策报告验收指针（2026-09-16）。
- 2026-09-16 报告协议首次真实 canary 的空替代哈希与隔离 Problem 风险：见 [报告与聊天分离边界](domains/vidmuse/admin/pitfalls/monitoring-report-vs-chat-output.md)，修复 PR #65、下游 trace 全集、结构预检 PR #66、记录定位与验证入口。
- 原报警 workload 与下游部署证据不能互相替代，见 [报告协议验收边界](domains/vidmuse/admin/pitfalls/monitoring-report-vs-chat-output.md)（2026-09-17）。
- [Studio 发布变量与候选展示](domains/maxwell/pitfalls/studio-release-env-and-candidate-results.md) — composite action 同层 env 空值导致白屏、版本 CDN 准入和单候选结果证据边界（2026-09-17）。
- 2026-09-17 日报结构错误的有界修复与同窗只读回放入口见[日报证据链](domains/vidmuse/admin/pitfalls/monitoring-daily-brief-evidence-loss.md)；生成通过不等于补发。
- 2026-09-17 调查重试文本超出 Runtime 单消息容量的无损分段与幂等回执验收见[报告协议边界](domains/vidmuse/admin/pitfalls/monitoring-report-vs-chat-output.md)。
- 候选正文、空 Benchmark 与多 Case 并发的区分见 [Studio 与候选验收](domains/maxwell/pitfalls/studio-release-env-and-candidate-results.md)，PR #309 提供入口与调度回归（2026-09-17）。
- 2026-09-17 分段报告上下文恢复、采集与证明部署关联对齐、历史快照和标量 observation 边界见[监控报告验收](domains/vidmuse/admin/pitfalls/monitoring-report-vs-chat-output.md)，修复指针 Admin #885 / MCP #67。
- 2026-09-17 真实飞书认领/原卡片回填、临时样本清理与专项策略 CI 兼容门禁见[报告协议验收边界](domains/vidmuse/admin/pitfalls/monitoring-report-vs-chat-output.md)。
- 2026-09-17 exact alert trace aliases and independent cross-trace rejection: [report protocol boundaries](domains/vidmuse/admin/pitfalls/monitoring-report-vs-chat-output.md), Admin #887.
- 2026-09-17 correction transport and filtered downstream-query proof boundaries: [monitoring report protocol](domains/vidmuse/admin/pitfalls/monitoring-report-vs-chat-output.md), Admin #887/#888.
- 2026-09-17 原卡更新回执与话题回复的验收差异、正式 preset 跨 Run 引用失败后的切换门禁见[监控报告边界](domains/vidmuse/admin/pitfalls/monitoring-report-vs-chat-output.md)，Admin #889。
- 2026-09-17 ACK 容器表单丢失 optional Secret、单字段 YAML 变更回读与安全模板回退见[监控发布边界](domains/vidmuse/admin/pitfalls/monitoring-report-vs-chat-output.md)。
- 2026-09-17 模型手写 records map 的自检不能证明 canonical Runtime 引用，见[报告证据边界](domains/vidmuse/admin/pitfalls/monitoring-report-vs-chat-output.md)。
- 2026-09-17 生产 invalid_report 处理器未调用证据续查辅助函数，隔离调度器测试不能替代生产恢复验收，见[报告协议边界](domains/vidmuse/admin/pitfalls/monitoring-report-vs-chat-output.md)。
- Monitoring 当前 Run 草稿预检、MCP 执行上下文协商及真实证据绑定入口，见 [报告与聊天输出边界](domains/vidmuse/admin/pitfalls/monitoring-report-vs-chat-output.md)（2026-09-17）；PR 合并和 CI 不代表正式 preset 验收通过；补线上技能禁止补读冲突与独立日报探针的模型路由初始化边界。
- 2026-09-17 Same-Run original-workload SHA correction, layered formal/card acceptance and legacy-drain cutover gate: [monitoring report boundaries](domains/vidmuse/admin/pitfalls/monitoring-report-vs-chat-output.md).
- 2026-09-17 First-claim protocol cutover gate and SLS Admin action lost from both DSL/graph: [monitoring output and routing boundaries](domains/vidmuse/admin/pitfalls/monitoring-report-vs-chat-output.md).
- Sand Eval 发布后节点移除、单副本与 Spot 调度边界：见 [部署可用性诊断](domains/sandai-data-smith/refs/sandeval-deployment-availability.md)（2026-09-17）。
- Eval 常驻节点修复的测试发布与实际落点验收入口，见 [部署可用性诊断](domains/sandai-data-smith/refs/sandeval-deployment-availability.md)（2026-09-17）。
- [监控发布撤掉只读凭据](domains/vidmuse/admin/pitfalls/monitoring-deploy-revokes-readonly-credentials.md) — 发布参数撤权、配置身份漂移、全副本验收及 Runtime 建连容错的排查与修复指针（2026-09-18）。
- Eval 生产常驻非 Spot 约束与生成 Worker 独立补发：见 [部署可用性诊断](domains/sandai-data-smith/refs/sandeval-deployment-availability.md)（2026-09-17）。
- [扩窗诊断线索与事故取证](domains/vidmuse/admin/pitfalls/monitoring-expanded-lead-escalation.md) — 主窗查空后的合法扩窗不等于事故归属，防止强制部署/源码检查形成无法完成的报告门禁，并区分取证完成、报告准备失败与预算耗尽。
- [报告准备的跨层预算](domains/vidmuse/admin/pitfalls/monitoring-report-preflight-budget.md) — 长 Run 分页读取、真实 HTTP 对照、分层超时与按历史 receipt 恢复的核验方法（2026-09-18）。
- [Eval慢接口与事务SQL观测指针](domains/sandai-data-smith/refs/sandeval-slow-panels.md) — 现有日志面板、trace覆盖边界与2026-09-19排查入口。
- [Sand Eval 可返回代登录入口](domains/sandai-data-smith/refs/sandeval-returnable-impersonation.md) — PR #1401、测试发布及首次/再次切号并发撤销的验收指针（2026-09-19）。
- [Sand Eval 历史整改快照恢复](domains/sandai-data-smith/refs/sandeval-legacy-correction-recovery.md) — 旧快照与失败意图、已消费后继和当前持有人区分；原生审计恢复、最新答案保留及共享版本依据修复测试 PR #2601 指针（更新至 2026-10-19）。
- [供应商批量验收与送审测试数据](domains/sandai-data-smith/refs/sandeval-bulk-quality-fixtures.md) — 独立题包、待办状态、并行消费与页面证据核对入口
- [复验抽样与停止轮次继承](domains/sandai-data-smith/refs/sandeval-reinspection-sampling-lineage.md) — 供应商与 Sand 退回重提的跨轮不合格必检、有效改判、最近有效结论展示及实际抽样核对入口。
- [质检批量分配延迟](domains/sandai-data-smith/refs/sandeval-bulk-allocation-latency.md) — 供应商与 Sand 批量分配的完整范围核查、串行批次、Sand 整包重复校验及一分钟客户端超时边界（2026-09-23）。
- [Caption 旧模块数量与整题迁移](domains/sandai-data-smith/pitfalls/caption-module-count-and-migration.md) — 模块义务与答题卡数量差异、已验收迁移门禁及祖先退回闭环核验入口（2026-09-24）。
- [Sand Eval CPU 与恢复取证入口](domains/sandai-data-smith/refs/sandeval-runtime-profile-evidence.md) — CFS、事件循环、SET/acquire、运行栈与计算组分层归因；含 2026-09-30 Caption Flow 重扫描、跨服务共享 leader 资源和启停对照取证入口。
- [质检待处理与质检中状态判读](domains/sandai-data-smith/pitfalls/quality-allocation-blocked-status.md) — 分配姓名、送审与真实任务的区别，凭证过期及继续完成分配核验入口（2026-09-25）。
- [质检分配与半完成送审冻结](domains/sandai-data-smith/refs/sandeval-partial-submission-freeze.md) — 写入中断根因、保留原快照的单批受控修复、备份及独立验收指针（2026-09-25）。
- [Sand 分配与过期整包报告](domains/sandai-data-smith/refs/sandeval-stale-package-allocation.md) — 新复验使旧交接报告失效、数据包 tab 判读、选中范围求交、历史证据与实时依赖边界、恢复脚本及题目正文验收（2026-09-26）。
- [修订索引缺失与质检版本冲突](domains/sandai-data-smith/refs/sandeval-amendment-lookup-recovery.md) — 修订继承链、授权补齐索引、已有判断保护及独立验收指针（2026-09-25）。
- [Sand Eval 测试分支删除重建](domains/sandai-data-smith/pitfalls/sandeval-test-branch-recreation.md) — 分支创建的 Gate 准入、目标 PR 恢复、main 并发前进及测试部署证据边界（2026-09-28）。
- [Sand Eval 派题部分完成核验与原计划恢复](domains/sandai-data-smith/refs/sandeval-partial-assignment-recovery.md) — 冻结计划、卡、wave、回执、已有答案保护及滚动发布中断后的复核入口（2026-09-25）。
- [质检分配实例关闭与恢复](domains/sandai-data-smith/refs/sandeval-allocation-shutdown-recovery.md) — shutdown 与分配日志对齐、已激活但未登记的计划、受控续跑与实样本验收指针
- Sand Eval 双峰与多计算组归因：见 [运行取证](domains/sandai-data-smith/refs/sandeval-runtime-profile-evidence.md) 的 2026-09-25 db.name、控制池和服务端查询对应方法。
- [Sand Eval 质检备注草稿恢复](domains/sandai-data-smith/refs/sandeval-inspection-note-draft.md) — 新质检备注刷新丢失的代码根因、本机草稿与服务端判断的边界及修复候选入口（2026-09-25）。
- [Sand Eval 跨关卡退回意见可见性](domains/sandai-data-smith/refs/sandeval-cross-stage-feedback.md) — Sand 原意见跨负责人、空间质检与标注整改的责任链；含转派后的工作项映射、后续复验及历史结论文案（2026-09-25）。
- [Sand 直达整改与按批交接核验入口](domains/sandai-data-smith/refs/sandeval-direct-remediation-and-batch-handoff.md) — 退回路由、负责人验证、整包交接与 QC passed 语义的代码和生产核验指针（2026-09-27）。

- 2026-11-04：[连续退回时的单批交接父级](domains/sandai-data-smith/refs/sandeval-direct-remediation-and-batch-handoff.md#2026-11-04-连续退回时的单批交接父级) — 以首次单批回交生成的 Sand 批次验证第二轮接续。
- [Sand Eval 质检不合格阈值与实际判定脱节](domains/sandai-data-smith/pitfalls/sandeval-qc-reject-threshold-not-enforced.md) — 建任务阈值、抽样比例、逐题合格率和整包结果的语义边界及代码核查入口（2026-09-28）。
- [Sand Eval 跨工作台题目顺序](domains/sandai-data-smith/pitfalls/sandeval-cross-workbench-question-order.md) — 质检、整改及复验题号变化；2026-10-12 白马样本取证、原批次题号冻结与历史映射、完整 TEST 验收及 main PR 指针，含转交兼容、Hologres 重名列漏测、只读误拦截，以及全量分页、分块重复投影与驱动参数上限的性能核验入口。
- [Sand Eval 整包交接后复验等待](domains/sandai-data-smith/pitfalls/sandeval-whole-package-reinspection-wait.md) — 2026-09-28 测试环境整包已提交、Sand 待复验但原质检员未按用例时限收到新轮次，须分开核对交接和自动派回。
- [Sand Eval 退回路线与整包交接提示](domains/sandai-data-smith/pitfalls/sandeval-return-route-and-handoff-hints.md) — 区分退回路线、交接与完成状态、冻结整包提交身份及页面旧提示；按真实账号、完整应交集合和正式回执核查，含 PR #2560 整合修复指针（更新至 2026-10-16）。
- [Sand Eval 转派后整改任务可见性](domains/sandai-data-smith/pitfalls/sandeval-transferred-correction-task-visibility.md) — 核对历史批次、当前持卡工作项、整批退回的唯一持有人门禁、已答卡转派页与运营 CLI 口径、写入与提交恢复路径；含持有人分裂 409、单卡转派、退回弹窗接收人标签、复验提交 403，以及原作者接回的精确计划、冻结守卫、非目标保全与真实质检员接收人校验指针（2026-10-14）。
- [Sand Eval 工作台 404 与任务事实分层取证](domains/sandai-data-smith/pitfalls/sandeval-workbench-context-404-evidence.md) — 共享查看接口与原业务 API、管理员查看与人员原始会话、路由门禁与处理器、历史失败和当前成功的证据边界；澳鹏 9.30 声音任务只读报告指针；新增质检轮次的普通读取/leader 对照、自然收敛、精确授权读取修复范围及引入提交/发布考古；代改后精确答案 false 404、完整草稿只读对照、前端判断阻塞及跨四副本历史失败/现时收敛与 trace/query 实参补证（2026-10-13）。
- [Sand Eval 子整改闭环后再次退回阻塞](domains/sandai-data-smith/pitfalls/sandeval-repeated-correction-ancestor-blocker.md) — 上级责任未结、再次退回缺父关系与正式执行继承；含整改转交后旧许可/当前版本失配的只读核验、缺父工具适用边界和本人操作建议（2026-10-14）。
- 2026-09-27：首次继续整包送审、仅整改批次独立回交的范围与混合状态核验见 [直达整改与按批交接](domains/sandai-data-smith/refs/sandeval-direct-remediation-and-batch-handoff.md)。
- [AI 秋招雷达固定入口与工作台](global/refs/ai-job-radar-stable-entry.md) — 固定公开 URL、匿名岗位与私人权限、个人账号使用与资产归属边界、全栈嵌入及定时发布维护指针（2026-09-30）。

- [Test Center V2 run detail 性能记录](domains/vidmuse/admin/projects/2026-07-02-test-center-v2-run-detail-perf.md) — 2026-07-02 的接口实测、假设与分阶段优化计划；使用时重新核验。
- [VidMuse QuickTracking 前端指标](domains/vidmuse/refs/quicktracking-frontend-metrics.md) — 报表取数入口、时间桶校准和前后端统计口径边界。
- [知识库多分支历史分叉的同步](disciplines/dev/wiki-history-sync.md) — 双方历史保全、未跟踪文档、目录与日志合并及远端回读方法（2026-09-28）。

- [Sand Eval 整改后范围变化与旧包交接状态](domains/sandai-data-smith/pitfalls/sandeval-remediation-scope-change-stale-handoff.md) — 换作者整改、整包完整性、旧包投影与自动派回；正式代改连续证据、来源回执受控恢复、质量/来源引用差异及组合回归、测试 PR #2241 / main PR #2246，以及上线后包已生成但待正式交接的生产核查指针（2026-10-07）。

- [Sand Eval 四接口重复读取取证](domains/sandai-data-smith/refs/sandeval-four-api-repeated-read-evidence.md) — 整改历史、代改回执、本人列表和提交快照的运行证据、无数据库变更方案、正式审查及 main PR #2245 验证入口（2026-10-07）。

- [Sand 质检待验收与自验身份](domains/sandai-data-smith/pitfalls/sandeval-self-review-stage-identity.md) — 供应商与 Sand 质检人、待验收状态、Sand 复核与角色的区别、实际授权拒绝点、冻结复核配置、正规恢复及自动复核入口的生产核验指针（2026-10-08）。

- [AAC 坏包导致浏览器固定时间停播](domains/sandai-data-smith/pitfalls/sandeval-aac-corrupt-packet-browser-stall.md) — 原文件11.448秒解码失败、音轨修复对照、严格解码与媒体交付健康的边界（2026-10-08）。

- [Sand 直接整改后负责人再次退回](domains/sandai-data-smith/pitfalls/sandeval-direct-return-interrupted-by-leader.md) — 区分系统代委派与负责人独立退回，保存过期配置快照导致重检门禁拒绝、旧轮次 stopped 的只读复现，以及直接整改入口限制、手动重检修复与存量责任桥接、验收中断恢复及配置迁移接续的完整回归指针（2026-10-09）。

- [EVOLVE 自迭代设计审查 2026-10-09](domains/maxwell/refs/evolve-design-review-self-iteration-20261009.md) — 统一采纳门槛、final 独立性、搜索反馈、Judge 校准及预算/交付边界的代码与反例核验入口

- [EVOLVE 通用工作台与 Nextplay 接入方案](domains/maxwell/projects/evolve-nextplay-entry-plan-20261009.md) — 2026-10-09：生成/导入同等重要，Case/Judge 与 Work 解耦；通用方法派生业务指标、Benchmark 内完整路径、人工复核/重评/重跑与历史边界、工作台文案规范、动线审查、V7 完整前端体验及展开菜单纠正；多人 Skill 调优与复核证据要求；对话草案、候选显式来源、可操作谱系与可比趋势；布局连续性与局部可暂停动效；Benchmark/评测/调优整体组织、Maxwell/A2A/HTTP 通用对象与候选应用能力区分，实际验收及真实接入边界。 2026-10-10 补全全链路复审、候选默认版本隔离、联合评分关联与源适配边界、导入接续及后端差距指针；原型确认后的正式实施、YAML 与接口/迁移/性能评审入口。 2026-10-10 已批准首批代码与迁移文件，限定 EVOLVE 域；新增目录会话权限、定义/历史分读及持久化一致性证据指针。 补充用例修订/归档、四格式导入与异步编辑交互验收指针。 补充共享标准全链路、Benchmark 原子修订与存储唯一键限制指针。 补充共享标准采用/判卷/候选验证技术链路、批次读取、Trial 权限和谱系缓存范围指针。

- [Sand Eval 已终结主任务的素材占用恢复](domains/sandai-data-smith/pitfalls/sandeval-terminated-dispatch-material-occupancy.md) — 停止执行与有效下发占用的区别、正式软删除/审计路径及逐素材范围验收指针（2026-10-09）。

- [Sand Eval 复验部分提交后的验收阻断](domains/sandai-data-smith/pitfalls/sandeval-reinspection-partial-submit-acceptance-blocker.md) — 正式报告、整改后继关联、提交回执与列表动作的分层核验；提交409部分落库、CAS推断边界、拒绝报告补登记、多轮接续及单批恢复/独立回读指针（2026-10-09）。

- [AI 产品整体设计与交互动线技能](global/refs/ai-product-design-skills.md) — 整体设计、设计规则持久化、动线与状态交付约束；上游技能指针、本机安装和启动检查入口及效果验证边界（2026-10-09）。

- EVOLVE 候选上下文、隐式比较调用与共享标准补项：见 [实施记录](domains/maxwell/projects/evolve-nextplay-entry-plan-20261009.md) 的 2026-10-10 记录；当前批准、仓储进度及未执行迁移指针。

- EVOLVE 共享标准交互与最小前置条件：见 [实施记录](domains/maxwell/projects/evolve-nextplay-entry-plan-20261009.md) 的 2026-10-10 记录；可选预检、生成采用、历史续写、Benchmark 精确版本、被测版本趋势及只读维护工具指针。

- Benchmark 建议性预检、按页运行准备与提交返回证据：见 [EVOLVE 通用工作区实施指针](domains/maxwell/projects/evolve-nextplay-entry-plan-20261009.md) 的 2026-10-10 运行预检记录。

- [Sand Eval 2026-10-10 计算组延迟取证](domains/sandai-data-smith/refs/sandeval-init-warehouse-latency-20261010.md) — 同模板 SQL 启动等待、提交锁阶段、计算组 CPU 与跨业务触发源的证据及授权边界。

- 2026-10-10 追加授权后已定位 Caption FPS 动作召回为主要新增数据库压力源，补充只读并发、逻辑读取与 Index Scan 成本边界，见 [计算组延迟取证](domains/sandai-data-smith/refs/sandeval-init-warehouse-latency-20261010.md)。

- [EVOLVE 直接评测与人工复核](domains/maxwell/projects/evolve-nextplay-entry-plan-20261009.md)：2026-10-10 冻结输入重试、原始/采用结果、复核头分页与当前验证边界，见实施设计指针。

- [EVOLVE 重评与固定基线候选验证](domains/maxwell/projects/evolve-nextplay-entry-plan-20261009.md)：2026-10-10 原执行输入保留、独立候选测量、跨任务证据授权与分页返回修复的实现/验收指针。

- EVOLVE 原单位指标、逐题评分绑定、冻结证据重评和有界汇总的 Why/How 与代码证据：见[工作台实施指针](domains/maxwell/projects/evolve-nextplay-entry-plan-20261009.md)的 2026-10-10 原生指标记录；数据库迁移未执行。

- EVOLVE 结果汇总的事务代次、租约发布、双口径/可见范围和分页快照：见[工作台实施指针](domains/maxwell/projects/evolve-nextplay-entry-plan-20261009.md)的 2026-10-10 结果投影记录；迁移未执行、趋势闭环继续实施。

- EVOLVE Benchmark 多对多登记、有界分页趋势与原生外部评分：见[工作台实施指针](domains/maxwell/projects/evolve-nextplay-entry-plan-20261009.md)的 2026-10-10 新记录；窄屏 SVG 实际尺寸、服务到标准返回、迁移及业务等价边界。

- EVOLVE 整题判定、选定用例重评、表单边界及历史冻结版本：见[工作台实施指针](domains/maxwell/projects/evolve-nextplay-entry-plan-20261009.md)的 2026-10-10 补充记录；executor 与业务对象筛选独立，迁移未执行。

- EVOLVE 评测到独立调优、原生草稿审阅和无目标设计的资产准备：见[工作台实施指针](domains/maxwell/projects/evolve-nextplay-entry-plan-20261009.md)的 2026-10-10 第 7.21–7.23 记录；精确基线/修订、小批查询、两种审阅恢复与可信会话上下文。

- EVOLVE Benchmark 分页版本目录、相邻变更与旧组合恢复：见[工作台实施指针](domains/maxwell/projects/evolve-nextplay-entry-plan-20261009.md)的 2026-10-10 第 7.24 记录；CAS 冲突恢复、上下文与验收边界。

- EVOLVE 共享用例/原生指标诊断、取样后批读与报告逐题返回：见[工作台实施指针](domains/maxwell/projects/evolve-nextplay-entry-plan-20261009.md)的 2026-10-11 第 7.25 记录；来源 Work、实际轨迹与模拟验收边界。

- EVOLVE 固定来源诊断、晚完成证据关联与候选样本批读：见[工作台实施指针](domains/maxwell/projects/evolve-nextplay-entry-plan-20261009.md)的 2026-10-11 第 7.26 记录；旧搜索与真实验证边界单列。

- EVOLVE 原生指标的旧方法适用性及任务用例精确引用/返回：见[工作台实施指针](domains/maxwell/projects/evolve-nextplay-entry-plan-20261009.md)的 2026-10-11 第 7.27–7.28 记录。

- EVOLVE 候选同页对照与来源索引：见 [通用工作台实施指针](domains/maxwell/projects/evolve-nextplay-entry-plan-20261009.md) 的 2026-10-11 补充；精确定义、未知/缺失、窄屏固定列及长 Unicode 有界索引。

- EVOLVE 直接评测的失败待办、草稿分页和返回上下文：见 [工作台实施指针](domains/maxwell/projects/evolve-nextplay-entry-plan-20261009.md) 的 2026-10-11 第 7.31 记录；注意主入口以外的兼容路径与真实环境边界。

- EVOLVE 分支兼容审查、已发布标准的来源/复用边界、Benchmark 趋势绑定、迁移事务与错误映射：见 [工作台实施指针](domains/maxwell/projects/evolve-nextplay-entry-plan-20261009.md) 的 2026-10-12 记录；静态及技术测试不替代真实数据库和自然 Agent 验收。

- EVOLVE 正式实现的单提交 main PR、精确文件范围与真实验收缺口：见 [工作台实施指针](domains/maxwell/projects/evolve-nextplay-entry-plan-20261009.md) 的 2026-10-12 PR 交付记录；动态 CI/合并状态读取 PR。

- 2026-10-12 EVOLVE PR Checks：完整服务测试覆盖架构/部署合同，迁移清单同步与跨 CPU 浮点断言；见 [EVOLVE 接入工程计划](domains/maxwell/projects/evolve-nextplay-entry-plan-20261009.md)。

- 2026-10-12 EVOLVE DEV 发布前的只读结构核对、迁移执行授权与固定组件选择：见 [工作台实施指针](domains/maxwell/projects/evolve-nextplay-entry-plan-20261009.md) 的 DEV 发布记录。

- 2026-10-12 EVOLVE 获 dev 迁移执行授权后的发布、独立台账/Pod 回读和 Studio 入口证据：见 [工作台实施指针](domains/maxwell/projects/evolve-nextplay-entry-plan-20261009.md) 的发布完成记录。

- [Nextplay 独立 Benchmark 接入入口](domains/maxwell/refs/nextplay-independent-benchmark-entry.md) — 2026-10-12：Case/原评分程序边界，通用异步评分、实际资产交付、PostgreSQL 导入时间精度、A2A 基准绑定、MCP schema 同步、hidden 资产隔离、原始请求文件、输入大小边界、用例内容预览及跨 Run 幂等/取消恢复/队列公平性、并行发布排空、响应正文中断重试、原报告读写预算一致性、API/Worker JSON 输入装配、按改动选择发布服务、复制 Preset 与冻结快照的工具一致性、middleware 探测、完整证据保存顺序、结果限额与全流程复查指针；内部 Agent、单份权威原件拉取、最后一轮输出语义、真实业务 Key 契约、明确拒绝恢复、连续下载检查点与弱校验器边界，以及本地/真实验收边界见页内 2026-10-14 指针。

- [EVOLVE 谱系可读性与可比性](domains/maxwell/pitfalls/evolve-lineage-readability-and-comparability.md) — 完整历史与联动谱系实施、原统计/新投影兼容、明确来源、连续画布交互、可读方案、全指标图优先与下钻、跨业务指标展示及真实页面验收指针（2026-10-12）。

- EVOLVE 完整趋势/调优路径的入口与分页范围：见[谱系可读性审查](domains/maxwell/pitfalls/evolve-lineage-readability-and-comparability.md)的 2026-10-12 补充，保留完整主视图及跨视图定位需求。

- [Sand Eval 转派后标注新版与旧质检冲突](domains/sandai-data-smith/pitfalls/sandeval-reassigned-answer-frozen-review-conflict.md) — 稳定工作项、逐卡改派审计、普通标注新版本、两条送审任务与通用重新送审提示的判断边界（2026-10-12）。

- EVOLVE 对象整体图、任务下钻、多指标共享时间轴和 A/B 对照：见[谱系可读性与可比性](domains/maxwell/pitfalls/evolve-lineage-readability-and-comparability.md)的 2026-10-12 补充；含精确历史定位、默认零和窄屏验收边界。

- 2026-10-12：转派后旧质检冲突的源码门禁、测试 PR 和验收指针，见[工作项冻结冲突](domains/sandai-data-smith/pitfalls/sandeval-reassigned-answer-frozen-review-conflict.md)；覆盖跨批次写入保护、重复送审与存量部分覆盖。

- [Sand 复验换汇总版本后丢失代改基线](domains/sandai-data-smith/pitfalls/sandeval-sand-reinspection-summary-revision-amendment-conflict.md) — 固定叶子不变、顶层汇总换版与委派修订读取缺口；可梦两题连续退回的只读验证指针（2026-10-12）。

- [Sand Eval 无空间账号未作答卡回收](domains/sandai-data-smith/pitfalls/sandeval-orphan-card-reclamation.md) — 成员资格拒绝、冻结题池与身份 guard、明确卡范围、独立提交对账及受控 CLI/验证指针（2026-10-12）。

- 2026-10-12：无空间账号卡回收的生产网络、Leader 客户端与执行审计核验入口见[回收指针](domains/sandai-data-smith/pitfalls/sandeval-orphan-card-reclamation.md)。

- 2026-10-12：Sand 连续退回复验的代改继承修复、测试 PR 与真实两题候选只读验证，见[复验换版修订链](domains/sandai-data-smith/pitfalls/sandeval-sand-reinspection-summary-revision-amendment-conflict.md)。


- 2026-10-12：题序与连续 Sand 修订继承的组合 TEST、精确头 Gate 和 main 发布入口，见 [跨工作台顺序](domains/sandai-data-smith/pitfalls/sandeval-cross-workbench-question-order.md) 与 [复验换版修订链](domains/sandai-data-smith/pitfalls/sandeval-sand-reinspection-summary-revision-amendment-conflict.md)；实际 TEST push 自动部署与合并身份区别见 [分支自动化](domains/sandai-data-smith/refs/sandeval-branch-automation.md)。

- 2026-10-12：抽样保留原标注题号后“100 题变 900 题”的只读归因、固定样本与进度分层、界面标识建议，见 [跨工作台顺序](domains/sandai-data-smith/pitfalls/sandeval-cross-workbench-question-order.md)。

- 2026-10-12：处理中质检批次重排后“保存并继续”进入已判断题的原因、新批次顺做与回头修改的区别，以及本轮未判断跨页/回找规则，见 [跨工作台顺序](domains/sandai-data-smith/pitfalls/sandeval-cross-workbench-question-order.md)。

- 2026-10-12：直接评测与 Agent 调优的入口、MCP 与 A2A 职责、复用既有批量任务及原始证据不经飞书的交付边界，见 [Nextplay 独立 Benchmark 接入入口](domains/maxwell/refs/nextplay-independent-benchmark-entry.md)。

- 2026-10-12：原始 ExecutionResult 直接接入既有评分、skip_judge 的实际边界与65题离线对照入口，见 [Nextplay 独立 Benchmark 接入入口](domains/maxwell/refs/nextplay-independent-benchmark-entry.md)。

- [Sand Eval 改派与多轮复验重构审查](domains/sandai-data-smith/refs/sandeval-reassignment-refactor-review-20261012.md) — 2026-10-12 问题分类、当前/历史责任与稳定卡身份、冻结谱系、原子交接和可恢复流程、旧批次升级及真实验收组合；重构建议尚未实施。

- 2026-10-12：外部指标目录、逐题评分关联、稳定资产编辑与Run快照，以及HTTP批次中断恢复入口，见[Nextplay独立Benchmark接入入口](domains/maxwell/refs/nextplay-independent-benchmark-entry.md)。

- 2026-10-12：用户业务实体图的稳定卡、答案版本、检查轮次与 `0..1` 当前归属/历史语义审查，见 [改派与复验重构审查](domains/sandai-data-smith/refs/sandeval-reassignment-refactor-review-20261012.md)；截图未展开不等于完整设计缺失，条件性建议未实施。

- 2026-10-12：失败执行原件留存、未冻结证据读取、证据TTL与批次取消缺口，见[Nextplay独立Benchmark接入入口](domains/maxwell/refs/nextplay-independent-benchmark-entry.md)。

- 2026-10-12：Nextplay原件清理失败恢复、003显式迁移入口与原维度名称保留，见[独立Benchmark接入入口](domains/maxwell/refs/nextplay-independent-benchmark-entry.md)。

- 2026-10-12：EVOLVE/Nextplay结果落库不确定提交、状态重读和同份原件重写，见[独立Benchmark接入入口](domains/maxwell/refs/nextplay-independent-benchmark-entry.md)。

- 2026-10-13：保留粗线条的 Case 编辑布局、Provider 规则逐指标对应、通用按钮内层排版、窄屏规则可见性，以及 Benchmark 趋势／调优谱系入口方向与只读内容投影缺口，见[Nextplay 独立 Benchmark 接入入口](domains/maxwell/refs/nextplay-independent-benchmark-entry.md)。

- 2026-10-13：指标目录索引与完整规则阅读、技术字段收纳、窄屏切换以及真实评分服务父容器验证，见[Nextplay 独立 Benchmark 接入入口](domains/maxwell/refs/nextplay-independent-benchmark-entry.md)。

- 2026-10-13：Nextplay 本地实现与真实取分的准备度、内联/共享指标生效范围，以及已确认五入口与逐页布局方案，见[Nextplay 独立 Benchmark 接入入口](domains/maxwell/refs/nextplay-independent-benchmark-entry.md)。

- [EVOLVE 当前模式整体设计复核](domains/maxwell/refs/evolve-mode-design-audit-20261013.md) — 2026-10-13：统一采纳、独立验收、Judge 校准、多轮反馈及新评测/原生指标与旧搜索的接线指针；区分源码问题、授权策略和线上证据。

- [Hologres 2026-10-13 副本同步延迟取证](domains/sandai-data-smith/refs/hologres-replica-sync-lag-20261013.md) — 实例级最大延迟、全部计算组与小 Follower 满载对照、samples 批量更新候选、重复 DDL 与具体 Shard 的证据边界。
- 2026-10-13：来源服务权威读边界、保存回执版本衔接，以及标注整改入口与单题保存/批次交接/本人首页分层核验及 disposition_owner 主节点修复 PR 指针，见 [工作台取证](domains/sandai-data-smith/pitfalls/sandeval-workbench-context-404-evidence.md)。

- 2026-10-13：失败副本的在途素材占用、不可恢复终止授权、零执行任务预检与并发发布去重，见[已终结主任务与素材未下发范围](domains/sandai-data-smith/pitfalls/sandeval-terminated-dispatch-material-occupancy.md)。

- 2026-10-13：Nextplay dev 发布、现有任务表原件字段、直接批次与真实评分证据，以及 Agent 生成 Case 的指标目录消费和确认边界，见[独立 Benchmark 接入入口](domains/maxwell/refs/nextplay-independent-benchmark-entry.md)。

- 2026-10-13：已有草稿的批次开放、每题人数锁定、质量系统规则与个人派题分层验收，见[主任务占用恢复页](domains/sandai-data-smith/pitfalls/sandeval-terminated-dispatch-material-occupancy.md)的三包验收补充。

- [Sand Eval 分配冻结 execution 与失败残留](domains/sandai-data-smith/pitfalls/sandeval-allocation-frozen-execution-context.md) — 0/0、三答案两回执、精确 SQL span 对齐、当前读取恢复与正式续跑的证据边界（2026-10-13）。

- [Sand Eval 整批手动恢复到未派题](domains/sandai-data-smith/refs/sandeval-manual-batch-reset.md) — 2026-10-13：子批次精确题池、已有答案授权、卡与槽位释放、完整归档及正式读取路径核验指针。

- 2026-10-13：整改后空间管理员复验确认的流程评估、生产自动开关和截图/当前轮次边界，见[自动复验派回验收](domains/sandai-data-smith/refs/sandeval-auto-reinspection-verification.md)。

- 2026-10-13：大结果原件归档、评分引用传输、Agent 按需查证与窗口读取性能边界，见[Nextplay 独立 Benchmark 接入入口](domains/maxwell/refs/nextplay-independent-benchmark-entry.md)。

- [Sand Eval 整改回交选入旧答案](domains/sandai-data-smith/pitfalls/sandeval-correction-handoff-stale-response.md) — 2026-10-13：单题代改保护、回交前已存在新版、不可变意图及历史副本延迟的证据边界。

- 2026-10-13：Nextplay 长批次等待全量执行后出分、派发时限与整批耗时的区别，见[独立 Benchmark 接入入口](domains/maxwell/refs/nextplay-independent-benchmark-entry.md)。

- 2026-10-13：关小琪指定批次通过原退回/回交/自动复验服务恢复，旧判断保留历史且不改来源答案，独立核验和新入口见[整改回交旧版页](domains/sandai-data-smith/pitfalls/sandeval-correction-handoff-stale-response.md)。

- [EVOLVE 页面清晰度与核心能力位置](domains/maxwell/pitfalls/evolve-design-clarity-20261013.md) — 2026-10-13：用例与评分属于核心能力；连续页面、对象关系和具体操作优先，不能将不清晰误解为复杂。 2026-10-14 补充桌面 Benchmark 双栏编辑、单项撤销与精确快照恢复。

- [已验收退回后缺少新轮次](domains/sandai-data-smith/pitfalls/sandeval-manual-return-missing-reinspection.md) — 退回事实与后继重检分离、旧轮次未结阻断、原生单条恢复及回执收尾核验（2026-10-13）。

- 2026-10-13：EVOLVE 五对象关系、完整操作流程与重评/重执行分流，及“最新资产”设计和冻结基准实现的区别，见[页面清晰度约束](domains/maxwell/pitfalls/evolve-design-clarity-20261013.md)。

- [EVOLVE 原件与评分报告恢复](domains/maxwell/refs/evolve-original-evidence-and-report-recovery.md) — 2026-10-13：完整报告与长事件续取、连接保护、冻结候选与容量边界，含最新 main 本地整合、Judge 构建前提、批次接纳与取消意图部分写入恢复、任务谱系、跨任务固定基线、完整指标趋势、冻结输入附件评分、逐题失败归因、发布覆盖与历史调优冻结资源、多服务输入准备、指标规则稳定身份定位、陈旧编辑保护、Case 原请求回执/隐藏权限重放、Benchmark 当前内容/历史快照只读分页及共享指标实际引用/覆盖关系指针（2026-10-14 更新）；部署仍须确认。

- 2026-10-14：Case 结构化任务与规则的只读阅读、目录失败/缺失区分、列表与历史返回及窄屏验收指针，见[原件与评分报告恢复](domains/maxwell/refs/evolve-original-evidence-and-report-recovery.md)；布局验证不替代真实评分或稳定维度定位。

- 2026-10-14：EVOLVE 跨 Work 集成夹具、临时库 UTF-8 / 查询统计和 Nextplay Python 环境前提，以及全包技术回归边界，见[原件与评分报告恢复](domains/maxwell/refs/evolve-original-evidence-and-report-recovery.md)。

- 2026-10-14：Benchmark / 评测记录列表的连接与对象身份、状态语义和可恢复展示，见[页面清晰度约束](domains/maxwell/pitfalls/evolve-design-clarity-20261013.md)；实际代码和本地验收仅留记录指针。

- 2026-10-14：Nextplay 执行 / 评分幂等队列的真实 InnoDB 并发锁、过期续租保护与隔离 MySQL 验证边界，见[原件与评分报告恢复](domains/maxwell/refs/evolve-original-evidence-and-report-recovery.md)。

- 2026-10-14：调优冻结基线、紧凑工作台摘要与候选复测的提交 / 实际应用语义，见[页面清晰度约束](domains/maxwell/pitfalls/evolve-design-clarity-20261013.md)；本地组件验收与真实闭环分开记录。

- 2026-10-14：Nextplay 控制失效时先停止远端再等待线程池，以及失败收尾的二次异常边界，见[原件与评分报告恢复](domains/maxwell/refs/evolve-original-evidence-and-report-recovery.md)；本地故障注入与真实恢复分开验收。

- 2026-10-14：直接评测连接 / 对象 / 版本的区分，以及版本切换失败后的明确恢复，见[页面清晰度约束](domains/maxwell/pitfalls/evolve-design-clarity-20261013.md)；实现与本地交互仅存证据指针。

- 2026-10-14：执行连接登记、检查状态读取失败与无报告的区分，以及 Agent 草稿能力声明与专属字段传递，见[页面清晰度约束](domains/maxwell/pitfalls/evolve-design-clarity-20261013.md)；真实评分另验。

- 2026-10-14：Nextplay 候选临时资源清理的精确 404、删除响应丢失重试及退出信号边界，见[原件与评分报告恢复](domains/maxwell/refs/evolve-original-evidence-and-report-recovery.md)；重试幂等不等于重启自动恢复。

- 2026-10-14：Nextplay 辅助目录采集完整性、失败原件穿过外层清理仍保留，以及大候选 CAS 引用的权限缺口，见[原件与评分报告恢复](domains/maxwell/refs/evolve-original-evidence-and-report-recovery.md)。

- 2026-10-14：Nextplay 已完成评分的有界提交重试、同文终态确认、取消 / 截止时间原子裁决与跨进程恢复边界，见[原件与评分报告恢复](domains/maxwell/refs/evolve-original-evidence-and-report-recovery.md)。

- 2026-10-14：[HTTP 冻结资源自动提案](domains/maxwell/refs/evolve-http-resource-proposals.md) — Provider 分类、来源 Run 授权、父候选替换、完整 payload 校验及本地连续复测边界。

- 2026-10-14：[大候选文件与应用证据](domains/maxwell/refs/evolve-resource-content.md) — 受权原件引用、确定性编辑、分段阅读、候选继承及禁止调用方自证生效。

- 2026-10-14：历史 Trial 不借实时 Provider 目录解释旧评分材料、普通 Case 的版本匹配和冻结规则阅读，见[原件与评分报告恢复](domains/maxwell/refs/evolve-original-evidence-and-report-recovery.md)。

- 2026-10-14：HTTP 冻结资源在归因与自动提案中的一致读取、大候选清单和空列表 / 读取失败分离，见[HTTP 资源提案与复测](domains/maxwell/refs/evolve-http-resource-proposals.md)。

- 2026-10-14：[EVOLVE 人工复核边界](domains/maxwell/refs/evolve-trial-review-boundaries.md) — 自动 / 采用 / 草稿区分、单指标与整题独立投影、隔离交互验收指针。

- 2026-10-14：原题 / 新题从真实 Runner 产物到 Judge 材料的本地交接、临时文件清理后读取与模型替身边界，见[原件与评分报告恢复](domains/maxwell/refs/evolve-original-evidence-and-report-recovery.md)。

- 2026-10-14：候选复测的服务端必要准备、预览与派发容量分离、旧计划 / 原请求恢复边界，见[HTTP 资源提案与复测](domains/maxwell/refs/evolve-http-resource-proposals.md)。

- 2026-10-14：大草稿的完整请求 / JSONB 容量、实际确认冻结与逐题分页阅读，以及浏览器不可用的验收边界，见[HTTP 资源提案与复测](domains/maxwell/refs/evolve-http-resource-proposals.md)。

- 2026-10-14：Provider 任意 JSON 配置身份比较、Case 保存与目录离线重放的兼容边界，见[HTTP 资源提案与复测](domains/maxwell/refs/evolve-http-resource-proposals.md)。

- 2026-10-14：草稿审阅的容器宽度布局、长材料末行与版本再审阅的实际浏览验证，见[HTTP 资源提案与复测](domains/maxwell/refs/evolve-http-resource-proposals.md)。

- 2026-10-14：原件完整性错误与评分报告摘要的复核指针，见 [HTTP 资源提案与原件边界](domains/maxwell/refs/evolve-http-resource-proposals.md)。

- 2026-10-14：逐题结果的连续阅读、页内边界、返回焦点与失败恢复，见[页面清晰度约束](domains/maxwell/pitfalls/evolve-design-clarity-20261013.md)；本地组件示例与真实评分分开验收。

- 2026-10-14：临科 02 三笔分配的作答上下文读取已恢复，按原分配续跑、保留成功批次并以真实质检员本人待办验收，见[分配状态判读](domains/sandai-data-smith/pitfalls/quality-allocation-blocked-status.md)。

- 2026-10-14：异步评分状态存储中断不得变成最终评分失败，Method 到 Worker 的恢复信号与同身份接管，见[HTTP 资源与恢复指针](domains/maxwell/refs/evolve-http-resource-proposals.md)；本地替身与真实取分分开验收。

- 2026-10-14：三笔分配的历史送审失败、零行上下文 SQL 与旧版本实参已补证，分清当前恢复开关、来源一致读和长期修复，见[分配状态判读](domains/sandai-data-smith/pitfalls/quality-allocation-blocked-status.md)。

- 2026-10-14：指标编辑时并排核对引用范围、窄屏保存可达及失败重试保留草稿，见[页面清晰度约束](domains/maxwell/pitfalls/evolve-design-clarity-20261013.md)；本地组件交互与真实保存、评分分开验收。

- 2026-10-14：Thread 已删除但其余资源清理失败时的取消恢复、精确不存在返回与停止 / 清理分离，见[HTTP 资源与恢复指针](domains/maxwell/refs/evolve-http-resource-proposals.md)。

- 2026-10-14：质检来源权威读取边界与请求内 3 次瞬时失败重试的 main PR、回归和生成档案指针，见[分配状态判读](domains/sandai-data-smith/pitfalls/quality-allocation-blocked-status.md)。

- 2026-10-14：异步结果自动更新、保留阅读与失败恢复，以及用户明确桌面优先的范围约束，见[页面清晰度约束](domains/maxwell/pitfalls/evolve-design-clarity-20261013.md)；实现和本地验证仅存报告指针。

- 2026-10-14：候选对照独立汇总生命周期、复核刷新联动、真实分页上限与桌面阅读层级，见[页面清晰度约束](domains/maxwell/pitfalls/evolve-design-clarity-20261013.md)；实现与验证仅存记录指针。

- [macOS 存储清理边界](global/pitfalls/macos-storage-cache-vs-state.md) — 跨仓库 Go 缓存、pnpm/APFS 共享块、iCloud 扫描停滞、会话保留及空间核验（2026-10-14）。 补充 Go 保留索引引用核验、重复可写映射与嵌套卷边界（2026-12-31）。 补充[分阶段核算 Go 构建与实库占用](global/pitfalls/macos-storage-cache-vs-state.md#分阶段核算-go-构建与实库占用)（2027-01-01）。

- 2026-10-14：质检一致读 review 的混合权限读取与原生数据库异常分类反例，见[分配状态判读](domains/sandai-data-smith/pitfalls/quality-allocation-blocked-status.md)。

- 2026-10-14：运行中基线到候选复测的自动衔接、判定与尝试统计分离、谱系导航保留上游筛选，见[页面清晰度约束](domains/maxwell/pitfalls/evolve-design-clarity-20261013.md)；仅本地桌面验证。

- 2026-10-14：[多 Provider 原件下载身份](domains/maxwell/pitfalls/evolve-bundle-local-file-identity.md) — 包内 ID 与聚合下载身份分开，旧链接歧义、晚到报告和精确授权的验证指针。

- 2026-10-14：实际 Studio 编辑 / 复制 / 新建保存内容到 Nextplay 准入与评分的跨语言交接、原题不变及替身模型边界，见[原件与评分报告恢复](domains/maxwell/refs/evolve-original-evidence-and-report-recovery.md)；当前数量和运行条件仅存验证记录指针。

- 2026-10-14：Case 目录失败恢复、开放对象 JSON 编辑及错误草稿保留、YAML 绑定解析一致性，见[页面清晰度约束](domains/maxwell/pitfalls/evolve-design-clarity-20261013.md)；仅桌面组件验收。

- [整批退回把历史祖先误当直接前置](domains/sandai-data-smith/pitfalls/sandeval-manual-return-ancestor-misclassification.md) — 完整历史授权与直接前一轮的区别、真实资格通过后的身份不匹配核验（2026-10-14）。

- 2026-10-14：内置 LLM / 断言 Judge 与外部原生指标的混用、方法协议准入及新评分标准和新算法的区别，见[EVOLVE 模式设计复核](domains/maxwell/refs/evolve-mode-design-audit-20261013.md)；源码核验不替代混合评分验收。

- 2026-10-14：整批退回区分历史授权与直接前置，完整回归覆盖后续重检和验收关闭；见[历史退回链修复指针](domains/sandai-data-smith/pitfalls/sandeval-manual-return-ancestor-misclassification.md)。

- [整改待定与复验范围](domains/sandai-data-smith/pitfalls/sandeval-correction-defer-reinspection.md) — 草稿回执、历史答案读取与送审分离、冻结排除依据和实际复验抽样；含真实双栏吸顶及本地合成验收边界（2026-10-14）。

- 2026-10-14：历史退回修复的验收部分提交与恢复审查指针，见[历史继承与验收重放](domains/sandai-data-smith/pitfalls/sandeval-manual-return-ancestor-misclassification.md)。

- 2026-10-14：历史退回验收中断的原生重放修复、两种提交边界与后台推进回归，见[验收恢复修复指针](domains/sandai-data-smith/pitfalls/sandeval-manual-return-ancestor-misclassification.md)。

- 2026-10-14：合并后按需发布、新旧 Pod 与 rollout 超时判定、共享卷启用边界、首次基线与旧快照漂移验收，见[Nextplay 独立 Benchmark 接入入口](domains/maxwell/refs/nextplay-independent-benchmark-entry.md)。

- 2026-10-14：整改待定 review 及修复核验，包含有效前置版本的历史排除继承、本轮新增待定校验、多轮恢复/转派和实际复验范围的摘要统计，见[整改待定与复验范围](domains/sandai-data-smith/pitfalls/sandeval-correction-defer-reinspection.md)；复现、最终提交、main PR 与各自 Gate 留独立指针。

- 2026-10-14：内部 Agent 并发调用与业务 Case 准备边界、当前/历史/调优版本语义，见[Nextplay 接入入口](domains/maxwell/refs/nextplay-independent-benchmark-entry.md)；整页表面层次和终态语义见[EVOLVE v3 界面坑](domains/maxwell/pitfalls/evolve-v3-work-executor-mapping.md)。

- 2026-10-14：整改转交后的明示批准单案数据例外、依赖快照范围、滚动发布复核与本人工作台验收，见[上级授权阻断](domains/sandai-data-smith/pitfalls/sandeval-repeated-correction-ancestor-blocker.md)；具体版本与回执仅存修复报告。

- [EVOLVE 借鉴 LangSmith](domains/maxwell/refs/evolve-langsmith-learning.md) — 2026-10-14：实验对照、人工校准、线上失败入库、轨迹与 CI 的官方来源及源码复核入口；建议未实施。

- 2026-10-14：LangSmith 四张官方公开 UI 截图、实验到逐题对照的布局研究及 EVOLVE 参考边界，见 [LangSmith 借鉴入口](domains/maxwell/refs/evolve-langsmith-learning.md)；未执行登录后交互或修改业务 UI。

- [LangSmith 具体交互研究](domains/maxwell/refs/langsmith-interaction-study-20261014.md) — 2026-10-14：公开 Trace 实操、官方实验与审阅动线、同题对照及保存恢复建议；保留 EVOLVE 视觉风格，未实施。

- [评测与调优平台交互对照](domains/maxwell/refs/evaluation-platform-interactions-20261014.md) — 2026-10-14：Braintrust、Opik、Langfuse、Phoenix 的官方交互来源与 EVOLVE 对象映射；保持现有风格，研究未实施。

- 2026-10-14：内部评测消息排队与 Run 创建之间的取消时序、原件过滤检查点一致性和真实 Runtime 用量契约，见[Nextplay 接入复核入口](domains/maxwell/refs/nextplay-independent-benchmark-entry.md)；缺陷状态和本地复现仅存报告指针。

- 2026-10-15：评测矩阵、执行诊断双栏、自动调优趋势与轮次，以及手动试验并排布局，见[平台交互研究入口](domains/maxwell/refs/evaluation-platform-interactions-20261014.md)；官方图片和公开 Trace 的证据边界分别记录，未修改业务 UI。

- 2026-10-15：内部 Agent 取消精确回执对账、原件过滤检查点及累计用量归档，见[Nextplay 接入修复入口](domains/maxwell/refs/nextplay-independent-benchmark-entry.md)；本地 65 题交接与真实模型评分分开验收。

- [EVOLVE 统一展示规划](domains/maxwell/refs/evolve-unified-ia-plan-20261015.md) — 2026-10-15：参考 LangSmith、Opik，统一用例、评分、Benchmark、评测、候选与谱系的对象归属、页面骨架和验收；保持现有风格，规划未实施。

- [EVOLVE 整体工作区布局](domains/maxwell/refs/evolve-continuous-workspace-layout-20261015.md) — 2026-10-15：用户否定独立面板拼装，要求学习 LangSmith、Opik 的连续页面；第一版未认可，修订图仍待评价。

- 2026-10-15：内部 Agent 评测与原件拉取的双仓库单提交 PR、持久验证记录及合并/发布边界，见[Nextplay 接入入口](domains/maxwell/refs/nextplay-independent-benchmark-entry.md)。

- [LangSmith 与 Opik 核心交互](domains/maxwell/refs/langsmith-opik-core-interactions-20261015.md) — 2026-10-15：用户否定修订图后回到操作链研究；实验表到同题证据、优化 Trial 到样本与 Trace、Opik 2.0 项目范围，既有视觉未认可。

- [历史整改从旧送审基线重复生成版本](domains/sandai-data-smith/pitfalls/sandeval-historical-correction-stale-base.md) — 2026-10-15：本人工作台准备度、同批次后续已通过版本和原始失败意图分层核验；仅只读诊断。

- [EVOLVE 连续工作台交互建议](domains/maxwell/refs/evolve-interaction-design-20261015.md) — Benchmark 评测、任务候选、逐题证据共用路径及页面状态规划；待讨论，未实施（2026-10-15）。

- 2026-10-15：Nextplay 直接评测、基线调优、Agent 计划待确认及内部执行候选能力边界，见 [独立 Benchmark 接入入口](domains/maxwell/refs/nextplay-independent-benchmark-entry.md)。

- 2026-10-15：历史整改过期基线的指定单手动恢复、原始意图保留、连续前置和原质检员本人待办验收，见[旧基线页](domains/sandai-data-smith/pitfalls/sandeval-historical-correction-stale-base.md)；仍待真实复验，未发布防复发代码。

- [EVOLVE 趋势与记录上下同页](domains/maxwell/refs/evolve-interaction-design-20261015.md#2026-10-15-用户纠正趋势与记录上下同页) — 2026-10-15 用户纠正：Benchmark 和调优默认综合趋势、记录与选中详情同屏，取消空的独立指标页；新视觉待评价。

- [EVOLVE 商业工具视觉修订](domains/maxwell/refs/evolve-commercial-ui-20261015.md) — 2026-10-15：用户继续否定视觉品质，重新检查 Opik/LangSmith 官方截图，保留上下同页并重做工作台视觉；新稿未认可，未改业务代码。

- 2026-10-15：[内部执行分流与既有候选 Runner](domains/maxwell/pitfalls/evolve-native-routing-vs-candidate-runner.md) — 历史 A2A 替换验证、双入口衔接、来源集合归属与断线恢复检查；附 2026-10-16 三条连接诊断、单一执行器、冻结选路、历史保留、PostgreSQL 校验一致性，以及 PR #358 发布/原题取分与 Chrome 原件保存回读指针；2026-10-17 补充资产题系统阶段限制、历史恢复、Ask User/固定多轮续答边界及十题流程完成度核验。

- [EVOLVE 底色与对象入口反馈](domains/maxwell/refs/evolve-commercial-ui-20261015.md#2026-10-15底色与被接入对象的进一步反馈) — 2026-10-15：用户否定当前底色与对象入口遗漏；先研究 Opik 项目/Agent 接入、LangSmith 目标/实验配置及连续工作区，未继续画稿。

- [LangSmith / Opik / EVOLVE 概念对应](domains/maxwell/refs/langsmith-opik-core-interactions-20261015.md) — 2026-10-15：指标 key、定义修订和结果身份，Experiment/Run/Trial 粒度，Agent Beta、Test Suite 与三种质量趋势的核验入口。

- [LangSmith / Opik 指标交互研究](domains/maxwell/refs/langsmith-opik-core-interactions-20261015.md) — 2026-10-15：共享 Evaluators 与人工反馈定义的区别，指标列头筛选、评分证据及 EVOLVE 资产管理与结果布局建议。

- 2026-10-15：用户确认普通内部评测与 A2A Runner 配对调优的分工；冻结请求校验、完整资源替换及本地跨语言交接边界，见[内部分流与候选 Runner](domains/maxwell/pitfalls/evolve-native-routing-vs-candidate-runner.md)。

- [Runtime 观测钩子来源](domains/maxwell/refs/runtime-observation-hooks-provenance.md) — 2026-10-15：截图七类接口的不可变引入提交、ARC Services 与独立 evolve-server 的统计边界、源码查找方法及 EVOLVE 独立记账边界；不代表部署状态。

- [EVOLVE 连续证据工作区与色彩边界](domains/maxwell/refs/evolve-commercial-ui-20261015.md#2026-10-15连续证据工作区与色彩边界) — 2026-10-15：复用 Maxwell 色彩 token，自主设计布局与交互；对比图表、Case 证据、固定评分修订、Benchmark 趋势和候选谱系原型待评价。

- [EVOLVE 布局改善与中性色精修](domains/maxwell/refs/evolve-commercial-ui-20261015.md#2026-10-15布局改善底色与文字仍被否定) — 2026-10-15：用户认可布局更舒服但继续否定视觉；保留品牌与状态色，原型增加中性表面与文字层，未修改全局 tokens。

- 2026-10-15：[EVOLVE 色彩校准补充](domains/maxwell/refs/evolve-commercial-ui-20261015.md#同日追加纯白方案与-maxwell-不协调) — 用户指出纯白冷灰割裂，按实际 Maxwell 截图恢复暖色语义层级；保留放大的文字和连续布局，待评价。

- 2026-10-15：[待定题与质检题号的同题核验](domains/sandai-data-smith/pitfalls/sandeval-caption-refine-skip-defer-handoff.md#2026-10-15-待定题与质检题号的同题核验) — 从冻结成员追到原工作项、待定回执和正式提交；相同题号不代表同题，单案只读证据留独立指针。

- 2026-10-15：[EVOLVE Maxwell 视觉骨架](domains/maxwell/refs/evolve-commercial-ui-20261015.md#同日追加一致性包括边框投影与控件分量) — 用户要求更暖底色和投影；保留连续工作面，恢复外围与控件的强边框、硬投影，原型待评价。

- 2026-10-15：[基线恢复与执行证据一致性审查](domains/maxwell/pitfalls/evolve-baseline-failure-review.md) — 首次基线取消重试、准备失败终态、projectRoot 采集、评分恢复身份与对象清理风险核验。

- 2026-10-15：[待定反馈的历史部署与素材深入核验](domains/sandai-data-smith/pitfalls/sandeval-caption-refine-skip-defer-handoff.md#同日深入核验历史部署底层素材与只读标题) — 固定反馈时部署并重放原队列查询，结合冻结媒体、逐帧内容与待定只读标题，区分真实送审与展示误导。

- [两级抽检范围与题号变化](domains/sandai-data-smith/pitfalls/sandeval-two-stage-sampling-scope.md) — 2026-10-15：供应商首轮、Sand 和重新抽样的集合分别核验；区分 URL 锚定题与真正退回题，业务口径与单案只读证据入口。

- 2026-10-15：[EVOLVE 连续工作区实装](domains/maxwell/refs/evolve-workspace-implementation-20261015.md) — 首版纠正、成熟布局研究与连续工作台原型：导航重新评估，资产修订到基准更新、趋势到证据和调优的路径；示例交互与业务实装边界分别记录，附 SVG 比例修复、全域规模管理、固定导航的 Agent 协作、正式前端与已批准搜索/引用/恢复契约实装、组合编辑状态/累计选择上限/评分分页验收、对象配置抽屉/目录返回上下文/真实资产向导、分类型接入草稿/精确方法版本/服务协议关联和剩余交互边界指针。

- [已跳过答案修订的同步误判](domains/sandai-data-smith/pitfalls/sandeval-skipped-answer-revision-baseline-mismatch.md) — 2026-10-15：同 response 的跳过正式字段与 caption 执行基线用途不同，单题修订/整批准备度分层及滚动发布后的只读核查指针。

- 2026-10-15：[跳过修订的单案处理边界](domains/sandai-data-smith/pitfalls/sandeval-skipped-answer-revision-baseline-mismatch.md#2026-10-15-单案恢复边界) — 原生恢复预检、整批重做范围与正常新版本须确认正文的区别；未执行写入。

- [转派范围与冻结批次责任](domains/sandai-data-smith/pitfalls/sandeval-reassignment-scope-and-batch-responsibility.md) — 2026-10-15：退回时显式选择一名接手人、整批责任与持卡一起转交的已确认裁决；单案两卡恢复、独立读回与长期实现 PR 的证据指针。

- [空间与 Sand 质检抽样、打回和复验核验入口](domains/sandai-data-smith/refs/sandeval-quality-sampling-return-map.md) — 2026-10-15：两级母集、比例下限、同关卡历史拒绝继承、原计划与检查豁免分层、两条退回路线及五张流程图报告指针。

- [部分转派后的整包完整性缺口](domains/sandai-data-smith/pitfalls/sandeval-partial-reassignment-package-completeness-gap.md) — 2026-10-15：页面6批20条已通过、后台5批19条的集合差异；普通转派、正式修订、单批回交与必检预览的保留成员证据及 PR 2488 交付指针。

- 2026-10-15：[跳过答案整改的同步误判](domains/sandai-data-smith/pitfalls/sandeval-caption-refine-skip-defer-handoff.md#2026-10-15-跳过答案整改被误判为未同步) — 正式 skip 与可编辑正文是同一 response 的不同投影；以不可变身份核对再恢复修订，PR 2491、浏览器与生产核验留指针；并行转派后须按当前接收人复验。

- [数据包状态筛选与摘要版本漂移](domains/sandai-data-smith/pitfalls/sandeval-package-status-filter-summary-schema-drift.md) — 2026-10-15：生产列表空但总数非零的双入口核验、生产端 / SQL / 测试夹具版本一致性及只读报告指针；尚未实施修复。

- 2026-10-15：[数据包筛选版本漂移](domains/sandai-data-smith/pitfalls/sandeval-package-status-filter-summary-schema-drift.md) 补充引入 PR 与后续部署 PR 的独立归因、版本统一及当前版分页回归方案；未实施修复。

- [镜头尾帧与结束边界](domains/sandai-data-smith/pitfalls/sandeval-shot-tail-vs-end-boundary.md) — 2026-10-15：1.72 秒尾帧起点与 1.76 秒镜头时长/结束边界的逐帧口径及源码复核入口；仅截图和本地源码核对。

- [EVOLVE 与 Nextplay dev 发布核验](domains/maxwell/refs/evolve-nextplay-dev-release-20261015.md) — 2026-10-15：限定 main 服务发布、OSS 版本、原件拉取配置及独立镜像/健康核验入口；部署与真实出分边界。

- 2026-10-15：[数据包筛选版本漂移](domains/sandai-data-smith/pitfalls/sandeval-package-status-filter-summary-schema-drift.md) 补充修复 PR、独立候选测试与生产运行/分页验收证据指针。

- [Nextplay 原题十题抽样验收入口](domains/maxwell/refs/evolve-nextplay-ten-case-acceptance-20261015.md) — 2026-10-15 的独立子集、真实运行及前端核验；附 2026-10-16 执行 Key 操作、预检回归及权限配置后单题复验指针，连接、模式兼容与执行出分分开证明；含限定 PR 发布后长任务、实际预算和异步取消回执修复核验入口。

- 2026-10-16 EVOLVE 校准精确标准归属、分页读取范围与 rubric 维度编辑：见 [正式前端实施指针](domains/maxwell/refs/evolve-workspace-implementation-20261015.md)，只读/未保存证据与真实校准执行分开核验。

- 2026-10-16 EVOLVE 全目录任务筛选、个人视图隔离与旧路由返回：见 [正式前端实施指针](domains/maxwell/refs/evolve-workspace-implementation-20261015.md)，筛选视图与资产草稿持久化分开核验。

- 2026-10-16 EVOLVE 资产草稿刷新恢复、未确认提交重试与账号清理：见 [正式前端实施指针](domains/maxwell/refs/evolve-workspace-implementation-20261015.md)，本地持久化与服务端保存分开证明。

- 2026-10-16 EVOLVE 接入页面与对话卡片的草稿/登记回执恢复、鉴权补填和未知请求防重复：见 [正式前端实施指针](domains/maxwell/refs/evolve-workspace-implementation-20261015.md)，浏览器草稿、技术回执与真实接入分别核验。

- 2026-10-16 EVOLVE 直接评测的精确版本、能力确认、同请求恢复与来源返回：见 [正式前端实施指针](domains/maxwell/refs/evolve-workspace-implementation-20261015.md)，未提交草稿验证与真实执行分开。

- 2026-10-16 EVOLVE 任务版本入口的目录搜索、冻结请求恢复及独立基线验证分流：见 [正式前端实施指针](domains/maxwell/refs/evolve-workspace-implementation-20261015.md)，只读页面和技术提交测试与真实运行分别核验。

- 2026-10-16 EVOLVE 候选验证的基线目录、同请求恢复与侧栏记录：见 [正式前端实施指针](domains/maxwell/refs/evolve-workspace-implementation-20261015.md)，后续拒绝不能证明早先未知请求未执行；只读与技术测试和真实运行分别验收。

- 2026-10-16 EVOLVE 任务工作区的长内容、完整说明抽屉、候选独立滚动和窄屏协作切换：见 [正式前端实施指针](domains/maxwell/refs/evolve-workspace-implementation-20261015.md)，浏览器布局与真实 Agent/运行分别验收。

- 2026-10-16 EVOLVE 调优创建/重评的原请求恢复、回执核验与统一未知重试边界：见 [正式前端实施指针](domains/maxwell/refs/evolve-workspace-implementation-20261015.md)，浏览器草稿和技术提交验证不替代真实运行。

- 2026-10-16 EVOLVE 汇总未知语义、聚合口径与图表/表格/证据基线联动：见 [正式前端实施指针](domains/maxwell/refs/evolve-workspace-implementation-20261015.md)，真实异常记录与数值组件测试分别核验。

- 2026-10-16 EVOLVE 全目录跨筛选比较、冻结口径明细与多指标完整历史：见 [正式前端实施指针](domains/maxwell/refs/evolve-workspace-implementation-20261015.md)，表格页、历史页与逐题证据各自有界读取并保留同一上下文，附宽窄屏往返尺寸观察验证。

- 2026-10-16：[整改待定与复验范围](domains/sandai-data-smith/pitfalls/sandeval-correction-defer-reinspection.md) 补充单题完整范围、待定/本地草稿/正式回交/派回分层及独立只读验收指针。

- 2026-10-16：Nextplay 十题执行拒绝的 ACK 历史日志、实际接口定位及 Card 检查边界，见[十题验收入口](domains/maxwell/refs/evolve-nextplay-ten-case-acceptance-20261015.md)。

- [质检转交失败后的任务占用](domains/sandai-data-smith/pitfalls/sandeval-work-handoff-unsettled-occupancy.md) — 2026-10-21：转交失败占用、原生结案、分组读取超时及 SQL/真实会话取证；补充会话控制命令过早冻结与无关后继组读取的修复候选、同批次只读对照和独立验收指针。

- 2026-10-16：[自动复验派回验收](domains/sandai-data-smith/refs/sandeval-auto-reinspection-verification.md) 补充内部执行状态计数与真实后继派单分层、触发节奏和完成时间边界；原始计数已在现场报告更正。

- 2026-10-16 EVOLVE 按原型替换旧布局：顶部五分类、连续趋势/记录、候选检查器、共享比较与操作抽屉；见 [正式前端实施指针](domains/maxwell/refs/evolve-workspace-implementation-20261015.md)，替代此前内嵌表单/固定分栏描述，保留冻结身份和恢复边界。

- 2026-10-16：[质检转交占用](domains/sandai-data-smith/pitfalls/sandeval-work-handoff-unsettled-occupancy.md#2026-10-16-经授权的原事务结案) 补充明确授权后的原生 rolled_back 结案、冻结计划、跨 Pod 独立核验及恢复与实际转交的区别。

- [空间复验遗漏更早 Sand 代改](domains/sandai-data-smith/pitfalls/sandeval-space-reinspection-older-sand-amendment-gap.md) — 2026-10-16：两轮 Sand 退回、汇总换版后只接最近轮次；真实基线、双 Pod 只读候选、受校验继承修复 main PR #2504、测试 PR #2503 与生产未发布边界指针。

- 2026-10-16 [EVOLVE 成熟产品交互研究](domains/maxwell/refs/evolve-layout-research-20261016.md) — LangSmith/Opik 的工作范围、比较调查与优化任务组织；当前差距、原型状态缺口和调整依据；含工作区/资产分组、评分配置、候选工作区、历史证据阅读、记录业务身份、比较身份与阅读范围及新版优先的验收入口。

- [复验历史优先级与重试冻结](domains/sandai-data-smith/pitfalls/sandeval-reinspection-history-priority-retry.md) — 2026-10-16：固定种子与可变历史输入、公开退回/后台恢复保护与安排复验延迟重试的入口差异、必入样与范围豁免分别核验的审查指针。

- 2026-10-16：[单题抽样与原题号](domains/sandai-data-smith/pitfalls/sandeval-two-stage-sampling-scope.md#2026-10-16-单题抽样显示原第-2-题) — 核对冻结应检集合、实际批次比例和原题号；只抽中题目二、整批仍有两题的双 Pod 只读核查入口。

- [整改冻结分区与当前作者批次重叠](domains/sandai-data-smith/pitfalls/sandeval-remediation-frozen-overlap-same-scope-version.md) — 2026-10-16：范围版本匹配仍可能同时选中原整改分区和新作者批次；完整性缺项与重复分开，双 Pod 只读单案、PR #2510 及 2026-10-19 独立正式代改归属要求精确成员子集修复及统一 main PR #2603 留报告指针。

- [整改转交后历史标注的提交误报](domains/sandai-data-smith/pitfalls/sandeval-transferred-legacy-batch-submit-qc-mismatch.md) — 2026-10-16：个人 legacy 批次、普通 wave 送审范围与整改历史回执的区别；先证实已交整改和后继复验，再解释普通提交 404。 2026-11-03 补充[已进质检的卡普通转派后仍显示待提交](domains/sandai-data-smith/pitfalls/sandeval-transferred-legacy-batch-submit-qc-mismatch.md#2026-11-03-已进质检的卡普通转派后仍显示待提交)。 同日补充两批最新版复验的独立验收，以及已停原轮的转交与自审限制。 另补普通作答写入放行与整批送审拦截的门禁差异。 2026-11-04 补充[历史批次整改显示范围暂不可用](domains/sandai-data-smith/pitfalls/sandeval-transferred-legacy-batch-submit-qc-mismatch.md#2026-11-04-历史批次整改显示范围暂不可用)的持有人校验与只读取证入口。 同日补充[精确归还原整改题卡](domains/sandai-data-smith/pitfalls/sandeval-transferred-legacy-batch-submit-qc-mismatch.md#2026-11-04-精确归还原整改题卡)的数量误选边界与独立验收。
- 2026-10-16：[石东亮整改转交占用](domains/sandai-data-smith/pitfalls/sandeval-work-handoff-unsettled-occupancy.md#2026-10-16-石东亮整改转交的独立实例) — 区分同类不同任务、原请求延后结束；经本单独立授权和冻结计划结案，保留七卡责任与审计，附恢复报告和长期修复入口。

- 2026-10-16：[整改冻结分区与当前作者批次重叠](domains/sandai-data-smith/pitfalls/sandeval-remediation-frozen-overlap-same-scope-version.md) 补充合并发布后的正式整包、负责人可提交动作与尚未正式交接Sand的分层核验指针。

- Benchmark 范围内的记录命名、真实 targetRef 筛选与局部读取范围：见 [EVOLVE 交互设计指针](domains/maxwell/refs/evolve-layout-research-20261016.md) 的 2026-10-16 追加记录。

- 2026-10-16 用例表单的未完成数值/字段恢复与导入输入完整性边界：见 [EVOLVE 交互设计指针](domains/maxwell/refs/evolve-layout-research-20261016.md)。

- 2026-10-16 被测对象、评分方法与服务连接的新版分工提案及 PR #358 吸收边界：见 [EVOLVE 交互设计指针](domains/maxwell/refs/evolve-layout-research-20261016.md)。

- 2026-10-16 用户澄清指标内直接配置 LLM Judge Prompt、执行连接唯一归属和外部评分服务分离：见 [EVOLVE 交互设计指针](domains/maxwell/refs/evolve-layout-research-20261016.md)，附竞品事实、当前契约缺口与局部实装验收。

- 2026-10-16：[EVOLVE 指标与评估器最新澄清](domains/maxwell/refs/evolve-layout-research-20261016.md#2026-10-16评估器实例指标集与证据范围) — 方法能力、评估器配置、指标集和 Benchmark 证据范围；旧指标内 calculation 草案取代与未批准边界。

- 2026-10-16：[EVOLVE Case 关联与 Benchmark 指标推导](domains/maxwell/refs/evolve-layout-research-20261016.md#2026-10-16由-case-关联推导-benchmark-指标) — 指标集作为可选复用工具；统一关联视图、冻结版本及已批准清单的实施边界。

- [人工退回后的通过状态与转交断点](domains/sandai-data-smith/pitfalls/sandeval-manual-return-passed-status-handoff-gap.md) — 2026-10-23：默认待复验摘要不证明新轮次就绪；资格预检、原责任优先、验收和派检权限边界、冻结请求恢复与独立本人待办验收，附原单证据、恢复报告及 PR #2522 / #2781。

- 2026-10-16：[EVOLVE 独立关联与版本演进](domains/maxwell/refs/evolve-layout-research-20261016.md#2026-10-16独立关联与资产版本演进) — Case/指标双向解耦；Benchmark、Case、指标各自更新；历史快照、版本采用与已取代方案边界。

- [Sand Eval 重抽范围与原意见可见性](domains/sandai-data-smith/pitfalls/sandeval-resampling-upstream-note-visibility.md) — 冻结样本与意见关联、跨关卡必抽、分享链接权限及 root 查看身份的独立核验（2026-10-16）。

- 2026-10-16：[EVOLVE 评分资产发布与契约生成核验](domains/maxwell/refs/evolve-layout-research-20261016.md#2026-10-16评分资产发布与生成契约核验) — 原子发布、未知响应保留版本、CAS 与目录边界及生成器核验指针。

- 2026-10-16：[历史整改授权版本失配](domains/sandai-data-smith/pitfalls/sandeval-repeated-correction-ancestor-blocker.md#联合历史整改单时触发旧祖先授权2026-10-16) 补充主单门禁通过但联合历史子单失败、旧/新精确许可与滚动更新后独立只读核验；具体证据见刘钬本批报告。

- 2026-10-16：[EVOLVE Benchmark 历史编辑与版本比较](domains/maxwell/refs/evolve-layout-research-20261016.md#2026-10-16benchmark-历史版本编辑与比较) — 内容来源与并发保存基准分离、精确版本跳转及目录不可读边界；附前端检查和浏览器证据入口。

- 2026-10-16：[联合历史整改授权](domains/sandai-data-smith/pitfalls/sandeval-repeated-correction-ancestor-blocker.md#2026-10-16-明示批准后的三条版本恢复) 补充明示批准后的刘钬三行版本恢复、完整正文/判断保留、不可变审计与跨副本独立验收；本人真实提交仍单独核验。

- [Sand 整包自查退回与离职交接](domains/sandai-data-smith/refs/sandeval-package-self-check-return-and-offboarding.md) — 2026-10-17：实现 PR #2566 与用户要求回退的 #2577；整包操作记录、SLS 完整覆盖及旧单批接口/普通 CAS 的锁回归核验入口，合并和生产发布独立核对。

- 2026-10-16：[EVOLVE 独立版本保存恢复](domains/maxwell/refs/evolve-layout-research-20261016.md#2026-10-16独立版本的未知保存结果) — 后续拒绝不能解除首次未知保存的版本锁，保留各资产精确版本及同操作恢复证据。

- 2026-10-16：[EVOLVE 单一 LLM Rubric 与 Prompt 配置](domains/maxwell/refs/evolve-layout-research-20261016.md#2026-10-16单一-llm-rubric-与可编辑-prompt) — 底层方法与业务评估器版本分工，独立输出指标及配置检查/真实试评的验收边界。

- 2026-10-17：[EVOLVE 正式评估器创建流程](domains/maxwell/refs/evolve-layout-research-20261016.md#2026-10-17直接落地正式评估器创建流程) — 空白/模板统一入口，精确指标与分类编辑；含持久试评、模型冻结、未知执行恢复、材料选择范围一致性及未完成输入的统一提交边界，正式页面、受控测试与真实服务分别验收。

- 2026-10-17：[EVOLVE 指标集精确组合与跨页编辑](domains/maxwell/refs/evolve-layout-research-20261016.md#2026-10-17指标集精确组合与跨页编辑) — 正式管理入口、明确版本采用、草稿往返与真实服务验收边界；独立关联授权以当前清单为准。

- 2026-10-17：[EVOLVE 资产编辑抽屉与保留关闭](domains/maxwell/refs/evolve-layout-research-20261016.md#2026-10-17资产编辑抽屉与保留关闭) — 长编辑的固定操作栏、独立滚动、关闭保留与明确放弃；历史修订恢复、目录往返及真实服务验收边界。

- 2026-10-17：[EVOLVE 独立指标编辑与评估器采用](domains/maxwell/refs/evolve-layout-research-20261016.md#2026-10-17独立指标编辑与评估器采用) — 目录进入新版评估器、精确修订与批量上限、类型汇总一致性、保留草稿和返回上下文；含真实服务未验收边界。

- 2026-10-17：[EVOLVE 评分资产导航与方法用途](domains/maxwell/refs/evolve-layout-research-20261016.md#2026-10-17评分资产导航与方法用途) — 日常资产与底层能力分层、精确版本入口、草稿及返回上下文；实际服务未完成发布/试评的验收边界。

- 2026-10-17：[EVOLVE Benchmark 编辑抽屉](domains/maxwell/refs/evolve-layout-research-20261016.md#2026-10-17benchmark-编辑抽屉与运行规则输入) — 运行规则原始输入、关闭恢复、资产管理返回及真实服务验收边界。

- 2026-10-17：[EVOLVE Benchmark 目录与冻结入口](domains/maxwell/refs/evolve-layout-research-20261016.md#2026-10-17benchmark-目录的业务名称与冻结入口) — 当前页名称、真实目标筛选、长名称密度和任务往返；含历史内容读取及目录能力限制。

- 2026-10-17：[EVOLVE 冻结内容读取与分页返回](domains/maxwell/refs/evolve-layout-research-20261016.md#2026-10-17冻结内容读取的错误边界与分页返回) — 安全错误分类、内容身份校验、分页上下文及完整反查与真实服务验收边界。

- 2026-10-17：[EVOLVE 候选验证与证据往返](domains/maxwell/refs/evolve-layout-research-20261016.md#2026-10-17候选验证抽屉与证据往返) — 基线选择、固定操作、布局返回与浮层层级；明确真实读取和运行验收边界。

- 2026-10-17：[EVOLVE 重新评分连续工作面](domains/maxwell/refs/evolve-layout-research-20261016.md#2026-10-17重新评分的连续工作面) — 固定操作、证据往返、分页身份与参数保留；区分真实读取和提交测试。

- 2026-10-17：[EVOLVE 主线交付与性能验收](domains/maxwell/refs/evolve-layout-research-20261016.md#2026-10-17主线交付独立关系授权与性能验收) — 独立 Case—指标关系清单获批，按关联/Benchmark/运行主线交付；记录接口与页面性能，区分局部验证和完整闭环。

- 2026-10-17：[EVOLVE 独立关系精确来源与批量读取](domains/maxwell/refs/evolve-layout-research-20261016.md#2026-10-17独立关系的精确来源与批量读取) — 指标集输出身份校验、独立关系回执及批量读取证据；实现与真实服务验收分开。

- [整改封存缺凭证与待定后的批次接续](domains/sandai-data-smith/pitfalls/sandeval-correction-evidence-and-deferred-lineage.md) — 2026-10-17：原始 intent、半完成正式版本、责任占用与最新答案保护；合法待定排除、多轮成员谱系及负责人详情误报；补充原生续跑、未知写入结果回读与主线发布证据入口。

- [Sand 当前不合格但验收通过的审计](domains/sandai-data-smith/refs/sandeval-rejected-accepted-history-audit.md) — 2026-10-17：排除历史整改，核对当前送审/复验、批次验收、退回链及逐题明细；含下游落库证据边界。

- 2026-10-17：A2A 协议与 Case 目标续行的区别、原 Nextplay 的 Ask User 输入与完成即结束行为，见 [内部执行分流与续答职责复核](domains/maxwell/pitfalls/evolve-native-routing-vs-candidate-runner.md#2026-10-17-a2a-与原续答实现的职责复核)；该段保留设计时点；同日获准后的有限续行本地实施、公开上下文、独立预算和派发回执边界见该页后续小节，尚未发布。 同页另补目标续行审查与本地修复指针，核对未知/已接收派发的清理、取消归档、真实 Provider 目录往返、JSON 缓冲区隔离及大文件观测边界；配套 PR 入口为 Maxwell #361 / Nextplay Eval #22，当前状态以远端为准；独立调用兼容核对区分旧 Case 默认行为与异常资源保留。

- [退回质检的版本占用与重复请求冲突](domains/sandai-data-smith/pitfalls/sandeval-manual-return-version-claim-conflict.md) — 2026-10-17：原退回已保存但后继重检缺失、报告版本唯一占用与新请求指纹、原单续办及截图请求体缺失时的归因边界。

- 2026-10-17：[退回版本占用与恢复](domains/sandai-data-smith/pitfalls/sandeval-manual-return-version-claim-conflict.md#2026-10-17-明确授权后的原单续办) 补充本单明确授权、原请求显式 apply、跨副本独立验收及 main PR #2575；个案恢复和代码发布分开核验。

- [标注员历史整改通过与当前 Sand 退回](domains/sandai-data-smith/pitfalls/sandeval-annotator-historical-correction-status.md) — 2026-10-17：个人空间整改闭环、Sand 退回负责人和实际复验分开核验；逐题已保存备注、浏览器草稿及整批退回原因的只读证据入口。

- [Sand Eval 整包退回事务与提交锁等待取证](domains/sandai-data-smith/refs/sandeval-package-transition-lock-regression-20261017.md) — 2026-10-17：先查卡顿时间，再对齐部署、五分钟 BE 锁错误、跨表 CAS 与显式退回事务；PR #2566 引入位置、持锁链和全站读取延迟的归因边界；补充实验事务官方机制、持久执行准入修复建议及真实并发验收要求。

- [Sand Eval 已保存最新版与本人浏览器显示](domains/sandai-data-smith/pitfalls/sandeval-saved-version-vs-browser-display.md) — 2026-10-17：送审原引用、代改实际正文、执行回执、原生双接口与本机草稿分别取证；浏览器登录和个案归因的验收边界。

- [复验命令的接收、发布与关闭恢复屏障](domains/sandai-data-smith/pitfalls/sandeval-reinspection-command-recovery-barriers.md) — 2026-10-17：退回与提交整体审查、逐语句故障前缀、PR #2590 修复复审、仲裁发布屏障与重检恢复队列；代码发布与历史卡单恢复分开核验。

- [跨请求同范围首送分叉](domains/sandai-data-smith/pitfalls/sandeval-cross-request-first-submission-race.md) — 2026-10-17：不同请求号、后台续跑与前台新分配交叠；按 SQL 指纹证明检查/INSERT 窗口，双任务同一质检员及 FakeUOW 全局锁的验收缺口；只读根因取证指针。

- 2026-10-17：[跨请求同范围首送分叉](domains/sandai-data-smith/pitfalls/sandeval-cross-request-first-submission-race.md) 补充明确授权后的空白重复分支归档、连接中断后独立验收及根因修复 PR #2594 指针。

- 2026-10-17：[跨请求同范围首送分叉](domains/sandai-data-smith/pitfalls/sandeval-cross-request-first-submission-race.md) 补充新 ledger 与既有整改恢复的兼容、归档续跑额外引用及同原单进度重放审查，实际方法故障复现见审查记录。

- 2026-10-18：[跨请求同范围首送分叉](domains/sandai-data-smith/pitfalls/sandeval-cross-request-first-submission-race.md#2026-10-18-占用接续与恢复协议) 补充审计式 ledger 接续、严格归档前缀、停写边界与同原单进度保留；修复与 CI 状态沿交付记录刷新。

- 2026-10-18：[持久占用的性能审查入口](domains/sandai-data-smith/pitfalls/sandeval-cross-request-first-submission-race.md#2026-10-18-持久占用的性能审查入口) — 区分额外串行 SQL、同任务 CAS 热点、历史 JSON 增长与低频管理员表锁；静态调用统计不冒充延迟实测。

- 2026-10-18：[按业务键拆分占用与发布内守卫](domains/sandai-data-smith/pitfalls/sandeval-cross-request-first-submission-race.md#2026-10-18-按业务键拆分占用与发布内守卫) — 严格单语句整组占用、未知结果复用原键、父 INSERT 的归属/范围校验，以及自动提交归档维护与表锁维护模式的不同边界。

- 2026-10-18：[Benchmark 内嵌评分可见性](domains/maxwell/pitfalls/evolve-inline-metrics-catalog-visibility.md) — 独立目录为空不等于没有评分定义；冻结 Case 有效绑定、外部方法和结果分开核对。

- 2026-10-18：[EVOLVE 试评替换与保存上下文](domains/maxwell/pitfalls/evolve-drawer-overflow.md#2026-10-18试评替换前的草稿检查点) — 存储失败保留旧结果、未知请求身份及抽屉保存回调的当前上下文；实现与验收边界查正式记录。

- 2026-10-18：[Benchmark 组成采用与历史来源](domains/maxwell/refs/evolve-layout-research-20261016.md#2026-10-18benchmark-组成采用与历史来源) — 采用失败的同源重试、明确保留、组成来源与保存基准分离，以及请求去重的代码与回归指针。

- 2026-10-18：[Benchmark 外部评分展示与旧入口收敛](domains/maxwell/refs/evolve-benchmark-scoring-display-20261018.md) — 冻结有效规则、外部服务声明与独立资产分工；代码、三方向初稿和验证边界入口。

- 2026-10-18：[Benchmark B 方向实施](domains/maxwell/refs/evolve-benchmark-scoring-display-20261018.md#b-方向的阅读连续性) — 0/1/多次阅读、冻结备注与实际版本分离、慢读取与轮询连续性；附真实只读页面证据边界。

- 2026-10-18：[EVOLVE 新布局收敛](domains/maxwell/refs/evolve-layout-unification-20261018.md) — 保持五类框架，目录扫读与按需规则、选择后批量操作、单页控件收起及窄屏阅读的源码与验收指针；附原始判定、指标自然排序、外部声明优先与轻量筛选的本地实施边界。

- 2026-10-18：[双轮零分与自动交互复核](domains/maxwell/pitfalls/evolve-native-routing-vs-candidate-runner.md#2026-10-18-双轮零分与普通消息确认复核) — 普通文本确认与原生AskUser的接续差异、冻结目标策略未启用及SYSTEM媒体阶段冲突；当前原件与页面诊断入口。

- 2026-10-18：[精确整改链接与历史卡单复核](domains/sandai-data-smith/pitfalls/sandeval-reinspection-command-recovery-barriers.md#2026-10-18-精确整改链接补齐与历史卡单复核) — 补齐截图对象对应、逐条核对同原命令占用；代码接续保护与历史单据恢复分别验收。

- 2026-10-18：[整改冻结分区与当前作者批次重叠](domains/sandai-data-smith/pitfalls/sandeval-remediation-frozen-overlap-same-scope-version.md) 补充分配弹窗、普通作者计数与正式冻结题目范围的区别，以及前置通过仍需实际下发回执的只读核验指针。

- 2026-10-18：[原单恢复与凭证过期续办](domains/sandai-data-smith/pitfalls/sandeval-reinspection-command-recovery-barriers.md#2026-10-18-明确授权后的原单恢复与凭证过期续办) — 明确授权后的原生恢复、220秒后台耗时与两分钟凭证、历史答案重验边界及修复PR #2599指针。

- 2026-10-19：[EVOLVE 目录投影与外部评分采用](domains/maxwell/pitfalls/evolve-catalog-projection-and-external-adoption.md) — 逻辑对象归并及路径故障展示、原子采用与未知写恢复、目录归档、嵌套阅读及独立限时取消/未启动任务终态；统一 main PR #367 与验收指针。

- 2026-10-19：[整改分区展示与实际抽样](domains/sandai-data-smith/pitfalls/sandeval-remediation-frozen-overlap-same-scope-version.md) — 版本集合相等仍可能跳过冻结成员计数投影；冗余来源待分配误标、预估计数与实际逐题下发分别核验。

- 2026-10-19：[整改分配投影修复](domains/sandai-data-smith/pitfalls/sandeval-remediation-frozen-overlap-same-scope-version.md) — 列表、首开与只选一批确认统一冻结分区，补齐局部来源后严格证明完整性；PR #2607 与review/CI交付入口。

- 2026-10-19：[后续版本提示与本轮正式代改](domains/sandai-data-smith/pitfalls/sandeval-saved-version-vs-browser-display.md#2026-10-19-后续版本提示与本轮正式代改) — 区分本轮前已纳入的答案、同轮正式代改与原设备旧提示；当前双接口和未决页面证据入口。

- 2026-10-19：[截图题号校准与跨批次代改](domains/sandai-data-smith/pitfalls/sandeval-saved-version-vs-browser-display.md#2026-10-19-截图题号校准与跨批次正式代改) — 链接第1题不能外推截图第3题；按工作项追踪其它送审正式代改，区分原快照重检与整改重交换版。

- 2026-11-04：[Sand 整批退回中的冻结题是否需要整改](domains/sandai-data-smith/pitfalls/sandeval-saved-version-vs-browser-display.md#2026-11-04-sand-整批退回中的冻结题是否需要整改) — 同卡跨批次按工作项对照 Sand 逐题意见，分开核验单题整改、版本冻结、验收后回交及 Sand 派检的原整包范围证明、无关批次扩张、新旧回执兼容、单案版本授权、预检写入准入，以及实际待办与封存代改版本核对。

- 2026-10-19：[跨人员批次的质检复发预防](domains/sandai-data-smith/pitfalls/sandeval-saved-version-vs-browser-display.md#2026-10-19-复发预防边界) — 人员scope占用与稳定工作项责任唯一性区分；转派接续、换版判断绑定和历史冲突验收；派检发布与快照保存分开，方案及动态验收沿 PR #2613 核验。

- 2026-10-19：[Claude 本机聊天加密归档与清理](global/refs/claude-history-encrypted-archive-20261019.md) — 用户选择公开仓库内仅保存加密分卷，恢复密钥外置；本地会话与普通 Chat 缓存的范围、校验和清理回执入口。

- [Sand Eval 列表摘要与详情实时状态](domains/sandai-data-smith/pitfalls/sandeval-inspector-summary-vs-live-status.md) — 状态待确认不是人工确认节点；核对摘要发布、任务版本与实时复验状态；同类型调度公平、持续变更重新排队、隐藏历史计数减负与通知去重，PR #2616 的容量及验收边界（2026-10-19）。

- 2026-10-19：[Sand Eval 数据包终止隔离与验收](domains/sandai-data-smith/refs/sandeval-package-termination-validation.md) — 原生表形状、富文本交互、独立会话容量与多包长间隔登记、未知结果对账、主任务统计与有效交付范围、临时会话撤销、生产迁移、独立生成 Worker 发布、持久占用增长、观测时间窗连续性及入口配置 CI 口径核验入口。

- 2026-10-19：[部分转派包详情与摘要的范围不一致](domains/sandai-data-smith/pitfalls/sandeval-partial-reassignment-package-completeness-gap.md) — 原始成员重复与真实缺题分开；已验收包的受控交接、正式回执与跨副本 Sand 可分配读回，以及后台分区统计修复入口。

- 2026-10-19：数据包终止复审的业务拒绝、发布回执恢复和旧交付清单重建检查，见 [隔离验收入口](domains/sandai-data-smith/refs/sandeval-package-termination-validation.md#2026-10-19复审时补查失败与恢复路径)。

- 2026-10-19：[复验合并上线后的逐案验收](domains/sandai-data-smith/pitfalls/sandeval-saved-version-vs-browser-display.md#2026-10-19-上线验收与历史任务接续) — 部署、历史后继、真实负责人预览与实际确认分开；直接整改只读核对入口补漏及 PR #2622。

- 2026-10-19：数据包终止复审修复与 main 入口核对、Leader 回执合同及容量对照边界，见 [验收入口](domains/sandai-data-smith/refs/sandeval-package-termination-validation.md#2026-10-19修复main-更新与容量证据边界)。

- 2026-10-20：[看板终止筛选与数据包终止的对象边界](domains/sandai-data-smith/pitfalls/sandeval-dashboard-package-termination-scope.md) — 主任务状态与执行包控制状态分别核对，列表/汇总范围及具体终止回执的证据边界。

- 2026-10-20：[看板终止统计的生产证据](domains/sandai-data-smith/pitfalls/sandeval-dashboard-package-termination-scope.md#2026-10-20-生产证据接续) — 按最近终止时间发现对象、对齐两次截图 GET、精确复现及只读排除差额，区分 stopping 与 terminated。

- 2026-10-20：[看板按数据包排除终止的实施入口](domains/sandai-data-smith/pitfalls/sandeval-dashboard-package-termination-scope.md#2026-10-20-包级排除的实施入口) — 用户确认后的代码/文档/合成回归、测试冲突及独立分支 Gate 指针；不等同部署或浏览器验收。

- 2026-10-20：[看板包级终止最终提交核对](domains/sandai-data-smith/pitfalls/sandeval-dashboard-package-termination-scope.md#2026-10-20-包级排除的实施入口) — 更新最终 head 的独立 Gate 指针，保留结算按钮等待竞态与测试集成冲突的验证边界。

- 2026-10-20：[看板终止筛选的默认关闭路径审查](domains/sandai-data-smith/pitfalls/sandeval-dashboard-package-termination-scope.md#2026-10-20-默认关闭路径的执行计划审查) — 原基线/新代码四份只读 Hologres EXPLAIN，默认路径共享批次集合扩大及计划/实测边界。

- 2026-10-20：[包级终止看板 main 发布与修复复核](domains/sandai-data-smith/pitfalls/sandeval-dashboard-package-termination-scope.md#2026-10-20-main-发布与修复复核) — 干净 main PR、最终 Gate、正常发布及生产验收回执入口，普通排序分页边界随最终提交复核。

- 2026-10-20：[终止管理搜索的状态范围](domains/sandai-data-smith/pitfalls/sandeval-dashboard-package-termination-scope.md#2026-10-20-终止管理搜索的状态范围) — 名称与管理状态同时筛选，默认正常会隐藏终止历史，空结果先核对状态。

- 2026-10-21：[独立 Sand 批次保存的分区依赖](domains/sandai-data-smith/pitfalls/sandeval-remediation-frozen-overlap-same-scope-version.md#2026-10-21-独立-sand-批次保存与全包分区依赖) — 未变来源普通批次与依赖合法整改漂移分开；并发首版占用、保存范围隔离和完整 Gate 联合审查入口。

- 2026-10-21：[pytest 分片下的同名模块冲突](disciplines/testing/pytest-module-basename-collision.md) — 两个具名路径共同收集复现、按职责重命名和最终分片 Gate 的验证边界。

- 2026-10-21：[EVOLVE 审阅对象与冻结身份](domains/maxwell/pitfalls/evolve-tuning-flexibility-review.md#审阅对象映射冻结身份与主线整合) — 对象/基线草稿映射、独立审阅、精确内容身份、新main配置兼容与恢复时钟的核验方法。

- 2026-10-21：[已交接整改子集执行隔离](domains/sandai-data-smith/pitfalls/sandeval-remediation-frozen-overlap-same-scope-version.md#2026-10-21-已交接整改子集的执行隔离) — 交接边界、精确代改归属和子集不得扩大；同包全部活动批次与未结责任联合验收。

- 2026-10-21：[Sand Eval 跨空间退回批次可见性](domains/sandai-data-smith/pitfalls/sandeval-cross-space-returned-list-visibility.md) — 候选准入早于业务筛选、真实身份核对、实时/摘要/计数一致性和停止轮次写保护。

- 2026-10-21：[Caption 半屏抖动根因](domains/sandai-data-smith/refs/sandeval-caption-review-scroll.md#2026-10-21-半屏抖动的临界布局循环) — max-height、自动滚动条占宽和视频等比高度形成的临界循环；真实组件阈值扫描、撤销干预复现及非正文布局统计边界。

- 2026-10-21：[半屏抖动修复入口](domains/sandai-data-smith/refs/sandeval-caption-review-scroll.md#2026-10-21-修复与验证入口) — PR #2736、稳定滚动条占位的四行修复、非滚动题型排除和本机验证指针；发布状态沿 PR 查证。
- 2026-10-21：[JSON 持久准入与有效工具一致性](domains/maxwell/pitfalls/evolve-tuning-flexibility-review.md#json-持久准入与有效工具一致性) — 重复 Raw 传输和旧失效引用的定位入口。

- 2026-10-21：[调优调用意图与配置回读复查](domains/maxwell/pitfalls/evolve-tuning-flexibility-review.md#调用意图与真实配置回读的独立复查) — 模型调用前校验、真实宿主往返、别名冲突及零版本/约束状态的源码与验收边界指针。

- 2026-10-22：[委派质检责任再次退回的父链遗漏](domains/sandai-data-smith/pitfalls/sandeval-repeated-correction-ancestor-blocker.md#2026-10-22-委派质检责任在再次退回时遗漏) — 正式委派父执行与已完成答案整改的共用证明、单案恢复、修复兼容、PR/Gate及测试分支冲突边界指针。

- 2026-10-22：[已关闭父责任的历史查询与正式提交](domains/sandai-data-smith/pitfalls/sandeval-repeated-correction-ancestor-blocker.md#2026-10-22-已关闭父责任的历史查询与正式提交) — review发现的关闭后继承误报、严格默认状态门禁与main PR/审查/发布取证入口。

- 2026-10-22：[纸面整改批次归属与分配阻断](domains/sandai-data-smith/pitfalls/sandeval-remediation-frozen-overlap-same-scope-version.md) — 待定精确移出、多轮整改及并行代改归属、原生复验恢复、分配前工作项占用保护；个案状态与 Gate 仅存证据指针。

- [Sand Eval 2026-10-22 数据库压力取证](domains/sandai-data-smith/refs/sandeval-db-pressure-20261022.md) — 资源组内存、启动等待、既有摘要/修订扫描与本次新增调用的证据边界。

- 2026-10-22：[整改承接读取性能修复](domains/sandai-data-smith/refs/sandeval-db-pressure-20261022.md#2026-10-22-后续最小性能修复) — 先物化窄 lookup IDs、单次计算复用正式证明；PR #2767 与只读前后证据。

- 2026-10-22：[终止处理中全量恢复与历史登记](domains/sandai-data-smith/pitfalls/sandeval-termination-historical-writer-recovery.md) — 前次局部范围与新增终止区分、存量/当日异常分类、原生核销和独立管理列表验收指针。
- 2026-10-22：[终止屏障的只读准备边界](domains/sandai-data-smith/pitfalls/sandeval-termination-historical-writer-recovery.md#2026-10-22-只读准备过早登记执行器) — main PR #2773、读失败误登记与真实未知写入的区分及上线验收指针。
- 2026-10-22：[授权准备中的条件写入](domains/sandai-data-smith/pitfalls/sandeval-termination-historical-writer-recovery.md#2026-10-22-只读准备过早登记执行器) — #2774 补齐初始范围自动校准的独立终止屏障。

- 2026-10-23：[历史评分基线与异步接纳](domains/maxwell/pitfalls/evolve-historical-baseline-and-async-acceptance.md) 补充测量/执行来源分离、重评独立执行去重、事务准入与采纳同根因审查、长选项输入框可操作性；真实完成情况沿验收指针核对。

- 2026-10-23: [EVOLVE system-wide tuning](domains/maxwell/pitfalls/evolve-historical-baseline-and-async-acceptance.md#2026-10-23-system-wide-tuning-and-recovery-consistency): Agent/MCP/Skill scope, renewal consistency and visible score coverage.
- 2026-10-23：[转派批次误报待分配](domains/sandai-data-smith/pitfalls/sandeval-reassigned-batch-false-allocation-pending.md) — 稳定工作项准入、全部转出后人员范围消失、原链恢复预检、自动复验扫描公平、PR #2807 与摘要升级后单包重排和生产验收边界。

- 2026-10-24：[历史评分基线与异步接纳](domains/maxwell/pitfalls/evolve-historical-baseline-and-async-acceptance.md) 补充执行器默认来源、存储许可续接计数，以及有界Provider读取与即时撤权的核验方法。

- 2026-10-24：[历史评分基线与异步接纳](domains/maxwell/pitfalls/evolve-historical-baseline-and-async-acceptance.md) 增补子Work趋势复用精确读取、轮询选择隔离与重评分计数边界。

- 2026-10-24：[EVOLVE 事务故障测试的真实触达](domains/maxwell/pitfalls/evolve-historical-baseline-and-async-acceptance.md#2026-10-24-事务故障测试的真实触达) — 内部证明缺失造成的负例假通过、真实 COPY 错误封装及回滚回读边界。

- 2026-10-24：[EVOLVE 人工答复与候选原件恢复](domains/maxwell/pitfalls/evolve-historical-baseline-and-async-acceptance.md#2026-10-24-人工答复后的会话恢复与候选原件复核) — waiting 续接、终态正文补读、微秒顺序与候选说明/真实资源差异核对。

- 2026-10-24：[EVOLVE 参数恢复与交互观测终点](domains/maxwell/pitfalls/evolve-historical-baseline-and-async-acceptance.md#2026-10-24-参数错误分类与固定脚本的交互终点) — 可修正参数错误与 Provider 错误分开，固定脚本提问证据、测量完成和清理终态分别核对。

- 2026-10-24：[EVOLVE 目录、正式基线与派发回执](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-24-目录投影正式基线与派发身份) — 共享HTTP/MCP返回形态、对话任务基线提前失败和SDK持久化接线的源码/验收指针。

- 2026-10-24：[登录草稿恢复与代登录联合验收](domains/sandai-data-smith/pitfalls/sandeval-session-recovery-impersonation.md) — 授权切回、顺序草稿、冲突副本和意见保留的复查入口。

- 2026-10-25：[EVOLVE 混合测量与会话时序](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-25-混合测量范围与会话事件时序) — 正式验收按实际范围取证，普通测量不误阻断；持久卡片真实时间与趋势定位的回归入口。
- 2026-10-25：[历史基线复用与统计恢复](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-25-历史基线复用与最后一次统计失败) — 运行验收策略与评分身份分离；终态最后统计失败的独立重试与权限边界。

- 2026-10-25：[工具密集会话首屏恢复](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-25-工具密集会话的首屏恢复) — 有界消息补读、事件游标保留与上下文压缩等待分层取证。
- 2026-10-25：[EVOLVE 摘要与资源续读恢复](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-25-摘要投影恢复与资源续读) — 版本化摘要检查点、精确字节游标及可修正参数错误；自然与技术验证边界。

- 2026-10-25：[EVOLVE 授权调整与实时进度分离](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-25-授权调整与实时进度分离) — 授权身份与动态用量、短凭证、持久工具目录及StrictMode确认恢复分别核验。

- 2026-10-25：[EVOLVE 部分证据与依赖恢复](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-25部分证据恢复与权限依赖超时) — 子集重评不等于完整独立执行；权限502的数据库与装饰依赖、回环转发恢复和有界超时验证边界。

- 2026-10-25：[整包退回待恢复与历史未知写入](domains/sandai-data-smith/pitfalls/sandeval-package-return-uncertain-writer.md) — 区分轮次协调记录、历史异常占用与正式退回决定；恢复前核对结果及 SQL 排空，个案证据只存指针。

- 2026-10-26：[整包退回单条恢复的最终验收](domains/sandai-data-smith/pitfalls/sandeval-package-return-uncertain-writer.md#2026-10-26-明确授权后的单条恢复) — 核销与退回完成分开确认，同请求后台接续、历史保全和真实角色读接口验收指针。
- 2026-10-26：[独立 A2A CLI 证据采集接线](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-26独立-cli-与服务执行的证据采集接线) — 多阶段持久化事件、精确工具正文补采、清理前归档及真实验收指针。

- 2026-10-26：[EVOLVE 证据采集与模型拒绝的分层定位](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-26证据修复成功不等于目标执行成功) — 原生错误码、恢复语义、部分评分及禁止以重复派发掩盖失败的边界。

- 2026-10-26：[EVOLVE 部分评分的样本范围展示](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-26指标有效样本与整轮完整性分开展示) — 指标4/4与整轮5题分别呈现，异常不计零分，历史与新投影一致。

- 2026-10-26：[EVOLVE 共同样本与独立聚合](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-26共同样本数量不等于配对聚合值) — overlap数量不代表均值已重算，覆盖不同与耗时幸存者偏差须在自然解释中核验。

- 2026-10-26：[EVOLVE 成功耗时与单位解释](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-26成功耗时的比较覆盖与单位解释) — 部分成功样本不自动形成P95提速结论，单位、基线选取与自然解释分别验收。

- 2026-10-26：[EVOLVE 正式基线与历史对照选择](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-26任务绑定基线与本次历史对照分开) — 正式绑定不替代用户的日期、版本和评分覆盖条件，既有只读比较不要求重绑或重跑。

- 2026-10-26：[EVOLVE 运行目录身份表达](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-26运行身份应在目录中直接表达) — 由现存候选/来源字段分类，重评来源优先，元数据生效与自然选择分开验收。

- 2026-10-26：[评测比较读取失败的恢复原因](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-26比较读取失败需要保留可操作原因) — 安全错误映射、分页原因展示和鉴权延迟修复的不同验证边界。

- 2026-10-26：[EVOLVE 明确引用与自动选择分别验收](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-26明确引用和自动选择应分别验收) — 来源目录身份、固定版本复制与自然比较结论的分层核对。

- 2026-10-26: [EVOLVE connection acquisition diagnostics](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md) - Separate cold connect, driver health check, SQL and HTTP latency; instrumentation is not a performance fix.

- 2026-10-26: [Full-detail authorization dependencies](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-26-full-detail-authorization-dependencies) - Separate permission checks from serial detail decorations and verify actual runtime tracing.

- 2026-10-26: [Bounded Business detail counts](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-26-bounded-independent-detail-counts) - Two batches, cancellation and no partial response; original timeout/runtime verification.

- 2026-10-26：[EVOLVE 工具说明生效与自然选择](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-26-工具说明生效与自然选择分开验收) — 分别核对远端定义、持久化目录、实际模型请求与未引导历史选择，避免提示词修改假验收。

- 2026-10-26：[EVOLVE 自然选择稳定性与说明层次](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-26-自然选择稳定性与说明层次) — 目录覆盖、实际提示消费、历史选择与可读表达分别验收，保留成功后的失败回退。

- 2026-10-26：[基线来源与历史选取验收](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-26-基线来源说明不能替代选取验证) — 绑定/配置回退、模型消费与实际选取、单轮覆盖与稳定性结论分开核验。

- 2026-10-26：[Skill 按需细则与自然场景分层](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-26-skill-细则按需加载与自然场景分层) — 参数帮助一致、参考文件真实可读、明确条件与模糊条件分别验收。

- 2026-10-26：[EVOLVE 证据检索与历史投影](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-26-检索覆盖与历史结果投影分别核对) — 字节有界检索、自然归因边界、精确历史汇总补建与原始评分不变证明。

- 2026-10-26：[EVOLVE 在途评测导航](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-26-流程历史关联与当前在途评测分开导航) — 历史关联不代表当前执行、无 Benchmark 临时选题导航及真实回读入口。

- 2026-10-26：[登录恢复弹窗与代登录期限](domains/sandai-data-smith/pitfalls/sandeval-session-recovery-impersonation.md#2026-10-26-会话有效期与弹窗归因) — Cookie、代登录与原登录到期封顶分别查证；48h 调整、完整 Gate 和自动发布沿 main PR #2870 核验。
- 2026-10-26：[EVOLVE 共同题增益与执行用量](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-26-共同题增益与执行用量分别核验) — 历史范围对齐、上一候选差值、根账目去重及合成与真实消费边界。

- 2026-10-26：[多阶段账单与工具指标](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-26-多阶段账单与工具指标的采集完整性) — 原生根账单去重、持久化工具轨迹覆盖、安装与真实入库分层核验。

- 2026-10-26：[来源分区与历史整改接续](domains/sandai-data-smith/pitfalls/sandeval-remediation-frozen-overlap-same-scope-version.md) — 显式父子范围、旧重复批次退休证明、Sand 分配部分成功与原单续办；main PR 和只读验证指针。

- 2026-10-26：[原分配续办与独立验收](domains/sandai-data-smith/pitfalls/sandeval-remediation-frozen-overlap-same-scope-version.md) — 冻结计划、分段续办、真实质检员待办与正文验证，以及命令入口写屏障的只读边界。
- 2026-10-26：[历史验收副本的证据依赖](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-26-历史验收副本必须保留证据依赖) — Run/Trial/评分之外还需原Attempt与CAS/Bundle，精确复制和哈希恢复不能替代或放宽权限校验。

- 2026-10-26：[模型审计的嵌套 JSON 脱敏](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-26-审计脱敏不得破坏嵌套证据-json) — 签名参数移除与转义闭合同时验证，审计副本不能替代实际模型请求。

- 2026-10-26：[独立候选评测的任务发现范围](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-26-独立候选评测必须能从原调优任务发现) — 子 Work 的真实指标存在但 Agent 目录漏项；候选归属、只读授权、分页和自然复验的查证入口。

- 2026-10-27：[不可完整比较与评分标准变化](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-27-不可完整比较不等于评分标准变化) — 通用比较否定状态不能替代缺测、超时或身份差异的具体原因，共同有效样本须同范围比较。

- 2026-10-27：[首阶段中断证据留存](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-27-首阶段中断没有完成轮次但仍有执行证据) — 已受理Run与完成Turn分开，真实采集回调必须纳入中断测试。

- 2026-10-27：[EVOLVE 比较授权回退](domains/maxwell/pitfalls/evolve-query-latency-and-tuning-visibility.md#2026-10-27-比较回退不能绕过候选读取拒绝) — 统一读取拒绝后旧回退重新放行的根因、撤权与冻结摘要红绿回归及二阶审查。
- 2026-10-27：[EVOLVE 独立诊断题与草稿真实性](domains/maxwell/pitfalls/evolve-diagnostic-draft-scope.md) — 新题范围、成绩归属、评分配置混用、非阻塞静态反馈及草稿正文/结构一致性的分层核查入口。

- 2026-10-27：[确认稿复用与诊断测量边界](domains/maxwell/pitfalls/evolve-tuning-flexibility-review.md#2026-10-27-确认稿物化后的复用与诊断测量边界) — 冻结资产来源冲突恢复、题内规则与总体测量登记、旧优化目标和新增诊断运行的分别验收。

- 2026-10-27：[私有可见题集与评分登记](domains/maxwell/pitfalls/evolve-diagnostic-draft-scope.md) — 精确成员授权、规则与测量分离、自然虚报的验收边界。

- 2026-10-27：[静态修复与判定语义](domains/maxwell/pitfalls/evolve-diagnostic-draft-scope.md) — 格式失败反馈、默认判定与公共指标合并的独立核验。

- 2026-10-27：[草稿反馈的实际送达](domains/maxwell/pitfalls/evolve-diagnostic-draft-scope.md) — 列表与单份读取一致性、日志预算误截断及真实模型消费核验。

- 2026-10-27：[组合评分事实与实际修复](domains/maxwell/pitfalls/evolve-diagnostic-draft-scope.md) — 同任务草稿组合预览、Provider 请求消费证据与仅改正文的误报核验。

- 2026-10-27：[外部评分配置与平台判定契约](domains/maxwell/pitfalls/evolve-diagnostic-draft-scope.md#2026-10-27外部评分配置与平台判定契约分层) — 区分方法模板、公共绑定及整题判定；实际消费与配置修复分别验收。

- 2026-10-27：[原质检员有权限但不在原空间](domains/sandai-data-smith/pitfalls/sandeval-manual-return-passed-status-handoff-gap.md#2026-10-27-账号仍有质检权限空间归属已改变) — 当前候选、供应商空间匹配、重检接手人选择与待验收分流；附只读现场证据。
- 2026-10-27：[运行参数实验与产物分层判定](domains/maxwell/pitfalls/evolve-diagnostic-draft-scope.md#2026-10-27运行参数实验与产物分层判定) — 原请求参数、独立恢复、结构修复与解释分别验收；已知用量不冒充完整成本。

- 2026-10-27：[EVOLVE 重复确认与恢复账目边界](domains/maxwell/pitfalls/evolve-diagnostic-draft-scope.md#2026-10-27重复审核相同内容与不可变来源) — 同内容新审核复用旧资产来源、原子确认围栏，以及模型流恢复和缺失账单的独立取证。

- 2026-10-27：[原生评分保存与准入一致性](domains/maxwell/pitfalls/evolve-diagnostic-draft-scope.md#2026-10-27原生评分的保存与运行准入必须一致) — 实际 Agent 人审稿不得被误要求编译记录；传统编译证明与实际测量校验分别保留。

- 2026-10-27：[后续复验轮次退回标注员中断](domains/sandai-data-smith/pitfalls/sandeval-manual-return-partial-write.md#2026-10-27-后续复验轮次仍关联祖先整改执行) — 冻结执行仍指向合法祖先组时的严格接续证明、原意图恢复与本人可编辑分层验收；main PR #2894 和只读证据入口。

- 2026-10-27：[独立诊断目标与执行授权](domains/maxwell/pitfalls/evolve-diagnostic-draft-scope.md#2026-10-27诊断目标冻结与执行授权不是同一状态) — 从 MCP 会话绑定入口定位非并发版本冲突；区分草稿冻结、单次人审与长期自动授权，权限调整须沿正式确认。

- 2026-10-27：[发布后旧推进恢复与队列窗口](domains/sandai-data-smith/pitfalls/sandeval-remediation-frozen-overlap-same-scope-version.md#2026-10-27-上线后旧推进未恢复与失败分配仍显示待处理) — 有效分区、历史失败分配、后台候选入队与整包交接分层验收；退避上限不等于端到端恢复时限。

- 2026-10-27：[原验收报告定向恢复](domains/sandai-data-smith/pitfalls/sandeval-remediation-frozen-overlap-same-scope-version.md#2026-10-27-上线后旧推进未恢复与失败分配仍显示待处理) — 完整原报告集合预检、哈希apply、原生包锁/CAS、跨实例成员和提交资格回读；拥有者CLI/PR #2902 与单包审计指针。
- 2026-10-27：[无续答对话的澄清采集](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-27-无续答对话的澄清也是可测量结果) — 输入结构一致性、目标未完成与采集完成分层、保留原评分及真实资源差异核验。

- 2026-10-27：[冻结质检批次的受控退回恢复](domains/sandai-data-smith/pitfalls/sandeval-frozen-batch-return-after-duplicate-defer.md#2026-10-27-明确授权后的单案恢复) — 精确差集与原生退回审计、独立整改工作台验收，以及同视频不同Caption来源的去重裁定边界。
- 2026-10-27：[EVOLVE 待审资源续改与订阅生命周期](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-27-冻结来源编辑与待审稿续改不是同一个操作) — 三方资源差异防回退、显式草稿来源契约边界，以及同Work重开时旧SSE重连失效的回归指针。

- 2026-10-27：[冻结批次待定退回的通用修复](domains/sandai-data-smith/pitfalls/sandeval-frozen-batch-return-after-duplicate-defer.md#2026-10-27-通用修复与复发边界) — 原任务义务与有效送审范围分离、负向保护回归及Gate/发布分层验收指针。

- 2026-10-27：[整改本机草稿读取失败的处理顺序](domains/sandai-data-smith/pitfalls/sandeval-session-recovery-impersonation.md#2026-10-27-整改清单的本机草稿读取失败) — 未保存标签与正式答案分开核对，先保全原设备记录再恢复或处理残留；截图不替代具体存储异常证据。

- 2026-10-27：[原设备不在现场的整改草稿交接](domains/sandai-data-smith/pitfalls/sandeval-session-recovery-impersonation.md#2026-10-27-原设备不在现场时的交接) — 限定两题的只读导出与正式保存回执分别核对，未执行原设备恢复；冻结批次退回修复main入口为PR #2916。

- 2026-10-27：[原设备草稿导出为空的诊断边界](domains/sandai-data-smith/pitfalls/sandeval-session-recovery-impersonation.md#2026-10-27-原设备导出为空的诊断边界) — 无记录不等于页面打开数据库成功，继续取具体错误，缺库立即中止创建；不清理空键。

- 2026-10-27：原设备整改草稿读取提示在保全两次空记录导出、确认数据库打开可达后，经用户普通刷新消失；证据和根因未知边界见[原设备导出诊断](domains/sandai-data-smith/pitfalls/sandeval-session-recovery-impersonation.md#2026-10-27-原设备导出为空的诊断边界)，恢复提示与正式送审分开验收。

- 2026-10-27：[冻结批次待定退回修复审查入口](domains/sandai-data-smith/pitfalls/sandeval-frozen-batch-return-after-duplicate-defer.md#2026-10-27-通用修复与复发边界) — main PR #2916的精确head人工审查与Codex回执指针，区分bot结果、正式批准、测试环境和生产发布。

- 2026-10-27：[错误恢复建议与能力说明一致性](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-27-错误恢复建议与能力说明需要同源核对) — 追源头错误到 Runtime action，核对新 schema 与启用 Skill 的旧约束，保存与实际消费分开验收。

- 2026-10-28：[EVOLVE 执行器参数恢复分类](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-28-执行器选择错误应与永久故障分开) — 可修正选择错误、权限前置、真实调用与自主多资源合并的分层验收。

- 2026-10-28：[历史父整改关闭后的单题读取阻塞](domains/sandai-data-smith/pitfalls/sandeval-repeated-correction-ancestor-blocker.md#2026-10-28-历史父责任再次整改关闭后单题修订链读取失败) — 任务授权、真实题序和单题修订链分层核验；旧冻结版本与后续正式关闭执行的连续证明；补充完整 SLS 请求链、失败刷新丢题目定位和双重版本校验修改边界。

- 2026-10-28：[EVOLVE 历史原文与多资源恢复](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-28-历史声明导航不能替代原文恢复) — 有界父版本导航、待审资源既有读取能力、工具与 Skill 同步，以及自主恢复的独立证据。

- 2026-10-28：[历史修订共享校验的影响范围](domains/sandai-data-smith/pitfalls/sandeval-repeated-correction-ancestor-blocker.md#2026-10-28-共享校验影响范围-review) — 只读解析进入写决策、答案显示与保存基线一致、不同关闭类型、前端错误重试与主动范围重置的边界。

- 2026-10-28 补充：[EVOLVE 候选资源声明与已存原件](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md)：读取状态、冻结引用校验、附件与候选分离及结构整理的规则保留。

- 2026-10-28：[候选内部编辑与外部应用分开准入](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-28-候选内部编辑与外部应用分开准入) — 本地冻结原件编辑解除执行器通道耦合，权限/完整性保留，真实 Adapter 应用与自然编辑分别验收。

- 2026-10-28：[复验换人后的冻结人员校验与单案恢复](domains/sandai-data-smith/pitfalls/sandeval-reinspection-original-reviewer-qualification.md) — 原生派单成功仍不可作答的原因、保留旧计划的新计划重绑及原生交接、跨副本验收与仅适用于未作答后继的边界。

- 2026-10-28：[API 压测专用身份与指标迁移](domains/sandai-platform/refs/performance-testing-entrypoints.md#2026-10-28-专用测试身份真实准入与原生指标迁移) — 准入与余额分离、模拟认证范围回滚、部署版本依赖及实际性能/采集可信度的验收入口。
- 2026-10-28：[显式草稿续改与冻结身份解耦](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-28-显式草稿续改不应重复要求冻结身份) — 保留所有原件授权、精确版本和旧来源失败关闭；自主保存与 A2A 应用、业务质量分层核验。

- 2026-10-28：[API 看板资源口径与图例](domains/sandai-platform/refs/performance-testing-entrypoints.md#2026-10-28-云看板资源分母与短图例) — 容器 CPU/内存限额、JVM 分层、legendFormat 与逐图实采验收入口。
- 2026-10-28：[EVOLVE 进度流静默恢复](domains/maxwell/pitfalls/evolve-runtime-payload-and-terminal-recovery.md#2026-10-28-进度流建立成功不代表持续有数据) — 心跳期限、取消与轮询恢复，区分真实停更、技术复现和自动更新验收。

- 2026-10-29：[负责人复验历史身份混写](domains/sandai-data-smith/pitfalls/sandeval-lead-reinspection-frozen-identity.md) — 历史作者与本轮负责人分离、新建修复不回填旧快照、空白活动计划的审计恢复、明确接收人的负责人接续及实际操作者原生重用验证。

- 2026-10-30：[监控历史会话扫描上限](domains/vidmuse/admin/pitfalls/monitoring-thread-scan-pagination-exhaustion.md) — 成功99页与失败100页对照、既有userId筛选兼容旧preset、Job owner证据误判及Admin PR #950修复入口；查询复审区分范围过滤、精确定位及回执丢失恢复。 精确筛选与创建幂等方案见 Maxwell #390 / Admin #950，含索引、跨层回放标记和发布顺序。 发布前置操作补充实际 Runtime→数据库定位、线上索引/执行计划回执及 dev/生产发布边界。 补充受控切换回执、保留入队的认领门禁、逐副本验收及真实事件恢复边界。 追加 music_analyzer 部署仓库缺少代码证据目录导致报告拒绝的独立根因。

- 2026-12-23 [模拟时钟与真实等待的隔离](disciplines/testing/mixed-clock-fixture-ordering.md) — Go 取消与清理次序、异步回执竞速，以及 Python 签名子进程等待引起的时间偏差与复验方法。 补充首个存储错误后的批次取消、零写尝试和并发计数反例（2026-12-30）。

- 2026-10-30：[候选菜单鼠标目标位移](domains/maxwell/pitfalls/evolve-candidate-menu-hover-scroll.md) — 超高选项与悬停滚动、键盘反证、预览裁剪及折叠/展开验证边界。

- 2026-10-30：[模型服务失败与质量边界](domains/maxwell/pitfalls/evolve-provider-failure-vs-quality.md) — 内外层403、封存先于外层失败、部分账目与无效样本分别保留，CI/部署不替代质量。

- 2026-11-03：[正文可读性与模型视图预算](domains/maxwell/pitfalls/evolve-self-authored-edit-claims.md#2026-11-03正文可读性先看模型视图预算) — MCP双份JSON、原件回放、预算顺序及真实模型消费的区分。

- 2026-11-03：[读取恢复后的归因边界](domains/maxwell/pitfalls/evolve-self-authored-edit-claims.md) — 历史版本误用、终止状态与原始拒绝、内联草稿恢复路径分别验证。

- 2026-11-03：[版本纠错与修复方向分别验收](domains/maxwell/pitfalls/evolve-self-authored-edit-claims.md) — 同回执测量归属、有界错误位置、真实消费与次级因果边界。

- 2026-11-03：[恢复时序与终止原因](domains/maxwell/pitfalls/evolve-self-authored-edit-claims.md#2026-11-03完整时序会否定最先发现的错误归因) — 已恢复中间错误、过程消息控制属性与作者复盘锚定，完整时序更正早期因果判断。

- 2026-11-03：[父子调用与推理对照](domains/maxwell/pitfalls/evolve-self-authored-edit-claims.md#2026-11-03父任务终态不能替代子调用结果) — 精确调用/返回关联、原模型配置恢复及导航未消费的验收边界。

- 2026-11-03：[增量配置与首请求边界](domains/maxwell/pitfalls/evolve-self-authored-edit-claims.md) — 精确绑定、未列文件保留、请求装配与模型消费、额度失败及旧断言审查。

- 2026-11-03：[额度恢复与因果错误](domains/maxwell/pitfalls/evolve-self-authored-edit-claims.md) — 依赖检查先于发送、环境污染单列及旧 finalText 与原始消息控制属性。

- 2026-11-03：[谨慎归因与探索性修改的边界](domains/maxwell/pitfalls/evolve-self-authored-edit-claims.md#2026-11-03谨慎归因不应变成禁止探索) — 区分已证实修复与可控实验；展示缺陷先核对契约及读取覆盖；结构化错误样本过滤不扩张为通用分析禁令。

- 2026-11-03：[旧 Benchmark 目录读取缺口](domains/maxwell/pitfalls/legacy-benchmark-catalog-read-gap.md) — 冻结原件与标准目录不是同一事实；复用精确读取、保持历史，以及取消隐藏题后的回归口径；字段退出后覆盖真实省略输入到方法边界。
- 2026-11-03：[同一Preset的模型网关与身份差异](domains/maxwell/pitfalls/legacy-benchmark-catalog-read-gap.md#同一-preset-的线上与隔离调用不一定使用相同模型账户) — 对齐线上成功与隔离限额错误的具体调用、配置身份；共享EVOLVE消息入口与普通Chat分开核验；额度错误先核对目标 dev 当前凭据，标准同步 API/唯一 Worker 后验真实调用。

- 2026-11-03：[VidMuse 首页渲染巡检](domains/vidmuse/refs/homepage-render-check-ops.md) — 远程 cron 定位、暂停验证和单行恢复入口。

- 2026-11-04：[Caption 逐帧认证超时导致标注页打不开](domains/sandai-data-smith/pitfalls/sandeval-caption-frame-certification-timeout.md) — 同一视频按线上预算和较长诊断预算对照，定位缺少可信帧率、区分执行事实和播放帧网格。

- 2026-11-04：[Caption 帧率缺失的定向恢复](domains/sandai-data-smith/pitfalls/sandeval-caption-frame-certification-timeout.md#2026-11-04-定向恢复验证) — 预检识别已自动补齐项，按原对象补录认证信息并独立验收作答快照。

- 2026-11-04：[Caption 开放题存量帧率补录](domains/sandai-data-smith/pitfalls/sandeval-caption-frame-certification-timeout.md#2026-11-04-开放题存量补录) — 从题型和开放成员核定范围，分离认证、补录与独立回读。

- 2026-11-04：[Musi 首页巡检验收](domains/vidmuse/refs/homepage-render-check-ops.md#2026-11-04-musi-首页的验收入口) — 区分访客与已开放入口、可见角色范围、同机无告警冒烟与脚本回退。

- 2026-11-04：[Musi 巡检正式调度日志](domains/vidmuse/refs/homepage-render-check-ops.md#正式调度的结果日志) — 恢复后的实际运行结果和日志回查入口。

- 2026-11-04：[后阶段中断的输出归属](domains/maxwell/pitfalls/nextplay-interrupted-stage-output.md) — 空后阶段不能借用前阶段交付，生产异常观察与下载包验收分层。

- 2026-11-04：[EVOLVE 并发断言与准入语义漂移](domains/maxwell/pitfalls/evolve-concurrency-test-contract-drift.md) — 确定性双顺序覆盖、内存/持久化语义对齐及 CI 证据边界。

- 2026-11-04：[折叠列表与实际布局占位](domains/maxwell/pitfalls/evolve-collapsed-list-layout.md) — 列表/谱系布局职责、真实尺寸与异步切换回读，SSR 存在性不能替代可读性。

- 2026-11-04：[EVOLVE 来源复制与模型读取覆盖](domains/maxwell/pitfalls/evolve-source-copy-read-coverage.md) — 复制、元数据、窗口重组和模型实际消费分开；UTF-8沿nextOffset续读，不扩大候选写入/执行能力。

- 2026-11-04：[ACK 缩容后的补副本调度与新节点 CNI 告警](global/pitfalls/ack-node-scale-down-topology-spread-cni.md) — 用 SLS 串联节点缩容、补副本、触发扩容、节点 Ready 和 Pod Ready。
- 2026-11-04：[隔离图片交付给远端模型失败](domains/maxwell/pitfalls/isolated-model-media-delivery.md) — Sandbox读取、签名地址与供应商下载分层；503原始原因、配置成组核对及SHA恢复证据。

- 2026-11-04：[终态 Run 与遗留派发占位](domains/maxwell/pitfalls/evolve-terminal-run-orphan-dispatch.md) — 区分 Search/控制/Attempt，零在途不等于清理完成，窄恢复必须保留原证据与预算。

- 2026-11-05：[EVOLVE 历史派发占位精确恢复](domains/maxwell/pitfalls/evolve-terminal-run-orphan-dispatch.md) — 批准后 CAS 收敛与全 Run、Trial、根 usage 独立不变核验，保留远端身份未知和新执行后的回滚边界。

- 2026-11-05: [Invalid image input and transient retries](domains/maxwell/pitfalls/runtime-invalid-image-transient-retry.md) - Partial download, hosted byte identity, provider semantic classification and immutable evaluation evidence.

- 2026-11-05：[Nextplay 业务题库对齐](domains/maxwell/refs/nextplay-business-dataset-alignment.md) — 官方默认/真实批次/冻结子集分开核对；业务 CLI 新结构与旧评分差异不由平台私改标准。
- 2026-11-05：[图片纠正后的上下文恢复](domains/maxwell/pitfalls/runtime-invalid-image-transient-retry.md#same-thread-corrected-input-recovery) — 错误分类正确仍可能继承旧坏图；核对真实模型输入及即时/排队恢复边界。

- 2026-11-07：[监控报告上下文与空快照伪结论](domains/vidmuse/admin/pitfalls/monitoring-report-context-and-empty-projection.md) — 原始 Run 取证、PR #391 协议改名回归、实际 Runtime 核验与 MCP/Admin 发布指针、只读预检回放；区分叙述展示和正式验收。

- 2026-11-07：[复合 trace 与证据关联](domains/vidmuse/admin/pitfalls/monitoring-trace-context-correlation.md) — 同 trace 不同 span 的误拒绝、canonical 哈希不变的身份派生、报告关联格式与独立来源边界、离线草稿验证及 PR/生产发布只读复核入口；补充实际模型提示词、生成端修复、新 Run 完整链路和 private 会话预检 404，以及补查证据通过校验但未被根因投影索引、通知谓词不同步及 PR #970 修复、CI/生产发布、源级就绪复核和历史保全的查证入口。

- 2026-11-11：[VidMuse 首页改版巡检](domains/vidmuse/refs/homepage-render-check-ops.md#2026-11-11-首页改版后的回查) — 旧页签移除、创作入口加载状态和同机验收回查。

- 2026-11-12：[VidMuse 巡检同名入口异常](domains/vidmuse/refs/homepage-render-check-ops.md#2026-11-12-同名入口触发-playwright-严格匹配) — 横幅与透明输入区按钮的前端来源、严格匹配和正式调度验收。

- 2026-11-14：[双区原生与 Ark 接口冒烟](domains/sandai-platform/refs/dual-region-native-ark-smoke-entrypoints.md) — 创建/查询交叉验证、国内准入差异、真实成片参数与只读终态证据入口。2026-11-16 补 SDK base_url、默认 null、上海 ALB 迁移后的复验、540p 纯文本成片核验、双区生成参数验收及 [画幅、音轨和水印取证](domains/sandai-platform/refs/dual-region-native-ark-smoke-entrypoints.md#2026-11-16-生成参数偏差取证)入口。 补 [方舟画幅回查与双区修复验收](domains/sandai-platform/refs/dual-region-native-ark-smoke-entrypoints.md#方舟宽高比回查)。 含 [六种画幅双区生产复验](domains/sandai-platform/refs/dual-region-native-ark-smoke-entrypoints.md#2026-11-16-六种画幅生产复验)。 含 [默认值、UTC、时长和素材复验](domains/sandai-platform/refs/dual-region-native-ark-smoke-entrypoints.md#2026-11-16-默认值utc时长和素材复验)。
- 2027-01-01：[普通版撤权后的历史报告与部署绑定](domains/sisyphus/pitfalls/change-center-archive-and-direct-trace.md#普通版撤权后如何核对历史报告与部署绑定) — 分开核对目标授权、同名换仓、项目成员与令牌范围。
- 2027-01-02：[触发器定义者与种子行校验](domains/sisyphus/pitfalls/schema-cleanup-ledger-and-json-checks.md#触发器定义者与种子行校验)、[如何核对手工保存人](domains/sisyphus/pitfalls/change-center-archive-and-direct-trace.md#如何核对手工保存人)、[跨时区复核缓存删除清单](global/pitfalls/macos-storage-cache-vs-state.md#跨时区复核缓存删除清单)。
