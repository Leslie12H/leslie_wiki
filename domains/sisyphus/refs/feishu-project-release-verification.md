---
name: sisyphus-feishu-project-release-verification
type: reference
created: 2026-12-17
updated: 2026-12-17
tags: [sisyphus, feishu-project, delivery, evidence]
links: [sisyphus-change-validation-architecture-review, sisyphus-shared-suite-scope-and-evidence-freshness]
---

# 飞书项目上线单与分区验收的联动核对

**Why**　发布意图、实际部署和验证结论由不同系统负责。飞书项目保留上线单、负责人和审批，业务流水线提供实际生效的版本与部署回执，Sisyphus 按修订、服务、地区和批次保存验证依据。收到一条通知、能打开工作项链接、能导入导出件和已接通双向同步，需要分别验证。范围见[架构蓝图](https://j0yswlgboxz.feishu.cn/wiki/J9E1wB5gaimrb6kqYtYcLyVDnjd)。

**How to apply**

1. 在目标空间核实实际工作项类型、节点流或状态流及可读写字段。核对[项目插件授权](https://project.feishu.cn/b/helpcenter/1p8d7djs/4id4bvnf)和[字段配置](https://project.feishu.cn/b/helpcenter/1p8d7djs/3tsposa2)。通用飞书机器人、云文档权限和项目插件权限要分别取证。
2. 对照[事件监听](https://project.feishu.cn/b/helpcenter/1p8d7djs/lvojfwht)检查重复、乱序、重发和超时。用事件标识过滤重复通知，按租户、空间、工作项类型和 ID [回读原单](https://project.feishu.cn/b/helpcenter/1p8d7djs/r9jxqxnd)。核对同步源的缺口和补偿记录，避免用最后到达的通知直接覆盖范围。
3. 从 [Sisyphus 变更集](https://github.com/world-sim-dev/sisyphus/pull/152/files)定位 `scripts/release/delivery_export.py` 的导入映射及 `backend/internal/modules/deliveries/freeze.go` 的冻结条件。检查关联键和单号生成逻辑。相同单号及版本的幂等回放不能证明同一飞书工作项只生成一组验收记录。
4. 实测仅改负责人、增加迁移、回滚节点和迟到结果四条路径。按[证据适用范围](../pitfalls/shared-suite-scope-and-evidence-freshness.md)复核旧证据。若已获授权，按[更新工作项](https://project.feishu.cn/b/helpcenter/1p8d7djs/3e73r2k5)核对限定字段的写入及读回，确认旧版本不能覆盖最新结论，回写不会触发重复验证，审批节点没有被推进。
