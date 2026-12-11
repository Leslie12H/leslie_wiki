---
name: zeus-png-url-http-utf8-content-encoding
type: pitfall
created: 2026-12-11
updated: 2026-12-11
tags: [sandai-platform, zeus, openapi, image, http]
links: [sandai-ark-reference-image-url-503, sandai-api-platform-development-entrypoints]
---

# 源站误设 Content-Encoding 为 utf-8 导致参考图 URL 被拒

**Why**　2026-12-11 对客户提供的 Ringbox PNG 发匿名完整 GET，HTTP 200，`Content-Type: image/png`，响应体是完整且可解码的 1080 × 1080 PNG，但源站额外返回 `Content-Encoding: utf-8`。即使用下载器的 `Accept-Encoding: identity` 请求，源站也返回该头。双区在线 OpenAPI 镜像对应的 Zeus 下载器会在读图前以 `UNSUPPORTED_CONTENT_ENCODING` 拒绝该响应，图片字段映射为 `422 image_unavailable`，提示 URL 无法访问。UTF-8 是字符编码，HTTP Content-Encoding 描述响应体采用的内容编码。浏览器能打开并不能代替服务端下载校验。[生产下载器](https://github.com/world-sim-dev/zeus/blob/127606f3376f2866a7025c3f70f00e505d6d4656/modules/infra/src/main/java/co/sandai/zeus/infra/http/PublicMediaDownloader.java#L255-L265) · [RFC 9110 §8.4](https://www.rfc-editor.org/rfc/rfc9110.html#section-8.4)

**How to apply**　用与服务端一致的完整 GET 复核状态、`Content-Type`、`Content-Encoding` 和实际字节签名，再按当前运行镜像核对错误映射。原始 PNG 直出时保留 `Content-Type: image/png` 并移除错误的 `Content-Encoding`，刷新 CDN 后重复 GET。临时可上传原文件并使用本组织的素材 ID。上传入口按文件字节做格式、解码和尺寸等校验。需要逐请求对账时，用原响应的 `x-request-id` 或 `x-trace-id` 查生产 `RequestOutcome` 的 `sourceHost`、`sourcePath`、`downloadReason`，同时确认请求有没有在 Athena 受理。现场聚合日志查询保存在 API 工作区 `.local/ringbox-image-encoding-20261211/`。
