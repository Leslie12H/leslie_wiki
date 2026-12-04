---
name: v2-creation-preparation-timeout
type: pitfall
created: 2026-12-04
updated: 2026-12-04
tags: [sandai, zeus, openapi, request-latency, reference-media]
links: [sandai-api-platform, request-export-field-in-media-url]
---

# 创建接口约 300 秒的素材准备超时

**Why:** 2026-12-03 20:33–20:53（北京时间），国内原生 `POST /v2/generations` 按响应写日志时间统计，129 个状态日志中有 6 次 HTTP 503。六次都来自同一组织，该组织的分母是 19。前一个 20 分钟窗口为 0/120。按 6 个独立请求 ID 核实，5 次在 `INPUT_PREPARATION` 返回 `SERVICE_UNAVAILABLE`，请求耗时 299.878–300.126 秒。另 1 次在 `DOWNLOAD` 记录 `UnknownHostException`，耗时 1.988 秒。六次创建失败日志都无任务 ID。5 次接近 300 秒的具体截止条件与阻塞依赖仍未查证。 [上海 Zeus SLS](https://sls.console.aliyun.com/lognext/project/k8s-log-c9838d6fa878b43c59a6d37586f0c0747/logsearch/co_sandai_zeus_prod?slsRegion=cn-shanghai)

按实际发起时刻复算，用日志时间减去 `elapsedMs`，并将响应回查延长至 21:03。2026-12-03 20:13–20:53 的四个 10 分钟发起桶分别为 0/65、1/56、5/77、1/53。共 7 次独立 503，仍全部来自同一组织。其中 6 次约 300 秒的输入准备失败，1 次 1.988 秒的 DNS 解析失败。最早的失败请求于 20:28 左右发出。20:52 左右发出的最后一笔输入准备失败于 20:57 才回报，落在前面的响应观察窗口之后。

**How to apply:** 用调用方 `X-Request-Id`、请求入口和发起时间在 Zeus 创建日志定位单笔，读取 HTTP 状态、`stage`、`elapsedMs`、`taskId` 和素材路径。按等长窗口计算该入口的 5xx 分母，再按组织核对异常范围。和推理 E2E 对账时，公开任务的计时从受理开始，创建失败的 HTTP 请求耗时单独核对。固定耗时可用来查素材预算、客户端中断和入口代理时限，确认根因需要当时生效的配置及同一请求的依赖回执。域名相同的流量还需按对象路径或请求 ID 对账。 [生成受理与素材准备顺序](https://github.com/world-sim-dev/zeus/blob/488a41b94b395556afaf11f0b131b1125343929f/modules/domain/src/main/java/co/sandai/zeus/domain/platform/generation/OpenApiGenerationService.java#L120-L140) · [素材准备截止时间](https://github.com/world-sim-dev/zeus/blob/488a41b94b395556afaf11f0b131b1125343929f/modules/domain/src/main/java/co/sandai/zeus/domain/platform/generation/GenerationMedia.java#L239-L259)

## 用素材登记反查未受理的请求

**Why:** 2026-12-04 回查九条请求体时，用源素材的精确字节数反查 Athena `artifacts.max_allowed_size`。22 个源素材有 21 个匹配到 2026-12-03 20:36–21:31 的上海生产登记，按附件行号分布在五组相邻发起窗口。每组均命中相应数量的 503，共 9 个独立请求 ID，均在创建接口的 `INPUT_PREPARATION` 阶段耗时 300.096–300.126 秒，回执无 Task ID。同秒受理并成功的 11 个 Job 均未引用这 21 个素材登记 ID。

复测登记后的对象时，6 个可读对象的总字节数、ETag 和前缀字节指纹与源素材一致，另外 15 个返回 `NoSuchKey`。9 条 ARMS Trace 的创建处理器异常栈落在 `GenerationMedia.runBatch:242` 到 `ImageTransferLimit.unavailable`，对应 Zeus 在等待准备时判定上游连接已断开并取消未完成的传输。外部连接的断开方向见下节。现有对象回读只能说明核查时的对象状态。 [客户端连接探针](https://github.com/world-sim-dev/zeus/blob/488a41b94b395556afaf11f0b131b1125343929f/modules/openapi/src/main/java/co/sandai/zeus/openapi/config/ClientDisconnectConfig.java#L24-L53) · [素材准备等待与取消](https://github.com/world-sim-dev/zeus/blob/488a41b94b395556afaf11f0b131b1125343929f/modules/domain/src/main/java/co/sandai/zeus/domain/platform/generation/GenerationMedia.java#L239-L258)

**How to apply:** URL 导入在源响应含长度时使用该长度登记素材。先把多个准确字节数和素材类型按同一份请求组合匹配，再用登记时间与创建日志回推的发起时间对齐。用 `jobs.inputs` 的 Artifact URN 排除同秒成功任务。对登记后的对象只读取必要字节，记录当前可用性及与源对象的比对结果。并发请求日志缺少逐素材归属时保留同组请求 ID，继续用 ARMS Trace ID 查中止分支。 [外链素材登记长度](https://github.com/world-sim-dev/zeus/blob/488a41b94b395556afaf11f0b131b1125343929f/modules/domain/src/main/java/co/sandai/zeus/domain/asset/service/ReferenceMediaImporter.java#L50-L66)

## 用 ALB 499 和 Zeus 503 确认关闭方向

**Why:** 2026-12-03 20:41–21:36（北京时间），在上海 `alb_athena` 中按 `api.sandai.cn`、`POST /v2/generations`、结束秒及客户端地址指纹逐笔对齐 ARMS 根跨度，前述 9 笔全部关联到同一 ALB 443 监听的 `499`。ALB 在 299.875–299.902 秒结束，`upstream_status` 均为空。Zeus 随后走连接关闭分支，应用侧记录 `503`，且没有 Task ID。同一组前后各 20 秒的 36 条入口记录中，另外 27 条返回 `202`。ALB 记录表明它在取得 Zeus 响应前收到了公网调用侧的断开。调用侧代理和发起调用的客户端均可能执行超时，具体进程和配置需要调用侧日志定位。 [上海 ALB SLS](https://sls.console.aliyun.com/lognext/project/k8s-log-c9838d6fa878b43c59a6d37586f0c0747/logsearch/alb_athena?slsRegion=cn-shanghai) · [阿里云 ALB 状态说明](https://www.alibabacloud.com/help/en/slb/application-load-balancer/support/alb-exception-status-code-description)

2026-12-04 再按 Artifact UUID 回放目标 OSS 桶的 `oss_access_log`，6 个可读对象均有成功 `PutObject` 回执，入站字节数均与 Athena 登记一致。6 个对象均为 PNG，OSS 记录的总请求耗时为 77.009–255.210 秒，服务端处理时间为 6–11 毫秒。Zeus 在同一条流中读取源站响应体并构造 PUT 请求体，因此二者差值指向流式传输耗时，无法进一步定位是源站响应体读取还是发往 OSS 的写入路径。在五个请求结束时刻前后各 25 秒，同桶相近大小的 1,793 次成功 PUT 按窗口计算的 P95 为 0.839–1.167 秒。其余 15 个对象在各自请求窗口没有查到成功 PUT，不以缺失回执推断具体错误。 [OSS 日志字段](https://help.aliyun.com/zh/sls/log-fields-13#section-odd-2vs-zdb) · [流式外链导入](https://github.com/world-sim-dev/zeus/blob/488a41b94b395556afaf11f0b131b1125343929f/modules/domain/src/main/java/co/sandai/zeus/domain/asset/service/ReferenceMediaImporter.java#L52-L109)

**How to apply:** 先抓同一请求的应用 `requestId` 与 ARMS Trace，再用根跨度的 `client.address` 指纹、路由及结束时间匹配 ALB 的 `client_ip` 指纹、`request_time`、`status` 和 `upstream_status`。ALB 明细用日志的 `time` 字段回放结束时间，并以邻近的成功流量验证查的是对应监听。约 300 秒的 499 说明调用侧有接近该时长的中断边界，无法单靠 User-Agent 确定具体超时配置。对仍在准备的素材，用当时的源站 GET 与目的端 OSS PUT 回执逐文件核实。Athena 的登记记录只表示取得了上传目标。遇到 OSS SLS 返回 `InComplete`，将历史窗口按分钟拆开，核对查询完成状态、对象 UUID、实际请求字节数和 PUT 回执。 [外链登记与流式上传顺序](https://github.com/world-sim-dev/zeus/blob/488a41b94b395556afaf11f0b131b1125343929f/modules/domain/src/main/java/co/sandai/zeus/domain/asset/service/ReferenceMediaImporter.java#L52-L70)
