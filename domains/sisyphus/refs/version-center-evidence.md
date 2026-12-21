---
name: sisyphus-version-center-evidence
type: reference
created: 2026-12-21
updated: 2026-12-21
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
