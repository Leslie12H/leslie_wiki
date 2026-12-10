---
name: sandai-athena-disagg-logtail-macos
type: reference
created: 2026-12-10
updated: 2026-12-10
tags: [sandai-platform, athena, disagg, sls, macos]
links: [sandai-inference-concurrency-dashboard-entrypoints, sandai-api-platform-development-entrypoints]
---

# Mac 查询 Athena Disagg 部署历史日志

**Why:** 2026-12-10 在 Mac 回查上一夜的 S5000 测试部署，机上缺少独立 SLS YAML，当前 Athena 源码使用 query 子命令。现有阿里云 SLS 会话可读取对应日志库。该次查询先独立统计匹配量，再按页导出原始索引记录，导出与计数相符。浏览器会话查询和独立 SDK 的鉴权入口各自核验。

**How to apply:**

- 先查看本机 Athena logtail 子命令帮助与 logtail 配置。该版用 query DEPLOYMENT，并用 --last-n-hour 明确覆盖目标时间，默认只查 2 小时。指定 --logstore 可缩到已核实的日志库。Mac 可用隔离环境运行 logtail 模块，安装 PyYAML 和阿里云 SLS Python SDK，通过仅加载查询依赖的入口避开 GPU 推理初始化。原生直连用批准供本机使用的只读 SLS YAML，参考源码校验字段；AFS 上已有配置的访问归属见仓库凭证说明。[Athena 命令与参数](https://github.com/world-sim-dev/athena/blob/70f995662b9c862294f36eb1582f5048641f189d/athena/disagg/logtail/query.py) · [凭证与日志维护](https://github.com/world-sim-dev/athena/blob/70f995662b9c862294f36eb1582f5048641f189d/docs/disagg/README.md)
- 已有 SLS 控制台访问权时，可以直接以当前登录权限查询。按部署名前缀匹配 __tag__:_std_pod_name_ 或旧 __tag__:_pod_name_，并分别核对生产与 CI 日志库。固定带时区的绝对窗口。用完整状态下的匹配量、每页行数、导出总数和日志起止校验覆盖。导出保留原始 JSONL 记录及其标签，权限随本机受限工作区。日志数表示可查询已索引记录数，采集前丢失与重复采集需另外查证。[SLS 分页规则](https://www.alibabacloud.com/help/en/sls/paged-query)
- 本次 Mac 的可复跑入口为开放平台工作区 .local/athena-logtail，终端命令 athena-sls-query 使用现有 SLS 浏览器会话，实际时间窗和结果清单保存在该目录的本地导出记录中。浏览器授权状态以复跑时为准。
