---
name: openapi-terminal-volume-alert
type: pitfall
created: 2026-12-21
updated: 2026-12-21
tags: [sandai-platform, grafana, openapi, alerting]
links: [athena-unmatched-404-inference-alert]
---

# 开放平台终态量下降的判断边界

**Why:** 2026-12-21 北京时间 06:25–09:40 的 CN「调用量骤降」按近十分钟任务终态数与昨日及上周同期比较。受理和终态同步下行，所监控创建路由未见 5xx。仅凭这些信号无法区分外部需求下降与请求未抵达服务。当天按授权移除 openapi-o5-cn，未改美西或通知策略。

**How to apply:** 先查 [Grafana 现行规则](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/alerting/list)，按地区对照[受理](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/openapi-business-v2-draft?viewPanel=5)、[创建错误](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/openapi-stages-v2-draft?viewPanel=3)、在途与终态。受理保持而交付下降时核对排队和回调；入口流量消失时查外部探测和负载均衡。群内按规则、地区、对象和起始时间归并，分开统计首次、周期和恢复通知。
