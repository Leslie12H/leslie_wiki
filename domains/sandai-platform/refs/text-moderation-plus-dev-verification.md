---
name: sandai-platform-text-moderation-plus-dev-verification
type: reference
created: 2026-12-11
updated: 2026-12-11
tags: [sandai-platform, moderation, aliyun-green, testing]
links: [sandai-platform-content-review-unavailable]
---

# 文本审核 Plus 的灰度验收方法

**Why**　工作流运行分支和目标镜像版本可能不同。2026-12-11 的 Dev 验收先查到镜像校验失败，随后在默认开发分支的另一次工作流里找到了相同功能镜像的就绪回执。试用版权词时，候选词也可能返回无风险。验收要先确认部署摘要和供应商实际命中的词库，再解释放行与拦截。

**How to apply**

1. 按环境、部署目标、镜像参数和 Ready 副本摘要查找发布回执。记录前处理、后处理、建单、平台入口和调度的覆盖范围。
2. 在受控 QA 组织先冻结基线。对无审核覆盖的任务检查文本、参考图、参考视频和成片，逐条用审核项的 `DataId` 核对阿里云原始结果里的 `ServiceCode` 与判定。
3. 先用短句确认供应商确实命中目标词库，再把同一个已证实命中的词放在切分边界附近。核对两条送审记录的偏移和原因，以及公开任务是否返回内容违规。另用无风险长文本校验各分片均通过。 [阿里云文本审核文档](https://www.alibabacloud.com/help/zh/content-moderation/latest/text-moderation-by-llm)
4. 开关版权豁免前后提交同一份版权 IP、肖像和涉政样本。检查供应商回执的风险及词库和应用最终判定。供应商高风险与应用通过同时出现，可验证已命中的类别确实被豁免。
5. 从任务列表和详情页回查通过、拦截及具体片段。使用带版本的组织级修改，并设置到期时间。验收后停用并回读规则，回收本次签发的 API Key。
