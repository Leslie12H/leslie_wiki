---
name: sandai-higgsfield-sla-history
type: reference
created: 2026-11-29
updated: 2026-11-30
tags: [sandai-platform, openapi, higgsfield, sla, athena, sls]
links: [openapi-organization-task-volume, inference-concurrency-dashboard-entrypoints, sandai-openapi-task-params-volume]
---

# Higgsfield 历史 SLA 的复算入口

**Why:** 2026-11-29 核查 Higgsfield 历史 SLA 时，Zeus Admin 找到早于批量流量日志起点的生产任务。Athena 请求时长与成片媒体元数据跨越了合同的 15 秒和 30 秒边界。全历史混合 P50 也会掩盖个别达标条件已触发的超线日期。

**How to apply:**

1. 先从 [Zeus Admin 组织任务](https://zeus-admin.sandaii.cn/tasks?orgId=872655931120645) 核对美西组织、环境与早期任务游标。按 [组织任务量查证](openapi-organization-task-volume.md) 沿美西 SLS 的受理记录及首次公开终态按任务 ID 去重，声明截止时点和日界。取宽窗需拆片并校对独立计数。可用已知固定窗口验证受理、成功和总体终态对账。
2. 按已核实组织归属的 Zeus task ID 白名单匹配 Athena `public.jobs.request_id`。成功成片看 `outputs` 中的视频文件名和 `meta.duration`，优先核对 `output_original.mp4`。仅有请求参数时标为替代口径。2026-11-29 案例中，15 秒请求产生 15.12 秒，30 秒请求可能产生 30.16 秒。
3. 按受理日算每档的样本数与分位数。跨档混合 P50 从实际合并的任务向量求分位数。长档在分母占比触发条件内时再判阈值，另列未见终态、超过档位上界、失败及取消。把成功延迟与所有终态延迟作为不同候选口径，单列结论有差异的日期。报告同时注明采用的分位数算法、日界和延迟起止点。
4. 复核入口见 [06 公开成功 E2E](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-concurrency?viewPanel=107)、[开放平台任务参数](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/openapi-task-params-stats/a168183)。2026-11-29 固定数据与逐笔回查入口在 API 工作区 `outputs/higgsfield-sla-20261129/higgsfield-sla.html`。

## 日 P90 超线的逐任务阶段拆解

**Why:** 2026-11-29 复核 11 月 24–28 日短片时，早期的推理入队等待和 27 日凌晨的入口、回调积压集中在不同任务及时间窗。全天阶段 P90 可能随每日任务重新排序而变化，不能用各阶段 P90 相加或相减解释端到端 P90。

**How to apply:** 先固定 E2E、组织与实际输出档位，按同一 Task ID 和 Athena Job ID 配齐受理、建单、前处理开始、推理入队、开跑标记、Athena 完成、首次公开成功。逐日从 E2E 排名第 89%–91% 中取阶段齐全的任务，对该批任务分段求均值和校验加总，同时报告全日分位数、样本覆盖，以及每笔超线任务的最长阶段。切到受理小时寻找真正恢复点。入口爆量回查 [美西待派发固定窗口](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-concurrency?viewPanel=8&from=1795711020000&to=1795711500000)。回调沿 [通知服务查证](inference-concurrency-dashboard-entrypoints.md#athena-终态-https-回调积压造成-zeus-在途偏高) 用同一 Job 对齐完成、HTTP 状态通知送达和公开成功，另核对副本与共享队列快照。共享通知消息量按事件记录，不能换算成该组织任务数。

跨日对比先检查实际时长、入口、模型和最终推理组的共同分层，通过重新加权比较分位数，并报告覆盖。最终推理组可能来自最后一次尝试。推理入队到开跑的跨度还含 Worker 侧准备和内部等待，容量、路由或 broker 变更需独立现场证据。2026-11-29 的固定窗口、阶段对账、样本和证据边界见上述工作区 HTML。

## 从共享生产池估算单租户独享容量

**Why:** 2026-11-29 估算单租户在途并发容量时，高并发可能来自入口或回调积压。同一时间的共享 Ready Worker 包含其他租户，不同逻辑组也可能有不同硬件和多节点拓扑。短暂峰值、成功任务分位数和全部终态平均时延回答不同问题。

**How to apply:** 从[组织受理及终态](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/openapi-org-task-volume/aaa73be)按毫秒增减在途，对账进入窗口前的未结束任务，再把受理事件与最近已观测的[同模型 Ready 资源](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-compute)按时间向后关联。对机器数与并发的每个交叉格单独重算 A/B 合同分位，附样本和实际暴露时长。C 回到触发条件下的自然日检验。异常保留在主样本，核查高并发是否集中在同一事故。

估算持续在途时，从完整达标日取全部终态的平均时延，用 Little 定律得到补发速率。按组核对租户的模型工作量、共享实际交付工作量与 Ready 工时，联查未记录执行秒、失败与重复尝试，保留历史机型组合和路由限制。独享情景要单列负载构成、余量、公开链路假设、实际高并发支撑范围和跨日期外推误差。每个 Ready 实例到采购物理节点的转换，还需同一部署的拓扑和每主机实例密度。示例与复算底表在 API 工作区 `outputs/higgsfield-capacity-20261129/`。

## Zeus 表时间与 Grafana 日志时钟

**Why:** 2026-11-29，按同一组织主键对账时，Zeus 建单、API 返回受理、首次公开终态、行最后更新、日志服务接收是五种事件。06 面板与合同报告也有不同的分桶及统计函数。

**How to apply:** 在美西 Zeus 主表用 `task.create_time` 和 `task.public_completed_at` 得到建单到首次公开终态；先核实字段覆盖、数据库时区、精度与老任务。参考[公开终态写入逻辑](https://github.com/world-sim-dev/zeus/blob/24cad01fb1bf0afa14aa514dc346775a497196cc/modules/domain/src/main/java/co/sandai/zeus/domain/task/metrics/TaskLifecycleRecorder.java#L55-L60)与[首次值保留逻辑](https://github.com/world-sim-dev/zeus/blob/24cad01fb1bf0afa14aa514dc346775a497196cc/modules/domain/src/main/java/co/sandai/zeus/domain/task/dao/mapper/TaskMapper.java#L39)。以 API 受理为起点时，逐任务核对响应日志。沿[06 面板 107](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-concurrency?viewPanel=107)核实保存的查询：本次版本自 Task ID 还原建单时刻，由正文事件时刻取得首次公开成功，再按完成时间取滚动窗口。要查日志传输，另外读取服务接收标签，记录覆盖；索引首次可见需要独立观测。核对建单与受理计数时，对照同一截止时刻两侧并检查主键集合，不从总数差直接指认缺单。


## 用客户阈值验收全平台容量

**Why:** 2026-11-29 对全平台 4,000 并发做容量评估时，公开在途、推理任务在途、Ready 实例分别描述客户等待、计算调度和可分配资源。改变客户范围会同时改变并发、成片分布、时延分位数和每条路由的算力需求。

**How to apply:** 从 [06 推理并发与公开链路](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-concurrency) 取中美 Zeus 公开在途的有效快照，总量和互斥阶段要能对齐。两区需对应相同评估时刻，记录各源快照年龄及缺测。按同一地区和同一任务的受理与首次公开终态事件重建重叠区间，可复核双区合计是否曾经跨过目标。使用所有生产开放平台受理任务计算客户定义的时延阈值，长档占比按自然日计算；按并发筛出的短窗口另作诊断。将实际成片时长、推理耗时和同路由 Ready 采样分组关联，再评估持续补发下的配置。单次冲过目标、模型预测、持续实测通过分别记录。对全短片上沿或长档集中等压力，先检查历史非排队耗时；执行本身已过线时，需评估单任务速度。要换算为机房实体机，还需部署组的每台实例数及分离式部署拓扑。全平台历史、模拟和证据包入口在 API 工作区 `outputs/higgsfield-capacity-20261129/platform-capacity.html`。

### 扩容后参照段与统一截止点

**Why:** 2026-11-29 复算时，扩容起点、机器实际稳定时刻和先前积压清退时刻不同。按端到端延迟是否达标挑选样本会排除真实故障，也会高估扩容收益。

**How to apply:** 先固定整周受理区间和观测截止时刻，截止前已有受理但终态更晚的任务计未结。先用与 SLA 结果独立的机器采样选出连续稳定段，再检查期间的公开在途、失败、长片构成和各阶段等待；同时保留从指定时刻起的全部任务及扩容前对照。机器供给稳定仍可能有业务积压。比较两段时对齐并发和实际成片时长，另列缺少共同负载的部分。稳定段的吞吐换算和逐条 SLA 回放可分别验证，证据入口为前述全平台报告“扩容后”章节。

### 将混合 Worker 预算换算为 5090

**Why:** 2026-11-29 复核时，历史机型表以一套基准 Worker 为单位。生产中的同一逻辑组可能涉及多种部署拓扑，部署命名中的 GPU 型号也要与设备遥测交叉核对。按机型权重相加得到额定等效量，采购同一种机器还受实际任务在该机型上的运行时间和交付率影响。

**How to apply:** 从[推理资源看板](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-compute)对齐部署名、每个就绪 Worker 的设备数与显存。复核机型系数版本，披露沿用的权重和分离部署的假设。重估同质机器时，以基准组在同窗的成功执行秒除以 Ready 秒，再用全平台真实成片时长分布重算工作量。原始配置、按系数得到的等效量、同质设备的吞吐预算可在全平台报告首页及数据包中分别复核。

### 共享池总量变化时核对目标模型

**Why:** 2026-11-29 的 [06 固定观测窗](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-concurrency?from=1795947837000&to=1795949637000&timezone=Asia%2FShanghai) 内，共享池 Ready 总数上升主要来自另一条模型路由。Higgsfield 在该窗口仍由原模型执行。用总数作分母会高估该客户可用算力，也会把其他模型上线误判为客户扩容。

**How to apply:** 从 06 的线上 Worker 查询按 `model`、`logic_group` 拆出在线且就绪的实例，跨 broker 按 Worker 去重。以 Zeus 受理和首次公开终态的任务 ID 对账 Athena 作业实际模型与推理组。将目标路由及可切换路由的吞吐分开核验。计算既有到达速率时按原到达时间回放，计算持续在途目标时按完成即补回放。校准按机组成功执行秒除以 Ready 秒，注明在途口径、样本成熟度、测得和模拟的排队边界。对 30 分钟成片样本可核查分档延迟，逐日条款仍按自然日复核。

### 定位全平台高压期间的合同超线

**Why:** 2026-11-29 回放中，不同日期都出现短片 P90 超线，逐任务最耗时的阶段却不同。计算服务完成后到 Zeus 公开终态之间还包含跨系统通知、状态处理等步骤。

**How to apply:** 先按合同的实际成片档位和自然日检查，再按同一高压窗口受理的任务分日。对每笔超过端到端门槛且时间完整的任务统计最长阶段，并对端到端排序第 89% 至 91% 的任务复核。在本次全平台数据包中查 `short-tail-audit.json` 的全周、全部高压和分日结果。用模型完成至首次公开终态的区间定位等待；指定具体故障组件时，另查通知和消费日志。规划中的吞吐目标单独核对合同原文。

## 专用看板、自然日归档与美西 SLS 正控制

**Why:** 2026-11-30 查询同一批已知任务时，美西 SLS 仅用 `"task_finished"` 作搜索词漏掉了正文中的真实终态。按可检索的字段词预筛后，同一时间与任务白名单能够读到这些终态。漏计终态会改变短片和中片的实际分母，也会把长档占比上界抬高。

**How to apply:** 先用含已知公开成功的固定窗口作正控制。美西查询先以 `"taskId" AND "result"` 预筛，SQL 再从正文识别 `task_finished taskId=... result=...`。把每个受理时间切片与独立的组织受理查询逐 ID、逐毫秒对账，再按同项目 request_id 核实成功原片时长。终态水位、受理范围、未终态和成功缺成片都应在归档中保留。小时与滚动 24 小时用于观察；条款 (c) 的适用性按完整北京时间自然日、所有受理任务与长档占比上下界判断。

2026-11-30 核验的私有看板位于 Grafana「Sand.ai 开放平台」文件夹，入口见 [Higgsfield SLA 监控](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/higgsfield-sla-monitor) 及 API 工作区 `monitoring/aliyun/higgsfield-sla-dashboard/build.py`。归档续算入口在同一工作区 `.local/higgs-sla-board-20261130/cohort/README.md` 与 `refresh.py`。传入上次已核验归档和新截止时间，输出到新目录；对照 `audit.json` 的两个已知窗口，再更新脱敏的日、小时统计。历史归档受自身水位约束；实时面板的刷新间隔和当前查询范围应在看板中分别核实。

### 切换客户与全平台统计范围

[专用看板](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/higgsfield-sla-monitor)的「统计范围」可选 Higgsfield 或全平台。客户范围用于判定该客户承诺。全平台对国内、美西全部组织沿用相同门槛作参考；先以地区和任务号关联各区域公开受理、终态及所属正式项目的原片，再把两区逐笔端到端耗时放在同一集合中计算最近秩。地区分位数取平均会改变结果。

看自然日与历史小时趋势，先核对该范围自己的归档水位及未终态数。实时在途与近期 SLA 取线上查询的观测窗口；在平台模式下两个区域必须采用同一窗口，任一区数据缺失或缩窗后仍超量，平台结果显示缺数据。浏览器自动刷新只更新实时面板。专用看板历史面板的归档刷新与群日报的制作是两条链路。核验自动更新时，分别查该链路的服务身份、实际执行和新水位，群日报的入口见下文。全平台脱敏日表、小时表、两区可加性及两次历史对账的入口在 API 工作区 `.local/higgs-sla-board-20261130/platform/`。

服务端归档可在各区域就地关联公开受理、首次公开终态与原片。Zeus 的 `task.attributes.result_video_id_non` 指向原视频，关联的 `asset.duration` 来自 Athena 成片；上线前仍需对照同一任务的 `output_original.mp4.meta.duration`，核验时间精度、分档边界和缺失覆盖。建议各区只投递无任务标识的毫秒时延频数、分母、未终态和观测水位，中心在相同水位合并频数后求分位。2026-11-30 该路径为部署方案，是否已运行以调度身份、实际执行与中心写入回执核实。

### 日报托管与汇总读取权限

2026-11-30 将专用看板接日报时，历史面板从已归档数据读数，实时面板从生产源查询。先读已发布面板的实际 SQL、归档水位和新一天的写入回执，再判断是否能自动产生整日与 24 个小时的汇总。

[群专属日报](https://j0yswlgboxz.feishuapp.com/app/app_17k1kvec5gy)支持飞书登录后打开最近归档，也可访问 `/daily/YYYY-MM-DD`。验收时从[应用管理](https://miaoda.feishu.cn/app/app_17k1kvec5gy)回读群可见范围和数据库行权限。10:00 正式投递的调度状态、消息回执与去重记录见下节。归档按日期唯一，两份内容哈希一致才认同日重试；遇到冲突保留原件。群内展示与发送使用审核过的汇总成品。

生产端按公开受理、首次终态和实际原片就地核算。2026-11-30 在美西 ACK `sandai-us-prod/default` 用无凭据 Job 验证 Python、固定版本依赖与中文字体。于 [ACK 控制台](https://cs.console.aliyun.com/)查看 `higgs-sla-daily` 的实际调度、暂停状态、运行身份与最近 Job，再核对新水位和妙搭归档回读。工作区 `monitoring/aliyun/higgsfield-sla-dashboard/ack_schedule.py` 生成运行清单，`daily-report.md` 给出采集、渲染和投递入口。正式源端首次按日期写入妙搭的脱敏回执见 `.local/higgs-daily-hosting-evidence-20261130/production-worker-hashes.json`；先比日期与两份 SHA，再以成功 Job 和当前 CronJob 的读回确认是否能持续更新。

为展示端配机器身份前，核对 Grafana 实际版本、组织角色和数据源的服务账号授权能力。组织管理员可以管理服务账号，按数据源限制查询取决于部署版本。已有业务原始库的数据源即使只允许查询，仍可查询逐任务信息。向展示端仅开放获准的日期汇总或成品，并独立检验读写范围、未登录访问与投递回执。[Grafana 数据源权限](https://grafana.com/docs/grafana/latest/administration/data-source-management/)

### Higgsfield 日报的定时归档与飞书投递

日报以北京时间前一自然日为报告日期。排查时分别看取数作业、归档回读和飞书发送回执，才能区分数据未到、报告打不开和消息未送达。

1. **09:30 取数与归档。** 在公司 ACK 核对采集任务的实际运行记录，沿 `ack_schedule.py` 核实数据源身份、日报日期、水位及小时覆盖。作业把核验过的 HTML 和摘要 PNG 按日期写入妙搭，再用群成员身份打开当日页面，并核对两份内容的哈希。代码入口在 API 工作区 `monitoring/aliyun/higgsfield-sla-dashboard/`。
2. **隔离验收。** 先在内部测试群发布合成数据的单条图文。用群成员身份打开 HTML、下载消息内的 PNG，与上传原图比对哈希。再用机器人身份回读同一条消息，核对发送者、群、图片和链接。2026-11-30 已做过这组双身份检查。原消息深链可从受控工作区 `.local/higgs-daily-hosting-evidence-20261130/test-chat-preview-receipt.json` 的 `app_link` 打开。
3. **10:00 投递。** 正式发送使用独立的 ACK 定时任务。机器人应用所有者在公司 ACK 的保密字典中录入应用凭据，发送服务只挂载所需键。启用前先校验机器人身份、对测试消息的读取能力和前一日归档，再以机器人的群成员检查接口确认它已加入目标群。妙搭对应的投递触发器保持禁用，避免同一天重复发送。
4. **按日期对账。** ACK 发送端使用独立的持久回执。用 `ack_notification_schedule.py` 核对当前调度和时区，用 `ack_send.py` 与 `send_cloud.py` 核对目标群、归档日期、图文和飞书回执。发送结果不明且已超过飞书幂等窗口时，先回读原消息。某一天是否成功送达，以该日的云作业记录和消息回读为准。


### 校验 SLS 插件返回的分片结果

2026-11-30 在美西日报任务验收时，Grafana 返回 HTTP 200，阿里云 SLS 插件的结果体仍带 `status: 500`。同一小时的分片总数、解包逐笔数、独立 COUNT 和此前冻结的受理数相符；故意引用不存在字段的负控返回 HTTP 错误、显式 `error` 且缺少结果列。

维护采集器时，分别核对 HTTP、目标数据源、错误字段、结果列和分片完整性。遇到同类响应，只有已验证的 SLS 插件、预期结构和独立总数都匹配，才继续计算。其余数据源沿用自己的错误处理。核查入口为 API 工作区 `monitoring/aliyun/higgsfield-sla-dashboard/collect_cloud.py`、`.local/higgs-daily-hosting-evidence-20261130/verified-sls-plugin-status.json` 和同目录 `check-sls-status.ego.js`。

### 盘中 SLA 越线告警

2026-11-30 增加按受理队列轮询的分位数告警。短片和中片以成功取得的原片时长分档。直接用当前已完成样本的分位判断，可能漏掉尚未完成的长尾。维护者需根据未知样本计算分位上下界，并用下界确认超线、上界确认恢复。样本不足、数据未闭合或漏评估时中断连续计数，同时保留活动状态。只在状态切换时投递。涉及整日负载构成的条款继续用完整自然日数据判定。

阈值、样本门槛、观察窗口和维护入口见 API 工作区 `monitoring/aliyun/higgsfield-sla-dashboard/daily-report.md`。验收分别回读生产源的有效观测水位、隔离群的模拟消息、定时任务实际评估，以及正式群的发送与恢复回执。消息中的诊断链接绑定受理窗口。模拟越线只用于验收格式和投递链路。

### 共享池心跳面板从指标迁移到明细库

2026-11-30，逐 Worker 指标被新版本移除后，订阅连接仍正常，使用旧指标的 Ready 总数、按设备折算和机组明细同时出现空值。先用原始指标的最后有效采样和订阅状态区分指标下线与 Worker 离线，再核对新版本的发布契约和只读表。聚合在线数只能辅助对账，不能直接替代 Ready。

实时以两路写入都新鲜为前提，在同一 Worker 最新事件上判断在线和就绪。历史使用两路完整写入的采样桶，迟到首桶和缺失桶不作为观测。机型未经验证的组保留 Ready 人数，暂不折算。发布后在同一时间核对总数与集群加总，并在各范围回读页面。维护入口见 API 工作区 `monitoring/aliyun/higgsfield-sla-dashboard/worker_telemetry.py`。

### 今日累计与告警状态的独立水位

2026-11-30 在原监控看板增加了按北京时间午夜起算的当日累计和已有告警状态的读回。累计需分别标记受理纳入水位与终态追踪水位。整日进行中时显示实测和分母，日级适用条件留待结算。全平台需要同一水位合并两区逐笔统计，不能把两个分位相加。已有告警按短窗防止日累计掩盖刚发生的抖动。

默认用专用日志库承接脱敏聚合。验收依次核对云调度的新执行、日志入库、Grafana 机器身份对指定日志库的读取、页面范围切换，以及测试群和正式投递的各自回执。人能开日志页而看板仍返回 401 时，单独检查机器身份在该 Logstore 上的精确只读权限。短期可展现同日核验快照并标明停滞，跨天隐藏旧值。SLS 原始日志可见后，SQL 仍要求目标字段具备字段索引并开启统计。只改字段设置时，用修改以后写入的记录作正控制，必要时再重建历史索引。工作区维护入口见 `monitoring/aliyun/higgsfield-sla-dashboard/daily-report.md`。

顶部按「今日累计 → 七个完整自然日」排列。所选日明细的下拉和查询都限制为已核验的完整日期，避免带旧参数的链接重新显示今天的凌晨快照。验收用相同统计范围核对受理水位、分档样本数和可选日期。
