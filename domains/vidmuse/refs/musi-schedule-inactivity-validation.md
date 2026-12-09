---
name: vidmuse-musi-schedule-inactivity-validation
type: reference
created: 2026-12-09
updated: 2026-12-09
tags: [vidmuse, musi, schedules, staging, acceptance]
links: [vidmuse-aion, vidmuse-zeus, vidmuse-ai-frontend, vidmuse-site-and-operations-directory]
---

# Musi 定时任务暂停与已读恢复验收入口

**Why**　暂停由 Manager 的后台扫描触发。恢复由 Musi 会话对可见助手消息上报已读后异步触发。首页未读徽标、任务列表、扫描日志各自记录不同阶段，需要用同一批任务 ID 对账。发布可能从 release 分支选取镜像，工作流 checkout 的 SHA 和实际镜像 tag 要分别核对。

**How to apply**　先读 [Manager 规则](https://github.com/world-sim-dev/aion/blob/main/docs/specs/manager/pa/schedule-inactivity.md) 和 [Zeus 调度接口](https://github.com/world-sim-dev/vidmuse-zeus/blob/main/docs/specs/zeus/pa/schedules.md)，按以下顺序取证。

1. 用 [Manager Staging 部署回执](https://github.com/world-sim-dev/aion/actions/runs/48066632556) 和 [Zeus Staging 部署回执](https://github.com/world-sim-dev/vidmuse-zeus/actions/runs/48066599097) 查部署清单及镜像来源。看当前 ACK CronJob 的挂起、计划和最近 Job，再对齐实际 Job 创建时间、完成时间和日志时区。发布回执本身只覆盖部署。
2. 扫描阶段在 Job 日志记录目标 Thread 的 24/48 小时窗口及任务数，逐个对齐 `/disable` 回执与用户任务列表的 `disabled`、空 `nextRunAt`。扫描按消息发送时间判断窗口。若日志显示休眠提醒已受理，还要在可见会话核对实际回复。无效 Zeus 身份的停用和禁止自动恢复查 [Aion #2158](https://github.com/world-sim-dev/aion/pull/2158)。国际 Staging 的扫描开关查 [Aion #2173](https://github.com/world-sim-dev/aion/pull/2173)。
3. 恢复阶段先保存首页未读数和任务状态，再从首页进入 Musi 对话，用浏览器网络记录批量 `read:true` 的回执。轮询任务状态，按同一批任务 ID 核对 `enabled`、下一次调度和原有 cron。最后刷新首页核对徽标和活动任务数。可另用临时任务做手动关闭与重复已读对照，复核后清理临时任务。[Aion #2052](https://github.com/world-sim-dev/aion/pull/2052) · [Zeus #709](https://github.com/world-sim-dev/vidmuse-zeus/pull/709)

2026-12-09 验收用了 2026-12-08 扫描已暂停的 Staging 付费账号。按 [ACK Job 日志](https://cs.console.aliyun.com/#/k8s/cluster/c8537cc4bdbe246968912d1aaefa38832/v2/workload/job/detail/default/staging-vidmuse-pa-schedule-inactivity-sweeper-29945040/logs?type=job&region=ap-southeast-1&ns=default) 对齐三条停用回执，再通过真实首页跳转验证三个任务恢复和未读归零。对照样本的提醒 POST 已受理，前端同一时段显示额度不足提示，未找到预期休眠文案。无效身份分支本次没有独立造样本。
