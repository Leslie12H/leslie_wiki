---
name: sisyphus-environment-draft-and-matrix-conflicts
type: pitfall
created: 2026-12-25
updated: 2026-12-25
tags: [sisyphus, environments, frontend, verification]
links: [sisyphus, sisyphus-frontend-gzip-budget-toolchains]
---

# 单环境草稿如何保留矩阵和导入的新值

**Why:** 2026-12-25 在 [Sisyphus #210](https://github.com/world-sim-dev/sisyphus/pull/210) 复核中发现，同一环境可以从单环境、矩阵和 .env 导入三个入口修改。旧实现缓存整份表单。只改说明并切到矩阵改地址，再回来保存说明，就能把刚存好的地址或整组变量覆盖掉。只检查切页后草稿还在，会遗漏真正的写入结果。

**How to apply:** 以同一项目、同一环境的编辑起点、本地草稿、最新已保存值三方比较，区分非冲突改动、同值改动和真实冲突。

1. 用隔离环境留一份未保存的说明，再从矩阵改地址和变量。切回单环境保存，读回说明、地址、默认服务路由和变量，确认两个入口的修改都保留。再测不切页直接导入，检查已打开的表单是否同步。
2. 两处修改同一字段且新值不同，检查点击保存、按回车、验证凭据三条路径都被拦截。显式采用最新值后，其他非冲突字段仍应保留。对填好但还没点添加的新变量也要检查同名冲突。
3. 确认接口的更新粒度。若变量按整组替换，判冲也要考虑整组。加密值只有“已设置”标记时，两次轮换的读回可能相同。前端三方比较无法检测这类并发变化。要覆盖这种情形需服务端校验修订号等条件，避免回传明文。
4. 用另一项目里同名环境、删除后重新选择、保存中切换、刷新失败等反例检查隔离与恢复。结果只留字段名和断言，不记录凭据。

复核入口为 [环境工作区](https://github.com/world-sim-dev/sisyphus/blob/502f18f83e3a466579e7fb3a606c0cf80b85d547/frontend/src/domains/environments/ui/EnvironmentsWorkspace.tsx#L749-L815) 和 [同域测试](https://github.com/world-sim-dev/sisyphus/blob/502f18f83e3a466579e7fb3a606c0cf80b85d547/frontend/src/domains/environments/ui/EnvironmentsWorkspace.test.tsx)。部署版本和生产修复状态应另行核实。
