---
name: sandai-api-platform-moderation-failure-census-entrypoints
type: reference
created: 2026-11-20
updated: 2026-12-12
tags: [sandai, api-platform, zeus, athena, moderation, aliyun, sls]
links: [sandai-api-platform-development-entrypoints, sandai-api-platform-aliyun-output-moderation-receipts]
---

# 开放平台审核失败全量取数入口

**Why:** Athena 审核日志服务于多个调用方。直接统计其拒绝行会把其他业务放进开放平台分母，单看平台阶段又会把明确拒绝和审核执行报错混在一起。

**How to apply:**

1. 先冻结绝对起止时间、时区和时间字段。对开放平台国内和海外生产分别查 Zeus SLS 的 `task_finished`，以 `stage=MODERATION` 为任务终态范围，并检查分页总数和重复任务。同步请求未建单的审核拒绝根据接口与阶段另外查证。
2. 从两区域 `task_submitted` 提取同一条日志里的平台 Task ID 和 Athena Job ID。上海 Athena 的 `inference-prod` 日志查 `moderation stage decided`，以原始结构字段区分 `rejected` 和 `error`。提交时间早于窗口的任务也可能在窗口内结束。报告两个来源的关联及剩余差异。平台建单 Request ID 以同一任务号对应的成功建单日志为准，核对 API、方舟兼容路由或 Playground 创建路由。派发、查询和终态日志各自的 Request ID 单独使用。
3. 日志只给文本标签时，按 [VidMuse 访问日志入口的审核段落](../../vidmuse/refs/access-log-entrypoints.md#画布提示词命中阿里云文本标签2026-11-19) 以 `job_moderation` 的审核项 DataId，或以实际送审精确分段、服务、决定时间对齐原回执。多次提交同一分段时，用 Athena 决定时间减 `duration_ms` 得到审核阶段起点，再用 Green 回执的原始 RequestTime 消除歧义。阿里云返回的 `riskWords`、`customizedWords` 和原始风险等级分别保留。媒体结果的供应商 Task ID 和平台建单 Request ID 各列保存。
4. 媒体优先用 Athena `http_response_started` 的结构化 `path` 提取 `/moderation/aliyun/callback/{job_id}/{review_id}`，其中 `review_id` 对应阿里云 DataId。一个 Job 可能有多个回调，逐个查看供应商结果，按审核阶段、对应素材和等级绑定拒绝项。媒体标签与语音命中词按供应商证据分别记录。
5. 源记录缺词、缺等级、尚未取得原件、审核执行报错各有不同含义。导出保留对应任务号和审查依据，默认只导出排查所需字段。明确要求导出原始 Prompt 时，从对应任务的授权内容接口读取并仅放入指定本地交付物。凭据、证件和签名素材链接按项目规则处理。Wiki 仅留取证指针。单独补审核通过的对照样本后再评估准确率。

- [Athena 审核编排](https://github.com/world-sim-dev/athena-admin/blob/main/ApiService/services/moderation.py) · [审核状态存储](https://github.com/world-sim-dev/athena-admin/blob/main/ApiService/models/moderation.py) · [Green 返回值归一化](https://github.com/world-sim-dev/athena-admin/blob/main/ApiService/clients/green.py) · [媒体原回执查证](aliyun-output-moderation-receipts.md)。
- 2026-11-20 两区域 96 小时只读核对的证据入口为 Apipltform 工作区 `.local/moderation-96h-20261120/`。

## 2026-11-20 审核通过的对照样本

先按平台 Task ID 对齐 Athena Job，读取 `moderation stage decided` 中的 `stage=input` 与 `status=passed`，再用实际送审文本、调用时间和服务名定位供应商回执。遇到提示词增强，按事件先后识别实际审核的版本。本次国内生产 Playground 的原文在增强前送审，回执为 `riskLevel=none` 且标签为空。用同名审核服务的拒绝样本核对时，共有词可以对应不同分类结果，原因以原回执字段和可观测的配置为准。只读证据见工作区 `.local/task-872481655980421/`。

## 2026-11-20 预发与生产同窗核对

四个站点从两套 [生产](https://zeus-admin.sandaii.cn/) 和 [预发](https://zeus-admin-dev.sandaii.cn/) 管理台的 `/admin/api/v1/sites` 分别发现。香港的 `co_sandai_zeus_dev` 日志库同时收集部分开发和国内预发日志，按 Pod 中的环境以及管理台任务归属区分。预发调用也可进入上海 `inference-prod`，推理日志库名称不能证明调用环境。海外预发若未在香港终态日志出现，通过该站点的管理台任务分页独立确认。已建单审核失败的取数验收对齐四个站点任务 ID 集合、Zeus 终态、Athena 决定和建单 Request ID。

核对某个词是否确实命中时，直接读取供应商命中词字段。按送审分段哈希、审核阶段时间及供应商回执排重。相同请求窗口内有重复文本时，在共用候选的任务之间核对回执 ID 的唯一分配。对没有回调的同步图片审核，使用审核项索引、同素材对象路径和风险等级对应 Green 记录。只有明确授权需要原始 Prompt 时才从任务内容接口逐条拉取，汇总后回读工作簿验证多行文本与标识符。

- 2026-11-20 四站点的任务清点与只读回执证据指针见 Apipltform 工作区 `.local/moderation-expanded-20261120/`。

## 2026-11-20 Beta 与国内生产的文本审核配置对照

环境和入口不同的任务可能共用同一 Athena 审核部署。先按 Job ID 查审核决定所在的 Pod 和镜像，再把发布镜像对应到精确提交。此次 Beta 改稿和国内生产对照任务在同一 Pod 上调用同一 Green 文本服务。该版本按返回的文本标签决定是否拦截，单个 Job 的审核服务覆盖项适用于图片和视频。结合跨环境原回执可区分供应商标签差异与平台决定差异。供应商内部模型和规则版本需以供应商证据核实。工作区证据入口为 `.local/magi2-green-config-compare-20261120/`。[预处理发布](https://github.com/world-sim-dev/athena-admin/actions/runs/44480415355) · [文本服务选择](https://github.com/world-sim-dev/athena-admin/blob/9c633829fb3a479708dbc8247f293ccd2ea52c66/ApiService/clients/green.py#L68-L79) · [标签判定](https://github.com/world-sim-dev/athena-admin/blob/9c633829fb3a479708dbc8247f293ccd2ea52c66/ApiService/clients/green.py#L137-L143)

## 2026-11-21 输入音频原件回查

以原建单 Request ID 和任务 ID 回读提交台账。保留请求里的参考音频类型与资产号，按去除文本项后的素材顺序对应 Athena 的 `inputs[n]`，槽位从 0 开始。对输入音频的 `sexual_sounds`，沿回调 DataId 核对 Green 的语音 Task ID 和风险等级。通过上传或下载校验哈希核对原始文件，内联场景可用同一文件复算当时请求体哈希。合成音频的误报复核可看生成脚本、文件哈希和实际解码。成片音轨开关与输入参考音频各自取证。

本次工作区入口为 `.local/moderation-expanded-20261120/input-audio-evidence.json`。素材生成代码见 `postman/load/magi2/scripts/build_multimodal_dataset.py` 的 `make_audio`。

工作簿的相对文件超链接依赖客户端与附件目录。用户反馈无法打开时，先对压缩包内的音频逐个校验 SHA-256 和完整解码，再交付原件内置的离线试听页。用浏览器验证播放时间推进和暂存原件引用。证据指针为工作区 `.local/moderation-expanded-20261120/build-audio-listener.py`。

## 2026-11-23 同稿多次送审与文本误判

**Why**　同一提示词的不同分段可同时取得不同风险标签。普通动作描述也可能被供应商标为成人内容。用户看到整单失败时，先定位 Athena 实际拒绝的分段，其他分段的风险标签随其原回执保存。

**How to apply**　无任务号时，以原稿独特短句查供应商回执，按完整分段指纹、服务、决定时间和标签匹配 Athena，再按 Job ID 反查 Zeus 派发。共享推理日志库不决定提交环境。词项需在原稿上下文和供应商命中字段分别核实。工作区 `.local/moderation-volcanic-20261123/` 保存本次脱敏回查入口。

## 2026-11-23 员工审核回执查询接入

**Why**　飞书工作台可以面向全员开放入口，每次查询仍需核对员工与具体任务的授权。中央管理台持有员工会话与审计上下文，区域 Zeus 根据站点 audience 和单操作 scope 验证委托。

**How to apply**　新增查询路由前先看 [区域鉴权与委托约定](https://github.com/world-sim-dev/zeus/blob/f04eae7afef28dd3941d9a2ff18ffffff0c52782/docs/admin-api.md) 及 [路由权限检查](https://github.com/world-sim-dev/zeus/blob/f04eae7afef28dd3941d9a2ff18ffffff0c52782/modules/admin/src/main/java/co/sandai/zeus/admin/security/AdminRoutePolicy.java)。区域校验要求凭证恰好有一个操作 scope。需要将凭证限定到具体任务时，将任务标识绑定到该操作的 scope，并核实另一任务和其他方法均拒绝。审核详情继续沿 [Green 归一化](https://github.com/world-sim-dev/athena-admin/blob/main/ApiService/clients/green.py) 回查，历史记录缺供应商回执时保留缺失状态。

员工入口选址时，可从 [InternalPortal 飞书登录](https://github.com/world-sim-dev/InternalPortal/blob/137ef51c88e14970a7ce12a8b475ebe9c00c87ae/server/app/api/auth/auth.py#L202) 和 [首次开户及默认角色](https://github.com/world-sim-dev/InternalPortal/blob/137ef51c88e14970a7ce12a8b475ebe9c00c87ae/server/app/service/feishu_login.py#L193) 回查。源码具备飞书登录与首次开户，线上应用范围和默认角色权限需要现场复核。用无 Zeus Admin 权限的普通员工账号验证入口，再用该账号的有授权和无授权任务验证查询边界。

## 2026-11-29 已知 Task ID 的提示词审核点查

**Why:** Zeus 管理台会话过期时，仍可通过既有的 Athena 只读数据源核对已建单任务的审核决定。一次单任务排查中，SLS 全文同时加 Job ID 和事件名返回空，改按结构化字段匹配后找到了拒绝事件。应用记录能确认标签，具体命中词需要原始回执的证据。

**How to apply:** 在 [Athena 单任务看板](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-job-detail) 的既有只读数据源按 `jobs.request_id` 精确查平台任务，并按 `job_id` 关联 `job_moderation`。核对项目、失败阶段、失败项及 `input_review.items` 的结果。在上海 `inference-prod` 的短窗口先按 `moderation stage decided` 检索，再用 SQL 精确匹配 `content` 的 `job_id`。同步文本送审使用审核项的 `review_id` 作为供应商 `dataId`，对应 [Athena 送审代码](https://github.com/world-sim-dev/athena-admin/blob/main/ApiService/services/moderation.py)。在 [Green 文本审核结果](https://yundun.console.aliyun.com/?p=cts#/textReview/resultQuery/cn-shanghai) 选择搜索类型 `DataId`，确认唯一结果的请求时间、服务和 DataId，再点「详情」读取「文本内容」与「返回结果」。回执的 `data.reason` 可能是 JSON 字符串，解析后核对 `riskTips`、`riskWords` 和 `customizedWords`。只有风险子类时，可以确认被标记的整段送审文本，段内具体触发点仍未知。

## 2026-11-30 Green 命中词跨语义边界

**Why:** 同一批国内开放平台任务均在生成前被拦截，重复送审的同一文本段触发成人内容标签，另一段触发地区争议标签。逐条读取原始回执后，`riskWords` 返回的命中字符串在上下文里分别是特效声描述和角色名与神情描述的交界。高风险标签可以确认供应商的审核决定；误判判断需要保留语境，并与供应商结论分开表述。

**How to apply:** 按任务 ID 查询 Athena，记录 `failed_item`（`prompt:<offset>` 的偏移从 0 开始）与对应的 Green DataId。用 SLS 校验拒绝阶段，再以每条 DataId 读取唯一原回执，对照 `data.reason` 中的 `riskTips`、`riskWords` 和同一送审段中的前后文字。即使多个任务的偏移和标签相同，也要用回执核对是否送审了相同文本。需要复核误判时，以 DataId、供应商 RequestId 和必要语境定位原件。

## 2026-12-01 参考图与成片的回执关联

**Why:** 同一风险标签可以来自参考图或生成后的视频截帧，平台终态可能只显示中高风险等级。批量排查按拒绝阶段和审核项关联供应商回执，确认画面或语音归属。

**How to apply:** 从 `job_moderation` 的失败项取审核记录的 `review_id`，同步图片送审使用它作为 DataId。在 [Green 图片审核结果](https://yundun.console.aliyun.com/?p=cts#/pictureReview/resultQuery/cn-shanghai) 选择 DataId，逐个核对记录唯一性、风险等级、标签和回执置信度。核对 `inputs[n]` 的顺序时按该 Job 的媒体审核项及类型解释，索引从 0 开始。成片优先按 `final_video` 的供应商 `task_id` 精确查 [Green 视频审核结果](https://yundun.console.aliyun.com/?p=cts#/videoReview/resultQuery/cn-shanghai)，再从「音画结果」核对命中截帧时间及语音状态。相同标签和分数不足以确认素材复用，具体素材身份以原对象或内容指纹为准。

成片的总览若显示语音风险，进入「音画结果 → 语音审核结果 → 查看」，核对时间戳、转写、细分标签及「命中关键词」。列表可能截断转写，点「展开更多」核对上下文。回执明确列出的关键词可以逐字归因，其他同时出现的词保留为上下文。

## 2026-12-03 工业防护装备命中作战服

**Why:** 成片回执的标签计数可以包含不同风险级别的截帧。一次作战服标签复核中，命中画面呈现带灯安全帽、防护面罩及反光条工作服，属于需要人工复核的工业防护装备疑似误判。

**How to apply:** 以供应商 TaskId 定位成片回执，在「音画结果 → 画面审核结果」逐帧核对标签、风险等级、时间戳和实际服装。总览风险以总览字段为准，逐帧结果保留各自等级，并对照语音状态。目视判断描述可见装备，具体模型特征和正式审核结论以供应商复核为准。[Athena 样例 Job](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-job-detail?var-job_id=8844845&from=1796263500000&to=1796263900000)

## 2026-12-05 审核素材 URL 的回填和可访问性

**Why:** 图片命中项在 Athena 和 Green 中可指向同一素材。已有的 OSS 签名链接即使未到期，也可能在签名密钥停用后返回 `403 InvalidAccessKeyId`。成片审核的截帧结果可以只返回命中秒数和标签。

**How to apply:** 按任务号、Athena Job 和审核项的 `reference` 对齐输入 URL，核对精确 Green DataId。将图片 URL 放入表格指定列。成片缺独立命中帧 URL 时，使用可确认身份的成片链接及已返回的命中秒数。用范围 GET 核验链接实际可打开，并保留返回 403 的证据。表格写入以原记录 ID 为准，先核对最新列和单选项，提交后回读字段。

先按审核 `reference` 关联同项目的 `public.artifacts`，再以解码后的对象路径验明素材身份。Zeus 管理台任务详情的「输入与输出」可以为参考素材刷新访问链接。写入复核表前检查签名有效期。2026-12-05 实测该入口签发的 `X-Amz-Expires=300`，适合当次校验。被拦截的成片可能在任务内容接口没有输出，需沿 Green 视频 TaskId 和 Athena 原始对象分别核对。OSS 控制台能显示桶名，精确文件列表仍需独立的 `oss:ListObjects` 授权。

获得原表附件归档授权后，可用刚签发的链接读取原始文件，校验响应类型、文件头及字节数，再通过 Base 原生附件接口按视图中的记录 ID 追加。附件列属于底层表，验收时需另查目标视图的可见字段。按回读的文件 token 下载并复算 SHA-256，确认表格内实际保存的文件与原件字节一致。若 Green 回执只有缩略图和原成片的旧地址，恢复成片需要对精确对象可用的读取身份。可见桶名或命中审核回执并不能证明有读取权限。

## 2026-12-05 按命中词定位原文上下文

**Why:** 文本审核回执的命中词可能跨越原始提示词的标点、角色标记或时间码。字段直接搜索会漏掉这类命中，也可能误选提示词另一段的同名词。

**How to apply:** 用精确任务号和审核项定位送审段，核对 `reference` 摘要及 Green DataId。先精确定位，再按繁简、标点和时间码建立可回映原文位置的规范化匹配，保留原文排版。用统一分词方法截取命中词前后的上下文。没有具体命中词时留空，供应商标签继续按回执记录。

## 2026-12-08 图片标签和成片语音跨词误匹配

**Why:** 在生产审核回执里，普通道具三视图可以被判为电视台标识，带安全帽及反光条的救援或工业防护服可以被判为作战服。成片语音的关键词也可跨越普通词的边界。仅看标签无法复核实际画面或语义。

**How to apply:** 按失败项的 Green DataId 打开图片原回执，等预览完整加载后再核对内容。图像标签未带区域坐标时，仅描述可见物体和标签，保留具体触发区域未知。成片按视频 TaskId 进入语音详情，从供应商返回的关键词定位到完整转写和时间窗，区分语音和画面审核决定。误判状态在供应商正式确认前保留为疑似。[网宿道具图样例](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-job-detail?var-job_id=11102331&from=1796695450000&to=1796695600000) · [巨日录服装样例](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-job-detail?var-job_id=10913586&from=1796655550000&to=1796655700000) · [巨日录语音样例](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-job-detail?var-job_id=10956055&from=1796662150000&to=1796662450000)

同日另有两个不同任务的提示词分段被判为涉性。两个 Green DataId 都回读成功，送审分段的 SHA-256 一致。一个回执命中词可以无视大小写回查到中文动词与英文角色名的交界，另一个词未以连续字面出现在送审段。复核时逐个保留回执原词和可定位上下文，无法定位的原词注明未知，避免把第一个词的语境套给同一回执里的其他词。[任务点查样例](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-job-detail?var-job_id=11128175&from=1796699600000&to=1796699750000)

回执的 `riskWords` 可用 `&` 记录组合命中，组合的两个词可以落在不同句法位置。也可能同时返回多个标签及一串词，其中含大小写变体。逐个定位原词在送审段中的语境，保留组合及标签原值。回执未给词与标签的逐一映射时，报告同段共现，并保留单词与具体标签的对应关系未知。[组合词样例](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-job-detail?var-job_id=11102784&from=1796695500000&to=1796695650000) · [多标签样例](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-job-detail?var-job_id=11148918&from=1796702900000&to=1796703050000)

图中文字命中「领导人姓名」时，先枚举当前任务所有已拒绝图片，任务的 `failed_item` 只指向主要失败项。逐个对照 Green DataId 的标签与原图姓名语境。若回执只有标签和分数，原图可疑同名仅作推断，具体 OCR 命中词及区域仍未知。文书只保留类型与必要的复核线索，避免保存或转贴个人证件号、联系电话及原图。[文书图点查样例](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-job-detail?var-job_id=11233910&from=1796716300000&to=1796716450000)

## 2026-12-09 独立参考音频的 Green 回执入口

**Why:** Athena 的输入音频中高风险拒绝可能只给总体风险等级，独立音频回执提供切片、转写和关键词。成片语音切片则沿视频 TaskId 回查。

**How to apply:** 从 Athena 失败音频项取供应商 `task_id` 和 `review_id`。进入 Green 的「机器审核增强版 → 语音审核 → 结果查询」，按 TaskId 精确查并用 DataId 对齐。点「详情」核对时间窗、转写和「片段返回参数」中的 `riskTips`、`riskWords`。返回的 `&` 组合按完整转写解释。素材编号先按 Athena 审核项排序，在相同类型内计数。[Green 语音审核结果](https://yundun.console.aliyun.com/?p=cts#/audioReview/resultQuery/cn-shanghai) · [Athena 参考音频案例](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-job-detail?var-job_id=11324926&from=1796727800000&to=1796727970000)

## 2026-12-09 古地图道具参考图命中中国地图

**Why:** 同一套道具画面可在不同任务占用不同参考图序号。回执的中国地图标签和置信度不足以确定具体地理边界或规则。

**How to apply:** 按每条任务的失败图位及 Green DataId 逐条对齐回执和预览，再比对道具画面。古地图卷轴案例中，回执能确认命中地图类标签；图片有地图轮廓，供应商未给触发区域，不能据此判定具体边界违规或误判。[古地图道具样例](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-job-detail?var-job_id=11709813&from=1796800400000&to=1796800550000)

## 2026-12-09 自定义词库联立词的任务计数

**Why:** 审核回执按送审片段记录。同一任务可能有多个拒绝段，也可能在同段命中多个联立词。供应商结果还可能混有直连验证记录。关键词出现在送审正文，只能用于找候选。

**How to apply:** 冻结北京时间范围，按角色词分页查 [Green 文本审核结果](https://yundun.console.aliyun.com/?p=cts#/textReview/resultQuery/cn-shanghai) 和可按转写检索的 [独立语音审核结果](https://yundun.console.aliyun.com/?p=cts#/audioReview/resultQuery/cn-shanghai)。用各关键词的返回总数、实际覆盖条数和去重计数检验分页。保留 `riskWords`、`customizedWords` 的原始分组，按规则表区分指定组合、其他联立词和仅角色名单词。同样的角色在正文出现但回执无相应命中时，排除在任务归因之外。依 Green DataId 关联 Athena 已拒绝项和任务内容审核终态；缺 DataId 时补核短时间窗与送审段 SHA-256。按平台 Task ID 去重，保留每词的多标签归属。未关联任务的回执按回执条数报告。独立语音全文查询的覆盖以该入口为准，成片音轨沿视频回执另外核对。

## 2026-12-09 开放平台审核关键词占比看板

**Why:** 生产 Athena 审核终态和审核项能提供任务关联键，但 2026-12-09 固定取数窗口的已拒绝项未保存关键词回执。直接用平台失败标签会把标签当成词。需要用 Green 原始回执匹配明确命中词，同时显示有词覆盖率。

**How to apply:** [Grafana 关键词占比](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/openapi-moderation-keyword-share/a17f694) 首版为两区生产生成任务固定快照，按 Athena 拒绝终态时间归窗。分母是同期去重的 `content_policy_violation` 任务，分子是同一词关联到的已拒任务，联立词保留整体。按 DataId 对齐提示词、图片和参考音频；视频以明确语音风险筛出候选并按 TaskId 分页回读语音切片。图片标签单独解释；多词命中允许比例合计超过 100%。首版发布经过脱敏的汇总词和计数，任务关联留在受控的取数阶段。首版验收逐个核对全部、国内和海外的总数、排序及覆盖率。

持续刷新需要由服务端使用授权身份读取 [Green GetScanResult](https://help.aliyun.com/zh/document_detail/3065341.html) 或从 Athena 审核客户端持久化必要回执。以稳定任务 ID、审核项和命中词幂等入库，跟踪供应商查询水位、分页覆盖和任务关联失败。关键词文本不要放进 Prometheus 标签。Grafana 查询只读汇总层。快照看板当前没有启用持续采集。

## 2026-12-09 按词查看送审原文

**Why:** 单看回执词无法判断语境或跨词匹配。对比同一审核回执的原文片段，才能进行误判初筛。

**How to apply:** 在 Grafana 关键词排行的「命中附近原文」查看所选入口、同一统计窗口内的一条脱敏样例及送审来源。按 Green DataId 对齐提示词和独立音频；视频语音按供应商 TaskId 和风险切片对齐。联立词优先选在同一回执原文定位到各词的记录，距离较远时保留各词附近片段。只有部分词可定位时标注部分命中词未定位；无法定位时显示状态。脱敏后再发布短片段，原始正文和任务关联明细留在受控取数阶段。样例用于初筛，做单案结论时继续核对当次回执及同一任务的其他审核项。

## 2026-12-09 原始成片上传失败的终态归因

**Why:** Athena 审核已通过的任务还可能在上传成片时失败。OSS 错误正文的 bucket acl 是通用提示，具体被拒动作和权限类型应从回执的 AccessDeniedDetail 中读取。

**How to apply:** 按平台任务号关联 Athena jobs 和 job_moderation，核对输入审核、失败项和 state.failed_reason。如写入 output_original.mp4 被拒，按 OSS RequestId 对齐 AuthAction、PolicyType、NoPermissionType。oss:PutObject 与 ImplicitDeny 组合指向该身份缺少覆盖本次写入的 Allow。生产任务所访问的目标桶、工作负载实际身份及资源组授权应各自回读，桶名用于定位。记录任务链接和请求号指针，错误正文中的诊断密文、凭据和用户素材留在访问受控的原系统。[Athena 样例](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-job-detail?var-job_id=11751860&from=1796805920000&to=1796806700000) · [阿里云 RAM 无权限排查](https://help.aliyun.com/zh/ram/support/how-to-troubleshoot-an-access-denied-error)

## 2026-12-12 时长措辞命中 regional 标签

**Why**　上海生产任务 `880281631804421` 对应 Athena Job `13063064`。输入文本审核拒绝 `prompt:1800`，供应商字段为 `regional`、`high`、`regional_Controversial`。Green 原词「续一秒」能精确定位于提示词中的「严格持续一秒」。该词在原文用于描述镜头持续时间，官方是否认定误判仍待确认。

**How to apply**　以失败项 `review_id` 查 Green 文本原回执，同时核对平台分段与送审文本的 SHA-256。2026-12-12 该条用 DataId 与短时间窗按标签查询各取得一个匹配，两种查询返回同一回执。对外转述仅保留必要短语、原始命中词与风险标签。 [Athena 作业详情](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-job-detail?var-job_id=13063064&from=1797048840000&to=1797049020000) · [Green 文本审核结果](https://yundun.console.aliyun.com/?p=cts#/textReview/resultQuery/cn-shanghai)
