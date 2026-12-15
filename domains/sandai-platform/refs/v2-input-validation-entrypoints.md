---
name: sandai-api-platform-v2-input-validation-entrypoints
type: reference
created: 2026-10-26
updated: 2026-12-15
tags: [sandai, openapi, v2, validation, testing, quota]
links: [sandai-api-platform-openapi-quota-entrypoints, sandai-api-platform-global-acceptance-20261026]
---

# v2 生成接口参数校验与 quota 权限查证入口

**Why:** 2026-10-26 用户要求调整 quota 复测，并指定 v2 创建/查询接口，检查非法参数与漏传是否正确报错。需区分普通登录、管理员配额写权限、同步拒绝和异步任务失败，避免把 202 或 HTTP 200 当作业务成功。

## 回查证据

- v2 参数专项：`/Users/leslie/Documents/ChatGPT/Apipltform/postman/reports/v2-validation-global-20261026/README.md`，相邻 `results*.json`、`cli*.redacted.txt`、`before*.json` 和 `after*.json` 为逐请求和费用原件。当前缺陷、任务、余额和覆盖范围只沿报告核验。
- 生成入口：项目 `postman/scripts/build_v2_validation.py`；运行集合：`global-v2-validation.postman_collection.json`，只读补查：`global-v2-validation-get.postman_collection.json`。发生意外 2xx 受理后停止 POST，后续只查原 taskId，不重发来复现。
- 只读补查在启动前强制检查集合所有 method 均为 GET，不能依赖集合名称或字符串替换推断只读；此次脚本误重复与修正沿专项报告查证。
- quota 调整准备、服务端权限预检和恢复范围：同项目 `postman/reports/quota-adjust-global-20261026/README.md`、`permission-preflight.json`。不能以资料查询 200 或浏览器已登录推断拥有 quota 管理权限。

## 源码入口与方法

源码根为工作区 `zeus/`，重新核对版本后查看：

- `modules/openapi/.../v2/generations/GenerationRequestDeserializer.java`：必填、类型、重复字段、parts、图片引用和任务 ID 的结构校验。
- `modules/openapi/.../v2/error/ApiErrors.java`、`ApiErrorResponse.java`：公开 code/message/details 与 HTTP 状态映射；参数报错应定位字段，不能透出内部堆栈。
- `modules/domain/.../modelconfig/ModelVariantSelector.java`：参数组合与模型能力选择；空约束列表是通配。检查配置约束和结构校验的职责，不能只查字符串非空就认定枚举值有效。
- `modules/domain/.../modelconfig/ModelOptionResolver.java`：请求选项覆盖配置选项；追踪非法值是否到达组装/入队，而不是只看 API 反序列化。
- `modules/api/.../admin/AdminOrganizationQuotaController.java`：超级管理员权限、按组织读写与 null 继承语义。组织身份不能从 userId 猜测，也不能将管理员自身组织当作原测试 Key 的组织。
- 如已在用户授权范围内创建独立临时 Key，`ApiKeyCreatedVo` 的创建回执含 orgId/userId，可用于解析目标归属；完整新 Key 不打印、不保存，随后删除并回读。不能为绕过 403 修改管理员白名单或改全局默认配置。

**How to apply:** 先校验既有凭据与目标域名，冻结调用前的任务数和余额。逐项检查漏传、null、错误类型、非法枚举、鉴权与对象 ID，保存精确 code/message/details。断言口径偏严与真实输入校验漏洞分开裁定；保留原始失败，不改写记录。发现 202 意外受理就只读追到终态及消费；配额无权限时保留原值，等待有权限的会话。

## 2026-11-03 余额不足与失败记录

**Why**

Staging 国内的 v2 创建请求曾返回 HTTP 400 `insufficient_credits`，同时在 `details.generation_id` 给出编号。用同一把 Key 查询该编号得到 HTTP 200，任务状态为 `failed`，错误码同为 `insufficient_credits`，且无产物。历史回执见 Codex 会话 `01a17716-5782-7573-be72-a6f73fd06b31` 中 2026-11-03 的 Staging 视频生成复测。

