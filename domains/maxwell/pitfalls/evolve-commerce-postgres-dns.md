---
name: evolve-commerce-postgres-dns
type: pitfall
created: 2026-12-04
updated: 2026-12-17
tags: [maxwell, evolve, commerce, ack, postgresql, dns]
links: [evolve-migration-configmap-runtime-boundary]
---

# EVOLVE 与 Commerce 同时解析数据库域名失败

**Why:** 同一 PostgreSQL hostname 可以服务于两个独立逻辑库。2026-12-04 在上海 ACK 分别查到 EVOLVE Worker 领取任务、投影结果，以及 Commerce 就绪检查、outbox、支付回调重试报 DNS 解析错误。EVOLVE Worker 当时仍显示 Ready。PolarDB 实例状态显示运行中，连接面板没有返回可用地址，因此地址变更、地址记录及 ACK 内解析链路尚未定因。

**How to apply:** 从 [上海 ACK maxwell 工作负载](https://cs.console.aliyun.com/#/k8s/cluster/c9838d6fa878b43c59a6d37586f0c0747/v2/workload/deployment/list?type=deployment&clusterType=ManagedKubernetes&profile=Default&state=running&region=cn-shanghai&ns=maxwell) 分别沿 DEV EVOLVE Worker、Commerce Deployment 的 Pod → 日志查证；核对实际接流量的环境和各自数据库配置。复查本次历史日志时，以 2026-12-04 15:48–15:53（北京时间）为入口。历史 EVOLVE 逻辑库及 Secret 来源见 [迁移 ConfigMap 与 Runtime 边界](../refs/evolve-migration-configmap-runtime-boundary.md#2026-11-05实际在线数据库与空间口径查证)。

- 从 [北京 PolarDB 的数据库连接面板](https://polardb.console.aliyun.com/cn-beijing/cluster/pc-2zemufe66p6g9lc6h/basicInfo) 核对旧域名是否仍在服务。有变更时先核实各逻辑库的权威写入位置，再从实际应用所在网络验证解析、端口和应用角色连通。若只在 Pod 解析失败，对比同 VPC 节点、ACK 默认 DNS 以及一个已知正常的内网域名，定位 CoreDNS、上游 DNS 或 VPC 解析范围。
- 连接配置更新后，按现有发布方式让所有消费它的容器加载新值。验收看 EVOLVE 领取与结果落库，以及 Commerce 就绪、outbox 和回调积压；回调先按渠道事件或订单标识对账，再按原有幂等机制处理剩余失败。

## 2026-12-04：同实例换连接入口的查证与切换

**Why:** 原域名解析失败时，可以在 PolarDB 控制面找同一实例的现有读写入口。切换前要核对两个业务数据库都在实例内，同时验证上海 ACK 能通过该私网入口连接。控制面列出地址不代表 Pod 所在网络已经可达。

**How to apply:** 在华北2（北京）用 [DescribeDBClusterEndpoints](https://api.aliyun.com/api/polardb/2017-08-01/DescribeDBClusterEndpoints) 核对端口、网络类型与可写入口，用 [DescribeDatabases](https://api.aliyun.com/api/polardb/2017-08-01/DescribeDatabases) 核对两个原逻辑库。实例 ID 从上文控制台链接取得，地址与库清单以实时回读为准。上线前在上海 ACK 用原应用账号确认目标库、可写路由和现有业务数据。

- EVOLVE 由 API、Worker 共同读取 `dev-maxwell-evolve-secret` 的 `EVOLVE_DATABASE_URL`；Commerce Deployment 将 `dev-maxwell-commerce-config` 的 `config.yaml` 用 `subPath` 挂载到 `/app/configs/config.yaml`。配置的现行引用以 [上海 ACK maxwell 工作负载](https://cs.console.aliyun.com/#/k8s/cluster/c9838d6fa878b43c59a6d37586f0c0747/v2/workload/deployment/list?type=deployment&clusterType=ManagedKubernetes&profile=Default&state=running&region=cn-shanghai&ns=maxwell) 的 YAML 为准。更新实际配置来源后，三个 Deployment 都需要重建相应 Pod 才会加载新值。
- 同实例换地址的回退是恢复上一份可用配置并重建 Pod。旧地址失效时，回退选项应是切换前已经从应用网络验证的同实例备用入口。若目标是另一实例，需另行核对复制与单写边界，目标写入后回切依赖反向同步或对账。

2026-12-04 的交叉验证中，控制面在同一北京实例列出了两个原逻辑库。上海 Commerce Pod 能解析控制面返回的两个私网入口，但到两者的 TCP 5432 均超时。后续从相同 Pod 复测，先对照 [跨 VPC 路由查证方法](../../../global/refs/aliyun-vpc-peering-redis.md) 检查去回路由、源地址及白名单，再验证数据库认证。超时本身不足以定位丢包点。

## 2026-12-16 上海 DEV EVOLVE 到北京 PolarDB

**Why:** 2026-11-05 的连接核验记录显示，DEV EVOLVE 使用北京 PolarDB 的原公网入口。2026-12-16，部署引用的旧域名已从当前连接地址列表消失，在上海 ACK 的 CoreDNS 和两个阿里云上游解析器均返回 `NXDOMAIN`。同节点探针仍能解析 Kubernetes Service 和原实例的两个现用私网入口，但后者的 TCP 5432 在 API 与 Worker 所在子网都失败。只换数据库主机名会把 DNS 错误变成连接失败。公网入口的变更时间和变更方需从有权限的操作审计复查。

**How to apply:** 对照 [上海 ACK 源 VPC 路由表](https://vpc.console.aliyun.com/vpc/cn-shanghai/route-tables/vtb-uf63pwz152qv3hb4yaebc)、[北京数据库交换机关联路由表](https://vpc.console.aliyun.com/vpc/cn-beijing/route-tables/vtb-2zefawolq1xbi58p50dvr) 和 [实例现有连接入口](https://polardb.console.aliyun.com/cn-beijing/cluster/pc-2zemufe66p6g9lc6h/baseInfo)。按实际源交换机和 DNS 查得的目的 IP 做最长前缀匹配，核对动态路由、默认下一跳、CEN 两端路由关联及回程和白名单。不要用工作负载 Ready 判定数据库正常。

- 当时上海生效路由表无覆盖数据库交换机的私网路由，目的地址匹配 NAT 默认路由。北京侧已有指向转发路由器的 `10.0.0.0/8` 回程条目，数据库白名单也包含该网段。已有回程条目仅证明 VPC 配置，仍需查 CEN 是否能把流量送回实际源子网。[CEN 跨地域路由核验](https://help.aliyun.com/zh/cen/user-guide/manage-inter-region-connections/)
- 两端 `ListTransitRouterVpcAttachments` 返回 `Forbidden`，针对上海路由表与原实例单个读写入口的 `CreateRouteEntry` 预检返回 `Forbidden.RAM`。本次没有路由写入，EVOLVE 仍待恢复。网络管理员核实两向 CEN 后，可先为当前读写入口验证最小范围私网路由，再从上海 DEV Pod 用原应用身份验证原逻辑库的读写入口，然后更新共享 Secret、重建 API 和 Worker，并独立核对领任务及结果落库。[路由预检说明](https://help.aliyun.com/zh/vpc/developer-reference/api-vpc-2016-04-28-createrouteentry)

## 2026-12-17 网段重叠时的替代路径

**Why:** 同一个 CEN 转发路由表需要为相同目的前缀选定路径。两个地域都使用同一段地址时，当前生效的下一跳会随路由传播和连接变化。北京回程应依据真正发起数据库连接的源 IP，而不是应用所在节点池的标签。

**How to apply:** 先从应用实际运行环境核对源地址，再用北京回程的最长前缀匹配检查跨地域连接和 CEN 关联表。以下是待验证的设计选择，执行前核对地域、账户、已有路由和所需权限。

- 已有私网通路可达时，短期可让双副本内网 TCP 代理在已验证的无冲突子网出站，应用通过独立的内部 Service 访问代理。按代理的实际出站源地址核对回程，限制代理的访问范围，并让代理使用 PolarDB 当前读写域名。
- 如果只需沪京两 VPC 点对点访问，先核对两侧全部网段和已有路由，再评估跨地域对等连接。北京侧若需要同时访问沪港相同地址段，改用服务级入口或独立的地址转换。[VPC 对等连接](https://help.aliyun.com/zh/vpc/vpc-peer-to-peer-connection)
- 如果保留 CEN，可将访问数据库的来源经 VPC NAT 转成全网唯一的私网地址，只为转换后的来源建立回程和白名单。需要避开共享 CEN 时，可评估上海 PrivateLink 接口终端节点连接北京 NLB 和双副本 TCP 代理，代理再访问数据库私网入口。[VPC NAT 网关](https://help.aliyun.com/zh/nat-gateway/user-guide/what-is-a-vpc-nat-gateway) · [跨地域 PrivateLink](https://help.aliyun.com/zh/privatelink/privatelink-cross-region-connectivity)

## 2026-12-17 北京 EVOLVE 单逻辑库迁到上海的可行性

**Why:** EVOLVE 的数据库可以与北京共享实例上的其他逻辑库分开迁移。如果应用和目标库在同一上海 VPC，应用到目标库的连接不再依赖原沪京 CEN 路径。源库导出和目标库导入可在各自能私网访问数据库的执行环境进行，通过批准的加密渠道中转归档。

**How to apply:** 从 [上海 `maxwell-dev` RDS PostgreSQL](https://rdsnext.console.aliyun.com/detail/pgm-uf6atyc50cc6tbcw/basicInfo?region=cn-shanghai) 回读地域、VPC 和数据库列表。2026-12-17 只读检查时，该实例与上海 DEV ACK 同 VPC，数据库清单没有 `dev_maxwell_evolve`。在审批迁移前验证应用 Pod 到目标入口的解析、TCP 和认证，核对源库实际容量、扩展、角色及目标容量。

- 如可停写，优先演练 `pg_dump`、`pg_restore` 的单库导出恢复。正式切换时暂停 EVOLVE API 写入和 Worker 消费，确认已无其他写入方后生成最终归档。验收关键表和任务状态、序列、扩展、角色授权与 `evolve_schema_migrations`，再切换共享 Secret。API 和 Worker 留在上海时沿用其原 NAS，验收时检查一份原有产物的读回。目标开放写入后，回切需先同步或对账新增数据。[PostgreSQL 单库导出文档](https://www.postgresql.org/docs/17/app-pgdump.html)
- 如果需要尽量缩短停写，可评估 DTS 结构、全量和增量迁移。2026-12-17 北京共享源实例配置显示 `wal_level=replica`，该参数变更标注需重启。DTS 文档要求 `logical`。优先评估单库导出，避免为了单个 DEV 库先重启共享实例。[PolarDB PostgreSQL 到 RDS PostgreSQL 的 DTS 前置要求](https://help.aliyun.com/zh/dts/user-guide/migrate-data-from-a-polardb-for-postgresql-cluster-to-an-apsaradb-rds-for-postgresql-instance)

## 2026-12-17 DEV EVOLVE 正式迁入上海

**Why:** 使用单库逻辑导出避开了共享源实例修改 `wal_level` 的重启要求。正式操作回读表明，上海 DEV Pod 当时已能连接北京的现用私网入口和上海目标，旧域名仍返回 `NXDOMAIN`，因此可在上海 ACK 内直接做受限的单库复制。Docker Hub 镜像拉取超时，改用已缓存的 EVOLVE Alpine 镜像和阿里云镜像站的 Alpine 签名 PostgreSQL 客户端包后完成操作。

**How to apply:** 复核 [上海 RDS 目标库](https://rdsnext.console.aliyun.com/detail/pgm-uf6atyc50cc6tbcw/dataManage/databaseList?region=cn-shanghai) 的状态和授权，并对照 [DEV ACK Deployment](https://cs.console.aliyun.com/#/k8s/cluster/c9838d6fa878b43c59a6d37586f0c0747/v2/workload/deployment/list?type=deployment&clusterType=ManagedKubernetes&profile=Default&state=running&region=cn-shanghai&ns=maxwell) 的启停、Secret 版本与新 Pod。恢复演练和正式复制分别校验表行数、序列和迁移台账。跨云产品恢复前验证字符集、排序规则，以及业务 schema 之外的对象是否存在业务依赖。

- 迁入时按源库 `UTF8/C/C` 创建目标库，验证源库 `cron` 在本库登记的任务数为零。复制业务 `public` schema，源端平台扩展留在原实例。正式提交前的原库与上海库逐表校验为 37 张业务表、8,170 行和 47 个迁移版本，复制前后源库额外连接数为零。
- 北京时间 11:40:51 更新 DEV 共用的 `EVOLVE_DATABASE_URL`。API 与 Worker 恢复至各 1/1，上海库回读到两组新 Pod 客户端。切换后的现有结果投影任务已落库，投影队列复测为零，API 健康通过，抽查 12 个历史 NAS 产物的内容哈希全部一致。此次验收使用已有投影，无新发起的评估 Run。
- 北京原库和隔离演练库保留。源库回退连接保存在 DEV 的临时迁移 Secret，按既有权限与回退窗口管理。新库已有结果写入，需要回切时先对账或同步新增数据，再启动旧库的写入方。
