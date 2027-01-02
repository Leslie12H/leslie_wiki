---
name: sisyphus-schema-cleanup-ledger-and-json-checks
type: pitfall
created: 2026-12-17
updated: 2027-01-02
tags: [sisyphus, mysql, migrations, schema-cleanup, json-constraints]
links: [sisyphus, sisyphus-project-isolation-and-historical-evidence, sisyphus-queued-runs-utc-lifecycle-and-log-integrity]
---

# Sisyphus 旧表清理、历史迁移账本与 JSON 物理校验

**Why:** 2026-12-17 的旧表清理复核与隔离升级验证表明，原地升级的数据库验收存在三类容易混同的边界：

1. **旧表名会被新表复用：** 切库升级时旧表常先加归档前缀或沿用原名，新表随后复用部分历史表名。仅凭表名相同无法推断迁移序号、表结构、主键或业务行一致；按旧清单重跑清理会误删在用新表。数据库控制台的快照与时间点库表目录只证明表名与数量，不能替代逐行对账、读写验证、迁移账本内容或恢复演练；审计查询权限不足也不能作为从未恢复的依据。
2. **旧原生账本回执与空库升级路径不同：** 空库从头执行迁移不会经过历史切换（归档、回填、清理）写入的原生账本回执（`cutover:v3_archive_done`、`cutover:v3_backfill_done`、`cutover:v3_archive_pruned`）。空库升级通过无法证明存量升级与重启不触发未知账本拒绝；且 `schema_migrations` 仅含版本与时间、无签名或来源摘要时，仅靠表行也无法识别结构一致的伪造记录。
3. **真实 JSON 物理检查与业务契约是两层事实：** 应用层接口校验、静态 SQL 文本或无约束测试无法证明 MySQL 物理层 `CHECK` 约束处于 `ENFORCED='YES'`、历史约束在连续升级与重启后未漂移，也无法区分二进制存储限长（`JSON_STORAGE_SIZE`）与序列化文本字节长（`LENGTH(CAST(... AS CHAR CHARSET utf8mb4))`）。反过来，数据库物理限长与外键巡检无发现，也不代表应用契约（如密文绑定、422 拒绝、跨版本回读）通过。

**How to apply:**

| 核对维度 | 可复用验收方法 | 边界与禁止事项 |
|---|---|---|
| 旧表清理与同名复用 | 取切换前、切换中、清理后及当前多时点库表目录逐名比对，区分原名、归档前缀名、持续保留表与后续新增表；另核迁移账本与原清理作业回执。 | 禁止按旧表名清单重删；不要把同采样窗内的新增表归因于清理作业；不要凭控制台目录宣称已完成逐行对账或恢复演练。 |
| 存量账本与升级路径 | 在隔离 MySQL 用原生切换脚本构造“仅归档、已回填未清理、已回填已清理、回执写入中断”起点，升级至目标版本后测重启、重入与离线备份恢复；并测缺前置版本、伪后缀、单独清理和清理后残表四类负例。 | 核验回填依赖归档与核心租户表、清理依赖回填且无残表。最后 `DROP` 与写回执间中断时，不得推断已清理或手工补写账本，须停写核查版本与可见表后从匹配备份离线恢复重试。 |
| JSON 物理检查与契约分离 | 物理层在真实 MySQL 核对 `information_schema.table_constraints` / `check_constraints` 生效状态、全量 JSON 列限长、外键与升级重启后的约束留存；契约层单独经服务入口验收 422 拒绝、历史密文绑定/轮换撤销与多租户跨版本回读。 | 不能用静态结构扫描替代真实 MySQL 物理约束测试，也不能把物理限长通过等同于接口与业务契约通过。 |

**合成验证不等于上线验收：** 隔离 MySQL、合成补丁回放和离线架构检查仅证明该候选提交在隔离库的升级与代码逻辑，不能据此授权真实切换或推断线上已部署；真实权限、对象存储、旧镜像凭据回退、后续新编号迁移及线上业务链路须按实际目标版本单独验收。

## 2026-12-23 新增 JSON 列时怎样区分两种限长

