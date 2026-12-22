---
name: change-center-archive-and-direct-trace
type: pitfall
created: 2026-12-22
updated: 2026-12-22
tags: [sisyphus, change-center, oss, acceptance]
links: [sisyphus, feishu-release-read-errors]
---

# 变更审查的归档权限与选例依据

2026-12-22 在[新加坡发布记录](https://github.com/world-sim-dev/sisyphus/actions/runs/50989676597)对应的 `bc8b5bf7f` 上，两个项目提交首批变更都返回 503。复核入口为 Orca 任务 118 的生产回读、独立复核和隔离回放附件。实时状态请重读任务与项目 API。该版本的[变更归档实现](https://github.com/world-sim-dev/sisyphus/blob/bc8b5bf7fb6d96b7c553bc5e2d41660db952f142/backend/internal/modules/changes/reports.go)在制品桶根目录查找逻辑键 `changes/<项目>/<摘要>`。

**Why:** 通用存储可用性检查只覆盖它实际读写的路径。共享桶只允许访问业务子目录时，根目录查询可能失败。归档发生在数据库写入前，所以能同时看到分析请求失败和审查记录为空。相同请求在隔离 MySQL 8.0.18、四组运行权限和限制子目录的模拟存储中复现了这一结果，线上具体错误仍需存储错误记录或修复后的实测确认。另一个独立问题见[场景匹配](https://github.com/world-sim-dev/sisyphus/blob/bc8b5bf7fb6d96b7c553bc5e2d41660db952f142/backend/internal/modules/assets/scenario_context.go)中 `markMatchedInputs` 对服务依赖的条件判断。缺少服务图时，能找到候选场景也可能丢失逐项命中依据。

**How to apply:**

1. 记录请求时间、项目、仓库、环境、版本区间、稳定批次名和请求 ID。先核对列表和详情是否已提交。把[飞书来源配置错误](feishu-release-read-errors.md)和变更报告归档错误分开，两者都可能返回 503。
2. 比对制品桶授权子目录、实际对象键和 API 使用的存储客户端。用受限存储和同一请求做对照，核验不可覆盖写入、解密回读、字节数与摘要、重试幂等及跨项目隔离。不要靠放宽整个桶的权限消除错误。改存储布局时保留历史读法，验证新旧档混合对账和旧副本退出顺序。
3. 按仓库和地区分别固定上次和本次已证实的制品。依据[对账契约](https://github.com/world-sim-dev/sisyphus/blob/bc8b5bf7fb6d96b7c553bc5e2d41660db952f142/docs/contracts/change-center.md)，在分批前独立生成清单与摘要。按目标内从零开始的索引逐项还原文件和配置键，校验所属项目、仓库、环境及用例，另测同路径跨仓、跨区和缺少服务图的情况。
4. 把清单完整、场景命中、预期可判定、自动化绑定、建计划、实际执行、结果归档分别验收。对账通过时仍可能需要拦截计划。宽泛目录下的关联用例只能证明它实际检查的行为。涉及预期、依赖或运行证据缺口时保留阻断原因。
5. 扫描排查单独追踪。[扫描程序](https://github.com/world-sim-dev/sisyphus/blob/bc8b5bf7fb6d96b7c553bc5e2d41660db952f142/runner/sisyphus_runner/scan_job.py)会把 checkout 失败写入结果并返回，collect 遇到已有结果会直接退出。看到主容器启动只能证明初始化进程退出。要结合 revision、任务终态、case-index 回执、summary 和服务端记录，判断是拉取、收集还是上报失败。
