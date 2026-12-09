---
name: sandai-magi-feishu-bot-table-write
type: reference
created: 2026-12-09
updated: 2026-12-09
tags: [sandai-platform, feishu, codex, base, lark-cli]
links: [sandai-api-platform-moderation-failure-census-entrypoints]
---

# Magi-2 飞书机器人填表接入

**Why**　飞书收发消息由本机机器人服务通过专用飞书 CLI 配置执行。话题中的 Codex 只能调用服务已注册的工具。2026-12-09 使用专用配置成功核对了「Magi-2 数据&运维」应用身份，确认 CLI 提供 Base 更新命令。原话题工具清单只有读取能力。用同一机器人解析原多维表格后，读表报应用缺少 `base:table:read`，协作者编辑权限待核。任务请求无实际写入。[飞书 CLI 的自研 Agent 接入](https://open.larkoffice.com/document/mcp_open_tools/feishu-cli/embed-feishu-cli-in-agent.md)

**How to apply**　从 `/Users/leslie/Downloads/sandai-code/feishu-codex-agent/src/topic-codex.mjs` 核对话题隔离和工具注册，从 `src/adapters.mjs` 的 `Lark.json` 核对专用配置与 `--as bot` 身份。需要写回时，可由服务端暴露结构化表格更新工具，经同一适配器调用 `base +record-batch-update`。按具体命令核对表结构、字段、记录读权限和记录更新权限。由表所有者在目标文档添加该应用，再按表级和列级权限核对有效编辑权。通过明确请求里的 Task ID 精确匹配现有记录，写前查目标字段是否为空，只提交已核实的新值，写后回读记录。区分 CLI 能力、话题工具注册、应用 scope 与目标资源权限，使用同一机器人完成测试表端到端验证。[飞书云文档应用授权](https://open.feishu.cn/document/server-docs/docs/docs-overview?lang=zh-CN) · [审核素材回填](moderation-failure-census-entrypoints.md#2026-12-05-审核素材-url-的回填和可访问性)

## 2026-12-09 话题写回已启用

**Why**　同一应用的原生 Base API 与 CLI 的 Base shortcut 接受的权限可能不同。当次应用授权已可通过原生 API 读取字段和记录，也有目标表编辑权限。服务因此用同一套机器人配置执行 `lark-cli api`。发布状态与权限以后按应用重新核对。

**How to apply**　用指定群里的话题工单调用 `fill_review_table`。本机配置的 `reviewTable` 绑定群、Base、数据表和视图。允许写入的列及字段类型见本机仓库 `src/review-table.mjs`。原生搜索传 `filter` 会忽略 `view_id`，指定视图内回填应在不带筛选参数时分页查询视图，再在本地按完整任务 ID 精确匹配。文本读回可能包含多个文本片段，核对实际内容后再报成功。基础确认顺序为应用权限、文档编辑权、生产只读查行、更新请求 dry-run、合成写入与回读测试、服务重启后飞书事件流就绪。生产业务写入以话题真实回执为准。[原生更新记录接口](https://open.feishu.cn/document/server-docs/docs/bitable-v1/app-table-record/batch_update.md)
