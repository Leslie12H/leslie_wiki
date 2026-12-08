---
name: vidmuse-playground-oss-entrypoints
type: reference
created: 2026-11-18
updated: 2026-12-08
tags: [sisyphus, vidmuse, oss, deployment]
links: [sisyphus, vidmuse-admin]
---

# VidMuse Playground OSS 配置查证入口

相同的 bucket 出现在开发配置、Admin 视频预览校验和 Sisyphus 发布文件中。开发配置与运行时配置即使一致，也要向实际区域的 OSS 验证凭证是否可用。

判断 Sisyphus 实际使用哪套配置时，先看 `sisyphus/deploy/README.md` 的 GitHub Secrets 到 Kubernetes Secret 映射，再看 `deploy/k8s/base/configmap.yaml` 的 bucket 和区域，以及 `deploy/k8s/base/api.yaml`、`deploy/k8s/base/worker.yaml` 的 `secretKeyRef`。发布脚本在 `scripts/release/deploy.sh` 的 `apply_oss_secret` 中建立映射。以部署集群的 Deployment 和 ConfigMap 回读为准。

2026-11-18 只读复核时，API 和 Worker 都指向部署文档对应的 OSS Secret，部署的 ConfigMap 指向目标 bucket。对本地与运行时的凭证做内存比对，两者相同。分别向目标区域的 OSS 发起 `ListObjectsV2` 均返回 `403 InvalidAccessKeyId`。复核时只请求目标 bucket 所需前缀，记录状态即可。

`vidmuse-admin/apps/admin/service/oss.py` 的 `video_preview_source_url` 用于校验预览 URL。查 Admin 的签名配置从同文件的 `OSSService.__init__` 开始。

## 2026-11-18 凭证更新与验证

从 Dev 和 Staging 的现行 Deployment 查到 Admin、Aion Manager 和 VidFlow 的配置来源，并以实际 bucket 字段为准筛选。对同一 bucket 的 AK/SK 做内存去重后，确认有一对不同于旧 Sisyphus 凭证的候选。向新加坡 OSS 做只读验证时，V1 和 V4 签名均返回 `200`。配置对象的更新时间只能用来定位现行来源，不等于密钥签发时间。

更新 Sisyphus 时应核对 `.github/workflows/release.yml` 和 `.github/workflows/deploy-existing.yml` 中引用的 GitHub Actions Secrets，并确认 repo 与 environment 的实际存放层级。发布脚本会重新写入集群 Secret，因此凭证同步同时覆盖 GitHub 来源与上线配置。2026-11-18 的更新使用已经校验过的候选，更新 GitHub 仓库级 Secrets 和集群 OSS Secret，回读后使用 Sisyphus 自身的 OSS 前缀验证。

API 和 Worker 将 Secret 注入进程环境，变更后需替换两者 Pod。API 可滚动更新，单副本 Worker 使用 Recreate 策略。更新后核对新 Pod 的就绪状态、进程实际使用的凭证以及 OSS 请求结果。本次 API 两个副本和 Worker 一个副本均就绪，进程内凭证与更新后的 Secret 一致，按 Sisyphus 前缀进行只读访问均返回 `200`。已经启动且以环境变量注入凭证的 Runner 不会自动刷新凭证。

## 2026-12-02 pytest 全通过后产物上传被拒绝

**Why：** `online / ui-full` 的告警显示失败且用例计数为零。Runner 已完成 44 条用例并生成 JUnit 和 HTML。第一次 OSS `PutObject` 返回 `403 InvalidAccessKeyId`，响应明确指向 AccessKey 停用，RAM 控制台也确认该 Key 已禁用。容器因上传异常退出，平台没有拿到可导入的结果。

**How to apply：** 先把 Sisyphus 的日志尾部与 ACK Pod 的容器原始日志对齐，核对 pytest 汇总、报告生成、首个上传请求和 OSS 错误码。只按脱敏标识核对 RAM 主体与 Key 状态。轮换应同步发布工作流实际读取的 GitHub Actions 密钥层级和集群 Secret。确认新 Pod 使用新配置后，重试同一 Run，验收 JUnit 入库、用例计数、产物读取和最终状态。权限范围对照现行 bucket 前缀及生产消费者的读、写、删除和元数据调用。

