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
