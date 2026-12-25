---
name: ai-assisted-delivery-verification
type: discipline
created: 2026-12-25
updated: 2026-12-25
tags: [testing, ci, cd, agents, evaluation, release]
links: [ci-scope-and-indirect-gates, github-receipt-and-deployment-evidence]
---

# 分开验证 AI 写代码、找缺陷和被发布时的质量

**Why**　Agent 生成了通过 CI 的 PR，不能据此判断模型切换后的用户体验。允许无限重试还会把首次失败、成本和偶发成功藏在最终绿灯后。以下是阅读公开工程案例后整理的验收方法，不能当作团队已启用的发布规则。

**How to apply**

1. **AI 写代码**　固定待验证的提交与实际运行环境，保留独立的验收标准和失败记录。并行 PR 要同时考虑合入后的代码组合与测试环境是否被覆盖。参考 [GitHub 合并队列](https://github.blog/engineering/engineering-principles/how-github-uses-merge-queue-to-ship-hundreds-of-changes-every-day/)、[Stripe 的隔离执行与重试预算](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2)、[OpenAI 的独立环境与可观测性实验](https://openai.com/index/harness-engineering/)。
2. **AI 找缺陷**　复现具体输入，比较修改前后的结果，并对照需求判断差异是否符合预期。分别统计真实问题、误报与漏报，把确认的反例加入回归。参考 [Meta 的按变更生成测试与复核](https://engineering.fb.com/2026/10/29/security/catching-bugs-before-they-land-jittestings-human-on-the-loop-approach-at-full-scale/)。
3. **AI 是被发布的产品**　固定模型、提示词、路由、评测集与评分规则的版本。区分首次成功、尝试多次至少成功一次、每次均成功。记录分场景质量、等待时间和成功任务成本。异步任务核对真实终态。参考 [Copilot 离线与内部评测](https://github.blog/ai-and-ml/generative-ai/how-we-evaluate-models-for-github-copilot/)、[Anthropic 评测口径](https://www.anthropic.com/research/demystifying-evals-for-ai-agents)、[Veo 分项比较](https://deepmind.google/models/veo/)。
4. **共同验证**　配置或开关单独变化也需要记录。发布前确认新旧版本兼容，灰度时分开观察候选和对照，样本不足时保留不确定结论，异常恢复后回读实际运行版本。参考 [Amazon 发布流程](https://aws.amazon.com/builders-library/automating-safe-hands-off-deployments/)、[回退兼容](https://aws.amazon.com/builders-library/ensuring-rollback-safety-during-deployments/) 与 [Google SRE 金丝雀发布](https://sre.google/workbook/canarying-releases/)。
