---
name: magi-2-reference-count-limit-layers
type: pitfall
created: 2026-12-11
updated: 2026-12-11
tags: [sandai-platform, magi-2, zeus, athena, reference-media, pe]
links: [sandai-organization-model-reference-image-limits, sandai-inference-concurrency-dashboard-entrypoints]
---

# Magi-2 提高参考素材数量须贯通 Zeus、Athena API 和 Worker

**Why**　2026-12-11 在规划 50 图、视频/音频合计 10 件和全量 60 件时，回读双区 Magi-2 模型目录与上海 Athena ConfigMap。Zeus 的入口限制可按组织和模型覆盖三个模态数量，但当前总项数由三项上限相加后再加一个文本项计算。Athena API 有独立的逐模态与总数设置，实际运行版本还会对自动规格路径做这些准入检查。Worker 的 VAE 入口独立校验参考图和参考组数量。只放宽前两层可能在实际编码时失败。版本和目录快照见 API 工作区 `.local/magi-reference-50-20261211/`。[Zeus 限制](https://github.com/world-sim-dev/zeus/blob/127606f3376f2866a7025c3f70f00e505d6d4656/modules/config/src/main/java/co/sandai/zeus/config/GenerationInputLimits.java#L22-L56) · [Athena API 验证](https://github.com/world-sim-dev/athena-admin/blob/442849f22a57c085fc24506d4e06e54875794463/ApiService/validators/reference.py#L66-L121) · [Worker 数量校验](https://github.com/world-sim-dev/athena/blob/4dda993850c0bad829ffa4ad29faf197b5c36672/athena/utils/reference_limits.py#L28-L86)

**How to apply**　先明确视频/独立音频的 10 件是共享还是各 10 件，以及 60 的单位。共享配额需按原始素材数计数，区分从参考视频拆出的音轨；给总数设独立上限时，勿用三类上限相加代替。先验证目标 GPU Worker 的数量、校验、warmup、显存和时延，再确认 API 与前处理使用的配置和进程加载状态，随后用 Zeus 组织模型覆盖灰度。覆盖原生、Ark、Playground 和在用 Batch，测试上限、每个独立越界点、默认 PE、关闭 PE 与自动规格；按 Job 核对实际参考数和成片终态。件数上调与单段/累计秒数是独立变更。生产配置查 [Athena 配置项](https://cs.console.aliyun.com/#/next/clusters/c9838d6fa878b43c59a6d37586f0c0747/configmaps/inference-prod/inference-api-service-config-v2?region=cn-shanghai&ns=inference-prod)，避免将参考 PE 模态限制当成 Worker 实测上限。
