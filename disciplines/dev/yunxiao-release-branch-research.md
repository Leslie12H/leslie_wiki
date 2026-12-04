---
name: yunxiao-release-branch-research
type: reference
created: 2026-09-17
updated: 2026-12-04
tags: [yunxiao, flow, release, git]
links: [team-test-main-cherry-pick-workflow]
---

# 云效多需求分支生成 release 调研入口

**Why:** 2026-09-17，用户询问能否用阿里云产品聚合多个需求分支并自动创建 release。调研按云效理解，未配置云效账号或修改发布流程。

**How to apply:** 先区分选择发布范围、Git 自动合并、质量准入三件事。按以下官方入口复核当前能力，再用两个独立需求分支验证新增、移除、冲突和 SHA 绑定。产品套餐与权限以当前控制台为准。

## 官方指针

- [Flow 分支模式](https://help.aliyun.com/zh/yunxiao/user-guide/branch-mode)：查看 Git 分支管理器、基础分支、运行分支集合、退出集成后的重新生成规则及冲突处理。
- [流水线源](https://help.aliyun.com/zh/yunxiao/user-guide/configure-pipeline-source)：查看 GitHub 接入、服务连接与 Monorepo 完整历史要求。代码源可读不代表已验证自动创建分支的写权限。
- [代码源触发](https://help.aliyun.com/zh/yunxiao/user-guide/code-source-trigger)：核对不同代码托管平台的事件支持；勿把 Codeup 的 MR 事件能力直接套到 GitHub。
- [变更持续交付](https://help.aliyun.com/zh/yunxiao/user-guide/change-the-continuous-delivery-model/)：核对 AppStack 变更选择、环境准入、审核卡点及当前套餐限制。
- [单应用最佳实践](https://help.aliyun.com/zh/yunxiao/user-guide/best-practices-for-continuous-delivery-of-single-application-changes)：查看多变更集成和退出发布的示例。

## 与现有流程的边界

已确定流程见 [Test/Main Cherry-pick 团队规范](team-test-main-cherry-pick-workflow.md)。Flow 的动态 release 集成方案应作为备选评估；不能因调研自动替换长期 test 分支及 cherry-pick 上线规则。若先做试点，建议限定为生成测试候选，继续使用现有 CI 的测试、构建与部署证据。

待实测：GitHub 仓库分支写入与保护规则、精确提交冻结、分支更新触发后的集成集合、与 GitHub Actions 的回执衔接；尚无云效端到端运行证据。

## ACK 生产发布与上线检查

**Why**　流水线测试与扫描、环境间准入、生产首批健康检查分别使用不同证据。Pod 就绪只说明部署状态，业务验收还需要应用自己的烟测和业务指标。

**How to apply**　用 [Flow 流程配置](https://help.aliyun.com/zh/yunxiao/user-guide/process-configuration) 查单测、质量红线、人工审核、自定义检查和部署步骤。用 [AppStack 研发流程](https://help.aliyun.com/zh/yunxiao/user-guide/best-practices-for-continuous-delivery-of-single-application-changes) 查测试和预发准入、生产审批与套餐条件。用 [Kubernetes 分批发布](https://help.aliyun.com/zh/yunxiao/user-guide/kubernetes-batch-release) 查首批暂停、继续与回退。用 [AppStack 发布风险评估](https://help.aliyun.com/zh/yunxiao/user-guide/intelligently-assess-release-risks) 查 ACK 首批 Pod 检查与云监控接入。现有平台先对照 [Magi 发布手册](https://github.com/world-sim-dev/zeus/blob/dev/deployment/magi/README.md#发布流程) 的环境和镜像预检、发布锁及就绪检查。把预发验收、生产审批和首批验证绑到同一 Git SHA 和镜像 digest，回查当前工作流是否已经执行这些步骤。

## 同类流水线的发布审批对比

**Why**　把流水线暂停并等待人工继续，与由环境负责人设置独立的生产准入规则，约束力不同。产品和套餐会变，选择阶段先用同一套预发、生产和回退用例核对。

**How to apply**　对照 [GitHub Actions 环境规则](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments)、[GitLab 部署审批](https://docs.gitlab.com/ci/environments/deployment_approvals/)、[Azure Pipelines 审批和检查](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/approvals?view=azure-devops)、[华为云 CodeArts 流水线插件](https://support.huaweicloud.com/usermanual-pipeline/pipeline_01_0030.html) 和 [腾讯云 CNB 部署前置条件](https://docs.cnb.cool/zh/build/deploy.html)。提前确认私有仓库套餐、执行账号能否从指定网络访问 ACK、哪些规则由应用仓库之外的角色维护、两区是否能分别审批。腾讯云旧产品状态回查 [CODING DevOps 退市公告](https://cloud.tencent.com/announce/detail/2057)。

### Zeus 的 GitHub Actions 上线门禁

**Why**　部署入口能校验镜像和集群，仍需分别核对正式审批、同制品预发验收、生产首区业务验证和逐角色回退。私有仓库能使用 Environment，不代表当前套餐开放 Required reviewers。部署和维护入口公用生产写权限时，需要一起检查能否绕过审批。

**How to apply**　从 [Zeus 发布入口](https://github.com/world-sim-dev/zeus/blob/dev/.github/workflows/deploy.yml)、[可复用发布任务](https://github.com/world-sim-dev/zeus/blob/dev/.github/workflows/base-deployment.yml) 和 [维护入口](https://github.com/world-sim-dev/zeus/blob/dev/.github/workflows/magi-maintenance.yml) 核对当前分支、环境及写入动作。通过 GitHub 仓库 Environments、分支规则和组织套餐确认审批能力，并与 [GitHub 官方限制](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments) 对照。首区业务验收应绑定实际镜像 digest，只有放行记录匹配才进入次区。回退前按角色保存旧镜像和配置版本，确认当前部署仍是目标失败批次，沿现有锁和 [Magi 发布脚本](https://github.com/world-sim-dev/zeus/blob/dev/deployment/magi/deploy.py) 安全回写。先核对 Dispatcher 单活、数据库兼容和 API Key 迁移边界。若审核改用外部变更单，应校验可信审批实例及其发布对象，并限制所有生产写入入口。
