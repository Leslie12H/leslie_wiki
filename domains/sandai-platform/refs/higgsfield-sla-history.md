---
name: sandai-higgsfield-sla-history
type: reference
created: 2026-11-29
updated: 2026-11-29
tags: [sandai-platform, openapi, higgsfield, sla, athena, sls]
links: [openapi-organization-task-volume, inference-concurrency-dashboard-entrypoints, sandai-openapi-task-params-volume]
---

# Higgsfield 历史 SLA 的复算入口

**Why:** 2026-11-29 核查 Higgsfield 历史 SLA 时，Zeus Admin 找到早于批量流量日志起点的生产任务。Athena 请求时长与成片媒体元数据跨越了合同的 15 秒和 30 秒边界。全历史混合 P50 也会掩盖个别达标条件已触发的超线日期。

**How to apply:**

1. 先从 [Zeus Admin 组织任务](https://zeus-admin.sandaii.cn/tasks?orgId=872655931120645) 核对美西组织、环境与早期任务游标。按 [组织任务量查证](openapi-organization-task-volume.md) 沿美西 SLS 的受理记录及首次公开终态按任务 ID 去重，声明截止时点和日界。取宽窗需拆片并校对独立计数。可用已知固定窗口验证受理、成功和总体终态对账。
2. 按已核实组织归属的 Zeus task ID 白名单匹配 Athena `public.jobs.request_id`。成功成片看 `outputs` 中的视频文件名和 `meta.duration`，优先核对 `output_original.mp4`。仅有请求参数时标为替代口径。2026-11-29 案例中，15 秒请求产生 15.12 秒，30 秒请求可能产生 30.16 秒。
3. 按受理日算每档的样本数与分位数。跨档混合 P50 从实际合并的任务向量求分位数。长档在分母占比触发条件内时再判阈值，另列未见终态、超过档位上界、失败及取消。把成功延迟与所有终态延迟作为不同候选口径，单列结论有差异的日期。报告同时注明采用的分位数算法、日界和延迟起止点。
4. 复核入口见 [06 公开成功 E2E](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-concurrency?viewPanel=107)、[开放平台任务参数](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/openapi-task-params-stats/a168183)。2026-11-29 固定数据与逐笔回查入口在 API 工作区 `outputs/higgsfield-sla-20261129/higgsfield-sla.html`。