**How to apply**

复测时保留 POST 的 HTTP 状态、错误码及任务编号。若错误响应带编号，对同一环境和编号执行一次只读 GET，区分创建请求被拒、失败记录是否可查和任务是否受理执行。扣费或余额变化另查账本。代码回查入口为 Zeus 的 v2 `ApiErrors` 和 `/v2/generations/{id}` 查询路径，具体映射以当前部署验证为准。

## 2026-11-05 Dev 文本审核抽样

**Why**

题库的拒答标签与生成 API 的审核策略是两套判定。Dev v2 实测中，题库拒答样本同时出现了创建阶段的 `content_policy_violation` 和受理后生成成功。具体分类、行号、请求 ID 和任务终态见 2026-11-05 的「Dev 内容审核抽样」会话。一个被拦截的样本能证明该路径实际执行了拦截，题库标签差异是否属于漏拦需要按当前审核规则核实。

**How to apply**

固定 Dev 环境、已授权测试 Key 和模型，从文本题列按类别随机抽取正负对照，用工作表名和单元格位置回查样本。创建阶段以 `content_policy_violation` 与 `details.field` 定位输入拒绝，对响应中的每个任务编号执行只读 GET，分开记录创建回执、终态和产物。代码沿 Zeus 的 `OpenApiGenerationService`、`TaskInputModeration` 与 `ApiErrors` 核查审核、派发和错误映射。按当前部署核实具体策略与白名单，按账本核实费用。

## 2026-11-05 逐项审核记录与数美路由

**Why**

Zeus Dev 管理后台任务详情的总体审核状态 `PASS` 可覆盖逐项审核 `PASS` 和 `SKIPPED`。2026-11-05 复核年龄、职业与地域三个样本时，限定任务和组织的 Dev 只读查询显示，前两条的 `prompt` 均有逐项 `PASS` 和审核请求号，地域样本为 `REJECT` 且失败阶段为 `INPUT`。个案回执见同日「Dev 输入审核明细」会话。审核引擎给出通过和通过是否符合产品规则需要分别裁定。

**How to apply**

在香港 Dev 后台先用精确任务 ID 核对组织和总体状态。需要区分放行与豁免时，只读查对应 `task.moderation.inputTexts`，核对 `key`、`status`、`requestId` 和 `skipRule`，用被拦截样本对照。查询只取指定任务的审核投影，避免导出凭据或提示词原文。

