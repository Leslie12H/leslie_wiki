---
name: openapi-terminal-volume-alert
type: pitfall
created: 2026-12-21
updated: 2026-12-21
tags: [sandai-platform, grafana, openapi, alerting]
links: [athena-unmatched-404-inference-alert]
---

# 开放平台终态量下降的判断边界

**Why:** 2026-12-21 北京时间 06:25–09:40 的 CN「调用量骤降」按近十分钟任务终态数与昨日及上周同期比较。受理和终态同步下行，所监控创建路由未见 5xx。仅凭这些信号无法区分外部需求下降与请求未抵达服务。当天先移除 openapi-o5-cn，随后回放美西 2026-12-17 同类事件并移除 openapi-o5-us。

**How to apply:** 先查 [Grafana 现行规则](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/alerting/list)，按地区对照[受理](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/openapi-business-v2-draft?viewPanel=5)、[创建错误](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/openapi-stages-v2-draft?viewPanel=3)、在途与终态。受理保持而交付下降时核对排队和回调；入口流量消失时查外部探测和负载均衡。群内按规则、地区、对象和起始时间归并，分开统计首次、周期和恢复通知。

## 2026-12-21 通知去重与回读

**Why**　Grafana 向云监控投递与云监控向飞书重复提醒分属两层。Worker 反复启动失败按异常 Pod 总数判定，无法单独识别同一事件里的新增节点。旧版云监控已停用的规则也可能与 2.0 中的生效规则同名。

**How to apply**　进 [云监控 2.0](https://cmsnext.console.aliyun.com/) 上海默认工作空间，按告警历史的规则 ID、BucketName 和严重级别定位 OSS 事件，检查静默策略的全部匹配条件。对 Worker 查通知策略 inference-v2-p1-i6-24h 的精确标题和共用 P1 的排除列表，同时复核首次、恢复及重复通知。保存后重载核对启停和条件，再用自然发生的事件对照通知历史与群卡。

## 2026-12-21 创建、排队和卡住任务的 P1 通知

**Why**　创建 5xx 和派发排队在触发线附近波动时，过早报恢复会让同一段故障重复通知。北京时间 2026-12-14 11:35 至 2026-12-21 11:35，美西两次排队 P95 回落到触发线以下后再次告警，间隔内队列最低仍有 98、107 个任务。卡住 Job 已有独立恢复线，继续压低可能长期不恢复。

**How to apply**　从 [Grafana](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/alerting/list) 读取 openapi-o2-cn/us、openapi-o3-cn/us 和 inf-v2-stuck-jobs。按每条规则实际评估秒对齐一分钟样本，先用原表达式和持续时间复现历史状态变化。检查 5xx 样本量和绝对数门槛造成的归零，结合[在途分阶段](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/openapi-stages-v2-draft?viewPanel=433)核对排队是否清空。对卡住 Job 分开看首次通知等待、同组更新间隔和重复通知周期。预览临界值，写后回读配置与下一轮评估，再用自然触发的群卡验证实际降噪。
