---
name: evolve-commerce-postgres-dns
type: pitfall
created: 2026-12-04
updated: 2026-12-04
tags: [maxwell, evolve, commerce, ack, postgresql, dns]
links: [evolve-migration-configmap-runtime-boundary]
---

# EVOLVE 与 Commerce 同时解析数据库域名失败

**Why:** 同一 PostgreSQL hostname 可以服务于两个独立逻辑库。2026-12-04 在上海 ACK 分别查到 EVOLVE Worker 领取任务、投影结果，以及 Commerce 就绪检查、outbox、支付回调重试报 DNS 解析错误。EVOLVE Worker 当时仍显示 Ready。PolarDB 实例状态显示运行中，连接面板没有返回可用地址，因此地址变更、地址记录及 ACK 内解析链路尚未定因。

**How to apply:** 从 [上海 ACK maxwell 工作负载](https://cs.console.aliyun.com/#/k8s/cluster/c9838d6fa878b43c59a6d37586f0c0747/v2/workload/deployment/list?type=deployment&clusterType=ManagedKubernetes&profile=Default&state=running&region=cn-shanghai&ns=maxwell) 分别沿 DEV EVOLVE Worker、Commerce Deployment 的 Pod → 日志查证；核对实际接流量的环境和各自数据库配置。复查本次历史日志时，以 2026-12-04 15:48–15:53（北京时间）为入口。历史 EVOLVE 逻辑库及 Secret 来源见 [迁移 ConfigMap 与 Runtime 边界](../refs/evolve-migration-configmap-runtime-boundary.md#2026-11-05实际在线数据库与空间口径查证)。

- 从 [北京 PolarDB 的数据库连接面板](https://polardb.console.aliyun.com/cn-beijing/cluster/pc-2zemufe66p6g9lc6h/basicInfo) 核对旧域名是否仍在服务。有变更时先核实各逻辑库的权威写入位置，再从实际应用所在网络验证解析、端口和应用角色连通。若只在 Pod 解析失败，对比同 VPC 节点、ACK 默认 DNS 以及一个已知正常的内网域名，定位 CoreDNS、上游 DNS 或 VPC 解析范围。
- 连接配置更新后，按现有发布方式让所有消费它的容器加载新值。验收看 EVOLVE 领取与结果落库，以及 Commerce 就绪、outbox 和回调积压；回调先按渠道事件或订单标识对账，再按原有幂等机制处理剩余失败。
