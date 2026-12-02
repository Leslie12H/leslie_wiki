---
name: inference-data-gateway-cli
type: reference
created: 2026-12-02
updated: 2026-12-02
tags: [sandai, inference, aliyun, agent-data-gateway, dgate]
links: [sandai-api-platform, sandai-api-platform-development-entrypoints]
---

# 推理中台 Agent 数据网关 CLI 接入

**Why** 2026-12-02 在 Codex 接入上海地域网关时，CLI 与 Skill 安装成功，一次性安装令牌的兑换却被网关拒绝。安装脚本仍返回成功，因此需要独立验收网关身份和推理中台的数据访问权限。

**How to apply**

- 安装命令、支持的 IDE 与验证步骤以[官方安装指南](https://d.tb.cn/install_cli.md)为准。Codex 选对应的 IDE 参数。先核对 CLI 版本和登录状态；登录状态未就绪时，角色查询可能自动打开 OAuth 页面。
- 网关提示安装令牌已使用或已过期时，从[上海地域 Agent 身份页](https://dgate.dms.aliyun.com/agent-identity?region=cn-shanghai)生成新令牌，给已安装的 CLI 单独绑定。也可用 CLI 的浏览器授权流程，在页面确认目标地域与 Agent 身份。浏览器授权期间保留终端回调进程。
- 登录后，先回查上海地域的当前角色，再定位推理中台数据源并验证目标资源的只读权限。目录可见只代表元数据可见，业务数据访问以目标资源的授权检查或只读探测为准。凭证留在网关的本机凭证存储。
