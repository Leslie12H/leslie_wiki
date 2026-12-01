---
name: openapi-reference-image-count-slow-query
type: pitfall
created: 2026-12-01
updated: 2026-12-01
tags: [sandai-platform, grafana, athena, postgres, reference-image]
links: [sandai-openapi-task-config-dashboard, sandai-inference-concurrency-dashboard-entrypoints]
---

# 开放平台参考图数量面板长窗口查询

**Why:** 2026-12-01 收到 [任务参数统计面板 5](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/openapi-task-params-stats/a168183?viewPanel=panel-5) 空态截图。默认 30 分钟查询可返回。相同固定 24 小时窗口的线上 A/B 实测中，原 SQL 展开 `json` 数组并多次提取元素字段耗时 30.85 秒，先转 `jsonb` 再展开的版本耗时 16.70 秒。截图未显示时间筛选，无法还原那次具体请求或确认超时阈值。

**How to apply:** 从 Grafana 当前版本读取 Panel 5 的实际 SQL，先核对 `jobs.inputs` 类型和真实浏览器请求中的地区变量。保留外层 `json_typeof` 守卫，只将输入展开改为 `jsonb_array_elements(j.inputs::jsonb)`。用同一绝对时间的全部分桶对账，覆盖历史 `ref_image`、新 `image/ref_role`、首尾帧、空数组、缺记录和异常元素。宽松 JSONPath 会自动展开嵌套数组，可能误计历史异常元素。线上看板 v7 回读验证了固定 24 小时的 11 个分桶及地区拆分加总，精确查询和回执见工作区 `.local/grafana-reference-image-count-20261201/`。