[PR #189 的首次结构检查](https://github.com/world-sim-dev/sisyphus/actions/runs/51104840956/job/157813610843)发现 `scenario_runtime_targets.authority_json` 缺少文本预算。该列已有对象类型和二进制存储限长。MySQL 序列化文本时会转义换行等字符，文本与存储占用会分别触及上限。

**Why**

[最终结构检查器](https://github.com/world-sim-dev/sisyphus/blob/d32a18cd1d085f3bc9a46dff1db19ac3002f2ca4/scripts/architecture/report_final_schema.py#L151-L173)先查模型的 `json_columns` 声明，再核对 MySQL 中已生效的完整文本约束。在隔离库保留旧表，只补模型，报错从 `missing_or_oversize_json_budget` 变为 `missing_or_wrong_json_check`。只看迁移成功或列名，无法验证这两层要求。

**How to apply**

1. 对照模型的字节预算，在迁移里单列 UTF-8 文本长度约束，可空列显式允许 SQL NULL。保留原有的类型、非空和二进制存储约束。参考 [0029 迁移](https://github.com/world-sim-dev/sisyphus/blob/d32a18cd1d085f3bc9a46dff1db19ac3002f2ca4/backend/schema/migrations/0029_runtime_authority.up.sql)。
2. 用同一提交的模型和迁移在独立库从旧版本升级，重放后运行原检查器。另测已记账却缺约束、上限被放宽、约束停用三种情况，核对迁移和严格预检都会停止，恢复后再通过。已应用的迁移有差异时应先核实账本和实际结构。
3. 用应用池权限分别测两个边界。此例上限为 32,768 字节。含换行的样本让文本从 32,768 增至 32,769 字节，存储量保持 16,395 字节。纯 ASCII 样本让存储量跨过上限，文本仍在限额内。分别核对等于上限时能写入，超出 1 字节时报 3819 且拒绝原因指向对应约束。

边界写入在隔离 MySQL 8.0.18 验证。[修正后的 MySQL 8.4 作业](https://github.com/world-sim-dev/sisyphus/actions/runs/51110231207/job/157832625472)通过了最终结构检查。

## 2026-12-23 迁移身份、历史触发器与保留运行账号

**Why**　迁移程序会复查已记账的旧结构。隔离 MySQL 8.0.18 上，同一账号执行 [0016 结构检查](https://github.com/world-sim-dev/sisyphus/blob/d91d7a2d2e7a270bce973f966cc9d17adf595d4f/backend/internal/platform/db/project_history.go#L21-L60)，能看到的七个历史触发器为零时，升级报 `0016_schema_mismatch`。只在合成库改变该测试身份的 `TRIGGER` 权限，原查询从 `[2,11,0,0]` 变为 `[2,11,7,0]`，同一程序随后完成 0028→0029。触发器一直存在。该权限也能修改触发器，不能根据报错直接补权。

**How to apply**

1. 先用实际迁移身份只读核库、账号、角色及可见的历史结构，和独立管理视角交叉核对。七个匹配项只核对名称、时点和部分正文，仍需检查键、列及其他迁移。可见性不明时停止，保留原账本。
2. 分开核对[迁移入口](https://github.com/world-sim-dev/sisyphus/blob/d91d7a2d2e7a270bce973f966cc9d17adf595d4f/backend/internal/workflows/migrate_cli.go#L48-L96)和[严格预检](https://github.com/world-sim-dev/sisyphus/blob/d91d7a2d2e7a270bce973f966cc9d17adf595d4f/backend/internal/platform/db/preserve.go#L129-L167)。仅传迁移连接可以跳过四池账号配置，迁移成功也可能在[第 02 项权限检查](https://github.com/world-sim-dev/sisyphus/blob/d91d7a2d2e7a270bce973f966cc9d17adf595d4f/backend/internal/platform/db/polardb_preflight_grants.go#L10-L39)失败。预检会继续执行后续项，即使 02 或 03 已经失败，08 仍可能写、读、删除[对象存储探针](https://github.com/world-sim-dev/sisyphus/blob/d91d7a2d2e7a270bce973f966cc9d17adf595d4f/backend/internal/platform/objectstore/strict_canary.go#L25-L75)。只读核查时不要运行整套预检。
3. 对照[现行、候选与恢复包的契约](https://github.com/world-sim-dev/sisyphus/blob/d91d7a2d2e7a270bce973f966cc9d17adf595d4f/scripts/release/preserve_evidence.py#L68-L90)。单独升库不会改变旧包的迁移清单。首次跨版本切换须先验证过渡方案和恢复路径。隔离演练中，改表已提交而记账中断时，重试和预检均被拒绝。先停写留证，在确认后续写入保全后，从经验证的一致备份恢复再升级，禁止手工补记账本。

## 2026-12-24 · 直接升级时如何保留四个运行账号

**为什么要拆开看。** [发布构建](https://github.com/world-sim-dev/sisyphus/actions/runs/51559529425)记录中，登录镜像仓库成功，随后前后端的推送同时收到 `insufficient_scope`。已有镜像能拉取，也不能由此推断同一身份可以推送。另一个容易混淆的地方是[迁移入口](https://github.com/world-sim-dev/sisyphus/blob/e41c2d7054bedc804cf2ed6517fba602e07f2056/backend/internal/workflows/migrate_cli.go)。即使没有显式的账号配置参数，程序仍可能从四个连接推导密码并执行账号配置。

**处理方法。** 按[统一私网 CI/CD 方案](https://j0yswlgboxz.feishu.cn/wiki/HdpfwHgpsiC5fPknIimc6fdAnRe)区分构建身份、拉取权限和部署身份。固定应用源码和运行镜像摘要，数据库任务只传入迁移连接和内置迁移目录。需要保留账号时不能把应用的四个连接一起挂进迁移任务。

**丢失回执时。** [新加坡 V5 的单次升级实现](https://github.com/world-sim-dev/sisyphus/pull/200)在排空写入后重读同一 Job 的 UID、模板和版本。放行响应丢失时，接回原任务。数据库任务失败后再按原连接读取迁移记录并核对实际结构。旧结构完整才恢复旧程序，已升级则只启动兼容程序，两者不一致时保持停写。不要用第二次 DDL 试探第一次是否成功。

## 迁移清单摘要如何按字节复算

**为什么**　文件内容相同，清单的字节仍可能不同。旧脚本只写文件名（`basename`），只在行间加 LF。2027-01-02 的静态复算中，恢复仓库相对路径后仍不匹配，末条也补上 LF 才与原冻结摘要一致。保留冻结值，修正清单生成方式。

**怎么核**　固定提交和迁移方向，先对照独立清单核实路径集合、数量及每条路径的出现次数。生成端与校验端要约定同一套字节格式。例如按仓库相对路径（用 `/` 分隔）的 UTF-8 字节升序排列，每条路径只出现一次。每行依次写入文件原始字节的 SHA-256（64 个小写十六进制字符）、两个 ASCII 空格、完整相对路径和一个 LF（`0x0A`）。整份清单用 UTF-8 无 BOM 编码，包含最后一个 LF，再计算 SHA-256。

**单变量反例**　每次从匹配样本开始。只改一个文件的 1 字节并重算，文件摘要和清单摘要都应变化。只删末尾 LF，逐文件摘要应全相同，清单摘要应不符。分别少一项、多一项，均应在核对成员和数量时拒绝。静态一致只能证明这份输入按约定复算匹配，构建、打包和实际迁移仍需各自的执行记录。

## 2026-12-31 混合迁移账本逐项核对

**Why**　切换回执与编号迁移混存时，全表 `MAX(version)` 可能取到回执。虚构例中，中间的“建索引”被“加备注”替换，总数和最大编号都不变。

**How to apply**　按固定提交的加载规则从迁移文件提取完整编号键，逐项比对实存键和出现次数。再按该升级路径的写入逻辑列出必需切换回执，每种恰好一条，拒绝缺项、重复和任何清单外行。固定值逐字比对，动态值按各自原生格式全串匹配。摘要格式合规只说明字段形状正确，只有按原输入和算法重算并比对后才能声称内容一致。

### 全新隔离库如何逐行核账

**复验方法**　全新空库也可能写入切流回执。按上节清单分别核对完整编号键和本路径必需的回执，每条恰好一次。不能凭 `cutover:` 前缀放行，存量升级专属回执也应拒绝。同一快照的 `COUNT(*)` 只用来复核各类行数之和，不能直接与编号文件数比较。

直接分行会把一个含换行的键拆成两个，`strip()` 和过滤空行又会吞掉异常值。用 MySQL 命令行取无表头的单列 `CONCAT('v', HEX(version))`。先分行，每行全串匹配 `v(?:[0-9A-F]{2})*` 后再解码。读取和复核两端都保留原值，不裁剪、不丢空行、不再分行。合成例中，`v` 表示空串，`v20` 表示空格，`v410A42` 表示 A 与 B 之间含换行。三者各计一行并拒绝。空结果、坏帧、解码失败和未知键也拒绝。

**报告实证（2027-01-02 北京时间）**　首次迁移退出码为零，随后按全表总数对账失败，四组检查未启动。未留分类快照，实际行数和构成未知。另一次全新隔离库逐行核得 30 条编号迁移、3 条切流回执，共 33 条唯一记录。该结果只属于新库。

## 触发器定义者与种子行校验

**Why**　假设临时迁移账号创建了写入历史表的触发器。删掉账号后，触发器仍可见，下一次写入却可能因找不到 DEFINER 报 MySQL 1449。迁移账号能看见触发器，也不能证明定义者有权执行。

**How to apply**　撤销临时身份前逐项检查触发器定义及依赖。仍被引用时停止删除，保留必要的专用锁定身份，禁止登录。按触发器读写对象推导最小权限，分别核对定义者与运行账号的全局、库、表、列授权及继承权限。通过运行账号在隔离副本触发写入并核对历史结果。同库重启后再读定义者、锁定状态、授权和触发器元数据，复验写入。分别对照创建时连接的 COLLATION_CONNECTION 和库的 DATABASE_COLLATION，各自与基线比，两者不同本身不足以判错。依赖悬空、权限越界或出现无法解释的漂移即停止放行。

另设空库和已有种子行的副本，固定同一迁移版本，分别记录初始条件和校验结果。例如空表无法覆盖旧行缺少必填值的情况。存量组要逐行验证回填与约束，缺组或校验失败就保留该组现场，不用空库通过替代。

## 查证入口

- 源码与脚本路径（以目标分支/PR 为准）：`docs/architecture/data-architecture-v3.md`、`backend/internal/platform/db/upgrade_ledger.go`、`backend/internal/platform/db/json_limits.go`、`backend/internal/platform/db/history18.go`、`backend/internal/platform/db/v3_credential_import.go`、`scripts/ci/verify_history_0018.sh`、`scripts/ci/history_v3_cases.sh`、`scripts/ci/verify.sh`。
- 现有作业与文档指针：[旧表清理作业](https://github.com/world-sim-dev/sisyphus/actions/runs/49508632601/job/152417250762)、[Sisyphus 平台](../README.md)、[项目隔离与历史证据验证](project-isolation-and-historical-evidence.md)。
