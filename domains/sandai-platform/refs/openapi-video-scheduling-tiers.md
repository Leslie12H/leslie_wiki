---
name: sandai-api-platform-video-scheduling-tiers
type: reference
created: 2026-11-28
updated: 2026-12-05
tags: [sandai, openapi, video-generation, scheduling, pricing]
links: [sandai-api-platform-openapi-quota-entrypoints, sandai-inference-concurrency-dashboard-entrypoints]
---

# OpenAPI 视频生成峰谷与优先级查证入口

**Why**　2026-11-28 调研视频 API 如何让客户用时间换成本，或让有交付时限的任务先开始。绝对时段价格、请求级排队顺序、账户配额和预留容量是不同的产品契约。对异步视频，按提交、开跑或完成时刻计价会给出不同结果，需在接单时定义。

## 竞品查证入口

- [火山方舟创建视频任务](https://docs.volcengine.com/docs/ark/create-video-generation-task-api?lang=zh)与[查询视频任务](https://docs.volcengine.com/docs/ark/get-video-generation-task-api?lang=zh)。查 `priority` 的作用域、取值、同级排序、运行中任务及各型号覆盖。另查 [Seedance 型号能力对照](https://docs.volcengine.com/docs/ark/seedance-2-5?lang=zh)的离线推理行，避免把其他模型的 Flex 能力或计费套给 Seedance。
- [Kimi API 开放平台](https://platform.kimi.com/)、[国际站](https://platform.kimi.ai/)、[充值与限速](https://platform.kimi.com/docs/pricing/limits)与[故障排查](https://www.kimi.com/help/kimi-api/api-troubleshooting)。分别核对高速型号、账户限速等级、服务过载和触发组织配额的行为。同品牌的消费端会员、开发者 API 和其他供应商接入规则需分别核对。
- [DeepSeek 模型与价格](https://api-docs.deepseek.com/zh-cn/quick_start/pricing/)用于核对固定峰谷、时区和适用模型。当前价格页优先于历史促销公告；如需跨时段计费口径，另查官方确认。
- [方舟在线推理（低优）](https://console.volcengine.com/ark/region:cn-beijing/docs/online-inference-flex)与[模型价目表](https://console.volcengine.com/ark/region:cn-beijing/docs/model-pricing)用于核对语言模型 `service_tier=flex` 的请求开关、独立准入配额及等待上限。同一模型兼有峰谷和低优时，检查完成时间、适用价表和优惠是否叠加，切勿把语言模型档位套用到 Seedance 视频任务。
- [fal 入队 API](https://fal.ai/docs/api-reference/inference-api/queue/submit)用于核对请求可选择的排队等级和账号权限上限。[Runway API 用量层级](https://docs.dev.runwayml.com/usage/tiers/)用于核对项目并发、等待状态、按负载兑现的配额及企业保障入口。

## 同价优先级与接入点的边界

**Why**　队列优先级允许调用方把急单放在自己的批量任务前。同档先到先服务，因此所有任务默认设为最高档会失去区分作用。已启动任务占用的容量、队列顺序和可购买的容量保障分别核验。

**How to apply**　2026-11-29 对照[方舟创建视频任务 API](https://docs.volcengine.com/docs/ark/create-video-generation-task-api?lang=zh)、[接入点说明](https://console.volcengine.com/ark/region:cn-beijing/docs/deployment-overview)与 [Seedance 教程的限流说明](https://console.volcengine.com/ark/region:cn-beijing/docs/seedance-2-5)。区分 Model ID 对应的预置接入点、自定义 Endpoint 内的排队顺序和主账号模型并发。公开资料未交代直连 Model ID 的跨账号队列映射，不能推断一个账号可用优先级越过其他账号。实测需在确认一致的接入点形成待处理积压，用回调或查询按任务对比 `queued` 到 `running`、完成顺序和用量账单。

- [方舟 LAS 批任务发布记录](https://docs.volcengine.com/docs/lake-ai-service/feature-release-record-2026?lang=zh)有生产急单与普通离线任务共存的例子。 [AWS MediaConvert 按需队列](https://docs.aws.amazon.com/mediaconvert/latest/ug/working-with-on-demand-queues.html)将同队列优先顺序与并发上限分开，[预留队列](https://docs.aws.amazon.com/mediaconvert/latest/ug/how-you-pay-for-reserved-queues.html)按容量另收费。若 API 平台开放同价优先，优先考虑组织内生效、平台层按组织公平；跨组织可购买保障时，明确资源或可兑现的等待目标。

## 并发上限与额外预留槽位

**Why**　已有额度用满时，队列优先级需要等执行槽释放。已有额度内给急单留槽会降低普通任务可用额度，购买额外容量则要求供应商明确是否叠加原来的上限。

**How to apply**　从 [Seedance 在线限流](https://console.volcengine.com/ark/region:cn-beijing/docs/seedance-2-5)回查受理后排队和创建 RPM；从[方舟计费模式适用模型](https://console.volcengine.com/ark/region:cn-beijing/docs/model-service-pricing)查语言模型 TPM 保障包和模型单元的支持范围。视频并发采购须向负责该模型的商务或技术支持核实分辨率、区域、容量单位、是否叠加原额度、常规用量可否借槽、溢出和开跑承诺。公开上限、可申请上限和可兑现保底分别验证。[Runway API 限额](https://docs.dev.runwayml.com/usage/tiers/)有按项目查询上限与企业最低并发询价入口的例子。

## Seedance 定价与账单查证

- 先读 [方舟模型价格的「视频生成模型」](https://console.volcengine.com/ark/region:cn-beijing/docs/model-pricing)，按型号、输出分辨率、是否含输入视频查单价，并用同宽高比、输出时长与输入视频时长的官方示例对比单条价格。含视频输入同时改变单价和用量，且有最低用量。对账读查询 API 的 `usage.completion_tokens`，对 4K 与低分辨率须比较单条总价。
- 将创建任务文档的 `priority` 定义与视频价目表对照。2026-11-28 公开文档查证仅覆盖排队语义及公开计费项。企业协议、账号权益或须验证的实际扣费以对应合同和账单为准。方舟价表的大语言模型部分单列 DeepSeek 峰谷，注意模型归属与计费时间口径。
- [Seedance 开通、使用与退订](https://docs.volcengine.com/docs/ark/seedance-model-activation-usage-and-refund?lang=zh)用于核对开通金额、节省计划和抵扣顺序。[资源包规则](https://docs.volcengine.com/docs/ark/seedance-2-0-model-resource-pack-rules?lang=zh)用于核对型号适用、比例、有效期与超额。优惠按所购产品规则复核；预购额度应换算为同规格每条成本，再和按量价比较。
- [Sand.ai 海外模型与价格](https://platform.sand.ai/docs/model-pricing/)用于核对公开秒价。试算闲时折扣时复核地区价表及适用费率，用每单边际成本、目标贡献毛利、标准档延迟和实际增量订单验收。示例折扣和对照组仅用于试算。

## Sand.ai 约定延迟的闲时档设计与验收

**Why**　2026-11-29 用户希望给接受 24 小时周转的任务折扣，同时保护标准档队列和速度差异。单独给低优任务排队无法解决空载时立即执行和负载突涨时不可抢占的在途占用。24 小时完成目标的起点、最早开跑和逾期结果应作为独立合同字段。

**How to apply**　方案待评审。以服务端受理时刻计算最早可派发和完成期限，先写清延迟和价格，再通过分批出队、组织积压上限与容量准入控制。使用现有 Zeus 受理和账单边界，待等待条件满足并取得真实执行预算时才允许占用派发槽。把等级和截止时间传递至实际竞争的 Athena/Worker，保护前处理、GPU 和审核等共享资源。硬性的标准容量保护需可兑现资源隔离或可抢占余量；共享且不可抢占时，用有上限的按区按模型借槽、负载安全余量、过载停发和自然排空约束影响。提交端、消费端、结算端均按同一任务标识核对重试、取消与过期，已占用资源以终态或明确取消回执释放。

- [Google Batch inference with Gemini](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/capabilities/batch-inference)对照低价异步档、24 小时计时起点和 SLA 边界；[火山闲时转码](https://docs.volcengine.com/docs/video-on-demand/media-processing-features?lang=zh)是视频处理的空闲资源案例，不能用来填本产品的折扣或交付时限。
- 影子回放按地区、模型、分辨率及长度对比标准档开跑与成片 P95/P99、满载切换、连续无余量、批次时点、长任务及依赖降速；容量与 SLO 证据回查 [多阶段队列](inference-concurrency-dashboard-entrypoints.md)及 [Higgsfield SLA 复算](higgsfield-sla-history.md)。闲时观测按受理时钟统计到期交付、超时、拒单，另看真实资源增量和从标准档迁移后的净边际贡献。没有足以支撑窗口承诺的容量时，按规则停止接单并执行到期补偿。

### 用生产观测筛选闲时窗口

2026-12-01 用北京时间整日数据对齐 [BatchAPI 需求](https://j0yswlgboxz.feishu.cn/wiki/Z5elwDvBWiNxADkhZpBcl4RAnOg) 的闲时队列。GPU 低利用率可与上游大量待派发并存。先用同时间网格核对公开在途、Zeus 待派发、目标模型 Redis 待取、正常任务进度和采集有效性。按地区、模型、资源组核对 Ready、实际空闲槽位和采样覆盖，再保留正常档余量，按可用 Worker 秒发令牌。健康信号缺失、任一关键信号越线或首阶段等待增长时停止发放。历史窗口只作排班候选，具体阈值须回放或灰度确认。

## Sand.ai 落地查证

- 先看 [Zeus 派发约定](https://github.com/world-sim-dev/zeus/blob/dev/docs/openapi-task-dispatch.md)、[方舟兼容请求解析](https://github.com/world-sim-dev/zeus/blob/dev/modules/openapi/src/main/java/co/sandai/zeus/openapi/compatible/ark/ArkGenerationRequest.java)与 [WAITING 候选顺序](https://github.com/world-sim-dev/zeus/blob/dev/modules/domain/src/main/java/co/sandai/zeus/domain/task/dispatch/TaskDispatchMapper.java)，核对目标地区部署版本、已有字段、幂等边界和组织轮转。
- 链路阶段、组织槽位与地区容量从 [OpenAPI 频率与并发](openapi-quota-entrypoints.md)和 [Inference 并发查证入口](inference-concurrency-dashboard-entrypoints.md)回查。将 Zeus 待派发、Athena 排队与 GPU 开跑时间连成逐任务记录；按区域、模型与资源池识别空闲，较早进入下游队列未必较早开跑。

**How to apply**　评估方案时优先让用户逐单选标准或闲时，并把组织默认、请求覆盖及可用档位权限写入契约。让闲时积压与执行占位分别受控。报价在提交时锁定，排队截止、取消和退款可对账。组织内优先处理保留跨组织公平和同档 FIFO。若要向客户承诺 GPU 开跑更早，须在实际瓶颈队列实现并验证优先级或容量隔离。固定窗口与保障档都需用分区、分模型历史回放定量验证。本次为调研与设计建议。


## 七日物理卡时、每成片秒卡耗与闲时交付

**Why**　2026-12-05 复核生产时，设备心跳只覆盖部分 Ready Worker，多角色任务和整机并行度也随部署变化。标准公开任务的完成时延与新增低优批量的交付时延需要各自的受理和交付证据。

**How to apply**　从[共享推理池](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-concurrency)按 GPU UUID、正式执行模型和同一时刻核对去重、新鲜度和上报覆盖。把单卡零利用率、整组同时零利用率、未使用算力当量分别积分。将自然刻与双区 Zeus 待派发和目标队列的分钟水位对齐，保留缺测。作业成本按同一批成功原片的实际媒体秒加权，卡宽以部署、执行角色及相应运行耗时核对。按公共任务 ID 归窗的时限达成率须保留失败、取消和到期未交付，并记录受理前失败及下载可用性的观测边界。参考[双区 SLA 归档](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/higgsfield-sla-monitor)和[BatchAPI 需求](https://j0yswlgboxz.feishu.cn/wiki/Z5elwDvBWiNxADkhZpBcl4RAnOg)复核当前入口、超时与逐条结果约定。

2026-11-28 至 2026-12-04 的每日数据、时段热图与可复算汇总在 API 工作区 `outputs/production-capacity-20261205/`。对应取数脚本与分片在 `.local/capacity-review-20261205/`。固定时段和比例须按当前容量、任务构成与低优实单重新验证。

### 逐卡缺报时界定全池利用率

**Why**　生产心跳可只上报 Ready 状态。按 GPU UUID 去重且通过新鲜度校验的设备才进入利用率均值。缺报集中在特定机型时，直接把可见卡均值用于全池会错判低载时段。先核对[设备心跳字段](https://github.com/world-sim-dev/athena/blob/9aa122dd35396f0566aa1baf92ca112ca6d231bf/docs/serving/gpu-heartbeat.md)和同一采样点的就绪节点清单。

**How to apply**　逐刻用机型和物理节点卡数核定就绪总卡数 D，含跨机任务的各个节点。设 C 为有效去重卡数，S 为这些卡的利用率读数之和（每张以 0 至 100 的百分数计），M = D − C。可见均值为 S/C。全池均值的下界为 S/D，上界为 (S + 100 × M)/D。若 D 依赖节点规格推定，须注明这个假设。C 为零时可见均值缺失，D 为零时该刻没有可计算的全池均值。

对严格低于阈值的时长，只在上界低于阈值时计入已确认时长，下界低于阈值的窗口都计入可能时长（含已确认时长）。下界低于阈值且上界达到或超过阈值时，归入未能判定。另按采样间隔分别累加可见卡时 C × 间隔小时、其中零利用率卡时和用量未知的缺报卡时 M × 间隔小时。可见均值低载持续了多少采样小时，应与全池低载时长范围分别呈现。

### 从 Ready 机器折算日任务量与闲时接单上限

**Why**　2026-12-05 核查的 S5000 生产部署中，16 个计算 rank 跨两台各 8 卡的节点，两台分别上报 Ready。一项任务可能占用两行 Ready。不同机型和视频长度的模型耗时也不同。按全池节点总数乘统一速度、或把总视频秒除以客户要求的单条秒数，会改变可生产的任务数。

**How to apply**　从[共享推理池](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-concurrency)按日、机组、执行模型积分 Ready 节点时长，用[生产心跳约定](https://github.com/world-sim-dev/athena/blob/9aa122dd35396f0566aa1baf92ca112ca6d231bf/docs/serving/gpu-heartbeat.md)及对应部署的 Pod 和 rank 日志核对单次占用的节点数。每格先用可用节点秒除以配对成功任务的平均模型节点秒，再按同格成片长度换算，最后合计。实际成功完工量、模型阶段满载估计和指定长度实单应分列。8 卡节点上运行 15 分钟产生 2 卡时。

固定闲时配额使用同一机组、同分辨率、同请求长度的生产耗时分布。逐刻核对同一台 8 卡机器在相邻时点是否持续出现且所有卡都报零；两次快照之间的争用、标准流量抢占和结果下载还要靠调度和低优实单验证。保留正常档份额，按完整机器和窗口能放下的整条数取整，以最差日定试点接单量。双区客户共享一次日配额。对任意受理时刻起算的 24 小时保证应独立回放，并防止相邻批次重复预订同一份供给。当前数据表和固定批次复算入口见同一工作区报告及核算明细。

### 按滚动期限承接全天闲时任务

**Why**　2026-12-05 回放全天 Batch 时，单卡毛余量、一个批次独占的 24 小时容量、每天连续受理的配额分别回答三个问题。零点重置额度允许前后两个自然日的订单在几分钟内占用同一批机位。另有池均 GPU 利用率较低、标准任务却已经排队的时段。

**How to apply**　先按约定的池均 GPU 阈值统计所有闲时，再用[共享推理池和标准队列](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-concurrency)筛选可派发时段，分别列出剔除的窗口。按机型校验完整同机卡组和指定长度生产实耗。用满载整机数限制新增占用，给池和机组各自留出距利用率保护线的空间。双端快照用于历史回放，线上派发需检查实时忙闲、可借机位和正常请求的等待，标准流量回升时停发。对运行中任务的保护要以调度器实际能抢占或隔离的能力为准。

对于 24 小时交付，把受理至首次派发的取整延迟和成片上传等尾段耗时留入预算。逐个受理区间对比“可被接受的条目总量”和“最早可派发至最晚期限间的一次性供给”，按最早期限优先排单。滚动 24 小时额度采用严格滑窗，全平台各入口和所有客户共用一个条目计数；北京时间自然日额度须另测午夜两天额度连提。历史七天回放只覆盖能观察到完整期限的订单，签署成功交付或标准档零影响条款前应以低优实单验证两档联动。方法与逐窗依据见本次工作区报告的“全天闲时”部分。

### 将无逐卡遥测的可调度机组纳入回放

**Why**　2026-12-05 核查全机组时，生产心跳持久化了节点标识、Ready 与可选的 GPU 设备数据；部分机型缺逐卡利用率，历史表也没有可直接读取的空闲执行槽。任务表的失败、取消记录可能没有 completed_at，转入执行和释放的时间要另查。

**How to apply**　首先以同规格成功样本核对每个模型、机组有真实成片能力，再用[共享池监控](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-concurrency)的正常队列和设备采样确定启动时机。核对相邻心跳的节点身份，有卡遥测时验证八卡全零。按所有生产状态恢复推理开跑至结束的正常占位，并对缺机组、改派和异常终态保留不确定性。跨机部署需核对完整 gang；两个 Ready 节点的数量不能证明它们是同一 gang 的成员。用真实 10 秒原片的模型时长和开跑至 Athena 完成的墙钟时长校验预算。正常任务优先时，低优新单受队列约束，在途任务跨窗口要继续记占位。按全周连续排程以及任意连续 24 小时都能开工且完成的条目复算，并标明由占位反推的机组和实际下载验证边界。

### 异构 GPU 补测、任务占用与产量余量

**Why**　2026-12-05 复核生产推理池时，部分设备的就绪心跳正常，但 NVIDIA NVML 采集不可用。物理集群里的训练任务与其他业务可能共用同一监控。将集群均值直接补进推理池，或把缺报设备视为空闲，都会改变低载门槛的判定。

**How to apply**　从[07 机器资源看板](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-machine-resources)找对应硬件的 exporter，与[就绪节点心跳](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-concurrency)同刻关联。按物理集群、设备标识和节点或生产 Pod 核对来源。名称不能唯一映射时，用有时间边界的 Pod 所在节点或作业分配记录交叉验证。去除训练、归属冲突和重复设备。单点卡位识别与相邻两刻的同卡确认分别计量。

保留心跳实测卡时、其他监控补测卡时和剩余估算卡时。对缺读数的卡，用生产任务执行区间与并行宽度逐分钟估算占位，并注明占卡期间的芯片利用率假设。对外展示的低载时长按完整就绪池逐刻判定，空闲分开列逐卡零载与估算未占用。按总时间回答产量问题时，用同一任务组合的混合满载减实际成功，再按同期平均满载速度折算等效空闲小时。实际低载时段需要逐刻数据另外核对。

### 按卡时复算机器资源看板的 GPU 利用率

**Why**　2026-12-05 核对时，「集群 GPU 平均利用率」为每个物理集群各返回一条曲线。查询窗口的起点会影响是否使用分钟预聚合。命名空间、节点类型及工作负载的设备分配共同决定哪些卡进入分母，同一集群的有效卡数也会随时间变化。

**How to apply**　记录原查询的起止时间、采样间隔和筛选值，在查询检查器中核对数据源、隐藏路由变量的实际值及展开后的表达式。分天取数时固定整段查询选中的分支，用原面板抽查同一时点。逐卡分支应从相同设备集合同时取得均值和去重卡数，预聚合分支应核对同口径的设备数。分母取不到时保留该集群曲线，标明这部分覆盖未知。[07 机器资源看板 · 集群 GPU 平均利用率](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-machine-resources?viewPanel=panel-13)

跨集群与跨时段的利用率按 `Σ(集群均值 × 当刻有效卡数 × 区间小时) / Σ(当刻有效卡数 × 区间小时)` 复算。回到生产池时，将物理设备与同刻 Ready 节点或生产 Pod 对齐并去重，再汇总实测卡时与缺报卡时。若要判定低载时长，应先算各时点的池均利用率和缺报界限，再累计符合条件的区间。[生产就绪节点](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-concurrency) · [逐卡缺报时的全池界限](#逐卡缺报时界定全池利用率)
