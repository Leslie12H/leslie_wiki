---
name: vidmuse-site-and-operations-directory
type: reference
created: 2026-12-08
updated: 2026-12-08
tags: [vidmuse, environments, admin, sls]
links: [vidmuse-access-log-entrypoints, vidmuse-thread-log-lineage-entrypoints]
---

# VidMuse 国内与海外常用入口

**Why**　用户站点、管理后台、网站访问日志和执行日志依赖不同环境。国内页面的 Dev 预览与上海后端发布按各自环境核对。

**How to apply**　从[飞书业务知识的入口索引](https://j0yswlgboxz.feishu.cn/wiki/DV5FwIcJ9i9kU5kKLjAcUdsInoc)选择所在环境，核对前端、后台与 SLS 的地域。先用 Host 和时间定位网站入口，再按 Thread ID、任务 ID 和实际出站 Trace 串起应用日志。国内 Beta 调用开放平台时按实际目标 host 转查相应地区。[访问日志入口](access-log-entrypoints.md) · [Thread 日志关联](thread-log-lineage-entrypoints.md)
