---
name: runner-job-checkout-and-scan-attempt
type: pitfall
created: 2026-12-15
updated: 2026-12-15
tags: [sisyphus, runner, git, attempts]
links: [sisyphus]
---

# Runner Job 的 checkout 与采集重试

**Why**：自动化与旧套件从 HTTPS 仓库取代码时，Runner 若先找 SSH 私钥，会在 Git 获得 URL 前中止。纯采集走独立的 checkout、collect、report 三阶段，report 若把尝试号固定为 1，重试会将索引和终态发往错误地址。2026-12-15 用隔离 Git 仓和回环收件端复现两处故障。

**How**：运行 `runner/tests/test_repository.py` 中的 HTTPS 测试，核对克隆文件并验证 SSH 无密钥会关闭。运行 `runner/tests/test_scan_collection.py`，同时检查 case-index 和 summary 的 URL、checkout receipt 与节点列表。联调时自动化和旧套件需实际运行 pytest，AI UI 从真实 Runner 入口获取计划并用固定浏览器访问回环页面，纯采集应产生 commit 与 nodeid，测试体应保持未执行。Runner 入口分别在 `runner/sisyphus_runner/cli.py` 和 `runner/sisyphus_runner/scan_job.py`。
