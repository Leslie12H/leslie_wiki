---
name: sisyphus-verdict-and-close-transaction-evidence
type: pitfall
created: 2026-12-17
updated: 2026-12-17
tags: [sisyphus, manual-verdict, release, mysql, regression]
links: [sisyphus, sisyphus-shared-suite-scope-and-evidence-freshness]
---

# 验收时核对手工记录与地区结单的事务边界

**Why**　2026-12-17 的本机隔离复验发现两类偏差。用例备注单独保存成功，旧页面再提交手工结果却能把它清空。地区清单已经提示缺少冻结正文，待办和结单仍可能只信摘要。页面前一次读取成功，无法说明下一次写入时依据仍然完整。

**How to apply**　用三个对照区分当前值、历史值和仍可用的证据。

1. 两个账号打开同一计划。甲保留旧页面，乙保存备注和缺陷，甲只提交结果。对照请求、提交响应、刷新后的用例与操作历史。再显式清空当前备注，确认已提交的历史仍保留当次备注、缺陷和实际结果。批量中加入一个无效条目，核对其余结果和历史都没有部分生效。
2. 在可丢弃的隔离库中保留双区正例，仅让一个地区在结单预检后缺失冻结正文。清单、待办、洞察和负责人实际结单应指向同一处缺口。另一地区仍能独立完成。核对新旧版本冲突、回滚和重放没有留下无主快照。
3. 跨日操作前记录客户端和数据库会话的时区，对照实际点击时间、存储值、接口时间与本地显示。若数据库写入不带时区的本地时间而读取端按 UTC 解释，先修正后续写入约定。历史行依据不足时不得整体平移，也不能用当前备注补写旧历史。

复验入口见[整合变更](https://github.com/world-sim-dev/sisyphus/pull/152)和[决策记录](https://j0yswlgboxz.feishu.cn/wiki/PXQFwEsrriUH0gkCJwzclxrTn2f)。分区观察时效和执行选集另见[共享套件与证据时效](shared-suite-scope-and-evidence-freshness.md)。记录的反例来自隔离环境。核查实际部署须单独确认所用版本与迁移记录。
