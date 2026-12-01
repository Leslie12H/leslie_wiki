---
name: seedance-task-cancellation
type: reference
created: 2026-12-01
updated: 2026-12-01
tags: [ark, seedance, api, cancellation]
links: [ark-seedance-25-pe-entrypoints, sandai-api-platform-development-entrypoints]
---

# Seedance 视频任务取消查证入口

**Why**　火山方舟的同一个 `DELETE` 接口随任务状态执行不同操作。通过 Sand.ai 方舟兼容接口接入时，还需核对 Sand.ai 公开了哪些方法。

**How to apply**　2026-12-01 核对火山方舟[取消或删除视频生成任务](https://docs.volcengine.com/docs/ark/cancel-or-delete-video-generation-tasks-api?lang=zh)中的状态表。排队中可取消，运行中无法中断，成功、失败或超时后可删除记录。通过[查询视频生成任务](https://console.volcengine.com/ark/region:cn-beijing/docs/get-video-generation-task-api)回读状态。

使用 Sand.ai 时，查[方舟兼容接口文档](https://platform.sand.ai/docs/ark-generations)公布的 HTTP 方法。2026-12-01 该页列有创建与查询。
