---
name: feishu-project-inference-defect-triage
type: reference
created: 2026-12-07
updated: 2026-12-07
tags: [sandai-platform, feishu-project, inference, observability]
links: [sandai-inference-worker-restart-alert, athena-worker-sls-timestamp-replay, feishu-project-model-release-combination]
---

# Magi War Room 推理缺陷登记与证据回查

**Why** 飞书项目的工作项类型启用状态与空间导航可见性分别配置。推理告警里，日志未见结束信号、任务在库中仍未终态、Pod 或 GPU 进程实际重启是三个需要独立核实的现象。

**How to apply**

- 若「工作项管理 → 缺陷」的操作项显示「禁用」，表示该类型已启用。在「空间信息 → 导航配置」检查缺陷是否位于「不对空间成员展示」。切换该行的可见性并确认。保存后刷新，再从左侧打开[缺陷总览](https://project.feishu.cn/magi-war-room/issue/homepage)，核对能否打开列表和创建表单。
- [I-5 重启丢任务](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/alerting/grafana/inf-v2-worker-restart-lost-jobs/view) 用实际规则回放明细，固定评估窗口上界，把总数投影为 Job ID、Pod、开始与重启信号时间。用 [I-4 卡住清单](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inf-stages-v2-draft?viewPanel=panel-140) 与 Athena `jobs` 的 `status`、`completed_at`、`request_id` 核对影响。2026-12-07 的回放包含日志缺失但数据库已有成功终态的候选，登记时保留两份口径的差值。若需确认公开 API 的状态，继续以对应区域上游任务为准。
- [I-6 反复启动失败](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/alerting/grafana/inf-v2-worker-startup-failed-node/view) 按 Pod 和日志来源聚合，再以 Kubernetes 的 nodeName、容器状态及节点事件核对。发现 Node Ready、`RESTARTS=0` 但 Pod 常驻 NotReady 时，另查 [I-8 零产出](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/alerting/grafana/inf-v2-pod-stuck-no-output/view) 和 readiness，根因按现场证据登记。
- JKE 的事件新鲜度分正文时间、索引时间、SLS 接收时间验证。相关查询和 Scan 完整性核对见 [Worker SLS 回放](../pitfalls/athena-worker-sls-timestamp-replay.md)。发现版本字段用于项目归档，实际执行部署和故障归因在缺陷描述中记录。

2026-12-07 登记入口见 [Worker 重启丢任务](https://project.feishu.cn/magi-war-room/issue/detail/7200556078)、[Worker 启动失败](https://project.feishu.cn/magi-war-room/issue/detail/7200626603)、[JKE 日志量与入库延迟](https://project.feishu.cn/magi-war-room/issue/detail/7200038132)。逐任务 ID、窗口和截图集中在对应工作项。

## 缺陷创建后无法选择经办人

2026-12-07 核对三条缺陷的详情页，均在 OPEN、经办人为空，当前报告人账号中的人员控件为禁用，OPEN 操作提示无操作权限。角色设置允许空间成员编辑经办人，这条基础权限需要与实际详情控件和流转权限分别核实。

[通用缺陷流程](https://project.feishu.cn/magi-war-room/setting/workObject/issue?currentTemplate=11327541&menuTab=flowManagement) 的 OPEN 仅授权经办人流转，OPEN 到 IN PROGRESS 的表单又要求填写经办人。新建页的经办人控件可打开选人器。若已有缺陷未分配且当前账号无法流转，先由有授权的人员处理首次分配，或由管理员核对 OPEN 的首次分配授权。设置变更后以原有实例回读为准。

## 经办人定向授权与空间成员回读

2026-12-07 复查时，当前账号在空间成员组中无匹配，用户组的全空间搜索将该账号标为非空间成员。可在「空间配置 → 工作项管理 → 缺陷 → 角色管理 → 经办人」为指定用户组授予编辑经办人人员权限。权限弹窗确认后还需保存角色，再重新打开实例验证。

本次为单账号建立[经办人编辑用户组](https://project.feishu.cn/magi-war-room/setting/userGroup/7716474556650736897)并保存定向规则。发布后回读发现飞书也把新增账号纳入普通空间成员组。以后给非成员建立专用组时，同时核对空间成员与有效权限变化。三条原有缺陷均实测能打开选人器。权限验收可以直接打开选人器，角色实际变更以工作项操作记录为准。
