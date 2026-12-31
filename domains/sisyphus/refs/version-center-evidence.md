---
name: sisyphus-version-center-evidence
type: reference
created: 2026-12-21
updated: 2026-12-31
tags: [sisyphus, feishu-project, github-actions, version-center, release]
links: [sisyphus-feishu-project-release-verification, release-quality-attempt, mysql8018-locking-reads]
---

# 上线单怎样对应各环境的实际版本

**Why**　同一次构建会产出多份镜像。同一个部署工作流也可能从主分支启动，却部署热修分支的镜像。把分支名、工作流提交或最近一次成功记录当成线上版本，会选错用例，也会误用历史测试结果。

**How to apply**　从[飞书项目上线单](feishu-project-release-verification.md)按空间、类型和工作项 ID 取原单，在同一项目内按服务拆行。每行独立记录仓库数字 ID、源码 ref、环境、地区和工作负载。一张单可含多个仓库和不同分支。把项目管理员确认的采集范围与个人页面筛选分开。授权被撤销并重新登记后，旧代次的在途回执也要拒绝。

## 两个可复核的例子

- **VidMuse**　查 [2026-12-17 构建](https://github.com/world-sim-dev/vidmuse-zeus/actions/runs/50012504586/job/154167195394)的实际 checkout 和目标镜像，再看上海预发的[首次镜像复制](https://github.com/world-sim-dev/vidmuse-zeus/actions/runs/50048467195/job/154288503947)、[第二次部署](https://github.com/world-sim-dev/vidmuse-zeus/actions/runs/50048467195/job/154312212856)和[生产部署](https://github.com/world-sim-dev/vidmuse-zeus/actions/runs/50064503948/job/154344695819)。分开记录尝试号、默认镜像及其他构建变体。部署摘要和 rollout 汇总能证明当时的操作，逐 Pod 运行镜像与此刻流量仍需另查。
- **开放平台**　[2026-12-14 Platform](https://github.com/world-sim-dev/zeus/actions/runs/49211062232/job/151390643302) 和 [OpenAPI 与 Dispatcher](https://github.com/world-sim-dev/zeus/actions/runs/49211062232/job/151390643654) 同一提交产出不同镜像。按镜像名和标签提取发布 manifest，排除 config 和缓存，再按工作负载核对[美西](https://github.com/world-sim-dev/zeus/actions/runs/49213535896/job/151398827523)和[上海](https://github.com/world-sim-dev/zeus/actions/runs/49214450559/job/151401753906)的 Ready 主容器 imageID。若构建和运行摘要分属索引和子清单，需要在镜像仓库查到对应平台的子清单描述才能建立关联。展示可用短摘要，核验用完整值。

## 评审和回放

1. 沿 [公共契约](https://github.com/world-sim-dev/sisyphus/pull/173)、[采集](https://github.com/world-sim-dev/sisyphus/pull/174)、[项目与环境](https://github.com/world-sim-dev/sisyphus/pull/176)、[飞书候选](https://github.com/world-sim-dev/sisyphus/pull/175)与[联合验收](https://github.com/world-sim-dev/sisyphus/pull/177)核对实际提交。确认组合版包含目标登记和构建查询，单包通过不能证明这些接口已接通。
2. [VidMuse 历史回放单](https://project.feishu.cn/vidmuse/vm_release/detail/7214678840)的关联需求与服务部署清单是两个字段。前者用于溯源，后者按仓库、服务、候选、地区和批次解析。按插件元数据复核键和类型，不能依据网页展示推断插件权限。[开放平台样例](https://project.feishu.cn/magi-war-room/story/detail/7209972633)要另取本空间映射。仅有标题相近或节点完成时，保留待确认状态。
3. 分开验证已构建候选和当前运行基线。首发可无历史，未知流量保留未知。一次确认前复核清单和分支，在内部事务中复核授权代次与构建证据。至少覆盖两仓不同分支、同一服务双区、某一行漂移时整单零写入、撤销后历史可读。比较两次发布时按相同服务、环境、地区和工作负载对齐，再核对测试仓版本、选集与证据适用期。
4. 影子冻结、正式档案、飞书写回和真实部署各自取证。预览只表示拟写内容。真实启用须分别核实插件字段语义、授权、写后回读和审批节点未变。对 GitHub、OCI、身份、飞书使用替身的隔离演练，单独标明真实只读核验覆盖了哪些环节。

## 飞书原单与 PR 归属的核对入口

**Why**　扁平的演示数据容易漏掉一行服务，部署工作流所在分支也可能与镜像实际来源不同。两处误配会让整单看似已确认，却缺少一部分发布范围。

**How to apply**　核对飞书项目的[字段配置](https://project.feishu.cn/b/helpcenter/1p8d7djs/3tsposa2)和[字段入出参](https://project.feishu.cn/b/helpcenter/1p8d7djs/1tj6ggll)，分别记录事件通知和工作项查询所用的类型名。复合字段按行处理，每行按子字段键读取，地区按选项 ID 匹配。关联需求单独读取，不能用来代替服务行。确认时重新读取完整原单，逐行比对仓库、服务、地区、批次和候选，保留重复行数量。若客户端漏报、替换服务行或把受管清单改成手填，验证服务端拒绝整单，回读数据库确认没有部分提交。

对实际构建提交分页查询关联 PR，再核对目标仓库数字 ID、合并时间和合并 SHA。2026-12-21 的两个对照样本可从[开放平台 #584](https://github.com/world-sim-dev/zeus/pull/584)与 [VidMuse 热修提交](https://github.com/world-sim-dev/vidmuse-zeus/commit/4c9a4774a23c9b351fdadfcc97ffa2bc7b08356b)复查。前者能直接与构建提交对齐，后者在该次查询中未返回直接关联。查不到时保留未知，后续补充归属不能改变制品身份。单笔合并只能证明这一笔，仍要按同一服务两次已证明版本间的变更范围核对其余 PR。

## 2026-12-21 真实上线单和构建变体的回放方法

**Why**　同一源码提交可产出多种镜像，发布目标也可能是网页构建号或命令行包。选择第一个成功作业、同名分支的最新版本或任一同仓镜像，都会把测试证据挂到错误对象。

**How**　从 [VidMuse 历史单](https://project.feishu.cn/vidmuse/vm_release/detail/7214678840) 读取已脱敏的网页复合字段，用 [release-replay 说明](https://github.com/world-sim-dev/sisyphus/blob/d6dc9a20615c5d0871e30abfd2b90c72991aa75d/docs/architecture/release-sources.md) 对照行数、空尾行、待确认地区和非 SHA 制品。网页样本只能验证网页形态。插件载荷、权限、分支、目标环境和部署回执都需分开核验。

- 在 [VidMuse 国际构建](https://github.com/world-sim-dev/vidmuse-zeus/actions/runs/49510858810) 与[对应部署](https://github.com/world-sim-dev/vidmuse-zeus/actions/runs/49756839030)之间核对实际标签变体和镜像摘要。对照[上海热修](https://github.com/world-sim-dev/vidmuse-zeus/actions/runs/50064503948)的默认变体。变更工作负载配置后需要重新确认授权，不能让同一 SHA 下的镜像相互代替。
- [开放平台构建](https://github.com/world-sim-dev/zeus/actions/runs/49211062232)按制品选作业。同仓多个服务分别取证。另用[上海重试](https://github.com/world-sim-dev/zeus/actions/runs/49281753460)和[美西部署](https://github.com/world-sim-dev/zeus/actions/runs/49284065630)核对尝试号、地区和部署完成时间。区分工作流完成时间与 Pod Ready 证据时间。
- 新项目先检查业务仓、服务、环境地区和受控工作负载是否能从空目录完成登记。默认测试仓保留原扫描配置。仓库提交未经登记、地区待确认或缺少实时证据时，界面应明确展示缺口。历史部署成功不能替代当前副本或流量数据。

## 2026-12-21 乱序回放与缺少运行证据

**Why**　同一份部署记录可能晚到、重放，也可能只有发布成功信息。工作流更新时间、作业完成时间、登记时间与业务生效时间各有用途。缺少关联的构建号不能当成编号 0 展示。

**How to apply**　按服务和地区将[上海记录](https://github.com/world-sim-dev/zeus/actions/runs/50066184289)与[美西记录](https://github.com/world-sim-dev/zeus/actions/runs/49739733579)分别和本区域更早的部署倒序送入隔离环境，检查最新观测、历史、精确回读和重复提交的记录 ID。按发生时间选择观测，按入账修订查历史。核对流量未知时不能复用，不把 Ready 数换算成流量。

用 [VidMuse 国际部署](https://github.com/world-sim-dev/vidmuse-zeus/actions/runs/49756839030) 作为缺少 Pod 样本的对照，分别检查[采集器](https://github.com/world-sim-dev/sisyphus/blob/d6dc9a20615c5d0871e30abfd2b90c72991aa75d/backend/internal/workflows/versioncollector/worker/collect.go#L181-L198)、[运行状态](https://github.com/world-sim-dev/sisyphus/blob/d6dc9a20615c5d0871e30abfd2b90c72991aa75d/backend/internal/modules/deliveries/version.go#L159-L187)和[页面](https://github.com/world-sim-dev/sisyphus/blob/d6dc9a20615c5d0871e30abfd2b90c72991aa75d/frontend/src/pages/releases/versions/Matrix.tsx)。采集器没有返回快照时，保留可核实的部署记录，明确缺少哪项运行证据。隔离环境映射的服务和授权不替代真实登记。

## 2026-12-21 项目登记、作业匹配与采集入账

**Why**　能打开版本页，只能证明页面可读。地区既参与[测试运行配置的继承](https://github.com/world-sim-dev/sisyphus/blob/8a8fb01844ca084c210f38afd776b6eb15ff11eb/backend/internal/modules/businessline/config_resolver.go#L50-L73)，也参与[版本目标登记](https://github.com/world-sim-dev/sisyphus/blob/8a8fb01844ca084c210f38afd776b6eb15ff11eb/backend/internal/modules/deliveries/target_registry.go#L118-L165)。为登记而直接改通用地区，可能同时改变已有测试的主机或变量。

**How to apply**　先用项目身份读取可用业务仓、[活跃绑定](https://github.com/world-sim-dev/sisyphus/blob/8a8fb01844ca084c210f38afd776b6eb15ff11eb/backend/internal/modules/businessline/version_catalog.go#L54-L71)和[目标及入账身份配置](https://github.com/world-sim-dev/sisyphus/blob/8a8fb01844ca084c210f38afd776b6eb15ff11eb/backend/internal/workflows/version_targets.go#L32-L43)。逐个环境对照[部署作业规则](https://github.com/world-sim-dev/sisyphus/blob/8a8fb01844ca084c210f38afd776b6eb15ff11eb/backend/internal/workflows/versioncollector/worker/actions.go#L41-L86)与[目标精确校验](https://github.com/world-sim-dev/sisyphus/blob/8a8fb01844ca084c210f38afd776b6eb15ff11eb/backend/internal/workflows/versioncollector/worker/grant.go#L84-L118)。用同一个已授权样本只替换登记环境名，确认不同名会拒绝。对通用地区，先离线比较调整前后的有效运行配置，再决定用独立环境还是调整地区。

最后分开验证项目身份、[采集器写入目的地](https://github.com/world-sim-dev/sisyphus/blob/8a8fb01844ca084c210f38afd776b6eb15ff11eb/backend/internal/workflows/versioncollector/worker/center.go#L175-L191)和实际入账回执。只读探测、隔离回放、真实订阅和[飞书来源](https://github.com/world-sim-dev/sisyphus/blob/8a8fb01844ca084c210f38afd776b6eb15ff11eb/backend/internal/workflows/release_config.go#L50-L80)各有独立条件，不能用其中一项通过推断其他项已启用。

## 2026-12-21 同作业多镜像与真实观测到期

**Why**　[一次构建](https://github.com/world-sim-dev/zeus/actions/runs/50791006303/job/156740954597)可以同时产出 Platform 和 OpenAPI 镜像。调度服务与 OpenAPI 也可以复用同一镜像。因此分支、作业名或镜像摘要单独匹配，都可能把服务或地区挂错。界面上的历史记录、自动采集目标和当前可复用性需要分别验收。

**How to apply**

1. 从 [构建校验](https://github.com/world-sim-dev/sisyphus/blob/8a8fb01844ca084c210f38afd776b6eb15ff11eb/backend/internal/integrations/github/version_pull.go#L85-L149)核对仓库、工作流、尝试号、检出提交和完整镜像名，再查实际部署对象与容器。用[仅调度服务的发布](https://github.com/world-sim-dev/zeus/actions/runs/50794637826/job/156753430391)作反例，再分别看 [OpenAPI 上海](https://github.com/world-sim-dev/zeus/actions/runs/50795138397/job/156755122558)和[美西](https://github.com/world-sim-dev/zeus/actions/runs/50793043321/job/156747998870)逐副本就绪回执。同制品按各区原始观测时间分别取证。
2. 对照 [VidMuse 构建](https://github.com/world-sim-dev/vidmuse-zeus/actions/runs/50012504586/job/154167195394)和[上海部署](https://github.com/world-sim-dev/vidmuse-zeus/actions/runs/50064503948/job/154344695819)。区分镜像配置摘要、清单摘要和 Pod 的 imageID。没有直接运行证据或流量权重时，对应字段留空，不能从就绪副本数推算流量。
3. 在[版本页](https://github.com/world-sim-dev/sisyphus/blob/8a8fb01844ca084c210f38afd776b6eb15ff11eb/frontend/src/pages/releases/versions/VersionCenter.tsx#L36-L63)选服务和环境查看手工历史。按环境比对矩阵、历史、记录详情与原始回执。核对原观测时间和入账时间，在有效期内打开页面，保持展开直至跨过失效时刻，再对照接口和手动刷新结果。检查[证据状态](https://github.com/world-sim-dev/sisyphus/blob/8a8fb01844ca084c210f38afd776b6eb15ff11eb/backend/internal/modules/deliveries/version.go#L157-L180)、当前是否过期及能否复用。一次历史回放无法证明持续采集已启用。

## 2026-12-31 部署记录与目标观测分开验

**Why**　部署成功只证明动作已登记，无法证明目标已切换流量。虚构例中，甲版仅登记时矩阵为无镜像、无观测标识和时间的 `unknown`。授权投影后可带甲版镜像，缺流量依据仍为 `unknown`。再登记乙版，核对台账新增一项，矩阵仍保留甲版的观测标识和时间，直到有新观测。

**How to apply**　另选无部署记录的授权目标，独立采集先报镜像，再补版本和流量证据，核对从未知到已观测。传入过期样本只验证过期判定，自然到期需跨失效时刻另验。刷新后撤销采集授权，核对矩阵回到空的未知状态且再次写入被拒。历史导出缺少快照标识时，只能说当时缺可用证据，不能推断底层零行。

## 2026-12-21 版本矩阵滚动更新兼容检查

**Why**　[发布流程](https://github.com/world-sim-dev/sisyphus/blob/8a8fb01844ca084c210f38afd776b6eb15ff11eb/scripts/release/deploy.sh#L1145-L1150)允许新旧 API 与页面短时共存，回滚时浏览器也可能留着新页面。[旧 API 的严格解码](https://github.com/world-sim-dev/sisyphus/blob/8a8fb01844ca084c210f38afd776b6eb15ff11eb/backend/internal/workflows/delivery_http.go#L168-L175)拒绝未知 JSON 字段。给前端请求加可选字段也要验证新页面调用旧 API。

**How to apply**　保持矩阵请求正文只传 targets。用原版和候选版分别跑相同的项目、身份和目标，交叉检查新旧调用。2026-12-21 在隔离 MySQL 8.0.18 上，原版收到正文里的 include_expiry 返回 400，换成 URL 参数后返回 200 且记录未变。候选版仅在显式请求时返回过期时间。再核对非法目标仍被拒绝、无自动重试、两区先后到期保留展开的历史。此结论只覆盖隔离试验，实际投产情况从[发布记录](https://github.com/world-sim-dev/sisyphus/actions/workflows/release.yml)按提交核对。

## 2026-12-21 从服务绑定到实际部署审查

**Why**　仓库、发布单元、环境观测和通知绑定分别计数。同一仓可以追加多个独立服务，统计新增绑定时还要检查原有仓。多个工作负载也会共用镜像，看到同一摘要不足以确认各自的部署。

**How to apply**

1. 按项目读取[服务目录](https://github.com/world-sim-dev/sisyphus/blob/8a8fb01844ca084c210f38afd776b6eb15ff11eb/backend/internal/workflows/version_http.go)直至最后一页。用项目、仓库和服务键分别比较写前、写后与独立页面。检查默认测试仓及扫描开关，另外读取[已授权目标](https://github.com/world-sim-dev/sisyphus/blob/8a8fb01844ca084c210f38afd776b6eb15ff11eb/backend/internal/workflows/version_targets.go)和[工作流通知](https://github.com/world-sim-dev/sisyphus/blob/8a8fb01844ca084c210f38afd776b6eb15ff11eb/backend/internal/modules/runs/http_github_notifications.go#L294-L325)。构建制品、客户端和文档站各自核对发布渠道。
2. 对同一服务、地区与工作负载，取前后两次实际部署制品对应的源码范围。对照 VidMuse 的[完整差异](https://github.com/world-sim-dev/vidmuse-zeus/compare/b50c66b44914ce8ff7f3b1fcd1c6eb72b130af0a...4c9a4774a23c9b351fdadfcc97ffa2bc7b08356b)与[最后一次提交](https://github.com/world-sim-dev/vidmuse-zeus/commit/4c9a4774a23c9b351fdadfcc97ffa2bc7b08356b)，仅查后者会漏掉 Thread 主文档缺失场景。对照同镜像的[Dispatcher](https://github.com/world-sim-dev/zeus/actions/runs/50794637826/job/156753430391)与[OpenAPI](https://github.com/world-sim-dev/zeus/actions/runs/50795138397/job/156755122558)时，核对实际 Deployment 和容器。按服务核查配置键、迁移和断言，保留未覆盖场景。
3. 用监控作旁证时取区间向量最后的**原始样本时间**，不能用面板求值时刻刷新旧样本。每区至少核对两轮。先查控制器观察代次与期望代次，再核对期望、实际、已更新与就绪副本数。沿 ReplicaSet 和 Pod 控制器名称核对归属，按命名空间、Pod 名、UID 和指定容器逐个比对就绪与运行摘要。只得到名称时不要声称核过上层对象 UID。监控账号的查询成功、采集服务真实读取、数据落库和版本页面刷新需要分别取证。

## 2026-12-25 跨仓整单冲突与确认回执丢失

**Why**　同样是页面没有显示成功，业务结果可能相反。在本机临时 MySQL、模拟飞书来源和编译版页面上复核，两仓两区共四行。[服务端最后一次核单](https://github.com/world-sim-dev/sisyphus/blob/5d12fcc06416922cd9fe7bbe5ddbeea1b2a56890/backend/internal/bootstrap/version_source_mysql_test.go#L117-L149)时只改最后一行，确认请求返回 409，查询本次回执返回 404，数据库没有新增确认。另一个[丢回执样本](https://github.com/world-sim-dev/sisyphus/blob/5d12fcc06416922cd9fe7bbe5ddbeea1b2a56890/backend/internal/bootstrap/version_recovery_mysql_test.go#L93-L125)在写入后模拟 503，再查回执得到 200 和第 1 版的四行。此时原单已变。两个样本都不能用最新原单替代当时的提交。

**How**　按项目、空间、工作项类型与 ID 核对原请求，保留父修订、请求号与完整候选。在[原请求的回执查询](https://github.com/world-sim-dev/sisyphus/blob/5d12fcc06416922cd9fe7bbe5ddbeea1b2a56890/frontend/src/pages/releases/releaseSource.ts#L73-L105)中核对历史标记、请求号和修订，查到后只展示历史结果，单独说明原单是否变化。遇到冲突，先分清是读取来源还是提交确认被拒绝。只有明确拒绝并查无本次回执时，才提示整单未确认。超时、服务错误或回执接口读失败都要保留不确定性，禁止盲目重发。验收时统计提交请求次数，另外回读确认记录数、候选逐行内容，再查正式档案和外部写入各自的证据。
