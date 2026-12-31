---
name: release-review-high-risk-scenarios-baseline
type: project
created: 2026-12-22
updated: 2026-12-31
tags: [sisyphus, release-review, scenarios, coverage, vidmuse, sandai-platform]
links: [github-receipt-and-deployment-evidence]
---

# Sisyphus 首批高频高风险上线审查场景基线（项目 1 & 项目 3）

基于 2026-12-22 只读跨业务域协同盘点（项目 1 VidMuse 14 仓 30 个发布单元、项目 3 模型与开放平台 5 仓 16 个服务/制品），沉淀首批可直接接入 Sisyphus 变更分析（PR #183）与按仓/分支精确选例（PR #182）的 **15 项高风险上线审查场景**，并明确自动化入口指针与覆盖盲区。

**使用目的** 仅靠全量单仓用例列表或单次 PR 摘要无法让团队直接信任 Sisyphus 做上线审查；必须以「业务场景 → 涉及仓库/服务 → 风险点 → 自动化入口与覆盖盲区」为统一索引，将自动化用例、变更风险与人工验证清单绑定到同一份审查对象上。

**核对方法**
- 使用时先核对[发布依据](../pitfalls/github-receipt-and-deployment-evidence.md)，再从各项目当前场景与用例关联中选例，避免按历史清单重复初始化。
- 所有 `sandai_test` 用例编号、路径或 `nodeid` 必须以目标环境最新 `succeeded` 扫描修订逐项匹配，不得把静态清单直接视作已上线执行或已覆盖。
- 标注为「覆盖盲区」的链路，在 Sisyphus 变更审查中应默认提示为 `uncovered_risk` / 人工核验项，不静默放行。

### 怎样判断是否只剩专项阻断（2026-12-31）

**Why**　展示文字不能唯一确定来源。虚构例中，专项甲与普通检查丙都能报「缺少回执」。若只展示前两条，来源列表〔甲、乙〕和〔甲、乙、丙〕都显示「缺少回执、待复核」。前者恰好两条，未截断，后者漏了丙。按字串删除「缺少回执」会连丙一起删掉。

**How to apply**　分别回答三个问题。

1. **应测什么？** 同一位置可命中多条规则。按冻结的规则修订和规则条目逐条核对必测项，不能按位置去重。
2. **实际测了什么？** 逐项核对同一候选版本和环境的[执行回执](../pitfalls/github-receipt-and-deployment-evidence.md)。命中规则不能证明已执行。
3. **能排除其他阻断吗？** 在合并、去重和截断前，给每条原因绑定来源类型、修订和条目，专项再关联冻结必测项。只有完整清单逐条归因后，才能排除其他阻断。若仅有截断结果、原始数据丢失或有未归因项，其他阻断数记为未知，不能填零。

---

## 一、项目 1：VidMuse（首批 8 项高风险场景）

前 7 项对齐 `case-structure-and-traceability-redesign` 已拍板场景域，第 8 项为双区跨仓发布横切门禁：

