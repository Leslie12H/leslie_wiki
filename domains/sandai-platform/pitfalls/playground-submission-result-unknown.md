---
name: sandai-playground-submission-result-unknown
type: pitfall
created: 2026-12-10
updated: 2026-12-10
tags: [sandai, playground, zeus, generation, sls]
links: [sandai-api-platform-development-entrypoints, sandai-platform-content-review-unavailable, sandai-ark-client-disconnect-503]
---

# Playground 提交结果待确认的查证

**Why** 2026-12-10 排查 Playground「提交结果待确认」。前端在提交阶段遇到非明确 4xx 错误时显示此状态。HTTP 5xx、浏览器请求异常和前端构造入参失败都可能进入该分支。Toast 的「请先查看生成记录」是非 `ApiError` 分支的文案，和后端审核或推理的终态没有直接对应关系。当次用账号和组织精确查询管理台、再用可归属 Trace 核对资料与模型读取，只看到成功的请求，未找到生成提交或建单。具体客户端异常没有回执可定因。[前端提交与 Toast 分支](https://github.com/world-sim-dev/sandai-website/blob/81706f89513238076da9012bc600b2c432e01554/apps/platform/src/features/playground/pages/playground-page.tsx#L123-L175) · [错误状态分类](https://github.com/world-sim-dev/sandai-website/blob/81706f89513238076da9012bc600b2c432e01554/apps/platform/src/features/generations/presentation.ts#L28-L37)

**How to apply** 先沿管理台账号与组织目录精确定位主体，再查生成记录和 `POST /api/v1/platform/generations` 的 Zeus 日志。区分 `PlatformMediaController.models` 和 `create`，将 Digest 的业务码和同 Trace 的 RequestCompletion HTTP 状态对照。若已建单，按任务 ID 查终态。若无可归属的 POST，收集用户点击的北京时间及浏览器 Network 中该 POST 的 HTTP 状态或客户端错误，以及 Request ID。Network 里没有 POST 时查 Console 的前端异常。敏感凭据、完整手机号和 Cookie 不进入 Wiki。[开放平台日志看板](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/openapi-logs-v2-draft)
