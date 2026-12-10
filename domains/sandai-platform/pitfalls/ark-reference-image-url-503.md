---
name: sandai-ark-reference-image-url-503
type: pitfall
created: 2026-11-27
updated: 2026-12-10
tags: [sandai-platform, openapi, ark, reference-media, sls]
links: [sandai-api-platform-development-entrypoints, sandai-openapi-task-config-dashboard]
---

# Ark 参考图 URL 返回 ServiceUnavailable

**Why:** Ark 创建生成请求的 `content[i].image_url.url` 是 `content` 数组从零开始的元素位置。Zeus 在生成受理前处理参考图，下载、Athena 素材注册和 OSS 写入中的失败都可能返回字段级 `ServiceUnavailable`。2026-11-27 双区只读核验观察到这些失败路径。HTTP 503、错误字段和 HTTP 响应时间只能定位到请求和输入项。是否有任务以及失败发生在哪一跳，须回查请求日志。 [Ark 错误映射](https://github.com/world-sim-dev/zeus/blob/b9a13124e27232ef794ab8b66d5bbadb7845de47/modules/openapi/src/main/java/co/sandai/zeus/openapi/compatible/ark/ArkErrors.java)

**How to apply:** 在 [上海 Zeus SLS](https://sls.console.aliyun.com/lognext/project/k8s-log-c9838d6fa878b43c59a6d37586f0c0747/logsearch/co_sandai_zeus_prod?slsRegion=cn-shanghai) 和 [美西 Zeus SLS](https://sls.console.aliyun.com/lognext/project/k8s-log-c7c0ede6c71484f8da34a829954c50cd9/logsearch/co_sandai_zeus_prod?slsRegion=us-west-1) 以 `httpStatus=503` 预筛，核对 Ark 创建路由、`errorCode=SERVICE_UNAVAILABLE` 和精确 `field`。按 `request_id` 去重，再用应用事件时间转北京时间。美西的 `zeus-default.log` 与 `error.log` 可重复采集同一请求，`__time__` 可相差约一分钟。缺应用时间时，以最早采集时间近似并标注口径。用同窗的受理日志检查双区索引有覆盖，避免把某个日志词的零命中解释为零流量。保留来源域名、`downloadReason`、`artifactStage`、`artifactReason` 和 HTTP 状态。下载报错可随被转发的流传播到 OSS PUT，出现两组字段时结合原始错误判断，勿把同一个请求计成两次。客户端返回无法区分源站或网络的问题。

覆盖参考素材重试的版本从 [Zeus #532](https://github.com/world-sim-dev/zeus/pull/532) 回查。对比双区运行中 OpenAPI Pod 的 `kube_pod_container_info.image_spec` 标签和提交祖先，再核对角色 ConfigMap 以及新 Pod 的运行配置。配置预置、合并和重试生效分别核验。2026-11-27 查询、去重样本和镜像证据在 API 平台工作区 `.local/ark-image-url-503-20261127/`。上海请求 `c1e52c82cfdd4b53ab8a015350016650` 可回查获取参考图超时，美西请求 `ac00e86a6659406cb26d21471e58c194` 可回查 OSS PUT 超时。

## 下载超时与重试

2026-11-27 从双区生产镜像对应的 [下载实现](https://github.com/world-sim-dev/zeus/blob/0e755146c0d2bfc23e7e54a461c15682266d5007/modules/infra/src/main/java/co/sandai/zeus/infra/http/PublicMediaDownloader.java#L30-L46) 核验连接和读取等待。区分逐次读取的等待阈值与完整图片下载耗时。带 `ImageTransferBudget` 的 Ark URL 下载沿共享的剩余预算设置总时限，下载器的无预算默认分支不适用于该路由。受理日志的 `elapsedMs` 包括其他请求开销，`SocketTimeoutException` 单独不足以区分连接和读取。素材准备预算看 [GenerationMedia](https://github.com/world-sim-dev/zeus/blob/0e755146c0d2bfc23e7e54a461c15682266d5007/modules/domain/src/main/java/co/sandai/zeus/domain/platform/generation/GenerationMedia.java#L37-L60)，注册及 PUT 看 [ArtifactClient](https://github.com/world-sim-dev/zeus/blob/0e755146c0d2bfc23e7e54a461c15682266d5007/modules/infra/src/main/java/co/sandai/zeus/infra/infer/ArtifactClient.java#L48-L67)。确定实时值前须查运行中 Pod 的属性覆盖。2026-11-14 上海压测期间实配覆盖证据见工作区 `.local/cn-cpu-after-stop-20261114/deployed-timeout-settings.txt`。

外链临时超时可做有界重试。明确收到字段级 503 时可重提，收到任务 ID 后查该 ID，客户端自身超时则先核对是否已受理。`trycloudflare.com` Quick Tunnel 依赖源端进程存活，地址生命周期和鉴权按 [Cloudflare Quick Tunnels](https://developers.cloudflare.com/tunnel/get-started/quick-tunnels/) 核对。可长期复用的图片优先使用可稳定直接读取的 HTTPS 地址，或上传后引用当前组织的 `asset://<id>`。 [Ark 素材用法](https://github.com/world-sim-dev/zeus/blob/0e755146c0d2bfc23e7e54a461c15682266d5007/docs/openapi-ark.md#L51-L53)

## 原生 v2 参考视频的 aws-chunked 响应头

**Why:** 2026-11-30 国内 `/v2/generations` 对同一 UFile 参考视频返回 `422 media_unavailable`，字段为 `parts[1].video.url`。按 [Zeus 下载器](https://github.com/world-sim-dev/zeus/blob/8279527645ceca1a94a13abcbe9714fd0e5b1ab1/modules/infra/src/main/java/co/sandai/zeus/infra/http/PublicMediaDownloader.java#L169-L205) 的原始 GET 请求头核验，源站返回 HTTP 200 和可解析的 MP4，但仍声明 `Content-Encoding: aws-chunked`。Zeus 下载器按响应编码判定，生产日志给出 `UNSUPPORTED_CONTENT_ENCODING`。仅有签名 URL 的 HEAD 结果不能代表 GET，现场 HEAD 失败而 GET 可完整读回。

**How to apply:** 在 [国内 Zeus SLS](https://sls.console.aliyun.com/lognext/project/k8s-log-c9838d6fa878b43c59a6d37586f0c0747/logsearch/co_sandai_zeus_prod?slsRegion=cn-shanghai) 用请求 ID 或脱敏对象路径核对 `sourceHost`、`sourcePath`、`downloadReason` 与错误字段。以 `Accept-Encoding: identity` 发完整 GET，保留状态、响应头和必要的媒体元数据。源站重新上传或修正对象元数据后，用新签名复核完整 GET 的 `Content-Encoding`。也可走当前组织的 `POST /v1/assets`，在视频 part 引用返回的 `assetId`。案例请求 ID `a9125c5c4ffa4aa7b3a50c9f2188574b`，脱敏证据在 API 工作区 `.local/ufile-reference-422-20261130/`。完整签名链接不留档。

### 外链素材新增严格头识别时覆盖既有格式

**Why:** 修复对象存储误标 `aws-chunked` 时，如果按文件内容识别格式，`ftyp` 主品牌只能作为线索。既有 HEIF 检查器可从 `mif1` 下的兼容品牌识别 HEIC，DASH 封装的 H.264 MP4 也可由兼容品牌声明 `mp41`。只按主品牌进入兼容品牌分支，会让可解码素材走到编码不支持错误。

**How to apply:** 验收用同一素材对比 `identity` 与误标 `aws-chunked` 的路径，覆盖通用主品牌 HEIC、带兼容品牌的分片 MP4 及普通 MP4，并保留实际分块帧与组合编码的拒绝用例。兼容品牌按声明类型解释，结合既有 HEIF 识别逻辑保留 AVIF 等格式边界。2026-11-30 的检查入口见 [Zeus PR #550](https://github.com/world-sim-dev/zeus/pull/550/changes)。

## 双区素材写入返回 403 时的创建 503

**Why** 2026-12-01 的上海和美西创建 503 同时命中 `INPUT_PREPARATION`。按请求去重后，两区均主要记录 `artifactStage=OSS_PUT`、`artifactReason=HTTP_STATUS`、`artifactHttpStatus=403`，同阶段还存在 `UNEXPECTED_EOF`。美西 ALB 访问日志记录上游已经返回 503。目标桶原始日志进一步证实 PUT 在同一窗口返回 `403 InvalidAccessKeyId`，阿里云拒绝了用于访问该桶的 AccessKey ID。凭据不可用的上游变更需要 RAM 或配置审计证据。[Zeus PUT 实现](https://github.com/world-sim-dev/zeus/blob/8279527645ceca1a94a13abcbe9714fd0e5b1ab1/modules/infra/src/main/java/co/sandai/zeus/infra/infer/ArtifactClient.java#L310-L338) 把 Athena 注册后发起的上传与注册错误分别记录。

**How to apply** 对齐 [云监控创建响应 QPS](https://cms.console.aliyun.com/hybrid-monitor/dashboard2/custom/bqr0ki00956g4iku1pfwlcu059) 的五分钟滚动结束点与实际请求时间。用美西日志行首 UTC 时间去重并核对 [ALB 上游状态](https://sls.console.aliyun.com/lognext/project/k8s-log-c7c0ede6c71484f8da34a829954c50cd9/logsearch/alb_access_log_store?slsRegion=us-west-1)。数清 `OSS_PUT` 的状态码和传输中断，再从 [OSS 控制台实时日志](https://help.aliyun.com/zh/oss/user-guide/real-time-log-query) 找目标桶当前关联的 Project 和 Logstore，按 `PutObject`、`error_code`、客户端和生产对象前缀查 [访问日志字段](https://help.aliyun.com/zh/sls/log-fields-13)。OSS PUT 次数和 OpenAPI 请求数的粒度不同，一个创建请求可能包含多个素材。按 [OSS 错误说明](https://help.aliyun.com/zh/oss/user-guide/http-403-error-code) 区分 AccessKey ID 不可用、签名不匹配和访问控制拒绝。缺 RAM 审计时不推断删改密钥或凭据轮换的具体动作。不要在证据中保存签名 URL。固定窗口和脱敏复算见 API 工作区 `.local/create-503-003530-20261201/`。

## CDN 命中正常、未命中时响应体截断

**Why:** 2026-12-01 上海 Ark 请求在读取外链图片时记录 `stage=DOWNLOAD`、`downloadReason=ProtocolException`，同时带有 `artifactStage=OSS_PUT`。生产代码把外链字节流传给 OSS PUT，读取异常会随同一个流传到写入阶段。原对象 URL 的完整 GET 在三个 CDN 地址命中缓存，PNG 校验通过。同一地址上两个新缓存键返回 HTTP 200 和 `MISS`，但两次都在 1 MiB 时提前关连接，少于声明的长度。另一 CDN 地址的 `MISS` 有一次完整返回可解码 PNG，编码字节数与缓存副本不同。随后将同一个曾截断的 URL 在两个地址重取，分别观察到缓存命中后仍在 1 MiB 截断，以及缓存未命中在 2 MiB 截断。普通 URL 的缓存命中完整，曾截断的缓存键也可能命中后继续短读。历史请求的接入节点、响应长度和关闭方需要故障时的供应商边缘及回源日志确认。

**How to apply:** 先用请求 ID 在 Zeus 日志确认 `sourceHost` 和 `sourcePath`。这些字段不保存完整请求 URL，原始 query 要从请求方记录查证。用 HTTP/1.1 和 `Accept-Encoding: identity` 做完整 GET，记录节点 IP、`X-Cache-Status`、`X-Reqid`、ETag、声明和实收字节数，校验媒体能完整解码。DNS 返回多个节点时，可以保留原 TLS 域名并用 `curl --resolve` 对照。按 [七牛回源说明](https://developer.qiniu.com/fusion/kb/6390/prefetch-cache-refresh-resources-faq) 加一次性随机 query 后，先确认 CDN 返回 `MISS`。缓存规则可能忽略参数，`MISS` 也只说明所见节点的缓存状态。历史案例及证据见 API 工作区 `.local/ark-503-20261201-1133/`。若需要确定哪一跳关闭连接，用故障时间、对象路径及可用的供应商请求 ID 对照[七牛 CDN 访问日志](https://developer.qiniu.com/fusion/3847/cdn-log-fusion)和回源侧日志。

七牛返回的 `X-Reqid` 可能随缓存响应复用。2026-12-01 同一探测 URL 首次 `MISS` 和后续 `HIT` 带相同 ID，供应商对账应同时提交北京时间、完整探测 URL、节点 IP、缓存状态和 curl 的声明/实收字节数。标准 CDN 日志导出的 `TrafficSize(Byte)` 是响应大小，字段表未列回源实收字节数或 `X-Reqid`，日志生成约延迟六小时。通过域名有权账号取得边缘日志，再请源站或七牛技术支持核对回源请求、实收字节数和断流原因。 [七牛 CDN 日志字段](https://developer.qiniu.com/fusion/3847/cdn-log-fusion) · [响应头和 X-Reqid 取证](https://developer.qiniu.com/fusion/1435/file-x-ray-reqid-and-response-header-access)

### 同一批字段级 503 按图片对象归并

**Why:** 2026-12-01 10:30–14:06（北京时间）六笔上海 Ark 创建请求，相同组织的三个 `res.bm.city` PNG 分别失败两次。六笔生产记录一致为 `stage=DOWNLOAD`、`downloadReason=ProtocolException`，并带 `artifactStage=OSS_PUT`。独立完整 GET 对此前未复测的两张图直接请求原路径即可收到 HTTP 200 后短读，另用随机缓存键仍可复现，固定另一 DNS 已验证节点的原路径 GET 也均在 1 MiB 时截断。已知三张图均出现过截断，可定位到参考图的外链传输。七牛边缘到客户端、回源到边缘之间的首个断点仍需供应商日志确认。

**How to apply:** 按请求 ID 核对错误字段和来源对象，按 `sourceHost + sourcePath` 去重图片并保留每笔时间和 Trace。不同请求的字段序号或总耗时不足以分辨是否是不同对象或不同故障。用原路径的完整 GET 做首选对照，再按需比较新缓存键。六笔脱敏日志、运行镜像及三个图片对象的探测见 API 工作区 `.local/ark-six-image-download-503-20261201/`。

## 原生 v2 字段级 503 与调用方 Trace 对账

**Why:** `parts[2].image.url` 指 `parts` 第三个元素的图片 URL。素材准备阶段的下载、注册或写入异常可映射到同一个 503。2026-12-04 在双区生产日志对照同字段请求，分别见到 `stage=DOWNLOAD` 下的 TLS 握手失败、DNS 解析失败和读取超时。调用方只提供 16 位 Trace ID 和 Span ID 时，在所查窗口未对应到唯一一笔 Zeus 请求。 [Zeus 错误映射](https://github.com/world-sim-dev/zeus/blob/8a7c233921188ddd81ba50b7b881dde8096bcbcf/modules/generation-api/src/main/java/co/sandai/zeus/openapi/v2/error/ApiErrors.java#L111-L125)

**How to apply:** 从调用方保留 Zeus 响应头 `X-Request-Id` 和请求时间。Zeus 为每个入站请求生成独立的请求 ID。用该 ID 在对应地区的 Zeus SLS 查 `POST /v2/generations`，核对 `stage`、`downloadReason`、`sourceHost`、`artifactStage` 和 `artifactReason`。只有调用方 Trace ID 时，可以用北京时间、入口和脱敏素材路径缩小范围。同字段和同 HTTP 状态的其他请求只用于判断排查方向。SLS 控制台需要重新登录时，可先通过已有权限的 Grafana 双区 SLS 数据源查询同一 Logstore，用同窗样本验证覆盖。 [Zeus 请求 ID 生成](https://github.com/world-sim-dev/zeus/blob/8a7c233921188ddd81ba50b7b881dde8096bcbcf/modules/common/src/main/java/co/sandai/zeus/common/web/TraceIdFilter.java#L39-L50)

### 按参考图文件名定位 TLS 握手失败

**Why:** 2026-12-04 08:55–09:10（北京时间），两张同一 CloudFront 域名的参考图在上海各匹配到 3 笔独立创建 503。六笔均记录 `stage=DOWNLOAD` 和 `downloadReason=SSLHandshakeException`，请求耗时 85–155 ms。后来从本机完整 GET 两张图均返回 200，抽查的四个 CDN 地址也通过 TLS 1.2 和 1.3 证书验证。生产日志只保留异常类型，故障时的 TLS alert、对端 IP 和证书链仍需另查。

**How to apply:** 用故障窗口、`sourceHost` 和 `sourcePath` 的文件名回查真实请求。输入索引只定位该请求里的位置，相同路径可能出现在不同位置。保留生产失败记录，再用带 SNI 和域名校验的独立 TLS 握手及两张图的完整 GET 检查当前可用性。本机复测可用只证明所测时刻和出口。脱敏请求对照见 API 工作区 `.local/star-35-trace-20261204/url-evidence.json`。

## 美西方舟创建等待超时后的受理核对

**Why**　2026-12-10 美西一次方舟创建排查中，Zeus 请求 `3d1d157fcf1445b4a8ec2bf1daba079a` 记录耗时 74.994 秒，18:16:02.832（北京时间）返回 200。原始提示词、5 秒、1080p、16:9、开启音频与单个参考视频的登记字节数均和调用方样本吻合。素材在 18:14:50.526 登记，Zeus 在 18:16:03.079 派发并于 18:24:47.743 记录成功。按完成时间减耗时得到应用起点 18:14:47.838，与调用方标记的 18:15:42.751 相差 54.913 秒。调用方时间的定义与请求 ID 未核实。登记记录创建在 OSS PUT 之前，不能用登记时间当下载或上传结束。 [Athena Job 12285369](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-job-detail?var-job_id=12285369) · [生效版本的参考素材传输顺序](https://github.com/world-sim-dev/zeus/blob/ac2dec57a8470d62f94f3e8ac6e6e8d3e672529a/modules/domain/src/main/java/co/sandai/zeus/domain/asset/service/ReferenceMediaImporter.java#L83-L100)

**How to apply**　在美西 Zeus 记录创建完成时间、耗时、HTTP 状态和任务 ID。调用方缺响应头时，按时间窗用 Athena 的原始提示词、生成配置和输入登记字节数交叉识别候选，再沿 Zeus 查首次终态。用调用方原始异常、耗时、开始或截止时间以及 ALB 请求记录做最终关联。区分创建接口等待、上游下载或转存耗时和受理后的推理，避免因客户端超时直接重发已受理的创建。成功请求的摘要只有总耗时，具体传输耗时需要同请求的链路数据。 [美西 Zeus 日志](https://sls.console.aliyun.com/lognext/project/k8s-log-c7c0ede6c71484f8da34a829954c50cd9/logsearch/co_sandai_zeus_prod?slsRegion=us-west-1) · [生效版本的成功和失败日志](https://github.com/world-sim-dev/zeus/blob/ac2dec57a8470d62f94f3e8ac6e6e8d3e672529a/modules/common/src/main/java/co/sandai/zeus/common/log/RequestOutcome.java#L567-L593)