| # | 场景名称 | 涉及仓库/服务 | 核心链路与高发回归风险 | 现有自动化入口（指针） | 明确覆盖盲区 |
|---|---|---|---|---|---|
| 1 | 账号登录、白名单准入与双区会话隔离 | `vidmuse-zeus`、`vidmuse.ai`（webapp / musi-mobile-ios）、`vidmuse-admin` | Google / Apple（含无邮箱 Subject + 后绑邮箱）/ Discord OAuth / 手机滑块 → 白名单审批 → 双区会话隔离与退出清理；高发：Apple Bundle ID/无邮箱绑定冲突、Ingress 503、白名单误拦、Cookie 串环境、登录埋点漏报 | `sandai_test`: `tests/ui/auth/*`、`tests/ui/analytics/test_new_user_login_tracking.py`、`tests/api/integration/user_services/`、`automation/checks/test_profile_*.py`（markers: `module_auth`, `module_user_services`, `priority_p0`）；仓内 `vidmuse.ai/scripts/ci/check-musi-domain.sh` | Apple 无邮箱+后绑邮箱真实 OAuth、`cn_beta`/`cn_online` Cookie 与回调隔离、`musi-mobile` iOS 原生登录审批 |
| 2 | 对话/线程创建、Musi Agent 执行与多轮续跑 | `vidmuse.ai`、`vidmuse-zeus`、`aion`（manager/runner/sandbox/sidecar/vidflow/vidmcp）、`vidmuse-plugins`、`vidmuse-services`（memory/user-event-center） | 发消息/传素材 → Zeus `/api/v2/threads` relay 与预扣 → Aion 调度 Runner/Sandbox/插件/记忆 → 流式回复、满意度卡片与中断续跑；高发：Zeus↔Aion 契约断链、欠费充值后 Planner 无法续跑、Runner/Sandbox 与 ConfigMap 版本错配、插件同步未生效 | `sandai_test`: `tests/ui/thread/*`、`tests/api/integration/thread/`、`automation/api/workflows/thread/`、`automation/checks/test_thread_contract.py`、`tests/vidmuse2_agentic/`（markers: `module_thread`, `priority_p0`, `business_api`, `business_ui`） | 充值后 Planner 自动续跑、ACS `SandboxSet` 池与 Runner/Sidecar 协同升级、`vidmuse-plugins` 发布生效验证 |
| 3 | 自由画布编辑、多模态媒体生成与上游模型路由 | `vidmuse.ai`、`vidmuse-zeus`、`aion`（manager/vidflow/vidmcp/static-file-server/media-v2）、`vidmuse-services`（asset-meta-server）、`vidmuse-admin`、`music_analyzer` | 画布编辑与 DSL 保存 → 生图/生视频/`draw-audio` → 模型路由与审核 → 资产登记与预览回显；高发：Magi-2 单图首帧误判、多候选/多音频幂等去重失效、频繁 `update_dsl` 丢数据、外链响应头错报、CDN 路径错配 | `sandai_test`: `automation/ui/test_canvas_web.py`、`automation/checks/test_{canvas_*,image_generation,video_generation,generation_*,media_regression}.py`、`tests/ui/upload/test_upload_p0.py`、`tests/tools/test_suno.py`、`tests/mv/test_mv_workflow.py`（markers: `module_upload`, `mv_flow`, `tools`） | `draw-audio` 新链路、`music_analyzer` GPU 链路、国内 `media-v2` 资产预览 |
| 4 | 商业化计费、支付结算、积分流水与墨菲斯模板定价 | `vidmuse-zeus`、`aion`（manager）、`vidmuse.ai`、`vidmuse-admin` | 商品目录 → Stripe / Apple IAP / 支付宝订阅与积分包 → 墨菲斯固定价/0 积分限免报价 → 预扣/实扣/失败退款 → 积分流水与兑换码；高发：缺参数漏计费、产物与实扣不一致、0 积分限免前后端校验不一致、支付回调重入重复入账 | `sandai_test`: `tests/ui/pricing/test_pricing.py`、`tests/ui/analytics/test_purchase_tracking.py`、`automation/ui/credits/*`、`automation/checks/test_credit_*.py`、`tests/redemption/test_redemption_code_scenarios.py`（markers: `module_pricing`, `analytics`） | Stripe/支付宝/IAP 沙盒回调到权益闭环、生成失败自动退积分与实扣对账、墨菲斯定价四仓联动 |
| 5 | 时间线成片渲染、导出与跨端下载交付 | `vidmuse.ai`、`vidmuse-zeus`、`aion`（manager/vidflow/static-file-server/media-v2）、`vidmuse-services`（asset-meta-server/vidmuse-cli） | DSL 成片 → 时间线预览 → 渲染执行 → 桌面/移动端下载与埋点或 CLI 拉取；高发：预览时长与导出混流版本不一致、成片/下载静默断链、分镜与产物不同步、`vidmuse-cli` 公开发布失败 | `sandai_test`: `automation/ui/musi_download/*`、`automation/checks/test_musi_download.py`、`tests/vidmuse2_agentic/test_final_video_detection.py` | 时间线预览 vs 导出成片音画时长核验、真实下载文件完整性校验、`vidmuse-cli` 分发回归 |
| 6 | 首页运营位、模板/灵感库、实验分流与公网增长站点 | `vidmuse.ai`、`vidmuse-admin`、`vidmuse-ab-test`、`vidmuse-landing`、`vidmuse-blog`、`vidmuse-help-center`、`Vidmuse-App` | 落地页/博客/帮助中心 → 首页运营位与预填 → 双区 A/B 实验分流 → 模板复刻；高发：同名视频模型错配画布输入、预填多候选复跑异常、双区实验漂移、落地页/博客主干直发 prod 破损 | `sandai_test`: `tests/ui/home/*`、`tests/ui/thread/test_{home_p0,musi_inspirations}.py`、`automation/{ui,checks}/test_web_extended.py`、`tests/ui/compatibility/`（markers: `module_home`, `module_compatibility`, `responsive`, `cross_browser`） | `vidmuse-ab-test` 双区分流、`landing`/`blog`/`help-center` 发布后冒烟、Admin 运营位→主站联动 |
| 7 | 管理后台核心运维、评测与监控告警自闭环 | `vidmuse-admin`（admin/analytics-worker）、`vidmuse-monitoring-mcp`、`vidmuse-data-dashboard`、`vidmuse-zeus`、`aion`、`vidmuse-services`（otel-collector） | Admin 配置/权限 → Test Center V2 与模型组评测 → Analytics Worker 与大盘 → 监控告警自闭环；高发：Analytics 回填打满 PolarDB、读路径超时、定时报表死配置、监控窗口口径矛盾、探针失效导致失明 | `sandai_test`: `tests/api/integration/admin_console/`、`automation/api/integration/admin_console/`、`automation/checks/test_model_evaluation.py`（markers: `module_admin_console`, `module_platform`）；仓内 `admin-test.yml`、`verify-prod-business-metrics.yaml` | Admin UI 回归、Analytics Worker 慢查询护栏、`data-dashboard` 双区一致性、监控告警 E2E canary |
| 8 | 双区（海外 + 上海国内）跨仓发布契约与基础设施隔离门禁 | 全部双区发布仓（`vidmuse-zeus`、`aion`、`vidmuse-services`、`vidmuse.ai`、`vidmuse-admin`、`vidmuse-ab-test`、`music_analyzer`、`vidmuse-data-dashboard`） | 多仓联调发布 → HK 构建 + 上海 ACR 同步 → `cn-staging` 验收 → `cn-prod` & 海外 `prod` 滚动；高发：`head_sha` 与实发 `image_tag` 分离、非生产误指生产/旧集群、跨仓发布顺序倒置 | 各仓 CI 门禁（`shanghai-deployment-check.yml`、`hotspot23-check.yml`、`manager-deploy-check.yml`、`vidmuse-cn-dev-check.yml`、`admin-shanghai-check.yml` 等）；`sandai_test`: `tests/api/integration/platform/`、`tests/meta/` | 跨仓发布依赖顺序自动门禁、国内 `cn_beta`/`cn_online` 实跑基线、`sand-sh-prod` 只读版本回读通道 |

