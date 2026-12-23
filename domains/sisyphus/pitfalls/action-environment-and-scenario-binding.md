---
name: action-environment-and-scenario-binding
type: pitfall
created: 2026-12-23
updated: 2026-12-23
tags: [sisyphus, github-actions, environments, scenarios]
links: [github-receipt-and-deployment-evidence, sealed-plan-manual-round]
---

# GitHub 发布参数与项目环境如何对齐

2026-12-23 以 VidMuse Blog 和 Landing 为例，核对 Actions 收件到用例执行的前提。工作流、两个作业的原始链接与脱敏现场表见 Orca 118 的 e3682、e3686。两项目的环境、服务和场景会变化，每次接入都重新读取。

**Why**　复用工作流里的 `with.env` 是传给下游的参数。它和通知绑定的 `deployment_environment`、业务环境、地区键分属不同配置。仓库与服务已经关联时，缺少同项目同地区的服务地址仍然会阻止审查。场景名称符合业务也可能缺少变更路径、用例或运行绑定。把这些状态合起来报成“已接入”，会让执行人到保存分析或创建计划时才看到缺项。

**How to apply**

1. 固定仓库数字 ID、分支、工作流 ID 和实际部署作业。沿复用工作流读到部署目标，确认作业和地区的对应关系。用项目管理端核实通知绑定中的环境标识，保留确认依据。不要从参数名、镜像仓库地区或 default 推导业务地区。
2. 分开记录平台仓库号、服务号和关联行号。按项目读取 environments，检查环境键、地区键及服务键在地址表中的有效映射。报告只留命中状态，不复制内网地址。
3. 分别检查场景仓库与路径、范围版本、关联用例和运行绑定。在服务图里核清范围和调用方后再记录完整性。手工执行和自动运行分开验收，不能用其中一项证明另一项可用。
4. 首次只接一个来源，核对新事件到评估、用例和报告。另行核对部署目标的在服版本与通知送达。缺口明确时只补对应配置，不重建已有绑定。

代码入口见 [动作绑定检查](https://github.com/world-sim-dev/sisyphus/blob/c1b48220fd3d02da8957d951863ea7efd1035d88/backend/internal/modules/businessline/action_target.go)、[通知策略](https://github.com/world-sim-dev/sisyphus/blob/c1b48220fd3d02da8957d951863ea7efd1035d88/backend/internal/modules/runs/github_actions_review.go) 和 [关系确认](https://github.com/world-sim-dev/sisyphus/blob/c1b48220fd3d02da8957d951863ea7efd1035d88/docs/architecture/continuous-quality.md)。阅读时先核对候选代码是否已经部署。
