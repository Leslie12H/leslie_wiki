---
name: offline-batch-api-test-entrypoints
type: reference
created: 2026-12-06
updated: 2026-12-06
tags: [sandai, zeus, openapi, athena, batch, testing]
links: [sandai-api-platform-development-entrypoints, openapi-video-scheduling-tiers, v2-creation-preparation-timeout]
---

# 离线 Batch API 验收入口

**Why:** 2026-12-06 梳理 Magi Dev Batch API 验收。JSONL 受理、闲时执行、计费结算和 OSS 增量交付由不同组件完成。只核对创建回包或在线生成基线会漏掉结果丢行、重复结算、超时及在线隔离问题。

**How to apply:** 先核对实际 Dev OpenAPI、独立 Batch Dispatcher 和 Athena 的运行版本。以对应版本的契约和 Dev 配置确定限额、完成窗口、签名策略、队列规则及逐行价格。由同一组 `batch ID → custom_id → Task ID → Athena Job ID` 串起进度、下载清单和组织流水。依次验证运行中的部分结果、终态输入与结果行唯一对应、重传与重复回调只结算一次，以及四类互相独立的证据：白名单与组织归属、余额暂停续跑、到期取消退款、在线与离线隔离。

- 需求与产品口径从 [飞书 BatchAPI](https://j0yswlgboxz.feishu.cn/wiki/Z5elwDvBWiNxADkhZpBcl4RAnOg) 回查。Zeus 参考以 [Batch 契约和部署章节](https://github.com/world-sim-dev/zeus/blob/ff8130e714aee5b551eae1a5ba3616bb4bab48a4/docs/openapi-v2-batches.md) 定位，执行前再对齐实际镜像。PRD 的查询时超时与实现的后台扫描需要用无轮询场景裁决。
- Athena 的 deadline、UTC 完成时间、取消归因及未接单过期回执，沿同一 [Zeus 契约的启用与验证](https://github.com/world-sim-dev/zeus/blob/ff8130e714aee5b551eae1a5ba3616bb4bab48a4/docs/openapi-v2-batches.md#启用与验证) 回查。用迟到响应对照清单和账本，用独立在线样本观察共享资源影响。 [视频调度档位和闲时观测](openapi-video-scheduling-tiers.md)
- 单行素材故障按提交受理、素材准备、Athena 接单和清单刷出分别计时。历史在线 503 仅作为定位方法参考。 [在线生成素材准备超时](../pitfalls/v2-creation-preparation-timeout.md)
