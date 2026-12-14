---
name: athena-role-drain-terminal-dip
type: pitfall
created: 2026-12-04
updated: 2026-12-14
tags: [sandai, inference, worker, grafana, athena]
links: [sandai-inference-concurrency-dashboard-entrypoints]
---

# 执行组退出与双区成功率下降

**Why**　2026-12-04 北京时间，[11:50–11:55 终态面板](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inf-business-preview-v1/53eeac2?viewPanel=7&from=1796355600000&to=1796357100000) 的开放平台国内、海外是 Athena 项目归属。双区失败 299 单，其中同一 machine_id 的 210 单写 ROLE_DRAINED、19 单写 ROLE_SHUTDOWN，生产 Worker 注册指向海光 hygon-bw1000。同组协调器对两区 Job 有失败上报，62 单另有明确策略拒绝。群内有计划 12:00 滚动升级的[预告](https://applink.feishu.cn/client/thread/open?open_chat_id=oc_0d19c3545bfd03bea5bd4d9bba23a1dc&open_thread_id=omt_1877b09fc6cf9b46)，实际触发操作需控制面审计印证。

**How to apply**　用已发布的 Grafana SQL 固定终态桶与分母，将已完成任务的项目、错误和 machine_id 对账，用 Worker 注册映射逻辑组。按 Job ID 在 [Worker SLS](https://sls.console.aliyun.com/lognext/project/k8s-log-c9838d6fa878b43c59a6d37586f0c0747/logsearch/athena?slsRegion=cn-shanghai) 查退出信号、排空和协调器回报。国内样例 [9398595](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-job-detail?var-job_id=9398595)，海外样例 [9397204](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-job-detail?var-job_id=9397204)。以相邻桶和 Zeus 首次公开结果分别核对技术故障增量与客户影响，审核拒绝独立归类。

## 2026-12-04　海光任务退出后为何直接失败

北京时间 11:50–11:55，`hygon-bw1000` 同一执行组的 229 个 Job 有两种失败回报。210 单由执行角色返回 `ROLE_DRAINED`，19 单由协调器记录 `ROLE_SHUTDOWN`。按原 Job ID 回查 11:00–14:20 的 Worker 日志，229 单都由同一旧协调器各下发一次，都出现 `pipeline error`、`report failed done` 和 Celery 处理函数正常返回。错误到 Athena `failed` 的中位间隔为 120 毫秒，最长 381 毫秒。221 单能看到执行角色接收，220 单有预处理完成记录。判断 GPU 执行进度还需要该阶段的执行凭据。[Worker SLS](https://sls.console.aliyun.com/lognext/project/k8s-log-c9838d6fa878b43c59a6d37586f0c0747/logsearch/athena?slsRegion=cn-shanghai)

| 任务 | 两次处理的先后顺序 |
| --- | --- |
| [9404367](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-job-detail?var-job_id=9404367) | 11:38:54.197，京东 Worker 退出时显式 `reject requeue=True`。62 毫秒后海光协调器接手下发，执行角色随后接单。11:51:31.172，海光协调器收到 `ROLE_DRAINED` 后上报失败。 |
| [9409174](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-job-detail?var-job_id=9409174) | 11:54:54.033，海光协调器记录 `ROLE_SHUTDOWN`，同秒完成失败上报。11:54:56.419，另一集群的协调器再次消费后读到 `admin status=failed, not dispatching`，直接结束。 |

以同一项目、同一 `request_id` 查 Athena 当日记录，229 个请求都仅对应原来的一个失败 Job。在上述日志窗口内，229 个 Job 在失败终态之后都未见再次下发。13:56:48，新协调器对其中 11 个 Job 发现原来持有任务的副本已经消失，记录 `ROLE_LOST`。判断能否接续，须分别查消息是否重投、协调器是否再次下发，以及 Athena 终态写入时间。Celery `succeeded ...: None` 表示处理函数正常返回，交付结果应读 Athena Job 终态和客户查询响应。

### 计划升级与实际退出

11:50:45–11:52:19，旧执行组模板 `monolithic-7d76886577` 的 310 个 Pod 记录 `SIGTERM`。旧协调器 `coord-b89969b8d` 的日志末条为 11:55:02。同部署下新协调器 `coord-7667ff59d9` 的首条可见日志为 13:51:57。模板散列值发生变化。要把 11:50 的退出归到原定 12:00 的滚动升级，还需取得海光集群相应工作负载的 Kubernetes API 审计或发布平台操作记录，按对象 UID、操作时间、操作者和新旧副本数与已知时间线核对。首次/末次日志时间只标记可见记录边界。[12:00 滚动升级预告](https://applink.feishu.cn/client/thread/open?open_chat_id=oc_0d19c3545bfd03bea5bd4d9bba23a1dc&open_thread_id=omt_1877b09fc6cf9b46)

### 当时哪些告警捕捉到了这次故障

11:30–12:35，两条全局业务 P0/P1 Grafana 规则均无触发。按集群监测一分钟零成功的规则当时处于暂停状态。上海 SLS 的整体任务失败率和共享就绪 Worker 规则各有 13 次成功评估，全部 `Fired=false`。同期推理运维群无消息，开放平台告警群也未查到直接对应海光执行退出或该批任务失败的卡片。11:57:30，Grafana 的 Pod Pending 规则触发，目标是 `data-operator/ct2-video-1128-kept-vqa-main`。复盘告警应逐层核对规则所用项目/集群维度、当时的评估状态、是否触发，以及接收群的实际送达记录。

按全局业务规则回放 11:55，最近 15 分钟成功 5,608/5,857 单（95.75%），30 分钟成功率 97.35%，最后一分钟仍有 355 单成功。全局窗口内其他集群的成功交付稀释了海光故障。生产 Worker ERROR 规则另外要求部署或 Pod 名带有独立的 `prod` 或 `production` 标记，海光执行组和协调器的实际名称均未命中。按 229 个 Job 逐条核对，229 条 ROLE 级 ERROR 全部落在该规则筛选范围之外。

同期两次 Grafana ERROR 规则触发可由相应日志核实。12:01，控制面规则计入 13 条 ERROR，其中 11 条为预处理飞书消息上报，2 条为 `prefix_type`。12:32，Worker 规则计入 162 条 ERROR，分别来自 `cp16-prod-zw`（154 条）和 `cp16-prod-jke`（8 条）。后续验证告警覆盖时，应从生产 Worker 注册的集群或环境标签出发，逐个将已发生的故障 Job 与规则实际筛到的错误对账。[Worker SLS](https://sls.console.aliyun.com/lognext/project/k8s-log-c9838d6fa878b43c59a6d37586f0c0747/logsearch/athena?slsRegion=cn-shanghai)

同一窗口内，ARMS 中国区告警发送历史只记录一条通知成功，即 12:32:04 的上海积分退回积压，开放平台飞书告警群有对应卡片。卡片提示积压。按该规则回放 12:32 的 Prometheus，待处理 1 笔、失败 0 笔，最早申请时间 11:51:18。Prometheus 指标只有汇总数。上海 Zeus 日志中，本窗口唯一一条退款延期为客户任务 `877443906888645`，11:51:18 记录 `task_credit_refund_deferred`、`reason=LOCAL_CAPACITY`。对应 Athena Job `9408738` 在 11:51:18.039 因 `ROLE_DRAINED` 失败。这条送达的通知反映了本次故障至少一单的退款延迟，距该单失败约 41 分钟。[Athena 任务 9408738](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-job-detail?var-job_id=9408738)

## 2026-12-14 海光协调器换 Pod 后的分段恢复

**Why**　北京时间 23:39 起，海光执行组 `hygon-bw1000` 原协调器停止出现入队记录。23:45 的 Athena Ready 快照从上一采样的 303 台降至 0，机器看板同期仍收到约 2,559 张卡的遥测。23:40–23:45 没有成功终态，23:46 集中写入 130 条较早开跑的任务。样本 [14213809](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-job-detail?var-job_id=14213809) 于 23:39:26 留下缩略图上传日志，23:45:50 写成功终态。[海光成功率](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inf-stages-v2-draft?viewPanel=223&var-worker_group=hygon-bw1000&from=1797262500000&to=1797263520000) · [整组资源](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-machine-resources?var-cluster=hygon-bw1000&from=1797262500000&to=1797263520000)

**How to apply**　对齐物理 GPU 遥测、逻辑 Worker Ready、协调器入队、发布日志、Athena 终态和新单 GPU 开跑。按 Pod 后缀及 ReplicaSet 区分替换与模板切换。此例新协调器沿用同一 ReplicaSet，23:48:35 记录 Redis 连接超时，23:49 恢复派发，新启任务最早于 23:50:25 写成功。恢复时分别核对旧单补报、新单成功和仍占并发的旧单。原 Pod 被替换的触发操作需 Kubernetes 或发布平台审计确认。[Worker 日志](https://sls.console.aliyun.com/lognext/project/k8s-log-c9838d6fa878b43c59a6d37586f0c0747/logsearch/athena?slsRegion=cn-shanghai)
