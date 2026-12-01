---
name: sandai-platform-production-error-alerts-entrypoints
type: reference
created: 2026-11-16
updated: 2026-12-01
tags: [sandai, api-platform, sls, observability, alerting]
links: [sandai-api-platform-development-entrypoints]
---

# API 平台生产 ERROR 日志告警查证入口

## 为什么按地区和服务配置

2026-11-16 为生产 OpenAPI、Platform、Dispatcher 补齐 SLS ERROR 日志告警。同名日志库在上海和美国的级别采集方式有差异。上海可直接使用结构化级别字段。美国共享库同时采集普通日志文件和应用错误文件，实测同一异常可以在两份文件出现。确定美国范围时，应核对最新 Pod 前缀、实际文件路径与 Zeus Log4j2 的 ErrorFile 阈值。运行日志的正文关键词可能来自普通日志，不能直接当级别。

## 如何复核

1. 到两地 SLS 告警中心搜索「开放平台生产」，逐条回读日志源、服务前缀、窗口、阈值、启用状态和行动策略。配置会变，依控制台为准。[上海告警中心](https://sls.console.aliyun.com/lognext/project/k8s-log-c9838d6fa878b43c59a6d37586f0c0747/alertcenter?slsRegion=cn-shanghai) · [美国告警中心](https://sls.console.aliyun.com/lognext/project/k8s-log-c7c0ede6c71484f8da34a829954c50cd9/alertcenter?slsRegion=us-west-1)
2. 在各自的 `internal-alert-history` 按规则 ID 查执行结果。使用已保存查询回查有错误的历史窗口和当前安静窗口。样本数、告警状态和配置回执留在 API 平台工作区的 `monitoring/aliyun/production-error-alerts.md`。
3. 按规则配置核对 SLS 行动策略与飞书机器人归属。出现真实触发后，查通知记录和飞书消息确认送达，恢复消息同样需要回读。[SLS 告警日志字段](https://help.aliyun.com/zh/sls/fields-in-alert-rule-evaluation-logs)
4. 2026-11-16 按用户指定追加运维群。SLS Webhook 显示名由配置者填写。以飞书群设置中已有机器人的绑定确认实际群，再通过六条规则共用的行动策略增加目标。变更后重载策略，核对原渠道与新增渠道均存在。运维群和变更回执以工作区记录为准。

## 2026-11-16 业务限流也会记为 ERROR

**Why:** 上海 OpenAPI 的原始日志中，`GET /v1/assets/{id}` 在 `RateLimitHelper.checkRateLimit` 命中组织及接口维度的请求频率限制，`ErrorLogger` 将该异常以 ERROR 级别记录。异常映射为 HTTP 429 `ExceedRateLimits`。以日志级别匹配的规则会计入这类记录。

**How to apply:** 先按对应地区的规则回查 SLS，确认查询为 `Complete`，再用日志的异常栈和请求链路判定 HTTP 状态。看到 `tooManyRequests` 时回查调用入口，确认是哪个接口的限流。核对服务端 5xx 时用入口 HTTP 状态或独立指标，告警是否触发和送达可从告警历史分别核对。[上海 OpenAPI 规则](https://sls.console.aliyun.com/lognext/project/k8s-log-c9838d6fa878b43c59a6d37586f0c0747/alert/alert-1794831378-460578?slsRegion=cn-shanghai) · [Zeus 429 映射](https://github.com/world-sim-dev/zeus/blob/59b6561a80160de5be9c0227dd72ed2d2946fdee/modules/common/src/main/java/co/sandai/zeus/common/exception/ZeusServiceException.java#L123-L126)

## 2026-11-17 回查告警之外的请求与重试

**Why:** 2026-11-16 夜间的双区原始日志回查中，临时素材删除失败重试由 `UploadArtifactCleanup` 写为 WARN，V2 参数校验等客户端拒绝由 `RequestOutcome` 写为 INFO。美区 ALB 的生成状态轮询另有后端返回 429 的记录。只按 ERROR 查会漏掉这些类型。

**How to apply:** 固定时间窗，分别汇总应用事件与入口 HTTP 状态。对素材清理同时统计重试日志和去重后的素材键，元数据中的 Pod 用来确认 OpenAPI 或 Dispatcher 来源。对 V2 请求摘要按 `httpStatus`、`errorCode` 分组，字段未开放 SQL 时用计数加分页，并核对去重请求 ID。对 ALB 按目标域名、请求方法、路径、`status` 和 `upstream_status` 核对。先从对应实例的访问日志页签确认采集状态，只有已投递且能确认覆盖窗口的日志库可用于入口结论。[美国入口日志](https://sls.console.aliyun.com/lognext/project/k8s-log-c7c0ede6c71484f8da34a829954c50cd9/logsearch/alb_access_log_store?slsRegion=us-west-1) · [上海 ALB 访问日志状态](https://slb.console.aliyun.com/alb/cn-shanghai/albs/alb-bq1qujda99ty9r8wss/access-log)

## 2026-11-17 临时素材清理重试的下游取证

**Why:** 2026-11-16 夜间的国内与美国 `UploadArtifactCleanup` 日志均在同一 Zeus 镜像中指向 `ArtifactClient.deleteArtifact` 的未确认分支。按同一 trace 回查，所核对的双区清理请求都由上海 Athena API Service 执行。OSS 删除对象时返回 `403 AccessDenied`，详情指向 bucket ACL。Athena 回滚事务，访问日志仍记录 HTTP 200。Zeus 从业务响应中得不到删除成功确认，按代码重新排入 Redis 重试。具体生效访问策略需要沿 OSS 请求 ID 核对。

**How to apply:** 先用生产镜像 SHA 对齐 Zeus 异常行，再带 artifact UUID 和 trace 在上海推理日志库查 `oss2.api`、事务回滚、服务错误与 `http.access`。美区 Zeus 请求也可在这个日志库命中下游。核对 HTTP 状态的同时读取下游业务失败，后台重试次数按素材去重。对同时段的请求 400，先和验收台账按请求 ID 双向对账，再判断是否为预期负例。11 月 16 日美国 V2 的 155 条 400 均匹配当晚功能测试台账，400 用例断言均通过，台账入口为工作区 `.local/magi2-us-native-20261116-side/cases.csv`。[上海推理日志](https://sls.console.aliyun.com/lognext/project/k8s-log-c9838d6fa878b43c59a6d37586f0c0747/logsearch/inference-prod?slsRegion=cn-shanghai) · [Zeus 删除确认分支](https://github.com/world-sim-dev/zeus/blob/c0bb6a646725a633804754f57fcfbabb7492d517/modules/infra/src/main/java/co/sandai/zeus/infra/infer/ArtifactClient.java#L400-L415)

## 2026-11-17 异步生成失败的终态日志

**Why:** 已接单的生成任务失败时，Zeus `TaskMetrics` 用 INFO 记录 `task_finished`。2026-11-17 双区均查到 `result=failure`，同时应用 ERROR 与美国 ALB 5xx 查询均未命中。

**How to apply:** 在双区应用日志回查 `task_finished` 与 `result=failure`，按 `stage` 和去重后的 task ID 汇总。美国普通日志正文未开放 SQL 时，先计数再分页解析。用 task ID 对齐测试回执，命中现有记录后再用下游 trace 或 Job ID 确认原因。一次公共查询仍返回 200 时也可以取得失败终态。[Zeus TaskMetrics](https://github.com/world-sim-dev/zeus/blob/59b6561a80160de5be9c0227dd72ed2d2946fdee/modules/domain/src/main/java/co/sandai/zeus/domain/task/metrics/TaskMetrics.java#L157)

## 2026-11-17 上传暂存对象删除错误

**Why:** 2026-11-16 夜间两地出现 `OssClient` 的 `asset_staging_cleanup_failed`，对象键位于 `upload-staging/`，异常为 `S3Exception`。同一晚的 `UploadArtifactCleanup` 则沿 Athena 删除内联 artifact 并重新入队。上传暂存删除日志的业务操作和对象标识可从 `OssClient.deleteStaged` 回查。

**How to apply:** 用日志组件、事件名和对象键识别清理操作。暂存对象可按 object key 统计，内联 artifact 按 artifact UUID 去重并确认最后一次重试。获取上传 HTTP 结果时用请求 ID 或入口访问日志核对。仅有 `S3Exception` 类名时，通过对象存储侧请求回执核对具体状态码。[Zeus 暂存清理](https://github.com/world-sim-dev/zeus/blob/59b6561a80160de5be9c0227dd72ed2d2946fdee/modules/infra/src/main/java/co/sandai/zeus/infra/oss/OssClient.java#L346-L354)

2026-11-17 复查暂存清理时，SLS 收录时间排序与应用报错时间排序不同。确认最后一次发生时，读取结构化应用 timestamp 或美国普通日志行首时间并转为北京时间。保留收录时间和应用时间，避免把延迟写入当成复发。SLS 控制台 GetLogs 的 from/to 使用整数 Unix 秒，本次带小数的时间参数返回 InternalError。

## 2026-11-18 开放平台 HTTP 503 查证

**Why:** 共用 ALB 的实例指标汇总多个域名。SLS 全文查询中的 `httpStatus=503` 也可能匹配到时间戳或耗时里的 `503`。逐条解析出真实 HTTP 状态和请求 ID 才能给出 OpenAPI 应用的数量。

**How to apply:** 先在启用访问日志的入口按 `host` 或 `http_host`、`status` 和 `upstream_status` 过滤，查同域名总请求数确认覆盖。再从两区 Zeus `RequestOutcome` 中解析 `httpStatus`、应用时间、`requestId` 和 Pod，按请求去重。查素材失败时依次回看 `stage`、`field`、`sourceHost`、`downloadReason` 以及生成 ID。`DOWNLOAD` 核对具体来源和异常，`INPUT_PREPARATION` 继续查同一 Trace 的依赖异常。访问日志缺失时，共享 ALB 峰值保留实例口径。前端遇到提交回执未知时，沿 [VidMuse 访问日志核验入口](../../vidmuse/refs/access-log-entrypoints.md#sand-ai-open-提交回执未知2026-11-18) 回查原始响应和受理状态。

2026-11-18 的双区窗口、逐请求证据和上海入口覆盖范围见工作区 `.local/openapi-503-20261118/REPORT.md`。

下载超时的重试策略按实际失败环节回查。参考源 URL 读取检查 [PublicMediaDownloader 的客户端配置](https://github.com/world-sim-dev/zeus/blob/338d36504de0c03654e92f60e6547df35a285816/modules/infra/src/main/java/co/sandai/zeus/infra/http/PublicMediaDownloader.java#L35-L46) 和 [IOException 分支](https://github.com/world-sim-dev/zeus/blob/338d36504de0c03654e92f60e6547df35a285816/modules/infra/src/main/java/co/sandai/zeus/infra/http/PublicMediaDownloader.java#L199-L206)。Athena 素材注册及应用生成提交分别沿 [注册重试条件](https://github.com/world-sim-dev/zeus/blob/338d36504de0c03654e92f60e6547df35a285816/modules/infra/src/main/java/co/sandai/zeus/infra/infer/ArtifactClient.java#L274-L298) 与 [VidMuse 提交回执](../../vidmuse/refs/access-log-entrypoints.md) 核对。把下载超时、注册重试计数和生成受理记录分别对应到各自的请求。

## 2026-11-20 邮箱登录验证码拒绝

美国 Platform 的邮箱登录验证码失败由 `ErrorLogger` 记录，告警级别取自应用日志。按同一 Trace 核对 `CaptchaService` 的供应商结果和 `RequestCompletionLog` 的 HTTP 状态，才能判定失败发生在哪个环节。供应商返回 `F002` 时，查看阿里云服务端接入文档的返回码表，参数丢失的位置需要单独取证。[阿里云验证码服务端接入](https://help.aliyun.com/zh/captcha/captcha2-0/user-guide/server-access)

按 Trace ID 搜索若只命中结构化摘要，从摘要取 Pod 名和应用时间，再收窄至该 Pod 与前后数秒，查询 `/app/logs/error.log` 和 `/app/logs/zeus-default.log`。用原始行中的 Trace ID 对齐验证码回执、异常栈和请求完成记录，两份文件的同一异常按同一请求归并。查询证据见 API 平台工作区 `.local/trace-45fd1460-20261120/digest.json`。[美国生产日志](https://sls.console.aliyun.com/lognext/project/k8s-log-c7c0ede6c71484f8da34a829954c50cd9/logsearch/co_sandai_zeus_prod?slsRegion=us-west-1)

## 2026-11-20 国内预发 OpenAPI 的素材下载超时计数

**Why:** VidMuse 的调用入口可能落在香港国内预发。生产 Zeus 日志覆盖上海和美西，香港国内预发 OpenAPI 的记录出现在名称含 `dev` 的香港日志库。预发应用将同一个 `RequestOutcome` 写入普通日志和错误日志，两份记录的 SLS 收录时间可能不同。素材下载在生成受理前执行，因此该阶段的失败通过创建请求日志计数。

**How to apply:** 先从调用域名或同一 Trace 核对实际部署环境。香港日志按 `staging-cn-openapi-zeus-deployment-*` 限定 Pod，从 `content` 解析 `route`、`httpStatus`、`stage`、`downloadReason`、`sourceHost` 和 `requestId`。用 `stage=DOWNLOAD`、`downloadReason=SocketTimeoutException` 和 HTTP 503 确认这类失败，按 `requestId` 去重。按日统计时，将应用日志行首 UTC 时间转换为北京时间。SLS 计数可用分页读回和 ACK 容器日志复核，滚动发布前后的全窗口覆盖以集中日志为准。[香港日志](https://sls.console.aliyun.com/lognext/project/k8s-log-c4d615674e9994747af45004405e35503/logsearch/co_sandai_zeus_dev?slsRegion=cn-hongkong) · [香港预发部署](https://cs.console.aliyun.com/#/k8s/cluster/c4d615674e9994747af45004405e35503/v2/workload/deployment/detail/default/staging-cn-openapi-zeus-deployment/pods?region=cn-hongkong&ns=default)

2026-11-20 的聚合查询、去重核对与容器取证见 API 平台工作区 `.local/socket-timeout-20261120/` 下的 `hk-dedup.json`、`hk-causes.json` 和 `hk-ack.json`。

## 2026-11-23 用同窗口指标核验 503

**Why:** 上海应用指标在 75 秒的 `increase` 窗口中连成功流量也为空。三分钟窗口回查得到双区应用成功流量及 5xx 计数器，说明必须先证明指标覆盖。美西共享 ALB 的默认域名和其他 Host 有持续 503，可通过目标 Host 的状态分布核对归属。

**How to apply:** 在固定北京时间窗口中，对双区 `http_server_requests_seconds_count` 同查全部状态和 5xx，按服务、路由和状态读计数器增量。过短区间缺样本时先拉长到覆盖多次抓取，确认成功流量和采集标签再解读 5xx。按 `up`、Pod Ready 和重启指标核对波动。入口日志按 Host 和分钟分组，与前后分钟对照。上海目标日志库不可查时，应用结果只覆盖已到应用的请求，入口侧继续按原始域名、路径和请求 ID 回查。现场查询见工作区 `.local/openapi-503-20261123/` 的 `prom3m-cn.json`、`prom3m-us.json`、`sls.json`、`sls-followup.json`。[上海服务大盘](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/openapi-services-v1?orgId=1&var-environment=prod-cn) · [美西服务大盘](https://grafana-cn-8t84id9nh01.grafana.aliyuncs.com/d/openapi-services-v1?orgId=1&var-environment=prod-us)

## 2026-11-24 Ark 外链图协议异常

**Why**　国内生产的 Ark 创建请求在下载参考图期间出现 `ProtocolException`。Zeus 将这一段失败映射为 `503 SERVICE_UNAVAILABLE`；响应状态由 Zeus 返回，日志没有给出素材源的 HTTP 状态和详细协议异常。回查锚点为 Trace `8679c53c6cd362deb18750e1d226c9d4`，北京时间 21:15:25。

**How to apply**　先按 Trace 查 OpenAPI 的 `RequestOutcome`，核对 `stage=DOWNLOAD`、`field`、`sourceHost`、`downloadReason` 及有没有任务 ID。若 SLS 控制台会话过期，已有权限的 [上海 Grafana 工作区](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/openapi-services-v1?orgId=1&var-environment=prod-cn) 可用已配置的上海只读 SLS 数据源，在查询中选 `co_sandai_zeus_prod` 进行精确搜索。批量查询各数据源的权限与结果分别读取。Grafana 聚合请求失败时，可将返回有证据的子查询单独重跑，核对 Trace、请求 ID、环境及 Pod。相邻的同源失败需要按各自 Trace 复核，不能从两个相同素材字段推断同一个 URL。

## 2026-11-25 终态失败分组与完成回报冲突

**Why**　Zeus 的 `task_finished` 可精确对齐首次终态，但 `MODERATION` 同时包含审核策略拦截和依赖错误，`EXECUTION` 同时包含素材准备拒绝、实际执行及完成回报异常。按阶段聚合只能定位排查入口。

**How to apply**　冻结北京时间窗口，两区分别按应用事件时间、任务 ID 去重，并对照 Prometheus 终态与原因计数。Prometheus `increase` 会按采样外推，窗口边界的逐单统计以应用事件为准。关联 `task_submitted` 后，在上海 `inference-prod` 用 `moderation stage decided` 做索引预过滤，再按结构化 `job_id` 查询。部分结构化 Job ID 的反向全文检索只会命中 Celery 记录。审核依赖的 `green_code_400` 需要供应商正文才能细分限流与入参问题。

执行侧按参考素材校验、Worker 异常和下游回报证据分类。查 `Post-process source artifact already set` 时，把 Worker 异常与 Athena `/inference-completed` 访问日志按 Job 对齐。2026-11-25 00:22:02–00:52:02 的冲突样本包含 Job `4916496`、`4916470`。这些 Job 有至少两次完成回报且传输均为 HTTP 200，Worker 随后记录业务冲突。分别核对首次写入和后续原片或 session 的匹配情况，现有回执无法解释重复上报的来源。 [早期完成回报查证](magi2-cn-native-production-entrypoints.md#2026-11-17-推理执行阶段失败的-worker-取证)

## 2026-11-25 美国 Platform 会话查询缺表

**Why**　美国 Platform 的两个会话查询接口在读取 `zeus_magi.agent_thread` 时遇到 MySQL 缺表错误，两个 Pod 均记录了该异常。告警涉及的 HTTP 500 在 Prometheus 多数标为 `exception=none`，相同 Trace 的应用日志则记录了 SQL 异常。例证为 Trace `b9b0b389f90a40d6911389ecd21930ed`。[飞书告警](https://applink.feishu.cn/client/chat/open?openChatId=oc_8baec17ece7a9ebceffa89517b3a5b25&position=57058)

**How to apply**　先按 `method`、`uri` 和 `status` 从美区 Platform 请求指标定位，再用 Ready 指标取得事件窗口内的 Pod 全名。美国 SLS 共享库按 `__tag__:_pod_name_` 精确限定 Pod，以 SQL `set session mode=scan` 读取 `RequestCompletionLog`、应用异常和 Servlet 原始报错。用 Trace 或请求 ID 去重，并核对原始 SQL 错误文案。缺表的来由要审查实际连接的 schema、该 schema 的迁移记录及路由预期。以新请求成功和库表核验确认修复。现场证据见 API 平台工作区 `.local/us-platform-5xx-20261125/`。[美区 Platform 指标](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/openapi-services-v1?orgId=1&var-environment=prod-us) · [美区生产日志](https://sls.console.aliyun.com/lognext/project/k8s-log-c7c0ede6c71484f8da34a829954c50cd9/logsearch/co_sandai_zeus_prod?slsRegion=us-west-1)

同日 01:59（北京时间）同规则再次触发。同镜像的两个 Pod 在 01:54:58–01:59:28 共记录 28 笔 HTTP 500。社区会话列表占 21 笔，其余涉及分享、详情、消息和产物。各请求的 Trace 均关联 `SQLSyntaxErrorException`。社区列表 Trace `133028c17ba716db7328233c5f562425` 指向 `countCommunityThreads`，对应 SQL 查询 `agent_thread`。本轮日志只保留异常类型和栈，缺表文案取自 01:17 同镜像的原始报错。现场证据见 `.local/us-platform-5xx-0159-20261125/`。[社区列表 SQL](https://github.com/world-sim-dev/zeus/blob/f04eae7afef28dd3941d9a2ff18ffffff0c52782/modules/domain/src/main/resources/mapper/AgentThreadMapper.xml#L68-L71)

02:03:25 分享详情再次返回 HTTP 500，Trace `92bc07e7d88e5537429676f48cb57eb7` 对应 `getSharedThreadFullDetail` 的同类 SQL 异常。

## 2026-11-25 美国 Platform 分享预览 404 记为 ERROR

**Why**　02:12:48（北京时间）美国 Platform 的 `GET /api/v1/share/{shareId}/preview` 查不到可用分享记录，`ShareController.getGenerationSharePreview` 抛出 `share not found`。`@PrintLog` 的 `LogAspect` 把异常记为 `ErrorLogger`，同一 Trace 的 `RequestCompletionLog` 显示实际响应为 HTTP 404。锚点为 Trace `8e80bde54147630435b6b3d390e0f01e`。[分享预览 Controller](https://github.com/world-sim-dev/zeus/blob/f04eae7afef28dd3941d9a2ff18ffffff0c52782/modules/api/src/main/java/co/sandai/zeus/api/share/ShareController.java#L92-L105)

**How to apply**　美国共享 SLS 库的 Trace 全文索引可能没有命中。同一时间窗可用 `set session mode=scan` 和 `strpos(content, '<trace>')` 查原始行，按 Trace 对齐两个日志文件及请求完成状态。`ShareMapper.getShareById` 会过滤用户状态，查不到可用记录时需回查实际 `shareId` 及关联用户，才能细分 ID 不存在和记录不可见。现场数据见 `.local/error-8e80bde5-20261125/`。[分享查询 Mapper](https://github.com/world-sim-dev/zeus/blob/f04eae7afef28dd3941d9a2ff18ffffff0c52782/modules/domain/src/main/java/co/sandai/zeus/domain/share/dao/ShareMapper.java#L25-L27)

## 2026-11-26 美国 OpenAPI 限流依赖异常

11:45:02（北京时间）的 [美国 OpenAPI ERROR 规则](https://sls.console.aliyun.com/lognext/project/k8s-log-c7c0ede6c71484f8da34a829954c50cd9/alert/alert-1794831214-218872?slsRegion=us-west-1) 同时命中状态查询的 `V2ExceptionResolver` 和建单失败的 `RequestOutcome`。样本 Trace `862cc5bfe2458c191a0fe458fbdf7a0f` 在同一 Pod 对齐 `FlowControlHelper.checkOrgRate`、`GenerationController.get` 和 1 毫秒后记录的 HTTP 503。依赖访问异常沿 [流控降级分支](https://github.com/world-sim-dev/zeus/blob/0e755146c0d2bfc23e7e54a461c15682266d5007/modules/domain/src/main/java/co/sandai/zeus/util/FlowControlHelper.java#L66-L78) 查，依赖异常的 503 和正常配额限制的 429 分开统计。

复核该类告警时，按规则冻结错误文件的分钟窗，单独统计 `RequestCompletionLog` 与 `RequestOutcome` 的响应状态。普通文件和错误文件有重复回执，以请求 ID 去重。同一 Trace 可关联建单和多次轮询，用 Pod 与应用毫秒时间找到本次响应。创建侧按 `RATE_LIMIT`、`ACCESS` 与 Redis 客户端异常回查，并用后续分钟的成功响应和最后一笔 503 确认影响是否停止。底层 Redis 实例或网络故障需要实例侧独立证据。

### 从生产配置核对 Redis 规格切换

2026-11-26 美西 OpenAPI 的 503 对齐到同一个 Redis 实例的规格变更。按 ACK 中生产 Deployment 引用的 ConfigMap，只提取 `zeus.redis.host` 以确定实例 ID。Redisson 和 Jedis 共享该地址。告警同窗的 4 个 OpenAPI Pod 均未重启。美西实例 `r-rj9efh6zjg351l6148` 的 [Tair 任务中心](https://kvstore.console.aliyun.com/Redis/jobCenter/us-west-1) 记录 `t-0mqdm8hph3avt3h6pq` 为 `ModifyInsSpec`，规格从 `redis.shard.4xlarge.ce` 升为 `redis.shard.8xlarge.ce`。任务覆盖北京时间 11:42:24–11:48:25，包含准备目标环境、切换服务、清理旧环境。任务显示 `CallerSource=System`，原因字段为空，发起方式仍待明确。

定位切换期间的实际影响时，先用 [实例任务 API](https://www.alibabacloud.com/help/en/redis/developer-reference/api-r-kvstore-2015-01-01-describehistorytasks-redis) 核对规格和步骤，再对齐实例性能监控、DB 运行日志与请求回执。此次 11:44:50 起出现应用错误，11:45:25 连接数采样到 0，旧主进程在 11:45:30.717 记下退出，最后一条 503 在 11:46:02。以运行日志正文时间核对退出时点，采集时间略晚。该窗口的 Tair 事件中心未返回记录，规格变更证据来自任务中心。应用的安全日志只保留异常类型和栈帧，Redis 原始错误正文需从实例日志查证。脱敏证据存 `.local/us-openapi-1145-20261126/`。[实例运行日志查询](https://www.alibabacloud.com/help/en/redis/developer-reference/api-r-kvstore-2015-01-01-describerunninglogrecords-redis)


## 2026-12-01 美国 Dispatcher 回查槽位任务异常

**Why** [这次 SLS Incident](https://sls.console.aliyun.com/logmobile/project/k8s-log-c7c0ede6c71484f8da34a829954c50cd9/incident/d8c267160bcacf6f70f2eb86fee0f97886da6a2c5c6b88c90f4212e372534858) 由 `task_dispatch_invalid_slot` 触发。流水有同一事件的普通日志和错误文件两份，错误文件 SLS `__time__` 和应用原始时间不同。Dispatcher 在取得或确认并发槽位后回查任务，找不到记录或读取到 `dispatch_status=NONE` 会记录相同 ERROR，当前日志无法区分分支。单任务随后提交并成功终态。

**How to apply** 在 [SLS 执行历史](https://sls.console.aliyun.com/lognext/project/k8s-log-c7c0ede6c71484f8da34a829954c50cd9/logsearch/internal-alert-history?slsRegion=us-west-1)读 `AlertStatus`、`Fired`、窗口与命中结果。飞书恢复卡可沿用触发标题和缓存的 `n`，以新一轮评估为准。同一日志按正文时间、Pod、任务和 Trace 去重，同时保留规则匹配用的错误文件 `__time__`。沿任务查 `task_submitted`、Athena Job、`task_finished`，用同窗派发和美国入口响应作对照。推断读可见性或槽位遗留需要当次 SQL 路由、任务状态记录或 Redis 成员证据。[回查分支](https://github.com/world-sim-dev/zeus/blob/8279527645ceca1a94a13abcbe9714fd0e5b1ab1/modules/domain/src/main/java/co/sandai/zeus/domain/task/dispatch/TaskDispatchWorker.java#L196-L208)

**数据库取证** 2026-12-01 [美西 PolarDB SQL 洞察](https://polardb.console.aliyun.com/us-west-1/cluster/pc-rj9py0l1607l2ogq1/sqlexplorer)按两笔任务 ID 对齐故障前后的 `NodeId`、`OriginTime`、`HostAddress`、`ReturnRows` 和事务 ID。两次都先在主节点写入 `WAITING`，Dispatcher 按主键回查分别落到两个只读节点并返回 0 行，随后查到 1 行并完成提交。这证实触发的是空记录分支。保留故障 Pod 对镜像 digest 和 Git SHA 的映射。线上版本的 [TaskDispatchMapper.find](https://github.com/world-sim-dev/zeus/blob/b3f8cd35e02f170b8f64b235851a3908a7e601ca/modules/domain/src/main/java/co/sandai/zeus/domain/task/dispatch/TaskDispatchMapper.java#L37-L43) 是普通 `SELECT`，注释不改变 PolarProxy 路由。要验证修复，核对占槽后的同一条 SQL 实际执行节点和新任务的返回行数，同时观察派发及终态。[PolarDB 主节点路由 Hint](https://help.aliyun.com/en/polardb/polardb-for-mysql/user-guide/hints)

**复发核验** 2026-12-01 14:37 触发、14:42 恢复的卡片链接沿用早一轮的 Incident ID。应按 SLS 每轮 `Fired` 和匹配窗口区分新一轮，再按不同任务 ID 查 SQL 审计。这一轮只命中一条 `task_dispatch_invalid_slot`，按主键回查命中只读节点并返回 0 行，后续在另一只读节点查到记录，任务最终成功。
