---
name: mv-shared-skills-startup-and-alert-coverage
type: pitfall
created: 2026-12-10
updated: 2026-12-10
tags: [vidmuse, mv, aion, sisyphus, monitoring]
links: [vidmuse-aion, vidmuse-thread-log-lineage-entrypoints, sisyphus, vidmuse-playground-oss-entrypoints]
---

# 默认 MV Runner 启动失败与告警覆盖

**Why:** 2026-12-09 21:13 至 2026-12-10 11:49（北京时间），按生产 Admin 的创建时间与精确 Plugin ID 分页并按 Thread ID 去重，默认 MV `general-mv-main-dsl-v2-en-0821-grok-45` 的 223 条中有 219 条 `failed`、4 条 `waiting`、0 条 `success`。同一分类的 `Atelier-runner` 仍有成功样本。首条在 21:17:54 创建，21:19:55 写入失败。跨时段的三个 Runner 样本均记录 `pool_activation_failed | error_type=SharedSkillsStartupError`，随后被写入失败。共享 Skills 初始化的更细失败分支须沿缓存生产方日志查证。21:48 投递的 P2 跟踪 Zeus Thread 消息流 HTTP 500，21:54 已发送恢复回执。同一默认 MV 插件在后续时段继续失败。

**How to apply:**

1. 用生产 Admin Thread 列表按真正的 `plugin_id` 过滤并翻到 `has_more=false`。按状态分桶，保留等待中记录，再沿 [Thread 日志链路](../refs/thread-log-lineage-entrypoints.md) 对齐 Runner 启动和终态回写。先固定创建时窗，再提取具体触发日志和版本。
2. `SharedSkillsStartupError` 只有类型时，按实际 `plugin_revision`、运行镜像和缓存准备记录查等待超时、准备失败或路径校验，区分其实际分支。对照 [Runner 共享 Skills 启动代码](https://github.com/world-sim-dev/aion/blob/3128faa4fc33bd0e054965d4cd8a104a7cf78cd5/apps/runner/shared_skills_startup.py) 与 [Runner 失败回写](https://github.com/world-sim-dev/aion/blob/3128faa4fc33bd0e054965d4cd8a104a7cf78cd5/apps/runner/main.py#L1135-L1143)，核对当时生效的版本。以新 Thread 到业务成功终态和成片可读为恢复证据。
3. 线上自动化的核对链从 [Sisyphus 触发策略](https://sisyphus.sandaii.cn/#/projects/1/execution/trigger-policies/schedules) 到实际 Run、环境、插件、终态断言、通知投递回执。2026-12-04 恢复记录中的 `api-integration` 为 Dev。平台 API 就绪和 Worker 副本就绪只能说明平台可服务。生产告警按环境、Plugin ID 和业务终态计算失败率和零成功，并和 HTTP 500 通知分别回放。

现场证据：[首条窗口内失败 Thread](https://prod-vidmuse-admin.vidmuse.ai/playground/thread/c52f6141-4bd3-4e9b-ada6-054b5f6abc83) · [次日同异常 Thread](https://prod-vidmuse-admin.vidmuse.ai/playground/thread/e2c34acf-fbc0-4f01-be95-a7fbc7e85fdb) · [首条 P2](https://applink.feishu.cn/client/chat/open?openChatId=oc_a31e9e45e2594645c21954573619231f&position=22869) · [HTTP 500 恢复卡](https://applink.feishu.cn/client/chat/open?openChatId=oc_a31e9e45e2594645c21954573619231f&position=22872) · [排查记录](codex://threads/01a25e0d-ef32-78c2-b5f3-bd8248c74254)。
