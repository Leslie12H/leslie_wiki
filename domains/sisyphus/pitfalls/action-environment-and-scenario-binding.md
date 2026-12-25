---
name: action-environment-and-scenario-binding
type: pitfall
created: 2026-12-23
updated: 2026-12-26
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

## 为什么两处 repository_id 要分开填

2026-12-23 对照了[收件绑定的路由判断](https://github.com/world-sim-dev/sisyphus/blob/f4d81d4b2334b71714531be9c640d5a6ff1dc197/backend/internal/modules/runs/github_notifications_dto.go#L161-L178)和[审查策略的校验](https://github.com/world-sim-dev/sisyphus/blob/f4d81d4b2334b71714531be9c640d5a6ff1dc197/backend/internal/modules/runs/github_actions_review.go#L42-L54)。同名字段使用两套编号，混填时通知可能匹配不到，或无法关联项目服务。

- 创建收件绑定时，`repository_id` 对应 GitHub 数字仓号。审查策略把这个值放在 `github_id`，另从项目仓库目录取 `repository_id`。再分别核对服务主键与服务仓库关联行主键。即使两者当前数值相等，也不能互相代填。
- 对新建绑定使用平台[创建响应](https://github.com/world-sim-dev/sisyphus/blob/f4d81d4b2334b71714531be9c640d5a6ff1dc197/backend/internal/modules/runs/http_github_notifications.go#L76-L108)的 `hook_id` 作为策略的 `binding_id`，按返回路径接收事件。签名引用和 worker 查仓凭据分开管理。首批填报示例见 Orca 118 的 e3691。
- 核对手选发布时，按实际作业逐区检查[部署脚本的 preflight 输出](https://github.com/world-sim-dev/zeus/blob/ea7f6d75a1c2f6494a7175a8ed0965ecd875570c/deployment/magi/deploy.py#L776-L805)。`environment` 是环境名，`deployments` 是工作负载名列表，`previousImages` 以角色为键。重复预检须核对同一作业内列表、各键及原镜像是否一致，时间须早于该服务的更新。逐区回读依据见 Orca 118 的 e3692。

## 2026-12-26 · 普通 dev 与上海 cn-dev 的同名服务

**Why**　[VidMuse Zeus 主干部署 #636](https://github.com/world-sim-dev/vidmuse-zeus/actions/runs/51801521899/job/160146867529)中，接入动作带有上海地区参数，但实际集群输入与[普通 dev 工作流](https://github.com/world-sim-dev/vidmuse-zeus/blob/766977fd72699d8ee8f140dc14f33ae031fcbcb5/.github/workflows/main-dev-cicd.yml#L45-L50)和[新加坡发布配置](https://github.com/world-sim-dev/sisyphus/blob/99f3f2bf2a400d4335dd0702e7700c0764a8051b/.github/workflows/sg-app-204.yml#L96-L101)一致，与[上海开发环境](https://github.com/world-sim-dev/vidmuse-zeus/blob/766977fd72699d8ee8f140dc14f33ae031fcbcb5/.github/workflows/vidmuse-cn-dev-deployment.yml#L56-L68)不同。仅凭地区参数或部署名会把两个集群的同名服务混在一起。

**How to apply**　以当前作业检出的版本为准，先把调用链中的集群参数逐字符比较，只留匹配结果。再查[实际命名空间](https://github.com/world-sim-dev/vidmuse-zeus/blob/766977fd72699d8ee8f140dc14f33ae031fcbcb5/.github/workflows/base-deployment.yml#L92-L109)、[国际开发环境约定](https://github.com/world-sim-dev/vidmuse-zeus/blob/766977fd72699d8ee8f140dc14f33ae031fcbcb5/docs/specs/zeus/jvm-runtime.md#L18)与[上海约定](https://github.com/world-sim-dev/vidmuse-zeus/blob/766977fd72699d8ee8f140dc14f33ae031fcbcb5/docs/specs/zeus/shanghai-dev-deployment.md#L6)。项目地区占位符与命名空间即使都叫 default，也不产生归属证明。按集群、命名空间、控制器和容器取得同窗口的运行摘要，缺失时保持待核。脱敏样本见 Orca #118 e4154。
