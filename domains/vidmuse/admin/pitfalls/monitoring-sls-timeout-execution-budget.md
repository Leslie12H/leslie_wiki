---
name: monitoring-sls-timeout-execution-budget
type: pitfall
created: 2026-12-04
updated: 2026-12-14
tags: [vidmuse, monitoring, maxwell, mcp, sls, execution-budget]
links: [monitoring-model-catalog-unavailable, monitoring-report-preflight-budget]
---

# SLS 取证反复超时耗尽 Monitoring Agent 运行预算

**Why:** SLS 告警恢复和 Monitoring Agent 调查有独立的状态。告警指标跌回阈值内时，Admin 仍可对这次恢复事件发起回溯调查。若查询偶发成功但多次超时，Run 会持续消费执行预算，最终以 `runtime_budget_exhausted` 失败。飞书只显示通用的 `runtime_error`，与模型目录失败的卡片可能相同。

**How to apply:** 从触发和恢复各自的飞书话题按事故 ID 对齐 Admin Outbox/Run。按 Run ID 完整分页读取实际 Worker 日志，组合 `runtime_run_terminal`、`mcp_tool_call_failed`、`tool_operation_terminal` 与 `model_operation_terminal`，按 tool-call ID 计数。以原始调用的耗时、请求标识和服务端回执区分跨网段传输、代理和下游 SLS 查询。客户端的 `context deadline exceeded` 只能确定调用在期限内未返回。核对实际镜像的执行预算与同期来源响应后，再判断应该优化分页、降低重复调用还是修复依赖。

## 2026-12-04 证据入口

