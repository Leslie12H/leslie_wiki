---
name: sandai-platform-content-review-unavailable
type: pitfall
created: 2026-11-26
updated: 2026-12-24
tags: [sandai, openapi, athena, moderation, aliyun-green]
links: [sandai-api-platform-development-entrypoints, sandai-inference-concurrency-dashboard-entrypoints]
---

# 开放平台内容审核不可用的查证方法

**Why** 2026-11-26 排查 `Content safety review is unavailable.` 时，Zeus 共享日志库的文本命中主要来自 VidMuse 接口回读，开放平台失败则可以在任务终态和 Athena 审核决策中回查。同一句提示覆盖不同的审核阶段、素材类型及供应商错误。输入参考视频送审失败会在模型开跑前结束任务。

**How to apply** 用生产管理后台的国内和美国任务列表分页取 `Fail`、`moderationStatus=FAIL` 状态，包含软删记录。按任务 ID 去重，筛出首次审核 `MODERATION_INPUT_ERROR` 和 `MODERATION_OUTPUT_ERROR`，保留建单时间向前的缓冲。用 Athena 的 `jobs.request_id` 对应平台任务 ID，点查 `job_moderation.job_id`，并按 Athena 审核终态确定发生时刻。核对审核 `error`、`service_unavailable`、项目、`failed_item`、素材 `kind`、`last_error` 和重试次数。可用同一 Job ID 查 `services.moderation` 的 `moderation stage decided` 事件。按受影响任务计数，供应商重试和客户端重复回读分别查证。

