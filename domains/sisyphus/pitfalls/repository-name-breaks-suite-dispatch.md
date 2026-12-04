---
name: sisyphus-repository-name-breaks-suite-dispatch
type: pitfall
created: 2026-12-04
updated: 2026-12-04
tags: [sisyphus, repository, schedule, runner]
links: [sisyphus, vidmuse-playground-oss-entrypoints]
---

# Sisyphus 仓库名称变更后套件无法派发

**Why:** 套件和已有执行计划按项目及仓库名称找活跃仓库。GitHub 仓库重命名后，把 Sisyphus 的仓库名称也改成新名会让旧套件找不到绑定。2026-12-04，Vidmuse 的 13 个套件仍引用 `vidmuse_test`，活跃仓库名称变成 `sandai_test`，套件详情返回 `424 suite_repository_missing`。接口巡检重试停在排队，Worker 在准备 Job 前记录 `Execution repository is not configured: vidmuse_test`。

**How to apply:** 先核对 GitHub 新旧地址的仓库 ID 和目标提交，再对照 Sisyphus 仓库列表、套件摘要与详情。如果旧名仍是全部套件的绑定，在原仓库记录恢复该内部名称，保留新 GitHub URL、仓库 ID、凭据引用、路径和已索引分支。回读套件详情和仓库字段后，重新派发被卡住的重试。原排队尝试可能已经耗尽 Worker 重试，使用重试入口生成新 Attempt，避免重复运行。上线验收看相同 Git 提交的 Runner、JUnit、结果入库，再回读需要恢复的定时计划。

证据入口：[接口巡检复跑](https://sisyphus.sandaii.cn/#/projects/1/execution/runs/RUN-20261204-0003?attempt=3&section=logs) · [Vidmuse 定时策略](https://sisyphus.sandaii.cn/#/projects/1/execution/trigger-policies/schedules)。

2026-12-04 现场在仓库记录 `1` 恢复内部名 `vidmuse_test`，GitHub URL 继续使用改名后的仓库。回读确认配置和分支索引一致，原先返回 424 的套件详情恢复。接口 Attempt 3 使用当时 `main` 的提交 `dea2cb16`，244 条用例全部入库，203 通过、0 失败、41 跳过，JUnit 和 HTML 均可读。与 2026-11-30 同套件的成功基线相比，新增 30 条超级管理员权限跳过和 1 条反馈运营权限跳过。用户随后要求恢复原有 UI 与接口计划，回读 `54`、`56`、`64`、`69` 已启用，其他原停用计划维持停用。
