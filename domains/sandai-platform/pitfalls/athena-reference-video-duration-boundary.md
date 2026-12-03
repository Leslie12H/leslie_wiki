---
name: athena-reference-video-duration-boundary
type: pitfall
created: 2026-12-03
updated: 2026-12-03
tags: [sandai, athena, zeus, reference-video, success-rate]
links: [sandai-api-platform-development-entrypoints]
---

# 参考视频略超单段上限导致海外终态成功率下降

**Why**　2026-12-03 北京时间 09:00–09:25，海外一批 Higgsfield 任务在参考视频校验时被拒绝。失败回执的单段实测时长为 30.030–30.160 秒，允许范围为 2–30 秒。30.030 秒即会触发上限。09:10 桶的一个样例在输入审核通过后进入参考素材预处理，第 8 个输入视频超过上限，随后 Zeus 记录公开失败。[固定时间成功率面板](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inf-business-preview-v1/53eeac2?from=1796257800000&to=1796263200000&viewPanel=7) · [样例 Athena Job 8827433](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-job-detail?var-job_id=8827433)

**How to apply**　先回读面板的时间字段、五分钟桶和状态分母，按相邻等长时窗统计成功及失败。在 Athena 按失败阶段和错误码拆分，再把 `INVALID_REFERENCE_MEDIA` 的单段时长、总时长和编解码错误分别计数。用错误记录中的一基输入位置定位参考视频，读取校验的实测秒数、上下限及 Worker 阶段，保留小数精度。组织和客户可见结果用 Athena `request_id` 对齐 Zeus 的任务受理与首次公开终态，再核对双方 Job ID。上游裁剪或导出的原因需要调用方的生成记录。[单段时长校验](https://github.com/world-sim-dev/athena-admin/blob/c912bb99586de9b0e8afff027c4a4e2b74281390/ApiService/preprocessors/reference_checks.py#L57-L69) · [组织和公开终态查证](../refs/openapi-organization-task-volume.md)
