---
name: sisyphus-scenario-archive-and-runtime-observation-verification
type: pitfall
created: 2026-12-17
updated: 2026-12-17
tags: [sisyphus, mysql, json-constraints, archive, mtls, runtime-observation]
links: [sisyphus, sisyphus-schema-cleanup-ledger-and-json-checks, sisyphus-project-isolation-and-historical-evidence, sisyphus-shared-suite-scope-and-evidence-freshness]
---

# Sisyphus 场景归档约束与三路运行时观测核验

**Why:** 2026-12-17 围绕候选提交 `d12bbc40ac33ad8b18c22a34ddbc0c6e487a6587` 的隔离复核暴露出两类高风险边界：

1. **归档零项的 `omitempty` 与数据库数组约束、旧 JSON 状态残留：** 无用例场景归档时，若应用序列化误用 `omitempty` 或省略空数组，会导致空数组字段缺失或 `null`，与数据库 JSON 数组长度物理约束冲突；同时旧记录 JSON 载荷可能仍写着 `active`，若读写路径未以状态列 `archived` 覆盖旧 JSON，已归档场景会被误判为可编辑。
2. **三路运行时观测的重启持久性、旧样本重放与跨批次混用：** 运行时一致性判定同时依赖授权（`GRANTS`）、水位（`HEADS`）与观测（`OBSERVATIONS`）三路独立服务。撤权后重启进程、旧授权搭配旧观测重放、重授后复用撤权前旧观测、单区停机或跨批次混用，只要有一项校验缺失，就可能把失效或不可比样本误判为“一致”。

**How to apply:**

1. **核验场景归档的零项空数组、物理约束与只读冲突：**
   - 在隔离 MySQL 受限四连接池下，对**无用例场景**执行归档，确认返回 200，且受限资产池回读 `case_ids`、`case_versions`、`archived_points` 均为非空 JSON 数组 `[]`；同时验证三个数组长度不一致时仍被数据库物理约束拒绝。
   - 构造旧 JSON 仍为 `active` 的归档记录，核对数据库状态列 `archived` 覆盖旧 JSON：管理员与查看者读取资产均为 `archived`，读取配置均为 `archived=true`、`editable=false` 且保留原有登记。
   - 覆验权限、版本与幂等边界：首次归档版本递增；旧版本与当前版本重放归档均返回 409；管理员对已归档场景执行登记或解绑写操作返回 409（即便传入当前版本也返回 `stale_version`，前端如 `RuntimeBindings.tsx` 应按 `archived` 状态提示只读，而非仅凭错误码判断版本冲突）；查看者归档与写配置返回 403；重放及拒写后回读确认归档人、归档时间、版本、登记修订与原有目标 ID 未被修改。
2. **按九阶段矩阵核验三路 mTLS 授权、水位与观测：**
   - `GRANTS`、`HEADS`、`OBSERVATIONS` 分别以独立进程、独立服务证书与只读快照库运行，API 持客户端证书经 mTLS 双向校验并核对每次挑战哈希无重复。采集侧独立校验各目标 `/version`（进程、地区、批次、运行结果、库结构与嵌入提交）及磁盘制品、配置、迁移脚本的 SHA-256 与 Git 内容一致；数据库回读确认异批重绑后旧目标退役、新目标生效，查看者写操作 403、管理员 200。
   - 逐阶段对照后端直调响应与真实前端组件（`RuntimeLookup`、`RuntimeDifference`）二次查询的 JSON 完全一致，并核对页面结论、可见回执数、完整提交号与三类摘要（制品、配置、迁移）：
     - **同批异版 → 同批追齐：** 双区可见回执由“不同”变为“一致”。
     - **全撤 → 重启授权与水位进程：** 撤销授权推进集合版本与水位版本后，重启 `GRANTS` 与 `HEADS` 进程重新打开只读库，仍保持“未知”与 0 可见回执，证明撤权状态不随进程重启回退。
     - **旧授权配旧观测重放：** 仅令 `GRANTS` 回退读取旧授权记录而 `HEADS` 保持最新撤销水位（授权集合版本 < 水位版本），搭配旧观测仍须判“未知”与 0 回执，阻断旧授权重放。
     - **重授配旧观测 → 重授重新实采：** 重新授权推进水位但沿用撤权前旧观测样本仍判“未知”与 0 回执；仅重新实采新快照后才恢复“一致”。
     - **单区停机：** 真实终止一区进程并发布仅含另一区的新快照，可见回执降为单区，整体与各维度均判“未知”。
     - **跨批次不可判一致：** 一区以旧制品、不同批次标识重启并上报时，即便双区均有可见回执，整体必须判“未知”并标记 `batch_mismatch`，禁止把跨批次样本判为一致。
3. **已证明范围与未证项：**
   - 上述复核基于本地无远端合成仓、合成 CA 与本机控制器、OAuth stub、受限四池与单库私有 MySQL（临时刷盘参数不验崩溃耐久性）及临时前端挂载壳，**仅证明候选提交 `d12bbc40` 在受控本地链路下的约束与判定逻辑，绝不代表已合入主线或生产部署状态。**
   - 尚未验证整站导航、真实飞书登录、真实授权平台与跨故障域防灾备回退、真实采集器、旧回执有效期内自动探活、离线诊断页面展示、裁决流程、全量 CI 以及后续新编号迁移与授权模板变更。

## 查证入口

- [Sisyphus 平台](../README.md) · [旧表清理、历史迁移账本与 JSON 物理校验](schema-cleanup-ledger-and-json-checks.md) · [项目隔离与历史证据验证](project-isolation-and-historical-evidence.md) · [共享测试仓的选集边界与证据时效](shared-suite-scope-and-evidence-freshness.md) · [系统设计](https://j0yswlgboxz.feishu.cn/wiki/T90VwleXUifVE0kfnUlcP7DhnVg)。