Zeus 对外提示和失败码沿 [AthenaModerationProjection](https://github.com/world-sim-dev/zeus/blob/dev/modules/domain/src/main/java/co/sandai/zeus/domain/task/dispatch/AthenaModerationProjection.java) 与 [GenerationQueryService](https://github.com/world-sim-dev/zeus/blob/dev/modules/openapi/src/main/java/co/sandai/zeus/openapi/v2/generations/GenerationQueryService.java) 回查。Athena 按 [审核流程](https://github.com/world-sim-dev/athena-admin/blob/main/ApiService/services/moderation.py) 和 [Green 客户端](https://github.com/world-sim-dev/athena-admin/blob/main/ApiService/clients/green.py) 确认操作名，再到相应的供应商 API 解释返回码。`VideoModeration` 的业务返回码 `480` 对应检测并发路数超限。核对实配额度和共享范围时，需要供应商账号、区域、Service Code 及配额侧证据。[阿里云视频文件审核增强版](https://www.alibabacloud.com/help/zh/content-moderation/latest/video-moderation-enhanced-api#code说明)


## 审核项目有 `480` 时按最终审核决策归类

**Why** 2026-11-26 上海生产有三笔成片审核的 `final_video` 保留 `last_error=green_code_480`，最终审核记录为 `rejected`、`content_policy_violation`，原因是 `riskLevel=high`。项目的最近一次错误字段和最终决策可以同时存在。

**How to apply** 用 `jobs.state` 的失败阶段和错误码对齐 `job_moderation.status`、`failure_code` 与失败项目的 `status`、`reason`。按决策归类，把 `last_error` 记为送审过程的错误。重试次数按同一 Job 的重试事件逐笔查，具体画面或语音的命中标签按[阿里云成片审核回执](../refs/aliyun-output-moderation-receipts.md)查。

## 同窗核对创建错误和失败终态

**Why** 2026-12-01 对照创建接口与 Athena 已建单失败。所查失败行缺 `completed_at`，只按该列取窗口会漏计。入口请求、对象操作、作业终态各有分母。

**How to apply** 固定同窗，用 Zeus 请求 ID 统计入口错误并确认有无建单。Athena 优先用终态事件定时。缺事件且确认失败行没有 `completed_at` 时，使用 `updated_at` 作为近似，并与 Zeus 公开终态对账。沿 `failed_stage`、`failed_item`、审核项 `kind` 和 `inference_group` 核对阶段、触发素材、实际执行组。失败单携带素材不等于该素材触发失败。用同窗 OSS 访问日志的成功请求验证日志覆盖。

## 生成任务审核与独立上传审核的边界

**Why:** 2026-12-04 上海和美西生产均运行 Zeus `488a41b`。在 Athena 各抽 250 个开放平台 Job，全部带审核策略和审核记录，两区均有提示词实际审核和成片拒绝。国内样本也出现带 `input_text`、`input_image`、`output_image` 豁免的任务，该组样本仍有成片拒绝。审核阶段启用和单项免审可同时存在。独立 `POST /v1/assets` 仍由 Zeus 同步审图片预览与视频封面。原生 v2 可以复用满足同服务、同规则及当前 URN 条件的已审图片。Playground 的原始二进制素材上传由独立处理器接收，随生成任务进入 Athena 审核。 [生成准入与免审范围](https://github.com/world-sim-dev/zeus/blob/488a41b94b395556afaf11f0b131b1125343929f/modules/domain/src/main/java/co/sandai/zeus/domain/platform/generation/MagiGenerationAdmission.java#L53-L108) · [素材上传及审核复用](https://github.com/world-sim-dev/zeus/blob/488a41b94b395556afaf11f0b131b1125343929f/docs/openapi-v2-generations.md#L29-L35)

**How to apply:** 在 Prometheus 对齐生产镜像 SHA。在 Zeus SLS 按三个生成入口取已受理任务 ID，再按 Athena `jobs.request_id` 关联 `job_moderation.job_id`，对读 `jobs.options.extra.moderation.skip_scopes`、阶段 `enabled`、`items/prompt`、`items/final_video` 的状态。只有进入输出审核的 Job 才有输出记录。输入豁免范围、输出豁免范围和审核供应商降级各看实际记录。独立素材上传核对其路由处理器和线上的对应镜像。只读回执见 API 工作区 `.local/openapi-moderation-runtime-20261204.json` 和 `.local/openapi-moderation-detail-20261204.json`。

## 2026-12-08 旧后处理 Worker 校验 auto 失败

**Why:** Dev 自动画幅用例全部通过 Stage 1 选档，输出审核在发起供应商请求前失败。后续 auto_v3 发布覆盖 ApiService 和 PreprocessWorker，后处理 Worker 仍在旧版。后处理读取原始 `job.options` 时，旧校验器将 `aspectRatio="auto"` 按冒号拆为两个值，抛出 `ValidationError`，并以 `internal_ValidationError` 归为公开的 `service_unavailable`。固定画幅的时长自动对照可以通过。

**How to apply:** 按 Job ID 结合输出审核账本和 Dev 后处理 Pod 日志查 `moderation execution failed`。账本只有输入审核条目、没有 `final_video`，且伴随 `polls=0` 时，优先查审核任务初始化与参数反序列化。分别检查 ApiService、PreprocessWorker 和 PostprocessWorker 的实际镜像，确认各自兼容任务保存的参数。用 Dev SLS 的 `reference spec resolved` 单独核对规格。原始堆栈与配对数据见工作区 `.local/pr554-pr912-dev-20261208-specs/moderation-rca/`。[旧 Options 校验器](https://github.com/world-sim-dev/athena-admin/blob/83a6be9bb9cb93667b072d1d101eb291652de437/ApiService/models/job.py#L148-L155) · [后续 Dev 发布范围](https://github.com/world-sim-dev/athena-admin/actions/runs/48036773042)

## 2026-12-08 Dev fake 审核抽样与自适应规格验收

**Why:** 修复版 PostprocessWorker 已运行后，部分 Dev fake 双自动任务进入阿里云输出审核并返回 `content_policy_violation`。Dev fake 有确定性的 Job ID 抽样逻辑。命中的 Job 会选择 `athena-dev-review.mp4` 作为送审产物。A01、A02 的 Athena 选档均为 6 秒、16:9。两条阿里云回执均记录画面高风险、`pornographic_adultContent_1002_lib` 命中 3 帧、语音无风险。冻结以 `MODERATION_OUTPUT_REJECT` 释放。此前旧 Worker 的 `service_unavailable` 来自参数反序列化，应依照各自审核账本确认。

**How to apply:** 先在当前 ACK Pod 核对运行镜像。用 Stage 1 日志验证规格，按 Athena Job ID 回查 fake 抽样条件和输出审核 `final_video`，再按供应商 TaskId 核对对应回执。对规格成功路径用同样参数追加正常交付对照，并保留原拒绝单作退款证据。真实尺寸、实测时长与选档字段要分别核对。逐项 Dev 记录在 API 开放平台工作区 `.local/magi-artifact-dev-20261208/`。[后处理修复发布](https://github.com/world-sim-dev/athena-admin/actions/runs/48051393880) · [Dev 抽样条件](https://github.com/world-sim-dev/athena-admin/blob/9c2a918b4d538539de421babb8bd4827fa2946ee/ApiService/services/job.py#L732-L742) · [测试片选择](https://github.com/world-sim-dev/athena-admin/blob/9c2a918b4d538539de421babb8bd4827fa2946ee/ApiExternal/providers/fake/__init__.py#L79-L83)

## 素材上传的预览审核

**Why:** 2026-12-10 在美国生产用 POST /v1/assets 上传一个扩展名为 .mp4 的可解码 QuickTime 录像。Zeus 日志将素材识别为 MOV，并在 MODERATION 阶段记录 ModerationException。客户端收到 HTTP 503 / 00006，响应无 Asset ID。日志中的内部素材 ID 用同组织 API Key 查询返回 HTTP 404 / 00005。视频预览审核失败可以发生在素材 ID 分配之后、写入素材记录之前。审核供应商的具体错误仍未知。

**How to apply:** 保留原文件并用 ffprobe 检查实际封装，记录地区、请求时间、Request ID、Trace ID 和业务码。按准确标识查区域 Zeus 的 /app/logs/zeus-digest.log，核对 route、mediaType、stage、errorType 和内部 assetId。日志给出内部 ID 时，可用同一组织的 Key 调用 GET /v1/assets/{id} 复核可访问性。若需判断容器是否影响预览，按实际镜像回看预览审核分支，再用受控的同画面、同编码换封装样本对照。单次 503 可定位该请求的失败阶段，供应商或容器根因需要相应证据。[视频上传预览审核实现](https://github.com/world-sim-dev/zeus/blob/90ce58dd95bb4dcabec9f0909976e68474d6d35d/modules/openapi/src/main/java/co/sandai/zeus/openapi/v1/asset/MagiAssetUpload.java#L59-L74) · [素材读回接口](https://platform.sand.ai/docs/get-asset/)

## 输入文本审核限流

**Why**　2026-12-21 海外 MAGI-2 个案中，外部看到 InternalServiceError，任务在模型开跑前已因输入文本审核限流而终止。一个任务可包含多个文本审核项，不能由建单 RPM 直接推出审核 QPS。

**How to apply**　在 [Grafana](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/explore) 按 request_id 点查生产 jobs，核对 failed_stage 为 input_moderation，联查 job_moderation 的 error 与 service_unavailable，再核对 input_review.items 对象各项的 kind 和 last_error。文本项 green_throttled 可定位上游限流。按任务去重，区分项目建单量和单组织入口 RPM。低流量窗口未再出现同类失败不能证明目标峰值已经实测。

## 灰度上传与生成审核交叉验证

**Why** 2026-12-24 国内 Staging 验收发现，同一素材可能在切换供应商后上传失败，但已上传的素材仍能通过生成任务的输入与输出审核。只查 Athena Job 会漏掉建单前错误，上传返回 503 也可能留下图片记录。

**How to apply** 在专属测试账号按默认、灰度、撤销分别上传相同图片和无声短片，记录名单变更与缓存等待时间。另在默认时上传，切换后复用素材 ID，回读每个输入槽和成片的审核状态。查 Zeus 的 MagiAssetUpload 与 AssetService，分清图片、视频首帧预审和完整视频审核。即使上传失败也应捕获 details.assetId，按原组织回读并清理。通过审核项的供应商与结果确认路由，不能仅凭网关错误码判断上游拒绝。

## 上传失败的 trace 和原始错误

**Why** 2026-12-24 核对 Zeus 4fe45805 时，图片预审异常会先保存素材再抛 ModerationException，摘要阶段可显示 ASSET_INSERT。视频首帧异常则在入库前抛出。只查摘要阶段或客户端请求号会误判为写库失败或遗漏日志。

**How to apply** 在所属环境限定时间和 Pod，先用 ShuMeiImageModerateExt 的调用起点找 trace，再按 trace 联查默认日志和摘要中的 bizExtraInfo，交叉核对请求号、素材、类型与错误。按 ModerationRetry.uploadPreview 的退避估算首轮时间，不能把两次方法进入计作两次上游签收。已授权时对自有图片按组织与素材 ID 点查 asset.moderation_detail 的 reason、errorCode 和 requestId 是否存在，包含软删行。只保留异常类别与供应商数字码。参考 [上传流程](https://github.com/world-sim-dev/zeus/blob/4fe45805d27e7f955423d7cd12291134dc893fe8/modules/openapi/src/main/java/co/sandai/zeus/openapi/v1/asset/MagiAssetUpload.java#L60-L78)。

**数美 9101 查证。** 2026-12-24 在国内 Staging 通过 DMS 回读失败图片，确认统一的 503 可以来自数美权限拒绝。按上述方法只取自有素材错误码，再对照[数美图片 V4 文档](https://help.ishumei.com/docs/tj/image/versionV4/asyncSingleCallback/developDoc/)区分 9101（无权限操作）、1901（限流）与 1911（下载失败）。核对调用方身份对应的图片产品、应用、事件及检测项授权，不凭代码默认值认定具体缺项。视频首帧未入库时，不能将图片错误码直接写成视频实测。
