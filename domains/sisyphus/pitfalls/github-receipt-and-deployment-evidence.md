---
name: github-receipt-and-deployment-evidence
type: pitfall
created: 2026-12-22
updated: 2026-12-22
tags: [sisyphus, github, webhook, acceptance]
links: [sisyphus, change-center-archive-and-direct-trace]
---

# GitHub 事件受理、留档与部署的分层验收

2026-12-22 在新加坡 Sisyphus 项目 1 的 `vidmuse-zeus` 完成仅接收留档的核验。详见 Orca 任务 118 的 e3229、e3245 和[项目接收记录](https://sisyphus.sandaii.cn/#/projects/1/settings/notification-targets?channel=github)。下述规则以当时的 [bc8b5bf7f](https://github.com/world-sim-dev/sisyphus/commit/bc8b5bf7fb6d96b7c553bc5e2d41660db952f142) 为准，复验时先核对线上版本。

**Why:** 同一个工作流能执行发布和只读检查。比如 [51008608546](https://github.com/world-sim-dev/vidmuse-zeus/actions/runs/51008608546) 使用 `deploy.yml` 只做检查。把这次成功算成一次业务上线会污染版本基线。另一方面，GitHub 显示 202 只说明入口接收了投递，不能据此统计存档条数、分析结果或通知送达。

**How to apply:**

1. 按项目、仓库 ID、接入绑定和北京时间窗口比对两边全部分页。先按[接收处理分支](https://github.com/world-sim-dev/sisyphus/blob/bc8b5bf7fb6d96b7c553bc5e2d41660db952f142/backend/internal/modules/runs/http_github_notifications.go#L294-L325)划定应留档范围。`ping` 只更新连接状态，`workflow_run.requested` 跳过，`in_progress` 和 `completed` 独立留档。用 delivery ID 对应投递，再对 run、attempt、SHA、动作和结论。重投按逻辑事件去重。
2. [PR 接收逻辑](https://github.com/world-sim-dev/sisyphus/blob/bc8b5bf7fb6d96b7c553bc5e2d41660db952f142/backend/internal/modules/runs/github_pull_request.go#L35-L85)保留创建、推送新提交、重新打开及已合并关闭。关闭但未合并的 PR 跳过。[响应](https://github.com/world-sim-dev/sisyphus/blob/bc8b5bf7fb6d96b7c553bc5e2d41660db952f142/backend/internal/modules/runs/github_notifications_dto.go#L117-L124)中 `pull_number` 标识 PR，`run_attempt=0` 表示不适用。按 PR 号、动作、目标分支和对应 SHA 验证。历史元数据在隔离环境重建事件，只能证明解析与去重，生产验收还需要启用后的真实投递。
3. 仅留档时，单独回读分析与飞书均跳过、无执行副作用、其他项目无串入。判断上线须另查具体 job、目标服务、地区、部署回执和运行制品。确认实时版本还需带采样时间的当前观测。验收记录不要保存带签名的请求、Webhook 地址或凭据。
