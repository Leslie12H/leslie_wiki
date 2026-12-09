---
name: sandai-ark-historical-503-dev-replay-pr559
type: pitfall
created: 2026-12-09
updated: 2026-12-09
tags: [sandai-platform, openapi, ark, reference-media, sls]
links: [sandai-ark-reference-image-url-503, sandai-ark-client-disconnect-503]
---

# 外链历史 503 复测需核对当次下载原因

**Why**　2026-12-09 北京时间 15:10–15:14，在包含 Zeus [PR #559](https://github.com/world-sim-dev/zeus/pull/559) 的香港 Dev 镜像 `1136e8f6485d` 上，用 `magi-2-fake` 与 6 条原始公网 URL 逐条复测。两条 `res.bm.city` 参考图仍在读流中途失败，由此前的 503 和 `OSS_PUT` 记录变为 HTTP 422，SLS 为 `DOWNLOAD / STREAMING / ProtocolException`。两单分别读到 1,048,576 / 5,265,404 字节和 2,097,152 / 6,446,139 字节。另一个同域样本建单并生成成功，Wikimedia 旧超时样本建单后在内容审核失败。两条历史 TLS URL 本次回 422，但 Dev 记录的原因是源站 HTTP 403。 [Dev 发布](https://github.com/world-sim-dev/zeus/actions/runs/48244092256)

**Why**　补做固定对照。证书过期在原生 v2 返回 HTTP 422/`image_unavailable`，Dev SLS 确认为 `SSLHandshakeException`。DNS 不可解析在原生 v2、方舟视频和 Playground 均返回 HTTP 422 及对应素材字段。方舟使用同一慢参考图并在客户端约 3 秒主动断开，客户端只记录超时，Zeus 记内部 503 和 `preparationReason=CLIENT_DISCONNECTED`，Request ID `bedbfaf706034ec0991b98e6e6732edb`。本轮未验收换 IP 重试、真正的 OSS/Athena 写侧故障和发布排空。 [Dev Zeus SLS](https://sls.console.aliyun.com/lognext/project/k8s-log-c4d615674e9994747af45004405e35503/logsearch/co_sandai_zeus_dev?slsRegion=cn-hongkong)

**How to apply**　保留可重放的原始素材 URL 与旧 Request ID，使用 Dev 测试组织单素材复测并保存新 Request ID。按 `stage`、`downloadReason`、`transferPhase`、`transferBytes/transferTotalBytes`、`artifactStage` 和 `preparationReason` 比较同一故障路径。历史地址返回新的源站状态时，用固定对照验收失效分支。断开测试同时保留客户端回执和服务端结果。Dev 默认仅尝试一次，验收换 IP 需要启用第二次尝试的环境和可控多公网 IP 域名。复跑案例、创建与终态回执及脱敏日志见 API 工作区 `.local/pr559-historical-503-dev-20261209/`。 [环境重试配置](https://github.com/world-sim-dev/zeus/blob/1136e8f6485d2ad3f613cb65b628129fa95af597/deployment/magi/README.md)