- [15:09 触发话题](https://applink.feishu.cn/client/thread/open?open_chat_id=oc_a31e9e45e2594645c21954573619231f&open_thread_id=omt_1877eff6c14f1a79&thread_position=2)，事故 `sls-incident-008fc0268aea335369e0bf96839f9268b18edafa`，Outbox 4599，Run `run-a5f31f4f228834e64ac936829d37fee5`。同 Run 终态为 `runtime_budget_exhausted`，18 次 MCP 调用超时中，16 次是 SLS 查日志，2 次是读取告警上下文。
- [15:14 恢复话题](https://applink.feishu.cn/client/thread/open?open_chat_id=oc_a31e9e45e2594645c21954573619231f&open_thread_id=omt_1877e0a2d64f1a57&thread_position=2)，事故 `sls-incident-33bb0a252cd135e06bb820108b50405e1d6fdbd4`，Outbox 4600，Run `run-7b2ea9fa65c6b35886698329f2dffe06`。北京时间 15:31:25 以同码结束，19 个 SLS 查询出现 `context deadline exceeded`，24 个 SLS 工具调用在 Runtime 层记为成功。该 Run 的 45 次主模型请求均成功，未观察到报告准备工具调用。
- [生产 Admin SLS](https://sls.console.aliyun.com/lognext/project/k8s-log-c7c0ede6c71484f8da34a829954c50cd9/logsearch/vidmuse-admin?slsRegion=us-west-1) 关联两个 Outbox；[Maxwell Worker SLS](https://sls.console.aliyun.com/lognext/project/k8s-log-c9838d6fa878b43c59a6d37586f0c0747/logsearch/maxwell-dev?slsRegion=cn-shanghai) 查同 Run 的工具和终态；[实际 Worker 镜像对应的预算逻辑](https://github.com/world-sim-dev/maxwell-ai/blob/960a4886b5eb3addb344e3d0c899d91eb092bb17/services/agent-server/internal/modules/runtime/core/nodes/execution_budget.go)。
- [生产 MCP 容器日志](https://cs.console.aliyun.com/#/k8s/cluster/c7c0ede6c71484f8da34a829954c50cd9/v2/workload/deployment/detail/vidmuse/vidmuse-monitoring-mcp?region=us-west-1&ns=vidmuse) 双副本在事故窗口共记录 62 次成功 SLS 查询，服务端耗时 6–148 毫秒。[生产 MCP 公网代理](https://cs.console.aliyun.com/#/k8s/cluster/c7c0ede6c71484f8da34a829954c50cd9/v2/workload/deployment/detail/vidmuse/vidmuse-monitoring-mcp-edge?region=us-west-1&ns=vidmuse) 同期记录同路径的部分请求以 HTTP 499 结束。失败项没有带同一 tool-call ID 的服务端回执，具体阻塞阶段未确认。

## 2026-12-08 同类复发

- [20:39:50 触发话题](https://applink.feishu.cn/client/thread/open?open_chat_id=oc_a31e9e45e2594645c21954573619231f&open_thread_id=omt_1872725eea4f1bb2&thread_position=2)，事故 `sls-incident-bee342d2ca407495df02cd8dc2ebb47ecf3f10f5`。[Maxwell 原始 Trace](https://agent.sandaii.cn/threads?businessId=b020d1a5-f7c1-400b-8ade-f6132ebd5138&threadId=thr_01M9ATP3CEA0ETCZRAHKXQ5R9J&tab=trace)，Run `run-e2f3e9d61e01f42ef76af83f58cb42cc`。Admin 事故快照的告警窗口为北京时间 20:34:50 至 20:39:50，计数 64；调查结论为空。
- [Maxwell Worker SLS](https://sls.console.aliyun.com/lognext/project/k8s-log-c9838d6fa878b43c59a6d37586f0c0747/logsearch/maxwell-dev?slsRegion=cn-shanghai) 按上述 Run ID 检索 20:40:00 至 20:48:30。Worker 镜像 `7dbd734ff9f9abf504b8337ae2e46e135b280484`，20:47:10 的 `runtime_run_terminal` 为 `runtime_budget_exhausted`。14 次模型调用均已响应。11 次 MCP 调用因 `context deadline exceeded` 失败，含 2 次读取告警上下文、9 次查 SLS，每次约 30 秒；另 2 次查 SLS 成功。Run 未走到报告准备。
- 当 Admin 的 `runtimeDiagnosticCode`、`runtimeDiagnosticSummary` 和 `latest_acquisition` 为空时，仍按原始 Run Trace 确认真实终态与已执行的取证调用；空投影不能作为未执行工具的证据。
- [生产 MCP 入口代理](https://cs.console.aliyun.com/#/k8s/cluster/c7c0ede6c71484f8da34a829954c50cd9/v2/workload/deployment/detail/vidmuse/vidmuse-monitoring-mcp-edge?region=us-west-1&ns=vidmuse) 双副本容器日志显示，20:40 至 20:47 的 MCP POST 请求中，11 条 HTTP 499 均出现在 `vidmuse-monitoring-mcp-edge-5bf98d88fc-64w6m`，与 11 次 Worker 超时分别相差约 0–1.3 秒。同期两个 MCP 服务副本合计记录了两次 SLS 查询完成，耗时 69 ms 和 28 ms，接近两次 Worker 成功的时间。代理日志没有 tool-call ID，499 说明代理观察到客户端断开，具体卡点仍缺同一请求的服务端回执。

## 2026-12-14 复现跨节点 TCP 黑洞并恢复入口

**Why:** 某些入口代理到同一个 MCP 后端 Pod 的直连 TCP 握手超时。通过 ClusterIP 时只要选中该后端，相同代理就会间歇卡住，请求在 MCP 工具处理前已失败。两个曾经出问题的入口分别位于 us-west-1b 和 us-west-1a；另两台同节点池的入口分别跨这两个可用区访问两个后端均成功。节点 Ready、Terway 与 kube-proxy Running 只能证明进程状态，无法排除这一条数据面路径。

**How to apply:** 先以 Worker 日志按外部 MCP URL 和 tool-call ID 区分响应、工具错误与超时。通过 ACK 工作台分别从每个 edge Pod 请求本地代理、MCP Service 和每个后端 Pod 的 /healthz，再用 TCP 连接探测确认是否在建连前阻塞。仅排除已知节点后，要重新做完整矩阵，因为替换 Pod 也可能被安排到另一个不可达节点。紧急恢复可只修改入口 Deployment 的调度约束，保留两个已经通过全矩阵的节点并跨节点分散；节点侧归因完成后，再取消临时限制。ACK 的网络诊断会要求同意采集节点及组件日志。

- [DEV Worker SLS](https://sls.console.aliyun.com/lognext/project/k8s-log-c9838d6fa878b43c59a6d37586f0c0747/logsearch/maxwell-dev?slsRegion=cn-shanghai)，北京时间 2026-12-12 14:59:55 至 2026-12-14 14:59:55，生产 MCP endpoint 上 371 条独立 timeout 事件和 253 条 MCP 完成事件。截图三项的超时与完成分别为 SLS 264 / 206，告警上下文 61 / 21，报告准备 7 / 3。完成事件只表示传输完成，业务工具可能返回校验错误或有效空结果。
- [生产 ACK 入口 Deployment](https://cs.console.aliyun.com/#/k8s/cluster/c7c0ede6c71484f8da34a829954c50cd9/v2/workload/deployment/detail/vidmuse/vidmuse-monitoring-mcp-edge?region=us-west-1&ns=vidmuse)。故障源 edge Pod `172.17.3.10` 和 revision 24 的 `172.16.149.55` 到 `172.17.17.212:19092` 的健康请求分别 0/5，同两源到 `172.16.149.48:19092` 都为 5/5。原故障源直连坏路径的 TCP 和 ICMP 均超时。普通 ClusterIP 和 Nginx /healthz 都出现间歇失败。
- 生产 revision 25 探测时有两个 Ready/Available 的代理，分布在 `us-west-1.172.17.7.248` 和 `us-west-1.172.16.176.41`。实际两个代理对本地 Nginx、MCP Service 和两个后端各探测 5 次，合计 40/40。公网 16/16 迅速返回预期的未携带凭据的 HTTP 401。生产基础设施变更仅作用于 edge Deployment 的调度 placement。保留节点网络故障调查，底层丢包组件尚未定位。
- [公网带鉴权的业务指标探针](https://github.com/world-sim-dev/vidmuse-monitoring-mcp/actions/runs/49232521892) 完成了 Kubernetes Pod 查询，后续因探针在 default 命名空间没找到按旧命名匹配的 prod-zeus Pod 而停止。结果不可计为业务指标探针全通过。
- 生产 `vidmuse-monitoring-mcp-ingress` NetworkPolicy 明确允许同命名空间带入口代理标签的 Pod 访问 TCP 19092。两个故障源节点的 kube-proxy 与 terway-eniip 都在运行且未重启。现有证据将故障定位到 Pod 间网络路径，尚未定位 CNI、ENI 或 VPC 的具体丢包点。
- [DEV Worker 实际技术复验](https://agent.sandaii.cn/threads?businessId=b020d1a5-f7c1-400b-8ade-f6132ebd5138&threadId=thr_01M9SP5J65EC93BPK18QKCTDPB&tab=trace)。生产入口上的 SLS 实查在 Trace 中耗时 419 ms，有效 `lifecycle:4896` 告警上下文耗时 12.2 秒，两个 Run 均完成。事故键用作 alert_id 时及时返回原告警不存在，属于应用层 404。15:06:45–15:13:23 Worker 对该入口观察到 3 次传输完成和 0 次传输失败。模型未发出空对象的报告准备请求，本轮没有正式报告端到端回执。

## 2026-12-14 生产网络与报告链路复测

**Why:** 入口调度恢复后，旧节点的跨节点故障路径仍可复现。报告预检拒绝也会出现在工具失败统计中。只有拿到 `prepared`、正式 Run 终态和 Admin 落库回执，才能确认报告流程恢复。

**How to apply:** 在生产 NetworkPolicy 已允许的命名空间用限次、限时、自动清理的 Job 固定源节点，逐个直连同一批后端 Pod，再从同节点换源 Pod IP。对已恢复的历史事故按事故键发起 `dashboard_only` 重分析，核对新代次的工具输出、Admin 保存时间和通知抑制回执。GitHub [重分析工作流](https://github.com/world-sim-dev/vidmuse-admin/actions/runs/49234480833) 在获取 ACK kubeconfig 时因 `InvalidAccessKeyId.NotFound` 失败，尚未排队。此次改用已登录的生产 Admin 工作台执行同一条重分析命令。

- 北京时间 15:24 和 15:28，`arms-prom` 探针从 `us-west-1.172.16.149.43`（先后两个源 Pod IP）和 `us-west-1.172.17.243.218` 访问 `172.17.17.212:19092` 均为 0/5 且 TCP 建连超时，访问另一个后端 `172.16.149.48:19092` 均为 5/5。对照源 `us-west-1.172.16.176.41` 到两个后端各 5/5。[生产 ACK 入口 Deployment](https://cs.console.aliyun.com/#/k8s/cluster/c7c0ede6c71484f8da34a829954c50cd9/v2/workload/deployment/detail/vidmuse/vidmuse-monitoring-mcp-edge?region=us-west-1&ns=vidmuse) 仍为 revision 25，两个副本均 Ready。具体丢包点仍缺双端抓包证据。
- [正式报告复测 Trace](https://agent.sandaii.cn/threads?businessId=b020d1a5-f7c1-400b-8ade-f6132ebd5138&threadId=thr_01M9SPZVZDNXC4TF4M6K757VSJ&tab=trace) 对应已恢复事故 `sls-incident-fbce4929f75544a1e6bf8483e86dfd3296565b4a` 和 Run `run-93c766d5e39ab0b33667f07eced5dbcc`。报告准备前的 18 次 MCP 调用均完成传输。三次 `monitoring_prepare_incident_report` 均在传输期限内响应，前两次返回 `report_preflight_rejected`，第三次在 9.47 秒返回 `prepared`。Admin 于北京时间 15:29:42 保存非空报告，事故分析状态为 `analysis_completed`，`proof_status=supported`，`root_cause_verified=false`。
- Admin 的只读 `verify_monitoring_incident_dashboard_backfill` 首次仅 `runtime_readiness` 失败，当次未保留阻塞码。随后两次读到 `ready=true`，最后一次完整验收退出码 0，事故恢复状态、调查结论、遥测证据、运行时就绪、dashboard-only 策略及历史通知围栏均通过。此次没有新增飞书发送回执。

## 2026-12-14 后续定位与修复方案

**Why:** 旧节点访问同一 Pod IP 的 TCP 握手失败，需要检查 SYN 和 SYN-ACK 各自经过的网络路径。ACK 网络诊断用实际配置模拟路径，适合定位显式配置错误，动态丢包要用同一五元组的实际观测定位。

**How to apply:**

1. 保留入口调度隔离。复用已获 NetworkPolicy 允许的限次探针，重新读取本轮 Pod IP、节点名、ENI ID 和 vSwitch。对 `TCP 19092` 分别做失败路径、同源成功路径和健康源对照。使用当下仍 Running 的 Pod IP 运行 [ACK 网络诊断](https://www.alibabacloud.com/help/en/ack/ack-managed-and-ack-dedicated/user-guide/network-diagnostics)。该操作会运行诊断采集器。
2. 用同一五元组和时间窗在源、目的 Pod 网络命名空间和对应 ENI 路径观察 SYN/SYN-ACK，并先用健康路径验证抓包点可见。结合 Terway 策略丢弃事件判断 Pod 到 ENI 的异常。若抓包将范围缩到云侧，核对 ENI IP 绑定、实际安全组规则、vSwitch ACL 和正反向路由。[ACK 抓包 SOP](https://help.aliyun.com/en/ack/ack-managed-and-ack-dedicated/support/pod-troubleshooting) · [VPC Flow Log](https://www.alibabacloud.com/help/en/vpc/vpc-flow-logs)
3. 有规则命中或配置差异时，修具体规则和配置。故障确认局限在旧节点时，在变更窗口补足容量并验证新节点，再检查 PDB、本地卷与调度约束，逐台 cordon、drain 和替换。新节点复现同路径时，保留节点和 ENI 证据，交 ACK/VPC 支持检查公共网络路径。[ACK 节点移除](https://www.alibabacloud.com/help/en/ack/ack-managed-and-ack-dedicated/user-guide/remove-a-node)
4. 修复后复查节点到每个 MCP Pod IP 和 ClusterIP 的连通矩阵，验收至少覆盖新 Pod IP 与跨可用区路径。再让一份入口副本使用验证过的节点，从真实 Worker 验证工具和报告回写，确认稳定后解除临时调度约束。出现同类 TCP 超时或副本不足时，恢复已验证的入口 placement。

## 2026-12-14 目标节点与 Pod 同时抓包

通过 [目标 ECS 实例](https://ecs.console.aliyun.com/server/i-rj9j6whcpft5e47mk7ig/detail?regionId=us-west-1) 的云助手，使用机器已有的 `tcpdump` 同时观察宿主机 `any` 和目标 Pod 的网络命名空间。先核对节点和容器 IP，按目标 IP、目标端口和测试源端口过滤 SYN、SYN-ACK 与 RST，只输出包头摘要。源端在已有 NetworkPolicy 放行的 `arms-prom` 用限时 Job 从三台节点各发 3 次请求，成功对照用于验证两处抓包点。 [ACK 抓包 SOP](https://help.aliyun.com/en/ack/ack-managed-and-ack-dedicated/support/pod-troubleshooting)

- 北京时间 17:27:57 开始采集。`us-west-1.172.16.149.43` 上的 `172.16.185.120`（41411–41413）与 `us-west-1.172.17.243.218` 上的 `172.17.251.237`（41421–41423）各发起 3 次连接。目标宿主机 `172.17.7.248` 对每个故障源各看到 6 个 SYN，包含重传。目标 Pod `172.17.17.212:19092` 的抓包里没有这 6 条连接的 SYN，宿主机也没有看到对应 SYN-ACK。
- 对照源 `172.16.180.168` 位于 `us-west-1.172.16.176.41`，3 次均得到 HTTP 200，宿主机和目标 Pod 均看到握手请求和响应。故障范围缩小到目标节点看见 SYN 后、目标 Pod 收到 SYN 前的路径。定位具体钩子或规则需要继续查宿主机接口及 Terway 数据面。
- 北京时间 17:31:27 第二轮复现。`172.16.149.55` 和 `172.17.251.237` 的 6 次连接全部失败，目标宿主机见到 12 个 SYN（含重传）。目标节点 `terway-eniip-kl688` 的 Cilium monitor 对目标 endpoint `3374` 记录 12 条 `Policy denied`，源身份均为 `world-ipv4`，目标身份 `10425`，丢弃点 `bpf_lxc.c:2138`。目标 Pod 仅抓到健康对照的 3 个 SYN 和 3 个 SYN-ACK，探针得到 3/3 HTTP 200。采集点报告的内核丢包计数均为 0。
- 独立回读 NetworkPolicy `vidmuse-monitoring-mcp-ingress`，现行策略允许 `arms-prom` 命名空间进入 TCP 19092，并核对了该命名空间的实际标签。本轮证实故障探针的直接失败点是目的节点 Cilium 入站策略按 `world-ipv4` 拒绝。尚未确定源 Pod 的身份是因未发布、未下发还是因数据面查找失败而不可用。后续应在复现探针仍 Running 时对比其源端 endpoint 身份、目标代理用户态 IP cache 和目标内核 BPF IP cache。[Cilium IP cache 排障](https://docs.cilium.io/en/stable/operations/troubleshooting/)

## 2026-12-14 存活探针确认旧节点未加入 Cilium 链

**Why:** 集群 `eni-config` 已设置 `network_policy_provider=ebpf`、`disable_network_policy=false`。两个故障源节点仍处于 `veth` 且 `has_cilium_chainer=false`，实际 CNI 配置只有 Terway，策略容器没有 Cilium socket。健康对照同样是 `veth`，但同时加载 `cilium-cni`、运行 Cilium agent，且 `has_cilium_chainer=true`。四台节点的 Terway 镜像均为 `v1.17.7`。该版本会保留旧节点的 chainer 状态，`veth + ebpf + has_cilium_chainer=false` 进入策略容器健康检查分支。常规重启会读取同一生成态标记。[Terway v1.17.7 保留旧节点行为](https://github.com/AliyunContainerService/terway/blob/683a32970b772b598defcd0b1ba438566c0d818f/cmd/terway-cli/cni_linux.go#L34-L87) · [策略引擎启动分支](https://github.com/AliyunContainerService/terway/blob/683a32970b772b598defcd0b1ba438566c0d818f/cmd/terway-cli/policy.go#L104-L129)

- 北京时间 17:36–17:39 用同命名空间的存活 Pod 对照。`172.16.185.120` 与 `172.17.3.11` 没有 CiliumEndpoint，目标 `172.17.7.248` 上用户态和内核 IP cache 均无其 /32。健康源 `172.16.180.168` 有 identity `1950`，在 CiliumEndpoint、目标用户态和 BPF IP cache 三处一致。两台旧源的 Pod 均可访问另一个 MCP 后端。这一差异发生在源节点身份发布，目标 Cilium 之前抓到的 `world-ipv4` 是后果。
- 北京时间 17:40:17 的排空评估显示，`172.17.243.218` 上有三项单副本 Deployment：`alicloud-monitor-controller`、`new-api-c-master`、`prod-analyze-feedback-deployment`。其中监控控制器有硬 node affinity。`172.16.149.43` 仍承载可用 MCP 后端及 CoreDNS。直接排空任一节点都有业务影响。

**How to apply:** 将变更范围放在 ACK 节点池。先在 `172.17.243.218` 所属节点池按现行支持配置新增一台验证节点，保持旧节点承载流量。验收新 Pod 的 `CiliumEndpoint`、目标 BPF IP cache 和到两个 MCP 后端的健康请求，再安排单副本迁移和逐台替换。节点能力文件、内核缓存与 Cilium 系统 CRD 属于运行时管理状态。[ACK Terway 变更边界](https://www.alibabacloud.com/help/en/ack/ack-managed-and-ack-dedicated/user-guide/work-with-terway) · [ACK 节点移除](https://www.alibabacloud.com/help/en/ack/ack-managed-and-ack-dedicated/user-guide/remove-a-node)

## 2026-12-14 ACK 新节点验证

- 北京时间 17:43:36，`vidmuse-runner-pool` 原有两台节点且采用自动伸缩。验证 Job 只匹配该节点池，并排除两台既有节点的 hostname。Pod 事件 `TriggeredScaleUp` 记录伸缩组从 2 台到 3 台，请求只需 1 台按量实例。保持节点池原有伸缩模式和上下限。 [ACK 伸缩活动](https://cs.console.aliyun.com/#/k8s/cluster/c7c0ede6c71484f8da34a829954c50cd9/v2/nodePool/np25f4d4315b154453b29c69d49f22abec/info?tab=scaleActivities&region=us-west-1)
- 本轮唯一新增节点为 `us-west-1.172.16.185.165`（`i-rj9fxo854uka1reva91s`，us-west-1a），通过 Node Ready、Terway 两容器 Ready 和实际 CNI 读回。新节点使用 `datapathv2` 和 `cilium-cni`，`has_cilium_chainer=true`。探针 `172.16.185.174` 的 CiliumEndpoint 身份为 `15509`，目标节点 `172.17.7.248` 的用户态及内核 IP cache 回读一致。探针对两个 MCP Pod IP 及 MCP Service 各取得 5/5，合计 15/15。入口 revision 25 有两个 Ready 副本。 [新节点实例](https://ecs.console.aliyun.com/server/i-rj9fxo854uka1reva91s/detail?regionId=us-west-1)
- 北京时间 17:46:11，`172.17.243.218` 上的九个非 DaemonSet Pod 都仍在运行。三个单副本 Deployment 的节点选择与硬亲和均匹配新节点。其中 `new-api-c-master` 使用 `Recreate`，单副本重建有可用性窗口，需要确认迁移安排后再操作。其余两项为 RollingUpdate。探针完成连接后继续存活约 10 分钟，方便读取 endpoint，之后按原有自动伸缩策略管理新节点。

## 2026-12-14 旧节点停止调度与 Zeus 分步迁移

- 北京时间 17:52:02，通过 ACK 的调度设置将 `us-west-1.172.17.243.218` 标为不可调度，回读 `spec.unschedulable=true`，节点继续 Ready。替代节点 `us-west-1.172.16.185.165` 上创建了只绑定该节点的限时保留探针，17:53:02 对两个 MCP 后端及 ClusterIP Service 各 5/5。探针约在 18:13 结束。 [目标节点池](https://cs.console.aliyun.com/#/k8s/cluster/c7c0ede6c71484f8da34a829954c50cd9/v2/nodePool/np25f4d4315b154453b29c69d49f22abec/info?region=us-west-1)
- Zeus 原有 8 个就绪 Service 端点。先临时扩到 9，验证备用 Pod `prod-vidmuse-zeus-deployment-65c7d6f688-jnzdh` 在替代节点 Ready 且进入 Service。随后按原 Pod UID 对旧节点上的 `prod-vidmuse-zeus-deployment-65c7d6f688-j8bhr` 做 Eviction dry-run 并执行一次优雅驱逐。确认剔除旧 Pod 后仍有 8 个健康端点，再将 Deployment 恢复为 8 副本。北京时间 17:57:11 回读 8/8 Ready、8 个 Service 端点，新节点上的替代副本仍 Ready。MCP 入口 revision 25 保持两个 Ready 副本。 [Zeus Deployment](https://cs.console.aliyun.com/#/k8s/cluster/c7c0ede6c71484f8da34a829954c50cd9/v2/workload/deployment/detail/vidmuse/prod-vidmuse-zeus-deployment?region=us-west-1&ns=vidmuse)
- 北京时间 17:57:29，旧节点仍有 7 个非 DaemonSet 业务 Pod 在运行。三项单副本都仍就绪，其中 `new-api-c-master` 是 `Recreate`。多副本迁移以先补服务端点、再按 UID 驱逐、最后恢复原副本数为顺序。单副本的维护窗口仍待确认。

## 2026-12-14 旧节点排空与业务恢复

- 获准切换后，先按已有 RollingUpdate 策略滚动迁出两个单副本。`alicloud-monitor-controller` 和 `prod-analyze-feedback-deployment` 分别于北京时间 18:16:56 和 18:17:24 在 `172.16.185.165` 就绪。然后通过 ACK `DrainNodes` 仅排空 `172.17.243.218`，18:18:07 提交回执成功。
- 排空阶段 `new-api-c-master` 曾观察到 0 个可用副本，18:19:00 回读为 1/1，新副本位于 `172.16.185.165`。`new-api-c` Service 复核有 3 个就绪端点。18:19:13 复核旧节点没有活动非 DaemonSet Pod，仅余 8 个 DaemonSet Pod，仍为 Ready 且禁止调度。逐项检查的 8 个 Deployment 均达到期望可用数。 [已排空节点](https://cs.console.aliyun.com/#/next/clusters/c7c0ede6c71484f8da34a829954c50cd9/node/detail/us-west-1.172.17.243.218?region=us-west-1)
- 18:19:27 从替代节点的新探针 `172.16.185.180` 访问两个 MCP 后端和 Service 各 5/5，合计 15/15。MCP 入口 revision 25 有两个 Ready 副本。18:20 复查另一故障节点 `172.16.149.43` 仍可调度，承载可用 MCP 后端 `172.16.149.48:19092` 和一个 CoreDNS 副本。排空与 ECS 移除是两项独立操作，本次验收覆盖指定旧节点的业务排空。

## 2026-12-14 第二台旧节点排空与 MCP/CoreDNS 复验

- 北京时间 18:23:56 将 `172.16.149.43` 标为不可调度，确认 MCP 和 CoreDNS 各 2/2，再各临时扩为 3。新副本均位于 `172.16.185.165`，MCP 是 `172.16.185.181:19092`，CoreDNS 是 `172.16.185.179:53`。18:25 从两个实际 MCP 入口所在节点分别直连已验证两个后端和对应 Service。MCP HTTP 合计 30/30，DNS 对 MCP Service 名称的 UDP 与 TCP 查询各 18/18。排空前两个 Deployment 和 Service 均为 3/3，CoreDNS PDB 允许驱逐 1 个，MCP PDB 允许驱逐 2 个。
- 18:26:33，ACK `DrainNodes` 接受对 `172.16.149.43` 的排空。18:26:55 回读该节点为 0 个非 DaemonSet Pod。分别将排空期间由控制器额外补建的 MCP 和 CoreDNS Pod 标低删除成本，然后把两项 Deployment 恢复为 2，确保保留排空前已验证的两个端点。[第二台旧节点](https://cs.console.aliyun.com/#/next/clusters/c7c0ede6c71484f8da34a829954c50cd9/node/detail/us-west-1.172.16.149.43?region=us-west-1)
- 18:28:31，逐项回读的 9 个 Deployment 均达到期望可用数，`new-api-master` 在 `172.16.185.165` 以 1/1 恢复。18:29:02 确认 MCP 和 CoreDNS 均为 2/2，Service 各 2 个已验证端点。MCP 后端为 `172.16.185.181` 和 `172.17.17.212`，CoreDNS 后端为 `172.16.185.179` 和 `172.17.229.133`。排空后同样两台入口源复测均成功，HTTP 30/30、DNS UDP 18/18、DNS TCP 18/18。第二台节点仍为 Ready、不可调度，仅保留 8 个 DaemonSet Pod。
