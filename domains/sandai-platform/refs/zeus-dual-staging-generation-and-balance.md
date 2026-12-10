---
name: zeus-dual-staging-generation-and-balance
type: reference
created: 2026-12-10
updated: 2026-12-10
tags: [sandai, zeus, openapi, ark, staging, api-testing]
links: [sandai-zeus-pr576-dev-safety-identifier-output, zeus-openapi-balance-dev-contract-checks]
---

# Zeus 国内和美国 Staging 生成与余额验收

**Why** 2026-12-10 复核国内和美国（Global）Staging 的 OpenAPI 就绪镜像均为 `2ebf34bede1e31a2494868a3bc7fe9dec619c89e`。两区各创建三笔 fake 任务并在 V2 和 Ark 交叉回读，覆盖安全标识长度边界、空值契约、显式与默认分辨率，以及 seed 为零和 uint32 上限。两区 QA 组织在生成前后均与控制台余额对账成功。Dev 已观察到的 GET 请求体契约差异在两区复现，直接发送 `{}` 均返回 200。两枚临时 Key 回收后均复查到 401。[PR #576](https://github.com/world-sim-dev/zeus/pull/576) · [PR #575](https://github.com/world-sim-dev/zeus/pull/575)

**How to apply** 分区核对 ACK 工作负载、镜像提交的 PR 祖先和对外域名。为每区使用对应 QA 组织并确认币种，生成前后分别从同一组织的控制台与 OpenAPI 读余额。用 V2 显式 `720p` 和 Ark 省略分辨率覆盖不同取值来源。请求体差异用显式 `Content-Length` 的 HTTPS 请求复核，记录公网 Trace ID。验收脚本、任务 ID 和现场证据见 API 工作区 `.local/pr575-pr576-staging-20261210/REPORT.md`。[余额请求约定](https://github.com/world-sim-dev/zeus/blob/2ebf34bede1e31a2494868a3bc7fe9dec619c89e/docs/openapi-v1-balance.md)
