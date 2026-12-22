---
name: feishu-release-read-errors
type: pitfall
created: 2026-12-22
updated: 2026-12-22
tags: [sisyphus, feishu, release]
links: [sisyphus]
---

# 上线单只读同步的 403 排查

2026-12-22 核对 Sisyphus 基线 8a8fb0184。两个 POST 共用 versionRead，源码入口见 backend/internal/workflows/version_http.go、release_config.go、release_source.go 及 backend/internal/integrations/feishu/project.go。

**Why:** 该版本将项目配置缺失、读取关闭和排除名单都归到 forbidden，而飞书上游失败被折叠为服务不可用。页面的权限提示无法证明飞书拒绝访问。

**How to apply:** 先核实运行版本、会话、CSRF、项目 Viewer 和 release:read，再按项目检查来源变量是否注入、空间与类型、字段映射、排除名单和插件授权。按对应版本 docs/architecture/release-sources.md 核对错误码。保留 request_id，不输出凭据或原始响应，不为排障开启读写开关。
