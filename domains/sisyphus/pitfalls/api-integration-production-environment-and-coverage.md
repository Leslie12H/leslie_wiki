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
