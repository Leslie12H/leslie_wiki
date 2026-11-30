---
name: monitoring-digest-only-zeus-revision
type: pitfall
created: 2026-11-30
updated: 2026-11-30
tags: [vidmuse, zeus, monitoring, deployment, sls]
links: [vidmuse-zeus, monitoring-report-vs-chat-output, monitoring-problem-title-vs-incident-report]
---

# Zeus 限流告警与仅含摘要的镜像溯源

**Why:** 生产 Zeus 可用摘要部署。事故工作负载的镜像字段只有 `sha256:` 时，Monitoring Agent 可能完成日志调查，却因没有对应部署提交下的源码证据而无法通过报告预检。Zeus 的线程创建业务限流会写入 ERROR 日志，宽泛的业务告警也会统计这类拒绝。

**How to apply:** 先从飞书原始 SLS 告警和 Maxwell Run 固定区域、日志库、窗口与 Pod。取事故记录上的完整 `_image_name_` 摘要及 Pod UID，按镜像变体核对 GitHub Actions 的构建日志。区分 OCI 镜像索引、平台 manifest 和 image config 三种摘要，以日志中同类型的完整值与构建提交关联。接着核对该 SHA 的源码、堆栈行号和同区域发布回执。发布 workflow 的 `headSha` 可能对应 workflow 本身，部署标签和实际摘要应从任务日志核对。

查业务影响时，通过同一个 `traceId` 关联 ErrorLogger 拒绝记录和 DigestLogger 请求摘要，从后者的 `contextExtraInfo.principalId` 按 User 去重。限定同一 Controller 和方法算成功与拒绝，逐条对照同账号前 60 秒内是否存在成功创建记录。用完整分页或 SQL 聚合。原始日志接口的 `meta.count` 可能是当前页条数。

2026-11-30 美西样例可沿 [飞书事故卡](https://applink.feishu.cn/client/thread/open?open_chat_id=oc_a31e9e45e2594645c21954573619231f&open_thread_id=omt_1868fdcb0c8f9ce7&thread_position=2)、[原始 Run](https://agent.sandaii.cn/chat/thread?businessId=b020d1a5-f7c1-400b-8ade-f6132ebd5138&threadId=thr_01M8P92G8P7QS9DZ1M310WH598&presetId=8e049ce9-bba9-41cf-a98e-f357504e2e50)、[美西 SLS](https://sls.console.aliyun.com/lognext/project/k8s-log-c7c0ede6c71484f8da34a829954c50cd9/logsearch/vidmuse-zeus?slsRegion=us-west-1&startTime=1796043132&endTime=1796044032&queryTimeType=99&queryString=ExceedRateLimits)、[镜像构建](https://github.com/world-sim-dev/vidmuse-zeus/actions/runs/45837519076)、[生产发布](https://github.com/world-sim-dev/vidmuse-zeus/actions/runs/45838405753)及[对应提交的限流源码](https://github.com/world-sim-dev/vidmuse-zeus/blob/7a593af08d9c95f777c7600bcbea797331abf3d9/modules/domain/src/main/java/co/sandai/zeus/domain/agent/service/AgentService.java#L1791-L1805)。独立证据核对、正式报告重新生成和 Admin 验收分别以对应回执为准。
