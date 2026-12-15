---
name: sisyphus-mind-map-drag-layout
type: pitfall
created: 2026-12-15
updated: 2026-12-15
tags: [sisyphus, playwright, mind-map]
links: [sisyphus]
---

# 脑图拖动前的坐标检查

**Why:** 2026-12-15 核对的失败发生在第一次读取源节点坐标时，鼠标尚未按下。可见性断言和坐标采样是两次独立读取，画布重新布局时元素可能已经离开布局树。[失败作业](https://github.com/world-sim-dev/sisyphus/actions/runs/49496278417/job/152375901388)

**How to apply:** 在同一次有界重试中确认源和目标都可操作，并检查两者的包围盒经过下一动画帧仍稳定，再执行鼠标操作。保留移动后的层级、排序和保存断言。用例入口为 Sisyphus 的 `frontend/e2e/manual-case-free-node.spec.ts`。
