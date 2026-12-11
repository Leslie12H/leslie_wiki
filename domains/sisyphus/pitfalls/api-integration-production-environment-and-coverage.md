---
name: sisyphus-api-integration-production-environment-and-coverage
type: pitfall
created: 2026-12-11
updated: 2026-12-11
tags: [sisyphus, vidmuse, api, production, coverage]
links: [sisyphus, sisyphus-musi-test-schedule-cleanup, vidmuse-playground-oss-entrypoints]
---

# 接口自动化的生产环境与覆盖率

**Why:** 2026-12-11 回读发现，启用的 `api-integration` 定时策略 #64 绑定 Dev，停用的历史策略 #55 绑定 `prod`。项目当时列出的海外生产键为 `online`，实际目标 `https://vidmuse.ai`。从 2026-12-09 21:13 至 2026-12-11 14:25（北京时间），Dev 定时执行 10/10 通过。成功率只描述这一环境与触发方式的终态。

2026-12-11 14:25 手动触发 [海外生产 Run](https://sisyphus.sandaii.cn/#/projects/1/execution/runs/RUN-20261211-0016)，固定为与 [当天 Dev 定时 Run](https://sisyphus.sandaii.cn/#/projects/1/execution/runs/RUN-20261211-0012) 相同的测试提交。Runner 日志核对出站命中 `vidmuse.ai`。生产 Run 终态通过，JUnit 回读 244 条、0 失败、0 错误。pytest 为 176 通过、67 跳过、1 个预期失败，Sisyphus 将预期失败并入跳过。生产相对 Dev 新增 27 条跳过，逐条比对都属于 super-admin 权限检查。该次是按用户要求发起的一次手动回归，本次关闭了外部群通知。

**How to apply:** 先核对项目 [环境配置](https://sisyphus.sandaii.cn/#/projects/1/project-settings/environments) 和 [触发策略](https://sisyphus.sandaii.cn/#/projects/1/execution/trigger-policies/schedules)，以 `env_key`、实际目标与 Runner 出站记录联合验收。查询 Run 成功率时使用窗口、Suite、环境和触发方式对应的运行事实。比较用例覆盖时固定测试 SHA，按 node ID 对照 JUnit，分别列通过、失败、跳过、预期失败与权限原因。报告读回后核对用例入库和平台终态。[生产 JUnit](https://sisyphus.sandaii.cn/api/v1/runs/RUN-20261211-0016/artifacts/44889/content?project_id=1)。

## 2026-12-11 海外生产定时巡检接入前端报警群

旧策略 #55 使用了项目已无对应配置的 `prod` 环境键，通知目标是测试群。2026-12-11 新建 [定时策略](https://sisyphus.sandaii.cn/#/projects/1/execution/trigger-policies/schedules) #75「生产接口巡检-30min」，为 `api-integration` 显式绑定 `online`，采用 `*/30 * * * *`、`Asia/Shanghai`，同一策略前一轮仍在运行时跳过当次触发。#55 保持停用，Dev #64 继续运行。长期状态以策略页和执行记录为准。

**Why:** 接口套件的 Dev 定时成功率无法反映海外生产可用性。旧策略连向测试群，直接恢复也无法沿用现有的生产报警路由。新策略选择了与 Musi、前端巡检相同的「VidMuse前端报警」目标。Musi 的历史通知回执 #4213 记录该目标已成功送达，对应 [原飞书告警](https://applink.feishu.cn/client/chat/open?openChatId=oc_988e428a32f78777c21da4509293e00b&position=781)。

**How to apply:** 回读启用状态、环境和通知目标，确认同一个 suite 与环境只有一条启用规则。按 cron 预计触发时间检查实际 `schedule` Run、终态与通知记录。定时策略 API 的 `next_fire_at` 在本次回读为 `null`，实际触发以 Run 证据为准。失败或超时才推送，成功时检查同一目标的跳过回执。

2026-12-11 16:00（北京时间），[首次定时 Run](https://sisyphus.sandaii.cn/#/projects/1/execution/runs/RUN-20261211-0021) 通过。Sisyphus 入库 176 条通过、0 条失败、68 条跳过。飞书回执 #4266 指向「VidMuse前端报警」，状态为 `skipped/event_not_matched`，与仅失败通知的配置一致。
