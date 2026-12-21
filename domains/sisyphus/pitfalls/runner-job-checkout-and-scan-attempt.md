---
name: runner-job-checkout-and-scan-attempt
type: pitfall
created: 2026-12-15
updated: 2026-12-21
tags: [sisyphus, runner, git, attempts]
links: [sisyphus]
---

# Runner Job 的 checkout 与采集重试

**Why**：自动化与旧套件从 HTTPS 仓库取代码时，Runner 若先找 SSH 私钥，会在 Git 获得 URL 前中止。纯采集走独立的 checkout、collect、report 三阶段，report 若把尝试号固定为 1，重试会将索引和终态发往错误地址。2026-12-15 用隔离 Git 仓和回环收件端复现两处故障。

**How**：运行 `runner/tests/test_repository.py` 中的 HTTPS 测试，核对克隆文件并验证 SSH 无密钥会关闭。运行 `runner/tests/test_scan_collection.py`，同时检查 case-index 和 summary 的 URL、checkout receipt 与节点列表。联调时自动化和旧套件需实际运行 pytest，AI UI 从真实 Runner 入口获取计划并用固定浏览器访问回环页面，纯采集应产生 commit 与 nodeid，测试体应保持未执行。Runner 入口分别在 `runner/sisyphus_runner/cli.py` 和 `runner/sisyphus_runner/scan_job.py`。

## 2026-12-21 如何区分凭据拦截与回执超时

**Why**　列表读的是已保存的索引，不能证明今天的扫描能访问仓库。历史共享凭据名称可能在派发前被拒，已生成 Job 的失败则要沿运行号复核。连续发起同一个仓库的扫描会让多份回执同时争用项目写锁。

**How**　先在项目、仓库、完整 ref 下分组统计有效行，按运行号逐个核对。只读检查绑定范围和公钥指纹，保留共享密钥，避免靠轮换凭据试错。

1. 在[派发入口](https://github.com/world-sim-dev/sisyphus/blob/fdaee1d05009227beffc1c39d133e684e0c6292e/backend/internal/workflows/case_scan_dispatch.go#L55-L71)确认配置校验的先后次序。[扫描构造器](https://github.com/world-sim-dev/sisyphus/blob/fdaee1d05009227beffc1c39d133e684e0c6292e/backend/internal/integrations/k8s/scan_job.go#L31-L39)只接受当前项目和仓库范围内的非空引用。若有同一次的 Job 和 Pod，就已越过该检查。只有证实引用错配时，才按[单仓公钥流程](repository-deploy-key-checkout.md)另行授权修复。
2. 在事件里区分 checkout、collect 和 runner 的容器名、开始时间和事件聚合次数。按[扫描入口](https://github.com/world-sim-dev/sisyphus/blob/fdaee1d05009227beffc1c39d133e684e0c6292e/runner/sisyphus_runner/scan_job.py#L61-L118)，前两阶段可能把失败写入文件后正常退出。最后的 runner 先交索引，再交摘要。单次请求超时 20 秒，四次请求加三次退避约 87 秒，只能作为定位线索。回调默认走集群内服务，公网访问日志没有记录时，继续查 API 侧收到请求、开始事务、提交或取消的时间。
3. 交叉核对运行的首个终态和修订的 complete、索引数量、归档状态。[运行失败处理](https://github.com/world-sim-dev/sisyphus/blob/fdaee1d05009227beffc1c39d133e684e0c6292e/backend/internal/modules/runs/suite_observation.go#L94-L104)和[索引提交](https://github.com/world-sim-dev/sisyphus/blob/fdaee1d05009227beffc1c39d133e684e0c6292e/backend/internal/modules/assets/scan_completion.go#L56-L96)是两条路径。若缺少摘要，先确认索引有没有实际提交，避免覆盖已经成功的修订。
4. 用隔离 MySQL、真实权限池和合成集合单次对照。单独测失败小回执、首次完整导入、历史认领、重复送达及延迟取消，统计 COM_QUERY 数和实际提交行数。数据库每次多几十毫秒时，逐行处理会放大总耗时。模拟值只能验证机制。优化须同时验证批量处理、旧身份与历史选集、回执幂等以及整批回滚，避免只延长超时或分段暴露半成品。
