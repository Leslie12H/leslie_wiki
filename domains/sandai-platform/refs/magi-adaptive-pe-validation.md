---
name: sandai-magi-adaptive-pe-validation
type: reference
created: 2026-12-05
updated: 2026-12-09
tags: [sandai-platform, magi, athena, prompt-enhancement, adaptive, testing]
links: [sandai-api-platform-development-entrypoints, athena-reference-pe-empty-output]
---

# Magi 自动规格与 PE 验收入口

**Why:** 自动时长与画幅由 Athena 参考 PE 先选规格、再扩写，公开 API 另有模型变体准入。直接传越界值会走参数校验。把同样的要求写进提示词会走模型理解和规格校验。Dev fake 文件可能与选档元数据不同，应以 PE 选档和实际派发规格验收自动选档。用真实推理成片才能验证视频规格。

**How to apply:**

1. 从 [Zeus PR #554](https://github.com/world-sim-dev/zeus/pull/554) 读取 V2 参数与变体开关，核对测试环境的实际镜像和模型配置。公开 V2 请求用 `duration=-1` 和 `aspectRatio=adaptive`，Athena 派发用 `-1` 和 `auto`。Stage 1 的历史实现见 [Athena #889](https://github.com/world-sim-dev/athena-admin/pull/889)，`auto_v3` 与 PE 开关的契约见 [Athena #912](https://github.com/world-sim-dev/athena-admin/pull/912)。
2. 用 Dev fake 提交同一提示词的合法档位、明确拒绝替代的越界要求，普通措辞的同类边界，以及固定维度与文字冲突的用例。2026-12-05 的本地请求集位于 `Apipltform/.local/pr554-adaptive-20261205/`。把提示词边界和直接传请求字段的边界分别跑。按公开任务 ID 对齐 Athena 作业，核对选档 checkpoint、是否扩写及是否派发。记录成功查询的选定时长、具体画幅和产物可领取状态，或同时记录公开错误与 Athena 错误码。
3. PE 关闭时同时核对 Zeus 建单和 Athena 准入。2026-12-05 对 PR #554 的本地派发测试中，三种 OpenAPI 自动组合都可以带着 `enhancePrompt=false` 入队并传给 Athena；配套 Athena #889 的本地校验在自动档且 PE 关闭时拒绝。补跑回归时用当前实现重新确认实际拒绝发生在哪一层。[Zeus 派发测试](https://github.com/world-sim-dev/zeus/blob/d9b6cc5d6e12774da3025ab195a4c52d674f3ef4/modules/openapi/src/test/java/co/sandai/zeus/openapi/v2/generations/GenerationDispatchContractTest.java#L67-L72) · [Athena 准入](https://github.com/world-sim-dev/athena-admin/blob/dc99b25bcbf9589364e6aca3ba78804f4a4bce14/ApiService/validators/reference.py#L61-L80)
4. 模拟上游返回明确的规格错误时，Athena 应保留错误码、停止扩写和派发。模拟上游返回越界成功值时，应被 `auto_v2` schema 拒绝。线上 PE 对原文的实际选择以运行回执为准。[参考 PE 工作流测试](https://github.com/world-sim-dev/athena-admin/blob/dc99b25bcbf9589364e6aca3ba78804f4a4bce14/ApiService/tests/test_reference_workflow.py#L1245-L1283)

## 2026-12-05 Dev fake 回查

开放平台 V2 自动档的逐单回执和 PE 扩写见工作区 `Apipltform/.local/pr554-adaptive-20261205/`。自动选档成功覆盖六档画幅和 4–30 秒的取样。单边自动保留接口指定的固定维度。三种关闭 PE 的自动组合均在创建返回 202 后失败，固定规格关闭 PE 可成功。结构化边界参数在创建时返回 `400 / invalid_parameter`。文字中的严格越界要求受理后失败，公开错误为 `generation_failed`。台账用于回查已测语句、选档、PE 扩写、任务 ID、Trace ID 与临时权限清理记录。

## 2026-12-08 联调版本与历史回归

**Why:** Athena #912 的 [API 与预处理发布](https://github.com/world-sim-dev/athena-admin/actions/runs/47791262276) 曾成功。下一次 [Dev 全量发布](https://github.com/world-sim-dev/athena-admin/actions/runs/48021298601) 的预处理滚动更新超时，随后 [Dev API 单角色发布](https://github.com/world-sim-dev/athena-admin/actions/runs/48024167332) 成功。2026-12-08 回读 ACK 发现预处理也已在超时后滚动完成，两个角色均就绪，但实际镜像来自另一条分支且不含 #912。Zeus 有独立的 [Dev 四角色发布回执](https://github.com/world-sim-dev/zeus/actions/runs/48030793976)。PR 发布检查需与当前副本的实际版本一起核对。

**How to apply:** 分别检查两仓库同环境的最后一次发布与逐角色回执。按部署选择的镜像标签和 digest 回查源码提交，比较目标 PR 与已发布提交的祖先关系。Worker 滚动超时可能留下不同修订的副本，需读实际 Pod 镜像和 Ready 状态。准入版本对齐后再回读 `reference_pe_spec_active_key`、Stage 2 配置、目标模型 schema，核对 Zeus 冻结表的派发通道、索引和测试组织模型目录。

可先用历史成功任务回查三入口结果。固定档挑成片比例与请求不同的样本。自动档核对 Playground 原始输入、V2 与方舟的选档值及 V2 的成片实测字段。此次分页、单单回读和四入口用例表的指针为 `Apipltform/.local/pr554-pr912-dev-20261208/`。混合 Batch 对账分别检查自动行的预冻结与固定行的全额预扣。[Batch 计费与结果契约](https://github.com/world-sim-dev/zeus/blob/46644e3831c6d0fd6c683f519449309063b5b0dc/docs/openapi-v2-batches.md)

## 2026-12-08 四入口冒烟与错误码复查

**Why:** [Athena Dev 后续联合发布](https://github.com/world-sim-dev/athena-admin/actions/runs/48036773042) 在测试前完成 API 与预处理部署，发布提交 [`9c2a918b`](https://github.com/world-sim-dev/athena-admin/commit/9c2a918b4d538539de421babb8bd4827fa2946ee) 带有 `auto_v3` 两阶段实现。Dev fake 的自动时长在关闭 PE 后仍可交付，输出审核服务异常和选档拒单分别呈现不同终态。提示词只写与 2 秒参考视频等长时，开关 PE 均可返回 `user_duration_unsupported`。明确指定该素材为时长来源的复测曾返回 `material_duration_unsupported`，口径对请求表述及固定维度敏感。

**How to apply:** 回读原始请求与当前发布版本。用同一素材、相同画幅和固定 PE 开关分别调整提示词并重复验证，以判断拒单是否由 Stage 1 对时长来源的分类产生。通过 Zeus Admin 的 `holdState`、`holdCloseReason`、`holdCredits` 和 `dueCredits` 以及用量 CSV 对账。遇到审核失败，分开记录公开失败码、实际输出审核和退款净额。合成素材、逐单 Trace 及本轮证据见工作区 `Apipltform/.local/pr554-pr912-dev-20261208/`。

## 2026-12-08 自动规格的 PE 配对验证

**Why:** 在同一条提示词、种子和入口下只切换 PE，可验证选档是否依赖增强。Dev fake 的时长单独自动用例中，提示词指定 8 秒、9:16 而请求固定 4:3，开、关 PE 都交付 8 秒、4:3。提示词指定 12 秒、1:1 而请求固定 21:9，开、关 PE 都交付 12 秒、21:9。相同 4 秒、4:3 的 V2 对照中，双自动在开、关 PE 时均到达输出审核错误，时长单独自动的两条都成功。

**How to apply:** 保持提示词、种子、入口、材料和目标值相同，把双自动、仅时长自动和仅画幅自动分别在开关 PE 下配对，再单独测提示词与固定请求维度冲突。用审核记录的 Athena Job ID 定位 Stage 1 的 `reference spec resolved`，核对日志的 `duration` 与 `aspect_ratio`。审核异常时，公开 GET 可能缺少选档；保留失败阶段，按 Job 另查。验真实成片时用 `ffprobe` 同时检查容器时长、像素宽高和显示画幅。Dev fake 实测固定样本为 720×480、5.375 秒，显示画幅可为 16:9。配对测试回执见 `Apipltform/.local/pr554-pr912-dev-20261208-specs/`。

## 2026-12-09 回核 Zeus 自动档配置契约

**Why:** 2026-12-08 Dev M1 配了默认 design 和长提示词 minimal 规则。双自动、仅时长自动、仅画幅自动的关 PE 用例实际都以 none 进入 Athena Stage 1，长提示词同样如此。纯文本与参考生的 adaptive 在下游都成为 auto。M1 同时配置了 4–15 秒的固定区间和 -1，固定 8 秒与自动时长都受理。Admin 对仅有 -1、没有固定区间或正时长档位的配置返回 HTTP 400。

**How to apply:** 从 [模式合并](https://github.com/world-sim-dev/zeus/blob/46644e3831c6d0fd6c683f519449309063b5b0dc/modules/domain/src/main/java/co/sandai/zeus/domain/modelconfig/ModelOptionResolver.java#L102-L119) 和 [派发 DTO](https://github.com/world-sim-dev/zeus/blob/46644e3831c6d0fd6c683f519449309063b5b0dc/modules/infra/src/main/java/co/sandai/zeus/infra/infer/dto/InferPipelineDTO.java#L40-L43) 确认实际下发值。按 [变体选择](https://github.com/world-sim-dev/zeus/blob/46644e3831c6d0fd6c683f519449309063b5b0dc/modules/domain/src/main/java/co/sandai/zeus/domain/modelconfig/ModelVariant.java#L31-L48) 和 [Admin 配置校验](https://github.com/world-sim-dev/zeus/blob/46644e3831c6d0fd6c683f519449309063b5b0dc/modules/domain/src/main/java/co/sandai/zeus/domain/modelconfig/ModelConfigValidator.java#L162-L188) 回查同一变体的离散档和固定区间。开放 -1 时保留原本可选的正时长，或显式配回目标区间。证据在工作区 `.local/magi-artifact-dev-20261208/`，对应 A02、A04、A06、A07、A12、E06 和 F01。
