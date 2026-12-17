---
name: vidmuse-feishu-project-release-order
type: reference
created: 2026-12-17
updated: 2026-12-17
tags: [vidmuse, feishu-project, sisyphus, release, migration]
links: [sisyphus-feishu-project-release-verification, vidmuse-thread-log-lineage-entrypoints]
---

# VidMuse 多仓上线单与检查回填

**Why**　一次上线可能合并多个需求。同仓的 manager 与 runner 可以指向不同提交。历史文档的勾选、Git 候选、生产实际版本和验收结论各有独立来源。把其中任一个当成全部事实会造成漏检或误放行。

**How to apply**

1. 从 [VidMuse 上线单列表](https://project.feishu.cn/vidmuse/vm_release/homepage)新建，核对[工作项设置](https://project.feishu.cn/vidmuse/setting/workObject/6b235fd33d0dd39c05ebe8dd?currentTemplate=6970819b69f89bb3905108b3_template_1797480403772168666&menuTab=baseInfo)和[历史回放样单](https://project.feishu.cn/vidmuse/vm_release/detail/7214678840)。按需求 ID 关联多条需求，按仓库、服务或制品、候选、地区及批次逐行登记。区分同迭代的追溯线索与经发布负责人确认的范围。复制新单时重新核对服务、版本和回滚方案，检查原单、需求、排期及旧检查结果是否已清空。
2. 对照 [2026-12-15 原单](https://j0yswlgboxz.feishu.cn/wiki/ZeqNwNwOuixverkbkbKcC8H9nCb)与 [2026-12-09 对照单](https://j0yswlgboxz.feishu.cn/wiki/WuBNwLNk2idAxbkwGy8cRl2QnJg)，仅对双方明确登记的同一服务比较候选。旧单没有勾选的地区或服务先保留未知。客户端制品单验，staging 构建不能替代正式发布回执。执行范围还须逐区核实上个真实版本、当前镜像、配置版本和迁移历史。
3. 核对 [Zeus 生产补丁入口](https://github.com/world-sim-dev/vidmuse-zeus/blob/f81f7c3a4695c483d2ae7888cd5ddb1fd6d60ee6/deployment/overlays/zeus-vidmuse-prod/kustomization.yml)、[支付开关](https://github.com/world-sim-dev/vidmuse-zeus/blob/f81f7c3a4695c483d2ae7888cd5ddb1fd6d60ee6/deployment/overlays/zeus-vidmuse-prod/patch-payments.yml)与 [VidMCP 素材来源校验](https://github.com/world-sim-dev/aion/blob/a0062afaece1fbb101d887457f5d48201047ef94/apps/vidmcp/vidmcp_service/connectors/media.py#L13-L23)。区分文档漏填、候选新增、实配缺失和真实报错。只展示配置键、用途和核验动作，密钥只核引用与版本。
4. 表格的服务备注也要查 DDL。对照 [Zeus 迁移和回填目录](https://github.com/world-sim-dev/vidmuse-zeus/tree/f81f7c3a4695c483d2ae7888cd5ddb1fd6d60ee6/modules/domain/src/main/resources/db)，分开核对版本迁移、数据回填、运行手册与测试库。文件有差异时，由数据库负责人按地区核对执行记录和兼容性，不能按文件数重跑。
5. 按[飞书项目与 Sisyphus 联动核对](../../sisyphus/refs/feishu-project-release-verification.md)区分页面回填、脱敏导入、插件事件和无人值守回写。以空间、类型和单号定位原单，按输入修订隔离旧结果。仅回填检查结论、配置变更、数据库变更、上线注意事项、分区验收和证据链接。用新会话核对 Job Pod 的实际镜像时可从 [Thread 日志入口](thread-log-lineage-entrypoints.md)追踪。缺少现场证据时保留缺口，审批和放量由负责人确认。
