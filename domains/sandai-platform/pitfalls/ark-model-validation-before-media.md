---
name: sandai-ark-model-validation-before-media
type: pitfall
created: 2026-12-09
updated: 2026-12-09
tags: [sandai-platform, openapi, ark, model-config, sls]
links: [sandai-ark-client-disconnect-503, sandai-ark-reference-image-url-503]
---

# 方舟在模型参数校验返回 400 时，外链下载尚未验证

**Why**　2026-12-09 北京时间 11:04:36，国内生产的单次方舟兼容创建使用 `magi-2`、5 秒、720p、16:9 和一条公网参考视频。客户端与上海 ALB 均记录 HTTP 400。Zeus 对应 Request ID `129e804dbbea428eab707acc7922801f`，`stage=MODEL`、`errorCode=BATCH_ITEM_LIMIT`，没有任务 ID。前一日已定位的生产版本源码先匹配模型规格，再进入素材准备。在该版本里，`BATCH_ITEM_LIMIT` 和 `INVALID_PARAMETER` 共用 `invalid_parameter`，指标按枚举顺序反查，通用参数错误也可显示为 `BATCH_ITEM_LIMIT`。这条单任务请求的具体被拒字段未从响应体取到。 [模型解析和素材准备顺序](https://github.com/world-sim-dev/zeus/blob/35323ab2ccdca9fd79d75ea4b1d60aa9cb8069dc/modules/domain/src/main/java/co/sandai/zeus/domain/platform/generation/OpenApiGenerationService.java#L92-L153) · [指标反查](https://github.com/world-sim-dev/zeus/blob/35323ab2ccdca9fd79d75ea4b1d60aa9cb8069dc/modules/generation-api/src/main/java/co/sandai/zeus/openapi/v2/error/ApiErrors.java#L35-L43) · [公开错误码映射](https://github.com/world-sim-dev/zeus/blob/35323ab2ccdca9fd79d75ea4b1d60aa9cb8069dc/modules/generation-api/src/main/java/co/sandai/zeus/openapi/v2/error/ApiErrorCode.java#L35-L41)

**How to apply**　做外链复测前，在对应生产地区的 Zeus Admin 核对模型允许的输入类型、分辨率、时长和画幅组合。保留方舟响应的 `error.param` 与 `X-Request-Id`，在上海 Zeus SLS 按请求 ID 查 `stage`、`errorCode` 和任务 ID。用阶段判断是否到达下载，再对照 ALB 的 `status` 与 `upstream_status`。源站直接访问成功只能证明该次访问可读。客户端、ALB 和应用回执保存在 API 工作区 `.local/ark-cn-video-503-20261209/`。 [生产 Zeus SLS](https://sls.console.aliyun.com/lognext/project/k8s-log-c9838d6fa878b43c59a6d37586f0c0747/logsearch/co_sandai_zeus_prod?slsRegion=cn-shanghai)
