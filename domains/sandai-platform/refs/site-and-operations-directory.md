---
name: sandai-platform-site-and-operations-directory
type: reference
created: 2026-12-08
updated: 2026-12-08
tags: [sandai, openapi, athena, environments, sls, grafana]
links: [sandai-api-platform-development-entrypoints, inference-concurrency-dashboard-entrypoints]
---

# 模型与开放平台国内与海外常用入口

**Why**　生产门户、控制台 API、公开 OpenAPI 与推理控制面各有入口。国内和海外的前端部署位置不能单独判断后端或 SLS 归属。

**How to apply**　从[飞书业务知识的入口索引](https://j0yswlgboxz.feishu.cn/wiki/SAAgwLnzrizNDbkZjsNchoHPn6c)选择环境和协议，按入口地域拿公开生成 ID，再从 Zeus 的日志或持久化记录关联 Athena Job ID。排障按业务交付、技术阶段和原始日志核对。[研发入口](development-entrypoints.md) · [推理并发资源查证](inference-concurrency-dashboard-entrypoints.md)