证据入口：[Run 原始 Attempt](https://sisyphus.sandaii.cn/#/projects/1/execution/runs/RUN-20261202-0004?attempt=1&section=logs) · [ACK Runner 容器日志](https://cs.console.aliyun.com/#/k8s/cluster/c8537cc4bdbe246968912d1aaefa38832/v2/workload/pod/sisyphus/sisyphus-run-20261202-0004-1-4md6s/log?type=pod&region=ap-southeast-1&ns=sisyphus)。

## 2026-12-04 暂停定时测试和恢复范围

**Why：** `RUN-20261204-0008` 告警仍显示零用例，Runner 日志有 43 条通过和 1 条失败。失败用例等待停止后发送的后续消息，120 秒内未收到完成回复。日志又记录了开始上传首个产物，未回读当次 OSS 原始拒绝码。用例失败与报告未入库应各自验收。

**How to apply：** 在执行中心的触发策略按项目回读 `GET /api/v1/schedules?project_id=...`，保留变更前启用的 ID，使用单条 `pause` 操作，再回读启用数和下次计划时间。修复后先通过新 Attempt 验收 OSS 上传、报告读取和用例入库，再恢复本次暂停的 ID，回读启用状态。

2026-12-04 按用户要求暂停的恢复清单为 Vidmuse 项目 `1` 的 `54`（prod 定时巡检）、`56`（埋点巡检）、`64`（Dev 接口巡检）和 `69`（Musi 线上巡检）。暂停后 Vidmuse 的 8 条计划均停用，Nexplay 当时无定时计划。上线前复核当前清单与用户后续指令。[定时触发策略](https://sisyphus.sandaii.cn/#/projects/1/execution/trigger-policies/schedules) · [12 月 4 日 Runner 日志](https://sisyphus.sandaii.cn/#/projects/1/execution/runs/RUN-20261204-0008?attempt=1&section=logs)。

### 2026-12-04 OSS 恢复与后续回复断言

GitHub `production` 新增同名 Secrets 后，ACK Secret 仍可能保留旧值。此次在 ACK 新开详情页回读实际数据，确认 AccessKey ID 已更换后，只重新部署 API 和 Worker。API 两个副本和 Worker 一个副本就绪，新 API 读取历史 JUnit 返回 HTTP 200。

`RUN-20261204-0008` Attempt 2 的 OSS 上传阶段通过，JUnit 与 HTML 读取均为 HTTP 200，用例结果 API 和 JUnit 均确认 44 条用例、43 通过、1 失败。`test_stopped_thread_message_persists_after_refresh[chromium]` 的停止、草稿恢复和发送步骤均通过，失败步骤是等待本轮助手回复正文包含随机 `RESUME_…` 确认码。失败现场截图显示助手已回复无法按给定原文回显，正文未包含确认码。`assistant/done` 只表示消息已完成，120 秒是等待符合断言的回复的预算。若要进一步归因，沿当轮服务端记录区分产品策略与模型行为。此次定时计划继续暂停，回读启用数为 0。[复跑日志](https://sisyphus.sandaii.cn/#/projects/1/execution/runs/RUN-20261204-0008?attempt=2&section=logs) · [失败现场](https://sisyphus.sandaii.cn/api/v1/runs/RUN-20261204-0008/artifacts/31188/content?project_id=1)。

## 2026-12-06 停止后继续对话的用例口径

**Why:** 用户确认当前助手不会按要求原样回显确认码。这条回归覆盖停止生成、刷新恢复草稿、原样发送和继续获得回复。固定文字回显会把模型回复内容与此功能链路耦合。

**How to apply:** 在同一 Thread 发送普通的文字追问，沿用户消息所在轮次查找此前不存在、已完成且正文非空的助手回复，排除工具调用、旧轮次和下一用户轮次，再核对 Thread 回到 `waiting`、实际回复在新消息区域可见且输入框可编辑。`sandai_test` 中沿 `tests/ui/thread/test_thread_p0.py` 与 `tests/ui/pages/thread_page.py` 回查。此案改动在本地通过相关单测和 Chromium 离线页面验证，线上复跑与定时计划生效查实际测试提交。

2026-12-06，[sandai_test PR #86](https://github.com/world-sim-dev/sandai_test/pull/86) 已合入 `main`，合并提交 `a73f21d`。按该提交在 `online / ui-full` 只选目标 Chromium 用例，`RUN-20261206-0016` 的 pytest、用例结果 API、JUnit 均记录 1/1 通过。步骤产物确认草稿恢复、原样发送、收到本轮完成回复并回到 `waiting`、页面显示回复均通过。JUnit 和 HTML 可读。[Sisyphus 单用例验收](https://sisyphus.sandaii.cn/#/projects/1/execution/runs/RUN-20261206-0016?attempt=1&section=logs)。

### 2026-12-06 定时执行仍选到旧用例索引

**Why:** 指定 SHA 的单跑能直接验收修复，但带套件用例选择的定时执行沿 `with_indexed_commit` 读取分支最近成功索引。`RUN-20261206-0025` 在北京时间 18:00 仍绑定 `dea2cb16`，因此继续执行旧确认码断言。`main` 的旧索引是手工生成，仓库启用了自动扫描选项，但 Sisyphus 项目没有配置 GitHub Webhook 密钥，GitHub 仓库的 Push Webhook 也未指向用例索引入口。

**How to apply:** 先用失败用例的 Thread ID、实际 Run 提交与触发方式定位版本。将 GitHub `main` 对照 Sisyphus 仓库分支的 `latest_indexed_commit_sha`。触发目标仓库分支的索引扫描，等 revision 完成后，发起单用例且不传 `commit_sha` 验证默认解析，随后用下一条定时 Run 的实际 SHA 确认周期触发。此案扫描 revision `118` 已回读为 `a73f21d`。[旧定时 Run](https://sisyphus.sandaii.cn/#/projects/1/execution/runs/RUN-20261206-0025?attempt=1&section=logs) · [默认版本解析复跑](https://sisyphus.sandaii.cn/#/projects/1/execution/runs/RUN-20261206-0026?attempt=1&section=logs)。

### 2026-12-06 折叠的过程消息与最终回复

**Why:** `RUN-20261206-0026` 已选到 `a73f21d` 并收到本轮完成回复，页面截图也显示了最终回复。旧判定选中了同轮先于工具调用的第一条助手过程消息，该条文字在会话里默认折叠，导致可见性断言失败。

**How to apply:** 对照结果步骤、等待的定位器文本和失败截图。用例在当前用户轮次内选择最后一条已完成、有正文、非工具调用的助手消息，再校验页面显示。[本轮失败截图](https://sisyphus.sandaii.cn/api/v1/runs/RUN-20261206-0026/artifacts/35262/content?project_id=1) · [修复 PR #87](https://github.com/world-sim-dev/sandai_test/pull/87)。

2026-12-06，PR #87 合并提交为 `0caed44`，`main` 索引 revision `119` 已完成。单用例 `RUN-20261206-0028` 未指定分支或提交，实际选到 `0caed44`，线上结果为 1/1 通过。报告和步骤产物均可读取，确认草稿恢复、收到本轮回复并回到 `waiting`、最终回复可见。[Sisyphus 验收结果](https://sisyphus.sandaii.cn/#/projects/1/execution/runs/RUN-20261206-0028?attempt=1&section=logs)。

### 2026-12-08 卡片渲染与原始消息正文

**Why:** `RUN-20261208-0022` 用的是 `0caed44`。目标用例已经收到本轮完成回复并回到 `waiting`，失败截图和无障碍快照均显示视觉母题正文及「等待用户确认中」。旧断言直接从原始助手消息取最长词组，选中了渲染成卡片的 `SingleSelectCard`；12 月 7 日另有同类失败选中默认折叠的过程消息。

**How to apply:** 沿本轮用户消息边界读取已完成、有正文的助手消息，保留同轮候选，排除旧轮次、工具调用和未完成消息。从原文去掉卡片 MDX 和 Markdown 链接地址，再在追问对应的聊天区域匹配实际可见正文。离线 Chromium 覆盖文字与卡片混排、独立卡片、折叠消息以及旧回复隔离。合入后等 Sisyphus 用例索引完成，用默认选版单跑并核对实际 SHA。[失败执行](https://sisyphus.sandaii.cn/#/projects/1/execution/runs/RUN-20261208-0022?attempt=1&section=logs) · [PR #88](https://github.com/world-sim-dev/sandai_test/pull/88)。

2026-12-08，[PR #88](https://github.com/world-sim-dev/sandai_test/pull/88) 合入的 `63e37f1` 已完成索引 revision `120`。线上 `RUN-20261208-0023` 按默认选版自动使用该提交，目标 Chromium 用例 1/1 通过，JUnit、HTML 和步骤产物可读，草稿恢复、等待完成、正文可见均通过。[单用例验收](https://sisyphus.sandaii.cn/#/projects/1/execution/runs/RUN-20261208-0023?attempt=1&section=logs)。
