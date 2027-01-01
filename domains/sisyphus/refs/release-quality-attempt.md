---
name: release-quality-attempt
type: reference
created: 2026-12-15
updated: 2027-01-01
tags: [sisyphus, release, ci]
links: [sisyphus]
---

# Sisyphus 发布质量证据与重试定位

**Why:** 同一发布工作流可以先失败再重试成功。按 run ID 读取最新状态会遗漏第一次失败的位置，PR 合并校验的提交也可能与 main 的最终 SHA 不同。

**How to apply:** 按 run ID 和 attempt 定位日志，核对同仓 main 的 push 或 schedule、完整 SHA、策略指纹、门禁结果、回执和前端产物摘要。对照发布中的依赖审计与完整 fallback；记录等待墙钟和消耗的 runner 分钟。参考 [2026-12-15 发布第一次尝试](https://github.com/world-sim-dev/sisyphus/actions/runs/49496278417/attempts/1)、[来源检查实现](https://github.com/world-sim-dev/sisyphus/blob/main/scripts/ci/resolve-quality-proof.mjs) 与[质量回执](https://github.com/world-sim-dev/sisyphus/blob/main/scripts/ci/quality-receipt.mjs)。

## Runner 镜像为何重复构建

质量工作流的试构建、发布时按 Runner 目录树查找已有镜像、BuildKit 层缓存分别判断。下载缓存清单成功不代表层命中。核对两条工作流同一 SHA 的时间线及缓存 scope，检查仓库缓存配额、分支可见范围和索引是否存在，再对照实际 CACHED 行与 apt 的 Fetched 耗时。缺索引且接近配额只能说明存在驱逐风险。区分 30 分钟超时与新主线提交触发的并发取消。

对照 [2026-12-16 主线构建](https://github.com/world-sim-dev/sisyphus/actions/runs/49709127765/job/153127882737)、[官方源隔离构建](https://github.com/world-sim-dev/sisyphus/actions/runs/49699752620/job/153093904091) 和[流程优化 PR](https://github.com/world-sim-dev/sisyphus/pull/150)。冷构建比较相同依赖批次，热构建另验树标签和层缓存。保留发布摘要与运行时复核。

## 2026-12-21 更换 PR 基线后确认实际检出

**Why**　将叠加开发的 PR 改为合向主线后，事件里的基线、当前虚拟合并引用与作业实际检出的提交可能暂时不同。只看 PR 头、执行日期或绿色图标，可能漏掉刚合入主线的修复。[原作业](https://github.com/world-sim-dev/sisyphus/actions/runs/50781276317/job/156710988766)在 SQL 写入边界检查时发现基线不符，先核实[具体断言](https://github.com/world-sim-dev/sisyphus/blob/d6dc9a20615c5d0871e30abfd2b90c72991aa75d/backend/internal/archtest/sql_event_test.go#L73-L89)。

**How to apply**　核对 PR 的目标分支、基线、头提交以及本轮合并引用的两个父提交。逐一对照作业 checkout 日志、质量计划使用的提交、受审文件清单和合成树。若作业仍检出旧树，等合并引用更新后再触发当前基线上的新事件，保留旧作业及失败原因。对照[更新后检出](https://github.com/world-sim-dev/sisyphus/actions/runs/50783438552/job/156715755079)、[独立全量验证](https://github.com/world-sim-dev/sisyphus/actions/runs/50782518272)和[前端预算](https://github.com/world-sim-dev/sisyphus/actions/runs/50783438552/job/156718722865)。合入后再比对主线实际代码树。发布、制品和部署回执都要绑定最终主线提交，避免部署中间版本。

## 2026-12-23 如何找回已发布 Runner 的配对材料

**Why**　同一源码树可以生成不同镜像。标签、代码目录相同或单个质量作业通过，都不足以说明部署交接包引用了哪份运行证明。

**How**　从正式发布的 run 与 attempt 开始，先核对 Actions 归档摘要。读取交接包中的不可变镜像引用和发布修订，分别将 Runner 描述文件、桌面运行证明与同轮独立上传件逐字节比对。使用同版本的 [Runner 描述与运行证明校验](https://github.com/world-sim-dev/sisyphus/blob/bc8b5bf7fb6d96b7c553bc5e2d41660db952f142/scripts/release/desktop_approval.py#L121-L156) 核对镜像、目录和测量项。归档只证明发布时交付的内容，仍须分别查实际拉取、在服引用和独立签收。[发布样本](https://github.com/world-sim-dev/sisyphus/actions/runs/50989676597) 的脱敏摘要见 Orca 118 的 e3695。

同日 [SQL 校验失败](https://github.com/world-sim-dev/sisyphus/actions/runs/51351966105/job/158654083427) 的事件基线仍指向旧主线，实际检出的第一父提交已经前进。将新主线同步到 PR 分支，核对同步前后的业务差异一致，再触发新事件。直接重试旧事件仍会携带旧基线。

## 2026-12-23 检查 OCI 导出物与同版恢复能力

**Why**　[首次构建](https://github.com/world-sim-dev/sisyphus/actions/runs/51363728834)在校验构建证明指向的清单时停止。原错误不足以区分缺少主体和摘要错配。[BuildKit 的主体构造](https://github.com/moby/buildkit/blob/master/exporter/containerimage/writer.go)依赖导出名称。使用[本地 OCI 固定名称](https://github.com/world-sim-dev/sisyphus/pull/195)后，[候选](https://github.com/world-sim-dev/sisyphus/actions/runs/51370825127)与[恢复](https://github.com/world-sim-dev/sisyphus/actions/runs/51371687077)独立导出成功，原校验保留。两个镜像的索引、平台清单和配置摘要均不同，程序和静态资源却相同。

**How to apply**　从 GitHub 的归档摘要开始，逐一核对控制提交、应用提交、构建树、执行编号和尝试次数。沿索引找到 Linux 平台清单及其镜像配置，校验每层的压缩摘要和解压摘要，确认物料清单与来源证明都指向该平台清单。按层合并文件树时处理删除标记，分开比较内容、类型、权限、属主、链接、时间和运行配置。同版双镜像能用于验证恢复流程，不能靠切到相同程序修复代码缺陷。[正式交接](https://github.com/world-sim-dev/sisyphus/blob/8f5c10022a5b56b4a612e6429253982713ed64e6/docs/operations/runtime-authority-cutover.md#offline-review-of-both-0029-packages)还要单独核对签名、拉取、运行环境与业务结果。

## 2026-12-24 验证同版双镜像的停机恢复

隔离演练时要分别核对程序、容器和恢复数据。两次独立构建可能得到不同的 OCI 摘要，但容器内的程序完全相同。此时能验证同一程序读回恢复数据，不能据此声称旧程序兼容新库，或共同代码缺陷已有恢复手段。保留原来要求不同程序的验收规则，用独立记录标明同版演练的适用范围。

- 在 Apple 芯片的 Linux 虚拟机里，Rosetta 辅助进程在只读文件系统上创建临时文件会失败。先区分启动失败与业务失败。仅给需要它的辅助容器挂小容量、不可执行的临时目录，应用镜像和只读根保持原样。
- [MySQL 8.0.18 启动代码](https://github.com/mysql/mysql-server/blob/mysql-8.0.18/sql/mysqld.cc#L6080-L6086) 会把工作目录切到实际数据目录。核验进程时同时比对可执行文件、进程属主、真实数据目录和实例套接字。不要把启动脚本所在目录当作服务端当前目录。
- 等待引擎返回退出码超时时，保留失败。即使应用已经返回成功仍缺退出证据。把各次请求与容器启动、停止信号和实际退出时间对齐，核实原库、停机备份和恢复副本的内容清单及文件独立性，再由恢复包读回源库已写数据。单独新库的接口测试只能证明各自行为。

证据入口为 Orca 事项 118 的 2026-12-24《实测结果》及同目录复核材料。[候选](https://github.com/world-sim-dev/sisyphus/actions/runs/51370825127)与[恢复](https://github.com/world-sim-dev/sisyphus/actions/runs/51371687077)构建仅提供未签名输入，生产交接仍依赖正式观察者。

## 2027-01-01 同一提交的在线依赖审计为何由绿转红

**Why**：锁文件固定了解析结果，在线审计还取决于运行时可见的公告。历史手动运行成功，只能说明当时实际执行的检查通过。

**How**（虚构示例）：

1. 将手动和定时运行的审计时间统一到 UTC，逐项对照实际检出 SHA、触发条件、跳过或复用的步骤、审计源、阻断阈值和扫描的锁文件摘要（含开发依赖是否纳入）。若两次都执行同范围审计，查失败日志中的依赖路径和受影响区间，核对公告首次发布或修订是否在两次检查之间。缺少早期扫描记录时，保留触发差异和公告变化两种解释。
2. 假设前端只查包甲得到零命中，仍须核对完整锁的全部依赖、冻结安装及预检要求的其他锁检查。分别记录查询范围、预检结果和 CI 汇总。前端扫描未涵盖的 Runner 和桌面夹具各自查锁。
3. 假设甲的修复从虚构版本 3.5.0 起生效。顶层换到 3.5.0，收发两端的父包若仍要求甲 ~3.4.0，嵌套副本仍可能留在 3.4.x。用 pnpm 在隔离副本对照父包放宽范围的上游兼容补丁与定向覆盖，比较锁差异、所有父子版本约束和冻结安装后的实际解析路径。优先选满足原生约束的补丁，越界覆盖须单列兼容风险。
4. 分别强制只用 WebSocket 和只用 polling，在本机回环核实实际传输、二进制收发和确认回执，避免自动升级掩盖其中一路。独立桌面夹具须确认中继加载自己的依赖，验证错误票据和非法首帧均被拒绝且未启动会话。另列完整业务接管流程和目标提交的 CI 终态，未执行的项目标为未验证。
