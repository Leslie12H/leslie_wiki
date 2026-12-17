---
name: sisyphus-feishu-project-release-verification
type: reference
created: 2026-12-17
updated: 2026-12-17
tags: [sisyphus, feishu-project, delivery, evidence]
links: [sisyphus-change-validation-architecture-review, sisyphus-shared-suite-scope-and-evidence-freshness, sisyphus-scenario-archive-and-runtime-observation-verification]
---

# 飞书项目上线单与分区验收的联动核对

**Why**　发布意图、实际部署和验证结论由不同系统负责。飞书项目保留上线单、负责人和审批，业务流水线提供实际生效的版本与部署回执，Sisyphus 按修订、服务、地区和批次保存验证依据。收到一条通知、能打开工作项链接、能导入导出件和已接通双向同步，需要分别验证。范围见[架构蓝图](https://j0yswlgboxz.feishu.cn/wiki/J9E1wB5gaimrb6kqYtYcLyVDnjd)。

**How to apply**

1. 在目标空间核实实际工作项类型、节点流或状态流及可读写字段。核对[项目插件授权](https://project.feishu.cn/b/helpcenter/1p8d7djs/4id4bvnf)和[字段配置](https://project.feishu.cn/b/helpcenter/1p8d7djs/3tsposa2)。通用飞书机器人、云文档权限和项目插件权限要分别取证。
2. 对照[事件监听](https://project.feishu.cn/b/helpcenter/1p8d7djs/lvojfwht)检查重复、乱序、重发和超时。用事件标识过滤重复通知，按租户、空间、工作项类型和 ID [回读原单](https://project.feishu.cn/b/helpcenter/1p8d7djs/r9jxqxnd)。核对同步源的缺口和补偿记录，避免用最后到达的通知直接覆盖范围。
3. 从 [Sisyphus 变更集](https://github.com/world-sim-dev/sisyphus/pull/152/files)定位 `scripts/release/delivery_export.py` 的导入映射及 `backend/internal/modules/deliveries/freeze.go` 的冻结条件。检查关联键和单号生成逻辑。相同单号及版本的幂等回放不能证明同一飞书工作项只生成一组验收记录。
4. 实测仅改负责人、增加迁移、回滚节点和迟到结果四条路径。按[证据适用范围](../pitfalls/shared-suite-scope-and-evidence-freshness.md)复核旧证据。若已获授权，按[更新工作项](https://project.feishu.cn/b/helpcenter/1p8d7djs/3e73r2k5)核对限定字段的写入及读回，确认旧版本不能覆盖最新结论，回写不会触发重复验证，审批节点没有被推进。

## 原有历史上线单导入与纯投影边界

**Why**　原有历史上线表格常含标题行、中间空行、旧抽样快照、未勾选行、短标签以及预发或已取消的作业记录；同时，参数化部署流水的工作流 `head_sha` 常与实际传入的被部署版本参数不同，同一窗口内也可能穿插异版或重复部署。若导入校验忽略表头偏移、允许抽样与全表混用，或只按 `head_sha`、单次流水结果、注册表所在区推断生产实测，就会漏掉真实部署或污染冻结历史单。

**How to apply**

1. **表头偏移与空行对账：** 明确物理第 1 行为表头的偏移口径（去表头后有效行数 = 服务行数 + 空行数）。必测硬拒绝反例（服务行或空行落在第 1 行表头、超出物理末行越界、服务行/空行/明细重号、服务行与空行重叠、明细指向空行或不存在行、注入非空实测字段）与部分降级反例（`headers_excluded=false` 时降级为未核实部分记录且前端拒绝渲染未核实空行与标签；缺空行、漏行、勾选计数或来源/修订缺失时保持 `reconciled=false`）。
2. **抽样与全表双向冲突及双文件错配拦截：** 同项目、同修订下，先冻全表再导入旧抽样、或先冻旧抽样再导入全表，均须返回冲突（`ErrConflict`）且保留原有冻结记录；仅完全同内容重放幂等返回同一 ID。主文件与行明细允许逆序输入产出等值清单，但文档来源不同、修订号不同、抽样主文件配全表明细、篡改完整提交号计数、双主文件、双明细、已嵌入行账本再配明细、超文件数或受控清单混配明细均须拒绝。
3. **短标签不推演，预发与取消不可代生产：** 短标签（即便与邻行完整提交号前缀相同）只保留原 `Tag`，不得自动推断完整提交号；未勾选服务仍保留声明版本。预发成功与生产已取消作业绝不转为生产实测，也不得把旧取消任务覆盖为成功；历史单冻结后保持无生产观测、分区状态为空数组 `[]`（非 `null`）与空事件，并拒绝部署回执、巡检、指派与结单写操作。
4. **按实际部署参数逐条核对流水，分开七项事实：** 对照原单（如[2026-12-15 Release 原单](https://j0yswlgboxz.feishu.cn/wiki/ZeqNwNwOuixverkbkbKcC8H9nCb)）回查部署流水时，不能只按工作流 `head_sha` 检索——工作流自身提交与实际被部署参数可以不同（参考[部署回执示例](https://github.com/world-sim-dev/vidmuse-zeus/actions/runs/49756839030/job/153282174218)），否则会漏掉真实部署。须按实际部署参数、服务与 Job 元数据逐条核对，并分开七项事实：① **被部署参数**（完整提交号或完整标签）；② **镜像摘要**（核对冒烟与部署镜像摘要，但不等同于 Pod 正在运行的镜像）；③ **目标环境**（区分预发与生产，不能从镜像注册表所在区推断实际运行地区）；④ **部署结果**（记录单次成功或失败）；⑤ **公开发布**（客户端/CLI 须将部署成功、[公开发布结果](https://github.com/world-sim-dev/vidmuse-services/actions/runs/49800625529/job/153433965414)与最终用户可下载分开）；⑥ **运行观测**（集群 Pod 运行镜像与现场实采）；⑦ **授权批次**（灰度批次与当前有效采集授权）。同一窗口内同一服务若有相同版本两次部署、中间夹杂异版或随后另有版本，须逐条保留，不得合并视作同一版；历史流水成功不能直接计入生产验收通过。证据仅留原单修订、稳定 Job 链接、原始提交号与镜像摘要，不保存原始日志、凭据或用户内容。
5. **对接前同区多批纯投影边界：** 同区多仓服务须按各自仓库范围比较批次；单次比较混入多个仓库须触发整组 `scope_mismatch`（零回执），历史单调用返回空切片；未正式对接真实外部采集授权前，核查批次比较代码（如 `deliveries/batch_observations*.go`）无 HTTP 或 workflow 提前接线。
6. **已证明范围：** 2026-12-17 基于基线 `5cc04951001f163d9ef4fc33c40ebe0141a2c9ae` 与候选提交 `aebd9de1c9b3a472a106d78b54b4a2ded7941ef2`（父提交 `891a9ab0122a2385c606a8b3b942a1b0f55abc7b`）的隔离 MySQL 与定向单测仅构成候选增量差异的有限复核，未跑真实浏览器、全量 CI、真实外部授权/水位服务或后续迁移。脱敏导入文件的 `reconciled=true` 只证明导入文件自身物理行数、勾选计数与提交号计数自洽，**无法证明**原飞书文档完整性、未脱敏源站一致性、当前采集授权、已合入状态或生产实际部署；历史部署流水复核同样仅证明流水参数与作业结果，不证明灰度批次、运行地区、在途 Pod 制品或生产验收通过。