[审核策略页](https://zeus-admin-dev.sandaii.cn/platform/moderation) 的「指定账号使用数美」按账号 ID 配置，页面注明覆盖本人及名下组织的后续 OpenAPI 请求。通过原任务的组织归属定位所有者，再按精确账号 ID 保存与回读。名单、默认供应商和豁免是独立配置。传播时限以页面为准，保存回读和新请求实际路由分开验收。

## 2026-11-05 数美路由复测

**Why**

账号名单回读只能验证配置已保存。2026-11-05 使用相同 Dev Key、模型、参数和五条题库文本复测，年龄、职业样本由放行变为输入拒绝，地域样本继续被拒，两条非拒答对照均完成。逐条任务和回执见同日数美复测会话，单批样本不代表供应商总体覆盖率。

**How to apply**

从 Dev OpenAPI 工作负载日志先用精确任务 ID 找 trace，再用同一 trace 核实 `ShuMei moderate text` 入口及结果日志。配置回读、时间相近的日志、逐任务 trace 关联和最终任务状态应分别保留。仅保留任务关联与供应商标识，避免导出原文和凭据。

## 2026-11-05 Dev 数美分层抽测

**Why**

五条同题复测证明了账号配置可改变实际审核结果。扩大覆盖时，预先锁定拒答和非拒答分层，才能分别看到拒答放行与正常输入误拦。2026-11-05 的 20 条样本在当前数美路由下均符合题库预期。每类仅抽一条，覆盖以抽样明细为准。

**How to apply**

先记录抽样种子、源文件哈希和工作表单元格，排除之前已用的样本及重复文本。按已知 Dev 限流分批发送，保留创建 trace，逐条匹配同一 trace 的数美审核入口、返回日志和任务编号，再与只读终态交叉核对。本次逐类结果、原始请求回执和 trace 截图见工作区 `.local/dev-shumei-20261105-20/`，以相邻 `README.md` 为入口。

## 2026-11-05 Base 拒答题导入

**Why**

审核用例表将文本内容与素材生成提示词分列。按表格字段直译可能将拒答题误放到素材生成提示词列，需要先核对现有文本用例和预期字段语义。

**How to apply**

目标入口为 [MAGI-2 用例表](https://j0yswlgboxz.feishu.cn/base/O4AQbFHynaaPMasxtGUcgrElnGd?table=tblatlQqvDrJNPrW&view=vewytkCwBB)。用 lark-cli 的用户身份解析链接，读取实时字段和现有记录，沿现有文本用例确认 `content` 承载测试文本、`expected` 复选框表达预期通过与否。字段会变，写入前重新核对。来源为题库拒答标签时，写入预期不过审不代表已实测拦截。

按源文本和目标表已有文本去重后随机抽样，批次、源行号及分类写入现有备注与测试点字段，保存随机种子和源文件哈希。新增回执按 record_id 集合回读，比对全部提交字段。2026-11-05 的 200 条导入证据见工作区 `.local/feishu-magi2-refusal-200-20261105/`。

## 2026-11-16 裸 URL 与模型输入角色的实测区分

**Why:** 参考图片 URL 去掉聊天里的 Markdown 包装后，地址格式正确仍可能遇到模型输入角色校验。通用 `invalid_parameter` 需要按回执的 `details` 定位字段。

**How to apply:** 固定生产区域、组织、端点和其余请求字段。实际发送原生 JSON 裸 URL 后，保留 HTTP、Request ID、`code/message/details`。若回执定位 `parts` 并写明模型不支持请求中的输入角色，结合实际参考项和本组织模型配置复核，避免把公网地址可访问性当作模型准入证据。此次固定请求与回执见 API 工作区 `.local/assets-v1-dual-production-20261116/cn-generation-raw-url.MUKiVT/`。

## 生产成片时长与整数秒显示

**Why:** 请求时长、视频流、MP4 容器和接口整数秒有各自的口径。整数秒显示相差一秒时，先核对文件的小数秒和帧数，再定位接口或播放器格式化。容器与视频流时长可因为音轨等媒体流的结束点不同而有差异。

- 2026-11-14 中美 Magi-2 生产冒烟的请求时长、`ffprobe` 视频流和容器时长、旧 Ark 返回值参见 `/Users/leslie/Documents/ChatGPT/Apipltform/docs/production-dual-region-smoke-20261114.md`。复查 Zeus [PR #496](https://github.com/world-sim-dev/zeus/pull/496) 及 `ArkGenerationController.addVideoSpecs`。该改动优先返回有效的整数任务时长，文件完整时长仍按原始输出核对。
- 2026-11-20 产品短片的 30 秒请求、原始 MP4 和精确时长交付脚本在 `/Users/leslie/Documents/ChatGPT/Apipltform/.local/magi2-product-shorts-20261120`。原片与交付片分别用 `ffprobe` 查 `format.duration`、各 `stream.duration`、平均帧率和帧数。精确 30 秒交付用尾帧补齐和音频补齐，保留原始文件。原片为何少出若干帧需要回查生成和输出的帧数计算，不能从整数显示反推。
- 2026-12-02，[国内原生 v2 契约](https://api.sandai.cn/openapi.json)与[海外原生 v2 契约](https://api.sand.ai/openapi.json)的 `GET /v2/generations/{id}` 响应均未声明时长。[国内方舟兼容文档](https://platform.sandai.cn/docs/ark-generations/)将成功响应的 `duration` 描述为成片实际时长向下取整到秒。[已部署 Zeus 的字段实现](https://github.com/world-sim-dev/zeus/blob/b3f8cd35e02f170b8f64b235851a3908a7e601ca/modules/openapi/src/main/java/co/sandai/zeus/openapi/compatible/ark/ArkGenerationController.java#L129-L149)优先取任务的有限正整数时长，再回退到视频资产的有限正数时长并截为整数秒，两者均不可用时省略该字段。核对实际成片秒数时，用 `ffprobe` 分别读取 MP4 的 `format.duration` 和视频流的 `stream.duration`。

## 2026-11-25 按组织选择 MAGI 内部模型

公开模型名相同的两次请求可以走不同的 Athena 内部模型。验收前核对目标环境各入口运行的 Zeus 版本，再沿候选 [PR #530](https://github.com/world-sim-dev/zeus/pull/530) 和[配置示例](https://github.com/world-sim-dev/zeus/blob/5447924cf6daa7af018a949cf5f8fd53c78cd747/docs/admin-api.md#模型配置与白名单)准备测试变体和专用名单。

固定请求参数、公开模型和变体，分别覆盖第一条命中、仅第二条命中、两条均命中、均未命中。保存每次的组织、任务 ID 和预期内部模型，按任务 ID 比较 `task.model` 或管理端原始 `model`。双命中核对第一条规则优先。改变名单后比较新任务与原任务的重试，核对新任务重新选模、原任务沿用建单值。[路由实现](https://github.com/world-sim-dev/zeus/blob/5447924cf6daa7af018a949cf5f8fd53c78cd747/modules/domain/src/main/java/co/sandai/zeus/domain/modelconfig/ModelConfigService.java) · [管理端字段测试](https://github.com/world-sim-dev/zeus/blob/5447924cf6daa7af018a949cf5f8fd53c78cd747/modules/admin/src/test/java/co/sandai/zeus/admin/task/AdminTaskQueryServiceTest.java)

2026-11-25 在 staging 验证时，已有模型的配置操作返回 `400 MODEL_CONFIG_INVALID`，原配置版本保持不变。改动共享模型前，先用当前版本的 [ModelConfigValidator](https://github.com/world-sim-dev/zeus/blob/5447924cf6daa7af018a949cf5f8fd53c78cd747/modules/domain/src/main/java/co/sandai/zeus/domain/modelconfig/ModelConfigValidator.java) 核对原始配置能否原样保存和启用。若原值无法恢复，可创建独立的 `dryRun` 测试模型，将 `accessPolicy` 设为 `ALLOWLIST`，仅给测试组织授予模型访问权。测试结束后停用专用模型并撤销测试组织的访问权。配置及管理端回执见 API 工作区 `.local/pr530-staging-acceptance-20261125/`。

首个 staging `dryRun` 任务成功，组织用量明细有非零记录。保留任务 ID，分别从任务详情核对内部模型和执行状态，再从所属组织的用量明细核对同一任务的计量。账单实扣需要另外核对账单或余额流水。

2026-11-25 staging-global 六个 `dryRun` 用例均取得任务的 `model` 和 Athena `jobId`。覆盖双名单初始为空、仅命中 B、同时命中 A 与 B、撤销 A、首个名单键类型错误且 B 命中、撤销全部成员。双命中取 A，撤销 A 后新任务取 B，键类型错误时新任务回到默认模型且 SLS 出现告警。同一任务重试沿用原模型的证据来自本地派发契约测试。任务回执与告警索引见 API 工作区 `.local/pr530-staging-acceptance-20261125/REPORT.md`。

#### Ark 提示词增强的模型默认值

**Why**　2026-11-27 核对 Ark 兼容接口时，JSON 字段 `enhance_prompt` 传 `null` 和省略字段都会交由模型配置决定。显式布尔值会覆盖该默认值。[Ark 入参用例](https://github.com/world-sim-dev/zeus/blob/0e755146c0d2bfc23e7e54a461c15682266d5007/modules/openapi/src/test/java/co/sandai/zeus/openapi/compatible/ark/ArkGenerationRequestTest.java#L42-L49) · [模型选项解析](https://github.com/world-sim-dev/zeus/blob/0e755146c0d2bfc23e7e54a461c15682266d5007/modules/domain/src/main/java/co/sandai/zeus/domain/modelconfig/ModelOptionResolver.java#L12-L39)

**How to apply**　在目标地区的控制台模型目录中按请求的模型名读取 `inputSchema.properties.enhancePrompt.default`。回查某一任务实际执行的提示词增强时，另按该任务的 Athena Job ID 对齐运行记录。[海外生产模型目录](https://platform.sand.ai/api/v1/platform/models) · [逐任务 PE 查证](openapi-task-config-dashboard.md)


#### 指定模型的临时准入与成片帧数查证

**Why**　2026-11-28 美国生产 `magi-2-1128` 冒烟中，测试组织的模型准入需要单独回读。生成成功后仍需对照请求秒数、Worker 编码帧数和原片时基，才能判断成片时长是否符合验收。逐次请求、临时开通与撤销、任务账本和媒体规格见 `Apipltform/.local/magi-2-1128-prod-smoke-20261128/REPORT.md`。

**How to apply**　按地区和精确模型名查生产模型目录、组织白名单及传播时间。保留授权前 API 回执。获准临时加白后按同一请求提交一次，用任务 ID 追踪 Zeus 派发、Athena Job、审核、下载和单笔扣费。用 `ffprobe` 将视频流帧数除以平均帧率，再与容器时长和 Worker 编码日志比对。撤销本次新增成员后独立回读成员状态。运行时部署、名单和定价以当次证据为准。


#### 参考图限额的 Zeus 和 Athena 配置

**Why**　2026-11-28 核查提升 `magi-2-1128` 单次参考图数量时，Zeus 入口共享限额与 Athena 参考 PE 的建单校验各自读取环境配置。接口放宽后，Athena 的单类上限和总上限仍分别生效。

**How to apply**　沿 Zeus 的 `GenerationInputLimits` 和生成接口实时 schema 核对 `reference.image.max-count`、音视频数量及 `maxParts()`。沿 Athena `validate_reference_request` 查 `REFERENCE_IMAGE_COUNT_LIMIT` 与 `REFERENCE_TOTAL_COUNT_LIMIT`，按可混用的媒体组合核对总量，并确认当前生产 API 和预处理进程实际加载的 ConfigMap。`20` 张图加一段参考媒体会使用 `21` 个素材名额，文本计入 Zeus 请求项数。配置传播后用实际参考 PE 路线验证数量边界和 Worker 成片。2026-11-28 线上 OpenAPI schema 可读，Athena 生产配置未直接回读，历史纯文本冒烟无法验证参考图边界。[Zeus 配置契约](https://github.com/world-sim-dev/zeus/blob/b9a13124e27232ef794ab8b66d5bbadb7845de47/docs/openapi-v2-generations.md#L37) · [Athena 配置变更](https://github.com/world-sim-dev/athena-admin/pull/836) · [Athena 建单校验](https://github.com/world-sim-dev/athena-admin/blob/1f110631751e7233a948e48cf960525afc38c7a7/ApiService/validators/reference.py#L60)

#### 美国生产模型变体改路由验收

**Why**　2026-11-29 美国生产更新 `magi-2-1128` 的 `athenaModel`。对外模型名沿用原名，纯文本和参考素材分别匹配各自的变体。需要同时确认配置读取、逐单实际路由和可交付成片。

**How to apply**　先从 Zeus Admin 核对目标地区、模型 revision 和变体 `sourceType`，按发生变动的变体各提交一条最小有效请求。参考图复用已有合成素材，并用同组织的 API Key 上传和引用。每条任务用 Zeus Admin 的内部 `model` 和派发日志中的 Athena Job ID 核对实际路由，再查 OpenAPI 终态、审核、下载和原片规格。权限回读和传播窗口见上方准入小节。配置、组织成员和结果以 `Apipltform/.local/magi-2-1128-prod-smoke-20261129/REPORT.md` 及相邻脱敏证据为准。 [海外 OpenAPI 契约](https://api.sand.ai/openapi.json)

## Athena 成片宽高与输出档位

**Why**　同一个分辨率档位可对应不同的像素宽高。Athena 的基础推理尺寸、超分尺寸和最终 MP4 尺寸也可能不同。生产公开接口和 Worker 的支持规格各有入口，使用当前契约核对是否对外开放。

**How to apply**　先看[国内原生文档](https://platform.sandai.cn/docs/api-reference/)与[海外原生文档](https://platform.sand.ai/docs/api-reference/)的公开档位，再沿 [Athena Gaga4 尺寸映射](https://github.com/world-sim-dev/athena/blob/main/athena/utils/aspect_ratio.py) 查基础、超分和最终尺寸。生产通过 [Athena 任务数据源](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-tasks?viewPanel=7) 用有限的完成时间窗读两区成功任务。按模型、地区、请求画幅和档位对照整条视频产物的宽高，只用一种整片产物按 Job 去重。带水印、移除音频的交付副本可另作对照。需要验证播放器显示比例或区分像素尺寸时，用 `ffprobe` 读取视频流的宽高、SAR 与 DAR。2026-12-04 的线上聚合查证入口见工作区 `.local/athena-resolution-20261204/recent.json`。

### Ark 查询返回的比例与分辨率

**Why**　Ark 的成功查询根据交付资产的像素短边生成 `resolution`。宽高约分后的值须在支持的画幅集合内才生成 `ratio`，交付资产的显示画幅元数据存在且资产 ID 匹配时可覆盖该值。某些生产画幅使用的像素尺寸与名义比例有小幅取整差异，导致无显示画幅元数据时省略 `ratio`。输出像素尺寸、创建时档位和 Ark 查询字段各有口径。

**How to apply**　按任务 ID 在 Zeus 只读回查 `task.aspect_ratio`、交付视频 ID、对应资产宽高及 `extra_infer_args.outputVideoMetadata`，再用 Athena `jobs.request_id` 对齐实际入参和产物宽高。依据当时生产 OpenAPI 镜像提交定位 [Ark 查询字段生成](https://github.com/world-sim-dev/zeus/blob/dev/modules/openapi/src/main/java/co/sandai/zeus/openapi/compatible/ark/ArkGenerationController.java) 与 [原生 v2 响应字段](https://github.com/world-sim-dev/zeus/blob/dev/modules/openapi/src/main/java/co/sandai/zeus/openapi/v2/generations/GenerationResponse.java)。原生 v2 和 Ark 的返回字段分别核查。能取得调用方原始 GET 回包时，以那份回包核实实际接口与字段。2026-12-04 的定向回查入口见工作区 `.local/three-task-ratio-20261204/`。

## 2026-12-10 按请求时长复算 Magi 推理和 E2E

**Why**　生成请求时长、产物元数据时长和执行耗时各有来源。以产物时长反选 15 秒请求会漏掉编码后时长偏离的成片。Athena 的 `options.duration` 是推理收到的归一化值，面向调用方复核原始入参时沿 Zeus 入参契约和任务记录查证。

**How to apply**　按 Athena `public.jobs.created_at` 索引分片检查国内和美西项目，筛 `options.duration`，从 `outputs` 的主视频 `meta.duration` 取产物时长。推理取 Worker 回报的 `state.dit_job_duration`，监控中的运行阶段另取 `completed_at - started_at`。按项目和 `jobs.request_id` 关联 Zeus 任务 ID，按 ID 还原创建时间并匹配对应地区 SLS 的首个 `task_finished result=success` 毫秒时间。用同一批成功任务聚合两个均值，核对缺失、重复和截止边界。美西全文索引不命中终态时，用短时间分片在 `content` 列中解析，检查每片查询完整和回包计数。工作区 `.local/latency-15s-20261210/` 保留该次查询与汇总。

### 同批任务的 PE 步骤计时

**Why**　`state.preprocess_duration` 覆盖审核、参考素材校验和提示词增强等整个前处理阶段。PE 处理耗时另用 `pp_prompt_enhancement` 执行函数的起止事件。参考 PE 函数内可能准备参考素材、执行多个模型调用或命中已有检查点，单次上游调用和整个步骤分别计时。

**How to apply**　沿 Athena `ApiService/preprocess.py` 的 `job_run_step` 复核日志起止。在上海 `inference-prod` 用 `job process_func start` 和 `job process_func run success` 提取应用时间。日志内列有其他预处理器，因此需确认活动 `pre_processor_id` 与任务记录中 `pp_prompt_enhancement` 的步骤 ID 一致。按 Athena Job ID、步骤 ID、Pod、PID 和线程关联同次执行，计算每个 Job 首次成功的步骤耗时。用 `options.promptEnhancement` 以及步骤状态核对开启、关闭、计时覆盖和重试。扫描分片以 SLS 的完整状态和明细计数验收，分片边界前后的事件一起配对。2026-12-10 的复算入口在工作区 `.local/latency-15s-20261210/pe/`。

### 输出审核和全链路耗时分布

**Why**　产物移交后会调度审核等后处理步骤，Athena 终态之后还有结果通知和公开状态落库。分布需要为各段固定起止，并用同一批任务对齐。

**How to apply**　首个后处理步骤的 `state.queued_at` 到 Athena `completed_at` 是 Athena 后处理区间。延伸到 Zeus 首次公开成功可纳入结果同步与公开。输出审核从 `job_moderation.output_review.started_at` 算到输出阶段已完成且通过时的 `updated_at`，按 Job ID 抽样和 SLS `moderation stage decided` 的 `duration_ms` 对账。全链路从 Zeus 建单开始，以 Athena 建单、Athena 开始运行、首个后处理入队为主界线。用单独配对的 PE 步骤起止，从 Athena 建单到开始运行的区间拆出 PE 和其余前处理及等待。PE 关闭在全样本阶段分布中贡献零秒，开启但缺起止的任务需要记录覆盖缺口。逐任务把时间段相加对账 E2E，审核作为后处理子项。各段分位数从各自样本分布计算，E2E 分位数从每个任务的总时长计算。2026-12-10 的复算入口见工作区 `.local/latency-15s-20261210/postprocess/` 和 `.local/latency-15s-20261210/e2e/`。

全链路瀑布将 `jobs.started_at` 至首个后处理入队命名为「Athena 执行至后处理入队」。撰写模型性能结论时，单独列出 Worker 的 `state.dit_job_duration`。前者包含执行链路到产物交接的时间，后者围绕 Worker 的模型流水线计时。逐 Job 保留两套计时的有符号差值，用于复核边界和异步回报影响。差值进入对账统计，E2E 瀑布继续使用原始阶段边界。2026-12-10 的差值分布与时序说明见工作区 `.local/latency-15s-20261210/e2e/summary.json`。

## 开放平台只读 pytest 扫描入口

2026-12-15：[sandai_test 迁移 PR](https://github.com/world-sim-dev/sandai_test/pull/89) 提供节点、分区计划与旧节点映射。仓库根的 pytest 默认发现服务于原有业务，Sisyphus 索引该套件时应从仓库根指定 `model_open_platform/tests`，避免把旧业务或离线 mock 收入计划。按 PR 版本的 `model_open_platform/nodeid-map.tsv` 对照节点，按 `model_open_platform/verification` 离线验证。计划与环境绑定以平台实际配置为准。
