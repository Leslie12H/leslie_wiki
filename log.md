# 时间线(append-only)

> 每次 ingest / 重要变更追加一行。格式:`## [YYYY-MM-DD] 操作 | 摘要`

## [2026-07-02] init | 初始化 wiki 骨架:domains(vidmuse 全景+5系统)/ disciplines / global / _template + schema(CLAUDE.md/AGENTS.md)+ index.md
## [2026-07-02] ingest | 梳理 vidmuse-admin 2026-06 知识地图,新增 Test Center V2 MCP / VidMCP auth / CDN / admin harness 页面,并更新 index 与 vidmuse 全景
## [2026-07-02] refactor | 将 Test Center V2 MCP / VidMCP auth / CDN / harness 页面下沉到 domains/vidmuse/admin/,避免 admin 子系统知识冒充 Vidmuse 全域知识
## [2026-07-02] ingest | 从本地 aion/zeus/vidmuse.ai 三仓库扫描并回填 Vidmuse 全景、三张 system 页和 repo scan reference
## [2026-07-02] correction | 确认 Vidmuse 产品 API 事实源是 vidmuse-zeus 而非 zeus,并将 /api/v2/threads 链路修正为 vidmuse.ai -> vidmuse-zeus relay -> AION /public/api/v2/threads
- 2026-07-06 ingest: 2026-07-06-test-center-v2-audit(Test Center V2 全链路审查 P0 结论:dedupe migration MySQL 自连接跑不过/credits 门控不对称/cancel_run 全量重算污染)
- 2026-07-23 ingest: 开新域 domains/maxwell(Agent 平台 + Quality eval 域),写入 README + quality-eval refs;背景:与 Anthropic demystifying-evals 文章做差距分析
- 2026-07-24 update: quality-eval refs 补交互设计结论(v4 原型指针、三层对象模型、能力地图=聚类标签、爬山日志、影响面 gate)
- 2026-08-31 ingest: monitoring-dashboard-window-and-day-semantics(线上监控处置大盘三套"天"的时间基准 + 全量 vs 窗口计数;修了 UTC/UTC+8 桶错位、新增 window_incident_count/window_problem_count 与 day_basis、删掉分页数据算出来的假火花图)
- 2026-08-31 ingest: admin-scheduled-report-mechanisms(admin 两套定时报表机制:外部 /cron 端点 vs 进程内 asyncio+next_fire_at;BugBotConfig.schedules 是没人读的死配置;app.py startup 有一道提前 return 的总闸会静默吞掉新后台循环;FeishuMessageClient 的 webhook_url 优先于 chat_id)
- 2026-09-02 ingest: thread-analytics-read-path-3s(Thread Analytics 8 个 Tab 30 天做不到 3 秒的读路径体检:聚合在 Python 逐行合并 MEDIUMTEXT JSON、四类指标五套完整性定义、campaign 级 fail-closed 脏门禁、outcome 窗口判断不传 end_time;方向=小时事实派生日投影+单一发布契约)
- 2026-09-02 update: thread-analytics-read-path-3s 补最终方案 v2:放弃日投影路线,改为 Thread 级窄事实表 + MySQL 直接聚合 + 读时排除过滤,退役小时表/日表/脏队列/维护锁;五步落地与决策门
- 2026-09-02 update: thread-analytics-read-path-3s 补实测证据(小时合并 30 天 1.59s;latency 明细路径无 N+1;漏斗明细路径 execution_summary_json 真 N+1)与 v3 两层设计(窄事实 + 派生日聚合 + 行数路由)、探针 SQL 位置
- 2026-09-02 update: thread-analytics-read-path-3s 补强候选根因:排除规则 NOT EXISTS 的 collation 不一致(规则表 DDL 未显式 COLLATE)导致规则表索引失效、外表逐行全扫;修法 DDL 对齐 + hash anti-join
- 2026-09-02 update: thread-analytics-read-path-3s 生产实测定根因:随机主键聚簇 + 胖行 → 30 天聚合 67k 次随机页读 13.4s(覆盖索引 COUNT 仅 93ms);规则表 collation 0900_ai_ci vs 事实表 unicode_ci 已确认
- 2026-09-02 update: thread-analytics 实施启动(分支 feat/thread-analytics-facts);Q7b tool_usage_metric 30 天 400 万行 → Tool 日聚合纳入首期,跨日 project 去重口径变化待业务确认
- 2026-09-02 correction: 漏斗明细 N+1 在 main 6cf0e384c 已修(调用方批量预加载),E3 复现绕过了调用方;批次 0 去掉该项
- 2026-09-02 update: thread-analytics 实施进度:批次 0/1 与读路径前两个端点已提交(6 个提交),漏斗/Credits 进行中;部署 runbook 定稿
- 2026-09-02 update: thread-analytics Tool 家族读路径改混合窗口(整日日表 + 零头明细 + UNION 去重),消除整日约束;模版/实验/规则接线子任务进行中
- 2026-09-04 ingest: evolve-agent-preset-business-scoped(maxwell EVOLVE 调优 Agent 单 Preset 写死跨业务不可用;根因链 + 平台模板/托管实例方案指针);maxwell README 补 Quality→EVOLVE 演进一句
- 2026-09-04 update: evolve-agent-preset-business-scoped 方案改 v2(evolve-server 当门面 + 会话表映射目标业务,不改 agent-server;否决 v1 模板复制)
- 2026-09-04 update: evolve-agent-preset-business-scoped 补两条:API Key 只能建 business 可见 Thread(门面需自做账号隔离);Variant 应用固定在被测侧适配器,否决影子 Preset
- 2026-09-04 update: evolve-agent-preset-business-scoped 补闭环差距分析指针(候选=基线、L0 证据路径两个沉默错误)
- 2026-09-07 add: analytics-maintenance-historical-rebuild-pressure(PolarDB writer 报警根因=旧维护调度器 30s 逐日重建 62 天+审计也重写;方案=退役旧路径+新路径冻结线 14 天;分支 feat/analytics-retire-maintenance-rebuild ad24be39b)
- 2026-09-07 update: analytics-maintenance-historical-rebuild-pressure 阶段 2 落地(b5295d470 删 maintenance 容器、FEATURE_SYNC 默认 false、observability 循环迁入 Worker 主容器;H=14 拍板)
- 2026-09-07 add: evolve-original-design-vs-current(原始 index.html 方案对象→当前 artifacts/表/Studio 映射表;Base 缺失、探索期 Frozen Facts 空白)
- 2026-09-07 update: evolve-original-design-vs-current 补 EVOLVE 会话页无 File Explorer 的根因(门面无 files 代理、物理 Thread 不下发、Preset 无文件工具)
- 2026-09-07 update: analytics-maintenance-historical-rebuild-pressure 第三轮:读侧五端点 daily_rollup/hourly 兜底下线(unsupported+reason)、legacy 日表写入开关默认关、hourly rollup 关、tool_daily 当天读明细+闭合日去抖消费;PR #853
- 2026-09-07 update: evolve-original-design-vs-current 补执行目标自助接入+草稿层落地要点(分支 feat/evolve-executor-onboarding,两份设计文档指针)
- 2026-09-08 update: 知识库维护规则改为相关改动检查后自动 commit、push（用户明确授权）；同步 Codex 全局入口，限定 wiki 范围并保留无关工作。
- 2026-09-08 add: timeline-preview-duration-and-export-version，记录 Take Me Over 核验入口及预览时间码与历史导出版本的证据边界。

- 2026-09-08 ingest: Suno media_urls MCP 三路回归 Case、证据入口与工具成功/音频解码验收边界。

- 2026-09-09：录入 VidMuse 接入 EVOLVE 的 A2A 执行器契约指针与评测/调优边界；本地代码核对，未实施。
- 2026-09-09：补充 VidMuse plugin GitHub 发布、AION revision cache、Zeus 创建幂等与 Maxwell 多轮契约指针，形成外层 A2A 服务设计。

- 2026-09-09：新增旧 Quality 退役核验指针，区分代码退出、物理清理与数据库删除证据。
- 2026-09-09：VidMuse A2A 与 Plugin 分支隔离完整方案写入飞书自迭代目录并回读核验；记录用户要求先方案后实现。
- 2026-09-09：审计 origin/main 调优 Agent 运行逻辑（Prompt/工具 schema/草稿层/Studio 联动），录入 8 点不合逻辑处与改法优先级。
- 2026-09-09：补记 orchestration-v4 Prompt + 7 Skill 已上线但本地未提交，对照审计 8 点标注哪些已解。

- 2026-09-09：修订 VidMuse A2A 执行器：独立仓库、接口复用与候选版本执行分层，补架构图指针。

- 2026-09-09 ingest: Kling billing/500 case 原始 SLS 根因与请求字段证据，见 domains/vidmuse/pitfalls/kling-billing-missing-resolution-20260909.md。
- 2026-09-09：新增 EVOLVE 对 Maxwell 调优接应项目页，记录三项拍板与第二轮待追加清单。
- 2026-09-09：EVOLVE 调优接应第二轮完成并复核，记录 agent-server 阻塞点与遗留。
- 2026-09-09：录入 EVOLVE 判卷解释、候选优化及业务 Judge 配置兼容的实现和验收指针（PR #269）。
- 2026-09-09: PR #269 review regression pointers added; fix status follows PR.
- 2026-09-09: PR #269 fixes and Prompt/Skill audit validation pointers added.

- 2026-09-09：补充 PR #269 DEV 发布记录、调优业务资产入口及逐文件读回核验方法。

- 2026-09-09：记录 EVOLVE 抽屉溢出与完整展示验收方法，补充真实组件、长文本及窄屏验证指针。

- 2026-09-09：记录 EVOLVE remote_running 重试转换 Bug、持久化恢复验收及未评分 Run 的展示口径。
- 2026-09-10：记录 EVOLVE 三轮升级已随 PR #269 合入 main；剩余为 agent-server 侧接口与线上 Prompt/Skill 同步。

- 2026-09-10：录入 EVOLVE 全流程稳定性审计指针，记录四个本地缺陷复现，并纠正草稿确认校验的旧结论。

- 2026-09-10：补充 EVOLVE 五类稳定性修复与回归验收指针；区分本地模拟、临时 PostgreSQL 验证和未执行的真实部署/重跑。

- 2026-09-10：补充 A2A 取消拒绝不等于终态的 Adapter 回归指针，以及中断恢复不编造超时原因的边界。
- 2026-09-10：录入 Workflow Catalog 的 Thread/Plugin 排查指针，强调检查字符串 null 过滤与真实目录状态。
- 2026-09-10：补充 Test Plugin Workflow 发布验收指针：ZIP 导入能力边界、源码哈希、Runner 挂载和目录查询。
- 2026-09-10：核对已部署 Runner 固定启动时 Workflow Catalog，补充文件发布与旧 Thread 重载的分层验收指针。

- 2026-09-10：记录报警历史 Problem 标题与当次报告不一致的核验指针及摘要口径。

- 2026-09-10：补充 EVOLVE PR #273 合并与 DEV 发布 34439061069 的验收指针，区分发布健康验证与未执行的真实评测重跑。
- 2026-09-10：记录飞书秋招表插列与合并公司行导致的同步偏差，补充按表头读取、状态优先及写后幂等核验指针。
- 2026-09-10 ingest：报警日报证据丢失链路，记录输入、综合、渲染与真实语义验收边界。
- 2026-09-10 ingest：EVOLVE 长程任务确认环节自动应答方案指针，记录 input-required 判失败现状与 Responder Method 推荐。
- 2026-09-10：核对 Workflow Thread 重启仍绑定旧 revision 缓存，补充实际 Plugin 缓存目录与版本发布验收指针，纠正重启即加载源目录的假设。
- 2026-09-10：Interactive Responder 方案同步到飞书文档，指针页补链接。
- 2026-09-10：补充 Test Workflow 正式 Git 发布、DEV revision 缓存和目标 Runner 重建后的三项 Catalog 验收指针，不包含真实生成验收。

- 2026-09-10 ingest: EVOLVE 已接收输出与未冻结 EvidenceSet 的展示差异；CAS 具体竞争写入仍待定位。
- 2026-09-10：补充 Workflow 返回体与 envelope 限额、重复 context 和摘要精简的代码及 PR 指针。

- 2026-09-10：补充 EVOLVE 失败 Run 的 SQL 审计定位、读写分离一致性证据及单处理器旧读取复现；保留绑定参数未采集的证据边界。

- 2026-09-10：补充 EVOLVE CAS 恢复修复 PR #276、同名 Worker 接管保护及测试边界。

- 2026-09-10：录入 Admin 服务 JWT 的部署契约与账号池鉴权验证指针；不记录凭证。

- 2026-09-10：记录 EVOLVE v2.2 工作台单提交、原型契约边界及真实组件浏览器验收指针。
- 2026-09-10：EVOLVE 能力升级方案 v2（业务贴合/优化策略/Agent 在环应答）写入仓库并同步飞书，指针页补记。
- 2026-09-10：EVOLVE 能力升级 P1–P4 拍板记录与子 agent 实施分支登记。
- 2026-09-10：评估 VidMuse A2A 执行器飞书方案，记录 Variant/receipt 合同与 EVOLVE 现有实现的冲突及对齐建议。

- 2026-09-10：记录独立 VidMuse Executor P1 的本地实现、离线验收入口及 Variant 判级、A2A wire 和 jsonb 哈希边界。
- 2026-09-11：EVOLVE 能力升级 P1–P4 合并为单提交 2d6c2945，验证全绿；迁移 0007–0010 与 agent-server 侧仍待人工/跨团队。
- 2026-09-11：EVOLVE 四阶段迁移合并为单个 0007_evolve_capability_upgrade.sql，避免重复重建同组 CHECK 的回退式中间态。

- 2026-09-11 新增 VidMuse Git 候选准备入口，记录基准预算、真实内容 fixture 与版本实读边界的复核指针。
- 2026-09-11：EVOLVE 能力升级开 PR #281；记录 squash 基线前移与 code-review 审错分支两个坑，及三个子 agent 接缝阻塞问题。
- 2026-09-11：核验独立 plugin_id 部署后复用创建 API 的路径，补充账号覆盖、模板限制和整仓部署边界；修正版本扩展必需的假设。
- 2026-09-11：补充 VidMuse 候选仅 DEV 发布约束、产品账号与 Token 边界、公共依赖独立版本及同名 Skill 覆盖核验指针。

- 2026-09-11：登记 9–10 月 OKR 中照野的独担/共担/兜底边界，串联 O2 跨团队阻塞与 O1-KR4 报警前置缺陷。

- 2026-09-11：开 sisyphus 域，登记 quality_dashboard 日投影表、发版门禁模型、Agent Token 与 cron 触发器，并标注调度模型不可套用 admin。

- 2026-09-11：核验生产 Tool 日汇总反复标脏及前端拒收 updating；记录只读证据与修复边界。

- 2026-09-11：追加生产 Worker 500 行日志样本及量化边界，区分重复分析、待更新数量与数据库负载。

- 2026-09-11：补充 Tool 指标完整发布快照的实现指针和 InnoDB 一致性读取注意事项；本地验证，未部署。

- 2026-09-11：补充 PR 871 review 指针；已修部分无效写读，仍未通过生产降载与展示验收。

- 2026-09-11：记录 #870 增量贡献设计指针，解释全日替换与项目引用计数边界。

- 2026-09-11：生产 Admin 只读表清理审计；登记候选及代码/运行态证据边界，未删除表。

- 2026-09-11 ingest：监控 Agent 不认领定位至 MCP GitHub App 仓库范围校验；记录生产只读证据与恢复边界。

- 2026-09-11：用户确认新增仓库权限；记录 readiness 改子集检查、保留工具白名单的实现指针。
- 2026-09-12：补充 Executor 服务部署交付物、监听/健康检查、独立数据库与候选发布分层的源码核验入口。

- 2026-09-12：核对 Maxwell 主干 4a91b778 的业务 Preset 评测入口，记录 maxwell_preset / external_a2a 的选择和执行证据边界；未登录核对目标配置，未登记或执行评测。

- 2026-09-12：按用户澄清纠正 Nextplay 是被测目标、所给 Preset 是外层执行器；补 external_a2a 派发和结构化回执源码边界，未登记或运行。

- 2026-09-12：核对 Nextplay 外层执行器 AppKey 获取与最小权限；绑定尝试停在登录，未登记或预检。

- 2026-09-12：从 UI 核对 Nextplay 与影游a2a 是两个业务，纠正评测登记位置与 AppKey 归属，补充 Card 同源门禁源码指针；实际接口 URL、绑定修复与真实执行仍待验证。

- 2026-09-12：读取影游a2a 外层 Candidate Runner 的实际 Prompt 与 Skill 绑定，补输入基准、完整候选及 Runtime 文件证据的适配核验指针；未读脚本或执行测试。

- 2026-09-12：通过单次只读 GET 与 ACK/CDN 控制台确认外层 Card 宣告回源 origin，补回源协议、公开请求头与文件证据源码核验指针；未修改云配置、部署或发起 Nextplay 测试。

- 2026-09-12：核对部署版 EVOLVE 同源失败未缓存客户端且未发送任务；补下次重取 Card 与 uncertain 错误分类边界，无需为该失败重启或重登记。

- 2026-09-12：录入监控 GitHub App 配置定位及定向导出指针，记录 ACK Secret 注解导致模糊行定位泄露的实踩坑；未保存凭据。

- 2026-09-12：复核部署版和主干的 JSON output 持久化与判卷链路，纠正通用文件下载管线是接入前提的建议；补 preflight_failed 复用方案，未改业务代码。

- 2026-09-12：核对 17:22 外层预检 Trace，确认 skill_load 后 ask_user 导致 input-required 并被取消；未调用内层，补 probe 分支与绿色可达性的验收边界。

- 2026-09-12：记录 EVOLVE 连接预检实现 9c09993b，以 Card-only / HTTP 单次协议 POST 替代合成能力探测；未知能力允许真实试跑，保留运行回执比较保护，旧 Nextplay probe shortcut 建议标记为被平台改法替代。

- 2026-09-12：记录 EVOLVE PR #287 合并与 DEV 发布 34686981214，核验 Studio 构建 193、API/Worker 镜像及原影游a2a 执行器 Card-only 复验通过；未发起 Nextplay 真实评测，另记按钮旧 tooltip 指针。


- 2026-09-12：记录 Nextplay 首轮工作区与执行目标列表刷新核验，补 Creative Production Agent 的协议读取和 Case 场景纠正指针；目标、基准方案、Judge、Case 修订草稿 v2 已保存但未冻结，基准待选定，未发起真实初评或候选运行。

- 2026-09-14：核对 Nextplay 判卷失败的 UI 与主干，定位 Maxwell Judge 依赖仅由 Maxwell Agent 登记初始化的业务凭据；纠正 endpoint 表单及 A2A Token 混淆，未改配置或发起 Run。

- 2026-09-14：记录 EVOLVE 判卷授权独立初始化修复及回归入口，保留 A2A 执行器与业务模型权限边界；本地修复未部署。

- 2026-09-14：记录 EVOLVE PR #288 合并与固定提交 DEV 发布核验；API/Worker 滚动更新和 Studio 196 入口已确认，未创建判卷凭据或真实 Run。

- 2026-09-14：记录 Nextplay Trial remote_interaction_required 追溯、交互配置检查入口和已判卷误标；远端实际问题待核实。

- 2026-09-14：从远端会话确认 Candidate Runner 索要替换包，尚未启动 Nextplay；补充初评与候选输入契约不匹配的根因。

- 2026-09-14：下载并静态审查 Runner 包，确认底层支持无 patch 基准物化及三项后续能力边界。

- 2026-09-14：记录双仓库本地修复、26 项 Runner 回归、冻结传递测试和排版预览，线上未发布。

- 2026-09-14：记录 nextplay-eval 正式构建入口、基准模式资源部署及回下载核验边界。

- 2026-09-14：核对现有 A2A 包装运行与 Dataset 执行器，记录 NextPlay 基准接入最终实施计划。

- 2026-09-14：录入 NextPlay Benchmark 实施指针；记录模型目录校验与实际生成的区别、温度兼容修复及未完成项的代码位置。

- 2026-09-14：核验 Maxwell main 部署 34824272805 成功、Studio 200 和原 Runner Skill/Prompt 更新；真实 Trial 验收仍待执行。

- 2026-09-15：录入 EVOLVE 两条——aggregationPolicy.errorPolicy 取 fail 时执行错误被算成质量 FAIL 的破口，以及只拒新 Run、保历史回放的修法；模型用量记账口径（未知不等于 0、只记录不决策、不折算金额）、判卷与非判卷两族指标的分家理由，以及 context 带外 Recorder 为何不改 Method 契约。

- 2026-09-15：录入 PR #299 通用平台审查指针，保留审查提交与 Benchmark、CAS 引用闭包、外部 Method、Studio 参数传递的复验方法。

- 2026-09-15：补充 [EVOLVE 通用平台审查指针](domains/maxwell/refs/evolve-generic-platform-review.md) 的外部 Method 完整闭环和 Benchmark 旧版资产回归入口；修复和 CI 状态仍以 PR #299 为准。

- 2026-09-15：补充 [EVOLVE 通用平台审查指针](domains/maxwell/refs/evolve-generic-platform-review.md) 的 PR #299 DEV 发布、0008–0010 迁移与 Studio 207 核验入口，以及按组件判断发布和固定 ref 的复用方法。

- 2026-09-15：录入 Nextplay Benchmark 导入与评分核验指针；真实源导出、Go 准入、UI 和跨 Work 边界，未声明线上导入或真实评测完成。

- 2026-09-15：追加 Nextplay 能力卡诊断指针：旧 probe none 被误判不可用，真实结构化 Trial 与声明更新链分别核验。

- 2026-09-15：录入 PR #300 发布边界：同事务 ALTER/INDEX 持锁、保留增量结构回滚、完整 GitHub 资源预览和 DEV 只读预检证据。

- 2026-09-16：录入 [EVOLVE 报告与结果语义审查](domains/maxwell/refs/evolve-pr302-review.md)，保留 PR #302 五类可复现问题的代码与验证指针；未修改业务代码、合并或部署。

- 2026-09-16：追加 [PR #302 修复回归入口](domains/maxwell/refs/evolve-pr302-review.md)，记录 amend 提交与真实 Axios、Store、SSR、HTTP/MCP 授权测试位置；未合并或部署。

- 2026-09-16：追加 [PR #302 main 发布核验入口](domains/maxwell/refs/evolve-pr302-review.md)，记录 main bd69eefe、DEV 工作流与 Studio 212 来源，区分服务部署和真实评测验收。

- 2026-09-16：录入 [Nextplay Runner Thread 绑定失败](domains/maxwell/pitfalls/nextplay-runner-thread-preset-binding.md)，保留实际失败与冻结 Judge 核验指针，区分外层完成、内层执行和判卷。

- 2026-09-16：补充 [Nextplay 导入闭环核验](domains/maxwell/refs/nextplay-benchmark-import-audit-20260915.md)，记录正式 Go 准入产物入口、来源标签转换、Case 草稿与阶段门槛、Studio/共享 Agent 隐藏题边界；不声明线上导入或评测完成。

- 2026-09-16：追加 EVOLVE 会话加载 9 月 9 日业务 target-recon 的哈希匹配证据，说明服务发布与业务 Skill 同步边界。

- 2026-09-16：核验并记录 EVOLVE 实际共享资源业务、10 Skills/核心 Prompt 同步及 Runner Preset 绑定修复包回读；保留原运行配置，业务端到端复跑另行核验。

- 2026-09-16：单条线上回归证实 Runner 创建 Thread 的 presetId 修复生效；目标另行违反文字限定，停止并保留失败证据，未声明评测通过。

- 2026-09-16：录入 Nextplay 评测与调优验收入口，区分运行准入、证据充分、D1–D5 判卷及真实候选对照。

- 2026-09-16：录入 Judge 参数拒绝被掩盖为 judge_unavailable 的排查方法与保存证据重判指针。

- 2026-09-16：录入自由画布抽卡导出的源表/代码指针、长字段与飞书回读验收方法、选片证据边界。

- 2026-09-16：补充自由画布当前展示版本匹配、自动激活语义与飞书最小改动核验指针。

- 2026-09-16：录入 Analytics Worker 超大历史聊天 OOM 根因与 PR #884；区分输入隔离、完整分析和生产恢复验收。

- 2026-09-17：录入 Sand Eval / Sandworm SQL 与锁排查入口，保留固定窗口证据指针，区分锁获取失败、状态提交冲突与连接池耗尽。

- 2026-09-17：录入 Sand Eval 本机启动指针，记录集群配置来源、pnpm dayjs 依赖解析与前后端分层验收。

- 2026-09-17：录入 Sand Eval 角色与工作流指针，区分角色配置、任务任命、导航视角及质量完成与交付边界。

- 2026-09-17：记录 Sand Eval 多角色实测与派题时间精度冲突核验指针，保留部分写入现场；后续质检被阻断，未声称全流程通过。

- 2026-09-17：补充 Sand Eval 自动化运行入口与 PR #1287 指针，区分隔离服务/DOM 测试和真实资源只读证据。

- 2026-09-17：记录 Sand Eval 质量中心测试数据构造与验收入口，区分任务内 QcCard 队列与中心分配。

- 2026-09-17：录入 Test / Prod 与短期验收候选的流程建议，明确验收 SHA、hotfix 同步和单环境并行限制；未修改业务仓库。

- 2026-09-17：补充 Sand Eval 真实 HTTP E2E 和实际 UI 断言入口，记录前置失败阻塞、未实现变体及脚本版本证据边界。

- 2026-09-17：依据用户确定流程新增 Test/Main Cherry-pick 团队规范，明确上线候选、回合部署回归及责任；旧短期候选建议标记未采用，未修改业务仓库。

- 2026-09-17：创建并回读飞书《团队研发与发布规范》，涵盖八节流程和上线回合检查单；云文档链接录入规范页。

- 2026-09-17：补充 Sand Eval 生产派题时间核验与截图指针，明确 CLI 不建 wave 的入口差异，避免误报页面缺陷复现。
- 2026-09-17：补 Nextplay Case 导入 400 的本地正式 HTTP 复现与管理导入修复指针，区分线上症状、本地测试和未发布状态。

- 2026-09-17：记录云效多需求分支自动生成 release 的官方调研指针及现有团队流程边界；未实施迁移。

- 2026-09-17：录入 Sand Eval 测试发布空窗诊断入口，区分 Web Recreate、QC 激活二次 rollout 与生产滚动更新；未将测试证据推断为生产故障。

- 2026-09-17：补 Sand Eval 测试站 ALB 503 现场闭环：Web 先降零、新 Pod 等调度 3 分 35 秒、Ready 后公网恢复；调度等待原因仍未定。

- 2026-09-17：补 Eval scheduler 日志：目标 Pod 选点绑定仅 31ms、578 个可用节点；同窗 5060 次调度尝试与 4441 次离线任务失败，区分确定事实与拥塞解释。

- 2026-09-18：补充 Sand Eval 普通题 HTTP + Playwright 自动化入口、前置阻塞分类、两轮下发统计和独立队列复验方法。

- 2026-09-18：录入 Sand Eval 接口观测代码指针与统计边界；SLS 看板为待实施方案，现网采集尚未核验。

- 2026-09-18：补充 Sand Eval 全新任务串行分配复验指针，区分首次异常、自动恢复和最终质检可用性；保留共享测试库隔离边界。

- 2026-09-18 ingest：高光题型素材备注测试入口；记录三条对照素材与导入、下发、派题、题面预览的验证边界。

- 2026-09-18：记录 Sand Eval 旧任务答题卡地址的路由诊断与两个遗漏入口，业务代码未改动。

- 2026-09-18：追加 Sand Eval 下发/预览 API 前缀错配、fetch 边界回归与 PR #1350 指针。

- 2026-09-18：补充 Sand Eval 404 修复测试部署与创建回读证据，以及题目包总列表 new_task/new-task 剩余死链指针。

- 2026-09-18：记录 main 回合 test 时新题型缺失集成项的检查指针与 PR #1354。

- 2026-09-18 ingest：补充 Sand Eval 全轮 API 重跑证据入口及归因方法，区分异步恢复、HTTP 超时、角色流转遗漏、导出配置与测试对象外部修改。

- 2026-09-18：录入 Sand Eval 返修与反馈测试夹具构造及真实标注员验收指针。

- 2026-09-18：记录 Sand Eval test 自动部署与 main 回合的实现准备指针，区分本地改动、仓库权限及实际生效。

- 2026-09-19：记录题面预览与下发范围的区别及重复素材核验入口。

- 2026-09-19：核验告警日报三次模型请求超时，记录 AWS 访问拒绝、PIP EOF/503、重试耗尽及 SLS log 未索引的排查指针；未补发或修改生产。

- 2026-09-19：EVOLVE v3 前端可用性整改后记坑：任务→执行器要读 TargetProfile.executorRef 而非 targetRef；会话列表慢在前端 N+1 补读标题；sessions executorRef 实按 target_ref 匹配；视觉对齐 Studio tokens。

- 2026-09-19：补充 Sand Eval 新版退回场景的角色资格与标注员页面核验指针。

- 2026-09-19：记录 Sand Eval MP4 附加数据轨导致时长歧义的证据、浏览器未复现边界及本地重新封装验证。

- 2026-09-19：录入 Sand Eval 质检嵌套布局、账号列表分页与隐藏预览焦点冲突的代码和 PR 核验指针。

- 2026-09-19：录入 Sand Eval 发题历史场景与发布回执/历史计数分开验收的证据指针。

- 2026-09-19：记录测试分支重建及 PR #1418 自动 merge、SHA 校验和显式部署触发的核验指针。

- 2026-09-20：核对测试服务账本和空间类型审计，纠正发题历史场景的漏记误判与记录数相加错误。

- 2026-09-20：记录 Caption 质检滚动差异与 PR #1447 修复入口，覆盖展开对比、普通/展开吸顶和正文顶部边界。

- 2026-09-20：录入影游 Agent Benchmark 综合评测报告（9.19）的结论与下一轮协议清单，作为评估 EVOLVE 能否承载 Nextplay Benchmark 的对照入口。

- 2026-09-20 ingest：Sand Eval 自动复验派回的生产场景与证据入口；区分原检查停止事实和正式报告，指向可重查的运行记录。

- 2026-09-20 ingest：补充 Sand Eval 复验抽题的稳定身份对照方法，以及 50 抽 10、3 题必检生产场景的证据入口。

- 2026-09-20：录入 Caption v6 题目详情 500 的上下文契约排查指针，已核验生产堆栈与运行容器代码。

- 2026-09-20：核验 Caption v6 错误引入于 bd19eca67，PR #1446 合入；区分前置整题重构、回归引入与生产上线时间。

- 2026-09-20：记录 Caption v6 整题契约修复候选 c02848017 与本地验证入口，PR/Gate/上线待后续核验。

- 2026-09-20：只读核验 Caption v6 存量派发配置，确认候选新增人数锁定策略不兼容；留存两次查询和候选校验依据，未改生产。

- 2026-09-20：v6 候选 c3ced3f20 移除新增人数锁定约束，历史配置回放通过且无改写；生产未变更。

- 2026-09-20：记录云度测试任务 Sand 退回后直接验收、重新交接未进入自动复验执行队列的证据指针。

- 2026-09-20：记录生产 1000 题复验快照已冻结但执行未登记造成范围冲突的证据与恢复边界。

- 2026-09-20：记录 Caption 回交成功、未生成自动执行，以及 Sand 手工复验动作仍可用的运行服务证据。

- 2026-09-20 | ingest | 更新 Sand Eval 两条自动复验修复候选代码与回归指针；保留 Gate、部署及存量恢复边界。

- 2026-09-20：补充 Sand Eval 固定整改提交意图、自动回交请求版本与逐条提交中断回归入口，见 `domains/sandai-data-smith/refs/sandeval-auto-reinspection-verification.md`。

- 2026-09-20：补充正式环境 Sand 直接验收回交自动派回原质检员的独立场景、部署和浏览器验收证据指针。

- 2026-09-21：记录生产任务新版质检完成、旧详情读取QcCard/QcRound导致空批次的证据与修复边界。

- 2026-09-21：完成固定main的新旧质检详情兼容方案，并核实新版amendment与旧amended结论的精准对应。

- 2026-09-21：扩展新旧质检兼容方案至概览与答题卡分析，记录全量卡/取值索引、时间归因和查询性能验收边界。

- 2026-09-21：补充高光待标注场景证据指针，以及发题范围校验变化的原草稿恢复方法。

- 2026-09-21：记录切片标注场景的完整附件与媒体映射核验方法，保留真实播放和未提交入口。

- 2026-09-21：记录秋招雷达公共岗位与私人投递隔离的泄露路径、平台身份边界及权限回归方法。

- 2026-09-21：补充构图待质检入口，区分答题完成与批次提交质检，验证3题待检查工作台。

- 2026-09-22：补充 Sand Eval 多进程质检恢复与取连接阶段归因方法，保留已证实并发和未验证恢复幅度的边界。

- 2026-09-22：记录 CI 收窄时文档清单和生成器依赖造成的间接门禁，以及分类样例与失败聚合核验方法。

- 2026-09-22 ingest：Sand Eval 整包提交禁用，记录重新分批旧 scope 重复汇总的只读排查指针。

- 2026-09-22：补充整包重复案例转派审计，区分同一工作项与不同答案版本。

- 2026-09-22：新增 VidMuse 访问日志核验入口，区分内部 Nginx sidecar 与网站 ALB 入口，保留生产未核验边界。

- 2026-09-22：补充 Sand Eval PR #1673 漏掉整包持久化前批次过滤、导致 `SOURCE_SCOPE_CHANGED` 的代码复核指针。

- 2026-09-23：补充 Sand Eval 最新主线仍漏正式交接执行、Sand 批次续跑与成果资格三处 live batch 口径，并记录本地修复提交与未部署边界。

- 2026-09-23：记录 Sand Eval 负责人代交接接口因运行时属性名错误直接 500、未进入 QualityError 门禁的诊断方法。

- 2026-09-23：补充 Sand Eval 已完成批次恢复由负责人直接分配、标注员交接不再作为分配门禁的产品裁决与本地修复指针。

- 2026-09-23：更新 CI 精简方法，加入叶子测试定向、共享夹具回退全量、Collect 负向依赖边界及过期部署成功跳过原则。

- 2026-09-24：补充 Sand Eval 分配计划与真实质检待办数量不一致的排查口径，要求同时核对检查任务、当前提交链和本人工作台。

- 2026-09-24：补充 Sand Eval 整包显示待提交但按钮禁用的 `RECIPIENT_UNRESOLVED` 排查，区分验收数、整包生成与唯一负责人配置。

- 2026-09-24：补充 Sand Eval 手动退回后旧质检轮次保持只读、编辑权迁移至后继复验轮次，以及旧链接状态投影/跳转缺口的排查口径。

- 2026-09-24：Ingest Sand Eval 检查读取与保存性能源码核验入口，补充报告批量读取、范围复用、索引构造与动态校验边界，并纠正旧观测页不能代表当前 ARMS 覆盖；未改业务代码或验证线上收益。

- 2026-09-24：复核报告批量读取与 Sand 保存分组定位方案，补记重复读取风险、无关组深度校验的行为变化及定位完整性测试指针；未实施业务代码。

- 2026-09-24：补充 Sand 批次报告读取优化的仓内实现 Note 指针，以及批量依赖读取前保留循环引用错误的校验顺序；实现、CI 与线上收益分别核验。

- 2026-09-24：补充 PR #1839 上线后固定窗口报告指针、负责人全量页码统计的源码入口、请求参数构成与共享连接竞争的因果边界，以及 ARMS 分页和 Nginx 去重口径。
- 2026-09-24：补充 leader 与 leader/progress 的独立调用链、live 重复范围读取、页内并发和统一取消的核验指针，以及连接 setup 前空档的归因边界。
- 2026-09-25：核验 Sand Eval 生产迁移后旧 SLS 看板无实时数据的原因，记录新项目日志库与重建的 API 看板入口；后续迁移须先核对 ACK 与 SLS 采集映射。

- 2026-09-25：补充 Sand Eval 提交链 trace、整包规模、恢复重试及 SLS 通配覆盖核验指针。

- 2026-09-25 ingest：派题性能六项证据入口；记录部署路径与 autocommit 边界、同 worker 关联方法、分块和内存实验及缺口。
- 2026-09-25 ingest：Sand Eval 质检分配并行进度写回冲突导致 36 批停在“准备中”；记录现场 trace、部署代码因果链、错误码证据边界与原分配续跑验收指针。
- 2026-09-25：按用户授权续跑该生产原分配；负责人详情回读 37 批均有 100 条样本、0 批准备中，补记会话切换、一次可恢复错误与跨身份验证边界。
- 2026-09-25：区分首次进度写回中断与续跑期间单批派单错误；补记“待处理”的 error_message 投影条件、成功重试清除错误及日志未保留具体错误码的边界。
- 2026-09-25：核对叶子浩原分配 10 批共 1000 道，其中 200 道已提交待验收、800 道仍在质检中；记录质检员“待处理”和“已提交”的口径区别。
- 2026-09-25：按生产 SLS 和 ARMS trace 定位质检员任务列表 8.49 秒样本，记录实时模式约 20 条并发成员计数 SQL 与候选查询的证据边界。
- 2026-09-25 ingest：记录 Sand Eval 多轮退回时直接父处置 ID 缺失导致上游意见丢失的排查与验收指针，关联 PR #1913。
- 2026-09-25：Sand Eval 质检员列表新版部署后慢请求；区分实时批次计数和状态筛选逐批扫描，记录生产 trace 与摘要开关的证据边界，见 [检查读取与保存性能](domains/sandai-data-smith/refs/sandeval-review-performance.md)。
- 2026-09-25：记录 Sand Eval #1921 草稿 PR 分类器错误、Ready Gate 通过及干净开发分支直接向 main 提 PR 的当前发布指针。

- 2026-09-26：录入 browser-impersonation-concurrent-tests：Sand Eval 时长验收中共享浏览器代登录冲突、独立会话与实际后台状态核验边界。

- 2026-09-26：录入 Sand Eval 供应商任务与批次分类的代码、配置与帮助文档指针；不保存发布状态。

- 2026-09-26：录入 Ant Design 两字中文按钮可访问名称插空格的选择器陷阱与 PR #1976 核验指针。

- 2026-09-26：记录质检员 page-index 500 的未引用参数类型错误、生产异常栈关联与测试适配器的覆盖缺口。

- 2026-09-26：核验质检核对方案旧页面调用已删除 preview API 的 404，记录版本兼容断裂与生产请求时间线。

2026-09-27：录入 Sand Eval 流程消息验收指针，区分收件、可见、链接与整改后续，保留本次测试报告和证据路径。
- 2026-09-27：新增 Sand Eval 压测与 auth/me 请求归因入口，保存五类接口 SLS/ARMS 对账指针及数据库统计可见性边界。
- 2026-09-27：补充单卡 page 无范围投放反查的 SLS loop_stall、ARMS 与普通 EXPLAIN 证据指针。

- 2026-09-27：复核骆沙展 Sand Eval 交接阻断，更新质量中心测试数据 page 的任务/整包状态边界与生产证据指针；未改生产数据。

- 2026-09-27：录入 Sand 待复验提前展示的生产排查入口，区分整改 processing、供应商验收与真实 Sand 复验派单。

- 2026-09-27：更新质量中心验收指针，补充整包负责人配置的 dry-run/apply 服务审计、报告保全与本人提交权限验收流程。

- 2026-09-27：复核 PR #1792 的整包负责人兜底；记录实时选人权限验证与未透传真实阻断导致生成中误报的排查指针。

- 2026-09-27：补充 Sand 嵌套整改后负责人验收阻塞的只读证据及精确授权排查指针。

- 2026-09-27：记录嵌套整改验收接续实现与原方法错误复现，补充直接执行组和交接恢复候选的核验边界。

- 2026-09-27：记录验收接续 review 的两项复现边界：连续标注退回、autocommit 部分授权写入。

- 2026-09-27：记录结算明细只读性能诊断入口，覆盖筛选触发全量生成、质检读取放大、app/edge 取消对账与整包判定优化边界。

- 2026-09-27 ingest：记录 Sand Eval 单题质检判断修正的受控 CLI、有效判定回读及问题位置版本报错的边界；证据见 sandeval-single-judgment-correction。

- 2026-09-27：复核结算优化方案，纠正权限门禁与快照无缓存判断，补充不可变报表、前后版本校验、批次证据和后台作业边界。

- 2026-09-28：补充质检分配撤销与退回的核验入口，记录精确allocation范围、页面进度与生产写入边界。

- 2026-09-28 更新质检分配撤销指针：明确授权生产操作后的审计归档、CAS冻结、批次释放、真实身份和页面验收；证据保存在任务报告。

- 2026-09-28 ingest：记录 Claude 工作树迁回本机后的旧路径修复、未提交内容保全及 rebase 范围核验方法；实例指向 Sand Eval PR #2105。

## 2026-09-28 补入远端分支的历史记录

- 2026-09-11：录入 EVOLVE PR #281 DEV 发布证据，包含显式迁移授权、工作流和运行时验收边界。

- 2026-09-11：核验 PR 281 DEV 六题真实评测 Run #2，记录评分产物、重试成功、全文超时、声明代替用例输出与未覆盖能力。

- 2026-09-11：追查 PRD 六题模型事件和 Worker 日志，区分空交付、模型流失败、总预算和取消确认，记录结果 UI 修复验收入口。

- 2026-09-11：补充 EVOLVE 同任务历史 Run 对照实现与验收入口，说明可比性、缺失评分及有效评分分母边界。

- 2026-09-11：记录评测体系复盘指针，明确历史 Run 对照尚不能替代服务端候选决策验证。

- 2026-09-11：补录 Run 服务端可比性和完整任务页验收，记录 pending 重复计数修复与业务校准待办。

- 2026-09-11：记录 QA Case Agent 使用资源分工、知识样例隔离、配置回读与冒烟验收边界。

- 2026-09-11：补充 QA Case Agent 长任务预算、远端任务恢复与多轮编排验收边界及代码测试指针。

- 2026-09-11：记录 QA 配置副本移出 PR，以及调优 Agent 实际绑定与官方资源的只读审计入口。

- 2026-09-11：记录调优 Agent 资源同步回读及 PR #282 DEV 发布验证入口。

- 2026-09-11：补充报警日报发送身份回退坑：截图群成员不能代替实际 token 身份核验；保留飞书业务错误码。

- 2026-09-11：记录 PRD 摘要复验的实际 Skill 调用、知识工具契约错误、Case 修订/幂等语义及预算不匹配导致新 Run 未启动。

- 2026-09-11：补充 QA Case Agent 工具同步验证、critique 业务模型接入根因及默认免填预算修复指针，区分本地修改与线上生效。

- 2026-09-11：记录真实评测路径审查、确认准备合并、最新 Run 分页错误和尚未完成的端到端验收边界。

- 2026-09-11：记录启动确认卡片层级、结果详情加载语义及 584px 组件交互验证边界。

- 2026-09-11：记录启动卡片与现有组件视觉一致性修订。

- 2026-09-11：记录结果工作区视觉细化、共用统计描述及宽窄屏验收指针。

- 2026-09-11：记录 PR #284 合并后的 Studio + EVOLVE DEV 发布及运行时验证成功。

- 2026-09-11：监控 Agent 不认领根因与 PR 63 修正；记录权限子集检查、限定临时令牌及搜索响应仓库验证。

- 2026-09-12：补充监控恢复中的 Admin resultRef 消费契约、权威正文校验及候选报告与严格验收边界；指向 PR 872 和只读回放证据。

- 2026-09-12：补充日报 invalid_output 日志与仅生成复现指针、重试分类问题。

- 2026-09-12：补充日报 JSON 格式修复本地分支和 78 项测试指针，未部署。

- 2026-09-12：记录结构化返回的 extra_params 边界、用户允许正常改写、悬停多选与独立复制栏的本地验证。

- 2026-09-12：补充 Executor 服务部署交付物、监听/健康检查与候选发布分层的源码核验入口。

- 2026-09-12：按用户职责界定修正 Executor 独立数据库必需的假设；记录轻量适配方向及 Maxwell 外部任务重发、创建幂等和查询上下文的改造边界。

- 2026-09-12：补充 Chat 消息边缘选择、可见范围连选、Esc 清空的本地验证指针。

- 2026-09-12：登记 Admin PR #875，将日报格式修复和 Chat 多选复制优化合入同一 PR，含 alias 范围回归。

- 2026-09-12 | VidMuse stateless Adapter: state ownership correction, verified source/API pitfalls and local implementation/test pointers; live tuning remains incomplete. See domains/maxwell/projects/vidmuse-stateless-adapter-implementation.md.

- 2026-09-12 | Added three draft PR pointers, exact frozen JSON boundary, DEV full-tree preservation and private checkpoint byte storage constraints; keep preparation distinct from live application.

- 2026-09-12 | 更新 VidMuse 无库 Adapter 实施页：五仓草稿 PR、Plugin #1832、Zeus #523 补充提交指针，记录 stable PVC/current 与旧 IAM 撤权门禁、Runner 自报和继承产物原始摘要边界；动态候选、运行实读与长快照仍未完成，无部署/生成。见 domains/maxwell/projects/vidmuse-stateless-adapter-implementation.md。

- 2026-09-12 — 回读 VidMuse 无库 Adapter、Maxwell 控制面、Zeus 与 AION 原生续跑草稿提交；同步飞书 revision 114 和本地回归入口，保留未部署/未闭环边界。

- 2026-09-12 | VidMuse runtime slice: pushed five draft PRs; documented approved release catalogs, actual startup/Maxwell comparison contracts, input/receipt bounds and remaining large-snapshot preparation. Feishu revision 132 and existing version board verified; no deployment or external DDL.

- 2026-09-12 | VidMuse Adapter container delivery and AION product-owned preparation reservation: draft code, real SQL lifecycle tests, no new tables; corrected mapping recovery to reuse Zeus outbox, separated internal capture and async handle follow-ups, and updated Feishu deployment/preparation sections. No image run or deployment.

- 2026-09-12 | VidMuse PR merge verification: recorded main DEV automation, deferred Manager/Runner test imports, isolated test databases, opt-in immutable Plugin layout, publisher prerequisites and CI/deployment evidence pointers. Real generation and async preparation completion remain separate.

- 2026-09-12 | AION merge review fixes: frozen-input admission retry boundary, ordinary-message fence, remote-tool terminal progress, USTAR admission and symlink-safe proof publication. Linked targeted regressions and complete CI; in-progress log prefixes are not stall evidence.

- 2026-09-12 | AION second merge review: documented work/event/control admission, SQL pagination exclusion, snapshot path/shape/metadata limits and idempotent runtime reports; track new review threads during CI rather than only at the final merge gate.

- 2026-09-12 | AION final preparation/transport fixes: allow failure after persisted reserved input without claiming model processing, reserve metadata/tar overhead in capture, and repair the queue timestamp test fixture; linked latest complete CI and actual reduced-budget transport tests.

- 2026-09-12 | AION STOP boundary: successful completion waits for remote work, but failure after STOP must finalize even when a running Future cannot be cancelled; include already-consumed fast STOP and real running-Future regression pointers.

- 2026-09-12 | AION preparation filesystem and cancellation: reject ordinary access to empty reserved workspaces and commit native failure with confirmed inbox cancellation before processing; preserve consumed interrupts and link rollback, HTTP and caller regressions.

- 2026-09-12 | AION controlled request identity and import recovery: compare full request fingerprints before returning an existing Thread, serialize cooperative release creates, fence native workspace mutations and preserve committed publications after lost commit responses; linked 520 checks and current CI.

- 2026-09-12 | AION native restart boundary: ordinary recreate/reactivate cannot change frozen continuation execution; keep dedicated activation/input claim-start paths and link 308 related checks.

- 2026-09-12 | Native output content contract: video paths can be overwritten, so AION hashes file bytes and Zeus/Executor preserve and bind versioned evidence; fence ordinary streaming input and atomically publish the PID fixture exposed by full CI. Linked the three coordinated PRs and validation boundaries.

- 2026-09-12 | Native ownership and script limits: reject ordinary create/delete against checkpoint ownership; stream bounded UTF-8 scripts with stable-file and newline checks. Linked 350 checks, all 23 Zeus cross-contract tests, and the follow-up DEV release.

- 2026-09-12 | Refreshed concurrent Plugin main changes: #1844 restored ordinary DEV routing while publisher provisioning is pending; latest ordinary deployment succeeded, but the protected candidate publisher environment still has no variables. Preserve this distinction in merge readiness.

- 2026-09-12 | Merge completed for the five original PRs and Executor/Zeus content follow-ups. AION current head passed all four required checks with 24 resolved threads and a completed fresh review. Linked automatic DEV workflows and retained deployment, async preparation and real A/B gaps.

- 2026-09-14 | Audited AION #1754 against its parent: distinguish existing Plugin ID/cache support from checkpoint replay expansion, document shared SQL/lock and capture/current scope, and keep incomplete async preparation separate from full-task evaluation. No business code rollback or deployment performed.

- 2026-09-14：录入日报滚动部署后全局 owner 无接管导致循环缺失的生产证据与 PR #878 验收指针；补充 Tool/命中率 HTTP 成功后拒收、部分日 dirty 误挡、独立 Worker 有进展及历史标脏逻辑变更边界。未部署、未回填、未补发。

- 2026-09-14：补充 Analytics ac8dcb93a / PR #878 实现与 46 后端、31 前端及静态检查验证指针；区分旧日报提交 CI 通过与新提交待独立核验，保留未部署、未回填的验收边界。

- 2026-09-14：补充 11:36 旧镜像定时循环重启后自动补跑的生产日志与卡片核验；记录 PR #878 合并和部署运行指针，区分两条入库记录、一个模型分组、一张卡片及全局问题处置计数，未把旧版本成功当作新修复验收。

- 2026-09-14：生产 DMS 按完整日报条件核对三个窗口 28/22/2 条记录，定位当日启动补跑不会覆盖历史漏发日期；未补发。

- 2026-09-14 | Completed AION #1760 and Zeus #525 full reverts on main, preserving original worktrees/patches/bundles for local review. AION passed four required checks and resolved five conditional legacy-state findings using live DEV preflight; Zeus passed 349 tests and DEV rollout, with existing baseline formatting failures disclosed. Ordinary product Thread semantics are mandatory; Maxwell, Executor and Plugin remain unchanged. Linked audit, CI and deployment evidence; no production rollout or stored-data deletion.

- 2026-09-14：收录 Nextplay 真实 Case 25 分钟演示讲稿指针；明确目标产物、执行回执、有效评分与候选比较的分别验收。

- 2026-09-14：核验 AION DEV 回退工作流成功及 Manager 实际回退镜像 Ready；补充 Runner 仅构建、独立固定版本须核验的发布边界。在用 DEV Runner 版本均早于 #1754；保存只读证据，未发起生成或生产操作。

- 2026-09-14：录入 Nextplay 真实执行契约复核与 PR 292/293/294、nextplay-eval PR 2 指针；明确部署和本地目标完成不能代替 EVOLVE 初评/候选验收。

- 2026-09-14：补充真实 Run 的外层模型预算耗尽证据、Nextplay PR 3 有界等待修复及同 Skill/Prompt 回读核验。

- 2026-09-14：补充 Nextplay 第二轮真实运行的 toolEvents 上限拒收及 PR 4 全事件审计索引修复；区分 Judge 投影与执行回执边界。

- 2026-09-14：补充 PR 4 在真实混合 Runtime 流上的不足，以及 PR 5 按语义分离 toolEvents 的修正与回归证据。

- 2026-09-14：记录 Nextplay 首个完整真实基准通过及 4/5、5/5、5/5 评分，回读五文件、清理和同快照绑定。

- 2026-09-14：录入知识库大文件上传根因与本地修复指针；记录 HTTP、分块容量、原文件完整性及前后端回归入口，未部署。

- 2026-09-14：补充知识库上传修复 PR #295 交付指针与仅合并、不部署的边界；CI 和评审以 PR 当前状态为准。

- 2026-09-14：补充知识库 PR #295 评审发现的解压解析膨胀、提前分配全部行问题及修复指针；领域测试改为直接运行，保留不部署边界。

- 2026-09-14：补充 PR #295 并发 main 更新导致 CI 浅克隆缺失基线的排查指针；同步 main 后恢复范围检测，未修改部署流程。

- 2026-09-14：补充知识库高重叠率需要累计分块字节预算、失败导入必须先校验再创建知识库的评审结论与回归指针。

- 2026-09-15：录入 [Nextplay Runner Thread Preset 绑定缺失](domains/maxwell/pitfalls/nextplay-runner-thread-preset-binding.md) 的真实 baseline 400、双仓库因果与本地修复/恢复验收指针；未声明共享 Runner 已发布、真实恢复或候选比较完成。

- 2026-09-15：录入 Executor 声明、连接检查与真实执行证据分离及配置绑定的核验方法；记录 Memory JSON 克隆内部字段和 PostgreSQL/CAS 保留验证指针。

- 2026-09-15：录入 [Problem 认领触发历史告警回复](domains/vidmuse/admin/pitfalls/monitoring-problem-claim-replies-to-historical-alerts.md) 的人工动作、弱聚类、全关联通知与飞书回执追溯方法；源码审查和生产运行版本分别表述，未声明修复。

- 2026-09-15：补充来源话题绑定与旧卡刷新，录入 [Tool Errors 启动与 Analytics 内存](domains/vidmuse/admin/pitfalls/tool-errors-bootstrap-and-analytics-memory.md) 的 MIME、Web/Worker 分层证据及共享异步客户端原循环边界；记录 PR #881、461 项联合/16 项末次影响回归及本地合成内存对照，未声明合并部署或精确 OOM 因果。

- 2026-09-16：补充 [历史告警回复](domains/vidmuse/admin/pitfalls/monitoring-problem-claim-replies-to-historical-alerts.md) 的 PR #881 合并/部署指针及“新入队约束不清理旧活动”边界；原话题当次完整回读未见新消息，未将尚未定位的发送判为复发。

- 2026-09-16：录入 [分镜标签同步与视觉核验](domains/vidmuse/pitfalls/storyboard-label-sync-without-visual-verification.md)，保留 Thread 调查入口、实际视频核验方法与首次错配起因未知的边界；区分封面、播放、时长字段和导出版本，未修改线上项目。

- 2026-09-16：录入 [Runner 日志范围与错误计数](domains/vidmuse/pitfalls/runner-log-scope-and-error-count.md)，保留全量加载确认、当前文件/历史轮转边界、错误事件归并和精确帧异常的代码解释；不把历史错误或取证超时直接判为当前故障。

- 2026-09-16：录入 [监控报告与聊天输出分离](domains/vidmuse/admin/pitfalls/monitoring-report-vs-chat-output.md)，记录线上 Preset 与最新源码的 JSON 依赖、纯函数报告工具设计、结果原文和容量边界；仅形成方案，未修改线上配置或验证生产卡片。

- 2026-09-16：更新 [监控报告与聊天输出分离](domains/vidmuse/admin/pitfalls/monitoring-report-vs-chat-output.md) 的配套 Draft PR 883/64 与审查边界；新增 [修复尝试独立于告警认领](domains/vidmuse/admin/pitfalls/monitoring-repair-is-separate-from-claim.md)，区分已实施的报告通道与仅评估的修复功能，未修改线上 Preset 或宣称生产验收。

- 2026-09-16：补充 [监控报告与聊天输出分离](domains/vidmuse/admin/pitfalls/monitoring-report-vs-chat-output.md) 的独立复审：已脱敏多行值误拒绝、operator 恢复丢协议和 Runtime 封装容量边界均有临时复现；两 PR CI 通过但本轮未改业务代码或部署。

- 2026-09-16：更新 [监控报告与聊天输出分离](domains/vidmuse/admin/pitfalls/monitoring-report-vs-chat-output.md) 的授权修复追溯入口，补充完整 canonical receipt 传递、历史线程匹配、幂等脱敏与完整 Runtime 容量预算；本地验证不代表生产回填验收，状态从原 PR 883/64 查询。

- 2026-09-16：收紧 [监控报告与聊天输出分离](domains/vidmuse/admin/pitfalls/monitoring-report-vs-chat-output.md) 的脱敏边界：保留合法原文不等于允许 marker 任意后缀；独立扫描凭据前缀并检验明确分隔，修复及回归证据见 MCP PR #64。

- 2026-09-16：录入 Runtime 托管业务 Judge 飞书评审方案指针；明确逐题规则、比较内版本固定、平台与业务改动及未实施边界。

- 2026-09-16：补充 [监控报告与聊天输出分离](domains/vidmuse/admin/pitfalls/monitoring-report-vs-chat-output.md) 的生产发布、先同步 MCP 再绑定 Preset、等待 Admin 飞书恢复后发布 Worker 的追溯入口；工具同步不等于开启新报告协议。

- 2026-09-16：补充监控发布后验证指针：rollout 后 Worker OOM、主服务职责核对，以及历史报告无法通过当前证据规则的验收边界；未宣称真实卡片认领链路通过。

## [2026-09-16] ingest | 记录 Nextplay 候选运行的可编辑 baseline 读取缺口、快照核验及 live/evidence-only 对照边界；保留 Run #5 入口，不将启动声明为评测或优化成功。

- 2026-09-16：补充报告 canary 首次前驱哈希失败、Admin 替代链拒绝、隔离持久化及 Worker 任务归属边界；关联 MCP PR #65。

- 2026-09-16：补充 Nextplay 候选后半程的实际应用核验、同证据 Judge 波动、业务事务回执与调优 Agent 归因边界；新增 DecisionReport 顶层 usage 契约修复 PR #305 指针。

- 2026-09-16：补充 Analytics Worker OOM 修复的生产发布入口与进程 RSS、cgroup、失败持久化、检查点联合验收方法。

- 2026-09-16：记录 PR #305 合并部署后原 DecisionReport 冻结成功的验证入口；保留无改善、Judge 未校准与不采用候选的边界。

- 2026-09-16：补充 monitoring-report-vs-chat-output：分页错误码与必查 trace 全集的区别，以及实际 generation 补查回执边界。

- 2026-09-16：补充监控报告结构预检与精确记录定位，区分诊断副本和真实验收，并记录 bot 建群及 Workbench 文件保存边界。

- 2026-09-17 ingest: monitoring 原 workload 部署绑定与下游证据区别，补 PR #885 和实际验收追溯指针。

- 2026-09-17 ingest: 日报 JSON 可解析但结构校验失败，首次失败停止当天重试；补生产日志指针与字段诊断边界，修正独立调度说明。

- 2026-09-17 ingest: 对比 #881–#883，区分调查 Preset/报告交付变化与日报既有结构校验失败，保留间接输入影响尚未证实的边界。

- 2026-09-17 ingest: 日报同窗一次真实生成通过 schema 与来源校验，复用结果补发并回读确认；补原始请求响应、飞书消息指针及不能还原 10:00 历史失败的边界。

- 2026-09-17 ingest：Studio composite env 发布白屏、候选展示修复与业务候选采用边界；证据指向 PR #307/#308。

- 2026-09-17 ingest：补充日报 invalid_schema 有界结构纠正、内容安全诊断及同窗生产回放指针，区分历史失败和实际发送验收。

- 2026-09-17 verify：#308 main Web 发布后白屏恢复，候选评分、运行来源、决策报告及 Judge 质量提示已浏览器核验。

- 2026-09-17 ingest：隔离调查同事件验证 32 KiB 单消息容量冲突与无损分段接单，记录既有 Run 恢复保护及真实报告/卡片验收边界。

- 2026-09-17 ingest：候选 Variant 正文入口、Benchmark 定版与历史成绩边界、Nextplay 异步执行并发及串行判卷的代码核验。

- 2026-09-17 ingest：记录 canonical 分段接收与部署证明关联缺口，补历史快照拒绝和观察值结构预检边界，指向 Admin #885 / MCP #67 及真实隔离回放。

- 2026-09-17 ingest：真实隔离卡片认领、落库和更新回执已验证，关闭卡片并清理本次七条临时记录；区分报告接受未完成与独立回调验收，补完整 Monitoring CI 门禁。

- 2026-09-17：补充 Monitoring 第三次 canonical 报告严格接收与 SQLite 状态机/卡片验收，明确独立真实回调不等于生产新协议切换。

- 2026-09-17 ingest：13 份历史报告的缺少 Pod 注解绑定根因与逐份回放；补报告 ID/关联键预检、有界重新采证、不可变源码分段读取及上线同步边界。

- 2026-09-17：补充监控报告生产发布验证指针与源码分段传输脱敏边界；保留卡片回调、新协议切换未完成的证据区别。

- 2026-09-17 ingest：补充正式 preset 切换的资源回读/PVC 回执边界及新增代码行号数字占位回归，指向 MCP #68 与实时验收记录。

- 2026-09-17 ingest: scoped alert trace aliases, immutable evidence hashes and independent root-cause cluster rejection; Admin #887.

- 2026-09-17 ingest: persisted retry delivery protocol and bounded recovery for downstream filtered-query proof selection; Admin #887/#888.

- 2026-09-17 ingest: 原卡认领更新回执的大盘误判及正式 preset 跨 Run 引用拒绝；保留 strict gate 与回退边界，Admin #889。

- 2026-09-17 ingest: ACK 表单重新序列化丢失 optional Secret，保留健康模板并验证单字段 YAML 差异。

- 2026-09-17 ingest: 模型 literal records map 只证明内部一致，服务端 canonical Run 引用预检才构成来源验证。

- 2026-09-17 ingest: 核对真实 dispatch 调用链，纠正隔离 evidence scheduler 与生产 single-Run 错误处理之间的验收边界。

- 2026-09-17 ingest: 自由画布下载事件按用户账号与版本交叉校验；记录多版本下载、任务 JSON 截断与实际入参证据边界。

- 2026-09-17 ingest: Monitoring current-Run preflight implementation pointers, MCP extension negotiation and native/legacy call-argument compatibility; retain deployment and acceptance boundaries.

- 2026-09-17 ingest: 补充监控线上技能同 Run 补证例外、完整回读，以及独立日报探针初始化与字段修正验收边界。

- 2026-09-17 ingest: Add same-Run original-workload source correction and formal/card acceptance pointers; preserve legacy-drain and callback evidence boundaries.

- 2026-09-17 ingest: Correct pending-versus-active legacy gate; add missing SLS Admin action diagnosis, exact restoration and WAF-versus-acceptance boundaries.

- 2026-09-17：补充 Sand Eval 测试发布 ALB 503 与调度排队证据，记录 PR #1312 的滚动发布、非抢占优先级及失败恢复入口。

- 2026-09-17：记录 PriorityClass 集群权限阻塞测试发布的前置检查问题，关联 PR #1316 的显式启用修复。

- 2026-09-17：记录 Sand Eval 发布后节点移除与无节点亲和性缺口，区分已证实节点生命周期和未证实 cleaner 批次归因，添加 PR #1322 指针。

- 2026-09-17：补充 Eval 常驻节点修复 Run 35232992685 的实际节点与镜像核验指针。

- 2026-09-17：记录 Monitoring MCP 普通发布撤掉只读调查凭据的证据链与核验入口；生产仅只读排查。

- 2026-09-17：记录 test→main 生产发布及 Web/QC/生成 Worker 常驻非 Spot 约束的分项验收入口。

- 2026-09-18：录入 Monitoring MCP 发布默认参数撤销 code/database 凭据、Admin 配置身份漂移的排查与防复发指针，关联 MCP PR #70/#71、Admin PR #891、Runtime 建连容错与生产取证。

- 2026-09-18：补充扩窗诊断线索触发不可满足的部署取证、同 Run 候选逻辑回放，以及 Runtime API 源站与页面链接分离的核验方法；关联 Admin PR #892。

- 2026-09-18：补充 Admin #892 生产镜像与双副本就绪回读、2494 正式回填验收，以及 acquisition 完成但 prepare 反复失败导致预算耗尽的判别方法。

- 2026-09-18：记录长 Run 报告准备的固定总读取预算、MCP 外层预算与三个不同终止条件，关联 Admin #893 / MCP #72 和生产 HTTP 复现。

- 2026-09-18：补充 Monitoring 大日志分页顺序链验收与 MCP #72 生产验收指针（monitoring-report-preflight-budget）。

- 2026-09-18：记录 Admin #893 实际部署与同草稿 preflight HTTP 503→明确校验反馈的对照证据。

- 2026-09-18：日报未发送定位为 supported proof 合法状态被读取 schema 拒绝，补充 PR #894、同窗生成与结构化 SLS 原始扫描方法。

- 2026-09-18：补充原始报警积压全部严格验收与最后一条正式回填证据，区分持久化完成和 supported 状态页面读取问题。

- 2026-09-18：补充监控日报合法 supported 枚举修复的生产部署、全量 CI、同窗读取及真实详情页验收指针；区分读取恢复与发送回执。

- 2026-09-18：补充用户确认后的日报机器人发送、内容回读及去重验收指针。

- 2026-09-18：记录 Sand Eval 日志看板代码与运行验收指针，明确不增加业务采集/请求依赖、解析率不等于采集率。

- 2026-09-19：记录Eval慢接口与事务SQL面板指针；区分端到端耗时与选择性trace。

- 2026-09-19：记录 Sand Eval 可返回代登录的契约、撤销边界和本地验收指针；明确 PR Gate 与生产状态尚待核实。

- 2026-09-19：补充 Sand Eval 代登录 review 修复验收指针：首次及再次切号撤销竞态、审计故障、真实空间查询语义与返回后的重复查询。

- 2026-09-19：更新可返回代登录指针至 PR #1401 与测试发布回执；区分测试上线和生产上线。

- 2026-09-20：录入 Sand Eval 历史整改快照冲突恢复指针；区分新命令防中断与旧半成品恢复，链接 PR #1504、operator runbook 与生产回读证据。

- 2026-09-21：记录 Sand Eval 供应商批量验收/整包送审的数据构造与粒度校验入口，执行状态保留在本地证据目录。

- 2026-09-21：补充测试数据准备期间被并行消费的回读、保留与补建边界。

- 2026-09-21：记录生产复验跨停止轮次的抽样与历史标签排查指针；保留只读证据和生产修复边界。

- 2026-09-21：补充复验抽样继承的 Sand 退回/重交接入口、有效判断规则及修复回归代码指针。

- 2026-09-21：补充复验最近有效结论展示与 PR #1569 的代码、回归入口。

- 2026-09-23：记录 Sand Eval 重新分批后正式交接仍误用未过滤批次的根因，以及统一 live batch owner 的本地修复入口。

- 2026-09-23：补充 Sand Eval 当前批次需同时核对 scope key 与 version；负责人直接分配完成批次时不以标注交接状态为门禁。

- 2026-09-23：更新 Sand Eval PR #1706 已通过 Gate 并合并到 main；生产部署仍未由该 Gate 执行。

- 2026-09-23：补充 Sand Eval 整包交接因重复串行报告读取导致凭证过期/一分钟超时的根因、PR #1711 修复及生产 14.154 秒只读回归证据。

- 2026-09-23：记录 Sand Eval 供应商与 Sand 质检批量分配延迟根因、生产只读时序、部分完成与重试边界。

- 2026-09-24：记录 Sand Eval 多负责人验收导致整包接收人无法确定的根因、紧急恢复及保持单负责人旧行为的最小修复边界。

- 2026-09-24：记录 Caption 旧模块计数、已验收范围迁移限制和祖先退回责任核验指针；生产只读，未迁移。

- 2026-09-25：核验 Sand Eval 生产迁移导致旧 SLS 看板无实时数据，记录新集群日志库和重建后的 API 看板入口。

- 2026-09-25 ingest：新增 Sand Eval runtime profiling 证据入口，记录历史/当前 CFS 区分、低频 loop lag、SET 状态复位和恢复并发计数方法。

- 2026-09-25：录入质检待处理/质检中分层判读、来源凭证过期和保留成功批次的恢复核验指针；只读证据见 quality-allocation-blocked-status。

- 2026-09-25 ingest：补充当前 API 优先级证据指针、499 unmatched 漏计、取消后继续执行、acquire/setup 重叠与恢复单批阶段诊断方法。

- 2026-09-25 ingest：补充三接口完整 trace 入口、状态筛选覆盖 include_progress、清单分页重扫整包和 SLS 索引截断的核验方法。

- 2026-09-25：记录 Sand Eval 质检分配冻结中断的只读证据入口、非原子写入及恢复分支核查方法；未执行生产修复。

- 2026-09-25：补充用户授权后的单批手动修复指针：备份与计划摘要、补齐缺失快照、父摘要最后发布、原分配续跑，以及生产数据和正式工作台查询服务的独立验收边界。

- 2026-09-25：补充 Sand Eval 四接口发布前后证据入口，记录二次配置滚动的发布边界、前台后台指标分离及同包对照口径。

- 2026-09-25：记录 Raymond 质检版本冲突的事实/窄索引/前置报告核查方法、只读恢复模拟、旧新版本差异与真实故障范围的区别，以及受控索引恢复入口。

- 2026-09-25：补充 Raymond 索引修复的用户授权、应用回执和独立验收指针，以及索引创建时间和业务继续写入时的精确身份保护口径。

- 2026-09-25：收录发布后慢接口与完整调用链证据，补充流式 HTTP 200 与分配进度写回失败的区分，以及 loop_stall 构图/最大流栈的归属方法。

- 2026-09-25：记录 Sand Eval 测试分支删除重建中的 GitHub 保护规则、目标 PR 自动关闭、main 并发前进与测试流水线验证边界。

- 2026-09-25：记录可梦派题部分写入的分层核验、原计划恢复、已有答案保护，以及恢复执行器被滚动替换后的再核对指针。

- 2026-09-25：补充整改工作台、发布和派题逐请求诊断入口，记录旧新版本样本分离、发布 202 前置范围查询及大批派题分块和最大流栈的归因边界。

- 2026-09-25：补充 Sand Eval 两次延迟尖峰证据指针，记录按实际 db.name 拆分控制/读取计算组、客户端与服务端耗时对应及内部等待归因边界。

- 2026-09-25：记录新质检备注刷新丢失的组件状态根因，以及本机草稿恢复与正式保存判断的边界；候选修复未过 PR Gate 或部署。

- 2026-09-25：记录 Sand 质检整批及逐题意见经过供应商负责人退回后未投影到空间质检新轮次的现场与代码原因；标注员链路仅有源码推断，修复未实施。

- 2026-09-25：补充 Sand 退回意见沿委派及标注退回责任链的候选修复入口，并记录上游空间质检旧“合格”标签易被误读为本轮结论；候选尚未过 PR Gate 或发布。

- 2026-09-25：复查跨关卡意见候选修复，补充标注转派后须按授权批次和稳定工作项对题、后续复验须沿父处置链追溯原意见；仍待 PR Gate 和页面验收。

- 2026-09-26：录入 Sand 分配引用过期整包报告的核查指针；区分人员计划与实际任务，记录未完成复验的恢复边界及只读事故证据。

- 2026-09-26：补充数据包管理 tab 的接口/页面映射指针；记录包级空阻断提示、计划创建时间被称为下发时间，以及同名不同批次的核查边界。

- 2026-09-26：校正过期整包分配恢复前置：直接报错的复验链不代表全部未结事项；补充真实供应商验收检查与 allocation 旧包绑定恢复缺口。

- 2026-09-26：补充派发事故恢复的范围求交原则，区分整包实现门禁与所选批次业务前置；记录同名不同批次及无关整改阻断的校正。

- 2026-09-26：更新 Sand 旧包派发故障指针；补充单批历史数组一致性与实时依赖分离、受控恢复/正文验证/零写重放证据。

- 2026-09-26：记录质检分配被实例关闭打断的诊断与恢复入口，区分 allocation 与 review-plan recovery，并补充引用式 Sand 送审的结构边界。

- 2026-09-27：记录 Sand 跳过供应商负责人和按批交接的只读分析入口；区分整改回交与首次送审，核对报告通过语义及截图任务真实时间线。

- 2026-09-27：补充用户确认的整改专用单批回交范围与包状态方案入口，区分首次交接事实、当前处理方和最终 Sand 验收。

- 2026-09-27：同步结算明细诊断与优化方案指针，包含统一权限门禁、快照复用、不可变结果、前后版本校验与后台作业边界；方案尚未实施。

- 2026-09-28 ingest：按用户要求完整同步知识库；备份双方历史与未跟踪文件，纳入四篇 Maxwell 历史正文，保留双方专题与日志，处理分叉冲突，补齐目录入口并记录同步核验方法。最终推送状态以 Git refs 为准。
- 2026-09-28：记录 Sand Eval 历史标注批次转派后整改接收人和个人任务批次分离的排查方法，含限定实例只读证据入口。

- 2026-09-28：补充结算 P0 指定提交的只读评审指针，含四个隔离复现、租约所有权发布、完成时间防连点、导出统一入口、scope 规范化及前端关联断言核验；未修改或发布业务代码。

- 2026-09-28：记录 Sand 直接整改测试环境整包混合路线实测入口及跨工作台题目顺序陷阱，保留用例副本和最终导出指针。

- 2026-09-28：补充结算 P0 本地修复与回归验证指针，覆盖原子发布、完成时间、无 ID 导出、参数规范化、全局构建名额，以及残留字节码触发题型树检查的判别方法；PR、Gate 和部署状态由修复报告及当前 Git 核验。

- 2026-09-28：补充结算 P0 主线与测试 PR 指针，以及测试基线落后、多 merge base 时区分任务差异和实际合并树的方法；交付状态查 PR 与 CI 原始证据。
- 2026-09-28：记录 Sand 默认退回后整包交接成功但测试环境自动复验未按时派回的实测陷阱，人工安排与最终验收证据见测试报告。
- 2026-09-28：补充 Sand Eval 转派后整改可进工作台、却因历史与当前批次键不一致而无法保存答案的写入门禁陷阱；区分答案版本差异和本次整改是否真正完成。
- 2026-09-28：补充 Eval QPS 增长排查指针，区分单题重扫描 CPU、后台计数基础负载、慢 INSERT 数据库等待与高频轻轮询，记录 calls 加权、日志可见性和代表性执行计划边界。
- 2026-09-28：记录 Sand 直接整改路线文案、整包交接后短暂阻断提示和退回弹窗取消后路线选择的实测及代码判读边界；短暂提示根因保留待核验。
- 2026-09-28：补充 Sand Eval 开发分支与测试分支共用 main 祖先时的污染判读方法，以及 main 前进后处理 PR 文档冲突的核验入口，实例见 PR #2144。
- 2026-09-28：记录 Sand Eval 质检员多轮整改列表与可编辑性核验，区分摘要待确认、历史轮次、正式结构操作重放和根账号观察模式只读。
- 2026-09-28：补充转派后整改列表的来源可用性判据及同任务多条历史整改的识别方法；任务分支状态需以当前 Git、Gate 和部署重新核验。
- 2026-09-28：将转派整改修复指针更新为 main PR #2134 和对应 Platform Gate；合并及运行态仍按链接重新核验。
- 2026-09-28：补充 Sand Eval 一个源任务下多标注员范围可共用批次名称，当前工作列表应只展示每范围最新正式版本的当前质检组，旧轮次保留在详情审计。
- 2026-09-28：核实质检员批次计数的后台摘要用途与 PR #1674/#1779/#1912 沿革，纠正计数字段为整批答题卡数，并区分 SQL 调用次数、独立检查任务与刷新次数。
- 2026-09-28：补充六类热点 SQL 的真实接口映射，区分质检修订/历史与冻结正文读取，以及派发进度的 HTTP 异步入口和后台自动刷新；SQL 频次不可直接当接口频次。
- 2026-09-28：补充 Sand Eval 质检退回意见的测试数据复现陷阱：须复制 Sand 原始父处置并以质检员身份回读，避免上游意见为空而被页面隐藏。
- 2026-09-28：补充 Sand Eval 逐题原意见复现依赖：原 Sand 检查任务、检查项、送审包和冻结计划须闭合，并以质检员核对逐题接口与当前 work_unit_id。
- 2026-09-28：记录 Caption Refine 页面允许跳过而服务端拒绝、待定回执不满足整批交质检门槛的生产只读实例与核验入口；修复业务口径尚待确定。
- 2026-09-28：补充 Caption Refine 放开跳过的修复边界：质检修订依赖固定作答上下文，最终主任务交付仍要求完整答案，需防止送审放行后卡点后移。
- 2026-09-28：补充 Sand Eval test 分支重建的必需 Gate 准入、已包含改动的 PR 无法恢复，以及新分支 SHA 须独立核验测试流水线。
- 2026-09-28：追溯 Caption Refine 跳过限制来自 2026-09-14 工作流特判，待定首次实现即保留分母并阻止整批送审；记录 PR #1548 与页面预期冲突，不将实现视为已确认业务规则。
- 2026-09-28：记录 Sand Eval 质检代改后整批退回使上轮未封存、新轮仍冻结原答案的生产版本冲突；核验来源 response、修订事实、检查轮次及手工退回处置，不绕过最新版本保护。
- 2026-09-28：核对 main PR #2144 已加入停止前代改的直系新轮继承与交付资格规则及回归测试；生产是否生效仍以部署 SHA 和原质检员页面回读为准。
- 2026-09-28：核对修复提交 `69e159d80` 的生产发布运行成功、`/health` 已是该 SHA，原实例数据符合新继承判据；原质检员页面操作仍未验收。
- 2026-09-28：记录 Caption Refine 待定及跳过修复的协议边界和分支指针，明确结构检查不等于业务回归通过或生产上线。

- 2026-09-28：审查 PR #2147，记录待定恢复与 Sand 单批链路整包资格的源码边界、缺失回归场景及证据等级；更新跳过待定交接页。
- 2026-09-28：更新 PR #2147 追加修复 086ed1559 与 Gate #36412820402 成功指针，记录恢复待定后的整包资格、旧凭证及单批独立性回归；未合并部署。
- 2026-09-28：记录 Sand Eval 质检不合格阈值与实际报告判定脱节的核查入口；区分抽样、逐题合格率和整包结果。见 domains/sandai-data-smith/pitfalls/sandeval-qc-reject-threshold-not-enforced.md。
- 2026-09-28：记录转派后标注整改提交复验 403 的生产路径：固定整改意图恢复时漏传整改范围校验标记，普通批次授权误拒当前持有人；见 domains/sandai-data-smith/pitfalls/sandeval-transferred-correction-task-visibility.md。
- 2026-09-28：补充转派后整改提交 403 的引入时间线、main 合并点，以及二次冻结沿用整改授权的本地修复和验证边界；见 domains/sandai-data-smith/pitfalls/sandeval-transferred-correction-task-visibility.md。
- 2026-09-28：记录转派后整改提交 403 修复的 main PR #2153、Platform Gate 成功、合并提交及合并后生产 SHA 仍旧的边界；见 domains/sandai-data-smith/pitfalls/sandeval-transferred-correction-task-visibility.md。
- 2026-09-29：记录 Sand Eval 五个慢接口的固定窗口证据入口；确认质检员列表 summary SQL 仍慢、发布受理同步范围查询、整改和报告提交的多次 DB 往返及质量详情默认样本展开；数据库物理原因待执行计划核验。见 domains/sandai-data-smith/refs/sandeval-review-performance.md。
- 2026-09-29：生产只读复现 Sand Eval 同批质检队列与标注整改单的视频次序不一致，补充独立排序路径及按素材核对的入口；见 domains/sandai-data-smith/pitfalls/sandeval-cross-workbench-question-order.md。
- 2026-09-29：补充 Sand Eval 五个慢接口的实际任务/样本规模、只读 Hologres 计划与 query log 用户可见性边界；见 domains/sandai-data-smith/refs/sandeval-review-performance.md 及其固定窗口报告。
- 2026-09-29：补充单人整改 8.32s 请求的完整分页 trace、11 次整任务派题清单读取与 18 次整改执行历史查找，以及 72 槽位/590 历史答案和 3 条共同处置的规模边界；见 domains/sandai-data-smith/refs/sandeval-review-performance.md。
- 2026-09-29：补充单人整改优化顺序：单命令来源范围复用与持有人窄查、执行历史有界批量、详情复用及阶段埋点；记录事后执行计划扫描扩展表和索引边界，见 domains/sandai-data-smith/refs/sandeval-review-performance.md。
- 2026-09-29：记录空间质检第 3 轮冻结答案与后续 Sand 质检修订的版本冲突；历史抽屉“最新”仅在冻结范围内，核对答题卡操作历史和修订关卡后再决定重新送审。见 domains/sandai-data-smith/pitfalls/sandeval-cross-stage-frozen-answer-superseded.md。
- 2026-09-29：补正同一实例的流转顺序：石羽宁第 2 轮先通过、负责人验收并交 Sand；Sand 质检代改后退回，石羽宁第 3 轮才被安排且仍冻结旧答案。不能以再次派单或泛称重新送审作为现成解法；见 domains/sandai-data-smith/pitfalls/sandeval-cross-stage-frozen-answer-superseded.md。
- 2026-09-29：记录 Sand Eval 整改提交执行历史批量读取的自动提交边界：写入前可合并只读历史，最终写入仍逐项复核处置、子处置、待执行轮次与 CAS；见 domains/sandai-data-smith/refs/sandeval-review-performance.md。
- 2026-09-29：记录 VidMuse 生成返回、Zeus 实扣、DSL 成片与浏览器下载的独立证据链，以及导出 99% 时间估算和停止后在途素材核验入口；见 domains/vidmuse/pitfalls/thread-output-billing-and-export-evidence.md。
- 2026-09-29：补充 Sand 退回前代改跨关卡继承的修复候选 PR #2163：按真实退回、委派和复验链承接新版，保持无关后续版本拦截；Gate、测试和生产状态须分别验证。见 domains/sandai-data-smith/pitfalls/sandeval-cross-stage-frozen-answer-superseded.md。
- 2026-09-29：将同一 Sand 修复补丁纳入整改提交性能 main PR #2164，沿用原始开发提交内容，不引入测试分支历史；组合 Gate 与部署状态另验。见 domains/sandai-data-smith/pitfalls/sandeval-cross-stage-frozen-answer-superseded.md。
- 2026-09-29：记录 Sand Eval 全局 API p95 多次尖峰的接口与 SQL 指纹分层定位，以及 transaction_trace 前缀解析和 Hologres 服务端日志权限边界；见 domains/sandai-data-smith/refs/sandeval-sql-lock-diagnosis.md。
- 2026-09-29：补充 Sand Eval 整批退回的持有人分裂 409：历史送审作者与当前持有人分离，按逐题素材核对 1+3 持有人，批次汇总不能代替逐卡转派审计；见 domains/sandai-data-smith/pitfalls/sandeval-transferred-correction-task-visibility.md。
- 2026-09-29：复核同一实例的操作方案：目标持有人两张均已答，派题页「未答 0」无法转移，默认转两张还会影响无关卡；记录当前运营 CLI 按实体卡排序取前 N 的精确核验与受控执行边界，未做生产写；见 domains/sandai-data-smith/pitfalls/sandeval-transferred-correction-task-visibility.md。
- 2026-09-29：Sand Eval 同一质检实例经生产 CLI 预览并只转李阳目标卡一张至郭士琦，主库核对四张冻结卡统一持有人、李阳非目标卡未动及审计；整批退回仍待 3093 操作。见 domains/sandai-data-smith/pitfalls/sandeval-transferred-correction-task-visibility.md。
- 2026-09-29：核实 3093 随后已整批退回，处置单实际接收郭士琦；弹窗「接收人：袁宁彤」取历史批次 producer_name，标签与真实接收人不一致。见 domains/sandai-data-smith/pitfalls/sandeval-transferred-correction-task-visibility.md。
- 2026-09-29：记录 AI 秋招雷达固定公开入口嵌入全栈工作台的发布边界，避免每日岗位日报发布覆盖入口页；见 global/refs/ai-job-radar-stable-entry.md。
- 2026-09-29：确认 Sisyphus `event-tracking` 的 `new_user_join` setup 401 与生产 Admin 会话 JWT 过期对应，记录 Runner 凭据映射和重试验证方法；见 domains/sisyphus/pitfalls/scheduled-admin-jwt-expiry.md。
- 2026-09-29：Sisyphus `RUN-20260929-0030` Attempt 2 在替换账号池专用服务凭据后 2/2 通过；补记生产账号池权限和空 JSON POST 会实际建号的探测陷阱。见 domains/sisyphus/pitfalls/scheduled-admin-jwt-expiry.md 与 domains/vidmuse/admin/pitfalls/service-jwt-permissions-and-expiry.md。
- 2026-09-30：核对 Sand 直接整改先交原供应商质检员、再按需退标注员；区分原路线标签、系统使用负责人身份、复验申请与实际新轮次分配；本批执行回执未确认。见 domains/sandai-data-smith/pitfalls/sandeval-return-route-and-handoff-hints.md。
- 2026-09-30：补核历史首轮质检分配与当前账号入口冲突；复验预览固定原接收人，不能把分配账号当作当前可执行资格或实际真人提交者。见 domains/sandai-data-smith/pitfalls/sandeval-return-route-and-handoff-hints.md。

- 2026-09-30｜Ingest｜新增 Sand Eval 子整改完成后再次退回的上级授权断链排查：工作台准备度、完整历史阻塞范围、pending 执行边界和只读证据指针。

- 2026-09-30｜Ingest｜补充 Sand Eval 重复退回的正式完成执行继承、单条 hash-bound 父关联修复与实际用户提交验收指针；保留负责人独立验收。
- 2026-09-30｜Ingest｜秋招雷达原地址支持匿名岗位浏览，仅主动关联飞书表格时登录；补记平台入口与请求库两层登录门槛、私人数据隔离和双身份验收指针。见 global/refs/ai-job-radar-stable-entry.md。

- 2026-09-30｜Ingest｜补充 Sand Eval 重复退回修复 PR 与 main 发布指针，区分 Gate、滚动发布及生产容器/责任链回读，记录 owning workflow 未触发时的核验与调度边界。
- 2026-09-30｜Ingest｜补记秋招雷达个人账号业务角色、应用资产所有权与租户的区别，附个人版官方能力与后台核查入口；跨租户转移及原 URL 保留仍待确认。见 global/refs/ai-job-radar-stable-entry.md。

- 2026-09-30：补充 Sand Eval 与 Sandworm Caption Flow 共享计算组的慢请求取证入口；保留实际计划、Flow Run 启停、client/server 对照、权限及 CPU 秒口径边界。

- 2026-10-05｜Ingest｜记录 Sand Eval 整改意见姓名展示覆盖缺口的只读核验入口，区分原身份事实、账号昵称、历史链路与整改清单/完整预览投影；业务代码未修改。见 domains/sandai-data-smith/pitfalls/sandeval-correction-reviewer-display-scope.md。
- 2026-10-05｜Ingest｜补充整改意见姓名修复的干净 main 分支与提交指针；区分本地文档/生成物检查、DEFER_TO_GATE、测试 PR、浏览器验收及部署。

- 2026-10-05｜Ingest｜记录 Sand Eval 整改重提的批次范围变化、整包完整性阻断与旧首次交接状态误导的生产只读核验入口；保留源代码、后台重试和成员差集证据指针。见 domains/sandai-data-smith/pitfalls/sandeval-remediation-scope-change-stale-handoff.md。

- 2026-10-05: 补充 Sand Eval 整改分区接续的实现与回归入口；记录精确答案校验、相邻分区和独立 Sand 批次边界，验证/发布状态以 Git 与 CI 为准。

- 2026-10-05｜Ingest｜补充 Sand Eval 整改署名 review 的状态分支和刷新 DTO 核验方法；具体现象及未完成 CI 的边界见 review 记录。见 domains/sandai-data-smith/pitfalls/sandeval-correction-reviewer-display-scope.md。

- 2026-10-05｜Ingest｜补充 Sand Eval 整改接续 review：已有正式批次不能证明恢复暂缓后的完整应交范围；回归须覆盖先改变来源投影再提交整改的真实时序。见 domains/sandai-data-smith/pitfalls/sandeval-remediation-scope-change-stale-handoff.md。

- 2026-10-05｜Ingest｜记录整改交接与署名 review 补修指针、先变化来源的回归入口及整台刷新草稿确认边界；静态检查不代替 CI/浏览器验收。见 sandeval-remediation-scope-change-stale-handoff 与 sandeval-correction-reviewer-display-scope。

- 2026-10-05：补充 Sand Eval 第二轮只读 review 指针：整改换作者后的正式质检代改与冻结接续冲突，以及全工作台刷新丢失当前题；记录条件、调用链和未运行验证边界。

- 2026-10-07：补充 Sand Eval 四接口重复读取取证指针，保存部署源、完整请求trace、Hologres扫描和分片计划的验证方法；尚未优化或部署。

- 2026-10-07：补充 Sand Eval 换作者整改后正式质检代改的连续证据边界、来源回执到质量账本的中断恢复，以及完整工作台刷新保留题目与跨单隔离；关联业务提交 9b94a882d 和第二轮 review 修复记录，明确 CI/浏览器验收尚未完成。

- 2026-10-07：补入整改交接与署名修复的测试 PR #2241 和 rebase 核验入口；范围仅含四条任务提交，测试分支仅为目标，CI/合并/部署状态以链接回读为准。

- 2026-10-07：补充 Sand Eval 四接口无数据库变更方案及交叉审查指针，明确本人列表、阶段授权、幂等恢复与应用回退边界；本轮仅完成方案，未改业务代码或数据库。

- 2026-10-07：补入 PR #2241 首轮 CI 暴露的质量/来源代改引用差异与公开读取自递归调用契约；保存精确恢复边界、假源一致性和具名回归指针。

- 2026-10-07：补入四接口性能修复的独立工作区与本地分项提交指针；记录完整整改历史校验必须保留，targeted-direct转交Gate及结构检查基线缺口，未推送业务分支或部署。

- 2026-10-07：补入四接口性能修复正式审查和 main PR #2245 指针；PR 状态、Gate、性能验收及部署分别回读，未将创建 PR 视为交付验证。

- 2026-10-07：为整改交接与署名修复补充 main PR #2246 指针；记录干净开发分支更新、前序测试部署证据及 main Gate/浏览器/生产验收边界。

- 2026-10-07：核验整改重提交接修复上线后的生产事实，补入“新包生成不等于已交接 Sand”的判定方法及只读证据指针；正式提交与原检查员后继轮次分别验收。
- 2026-10-08 ingest: Sand 质检待验收与自验身份；记录不同关卡人员、当前复核资格、自验限制和只读核验方法，附生产证据指针。
- 2026-10-08 clarify: Sand 负责人是复核流程称呼，无独立可指派角色；根空间 sand_staff 派生身份与 sand_review 关卡分别核对。
- 2026-10-08 ingest: 补入 Sand 质检/复核真实身份只读授权复现方法、先资格后自验的拒绝顺序、外部委派边界及冻结人工复核配置来源。

- 2026-10-08：补充 Sand 质检人工验收的实时动作预检、历史冻结规则与现有自动复核入口指针；区分可执行预检、实际验收及尚未实施的代码方案。

- 2026-10-08：定位冯杰视频11.44秒停止为AAC音频坏包；独立浏览器复现、仅音轨修复完整播放、403帧画面哈希一致，保存只读生产与验证证据指针，未替换生产素材。

- 2026-10-08 ingest: 补入质检复验页上游 Sand 意见署名的独立覆盖边界、原 Sand 作者与当前复验人/标注员的身份区分、只读生产及部署源码取证指针；未修改或部署业务代码。

- 2026-10-08 ingest: 记录复验页原 Sand 意见署名修复提交、仲裁原作者与页面刷新边界；保存 CI 待验证及基线结构检查限制的证据指针。

- 2026-10-09 ingest: 保存复验原意见署名 review 与测试 PR #2266 指针，补充重放提交造成的测试基线冲突及分支 CI 与 PR 合并树的验证边界。

- 2026-10-09 ingest: 按用户直接 main PR 要求补 PR #2267 与 CI 修复指针，区分准确合并树验证、分支手动 Gate 和存量工具自检失败。

- 2026-10-09：Ingest Sand 直接整改后负责人再次退回的身份、轮次与可操作性边界；保存孔一凡/姜子涵只读证据指针，未实施生产恢复。

- 2026-10-09 ingest: 补充 Sand 直接整改被负责人再次退回后的配置快照版本门禁根因、线上代码只读复现与分派后入口限制建议；业务代码及生产数据未修改。

- 2026-10-09 ingest: 用户授权修复 Sand 直接整改负责人重复退回和手动重检旧配置；保存独立 main 基线任务分支、后端共用校验、真实持久化门禁回归和分支 CI 指针，生产未操作。

- 2026-10-09 ingest: 补充 Sand 直接整改修复 review 的存量恢复责任桥接缺口与完整闭环验收边界，保存隔离复现及配置推进对照指针；业务代码和生产未操作。

- 2026-10-09 ingest: 用户授权修复 Sand 存量直接整改责任桥接，补充正式祖先授权、系统验收意图/流水恢复、两端冻结策略绑定及完整 Sand 闭环回归指针；发布与生产恢复以修复记录独立核验。

- 2026-10-09 ingest: 结合 Agent 自迭代工程实践 PDF 审查 EVOLVE，保存当前源码锚点、七项设计问题及本地方法层反例指针；未修改业务实现或部署。

- 2026-10-09：新增 EVOLVE 交互与 Nextplay 原生评测接入方案指针，记录源码/线上只读证据入口、限制分层与实施验收边界。

- 2026-10-09：按用户评审纠正 EVOLVE 方案定位，从零生成 Case 与已有 Case 接入同等重要，撤回以 Nextplay 导入作为平台主流程的设计；同步原方案及索引指针。

- 2026-10-09：补充 EVOLVE 业务资产与 Work 解耦、历史版本差异、指标 CRUD、Benchmark 新建及持续扩充设计指针；仅方案，未实施数据或接口迁移。

- 2026-10-09 ingest: 记录人类授权误下发素材恢复的边界与证据入口，区分终结与有效下发历史；通过正式软删除保留历史，并独立核对可选范围、正常批次及页面。

- 2026-10-09：EVOLVE 多套 Benchmark（效果/性能/成本）、Maxwell 风格交互原型与 12 个 Figma/SVG 交付画板；补充开工缺口及模拟/真实实施边界，指针见 evolve-nextplay-entry-plan-20261009。

- 2026-10-09：录入 Sand Eval 复验报告部分提交后的验收阻断；记录只读取证、409与autocommit证据边界、整改接续和列表/命令资格差异及正规恢复范围。

- 2026-10-09：补充 EVOLVE 用户路径评审纠正：通用方法派生业务指标，已有 Case/Judge 接入、人工复核与重评边界，标明 V5 原型缺口与完整交互规范指针。

- 2026-10-09：记录 EVOLVE 界面文案纠正：移除教学编号、口语问句与设计讲解，使用功能名称和明确操作。

- 2026-10-09：补充 EVOLVE 原型动线与视觉审查指针，记录重复运行配置、返回上下文和复核缺口的截图证据，区分官方产品参考与本地实测；未修改原型实现。

- 2026-10-09：记录 AI 产品设计技能选型入口与整体动线交付约束；仅核验技能文档，未安装或开展产品效果验收。

- 2026-10-09：补充 Sand Eval 复验部分提交修复与追加审查指针，记录报告补登记和责任关闭的不同判据、只读请求事实复用、单批恢复/独立回读及测试集成与发布边界。

- 2026-10-09：记录 EVOLVE 原型复用 Maxwell 真实组件、稳定 Benchmark 页头和运行配置入口的要求及 V6 验证指针；正式平台与完整评分复核链路未实施。

- 2026-10-09：完成三个设计技能的 Codex 用户级安装，保留已有 Frontend Design；记录 ZIP launcher 执行权限检查与搜索/引擎启动验收入口。

- 2026-10-09：记录 EVOLVE V7 完整原型、三类使用者及多人 Skill 调优/人工复核要求；纠正原生 Select 与 EvolveSelect 混用，保存独立 critique、harden 和真实浏览器验收指针，区分本机模拟与正式接入。

- 2026-10-09：补充 EVOLVE 从零对话协作、候选修订与固定基线、谱系显式来源、有效评分题目集合的趋势可比规则；保存完整体验与增量验收指针，保持前端模拟边界。
- 2026-10-09：记录 EVOLVE 布局与动效审查、趋势/谱系返回上下文问题和用户喜欢的 VidMuse 波纹背景；保存未实施的设计方案及证据指针，区分功能通过与持续操作顺畅。

- 2026-10-09：更新 EVOLVE 完整产品组织与交互验收指针；保留 Benchmark 核心，区分被测对象/调优 Agent/执行适配器，记录 HTTP 与 A2A 能力边界、动效和历史/候选归属修复。

- 2026-10-10：记录 EVOLVE 负责人/调优全链路复审，保留通用平台边界；补充联合评分关联、导入与候选基线接续、候选版本隔离及真实后端差距的证据指针。

- 2026-10-10：记录 EVOLVE 原型确认后的正式实施入口；补充 YAML 序列化适配、旧接口共用命令、Work membership 触发器和业务级分页/导入性能边界，明确具体接口迁移仍待确认。

- 2026-10-10：记录 EVOLVE 修订方案实施批准和仅 EVOLVE 域约束；补充目录 Agent 会话权限、按需定义/证据读取及来源依据持久化一致性检查指针。迁移仅文件，真实数据库和 Agent 验收仍独立。

- 2026-10-10：补充 EVOLVE 用例维护、四格式导入与异步编辑验收指针；记录 render prop 响应式、重复 Escape、文件读取锁及模拟/真实验收边界。

- 2026-10-10：补充 EVOLVE 共享标准与 Benchmark 原子修订指针；记录名称去重限制、Run/判卷来源 Work 断点和批量 SQL JSON 字段一致性，区分新增契约待确认与已批准实现。

- 2026-10-10：补充 EVOLVE 共享标准事务采用、判卷/反馈/候选验证技术证据入口；记录正文有界批次、Trial 关联授权和谱系遍历缓存范围，保留数据库及自然 Agent 验收边界。
- 2026-10-10 ingest：EVOLVE 候选验证上下文、成对比较限流与共享标准第 8/6.1 节授权；补充元数据仓储和迁移未执行的核验指针。

- 2026-10-10：新增 Sand Eval 换空间与个人派题核验入口，记录同名账号、生产配置核验及受控批次改派指针；仅只读调查，登录原因待报错核验。

- 2026-10-10：补充 EVOLVE 共享标准采用/修订对比、最小前置条件、Benchmark 精确版本及维护工具证据指针；数据库迁移和真实性能仍未执行。

- 2026-10-10：补充 EVOLVE Benchmark 建议性能力检查、有界启动准备、重试身份及返回上下文指针；明确 Work 依赖尚未解耦，未执行数据库操作。

- 2026-10-10：ingest Sand Eval 16:00–17:02 API 卡顿取证指针；记录 init_warehouse 服务端耗时、同 digest 前后对照、lock_trx 与触发负载未明的边界。

- 2026-10-10：补充已授权的跨业务数据库取证，定位 Caption FPS 动作召回新增负载与既有 videoonly 压力叠加；保留未做停启对照、账号可见性及过滤条件脱敏边界。

- 2026-10-10：补充 EVOLVE 直接评测与人工复核实现指针，记录幂等深拷贝、并发复核、列表采用值与迁移文件权限边界。

- 2026-10-10：补充 EVOLVE 原证据重评、ModelSelect 默认回调、独立候选验证及分页返回的 Why/How 与实施验收指针；迁移未执行，整体目标仍进行中。
- 2026-10-10：补充 Sand Eval 待提交包的视角排查指针，区分 Sand 观察页提示、供应商提交资格及真实提交结果；反馈目标包仍待确认，未执行生产写入。
- 2026-10-10：用户确认纸面 08 包后，以实际负责人权限及双 Pod 只读证据定位唯一历史标注退回未闭环；记录祖先授权与关闭依据边界，未修改生产或代为提交。
- 2026-10-10：补充纸面 08 包历史标注退回的受控恢复工具、固定计划/审计/独立回读指针，区分处置关闭与验收后整包汇总、实际提交资格及代码发布。

- 2026-10-10：补充 EVOLVE 原单位指标、逐题绑定、跨上下文冻结证据校验、汇总计算开销及组成资产返回路径指针；保留模拟/真实验收与迁移文件边界。

- 2026-10-10：补充 EVOLVE 结果投影与人工复核并发的 Why/How、分页一致性及正式组件验收指针；仅迁移文件，数据库与 Benchmark 趋势边界明确。

- 2026-10-10 ingest: EVOLVE Benchmark 结果关联/分页与原生评分协议、目录显示名和服务到标准闭环；保存技术验收指针，不宣称数据库或业务等价完成。

- 2026-10-10 ingest：补充 EVOLVE 7.18–7.20 的判定口径、子集重评、统一下拉与历史版本选择 Why/How 和代码验收指针；不宣称数据库或自然 Agent 验收。

- 2026-10-10 ingest：补充 EVOLVE 7.21–7.23 的基线承接、可信会话、原生 Judge 谱系、独立资产保存及查询/审阅恢复的 Why/How；只存代码验收指针，迁移未执行。

- 2026-10-10 ingest：补充 EVOLVE 7.24 的定义/结果历史区分、精确组合恢复、并发修改接续与分页性能 Why/How；仅代码及模拟验收指针。

- 2026-10-11 ingest：补充 EVOLVE 7.25 共享用例诊断、有界正文读取、原生指标身份、真实报告分派与逐题返回的 Why/How；保存代码/技术验收指针，不宣称整个目标或跨 Work 候选闭环完成。

- 2026-10-11 ingest：补充 EVOLVE 7.26 固定来源运行、晚完成证据关联、候选样本批读及原生正例的 Why/How；保存技术验收指针，不把旧搜索或真实数据库验收包含其中。

- 2026-10-11 ingest：补充 EVOLVE 7.27–7.28 方法适用范围与任务用例引用的 Why/How、正式组件模拟走查及数据库只读验证边界。

- 2026-10-11：补录 EVOLVE 候选同页结果对照与来源索引方法及验收指针；数据库集成/计划仍未执行，不涉及业务仓库提交。

- 2026-10-11：补充 EVOLVE 直接评测与旧待办兼容的 Why/How、分页前过滤、精确 Run 返回及技术验收指针；未执行数据库操作。

- 2026-10-12：补充 Sand Eval 质量中心“1/1 已保存但报告未提交”的证据核验与本人提交边界；记录鸿鑫 10 题包报告指针及 Nginx/SLS 日志格式检查。

- 2026-10-12：补充历史标注退回修复 main PR #2364 的交付指针，区分单包恢复、分支 Gate、main PR 验证及正式发布。

- 2026-10-12：补充 EVOLVE 当前分支审查的 Why/How 与代码证据指针，覆盖共享标准复用、旧 Benchmark 提示、迁移事务、错误映射和维护类型兼容；未执行数据库迁移。

- 2026-10-12：记录 EVOLVE 单提交 main PR #336 的交付指针与回读方法；数据库迁移只提交文件，未执行。

- 2026-10-12 ingest: EVOLVE PR #336 CI 排障指针，补充根目录守卫/迁移部署清单与 amd64 浮点容差，保留数据库仅文件和实时 PR 证据边界。

- 2026-10-12 ingest: EVOLVE PR #336 合并后 dev 发布预检指针；保留数据库仅文件授权边界，等待缺失迁移的明确执行授权，未切换部署。

- 2026-10-12 ingest: 用户授权 dev 0014–0031 迁移，记录 EVOLVE/Studio 发布 run 与独立只读回验；保留部署成功与真实业务评测边界。

- 2026-10-12 ingest: Nextplay 独立 Benchmark 接入方案指针；区分通用格式与业务适配、原 Judge 与简化 rubric、历史成绩与平台执行，保留只读核对边界。

- 2026-10-12 ingest: Nextplay 已有 Eval Service 的扩展位置与 dev 数据库确认边界；记录离线导出实际契约校验指针，保留评分校准、真实导入和部署未完成边界。

- 2026-10-12 ingest: EVOLVE 对象谱系截图与源码审查指针；记录稀疏布局、可比趋势和明确来源的约束，保留产品修改与真实验证边界。

- 2026-10-12 ingest: 补充 EVOLVE 完整趋势与调优路径阅读目标，记录当前分散入口和分页范围核验指针；未实施界面修改。

- 2026-10-12 ingest: 补充 Sand Eval 白马样本跨轮次题号变化取证；区分供应商历史编号与 Sand 逐题意见，记录检查项 ID 排序根因、稳定原题顺序与逐轮映射验收指针；业务保持只读。

- 2026-10-12 ingest: EVOLVE 完整趋势与调优谱系本地实施及真实页面验收指针；记录旧统计与新结果投影兼容、精确返回定位和可区分范围，保留技术大历史测试与线上发布边界。

- 2026-10-12 ingest: 更新 Nextplay 独立 Benchmark 接入入口，补充部署/资产证据指针、PostgreSQL 时间精度导入冲突和 A2A 基准绑定边界。

- 2026-10-12：Nextplay 接入入口追加 MCP 实际登记 schema 同步及 hidden 资产隔离验收指针，真实执行状态仍查实施记录。

- 2026-10-12 Ingest：转派后普通标注产生新版与原质检冻结版冲突；补充逐卡审计、正式回执和新版已另行送审时的新旧任务核对方法。来源：output/deng-qc-version-20261012/report.md；生产仅只读。

- 2026-10-12：补充 EVOLVE 对象演进/单任务谱系关联、多指标时间轴与条件化对比的 Why/How 和真实页面验收指针；纠正任务列表替代整体谱系。

- 2026-10-12：补充 A2A 消息 JSON 与可读请求文件的能力边界；单题 execution_error 和待确认契约仅存证据指针。

- 2026-10-12：补充转派后冻结质检冲突的源码证据和修复方案指针；建议稳定工作项冻结门禁及跨批次有效送审链，未改业务代码或生产数据。

- 2026-10-12：补充 EVOLVE 谱系连续交互复查、画布边界、可读方案正文、明确编号含义及跨视图筛选一致性的 Why/How；保存审查与真实页面证据指针。

- 2026-10-12：补充 Nextplay 独立 Benchmark 完整 review 指针；记录跨 Run 评分身份、取消恢复与共享队列调度的 Why/How，区分 CI 和真实评分验收。

- 2026-10-12：补充单样本通过率、原始分项/冻结标准、通用指标单位/方向/类别与全指标图优先下钻的 Why/How，保留真实页面及技术验证边界。

- 2026-10-12：记录可梦两题 Sand 第 3 轮代改受阻的只读根因与源码证据：顶层汇总换版和停止 Sand 修订未进入可见基线；未修改生产状态。

- 2026-10-12：记录无空间账号仍持有 V3 未作答卡的普通改派拒绝、题池义务与身份 guard 释放边界；保存受控回收 CLI、CI 与生产执行状态指针。

- 2026-10-12：补充 Nextplay 独立 Benchmark 的输入边界与原字节保真、Checkbox 样式与按需内容预览、并行发布排空保护及真实评分未完成证据指针。

- 2026-10-12：补充转派后冻结约束修复的测试 PR、真实第 5 批次入口和验收边界指针；尚未发布，未修改生产状态。

- 2026-10-12：补充 Nextplay 独立 Benchmark 统一 PR 342、响应正文中断与报告超限区分、幂等重试兼容性及审查证据指针。

- 2026-10-12：补充未作答卡回收的生产网络与客户端组合核验方法；保存明确凭据授权、运营执行及独立核验指针，动态业务结果留在本地报告。

- 2026-10-12：补充 Sand 连续退回继承修复的代码、测试 PR 和真实生产数据只读验证指针；未合并或部署，未修改生产数据。

- 2026-10-12：补充 Sand Eval 原批次题号冻结、历史轮次映射、正式 TEST 全链路验收与 main PR 2386 指针，记录转交老答案兼容及 Hologres 重名列导致 SQLite 漏测的坑。

- 2026-10-12：补充 EVOLVE 原报告封装/JSON 转义导致读写预算不一致的 Why/How、真实 CAS 边界回归及 PR 342 修复合并核验指针。

- 2026-10-12：记录 Sand Eval 题序验收中只读质检页误显示未保存并拦截离页的附带观察，保留源码与实测证据指针，不与服务端提交结果混淆。

- 2026-10-12：补充 Nextplay A2A 400 的 API/Worker 输入组件装配差异、生产构造入口回归和 PR 344/真实复验指针。

- 2026-10-12：补充跨工作台题序修复的性能核验入口：全量题序分页、首次冻结及旧数据分块重复批次投影、按锁定驱动验证参数上限；记录输入规模核验不能替代真实数据库延迟证据。

- 2026-10-12：记录 Maxwell dev 发布范围纠正：最新 main 表示版本来源，服务按改动影响选择；保留已发生发布及取消的证据指针。

- 2026-10-12：补充 Nextplay 单题真实运行中的 Preset 工具引用兼容性排查入口，区分 A2A 派发成功与目标执行/评分成功。

- 2026-10-12：补充题序与连续 Sand 修订继承组合发布、五题两轮退回及第三轮候选/闭环验证入口；更新实际 TEST push 自动部署、合并身份与最终精确头 Gate 的核验方法。

- 2026-10-12：记录题序发布后原题号被误当质检题量的排查：固定样本、源批次、已判断数与工作台类型独立核验；建议原标注题号与样本进度分开显示。

## [2026-10-12] ingest | Nextplay 全流程复查指针：middleware 能力、证据保存与清理、结果读取重试、10 MiB 边界和方法入口；遵从暂不提交指令，保留本地修改。

- 2026-10-12：记录已发布题序重排与相邻项保存推进的衔接缺口；区分全新批次顺做、旧批次混排及本轮/历史判断，保留待实施修复方向与验证范围。

- 2026-10-12：记录直接评测与 Agent 调优职责纠正及源码核对指针；方案待确认，不移除调优能力，暂不提交。

- 2026-10-12：按用户纠正撤回重复 A2A 执行队列/任务表方案，记录复用 Nextplay /evaluations、原始证据清理前保存及排除飞书展示投影的边界；业务代码仍不提交。

- 2026-10-12：记录执行与评分分离的源码指针、原始 ExecutionResult 的离线一致性证据及收敛协议/字段待确认边界；未执行真实模型、业务提交或部署。

## [2026-10-12] ingest | Sand Eval 改派、换人与复验问题复盘及重构审查：稳定卡/版本/责任分离、正式退回闭环、历史语义、旧批次和中断恢复验收；交付状态留 PR 指针，重构仅为建议。

- 2026-10-12：补充Nextplay/EVOLVE稳定Case及指标关联、最新内容运行与历史快照边界，记录已批准HTTP批次代码实施和中断恢复测试的查询指针。

## [2026-10-12] ingest | Sand Eval 用户实体图审查：ANSWER_CARD 稳定身份、人员关系历史/当前语义、检查批次 0..1 与多轮记录、退回闭环和可恢复命令；原图原样留证，结论限截图可见范围。

- 2026-10-12：补充 Maxwell 失败原件保存与详情读取、证据保留策略、等待输入取消遗漏及批次取消待核对指针；技术回归与真实取分边界分开。

- 2026-10-12：补充Nextplay清理失败不删租约、独立结果迁移入口和指标名称来源的Why/How及本地回归指针；未执行迁移或更新线上资产。

- 2026-10-12：记录结果提交回执丢失不可判定为执行失败的原因、同Attempt恢复和有界原件重写指针，明确本地故障注入与真实数据库验证边界。

- 2026-10-13：录入 Sand Eval 工作台身份解析 404 的分层取证方法及澳鹏 9.30 声音任务证据指针；区分当前可见、历史失败与原始原因未知，未执行业务数据修复。

- 2026-10-13：补充 Sand Eval 单题正式保存与答案回显分层取证：重复版本、点击前旧值、客户端时钟、准确题号及 leader/follower 读取对照；历史响应正文缺失时保留根因未知，未执行业务数据或代码修复。

- 2026-10-13：补充 Sand Eval 新质检轮次入口404的同实例普通读取/leader对照、本人详情和列表及自然收敛复核；候选替身需保留同次原路基线，现时恢复不代表永久修复，未修改生产。

- 2026-10-13：录入 EVOLVE 逐页 Case 编辑布局与本地交互验收指针、Provider 规则下钻保真、按钮内层居中导致的排版问题，以及趋势/谱系入口方向和 Benchmark 内容读取缺口；业务代码未提交、未部署。

2026-10-13 | ingest | sandeval-workbench-context-404-evidence | 追加质检代改后精确答案普通读取/leader 不一致的取证方法、完整草稿对照和前端判断阻塞；现场结论存报告指针，未写生产数据。

- 2026-10-13：补充张靖茹新质检入口404的应用代码成因与精确责任人/授权主节点读取修复清单；生产部署漂移核对与基础设施触发原因未知边界存只读报告。

- 2026-10-13：补充 EVOLVE 指标目录布局与实际父容器验收指针，记录固定容器宽度、inline-size containment 与段落样式覆盖的排查方法；业务代码仅本地修改。

- 2026-10-13：记录质检入口普通读取回归的固定提交8406e9499、main PR #2299与生产发布任务考古指针；区分代码引入、合并、发布和历史计算组隔离时间。

- 2026-10-13：追加纸面质检代改后七次404、全四副本覆盖和现时读取恢复的只读案例指针；核对发布结束与失败时间，保留未保存输入和永久修复证据边界。

- 2026-10-13：补充 Nextplay 真实取分准备度与 EVOLVE 整站布局规划指针，区分本地回归、表单接入、环境启用及真实评分；记录用户确认导航和内联指标生效边界，业务代码未提交、未迁移、未部署。

- 2026-10-13：复核 EVOLVE 当前模式的设计缺口，记录新工作台跨任务基线/独立验证与旧搜索、原生指标与旧总分决策的接线入口，以及统一采纳/独立验收/校准/预算边界；既有方法测试通过，未运行真实 Agent 或部署。

- 2026-10-13：补证纸面新答案普通读取0行、空数组字段查询大结果，以及王美华多次保存后的明确旧版本绑定；记录request/trace/query实参与calls关联方法、回执版本衔接修复边界及新部署只改owner的核对指针，未写生产。

- 2026-10-13：录入 Sand Eval 主任务发布 Follower 误报不存在的核验方法，关联脱敏运行证据、历史镜像代码和跨 Pod 只读复现；副本滞后底层原因未确认，未执行生产写入。

- 2026-10-13：补充主任务发布 Follower 问题的 Git 考古：PR #1173 的创建人检查、PR #1160 的事务外备题读取、PR #1892 的外层校验回归；明确合入 main、生产部署与副本积压触发时间的边界。

- 2026-10-13 ingest: 新增 Hologres 副本同步延迟取证入口，记录实例级最大值、全计算组资源对照及触发候选与因果验证边界；详见 domains/sandai-data-smith/refs/hologres-replica-sync-lag-20261013.md。

- 2026-10-13：补证副本延迟的四日曲线与最近 41 个关闭 PR/26 个 main 合并，核对 #2383/#2386/#2391 的实际发布及转交耗时；确认持续复制延迟放大旧缺口，未将时间兼容候选当作已证明根因。
- 2026-10-13: 恢复补记 Sand Eval 来源答案权威读与回执版本修复设计；追加新退回入口 false 404 和单题保存、批次交接、本人首页文案分歧的只读取证指针，以及 disposition_owner 主节点修复 main PR #2406 的交付入口。

- 2026-10-13：结合同日 Hologres 底层报告，独立复核 sand_worm/sand_data_hub/sand_vibable 小 Follower 满载指标，补充 samples 批量更新的更强触发候选与 PR 来源、具体 Shard 和停启因果仍未确认的边界。

- 2026-10-13 ingest：补充 Sand Eval 失败副本仍占素材、正式终止授权、零执行任务预检及主任务/个人派题分层核验指针；证据见图虫精筛试标下发报告。

- 2026-10-13：补充 Nextplay dev 发布/真实取分验收指针与 Agent 指标目录读取缺口；区分稳定资产、运行快照和自然生成验收。

- 2026-10-13 ingest：补充图虫精筛三包下发中批次开放开关、人数锁定及质量系统规则独立回读的 Why/How 与验收指针。

- 2026-10-13：补充第 6 批次固定答案上下文失败取证与复用原分配恢复边界，新增 [分配冻结 execution](domains/sandai-data-smith/pitfalls/sandeval-allocation-frozen-execution-context.md)。

2026-10-13 — Ingest Sand Eval 整批恢复未派题的精确范围、完整答案归档、写入锁与独立读取核验指针；本次动态事实留在本地操作报告。

- 2026-10-13：补充自动复验的管理员确认流程评估及当前生产证据指针；区分截图历史状态、同包其他批次自动成功和目标批次实际接续，未修改产品流程。

- 2026-10-13 ingest：补充 Nextplay 大证据传输设计指针；记录内联往返、流式全链路、不可变归档及窗口重复全件校验边界，方案尚未实施。

- 2026-10-13：录入关小琪实例整改回交旧答案与新轮代改保护的 Why/How；区分转派、停止轮次修订和回交取版滞后，当前读取一致不代替历史延迟证明。

- 2026-10-13 ingest：补充长批次评分启动时机与 WallTime 语义核验指针，不将尚无判定直接归为评分服务失败。

- 2026-10-13：补充关小琪指定批次的正式后继复验恢复 Why/How 与执行证据；旧冻结成员和判断保留，来源答案不改，系统性取版修复尚未发布。

2026-10-13 | ingest | EVOLVE 用户设计约束：用例评分核心地位、去泛化提示、页面连续性与清晰关系；记录未批准原型的来源和边界。
- 2026-10-13 ingest：已验收批次退回质检后缺少后继重检，记录指定批次原生恢复、历史保全、完整退回权限与独立回读边界。

- 2026-10-13 ingest：补充 EVOLVE 先画对象关系与完整操作流程的用户要求，保存重评/重新执行、基准版本及实际应用边界的核对指针。

- 2026-10-13：录入 EVOLVE/Nextplay 原件与评分报告恢复指针，补充共享 Case 权限、JSON 键序、迁移接线及 PR/部署分开授权；实时状态留在本轮收尾记录。

- 2026-10-13：补充 EVOLVE/Nextplay 长事件原件、冻结资源与快照持久性、评分报告归档期登记保护、Case 分层容量及本地 1 GiB 技术证明的核对指针；不将本地测试记录为 dev 业务通过。

- 2026-10-13：补充 EVOLVE/Nextplay 干净 main 整合与 Judge 构建前提，记录评测覆盖展示、接入向导失败不可伪装空列表的核对指针；不把本地组件验证作为真实业务闭环。

- 2026-10-14：补充 EVOLVE 批次封装与接纳回执恢复、任务谱系只读结果和跨任务固定基线的 Why/How 及验证入口；仅本地实现，部署仍须确认。见 [原件与评分报告恢复](domains/maxwell/refs/evolve-original-evidence-and-report-recovery.md)。

- 2026-10-14：补充 Benchmark 全历史与指标分页一致性、原单位与覆盖展示的核对入口；Case/规则受权投影仍按契约确认推进，不把局部 UI 验证作为完整业务验收。见 [原件与评分报告恢复](domains/maxwell/refs/evolve-original-evidence-and-report-recovery.md)。

- 2026-10-14：记录 EVOLVE/Nextplay 新建与编辑 Case 的冻结附件评分、原题库回退缺陷及 Judge 缓存身份核对指针；本地技术回归与真实 65 题/调优闭环继续分开，部署须单独确认。

- 2026-10-14：补充 EVOLVE/Nextplay 逐题原件与原评分归因、历史发布覆盖修复的核验方法及缺分原说明展示指针；执行重跑与已有原件重评分开，技术测试不代替真实取分。见 [原件与评分报告恢复](domains/maxwell/refs/evolve-original-evidence-and-report-recovery.md)。

- 2026-10-14：补充历史评测进入 HTTP 资源调优时的冻结来源、父候选完整替换、拒绝当前配置回退及本地验证边界，见 `domains/maxwell/refs/evolve-original-evidence-and-report-recovery.md`。

- 2026-10-14：补充多 Provider 输入身份与摘要顺序、65 题新身份确定性评分覆盖，以及合法维度换序引发规则错位的核验和契约确认指针，见 `domains/maxwell/refs/evolve-original-evidence-and-report-recovery.md`。

- 2026-10-14：补充 EVOLVE Case/指标阅读布局、Schema 值保真、目录失败重试与本地验收边界指针。

- 2026-10-14：ingest EVOLVE Provider 规则稳定身份定位与陈旧编辑保护，更新原件/评分链路引用页及索引；实时实现和验证结果保留为审查台账指针。

- 2026-10-14：补充 EVOLVE Case 原请求指纹、目录漂移后的保存重放、当前/历史隐藏权限、并发首次结果与 JSONB 验证边界；指向链路台账，不固化发布状态。

- 2026-10-14：补充 Benchmark 关联内容的受权只读投影、未显示共享规则的游标失效、来源歧义、大配置完整分页与编辑返回上下文；实现及验收边界指向链路台账。

- 2026-10-14：补充 EVOLVE 共享指标引用范围的当前头、原 Benchmark Judge、逐题覆盖、有界分页和草稿保留边界；实现与验证仅留台账指针，部署仍须另行确认。

- 2026-10-14：补充 EVOLVE 集成测试资产归属、UTF-8 / ANALYZE 前提与 Nextplay 测试环境指针；本地技术验证不替代真实评分、完整审查或部署授权。

- 2026-10-14：补充 EVOLVE 目录连接与被测对象的独立筛选、读取失败语义及页面证据边界；实现状态与截图引用本地验收记录，不等同于真实评分。

- 2026-10-14：补充 Nextplay 执行与评分队列并发锁及失效租约续租的真实数据库验证指针；本地输入 / 原件持久化不替代真实评分、生产兼容或部署授权。

- 2026-10-14：补充 EVOLVE 调优基线与候选复测的信息层级、历史身份和重试验证指针；保留模拟提交与实际应用 / 评分的证据边界。

- 2026-10-14：补充执行 Worker 控制失效、在途接纳与收尾二次异常的恢复指针；保留租约门禁及停止 / 完成证明的区别。

- 2026-10-14：补充直接评测入口的信息层级与失败替换保护；明确保留旧选择后才提交，本地模拟与真实评分分开记录。

- 2026-10-14：补充 EVOLVE 接入登记与检查恢复、Agent 预填声明及隐藏字段边界；实现和浏览器验证仅保留证据指针。

- 2026-10-14 | ingest | 补 Nextplay 临时资源部分删除、响应丢失后的重试和进程中断边界；保存本地技术验证与真实取分/跨 Pod 恢复的区分及复核指针。

- 2026-10-14 | ingest | 补原件采集失败后的租约保留、精确可选目录缺失 / 分页完整性判断与两类执行入口验证；记录大候选资源仍缺受权引用链路。

- 2026-10-14 ingest：补充 Nextplay 评分提交断连、终态重放、完成时间和持久恢复的证据边界；实现与本地 MySQL 回归留指针。

- 2026-10-14 ingest：记录 EVOLVE HTTP 资源提案的冻结版本读取、Provider 类别、父候选继承与连续合同验证入口；区分大候选编辑和真实模型验收。

- 2026-10-14 ingest：记录 EVOLVE 大候选文件引用 / 编辑 / 阅读入口及候选应用证据边界；源码、测试与未完成验收仅留指针。

- 2026-10-14 ingest：补充 EVOLVE 回执丢失后再次拒绝仍须追踪取消，以及部分取消状态持久化后禁止重发的 Why/How；修复与验证仅保留批次恢复复核指针。

- 2026-10-14：更新 EVOLVE 历史规则阅读指针：目录独立版本与冻结材料隔离，普通 Case 版本匹配、内置条件及本地浏览器验证边界；业务代码未提交或部署。

- 2026-10-14 ingest：补充 EVOLVE 归因阶段的冻结 HTTP 资源清单、只读元数据与大 Manifest 边界；连接复核 / 失败日志仅留指针，业务代码未提交或部署。

- 2026-10-14 ingest：记录人工复核的结果作用域、草稿保留边界与布局验收指针；真实评分和本地组件验证保持区分。

- 2026-10-14：补录 Nextplay 执行到评分跨阶段技术验证指针，区分实际产物交接与真实模型取分。

- 2026-10-14：补充 EVOLVE 候选自动准备、清单传输容量与草稿独立边界指针；本地回归不替代真实模型 / Provider 验收。

- 2026-10-14：补充 EVOLVE 大草稿起草、JSONB 容量与人工审阅 / 冻结验证指针，区分本地数据库 / SSR 和未完成浏览器验收；不记录为真实评分或部署。

- 2026-10-14：补充 EVOLVE Provider JSON 身份比较、Case 保存回归和真实评分证据边界的复核入口。

- 2026-10-14：补充草稿审阅在窄侧栏 / 主区域的容器宽度问题及浏览器验证指针，保持模拟保存与真实评分的证据边界。

- 2026-10-14：补充 EVOLVE 原件完整性失败分类和评分摘要数值身份的 Why / How 与本地回归指针；真实评分及部署状态留在专项记录。

- 2026-10-14 ingest：补充 EVOLVE 逐题结果连续阅读的页内身份、焦点与恢复原则，链接本地浏览验证，更新目录；不将示例成绩当真实评分。
- 2026-10-14 ingest：临科 02 三笔质检分配原生续跑，记录来源上下文门禁、历史原因边界、成功批次保护及真实本人列表验收指针。

- 2026-10-14：补充 EVOLVE 异步评分状态中断分类、故障触达验证与同身份恢复指针，范围与测试见 evolve-measurement-recovery-review-20261014.md；未部署业务服务。
- 2026-10-14 ingest：补证临科三笔分配的历史阶段、精确上下文零行 SQL 与旧版本参数，记录来源一致读和受控接续修复及数据库侧未知边界。

- 2026-10-14 · ingest：指标编辑与引用范围的布局、草稿保护和本地验证边界；实现与截图仅存报告指针，未部署或提交业务代码。

- 2026-10-14 · ingest：Nextplay 取消恢复遇到已删除 Thread 的精确判断，关联原生删除先终结 Run 的源码与测试；保留真实取分未完成及未部署边界。

- 2026-10-14 ingest：补充来源 Leader 读取、固定版本不漂移、请求内有界幂等重试，以及分支 CI 与测试分支集成的不同证据边界。

- 2026-10-14：补充已完成卡误转派后整批退回阻断的原作者接回方法、冻结计划与精确卡守卫、不同 Pod 主库独立回读和真实质检员接收人校验；具体实例仅存本次处理报告指针。

- 2026-10-14 ingest：补充 EVOLVE 异步结果更新与选中身份保护的 Why / How，记录后续只聚焦桌面交互；本地示例分数与真实评分分开。

- 2026-10-14 ingest：更新质检修复 main PR / 精确 head Gate 指针，记录源码行号变化须同步生成性能档案的 freshness 约束。

- 2026-10-14 ingest：记录候选对照独立于 Run 终态的汇总刷新、复核联动和分页口径；桌面组件示例不作为真实调优效果。

- 2026-10-14 ingest：整机空间清理的 Go 缓存与测试证据分离、iCloud 扫描停滞和会话/虚拟磁盘保留边界；容量及逐路径执行结果仅存报告指针。

- 2026-10-14 ingest：保存质检修复 review 中权限读取与答案读取必须对齐、真实数据库异常需经过适配器分类的 Why / How；仅模拟复现，未新增业务修改或生产操作。

- 2026-10-14 ingest：扩展跨仓库与工作树缓存扫描，补充 services/.tmp、嵌套实验仓库和 Claude 工作树的漏扫点；包依赖与实验数据继续保留，结果见同一清理报告。

- 2026-10-14 ingest：记录 Nextplay 断连后回滚掩盖原始异常的 Why / How，测试需关闭真实连接；实现与回归状态只存报告指针。

- 2026-10-14 ingest：调优基线异步更新、Trial 判定统计与谱系往返上下文；增补桌面衔接证据指针，模拟提交不代表真实应用或得分。

- 2026-10-14 ingest：补充 EVOLVE 多 Provider 原件下载身份边界、完整引用与包内 ID 分工，以及实际正文/权限回归指针；仅本地技术证据。

- 2026-10-14 ingest：EVOLVE 桌面 Benchmark 内容 / 运行规则并排、单项撤销保留草稿与历史冻结引用；实现和本地验证仅存记录指针。

- 2026-10-14：补充 EVOLVE 实际 Case 编辑器保存输出到 Nextplay 校验 / 评分的跨系统验证方法；保留真实运行与确定性模型的证据边界，更新索引和验证记录指针。

- 2026-10-14 ingest：补充 Case 目录错误恢复、开放对象类型与草稿保护、YAML 解析一致性的原因和复用方法；源码与桌面证据仅存记录指针。

- 2026-10-14 ingest：补充 pnpm auto clone 与 APFS 共享块导致目录占用/物理回收差异、nlink 检查的证明边界及按 store 版本使用官方 prune 的方法；具体清理结果和依赖样本核验只存报告指针。

- 2026-10-14 ingest：补充误点待定后已交卷的未分配个人批次恢复、原生派生卡 ID、真实 checkpoint 与正式答案分离、精确撤回守卫及本人重新提交边界；实例与运行验收仅存处理报告指针。

- 2026-10-14 ingest：更新质检 review 两项修复的 main PR / 精确 head Gate 指针，并记录朱炜整批退回的历史祖先误判；退回链只读取证与代码修复分开。

- 2026-10-14 ingest：EVOLVE 最新 main 整合中的构造器默认值与迁移打包边界，记录同基线失败复现及 PR 验证指针。
- 2026-10-14 ingest：补充 EVOLVE PR CI 暴露的 GOWORK=off 独立模块依赖边界；运行状态仍查 PR 当前 head。

- 2026-10-14 ingest：补充 EVOLVE 内置 Judge 与 Nextplay 原生指标的协议边界、通用组合方向和端到端验收要求。

- 2026-10-14 ingest：补充整改两次转交后历史上级许可版本失配的只读诊断、答案准备度与授权分离、缺父恢复工具适用边界及保留原结果的本人操作建议；本单证据和未改全局规则选择仅存报告指针。

- 2026-10-14：补充历史退回链 PR #2438、连续重检承接封存整改的验收依据与完整回归指针；未执行生产写入或发布。

- 2026-10-14 ingest：记录整改待定排除本次复验的用户裁决、完整草稿与权限链、冻结范围和抽样验证指针，以及普通结果契约与双栏吸顶边界；发布状态留 PR #2439 指针。

- 2026-10-14：记录 PR #2438 的历史退回验收重放反例，隔离假数据复现两种 autocommit 中断边界；业务代码与生产未修改。

- 2026-10-14：整改待定与吸顶验收截图已独立归档至 Playground，清理本地夹具后更新证据指针；最终工作流结果仍以 PR #2439 链接为准。

- 2026-10-14：补充 PR #2438 的 P1 验收中断恢复修复及当前提交绿色 Gate 指针；同次验收、冻结授权和责任版本校验保留，生产未写入或发布。

- 2026-10-14 ingest：补充 EVOLVE/Nextplay 合并后发布验证指针、镜像拉取导致工作流超时的核验方法，以及共享存储与当前基线准备、旧快照漂移的真实验收边界。

- 2026-10-14 review ingest：保存整改待定多轮历史排除与进度摘要的核查方法、PR 精确版本及本地复现指针；未修改业务代码或生产数据。

- 2026-10-14 ingest：记录 Nextplay 内部 Agent 调用、业务准备与评分职责的复核指针，区分快照保留和 PVC 实现；补充 EVOLVE 整页层次与执行终态不等于评分成功的界面验收规则。
- 2026-10-14：补充整改转交后的具体版本回退明示批准边界、仅本单依赖摘要及原生门禁/本人工作台独立验收指针。

- 2026-10-14 fix ingest：补充 PR #2439 两项 review 修复的历史排除继承、有效范围进度及异常成员回归指针；最新验证和发布状态仍以提交、PR 与 Gate 为准。

- 2026-10-14：整改待定修复的回归夹具已核对领域对象与接口对象边界，更新最终提交及完整 Gate 的权威指针；知识库不复制临时 CI 状态。

- 2026-10-14：补充 Nextplay 内部 Agent 执行的 Runtime 边界与既有库复用指针；记录旧配置复制约束，标明方案待决定、未实施。

- 2026-10-14：按用户请求准备整改待定到 main 的 PR #2442，追加最新 main 基线、仅本任务提交及独立 Gate 指针；不把创建 PR 当作验收或上线。

- 2026-10-14：录入 EVOLVE 借鉴 LangSmith 的来源与复核指针，区分已有基础与衔接建议；未修改业务代码或部署。

- 2026-10-14：补充 Nextplay 内部 Agent 与评分服务只读拉取原件的本地实施指针，明确不改 Runtime/复制 Preset、65 条技术验证与真实取分、临时缓存与 Judge 中断恢复边界。

- 2026-10-14：补充 LangSmith 官方 UI 截图来源与 EVOLVE 同题对照、筛选和上下文建议；公开界面研究与实际产品验收分开。
- 2026-10-14：补充 Nextplay 内部执行审查指针；真实业务 Key 权限/Thread 可见性、创建拒绝恢复、原件两段传输与缺件语义须分别复现，测试桩通过不得代表真实出分。

- 2026-10-14：记录 LangSmith 公开 Trace 交互与 EVOLVE 参考方案，区分段落定位、比较参照、重复执行与重试；保持现有视觉风格。

- 2026-10-14：补充 Nextplay 内部执行五项审查修复入口，记录后台凭据与用户身份区别、拒绝/未知受理分流、原件连续下载检查点及缺件证据语义；真实评分与发布仍单独验收。

- 2026-10-14：记录四个评测与调优平台的交互研究入口，区分 Prompt 试验、自动候选搜索和完整 Agent 复测；Opik Trial 映射到 EVOLVE Candidate 与 Run，未执行账号内任务。

- 2026-10-14：补充 Nextplay 内部执行修复后复审入口，记录取消对账不能依赖空 Run 列表、原件过滤需维护检查点和真实用量契约；仅本地复现与审查，未修改或部署业务代码。

- 2026-10-15：补充九月结算明细生成失败的只读取证入口，区分作答统计 SQL 的数据库内存异常、历史质检读取放大和大内存 QueryID 的身份可见性；未修改或部署业务代码。

- 2026-10-15：补充评测平台整体布局研究及四张新截图，明确全局导航、对象标题和任务主体分层；区分最佳方案卡与选中详情，保持 EVOLVE 视觉及核心对象边界。

- 2026-10-15：补充 Nextplay 内部执行三项修复验证入口，记录未决取消的证明边界、先标记后删除、真实用量和完整 Run 列表测试；未修改 Runtime、提交业务代码或部署。

- 2026-10-15：录入 EVOLVE 统一展示规划指针，按对象身份、指标四场景、Benchmark 比较范围及候选/验证/谱系关系组织页面；保留当前风格、全指标与冻结证据边界，未修改业务代码。

- 2026-10-15：记录 EVOLVE 布局图的明确纠正：指标、列表与详情共享整体工作区，使用对齐、选择和必要分隔组织阅读；保留第一版未获认可及修订预览的证据边界。

- 2026-10-15：登记 Maxwell #355 与 Nextplay #21，替换内部 Agent 验证记录临时路径为 GitHub 固定提交指针；两仓库各一个提交，仅发起 PR，未合并或部署。

- 2026-10-15：记录 LangSmith、Opik 核心交互复核入口及 Opik 2.0 导航范围指针；前两版视觉均未获认可，后续先按对象选择与状态变化重新审视，未继续改图或业务代码。

- 2026-10-15 ingest：新增 sandeval-historical-correction-stale-base，记录历史整改转交后的过期回交基线、原始 intent 与原生唯一性校验，现场证据留报告，未执行生产修复。

- 2026-10-15：登记 PR #355 的分层 CI 修复与验证指针：HTTP 层通过应用服务识别缺失错误，保留契约并补齐独立模块全包检查；未修改 Runtime、合并或部署。

- 2026-10-15：新增 EVOLVE 连续工作台交互建议指针，记录研究后的范围、选择、比较、证据与返回路径；标明待讨论及未实施边界。

- 2026-10-15：从当前主线与未合并 PR 核对 Nextplay 评测/调优发起职责，记录 Studio 确认、冻结基线及内部候选应用缺口的源码指针；未触发真实评测或业务写入。

- 2026-10-15 ingest：补充历史整改过期基线的明示授权单案恢复、独立历史与本人待办验收，以及归档前异常后的原操作恢复边界。

- 2026-10-15：记录 EVOLVE 上下同页的明确用户反馈，补充 Benchmark 综合趋势、图表记录详情联动与新预览证据指针；示例交互未作真实评测验收。

- 2026-10-15 ingest：记录 EVOLVE 再次视觉否定与商业工具界面修订指针，区分已认可结构、新视觉提案、局部交互检查和业务上线验收。

- 2026-10-15：记录 EVOLVE 内部执行分流与既有 Nextplay A2A Candidate Runner 的能力边界，保留历史替换验证入口，避免把新路径缺口误报为全平台缺失。

- 2026-10-15 ingest：补充 EVOLVE 底色与被接入对象的明确否定反馈，保存 Opik 当前项目和 Agent Playground、LangSmith 目标函数与实验配置的研究指针；区分被测对象、连接和版本，未改原型。

- 2026-10-15 ingest：补充竞品与 EVOLVE 的用例、指标身份、批量评测、调优和整体 Agent 质量映射；记录 Agent Beta 新证据及跨 Benchmark 曲线口径复查指针，未实施。

- 2026-10-15 ingest：补充指标管理与页面交互研究指针；明确 LangSmith 独立 Evaluators 管理、Opik 人工定义与自动规则的区别，记录趋势到样本证据的设计建议，未实施。

- 2026-10-15 ingest：补充 EVOLVE 双入口分工与 Adapter 临时资源授权；记录冻结原文校验、配对基线缺口和跨语言本地验收指针，未部署。

- 2026-10-15 ingest：核对 Runtime 架构图七类观测钩子的引入历史，保存平台监控、上下文治理、LangSmith 与模型恢复提交指针，区分 EVOLVE 记账与 Runtime 扩展。

- 2026-10-15 ingest：补充 ARC Services 与独立后端服务的统计边界，保存 EVOLVE 引入前后字段集合核对及独立 evolve-server 的源码指针。

- 2026-10-15 ingest：记录 EVOLVE 连续证据工作区原型、浏览器验证指针及用户最新边界：保留 Maxwell 色彩 token，布局与交互按自身概念组织；原型未获视觉认可，未修改业务代码。

- 2026-10-15 ingest：补充 EVOLVE Runner 自动准备与配对基线的本地实现指针，记录精确来源 CaseSet 授权、已知编号断线保存、未知接收不重发及隔离 PostgreSQL 验证；未部署、未新增真实评分。

- 2026-10-15 ingest：记录 EVOLVE 布局改善、底色与文字仍被否定的反馈；追加中性表面、文字层级及浏览器截图指针，新视觉待评价。

- 2026-10-15 ingest：记录用户对纯白 EVOLVE 与 Maxwell 不协调的纠正；回归现有暖色语义层级，保留阅读层级与布局，未修改全局 tokens。

- 2026-10-15 ingest：记录 J王珍/J刘子嘉批次退回标注员部分落库的只读取证入口，区分普通负责人路线、停止成功与进度条件更新失败，以及未修复生产的边界。

- 2026-10-15 ingest：记录石羽宁“待定题仍进入质检”反馈的工作项身份核验方法和只读证据指针；原待定卡与实际送审卡分离，历史题号与当前原题号投影分别核实。

- 2026-10-15 ingest：记录 EVOLVE 一致性需包含暖底、强边框、硬投影与控件分量；保存源码及新原型截图指针，不改变连续布局，未改业务代码。

- 2026-10-15：ingest EVOLVE 复审方法：基线失败恢复、准备终态和项目根目录证据一致性；具体缺陷与测试存为审查记录指针。

- 2026-10-15 ingest：补充待定反馈的历史题号重编取证、不同底层视频和首帧核对、待定只读标题误导；保留当事人认知原因尚未知的边界，未修改生产或业务代码。

- 2026-10-15 ingest：补充 EVOLVE 评分健康重检与原请求恢复、明确失败与接收未知的重试区别，以及先核验实际回收策略再判断引用遗漏风险；修复状态保留为验证记录指针。

- 2026-10-15 ingest：补充 J王珍/J刘子嘉单案恢复的计划、原生写入与本人整改入口独立验收指针；记录持久化退回意图、autocommit 中断回归、临时 Pod 审计持久化及解析预算核验边界，代码修复见测试 PR #2468。

- 2026-10-15 ingest：记录 Sand 可抽供应商未检题的规则核对、独立抽样与题序分离、整批复验链接锚点误判；岳黎明批次的数量、运行版本及持久化证据仅存核验报告指针。

- 2026-10-15：补充整批退回中断恢复的干净 main PR #2470 指针；保留测试 PR 入口，Gate、验收和部署状态以实时证据为准。

- 2026-10-15 ingest：补充 PR 事件基线与 checkout 合并引用漂移导致浅克隆缺失比较对象的定位方法；修复与本地复现留作 Maxwell #355 验证记录指针。

- 2026-10-15 ingest：记录 EVOLVE 连续工作区实装授权、Maxwell 视觉骨架、冻结 Benchmark 用例不依赖任务草稿清单、原生评分空 rubric 与汇总缺失状态展示边界；代码及验收存指针。

- 2026-10-15 ingest: 新增已跳过答案恢复修订的同步保护误判，记录同版本语义对照、本人授权只读和新旧部署复核入口；未修改业务代码或生产数据。

- 2026-10-15 ingest: 补充跳过答案单案恢复的权限/工作流只读预检、整批重做影响范围和追加普通版本的内容确认边界；处理方案尚未实施。

- 2026-10-15：更新 EVOLVE 实装指针，记录首版被用户否定、五个左侧入口的明确分布与对象上下文原则；补充本次纠正验证入口。

- 2026-10-15 ingest: 记录整批退回与部分转派的责任范围冲突、孤立持卡的普通恢复准入阻断、现有交接适用边界及防复发建议；未转派、未退回、未实施建议。

- 2026-10-15 ingest: 补充用户确认的整批选接手人裁决、两张孤立卡受控恢复及独立读回、同连接原子退回与共同保存锁的实现边界和测试 PR 指针；未代点质检退回，未合并或部署长期修复。

- 2026-10-15 ingest: 汇总空间 / Sand 质检抽样与打回复验的源码核验入口，区分历史设计、配置阈值、同线必入样和实际豁免，保存五张流程图及固定源码报告指针；未改业务代码或生产。

- 2026-10-15 ingest: 补充 EVOLVE 用户要求重新考虑导航与融合成熟产品布局、连续工作台原型及资产修订和证据到调优的浏览器验收指针；不代表业务实装或真实评测。

- 2026-10-15：补充 EVOLVE 原型图表 SVG 非等比拉伸的原因、像素坐标修复方法及宽窄屏验证指针；仅涉及原型。

- 2026-10-15 ingest: 记录伍字节包部分转派后原批范围缩小、展示与拼包选择不同造成单条遗漏；保留子集与整批加回的只读对比、正式修订证明及生产未写入边界。

- 2026-10-15：补充 EVOLVE 用例集从弹窗转为完整管理页、行勾选与成员身份分离、显式修订更新和 300 条模拟数据验证指针；正式服务端能力未实施。

- 2026-10-15 ingest: 补充部分转派整包修复 PR 2488 指针、冻结成员子集与 Sand 分配入口接续、整改链及旧 Sand 报告复用的校验边界；生产仍限只读。

- 2026-10-15 ingest: 补充 PR 2488 两项 review 修复的复验指针，明确单批回交传递冻结子集、核对原退回范围，以及必检预览对照真实抽样的验证方法。

- 2026-10-15 ingest: 记录 EVOLVE 现有导航及分类保持不变的最新约束，补充调优 Agent 会话 / 被测对象接入区分、草稿入库与冻结引用、全域规模管理和右侧详情抽屉原型验证指针；未执行真实 Agent 或评测。

- 2026-10-15 ingest: 记录跳过答案整改保存被同步比较误拦的根因、不可变 response 身份保护、PR 2491 与只读及本地浏览器验收指针。

- 2026-10-15 ingest: 补充 PR 2491 自动发布后的只读核验指针与并行转派辨别方法，旧接收人 403 不等同于同步修复回归，不自动改回业务归属。

- 2026-10-15 ingest: 记录 Sand 未质检状态筛选空列表的生产只读诊断，核对摘要生产版本、候选 SQL 准入和旧版测试夹具；保存固定证据报告，未修复或写生产。

- 2026-10-15 ingest: 补充质检状态筛选回归的 PR 元数据与 Git 因果核验指针，区分引入提交和后续部署，并记录版本共用及当前版仓储回归方案；未改业务代码。

- 2026-10-15 ingest: 记录 Caption Refine 尾帧起点、镜头结束边界与时长的口径差异及复核入口；未改业务代码或生产数据。

- 2026-10-15 ingest：EVOLVE 与 Nextplay dev 发布核验指针，记录原件拉取配置加载、OSS 版本核对及发布和真实评分的证据边界。

- 2026-10-15 ingest: 补充质检数据包筛选修复 PR 与发布验收指针；记录共用 schema、保留世代守卫、干净候选测试和运行态/用户场景联合核验。

- 2026-10-15 ingest: Nextplay 原题十题抽样验收指针；保留执行异常原始记录、前端刷新证据及只读诊断边界。

- 2026-10-15：更新 EVOLVE 正式前端与接口增量指针：规模目录、精确修订、趋势/候选联动、Agent 草稿保存边界，以及旧后端代理与未执行数据库迁移的验收限制。

- 2026-10-15：补充 EVOLVE 组合编辑状态和规模交互指针：取消/模式切换保留、搜索 Enter 防误提交、累计选择上限、指标分页与单项配置，并明确未保存样例和真实闭环验收边界。

- 2026-10-15 ingest：补充 EVOLVE 对象实际路由、配置抽屉、目录上下文返回、真实资产向导与 embedded 表格验证指针；保留只读浏览及真实执行未验收边界。

- 2026-10-15 ingest：补充 EVOLVE 分类型接入草稿、登记回执与检查隔离、方法精确版本/评分能力/服务协议关联、跨服务读取竞态及真实验收边界指针。

- 2026-10-16：更新 EVOLVE 正式前端指针，记录校准报告/人工反馈的冻结身份、证据返回路径和评分维度规模编辑方法；验收与未部署边界指向本地交互审计。

- 2026-10-16｜ingest｜EVOLVE 目录筛选、个人视图与任务返回证据；记录受控弹层输入焦点、已有契约复用与 Benchmark 新契约待确认边界。

- 2026-10-16：补充 EVOLVE 用例/共享标准/Benchmark 草稿恢复、原修订与请求身份保留、存储失败/账号清理及真实页面验证指针；未保存线上资产、迁移或部署。

- 2026-10-16 | ingest | EVOLVE 接入登记草稿与回执恢复：账号/入口隔离、Token 不落盘、未知请求核对和 GET 状态恢复；添加正式实现与只读/未提交验收指针。

- 2026-10-16：补充 EVOLVE 直接评测版本核对、能力显式选择、请求持久恢复和连续表单布局的 Why/How 与代码/验收指针；未真实运行评测、迁移或部署。

- 2026-10-16 ingest: 补充 EVOLVE 任务版本运行的选择、请求身份与独立基线验证分流；实现和验收结果仅保留指针，未运行真实评测或执行迁移。

- 2026-10-16 ingest：EVOLVE 独立候选验证的基线列表、冻结回执与未知请求恢复；追加代码/测试/浏览器证据指针，未执行真实验证或部署。

- 2026-10-16：补充 EVOLVE 任务工作区长标题、剩余高度、候选阅读与响应式协作的 Why/How 和验收指针；未执行服务写入、迁移或部署。

- 2026-10-16 ingest：补充 EVOLVE 调优创建、重评与资产编辑的请求恢复 Why/How、聚焦测试和浏览器验收指针；未执行真实运行、迁移或部署。

2026-10-16 | ingest | EVOLVE 汇总缺失/读取失败、完整口径比较与局部证据重试的 Why/How 和验收指针；未执行真实写入、迁移或部署。

- 2026-10-16 ingest：EVOLVE 全目录比较、冻结配置阅读、多指标历史与固定像素图表的 Why/How、源码和验证指针；仅既有记录只读验收，不代表新运行或部署。

- 2026-10-16 补充：EVOLVE 图表尺寸观察须绑定实际容器并验证窄屏到桌面的往返，旧坐标与新外框宽度不同不能只靠静态截图发现。

- 2026-10-16 ingest: 单题整改核查，区分视频镜头与题目、浏览器草稿与正式回执、回交成功与复验派回；记录队列前置和独立回读入口，仅只读。

- 2026-10-16 ingest：Nextplay 十题 HTTP 403 只读诊断入口；按调用身份、时间窗及部署源码区分 Preset 读取授权与后续 Thread/评分阶段，未修改权限或部署。

- 2026-10-16 ingest：质检转交成功回执锁超时后遗留任务级待核对占用；补充请求/事务/占用分层取证及原事务结案边界，详见 sandeval-work-handoff-unsettled-occupancy。

- 2026-10-16 ingest: 更正将 awaiting_assignment 原始执行数当真实未派单数的口径；记录稳定后继分组、已派出待人工与真实待派回的独立核验，以及恢复时间/尝试数的边界。

- 2026-10-16 ingest：Nextplay 执行 Key 最小权限管理员操作单与 EVOLVE 只读预检修复；记录业务编辑账号不能管理 Key、本地回归与真实出分分开验收的边界，未部署或改动线上权限。

- 2026-10-16 ingest：EVOLVE 按原型重组正式布局；记录阅读与运行操作分离、真实谱系和未知汇总紧凑展示，更新实现/验收指针并注明旧布局描述被替代。

- 2026-10-16 ingest：质检转交遗留占用经明确授权，以原生恢复 CLI 按已回滚事务结案；归档冻结计划、执行回执与第二 Pod 独立核验指针，未重放转交。

- 2026-10-16 ingest：徐咏晴质检题的早期 Sand 正式代改未进入后续空间复验基线；记录真实继承链、当前已提交状态、选项变化和独立只读验证，未修改生产。

- 2026-10-16 ingest：EVOLVE 先停实现研究 LangSmith/Opik；记录对象范围、状态分流与连续调查的设计依据指针，区分竞品证据、原型缺口和当前实装，保留五分类与 Maxwell tokens。

- 2026-10-16 ingest：补充连续 Sand 退回缺少中间空间复验的受校验继承修复 PR #2503、后续 Sand 读取与资格的只读候选证明；原数据完整时不伪造当前轮代改，保留已验收记录，发布与候选验证分开取证。

- 2026-10-16 ingest：按用户明确要求，从原干净任务分支直接发起继承修复 main PR #2504；记录 main/test PR 与生产生效证据的独立边界，未合并或部署。

- 2026-10-16：新增 [复验历史优先级与重试冻结](domains/sandai-data-smith/pitfalls/sandeval-reinspection-history-priority-retry.md)，记录同一次复验重试应复用冻结计划，以及必入样和实际检查义务分别核验的方法与只读证据指针。

- 2026-10-16 ingest：补充两级抽检范围中的单题抽样/原题号区分、默认与实际比例差异及王文轩检查记录的只读核查指针；生产无写入。

- 2026-10-16：更正 [复验历史优先级与重试冻结](domains/sandai-data-smith/pitfalls/sandeval-reinspection-history-priority-retry.md) 的入口边界：公开退回和后台恢复已就绪组会跳过，另补安排复验实际服务入口的延迟重试复现；不把内部方法异常直接归于普通页面操作。

- 2026-10-16 ingest：补充 Nextplay 权限配置后单题复验、模式参数与 Preset 能力兼容、未评分计数及取消回执边界的证据指针；本地回归与真实出分、发布分开记录。

- 2026-10-16 ingest：补充 Nextplay #357 限定发布后单题真实执行、长子任务、取消类别遮蔽停止触发原因的核验指针；强调实际登记时限、原评分及页面持久化独立验证。

- 2026-10-16 ingest：补充 EVOLVE 工作区/评测资产分组、评分方法与标准版本关系、规则/Prompt 表单及真实定义检查证据指针；区分定义检查、试评、实际运行和部署，并保留引用接口不可用边界。

- 2026-10-16：补充 Maxwell EVOLVE 单题实际执行预算、取消接纳与终态回执区分、预算编辑和冻结请求恢复的修复指针；代码与线上出分仍分别验收。

- 2026-10-16 ingest：补充 EVOLVE 新版布局优先、候选历史结果与冻结证据阅读的验收指针；明确旧评分分母、截断预览、返回上下文和全站未完成边界。

- 2026-10-16：补充 EVOLVE 评测记录的业务身份原则与验收指针；执行方式不能替代真实 Benchmark / 对象名称。

- 2026-10-16：补充 Nextplay 三条执行连接、声明级别与真实运行证据的区别及只读诊断指针；业务 PR 保留，不部署。

- 2026-10-16 ingest：新增整改冻结分区与当前作者批次重叠的诊断方法；范围版本相等不证明成员相同，完整性拒绝须区分重复与缺项，单案仅只读核验。

- 2026-10-16 ingest：新增柯衔整改转交后 legacy 普通提交误报的证据入口，补充石东亮独立任务的未结案占用核查；两案均只读，未执行恢复或提交。
- 2026-10-16：补充 EVOLVE 比较身份与搜索范围原则及验收指针；冻结修订独立于显示名，未知结果不作零，保留基线与证据阅读上下文。

- 2026-10-16 ingest：补充整改冻结范围重叠的 main PR #2510、完全重复批次的排除条件及未结退回/召回保护，保留代码与生产交接分开验收的边界。

- 2026-10-16 ingest：补充石东亮整改转交的独立授权、冻结计划、原生 rolled_back 结案及跨 Pod 读回；转交与个人批次长期修复按用户指示统一至 PR #2510，发布状态另行核验。

- 2026-10-16 ingest：补充PR2510合并发布后整包可提交的双Pod只读核验入口；区分当前范围完整、正式整包生成、负责人可执行动作和真实Sand交接。

- 2026-10-16：补充 EVOLVE Benchmark 内记录身份与对象筛选的 Why/How；证据留在本地验收记录，未扩展为全站或调优执行通过。

- 2026-10-16 ingest：补充 PR #2510 生产发布后的原单只读验收指针，分层核对原操作结案、个人批次待复验、真实整包与正式交接，保留初次旧阻断和后续恢复的时间证据。

- 2026-10-16 ingest：补充 EVOLVE 单一执行器的显式归属、冻结选路、旧候选保留及配置按值比较检查；实现与验收均指向本地记录，不代表已部署或真实取分。

- 2026-10-16 ingest：补充统一执行器主体角色保护、内存与 PostgreSQL 关系校验一致性、UTF-8 隔离测试环境及 Maxwell PR #358 指针；不代表合并、部署或真实评分完成。

- 2026-10-16｜补充 EVOLVE 用例表单的未完成输入恢复、校验输入只读边界及浏览器验收指针；全站与真实调优闭环仍须分别验收。

- 2026-10-16｜记录 EVOLVE 对象／方法／连接前端分工提案与 PR #358 核对指针；保留五类导航，未改代码或连接关系。

- 2026-10-16：EVOLVE 用户复核连接唯一归属，明确业务指标内配置 Prompt/模型的目标；更新研究与局部实施证据指针，区分未实施的指标配置/试评契约。

2026-10-16 ingest maxwell: 记录用户最新的计算方法/评估器实例/指标/指标集关系及证据范围，标记旧 calculation 方案已取代，保留研究与实现差距指针。

2026-10-16 ingest maxwell: 记录由 Case 指标关联推导 Benchmark 指标的最新方向，指标集降为可选复用工具；链接批准记录与契约细化边界。

2026-10-16 ingest sand-eval: 记录人工退回后通过状态、重检摘要与转交入口断开的原单证据和诊断边界；未修生产，未认定未就绪的深层原因。

- 2026-10-16：补充 PR #358 限定发布、原题执行/Provider 原评分/前端持久化的独立证据入口，以及 Chromium 原件保存对话框与传统 download 事件区别；原十题状态回到复验记录核对。

- 2026-10-16 ingest maxwell: 记录 Case–指标独立双向关联、三类资产独立版本及 Benchmark 采用更新的澄清；附被取代的 Case 内嵌方案与当前实现证据指针。

2026-10-16 ingest sand-eval: 补齐原质检员资格预检证据与待重检责任转交的连续身份、冻结计划及同请求恢复原则；发布与原单操作状态从 PR #2522 和独立验收读取。

- 2026-10-16 ingest sand-eval: 记录重抽漏掉唯一原 Sand 不合格题时的意见展示边界、跨关卡必抽及历史计划独立核验；附原单只读证据指针，未修改生产。

- 2026-10-16 ingest maxwell: 补充评估器与指标原子发布、恢复版本和 OpenAPI 实际生成的核验指针；完整界面、真实试评与 PostgreSQL 执行状态仍沿验收记录核对。

- 2026-10-16 ingest sand-eval: 补充上游 Sand 质检员打开供应商复验链接的真实权限拒绝及 root 自动切换执行人的证据边界；区分历史意见与今天操作。

- 2026-10-16：补充 Sand Eval 刘钬整改提交的历史祖先授权失配核验方法与现场证据指针；本人答案更新正常、联合历史子单阻断，仅只读诊断。

- 2026-10-16 ingest：EVOLVE Benchmark 历史编辑内容与保存基准分离、跨版本阅读与局部验收指针；记录未完成的历史目录解析和新版关联边界。

- 2026-10-16 ingest sand-eval: 记录刘钬本批经明确批准的三条版本栅栏例外、冻结计划/正文备份与跨副本独立验收；保留现接收人、转交历史及原许可/执行，不代替本人提交复验。

- 2026-10-16：补充 EVOLVE 独立版本的未知保存结果边界、首次拒绝与后续拒绝区别，以及聚焦/完整检查指针；未执行真实资产发布。

- 2026-10-16 ingest sand-eval：记录概览未提交与 Sand 可分配的范围差异；保留正式交接、当前整包成员、重复覆盖历史批次和源码复现证据，区分诊断与上线。

- 2026-10-16 ingest sand-eval：补充概览有效批次修复测试 PR #2559、精确整改重复批次回归与独立分支 Gate 的验证边界。

- 2026-10-16 ingest sand-eval：补充用户要求的 main PR #2560，与原测试 PR、独立完整矩阵和测试站验收分别核对。

- 2026-10-16 ingest sand-eval：补充临科智华整包提交身份和旧提示的只读判读；区分已交接、真实 Sand 退回与指定账号可提交，保留报告及测试 PR #2561 指针。

- 2026-10-16 ingest sand-eval：按用户要求将整包提交提示与状态刷新修复指针集中到 main PR #2560，保留原概览修复，关闭重复测试 PR #2561；不将分支 Gate 等同部署。

- 2026-10-16 ingest sand-eval：记录 Sand 零分配整包自查退回的源码核查入口、现有质检/整改转交限制及离职交接风险；建议流程未实施且未核对生产部署。

- 2026-10-17 ingest sand-eval：记录用户授权的整包自查实现 PR #2564，范围扩展到部分 Sand 已分配/质检；补充历史保留、旧执行停止、全部批次重交后重新分配及测试集成证据边界。

- 2026-10-17 ingest sand-eval：补充 PR #2564 的旧整改并存、原保存续做、多仲裁停止和准备自查前重启恢复的代码与用例核查指针。

- 2026-10-17 ingest sand-eval：补充 PR #2564 固定 head 5c4c7fc35 的隔离 review 复现入口，以及并发原子准入、明确拒绝与未知结果分流、实际详情逐批读取的核查方法；未修复业务代码或核验生产。

- 2026-10-17 ingest sand-eval：记录 PR #2564 固定 head 9b18b3c5c 的修复复审入口，补充迟到自动复核/仲裁 INSERT、明确未开始的错误契约与批量改派资格核查；保留模拟接口、锁模型、分支 Gate、测试集成和生产状态的证据边界。

- 2026-10-16：补充 EVOLVE 单一 LLM Rubric、自定义 Prompt 与独立输出指标的设计指针；记录真实组件和技术验证边界，未执行迁移、部署或模型调用。

- 2026-10-17 ingest maxwell：记录直接写入正式评估器前端的创建动线与 LangSmith 官方核查入口；正式页面证据不替代模型试评和资产发布。

- 2026-10-17 ingest maxwell：补充评估器配置编译、精确指标读取与正式页面分类编辑的验收指针；区分前端代理环境、受控计算测试和真实试评。

- 2026-10-17 ingest sand-eval：按用户明确 main 合并授权补充 main PR #2566 与最新 main 干净挑入 9 个开发提交的证据入口，保留原测试 PR #2564，不把测试历史带入发布；合并、Gate、自动发布及运行态分别核验。

- 2026-10-17 ingest maxwell：补充持久试评的操作身份、冻结配置、未知执行和取消边界；保存源码、正式页面及受控测试指针，未执行数据库迁移或部署。

- 2026-10-17：补充 EVOLVE 评分材料选择与实际试评范围指针：显式选择不扩为全部材料、历史映射保留、未知请求冻结恢复；正式页面与真实服务验收分开。

- 2026-10-17 ingest：EVOLVE 指标集正式管理与精确版本采用、目录往返草稿、账号恢复提示及独立关联待确认边界，记录实施证据指针。

- 2026-10-17 ingest：EVOLVE 评估器数值/分类原始输入恢复、可见值与提交值核对及固定操作栏反馈，追加正式页面和受控测试指针。

- 2026-10-17 ingest：EVOLVE 资产长编辑统一抽屉、关闭保留与明确放弃，记录历史草稿、桌面及窄屏证据指针。

- 2026-10-17 ingest：EVOLVE 独立指标编辑与评估器采用，记录精确引用、兼容汇总、批量原子上限及正式页面与真实发布的验证边界。

- 2026-10-17 ingest：EVOLVE 评分资产导航与方法用途，记录精确方法和服务版本、草稿恢复、校准返回及正式页面验证指针。

- 2026-10-17 ingest：EVOLVE Benchmark 编辑抽屉，记录原始数值恢复、资产管理往返、窄屏证据和新旧关联模型的验收边界。

- 2026-10-17 ingest：EVOLVE Benchmark 目录与冻结入口，记录真实目标筛选、来源名称、版本跳转、返回上下文和未读通历史内容的验收边界。

- 2026-10-17 ingest：EVOLVE 冻结内容读取与分页返回，记录局部解析未命中、精确缓存身份、安全错误展示与真实业务未读通的验收边界。

- 2026-10-17 ingest：候选验证抽屉与证据往返；补充来源筛选、默认布局返回、公共浮层及窄屏验收指针，保留未真实执行与读取不稳定边界。

- 2026-10-17 ingest：重新评分连续工作面；记录固定底栏、同一草稿、分页身份、来源返回及模型参数保留，链接真实读取与受控提交验证边界。

- 2026-10-17：补充 Maxwell EVOLVE 独立关系授权、主线交付与性能验收指针，以及调优入口连续操作/统一记录路由的验证边界；更新 index。

- 2026-10-17 ingest：EVOLVE 首屏依赖与按需读取；补充辅助请求仍会阻塞 Promise.all、取消状态缓存边界、分页终止及真实性能证据指针。

- 2026-10-17 ingest：EVOLVE Case—指标独立关系服务端实现指针；补充多输出来源须校验精确内容、批量去重与数据库性能证据边界，更新 index。

- 2026-10-17：录入整改封存缺凭证与待定后批次接续两类阻断的证据边界、恢复保护和修复指针。

- 2026-10-17 ingest：Nextplay 资产题阶段限制与续答诊断；区分历史恢复、Ask User 动态回答、固定多轮和异步工具等待，记录实际系统指令证据与未验证边界。

- 2026-10-17 ingest：补充十题流程完成度核验指针；按原任务与正式产物查提前结束，不限于提问漏答，分清媒体制作、项目保存及跨对象确认缺口。

- 2026-10-17：补充两案授权恢复的原意图保护、有效报告续跑、部分写入回读和主线发布证据指针。

- 2026-10-17 ingest：Sand 当前不合格但验收通过的只读审计；按用户澄清排除历史整改，核验当前送审/复验与完整退回链，交付批次及题目明细。

- 2026-10-17 ingest：核验原 Nextplay Candidate Runner 与 MaxwellExecutor 的共享执行逻辑；记录 A2A 不保证业务阶段完成、模拟用户可见上下文及 Case 终态后清理的设计边界。

- 2026-10-17｜Ingest｜记录退回质检版本占用、原请求回执与后继重检分层；保留原单只读取证和未执行恢复提案指针，不把转交超时归为截图幂等冲突。

- 2026-10-17 ingest：记录 Case 有限目标续行的本地实施指针、公开策略与原 Judge 隔离、澄清/跟进独立预算，以及 not_sent/unknown/accepted 回执和未知派发保留资源的边界；未发布或重跑真实媒体题。

- 2026-10-17 ingest：补充原退回单授权续办、原生预检及跨副本入口/样本回读指针；记录 PR #2575 与 Quality 预检/CLI 审计的 owner 边界。

- 2026-10-17 ingest：记录标注员历史空间整改通过与当前 Sand 退回的责任链区别、本人原生查询和负责人完整流水交叉核验，以及逐题备注与整批原因的保存边界。

- 2026-10-17：录入 Sand Eval 整包退回事务与提交锁等待取证入口；保留生产时间线、PR #2566 / b4177be35、共享表锁与普通读取延迟分层、未执行生产变更的边界。

- 2026-10-17：补充 Sand Eval 锁争用修复建议与实验事务官方依据；记录包级持久准入、原单恢复和真实 Hologres 并发验证边界，方案尚未实现。

- 2026-10-17：补充整包自查 #2566 回退 PR #2577 及生产操作核验入口；交叉链接旧单批退回事务和普通 CAS 锁回归，区分无人操作、常驻扫描、锁等待与全部页面延迟。

- 2026-10-17：补充 Maxwell/Nextplay 目标续行本地审查指针；记录跨入口派发/清理故障窗口、取消留证、保存与执行联合约束及原件观测边界，未修改业务代码或发布。

- 2026-10-17：录入李阳质检页旧版反馈的取证指针；区分服务器最新已保存答案和本人浏览器显示，记录原生双接口一致性及正常登录前的验收边界，未写生产业务数据。
- 2026-10-17：补充 EVOLVE 目标续行审查修复指针，记录真实 Provider 目录往返、JSON 缓冲区隔离、接收后清理、取消留证及有界交付观察的检查方法；仅本地业务修复，未部署或重跑真实评测。

- 2026-10-17：录入复验退回与提交整体审查指针；记录接收/发布/关闭三个恢复屏障的逐语句故障注入、历史卡单只读取证、冻结抽样重试与最新 main 修复补审边界，未修改业务代码或写生产。
- 2026-10-17：补充目标续行配套交付入口 Maxwell #361 / Nextplay Eval #22；各仓库单提交、PR 描述一句话，区分创建 PR 与合并、部署及真实评测授权。
- 2026-10-17：核对 Nextplay Eval 独立调用兼容边界并补充测试指针；旧 Case 默认不启用目标跟进，无 EVOLVE 服务前置依赖，异常回执未确认时保留资源；未部署或发起真实评测。
- 2026-10-17：补充 Sand Eval PR #2590 修复复审及重检准备中现场诊断指针；记录仲裁结果发布隔离、DRAFT 补建入口、换请求号接续、单条异常隔离和全历史恢复扫描延迟；线上恢复须独立验收。

- 2026-10-17：录入 Sand Eval 跨请求同范围首送分叉的只读取证方法、真实 SQL 发布窗口、质检员身份核验及测试全局锁盲区，见 `sandeval-cross-request-first-submission-race`。

- 2026-10-17：补充同范围首送分叉的单案授权恢复与独立验收入口；原判断和备注逐字段保留，原生负责人批次查询恢复，代码修复单独走 PR #2594。

- 2026-10-17：补充 EVOLVE PR #361 整合指针，记录新增评分资产迁移保留既有资源类型、用新版页面承接续行能力及未知写入/原件下载回归边界。
2026-10-17 | ingest | maxwell | 新工作台十题双轮验收指针：迁移授权、旧题缺省续行与两轮冻结口径；结果以实际验收记录为准。

- 2026-10-17：补充 EVOLVE PR #362 的未完成次数草稿、范围门控和跨分区首个无效字段定位经验，保留模拟事件与真实浏览器验收边界。

2026-10-17 | ingest | maxwell | 补充新工作台旧 Provider 绑定升级、同源修订和双轮冻结指针；归档按用户最新指令暂缓，结果沿回执刷新。

2026-10-17 | ingest | sandai-data-smith | 记录 PR #2594 复查发现：预发布占用与最新整改恢复不兼容、归档重试遗漏新接受命令、同原单正常进度被误报冲突；附实际方法 SQLite 故障复现指针。

- 2026-10-17：补充 EVOLVE PR #362 的刷新阅读连续性、冻结 Case 同步门控、请求取消及 Run/Trial 导航隔离经验，区分组件技术回归与真实浏览器验收。

- 2026-10-18 ingest：EVOLVE Benchmark 内嵌评分与独立资产目录的可见性诊断及只读证据入口。

- 2026-10-18：补充 EVOLVE 试评替换前的检查点、旧结果保留及保存回调上下文指针；见 evolve-drawer-overflow，技术回归不代替浏览器或真实模型验收。

2026-10-18 | ingest | sandai-data-smith | 记录复查三处问题的恢复协议：冻结 ledger 前像并原子接续、停写后校验归档依赖和删除前缀、保留同原单前进进度；链接修复与 CI 证据。

2026-10-18 | ingest | maxwell | 补充原件 Range 等价核验、弱 ETag 误判更正及恢复后状态差异基线；仅存方法与证据指针。

2026-10-18 | ingest | sandai-data-smith | 补充 PR #2594 持久占用的性能审查方法与证据指针，区分额外往返、同任务 CAS 热点、JSON 增长和低频管理员表锁，尚无延迟前后实测。

- 2026-10-18：补充 Benchmark 组成读取意图、草稿恢复、历史来源与乐观保存版本分离及有限请求的正式实现指针。

- 2026-10-18 ingest：记录 EVOLVE 外部评分只读展示、冻结规则逐题保留、旧对象入口迁移及首屏三方向待选择的实施指针。

2026-10-18 | ingest | sandai-data-smith | 补充按业务键原子占用、发布语句归属守卫与封存只读确认；区分重复分支自动提交维护和强制整改接续的显式表锁维护模式，CI 状态沿 PR 刷新。

- 2026-10-18 ingest：补充 EVOLVE B 方向首屏实施与用户的运行数量澄清；记录慢读取不被轮询饿死、备注身份及 502 恢复验收边界。
- 2026-10-18：记录 EVOLVE 新布局密度与一致性收敛：保留五类导航，按需规则、选择后操作、单页分页与窄屏阅读；实际证据与后端读取边界沿正式验收记录核对。

- 2026-10-18：补充 EVOLVE 原评分内嵌 Assessment、执行与评分模型区分、汇总独立对齐及 JSONB 资产身份核验方法；动态双轮结果保留报告指针。

- 2026-10-18：补充 EVOLVE 运行中比较缓存验收：对照停留页面、后台原分与重新进入后的逐格结果，区分持久化可读和实时更新可用；证据保留报告指针。
- 2026-10-18：补充双轮零分的只读交互诊断指针；核对普通消息确认、AskUser回答、goal策略及实际SYSTEM阶段边界，区分执行完成、业务未完成与原评分。

- 2026-10-18：录入 EVOLVE native 与 Nextplay 原 Judge 归档导航差异、模拟用户一致性修复及验收指针；measured 不等于取证完整，未据本地测试宣称已发布或取得新评分。

- 2026-10-18：补充两仓库修复发布与原十题单轮复验入口；仅更新冻结 Provider 绑定，保留输入、原规则和媒体 SP，通过原件重建与线上 bundleHash 核对实际 Judge 输入，动态结论查验收报告。

- 2026-10-18：补充原 Judge 输入与策略哈希一致、原判对实际 SP 阶段适用性、媒体实际交付三者的边界；保留原分，用当次配置与原件复核限制归因。

- 2026-10-18：补充 maxReplies/goal 与普通消息停止的区别、真实用户阶段授权边界，以及 Trial 精简引用误报输入为空的原因、身份校验和 #364 修复指针。

- 2026-10-18：补充 EVOLVE/Nextplay 比较时区分 Agent、模拟用户和 Judge 模型与采样，以及单侧证据、Snapshot 和执行隔离的边界，附只读差距分析入口。

- 2026-10-18：记录 EVOLVE 结果优先、原始判定与采用指标分离、指标自然排序、空独立目录按需管理与轻量筛选变体的实施指针；真实回读和发布状态以本轮报告为准。

- 2026-10-18：录入 EVOLVE 查询分层性能取证与隐藏基线调优授权边界，补充 PR #365、真实运行及发布报告指针。

- 2026-10-18 ingest：补充精确整改链接的只读复核、同原命令多责任占用及历史卡单未恢复边界；证据见 sandeval-reinspection-command-recovery-barriers。

- 2026-10-18 ingest：补充临科智华 20261010_03 分配只读复核；区分整改冻结两题与新作者冗余普通批次、当前原生前置通过和实际下发未验证，附证据报告指针。

- 2026-10-18 ingest：记录精确整改原单恢复、独立验收、来源凭证过期续办与当前答案保护；发布和自动派单状态独立核验。

- 2026-10-19：补充 Sand Eval 已消费后继导致旧整改重复版本的诊断与审计恢复边界，记录共享版本依据修复 PR #2601 和两单恢复报告指针。

- 2026-10-19：录入两个“整包交接受阻”的只读核验指针，区分旧冻结范围重复、当前来源份数和完整包指定交接人权限。

## [2026-10-19] ingest | 补充 EVOLVE 目录投影、外部评分显式采用、可恢复目录归档及深层阅读的原因、应用边界和六处修复验收入口。

- 2026-10-19：补充 EVOLVE/Nextplay 原生历史运行逐题取证入口，明确阶段SP、Skills/三个模型、交互分支、初态与评分版本差异，以及运行中/已完成和证据缺口边界。

## [2026-10-19] ingest | 补充 EVOLVE 全差异审查的恢复边界、子连接故障投影、远端清理 context/停止回执及统一 main PR #367 指针。

## [2026-10-19] ingest | 补充整改重叠但正式代改只属于新批成员的证据边界，记录精确子集复用 PR #2488、扩展 PR #2602 及两包手动交接审计回读报告指针。

## [2026-10-19] ingest | 补充 Runtime 历史列表排除未启动已取消任务的契约边界，以及精确终态回执与普通 ACK 的区别，证据沿 PR #367。

- 2026-10-19：录入 Sand Eval 已完成报告后同送审版本追加复验的只读取证入口，区分历史完成、当前零进度与列表摘要待确认；未执行生产恢复。

- 2026-10-19：补充已完成质检后新轮次的原因：上层中断执行未接续下层已通过报告，子整改闭环再次触发安排复验；保留源码及正式回执核验入口。

## [2026-10-19] ingest | 补充本次整改与整包修复统一 main PR #2603 指针及组合后的事务边界、失效范围投影和生成物回归要求。

- 2026-10-19 ingest：EVOLVE 六处修复补充 main 发布回执与浏览器锁屏接续边界；实际归档、十题及报警状态指向独立读回记录。

- 2026-10-19 ingest：EVOLVE 取消 API 分类与正式监控落地的双层边界，补充 PR #369 与 main dev 发布指针，区分代码部署和真实报警解除。

- 2026-10-19：补充 EVOLVE NAS 本地 flock 跨节点取消覆盖、PostgreSQL 互斥与租约退出边界，纠正浏览器锁屏并非 AppleEvent 失败唯一原因；状态沿 PR #370 与验收记录核对。

## [2026-10-19] ingest | 补充 Sand Eval 同版本重复复验的审计恢复边界、单批与批量真实 SQL 一致性回归及部分恢复续做；实现和交付证据仅存指针。

- 2026-10-19 ingest：审查 main 候选生成到采纳的跨层合同，记录三条临时复现与独立验证、Search、原生指标决策衔接边界；未修改业务代码或线上权限。

2026-10-19 — 补充 EVOLVE 运行发现与趋势职责：源码范围、取消/评分投影风险、跨业务权限边界及 LangSmith/Opik 官方指针；设计建议尚未发布。

2026-10-19 — 补充 Sand Eval 整改批次展示根因：相同范围版本下成员数变化未触发投影、冗余来源待分配误标；记录纯抽样与真实逐题下发独立回读入口，仅只读诊断，未改业务代码。

2026-10-19 — 补充 Sand Eval review：最后慢读取后同范围重新取证、预留 Sand 编号与真实责任链区分、有效分区在整包退回及并行代改报告资格中的消费者检查；动态结论指向本机 review 证据。

2026-10-19 — 记录同版本整改分配投影修复及局部选择的完整范围证明，用户指定并入PR #2607；保留本地回归、候选只读验证、远程review服务错误及最终CI证据入口。

- 2026-10-19 ingest：补充后续版本提示的版本来源与本轮归属核验，链接两条复验只读证据，保留原设备状态未验收边界。

2026-10-19 — 补充 Sand Eval 并行代改与整包退回闭环：逐成员自身 ledger 的唯一归属、保留各批次报告资格、未结历史责任阻断与冻结本地版本准入；运行态仍指向 PR 和本机验收报告。

2026-10-19 — 更正两条质检链接第1题正常的外推，补齐截图题号、全任务逐项、跨批次代改和新快照接续路径的只读证据指针。

2026-10-19 — 补充跨人员批次重复质检的复发风险入口及预防建议，保留显式独立多评、原版本判断与历史恢复边界，尚未实施。

2026-10-19 — 补充已完成整改范围迁移被单批回交误拦的根因与窄接续门禁：原 Sand 子批次自身完成链、迁移声明及固定成员逐级核验；附完整复验验收和反例回归指针。

2026-10-19 — 记录整改恢复后的执行快照与真实检查组投影差异，以及已退回包使用公开详情和原请求回执核验的边界，避免重复派单或把旧包冻结失败误判为退回失败。

- 2026-10-19：按用户要求归档 Claude 本机聊天，公开仓库仅发布 AES-256-GCM 加密分卷与恢复说明，密钥外置；清理在远端归档核验成功后执行。

- 2026-10-19：Claude 加密归档三个 Release 附件通过服务端完整文件哈希/大小、下载片段及本地认证解密校验；已清除本机应用数据、专属钥匙串和相关命令历史，并删除临时明文副本，核验/清理回执已归档。

2026-10-19 — 记录正式快照保存与质检派发责任的边界、原生固定回执后读取当前复验申请的要求，以及固定版本续办和未结历史退回保护；实现与部署验收指向 PR #2613。

2026-10-19 — 记录 Ant Design 延迟布局与全局 mock 清理的时序坑，并补充跨人员历史批次已交接 Sand 的换版阻断边界；代码和最终验证均指向 PR #2613。

- 2026-10-19：录入 Sand Eval 状态待确认与详情实时状态的取证边界，保留两条原生复验及长期未发布摘要的只读报告指针。

2026-10-19 — 补充摘要首次发布被旧刷新顺序延后的具体根因、三类调度公平及只读 SQL 与部署恢复的证据边界，沿 PR #2616 核验最终实现与 Gate。

2026-10-19 — Review 补充持续写入对象沿用已完成轮次等待年龄的饥饿风险，记录旧行为复现、剩余变更重新排队及 74 个直接用例的证据指针。

2026-10-19 — 补充摘要性能 review：历史先判可见再读计数、消费批次内整包覆盖局部通知，以及到期周期/容量和小样本延迟的证据边界。

2026-10-19 | ingest | 新增 Sand Eval 数据包终止隔离验收指针：真实 schema、已聚焦富文本、独立会话压测、连接生命周期与原请求对账；发布状态留在 PR 与运行证据。

2026-10-19 | ingest | 补充部分转派冻结子集、详情与摘要投影分歧，以及三个精确包的受控交接恢复核验指针。

- 2026-10-19 | 更新 sandeval-package-termination-validation：补充领域异常与未知结果分类、已终止子包的发布回执恢复、旧冻结交付清单的页面重建审查指针与 Why/How。

2026-10-19 | ingest | 补充复验上线后历史任务不自动接续、供应商真实负责人资格和直接整改只读版本核对入口的验收边界，附 PR #2622 与逐题生产证据。

2026-10-19 | update | Benchmark 自选方案补齐 LangSmith Split 公开协议与常用子集首版生命周期：来源绑定、独立修订、并集去重及历史运行来源；完整接口和数据库清单待确认，未改业务代码或执行 DDL。

2026-10-19 | ingest | 补充数据包终止修复 PR 指针、main 新写口与恢复安装检查、Leader/租约/授权回执合同，以及混合负载和旧新版本容量对照的区别。

2026-10-19 | review | Benchmark 子集方案复审：识别重复范围身份、来源投影及自动兼容修订成本；保留首版子集管理，推荐清单转向独立 review.md，未实施。
2026-10-19 | ingest | 补充 Sand Eval 负责人换版提交误用标注持有人解析器的实证、原生修复与授权维护操作审计指针。
2026-10-19 | ingest | 补充数据包终止后的主任务统计与有效交付范围区分，以及临时会话撤销需绕开自然到期误判的源码核验指针。
2026-10-19 | ingest | 补充终止屏障的空闲退役与人工长间隔作答：热包短测不能替代分散低频提交性能验证。

2026-10-19 | ingest | 补充未完复验换版的旧冻结责任接续、已关闭与祖先责任区分、固定重试身份和实际工作台回读指针。
2026-10-19 | ingest | 补充数据包终止生产迁移的固定候选 CLI 与独立读回，以及发布前既有异常、同期主线变更和持续观测的证据边界。
2026-10-19 | ingest | 补录数据包终止上线观测陷阱：前台零 5xx 不等于后台持久占用健康；逐执行器核验及独立生成 Worker 原生发布，动态结论查验收原件。
2026-10-19 | ingest | 补录终止上线观测的时间窗间隙补查，以及数据库查询内存、Web RSS、池等待与持久占用分层归因边界。

- 2026-10-19：Benchmark 自选题目与常用子集按精简方案完成代码及 Review，补充实际基线、隐藏证据授权、并发重试与验收边界指针；未执行环境迁移或发布。
2026-10-19 | ingest | 补录数据包终止入口配置 PR、生效逐副本回读及 release-only Gate 与应用测试分别报告的证据边界。
2026-10-19 | ingest | 补录终止功能 SQL 文本绑定、Hologres 聚合资源口径与显式平台管理员身份边界，动态名单和性能结论仅保留观测指针。

- 2026-10-19 ingest：Sand 包装送审待定声明遗漏；录入冻结子批次核验、摘要锁定单例恢复和实际派单独立回读指针。

- 2026-10-19 ingest：补充 Sand 待定声明跨层断点、部署原生只读因果复现及 SPACE_QC 回归未覆盖 Sand 包装的证据指针。

- 2026-10-19 ingest：Sand 待定包装修复 PR #2637；补充个人复验历史兼容、普通读取边界、完整 Gate 与测试集成冲突分别核验的 Review 指针。

- 2026-10-19 ingest：补充用户明确要求发起的 Sand 待定包装修复 main PR #2641 指针，保留测试环境未验收及独立核验 Gate/发布状态的边界。

- 2026-10-19 ingest：按明确指令合并 Sand 待定包装修复 #2641，补充 main PR Gate 与自动生产流水线指针，区分合并、发布与业务验收。

- 2026-10-19 ingest：录入 EVOLVE 持续调优全事务期限、原子许可、旧验证家族预算与租约恢复边界；三项整合及真实验收未完成状态沿执行记录核对。
2026-10-19 | ingest | 补录后台推进只读准备与写准入边界、未知异常分类及 control 池/取消日志因果核验指针；不将最小场景验证当生产根因闭环。
2026-10-19 | ingest | 补录明确 SQL 取消后的进度 CAS 有界重试与兄弟包并发、asyncpg 真实错误字段夹具、取消实验与非管理员审计边界；开关操作遵循当前用户授权。
2026-10-19 | ingest | 补录被恢复捕获的嵌套未知写不能按外层成功排空，以及 direct 选择测试 importers 不等于执行新增断言的具名回归口径。

- 2026-10-20：补充数据包终止的 ORCA 取消包装/语句超时预算与 GitHub 完成日志、强制检查状态矛盾的交叉核验方法，新增最终测试 PR 指针；不存动态通过或部署结论。

- 2026-10-20 ingest：补充 EVOLVE JSONB 字节预检、合法单对象封装边界、逐候选持久化与部分生成阻塞、历史验收引用和 SSE 批量进度方法；实际验收与剩余范围只留执行记录指针。

2026-10-20 | ingest | 补录数据包轮询单包/批次失败隔离、大JSON表达式派发上限的原生复现与版本替换边界，以及测试缺失生产模块时的验收限制。

2026-10-20 | ingest | 补录空闲退役回执丢失时旧本地登记不得准入写入，以及GitHub缓存queued与新鲜REST成功结果的核验和修正边界。

2026-10-20 | ingest | 持续调优原件复用回收、决策事务收尾、Run冻结调优目标与StrictMode生命周期验收方法；当前结果仍沿三项整合执行记录。

2026-10-20 | ingest | 补录共享测试分支缺模块时使用拥有者原生精确候选验收、验证实际安装类后恢复共享版本的完整证据边界，并链接main修复PR #2652。

2026-10-20 | ingest | 补充Sand Eval包终止修复发布后的稳态取证入口；记录混合状态/calls分位数、业务422与HTTP健康分离、实际ARMS命中和分段缺口。

- 2026-10-20 ingest：纸面 _11 转派后普通批次与原整改批次重叠；补充正式代改/交接、旧任务仍 active、有效分区排重与历史待办衔接不同步的只读证据及原生换版守卫指针。

- 2026-10-20 ingest：纸面 _11 受授权撤回空重叠旧检查，补充摘要锁定operator、正式审计回执、第二Pod及真实待办9/9的验收指针；保留原通过报告和Sand交接。

- 2026-10-20 ingest：补充终止状态轮询的范围展开、实时元数据授权与取消连接关联的修复/验收指针，保留生产归因未闭环边界。

- 2026-10-20 ingest：新增同类重复质检待办只读盘点入口，区分当前投影、整批交接覆盖、部分重叠和未抽样题，记录第二实例复核边界；未批量处理。

- 2026-10-20 ingest：补充Hologres查询完成边缘迟到取消的隔离验证指针，区分连接淘汰与历史业务结果；记录open包按owner补证核对、保留正常包与原子审计的边界。


- 2026-10-20：补充整包退回停止提示与未结责任的边界，记录可梦-50 原生只读预检及真实复验核验指针。

- 2026-10-20 ingest：补充EVOLVE来源引用、冻结目标进入候选模型、消息持久事件核对和完整独立采纳证明的Why/How；凭据与验收原件复制分开授权，真实双轮及发布状态沿执行记录核验。

- 2026-10-20 ingest：补充检查记录状态读取的历史/共享上下文与无空间通知403的定位修复指针，将取消隔离入口更新为main PR；保留计数归因与部署验收边界。

- 2026-10-20 ingest：记录整包退回接管未结复验的方案复审指针与实施前约束；尚未实施。

- 2026-10-20 ingest：补充整包接管方案第二轮复审：执行授权、接收能力、旧页代改、多代责任链与业务撤销边界；未实施。

- 2026-10-20 ingest：记录用户确认的终止业务边界：对象及下属流程不可再操作或派检；明确与整包退回创建新自查的区别，尚未验证实现。

- 2026-10-20 ingest：按用户要求收敛为整包退回接管与锁优化，补充冻结源码审计、7项离线回归及真实数据库隔离验收边界；未实施。

- 2026-10-20：补充质量恢复关停取消与持久未知屏障的历史/排空边界指针；对象及动态结果留本地，不外推全部历史取消。

- 2026-10-20：补充 Sand 误退回单例恢复与原设备备注草稿排查指针；区分整批已存说明、逐题正式记录、本地草稿及未取得原设备的验收边界。

- 2026-10-20：ingest EVOLVE 付费候选调用前预留、双 Hash 原件恢复、停止/撤权后有限留存与管理授权不等于权限落库；当前实现/测试/真实阻断沿整合执行记录核对。
- 2026-10-20：补充Sand Eval存量未知逐登记核对指针：随机准入身份不等于业务回执，包级pending仅用于优先级；冻结批次、聚合完整性及open核销门槛，生产对象保留本机。

- 2026-10-20 ingest：整包退回接管候选完成测试环境真实 API 验收；记录连续责任继承、精确分配占用退役、恢复隔离/公平性、原备注与不同包并发的核验指针；未合 main，截图待授权。

- 2026-10-20 ingest：整包退回追加权限复审确认 3 个内存复现缺口，补充原操作者失效、闭环身份依赖与 active 转派反馈授权边界；保留历史真实验收范围，未修改业务代码或运行态。

- 2026-10-20：复审补充 EVOLVE 已提交恢复指针回包丢失、临时原件转正式登记重复计额的 Why/How；纠正既往双 Hash 方案的验证覆盖边界，当前修复状态沿审查记录。

- 2026-10-20：补充Sand撤销后重退单例手动闭环，记录固定身份与原生依据兼容、空任务授权审计和图片作用域验收边界；业务原件留本地。

- 2026-10-20：补充 EVOLVE 判卷续跑 CI 的短定时器竞态与确定性测试方法，保留正式评分/租约/恢复断言；远端结果沿 PR #372 核对。
- 2026-10-20：整包退回权限修复及真实 API 回归完成，提交 main PR #2669；记录当前权限/历史责任分离、转派精确读取、两类恢复停机约束与截图待补边界。

- 2026-10-20：补记整包退回 PR 外部合并与 main Gate 派生物阻断边界；性能画像通过 owning generator 更新并提交补充 PR #2670，发布和截图状态沿原件核对。

- 2026-10-20 ingest：记录 Benchmark 统一补齐方案七项专项复审与修订指针，覆盖共享 Adapter 关系、split 全量归一、展示契约和准备取消；未实施。
- 2026-10-20：记录用户明确的整包退回业务纠正：抽看不达标即可覆盖全部批次，不以人工报告为前置；个案只读确认当前 active 新轮次触发旧校验，尚未修改生产。

- 2026-10-20 ingest：补充 Benchmark 三表必要性复审与精简替代指针，撤销独立 Subject/版本/关联目录及新默认路线字段；复用既有身份、冻结版本和运行选择，未实施。
- 2026-10-20：录入 EVOLVE 真实基线整包 Skill 超限及发布探针选中退出中 Pod 的 Why/How，保留有界聚合、不可变原件和真实验收边界，动态状态沿 PR #376 与本轮记录核对。
2026-10-20 ingest：明确仅整包退回触发供应商全量质检，区别标注返工；补充旧决定恢复身份、子父责任闭环与 PR #2671 验证入口，未操作生产。

- 2026-10-20：录入 EVOLVE 工具目录与服务发布不同步、目标示例协议过期的 Why/How，区分真实持续额度与文字承诺，并保留 Runtime 维护围栏。

2026-10-20 | ingest | 补充 Benchmark 必要性与可行性复审入口：保留 split，区分配置描述与可重放快照，明确双端准备/替换/展示验收边界。

2026-10-20 | ingest | 记录 Benchmark 补齐最终方案统一入口，旧方案标注历史；保留 split，整合 API/DDL 与实施验收顺序，未授权实施。

2026-10-20 | ingest | 澄清 Benchmark split 可编辑可修订，历史修订/Run 题集不可原地改写；补充 LangSmith 官方对照指针，未实施。

2026-10-20 | ingest | 用户确认 split 默认当前修订并冻结、revision 可选；最终方案同步接口/示例/重试与验收条件，无代码或结构实施。

- 2026-10-20：录入 EVOLVE 布尔比例显式调优方向、冻结身份和正式用例/执行证据边界，索引 PR #378 及本地真实验收记录。

- 2026-10-20：录入对话调优完整链路检查的Why/How，区分历史复用、动作能力与必要安全边界，索引本地全链路审查和验收矩阵。

2026-10-20 | ingest | 记录 Benchmark 实施授权、资产独立归属修正及两个 CHECK 的文件级变更确认；本地实施/验证与部署授权边界沿记录核验。

2026-10-20 | ingest | 记录看板排除终止与数据包终止的对象口径排查入口；源码证据与具体终止回执、部署及应扣减数量分开，未修改业务代码或生产数据。

2026-10-20 | ingest | 接续看板数据包终止排查：从最新生产日志/控制记录发现对象，精确复现截图汇总并保留只读差额证据；业务状态未写入。

2026-10-20 | ingest | 记录用户要求按数据包排除终止后的 PR #2689 与独立 Gate 入口，保留主任务事实与正常兄弟包，分开测试集成、代码验证及发布验收。

2026-10-20 | ingest | 更新包级终止看板最终 Gate 指针，关联具名结算测试 loading 名称竞态；最终 CI、测试集成、部署及浏览器验收仍分别核验。

2026-10-20 | ingest | 记录包级终止看板 review 的默认关闭路径分页前集合扩大问题与真实 Hologres EXPLAIN 指针；本轮只审查，业务代码未改，未实测耗时。

2026-10-20 | ingest | 追加看板包级终止 P2 修复与 main PR #2692 发布链指针，保留分页计划、CI、部署和业务验收的独立证据边界。

2026-10-20 | ingest | 记录终止管理同词切换正常/已终止的生产复现与默认筛选误判，保存页面证据指针，不改业务代码或数据。

2026-10-21 | ingest | 补充 Benchmark 实施分支复审指针：资源 schema 消费方、封存终态顺序及刷新阅读连续性；仅本地审查，无业务修复或环境变更。

2026-10-21 | ingest | 更新 Benchmark 三项审查问题修复入口，记录资源消费契约、封存失败恢复与稳定证据身份的核对方法，保留未部署及迁移登记边界。

2026-10-21 | ingest | 梳理 Benchmark split/展示/模型覆盖链路；记录共享测量预算规范化与外层完整 Budget 比较不一致的本地复现，业务代码未修。

2026-10-21 | ingest | 补充 Benchmark 完整比较查询修复与 main 整合核对入口，保留真实预算/题目/Judge/应用证明限制及迁移授权、CI、双端验收边界。

2026-10-21 | ingest | 录入 Sand Eval 视频加载通用链路源码排查指针，区分签发、预热、传输与解码，保留线上耗时未验证边界。

2026-10-21 | ingest | 补充 Benchmark 整合后完整复审：候选资源实际组包、平台与 Adapter 物化职责、准备终态再次运行三项遗漏及越过候选创建边界的验收方法；未修业务代码。
- 2026-10-21：补充 EVOLVE 递归授权查询 JIT 编译与预算锁性能边界，记录事务局部策略和真实测量/发布证据分离。
- 2026-10-21：补充EVOLVE真实调优中的模型Schema投影、参数诊断和引用读取边界，保留自然场景与技术恢复证据指针，不将运行接纳当验收通过。

2026-10-21 | ingest | 补充EVOLVE锁内历史存在性检查与领域状态对照、元数据/正文分界及自然失败不能由工具参数诊断覆盖的证据指针。

## [2026-10-21] ingest | 补充质检转交占用的 SQL 指纹与真实会话取证、读取阶段失败结案及单卡接回的独立验收指针。

2026-10-21 | ingest | 补充 Benchmark 候选交接与再次运行修复核对入口：冻结资源正文、实际 SP/Skill 回读、只读元数据、历史准备策略和终态重新核对；未部署或执行环境 DDL。

## [2026-10-21] ingest | 记录质检转交只读超时的会话控制误冻结、无关后继查询、未知真实写结果保护及修复 PR/只读对照验证指针。

- 2026-10-21 ingest：补充 Benchmark 最终复审、迁移清单授权和两仓库配套 PR 核对入口；CI、合并、迁移、部署与真实验收分别查证。

- 2026-10-21：补充 EVOLVE 隔离原件读取、确认门禁与准备阶段意图恢复的 Why/How，保留模型诊断和真实质量验收边界。

- 2026-10-21 ingest：记录旧 PR 被替代的核查方法及 #2488/#2603 指针，区分完整覆盖、部分覆盖与废弃方案。

- 2026-10-21 ingest：录入 Benchmark 双端合并、dev 发布回执和 JSON 文件容量协商真实验收指针；区分未知准备、连接检查与最终运行证明，保留本地敏感原件边界。

- 2026-10-21：补充 EVOLVE 隔离预设生效、完整基线清单与旧草稿权威的核验方法；字段诊断保留原执行契约，模型复述不算候选生成。

- 2026-10-21 ingest：补充 Benchmark 容量补丁 dev 发布、真实准备接续与验收阻断指针，保留旧未知请求、冻结修订和平台原件读取边界。

2026-10-21 | ingest | sandeval-package-termination-validation | 补充历史待核对登记阻塞终止、列表隐藏核对状态及只读根因证据入口；未执行生产恢复。

- 2026-10-21 ingest：记录 Benchmark 配置准备恢复、重复正文引用与 Split 入口修复指针，保留授权症状/底层根因及技术检查/真实闭环边界。

- 2026-10-21 ingest：记录独立 Sand 保存被兄弟批次整改分区扩散阻断的 Why/How，以及合法来源漂移需保留完整接续证据的回归边界；动态提交、Gate 与线上状态沿联合审查记录核验。

2026-10-21 | ingest | sandeval-package-termination-validation | 追加明确授权后的旧包终止恢复方法与本地独立验收回执指针，保留未知结果及CLI检查输出格式边界。

- 2026-10-21 ingest：记录 pytest 同名模块在分片重分配后暴露 import mismatch 的根因、最小收集复现和职责命名修复方法。

- 2026-10-21 ingest: EVOLVE 审阅对象映射、冻结身份、主线兼容及恢复fixture时钟边界，执行结果沿本地记录核验。

- 2026-10-21 ingest：补充完整普通批次修复未覆盖已交接整改子集的遗漏、精确归属/扩大保护，以及同包全部活动批次联合验收要求。

- 2026-10-21 | maxwell | 补充 Split 成员管理交互、LangSmith 官方入口及业务原件读取与诊断上传的不同边界。

- 2026-10-21 Ingest: Sand Eval 跨空间退回批次列表可见性排查方法及生产证据指针；未实施修复。

- 2026-10-21：补充 EVOLVE 计划确认往返、冻结候选资源与目标版本、按计划有界检查及文件工具/Sandbox 存储拓扑边界，保留真实候选未达标与凭据待确认的执行记录指针。

- 2026-10-21 Ingest: Caption 半屏抖动完成真实组件临界尺寸复现和单因素对照，记录根因及证据指针；仅调查，未修改或发布业务代码。

- 2026-10-21 Ingest: Benchmark 集中闭环规则及实际单题暴露的 Temporal 大正文、A2A REST 错误解码排查指针；修复与业务验收状态沿统一分支记录核验。

- 2026-10-21 Ingest: 半屏质检抖动修复 PR #2736 与多尺寸浏览器验证入口；用户授权本次直接向 main 提 PR，合并由用户决定。
- 2026-10-21：补充 JSON 持久准入及失效工具误阻断核查方法；工具规范化尚未实现，真实质量验收未通过。
- 2026-10-21：补充 Benchmark/Split 共同题集比较、全局来源投影与视觉预览/真实验收边界的代码和记录指针；保留 Preset/Adapter 跨会话职责。

- 2026-10-21: EVOLVE 用户澄清：被测系统变化是评测维度，配置溯源与比较口径分开；修正工具一致性阻断方向 domains/maxwell/pitfalls/evolve-tuning-flexibility-review.md

- 2026-10-21：补充 Benchmark 统一 PR #387、正式组件技术验收及生成题集→手工子集 provenance 比较边界指针，保留真实运行与另一会话职责边界。
- 2026-10-21：补充 PR #387 后复审的接纳回执/后续删除与检查器焦点问题、真实隔离 PostgreSQL 和点击交互验证入口；真实取分仍独立验收。

- 2026-10-21：记录 EVOLVE Preset 原生模式、无本地草稿冻结目标的恢复、可选历史原件引用与对象数组诊断经验；实际质量闭环仍沿执行记录核验。

- 2026-10-21：补充 EVOLVE 生成响应与原件预留闭合、历史质量样本判断、准备查询轻量投影及未知能力目录的核查指针；真实验收及发布沿执行记录查证。

2026-10-21 | ingest | 补充调优调用意图时序、真实配置回读及前端零版本/约束复查方法，当前结果沿执行记录核验。
2026-10-21 | ingest | 补充自动候选授权路径提前筛选、资源覆盖语义与诊断/配置本地预检的意图时序，保留未知结果和真实验收边界。
2026-10-21 | ingest | 补充 PR387 一句话描述/合并说明、expected-head squash 回读及 dev 分阶段与独立 Split 验收指针，发布和真实取分沿回执核验。
2026-10-22 | ingest | 补充灵活调优物化前有效期准入、精确回执恢复、内部阶段事件及实际配置字节校验，分开记录性能门禁和自然产物证据。
2026-10-22 | ingest | 补充 Benchmark 目录恢复、后台草稿与 Split 来源运行入口的 PR #388 和验收边界指针。
2026-10-22 | ingest | 记录 PR388 完整只读复审的旧生命周期断言遗漏、相关模块补跑与 CI 证据边界指针。

- 2026-10-22 ingest：补充 EVOLVE 大输入异步接纳、既有期限传递、中断原件端到端消费者与准备选题修订的取证方法；状态沿验收记录查证。

- 2026-10-22｜Ingest｜记录委派质检责任在已完成答案整改后再次退回的父链缺失、单案恢复和通用修复PR/Gate指针，区分代码、整合与发布证据。
- 2026-10-22：补充 EVOLVE 模型条件字段、原件生产消费贯通和源/候选工具证明分离的复查方法；动态验收与发布状态保留原记录指针。

2026-10-22 ingest: EVOLVE 冻结资源编辑授权边界与 Skill 运行包完整同步；技术登记不等于真实质量验收，动态证据沿任务记录核对。

- 2026-10-22｜Ingest｜补充已关闭委派父责任的只读历史识别与正式发布严格拒绝边界，记录main PR2751及review/发布回执指针。
2026-10-22 ingest: EVOLVE 长任务托管等待、MCP 目录消费与 Trace 当前状态证据；补充物理对象和代码版本性能对照的采样边界。
2026-10-22 ingest: Caption 标注内容回退的规范化基线、正式回执和原浏览器草稿取证边界；吴安银个案及只读导出方法沿报告核验，未确认触发根因。

- 2026-10-22：补充 EVOLVE 取消占位/证据缺失/目标版本与性能归因复核方法，状态沿实际验收记录回查。

- 2026-10-22：补充EVOLVE新副作用的当前授权、已完成证据恢复、可信零调用与原预留复用，以及受限候选旁路复核方法；运行和发布沿验收记录核对。

- 2026-10-22｜Ingest｜记录已派答题卡全部完成但整包应交范围缺失的口径差异，补充原生完整性、未派工作项逐项映射、部分派题提示及详情应交数文案的核对指针。见 domains/sandai-data-smith/pitfalls/sandeval-assigned-progress-vs-package-coverage.md。

- 2026-10-22｜Ingest｜补充整包退回修复已发布与生产接管开关启用的不同边界，记录运行装配、父子责任、隔离只读预检及持久围栏启停的核验指针。见 domains/sandai-data-smith/projects/sandeval-package-return-takeover-review.md。

- 2026-10-22｜Ingest｜补充整包进度 main PR #2757 的实现与验收指针，记录未知完整范围显示待核对、补派告警与入口同时核对任务和包控制状态；Gate、合并和发布分别回查。见 domains/sandai-data-smith/pitfalls/sandeval-assigned-progress-vs-package-coverage.md。

- 2026-10-22｜Ingest｜补充用户授权后的生产整包接管开关启用验收指针，记录 ConfigMap/CAS、执行器滚动与逐进程回读、正常清单保留开关及正式业务退回的边界。见 domains/sandai-data-smith/projects/sandeval-package-return-takeover-review.md。
- 2026-10-22：补充历史来源快照误作活体运行门禁、SDK与平台回执联合核验、连接声明清理顺序和远端终态保留的根因与应用方法；真实出分和发布仍沿验收记录核对。
- 2026-10-22：复审 Sand Eval 整包进度，记录进度未知与派题状态须独立投影、历史任务夹具需对齐真实仓储响应的经验；状态沿 PR #2757 查证。

- 2026-10-22｜Ingest｜记录整包接管预览误含后台恢复尝试版本的根因与业务快照修复边界，补充跨恢复轮询回归、真实范围变化反例及测试 PR/Gate 指针。见 domains/sandai-data-smith/projects/sandeval-package-return-takeover-review.md。
- 2026-10-22｜Ingest｜补充自动调优 blocked 与有效 Grant、公共预算入账职责的边界，以及 Skill 源码更新仅发 dirty 文件、保留未变环境配置的应用方法；本轮修复、真实评分与发布状态沿 Maxwell 验收记录查证。

- 2026-10-22｜Ingest｜补充用户授权的整包接管预览修复 main PR #2760 合并、自动发布与生产复验指针，记录逐执行器/端点读回、真实恢复后原凭证有效及确认前只读截停的边界。见 domains/sandai-data-smith/projects/sandeval-package-return-takeover-review.md。

- 2026-10-22｜Ingest｜记录 EVOLVE 可读独立配置目录误投影为当前任务历史的根因与应用方法：按精确 Work 归属展示，保留历史原件和完整引用目录，不凭时间隐藏采用原件或捏造事件；证据沿 Maxwell 验收记录核对。

- 2026-10-22 ingest：纸面五包质检排查，补充声明待定移出、多轮正式答案归属、转派后重复分配与原生复验恢复的验证边界；指向本地报告和 PR #2762。
2026-10-22 | ingest | EVOLVE 显式基线路径、子 Run 接纳投影与原件完整性终态分类；保留 Why/How、源码与真实验收指针，不保存临时身份或通过结论。

- 2026-10-22 ingest: 记录纸面质检复核期间数据库压力取证指针；区分已确认 Eval 自身扫描、部署前负载、新增调用与尚未归属的最大内存查询。

- 2026-10-22 ingest: 追加整改承接性能修复的 Why/How、查询裁剪和单次证明复用边界；运行态存 PR/CI 与本地报告指针。

- 2026-10-22：补充 Sand Eval 性能修复上线后的 CPU 复核入口，区分共享组利用率、查询成本、流量变化与短窗口因果边界。

- 2026-10-22：补充质检 CPU 归属与同期核数核验入口，避免把历史规格或可见查询占比当成整实例占比。
- 2026-10-22 ingest EVOLVE 流式采集异常、精确任务原件消费与后采边界，以及评分配置声明和草稿确认的一致性；真实出分与发布状态沿验收记录核对。

- 2026-10-22：录入质检剩余热点优化的 SQL/HTTP 证据入口与安全预筛方法，运行态沿 PR #2770 回查。

- 2026-10-22 ingest：补充 Sand Eval 终止处理中全量恢复指针；记录局部恢复不等于异常源消除、冻结登记与 SQL 排空、CAS 核销和独立业务摘要验收边界。
- 2026-10-22 ingest：补充 EVOLVE 候选协议分流、旧回执、评分编译与嵌套观察/有效授权边界；只存 Why/How 与源码及验收指针，不存业务原件或完成结论。
- 2026-10-22：补充 Sand Eval 终止屏障只读准备过早登记的根因、写入口重查与未知事务边界，关联 main PR #2773 和本地验收证据。
- 2026-10-22：补充权限准备的条件范围写入与 #2774；拆分只读准备需审计实际调用图并保留条件写入口准入。
- 2026-10-22 ingest：补充 EVOLVE 从零配置准备、日期接续身份、执行/评分计数和评分出站策略拒绝的根因方法与验收指针。

- 2026-10-23 ingest：补充 EVOLVE 长程 Worker 恢复与有效评分、派生规则准入、性能门禁和诊断分开报告，以及可读契约与隔离 Skill 发布边界；真实提分仍沿验收记录核验。

- 2026-10-23 ingest：补充可梦25道包只读排查指针，区分旧报告通过、手动退回未生成重检与接收人当前资格缺失；记录生产未写入及历史初次失败的证据边界。

- 2026-10-23 ingest：EVOLVE 大输入传输、远端终态恢复与新会话计划边界，新增源码和真实验收证据指针。
- 2026-10-23 ingest：补充测试分支重建前的同提交 Gate 准入、Caption paths-ignore 与隔离校验入口；禁止把 main 上 dispatch 当成纯测试，失败时保留旧分支。

- 2026-10-23 ingest：补充可梦25道包授权恢复的审计与独立回读入口，记录原责任优先、同请求续办、停止后继不算成功及资格和状态根因修复 PR #2781。

- 2026-10-23 ingest：补充重检资格校验不能误加派检权限的审查结论，沿原人员保留验收权限，更换人员核验派检授权。

## [2026-10-23] ingest | EVOLVE隔离评分补充证据来源对齐：202/200不代表有效评分，原Judge回取错误环境会在模型评分前失败。

- 2026-10-23 ingest：补充正式待定排除导致整改转交成员不一致的 Why/How；用原生只读预检区分范围冲突和任务占用，保留历史冻结提交与责任链。

- 2026-10-23 ingest：记录正式待定缩减的转交修复方法、main PR #2788 与双副本隔离验证指针；不把候选验证当成生产恢复。
- 2026-10-23：补充EVOLVE重评误用候选准入与跨Work证据归属的Why/How、源码和真实验收指针；首题真实出分不代表双轮提升。

- 2026-10-23 ingest：补充整改转交性能复审方法、批量查询和成员身份缓存，以及单次核心读取不能外推P95的证据边界；关联PR #2790。

- 2026-10-23 ingest：补充发布/回滚复用短期媒体材料的诊断判据与首次异常缺失的证据限制；只存报告指针，不固化线上状态。
- 2026-10-23：补充EVOLVE评分slice释放、MySQL大JSON排序与原始数值回读恢复的Why/How和验收指针；保留评分内核与服务补丁的区别。

- 2026-10-23：记录EVOLVE历史评分基线、A2A异步接纳与执行期限、候选祖先基线及原件回执兼容的核验边界。

- 2026-10-23 ingest：补充EVOLVE历史评分与重评的执行来源、独立验证去重和长选项输入布局坑；结果保留在验收记录。

- 2026-10-23：纸面09再次提交受阻只读核验；补充旧批次通过、当前来源扩大及精确报告回读的区分，附本地证据入口。
- 2026-10-23: Added EVOLVE system-wide Agent/MCP/Skill scope, prepare/commit renewal consistency, selected score identity and visible coverage pointers.
- 2026-10-23：记录 Sand Eval 转派后批次误报待首次分配、原链恢复预检和独立复验扫描公平；纸面 14 包证据及 PR #2807 仅存指针。

- 2026-10-23：补充 Sand Eval 多轮联合标注退回的精确关闭证明、历史推进重放和当前分区缺项展示边界；个案恢复与通用发布分别沿报告、PR #2804 / #2806 核验。
- 2026-10-23 ingest：补充整批全部转出后当前 scope 无历史记录的误判，以及部分／全部转派与新题组合验收边界。
- 2026-10-23：补充 EVOLVE MCP 声明与真实授权行为冲突、历史 Preset 默认继承与显式新选择、Run 目录版本及跨时区排序的核验指针。

- 2026-10-23 ingest：补充纸面14的生产验收指针、schema升级后单包摘要原生重排和稳定成员覆盖校验；不将Worker Ready视为摘要已追平。
- 2026-10-23：补充 EVOLVE 候选目录已关联但详情缺直接 candidateId 的重评分展示陷阱、分页外有界读取与原执行身份保留。

- 2026-10-23：ingest Sand Eval 来源批次新增漏送审题：冻结成员、正式代改、补检与验收/交接的证据边界，补充 PR #2820 和受限恢复记录指针。
- 2026-10-24 ingest EVOLVE执行器默认来源、存储续接计数与MCP Provider范围读取边界；真实完成状态仍指向验收记录。

- 2026-10-24 ingest EVOLVE子Work趋势、历史基线统计实际归属及轮询选择隔离；测量图不代表双轮独立执行完成。

- 2026-10-24：补记EVOLVE采纳恢复与预算预留，区分历史基线复用、最新独立执行及根usage epoch并发证明；真实结果仍查验收记录。
- 2026-10-24 ingest: EVOLVE 授权证明变化后的事务负例触达、COPY错误封装和完整存储回归指针。

- 2026-10-24：补录 EVOLVE AskUser 答复后正文漏显的恢复边界，以及候选资源 hash/说明与实际差异复核入口；真实完成状态继续沿验收记录核对。

- 2026-10-24 ingest：补充 EVOLVE MCP 参数恢复分类、固定脚本 AskUser 可测量结果与停止确认竞态；保存源码和真实验收指针。

- 2026-10-24 ingest：记录 EVOLVE 长运行目录的局部读取误判、正式基线关联与自然复验边界。

- 2026-10-24 ingest：记录 EVOLVE 比较口径兼容与共同有效样本的区别、真实模型消费证明及自然复验边界。

- 2026-10-24 ingest：EVOLVE轻量目录兼容、正式Search基线查询和CLI派发身份持久化，保存Why/How与源码/真实验收指针。

- 2026-10-24 ingest：记录代登录恢复、大小草稿写入竞争、恢复原答案保留意见及完整链路验证边界，关联 PR #2831。
- 2026-10-24 ingest：记录EVOLVE长任务租约预留与Huma预读Body截止误取消，保存Why/How、真实TCP回归及验收指针。

- 2026-10-24 ingest：补充 EVOLVE 秒尾截止取整、序列化容量预估和业务功能权限串行读取放大的 Why/How，保留运行期加载及真实验收指针。

2026-10-24 | ingest | EVOLVE 评分覆盖与实际应用回执分母分离；保留全计划和真实解释验收边界。

- 2026-10-24 ingest：EVOLVE 原生比较不受无关运行验收策略阻断，预算预留与人工单次测量分离；保留授权、总额度及真实证据，记录双轮结果回查入口。

- 2026-10-25 ingest：EVOLVE 混合候选/基线测量范围误阻断与草稿卡渲染时间漂移，记录Why/How及技术和真实验收边界。
- 2026-10-25 ingest：补充历史基线复用与运行验收策略分离、最后统计失败恢复边界，实际版本和结果仍指向验收记录。

- 2026-10-25 ingest：补充 EVOLVE 单次运行页终态统计恢复、Error→有效判定的解释边界及自然逐题复验入口；只存定位方法和证据指针。

- 2026-10-25 ingest：补充 EVOLVE 局部候选目录按身份合并及明确读取范围、模型推理参数实际完成回执与自然解释分开核验的 Why/How 和证据指针。

- 2026-10-25 ingest：EVOLVE工具密集会话首屏恢复、消息/事件游标分离及上下文压缩等待诊断指针。

- 2026-10-25 ingest：EVOLVE MCP 数值等价副本、请求投影与历史读取兼容；复用原件回放验证，加载/发布状态沿验收记录核对。
- 2026-10-25：补充EVOLVE摘要投影兼容旧分片、UTF-8窗口续读及错误恢复经验，保留真实性能验收边界。

- 2026-10-25：补充 EVOLVE 工具联合类型诊断、可修正输入分类与手动搜索/执行授权边界；源码和实际验证保存指针。

- 2026-10-25：ingest EVOLVE 授权局部调整的动态进度误冲突、短凭证边界、MCP目录同步及StrictMode确认恢复；更新原pitfall页与index，具体状态沿验收记录查证。

- 2026-10-25 ingest：转派后原作者交接入口与混合质检范围；记录梁旋、杨心月、文希只读排查证据指针及未恢复边界。
- 2026-10-25：补充 EVOLVE 部分证据重评、缺失样本真实补跑及权限依赖超时的诊断边界，保留源码和验收记录指针。

- 2026-10-25：补充 EVOLVE 重评分子任务发现与交集执行条件的同源修复方法、权限分页及真实证据指针。
- 2026-10-25：录入 Sand Eval 整包退回待恢复的历史未知写入排查入口，保留只读诊断、原生核销与继续原请求的边界。
- 2026-10-26：补充明确授权后的单条整包退回恢复证据入口，区分核销成功、后台接续与最终角色验收。

- 2026-10-26 ingest：保留当前标注员持卡、恢复原作者确认提交的明确选择；补PR #2839、版本保护、只读查询和虚构数据UI验证的实施指针及发布边界。

- 2026-10-26：补充独立 A2A CLI 轨迹回调漏接与工具正文清理前归档的根因、修复方法和验收指针。

- 2026-10-26 ingest：EVOLVE 真实轨迹可解析与模型拒绝分别取证，记录安全错误摘要及部分通过的验收边界。

- 2026-10-26 ingest：补充EVOLVE指标有效样本与整轮异常数量的展示边界及真实页面核验指针。

- 2026-10-26 ingest：记录共同样本数量与独立聚合值误读、自然解释回归及性能幸存者偏差的核验方法。

- 2026-10-26：补充EVOLVE部分成功耗时比较与毫秒解释的Why/How，区分单位复验与基线选择、效果验收，动态结果保留主记录指针。

- 2026-10-26 ingest：记录EVOLVE正式绑定被过度推广为历史选择限制的根因、最小说明修复及自然复验指针。

- 2026-10-26 ingest：EVOLVE 运行目录区分候选与重评；记录无额外查询的身份投影及自然复验边界。

- 2026-10-26 ingest：补充EVOLVE配对重算与独立汇总的区别，以及大批次比较的重复哈希开销核验方法。

- 2026-10-26 ingest：补充 EVOLVE 配对投影、系统提示词与真实视图同步的 Why/How，保留自然选择失败与局部复验的证据指针。

- 2026-10-26 ingest：补充 EVOLVE 比较读取失败的安全原因展示、显式恢复与性能结论边界，更新页面和索引。

- 2026-10-26：补充EVOLVE历史评测明确引用与自动选择分别验收的Why/How、目录类型和固定来源回读指针。

- 2026-10-26 ingest：补充EVOLVE模型拒绝诊断的作用域、冻结尝试绑定、安全展示及不重试制造通过的验证边界。

- 2026-10-26 ingest: Document pgx connection acquisition versus pool queue, safe connection tracing and diagnostic acceptance boundaries.

- 2026-10-26 ingest: Add full-detail authorization dependency diagnosis and exact live-request verification pointers.

- 2026-10-26 ingest: Bounded parallel Business statistics, original timeout restoration evidence and separate cold-connect failure boundary.

- 2026-10-26：补充EVOLVE工具说明生效与历史选择验收边界；保留同步前后自然失败，状态沿真实验收记录核查。

- 2026-10-26：补充混合质检范围、失效整批确认与原链换版复验的 Why/How，保留转派审计和运行验收的证据指针。

- 2026-10-26：补充EVOLVE历史运行目录的真实评分覆盖与批量投影边界，保留一次自然选择通过和完整验收未完成的区别。

- 2026-10-26：补充质检分组对原看板的父范围门禁及滚动版本兼容边界，代码与真实数据库证明沿原修复记录核验。
- 2026-10-26 ingest：EVOLVE 自然历史选择的重复验证边界，补充SP/Skill单位说明一致性和真实证据指针。

- 2026-10-26：补充EVOLVE基线解析来源与历史选择边界；正确来源说明及可读单位不替代实际选取验证，当前状态沿验收记录核查。

- 2026-10-26：补充EVOLVE诊断Skill按需细则与自然场景分层验收方法，状态沿主验收记录核查。
- 2026-10-26：补充数据包展示的低风险边界，区分展示澄清、原任务实际状态与当前答案验收；实现和 CI 沿 PR #2839、display-status.md 查证。

- 2026-10-26：补充EVOLVE失败原件读取缺口与重评不等于执行的Why/How及验收指针，保留尚未实施和自然诊断未完成边界。

- 2026-10-26：补充EVOLVE有界原件读取后的跨阶段定位与自然归因验收，区分技术消费、独立双轮验证和禁止采纳。

- 2026-10-26 ingest：建立 API 开放平台研发入口，绑定用户指定的 sandai-website / zeus、PRD、首发 TODO 和 Codex 工作区；记录需求/源码差异、配置模板缺口及验证证据的回查边界。

- 2026-10-26 ingest：录入 API 开放平台 Postman 基础工作区、集合/环境/接口索引及校验记录指针；记录双认证、缺少生成域名、GET 发邮件和幂等恢复的使用边界，无业务请求。

- 2026-10-26 ingest：录入 API 开放平台 Dev Global 实测报告与可用接口清单指针，记录环境凭据隔离、fake 计费回读、负向通过与正向业务成功分层及临时对象清理边界。
- 2026-10-26：补充EVOLVE归档检索覆盖与历史投影缺失的Why/How，链接实际验收与维护入口；区别运行、评分、汇总和优化效果。

- 2026-10-26 ingest：登记 API 开放平台既有 RPM/执行并发的源码与管理接口指针；区分 TPM 计量、异步占位和未知受理恢复，未修改业务配置或部署。

- 2026-10-26 ingest：补充 API 开放平台配额专项实测指针，区分 RPM 阈值、token TPM 实现范围、外部任务状态和内部并发证明；记录 Postman 实际采样数与退出码的验证边界。

- 2026-10-26 ingest：录入 v2 生成参数错误专项与 quota 调整权限证据指针，记录意外受理后停止创建、原任务终态/消费回读、字段约束与管理员权限分层核验。
- 2026-10-26：补充 EVOLVE 候选子集跨 Work 内容去重、精确关联准入与 API/Worker 快照兼容的 Why/How 和验收指针。

- 2026-10-26 ingest EVOLVE 独立在途评测与流程历史关联的导航边界，以及无 Benchmark 临时子集的空链接防护。

- 2026-10-26 ingest：记录 Sand Eval 登录恢复弹窗与代登录期限的源码入口、生产 Unauthorized 边界，补充48h调整 PR #2869 与独立 Gate 的核验指针。

- 2026-10-26 ingest：将代登录48h交付指针转向 main PR #2870、完整 Gate 与自动发布，补充公网 health 部署版本独立核验方法。
- 2026-10-26 ingest：补充 EVOLVE 共同题历史比较与执行用量投影核验，保留未安装和未证实全量提升边界。

- 2026-10-26 ingest：补充 EVOLVE 多阶段重复账单、工具轨迹计数与真实零值/未采集区分，保存源码和验收指针。

- 2026-10-26 ingest：补充来源 native 分区使历史父范围消失的整改接续缺口、原生Sand派单连带阻断、部分成功保留与候选只读前置验证指针。

- 2026-10-26 ingest：补充用户授权后沿原分配单续办的回执指针、真实待办和题目队列验收，并记录ready命令入口仍可能登记写屏障的验证边界。
- 2026-10-26：补充 EVOLVE 历史隔离验收导入的 Attempt/CAS/Bundle 依赖闭包、原分数不变及逐题恢复验证方法。

- 2026-10-26：补充模型请求审计签名 URL 脱敏破坏嵌套 JSON 的边界及原请求独立验证方法。

- 2026-10-26 ingest：补充 EVOLVE 独立候选验证的原任务发现缺口、权限与分页修复及自然验收查证指针。

- 2026-10-27 ingest：补充 EVOLVE 流式归档索引容量与封装升级后旧失败记录恢复的查证方法。

- 2026-10-27：补充 EVOLVE 配置准备在派发前存储故障下的恢复顺序、并发 CAS 和不可变意图边界；记录源码与验收指针。

- 2026-10-27：补充 EVOLVE 线上来源字符串化 JSON 的脱敏漏项、预算与幂等回归查证方法。

- 2026-10-27：补充 EVOLVE 跨业务权限目录分页 total 漂移的 Why/How、原子性限制及源码/验收指针。

- 2026-10-27：补充本地Docker依赖中断时Runtime进程假健康、持久受理及取消恢复边界。

- 2026-10-27：录入 EVOLVE 关联测量目录与 SSE 范围不一致、取消实际 Work 归属的审查经验及源码/验收指针。

- 2026-10-27：补充 EVOLVE 隔离 Judge 数据库恢复后消费者仍退出的查证与恢复边界，记录原队列/租约及正式重评口径。

- 2026-10-27：ingest EVOLVE 比较提示归因边界；补充缺测不等于评分标准变化、共同样本统计及真实页面验证指针。

- 2026-10-27：录入EVOLVE首阶段中断轨迹缺失的根因、内部采集身份修复与原件离线回放边界。

- 2026-10-27：录入EVOLVE独立验证比较旧回退绕过候选资源授权的根因、统一检查与四场景回归指针。
- 2026-10-27 ingest：记录 EVOLVE natural49 独立诊断题范围、保存与可执行性边界，以及草稿保留原题声明的逐字段核对方法。

- 2026-10-27：补充 EVOLVE 独立诊断题评分方法混用：完整目录与新 Skill 均被消费仍不能证明产物适配，保存回执和确认校验须分开核对。

- 2026-10-27：补充 EVOLVE 草稿非阻塞校验反馈、真实恢复与正文一致性验收边界，证据指向 natural52。

- 2026-10-27 ingest：补充EVOLVE确认稿已物化后重复freeze冲突恢复及新增诊断测量范围核查，保留自然失败与技术通过边界。

- 2026-10-27 ingest：新增 API 平台压测方案入口，记录分层容量与执行前环境、配额、预算和观测核验方法；本次未执行压测。
- 2026-10-27 ingest：补充私有可见题集逐成员授权与评分登记反馈，保留自然54失败和技术验证边界。

- 2026-10-27 ingest：补充删除非法字段后默认判定变化与跨题公共评分合并风险，证据指向 natural55。

- 2026-10-27 ingest：补充 API 平台飞书压测方案与观测核查指针，区分指标实现和在线大盘，纠正调度字段与旧失败退款说明的误用。
- 2026-10-27 ingest：记录 EVOLVE 草稿列表反馈缺失及 MCP 用户说明误用日志字节预算的双重缺口，保留技术传输与自然修复结论边界。

- 2026-10-27 ingest：补充 EVOLVE 组合预览送达仍不等于修复完成，核对实际 Provider 消息与保存 payload，保留 natural57 失败。

- 2026-10-27：补充EVOLVE原生判定文档与外部方法契约分层，记录真实语法消费后仍只改正文的验收边界。

- 2026-10-27：补充 EVOLVE 执行原生账单覆盖边界；多阶段中断不把早期完整账单当整轮完整，保留金额/缺测及历史冻结证据，回归与源码指针见 evolve-usage-accounting。

- 2026-10-27 ingest：记录原质检员仍有quality_inspect但空间归属变化导致重检候选失效，补充逐人原生资格核验、明确选择接手人与正常验收分流的证据指针。

- 2026-10-27：核实临科管理员验收前题目内容入口，记录实际账号只读权限、管理中心分组与不可用浏览器现场的证据边界。
- 2026-10-27 ingest：EVOLVE单次推理参数实验的恢复、产物分层判定与用量完整性边界，证据指向natural59。

- 2026-10-27：纸面350 _10只读定位失败分配两题残留与已验收五题整改冲突，记录实际负责人原轮验收、正式答案继承及未修复边界。

- 2026-10-27：补充失败分配残留的严格排除实现、140项直接回归、原包只读候选与main PR #2892；区分发布后汇总恢复和真实交接。

- 2026-10-27：补充 EVOLVE 同内容重复确认的来源保持与正常模型重试/缺失用量分层核验，证据沿本轮 journal 和私有验收文件回查。

- 2026-10-27：补充 EVOLVE 原生评分声明在 Agent 草稿冻结与运行准入间的矛盾、生产路径红绿及恢复验证指针。

- 2026-10-27：补充失败分配复审中最近错误码可变的正式占用校验；记录后续复验轮次退回标注员的祖先执行接续与原意图恢复边界，指向 main PR #2892/#2894 和独立证据报告。
- 2026-10-27：补充 EVOLVE 诊断目标冻结与执行授权的边界、通用版本冲突排查和单次许可方案指针；保留拒绝，未把待审方案当已实现能力。

- 2026-10-27：补充 EVOLVE 已批准独立诊断准入的单次许可边界、目标事务复核与真实 plan-only 验收入口；未将计划恢复写成执行或质量通过。

- 2026-10-27：记录纸面350上线后旧推进尚未入恢复候选窗口、失败分配仍显示历史待处理的核验方法；纠正以退避上限推断端到端恢复时间。
- 2026-10-27：补充 EVOLVE 单次诊断确认页的双目标核验边界及真实只读审核证据入口。

- 2026-10-27：补充用户明确授权后的单包原验收推进续办入口，区分历史失败分配展示、当前完整包可提交与正式Sand交接；保存计划哈希和独立回读证据指针。
- 2026-10-27：补充无续答对话 AskUser 的可测量边界与候选资源哈希验真；来源为独立真实诊断和 SDK 生产路径红绿及原事件回放。

- 2026-10-27 ingest：补充用户明确授权的单批次退回恢复、独立验收和重复素材不同Caption来源的根因边界；不代表通用平台修复已部署。
- 2026-10-27：补充EVOLVE冻结来源与待审续改的资源保持验收，以及SSE延迟重连的订阅生命周期失效；记录源码/真实证据指针和契约审批边界。

- 2026-10-27 ingest：记录冻结批次待定退回的通用修复与复发边界；验证和发布状态沿PR #2914及证据报告核验。

- 2026-10-27 ingest：记录整改预检本机草稿读取失败与未保存标签的区分及保全顺序；未取得具体整改链接，不代表两题已恢复。

- 2026-10-27 ingest：明确 API 平台看板以阿里云为交付位置，记录导入配置与独立采集入口；云上数据和工作区仍需登录核验。
- 2026-10-27 ingest：记录用户指定 Dev 管理后台的组织 RPM 修改与恢复验证入口，区分普通 Session 与后台 SSO、继承值恢复、参数拒绝和创建限流计数及有效生成审批边界。

- 2026-10-27 ingest：补充另一台电脑上的整改草稿保全交接及证据指针，保持原设备恢复未知；记录冻结批次退回修复main PR #2916入口。

- 2026-10-27：补充 API 平台 CMS 原生看板入口与云端验收方法，区分原生/Grafana 格式、授权结果与数据接入；变化状态留工作区监控说明。

- 2026-10-27 ingest：补充原设备两题草稿导出为空、数据库不存在时的证据边界与中止创建的打开探测指针，未宣称找到具体异常或已恢复。

- 2026-10-27 ingest：记录原设备数据库探测可达、用户普通刷新后黄色草稿提示消失；具体初始异常未知，不将页面恢复当成整批送审或根因代码修复。

- 2026-10-27：补充 API Dev 采集实施清单指针，记录运行角色/namespace 预检、dispatcher 指标启用条件及 Pod 自动发现的验收方法。

- 2026-10-27 ingest：补充PR #2916的精确head审查证据与Codex回执入口；保留测试环境未验收、未发布及浏览器草稿问题不同范围的边界。
- 2026-10-27：补充 EVOLVE 显式草稿续改的不可变快照边界及磁盘满恢复方法；技术与自然验收分别记录。

- 2026-10-27：记录 EVOLVE 执行器错误恢复分类与旧 Skill 说明冲突的排查方式；保留待批准、未实现与自然验收边界。

- 2026-10-27：补 API Dev 监控接通验收指针：既有实例复用、JSON 指标完整性、心跳和 CMS 实例绑定持久化，运行快照仅存工作区证据。

- 2026-10-28：补 API 延迟、积压、GPU 观测查证入口，明确 dispatch_updated_at 不能当首次入队时间及跨 Pod 分位数不可平均。

- 2026-10-28 ingest：EVOLVE 已授权执行器选择错误的结构化恢复分类；保留权限与非自动重试，记录真实技术验证与自主合并失败的边界。

- 2026-10-28：记录两个质检批次的历史父整改版本读取阻塞；本人详情、逐题与跨副本证据分开，未实施业务修复或部署。

## [2026-10-28] ingest | 记录 Sand Eval“看答案”的角色分流、最新正文与历史版本核验指针，不固化动态版本。

- 2026-10-28：补充两个质检批次的完整 SLS 请求日志与源码对照，记录第二题失败后无 anchor 刷新、首题嵌入导致整页失败，以及历史/关闭版本分离的修复与回归边界。

- 2026-10-28：补充 EVOLVE 历史声明与原文恢复经验；来源为真实 MCP 六份原件哈希、自然67失败及68在验；不把帮助同步称自然通过。

- 2026-10-28：review 两批质检修复方案，收紧共享授权校验的调用用途，补充直接整改、保存基线、反馈权限与前端主动重置的回归边界。

- 2026-10-28：补充 API Dev ARMS/只读 SQL 采集的实施指针、HTTP rpc 过滤、dburl 连接格式和 CMS 菜单及刷新验收口径；运行快照保留于工作区与飞书。

- 2026-10-28：记录 API 压测从单组织限流到独立组织并发场景的口径纠正，补查询限流影响终态发现时间、采集可信度与性能分层的证据指针。

- 2026-10-28：补充 EVOLVE 候选不存在原件仍显示已保存的真实问题及修复边界；强调附件不等于候选回写、辅助纠正不覆盖独立失败。

- 2026-10-28 ingest：EVOLVE 本地候选编辑与外部 A2A 应用分开准入；记录已批准 MCP 参数调整、独立自然编辑证据和质量边界。

- 2026-10-28 ingest：记录用户明确授权的第8批次复验单案恢复，保存只读预检、版本保护、原生交接和跨副本可作答证据指针；未发布通用代码修复。

- 2026-10-28 ingest: API Dev 多租户压测的专用身份、真实准入、原生指标迁移及公开终态/账本独立验收指针；更新性能入口与 index。
- 2026-10-28：补充 EVOLVE 显式草稿续改的冗余冻结身份依赖与权限边界，记录源码、批准方案及独立自然验收指针。

- 2026-10-28 ingest: API 云看板资源分母、JVM/容器区分、原生短图例字段及配置与样本独立验收入口。
- 2026-10-28 ingest：补充 EVOLVE 已连接 SSE 静默恢复的 Why/How、实际投影与红绿测试指针；明确未独立证明具体网络根因，选择/刷新不算实时验收。

- 2026-10-29 ingest：记录新 Key 十视频验收查证入口，保留 Dev CN 入口确认、鉴权与模型创建拒绝分层及准确组织仍待确认的边界。

- 2026-10-29 ingest：补充用户授权的旧 Key 对照与最后 Key 十视频验收入口，按精确任务集合独立匹配终态和正式用量，保留首把 Key 403 原因未定边界。

- 2026-10-29 ingest：补充另一账号二十任务的回查入口，先独立匹配 Session/Key 归属，再按本批真实受理 ID 集合验收终态、正式账单和余额变化。

- 2026-10-29 ingest：补充六 RPM 与六并发的独立验收指针；区分第七次创建 429、公开状态达到六与第七个已受理任务排队的硬上限，保留物理 worker/槽位未观测边界。

- 2026-10-29 ingest：记录负责人复验历史身份与本轮验收人混写的双层阻断、冻结计划保护和存量接续边界；证据仅存报告指针，未实施业务修复。

- 2026-10-29 ingest：补充负责人复验旧计划的授权手动恢复指针；更正新建路径已由 #2982 修复的代码状态，记录封存历史与后续已完成旧轮的排除边界、mixed-DML 原子审计及独立回读。

- 2026-10-29 ingest：补齐当前登录人验收接续的口径：只修历史作者不等于恢复当前操作者；明确接收人/空间后审计转交、独立验证原生计划重用，并区分人继续提交与修复写入。

- 2026-10-30 ingest：记录报警接管99页成功/100页失败对照、现有userId筛选与旧preset兼容、Job Pod UID证据绑定修复；证据及验证沿Admin PR #950回查。

- 2026-10-30 ingest：复审报警查询，明确userId范围过滤仍线性扫描、逐请求超时不限制总耗时，以及本地映射与远端创建回执丢失的边界。

- 2026-10-30 ingest：记录现有 Runtime Thread 接口的事故身份精确筛选、GIN/唯一索引、创建回执恢复、跨层回放标记复审及 Maxwell #390 / Admin #950 发布依赖。

- 2026-10-30：补充 Monitoring 索引前置操作目标定位、数据库验证回执、部署边界和认证参数脱敏经验；见 monitoring-thread-scan-pagination-exhaustion。

- 2026-10-30 ingest mixed-clock-fixture-ordering：记录 EVOLVE 跨页取消测试混用模拟未来时间与真实清理时钟的原因、验证边界和源码指针。

- 2026-10-30：记录 Maxwell Worker/API 与生产 Admin 受控切换，保留报警入队的维护门禁、真实事件精确查找与接管回执及正式报告验收边界。

- 2026-10-30：追加切换后独立分析失败取证：music_analyzer 的部署提交属于独立仓库，当前证据目录缺失导致错误仓库读取 404；未放宽报告校验或擅自发布额外配置。

- 2026-10-30: Ingest async stop receipt test deadlines versus CI scheduling; virtual clock, original cancellation guards and separate runtime acceptance.

- 2026-10-30 ingest：记录 Staging 国内/海外控制台路由拆分与 Postman 桌面环境回读入口；区分旧初始化地址、当前前端部署、生产生成示例和未确认的 Staging OpenAPI。

- 2026-10-30 ingest：补充自行通过实际 ACK Ingress、后端 Service、公开 OpenAPI servers 与 v2 鉴权响应查明 Staging 两地区生成入口；桌面与模板均补齐，取代初查待确认边界。

2026-10-30｜ingest｜EVOLVE候选菜单鼠标位移根因、撤回未证实高亮补丁及实际验证指针。

- 2026-10-30：ingest EVOLVE 模型服务403与质量/封存证据边界，保留内外层身份关联和部分账目证据指针。

2026-11-03 ingest：EVOLVE 自写改动说明不能证明真实差异；记录实际请求、持久化 diff 与辅助复核失败的查证路径。

- 2026-11-03：补充EVOLVE原件正文对照的版本、权限、截断与自然保存验收边界；仅存代码和证据指针。

- 2026-11-03 ingest：记录 EVOLVE 真实诊断中的 MCP 封装放大与模型视图预算顺序，保留原件与自然效果边界。

- 2026-11-03 ingest：记录真实模型完整消费资源后仍误归因，以及内联草稿错误分类修复的范围。

2026-11-03 ingest：EVOLVE 已扫描错误事件导航及测量归属；版本纠错、直接拒绝原因与未证实恢复方向分开验收，保留质量缺口。

- 2026-11-03：补充 EVOLVE 已恢复中间错误误作终因、过程消息误作最终答复及作者复盘锚定；更正早期直接原因判断，记录原件时序与实际消费核验指针。

- 2026-11-03：补充 EVOLVE 父任务终态与子调用结果的精确关联、真实推理配置对照及导航未消费的验收边界。

- 2026-11-03 ingest：记录 Staging v2 余额不足的错误回执与失败任务只读查证入口。
- 2026-11-03 ingest：补充 EVOLVE 增量 SP/Skills 精确绑定与独立回读、上游额度失败不等于模型消费、旧断言不能冒充契约验收；证据指向 v55-installation-validation-20261103。

- 2026-11-03 ingest：记录充值后依赖故障的验收污染，以及新版配置下父子归因改善与过程消息误判的区分。

- 2026-11-03 ingest：记录 v5.6 三处语义修订与已知问题回归边界，保留实际消费、未续读和跨Run错误证据指针。

- 2026-11-03 ingest：旧 Benchmark 原件与目录解耦读取；记录取消隐藏题的授权指针、安装与消费和额度失败的验收边界。
- 2026-11-03：补充同Preset线上与隔离模型账户差异、精确错误归因及EVOLVE原消息入口恢复边界。

- 2026-11-03：补充目标dev当前凭据核对与标准重启经验；保留上游错误事实，避免错误要求用户充值，接入/修改/质量分别验收。

- 2026-11-03：补充公开字段退出后的省略输入回归缺口；题目审阅复用既有领域默认化，保留兼容与权限拒绝。

- 2026-11-03 ingest：记录 VidMuse 首页渲染巡检的远程调度入口、暂停回读与单行恢复方法。

- 2026-11-03 ingest：记录已进质检的卡普通转派后仍显示待提交的核验路径，区分当前持卡、冻结检查责任与最新答案版本。

- 2026-11-03 ingest：记录昭宸智科两批按最新版复验的审计指针，以及原质检员兼持卡时原整改转交阻断。

- 2026-11-03 ingest：用正式作答回执和部署门禁只读重跑区分普通作答放行、整批送审拦截与后续复验。

- 2026-11-04 ingest：记录 R2V Caption 标注页逐帧认证超时、只读对照和恢复边界。

- 2026-11-04 ingest：补充获授权的两道 R2V 题帧信息恢复与独立只读验收指针。

- 2026-11-04 ingest：追加开放 Caption 存量逐帧认证、条件补录和复盘盘点入口。

- 2026-11-04 ingest：补充 VidMuse Musi 首页巡检的可见控件判定和同机验收入口。

- 2026-11-04 ingest：记录 VidMuse 巡检恢复后的首轮 cron 回执与正式结果日志入口。

- 2026-11-04 ingest：记录 SDK 后阶段无内容中断的最终输出错配与生产链回归方法。

- 2026-11-04 ingest：记录 EVOLVE 准入限制退休后旧并发断言漂移；补确定性两顺序与真实并发覆盖，关联 PR389/CI，不据此声称质量通过。
- 2026-11-04 ingest: EVOLVE 候选目录折叠仍占 grid 列的实际复现、最小修复与视口验证指针。

- 2026-11-04 ingest：补实际媒体超时与源/生效工具同时缺失的归因边界，不把未知受理或子 Agent 能力推定为失败原因。

- 2026-11-04 ingest：记录普通改派后历史退回单接收人与当前持卡人错配，及整改范围不可用的双副本回读入口。

- 2026-11-04 ingest：记录按数量转派可能误选其他卡，以及经具名授权按原冻结 ID 归还、独立验收的证据入口。

- 2026-11-04：录入路线片段与创作复审组合的等待诊断、历史资源证据限制及执行回执测试同步经验；保留未知 CI 原因与质量待验收边界。

- 2026-11-04 ingest：来源复制成功但模型整包/窗口读取均失败的真实缺口，记录只读窗口复用边界与证据指针。

- 2026-11-04：补充 Sand 整批退回下冻结题的逐题责任取证与批次回交判据。见 domains/sandai-data-smith/pitfalls/sandeval-saved-version-vs-browser-display.md。
- 2026-11-04：补充来源窗口修复后的双层覆盖证明与 UTF-8 nextOffset 实际恢复经验；保留模型推理与质量验收边界。

- 2026-11-04：补充直接整改单批回交须在封存和 Sand 派检共同重验原交接子集的边界，并登记测试 PR。见 domains/sandai-data-smith/pitfalls/sandeval-saved-version-vs-browser-display.md。

- 2026-11-04：补充 main PR #3144 复审中复现的无关范围扩张阻断，以及历史退回自动推进和新旧回执兼容的发布检查。见 domains/sandai-data-smith/pitfalls/sandeval-saved-version-vs-browser-display.md。

- 2026-11-04：记录单批回交后再次退回的父级验证与离线复现。见 domains/sandai-data-smith/refs/sandeval-direct-remediation-and-batch-handoff.md。

- 2026-11-04：记录 ACK 缩容后补副本受硬拓扑约束触发扩容、新节点 CNI 初始化告警的核验方法，见 global/pitfalls/ack-node-scale-down-topology-spread-cni.md。

- 2026-11-04：补充 ACK Autoscaler 缩容阈值、候选时长、扩容后静默期与旧新 Pod 调度约束差异的核验入口。见 global/pitfalls/ack-node-scale-down-topology-spread-cni.md。

- 2026-11-04：补充冻结子集回交必须等待旧 Web 副本退出并绑定单案授权版本的边界。见 domains/sandai-data-smith/pitfalls/sandeval-saved-version-vs-browser-display.md。

- 2026-11-04：记录冻结退回 CLI 预检与包级写准入分离，以及回交后按实际复验队列验收的方法。见 domains/sandai-data-smith/pitfalls/sandeval-saved-version-vs-browser-display.md。
- 2026-11-04：记录隔离环境 loopback 图片签发导致远端供应商下载失败的排查与配置恢复边界，保留原失败和缺失用量。

- 2026-11-04：补充 Sand 复验本人待办、工作台可操作性和封存代改有效版本的分层验收，见 domains/sandai-data-smith/pitfalls/sandeval-saved-version-vs-browser-display.md。
- 2026-11-04：记录终态 Run 遗留无任务身份 dispatching 的独立核对与窄恢复边界，未将待批准方案记为已修复。

- 2026-11-05：补充 EVOLVE 两条历史派发占位批准后精确恢复的核验方法与审计指针，不将恢复包装为业务质量通过。

- 2026-11-05 ingest：记录 Dev v2 文本审核的抽样对照、字段定位和任务终态回查方法。

- 2026-11-05 ingest：补充 Dev 逐项审核记录的只读核对及数美账号路由精确回读方法。

- 2026-11-05 ingest：补充 Dev 数美路由复测及按任务 trace 验证实际供应商的方法。
- 2026-11-05：补充 EVOLVE 派工账目覆盖核验：主 Run 原账不等于子任务总账，保持旧原件与缺测，记录 SDK 修复和真实审计指针。

- 2026-11-05: Added Maxwell invalid-image/transient-retry evidence boundary and source pointers.
- 2026-11-05 ingest：补充 20 条 Dev 数美分层抽样的回查入口与逐条 trace 验证方法。

- 2026-11-05：录入国内 Staging 生成与企业开票验收入口，记录模型配置差异、任务终态与账单归属及月度申请的取证边界。
- 2026-11-05 ingest：新增 Nextplay 业务题库对齐指针，补充 invalid-image 同会话纠正仍携带旧坏图的恢复边界；版本与实际验收查正式记录。

- 2026-11-05 ingest：记录 MAGI-2 Base 拒答题抽样导入的字段映射、来源回查和新增回读方法。

- 2026-11-07：录入监控报告执行上下文缺失、错误码归并与空快照伪结论的只读取证指针及验证边界。

- 2026-11-07：补充 PR #391 execution-context 协议改名的前后源码 HTTP 复现、Runtime/Admin 本地修复及离线回放指针；未动生产。

- 2026-11-07：按用户选择将报告上下文修复收敛到 MCP 仅支持新协议，撤回 Runtime 双协议补丁，保留 Admin 空结论/分类修复及本地验证指针。

- 2026-11-07：补充监控协议修复的线上 Runtime 路由/镜像核验、MCP #73 与 Admin #967 发布指针、原 Run 只读预检对照方法及 readiness 瞬态记录；保留历史报告未验收边界。

- 2026-11-07：录入监控复合 trace 字段导致 evidence_not_incident_correlated 的复现、最小 Admin 适配与报告引用错误的分层验证指针；业务代码仅本地验证，未部署或改写历史。

- 2026-11-07：补充 Admin trace 识别修复 PR #968、CI/镜像/生产发布及原事故只读对照入口；明确不替换 canonical 调用、不改写历史的验收边界。

- 2026-11-07：补充 monitoring-trace-context-correlation 的生成端规则缺口、实际模型请求审计、新 Run 验收与私有 Thread 预检 404 的证据入口；历史事故不回写。

- 2026-11-07：补充报告生成验收中发现的 proof/acquisition 来源索引差异；完整验收须检查根因投影，不能止于 prepared 或卡片生成。

- 2026-11-07：补充已验证补查来源索引与事实支持 probable 的通知谓词修复入口（Admin #970）；卡片验收须检查证明引用与无降级提示，保留历史只读边界。

- 2026-11-07：补充 Admin #970 最终 CI、镜像、生产部署及只读验收入口；保留短暂证据源 readiness 降级观察，明确隔离持久化验证与生产历史保全边界。

- 2026-11-09：记录 EVOLVE 冻结评分版本失联的只读取证方法、准备重试与显式恢复边界，以及 Nextplay 新旧评分修订的验收入口。
- 2026-11-09：补充冻结评分版本准备修复的实现与混合错误回归入口，区分 Work 修订号、Nextplay 构建 SHA 和实际评分口径。
- 2026-11-09：补充配置派发前按冻结范围核对评分版本的实现与回归入口，记录旧式 Benchmark 跟随最新绑定的边界。

- 2026-11-09：记录 EVOLVE 用户手册入口，以及从 Studio 构建路径回查 Web、EVOLVE 与 Runtime 发布的证据边界。

- 2026-11-09：记录自由画布 draw-video 的事件调度、模型轮询、共享存储和节点版本回填核对入口，附海外生产镜像发布证据。

- 2026-11-09：补充自由画布直接抽卡、空白创建和 Agent 消息各自的 Runner 启动查证入口。

- 2026-11-09：记录自由画布独立环境部署的服务、状态、凭据和地址边界，附上海初始化、Inngest 注册和端到端验收入口。

- 2026-11-09：记录 Maxwell 通用 A2A Adapter 的按次候选替换、持久 Preset 管理与入口切换查证边界。

- 2026-11-09：补充 Nextplay A2A Candidate Runner 的 SP/Skill 换绑、证据保全和临时 Preset 软删除查证入口。

- 2026-11-09：记录从 Nextplay 抽取 Maxwell Runner、显式 Skill 绑定、v3 摘要与候选回执的最小改造边界。

- 2026-11-09：记录 API Dev 多组织阶梯发压中异常回执与后台任务、扣费分离的对账边界，附飞书报告和阿里云原图。

- 2026-11-09：补充 API Dev 500 组织档的准备线程池拒绝与客户端异常分类，记录按部署行号和任务 ID 核对的证据入口。

- 2026-11-09：记录通用 Adapter 的 Maxwell 源码归属、独立 Skill 部署与 Nextplay 三条构建消费路径。

- 2026-11-09：记录 EVOLVE Preset Runner 的命名、同域源码与独立执行部署边界。

- 2026-11-09：记录用户修正，Maxwell Agent 同一原生接入同时支持评测与调优，通用执行能力由 EVOLVE 托管。

- 2026-11-09：记录香港 Dev 三档压测汇总、ALB 带宽归属以及 Lib 参数分布到图文压测输入的构造边界。

- 2026-11-09：复查 Maxwell Agent 原生调优的输入覆盖、基线授权与冻结、动态 Skill、Preset 存储隔离及恢复证据。

- 2026-11-09：记录 Maxwell Agent 原生调优复用临时 Preset 的最小隔离、租约接口、兼容与验收方案。

- 2026-11-09：记录用现有 Preset/Prompt/Skill 接口及 EVOLVE 持久租约实现试跑的最小方案与授权、恢复、回收边界。

- 2026-11-09 | ingest | API Dev v2 图文连续升压与双口径对账 | [飞书实测报告](https://j0yswlgboxz.feishu.cn/docx/Hr4QdGt1XouDS1xkSFrcojCvnJy)

- 2026-11-09：记录用户指定 EVOLVE 默认覆盖全部业务并使用隐藏系统身份，补受限服务鉴权与审计边界。

- 2026-11-09 | ingest | 补充 API Dev 503 实测日志分流与飞书翻译层重复显示的核查方式。

- 2026-11-10：核对 EVOLVE 平台身份的鉴权、Thread/资源授权、短凭据续签和内置判卷依赖范围。

- 2026-11-10：补充 EVOLVE Case 导入格式、共享目录写入权限，以及评估器输出从试评到 Benchmark 出分的查证入口。

- 2026-11-10：记录 EVOLVE 执行与判卷统一当前授权的规则，以及轮换、原任务恢复和历史绑定核对入口。

- 2026-11-10：补充 Nextplay 判卷和证据回源的双向凭据轮换查证入口。

- 2026-11-10：复审 EVOLVE 临时试跑的元数据归属、归档、逻辑删除与实际存储回收。

- 2026-11-10：收敛 EVOLVE Adapter 首版回收范围，区分 Nextplay 正常清理、异常留证和停机恢复。

- 2026-11-10：核对 Nextplay 保留 Thread 的模式，以及 Maxwell 软删临时 Preset 后的历史和 Sandbox 释放边界。

- 2026-11-10：补充 EVOLVE 完整 Case 表单示例、同一评估器多类型输出、旧版断言与证据取值的入口和路径边界。

- 2026-11-10：记录用户确认 EVOLVE Adapter 首版保留正常 Thread。

- 2026-11-10：记录 EVOLVE 各评分方法的可验收指标，区分答复、轨迹、业务写入与端到端耗时。

- 2026-11-10：补充 EVOLVE 旧版评分资产入口、逐题投影与评分材料差异，以及自定义证据字段查证方式。

- 2026-11-10：记录 EVOLVE Maxwell Agent 首版目标、内部实现和系统身份授权评审范围。

- 2026-11-10：记录 EVOLVE 从冻结逐题输出发现真实字段，区分可用的前端路径与待确认的自定义指标读取契约。

- 2026-11-10：记录 EVOLVE 原生试跑的冻结资源授权、Run 绑定证据、归档后回收及恢复测试。

- 2026-11-10：记录 Maxwell 普通 Case 试跑、在途传输兼容及候选 Skill 路径授权。

- 2026-11-10：记录 EVOLVE 原生调优入口、Work 冻结基线及隔离结果重判。

- 2026-11-10：记录 Maxwell 隔离试跑保持 Skill 发现语义、凭据轮换后回收和实际归档重判。

- 2026-11-10：记录隔离试跑取消后归档已产生证据、重试清理并保留 Thread。

- 2026-11-10：记录普通 Maxwell Agent 的结构化文件引用取证、归档判卷和重判。

- 2026-11-10：记录临时 Preset、Prompt 和 Skill 的创建回执丢失、归属核对与回收重试。

- 2026-11-10：记录已归档的原生试跑在 Worker 后台独立重试临时配置回收。

- 2026-11-10：核对 EVOLVE 评分字段接口的通用范围、样本覆盖边界及独立按需读取的取舍。

- 2026-11-10：记录 Preset 复制时的工具调整、EVOLVE 核对以及同源本地验收前提。

- 2026-11-10：记录 Maxwell 原生执行、回收和模型判卷在请求收到 401 时使用当前凭据恢复。

- 2026-11-10：记录 Maxwell 普通评测和隔离试跑共用的 A2A 结果、逐轮恢复与归档重判。

- 2026-11-10：记录 Maxwell 临时资源在真实 HTTP Handler 上的授权、找回、回收及工具配置保留回归。

- 2026-11-10：记录 EVOLVE 普通 A2A 多轮、执行目标绑定及历史原件的凭据轮换回归。

- 2026-11-10：记录 EVOLVE Worker 跨重启沿原执行连接轮询、续答、取消和历史快照验证。

- 2026-11-10：记录 EVOLVE 逐资源回收回执、未启动试跑后台回收和共享存储验证入口。

- 2026-11-10：记录外部判卷收到 401 后原任务续作、历史绑定取消和 Nextplay 原件回读。

- 2026-11-10：记录普通历史 Preset 快照保持 A2A 路径，以及独立候选继承隔离选择。

- 2026-11-10：记录隔离与普通 Agent Server Handler 回归、正式结果读取及系统身份 A2A 鉴权范围。

- 2026-11-10：记录 EVOLVE 首版与主线 #423 的弹窗合并及复测。

- 2026-11-10｜ingest｜更新 Maxwell EVOLVE 使用手册入口，记录冻结试次评分字段的只读契约、配置选入和逐题复制路径。

- 2026-11-10：记录 EVOLVE 原生调优首版的默认身份、Thread 可见性、取消与临时资源恢复审查。

- 2026-11-10：记录 API Dev 输入准备线程池的分档拒绝统计和线程池指标口径。

- 2026-11-10：补充香港 Dev 输入准备线程池实际配置与阿里云面板验收指针，区分调度器与请求执行器采集。

- 2026-11-10：记录 EVOLVE 原任务配置读取授权修复、隔离能力选路和停止后归档回收入口。

- 2026-11-10：记录 EVOLVE 系统身份在三个既有接口读取原 Agent 配置的实现和验收边界。

- 2026-11-10：记录 Maxwell Agent 评测与隔离调优首版合入 PR #424 的分支和提交入口。

- 2026-11-10：记录 Maxwell PR #424 Dev 发布、原会话重读、草稿回执及结构化冻结依赖。

- 2026-11-10：记录 EVOLVE 草稿入参错误误分类的查证与修复边界。

- 2026-11-10：记录 EVOLVE 草稿错误、Maxwell 快照转交与原会话重试的修复和回归入口。

- 2026-11-10：补 EVOLVE 草稿恢复 PR #427 及精确提交查证入口。

- 2026-11-10：补 EVOLVE 草稿入库、指标评分依据和 Benchmark 首跑卡查证入口。

- 2026-11-10：补 Maxwell PR #427 的会话工作台、任务资料引用和 Studio 验证边界。

- 2026-11-10：记录 Maxwell PR #427 Dev 配套发布、新业务 Benchmark 实跑与原生隔离调优阻断。

- 2026-11-10：补 Maxwell 新业务 Judge 默认值、草稿指标正式入库与交互答复隔离的查证入口。

- 2026-11-10：记录 VidMuse 满意度卡片、Zeus 快评、用户反馈列表和满意率的查证入口及 Dev 样例。

- 2026-11-10：补充 VidMuse 未选评分直接发消息后的交互完成状态与历史卡片查证入口。

- 2026-11-10：补充满意度卡片 Dev 双端回读及评分文案来源的排查入口。

- 2026-11-10：补 Maxwell PR #428 的隔离调优范围、试跑系统身份与 Dev 发布核验入口。

- 2026-11-10：记录飞书研发 Agent 的渠道权限、跨渠道工作项与首轮试点验收入口。

- 2026-11-10：核对 DeepSeek 公开原型的执行底座，补充本地 Codex 工作项绑定与续跑方案。

- 2026-11-10：研读 DeepSeek Super-agent 公开原型，记录工单订阅、飞书补读、GitHub CI 轮询和权限隔离的源码入口。

- 2026-11-10：记录 Sand Eval 直接整改在「待交接」后自动回交的生产案例及分层核验入口。

- 2026-11-10：记录飞书 Codex 独立试点、CLI 版本兼容与真实 Codex 两轮验证入口。

- 2026-11-10：补 Maxwell #428 Dev 分段发布回执、Studio 版本与共享调优资源绑定的核验入口。

- 2026-11-10：记录 #430 Dev 判卷默认温度和全新业务的三题隔离对照、脚本应答及资源回收验收。

- 2026-11-10：飞书 Codex 试点获准开通群历史权限，真实话题两轮回复与同工单续作验证通过。

- 2026-11-10：补充 EVOLVE 会话分析执行者、取证范围和发布核验入口。

- 2026-11-10：补 EVOLVE 同原件温度对照入口与候选通用题回退的实际工具回执。

- 2026-11-11：补充 EVOLVE 任务工作台就绪详情、基线引用和校准提示的展示边界。

- 2026-11-11：补充 EVOLVE 会话、评测进度和候选验证子任务归属的查证路径。

- 2026-11-11：补充 EVOLVE 工作台重复报错、局部读取恢复与会话头部状态的核对路径。

- 2026-11-11：记录飞书 Codex 助手跨会话跟进的授权边界及本机 App Server 只读探针。

- 2026-11-11：记录飞书 Codex 助手完整本机权限切换与合成文件、网络、会话验证入口。

- 2026-11-11：补充 EVOLVE 首次评测的对象与评分交接、报告下钻冻结范围的查证入口。

- 2026-11-11：记录 GestaltX 尝试开启 Apple 智能的本机读写、签名及功能验证入口。

- 2026-11-11：补 EVOLVE 首跑对象草稿保留、冻结评分覆盖与报告原始判定分页的实现查证入口。

- 2026-11-11：补充 EVOLVE PR #435 的 Dev Web 发布回执和跨版本历史、逐题结果的实页复验入口。

- 2026-11-11：补充 Studio 静态页面与 Dev Agent API 回源故障的分层查证入口。

- 2026-11-11：补空业务 EVOLVE Dev 实跑、布尔指标判定及共享调优模型的核对入口。

- 2026-11-11：补 EVOLVE 隔离基线入口的评分计划兼容性和独立候选评测查证。

- 2026-11-11：补 EVOLVE C2 原三题、执行回执与单轮答复回归入口。

- 2026-11-11：补 EVOLVE 隔离基线就绪修复与 C2 正式对照证据。

- 2026-11-11：补充 GestaltX 实机准备时的 USB、历史配对和镜像设备身份核对。

- 2026-11-11：补 EVOLVE Benchmark 业务结果复验、在线调优预设绑定及资料引用条件。

- 2026-11-11：补独立会话历史、无任务资料关联和接入对象分析的查证入口。

- 2026-11-11：补 EVOLVE PR #437 合入和评测范围校验回归。

- 2026-11-11：记录开放平台充值入账事务、并发幂等与渠道补偿的查证入口。

- 2026-11-11：补 EVOLVE PR #437 Dev 发布、调优资源同步与无任务对象分析的工具目录查证。

- 2026-11-11：补充开放平台支付宝秒级任务最新成功轮次的生产只读查证方法。

- 2026-11-11 ingest：记录 VidMuse 首页改版的控件定位、加载占位回归和恢复后的首轮正式巡检回执。

- 2026-11-12：补 EVOLVE 调优目标误引冻结评测资产的查证与修复入口。

- 2026-11-12 ingest：记录 VidMuse 巡检同名候补按钮异常的复现、回归和正式调度验收。

- 2026-11-12 ingest：补充 VidMuse 两个候补入口的前端提交和共享处理流程。

- 2026-11-12：补充支付宝对公汇款漏通知、认款和银行日账单健康的查证入口。

- 2026-11-12 ingest：补充 API 平台国内与美国生产压测准备、在途对账及素材回收的查证入口。

- 2026-11-12 ingest：记录 API 双生产压测执行稿、负载与预算算例、分档判定及清理验收表的工作区入口。

- 2026-11-12 ingest：记录 EVOLVE 对话优先和 Benchmark 信息架构及独立交互预览。

- 2026-11-12 ingest：补 EVOLVE 参考 OpenAI Dot 与 Claude Duet 的持续协作、进度和产物设计方案。

- 2026-11-12 ingest：记录国内与美国生产 CMS 压测大盘、最终查询与页面验收入口，以及采样密度、空序列和批次归属的使用边界。

- 2026-11-12 ingest：记录用户偏好 Duet，补持续主对话、工作会话与执行 Session 分层、历史及输入范围的完整待评审方案入口。

- 2026-11-12 ingest：补生产压测看板的首屏口径说明、受理与公开终态延迟边界，以及新生错误计数器低样本不得补零的判读规则。

- 2026-11-12 ingest：补生产区域单选与双区对照入口、默认值和实际地域/实例路由核验、queued 待派发/待确认及有效快照锚定零；区分 executing、任务最老等待和组织工作年龄，补美国及切回国内首屏路由验收、双区对照和维护备份证据指针。

- 2026-11-12 ingest：补资产上传、创建生成与查询任务的监控评审入口，记录后端签名上传、URL/assetId、查询与下载、带宽归属及单位、输入准备本地实现与生产采集的查证边界。

- 2026-11-12 ingest：更新生产压测大盘增强版查证入口，补上传无有效样本、Pod 网络去重与单位、限流/GC/重启/就绪口径，以及固定双区共享 ALB 的原生查询和回读验收；补新增资源图区域往返与页面验收证据，并保留上传带载及源端缺项的边界。

- 2026-11-12 ingest：记录 Magi2 全模态参考、双协议与公开契约的测试查证入口。

- 2026-11-12 ingest：记录 Magi2 双区实际配额只读入口、单组织档位使用边界和推理失败逐任务退费的查证方法。

- 2026-11-12 ingest：修正单组织低流量验证与系统容量的混用，记录五小时集中生成、100 QPS 峰值、独立场景预算和有状态长任务替身的查证入口。未发压。

- 2026-11-12 ingest：记录用户选定的生成突发与恢复节奏，区分恢复负载和业务常态，保留峰值存量查询并按终态、队列及扣退账本判定恢复。未发压。

- 2026-11-12 ingest：记录香港 Dev 同口径 100 组织复压证据入口和派发积压、入口受理双层查证。

- 2026-11-12 ingest：记录 Magi2 双区压测脚本、默认零网络计划、持久化意图与未知受理防重、存量续查及真实遥测和账本核对入口；本轮仅本地准备，未发压。

- 2026-11-12 ingest：记录 Magi2 执行前只读补齐入口，区分模型配置与源码预算、实际 OUT、用户指定组织和消费预算，补充合成小图与源端遥测时效边界；未发压。

- 2026-11-13 ingest：记录 EVOLVE 参考 Duet 的独立交互 Demo、会话范围及模拟验证回报的浏览器验证入口。

- 2026-11-13 ingest：补 EVOLVE 右侧按需工作区的具体形态、对话联动和保留阅读位置的演示及验证入口。
- 2026-11-13 ingest：澄清 EVOLVE 右侧按需展示问题，记录 Duet/Codex 官方参考边界、按协作对象展开与保持阅读焦点的待评审建议。
- 2026-11-13 ingest：记录用户要求 EVOLVE 右侧承载灵活产物，将场景映射降为示例，并补通用呈现、引用、更新及焦点规则的待评审建议。

- 2026-11-13：核查 API 双区压测输入准备，补素材实物、逐图 prompt 消费与生产资产/查询池的证据分层及状态报告指针；本次未发业务请求或执行清理。

- 2026-11-13 ingest：记录 EVOLVE 灵活产物工作区独立 Demo，包含同一对话内多产物生成、修改、切换、找回，以及版本和后台焦点的浏览器验证边界。

- 2026-11-13 ingest：新增 Magi2 素材契约独立入口，记录公开网页/schema/源码交叉校验、上传与 URL 约束区分、提示词本地分层和 image/prompt/hash/source 冻结的查证方法；仅存报告和原件指针，本轮未发业务请求或发压。

- 2026-11-13 ingest：完成 API 双区压测离线图文包、逐 case 配对与配置冻结；补全解码、乱序回执、GET 续查和零网络验证入口，生产身份、资产、预算与遥测保持待补。

- 2026-11-13 ingest：新增 2026-11-14 双区生产开跑准备表指针，明确真实遥测生产者、种子映射、查询池及实速演练缺口，并校正阶段准入与成功请求分位数门控的文档边界。

- 2026-11-13 ingest：补双区多组织准备与成本控制决定入口，区分实际身份和本地槽位，记录一用户一组织及退役批量 GET 的副作用查证；用户不设客户端金额上限，平台余额、非金额保护与正式账务仍分别核验，未发压。

- 2026-11-13 ingest：用户进一步授权生产数据初始化测试主体并要求配套清理；补 API-only 三表、原生 ID/Key、Pod 临时凭据持久化、软注销与带载清理边界，以及多组织图文相位查证指针，实际创建与清理状态沿工作区回执核对。
- 2026-11-13 ingest：生产准备工具独立复核补充公共属性/角色覆盖、MySQL DATETIME 到显式 UTC 回执、identity_email 参与原生注销绑定预览的查证指针；离线通过与真实 canary 验收继续分开。

- 2026-11-14 ingest：记录 VidMuse 线上 UI 全量回归中验证码业务码、备用会话与空提示词网络断言的查证入口。

- 2026-11-14 ingest：记录用户认可 EVOLVE 灵活产物工作区方向，交付结合本地源码的完整方案指针；明确 Agent 展示建议与宿主仲裁、产物版本更新、主对话/任务关系及当前 AgentSession 和冻结资产边界，未修改业务代码。
- 2026-11-14 ingest: 补 API 平台双区生产建号、主节点路由、受控凭据保管、原生白名单及赠额清理边界的证据指针。

- 2026-11-14 ingest：记录 API 平台双区独立发压 Pod、持久化与调度自检、成功延迟连续门控、人工命令回执及生产未就绪边界的查证入口。
- 2026-11-14 ingest：记录 EVOLVE 获授权本地前端首版，对话与按需产物、精确版本引用、原生编辑器衔接及真实 UI 验证；保留跨任务主对话与自然 Agent 闭环尚未实施/验收的边界。

- 2026-11-14 — 录入发压脚本离线反例审查入口：UNKNOWN上传、业务失败率、阶段尾部统计、Key绑定、查询恢复及原始扣款唯一性；当前结论沿工作区审查报告核实，未发压。

- 2026-11-14：录入生产素材准备的失败受理与暂存删除权限查证方法，更新发压器最终就绪核验指针。

- 2026-11-14：补充发压器逐窗口漏发、批量持久化与 cgroup 文件缓存/工作集门控查证方法。

- 2026-11-14 ingest：新增 API 视频参数文档与现有压测覆盖的对照指针，记录跨文档契约冲突、固定规格基准与多模态专项分层、媒体资源及产物/清理验收边界；本轮未发压。
- 2026-11-14：补充 NAS 容量与同步延迟、PV 空闲状态与云账号资源、Kubernetes 权限与云盘购买条件的区分及候选计划查证入口。
- 2026-11-14：记录用户质疑发压时序与新增存储必要性后的复核原则：先审查日志/调度耦合，区分发压质量与业务保护，冻结新标准后原资源复测；保留旧失败报告和未执行存储候选。

- 2026-11-14 ingest：按用户纠正收窄生产压测为现有档位的双协议生成/查询 QPS，移除参数、多模态和成片规格专项前置；保留有效受理、终态积压及既有清理边界，更新工作区方案指针。

- 2026-11-14 ingest：记录开放平台多媒体上传、参考引用的阈值素材与功能验收入口。
- 2026-11-14：补 API 生产发压器人工逐档、提前持久化与后台有界日志、查询预算恢复及失败原件保全的入口；具体自检结果沿工作区记录，未发生产压力。

- 2026-11-14：记录美国生产 Magi2 双协议的任务受理、下游规格拒绝与派发回查方法。

- 2026-11-14：记录国内方舟生成准入的实名校验、403 回执与原生 V2 派发对照。

- 2026-11-14：补生产看板v2与方舟v3双协议统计、实际URI与成功码、查询比例独立及原ID保存回读的知识入口；未通过发压制造指标样本。

- 2026-11-14 ingest：新增 Sand.ai 双区原生/Ark 冒烟查证指针；记录权限错误定位、跨接口查询和成片时长/音轨验收方法。

- 2026-11-14：补发压器镜像、代码包与私有执行配置的分层核验；模型切换保留旧证据、重核准入和契约，配置哈希与只读校验不代表启动或生产就绪。

- 2026-11-14：补多媒体压测素材、10图3视频3音频组合与离线请求入口，区分逐槽/累计时长、预上传字节和创建带宽；补临时遥测源在Pod重建与IP复用后的角色/Jar、真实HTTP窗口和有效期核验，不以准备或新鲜空文件宣称生产就绪。
- 2026-11-14：补多媒体上传的配置来源核对、输入资格与审核状态区分、失败请求只读对账和不可变计划承接；保留当前实现及现场回执指针，不复制动态库存或宣称已发压。

- 2026-11-14 ingest：补充 Magi-2-1114 双协议生产参数边界、素材上传及下游终态查证入口。
- 2026-11-14：补502已受理资产的唯一候选、同Key和完整对象hash对账、保留原UNKNOWN的幂等追加恢复；明确OpenAPI userId=0资产清理与空fixture注销的边界及完整引用扫描要求。

- 2026-11-14 ingest：补充 Athena 模型队列、单任务终态与逐任务扣退款的交叉取证。
- 2026-11-14：补两区临时遥测的角色/IP复用核验与部分apply失败后的读回和窄续办；采集器健康、业务门控及旧运行排空分开验收，动态证据保留工作区指针。
- 2026-11-14：补全量对象hash只读探针的私有结果、真实退出标志及分段回传，区分读取进度与完整证明；连接失败先恢复既有结果，保留原失败和真实证据时效。

- 2026-11-14 ingest：补完整多媒体组合双协议功能冒烟、独立素材归属及持久化清理取证入口。

- 2026-11-14 ingest：补生产验收期间文档版本漂移、实际路由及 Ark 查询字段复核。

- 2026-11-14：录入美西压测 networkError 归因经验：固定版本与前缀、无响应头/10秒连接计时候选、独立查询流量和CPU/HPA证据、503分支与未知POST不重试；具体数字保留工作区调查指针。

- 2026-11-14：录入上海 inline 压测接线的验收分层和 Ready Pod 动态采集经验；实际部署/认证/健康与未完成生成准入均回查工作区证据，保留客户业务保护。

- 2026-11-14 ingest: 记录上海停压后连接池 CPU 空转的证据入口、嵌套 JAR 核验和双协议单档入口边界；现场状态留在私有回执。

- 2026-11-14：补 inline 大档实际发压 OOM 的内存计量与中断台账经验，明确历史年龄豁免须有本轮授权及冻结名单，具体结果保留审计指针。

- 2026-11-14：补20MB完整正文组合、按背压分块避免整份复制、并发预算与容器扩容的验证边界；实际Pod、内存和回环结果只存审计指针。

- 2026-11-14 ingest: 补上海失败发压器的原卷恢复、旧未知受理锁归档、精确年龄豁免和错误率跨分支核验；新规则不追溯改判已停止批次。
- 2026-11-14：补充上海 inline 临时采集在滚动更新/HPA 下的基线持久化、真实窗口等待与零发压启动恢复边界；现场证据见对应审计入口。

- 2026-11-15 ingest：录入上海十图URL压测503的HTTP/2注册连接查证方法；保留Broken pipe/REFUSED_STREAM Trace与固定源码指针，区分已确认故障位置、客户端恢复缺口和未证实的ALB触发条件。

- 2026-11-16 ingest：补双区 V1 Assets 上传专项的契约回查、完整 multipart 尺寸、素材矩阵、离线验证与运行入口。

- 2026-11-16 ingest：记录国内方舟 SDK 路由的同任务对照、网关与业务回执区别、SDK 默认 null 及查询 Unix 秒值校验；具体回执留在工作区。

- 2026-11-16 ingest：按用户指定飞书附件更正 V1 独立上传验收来源，记录公开页差异、双字节阈值构造与流式验证。

- 2026-11-16 ingest：补双区生产 V1 冒烟回执入口和上限内外对照判定，区分媒体校验、大小拒绝与未知受理。

- 2026-11-16 ingest：补上海 Ark 应用与 ALB 路由切换、同任务生产归因、MySQL 会话及 JDBC 时间偏移复现，详细证据留在工作区。

- 2026-11-16 ingest：补上海 Ark 新路由切换后的新建任务查证入口，记录按模型组合复核分辨率及按新任务读回验证时间戳的方法。

- 2026-11-16：ingest API生产压测观察值与推荐容量分界；更新既有飞书方案/报告的历史证据指针，保留失败与模板，区分手动单档建议、入口表现和持续成功交付验收。

- 2026-11-16 ingest：补 Ark 省略分辨率的服务端默认值及纯文本单变量对照，指向模型校验和实际回执。

- 2026-11-16 ingest：按用户反馈补生产压测文档简版展示原则；正文仅保留关键实测、推荐值与下一步，逐轮数据、故障细节、阈值及旧模板移至附件并保留证据。

- 2026-11-16 ingest：补 Ark SDK 540p 纯文本生成的生产回执指针和成片宽高核验。

- 2026-11-16 ingest：补 V1 双区第二轮大文件边界、附件哈希比对、客户端超时与成功资产复核方法。

- 2026-11-16 ingest：补国内 V1 Assets 基础格式冒烟全覆盖的续跑入口，保留原回执并核对完整分母。

- 2026-11-16 ingest：补双区 v2 和方舟的参数合同验收及逐例回执指针，记录接单、终态、成片与签名时钟的查证边界。

- 2026-11-16 ingest：补双区生成参数的 Zeus、Athena 和工作器跨层取证方法及水印样本指针。

- 2026-11-16 ingest：录入上海 V1 素材注册 HTTP/1.1 EOF、两区路由查证、海报错误映射和精确资产回查方法。

- 2026-11-16 ingest：补国内 V2 裸 URL 单笔实测和模型输入角色错误判定指针。

- 2026-11-16 ingest：补方舟画幅约分与公开枚举的回查边界，收录双区修复回归清单指针。

- 2026-11-16 ingest：补美国 V1 WAV 时长上限回执与错误码映射查证入口。

- 2026-11-16 ingest：收录美国生产单段视频及三段音视频累计边界回执，补音频累计阈值偏差的日志定位入口。

- 2026-11-16 ingest：补美国生产三段音频 15 秒累计边界和等号复测的真实回执指针。

- 2026-11-16 ingest：核实 Athena 音视频共享累计阈值源自 Seedance 兜底校验及 Magi-2 对齐时的沿用决定，补提交和代码行指针。

- 2026-11-16 ingest：补国内推理长耗时成功的逐阶段取证，以及美国音频累计阈值修复后的复测入口。

- 2026-11-16 ingest：补美国生产累计 30.01 秒在第三段被 Athena 拒绝的回执和日志入口。

- 2026-11-16 ingest：补国内生产参考音频累计 30 秒触线与 30.01 秒超限的复测证据入口。

- 2026-11-16 ingest：补中美生产三段视频累计 15 秒和 15.04 秒回归的请求、终态及 Athena 预处理取证入口。

- 2026-11-16 ingest：登记双区六种画幅生产复验、实际显示比例与像素规格的独立断言和推理作业取证方法。

## [2026-11-16] ingest | 登记开放平台 Magi 模型费率、推理步数、区域换算和历史任务账本的查证入口。

- 2026-11-16 ingest：记录生产测试组织权限退役与业务清理分界、配额先恢复、完整身份预览、逐动作来源与时效校验、未知读回及保留对象零写；仅保留工作区证据指针。

- 2026-11-16 ingest：登记方舟默认 1080p、新旧任务 UTC、请求时长回查及原故障格式的双区生产复验入口。

- 2026-11-16 ingest：补直接删除组织主记录导致后台余额/流水查询和退款组织锁失败的完整源码链路；区分本地迁移与生产真实外键，保留独立物理清理的核验边界。

- 2026-11-16 ingest：登记火山方舟 Seedance 2.0 与 2.5 音频开关、参考视频和分辨率的官方计费查证入口。

- 2026-11-16 ingest：补充 Seedance 1.5 Pro 历史有声与无声计价和中国站方舟 API 下线公告。

- 2026-11-16 ingest：补充 Seedance 1.0 系列音频能力、Pro／Pro Fast 计价和 Lite／Pro 下线批次查证入口。

- 2026-11-16 ingest：补开放平台预扣事务、FAILED 与 PENDING 退款恢复边界和当前版本查证指针。

- 2026-11-16 ingest：补 Zeus 生产管理后台按任务查询退款结算的入口及中美视频超限的退款回执。

- 2026-11-16 ingest：补 Athena 取消接口、Zeus Canceled 终态及退款 NONE 的逐任务关联。

- 2026-11-16 ingest：补双区生产退款按创建时间和终态分页核对、区分 NONE 与已尝试失败的方法。

- 2026-11-16 ingest：补任务扣费和退款流水的关联口径、旧回写与退款认领的定位方法。

- 2026-11-16 ingest：记录两区 V1 Assets 上传速率分档、大文件单请求和本机发压漏发证据入口。

- 2026-11-16 ingest：补执行 Fail 后核对派发状态、Redis 占位、Athena 作业和结算的生产验证方式。

- 2026-11-16 ingest：记录美西 V1 Assets 502 与 OpenAPI 滚动发布的时间关联、旧 Pod 停止证据及单请求归因边界。

- 2026-11-16 ingest：补并发占位双向核对及退款 NONE 补认领与重试的差异。

- 2026-11-16 ingest：补双区 V1 Assets 大视频上传的公网 ALB/EIP 现查入口及完整请求体带宽核算。

- 2026-11-16 ingest：补中美生产 90 MB 上传短时 5 QPS 的回执入口、排空吞吐与不同发压端口径。

- 2026-11-16 ingest：补 90 MB 五分钟目标档的在途停发验收、排空口径和同区路径实测证据入口。

- 2026-11-16 ingest：补 inline 路由/指标 URI 联合验证、ALB 503 与零任务不能单独解除 UNKNOWN、精确 14 条历史年龄豁免和临时 RPM 恢复独立回读；动态复测结果只留报告指针。

- 2026-11-16 ingest：补固定旧 UNKNOWN 在独立新 run 前置中的精确授权豁免；保留原未知、不重发且不放宽新请求保护，具体授权只留审计指针。

- 2026-11-16 ingest：补 fake 受理与真实推理容量分界、客户端在途名额和终态观察滞后的核对方法；固定本轮 task IDs 只读对账，结果仅留报告指针。

- 2026-11-16 ingest：补上海 90 MB 三分钟上传、发压端 TCP 缓冲内存与共享入口监控的查证入口。

- 2026-11-16 ingest：补单档总任务预算、组织配额与预准备上限联合核对，以及固定 GET 采样和客户端轮询滞后的边界；动态结果只留报告指针。

- 2026-11-16 ingest：补大正文带宽与发压节点能力、HTTP并发/建连超时分界、短突发监控与filter计时范围；容量瓶颈和逐请求归因分开，UNKNOWN保留，动态数据只留诊断指针。

- 2026-11-16 ingest：补 API 平台上海与美国 ERROR 日志告警查证入口，记录日志来源、文件去重和通知回读方法。

- 2026-11-16 ingest：追加 API 平台日志告警运维群的核对与共用策略双渠道回读入口。

- 2026-11-16 ingest：记录海外 Playground 模型目录返回 200 后的 Schema 转换异常，补部署构建、逐项复现和比例约束源码入口。

- 2026-11-16 ingest：补国内生产 Magi-2 原生全链路验收入口，保留参数契约分层、原任务和成片的查证指针。

- 2026-11-16 ingest：补 Magi-2 原生纯文本受理后提交 422 的取证方法，记录派发 Trace、保存选项和 Athena 部署校验的回查入口。

- 2026-11-16 ingest：补国内 Magi-2 两个模型变体的管理台回查入口，记录参考增强类型残留下的提交校验与配置复核方法。

- 2026-11-16 ingest：补国内 Magi-2 正向参数验收，记录新制合成素材哈希、分辨率与画幅组合和同参水印对照的取证入口。

- 2026-11-16 ingest：补开放平台素材查询 HTTP 429 计入 SLS ERROR 的取证方法及异常、HTTP 状态与告警回查入口。

- 2026-11-17 ingest：补开放平台在 ERROR 告警之外核对 WARN、INFO 请求拒绝与 ALB 访问日志的方法。

- 2026-11-17 ingest：补双区临时素材清理的 OSS 403 与 Athena HTTP 200 查证，以及按请求 ID 核对美国 V2 测试负例。

- 2026-11-17 ingest：补 Magi-2 国内失败比例与关闭音频用例的请求及成片查证入口。

- 2026-11-17 ingest：补 Magi-2 调整纯文本任务类型后的方舟与 v2 双接口复验证据入口。

- 2026-11-17 ingest：补双区异步任务失败终态的 INFO 日志与按任务 ID 对账的方法。

- 2026-11-17 ingest：补国内 Magi-2 v2 与方舟推理执行失败的 worker 取证入口。

- 2026-11-17 ingest：补 Magi-2 国内生产审核 worker 字段兼容和失败状态写回排障入口。

- 2026-11-17 ingest：补合并时间窗内上传暂存对象删除与内联素材清理事件的查证。

- 2026-11-17 ingest：记录 Magi-2 单次请求 PE 开关的 Zeus 选项快照和 Athena 参考素材派发核验入口。

- 2026-11-17 ingest：核对国内 Magi-2 失败根因，更正文生 I2FV 的漏清裁剪参数诊断，补 Athena API 与后处理独立发布的镜像对照。

- 2026-11-17：记录火山方舟 Seedance 2.5 提示词改写与生成 API 参数的查证入口。

- 2026-11-17 ingest：补暂存删除 WARN 的应用时间、SLS 收录时间和整数 Unix 秒查询参数验证。

- 2026-11-17 ingest：补上海 Ark inline 压测的 Reference PE 实体 ID 校验与逐请求归属查证方法。

- 2026-11-17 ingest：补上海控制台关闭 PE 时保留 gaga4r2v 类型的 422、生产日志和部署版本离线校验入口。

- 2026-11-17 ingest：补国内方舟文档发布与 Zeus 查询时长语义核对入口。

- 2026-11-17 ingest：补 Magi-2 推理工作器关停后任务仍显示运行中的查证入口，按工作器和推理请求定位最后去噪进度及接续情况。

- 2026-11-17 ingest：补 VidMuse CN 生产自由画布失败的应用 SLS 入口与请求关联方法。

- 2026-11-17 ingest：补 CN beta 预发布的日志归属、Sand AI Open 提交回执和生成终态的查证入口。

- 2026-11-17：补充 VidMuse Monitoring MCP 生产 GitHub App、安装 ID 与代码白名单的只读核对入口。

- 2026-11-17：补充 Monitoring 与 Maxwell GitHub OpenAPI 复用同一安装时的权限边界。

- 2026-11-17：补充 Monitor GitHub App 实际安装仓库的只读回读流程。

- 2026-11-17 ingest：补 Playground 成功后无法播放的前端提示和源站、结果签名查证入口。

- 2026-11-18：记录登录验证码测试通道的身份隔离、并发重试和会话失效验收方法。

- 2026-11-18：补充共享登录测试通道的多业务接入契约与跨项目验收。

- 2026-11-18：记录 VidMuse Playground OSS 的部署配置链路和凭证只读查证方法。

- 2026-11-18：记录 EVOLVE 本地 Duet 首屏收敛、显式首消息与重试隔离、历史和产物响应式验证边界。

- 2026-11-18：补 EVOLVE 参考 Claude 的暖灰背景、输入聚拢与局部主题层次验证。

- 2026-11-18：补充 Sisyphus OSS 凭证更新、发布来源同步和进程加载的核验入口。

- 2026-11-18：纠正 EVOLVE 背景参考为 Claude Duet 氛围，记录演示开场与实际阅读面的区别及路由隔离验证。

- 2026-11-18 ingest：补 VidMuse Dev 模型请求到开放平台与 Athena 的审核查证入口，记录工作器窄窗和提示词分段索引的读法。

- 2026-11-18：收敛 EVOLVE 视觉为 Maxwell 原有 token 与同色系层次，明确替代独立紫杏配色，附浅深色继承验证。

- 2026-11-18 ingest：补方舟生成受理后的参考视频素材校验回查，核对探测容器与后缀、单段真实时长及失败输入序号。

- 2026-11-18 ingest：补参考视频 `ftyp` 与 QuickTime 用户元数据冲突的生产回查和临时副本复现。

- 2026-11-18 ingest：补开放平台按组织对齐 Athena 分发等待、实际推理和端到端交付时长的日志入口。

- 2026-11-18 ingest：补按同一 Athena worker 池的并行计数和逐 Pod 接力事件验证执行槽位占用。

- 2026-11-18 ingest：补上海 Athena H200 共享池按 Job、调用项目和真实业务组织查证来源的回查入口。

- 2026-11-18 ingest：补 VidMuse 画布提交回执未知的 AION 文案归属及开放平台建单核验入口。

- 2026-11-18 ingest：补 Magi-2 参考视频单段与累计边界用例、Zeus 同步拦截和下游部署查证入口。

- 2026-11-18 ingest：补开放平台双区 HTTP 503 的应用与入口证据校验、按域名统计及素材下载查证。

- 2026-11-18 ingest：补参考视频 30 秒边界的生产终态取证与成片音轨复核入口。

- 2026-11-18 ingest：补 VidMuse 画布节点与 RTC task 唯一匹配、香港预发布 OpenAPI 503 及建单边界查证。

- 2026-11-18 ingest：补 OpenAPI 素材下载超时、Athena 注册与生成提交三层重试策略的源码入口。

- 2026-11-18 ingest：补 EVOLVE 聊天后布局研究、Duet/Codex 参考证据边界，以及工作/资料索引与内容查看器的区分。

- 2026-11-18 ingest：登记 `$vidmuse-task-lineage`，供 VidMuse Thread 任务跨环境关联开放平台生成 ID 与 Athena Job ID。

- 2026-11-18 ingest：记录 EVOLVE 授权本地协作布局改造、工作/资料按需入口、草稿切换与窄屏验证；保留未执行 Agent 闭环的边界。

- 2026-11-18 ingest：补 Athena #834 的生产预处理发布及原始冲突素材和三组对照复测证据。

- 2026-11-18 ingest：补 EVOLVE Benchmark 产物内编辑、按版本隔离与两份真实产物切换验证。

- 2026-11-18 ingest：记录 EVOLVE 方案正文原位编辑、对话续接、本机命名与正式保存接口的确认边界。

- 2026-11-19：记录国内生产在线体验的账号归属、模型能力和按任务回读用量流程。

- 2026-11-19：补充国内生产切换生成批次时的浏览器执行停止确认与重复任务防护。

- 2026-11-19 ingest：补 Beta CN 的 Reference PE 引用校验失败、Athena 预处理终态和 Celery 执行回执的取证方法。

- 2026-11-19 ingest：补充在线体验 HTTP 计量与低样本看板回读方法。

- 2026-11-19 ingest：补阿里云成片拒绝按 DataId 回查具体命中标签、抽帧时间和语音风险的入口。

- 2026-11-19 ingest：补充按有效组织并发、任务前序终态和 Athena worker 回执核查两段排队的流程。

- 2026-11-19 ingest：补充在线体验提示词增强的请求覆盖与 Athena 前处理回读。

- 2026-11-19 ingest：补充 Ark 入口不接收 PE 覆盖值时的生产配置变更查证方法。

- 2026-11-19 ingest：补充按创建路由和 orgId 分别核对已创建任务与失败请求的方法。

- 2026-11-19 ingest：补 VidMuse Regional 文本审核分段、素材占位符换算和供应商回执核验。

- 2026-11-19 ingest：补 VidMuse 对比生成的 RTC 分组、模型回执和工作流失败回写取证。

- 2026-11-19 ingest：补 AION 提交前 Green 文本审核、分段及 Request ID 回查。

- 2026-11-19 ingest：补 Green 文本审核原回执的命中词、位置与送审文本拼接。

- 2026-11-19 ingest：补 VidMuse 对比生成预扣连接失败时的模型回执、上游建单与账务核验。

- 2026-11-19 ingest：补 OpenAPI 创建 RPM、组织派发并发与 Athena worker 执行并发的分层核对，以及完整请求回执聚合和任务时间线取证入口。

- 2026-11-19 ingest：补充 Athena Job 查询 QPS 通过访问日志匿名指纹、重复查询周期和 Zeus 实际版本查证的流程。

- 2026-11-19 ingest：补充 Athena 项目鉴权和 Zeus 派发键指纹的组织归属核对入口。

- 2026-11-19 ingest：记录 Magi-2 与 Seedance 多素材提示词引用、Zeus 透传及成片验证入口。

- 2026-11-19 ingest：补充方舟 Python SDK 分包与 Sand.ai 双图创建和查询的模拟验证入口。

- 2026-11-20 ingest：补国内方舟七张 HTTPS 图的独立回读、引用映射与成片验证，以及音视频编号的文档入口。

- 2026-11-20 ingest：补 Athena 无审核 Request ID 时按精确分段、服务和时间匹配阿里云原回执。

- 2026-11-20 ingest：记录美国 Platform 邮箱登录验证码 F002 与按 Pod 回查原始日志的方法。

- 2026-11-20 ingest：补充 Playground 的 seed 从线上请求组装到已受理任务详情的只读核验入口。

- 2026-11-20 ingest：补充 Athena 多回执对应及阿里云命中词与送审正文的核对方法。

- 2026-11-20 ingest：记录开放平台双区审核失败全量取数及 Green 原回执关联边界。

- 2026-11-20 ingest：补香港国内预发 OpenAPI 下载超时的日志入口、应用时间及双文件请求去重。

- 2026-11-20 ingest：补充审核窗口内重复分段回执去歧义与平台建单 Request ID 取数。

- 2026-11-20 ingest：补新加坡 VidMuse 预发与上海 Beta 的日志入口、OpenAPI 超时关联及覆盖验证。

- 2026-11-20 ingest：补开放平台输入审核通过的对照样本及提示词增强前后的版本核验。

- 2026-11-20 ingest：补四站点审核失败同窗核对、原始 Prompt 授权回读和同步图片回执关联。

- 2026-11-20 ingest：补跨环境按 Athena Pod、发布镜像及 Green 标签判定核对文本审核配置的方法。

- 2026-11-20 ingest：记录 VidMuse Magi-2 抽卡与 CLI 到 OpenAPI、Athena 的关联入口及查询提案。

- 2026-11-20 ingest：记录飞书文档表格内嵌视频的上传、定点移动与部分成功回查。

- 2026-11-20 ingest：补飞书原表追加用例和新单元格锚点的回读流程。

- 2026-11-20 ingest：补开放平台双区创建批次的 E2E、排队与推理分段查证，以及美西终态按任务 ID 回查。

- 2026-11-20 ingest：记录 VidMuse 双候选审核中跨自然词边界命中的原句回查方法。

- 2026-11-20 ingest：补看板单点分位数与逐任务样本对照，核对从创建请求到公开结果的分段时间边界。

- 2026-11-20 ingest：补现有大盘一分钟查询窗口的实测覆盖与自然分钟完片聚合的口径。

- 2026-11-20 ingest：补 CMS 原生 Logstore SQL、上海与美西日志字段差异及逐分钟精确分位数对账。

- 2026-11-20 ingest：补逐分钟完片表格的生产配置回读、等待实际数据行和本地构建保留方式。

- 2026-11-20 ingest：记录平台派发等待的首次确认事件、与 Athena worker 排队的边界和看板入口。

- 2026-11-20 ingest：补 Athena 参考提示词增强后派发失败与 VidFlow 终态重试的核对方法。

- 2026-11-20 ingest：记录开放平台管理台任务 CSV 与视频视图的提示词边界，以及原始内容读取和全量导出对账方法。

- 2026-11-20 ingest：记录 PE 滚动发布的生产审计、执行时间和组织任务统计口径。

- 2026-11-20 ingest：补开放平台方舟兼容的双区对外调用、SDK 透传和鉴权查证入口。

- 2026-11-20 ingest：补多镜头请求的时长、分镜素材绑定与外链媒体预检。

- 2026-11-20 ingest：记录品牌短片的官网素材校验、图像分工及重生成用量回读。

- 2026-11-21 ingest：记录单图产品视频的刚性主体、匹配剪辑及成片验收。

- 2026-11-21 ingest：补品牌短片独立机位生成、切点及穿屏连续帧的后期验证方法。

- 2026-11-21 ingest：补 OpenAPI 输入参考音频原件、审核槽位和 Green 语音回执核对方法。

- 2026-11-21 ingest：补审核工作簿音频附件的离线试听和浏览器播放验证。

- 2026-11-21 ingest：记录飞书项目发布组合的原生版本关联、类型筛选及回读方法。

- 2026-11-21 ingest：补发布组合的流程模板保存、既有实例升级和节点状态回读方法。

- 2026-11-21 ingest：记录 Musi SSE 仅有心跳时的 AION 收件鉴权和 ACS JWT 续期审计查证。

- 2026-11-21 ingest：补 Musi 后续定时运行的 SSE 队列满回执。

- 2026-11-21 ingest：补充 Magi-2 历史模型标识、原始素材分类和短期下载链接的导出查证方法。

- 2026-11-21 ingest：补飞书电子表格的单元格原图写入、素材关联错误及验收方法。

- 2026-11-21 ingest：补任务详情签名下载地址和客户提交图片 URL 的来源区分。

- 2026-11-21 ingest：补 OpenAPI 请求与 Trace 的素材导入路径区分及原始 URL 留存核对方法。

- 2026-11-21 ingest：补 Zeus PR #518 生成输入门槛、单请求覆盖和 staging 测试数据查证入口。

- 2026-11-21 ingest：补 PR #518 分轮验证，核对前置字节门槛和总项数校验顺序。

- 2026-11-21 ingest：补 PR #518 海外 staging 的 ACK 重新部署、关闭态安全探针与 MP4 编辑列表边界。

- 2026-11-21 ingest：补 Zeus #519 / Athena #819 的真实 Magi-2 音轨对照及成片查证。

- 2026-11-21 ingest：补方舟兼容双区路由恢复、字段阈值与音轨回读查证方法。

- 2026-11-21 ingest：补国内生产方舟无声反馈的去音轨后处理、逐角色部署及媒体取证入口。

- 2026-11-21 ingest：补开放平台 Worker 接单后等待 GPU 的生产查证入口与计时边界。

- 2026-11-21 ingest：补充开放平台双区创建回执、派发与终态对账及跨日去重统计入口。

- 2026-11-22 ingest：记录开放平台组织赠送余额及生产余额批次、流水回查入口。

- 2026-11-22 ingest：补开放平台参考素材限制的双区生产部署回执及公开 Schema 回读边界。

- 2026-11-22 ingest：补开放平台模型变体、成片规格与环境参考素材阈值的配置边界。

- 2026-11-22 ingest：补 Athena 参考素材提示词增强的独立数量校验及 Zeus 调整前的核对入口。

- 2026-11-22 ingest：补 Athena 参考 PE 数量校验的历史来源、关闭增强行为及离线复验方法。

- 2026-11-22 ingest：补开放平台提示词增强、Worker 等待与 GPU 降噪长尾的生产查证入口。

- 2026-11-22 ingest：补开放平台同一 Worker 上前单解码、后单开跑及产物交接重叠的取证入口。

- 2026-11-22 ingest：补 Athena #850、双区线上数量阈值及实际生产作业的参考增强和成片查证入口。

- 2026-11-22 ingest：补开放平台纯推理耗时聚合的预热排除、精确起止回查与分位数口径。

- 2026-11-22 ingest：补组织赠额后发生出账时，按原入账流水与后续出账核对差额。

- 2026-11-23 ingest：补开放平台五日生成延迟、Athena 建单索引补查与模型阶段时区校准。

- 2026-11-23 ingest：补开放平台机器和素材分层、实际输出片长与 VAE 编码计时标记的回查方式。

- 2026-11-23 ingest：补 Reference PE 尝试与模型服务内部出站路由的查证入口。

- 2026-11-23：记录 Inference 并发资源看板及 Prometheus 查询、派发口径、主库索引计划的核对入口。

- 2026-11-23：补充 Inference 06 并发快照、等待计时覆盖及分阶段总览回查入口。

- 2026-11-23 ingest：补产物水印和审核并行计时，以及 Worker 自报时长和事件时间的对照。

- 2026-11-23：按确认的 E2E 口径修正 Inference 06，记录滚动最大值和同批阶段均值瀑布的边界。

- 2026-11-23：记录 06 实时阶段表、单行摘要与输出审核主键点查边界。

- 2026-11-23：记录 06 底部 Zeus 状态计时、滚动 P95 及执行阶段结束边界。

- 2026-11-23：补充 06 的全链路实时阶段抽查、跨系统关联与后处理接入条件。

- 2026-11-23：记录 06 的实时瀑布、SLS 跨日志库查询实测和组织归属入口。

- 2026-11-23：补充开放平台批量开白与赠额的清单定位、组织去重和原流水回查。

- 2026-11-23：补充 06 的阶段顺序、耗时排行和 Worker 两个起跑边界。

- 2026-11-23：记录 06 的 Worker 等 GPU 长尾复核、两层排队名称和趋势位置。

- 2026-11-23 ingest：补分段文本风险与 Athena 整单拒绝原因的匹配方法、动作语境误判查证入口。

- 2026-11-23：记录实际并发无快照的版本切换根因，以及共用推理池、地区与组织筛选口径。

- 2026-11-23 ingest：补员工审核回执查询的中央授权、区域单 scope 委托和跨任务验证入口。

- 2026-11-23：记录 06 组织筛选作用域、海外入口和精确并发快照 PR。

- 2026-11-23：记录 06 平台非终态并发的复用方案、美西 SLS 挂载及只读授权入口。

- 2026-11-23：复核 Zeus 并发采集开关、共享采集线程和预计并发失效边界。

- 2026-11-23 ingest：补员工审核回执入口选址时的 InternalPortal 飞书开户和默认权限复核。

- 2026-11-23 ingest：补参考 MP4 的 Opus 音轨预校验、AAC 对照和方舟 400 请求 ID 查证。

- 2026-11-23：记录预计快照的独立执行器、限组织扫描及美西策略绑定缺口。

- 2026-11-23：复核 06 登录身份与 SLS 保存凭据的区别、现有 RAM 身份复用路径。

- 2026-11-23：用集中 SLS 详细日志探针确认 06 上海数据源实际 RAM 主体。

- 2026-11-23 ingest：补开放平台短窗口 503 排查，核验 Prometheus 样本覆盖与共享 ALB Host 归属。

- 2026-11-23：回读已有 RAM 主体的美西 SLS 策略，记录配置及密钥安全验证路径。

- 2026-11-23：美西 SLS 接入 06，验证地区和组织筛选及已受理创建阶段。

- 2026-11-23：核对美西任务的上海 Athena/Worker 血缘，恢复 06 海外成功任务 E2E。

- 2026-11-23：在 06 接入美西成功任务与上海 Athena/Worker 的实时分阶段耗时。

- 2026-11-23：补记 Magi-2 输出实测与 Ark 整数秒截断的分层查证。

- 2026-11-23 ingest：记录开放平台错赠批次的定向冲销、同事务校验和余额回读。

- 2026-11-24 ingest：补记 Ark 成片像素短边、生成计费档位和调用方单价异常的查证方法。

- 2026-11-24：复核 06 海外高量场景，修复超限静默空白并显示实际阶段统计时段。

- 2026-11-24：按用户要求停止美西至上海 SLS 投递，查证区域内指标和 Job 时间线替代入口。

- 2026-11-24：验证现有 SLS 只读关联读取海外六小时阶段趋势，并记录分桶、组织和样本校验。

- 2026-11-24：用国内已部署版本和 Prometheus 核对预计并发取整、有效账号条件及组织归因边界。

- 2026-11-24：发布 Grafana 06 分阶段 P95 趋势，回读六小时窗口、组织筛选与国内数据。

- 2026-11-24：记录活跃配额滚动窗口和任务存在性索引的验证入口。

- 2026-11-24：优化 06 的上海 SLS 并行读取和 Worker 索引过滤，保留六小时及组织口径。

- 2026-11-24：沉淀单任务前处理长尾的提示词增强及同 Worker GPU 交接查证方法。

- 2026-11-24：沉淀按原始成片和供应商回执核对输出审核放行的流程。

- 2026-11-24：记录 Musi 队列满的原始流证据、海外实际镜像及 PA 恢复回补的验证入口。

- 2026-11-24：记录 Zeus #522 提示词码点 PE 路由的 staging 回读、Athena 关联与管理台授权边界。

- 2026-11-24：记录前处理音轨不支持与输入自定义词库拒绝的排障入口。

- 2026-11-24：补录 Zeus #522 加白后的国内 staging 三点边界实测和 Athena 类型日志的可见范围。

- 2026-11-24：记录 Beta 首页 MAGI-2 预填素材、对比候选数量和结果核验入口。

- 2026-11-24：记录 Green 逐帧人物标签、整体风险等级与 Athena 放行的核对入口。

- 2026-11-24：补充 Beta 首页示例生成的受理回执与重开回读方法。

- 2026-11-24：记录 Zeus #524 按 Qwen3-8B token 路由的 staging 验收和 Athena Worker 同 Pod 类型取证方法。

- 2026-11-24：记录国内 Ark 外链图协议异常 503 的精确 Trace 和 Grafana 只读查证路径。

- 2026-11-24：补充 Grafana 精确任务按扫描模式还原生命周期，以及 Worker 内等待和实际 GPU 开始时间的取证方法。

- 2026-11-24：记录独立参考音频时长校验及 Worker 原始异常的回查方法。

- 2026-11-24：补充参考视频独立音轨抽取与按采样数复现校验的查证。

- 2026-11-24：记录 VidMuse MAGI-2 专属积分包的 DEV 支付、积分批次及模型隔离验收入口。

- 2026-11-24：补充 VidMuse MAGI-2 开音频扣分预估和专属包资格失败回跳的 DEV 缺陷复核入口。

- 2026-11-24：在 06 看板补全局实际超售比并记录两地快照与共享池的复算口径。

- 2026-11-25：补双区首次终态失败分组、Athena 结构化审核 Job 搜索、完成回报 HTTP 200 与业务冲突的对照。

- 2026-11-25：记录参考图的 JPEG 扩展名与 MPO 解码判定差异，以及单图重新编码的验收入口。

- 2026-11-25：记录美国 Platform 会话查询缺表告警和按请求日志、SQL 异常及 Trace 回查的方法。

- 2026-11-25：补美国 Platform 01:59 电话告警再次触发的路由分布、应用栈和同镜像证据。

- 2026-11-25：记录美国 Platform 分享预览业务 404 命中 ErrorLogger 告警及按 Trace 核验请求状态的方法。

- 2026-11-25：记录 Inference 06 的双区活跃配额配置、逐区 Dispatcher 重启和全局超售比的快照验收。

- 2026-11-25：记录 06 对 Zeus 待派发、Athena 在途和共享池倍率的拆分口径。

- 2026-11-25：补上海 ACK 预后处理 Worker 硬绑定节点池的调度和手动扩容查证入口。

- 2026-11-25：补同一 ACK 节点池第二轮扩容回执及原 Pending Pod 的节点分布回查。

- 2026-11-25：记录 Athena 首尾帧准备积压、预处理扩容未调度和推理 Worker 接单窗口的复核方法，并补充预处理与后处理的节点池绑定及硬反亲和容量核算。

- 2026-11-25：新增开放平台组织任务量看板的双区日志取数、在途估算和分桶验收入口。

- 2026-11-25：补充组织任务量看板的名称与 ID 搜索、组织名称映射及双区验收入口。

- 2026-11-25：补充组织任务量看板的认证状态取数、所有者归属和双区查证入口。

- 2026-11-25：记录组织任务量看板的三项认证快照、成功率计算和展示验收。

- 2026-11-25：补充 Magi-2 单任务参考图已下发、正文占位符未转换和实际画幅的核对方法。

- 2026-11-25：记录开放平台生成扣费的余额批次排序、跨批扣减和双区部署查证入口。
## [2026-11-25] ingest | 补记开放平台双区任务 PE 开关占比的受理、派发与任务详情对账，以及创建时间边界复核。

- 2026-11-25：记录 OpenAPI 组织失败原因全量核对、审核决策和执行失败的查证路径。

- 2026-11-25：补充参考 PE 渲染空正文及输出已生成但引号转换失败的单任务查证方法。

- 2026-11-25：补充 Sisyphus 自动化使用 VidMuse Admin 的 REST 与号池 MCP 凭据入口、环境变量明文边界及 Runner Secret 投影查证。

- 2026-11-25：补充 AI UI 创建鉴权、运行时号池 MCP 开关，以及新注册模式的主线与部署核对入口。

- 2026-11-25：补充 Sisyphus 自动化三种凭据的有效期、单值轮换和签发入口。

- 2026-11-25：补充 Admin 服务 JWT 跨发版验签的核对入口与海外 Dev、Staging 部署引用验证边界。

- 2026-11-25：补充 Sisyphus GitHub Secret 保存、发布同步、Job 引用与旧 Admin 会话回查入口。

- 2026-11-25：补充开放平台按组织或关联用户逐单核对 PE 开关，以及建单前请求的覆盖边界。

- 2026-11-25：补充国内 Beta、国内正式、海外生产的 Admin 签发路由和号池 500 的鉴权对照方法。

- 2026-11-25：补充国内 Beta 号池列表 500 的邮箱域缺值和 MCP 迁移缺失两层查证。

- 2026-11-25：记录 Inference 06 E2E 趋势随时间范围缩短筛掉跨窗口慢任务的查证方法。

- 2026-11-25：记录 Inference 06 E2E 的 5 分钟完成分桶和 30 分钟滚动对照。

- 2026-11-25：补充 libtv 派发积压、实际 Redis 占槽和单组织派发吞吐的查证入口。

- 2026-11-25：补充 libtv 历史受理和派发对账，以及并发平台与派发吞吐两类积压的核对方法。

- 2026-11-25：补充从原始提示词关联 Athena、Zeus 任务及脱敏 Key 的查证入口。

- 2026-11-25：补充同文提示词按用户给定的建单时间窗与入口恢复归属的复核方法。

- 2026-11-25：记录海外组织配额饱和导致待派发，以及按底层快照采样秒重建任务归属的方法。

- 2026-11-25：记录 Sand.ai 海外组织在任务量和并发看板中的显示别名与核对方法。

- 2026-11-25：记录 06 短窗口 E2E 样本补齐、组织筛选与分阶段日志关联修复。

- 2026-11-25：记录国内和海外 Top 5 按组织 ID 映射已核实名称的维护入口。

- 2026-11-25：记录 Vidmuse 国内组织在 06 和 07 的显示别名。

- 2026-11-25：补充北京推理 Redis 消费断连、完成吞吐和带宽证据的回查方法。

- 2026-11-25：补充推理队列的 List 粒度、北京 Tair 主从拓扑及跨分片消费约束。

- 2026-11-25：补充推理 broker 单节点带宽封顶、流量归因和独立写主分流验收。

- 2026-11-25：补充双区共享 Athena 的在途压测口径、输入和执行模型查证入口。

- 2026-11-25：补充通过源项目和 Artifact UUID 回放原件 URL、核对派生槽及判断回源地域。

- 2026-11-25：补充双区测试组织实际在途、固定创建 QPS 的计量与受理未知，以及按原件存储地域冻结负载的查证入口。
- 2026-11-25：补充双区满账本预演的发压器漏发归因、创建意图持久化边界与回执入口。
- 2026-11-25：补充 Magi 充值组织白名单、所有者已验证邮箱域名的独立命中与发起端拒绝验收。[充值查证入口](domains/sandai-platform/refs/recharge-settlement-entrypoints.md)
- 2026-11-25：记录双区不对称启动与停发、worker 失联后的查询恢复演练，补充 URL 回放在目标组织导入资产的源码入口。
- 2026-11-25：补充 Athena 在途区间回算、缺失受理记录的覆盖标记和固定创建 QPS 尾部时隙的核对方法。[双区发压器就绪核验](domains/sandai-platform/pitfalls/load-generator-readiness.md#2026-11-25-核对在途峰值与固定速率窗口)
- 2026-11-25：补充候选 Zeus #530 的组织名单、规则优先级和重试沿用内部模型验收指针。[生成接口验收](domains/sandai-platform/refs/v2-input-validation-entrypoints.md#2026-11-25-按组织选择-magi-内部模型)
- 2026-11-25：补记双区完整窗口模拟中，发单时间窗与 NAS 同步持久化发生冲突的诊断方法及逐秒证据入口。
- 2026-11-25：补充按组织选模验收中旧配置的回滚校验、专用 dryRun 模型的停用撤权和同一任务的组织用量核对。[生成接口验收](domains/sandai-platform/refs/v2-input-validation-entrypoints.md#2026-11-25-按组织选择-magi-内部模型)
- 2026-11-25：按 staging-global 六个 dryRun 任务回执补记组织路由优先级、名单撤销和键类型错误回退告警；同任务重试沿用原模型沿本地契约复核。[生成接口验收](domains/sandai-platform/refs/v2-input-validation-entrypoints.md#2026-11-25-按组织选择-magi-内部模型)

- 2026-11-25：补充 06 Athena 排队趋势的起止事件、完成分桶和阶段样本分母。
- 2026-11-25：补记发压器专用台账线程落盘失败时的进程锁释放与只查恢复，以及预留位置和实际 HTTP 在途的区别。

- 2026-11-25：补充晚间 i35 接单后素材 OSS 超时与共享 Redis 消费断连的核对方法。

- 2026-11-25：记录北京 Tair 公网 TCP 重置、Celery 订阅超时与重连的判别方法。

- 2026-11-25：记录逐 Proxy 监控与第二波 TCP 拒绝的定位方法。

- 2026-11-25：记录按 SLS GPU 启停、在线心跳和资源采样估算共享池实际推理实例的方法。

- 2026-11-25：记录 Athena 直接采集模型执行实例状态的需求、现有指标和验收边界。

- 2026-11-25：补充现有 Worker 执行估算的同源采样对齐和在线、就绪范围的查证方法。

- 2026-11-25：记录北京 Tair 的不同 Proxy 先后发生连接骤降的查证。

- 2026-11-25：记录 06 正在推理 Worker 估算面板的取数、缺失处理与验证入口。

- 2026-11-25：补充 Tair 代理闪断的自动升级配置和支持渠道回查。

- 2026-11-25：记录 06 就绪与忙碌 Worker 差额的分组归因及队列复核方法。

- 2026-11-25：记录 i35 任务在提交 GPU 前和执行器内部等待的对账与覆盖边界。

- 2026-11-25：记录 i35 B300 接单重叠、生产线程并发和素材读取超时的核验。

- 2026-11-26：记录 i35 开跑和完成量背离、产物及状态回报 DNS 失败的查证。

- 2026-11-26：补充 i35 Worker DNS 故障止损和恢复验收的查证口径。

- 2026-11-26：记录 06 Worker 日志估算的漏计、误计和 GPU 实测覆盖对账。

- 2026-11-26：补充 i35 CoreDNS 上游超时、单域名热加载和处理范围。

- 2026-11-26：记录 FIFO 最长等待告警的原始采样对时、任务回查与普通队列等待分布口径。

- 2026-11-26：补充 02 任务运行看板的分钟存量回算与开跑/终态流量校验。

- 2026-11-26：补充北京推理 Redis 复发、重复 GPU 开跑与首次状态回报的分组对账。

- 2026-11-26：补充 Athena 按 Worker 组核对最终失败率时的时间回退、未归组归因与全模型对账。

- 2026-11-26：记录开放平台组织建单、公开终态和共享推理 Worker 的生产告警接入及取数复核。

- 2026-11-26：记录组织任务总数与历史成功率的数据源覆盖和查证方法。

- 2026-11-26：录入 Higgsfield 生成扣款拒单的查证入口及重点组织可用余额预警口径。

- 2026-11-26：补充重点组织余额拒单的分钟回放方法及固定余额告警的币种校验。

- 2026-11-26：记录组织成功率的 Zeus 终态与 Athena 审核对账方法、提示词分段归并。

- 2026-11-26：记录两地余额拒单原生 SLS 运行、双飞书与语音配置回读，以及服务端阈值采集的发布边界。

## [2026-11-26] ingest | 记录开放平台审核不可用的双区取数和 Green 视频审核并发错误码查证方法。

- 2026-11-26：补充余额阈值直读 MySQL 的前提和现有监控数据源的点查方法。

- 2026-11-26：记录开放平台生产 PolarDB 对账、双区组织受理量 SLS 告警和终态失败率及 Worker 回放。
- 2026-11-26：补充美西 OpenAPI 限流依赖 503 的告警和请求回执对账方法。

- 2026-11-26：记录 VidMuse Magi-2 批量调用的生成去重、账号关联与客户端来源核验方法。
- 2026-11-26：补充美西 Zeus Redis 规格切换与 OpenAPI 503 的实例任务、运行日志及连接数对账。

- 2026-11-26：记录双区整体失败率与共享 Worker 的原生 SLS 告警、Prometheus 底层时序库定位和 DMS 托管读库边界。

- 2026-11-26：记录上海整体失败率的真实触发、审核不可用占比及双飞书和语音回执查证方法。

- 2026-11-26：记录上海失败率告警的飞书标题指标、原告警判定回放与电话策略回读。

## [2026-11-26] ingest | 记录开放平台 Key 鉴权 401 的请求关联、入口及错误映射查证方法。

## [2026-11-26] ingest | 记录 06 全局 Athena 在途趋势与双区 Prometheus 同刻验收方法。

## [2026-11-26] ingest | 记录 06 在途与 P95 上下对齐、共享十字线和样本数验收。

## [2026-11-26] ingest | 记录组织任务量失败分类、最近任务明细与失败总数对账方法。

## [2026-11-26] ingest | 记录组织看板仅保留失败分类汇总及区域原因按需查证方法。

## [2026-11-26] ingest | 记录组织失败表内展示、局部筛选及无数据库查询的口径。

## [2026-11-26] ingest | 补充组织失败原因空白诊断与下游执行子类的查证方法。

## [2026-11-26] ingest | 补查 Athena 同步参数校验、Job 前处理错误及 Zeus 已接收字段。

## [2026-11-26] ingest | 记录组织失败看板的 SLS 执行子类、未归因和限量验证。

## [2026-11-26] ingest | 记录 Athena 成片审核模板查证、终态覆盖和延迟分段的复算方法。

- 2026-11-26：补充 Athena 成片高风险拒绝和历史 Green 480 同时出现时的审核终态查证方法。

## [2026-11-26] ingest | 记录 Musi 清理失败遗留测试排程并阻断后续巡检 setup 的证据与核对方法。

- 2026-11-26：复核开放平台生产语音行动策略、静态接听组和成员查证入口。

- 2026-11-26：记录 Grafana 复用 SLS 电话接听组的接口、现有路由边界和验收方法。

## [2026-11-26] ingest | 记录 07 双区任务量汇总、Top 5 口径和组织 ID 查询验收。

## [2026-11-26] ingest | 记录 06 E2E 12 小时摘要空白、查询边界和双区日志索引。

## [2026-11-26] ingest | 记录北京跳跃视界和巨日录的 06、07 看板组织名称映射。

## [2026-11-26] ingest | 记录网宿的 06、07 看板组织名称映射。

## [2026-11-26] ingest | 记录 Athena Worker 关停时未确认消息恢复超时的 E2E 长尾查证方法。

## [2026-11-26] ingest | 补查 Athena Worker 在首次接到长尾分片前的 Redis 断链和重连顺序。

## [2026-11-26] ingest | 记录 Magi-2 历史等效算力估算原图、后续更正及排队 P95 同窗核对入口。
## [2026-11-26] ingest | 补充 Magi-2 下午排队分位数与入队时在途、Worker 对齐的复算方法及监控指针。
## [2026-11-26] ingest | 补充同一入队批次合并排队与模型生成的计时、重试对齐及 10 分钟达标率复核。

## [2026-11-26] ingest | 记录原片隐式标识、产物比对、建单与完成窗口及 API Key 归属查证方法。
## [2026-11-26] ingest | 记录按机器组就绪时间核算模型吞吐及对外并发、提交速率和时效验收边界。
## [2026-11-26] ingest | 记录双区公开成功按等效算力加权、跨切片边界补读和 Athena 模型关联。

- 2026-11-27：记录开放平台在途任务配置看板、06 跳转及双区配置快照的上线验收口径。

- 2026-11-27：依据用户确认，将任务配置看板收敛为既有 Prometheus 的在途总数与阶段分布，补充逐任务配置的数据缺口。

- 2026-11-27：记录海外待派发洪峰与旧队列的逐任务对账及组内补位查证。

- 2026-11-27：记录双区组织批量派发配置回读和按调度 Trace 重建实测吞吐的方法。

- 2026-11-27：补充 Grafana 任务配置看板的双区 SLS 取数、字段来源、未知值和覆盖校验。

- 2026-11-27：记录扩 Dispatcher 前的跨副本领取和 DMS、Redis 并发配额对账。

- 2026-11-27：补充 02 当前阶段合计与 06 Athena 在途的同采样秒对账。

- 2026-11-27：记录同组织有界并行提案的历史回执回放与批尾等待验证方法。

- 2026-11-27：补充 Athena 终态 HTTPS 回调积压造成 Zeus 在途偏高的查证。

- 2026-11-27：补充 Athena 通知服务扩副本与清积压的估算方法。

- 2026-11-27：记录开放平台任务参数看板的五分钟分桶与首条历史任务核对方法。

- 2026-11-27：补充开放平台请求视频时长的五秒档位、分母及面板对账方法。

- 2026-11-27：补充海外组织时长分档的 Zeus 与 Athena 关联及日志完整性验证。

- 2026-11-27：补充成片与参考视频合计时长的双路径取数、无视频处理与分档方法。

- 2026-11-27：补充 Platform ERROR 告警与登录业务拒绝的关联查证。

- 2026-11-27：记录视频编码元数据、H.264 SEI 与隐形水印的查证方法。

- 2026-11-27：补充 MAGI-2 的 MP4 隐式标识契约、X 分发版与原始成片读取对照。

- 2026-11-27：补充 06 成功任务 E2E 趋势切换与共享统计卡验收方法。

- 2026-11-27 ingest: [domains/vidmuse/admin/pitfalls/monitoring-sls-pagination-budget.md](domains/vidmuse/admin/pitfalls/monitoring-sls-pagination-budget.md) — 补告警调查 SLS 重读、分页与 Runtime 预算核查入口。

- 2026-11-27：补充 Ark 提示词增强空值、显式覆盖和生产模型默认值查证入口。
- 2026-11-27 ingest: 补告警调查精准错误取证、线上 Skill 同步及卡片展示边界，链接三仓库修复 PR。

- 2026-11-27 ingest: [domains/sandai-platform/refs/offline-ops-diagnostics-skill.md](domains/sandai-platform/refs/offline-ops-diagnostics-skill.md) — 记录离线排障分享包和断网验收入口。

- 2026-11-27 ingest: [domains/sandai-platform/refs/athena-reference-video-audio-verification.md](domains/sandai-platform/refs/athena-reference-video-audio-verification.md) — 记录 Athena 参考视频音轨的开关、PE 与实际派发验收入口。

- 2026-11-27：记录 Ark 参考图 URL 返回 503 的去重、链路归因和发布核验方法。

- 2026-11-27 ingest: [domains/sandai-platform/refs/athena-reference-video-audio-verification.md](domains/sandai-platform/refs/athena-reference-video-audio-verification.md) — 补开放平台请求选项准入、模型变体及组织访问的查证入口。

- 2026-11-27：补充 Ark 外链下载超时、生产覆盖核验与重试适用条件。

- 2026-11-27：补充 Zeus 参考视频音轨拒绝与 Athena 不拆轨的链路边界。

- 2026-11-27：补充 Ark 与 Athena 的内嵌音轨支持及生产版本查证。

- 2026-11-27 ingest: [domains/sandai-platform/refs/athena-reference-video-audio-verification.md](domains/sandai-platform/refs/athena-reference-video-audio-verification.md) — 补开关对照中 WAV 派发正确但 PE 仍引用静音视频的查证方法。

- 2026-11-27 ingest: [domains/sandai-platform/refs/athena-reference-video-audio-verification.md](domains/sandai-platform/refs/athena-reference-video-audio-verification.md) — 补声音错绑的系统提示词冲突与输出校验取证。

- 2026-11-27 ingest: [domains/sandai-platform/refs/athena-reference-video-audio-verification.md](domains/sandai-platform/refs/athena-reference-video-audio-verification.md) — 校正按开关和 PE 配套发布组合验收，并记 CN Staging 开启组合查证指针。

- 2026-11-27：补充 Seedance 参考视频音轨规格对照和归一化回归入口。
- 2026-11-27 ingest: 补监控 SLS 发布探针按源索引和重分析编排中断后的同 Run 核验方法。

- 2026-11-27：补充 06 后处理瀑布的分段均值、有效样本和总时长对账方法。
- 2026-11-27 ingest: 补精确分页后的模型输入增长与 Admin 跨 Run 超时恢复判定方法。
- 2026-11-27 ingest: 补正式报告终态、Runtime 软预算与 SLS 历史证据引用的追踪入口。

- 2026-11-27：记录 OpenAPI 生成请求、受理任务和含轮询 HTTP 调用的计数口径。
- 2026-11-27 ingest: 补 SLS 当前页原文、历史有界回执和按哈希回读的实现与输入量验收入口。
- 2026-11-27 ingest: 补监控 MCP 工具内错误归组、计数及原文验收、发布顺序与总成本查证入口。
- 2026-11-27 ingest: 补 02 四阶段耗时均值的数据口径和 Grafana 新序列显示验收入口。
- 2026-11-27 ingest: 补 02 分逻辑组耗时的 P95／均值切换和固定同批样本验收。
- 2026-11-27 ingest: 记录同表原生下拉复用单次查询，以及旧文本面板菜单遮挡和链接跳转的原因。

- 2026-11-28：记录美国生产 magi-2-1128 冒烟的临时准入、扣费、权限回收和成片帧数证据入口。

- 2026-11-28：补充参考图扩容的 Zeus 请求限额、Athena 建单限额及混合素材总量查证入口。

- 2026-11-28：记录开放平台视频生成的峰谷定价、逐单优先级、配额与分层调度查证入口。

- 2026-11-28：补充 Seedance 按量计价、优先级、资源包抵扣与 Sand.ai 闲时试价查证入口。

- 2026-11-28：补充方舟语言模型请求级低优与固定峰谷并存时的计费查证入口。

- 2026-11-28：记录 DeepSeek 认证打款、企业对公充值和扫码支付的渠道查证入口。

- 2026-11-28：补充对公小额打款核验服务、可接入接口、代付渠道及供应商查证。

- 2026-11-29：记录 Higgsfield 历史 SLA 的组织取数、成片分档和逐日混合延迟复算入口。

- 2026-11-29：补充 Seedance 接入点内优先级、账号模型并发与容量保障的查证入口。

- 2026-11-29：补充 Higgsfield 短片 P90 的同批分段、凌晨恢复点与通知回调证据复核。

- 2026-11-29：补充视频生成并发上限、额度内留槽与额外容量的查证入口。

- 2026-11-29：记入 Sand.ai 约定延迟的闲时档交付契约、容量保护与验收方案。

- 2026-11-29：记录任务参数面板按组织拆分 PE 开关及和原面板 SQL 对账的口径。

- 2026-11-29：补充开放平台按任务号直查 Athena 文本审核项、结构化日志与供应商回执的路径。

- 2026-11-29：核验 Green 控制台 DataId 精确查询及返回字段，区分送审片段与词级命中。

- 2026-11-29：补充 Higgsfield 七天并发、共享 Ready 资源与 SLA 的对账方法，以及独享容量预测和物理节点换算的适用边界。

- 2026-11-29：补记美西 Zeus 首次公开终态字段、Grafana 06 起止时间与 SLS 服务收件对账入口。

- 2026-11-29：补充方舟兼容接口 401 的双区 Base URL、ALB 同秒对照与脱敏 Key 启停核验。

- 2026-11-29：补充开放平台全组织公开在途、同秒事件复核、客户 SLA 阈值与按路由推算持续并发容量的入口。

- 2026-11-29：补充按统一截止时刻冻结任务终态，以及独立选择扩容后供给稳定段的复核方法。

- 2026-11-29：记录美国生产模型按输入变体核对 Athena 路由切换、公开终态和实际成片的取证方法。

- 2026-11-29：补充国内生产 Magi-2 文生、单图参考生的实际路由与成片时长复验入口。

- 2026-11-29：补记全平台混合 Ready Worker、等效 5090 与同质服务器采购预算的两种换算入口。

- 2026-11-29：补记共享池 Ready 按实际模型和机组对账，以及固定到达和持续在途的回放口径。

- 2026-11-29：记录 06 推理模型筛选、Worker 与 Redis 口径和 Zeus 模型聚合标签边界。

- 2026-11-29：记录全平台高压时按日期核对条款、短片排队与模型完成后等待的复算入口。

- 2026-11-29：记录 06 单模型实际在途、待派发和组织共享配额的验收口径。

- 2026-11-29：补充执行模型迁移后按心跳、公开交付和工作量核验有效算力的入口。

- 2026-11-29：补充并发与 Ready 矩阵的观测覆盖、外推验证与逐日 SLA 复核入口。

- 2026-11-29：记录开放平台在途下降时按派发、公开终态、创建路由和组织分段对账的方法。

- 2026-11-29：补充模型迁移中 GPU 身份核对、成功作业产出与闭环受理吞吐分母的指针。

- 2026-11-29：补充迁移期跨采集副本 Ready 读数与逐 Pod SIGTERM 的核验方法及证据入口。

- 2026-11-30：记录 06 成功任务 E2E 的 P50、P75、P90 双区复算与原统计回归。

- 2026-11-30：记录 06 成功任务 E2E 汇总卡联动统计选择和区间最大值验收。

- 2026-11-30：补充 [Higgsfield 专用 SLA 看板与自然日归档续算](domains/sandai-platform/refs/higgsfield-sla-history.md#专用看板自然日归档与美西-sls-正控制)，记录受理、成片和美西终态检索的正控制。

- 2026-11-30：补充 [客户与全平台 SLA 统计范围](domains/sandai-platform/refs/higgsfield-sla-history.md#切换客户与全平台统计范围) 的双区合并分位、自然日水位及正式自动归档核验入口。

- 2026-11-30：在 [双区 SLA 归档入口](domains/sandai-platform/refs/higgsfield-sla-history.md#切换客户与全平台统计范围) 补充 Zeus 原视频关联、逐任务 Athena 原片对账及中央脱敏时延频数方案。

- 2026-11-30：补充[日报托管与汇总读取权限](domains/sandai-platform/refs/higgsfield-sla-history.md#日报托管与汇总读取权限)，记录归档水位、受控数据出口、群门禁与内容哈希的验证入口。

- 2026-11-30：补充[SLS 插件分片正负控](domains/sandai-platform/refs/higgsfield-sla-history.md#校验-sls-插件返回的分片结果)，用同一小时的独立计数和无效查询分别验证成功与错误路径。

- 2026-11-30：补充 [Higgsfield 日报定时归档与飞书投递](domains/sandai-platform/refs/higgsfield-sla-history.md#higgsfield-日报的定时归档与飞书投递)，记录ACK 取数、隔离验收、机器人云身份与单一投递调度的回读入口。

- 2026-11-30：补充[开放平台 Green 命中词核对](domains/sandai-platform/refs/moderation-failure-census-entrypoints.md#2026-11-30-green-命中词跨语义边界)，记录按任务逐条关联回执并回看命中字符串语境的方法。

- 2026-11-30：补充[盘中 SLA 越线告警](domains/sandai-platform/refs/higgsfield-sla-history.md#盘中-sla-越线告警)，记录待终态的上下界、缺数与状态切换回读。

- 2026-11-30：补充[共享池心跳面板从指标迁移到明细库](domains/sandai-platform/refs/higgsfield-sla-history.md#共享池心跳面板从指标迁移到明细库)的断流识别、双路水位和明细加总核验。

- 2026-11-30：记录 06 Athena 心跳库切换、Ready 统计和忙碌估算的验证入口。

- 2026-11-30：补充[按组织对账生成失败和退款](domains/sandai-platform/refs/openapi-organization-task-volume.md#按组织对账生成失败和退款)，记录公开失败、Worker 终止原因和已入账扣退的关联。

- 2026-11-30：补充[今日累计与告警状态的独立水位](domains/sandai-platform/refs/higgsfield-sla-history.md#今日累计与告警状态的独立水位)，记录调度、日志入库与页面各自的验证路径。

- 2026-11-30：补充[Green 独立文本送审与回执核对](domains/sandai-platform/refs/green-text-direct-review.md)，记录逐条文本送审及 `dataId` 关联方法。

- 2026-11-30：补充[今日累计的字段索引验收](domains/sandai-platform/refs/higgsfield-sla-history.md#今日累计与告警状态的独立水位)，记录已有读取权限后仍须检查统计索引和新写入正控。

- 2026-11-30：补充[今日与完整自然日的展示与验收](domains/sandai-platform/refs/higgsfield-sla-history.md#今日累计与告警状态的独立水位)，记录日期下拉和查询共同限制完整日。

- 2026-11-30：记录国内 E2E 滑窗断崖、Worker ALB 503 和重复取单查证。

- 2026-11-30：补充[生产长提示词的分段回执](domains/sandai-platform/refs/green-text-direct-review.md#生产长提示词的分段回执)，记录平台决策、审核分段和 Green 历史结果的哈希关联。

- 2026-11-30：补充[Grafana 数据源来源地址与白名单核验](domains/sandai-platform/refs/inference-concurrency-dashboard-entrypoints.md#grafana-数据源来源地址与白名单核验)，记录以目标端审计、现有白名单和数据库现行域名交叉核实。

- 2026-11-30：补充[今日累计水位停滞与恢复核验](domains/sandai-platform/refs/higgsfield-sla-history.md#今日累计与告警状态的独立水位)，记录一次补跑和例行执行的不同验收点。

- 2026-11-30：补充[全部终态样本差额与故障短窗](domains/sandai-platform/refs/higgsfield-sla-history.md#全部终态样本差额与故障短窗)的核验口径。

- 2026-11-30：补充[成片帧长与中片汇总](domains/sandai-platform/refs/higgsfield-sla-history.md#成片帧长与中片汇总)的复核方法。

- 2026-11-30：记录 Worker GPU 补计的采样时效与资源组覆盖核对。

- 2026-11-30：更新[实时条款 B 的统计口径](domains/sandai-platform/refs/higgsfield-sla-history.md#成片帧长与中片汇总)，任何超过 15 秒的成功原片均计入当日与近期 B。

- 2026-11-30：记录云监控创建响应 QPS 漏计方舟兼容路由的验证方法。

- 2026-11-30：记录方舟兼容创建路由的双区看板修正和跨面板验收。

- 2026-11-30：补充[从产出与受理两条时间轴确定故障时段](domains/sandai-platform/refs/higgsfield-sla-history.md#从产出与受理两条时间轴确定故障时段)的独立取证和恢复判定方法。

- 2026-11-30：记录方舟兼容任务查询 GET 路由及双区看板验收。

- 2026-11-30：补充[单组织降额时的派发暂停与分档恢复](domains/sandai-platform/refs/inference-concurrency-dashboard-entrypoints.md#单组织降额时的派发暂停与分档恢复)，记录队列、终态补位与配额传播的核验方法。

- 2026-11-30：记录[按筛选时间查询 SLA 与补齐自然日趋势](domains/sandai-platform/refs/higgsfield-sla-history.md#按筛选时间查询-sla-与补齐自然日趋势)，包括双区分片完整性校验、选定结束水位、日归档优先及盘中数据展示。
- 2026-11-30：补充[在途回落时核验积压与稳态 SLA](domains/sandai-platform/refs/higgsfield-sla-history.md#在途回落时核验积压与稳态-sla)，记录旧批次终态、生产推理队列及目标负载受理任务的核对方法。

- 2026-11-30：记录 UFile 参考视频 aws-chunked 响应头和 422 排查。
- 2026-11-30：补充[单客户对外故障影响核验](domains/sandai-platform/refs/higgsfield-sla-history.md#单客户对外故障影响核验)，记录公开终态、失败归因、成片时长对照、排队重叠及尾单恢复的核验入口。

- 2026-11-30：记录 OpenAPI 任务详情 429 的组织桶、豁免回读和日志覆盖核对。

- 2026-11-30：记录 Athena 管理接口 401 引发推理 API 4xx 告警的查证入口。
- 2026-11-30：补充 Higgsfield SLA 归档明细空表的日期筛选原因及双范围验证方法。

- 2026-11-30：记录 06 瀑布空白时的 Worker 日志覆盖与分窗口复查方法。

- 2026-11-30：补充 06 Worker 日志扫描上限和 Job ID 索引复核。

- 2026-11-30：记录 06 分开取 Worker 生命周期和模型阶段及发布验收。

- 2026-11-30：补充外链素材严格头识别的 HEIC 和 DASH MP4 覆盖。

- 2026-11-30：记录 Stripe 回跳 303 内部 502 与发票稍后就绪的入账核对。

- 2026-11-30：记录 Zeus 限流告警、仅有 OCI 摘要时的提交溯源及按 Trace 核对影响的方法。

- 2026-11-30：补充只发早报时共享 Susu 凭据、盘中只评估模式及日报 B 档验收方法。

- 2026-11-30：补充组织查询豁免的站点、操作审计和一分钟缓存。

- 2026-11-30：记录 02 创建趋势的右端分桶、在途和完成吞吐核对。

- 2026-11-30：记录 06 E2E 空态时 Grafana SLS 鉴权及源端回放的核对方法。

- 2026-11-30：记录 06 双区 E2E 的 RAM 用户回收证据及原数据源恢复方法。

- 2026-11-30：补充 Grafana SLS 凭据原位更新、Logstore 权限及操作单。

- 2026-12-01：记录 06 E2E 的源端精确复算、Prometheus 备用读数及托管表单实测。
- 2026-12-01：在 Higgsfield SLA 查证页补充跨日水位、双区任务采集和美西汇总库的独立读权限。

- 2026-12-01：补充[双区素材写入返回 403 时的创建 503](domains/sandai-platform/pitfalls/ark-reference-image-url-503.md#双区素材写入返回-403-时的创建-503)，记录按请求去重与 ALB 上游状态对账方法。

- 2026-12-01：补充[同窗核对创建错误和失败终态](domains/sandai-platform/pitfalls/content-review-unavailable.md#同窗核对创建错误和失败终态)，记录失败时间字段和阶段归因。

- 2026-12-01：补充[推理发布记录与可取队列的对账](domains/sandai-platform/refs/inference-concurrency-dashboard-entrypoints.md#推理发布记录与可取队列的对账)，记录模型队列缺样时的取单、GPU 和状态回报查证。
- 2026-12-01：在 [Higgsfield SLA 查证页](domains/sandai-platform/refs/higgsfield-sla-history.md#所选时段暂空与今日累计水位停滞)补充所选时段空表与今日累计水位停滞的区分，以及双范围自动更新的核验方法。

- 2026-12-01：补充[推理发布记录与可取队列的对账](domains/sandai-platform/refs/inference-concurrency-dashboard-entrypoints.md#推理发布记录与可取队列的对账)中的双容器 broker 校验和未确认消息核对。

- 2026-12-01：补充[按域名和任务尝试追查 DNS 与重投](domains/sandai-platform/refs/inference-concurrency-dashboard-entrypoints.md#按域名和任务尝试追查-dns-与重投)，记录 Worker 接单后的 DNS 分段、任务重投和重新领取证据。

- 2026-12-01：补充[CP16 分离式组的接单与产出核对](domains/sandai-platform/refs/inference-concurrency-dashboard-entrypoints.md#cp16-分离式组的接单与产出核对)，记录京东分离式组的原始日志标记和 Ready 口径。

- 2026-12-01：补充[CP16 分离式组的接单与产出核对](domains/sandai-platform/refs/inference-concurrency-dashboard-entrypoints.md#cp16-分离式组的接单与产出核对)中的 SIGTERM 节点去重、末次采样和 CP16 停流对时。

- 2026-12-01：补充[CP16 分离式组的接单与产出核对](domains/sandai-platform/refs/inference-concurrency-dashboard-entrypoints.md#cp16-分离式组的接单与产出核对)中的已接单终态回查、同 Pod 正向对照与 Tair 分钟采样边界。
- 2026-12-01：补充 [Higgsfield 同一受理批次的积压与分位判定](domains/sandai-platform/refs/higgsfield-sla-history.md#同一受理批次的积压与分位判定)，记录双截止时点追踪、Athena 阶段核对及未终态对 A/B/C 判定的边界。

- 2026-12-01：补充[CP16 分离式组的接单与产出核对](domains/sandai-platform/refs/inference-concurrency-dashboard-entrypoints.md#cp16-分离式组的接单与产出核对)中的云侧事件、租户重启和 ACK 控制器调谐核对。

- 2026-12-01：补充[DNS、ALB 固定响应与 WAF 的同窗核验](domains/sandai-platform/refs/inference-concurrency-dashboard-entrypoints.md#dnsalb-固定响应与-waf-的同窗核验)，记录标准版 ALB 固定响应、WAF 防护范围和读取口径。

- 2026-12-01：补充[跨集群 DNS 复发的逐跳查证](domains/sandai-platform/refs/inference-concurrency-dashboard-entrypoints.md#跨集群-dns-复发的逐跳查证)，记录应用异常与主机 DNS 日志的取证边界。

- 2026-12-01：补充 [02 创建窗口与 06 在途快照对账](domains/sandai-platform/refs/inference-concurrency-dashboard-entrypoints.md#对齐-02-的创建窗口与-06-的在途快照)，说明筛选条件复现、双区采样对时和窗口前积压的核对方法。

- 2026-12-01：补充[跨集群 DNS 复发的逐跳查证](domains/sandai-platform/refs/inference-concurrency-dashboard-entrypoints.md#跨集群-dns-复发的逐跳查证)中的权威应答、CNAME 操作日志及 ALB 管控权限边界。

- 2026-12-01：补充[跨集群 DNS 复发的逐跳查证](domains/sandai-platform/refs/inference-concurrency-dashboard-entrypoints.md#跨集群-dns-复发的逐跳查证)中 HTTP 与 DNS 出口的对账边界。
- 2026-12-01：补充 [旧单退出与全队列清空时间的估算](domains/sandai-platform/refs/higgsfield-sla-history.md#分别估算旧单结束和全队列清空的时间)，分别按固定批次退出速率和同组织净消化速率估算，并注明跨日、水位及成功交付的核验要求。
- 2026-12-01：在[同一受理批次的积压与分位判定](domains/sandai-platform/refs/higgsfield-sla-history.md#同一受理批次的积压与分位判定)补充分档回线所需的准时样本数、在途年龄上界及固定旧单的分位贡献对照。

- 2026-12-01：补充[区域快照过期时的逐秒回放](domains/sandai-platform/refs/inference-concurrency-dashboard-entrypoints.md#区域任务快照过期时复查全局曲线)，区分有效执行阶段计数下降、区域任务快照过期和预计并发的独立水位。
- 2026-12-01：补充[七个完整自然日与飞书日报的核验](domains/sandai-platform/refs/higgsfield-sla-history.md#七个完整自然日与飞书日报的核验)，按北京日界核对双范围日归档、盘中受理水位及单客户日报的独立回执。

- 2026-12-01：记录 LibTV 集中失败的 Athena PE 上游 RBAC 403、双区任务对账及恢复查证入口。

- 2026-12-01：补充 [Ark 参考图 CDN 响应体截断](domains/sandai-platform/pitfalls/ark-reference-image-url-503.md#cdn-命中正常未命中时响应体截断) 的完整 GET 和跨边缘节点对照，以及历史断流归因所需的日志。

- 2026-12-01：补充同一个参考图探测 URL 的跨节点复测，缓存命中也出现响应体截断。

- 2026-12-01：补充 [Ark 参考图七牛日志对账](domains/sandai-platform/pitfalls/ark-reference-image-url-503.md#cdn-命中正常未命中时响应体截断) 的请求 ID 复用、边缘日志字段和回源证据边界。

- 2026-12-01：记录 Ark 单任务原始提示词、Athena PE 产物哈希和原始及推理素材的核对入口。

- 2026-12-01：补充以图片 DataId 和视频 TaskId 逐条对齐审核回执、截帧和语音的查证方法。

- 2026-12-01：补充[美国 Dispatcher 回查槽位任务异常](domains/sandai-platform/refs/production-error-alerts-entrypoints.md#2026-12-01-美国-dispatcher-回查槽位任务异常)的告警状态、双文件去重和任务终态核对。

- 2026-12-01：补充[美国 Dispatcher 回查槽位任务异常](domains/sandai-platform/refs/production-error-alerts-entrypoints.md#2026-12-01-美国-dispatcher-回查槽位任务异常)的主从 SQL 审计和空读分支证据。

- 2026-12-01：补充 [六笔参考图 503 的对象归并与独立 GET](domains/sandai-platform/pitfalls/ark-reference-image-url-503.md#同一批字段级-503-按图片对象归并) 查证记录。

- 2026-12-01：记录 Monitoring Agent 模型目录不可用、首个推理节点重试耗尽及跨环境日志回查。

- 2026-12-01：补充[美国 Dispatcher 回查槽位任务异常](domains/sandai-platform/refs/production-error-alerts-entrypoints.md#2026-12-01-美国-dispatcher-回查槽位任务异常)复发时 Incident ID 复用与逐任务 SQL 对账。

- 2026-12-01：补充 Green 成片语音切片的细分标签、命中关键词及转写上下文查看入口。
- 2026-12-01：记录[日报与看板的中片分档对齐](domains/sandai-platform/refs/higgsfield-sla-history.md#只向群发送每日早报)，复核 B 档逐单合并、C 的分母及云端渲染成品。
- 2026-12-01：补充[日报机器人更换验收](domains/sandai-platform/refs/higgsfield-sla-history.md#只向群发送每日早报)，核对应用身份、测试群资格与图文回执。

- 2026-12-01：新增[批量抽样导出视频案例到 Excel](domains/sandai-platform/pitfalls/openapi-video-case-xlsx-export.md)，记录组织归属回查、取样和 JSON 分段回读方法。
- 2026-12-01：补充[飞书消息中的 HTML 日报入口](domains/sandai-platform/refs/higgsfield-sla-history.md#飞书消息中的-html-日报入口)，核对图、链接和登录后报告口径。
- 2026-12-01：补充[机器人改名后的回读](domains/sandai-platform/refs/higgsfield-sla-history.md#机器人改名后的回读)，按 App ID 比对版本、群成员和原消息的显示名。

- 2026-12-01：记录开放平台参考图数量面板长窗口的查询优化与分桶回读。

## [2026-12-01] ingest | 记录开放平台与 Inference 盘点时按 Grafana 实例、数据源、事件时间和告警组回查的方法。
- 2026-12-01：补充[新增资源组纳入等效 5090](domains/sandai-platform/refs/higgsfield-sla-history.md#新增资源组纳入等效-5090)，按同一个采样核对明细、总值和趋势。

## [2026-12-01] ingest | 补充开放平台与 Inference 四视角预览入口及固定时间窗的逐面板查证方法。

- 2026-12-01：记录 06 SLS 数据源改名后改用固定 UID 路由及页面验收。

- 2026-12-01：记录组织任务量看板两区数据源改用 UID 后的筛选和图表验收。

- 2026-12-01：补充飞书个人被提及的查询与事件入口、Mac 试点云端化和 OpenAI 订阅 API 额度的查证指针。

- 2026-12-01：记录组织任务量全平台入口的两区合计、组织筛选和失败分类对账。

- 2026-12-01：记录火山方舟 Seedance 视频任务取消与删除的状态表及 Sand.ai 兼容接口查证入口。

- 2026-12-01：补充 Maxwell 主预设接飞书和子预设查 SLS 的配置入口，核对托管群提及、会话归属与回复模式。

- 2026-12-01：新增阿里云跨 VPC 访问 Redis 的双向路由、白名单与应用侧验证入口。

- 2026-12-01：补充按站点和组织查询并发额度变更、核对合并保存字段和历史继承值的方法。
- 2026-12-01：补充[生产闲时窗口的筛选口径](domains/sandai-platform/refs/openapi-video-scheduling-tiers.md#用生产观测筛选闲时窗口)，核对上游积压、目标池就绪和 GPU 覆盖。
- 2026-12-01：补充[创建批次滞留与 Worker 回报失败](domains/sandai-platform/refs/inference-concurrency-dashboard-entrypoints.md#创建批次滞留与-worker-回报失败)的逐任务查证与恢复复核入口。
- 2026-12-01：补充组织配额、Redis 终态残留与同一 GPU 节点接续执行的逐任务核验入口。
- 2026-12-01：补充已派发任务沿 Athena 同会话原片、失败终态与 Zeus 释放和退款收尾的生产版本入口。
- 2026-12-01：补充固定批次中公开失败、输出拒绝和发布失败的逐任务同快照取证方法。
- 2026-12-01：补充 06 在途骤降与集中取消的分区采样窗口、事件净流量及 02 创建窗口对账方法。
- 2026-12-01 补充 [Magi-2 故障起点的分钟回放](domains/sandai-platform/refs/inference-concurrency-dashboard-entrypoints.md#按分钟确定故障起点)，沿同一任务区分早期可恢复超时、发布失败和全局在途变化。
- 2026-12-01 登记 [生产集群一分钟零成功报警](domains/sandai-platform/refs/inference-concurrency-dashboard-entrypoints.md#生产集群一分钟零成功报警) 的 Grafana 规则、通知分组与资源组维护入口，并核验带两组名称的正式飞书回执。
- 2026-12-02 00:13（北京时间）按用户要求临时暂停[生产集群一分钟零成功 P0](domains/sandai-platform/refs/inference-concurrency-dashboard-entrypoints.md#生产集群一分钟零成功报警)，记录低并发下的触发原因和规则暂停状态回读。

- 2026-12-02：记录参考提示词增强返回空文本被拒和纯标点通过校验的两个案例及判别方法。

- 2026-12-02：补充两笔参考 WAV 的 RIFF 与 data 长度占位、相同 PCM 的严格解码对照和时长复算。

- 2026-12-02：补充 WAV 入站、原字节写出和源文件比对的版本指针，以及模型请求 ID 的回执字段来源。

- 2026-12-02：记录飞书单群本机只读预览的触发与发起权限、单任务日志查询和本地验证。

- 2026-12-02：补录登录用户后台进程启动和飞书长连接就绪回执，以及 launchd 退出 78 的待查边界。

- 2026-12-02：补充生产推理变更、上线模板、历史故障与双组告警启停的查证入口，分别追踪终态、恢复和回调。

- 2026-12-02：补录飞书本机只读预览的模型配置与额度归属核验方法，以及确定性诊断的调用边界。

- 2026-12-02：补充飞书群无回复时的消息接收与投递查证、中文任务号识别，以及从预览启用原话题回帖的边界。

- 2026-12-02：补充飞书单订阅跨群分发、同话题无号追问的授权范围，以及逐次核对慢单接单、重试、计算和终态的入口。

- 2026-12-02：补充成片已封装后 publisher 失败的回查方法及缩略图登记超时的归因边界。

- 2026-12-02：补充飞书富文本图片从原消息获取、核对群和回复来源，以及分别验证资源字节与模型图像输入的方法。

- 2026-12-02：补充飞书商务群查单的权限、任务号和时间识别，以及从两个入口重放核对的方法。

- 2026-12-02：补充飞书内部群生产查单授权、国内外样本重放和投递核对方法。

- 2026-12-02：记录原生 v2 查询时长字段范围、方舟兼容文档和已部署时长优先级及成片复核方法。

- 2026-12-02：补录推理链路、变更 SOP 与告警的飞书跨团队评审稿及模块负责人认领入口。

- 2026-12-02：登记 API Key 摘要迁移的 Staging 验收入口、全表清理范围和切换后的回退边界。

- 2026-12-02：登记 按组织和模型核对参考图数量上限、全表清理范围和切换后的回退边界。
- 2026-12-02：记录 Grafana 七日 SLA 的[美西自动归档](domains/sandai-platform/refs/higgsfield-sla-history.md#grafana-完整自然日自动归档)、双范围水位及生产回放验收。

- 2026-12-02：补录开放平台、Inference 与营收五张独立预览板的正式入口、覆盖边界和复核方法。

- 2026-12-02：补充按组织和模型调高参考图数量、单文件大小及审核门槛的生产对照与恢复查证入口。

- 2026-12-02：补充 PR #544 的全字段生产验收、批量审计错误及三入口成片查证。

- 2026-12-02：补充 Green 业务码、单图审核上限和同组织模型多字段保存的证据边界。

- 2026-12-02：补充同话题查询追问、跨发言人引用和飞书真实回复的对照核验。
- 2026-12-02：补录[双区 Athena 自然分钟回放](domains/sandai-platform/refs/openapi-inference-dashboard-inventory.md#2026-12-01-双区-athena-自然分钟回放)的事件时间、分母、数据水位与五分钟平均速率的判读。

- 2026-12-02：补录 Athena publisher 与失败状态回报同时被拒绝时的逐任务交付核查。

- 2026-12-02：补录两单主视频登记 DNS 失败、跨 Worker 重跑与同分钟全局产量告警的对账入口。

- 2026-12-02：核对 Athena 参考 PE 的在服版本、配置项与关闭增强的 20 图验收差异。

- 2026-12-02：补充参考 WAV 接近 2 GiB 长度占位导致严格预处理拒绝的验证。

- 2026-12-02：补充飞书审核问题路由、Athena 失败素材和 Zeus 失败终态回查。

- 2026-12-02：记录飞书内部群由模型调用只读生产查单，以及审核、追问和图片实测。

- 2026-12-02：记录默认打开 PE 与既有 20 图出片任务增强关闭的双侧证据。

- 2026-12-02：记录上海生产 20 图开启 PE 出片及三组批量保存、回读和恢复复测。

- 2026-12-02：补录推理中台 Agent 数据网关 CLI 的 Codex 安装、一次性令牌恢复和权限验收入口。

- 2026-12-02：新增 11 月 26 日至 12 月 2 日的线上问题复盘和看板入口，更正两单缩略图、主视频登记与新 Worker 开跑的事件时间。

- 2026-12-02：补录 Sisyphus UI 全量测试通过后 OSS Key 停用造成产物与用例结果缺失的查证入口。

- 2026-12-02：记录飞书内部群的开放平台源码工具，以及原图有效期问题的重放。

- 2026-12-02：记录飞书同话题原图回查、公开文档取证和答复前复核。

- 2026-12-02：记录飞书内部群持久化工作项、跨进程 Codex 续跑和原生话题补读。
- 2026-12-02 ingest: inference-recv-loop-log-volume（补充生产协调器文件描述符耗尽的日志指针、任务归因和分钟速率判断）。
- 2026-12-02 ingest: higgsfield-sla-history（补充等效 5090 规划系数、双区同时在途与单客户放量余量的复算口径）。
- 2026-12-02 ingest: higgsfield-sla-history（补充固定峰值供给与分时实际就绪两种情景的分母口径）。
- 2026-12-02 ingest: higgsfield-sla-history（补充逐分钟保留或剔除 LibTV 的两种情景、组织排名缺测与实际持槽核验）。
- 2026-12-02 ingest: higgsfield-sla-history（补充按客户受理时的并发档核验时延、比较两种长片分档及区分事故样本和自然日判定）。
- 2026-12-02 ingest: higgsfield-sla-history（补充完整跨夜班次回放、故障积压和换班时已有在途超目标的处理）。
- 2026-12-02 ingest: higgsfield-sla-history（补充跨采集迁移日 GPU 设备去重加权和双区分钟在途缺测的前后快照核验）。

- 2026-12-03：补充工业防护装备疑似被识别为作战服的成片逐帧回查入口。

- 2026-12-03：记录海外参考视频略超单段时长上限造成的终态成功率下降，以及按任务核对组织与公开结果的方法。

- 2026-12-03：记录飞书工作项的证据复核流程、工具注册及生产审核原回执入口。

- 2026-12-04：记录原生 v2 参考图字段级 503 的双区日志样本与 Zeus 响应请求 ID 对账入口。

- 2026-12-04：记录长队列任务的 Athena 空结果、Zeus 回退与时间线验收。

- 2026-12-04：补录按两张参考图文件名匹配的上海下载 TLS 握手失败与本机复测边界。

- 2026-12-04：记录 Sisyphus 定时测试暂停清单及恢复前的用例与产物验收条件。

- 2026-12-04：核对开放平台双区生产的 Athena 生成审核、按范围豁免及 Zeus 独立上传审核。

- 2026-12-04：记录开放平台用量查询 503 的同 Pod 指标回查和 SQL 超时证据边界。

- 2026-12-04：记录飞书接单表情、双站文档预算及任务级用量导出查证。

- 2026-12-04：记录飞书机器人直接查询生产审核配置与单笔账本能力。

- 2026-12-04：记录同一执行组退出导致国内与海外终态成功率同步下降的核验方法。

- 2026-12-04：补充海光 229 个任务的失败上报、再次投递与终态拦截，以及停机信号、模板切换和告警送达的核验记录。

- 2026-12-04：更正海光事故同期 Grafana 告警的触发口径，补充 ARMS 消息发送回执与上海退积分告警的任务归属核验。
- 2026-12-04：记录飞书工作项内的 CSV 收件和逐任务查询，核对取消、发布失败和实际结算的证据口径。

- 2026-12-04：记录 LibTv 和 Higgsfield 余额阈值调整的云端取数核验及现有规则状态。

- 2026-12-04：记录 EVOLVE Worker 与 Commerce 的共享数据库域名解析失败查证和恢复验收入口。

- 2026-12-04：记录 JSONL 请求体中的空字段名、异常图片路径及原始响应核对方法。

- 2026-12-04：验证美西组织余额可从 PolarDB 只读查询，并记录上海登录及告警运行身份的接入边界。

- 2026-12-04：记录 VidMuse 告警触发和恢复调查中，SLS 工具反复超时与 Runtime 预算耗尽的按 Run 核对方法。

- 2026-12-04：补充 EVOLVE 与 Commerce 同实例换 PostgreSQL 连接入口的查证方法和配置来源。

- 2026-12-04：回查开放平台双区 PolarDB 只读账号与美西 Grafana 的库级权限，记录告警凭据核验边界。

- 2026-12-04：复核上海 KMS 的实例查询权限，补记双区余额告警托管凭据核验的授权边界。

- 2026-12-04：记录 Sisyphus 更换 OSS 密钥后的上传与入库验收，以及后续回复确认码断言与定时暂停状态。

- 2026-12-04：记录国内 v2 创建请求在素材准备阶段约 300 秒后 503 的查证方法。

- 2026-12-04：补充九条未建单请求的素材登记反查、对象回读及 ARMS 上游断连接核验。

- 2026-12-04：补录国内 v2 创建请求 ALB 499 与 Zeus 503 的逐笔对账以及调用侧断开判定。

- 2026-12-04：补录按 Artifact UUID 复核 OSS PUT 回执与流式传输耗时的证据。

- 2026-12-04：补录生产 API Key 摘要签发、明文删列和历史测试 Key 查询的独立验收入口。

- 2026-12-04：补录 Sisyphus 仓库名称变更导致套件派发失败、接口复跑和定时计划恢复。

- 2026-12-04：补录 Athena 成片宽高、公开档位和双区成功产物回查入口。

- 2026-12-04：补录 Ark 查询的比例、分辨率与实际交付资产字段之间的回查方法。

- 2026-12-04：补录阿里云 Flow 和 AppStack 的发布准入、ACK 分批验证与现有 Magi 预检入口。

- 2026-12-04：补录 CI/CD 同类产品发布审批、环境上线准入和 CODING 退市的官方查证入口。

- 2026-12-04：补录 Zeus GitHub Actions 生产审批、首区放行、逐角色回退的查证方法。

- 2026-12-04：记录推理 Worker 重启丢任务 P1 告警的规则入口、计数口径和阈值变更验证。

- 2026-12-05：记录 Magi 自动规格与参考 PE 的边界验收入口，以及关闭 PE 时 Zeus 与 Athena 的准入差异。

- 2026-12-05：记录飞书机器人停机漏接新提及的补读方式，以及多维表格记录权限和逐任务审核回执查证。

- 2026-12-05：记录审核表格逐项回填和素材签名可访问性查证。

- 2026-12-05：记录审核命中词跨原文标点和时间码的定位与上下文回查。

- 2026-12-05：补充共享推理池逐卡去重、忙闲分窗及按实际成片秒和受理期限核对闲时产品的入口。
- 2026-12-05：补充共享池跨机并行的满载日任务量折算和固定闲时窗口的准入核算。
- 2026-12-05：补齐低于利用率阈值、正常队列保护和 24 小时滚动及跨日准入额度的核算方法。

- 2026-12-05：补记审核原始对象关联、Zeus 管理台短期签名和 OSS 列表权限的实际核对结果。
- 2026-12-05：补充全机组闲时排产的节点、执行占位、跨机分组及成片墙钟取数入口。
- 2026-12-05：记录京东中卫执行组通信超时、Worker 失联及成功率告警回查方法。

- 2026-12-05：补记飞书审核表原始参考图附件按记录归档、视图显隐和逐文件 SHA-256 回读。
- 2026-12-05：补充有效 GPU 采样分母、缺报卡时及全池低载时长上下界的复算方法。
- 2026-12-05：补充异构 GPU 监控与生产就绪机器的身份核对、缺测占位估算及全天产量余量折算方法。
- 2026-12-05：补充机器资源看板按查询窗口核对路由、按有效卡时合并物理集群利用率并与生产 Ready 对账的方法。

- 2026-12-06：补录停止后继续对话的普通追问、消息轮次和页面可见性验收口径。
- 2026-12-06：记录 Magi 离线 Batch API 的需求、部署版本与逐行结果和账本验收入口。
- 2026-12-06：补记 Batch 用例表评审中的 Athena 空槽策略、未接单过期回执及公开接口断言边界。
- 2026-12-06：补录 Dev Batch 首轮执行入口和 Postman 子请求日志中的签名 URL 暴露边界。
- 2026-12-06：补录 Dev Batch 实测的凭据分层、Athena 业务状态码与未接单过期路由、双组件镜像读回入口。
- 2026-12-06：补录香港 Dev Batch 准入与模型路由的独立验收，以及内网 ACK 与重复 custom_id 用例的定位方法。
- 2026-12-06：补录 Batch 保持对外 magi-2 名称、组织覆盖适用边界及队列的单独验收。

- 2026-12-06：记录停止后继续对话用例合入 sandai_test 和线上单用例通过的验收入口。
- 2026-12-06：补录 Dev Batch 跨发布路由 404、Athena 窗口内预处理以及 PG 索引和执行计划验收。
- 2026-12-06：补录 Dev Batch 路由恢复后新旧批对账、频控豁免、策略兼容性与替代过期路径的核验。
- 2026-12-06：记录香港 Zeus Platform 回调跨版本结算漏写、批次补查和清单恢复盲区的核验入口。

- 2026-12-06：记录开放平台上海和美国的生产只读回归入口，以及历史任务回读和 Ark 兼容路径复核方法。
- 2026-12-06：补录 Dev Batch 独立频控组织、登录准入与逐 Task 账务只读取证。
- 2026-12-06：记录香港 Dev 单邮箱登录准入和不消耗推理资源的三端点频控实测。
- 2026-12-06：补录香港 Dev 组织批次上限恢复、限流区分与拆单水位采样方法。
- 2026-12-06：记录 Batch 部分完成后的清单发布、截止时间判定与独立 Dispatcher 跨版本验证方法。
- 2026-12-06：补录 Batch 到期回调的原扣原退、重复回调去重与审计补偿验证方法。
- 2026-12-06：记录香港 Dev 常规在线生成的组织余额、模型映射、派发失败和实际退款核对方法。
- 2026-12-06：补录默认 Athena 模型失配的配置快照、临时规则撤销与中央审计核对方式。
- 2026-12-06：记录测试组织临时覆盖使用普通在线队列、真实成片、扣费和恢复验证。
- 2026-12-06：记录 Higgsfield 盘中告警 Job 达到重试上限时的同轮计算、通知状态与 Pod 日志核对入口。
- 2026-12-06：记录专用组织并行占槽的实测方式，以及隔离短窗口原始回调与幂等账本复测。
- 2026-12-06：补录 Higgsfield 盘中告警失败 Pod 的飞书 10014 错误和美西 ACK 暂停回执。
- 2026-12-06：把发布镜像、代码指纹、FIFO 功能、Alembic head 与实际索引的互证方法写入离线 Batch 验收入口。
- 2026-12-06：记录 Batch 清单 `result_unavailable` 需全额退回原扣款的已确认验收规则与核对路径。
- 2026-12-06：记录 Sisyphus 定时运行绑定旧用例索引的排查，以及停止后继续对话的最终可见回复断言和单用例验收。
- 2026-12-06：补录 Sisyphus GitHub Push 的仓库身份匹配检查和 19:00 线上定时 UI 验收结果。
- 2026-12-06：补录上海和美国生产 Batch 提交前的组织身份、模型映射与 Dispatcher 发布角色回读。
- 2026-12-06：补录上海和美国的独立 Batch Dispatcher 缺失现场回执及首次部署入口。
- 2026-12-06：记录 Athena 生产模型注册表、闲时策略版本、在线 Worker 与双区 Job 的只读核对入口。
- 2026-12-06：记录上海生产 Batch 在受理前验证组织准入和参数校验的方法。
- 2026-12-06：记录开放平台双区闲时队列完成量看板和产出回查方法。
- 2026-12-06：记录上海生产 Batch 在 OSS SDK 完成分片时遇到不可变列表异常的请求回查和回归入口。
- 2026-12-06：记录 Athena 前处理发布时的素材租约冲突和控制面异常查证口径。
- 2026-12-06：补录香港 Dev 更新前后 OSS 上传实现差异和单行复现的实际 Trace。
- 2026-12-06：回查并补录 Batch OSS 分片排序故障的原始引入提交和 PR #561。
- 2026-12-06：记录 PR #567 的 OSS 排序回归在旧实现失败、修复实现通过的验证口径。
- 2026-12-07：记录上海生产 5,000 行用原幂等键重试的受理、余额续跑和 Athena 排队查证方法。
- 2026-12-07：记录双区 Batch Dispatcher 就绪与上海采集覆盖的查证方法。
- 2026-12-07：记录生产 Idle Worker 消费后用 Dev Athena 查状态的证据、业务 404 短路和同 Job 恢复入口。
- 2026-12-07：补录 Alchemy 的物理资源池与逻辑组区分，以及正常 JKE 任务的生产 Athena Host 对照。
- 2026-12-07：补录 I-4 把等待放行的闲时任务计入卡住统计的复算方法。
- 2026-12-07：回读 I-4 排除闲时任务后的生产评估和恢复时间。
- 2026-12-07：记录上海生产闲时组切换后的原作业重排、生产状态回报和首条 MP4 完整下载验证。
- 2026-12-07：记录独立 Susu 初始化 Job 的飞书 10014、暂停回执和日报自动启用边界。
- 2026-12-07：记录上海生产 10:20 闲时窗口关闭、窗口外开跑与批次过期判定的实测。
- 2026-12-07：补充 Magi 在线与 Batch 独立费率、批次受理与逐行入队扣费、按任务核对净消费的入口。
- 2026-12-07：记录 Athena Worker SLS 补传、同文重复和 Scan 覆盖的核验方法，附 JKE 与 SC 的生产对照及看板入口。
- 2026-12-07：记录 06 国内 E2E 混入闲时成功任务的复现，补充在线与闲时看板和告警的验收口径。

## [2026-12-07] ingest | 补充 Athena 单值审核原因与 Green 多标签回执的查证方法。
- 2026-12-07：回读 06、08 与 Inference 业务和技术看板发布，复验双区在线 E2E、窗口边界和 I-4 卡住任务口径。
## [2026-12-07] ingest | 补充 Green 文本风险等级与平台阻断标签的对账方法。
- 2026-12-07：补录上海生产闲时策略 v3 重新开放、首个新派发与中午半小时产出复算。
- 2026-12-07：记录 Magi War Room 缺陷导航和三条推理缺陷的查证入口，补充 I-5 日志候选与 Athena 终态对账方法。
- 2026-12-07：补充 Magi War Room 经办人控件禁用、新建选人器和 OPEN 状态授权规则的核验。
- 2026-12-07：补记 Magi War Room 经办人定向用户组授权、普通成员资格变化及三条原有缺陷的选人器回验。
- 2026-12-07：补录 Batch PUBLIC 开关、PR 分支部署和无生成准入验证的查证方法。
- 2026-12-07：补录香港 Dev PUBLIC 容器挂载、Batch 202 实测与行级模型权限边界。
- 2026-12-07 ingest：补录双 Staging Batch PUBLIC 发布与 ConfigMap 检查、海外运行容器回读，以及旧控制台 UI 退役后的独立登录入口。
- 2026-12-07 ingest：补录国内 Staging 的 PUBLIC 容器回读、指定组织 Batch 202/200、回查状态与临时 Key 停用。
- 2026-12-08 ingest：记录上传与生成引用的文件字节数、尺寸及时长下限查证入口。

- 2026-12-08：补充 Green 道具图、救援服与成片语音跨词误匹配的回执复核。

- 2026-12-08：补充同文分段的 Green 指纹核对与中英文交界命中词回查。

- 2026-12-08 ingest：记录 Zeus Dev 方舟 #570 的手动镜像覆盖、Pod 核验和历史任务回查入口。

- 2026-12-08 ingest：补录 Batch 内联 Base64 跨块的 EOF 根因、修复前后回归与 Dev 行级验收入口。

- 2026-12-08 ingest：记录从 VidMuse Thread ID 查询 Runner、RTC、AION 模型请求、开放平台与 Athena，以及核对回写的入口。

- 2026-12-08 ingest：补充 VidMuse 国内 Beta 建单 503 的出站 Trace、适配器错误映射及 generation ID 回查边界。

- 2026-12-08 ingest：补录 Zeus #570 重部署后的实际镜像与三条历史方舟任务分辨率复验。

- 2026-12-08：补充 Green 组合命中词的语境核对和多标签回执的归因边界。

- 2026-12-08 ingest：补录方舟 Staging CN 的 1080p 六画幅成片回包与 21:9 的 ratio 省略。

- 2026-12-08 ingest：登记 VidMuse 与模型及开放平台的飞书环境和运维入口索引。

- 2026-12-08 ingest：记录 Staging Global 方舟档位复验及双区 Batch 内联大样本的扫描、角色限制与派发回读。

- 2026-12-08：补充文书图疑似同名命中、多图拒绝与 OCR 归因的回查边界。

- 2026-12-08：记录方舟创建在素材准备期间断开时的 Zeus 503 与 ALB 499 对照方法。
- 2026-12-08：记录 Sisyphus 停止后继续对话用例将卡片 MDX 或折叠消息当作正文的排查、修复和线上复验。

- 2026-12-08 ingest：记录开放平台调用方停止轮询后逐任务查状态、对齐派发并核对同组重试的取证口径。

- 2026-12-08 ingest：补充按组织有效并发、实时在途与相邻派发日志判断 MAGI-2 等槽位的实例。

- 2026-12-08 ingest：补充 Magi 自动规格联调的 Dev 版本对齐、逐角色发布取证与历史回归口径。

- 2026-12-08 ingest：登记开放平台飞书「需求测试」的迭代索引和独立验收页回查方式。

- 2026-12-08 ingest：记录 Magi 四入口冒烟、2 秒参考素材拒单码复查和 Admin 冻结回读口径。

- 2026-12-08 ingest：补充自动规格在相同提示词下的 PE 配对测试、固定维度冲突与成片显示画幅回读。

- 2026-12-08 ingest：记录 Dev 自动画幅的旧后处理 Worker Options 校验错误及跨角色发布回查。

- 2026-12-08 ingest：补充需求测试每周归档规范、Project 上线单关联和线上问题历史归档指针。

- 2026-12-08 | ingest | 补充 Dev fake 审核抽样、产物切换与阿里云精确回执查证。
- 2026-12-08 | ingest | 记录 Dev Playground 在目录提供自动时长时仍隐藏该选项的验证入口。

- 2026-12-08 ingest：补充 VidMuse Monitoring Agent 取证超时复发与 Admin 空诊断时的原始 Run 核对入口。

- 2026-12-08 ingest：记录上海生产 Batch 创建 429 的未结束批次上限及 Athena 闲时窗口回查。
- 2026-12-09 ingest：记录 Athena Worker 前处理失败后协调器丢弃错误、Job 滞留的查证方法。
- 2026-12-09：记录国内方舟外链复测在模型阶段返回 400，以及参数错误共用指标码的回查方法。
- 2026-12-09：在国内生产方舟外链复测中，仅将输出改为 1080p 后成功受理，补充任务终态回执。

- 2026-12-09 ingest：记录 VidMuse Staging 的 Musi 调度扫描、任务启停和前端已读回执对读方法。

- 2026-12-09：补充 Green 独立语音审核结果页与参考音频按 TaskId 回查命中词的方法。
- 2026-12-09：记录 PR #574 平台用量聚合的百万级验证、状态深分页回归和余额降级验收条件。
- 2026-12-09 ingest：记录 Magi-2 飞书机器人写表能力、话题工具注册与多维表格权限的核对入口。
- 2026-12-09 ingest：补录 Magi-2 话题写表工具启用、原生 Base 授权与视图内查行验收方法。

- 2026-12-09 ingest：记录 Staging 指定模型的方舟六画幅回包、Global 建单限制与内联 Batch 跨日回读。
- 2026-12-09：记录 PR #559 的原始 URL 重放及 422 源站错误映射、客户端断开归因对照。

- 2026-12-09 ingest：补录 Global `magi-2` 恢复后的六画幅实测与内联 Batch 合法行建单。

- 2026-12-09：补充古地图道具参考图的逐任务图位、Green 标签与原图对照。

- 2026-12-09：记录 Green 自定义联立词、单词与未关联回执的分页和任务去重口径。

- 2026-12-09：登记开放平台审核关键词占比 Grafana 快照、覆盖率口径及持续采集依赖。

- 2026-12-09：记录开放平台审核词排行的同回执脱敏原文样例及联立词定位口径。

- 2026-12-09：记录 Athena 共享 OSS 拒绝访问、八个推理集群告警的终态复算与恢复取证入口。

- 2026-12-09：记录开放平台成片上传失败时，用 Athena 终态及 OSS AccessDeniedDetail 定位实际写入权限的复核方法。

- 2026-12-09：记录 Batch 行级 image_unavailable 的双路径映射及与共享 OSS 故障的逐行证据边界。

- 2026-12-09：补 Batch Dispatcher 历史 Pod IP 到 OSS PutObject 403 的原始回执关联及三轮重试验收。

- 2026-12-09：补充生产 Batch 入口、Zeus 批次与行、Athena idle Job 和 Grafana group 的受理对账口径。

- 2026-12-09 ingest：记录 CN 生产 magi-2 自动规格准入、1080p 档位与六种画幅详情回传。

- 2026-12-09 | ingest | 回核 Magi 自动档的 PE 模式、画幅映射和可接受时长并集。

- 2026-12-09 | ingest | 记录 Staging 双区自动档和 PE 验收中的 OSS 地域解析与交付签名失败，以及用原 Task ID 补验的方法。

- 2026-12-09 ingest：补充 CN 生产 magi-2 自动规格开放后的 PE 开关配对、方舟与原生 V2 回传及实片回查。

- 2026-12-09 ingest：补充美西生产 magi-2 自动时长及画幅的 PE 开关配对和双区 1080p 回传对照。

- 2026-12-09：记录 Athena 单 Job 的首轮 Worker 日志中断及 refresh-status 后再次发起 GPU 执行的查证方法。

- 2026-12-09：记录国内方舟首帧开启参考 PE 时的空提示词 422，以及同规格 4 秒的生产成功对照。

- 2026-12-10：补充视频素材上传预览审核 503 与同组织素材回读的查证方法。

- 2026-12-10：记录 Athena 未匹配路由 404 告警的定位与业务影响复核方法。

- 2026-12-10：记录 Mac 查询 Athena 部署日志的 CLI 版本边界、现有 SLS 会话和分页覆盖核验。

- 2026-12-10：记录默认 MV Runner 共享 Skills 启动失败，并区分业务终态、HTTP 500 通知与 Sisyphus 定时覆盖。

- 2026-12-10：记录 Zeus Dev 余额接口与 Swagger 下线的分层验收方法。

- 2026-12-10：记录 Magi-2 后台缺少浏览器命令的复现和回放，补充按 Zeus 日志区分素材号与生成号的方法。

- 2026-12-10：补记 Magi-2 后台 PATH 修复、Zeus 素材回退查询和飞书三编号验收。

- 2026-12-10：记录 Playground 提交待确认的前端分支，以及用生成记录、Zeus 日志和浏览器请求核实建单的方法。

- 2026-12-10：补记国内 Playground 实发版与生产模型目录的自适应画幅校验冲突，并用固定 16:9 做模拟提交对照。

- 2026-12-10：记录 Musi 测试账号同一历史排程再次阻断 setup，并核对同批 Dev 接口自动化的用例结果。

- 2026-12-10：记录 Zeus PR #576 香港 Dev 在线验收，包含安全标识、分辨率、种子边界及临时 Key 清理。

- 2026-12-10：记录按 Magi 请求时长筛选、核对主视频元数据及聚合推理和 E2E 的双区取数方法。

- 2026-12-10：记录 Zeus 国内和美国 Staging 生成字段验收、余额对账和 GET 请求体契约差异。

- 2026-12-10：补记余额接口只校验 Query 的代码证据和绕开网关的请求体对照。

- 2026-12-10：记录以 Athena 步骤 ID 和同次 Worker 事件配对计算 PE 耗时的方法。

- 2026-12-10：记录输出审核、后处理与同批任务的全链路分布对账方法。

- 2026-12-10：补记 Athena 执行区间与 Worker 模型推理的命名和逐任务对账规则。

- 2026-12-10 ingest：记录美西方舟创建等待超时后的受理对账与参考视频登记时间口径。

- 2026-12-10：记录 Zeus 双区生产余额、在线回显与 Batch 清单验收，以及美国 Batch Dispatcher 和 OpenAPI 的发布范围差异。

- 2026-12-11：记录原始 PNG 被源站错误的 HTTP Content-Encoding 拒绝的查证方法。

- 2026-12-11：回读 Dev 定时接口巡检成功率并用同提交验收海外生产回归及权限覆盖差异。

- 2026-12-11：记录文本审核 Plus 的发布查证、跨分片命中、版权与涉政豁免对照及清理验证方法。

- 2026-12-11：补充同片多词库、第二处重叠边界和集成测试基线与诊断复跑的对照方法。

- 2026-12-11：记录三条 Magi-2 任务为同一诏书图片的 Green 疑似误判，并补机器人按审核项类型查询原始回执。

- 2026-12-11：启用海外生产接口定时巡检及前端报警群通知，回读首轮 Run 和成功时的通知跳过回执。

- 2026-12-11：补充同文回放的实际推理机器、PE 生效值和模型默认值的核对方法。

- 2026-12-11：记录 Magi-2 参考素材上限的三个执行层级及查证方法。

- 2026-12-11：补充 V2 输入审核按字符偏移定位提示词分段、核对素材待审核状态的方法。

- 2026-12-11：验证 Athena 缺少审核回执时，可用条目 ID 和正文哈希核对 Green 的原始命中词。

- 2026-12-11：补充按 Green 视频原回执定位拦截帧、按 Worker 分阶段时间定位批量长任务耗时的方法。

- 2026-12-12 ingest：补充生产 Green 文本「续一秒」命中区域风险的回执两路定位与原文语境核对。

- 2026-12-12 ingest：补充按参考视频时长和同任务排队扣除定位生产 E2E P90 抬升的方法。

- 2026-12-12 ingest：补充共享池按 CP16 组宽度折算并发槽及 Athena 排队对账方法。

- 2026-12-12 ingest：更新方舟生成创建超时的 production PreparationReason 查证方法。

- 2026-12-14 ingest：补充按完整参考图对象路径定位前处理长尾并区分增强模型耗时的方法。

- 2026-12-14 ingest：记录香港 Dev 发放分类与撤销实测，补充财务字段白名单及台账筛选的查证方法。

- 2026-12-14 ingest：记录 Monitoring MCP 跨节点 TCP 超时、生产入口 revision 25 恢复及验证入口。

- 2026-12-14 ingest：补充 Monitoring MCP 原故障节点复测和正式报告在 Admin 落库的证据。

- 2026-12-14 ingest：记录 Orca 项目分组、跨仓工作区与 Node 子目录初始化脚本的核验方法。

- 2026-12-14 ingest：补充新版香港 Dev 发放对账字段从透传或忽略改为明确拒绝后的复测结果。

- 2026-12-14 ingest：记录 Monitoring MCP 跨节点丢包的取证边界、逐节点替换条件及解除隔离验收。

- 2026-12-14 ingest：记录 Monitoring MCP 故障 SYN 到达目标机后由 Cilium 按 world-ipv4 身份拒绝的匹配证据。

- 2026-12-14 ingest：以存活探针确认旧节点缺 Cilium 链，记录身份映射差异与排空前置条件。

- 2026-12-14 ingest：记录 ACK 自动扩一台、Cilium 身份发布与目标内核回读、MCP 15/15 验收及单副本迁移边界。

- 2026-12-14 ingest：记录旧 ACK 节点停止调度、替代容量限时保留和 Zeus 补副本后定向迁移的验收。

- 2026-12-14 ingest：记录 Zeus 国内和海外 Staging 试用发放与回收、实付撤销权限边界及 API Key IP 白名单的现场验收方法。

- 2026-12-14 ingest：记录首台 Terway 故障节点排空、单副本业务恢复和排空后 MCP 三路验证。

- 2026-12-14 ingest：记录第二台 Terway 故障节点排空，MCP 和 CoreDNS 替代副本直连验证及副本回归。

- 2026-12-14 ingest：补充长参考视频的单任务基础去噪与超分耗时，按参考素材分层核验同组长尾。

- 2026-12-14 ingest：记录海光协调器更换 Pod、Redis 连接超时及旧单补报与新单恢复的核对方法。

- 2026-12-15：补充开放平台只读 pytest 迁移 PR、扫描目录与 nodeid 对照入口。

- 2026-12-15 录入 Runner 异常摘要的脱敏顺序及最终证据断言。

- 2026-12-15 · ingest · Sisyphus 发布质量证据与重试定位。

- 2026-12-15 录入 Runner HTTPS checkout 与纯采集尝试级回调的复现入口。

- 2026-12-15 录入 Sisyphus 普通通知 UTC 到期谓词、跨实例消费和手动重发的验收方法。
- 2026-12-15 录入 Sisyphus 脑图拖动测试的双节点布局稳定检查。

- 2026-12-15：记录 Sisyphus 计划与组执行的跨实例回执验收方法。

- 2026-12-15：记录 Sisyphus 单仓部署公钥与私库采集核验方法。

- 2026-12-15：补充 Sisyphus 仓库凭据的跨页选仓与 SQL 提交后轮换重试验收。
- 2026-12-16：补充 Sisyphus Runner 试构建、发布镜像复用与层缓存排查。
- 2026-12-16：记录 Athena 4090 占位权重转换与 Pod 终止的分层核验。
- 2026-12-16：补充 Sisyphus 双仓架构审计、候选版本与验证结论核对方法，关联飞书技术评审和分工。
- 2026-12-16：补充上海 DEV EVOLVE 旧公网数据库域名失效、私网路由缺口与 CEN 权限查证。
- 2026-12-16：记录 Sisyphus 共享测试仓兼容性、签认时效和跨地区回执的对照验收方法。
- 2026-12-17：记录 Sisyphus 双账号手工裁决、地区缺少冻结正文时的结单检查与时间偏差复验。
- 2026-12-17：补记 Sisyphus 同一构建切换 Node 复现 Linux gzip 预算差异的对照方法。
- 2026-12-17：记录 Sisyphus 浏览器检查按环境补跑、截图回溯到主干、窄屏遮挡与滚动可达性的验收方法。
- 2026-12-17：补记 Sisyphus 洞察页中焦点自动滚动掩盖裁切的原因，以及分开核对触屏、滚轮与键盘的方法。
- 2026-12-17：补记 Sisyphus 计划卡片因悬停而错位的复现方法，以及场景列表长名称的跨栏检查。
- 2026-12-17：补记 Sisyphus 在 Linux 浏览器中收到手势指令后仍未滚动的取证步骤和实际位移断言。
- 2026-12-17：补记 Sisyphus 洞察页用键盘往返时，怎样分别核对控件能否点到和面板是否滚动到位。
- 2026-12-17：补记套件选择器分页已加载、目标复选框尚未挂载的取证方法和缺失节点对照。
- 2026-12-17：补记 Sisyphus 分页树按压期间替换控件的复现方法，区分测试引用失效和用户实际漏选。
- 2026-12-17：补充 DEV EVOLVE 数据库跨地域网段重叠时的代理、VPC 对等连接、私网 SNAT 和 PrivateLink 选项。
- 2026-12-17：记录 DEV EVOLVE 单库迁到上海的目标候选、共享源实例逻辑复制前置条件及停写交接。
- 2026-12-17：补充 Sisyphus 飞书项目上线单的事件回查、验收修订、证据复用和限定字段回写核对入口。
- 2026-12-17：补记 DEV EVOLVE 已迁入上海 RDS，归档停写、逐表校验、Worker 投影和历史产物验收。
- 2026-12-17：归档 VidMuse 飞书项目多仓上线单与检查回填入口，区分历史候选差异和分区部署回执。

## [2026-12-17] ingest | 记录 Zeus 风控与错误映射的 Dev 联合验收查证入口。

## [2026-12-17] ingest | 补记 Zeus 风控测试证据层次和退款集成的 UTC 判读。

## [2026-12-17] ingest | 补记 Batch Worker 独立发布边界、余额暂停与风控公网验收口径。

## [2026-12-17] ingest | 补记香港 Dev Batch Worker 单角色发布与历史漏拦的证据对齐方法。
## [2026-12-17] ingest | 登记 Sisyphus 项目隔离与历史证据验证，区分合成反例与线上结论。

## [2026-12-17] ingest | 补记 Zeus ApiService 失败矩阵及公网准入与异步失败的取证边界。

## [2026-12-17] ingest | 补记双区 Staging 规则快照 SQL 异常取证、标识协议与两类结算状态的核对。

## [2026-12-17] ingest | 补记双区 Staging 数据库定位、配置项切换验证与补迁移前只读核对流程。

## [2026-12-17] ingest | 新增 Sisyphus 旧表清理/历史账本/JSON 物理校验，以及列表等待分层核对与日志归档完整性两篇可复用方法页。

## [2026-12-17] ingest | 补记 Zeus Staging 建表后复验和按 Trace ID 确认规则求值超预算的方法。

## [2026-12-17] ingest | 更新 Zeus 双区 Staging 异步补验入口，记录历史审核回读与新失败写入的区别及参考媒体样本选择。

## [2026-12-17] ingest | 补记 Sisyphus 日志流关闭与完整原件下载分离、准备期失败单列，历史上线单表头/空行/抽样冲突与预发隔离；新增场景归档约束与三路运行时观测核验、审查实际投递与批准并发删除锁序及最小列读授权两篇核验说明。

## [2026-12-17] ingest | 补记 Sisyphus 历史上线单部署流水按实际参数核对（非仅 head_sha）与七项事实分离、同窗多次部署逐条保留，并修正空数组措辞勘误。

## [2026-12-17] ingest | 补记 Zeus #591 正则修复的双区验收镜像核对及独立 Batch Worker 发布。

## [2026-12-21] ingest | 记录开放平台终态量告警的判断边界与通知去重口径。

## [2026-12-21] ingest | 补充美西终态量规则回放与上海 Worker、OSS 通知去重核验入口。

## [2026-12-21] ingest | 补充双区 P1 触发与恢复回放、卡住 Job 同组通知合并的核验口径。
- 2026-12-21：记录 MySQL 8.0.18 四池锁读 1142 本地复现与版本中心并发验证入口。

## [2026-12-21] ingest | 补充 MAGI-2 输入文本审核限流的定位及扩容验证边界。
- 2026-12-21：补充 Sisyphus 四池 guard 自增列 1143 和双连接归档竞态验证方法。
- 2026-12-21：补充客户端取消后排队归档仍可提交的本地反例及服务端 1205 验证方法。
- 2026-12-21：补充 MySQL 8.0.18 单连接双树读取、跨池三方等待与迁移残表的复现和验证方法。
- 2026-12-21 记录 Sisyphus 多仓分区版本核验、两域真实流水查证入口及 MySQL 版本探测时防止误启动默认实例的方法。
- 2026-12-21：补充评审嵌套写计划的普通写入排队、断连锁验证和重试边界。
- 2026-12-21：补充套件错树引用在 JSON 门禁与存量改名时的复现及核对方法。
- 2026-12-21 补充飞书项目复合字段与整单确认的核对入口，以及按实际构建提交追溯 PR 的两个对照样本。
- 2026-12-21：补充项目互斥表二级唯一键冲突引起的跨项目插入阻塞及物理主键方案。
- 2026-12-21 新增 Athena 通知重试耗尽后同 ID 顺序阻塞的隔离复现与取证方法。
- 2026-12-21 补充 Dev 自建 Redis 顺序键过期后同 ID 重发的恢复验证及适用边界。
- 2026-12-21 补充 MySQL 联合测试中子测试另选实例的排查方法，以及归档恢复测试固定私有 socket 的验证顺序。
- 2026-12-21 补充 [Sisyphus 计划预览跨项目切换](domains/sisyphus/pitfalls/project-isolation-and-historical-evidence.md) 的首条请求、目录状态和失败明细验证。
- 2026-12-21 补充 [Sisyphus 四池锁读修复](domains/sisyphus/pitfalls/mysql8018-locking-reads.md) 的发布回执判读、首笔验证和迁树前后对账。
- 2026-12-21 补充 [Runner 扫描](domains/sisyphus/pitfalls/runner-job-checkout-and-scan-attempt.md) 的回执超时与错位排查，以及[环境版本](domains/sisyphus/refs/version-center-evidence.md)的真实清单、镜像变体和分区回放。
- 2026-12-21 补充[更换 PR 基线后的实际检出核对](domains/sisyphus/refs/release-quality-attempt.md)和[环境版本倒序回放与缺样本验收](domains/sisyphus/refs/version-center-evidence.md)。
## [2026-12-21] ingest | 补充 [Sisyphus 项目接入核验](domains/sisyphus/refs/version-center-evidence.md)的环境名称、地区继承、授权与真实入账边界。

## [2026-12-21] 更新 | 补充双区交付分位数同批重放及 Athena 对照方法。

## [2026-12-21] ingest | 补充 [Sisyphus 双区版本实测方法](domains/sisyphus/refs/version-center-evidence.md)，区分同作业镜像、部署对象、运行证据和观测到期。

## [2026-12-21] 新增 | 开放平台素材上传文件名与扩展名对照验证。

## [2026-12-21] ingest | 补充 [版本矩阵滚动更新核验](domains/sisyphus/refs/version-center-evidence.md)，记录严格 JSON 请求的新旧版本交叉实测方法。

## [2026-12-21] ingest | 补充 [Higgsfield 日内快照水位停滞](domains/sandai-platform/refs/higgsfield-sla-history.md#日内快照水位停滞) 的按轮核验方法。

## [2026-12-21] ingest | 补充 [从服务绑定到实际部署审查](domains/sisyphus/refs/version-center-evidence.md)，区分新增仓与新增绑定、同镜像不同部署及两轮原始采样时间。

## [2026-12-21] ingest | 补充[选用例前先核对仓库、分支和副作用](domains/sisyphus/pitfalls/shared-suite-scope-and-evidence-freshness.md#2026-12-21-选用例前先核对仓库分支和副作用)，按项目明细与扫描修订校验选例范围，区分手工计划、自动执行和实际覆盖。
- 2026-12-22：补充 Sisyphus 飞书上线单只读同步 403 的源码指针和核查顺序。
- 2026-12-22：补充 Sisyphus 自动化用例扫描范围、计划冻结和派发参数的复验方法。
- 2026-12-22：记录 Docker Desktop 虚拟机停止后查询挂起的定位方法与恢复验收步骤。
- 2026-12-22：补充 Docker Desktop 保留原数据盘重启后的独立回读与磁盘告警时序。
- 2026-12-22：补充 [按组织和模型验收并发变更](disciplines/testing/model-concurrency-acceptance.md)，整理 Zeus #596 验收与测试平台建设经验。
- 2026-12-22：补充生产模型 Redis 待取量对账与最长等待缺样核验。
- 2026-12-22：新增 [变更审查的归档权限与选例依据](domains/sisyphus/pitfalls/change-center-archive-and-direct-trace.md)，记录受限存储对照、跨区差异对账和扫描阶段核验方法。

- 2026-12-22：记录 Sisyphus 未封版计划的实时用例投影和软删除恢复核验。
- 2026-12-22：新增 [GitHub 事件受理、留档与部署的分层验收](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)，记录 PR 与工作流逐条对账及只读作业排除方法。
- 2026-12-22：补充[四池账号操作与迁移跳过条件](domains/sisyphus/pitfalls/mysql8018-locking-reads.md)和[扫描日志正文等待与单因素复现](domains/sisyphus/pitfalls/browser-checks-and-visible-controls.md)。
- 2026-12-22 新增《对象写入幂等与索引恢复测试》，覆盖并发、重放和事务失败后的恢复验证。
- 2026-12-22 补充[Sisyphus 项目隔离与历史证据验证](domains/sisyphus/pitfalls/project-isolation-and-historical-evidence.md)，记录报告切换与缓存拒绝、计划子行冲突和定时任务重入的复现方法。
- 2026-12-23 补充[Sisyphus 项目隔离与历史证据验证](domains/sisyphus/pitfalls/project-isolation-and-historical-evidence.md)，记录兼容报告双阈值与执行明细范围的复验方法。
- 2026-12-23 补充[Sisyphus JSON 物理校验](domains/sisyphus/pitfalls/schema-cleanup-ledger-and-json-checks.md)，记录新增列的模型预算、独立文本约束和两种字节上限的复验方法。
- 2026-12-23 补充 [Sisyphus 旧账本与迁移身份核查](domains/sisyphus/pitfalls/schema-cleanup-ledger-and-json-checks.md)，记录触发器可见性对照、预检副作用及保留账号升级的恢复条件。
- 2026-12-23 补充 [Sisyphus 项目隔离与历史证据验证](domains/sisyphus/pitfalls/project-isolation-and-historical-evidence.md)，记录定时回执、首败与复验的关联核对，以及首个原始页无失败时的分页反例。
- 2026-12-23 补充[模拟时钟与真实等待的隔离](disciplines/testing/mixed-clock-fixture-ordering.md)，记录 Sisyphus PR #190 子进程短等待导致观测时间偏差的复现和修正方法。
- 2026-12-23 在 [Sisyphus 项目隔离与历史证据验证](domains/sisyphus/pitfalls/project-isolation-and-historical-evidence.md) 补充策略调用与仓库回调的筛选区别，以及回执详情返回原策略的复验方法。
- 2026-12-23 在 [Sisyphus 项目隔离与历史证据验证](domains/sisyphus/pitfalls/project-isolation-and-historical-evidence.md#2026-12-23-v5-历史跨页排序与解绑确认) 补充多任务历史跨页排序和重建绑定后旧确认的复验方法。
- 2026-12-23 在 [Sisyphus 项目隔离与历史证据验证](domains/sisyphus/pitfalls/project-isolation-and-historical-evidence.md#2026-12-23-v5-历史跨页排序与解绑确认) 补充脑图绑定列表首读异常、解绑后只重试读取及迟到响应的验收方法。
- 2026-12-23 在 [Sisyphus 项目隔离与历史证据验证](domains/sisyphus/pitfalls/project-isolation-and-historical-evidence.md#2026-12-23-v5-历史跨页排序与解绑确认) 更新脑图解绑入口，补充并发添加防覆盖与窄屏裁切复验。
- 2026-12-23 在 [飞书项目上线单与分区验收](domains/sisyphus/refs/feishu-project-release-verification.md) 补充 VidMuse 原单字段、插件只读范围、项目来源诊断、分区部署时序与重跑回执核对。
- 2026-12-23 补充[按地区选择部署基线](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)及过滤失败通知后的失效判断，归并[两项目首批高风险场景](domains/sisyphus/projects/release-review-high-risk-scenarios-baseline.md)。
- 2026-12-23 记录[封版计划的手工判定与报告核对](domains/sisyphus/pitfalls/sealed-plan-manual-round.md)，补充四池权限下锁读和重复选轮的处理。
- 2026-12-23 记录[Actions 业务环境和场景绑定核对](domains/sisyphus/pitfalls/action-environment-and-scenario-binding.md)，补充服务已登记但不能建立运行计划的排查方法。
- 2026-12-23 补充[Sisyphus 前端压缩差异](domains/sisyphus/pitfalls/frontend-gzip-budget-toolchains.md)，记录 V5 组件中文包和日期依赖的排查入口。
- 2026-12-23 补充 [Actions 接入的两套仓号和预检字段](domains/sisyphus/pitfalls/action-environment-and-scenario-binding.md)，说明平台绑定号的来源及同区多次预检如何比对。
- 2026-12-23 补充[报告存储的错误处理](domains/sisyphus/pitfalls/sealed-plan-manual-round.md)与[发布交接件的配对回读](domains/sisyphus/refs/release-quality-attempt.md)，区分业务结果、数据库回执与实际发布证明。
- 2026-12-23 补充[站点发布编号与分区版本对账](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)，记录手选发布、构建回链和生产预演的判定依据。
- 2026-12-23 补充[发布步骤与整轮结论](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)，记录开发环境 SourceMap 上传失败时的核对入口和影响范围。
- 2026-12-23 补充[离线镜像证明与同版恢复](domains/sisyphus/refs/release-quality-attempt.md)，区分独立构建、镜像不一致和实际程序差异。
- 2026-12-24 补充[同版双镜像停机恢复](domains/sisyphus/refs/release-quality-attempt.md)，记录 Rosetta 临时目录、MySQL 工作路径与容器退出证据。
- 2026-12-24 补充[多组件发布的部分成功](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)，按目标识别同一作业的两次滚动，以及失败运行中的有效回执。
- 2026-12-24 更新 [部署回执验收](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)，补充 VidMuse 上海手选发布分叉及迁移漏项案例。
- 2026-12-24 更新 [部署回执验收](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)，区分生产诊断、客户端分发和沙箱池生效。
- 2026-12-24 补充 [构建清单核对](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)，记录 Athena 汇总失败仍有部分产物时的读取方法。
- 2026-12-24 补充 [按容器取发布前态](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)，用看板的单组件发布说明如何区分镜像变更和迁移归属。
- 2026-12-24 补充 [部署后核验失败与预热池](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md) 的取证方法，区分配置已改、实例已换和业务已通过。
- 2026-12-24 更新 [部署证据](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)，补充按上海发布目标、两级属主和构建摘要追溯同仓多服务的方法。
- 2026-12-24 补充 [上线审查范围](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md) 的统一后台、四站点版本、按硬件验构建与飞书字段读取口径。

- 2026-12-24：补充国内 Staging 上传预审与生成审核的交叉验证及失败图片回收方法。
- 2026-12-24：补充上传预审异常的 trace 关联、重试与审核字段回读方法。
- 2026-12-24 更新[上线单联动核对](domains/sisyphus/refs/feishu-project-release-verification.md)，补充复合字段漏读、各节点证据复用及复制候选的复核边界。
- 2026-12-24：补充 DMS 查证数美图片 9101 权限错误与视频证据边界。
- 2026-12-24 补充[飞书项目上线单与分区验收的联动核对](domains/sisyphus/refs/feishu-project-release-verification.md)中的规则生效时间、候选校验和无评估排查顺序。
- 2026-12-24 补充[部署依据](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)的同标签相邻修订、历史代码区间和服务迁移核对方法。
- 2026-12-24 补充[交付对象核对](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)的站点同址回执、公开页面抽核与商店版本归属。
- 2026-12-24 更新 [飞书项目上线单与分区验收的联动核对](domains/sisyphus/refs/feishu-project-release-verification.md)，补充企业插件按空间授权和第二项目接入验证。
- 2026-12-24 补充[上线单与分区核验](domains/sisyphus/refs/feishu-project-release-verification.md)的两类项目入口和隔离样例归档恢复方法，并在[部署验收](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)记录同镜像开关切换和时区边界。
- 2026-12-24 Sisyphus 补充多服务观测与上线单基线的区别，以及 App Hub 预演、修订与展示编排的核对方法。
- 2026-12-24 Sisyphus 更新服务级跟踪范围，补充上线单接入、风险分析和分区验收的飞书图解。
- 2026-12-24 Sisyphus 补充保留运行账号的直接升级方式，以及数据库任务放行回执丢失后的恢复判断。
- 2026-12-24 更新 [部署回执验收](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)，区分镜像写入与缓存导出、任务创建与实际启动，补充创建回执丢失时避免重复迁移的处理。
- 2026-12-24 补录 Sisyphus 采集的两种镜像声明及风险评估基线要求，附部署源码与观测判定入口。
- 2026-12-24 补上线单通用插件在 Magi War Room 的字段归属与分空间接入入口。
- 2026-12-24 补充 [按服务核对分区前态与候选差异](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)，记录同版本的不同测试范围和配置键读取上限。
- 2026-12-24 更新 [服务级部署证据](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)，区分环境地址、采集地区与正式用例节点。
- 2026-12-24 更新 [服务级部署证据](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)，补充同版重启时按区比较资源版本并核实生效范围的方法。
- 2026-12-24 更新 [服务级部署证据](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)，补充单次比较、文件正文和共享额度的核算方法与上海管理端基线示例。
- 2026-12-24 更新 [服务级部署证据](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)，补充手选站点部署的三种标识和从清单复算公开编号的方法。
- 2026-12-24 更新 [飞书上线单与分区验收](domains/sisyphus/refs/feishu-project-release-verification.md)，记录同一企业插件在不同工作项类型下的新建页、字段映射和只读身份核对方法。
- 2026-12-24 更新 [参考图数量上限](domains/sandai-platform/refs/organization-model-reference-image-limits.md)，补充组合输入建单 422 的派发追踪与参考 PE 限额核对。
- 2026-12-24 更新 [参考图数量上限](domains/sandai-platform/refs/organization-model-reference-image-limits.md)，补充视频网格对上游提示词增强图片数量的影响。
- 2026-12-24 更新 [Sisyphus 项目隔离与历史证据验证](domains/sisyphus/pitfalls/project-isolation-and-historical-evidence.md)，补充目录总数、场景跨页引用和执行范围核对办法。
- 2026-12-24 更新 [参考图数量上限](domains/sandai-platform/refs/organization-model-reference-image-limits.md)，记录增强重试与网关供应商选择的关联方法。
- 2026-12-25 更新 [参考图数量上限](domains/sandai-platform/refs/organization-model-reference-image-limits.md)，记录供应商 400 经网关变为 503 的核对方法。
- 2026-12-25 更新 [GitHub 事件受理、留档与部署的分层验收](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)，补充 OCI 清单与配置的对应关系、按摘要复用镜像和跨页用例的线上回读。
- 2026-12-25 更新 [VidMuse 访问日志核验入口](domains/vidmuse/refs/access-log-entrypoints.md)，补充管理域名来源条件、转发规则分段显示和普通字段查不到采集标签的判断方法。
- 2026-12-25 更新 [Sisyphus 项目隔离与历史证据验证](domains/sisyphus/pitfalls/project-isolation-and-historical-evidence.md)，补充按项目和地区匹配变更、区分候选与覆盖以及 XMind 叶子计数。
- 2026-12-25 更新 [GitHub 事件受理、留档与部署的分层验收](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)，补充按集群选择监控来源、按控制器隔离服务以及识别原始采样时间。
- 2026-12-25 更新 [GitHub 事件受理、留档与部署的分层验收](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)，补充运行采样齐全却未生成上线单差异的原因和排查顺序。
- 2026-12-25 更新 [GitHub 事件受理、留档与部署的分层验收](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)，补充同一构建作业的多制品识别方法，以及工作流模板和采集器匹配条件。
- 2026-12-25 更新 [GitHub 事件受理、留档与部署的分层验收](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)，补充上海数据看板按容器核对标签与运行摘要的方法。
- 2026-12-25 更新 [GitHub 事件受理、留档与部署的分层验收](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)，记录美西积分审查中从纯摘要找回真实应用版本的办法。
- 2026-12-25 更新 [GitHub 事件受理、留档与部署的分层验收](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)，补充构建失败时追查镜像来源的方法，分开记录仓库地区、标签策略与顶层和平台摘要。
- 2026-12-25 更新 [GitHub 事件受理、留档与部署的分层验收](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)，补充同区重名部署的归属、待删除副本的处理以及硬件构建的重试和跳过口径。
- 2026-12-25 更新 [GitHub 事件受理、留档与部署的分层验收](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)，补充用站点和任务消费条件区分两区的建表检查与隔离回归。
- 2026-12-25 更新 [GitHub 事件受理、留档与部署的分层验收](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)，补充收件对账的超时判定、数字投递编号精度与跨窗口运行处理。
- 2026-12-25 更新 [Sisyphus 项目隔离与历史证据验证](domains/sisyphus/pitfalls/project-isolation-and-historical-evidence.md)，补充快速执行切项目时区分路由通知、页面重建和套件响应的方法。
- 2026-12-25 新增 [AI 参与交付时的验收方法](disciplines/testing/ai-assisted-delivery-verification.md)，收录生成代码、变更反例、模型评测和分批发布的公开工程案例。
- 2026-12-25 更新 [GitHub 事件受理、留档与部署的分层验收](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)，补充滚动期间就绪数达标的反例和模拟新单、迟到构建回执与候选移动的隔离复验方法。
- 2026-12-25 新增 [环境草稿冲突复验](domains/sisyphus/pitfalls/environment-draft-and-matrix-conflicts.md) 与 [原型动效验收](domains/sisyphus/pitfalls/prototype-motion-acceptance.md)，记录跨视图写入和减少动态效果的反例。
- 2026-12-25 更新 [GitHub 事件与部署验收](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)，增加画布分档报价的跨仓提测反例与共享环境复验方法。
- 2026-12-25 更新 [GitHub 事件与部署验收](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)，补充默认开发部署副作用、首服务冒烟及分阶段工作项反查。
- 2026-12-25 更新 [GitHub 事件与部署验收](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)，补充配置和迁移的回执转存反例及上线单预审边界。
- 2026-12-25 更新 [GitHub 事件与部署验收](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)，补充构建路由与运行采样对照、重复采样和回退的判别。
- 2026-12-25 更新 [GitHub 事件与部署验收](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)，补充 PR 强推前的检查溯源和分母核验方法。
- 2026-12-25 更新 [GitHub 事件与部署验收](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)，补充同一 PR 多次部署时的范围核对、待核风险与测试报告边界。
- 2026-12-25 更新 [Sisyphus 部署回执](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md) 和 [历史证据](domains/sisyphus/pitfalls/project-isolation-and-historical-evidence.md)，补充分环境基线、扫描身份、测试跳过和跨版本回放核验。
- 2026-12-25 更新 [Sisyphus 部署回执](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)，补充同一代码树下的测试选择差异、逐服务部署关联和镜像摘要辨别方法。
- 2026-12-25 更新 [Sisyphus 部署回执](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)，补充双区构建路由拒绝的定位方法、同树异制品与迁移核验边界。
- 2026-12-25 更新 [Sisyphus 部署回执](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md) 与[浏览器验收](domains/sisyphus/pitfalls/browser-checks-and-visible-controls.md)，补充共享镜像预检反例、登记控件与收展中间帧核验。
- 2026-12-25 更新[上线单与环境版本](domains/sisyphus/refs/version-center-evidence.md)，记录跨仓整单拒绝与写入后丢回执的区分方法及隔离复核路径。
- 2026-12-25 更新 [Sisyphus 部署回执](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)，补充区分 CI 漏选、数据库条件跳过和隔离补测的复核方式。
- 2026-12-26 更新 [Sisyphus 部署回执](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)，记录防止执行回执缩减应测范围的反例与复验步骤。
- 2026-12-26 更新 [Actions 发布参数与项目环境](domains/sisyphus/pitfalls/action-environment-and-scenario-binding.md)，补充地区参数与集群输入不一致时如何确认目标。
- 2026-12-26 更新 [共享构建预检](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)和[侧栏验收](domains/sisyphus/pitfalls/prototype-motion-acceptance.md)，记录同刻日志、单一负例、折叠断点和提示位置复验。
- 2026-12-26 补充[侧栏滚动与切项目验收](domains/sisyphus/pitfalls/prototype-motion-acceptance.md)，记录滚动量与提示偏差的测量方法和慢请求反例。
- 2026-12-26 更新[服务与部署对照](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)，补充同镜像多部署、同部署多容器和旧 Pod 的独立验证方法。
- 2026-12-26 更新[前端交互验收](domains/sisyphus/pitfalls/prototype-motion-acceptance.md)，补充导航超时、业务断言和打包预览的分层复核方法。
- 2026-12-26 更新[前端交互验收](domains/sisyphus/pitfalls/prototype-motion-acceptance.md)，补充开发服务首页可访问与页面脚本准备完成的隔离对照方法。
- 2026-12-26 补充[版本跟踪验收](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)，区分单路可读、批量配置可用、映射返回与授权。
- 2026-12-26 补充[版本跟踪验收](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)，按同一采样时间核动态任务，分别确认构建成功和各摘要的来源。
- 2026-12-26 补充[分渠道发布验收](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)，分别核对各域名的发布清单、页面内容与客户端实际版本。
- 2026-12-26 补充[超时后的换版核验](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)，由实际发布提交定位配套仓库和依赖顺序，分开核验兼容性与接口指标。
- 2026-12-26 补充[定时任务分层核验](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)，按计划、作业、运行镜像和入口业务结果分别取证。
- 2026-12-26 补充[双区选中反馈](domains/sisyphus/pitfalls/prototype-motion-acceptance.md)与[分支脚本核对](domains/sisyphus/pitfalls/shared-suite-scope-and-evidence-freshness.md)，记录悬停下的分区辨认和无成功扫描时的取数差异。
- 2026-12-26 补充[PR 迟到更新与补收核验](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)，区分事件时间、收件次序、源端合并状态与不同绑定的任务入队。
- 2026-12-26 补充[运行回执页面](domains/sisyphus/pitfalls/prototype-motion-acceptance.md)与[性能夜测](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)的验收方法，区分工作流退出、分析结论、阶段变化和业务结果。
- 2026-12-26 补充[飞书研发 Agent](domains/maxwell/refs/feishu-engineering-agent.md)的事件监听、租约续租、停收归因和多群补回授权检查。
- 2026-12-26 新增 [Sisyphus 定时派发核验](domains/sisyphus/pitfalls/scheduled-dispatch-verification.md)，记录回执分页、历史运行号关联、执行证据与目标环境核对方法。
- 2026-12-26 补充 [Sisyphus 定时派发核验](domains/sisyphus/pitfalls/scheduled-dispatch-verification.md)的仓库名称解析与 MySQL 正反例，明确零 ID 的判断边界。
- 2026-12-26 补充 [Sisyphus 定时派发核验](domains/sisyphus/pitfalls/scheduled-dispatch-verification.md)的封存大小检查时点、重复内联核算方法与历史归因边界。
- 2026-12-27 补充 [Sisyphus 定时派发核验](domains/sisyphus/pitfalls/scheduled-dispatch-verification.md)的 MySQL 8.0.18 隔离对照，区分引用替换、JSON 规范化与派发补写后的大小。
- 2026-12-27 更新 [Sisyphus 定时派发核验](domains/sisyphus/pitfalls/scheduled-dispatch-verification.md)，区分 PR #217 合入前后的封存与回执行为，补充普通定时 pytest 选点、检出目录和插件静态核查。
- 2026-12-27 补充[前端 gzip 预算差异](domains/sisyphus/pitfalls/frontend-gzip-budget-toolchains.md)的 PR #218 固定产物对照、指标范围和两类 CI 复核方法。
- 2026-12-27 补充 [Sisyphus 定时派发核验](domains/sisyphus/pitfalls/scheduled-dispatch-verification.md)的创建启用窗口、PATCH 限制、命令回读及手工与定时分开验收方法。
- 2026-12-27 补充 [定时派发](domains/sisyphus/pitfalls/scheduled-dispatch-verification.md)的完整节点与扫描成员核对方法，以及 [Musi 巡检](domains/sisyphus/pitfalls/musi-test-schedule-cleanup.md)的窗口漏检、账号互斥和附件核查方法。
- 2026-12-27 补充 [定时派发核验](domains/sisyphus/pitfalls/scheduled-dispatch-verification.md)的跨时隙 skip 合成反例及 pytest 最终选点、收集错误与退出码联合核验方法。
- 2026-12-28 补充 [Sisyphus 自审](domains/sisyphus/pitfalls/github-receipt-and-deployment-evidence.md)的 ACK 端点与目标地域区分和前驱基线验收。
- 2026-12-30 新增 [Sisyphus 扫描排队与上线审查证据](domains/sisyphus/pitfalls/scan-and-release-evidence.md)，记录回调日志缺口、隔离查询对照与上线审查反例。
- 2026-12-30 新增 [Sisyphus 套件选集与报告隔离验收](domains/sisyphus/pitfalls/suite-scope-and-report-isolation.md)，记录扩围、旧报告混入、扫描状态回退及停派对账方法。
- 2026-12-30 新增 [换版补丁归属与路径裁剪](domains/sisyphus/pitfalls/deployment-patch-and-path-evidence.md)，记录移植补丁的反例及迁移、授权、配置选例核对方法。
- 2026-12-30 补充 [上线审查证据归属](domains/sisyphus/pitfalls/scan-and-release-evidence.md)，用隔离反例核对完整前驱、修订、更正、同轮专项及授权与会话边界。
- 2026-12-30 补充 [从首个存储错误验证批次取消](disciplines/testing/mixed-clock-fixture-ordering.md)，区分准备耗时、取消时限、写尝试与在途计数。
- 2026-12-30 补充 [Sisyphus 授权与查询回执核验](domains/sisyphus/pitfalls/scan-and-release-evidence.md)，区分平台与项目角色、降权与换会话、广播与缓存到期，覆盖空页续查、同秒结果和撤权重检。
- 2026-12-30 补充 [首报计时与正常登录测试](domains/sisyphus/pitfalls/scan-and-release-evidence.md)，区分正文可见、证据齐全和发布建议，增加会话对象与同名成员对照。
- 2026-12-30 补充 [CI 范围与间接门禁](disciplines/testing/ci-scope-and-indirect-gates.md)，用合成样本核对首条结果的版本来源、跨仓归属和脚本清理边界。
- 2026-12-30 补充 [CI 范围与间接门禁](disciplines/testing/ci-scope-and-indirect-gates.md)，用合成例复算分片实例并核对截图对应的页面。
- 2026-12-30 补充 [CI 范围与间接门禁](disciplines/testing/ci-scope-and-indirect-gates.md)，用合成例核对 pytest 用例身份、执行阶段与 JUnit 转换中的信息丢失。
- 2026-12-31 补充 [定时派发核验](domains/sisyphus/pitfalls/scheduled-dispatch-verification.md)，用普通计划恢复队列对照区分队尾饥饿、重启重扫、并发验证与索引扫描量。
- 2026-12-31 补充 [扫描排队与上线审查证据](domains/sisyphus/pitfalls/scan-and-release-evidence.md)，用三次扫描区分回放、最新成功修订选版与已移除节点，列明提交错误和部署授权边界。
- 2026-12-31 新增 [Go 离线测试如何证明请求命中了替身](disciplines/testing/go-offline-transport-verification.md)，记录替换漏命中、系统隔离与错误归因对照。
- 2026-12-31 新增 [清理临时文件前核对对象身份](global/pitfalls/temp-file-identity.md)，记录链接处理、文件描述符核验和权限恢复的证据边界。
- 2026-12-31 新增 [Bash 任务监督：失败后如何停住并返回非零](global/pitfalls/bash-failure-propagation.md)，记录显式检查与纯内存验收用例。
- 2026-12-31 新增 [React Router 的 Hash 导航与草稿离开保护](disciplines/testing/hash-router-draft-guard.md)，记录合成对照和真浏览器复验标准。
- 2026-12-31 补充 [临时文件身份核对](global/pitfalls/temp-file-identity.md) 的 Git 索引与工作树合成对照、对象写入隔离和重试留证。
- 2026-12-31 补充 [Go 离线传输验证](disciplines/testing/go-offline-transport-verification.md) 的响应采集层、gzip 边界、逐人核对与断言泄密纸面对照。
- 2026-12-31 补充 [临时文件隔离验证](global/pitfalls/temp-file-identity.md) 的策略查询误判与父子进程写入、创建对照。
- 2026-12-31 补充 [Go 离线测试](disciplines/testing/go-offline-transport-verification.md) 的构建事件、预期失败与保密判定。
- 2026-12-31 补充 [Go 离线测试](disciplines/testing/go-offline-transport-verification.md) 的 JSON 字节过滤、入库与重发边界及诊断白名单纸面对照。
- 2026-12-31 补充[隔离预检](global/pitfalls/temp-file-identity.md)的哨兵对照、拒绝步骤定位与未扫描判读。
- 2026-12-31 补充[任务监督](global/pitfalls/bash-failure-propagation.md)中 Python 收尾失败的判定、部分完成对照和同入口自检。
- 2026-12-31 补充[临时文件身份核对](global/pitfalls/temp-file-identity.md)中 Vite 配置加载失败的判读、依赖隔离与写入位置复核。
- 2026-12-31 补充[Python 入口监督](global/pitfalls/bash-failure-propagation.md)的写端开启正测、双流完整性与逐轮清退核对。
- 2026-12-31 补充[前端 gzip 预算](domains/sisyphus/pitfalls/frontend-gzip-budget-toolchains.md)的跨版本逐块计量、引用名归因与加载证据边界。
- 2026-12-31 补充[Bash 任务监督](global/pitfalls/bash-failure-propagation.md)的命令替换纸面对照，区分输出、退出状态与终止锁。
- 2026-12-31 补充[Go 离线测试](disciplines/testing/go-offline-transport-verification.md)的比较表达式纸面对照，说明如何逐层核验未知输出与签出条件。
- 2026-12-31 补充[macOS 存储清理边界](global/pitfalls/macos-storage-cache-vs-state.md)，说明 Go 索引引用保护与复核、镜像映射查重、嵌套容量和属主隔离。
- 2026-12-31 补充[上线审查场景基线](domains/sisyphus/projects/release-review-high-risk-scenarios-baseline.md)，用同文异源和展示截断反例说明如何核对专项之外的阻断。
- 2026-12-31 在[离线测试的输出核验](disciplines/testing/go-offline-transport-verification.md#同次核对界面与日志里的动态编号)中补充同次三方比对、错序反例与旧批次未知的判定。
- 2026-12-31 在[离线测试的输出核验](disciplines/testing/go-offline-transport-verification.md#隔离-mysql-的告警为何被拒)中补充 MySQL 告警归因、隔离实例容量调整与新批收停核验。
- 2026-12-31 补充[部署记录与目标观测分开验](domains/sisyphus/refs/version-center-evidence.md#2026-12-31-部署记录与目标观测分开验)与[混合迁移账本逐项核对](domains/sisyphus/pitfalls/schema-cleanup-ledger-and-json-checks.md#2026-12-31-混合迁移账本逐项核对)，区分未知状态和摘要校验范围。
- 2026-12-31 补充[原件重试与撤权](domains/sisyphus/pitfalls/queued-runs-utc-lifecycle-and-log-integrity.md)虚构例子，分别核验对象、登记、单槽额度和下载权限。
- 2027-01-01 补充[Sisyphus 发布质量证据与重试定位](domains/sisyphus/refs/release-quality-attempt.md)，用虚构例子区分公告变化、锁范围、兼容补丁和分层验证。
- 2027-01-01 补充[换版补丁归属与路径裁剪](domains/sisyphus/pitfalls/deployment-patch-and-path-evidence.md)，用虚构双服务对照核验文件完整性、净路径归属边界、空结果和停止读取条件。
- 2027-01-01 补充[普通版撤权验收](domains/sisyphus/pitfalls/change-center-archive-and-direct-trace.md#普通版撤权后如何核对历史报告与部署绑定)，区分历史可读、部署解绑与服务端拒读，注明 App 安装选择与外部替身边界。
- 2027-01-01 补充[macOS 存储清理边界](global/pitfalls/macos-storage-cache-vs-state.md#分阶段核算-go-构建与实库占用)，记录 Go 落盘核验、同遍去重、分阶段采样与残留复查。
- 2027-01-01 补充 Sisyphus [初始化列表契约](domains/sisyphus/pitfalls/project-isolation-and-historical-evidence.md#初始化前核对项目列表结构)与[新建任务回执时序](domains/sisyphus/pitfalls/prototype-motion-acceptance.md#交换任务列表与创建回执的到达顺序)，区分真实启动请求、模拟响应和待验队列。
- 2027-01-01 补充 Sisyphus [部分回移时如何核对双端来源](domains/sisyphus/pitfalls/scan-and-release-evidence.md#部分回移时如何核对双端来源)，区分回移与换版净差、逐目标回执、报告生成和首次可查。
- 2027-01-01 补充 Sisyphus [取消首读后删除与错误恢复](domains/sisyphus/pitfalls/prototype-motion-acceptance.md#取消首读后删除与错误恢复)和[构建时生成的任务镜像绑定](domains/sisyphus/pitfalls/scan-and-release-evidence.md#构建时生成的任务镜像绑定)。
- 2027-01-02 补充脱敏演练示例与停止条件，见[触发器定义者与种子行校验](domains/sisyphus/pitfalls/schema-cleanup-ledger-and-json-checks.md#触发器定义者与种子行校验)、[如何核对手工保存人](domains/sisyphus/pitfalls/change-center-archive-and-direct-trace.md#如何核对手工保存人)、[跨时区复核缓存删除清单](global/pitfalls/macos-storage-cache-vs-state.md#跨时区复核缓存删除清单)。
- 2027-01-02 补充 Sisyphus [直接关联为空时怎样核对拣选](domains/sisyphus/pitfalls/deployment-patch-and-path-evidence.md#直接关联为空时怎样核对拣选)，区分拣选线索、保留空白的逐行差异、非文本变更、合入时序和上线授权。
- 2027-01-02 补充 [pnpm 离线副本的执行位与二进制版本核验](global/pitfalls/temp-file-identity.md#pnpm-离线复制后-esbuild-无法启动)和 [MySQL 执行计划解析、完整键长及锁范围对照](global/pitfalls/mysql-server-wrapper-datadir.md#explain-能解码却找不到表节点)。
- 2027-01-02 补充[macOS 的 Python 入口与导入检查](global/pitfalls/bash-failure-propagation.md#macos-上如何核对-python-入口)、[全新隔离库逐行对账](domains/sisyphus/pitfalls/schema-cleanup-ledger-and-json-checks.md#全新隔离库如何逐行核账)与[GitHub 右树截断反例](domains/sisyphus/pitfalls/deployment-patch-and-path-evidence.md#如何证明反例命中了右树截断分支)，分列复验方法和隔离运行证据。
- 2027-01-02 补充 Sisyphus [审查修订与部署替代](domains/sisyphus/pitfalls/scan-and-release-evidence.md#最新审查修订与在用部署)、[跨项目回执的 404 契约](domains/sisyphus/pitfalls/scan-and-release-evidence.md#跨项目读取回执为何返回-404)及 [Go 测试的双流判读与清退核验](disciplines/testing/go-offline-transport-verification.md#独立测试二进制的输出与清退)。
- 2027-01-02 补充离线验证方法，见[套接字负例的权限拒绝判定](disciplines/testing/go-offline-transport-verification.md#套接字负例如何判定权限拒绝)、[隐藏预览如何干扰故障注入](domains/sisyphus/pitfalls/prototype-motion-acceptance.md#隐藏预览如何干扰故障注入)与[迁移清单摘要如何按字节复算](domains/sisyphus/pitfalls/schema-cleanup-ledger-and-json-checks.md#迁移清单摘要如何按字节复算)。
- 2027-01-02 补充[两轮构建前的绑定核差](domains/sisyphus/pitfalls/scan-and-release-evidence.md#构建时生成的任务镜像绑定)、[旧回执的来源判定](domains/sisyphus/pitfalls/scan-and-release-evidence.md#脚本提交可解析时怎样核对应用来源)和[候选补丁归属](domains/sisyphus/pitfalls/deployment-patch-and-path-evidence.md#直接关联为空时怎样核对拣选)，区分最终输入、逐目标交存与自审时效。
- 2027-01-02 补充[运行前二进制摘要不符时如何续验](global/pitfalls/temp-file-identity.md#运行前二进制摘要不符时如何续验)，区分异常原物、异盘保全件与执行镜像，按前序回执续验。
