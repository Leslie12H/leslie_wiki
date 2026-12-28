---
name: github-receipt-and-deployment-evidence
type: pitfall
created: 2026-12-22
updated: 2026-12-28
tags: [sisyphus, github, webhook, acceptance]
links: [sisyphus, change-center-archive-and-direct-trace, release-review-high-risk-scenarios-baseline]
---

# GitHub 事件受理、留档与部署的分层验收

2026-12-22 在新加坡 Sisyphus 项目 1 的 `vidmuse-zeus` 完成仅接收留档的核验。详见 Orca 任务 118 的 e3229、e3245 和[项目接收记录](https://sisyphus.sandaii.cn/#/projects/1/settings/notification-targets?channel=github)。下述规则以当时的 [bc8b5bf7f](https://github.com/world-sim-dev/sisyphus/commit/bc8b5bf7fb6d96b7c553bc5e2d41660db952f142) 为准，复验时先核对线上版本。

**Why:** 同一个工作流能执行发布和只读检查。比如 [51008608546](https://github.com/world-sim-dev/vidmuse-zeus/actions/runs/51008608546) 使用 `deploy.yml` 只做检查。把这次成功算成一次业务上线会污染版本基线。另一方面，GitHub 显示 202 只说明入口接收了投递，不能据此统计存档条数、分析结果或通知送达。

**How to apply:**

1. 按项目、仓库 ID、接入绑定和北京时间窗口比对两边全部分页。先按[接收处理分支](https://github.com/world-sim-dev/sisyphus/blob/bc8b5bf7fb6d96b7c553bc5e2d41660db952f142/backend/internal/modules/runs/http_github_notifications.go#L294-L325)划定应留档范围。`ping` 只更新连接状态，`workflow_run.requested` 跳过，`in_progress` 和 `completed` 独立留档。用 delivery ID 对应投递，再对 run、attempt、SHA、动作和结论。重投按逻辑事件去重。
2. [PR 接收逻辑](https://github.com/world-sim-dev/sisyphus/blob/bc8b5bf7fb6d96b7c553bc5e2d41660db952f142/backend/internal/modules/runs/github_pull_request.go#L35-L85)保留创建、推送新提交、重新打开及已合并关闭。关闭但未合并的 PR 跳过。[响应](https://github.com/world-sim-dev/sisyphus/blob/bc8b5bf7fb6d96b7c553bc5e2d41660db952f142/backend/internal/modules/runs/github_notifications_dto.go#L117-L124)中 `pull_number` 标识 PR，`run_attempt=0` 表示不适用。按 PR 号、动作、目标分支和对应 SHA 验证。历史元数据在隔离环境重建事件，只能证明解析与去重，生产验收还需要启用后的真实投递。
3. 仅留档时，单独回读分析与飞书均跳过、无执行副作用、其他项目无串入。判断上线须另查具体 job、目标服务、地区、部署回执和运行制品。确认实时版本还需带采样时间的当前观测。验收记录不要保存带签名的请求、Webhook 地址或凭据。

## 2026-12-23 如何选择变更前后的版本

**为什么要看作业明细**　仓库可以在不同地区部署不同版本。工作流也可能在部署成功后才因后续步骤失败。如果只统计整条流程成功的通知，旧评估可能继续被用于新计划。

**核对步骤**

1. **推送即部署。** 参考 [Blog 相邻两次主线发布](https://github.com/world-sim-dev/vidmuse-blog/compare/a42b0858db79e0af394888f6e73529e85df504ca...0efda310f8cd9c572b8d30b8b1650daa687c13f9)。先锁定项目、仓库、服务、工作流、分支与地区，再核两次实际部署作业和尝试号。保存评估、创建计划前重新判断是否已有后续完成事件，包含因通知偏好被过滤的失败。按完成时刻及重跑次数处理乱序，依据有歧义时保留旧记录供查看，暂停沿用。
2. **手选版本与地区。** 对照[美西部署](https://github.com/world-sim-dev/zeus/actions/runs/51236927550/job/158263954838)及[上海部署](https://github.com/world-sim-dev/zeus/actions/runs/51250800456/job/158309571387)。按工作流 ID、路径和预期作业名定位。逐项核发布前的地区与目标集合、同一服务的旧镜像、实际更新镜像及所有就绪副本的镜像摘要。重复预检需一致。无法从运行名称、触发分支或同仓其他服务推断目标版本。对当前在服另查控制者 UID、镜像、流量与采样时间。
3. **从差异到用例。** 对比同一地区的两个版本，同时检查配置类、数据库迁移和队列行为。以[模型并发迁移](https://github.com/world-sim-dev/zeus/blob/ea7f6d75a1c2f6494a7175a8ed0965ecd875570c/modules/domain/src/main/resources/db/migration/V20261221__org_model_concurrency.sql)为例，核实旧接口兼容、开关生效范围与迁移回退，分别选择在线和批量用例。参照[首批场景基线](../projects/release-review-high-risk-scenarios-baseline.md)查最新扫描结果。保存报告、建计划、实际执行、回读终态和回填要分开记录。

## 2026-12-23 公开站点按发布编号对账

**Why**　同一次[手选控制台发布](https://github.com/world-sim-dev/sandai-website/actions/runs/50472255211)可以生成普通环境作业和[正式发布登记](https://api.github.com/repos/world-sim-dev/sandai-website/deployments/8685069205)。前者使用触发提交，后者指向选定版本。把触发提交作为国内站点的版本，会把别的地区才发布的功能选进用例。

**How to apply**

1. 在 GitHub Deployments 中按仓库、产品和地区定位 `record_production_release`。核对生产标记、目标名、版本格式、已核验标记、状态以及关联运行。回执链接可能指向[构建](https://github.com/world-sim-dev/sandai-website/actions/runs/47652216876)，仍需单独定位实际部署作业。
2. 对采用[公开标记检查](https://github.com/world-sim-dev/sandai-website/blob/caefe0ec10fbd51901b2d33ac0202421e6e1638c/scripts/deploy/smoke.mjs#L46-L51)的站点，按[地区域名配置](https://github.com/world-sim-dev/sandai-website/blob/caefe0ec10fbd51901b2d33ac0202421e6e1638c/packages/site-config/src/index.ts#L8-L9)分别读取 `/__release.json`。记录采样时刻、状态码和 `releaseId`，只在目标地区内匹配。匹配缺失或冲突时保留未知。一次匹配只说明这次请求返回的版本，其他节点、流量和运行时配置仍待核。
3. 按同一登记环境找前一条发布，分别检查[国内差异](https://github.com/world-sim-dev/sandai-website/compare/287467a08ebb53402e0b93b3dd6552c1b10d75ee...47752c9adc8b48ec806cb32e607ecc41ce6ce269)和[国际差异](https://github.com/world-sim-dev/sandai-website/compare/078227354df27a234832ca3d02f7f5c00a0a3ccb...caefe0ec10fbd51901b2d33ac0202421e6e1638c)。共享包、地区专用功能和同仓其他应用各自判断。单看文件名或环境名容易漏判，例如 [App 目录同步](https://github.com/world-sim-dev/Vidmuse-App/blob/68c577bd67b01c25fd554c7733f97c6da96194d7/.github/workflows/sync-apps-dev.yml#L9-L37)允许在 prod 预演，需另核实际写入结果。脱敏实例见 Orca 任务 118 的 e3698。

## 2026-12-23 整体运行成功时如何识别缺失的发布材料

**Why**　VidMuse Web 的开发构建 [#2418](https://github.com/world-sim-dev/vidmuse.ai/actions/runs/51347907259/job/158644730776) 与 [#2419](https://github.com/world-sim-dev/vidmuse.ai/actions/runs/51355119126/job/158666713151) 都完成了部署。两个运行都显示成功，但上传 SourceMap 的步骤各返回一次 403。两次引用的是同一版[上传工作流](https://github.com/world-sim-dev/vidmuse.ai/blob/0e547d3738c8bc955d7a6bcc39362fcb92b87d51/.github/workflows/vidmuse-upload-sourcemaps.yml#L19-L44)，允许上传失败后继续。仅看工作流结论会遗漏错误定位能力可能受影响的风险。

**How to apply**　按仓库、运行编号、尝试次数取本次作业和步骤，再到运行对应的提交核对复用工作流。单独记录部署目标、部署结论与上传结论。上传被拒时，在对应环境核对应用和授权范围，按版本配对 JS 和映射文件，用既有错误核对定位结果。开发环境异常不能推定生产受影响，403 自身也无法证明具体哪一项授权有误。

## 2026-12-24 按发布目标拆开整轮结果

Athena 的[发布规则](https://github.com/world-sim-dev/athena-admin/blob/49b94f66da0c6be60a864186392f8fca046a4c9b/docs/release.md#L30-L50)把通知服务和 API 放在同一作业。没有单独的通知任务时，按 Deployment 名核对各自的滚动完成记录。[共同作业示例](https://github.com/world-sim-dev/athena-admin/actions/runs/50292444227/job/155132956598)可以分辨两者结束时间。

一轮失败也可能已经改变部分服务。[历史发布](https://github.com/world-sim-dev/athena-admin/actions/runs/48006368900)里，预处理失败，API 作业跳过，[外部 API](https://github.com/world-sim-dev/athena-admin/actions/runs/48006368900/job/147285939485)和[后处理](https://github.com/world-sim-dev/athena-admin/actions/runs/48006368900/job/147286695118)各有滚动完成记录。用整轮成功筛选历史会漏掉它们。先按标签识别环境和所选组件，再查每次尝试的实际作业、每个目标的完成时间及镜像。触发提交、运行镜像、当前流量分开记录，确认服务状态前停用旧依据。

同样检查复用作业的条件和环境声明。例如[看板的 global 作业](https://github.com/world-sim-dev/vidmuse-data-dashboard/blob/9cbb2a3f369dfd2e10a0290d9a4df22e4ef06e59/.github/workflows/vidmuse-data-dashboard-release.yml#L113-L118)声明了 dev，单凭名称无法确定生产区域。

## 2026-12-24 上海手选部署的两个版本发生分叉时，怎样找到漏掉的迁移

**问题**　审查人员需要回答从旧镜像切到新镜像后，哪些配置、表和业务行为可能变化。GitHub 比较页按共同祖先计算的提交差异会混入旧镜像已具备的变更，也可能省略旧端独有的文件。返回文件数恰好为 300 时，应先标记范围未确认。

**复现依据**　从 VidMuse Zeus 的[前一次上海部署](https://github.com/world-sim-dev/vidmuse-zeus/actions/runs/50064503948)和[本次上海部署](https://github.com/world-sim-dev/vidmuse-zeus/actions/runs/50969010675)取得实际镜像标签，核对标签对应的两端 Git 提交，标签和镜像构建来源仍需分别留证。[比较页](https://github.com/world-sim-dev/vidmuse-zeus/compare/4c9a4774a23c9b351fdadfcc97ffa2bc7b08356b...ef2cb7083f8404848b13a058086e723a771fb8b3)对应的接口返回 300 条。把新旧文件名都计入，仍缺少两端直接比较得到的 77 条路径，包含[新增的 19 份迁移](https://github.com/world-sim-dev/vidmuse-zeus/tree/ef2cb7083f8404848b13a058086e723a771fb8b3/modules/domain/src/main/resources/db/migration)。[上海部署脚本](https://github.com/world-sim-dev/vidmuse-zeus/blob/ef2cb7083f8404848b13a058086e723a771fb8b3/deployment/scripts/zeus_shanghai.py#L197-L224)沿用现有配置，数据库变更需要另外查执行记录。

**操作方法**

1. 分开留存触发工作流的提交和实际被部署的镜像标签与摘要。按镜像构建来源比较应用，用执行时的工作流提交比较发布脚本和地区模板。旧部署的两种提交可能不同。
2. 读取前后两个提交各自的根目录树，确认返回完整，若截断就分目录读取。按完整路径比对对象编号、类型和文件模式。移动文件在此规则下算一删一增。先保留全量清单，再标注所属服务和未确定范围。
3. 分清生产迁移、独立回补、说明样例和测试结构。按地区从数据库受管记录核版本与执行结果，另核生效配置。参考 Admin 的[邮件回复表](https://github.com/world-sim-dev/vidmuse-admin/blob/76c667f142d447a7381cfbb38f6d042723048ef3/apps/admin/script/migrations/2026_12_14_feedback_email_reply.sql)与[上海账号池迁移](https://github.com/world-sim-dev/vidmuse-admin/blob/76c667f142d447a7381cfbb38f6d042723048ef3/deployment/scripts/vidmuse_cn_prod.py#L55-L131)，两者各自需要对应的执行证据。

## 2026-12-24 区分使用生产环境的作业、版本更新和实例生效

**为什么**　同一个 GitHub 环境可以用于发版、核查和诊断。监控服务的[生产指标查询](https://github.com/world-sim-dev/vidmuse-monitoring-mcp/actions/runs/49232521892/job/151459565779)失败和[故障诊断](https://github.com/world-sim-dev/vidmuse-monitoring-mcp/actions/runs/45971204357/job/140411809498)成功都能进入环境记录。把它们计入版本历史会选错比较基线。

**核对方式**

1. 先核工作流路径、作业步骤和目标，再找真实更新的版本与终态。区分触发提交、交付物和正在运行的实例。分发型 CLI 可从[构建](https://github.com/world-sim-dev/vidmuse-services/actions/runs/48784583512/job/149982268031)追到[分发作业](https://github.com/world-sim-dev/vidmuse-services/actions/runs/49761398048/job/153296944920)，用户安装情况仍需终端回执。
2. 动态沙箱按池和活跃实例核对。[第 131 次](https://github.com/world-sim-dev/aion/actions/runs/49758540470/job/153287374687)和[第 134 次](https://github.com/world-sim-dev/aion/actions/runs/50759248027/job/156634252077)均选择生产目标，在读取集群 API 时超时。未取得更新回执时，保留失败记录和未知现态，不将计划镜像标成已生效。
3. 按[沙箱发布定义](https://github.com/world-sim-dev/aion/blob/8228171ffd9646be386f435c7bf0791f69e04a75/.github/workflows/runner-sandbox-deploy.yml#L93-L167)核对期望代次、已观察代次和目标副本总数、更新数、可用数。另查在途会话中的 Runner 和伴生容器是否配对。空池、失败作业和构建成功各自只说明一个环节。

## 2026-12-24 汇总失败仍需要读取当次产物

**原因**　[夜间构建 #19](https://github.com/world-sim-dev/athena/actions/runs/51414342830/attempts/2) 的汇总作业只有四个目标全部成功才替换共用版本，缺项时也会写日期文件并上传清单，再返回失败。只看退出码会遗漏已保存的材料，只看附件存在又会误以为构建齐全。

**核对方法**　固定运行和尝试号，按这次的[工作流定义](https://github.com/world-sim-dev/athena/blob/7d268641df7ea2df0fc1bb9f357f5a537714701f/.github/workflows/nightly_image.yml#L171-L223)确定预期目标。下载并核对附件摘要、来源提交和生成时刻，再逐行核对作业结果、标签与摘要。#19 的[第二次清单](https://github.com/world-sim-dev/athena/actions/runs/51414342830/artifacts/17697686928)有四行，只有两行有摘要。它适合定位缺项，不能充当四项齐全的交付。历史运行按各自版本的定义判断，不能套用后来增加的硬件要求。

## 2026-12-24 同一个工作负载的两个容器怎样取前态

VidMuse 数据看板可以单独更新主应用或网关。用上一次流水线的提交给两个组件做比较，会漏掉网关改动，也可能把应用已带过的数据库脚本算成网关本次要执行的迁移。

1. 从[发布计划](https://github.com/world-sim-dev/vidmuse-data-dashboard/blob/9cbb2a3f369dfd2e10a0290d9a4df22e4ef06e59/scripts/release_plan.py)核对地区、工作负载和组件。工作流名称里的 Dev 无法区分同一轮中的不同目标。
2. 对照[两组件更新](https://github.com/world-sim-dev/vidmuse-data-dashboard/actions/runs/51316099162/job/158532116438)、[单组件更新](https://github.com/world-sim-dev/vidmuse-data-dashboard/actions/runs/51318544109/job/158539667905)和[再次同时更新](https://github.com/world-sim-dev/vidmuse-data-dashboard/actions/runs/51329276856/job/158576519570)。按[发布脚本](https://github.com/world-sim-dev/vidmuse-data-dashboard/blob/9cbb2a3f369dfd2e10a0290d9a4df22e4ef06e59/scripts/release_deploy.py)核实选中组件和最后回读的镜像映射。未更新的容器沿用自己的版本。只有计划判断的成功运行不参与前后对比。
3. 每个组件分别比较前后标签对应的文件树。按[构建定义](https://github.com/world-sim-dev/vidmuse-data-dashboard/blob/9cbb2a3f369dfd2e10a0290d9a4df22e4ef06e59/.github/workflows/vidmuse-data-dashboard-build.yml)划分构建目录，并单列共享配置和数据库脚本。历史部署回执无法代替当前实例的运行镜像摘要或迁移执行记录。

## 2026-12-24 如何记录部署后核验失败与预热池升级

只查成功运行会漏掉已经应用的版本。反过来，成功改了调度配置也无法证明所有实例已切换。

- 监控服务要先核对输入版本，再按步骤记录结果。[有回退的作业](https://github.com/world-sim-dev/vidmuse-monitoring-mcp/actions/runs/45959526795/job/140373775345)和[最终就绪检查失败的作业](https://github.com/world-sim-dev/vidmuse-monitoring-mcp/actions/runs/45961775972/job/140381035777)都完成过部署。逐项核清回退的对象和实际执行状态，另看当前副本，不能用整轮失败推断旧版本仍在服。
- [Runner 发布](https://github.com/world-sim-dev/aion/actions/runs/38724944119/job/116388359318)会修改 Manager 的版本配置，等待其滚动完成。核对新任务的实际镜像和开始时间，保留既有任务的独立归属。
- [Sidecar 的预热池升级](https://github.com/world-sim-dev/aion/blob/b7a383e842ccc708c89497b474ddf6862e3d941a/.github/workflows/sidecar-sandbox-deploy.yml)只等待目标代次和可用数。正在使用的沙箱要按会话单独核对。比较源码时先看[镜像构建范围](https://github.com/world-sim-dev/aion/blob/b7a383e842ccc708c89497b474ddf6862e3d941a/.github/workflows/runtime-sidecar-build.yml)，标签不同可以对应同一份源文件，仍要单独核实镜像摘要。

## 2026-12-24 同仓多服务要先找实际发布目标，再核镜像

Athena 的 [发布说明](https://github.com/world-sim-dev/athena-admin/blob/a6c46d145688c63f3902f6613569505c0f028b17/docs/release.md#L30-L60) 和 [灰度说明](https://github.com/world-sim-dev/athena-admin/blob/a6c46d145688c63f3902f6613569505c0f028b17/docs/canary-rollout.md#L10-L28) 说明了为什么只查双区或只查发布工作流会漏掉服务。生产命名空间在上海，外部 API 使用独立镜像，另四个组件可能共用同一镜像，升级时机仍可不同。不能把未核的地区统一列成待补的第二套实例，也不能以标签中的 canary 推断承接的流量。

1. 先以实际发布清单确定每个服务的集群、命名空间、工作负载和容器，再按 Deployment → ReplicaSet → Pod 的两级属主 UID 归属。将已标删除的实例单列，核对就绪数和每个活动容器的 imageID，留采样时刻。
2. 以运行摘要查回每个组件对应的构建推送记录。参考 [独立镜像构建](https://github.com/world-sim-dev/athena-admin/actions/runs/48006368900/job/147286000328) 和 [共用镜像构建](https://github.com/world-sim-dev/athena-admin/actions/runs/51333588550/job/158586745782)。前者整轮失败仍有成功步骤，后者仅构建。两者都须另查实际部署与流量。
3. 上线前按各自当前在服版本对候选做差异。事后追溯只能将保留的前一不同镜像视为历史线索，不能按同仓最近一次构建给所有组件设同一个基线。

## 2026-12-24 按交付对象选择运行或构建依据

Leslie 确认模型开放平台的 Athena 推理镜像按构建验收。把所有条目都当作双区常驻服务，会在单区服务、站点和硬件制品上产生虚假的待部署项。按实际交付单元维护目标。

- [Zeus Admin 的固定生产目标](https://github.com/world-sim-dev/zeus-admin/blob/acfa03f131c0be7e8212ea7917a5251691ee8d66/deployment/scripts/targets.py#L16-L25) 指向上海统一部署。区分后台管理的业务区域与后台应用自身的部署区域。
- [官网和控制台](https://github.com/world-sim-dev/sandai-website/blob/caefe0ec10fbd51901b2d33ac0202421e6e1638c/docs/deployment-and-configuration.md#L34-L37) 分别有国内、国际两个入口。按[仓库冒烟检查](https://github.com/world-sim-dev/sandai-website/blob/caefe0ec10fbd51901b2d33ac0202421e6e1638c/scripts/deploy/smoke.mjs) 读取各站的公开版本号并对照该区域产物。同一提交可以有不同编号，触发工作流的提交也可能不同于实发版本。
- [Athena 按硬件汇总镜像](https://github.com/world-sim-dev/athena/blob/7d268641df7ea2df0fc1bb9f357f5a537714701f/.github/workflows/nightly_image.yml#L171-L223)。CUDA、S5000、HCU、MetaX 逐个核对本次尝试和清单摘要。失败或跳过要保留原成功制品，运行池使用情况另列。
- 飞书项目复合字段要等待详情加载完成，再按工作项编号、字段键和行值核对。页面初始空态不能确定原始行数。固定提交和跟踪分支语义不同，绑定方式需要明确。

## 2026-12-24 相邻修订的镜像标签相同时，怎样确认上一次代码变化

工作负载的修订号会随 Pod 模板变化。同一标签可以出现在相邻修订里，配置变化、重启和代码变化要分开记录。把更早的提交直接填作上一版，会把旧改动算到本次。

1. 按服务、地区、工作负载和容器保留紧邻的两次修订。先核镜像引用、运行摘要、模板差异和挂载配置。只有标签相同时，记录“同标签，制品及配置待核”。不要据此判断代码已变或配置没变。
2. 需要追溯上一笔代码变化时，另列最近一次能定位到不同提交的区间，标明实际修订号和依据。可对照[音乐分析的历史差异](https://github.com/world-sim-dev/music_analyzer/compare/dc113df28608aab9bb0ca14cd6cff4b1409ceba9...efbab8374ccc219ff8ea4dbfd965bc57f04f17c3)。上线前仍用同区在服版本与本次候选比较。
3. 多服务仓先清点全仓变化，再列本服务目录、共享依赖和发布配置。对照[用户事件中心的差异](https://github.com/world-sim-dev/vidmuse-services/compare/7b34625b3f0e7b9c0d7cf340c5d25165f4d2cf7b...1b86e2e71657281da83fd3c7bd89e3e681e8822b)，迁移脚本要逐项核实目标库的应用记录、既有数据兼容性和回退条件。实例就绪无法说明脚本已执行。

## 2026-12-24 站点与移动客户端从公开渠道核对版本

- 帮助中心的部署记录可能写着 staging，同时指向官网正式帮助页。先从[官网](https://vidmuse.ai/)的 FAQ 找到[帮助中心](https://vidmuse.ai/docs)，再用同一目标地址筛选[前次](https://api.github.com/repos/world-sim-dev/vidmuse-help-center/deployments/7709321213/statuses)和[本次](https://api.github.com/repos/world-sim-dev/vidmuse-help-center/deployments/8719489552/statuses)成功回执。对照[两次提交](https://github.com/world-sim-dev/vidmuse-help-center/compare/a9bfe7f7249306cb1e41c285b56922c6979088a1...8ac5798f1851dcdbbaf793f72a9cdc59f18eecee)，找出旧页没有的内容，再到[对应公开页面](https://vidmuse.ai/docs/credits/credits-consumption-failures)核对。按页面和语言记录抽样范围，完整站点版本仍要发布编号支持。
- 移动端从[产品下载入口](https://github.com/world-sim-dev/vidmuse.ai/blob/9454adf0553af3969bcd48fed252afad73122bd0/apps/vidmuse/src/component/MusiAppDownload/MusiAppDownloadBanner.tsx)找商店编号。用[美国区 App Store](https://apps.apple.com/us/app/musi-by-vidmuse/id6836218388)的历史和[同区查询](https://itunes.apple.com/lookup?id=6836218388&country=us)对照版本、应用标识和发行方。仓库配置可提前变更，内测和正式包可共用标识，须按[构建与分发说明](https://github.com/world-sim-dev/vidmuse.ai/blob/9454adf0553af3969bcd48fed252afad73122bd0/apps/musi-mobile/README.md)另核归档、构建号和实际后端。单一区域查询无结果时，保留该次结果，不外推其他地区。
- 同仓组件只覆盖开发环境时，查[工作流的触发分支和目标](https://github.com/world-sim-dev/vidmuse.ai/blob/9454adf0553af3969bcd48fed252afad73122bd0/.github/workflows/ui-docs-dev.yml)，再核该组件是否有正式交付要求。主站的发布不能证明同仓文档也已上线。

## 2026-12-24 · 上海发票的同镜像切配置与滚动日期

**不要把同镜像的运行事件折叠掉。** 2026-12-24 上海发票流程的 [换版本](https://github.com/world-sim-dev/vidmuse-zeus/actions/runs/51535973586/job/159273230341)、[启用供应商](https://github.com/world-sim-dev/vidmuse-zeus/actions/runs/51536660713/job/159275470065) 和 [读取状态](https://github.com/world-sim-dev/vidmuse-zeus/actions/runs/51536930749/job/159277024890) 使用相同的最终应用摘要。按[执行脚本](https://github.com/world-sim-dev/vidmuse-zeus/blob/42ae44fe04d8cf046975693f01556b873eba5025/deployment/scripts/invoice_flight.py#L155-L224)区分操作，再看同一发布目标的镜像、配置修订、服务端点和功能开关。前两次应分别列检查项，第三次只补证。工作流提交用于定位执行逻辑。应用差异应取前后实际镜像对应的提交。参考 [Blog 变更](https://github.com/world-sim-dev/vidmuse-blog/actions/runs/51532387230/job/159262422557) 时，文章标题、正文标题和页内锚点分别与对应字段比较，不能用旧手工报告覆盖新文章。

**按发布渠道选择比较起点。** [CLI 公开下载](https://github.com/SandAI-org/vidmuse-skills/releases)和 [prod 分发](https://github.com/world-sim-dev/vidmuse-services/actions/workflows/cli-deploy.yml)是两条记录。先查真正生成版本的作业，跳过只验存储的作业。读取公开版本的两个小型元数据文件，将清单与对应附件的发布摘要逐项比对，单独说明是否实际安装。开发环境也可能手动选源，例如 [UI 文档 #9](https://github.com/world-sim-dev/vidmuse.ai/blob/2621d717cea016b61af41e8714b5fb782bea43af/.github/workflows/ui-docs-dev.yml#L27-L36)使用另一个提交。分叉比较达到 300 个文件时，直接比较实际双端的完整目标目录，明确未涉及的依赖范围。

**如何辨别测试失败与上线结果。** 同一工作流可能同时服务开发与生产。按实际作业和部署回执筛出同目标的连续两次生产版本，另核在服摘要。测试失败单独归因。例如 [审计页用例](https://github.com/world-sim-dev/zeus-admin/blob/ec6a8899dd031d1cfc543edb7d8dbab5d45ec54f/frontend/e2e/audit.spec.ts#L3-L8)固定了起始日期，而[产品边界](https://github.com/world-sim-dev/zeus-admin/blob/ec6a8899dd031d1cfc543edb7d8dbab5d45ec54f/frontend/src/shared/time/query-dates.ts#L3-L27)按上海日历滚动三个月。先核对时区与运行日，再检查页面是否发出了查询请求。隔离测试可固定时钟并保留越界用例，避免把过期数据误报成生产故障。

## 2026-12-24 · 应用目录的源码修订与上架是两项核对

**同一个提交可以先预演再发布。** [应用目录发布工作流](https://github.com/world-sim-dev/Vidmuse-App/blob/68c577bd67b01c25fd554c7733f97c6da96194d7/.github/workflows/sync-apps-dev.yml#L82-L90)含正式确认条件。历史手选输入空缺时，单凭作业成功无法证明该应用已经更新。正式发布也可包含修订未变的条目。

**逐项核对。** 在应用管理的线上展示页按生产环境、应用编号查看[部署状态](https://github.com/world-sim-dev/vidmuse-admin/blob/f694638d387cc84a395a08481077d749e2ce9b70/playground/src/pages/appDeploymentPresentation.ts#L41-L58)与变更记录，区分预演、成功和当前修订偏离。比较前后两次正式记录关联的源码树，按[实际打包范围](https://github.com/world-sim-dev/Vidmuse-App/blob/68c577bd67b01c25fd554c7733f97c6da96194d7/standards/vidmuse-app-creator/scripts/app_source.py#L2703-L2735)和[内容指纹](https://github.com/world-sim-dev/Vidmuse-App/blob/68c577bd67b01c25fd554c7733f97c6da96194d7/standards/vidmuse-app-creator/scripts/app_source.py#L2614-L2621)排除开发材料，保留一个未变化的对照。后台修订编号与包内容摘要用途不同。最后核对[独立的展示编排](https://github.com/world-sim-dev/Vidmuse-App/blob/46d365d9c899a20be8168e329ce012d46ea84181/README.md#L42-L46)与公开入口，分开记录已发布、已上架和面向用户可用。

## 2026-12-24 · 镜像标签已成功，构建为何仍失败

**原因**　排查构建失败时，分开看业务镜像和缓存的推送结果。[新加坡 V5 首次私网构建](https://github.com/world-sim-dev/sisyphus/actions/runs/51565357365/job/159370511964)已把控制面镜像写到本轮唯一标签。随后构建器导出共享缓存，仓库拒绝覆盖已有的 `buildcache`。作业此时失败，后续启动检查和部署均未运行。对照[原发布入口的推送失败](https://github.com/world-sim-dev/sisyphus/actions/runs/51559529425)，后者在发布业务镜像时已返回 `insufficient_scope`，故障阶段不同。

**处理**　先按作业步骤定位最后一个成功的目标、镜像摘要及失败标签。[本次修复](https://github.com/world-sim-dev/sisyphus/pull/201)在两次 `acr-build-push` 调用上设置 `cache-enabled: 'false'`，保留唯一版本标签和仓库的不可覆盖策略。镜像可用性看后续按摘要启动的结果，是否上线看正式部署、数据库升级及服务回执。

## 2026-12-24 · 生产任务创建成功，解除暂停却被拒绝

**原因**　[新加坡发布任务](https://github.com/world-sim-dev/sisyphus/actions/runs/51568928885/job/159383837701)读到五个服务正常，在只读预检阶段提示 `job execution policy`。集群审计按该任务名查到创建 201、修改 403。控制台的任务参数与请求相符，任务暂停且没有启动容器。原因是原控制器在修改失败后重读状态，拿仍然暂停的任务去校验已启动状态，掩盖了首次修改被拒绝的事实。

**处理**　先用运行号和尝试号定位唯一任务，分开记录创建、修改和实际启动。不要从控制器最后的错误猜哪个字段漂移。沿用[原发布入口](https://github.com/world-sim-dev/sisyphus/blob/155a624abc088569b9a8ae6d74bd651f00dab635/scripts/release/deploy.sh#L623-L656)允许的任务创建能力。[修订后的流程](https://github.com/world-sim-dev/sisyphus/pull/202)在停写前预演部署和任务，排空后创建一次。创建响应丢失时，只按原任务名查询并核对模板与 UID。明确拒绝且确认任务不存在时，才恢复原程序。未知结果禁止重复提交迁移。

## 2026-12-24 · 上海服务只有镜像摘要，采集时不能反推提交标签

**为什么同一采集器在不同地区表现不同。** [VidMuse Zeus 上海发布](https://github.com/world-sim-dev/vidmuse-zeus/blob/42ae44fe04d8cf046975693f01556b873eba5025/deployment/scripts/zeus_shanghai.py#L175-L182)和 [VidMuse Admin 上海发布](https://github.com/world-sim-dev/vidmuse-admin/blob/76c667f142d447a7381cfbb38f6d042723048ef3/deployment/scripts/vidmuse_cn_prod.py#L37-L51)把 Deployment 镜像写为 `仓库@sha256:摘要`。[开放平台 Zeus](https://github.com/world-sim-dev/zeus/blob/ea7f6d75a1c2f6494a7175a8ed0965ecd875570c/deployment/magi/deploy.py#L948-L962)在摘要前同时带有 40 位提交标签。[V5 首发版的采集器](https://github.com/world-sim-dev/sisyphus/blob/e41c2d7054bedc804cf2ed6517fba602e07f2056/backend/internal/integrations/versionprobe/projection.go#L181-L196)要求标签与摘要同时存在。直接用前两种服务的原始声明做核对会被拒收。推断来自这几份代码，不能据此声称现场已经采集过。

**如何核对。** 逐服务、逐环境核对部署脚本与主容器声明，逐副本核对运行时镜像仓和完整摘要。只带摘要的目标按自己的格式登记，不用工作流触发提交补标签。滚动时存在两种格式或多个摘要则保留缺口。修改目标指纹时同步更新路由和[生效授权清单](https://github.com/world-sim-dev/sisyphus/blob/e41c2d7054bedc804cf2ed6517fba602e07f2056/backend/internal/workflows/versioncollector/worker/projection_routes.go)，避免旧指纹使其他服务也停止追加。

**风险评估还缺什么。** [受控采集](https://github.com/world-sim-dev/sisyphus/blob/e41c2d7054bedc804cf2ed6517fba602e07f2056/backend/internal/workflows/versioncollector/worker/projection_capture.go#L146-L162)只记录运行摘要。[上线单基线](https://github.com/world-sim-dev/sisyphus/blob/e41c2d7054bedc804cf2ed6517fba602e07f2056/backend/internal/modules/deliveries/review_baseline.go#L36-L57)还要求同一授权下的新鲜、单版本[完整观测](https://github.com/world-sim-dev/sisyphus/blob/e41c2d7054bedc804cf2ed6517fba602e07f2056/backend/internal/modules/deliveries/version.go#L157-L187)。构建来源、部署尝试和实际流量都要独立取得。所有副本就绪只能说明运行状态，不能直接填写流量占比或宣布生产验收通过。

## 2026-12-24 · 同一目标版本，两区上线差异为什么不一样

**Why**　同一个部署工作流可以跳过某个地区，也可能在工作流之外切换镜像。模型开放平台的[上海历史部署](https://github.com/world-sim-dev/zeus/actions/runs/51250800456/job/158309571387)与后续[上海维护预检](https://github.com/world-sim-dev/zeus/actions/runs/51577766539/job/159412084750)显示的版本不同。若直接拿历史成功作业作前态，就会把上海已包含的发票和内容审核改动再算一次。两地最后的镜像相同，也不能合用一份测试范围。

**How to apply**　按服务分别读[美西部署](https://github.com/world-sim-dev/zeus/actions/runs/51579663089/job/159418413992)及[上海部署](https://github.com/world-sim-dev/zeus/actions/runs/51581987206/job/159426208277)对应的更新前镜像。要求同次多轮预检的目标和前态一致，按实际更新镜像与全部就绪副本复核终点。与上次历史结果不符时单列中间变更，保留缺失的部署来源。[预检脚本](https://github.com/world-sim-dev/zeus/blob/ff7d815fe061fa6b1daca95caee79b5a920d1ea6/deployment/magi/deploy.py#L803-L818)只能比较同区配置资源的版本号，无法说明具体哪个键发生变化。

大改动同时查配置键时，先看[读取上限和仓库复核](https://github.com/world-sim-dev/sisyphus/blob/e41c2d7054bedc804cf2ed6517fba602e07f2056/backend/internal/integrations/github/release_delta.go#L44-L100)。路径清单与正文的读取成本不同。每个改动文件可能需读取新旧两个正文，耗尽次数会让最后一次仓库核对失败。应预留身份复核请求，在证据不足时标出缺口，禁止把空键名列表当成无变更。两区对照、测试建议和隔离回放见 Orca 任务 118 的 e3861。

## 2026-12-24 · 服务目录、环境入口与测试范围分开登记

**Why**　能列出服务，并不保证 GitHub Actions 的审查能关联该服务。环境只有通用地址时，[服务关联查询](https://github.com/world-sim-dev/sisyphus/blob/e41c2d7054bedc804cf2ed6517fba602e07f2056/backend/internal/modules/businessline/action_target.go#L23-L36)找不到服务键专属的地址。版本采集另有[按目标登记的地区](https://github.com/world-sim-dev/sisyphus/blob/e41c2d7054bedc804cf2ed6517fba602e07f2056/backend/internal/modules/deliveries/projection_pin.go#L78-L95)。把采集地区直接抄到环境查询条件中，可能导致正确的仓库和目标也无法匹配。

**How to apply**　接入每个项目时，分别核对环境键、环境原地区键、实际发布地区、工作流部署名和场景使用的服务地址。以开放平台为例，先读[业务入口声明](https://github.com/world-sim-dev/zeus/blob/ff7d815fe061fa6b1daca95caee79b5a920d1ea6/deployment/magi/README.md#L205-L215)，按地区与[测试仓环境表](https://github.com/world-sim-dev/sandai_test/blob/8298b36c43aaa6456ef10c3a7f64d79460bd9837/model_open_platform/README.md#L12-L18)对照。无 HTTP 入口的独立调度服务按版本跟踪，不能借同镜像服务的地址凑齐登记。用例推荐应读取指定扫描修订的[当前节点](https://github.com/world-sim-dev/sandai_test/blob/8298b36c43aaa6456ef10c3a7f64d79460bd9837/model_open_platform/plans.json)，结合[实际断言](https://github.com/world-sim-dev/sandai_test/blob/8298b36c43aaa6456ef10c3a7f64d79460bd9837/model_open_platform/tests/cases.json)核对。能读取已有任务只证明查询链路，无法替代输入校验、并发排队和生成结果验收。

## 2026-12-24 · 同一镜像重启时如何定位配置变化

**Why**　[美西维护 #78](https://github.com/world-sim-dev/zeus/actions/runs/51581016400/job/159422928593) 和[上海维护 #79](https://github.com/world-sim-dev/zeus/actions/runs/51583201947/job/159430246477) 的镜像与各自最近部署相同，预检中却各有一个配置资源版本发生变化。[手选部署审查](https://github.com/world-sim-dev/sisyphus/blob/e41c2d7054bedc804cf2ed6517fba602e07f2056/backend/internal/integrations/github/dispatch_receipt.go#L53-L78)要求源码和摘要都更新。同版重启仅看代码差异会漏掉这条配置线索。

**How to apply**　按地区、服务和资源标识配对[美西发布](https://github.com/world-sim-dev/zeus/actions/runs/51579663089/job/159418413992)或[上海发布](https://github.com/world-sim-dev/zeus/actions/runs/51581987206/job/159426208277)与维护预检。比对 configVersions 时只判断同一资源的版本是否相同，分别记录新增、移除、变化和缺证。资源的元数据变化也能更新版本。保留代码发布基线，另核配置变更记录、允许展示的键名、加载时间及业务读回。不要归档配置值或密钥。

## 2026-12-24 · 如何估算一次上线评估的读取成本

**Why**　[Sisyphus 的单次比较限制](https://github.com/world-sim-dev/sisyphus/blob/8385b9c79540ecbd04442e94e871b0f73df23dce/backend/internal/integrations/github/release_delta.go#L44-L86)、[正文可读条件](https://github.com/world-sim-dev/sisyphus/blob/8385b9c79540ecbd04442e94e871b0f73df23dce/backend/internal/integrations/github/release_compare.go#L75-L105)和 [GitHub 安装的共享额度](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api)分开约束。调大请求次数也不能解决超时或超大文件。不要把本地回放的模拟请求数算进生产账单。

**How to apply**　用[美西发布的两端版本](https://github.com/world-sim-dev/zeus/compare/ea7f6d75a1c2f6494a7175a8ed0965ecd875570c...ff7d815fe061fa6b1daca95caee79b5a920d1ea6)复算时，先计入首尾身份、提交区间、关联 PR 和两棵文件树，再对批准范围内的每条路径按旧、新两端分别判断是否读取。新增和删除各只有一端。最后另计候选校验与作业读取，按同一安装合并，记录实际请求数、耗时和缺项。缺少访问额度时，先保留经核实的范围和迁移线索，不能把未扫描的配置键记成零变更。

**另一个容易算错的起点**　[VidMuse 上海 Admin 前次部署](https://github.com/world-sim-dev/vidmuse-admin/actions/runs/47980250018/job/147187548310)和[后续部署](https://github.com/world-sim-dev/vidmuse-admin/actions/runs/50970263732/job/157353679098)均需核对实际镜像标签与摘要。引用工作流的触发提交会改变比较路径与成本。主机名可从[当版管理端运行环境](https://github.com/world-sim-dev/vidmuse-admin/blob/76c667f142d447a7381cfbb38f6d042723048ef3/playground/src/utils/runtimeEnv.ts#L27-L30)取得候选，再依据实际转发和服务归属确认。

## 2026-12-24 · 如何把站点公开编号对应到源码

**Why**　[国际控制台一次手选部署](https://github.com/world-sim-dev/sandai-website/actions/runs/51588146579)的运行标题、工作流脚本提交和发布清单中的应用修订指向三个不同编号。只比对工作流的 head_sha 会把未发布的改动算入验收范围。发布清单的 releaseId 和站点返回的 releaseId 虽同名，取值规则也不同。

**How to apply**　先锚定同一次运行和尝试的[来源校验](https://github.com/world-sim-dev/sandai-website/actions/runs/51588146579/job/159446576566)、[部署](https://github.com/world-sim-dev/sandai-website/actions/runs/51588146579/job/159447985591)与[冒烟](https://github.com/world-sim-dev/sandai-website/actions/runs/51588146579/job/159448456901)，核对官方清单包的文件大小和摘要。按当版[构建入口](https://github.com/world-sim-dev/sandai-website/blob/8c3e1eb7c222a823aaca7d09cfffa10a88ca4db4/scripts/build.mjs#L103-L114)和[公开标记生成规则](https://github.com/world-sim-dev/sandai-website/blob/8c3e1eb7c222a823aaca7d09cfffa10a88ca4db4/scripts/deploy/release-identity.mjs#L25-L39)以产品、地区、环境、源码修订、构建版本重算，匹配同一站点的公开值。用清单的 revision 做版本比较，按此次读取时间标记观察结果。

## 2026-12-25 · 复用已构建镜像时，如何核对运行身份

**Why**　[新加坡首轮发布](https://github.com/world-sim-dev/sisyphus/actions/runs/51627178989)生成了两份镜像，随后因本机镜像标识核对失败而停止，集群更新未执行。OCI 索引、指定平台的镜像清单和配置对象分别有自己的摘要。仅拿引擎返回的 ID 与配置摘要做字符串比较，无法覆盖引擎按平台清单标识镜像的情况。首轮日志没有记录实际 ID，不能据此判定那一次具体返回了哪一种。

**How**　从构建回执固定镜像摘要，核对授权的应用提交和镜像清单。按平台选出唯一清单，取得该清单指向的配置摘要。导入后只接受与这份清单或其配置匹配的 ID，再按同一 ID 读回原始配置字节并复算摘要。用校验过的 ID 启动检查，遇到未知标识即停止。实现和边界见[本版修正](https://github.com/world-sim-dev/sisyphus/pull/206)和[复用原镜像的发布记录](https://github.com/world-sim-dev/sisyphus/actions/runs/51634500521)。

应用发布后按服务核对期望副本、更新与就绪数、主容器及启动检查容器的版本，再从实际入口核对静态资源与登录后的业务数据。功能用例可抽取一个引用跨页用例的场景，将接口返回的引用和页面可见项逐个对照。另查各项目的来源与采集开关，单独记录业务接入状态。发布应用不会自动配好飞书身份或接通版本采集。

## 2026-12-25 · 从监控核实服务版本时怎样保留采样时间

**Why**　控制台的瞬时查询会显示求值时间。它可能跟随打开页面的时间，也可能让多个采集点显示为一个时刻。仅凭这个时间无法判断副本数据是否更新过。多个服务还可能共享同一镜像摘要，按摘要汇总会把调度服务也算进 API。

**How**　从[云监控的 Prometheus 实例列表](https://cmsnext.console.aliyun.com/)按集群 ID 和实际地区选择数据源。注意上级工作区地区与实例服务地区可能不同。已接入的 [Grafana](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/openapi-stages-v2-draft) 也要核对数据源与业务集群的对应关系。只对授权的命名空间与工作负载查[十种指标](https://github.com/world-sim-dev/sisyphus/blob/bb20ba5d997c296498075691902ee01495c75e09/docs/architecture/version-collector.md#L135-L153)。用瞬时查询读取原始区间向量，逐序列保留原始点的时间和数值。不要拿图表的步长、插值、刷新时间或取数时间替代采样时间。

按 Deployment、ReplicaSet 控制器名、Pod 名和 UID 以及指定容器关联。使用同一批数据中的所有副本，保留未就绪状态。按服务和环境独立调用 [VerifyProjection](https://github.com/world-sim-dev/sisyphus/blob/bb20ba5d997c296498075691902ee01495c75e09/backend/internal/integrations/versionprobe/projection.go#L69-L103)，后一次的最早点要晚于上一次的最晚点。原始区间内两个不同抓取点可以核对采样推进，但只对应一次读取。专用身份的两轮独立读取、版本中心入账、真实流量和业务验收都要另看回执。

## 运行摘要齐全时，为什么上线单仍然没有代码差异

2026-12-25 对照 Sisyphus #204 的[运行采集写入](https://github.com/world-sim-dev/sisyphus/blob/bb20ba5d997c296498075691902ee01495c75e09/backend/internal/workflows/versioncollector/worker/projection_capture.go#L147-L167)、[版本状态](https://github.com/world-sim-dev/sisyphus/blob/bb20ba5d997c296498075691902ee01495c75e09/backend/internal/modules/deliveries/version.go#L157-L185)和[上线单评估](https://github.com/world-sim-dev/sisyphus/blob/bb20ba5d997c296498075691902ee01495c75e09/backend/internal/workflows/review_trigger.go#L192-L214)。监控只写运行摘要，即使镜像带有完整提交也不会据此补写构建、部署作业或流量。自动预审取同目标最新有效观测，只有完整的 observed 才会发起双端比较。副本都就绪仍可能得到 baseline_unknown。独立构建回执存在也要查两种证据是否按相同项目、登记代次、仓库、服务、环境和摘要关联。

遇到此问题先看[登记目录指纹](https://github.com/world-sim-dev/sisyphus/blob/bb20ba5d997c296498075691902ee01495c75e09/backend/internal/modules/deliveries/target_registry.go#L59-L75)，核对环境和仓库的更新时间是否已改变。共享环境的服务地址改动可能使原登记失效。然后分开核对构建关联、运行摘要与采样时间、部署回执和真实流量。需要提前安排测试时，可按唯一对应的同区镜像来源做参考比较，明确缺项。保留正式冻结与放行判断，不把 Ready 数折算成流量比例，不用旧快照填当前基线。

## 2026-12-25 · 同一作业推送多份镜像时怎样找回实际代码

从目标服务在服摘要往回查。先找同地区、同服务的部署记录，再找构建中制品名、标签和完整摘要同时相符的那次成功推送。部署脚本所在提交可能与应用提交不同。上海 [Zeus 部署任务](https://github.com/world-sim-dev/vidmuse-zeus/actions/runs/51535973586/job/159273230341) 的第 429 行可以和[构建任务](https://github.com/world-sim-dev/vidmuse-zeus/actions/runs/51526060309/job/159242742973)第 106、3235 行对照。美西 [OpenAPI 的构建作业](https://github.com/world-sim-dev/zeus/actions/runs/51577756301/job/159411920601)第 847 与 1253 行分别是两份制品，同一提交无法区分。在部署记录里按目标工作负载拆分共用镜像的多个服务。

接入前分别核对入口工作流、被调用的模板和实际作业名。用同次尝试的仓库、检出分支、检出 SHA 及完整标签的推送完成行核对来源，参见[检出校验](https://github.com/world-sim-dev/sisyphus/blob/bb20ba5d997c296498075691902ee01495c75e09/backend/internal/integrations/github/version_checkout.go#L55-L97)。[上海 Admin 的应用构建](https://github.com/world-sim-dev/vidmuse-admin/actions/runs/50964493669/job/157334688546)使用 `admin-build.yml`。即使上述日志都满足，[当时的独立采集器](https://github.com/world-sim-dev/sisyphus/blob/bb20ba5d997c296498075691902ee01495c75e09/backend/internal/workflows/versioncollector/worker/actions.go#L14-L56)也限定 `base-build.yml`，写入端限定[本地隔离环境](https://github.com/world-sim-dev/sisyphus/blob/bb20ba5d997c296498075691902ee01495c75e09/backend/internal/workflows/versioncollector/worker/center.go#L175-L190)。真实接入还要由登记目标绑定的服务身份核实镜像清单并回读入账结果。

## 2026-12-25 · 多容器服务怎样核对纯标签声明

同一服务的容器可能独立发布。上海数据看板的[部署定义](https://github.com/world-sim-dev/vidmuse-data-dashboard/blob/9cbb2a3f369dfd2e10a0290d9a4df22e4ef06e59/deploy/k8s/base/deployment.yml#L27-L79)包含主应用及 Hive 网关。[上海第 838 次作业](https://github.com/world-sim-dev/vidmuse-data-dashboard/actions/runs/51592645034/job/159465449803)第 667 行同时回读两个标签。只取工作流提交会把网关误报成更新。

先按控制器归属找出当前副本，再按容器名配对同一时刻的 `image_spec` 和 `image_id`。逐一比对发布回执，记录两个容器各自的声明、运行摘要与改动范围。旧副本集没有当前 Pod 时不算在服。若声明只有提交标签，运行时单独给出摘要，保留两项原始证据，不能把它们拼成带摘要的部署声明。检查[采集器对镜像声明的要求](https://github.com/world-sim-dev/sisyphus/blob/bb20ba5d997c296498075691902ee01495c75e09/backend/internal/integrations/versionprobe/projection.go#L202-L214)，另核构建产物与摘要的对应关系。

## 2026-12-25 · 镜像摘要开头的 40 位不能充当 Git 提交

旧版服务清单曾把纯摘要声明中的前 40 个十六进制字符当作应用提交，导致同区构建查不到，连带漏掉管理端和后端的接口版本差异。不要使用会截断长十六进制串的宽松匹配。先按镜像引用格式分出仓库、标签和摘要。纯摘要声明的版本标签留空。只有显式标签中的完整提交才是源码线索，镜像摘要须保留算法名和完整值。

按同仓、同一制品的完整推送摘要回查构建。对照美西 VidMuse Zeus [构建第 3751 至 3752 行](https://github.com/world-sim-dev/vidmuse-zeus/actions/runs/50297077643/job/155142426257)和[生产部署第 435、446、449、494 行](https://github.com/world-sim-dev/vidmuse-zeus/actions/runs/50298622958/job/155147152918)，再核工作负载归属与每个副本。对照[管理端传参](https://github.com/world-sim-dev/vidmuse-admin/blob/77e4be4305eef4ab50a52c95501bb965c9149059/apps/admin/service/zeus_service.py#L660-L678)和[发放服务实际计算](https://github.com/world-sim-dev/vidmuse-zeus/blob/96b672e4dc774068c2a56277f41a09024624ca7c/modules/domain/src/main/java/co/sandai/zeus/domain/credit/UserCreditService.java#L1108-L1122)。如果两者支持的字段不同，应在隔离测试中将自选日期与默认期限拉开，核对账本和用户明细。操作回执、界面预览与实际入账要分别取证。

## 2026-12-25 · 运行镜像存在，为什么同名构建却失败

上海 VidFlow 的[构建 #169](https://github.com/world-sim-dev/aion/actions/runs/48523238154/job/149071167147)在打包前停止。[上海部署 #202](https://github.com/world-sim-dev/aion/actions/runs/46026782958/job/140600345144)使用另一个版本。运行副本对应的镜像却能在仓库找到。同名标签可以由别的流程写入。只靠标签、时间或最近一次成功作业，无法确定是谁构建和发布的。

1. 以部署目标和组件定位运行摘要。在[容器镜像服务](https://cr.console.aliyun.com/)按镜像仓库所属地区、命名空间、仓库名和完整标签查版本。仓库所在地与服务部署地区分开记录。
2. 比对版本记录的顶层摘要。若版本含多份清单，另存对应平台的子清单摘要，并标明运行时报告的是哪一层。平台不明时保留缺口。
3. 一并记录标签是否可覆盖、最后更新时间与取证时刻。可覆盖标签仅证明该次查询时的映射。不可变标签也不能单独证明构建来源。另找能将检出提交、推送摘要、目标环境和实际部署连接起来的作业记录，缺少其中一段就只标已查明的部分。

## 2026-12-25 · 同区同名的工作负载如何认领

上海两个集群都有同名的统一后台对象。仅凭地区、命名空间和名称去重，会把一个集群的零副本误判成另一个集群的停服。

- 先从[实际部署作业](https://github.com/world-sim-dev/zeus-admin/actions/runs/51587242033/job/159443709131)确定集群标识。用同一标识选监控实例，再核环境、命名空间、Deployment 和容器。另一个集群存在同名对象时单列，不合并计数。
- 集群滚动中可能出现旧容器仍显示就绪、Pod 已不就绪的情况。按同一抓取时刻和 Pod UID 联查容器镜像、就绪状态与删除时间，再与控制器期望副本、已更新副本和就绪副本核对。保留待删除的观测记录，不将其误报为当前流量版本。

## 2026-12-25 · 夜间构建如何处理重试和停用的硬件

[第 19 次构建的第三次尝试](https://github.com/world-sim-dev/athena/actions/runs/51414342830/attempts/3)补齐了四份有效摘要。[第 20 次](https://github.com/world-sim-dev/athena/actions/runs/51649482415)虽成功，[工作流已停用 HCU](https://github.com/world-sim-dev/athena/blob/f9814d0428f2758a5509895d7aacc4e631c4c03c/.github/workflows/nightly_image.yml#L85-L87)，MUSA 作业仍使用 [S5000 构建文件](https://github.com/world-sim-dev/athena/blob/f9814d0428f2758a5509895d7aacc4e631c4c03c/.github/workflows/nightly_image.yml#L55-L68)。

按运行编号和尝试次数复核作业，校验当次清单包的摘要、提交和各行结果。跳过的型号显示本次未构建，上一份有效摘要留作历史。按硬件验收制品即可，不额外要求业务部署或逐个追踪任务实例。

## 2026-12-25 · 同仓带建表脚本，哪些地区需要拦截

**Why**　首页跨环境导入的[初始化脚本](https://github.com/world-sim-dev/vidmuse-admin/blob/e0613dfbb8f4d0c709f3fb352c7e44b9976485ee/apps/admin/script/migrate_home_import.py#L9-L19)依据表名决定是否创建，未校验已有表的字段和索引。[导入接口](https://github.com/world-sim-dev/vidmuse-admin/blob/e0613dfbb8f4d0c709f3fb352c7e44b9976485ee/apps/admin/service/home_promotion.py#L149-L154)和[后台消费入口](https://github.com/world-sim-dev/vidmuse-admin/blob/e0613dfbb8f4d0c709f3fb352c7e44b9976485ee/apps/admin/service/home_import_worker.py#L130-L146)另外检查站点和环境。把仓库里新增的脚本套到两地，会把未启用功能的地区误判为漏迁移，也可能忽略同名旧表的结构差异。

**How to apply**　先从上线单确定地区和实际候选提交，逐区查最终渲染的启动顺序、站点、环境及目标库。对照[国际站启动配置](https://github.com/world-sim-dev/vidmuse-admin/blob/e0613dfbb8f4d0c709f3fb352c7e44b9976485ee/apps/admin/deploy/base/deployment.yml#L78-L95)与[上海发布脚本](https://github.com/world-sim-dev/vidmuse-admin/blob/e0613dfbb8f4d0c709f3fb352c7e44b9976485ee/deployment/scripts/vidmuse_cn_prod.py#L77-L103)。启用地区查建表顺序、唯一约束、已有表兼容性和多副本恢复。未启用地区查入口不可用、服务拒绝和任务不消费。仅凭代码无法认定站点实际配置。测试范围按在服到拟发布版本的完整差异取并集，同一路径可能既含前序改动，又含本次 PR 的改动。

## 2026-12-25 · GitHub 投递超时怎样判断是否漏收

**Why**　GitHub 投递记录中的失败码可能是等待响应头超时的结果。不能只看数值就认定是应用返回错误。[一次开始前的超时](https://github.com/world-sim-dev/vidmuse-zeus/actions/runs/51282098428)发生在 requested，开始和完成都已入库。[另一次超时](https://github.com/world-sim-dev/vidmuse-zeus/actions/runs/51527968216)发生在 completed，平台只收到开始。两次对版本跟踪的影响不同。

**How to apply**　从[仓库投递记录](https://docs.github.com/en/rest/repos/webhooks#list-deliveries-for-a-repository-webhook)逐页取事件类型、动作、时间、尝试和接收结果。详情路径需要的数字 ID 可能超过 JavaScript 安全整数上限，用可保留完整精度的解析器转换为字符串，避免精度丢失引起 404。只按运行号、尝试号、提交和动作核应入库项，窗口开始之前创建但窗口内完成的运行也要计入。超时先区分是否收到响应头，再查入口时窗与邻近成功请求。入口没有匹配只能定位证据缺口。按[GitHub 失败投递说明](https://docs.github.com/en/webhooks/using-webhooks/handling-failed-webhook-deliveries)，补投需要另行处理。经授权只补缺少的事件，不能拿重跑业务作业代替。

## 2026-12-25 · 为什么就绪数达到期望仍不能更新版本基线

**为什么会误判**　在 [VidMuse Blog 第 446 次发布](https://github.com/world-sim-dev/vidmuse-blog/actions/runs/51724307413)中，12:28:08 的美西样本显示期望 2、就绪 2，实际上有 3 个副本，只有 1 个已更新。旧版仍可能提供服务。另一类误判来自工作流名称。[Dashboard 第 844 次国内作业](https://github.com/world-sim-dev/vidmuse-data-dashboard/actions/runs/51734184823/job/159933965951)与[海外作业](https://github.com/world-sim-dev/vidmuse-data-dashboard/actions/runs/51734184823/job/159933966475)同属名称含 Dev 的工作流，一个落到上海生产集群的看板，另一个落到开发环境。两边都只替换主容器，网关沿用旧版。

**如何核对**　先用作业回执核实项目、服务、地区、环境、工作负载及容器，再按同一采样时刻核对非零的期望、实际、就绪和已更新副本数。滚动期间保留上个稳定基线。对固定工作负载的每个业务容器分别取运行摘要，要求所有活跃副本一致，间隔复采，再关联对应构建。短标签、工作流分支或健康状态单独出现时均不足以决定代码范围。参考 Orca 任务 118 的美西回放与连续部署核对。

## 2026-12-25 · 如何拆开上线单预审和生产放行

**为什么要拆开**　运行摘要与同一登记目标的构建相符时，可以用提交差异选择测试范围。即使路径全部找齐，配置或迁移依然可能只有文件线索。比如 [上海发票变更](https://github.com/world-sim-dev/vidmuse-zeus/compare/ef2cb7083f8404848b13a058086e723a771fb8b3...e72b315d5e717aedfe5e2ea31a110d361fc37ed6)的配置相关路径包含预发 YAML、API 文档、样例和 Java 类。逐一核实生效地区、配置键和迁移执行证据才能评估上线条件。

**如何复验**　用[同一版评估器](https://github.com/world-sim-dev/sisyphus/blob/cae71c652831fda105ecaa151817f05b7ac2ed57/backend/internal/workflows/review_image_mysql_test.go)依次输入旧单、新单、重复读取、补齐回执后移动分支、恢复原候选、再次读取。预期各轮新增评估数为 0、1、0、0、1、0。另验错项目、错地区、构建方冒充观测方都应拒绝。只得到参考提交时，保留正式基线为空并验证建计划被拒绝。独立回放结果见 Orca 任务 118 的 e4024，在线验收另需真实读单、采集、调度与回读。

## 2026-12-25 · 阶段性 PR 和可提测的需求如何区分

**Why:** 一项需求可分多次、跨仓提交，实际部署又可能包含其他需求。[Zeus #809](https://github.com/world-sim-dev/vidmuse-zeus/pull/809)、[Aion #2260](https://github.com/world-sim-dev/aion/pull/2260) 与[网页 #1062](https://github.com/world-sim-dev/vidmuse.ai/pull/1062) 都涉及画布分档报价，适合联合演练。前者只补契约与测试，若按每个 PR 分别做业务结论，会遗漏用户切档、服务报价和计费之间的衔接。相同关键词和相近合入时间只能提示关联，不能代替共同需求号。实例与隔离验证见 Orca #118 e4066。

**How to apply:**

1. 先查飞书需求、提测记录或显式关联，保留各仓的编译、单测和审查。把打开、更新、合并及检查回执记成依据。某阶段已具备可独立验收的行为时，可以在合并前单独提测。
2. 分别核对需求范围和环境范围。前者按各 PR 的共同祖先到分支头核对。后者按同一环境、地区、服务上一个已知版本到实际候选制品核对，另外列出配置、开关和夹带的变更。缺运行证据时只列候选。共享 dev 在运行前后都要复核版本，换版影响的结果须重新确认。
3. 提测时保存可复现的集成版本、环境、验收条件和配置依据。同仓多个分支须先确认合并后的代码，跨仓无序来源可归一化去重，保留真正的发布先后依赖。重放同一提测不应产生新评估。有意回退仍保留为新修订。
4. 上线单引用本次发布涉及的提测结果，并另查未覆盖差异。受监控环境确实换版时，即使缺单也要识别并单列。以上为验收方法与方案，核实系统能力要另查[多来源修订实现](https://github.com/world-sim-dev/sisyphus/blob/615ef418f7d2a10eacb906f18d3bde7100ccf1c2/backend/internal/workflows/center_analysis.go#L64-L157)、实际启用的规则及评估记录。

## 2026-12-25 · 为什么要把提测与开发环境部署分开

**Why:** [创建发布包](https://github.com/world-sim-dev/sisyphus/blob/5d12fcc06416922cd9fe7bbe5ddbeea1b2a56890/backend/internal/modules/pipelines/service.go#L54-L105)在未传模式且满足制品、权限和环境条件时进入 dev_integration。[部署结束后的冒烟](https://github.com/world-sim-dev/sisyphus/blob/5d12fcc06416922cd9fe7bbe5ddbeea1b2a56890/backend/internal/modules/pipelines/rollout.go#L184-L201)只按部署顺序首个服务选择预设。把开发进度记录直接接到该接口可能覆盖共享环境，且 ready 无法证明整项需求已通过。

**How to apply:**

1. 用内存记录器替代外部部署与测试，传两个完整制品，不配置额外服务顺序。交换输入，核对部署调用、冒烟目标和最终状态。再分别检查缺镜像摘要、显式开发集成、受控发布。记录中的服务名只代表请求目标，需要另看实际套件结果才能认定业务覆盖。复验包见 Orca #118 e4069。
2. 提测先关联工作项和候选范围，保存版本依据。确需部署时另行确认目标和制品。用项目、空间、类型、编号组合反查[用例](https://github.com/world-sim-dev/sisyphus/blob/5d12fcc06416922cd9fe7bbe5ddbeea1b2a56890/backend/internal/modules/assets/http.go#L18-L22)与[计划](https://github.com/world-sim-dev/sisyphus/blob/5d12fcc06416922cd9fe7bbe5ddbeea1b2a56890/backend/internal/modules/plans/http_plans.go#L14-L18)。跨阶段可共享用例或计划，不能据此推断通过或飞书已同步。

## 2026-12-25 · 高风险变更为什么在 Actions 详情可见，却没有变更档案

**Why:** 在 [5d12fcc0](https://github.com/world-sim-dev/sisyphus/tree/5d12fcc06416922cd9fe7bbe5ddbeea1b2a56890) 的相同文件树上，[差异识别](https://github.com/world-sim-dev/sisyphus/blob/5d12fcc06416922cd9fe7bbe5ddbeea1b2a56890/backend/internal/integrations/github/release_delta.go#L94-L102)会为配置和迁移标记缺证。[按回执转存](https://github.com/world-sim-dev/sisyphus/blob/5d12fcc06416922cd9fe7bbe5ddbeea1b2a56890/backend/internal/workflows/center_notice.go#L17-L56)要求当前有效、状态就绪且没有缺口。仅看变更中心的报告数会忽略已被识别但留在收件详情的高风险项。

**How to apply:**

1. 使用模拟工作流及隔离 MySQL，分别输入已允许范围内的 SQL、YAML 和普通内容变动。核对 Actions 审查状态、具体缺口、保存权限、按 notice_id 提交的响应，再读原审查。冲突要区分缺证、已失效及归属不符。不可为了展示风险而取消资格校验。
2. 上线单另走[自动预审风险描述](https://github.com/world-sim-dev/sisyphus/blob/5d12fcc06416922cd9fe7bbe5ddbeea1b2a56890/backend/internal/workflows/center_trigger.go#L36-L55)，应分开核对待核状态与必核项，不能从上述响应推论全部评估被丢弃。真实接入还需核对事件来源和对应项目。三组隔离复验见 Orca #118 e4073。

## 2026-12-25 · 如何把多次运行采样归为一次真实换版

**为什么要分开核对**　[Blog #76](https://github.com/world-sim-dev/vidmuse-blog/pull/76) 有 PR 检查、[主线构建](https://github.com/world-sim-dev/vidmuse-blog/actions/runs/51752495001/job/159988391376)、[部署](https://github.com/world-sim-dev/vidmuse-blog/actions/runs/51752495001/job/159989101924)与持续采样。同一版会出现很多条记录。源码匹配、当前在服和已生成的评估各需各自的证据。以 [5d12fcc0 的采集路由](https://github.com/world-sim-dev/sisyphus/blob/5d12fcc06416922cd9fe7bbe5ddbeea1b2a56890/backend/internal/workflows/versioncollector/worker/actions.go) 为例，隔离对照只改 build-only 入口文件名，实际 cicd.yml 被拒，base-build.yml 通过。手工能对上摘要时，仍需检查自动接收条件。

**怎样复验**　先对照同一次构建的检出提交、制品与完整摘要，保留所有副本的原始采样。以项目、服务、环境和地区为范围，对照前后稳定状态。保留中间换版记录，稳定后连续相同的观测只续记时间。A → B → A 包含两次变化，按摘要永久去重会漏报回退。配置也需独立比较。再用隔离库分开核对观测入账、回执迟到、重复请求、来源冲突及变更档案。此次补到匹配回执只得到参考提交，冲突后参考撤销，直接写入后未出现变更档案。无后台任务的隔离回放只验证写入行为。复核样本及可重跑测试见 Orca #118 e4074。

## 2026-12-25 · 强推后怎样还原一次 PR 触发的多次检查

**为什么会少算或重复算**　[Zeus #601](https://github.com/world-sim-dev/zeus/pull/601) 同一版本会产生多条工作流。[Zeus Admin #57](https://github.com/world-sim-dev/zeus-admin/pull/57) 强制推送后，在最终提交列表里看不到先前跑过检查的部分代码。历史运行中关联 PR 数组有时为空，数组里的 PR 头也可能已更新。只比较当前分支头会漏算早期版本。

**怎样核对**　按仓库数字 ID 与运行 ID 核对工作流数量，单独保留重试轮次。版本按仓库和运行自身的 head_sha 分组。优先采用原始运行关联的 PR 编号，再核对仓库、同名分支、PR 开放时间以及提交历史。强推时核对时间线 HeadRefForcePushedEvent 的前后提交。仅能通过旧版父提交链与时间推定的记录单列，附去除推定后的结果。同名分支可以复用，存在歧义时保留未关联。需求号与提测批次由工作项或明确的提测记录确认。样本范围与逐次链接见 Orca #118 e4075。

## 2026-12-25 · 同一个 PR 在 dev 两次换版，如何判定本轮范围

**Why**　[开放平台 #601](https://github.com/world-sim-dev/zeus/pull/601) 合并前已经有多次开发环境部署。执行部署的工作流提交、检出的业务提交、实际运行的制品各有用途。按 PR 全量反复派发同一组用例会浪费时间。只看相邻两次运行的差异，又可能把更早出现、从未验证的迁移或计费改动漏掉。

**How**　以 [第 1068 次部署](https://github.com/world-sim-dev/zeus/actions/runs/51747693582/job/159973251641) 和 [第 1069 次部署](https://github.com/world-sim-dev/zeus/actions/runs/51756994007/job/160003124297) 为回放入口。

1. 从构建检出的提交和推送的镜像摘要出发，按服务逐一对齐部署前的镜像和就绪实例的运行摘要。多个服务可以共用一个镜像，仍要分别核对是否运转正常。部署时的就绪记录只能证明当时的状态。
2. 同时保留[阶段累计变化](https://github.com/world-sim-dev/zeus/compare/ff7d815fe061fa6b1daca95caee79b5a920d1ea6...7aebcc8c7fb3561a0fc5b30848d59ea5c9258b66)和[相邻运行版本差异](https://github.com/world-sim-dev/zeus/compare/9855463b754083a75c31c6e3d42bb60f4ab3704c...7aebcc8c7fb3561a0fc5b30848d59ea5c9258b66)。本轮补测新增影响，同时继承在该服务、地区和版本组合下仍缺证的风险。迁移要查目标库的实际执行记录，不能据文件数判通过。
3. 对[检查的附件](https://github.com/world-sim-dev/zeus/actions/runs/51756383389)先核对提交、运行轮次和附件摘要，再区分测试行、用例、套件与跳过项。报告未列出某个测试，只能记作这份报告未证明。其他工作流、本地复测和在线环境验证分开记录。共享 dev 还要排除验证期间被其他版本覆盖后又恢复的情形。

## 2026-12-25 · 同一批镜像从 dev 进入两个预发布环境，如何核对

**Why**　[Zeus #1071](https://github.com/world-sim-dev/zeus/actions/runs/51769601823) 的工作流头提交与候选镜像标签不同。两个环境内同一个服务的副本数可能不同，多个服务也会共用摘要。两份日志中 dispatcher 和 batch_dispatcher 的就绪顺序相反。按行号关联会串服务，按摘要合并会少验目标。[dev 相邻两版](https://github.com/world-sim-dev/zeus/compare/9855463b754083a75c31c6e3d42bb60f4ab3704c...7aebcc8c7fb3561a0fc5b30848d59ea5c9258b66)没有新增迁移，[预发布旧标签到候选](https://github.com/world-sim-dev/zeus/compare/ff7d815fe061fa6b1daca95caee79b5a920d1ea6...7aebcc8c7fb3561a0fc5b30848d59ea5c9258b66)却有三份。

**How to apply**　逐环境、作业、服务、部署对象关联预检、更新和就绪事件。对照更新前的镜像声明和更新目标，核对每个就绪副本的仓库及摘要。按该环境自己的基线比较，分开记录迁移文件、实际执行证据和被测时间窗。没有独立构建回执时，标签只能作为反查线索。多份相同的预检也不能证明更新后配置未变。[回执选择](https://github.com/world-sim-dev/sisyphus/blob/5d12fcc06416922cd9fe7bbe5ddbeea1b2a56890/backend/internal/integrations/github/dispatch_receipt.go#L59-L123)和[逐副本验证](https://github.com/world-sim-dev/sisyphus/blob/5d12fcc06416922cd9fe7bbe5ddbeea1b2a56890/backend/internal/integrations/github/version_receipt.go#L103-L152)可单独回放。

## 2026-12-25 · 同一代码树如何区分两轮测试与两次服务部署

**Why**　[Admin #1132](https://github.com/world-sim-dev/vidmuse-admin/pull/1132) 的分支提交、合并预览和主线提交各有不同的提交号，Git 根目录树相同。[PR 测试](https://github.com/world-sim-dev/vidmuse-admin/actions/runs/51769216906/job/160042306724) 与[主线测试](https://github.com/world-sim-dev/vidmuse-admin/actions/runs/51771910275/job/160051037803) 的选择条件却有差异。若只认目录树就会复用不完整的测试结果。若只认环境和提交号，还会把两个不同服务的部署合成一条。

**How**　从测试作业的检出记录确认实际提交。把源码树、[测试选择条件](https://github.com/world-sim-dev/vidmuse-admin/blob/bf959e3109fe83417bf11875faa6cedd20a73fad/.github/workflows/admin-test.yml#L116-L122)、执行环境和用例版本一起核对。比较通过数量前先比已执行、跳过和被过滤的用例清单。没有清单就保留各轮统计，不能由数量差推出覆盖了哪些测试。

按[部署依赖](https://github.com/world-sim-dev/vidmuse-admin/blob/bf959e3109fe83417bf11875faa6cedd20a73fad/.github/workflows/admin-cicd.yml#L27-L56)逐个关联部署编号、作业和工作负载。用[匹配应用仓库及标签的推送完成行](https://github.com/world-sim-dev/vidmuse-admin/actions/runs/51771910233/job/160051038398)确认构建摘要，排除构建工具和缓存。区分部署成功时已经完成的测试与随后补到的结果。实际运行摘要和冒烟结果按服务另取，两者缺失就标待核。

## 2026-12-25 · 双区发布怎样定位“回执能解析、任务却接不进来”

**Why**　[Zeus #601](https://github.com/world-sim-dev/zeus/pull/601) 的[测试部署](https://github.com/world-sim-dev/zeus/actions/runs/51769601823)和合并后的[生产构建](https://github.com/world-sim-dev/zeus/actions/runs/51779464640)对应的 Git 根树相同，构建的两种镜像摘要都变了。同一构建作业输出多份镜像，多个服务又共享一份镜像。[Sisyphus 的 Magi 规则](https://github.com/world-sim-dev/sisyphus/blob/5d12fcc06416922cd9fe7bbe5ddbeea1b2a56890/backend/internal/workflows/versioncollector/worker/actions.go#L38-L51)仍按旧作业名分别匹配镜像。单独回放解析器会漏掉[工作负载登记校验](https://github.com/world-sim-dev/sisyphus/blob/5d12fcc06416922cd9fe7bbe5ddbeea1b2a56890/backend/internal/workflows/versioncollector/worker/grant.go#L56-L64)的拒绝。只拉构建的方式也[不读取部署工作流](https://github.com/world-sim-dev/sisyphus/blob/5d12fcc06416922cd9fe7bbe5ddbeea1b2a56890/backend/internal/workflows/versioncollector/worker/producer.go#L70-L74)。

**How**　先核仓库、工作流版本、作业全名、环境和镜像对应的路由，用只替换作业名的对照定位差异。再按镜像仓库和完整摘要关联构建、跨区同步与[国内](https://github.com/world-sim-dev/zeus/actions/runs/51780203768/job/160077964990)、[美西](https://github.com/world-sim-dev/zeus/actions/runs/51780997916/job/160080291180)每个工作负载的逐副本结果。交叉交换两区回执、删掉共享镜像的任一服务或只改一个副本，均须拒绝。Git 根树相同只能支持源码对照，不能继承制品验证。另按变更清单为每区逐份查数据库工单、执行结果和时间，和首次换版时间比对，不能用分支名中的 migration 或部署成功代证。

## 2026-12-25 · 共享构建只补作业名会错收其他地区的证据

**Why**　[Zeus #829](https://github.com/world-sim-dev/zeus/actions/runs/51779464640) 一个构建作业产出两个镜像，其中一个镜像同时给多个服务使用。只调整[采集器的作业名匹配](https://github.com/world-sim-dev/sisyphus/blob/5d12fcc06416922cd9fe7bbe5ddbeea1b2a56890/backend/internal/workflows/versioncollector/worker/actions.go#L14-L62)后，按两区四服务、正式环境键与兼容别名重放时，把预检全部换到另一区、只换一条或删除预检，三个反例都能误通过。这是本地人为变造回执的对照实验，不能据此断言线上发生过错收。

**How**　选用同一轮的成功预检，逐项比对完整镜像仓库路径、标签、区域、服务与摘要，再检查每个工作负载的实际副本。验收时保留未改动的阳性对照，另做单条错区、全部错区、证据缺失、路径同名异仓、服务缺失和授权不一致的反例。让作业名、运行号和提交保持一致，才能证明校验识别了真正的差异。

## 2026-12-25 · PR 通过后，怎样发现被过滤和有条件跳过的业务用例

**Why**　[VidMuse Zeus #804](https://github.com/world-sim-dev/vidmuse-zeus/pull/804) 修改支付宝结算和发票。[HotSpot 检查](https://github.com/world-sim-dev/vidmuse-zeus/actions/runs/51801013236)有通过记录，但[工作流选中的测试类](https://github.com/world-sim-dev/vidmuse-zeus/blob/766977fd72699d8ee8f140dc14f33ae031fcbcb5/.github/workflows/hotspot23-check.yml#L59-L65)与本次修改的四个业务测试类没有重叠。隔离补跑时，即使这四个类都入选，[还原已下架套餐的用例](https://github.com/world-sim-dev/vidmuse-zeus/blob/766977fd72699d8ee8f140dc14f33ae031fcbcb5/modules/domain/src/test/java/co/sandai/zeus/domain/payment/invoice/AlipayInvoicePurchaseNamesTest.java#L44-L74)仍会在默认 H2 环境跳过。

**How to apply**　先按提交与作业下载测试报告，将风险路径对应的类和方法逐项标为未选中、已跳过、通过或失败。对数据库条件核对[测试夹具](https://github.com/world-sim-dev/vidmuse-zeus/blob/766977fd72699d8ee8f140dc14f33ae031fcbcb5/modules/domain/src/test/java/co/sandai/zeus/domain/payment/invoice/InvoiceTestFixture.java#L50-L75)和实际测试库类型。使用本机临时实例，确认进程、数据目录和连接归属后复跑。逐项读 XML，原 CI 和隔离补测分别留存，重复用例不相加。dev 部署另从[实际分支使用的命名空间](https://github.com/world-sim-dev/vidmuse-zeus/blob/766977fd72699d8ee8f140dc14f33ae031fcbcb5/.github/workflows/base-deployment.yml#L92-L109)和运行摘要核对，不能按区域参数认领同名部署。对照样本见 Orca #118 的 e4146。

## 2026-12-26 · 必测清单要独立于执行回执

**Why**　[VidMuse Zeus #804](https://github.com/world-sim-dev/vidmuse-zeus/pull/804) 的 [CI 检查](https://github.com/world-sim-dev/vidmuse-zeus/actions/runs/51801013236)没有选中本次核对的计费方法，本地 H2 补测又[有条件地跳过了已下架套餐还原](https://github.com/world-sim-dev/vidmuse-zeus/blob/766977fd72699d8ee8f140dc14f33ae031fcbcb5/modules/domain/src/test/java/co/sandai/zeus/domain/payment/invoice/AlipayInvoicePurchaseNamesTest.java#L44-L74)。若执行器只用已跑方法填写应测项与实测项，两份清单会完全相同，缺项却没有消失。此问题在 Sisyphus 隔离架构稿复现，不能当成一次真实生产放行。

**How to apply**　明确提测时由可信方按项目、修订、服务、环境和地区保存必测项。按稳定标识区分类与方法，用冻结清单对照逐项执行结果，分别列出未选、跳过与失败。回执不可缩减范围，换序、去重和相同制品重跑不改变范围，调整必测集合需重新评估。验收时故意同时删除两个列表中的一项，并把结果换成同项目另一服务的回执，确认仍能点名漏测或错配。真实运行版本与逐服务冒烟要另外核实。离线复验脚本与修订记录在 Orca #159 e4152 和 #118 e4153。

## 2026-12-26 · 共享构建日志如何处理同一时间戳与无关 JSON

**Why**　一次部署作业可能同时打印预检、更新和其他工具的汇总。将每个 JSON 片段都当成预检来解析，会因无关字段类型不同而拒收正常部署。反过来，忽略所有解析失败的行又会跳过损坏或矛盾的预检。[共享构建回执审查](https://github.com/world-sim-dev/sisyphus/pull/211)还发现，测试“迟到预检”时重复拼接更新记录，可能因重复更新而意外通过负例。

**How to apply**　以同一作业的原始行序为准，分别测同刻先预检、先更新、更新后又出现预检和时钟倒退。每组只改一个条件，保持一份更新与就绪记录。共享构建允许同刻先预检，原有 Dispatch 审查保留严格先后。另以无关汇总作通过对照，与损坏、跨行、错区、错服务、冲突分别比较。核对自动发现、补抓和重新验证三个入口，查看[部署日志解析](https://github.com/world-sim-dev/sisyphus/blob/be3abc119cfa49289599de9631ae5bb4ee98ebdf/backend/internal/integrations/github/dispatch_receipt.go)和[回归用例](https://github.com/world-sim-dev/sisyphus/blob/be3abc119cfa49289599de9631ae5bb4ee98ebdf/backend/internal/workflows/versioncollector/worker/shared_build_test.go)。

## 2026-12-26 · 同一镜像的多个部署、同一部署的多个容器要分开核对

**为什么会误判**　从服务目录查工作负载，会看不到未登记的部署。从镜像去重，又会把共用制品的多个发布对象合并。[Aion 的发布作业](https://github.com/world-sim-dev/aion/blob/710ad6791b00457505f08149b76fa514e58e0103/.github/workflows/manager-deploy.yml#L80-L97)会分开等候 Manager 和 Event Emitter。[A/B 服务](https://github.com/world-sim-dev/vidmuse-ab-test/blob/76dc709497d433b98fdd8685e2058b7646d9cf4b/deploy/k8s/base/deployment.yml#L29-L81)则在同一个 Pod 中声明应用与网关，另有[独立任务进程](https://github.com/world-sim-dev/vidmuse-ab-test/blob/76dc709497d433b98fdd8685e2058b7646d9cf4b/deploy/k8s/base/task-runner.yml#L1-L30)。[投影清单解析器](https://github.com/world-sim-dev/sisyphus/blob/0d52880e4beaacd3c5a0e266bd6c3f5bdefa68bf/backend/internal/workflows/versioncollector/worker/projection_routes.go#L38-L98)对每组固定部署名和容器名，并拒绝重复项目和绑定。单项回放均通过，仍可能无法合并登记。

**如何核对**　分别从项目目录和实际控制器列清单。按项目、环境、地区、命名空间、控制器、容器取交集和差集，另列定时任务、代理与观测组件。用同一采样时刻的 Deployment、ReplicaSet、Pod UID 及容器记录逐项对照，保留原始仓库写法。容器就绪、Pod 就绪与节点可用要分开。遇到旧记录先比较删除时间、所属副本集、节点状态和独立用量指标，队列消费者还要核对消费或租约。不要过滤掉不一致的记录来凑齐副本数，也不要从第三方镜像推断配置版本。用[离线回放入口](https://github.com/world-sim-dev/sisyphus/blob/0d52880e4beaacd3c5a0e266bd6c3f5bdefa68bf/backend/internal/workflows/versioncollector/worker/projection_replay.go)重复验证相邻样本，再单测整份路由清单。合成环境号与新绑定只用于对照，生产独立核对真实授权。详见 Orca 任务 118 的 2026-12-26 主线回放。

## 2026-12-26 · 单独能读入的部署组合后可能让整份映射不可用

**为什么**　[路由读取](https://github.com/world-sim-dev/sisyphus/blob/0d52880e4beaacd3c5a0e266bd6c3f5bdefa68bf/backend/internal/workflows/versioncollector/worker/projection_routes.go#L36-L103)约束同一绑定下两区的部署、容器同名，且禁止拆成多个同绑定组。双区 Web 同一服务有不同部署名，A/B 和数据看板同一环境有两个容器。即使修改了解析器，[登记映射](https://github.com/world-sim-dev/sisyphus/blob/0d52880e4beaacd3c5a0e266bd6c3f5bdefa68bf/backend/internal/modules/deliveries/projection_pin.go#L25-L47)仍会拒绝相同绑定与环境的第二条记录。授权键可区分两个指纹，不能据此推断登记接口也支持。

**怎么查**　按项目、服务、仓库、绑定、环境、实际部署和容器对齐。逐个读取后，分别测同组、拆组、加入已验证的其他项目、倒序、重复登记、跨环境和撤销。分别看采集器能否解析、API 是否返回每个项目的映射、是否已授权。模拟改名或拆绑定只能定位约束。不能用不存在的同名部署代替真实目标，也不能因模拟组合失败就断言生产加载过错误文件。复验材料见 Orca 任务 118 的 46 条绑定核对包。

## 2026-12-26 · 动态 Runner 同一标签出现多个实际摘要

**为什么**　[第 740 次工作流](https://github.com/world-sim-dev/aion/actions/runs/44560301471)里，[Runner 构建](https://github.com/world-sim-dev/aion/actions/runs/44560301471/job/135687558898)的检出和推送可以核对，其他服务失败使整轮标为失败。[按整轮状态选作业](https://github.com/world-sim-dev/sisyphus/blob/0d52880e4beaacd3c5a0e266bd6c3f5bdefa68bf/backend/internal/integrations/github/version_pull.go#L53-L80)会漏掉这份构建依据。反过来，拿输出中的提交标签替所有任务认领版本，会把同一完整镜像名和标签下的另一份摘要也算进去。

**怎么核对**　以项目、环境、地区和任务模板限定范围。在同一监控源里用命名空间、Pod UID、容器名及同一原始采样时间关联 Job 归属、容器镜像和运行状态。只在运行值为 1 时按非空镜像摘要汇总去重实例。将缺样、已结束和当前在运行分开，留意启动时短暂存在空摘要的序列。重新构建、镜像复制或节点缓存都需要额外证据，不能单凭两个摘要归因。核对[构建定义](https://github.com/world-sim-dev/aion/blob/e35d2a3a735421f6e6f95ea8050ce613483bcdf4/.github/workflows/runner-build.yml#L36-L64)、同一次尝试的作业、实际检出和完整推送路径，按摘要分别认领，保留总流程的失败。已发布模板、预热池、已领取沙箱、独立任务的证据分别保存。复验入口见 Orca 任务 118 的 Aion 动态任务与预热池附件。

## 2026-12-26 · 同一提交在不同渠道需要不同的发布证据

**为什么**　同一提交可以打出官网和控制台的国内、国际四份包。[网站标记生成规则](https://github.com/world-sim-dev/sandai-website/blob/f959b19112b9573d735839d28c22dc596db5857c/scripts/deploy/release-identity.mjs#L25-L38)把产品、地区、环境、提交和版本一起编码。只按提交合并会漏掉单站未换版，也可能把不同渠道的正常差异当成回滚。[帮助站的部署记录](https://api.github.com/repos/world-sim-dev/vidmuse-help-center/deployments/8719489552/statuses)还显示登记环境名和面向用户的目标域名需要分别核实。

**怎么核**　先列目标域名及其对应产品、地区和分发方式。网站读取公开发布标记，独立校验该轮 GitHub 归档摘要和清单中的五个字段，用项目自己的规则重算后再比对。把前一份不同的清单和逐个替换字段的样本作反例。没有版本标记时，在相同目标地址逐个核对新修订才有的可见内容，结论只覆盖实际读取的页面。客户端分开记录源码声明、商店地区版本和已安装版本。插件分开记录[接收目录核验](https://github.com/world-sim-dev/vidmuse-plugins/blob/54bca1bc6e185fc5232df2678ffd1d902296a330/scripts/plugin_deploy/receive_bundle.py#L88-L146)与进程加载。可复验材料见 Orca 任务 118 的 e4183 附件。

## 2026-12-26 · 超时后逐服务确认换版，按实际版本核对跨仓依赖

**为什么**　[Aion 的工作流](https://github.com/world-sim-dev/aion/blob/710ad6791b00457505f08149b76fa514e58e0103/.github/workflows/manager-deploy.yml#L91-L96)先提交 Manager 和事件发送服务，再依次等待。第一个服务超时只能说明这次等待失败。按成功作业筛选会漏掉已经生效的变化。只看期望数、更新数和就绪数，也可能漏掉仍在删除的旧副本。

**怎么核**　分别保留作业结论、每个服务的运行摘要和首次连续核验通过的时间。时间用相邻两个有效原始采样的后一个，不推断首次切流时刻。超时后若部署代次又改变，在找到对应操作记录前保留归因缺口。用镜像路径和完整摘要回查构建与实际发布提交，再读取该提交声明的依赖。例如 [Aion 发布提交](https://github.com/world-sim-dev/aion/commit/710ad6791b00457505f08149b76fa514e58e0103)要求先部署 [VidMuse Zeus 的配套改动](https://github.com/world-sim-dev/vidmuse-zeus/pull/769)。核验接收端每个地区的实际代码，不能拿主线合并时间替代。把相同输入送入选定的两端判断逻辑，确认开关、已有授权和余额的组合。再用同一路径、同一时长的响应计数比较换版前后，区分正常业务拒绝和兼容问题。汇总指标不能证明单次误拒或受影响人数。复验方法与脱敏材料见 Orca 任务 118 的 e4184 附件。

## 2026-12-26 · 定时任务要分别核对计划、作业、版本与业务结果

**为什么**　清理策略会删掉历史 Job，只看当前列表可能漏掉失败。执行入口决定了进程的返回值。在 [Aion 扣费清理入口](https://github.com/world-sim-dev/aion/blob/710ad6791b00457505f08149b76fa514e58e0103/apps/manager/script/model_api_deduction_sweeper.py#L44-L70)，取消失败和缺配置跳过会写入日志，但这两项自身不会使入口返回失败。[闲置清理入口](https://github.com/world-sim-dev/aion/blob/710ad6791b00457505f08149b76fa514e58e0103/apps/manager/script/pa_schedule_inactivity.py#L39-L48)遇到处理失败或通知失败都会返回失败。只看 Job 的颜色既可能漏报，也分不清失败环节。

**怎么核**　固定时区和窗口，按每个计划应运行的时间独立计数。分段查创建时间、成功状态与失败条件，按创建时间选取窗口，按集群、命名空间和作业名去重后与整窗汇总对照，另列无终态的次数。缺 Job 到计划的归属时，写明名称和时间的匹配依据。按 Job 与 Pod 归属、UID、容器名核对实际镜像摘要，再回查构建提交和对应入口。对同版本入口模拟成功、跳过、部分失败和全失败，核对真实日志的业务计数。缺日志时保留未知，不能用合成数据代替或直接重跑有副作用的任务。固定查询和离线复验见 Orca 任务 118 的 e4185 附件。

## 2026-12-26 · 迟到的 PR 更新与补收的副作用

**为什么**　[VidMuse Zeus 的 PR 802](https://github.com/world-sim-dev/vidmuse-zeus/pull/802) 最后一次更新回调超时，[同一提交的检查](https://github.com/world-sim-dev/vidmuse-zeus/actions/runs/51718330674)却带有 PR 号，合并事件也已留档。在隔离库里把缺失的更新补回，按收件编号倒序会先读到更新、再读到合并。更新不会撤销合并。另一个容易忽略的差别是[分析与群发送条件](https://github.com/world-sim-dev/sisyphus/blob/0d52880e4beaacd3c5a0e266bd6c3f5bdefa68bf/backend/internal/modules/runs/github_notifications_facade.go#L219-L246)按接收时的绑定判断。另一条已开启分析的绑定收到同一完成事件时，会独立产生任务。

**怎么核**　先按项目和仓库区分未绑定与已绑定。按运行号、轮次、动作与完整提交核对 Actions。PR 以仓库、编号、动作、分支头、结果提交和事件更新时间识别同一次更新，单独保留接收时间。用源端合并状态、检查回执里的 PR 号和提交关系交叉核对。需要恢复时先在临时库重建收件，分别试一次缺失事件、同轮重复、并发重复和另一绑定，检查队列及实际新增记录。只给缺项制定补收范围，重新确认当前绑定和外发条件。参见 Orca 任务 118 的 e4187。

## 2026-12-26 · 性能任务退出成功仍需单独读业务判定

**为什么**　[Athena 夜测汇总](https://github.com/world-sim-dev/athena/actions/runs/51834861057/job/160314410060)里，成功退出的作业也有用例触发了性能回退提示。[判定规则](https://github.com/world-sim-dev/athena/blob/86b0bbb6494fd6da706651704455b4f158b57892/athena/disagg/devtools/perf/perf_report.py#L740-L774)分别比较端到端、处理阶段和保留显存。极短阶段增加几毫秒也可能触发标记。[自动定位](https://github.com/world-sim-dev/athena/blob/86b0bbb6494fd6da706651704455b4f158b57892/.github/scripts/perf_bisect.py#L173-L208)每条硬件路线只选择一个指标，首次抽样的提交不能直接归责。

**怎么核**　同时保留构建摘要、作业是否完成、性能判定、实际在服版本。先从汇总分出资源不足且没有有效结果的组合，再以卡型和用例为单位统计标记。对照[定位任务的入参来源](https://github.com/world-sim-dev/athena/blob/86b0bbb6494fd6da706651704455b4f158b57892/.github/scripts/perf_bisect.py#L280-L321)，分开记录基线中位数、判定线、最近一次达标值与本轮观测。阶段变化给出绝对量，另取端到端证据。后续递归产生的验证镜像归入同一服务的检查记录。参见 Orca 任务 118 的 e4189。

## 2026-12-28 Sisyphus 自审的地域与基线

**Why** 取 ACK 凭据所用的云 API 端点与集群所在地域可能不同。把端点地域写入意图会导致目标地域核验失败。首次已确认部署只能建立基线，只有目标回执也无法证明构建源码。

**How to apply** 对照[平台回执](https://github.com/world-sim-dev/cicd-platform/pull/1)与[自审启用清单](https://github.com/world-sim-dev/sisyphus/pull/220)，分别核对端点、意图和目标地域，保留原换票行为。启用前验证仓库 ID 与全名配对、同授权前驱和前后构建摘要。缓存命中时沿原构建追溯，验收以换版对应的报告可读为准。