---

## 二、项目 3：模型与开放平台（首批 7 项高风险场景，上海/美西双区）

依据 `~/Documents/ChatGPT/model-coverage-20261221/matrix.tsv` 业务编号（`sandai_test/model_open_platform/plans.json` 与 `nodeid-map.tsv` 须按目标环境及扫描版本逐项核对，不视作已上线执行）：

| # | 场景名称 | 涉及仓库/服务 | 核心链路与高发回归风险 | 业务编号 / 自动化入口指针 | 明确覆盖盲区 / 待确认项 |
|---|---|---|---|---|---|
| 1 | 控制台与 OpenAPI 素材上传、查询与引用生成 | `sandai-website`、`zeus`（OpenAPI） | 控制台与 OpenAPI 素材上传 → 查询 → 引用生成；高发：格式/大小边界校验回归、错误码映射错位 | `TC-OPENAPI-01` / `02` / `04`（`sandai_test/model_open_platform/` 按扫描修订匹配） | 需按上海/美西双区分别核对媒体边界与错误码 |
| 2 | 在线提交 → Dispatcher → Athena 回调释放与并发配额 | `zeus`（OpenAPI / Dispatcher）、`athena` | 在线提交 → Dispatcher 占槽派发 → Athena 执行 → 回调释放槽位；高发：超并发放行、空槽久不递补（隔离复现曾超 200ms） | `TC-OPENAPI-03`、`QUOTA-01` / `02` | 双区高并发下递补延迟与真实槽位释放监控需结合隔离压测/线上观测 |
| 3 | Athena 预处理审核与增强 fail-closed 拦截 | `athena` | 输入图片预处理审核与增强；高发：不支持图片格式/异常输入未停止提示，反而静默降级切备用路径继续执行 | `TC-PREPROC-02`（待修） | `TC-PREPROC-02` 当前待修复，尚不可作为自动放行通过凭证 |
| 4 | 计费、价卡折扣、自动时长补扣退余与欠费隔离 | `zeus`、`zeus-admin` | 价卡/折扣配置与导出 → 自动时长补扣退余 → 欠费隐藏视频 → 失败退款幂等；高发：补扣退余算错、欠费仍暴露产物、失败重复退款 | `TC-BILLING-03` / `04` / `06` / `08` | 多组织差异价卡需按真实组织配置实测 |
| 5 | Batch 离线受理 → Athena 闲时执行 → 下载清单 | `zeus`（Batch）、`athena` | Batch 批次受理 → 闲时调度执行 → 产物与下载清单交付；高发：只受理不执行、到期未退费或清单缺失 | `TC-BATCH-01` / `03` / `04` | 双区 staging 9 笔历史实测仅证到期退款，完整闲时执行与产物下载闭环仍待实证 |
| 6 | 模型配置、配额变更与人工退款操作幂等 | `zeus-admin`、`zeus` | 后台修改模型配置、组织配额与发起人工退款；高发：并发保存互相覆盖、重复触发退款 | `TC-ADMIN-05` / `06` / `08` | 并发编辑冲突与多管理员并发退款幂等需覆盖双区后台 |
| 7 | Athena Notify → Zeus 终态回执与故障恢复 | `athena-admin`（Notify）、`zeus` | 终态回调推送至 Zeus；高发：连续 503 后同 ID 顺序阻塞导致后续回执积压（PR #937 隔离复现） | PR #937 隔离复现 | **缺自动化用例映射**（当前为纯盲区，需补齐自动化回挂） |
