---
name: sandai-organization-model-reference-image-limits
type: reference
created: 2026-12-02
updated: 2026-12-25
tags: [sandai-platform, zeus, openapi, reference-image, testing]
links: [sandai-api-platform-v2-input-validation-entrypoints, sandai-playground-account-generation-entrypoints]
---

# 按组织和模型核对参考图数量上限

**Why**　生成输入限制按调用组织和公开模型应用。公共契约描述环境默认值，当前账号的模型目录可用来核对控台看到的上限，原生 OpenAPI 的边界请求才直接验证该 Bearer 所属组织的受理行为。受理与 Athena 后续限制分开确认。

**How to apply**　沿 [Zeus PR #544](https://github.com/world-sim-dev/zeus/pull/544) 核对管理端的默认、覆盖和生效值，重点查看 `reference.image.maxCount`。按同一区域的登录 profile 确认组织，读取模型目录的对应素材计数，再用同组织 API Key 发送已知有效的合成素材边界请求。先测旧上限加一，一旦受理就按 Task ID 对齐 Athena Job 和原始参考图数量，再查终态。后台无权读取时，将线上生效值与配置是否已保存分别说明。用完临时 Key 后核对停用状态。

2026-12-02 的国内生产例证在 API 工作区 `.local/api-reference-image-policy-20261202/`，包含账号模型目录和原生创建接口的脱敏回执。

## 数量、单文件大小与成片分别验收

**Why**　同一模型的素材数量和单文件字节数是独立字段。模型感知的上传、通用上传、客户端前置校验及 Athena 审核有各自的输入条件。配置回读或建单成功只证明相应阶段可用。

**How to apply**　在有授权的测试组织读取完整 `overrides`，带 `expected` 更新单项，等待配置传播后以同一素材比较前后结果。大小验证选择位于旧、新上限之间的单张图，并并列验证带模型的上传和后续生成。在恢复点比对管理端覆盖和账号模型目录。输入审核失败时用 Athena 的失败素材位置与审核供应商回执核对。[图片审核接口文档](https://www.alibabacloud.com/help/zh/content-moderation/latest/image-review-enhanced-api)

- 2026-12-02 国内生产的数量边界、同一 PNG 的上传对照、两笔任务终态及回滚回执保存在 API 工作区 `.local/api-reference-image-policy-override-20261202/`。数量样本成功出片，数量与大小组合样本已入 Athena，超出原上限的参考图在输入审核阶段报错。

## 后端全字段与三入口测试

**Why**　字段逐项可生效与一组配置可一次保存是两个验收点。管理请求可能在审计阶段提前返回错误，路由回执和持久化回读需要一起判断。对已受理的请求，只有核对 Athena、审核和实际下载解码后才能判定交付。

**How to apply**　从当前配置枚举全部字段，对每个字段用只违反该项的合成请求并核对无任务 ID；同时尝试多字段保存、过期 expected、不合法时长区间、另一模型回读与恢复。每种入口提交少量有效请求，用 task ID 对齐 Athena 输入数量、成功终态及 MP4 完整解码。逐字段验证不能代替一次批量保存测试。

2026-12-02 国内生产结果、任务和可复现回执在 API 工作区 `.local/api-reference-image-policy-override-20261202/PR544-生产验收.md`。

## Green 业务码与管理端多字段保存

**Why**　输入审核回执可能只保存 Green 响应体的业务码。该码、HTTP 状态和内容风险结论各有含义。一次管理端保存可以为同一组织模型携带多个覆盖字段，审计依赖失败需与字段运行期校验区分。

**How to apply**　沿[图片审核增强版接口文档的 Code 说明](https://www.alibabacloud.com/help/zh/content-moderation/latest/image-review-enhanced-api#Code说明)对照业务码。2026-12-02 的大图样本超过文档列明的字节限制，但仅留存 `green_code_401`，查证时保留具体参数未知。对同组织模型的多字段保存，按请求 ID、同次 `overrides` 和读回差异判断是否写入，再对照逐字段验收回执。

## Athena 参考 PE 上限与关闭 PE 的测试口径

**Why**　Zeus 的组织模型覆盖和 Athena 的参考 PE 准入是两层控制。Athena 的数量校验只在命中参考 PE 路由且开启增强时执行。2026-12-02 的 20 图出片用例关闭了 PE，因此不能证明参考 PE 的上限。

**How to apply**　用上海生产 `inference-prod` 的 API 和前处理镜像核对源码版本，再在 [ACK 配置项详情](https://cs.console.aliyun.com/#/next/clusters/c9838d6fa878b43c59a6d37586f0c0747/configmaps/inference-prod/inference-api-service-config-v2?region=cn-shanghai&ns=inference-prod) 查 `REFERENCE_*_COUNT_LIMIT`。2026-12-02 查询到的镜像仍是 `prod-all-20261130-150241`，配置项未发现这四个字段的覆盖，按[生产版本默认值](https://github.com/world-sim-dev/athena-admin/blob/713aefcd4abb79fef77fafe0f9214ceb5b63628b/ApiService/config.py#L97-L101)及[参考 PE 校验入口](https://github.com/world-sim-dev/athena-admin/blob/713aefcd4abb79fef77fafe0f9214ceb5b63628b/ApiService/validators/reference.py#L60-L93)判断。新版默认值及版本变化回查 [Athena PR #894](https://github.com/world-sim-dev/athena-admin/pull/894)，合入并不等于现网生效。

## 用默认 PE 请求验证组织提额

**Why**　在线推理执行器的容量和参考 PE 的创建校验分别生效。只观察推理完成的参考数无法判断是否经过参考 PE。

**How to apply**　核对 [生产模型目录](https://platform.sandai.cn/api/v1/platform/models)的 `enhancePrompt.default`，并按任务读 `jobs.options.promptEnhancement`、增强类型和参考准备状态。2026-12-02 模型目录显示 `magi-2` 默认启用 PE，已知 20 图成功样本实际是 `promptEnhancement=false`。如果承诺组织额度适用于默认调用，需覆盖开启且命中参考 PE 路由的端到端样本；该层变动从 [#894](https://github.com/world-sim-dev/athena-admin/pull/894) 回查 ConfigMap 支持与发布方式。

## 上海生产 20 参考图开启 PE 与批量保存复测

**Why**　组织提额是否能到达最终产物，需要验证参考 PE、推理、审核和交付。管理端多字段保存曾在操作审计阶段返回 HTTP 503，需要用同组字段复测写入与模型目录传播。

**How to apply**　在指定测试组织读取完整基线，带 `expected` 写入覆盖。提交 `enhancePrompt=true` 的 20 个不同参考图，按 Job 核对参考准备状态、推理结果和审核终态，完整解码交付 MP4。批量保存分别用全部 13 项、视频 5 项、音频 5 项单次提交，每组独立核对后台 GET、账号模型目录、恢复后的两个读回。当前 PE 上限以 ACK ConfigMap 的 `REFERENCE_*_COUNT_LIMIT` 和实际边界测试为准。 [ACK 配置项详情](https://cs.console.aliyun.com/#/next/clusters/c9838d6fa878b43c59a6d37586f0c0747/configmaps/inference-prod/inference-api-service-config-v2?region=cn-shanghai&ns=inference-prod)

2026-12-02 上海生产，任务 `876824865377541` 的 20 张参考图完成 PE、推理、审核及 MP4 解码。三组批量保存均 HTTP 200，管理端与账号模型目录逐项一致，测试覆盖恢复。执行和恢复回执位于 API 工作区 `.local/api-reference-image-pe-retest-20261202/`。 [Athena Job 8517581](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-job-detail?var-job_id=8517581)

## 组合输入在建单时返回 422

**Why**　组织目录放行单类素材后，参考 PE 还会依次检查每种素材和总数。Zeus 受理后可能在提交阶段失败，此时缺少 Job ID，不能按 GPU 失败归因。

**How to apply**　按任务详情逐个比对素材 ID 和引用角色。用 Zeus 的 task_finished SUBMISSION 派发 trace 对齐上海 inference-prod 的 HTTP 建单记录，核对命中镜像的[校验顺序](https://github.com/world-sim-dev/athena-admin/blob/a6c46d14/ApiService/validators/reference.py#L118-L125)和 ACK 的 inference-api-service-config-v2 中 REFERENCE_*_COUNT_LIMIT。缺少 422 正文时将超限推断与响应状态分开记录。2026-12-24 上海组合验收见本机 ~/Documents/ChatGPT/sh-magi25-1224/extreme50/evidence.md。

## 参考视频占用增强服务的图片额度

**Why**　通过参考 PE 建单校验后，上游增强服务还会限制每条消息的图片数。[Gaga4ReferenceEnhanceProvider](https://github.com/world-sim-dev/athena-admin/blob/a6c46d14/ApiService/prompt_enhancement/enhance_v2/providers/gaga4_reference_enhance.py#L150-L197) 将普通参考图和视频抽帧网格都组装为 image_url。参考图已用满时，一段视频也可能触发上游图片数超限。

**How to apply**　沿 task_submitted 的 Job ID 核对 pp_moderation、pp_reference_media_validation 和 pp_prompt_enhancement。将增强步骤的错误正文与部署镜像代码对照，区分 503 中的数量错误与临时服务故障。未取得上游请求体时不要将估算网格数当实测。2026-12-24 同参数复验见本机 ~/Documents/ChatGPT/sh-magi25-1224/extreme50/repeat2259/evidence.md。

## 增强重试后如何确认实际供应商

**Why**　Athena 的增强步骤重试与 Model Service 单次调用内的候选轮换分属两层。成功调用的 attempts 不能代表整个增强过程的尝试次数。

**How to apply**　按 Job 核对上海 inference-prod 的 PE model response received、reference PE output accepted 及 Worker 实际提示词。用 model_request_id 对齐美西 prod-model-service 的 requestId，再沿 attempt 配对 provider、seq 和终态。失败日志没有对应请求标识时，仅凭同模型同错误和时刻相邻无法判断是否换供应商。2026-12-24 复核见本机 ~/Documents/ChatGPT/sh-magi25-1224/extreme50/pe-routing.md。

## 供应商图片数量错误被包装成可重试错误

**Why**　供应商 HTTP 400 的 invalid_request_error 可能在 Model Service 分类为 provider_error，候选耗尽后 Athena 看到 HTTP 503。重试成功仅证明后一次调用可用，不能据此推断已切换供应商或自动减图。

**How to apply**　将 prod-model-service 的 attempt started 与 attempt failed 用同一 attempt 对齐，分别读 provider 和 httpStatus、payload、class；再沿 requestId 分开统计 call 与候选。核对[预处理重试](https://github.com/world-sim-dev/athena-admin/blob/a6c46d14/ApiService/preprocess.py#L420-L482)、[素材检查点复用](https://github.com/world-sim-dev/athena-admin/blob/a6c46d14/ApiService/preprocessors/reference_prompt.py#L647-L669)。有调用记录权限时比较 provider_request 的图像项数及协议，勿保留签名 URL。2026-12-24 至 2026-12-25 的对照见本机 ~/Documents/ChatGPT/sh-magi25-1224/extreme50/rerun2354/evidence.md。
