---
name: feishu-engineering-agent
type: reference
created: 2026-11-10
updated: 2026-12-26
tags: [maxwell, feishu, github, codex, agent, context]
links: [maxwell, sandai-api-platform-development-entrypoints, sandai-inference-concurrency-dashboard-entrypoints]
---

# 飞书研发 Agent 与跨渠道工作项

**Why**

在飞书讨论里直接交办，Agent 可以回读需求、补充意见和确认结论。研发工作还会延续到 GitHub PR 和 CI，因此需要独立的工作项记录来关联各处的证据、任务状态和授权。业务仓库、群和试点执行底座由用户选定。截图中的仓库和开票讨论是体验参考。

## 查证入口

- 原型设计和范围查 [DeepSeek 原型 README](https://github.com/deepseek-ai/dsh-superagent-prototype)、[领域模型](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/001-domain.md) 与 [部署文档](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/006-deployment.md)。微信原文在本次访问时触发验证，正文未读到。参考实现的 Ticket、外部话题与执行 Session 各有生命周期。
- 飞书事件订阅、群历史、文档授权分别查 [长连接](https://open.feishu.cn/document/ukTMukTMukTM/uYDNxYjL2QTM24iN0EjN/event-subscription-configure-)、[群聊及话题历史](https://open.feishu.cn/document/uAjLw4CM/ukTMukTMukTM/reference/im-v1/message/list) 和 [云文档能力](https://open.feishu.cn/document/ukTMukTMukTM/uUDN04SN0QjL1QDN/docs)。触发权限、群历史权限和文档可见性分别核对。收到 @ 事件只证明有这条消息；以应用身份读群历史还需确认机器人入群和群消息权限。
- Maxwell 仓库从 `docs/operations/chat-gateway.md`、`docs/architecture/agent-server.md` 的 Chat 章节，以及 `apps/studio/src/pages/docs/content/tools/channels.md` 查渠道配置。原生 `platform` 的当前渠道读取沿 `services/agent-server/internal/modules/chat/application/capabilities.go` 查授权，再到 `services/chat-gateway/internal/feishu/message_history.go` 查飞书 API 调用。显式引用的飞书文档和 GitHub 仓库工具查 Studio 的 `tools/feishu.md`、`tools/github.md`。
- 多人、多话题归属查 `services/agent-server/internal/modules/chat/contract/types.go` 的 `InboundEvent.ScopeID`，区分选中话题后按需读取的范围与 Runtime Thread 复用的范围。查 `services/chat-gateway/internal/gateway/gateway.go` 的群白名单和 @ 过滤，核对空白名单、@全员和私聊的实际行为。
- PR 跟进和 CI 可查 [GitHub Webhook 事件](https://docs.github.com/en/webhooks/webhook-events-and-payloads) 与 [GitHub App 权限](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/choosing-permissions-for-a-github-app)。接续时同时校验仓库、PR 与 head SHA。归属不明确的事件进入人工选择，避免按群、关键词或分支名推断写入目标。

## 本地 Codex 作为执行器

2026-11-10 补查公开原型的 [运行装配](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/src/app/runtime.ts#L128) 和 [执行说明](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/003-execution.md)。公开版装配的是 DeepSeek Harness 的 `DshExecutor`，用 DSH Session 跑 Router 和每个 Ticket 的 Worker。Worker 能执行本机命令。通过命令再委派给其他 CLI 属于另行集成，截图无法确认本机部署有没有这种定制。

**How to apply**

以本地 Codex 为执行核心时，可在 Mac 上独立运行飞书接入和任务调度进程。接入层回读授权话题，调度层持有工作项、允许的仓库和操作范围，Codex 在对应工作区处理代码。按工作项保存准确的 Codex Thread ID、工作区和来源绑定。新任务启动独立会话，后续飞书消息或 PR 事件用该 ID 续跑，禁止用最近一次会话猜归属。不同工作项可并行，同一工作项的修改串行。发消息、推送和 PR 创建交由受控的交付步骤。

首个本机试点可用 `codex exec --json` 捕获 `thread.started` 和终态，按明确 ID 执行 `codex exec resume`。需要嵌入式调用可选 Codex SDK；需要在运行中追加输入或中止时，查 App Server 协议。公开 DeepSeek 原型可供参考工作项与 Router 设计，Maxwell 也可作为日后复用的渠道层。本轮仅核对本机 CLI 命令和文档。 [Codex 非交互模式](https://learn.chatgpt.com/docs/non-interactive-mode) · [Codex SDK](https://learn.chatgpt.com/docs/codex-sdk#typescript-library) · [Codex App Server](https://learn.chatgpt.com/docs/app-server#api-overview)

## DeepSeek 公开原型源码复查

2026-11-10 核对 [`8c32a9dc` 源码](https://github.com/deepseek-ai/dsh-superagent-prototype/tree/8c32a9dc5d72c033816c6a8110b37f40cf94fba4)，包括核心状态机、两种来源、执行和回复实现，阅读关联测试。运行证据需另做联调。

- 工作项归属查 `src/core/intake.ts`、`src/core/evals.ts`、`src/core/tickets.ts`。Trigger 去重后先向订阅者分发；关联仅供找证据，订阅决定后续消息去哪。Worker 可把超范围的追问交回路由。普通结束和人工停止具有不同的续作条件。
- 触发和取上下文查 `src/sources/feishu-trigger.ts`、`feishu-loops.ts`、`feishu-read.ts`。消息 ID 负责去重，群和根消息负责归属；实时流、历史补读和订阅轮询使用同一事件身份。保留授权来源与分页边界，后续按工单订阅读取，无需每条回复都 @。
- GitHub 查 `src/sources/github.ts`、`github-pull.ts`。通知、已绑定 PR 的评论和当前 head 的 CI 状态由轮询驱动。PR 绑定验证来源 PR 或智能体身份及分支归属；首次 CI 观测建立基线。独立版本可由交付进程记录准确的 PR 回执。
- 工作授权查 `docs/002-authorization.md`、`src/policy.ts`。推断式接单分关闭、仅观察与自动执行。上下文订阅不会扩大 Mandate。独立版本的写操作在执行前按当前授权与目标复核。
- 恢复查 `src/core/ports.ts`、`src/executor/dsh.ts`、`src/app/outbox.ts`、`src/sources/feishu-channel.ts`。Assignment 的输入投递、运行和外部回复有不同回执。回复持久化后重试，飞书用幂等键，GitHub 评论用标记回查。
- 宿主边界查 `src/app/runtime.ts`、`src/app/sessions.ts` 和 `docs/006-deployment.md`。领域层有 Executor 端口；实际装配还绑定 DSH Session、工具、事件和生命周期。原型的账号包装和独立工作目录不构成进程隔离，部署文档声明两类 Session 均以操作系统用户的全权限运行。

**How to apply**

以原型的事件去重、工单订阅、授权和可恢复交付为参考。首版可用确定性的工单路由与独立 Codex 执行适配器。飞书话题、工作项、Codex 会话三种标识分别记录；收到消息后先区分可见性、既有任务的上下文和发起新动作的授权。个人工作机的试点优先用专用执行身份、最小凭据和隔离工作区。

## 本机试点验证入口

2026-11-10 建立独立项目 `~/Downloads/sandai-code/feishu-codex-agent`。验收入口见项目 README、`pnpm test` 与 `pnpm demo --real`。真实 Codex 两轮验证使用模拟飞书事件与合成 Git 仓库，分别查代码、按准确会话 ID 续跑。专用机器人与私有测试群已创建。飞书长连接先连通，群历史读取另报 230027，经用户确认开通 `im:message.group_msg` 后预检通过。真实话题首轮 @ 与第二轮无 @ 追问均调用本机 Codex，SQLite 记录同一工单的两条成功回复，飞书话题回读均可见。试点群、应用、工作项和交付状态沿项目 `config.json` 与 `.state/` 回查。

**Why**

一台机器的 PATH 可能同时命中较旧的 Homebrew 二进制和动态解析 latest 的 CLI 包装器。版本差异会改变 `--content -`、dry-run JSON 和事件输出。Codex 的 `exec` 与 `exec resume` 也有各自的参数集。

**How to apply**

固定并验证可执行文件路径和版本，用回复 dry-run 检查请求体、bot 身份和幂等键。真实模型烟测至少覆盖新建和续跑两轮，避免把首轮成功当成接续成功。用只读权限配置对照验证仓库内可读、仓库外拒绝。凭据和租户状态从专用 lark-cli 配置与飞书开放平台回查。

## 试点顺序

1. 用一个获授权的测试群和一个只读仓库，验证机器人能从当前话题中还原前文、区分已确认结论与待确认项、查到代码依据并在原话题回复。用权限不足、不同话题和重复事件做对照。
2. 用稳定工作项 ID 关联飞书话题、PR、执行 Thread 与 GitHub 分支。可让同一话题存在多个工作项，后续消息按明确绑定续作，歧义时请人选择。写操作由本次请求、操作者和仓库策略共同授权，历史消息、文档、PR 评论正文和 CI 日志按证据处理。
3. 有写权限后先跑单个工作项的隔离工作区、测试、Draft PR 和原话题回执。PR 评论接续通过后再加已绑定 PR 的 CI 失败诊断。先观察诊断是否准确，再启用有次数上限且复核当前 head 的修复提交。

**How to apply**

先证明飞书上下文能改善一次真实交办，再扩大到工作项并行和跨渠道写入。分别验证同一人发起两件事、不同人补充同一件事、重放同一事件、旧提交的 CI 结果迟到。回复用可回查来源，先核对目标话题、目标 PR 和结果受众。撤回试点时先停入口，再检查在途任务与外部回执。

2026-11-10 在 Maxwell 本地 checkout `863b9acfc` 执行 `GOCACHE="$PWD/.tmp/go-cache" go test ./services/chat-gateway/internal/feishu ./services/chat-gateway/internal/gateway ./services/agent-server/internal/modules/chat/...`，退出 0。此记录只证明现有渠道包测试通过。试点应用、群历史权限、仓库授权及真实消息链路待核验。

## 跨 Codex 会话跟进的授权边界

2026-11-11 核对本机试点的 `src/agent.mjs`、`src/index.mjs` 和 `src/adapters.mjs`。试点的会话绑定来自机器人自己的工单，仓库和飞书群来自运行配置。用户引用已有 Codex 会话时，判断依据应来自该会话与指定仓库。示例仓库的代码无法回答业务仓库的具体问题。

**Why**

读取已有会话、在已有会话追加一轮、把结果发到飞书是三个独立动作。跟进完成状态还需要约定结束条件，单轮结束只证明该轮有结果。

**How to apply**

从 [Codex App Server](https://learn.chatgpt.com/docs/app-server#api-overview) 查会话发现、只读回读、恢复会话和事件入口。可以按已授权项目或会话定位来源，只读获取必要信息并绑定到飞书话题。需执行改动时按任务授权绑定仓库和执行环境，通知以约定的完成证据为准。参考 [DeepSeek 原型的工单授权](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/8c32a9dc5d72c033816c6a8110b37f40cf94fba4/docs/002-authorization.md)。

用本机 App Server 的 `thread/read` 和 `thread/turns/list` 按已知 ID 只读查到原合成试点会话的两轮记录。该探针验证本机读取接口，飞书接入与项目授权属于后续实现。

## 本机执行权限模式

2026-11-11 用户明确授权试点以当前 macOS 用户的完整本机权限运行。配置和回滚查独立项目 README 与 `config.example.json`，执行参数和提示词查 `src/adapters.mjs` 与 `src/agent.mjs`。权限开关加载后保留原工作项和会话绑定，飞书入口按现有群和用户授权工作。

**Why**

原试点的只读沙箱和提示词同时限制跨目录与已有会话。切换本机权限时应同时检查执行参数和提示词，避免两层状态不一致。

**How to apply**

确认运行中的服务输出权限模式和飞书就绪状态，再用合成数据对照验证。2026-11-11 真实 Codex 适配器成功读写初始仓库外的临时文件，访问本机 HTTP 端点，并回读原合成试点会话的两轮记录。日后用同样方法复查，不从历史记录推断当前开关状态。

## 2026-12-01 个人被提及后的云端日志排查

现有 Mac 试点的首次触发匹配机器人或应用 ID。接到“群里有人 @我”的需求时，先选定消息入口，再用两条真实测试消息核对谁被提及、机器人能读到什么、结果应回哪个话题。

- 需要识别个人 @ 时，可用本人授权的 `lark-cli im +messages-search --as user --is-at-me` 周期查询，按允许的群、时间窗和消息 ID 分页去重。需要指定群的实时触发时，核对机器人入群及应用的 `im:message.group_msg` 权限，订阅 `im.message.receive_v1`，按结构化 mentions 中该应用下的个人 open_id 过滤。[飞书个人消息搜索](https://github.com/larksuite/cli/blob/main/skills/lark-im/references/lark-im-messages-search.md) · [接收消息事件与权限](https://open.feishu.cn/document/server-docs/im-v1/message/events/receive)
- 上云方案可保留飞书话题和工作项绑定，交由常驻接入服务收件，把脱敏日志查询作为只读工具接给托管 Agent。旧试点只向子进程传入少量环境变量，单独注入容器的 `OPENAI_API_KEY` 无法传到该子进程。部署前复查 `src/adapters.mjs` 的 `Codex.run` 和实际执行适配器。OpenAI Agents API 的会话、工具与执行环境从官方入口复核。此条记录方案，云端链路仍待联调。[Agents API](https://developers.openai.com/api/docs/guides/agents-api/overview)
- 估算账单时按工作项汇总每轮未缓存输入、缓存输入和输出用量，另查所用工具与沙箱价格。符合资格的 ChatGPT Pro 或 Business 订阅可绑定 API 组织后领取额度。该权益覆盖 Agents API，使用 API Key 运行 Codex CLI 的费用排除在该权益之外。日后按组织账单核验资格、适用范围和余额。[订阅 API 额度](https://developers.openai.com/api/docs/guides/chatgpt-api-credits) · [API 价格](https://developers.openai.com/api/docs/pricing)

## 2026-12-01 Maxwell 主智能体与个人提及

在 Studio 的业务触发器里为目标群绑定主预设。主预设可直接开日志工具，也可在 Sub Agent Task 里勾选允许委派的子预设。跨日志库排查时逐一核对工具的地域、Project 和 Logstore，子预设各自配置所需权限。[渠道路由](https://github.com/world-sim-dev/maxwell-ai/blob/0b716cee16732a918d513a5d3a7ee5168e60e369/apps/studio/src/pages/docs/content/tools/channels.md#L5-L15) · [子预设](https://github.com/world-sim-dev/maxwell-ai/blob/0b716cee16732a918d513a5d3a7ee5168e60e369/apps/studio/src/pages/docs/content/runtime/subagents.md#L14-L22) · [aliyun_openapi 日志工具](https://github.com/world-sim-dev/maxwell-ai/blob/0b716cee16732a918d513a5d3a7ee5168e60e369/apps/studio/src/pages/docs/content/tools/aliyun.md#L3-L19)

核对托管配置和接收网关。托管连接强制启用群提及检查，网关放行 @机器人 或 @全员，另校验群白名单。群映射选择哪个预设接单，单独 @某人的触发需要增加个人提及收件入口或扩展网关过滤。用同群的 @机器人、@目标人、@其他人做对照，核对实际进入的任务。[托管配置](https://github.com/world-sim-dev/maxwell-ai/blob/0b716cee16732a918d513a5d3a7ee5168e60e369/services/chat-gateway/internal/configsource/feishu_record.go#L104-L114) · [接收网关](https://github.com/world-sim-dev/maxwell-ai/blob/0b716cee16732a918d513a5d3a7ee5168e60e369/services/chat-gateway/internal/gateway/gateway.go#L105-L115)

群话题的投递位置和 Runtime 会话归属分别核查。现有 Chat Gateway 的会话键含渠道、连接、群和发言人。多人补充同一事项时，额外保存群与根消息对应的工作项。飞书回复可按配置发新消息、引用消息或在群话题下回复。这些入口依据默认分支源码，生产配置与消息投递需用真实测试群复核。[会话键](https://github.com/world-sim-dev/maxwell-ai/blob/0b716cee16732a918d513a5d3a7ee5168e60e369/services/agent-server/internal/modules/chat/contract/types.go#L123-L125) · [回复模式](https://github.com/world-sim-dev/maxwell-ai/blob/0b716cee16732a918d513a5d3a7ee5168e60e369/services/channel-server/providers/feishu/transport_feishu.go#L331-L349)

## 2026-12-02 本机单群只读预览

试点项目 `~/Downloads/sandai-code/feishu-codex-agent` 已增加本地预览入口。飞书提及的对象决定是否接单，发言人名单决定谁可以发起。此次配置为一个试点群、仅本人可发起，允许成员以应用内 open_id 配置。仅提及本人不会给其他发言人开放执行权限。修改名单前先核对原模式的 `fullLocalAccess` 和 `sendReplies`，原模式可能具有本机完整权限并会回复到群。

从项目 README 和 `package.json` 查 `pnpm run demo:local`、`pnpm run start:local --check` 和 `pnpm run start:local`。预览强制只读，独立保存话题状态，结果留在本机。明确的单个 Task ID 或 Trace ID 走 `src/local-tools.mjs`。该工具可查询服务端指定的脱敏导出，也可配置限定日志范围的 SLS 工具用数字 Task ID 核对 Zeus 派发记录及关联 Athena Job。具体启用的数据源从本机私有配置核验。查询和交付只使用所需的结构化证据。

2026-12-02 本地验收使用模拟飞书输入，真实 Codex 首轮和同会话追问均完成。11 个 Node 测试和 6 个 Python 测试通过。诊断包的合成任务 `task-example-001` 对应 `job-example-001`，端到端 20 秒。飞书真实收件需在指定群用真实提及核对，生产 SLS 需按授权数据源回查。机器重启和图形会话重登后，按 README 的 `local:status` 与本机日志检查实际监听状态。

2026-12-02 的启动核验中，launchd 登记后以 78 退出，原因待查。随后使用当前登录用户的后台进程，启动命令退出后独立复查，进程仍在且飞书长连接已报告就绪。启动、查状态、停止分别用 `pnpm run local:up`、`pnpm run local:status` 和 `pnpm run local:down`。本次启动验收覆盖事件连接，真人在群里只提及本人和生产 SLS 查询仍待分别复核。

## 2026-12-02 本机构型与额度的核验

从试点 `src/adapters.mjs` 的 `codexOptions` 和 `Codex.run` 查实际启动参数。只读预览传入 `--ignore-user-config`，未传 `--model`。子进程环境白名单未透传 API Key。要确认某轮实际使用的模型，按试点工作目录（cwd）、Thread 和对应轮次定位本机 Codex 记录，读取该轮 `turn_context.model`。要辨别额度归属，核对同一轮用量事件的 `rate_limits.plan_type` 与 `limit_id`，区分登录账号权益与 API 项目计费。若事件缺少这些字段，保留未知。[Codex 登录方式](https://developers.openai.com/codex/auth)

核算前先查 `src/agent.mjs` 的执行顺序。明确的单任务日志请求由 `localTools.diagnose` 优先处理，返回确定性结果后本轮直接结束。这条路径无需模型调用。普通问答走 `codex.run`，再按对应轮次查用量。

## 2026-12-02 飞书群里没有回复

先定位原始消息的 `message_id`，在对应运行模式的 SQLite 里按 `job.message_id` 找接单记录，再按 `outbox.job_id` 查交付。找不到任务时核对事件连接、群、发起人名单和结构化提及。若 `job.state=done`，继续区分 `outbox.state=preview`（本机展示）与 `sent`（发送接口成功），最后回读原飞书话题确认回复位置。复查入口在试点 `src/store.mjs`、`src/agent.mjs` 和 README。

消息已接收也可能走错工具。用合成任务号复测“查询＋15 位号＋为什么失败”，核对是否进入 `src/local-tools.mjs` 的单任务日志诊断。两个相邻且不同的任务号应提示选一个。金额、电话和日期用作误触对照。避免用真实业务标识做回归样本。

本地只读执行和回帖由独立配置控制。在已确认的试点群和发起人名单内启用 `replyInThread`，新结果才会投递到原话题。旧预览使用独立状态，开启回帖后不会自动补发。本次授权只涵盖原话题的一条补回。执行时按原消息定位目标，随后回读该话题核实交付，其他预览保留原状态。

## 2026-12-02 多群共用订阅与慢单追问

**Why**

一个飞书应用可收到多个群的事件。收件连接上线只能证明订阅就绪，还要核对消息分给哪个群、哪条话题、哪个发起人。慢单的最终账本只保存最终状态与部分阶段时间。同一 Job 可能在多个 Worker 先后尝试。把推理入队到最后一次 GPU 启动的间隔全记为等待，会把前一次的计算和产物登记也算进去。

**How to apply**

- 试点项目 `~/Downloads/sandai-code/feishu-codex-agent` 由 `src/index.mjs` 启动一次 `Lark.watch`，按飞书事件的 `chat_id` 分发到该群自己的状态库和人员名单。无任务号的“为什么这么久”等追问先沿根消息、引用或话题找到原工作项，再由 `src/store.mjs` 的 `previousRequests` 限定同一工作项、同一发起人、发生于追问之前的消息。先找最近一条含任务标识的已授权请求，能唯一确定时才沿用。用跨群同号、跨话题、不同发言人和多个候选作回归。查 `src/local-tools.mjs` 与 `src/task-ledger.mjs` 的查询范围，并分别复核测试、飞书读侧、原群原话题的真实回帖。
- 先从 Athena 任务账本匹配开放平台任务号与 Job ID，取建单、前处理、推理入队、最终开跑与完成时间。再以同一 Job 和 Celery 任务标识，在建单到完成的固定时窗内，查上海 `inference-prod` 的提示词增强、发布，以及 `athena` 的 Worker 接单、GPU 开跑、重试和完成。按 Pod 和实际尝试顺序排列。从同一次尝试的错误链区分参考素材下载 DNS 错误、产物登记 HTTP 拒绝与状态上报失败。明确哪次重试后重新计算。没有调度证据时只报两次接单之间的时间。最后核对所在入口地区 Zeus 的公开终态。保留完整扫描状态和缺失字段。飞书回复只列阶段、用时、已证实的故障类别与证据入口。[推理阶段及地区数据源](../../sandai-platform/refs/inference-concurrency-dashboard-entrypoints.md#athena-接单前与-worker-内排队) · [Grafana 任务运行看板](https://grafana-cn-to345ha5507.grafana.aliyuncs.com/d/inference-v2-tasks)

## 2026-12-02 飞书富文本图片的获取与识读

**Why**

群消息的阅读命令会把富文本渲染成可读文本。机器人收到含图的提问、下载到附件、执行模型实际看到图片，是三个独立的事实。2026-12-02 回读一条真实 `post` 消息，原生接口返回的 `body.content` 是 JSON 字符串，`content` 与 `content_v2` 含同一个 `tag=img` 的 `image_key`。专用机器人用原消息 ID 和该 key 下载到了 JPEG，并验证了文件签名。[消息读取接口](https://open.feishu.cn/document/server-docs/im-v1/message/get) · [CLI 的渲染输出说明](https://github.com/larksuite/cli/blob/main/skills/lark-im/references/lark-im-messages-mget.md)

**How to apply**

- 先用获授权机器人的身份读原消息，核对消息 ID、群、撤回状态。追问所指的原图只从同话题直接回复的父消息取证。父消息早于当前历史页时，以原消息的 `parent_id` 精确补读，再核对父子关联与话题。解析原生消息结构，只认图片消息或富文本图片节点的资源 key，对 `content` 与 `content_v2` 重复出现的图片去重。以同一个消息 ID 和资源 key 下载原始字节，检查文件签名及大小。诊断只留获取结果和格式，避免在群答复、日志和知识库中复制原图、原 key 或私人链接。[飞书消息和资源接口](https://open.feishu.cn/document/uAjLw4CM/ukTMukTMukTM/reference/im-v1) · [获取消息内资源](https://github.com/larksuite/cli/blob/main/skills/lark-im/references/lark-im-messages-resources-download.md)
- 查试点 `src/adapters.mjs`、`src/message-images.mjs` 的来源校验与下载，再到商务群隔离执行器 `src/topic-codex.mjs` 核对该轮 `codex exec --image` 原生附件。若改为续跑，再单独验证 `codex exec resume --image`。用正文没有提供的可辨认图像细节复验。记录获准的回放结果和临时文件清理情况。模型识别、完成回复和原话题送达分别留证。

2026-12-02 将原消息通过商务群正式入口在内存中重放，隔离模型从图片中识别出正文没有提供的接口用量与费用问题。Node 回归包含直接回复的图片已超出最近一页历史的情形。当次回放核实了原图获取和模型识读，真实群回复仍需用原话题回执核对。

## 2026-12-02 商务群查单的权限和输入识别

**Why**

同一机器人在不同群的可用数据源取决于服务端路由。商务群可以阅读当前话题材料并回复。生产查询只接到已授权的运维试点。一次排查已收到任务号和完整时间，商务群模型因缺少日志证据，误答成还缺任务号和时间。

**How to apply**

- 比对消息接收记录、发起人、实际分发路径和已发送的群答复。沿本地项目的 `src/index.mjs` 核查群允许名单及是否装配生产查询。核实具体发送人和目标群的授权，再判断数据源为何未被调用。
- 检查 `src/request-identifiers.mjs` 对带日期、时间范围和排查意图的编号识别，及 `src/mention-chats.mjs` 的商务群受理说明。保留用户已经给出的编号和时间，把生产查询交给有权限的发起人。普通商务问题仍使用话题问答。
- 复验时对同一条记录分别走商务群内存重放和本人授权的运维查单。2026-12-02，前者保留了原任务号和时间范围，后者从 Athena、Zeus 和 Worker 查回成功终态、实际执行次数与错误环节。

### 内部群启用生产查单

2026-12-02，用户确认已接入的一个商务群为内部群，授权群成员查询国内和海外生产任务，不按客户组织限定。查试点配置中的 `productionTaskChats` 与 `additionalMentionChats`。前者只列已授权的内部群，须启用 `taskLedger`。生产查单沿用固定的只读 Athena、Zeus 和 Worker 查询，群内回状态、耗时和已核实的重试或错误摘要。

重放真实成员的原请求，用原任务号对照已知国内任务的公开终态和重试。另取已有海外样本复核 Athena 与 Zeus。配置生效后检查运行日志的授权群数量，以及新的真实 @ 对应的原话题回复。内存重放可以证明查询与生成答复，实际投递以飞书回执为准。

### 原话题追问和生产工具是否执行

2026-12-02，飞书话题里带任务号的请求已有实际查询回帖。随后有人在原话题直接回复“查这个”，旧路由只认含编号的当前消息和少数追问词，普通问答误报该群没有线上日志。验收需覆盖带编号的首问和不重复编号的真实追问，并区分授权、当轮工具路由、工具回执和飞书已发送。

查 `src/request-identifiers.mjs` 与 `src/mention-chats.mjs`。内部群的查询追问先解析当前消息，再用同话题直接回复所指的真人消息。没有可用的直接引用时，只在本群本话题的既有请求中确认唯一的标识；多个候选请发起人指出目标。用不同发起人、话题中另一笔任务以及普通文档问题做回归。真实原追问已在内存重放，核对到同一生产任务及其重试证据。

### 通过任务号查审核失败

2026-12-02，真实请求以数字任务号开头并问“审核失败是什么”。原输入识别要求任务号旁边出现特定词序，消息因而走到了话题问答。查 `src/request-identifiers.mjs` 的完整编号提取。在同一类任务问题中覆盖任务号在句首、句尾和括号内，复验金额、手机号、时间以及多个候选的处理。

把平台 Task ID 与 Athena Job 关联后，用 Job 主键查 `job_moderation`。根据失败阶段选择 `input_review` 或 `output_review`，以失败项索引核对素材类型、决策和风险等级，区分策略拒绝和审核服务错误。任务失败时 Athena 可能只写更新时间，需要从该时间附近用任务 ID 复核 Zeus 的实际终态。原审核问题与此前成功重试任务均已重放查证，群答复使用固定摘要字段。[审核来源与证据边界](../../sandai-platform/refs/moderation-failure-census-entrypoints.md)

### 内部群由模型选择生产查单工具

2026-12-02，内部群有明确的生产查询授权后，由模型读当前消息、直接回复、同话题历史和图片，自行决定是否调用查询。重复扩充问法清单曾漏掉无编号的引用追问和编号后紧跟审核问题。服务端按群决定是否给模型提供查单工具，工具只收完整数字 Task ID，并返回固定只读诊断的摘要。

查本地试点的 `src/index.mjs`、`src/topic-codex.mjs` 和 `src/task-lookup-mcp.mjs`。验证要看到真实模型调用和查询结果。仅成功列出工具不足以证明能执行。该版 Codex 的工具路由依赖默认开启的 Code Mode host，关闭通用 Code Mode 以及文件、Shell 和其他 MCP 能力。只对已授权的单个只读查询工具配置自动批准。实测重放审核问题、原话题无编号追问、附图商务问答。分别核对数据库摘要和图片可见问题的来源。[OpenAI 工具配置源码](https://github.com/openai/codex/blob/main/codex-rs/codex-mcp/src/server.rs)

### 内部群用源码核实开放平台行为

2026-12-02，内部群的截图问答能读出视频链接有效期争议，但工具列表当时只有按任务号查生产，未能核对接口实现。给模型追加只读源码工具后，用原图重放，模型自主查到 Zeus 查询实现、有效期和代码行链接。原有生产任务查单同时复验。

从 `src/platform-source.mjs` 查授权范围和版本。工具只读本机 Zeus 检出已拉取的 `origin/dev`，一轮使用同一提交。核对生成结果时沿原生 `GenerationQueryService` 查签发请求和返回的实际到期字段，再看 Ark Controller 是否复用，最后比对公开文档。CDN 地址格式本身无法确认具体签发入口。知识库和回复只保留出处，去掉截图里的签名参数。[原生 API 参考](https://platform.sandai.cn/docs/api-reference/) · [方舟兼容](https://platform.sandai.cn/docs/ark-generations/)

### 话题追问保留原图与核对工具回执

2026-12-02，同话题的追问收到并回帖，但只看到原图占位符。实时事件有根消息与父消息 ID，批量读消息的渲染结果可能省略这两项。沿 `src/adapters.mjs` 核对同群、同话题、时间和发言人，再从话题列表恢复原图及字节。不依赖模型从占位符推断图片内容。

同日复盘了素材写法和计费问题。读到截图或一次代码检索返回并不代表答完。内部群可以由模型组合源码、任务账本与已发布官方文档；还有可查来源或准备向用户索要信息时，核对并补做一次。每条模型处理通过消息 ID 记录所调用工具及结果状态。复验包含真实无图追问获取原图、代码确认有效期，以及 code/公开价格/用量入口联合回答计费问题。原始附件、签名和模型对话无需写入本记录。[公开 API 文档](https://platform.sandai.cn/docs/)


### 内部群的持久化工作项

2026-12-02，按 DeepSeek 公开原型的工作项、订阅和独立会话方式改造本机飞书试点。旧的内部群执行器每轮用临时 Codex 会话，模型只能从当次飞书上下文还原前文。把飞书话题作为工作项边界，可以在进程退出后继续已经做过的调查。

查本机试点的 \`src/index.mjs\`、\`src/store.mjs\`、\`src/mention-chats.mjs\` 和 \`src/topic-codex.mjs\`。授权群首次明确 @ 建立订阅，旧话题升级后需重新 @ 一次。同话题新消息按顺序进入绑定的 Codex 会话。保留 SQLite 的原始消息去重和发送回执，记录本轮调查结果，进程退出时重排未完成的只读调查。内置工具仍由模型决定是否调用，取数限已授权的生产查单、开放平台源码和官方文档。对于单纯确认收到的回帖，模型可以留空。

处理离线追问时从飞书原生线程接口读取毫秒级创建时间。CLI 渲染的分钟精度不能可靠地筛选同一分钟内的新追问。以首次接单时间过滤，避免补跑接单之前的讨论。排查时先联合核对工作项 ID、实际 \`thread.started\` 的 session ID 和消息去重状态，再检查 Codex 是否实际调用了工具以及是否收到飞书回复回执。

验收用隔离的飞书收发替身和真实本机 Codex。第一轮以生产工具查回审核失败项。另一进程在同一话题无 @ 追问，恢复同一 session，复述未重新传入的代号和审核结果，并继续实际查询平台源码。独立话题获得不同 session。原生飞书线程消息字段单独用启用的机器人身份只读核验。[DeepSeek 工作项领域模型](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/001-domain.md) · [执行与会话](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/003-execution.md)


### 2026-12-03 按用户要求的证据粒度完成工作项

**Why:** 持久化会话能记住同话题线索。若工具只返回平台摘要，模型仍可能在用户追问原始原因时把摘要当成结论。此时要核对任务是否推进到问题要求的证据层级，以及对应来源能否被执行器调用。

**How to apply:** 试点入口按群和话题收件，Codex 在原会话选择和组合已授权的只读能力。`src/task-lookup-mcp.mjs` 注册工具并统一做参数校验、限次和调用回执。`src/topic-codex.mjs` 从同一注册表生成模型能力、自动批准项和继续调查的选项。回帖前沿用当前会话复核交办，发现已有摘要不够而有可用来源就继续调查，实际缺用户输入时才向用户提问。

文本审核按平台任务号关联 Athena Job 和审核项，再用审核项的 DataId 读 Green 原回执。试点复用本机已登录的 Green 文本控制台。确认回执 DataId，返回风险等级、标签、细类与有限的 `riskWords`、`customizedWords`。记录中没有词级命中时，按实际字段表述。登录失败或超出当前控制台窗口时，保留平台结论并说明回查受限。[生产审核核对入口](../../sandai-platform/refs/moderation-failure-census-entrypoints.md)

复验查看真实调用回执，覆盖旧会话中省略编号的追问、需要组合不同来源的问题，以及确实缺输入的交办。将模型能选择工具、工具取回足够证据、结果回帖三个环节分别核实。飞书替身回放不会发出真实测试消息。


### 2026-12-04 长队列中的查单与空回执

**Why:** 平台 Task ID 的时间对应 Zeus 受理，Athena 要等 Zeus 派发才建 Job。固定按受理后一小时匹配 Athena 会漏掉长时间滞留的任务。Grafana 的正常空表也可能没有列，若按有数据的列校验会被误报为查询失败。缓存失败结果会让同一轮的再次调用没有实际重查。

**How to apply:** 查本机试点的 `src/task-ledger.mjs` 和 `src/task-lookup-mcp.mjs`。按精确平台任务号及项目关联 Athena，取数截止到本次观测时间。Athena 正常空结果或不可用时，在有界窗口内按同一任务号核对两区 Zeus 的受理、下发和终态日志。输出证据截止时间，对空回执、可用的部分证据及源故障分别表述。真正失败的读取不保留为缓存结果。将 Zeus 至建单、Athena 前处理、入队至 Worker 开跑及公开终态分别结算。单笔任务下发前等待无法归因到整体高峰或组织配额。

验收用同一生产任务回放群问时点及当前数据两次。原时点 Athena 尚无 Job，Zeus 回执能确认受理和尚未观察到下发；当前查回超过一小时后创建的 Athena Job、Worker 开跑及公开成功。用模拟失败验证调用会记录错误，复查会重新访问数据源。[组织任务排队与 GPU 启动](../../sandai-platform/refs/openapi-quota-entrypoints.md)


### 2026-12-04 接单表情和双站资料取证

**Why:** 飞书话题收件成功后，查源码和多页文档可能较久。只有最终答复时，群里会把处理中误判为漏接单。一个会话的自动复核重复读同一文档，也曾耗尽文档查询额度，遗漏定价、限流和用量明细。

**How to apply:** 指定内部群新入队消息的接单回执由独立循环处理。工作项的回复仍走原话题。查看试点 `src/store.mjs`、`src/index.mjs` 和 `src/adapters.mjs` 的回执状态及飞书 reaction API。回执先于执行；权限明确拒绝时回复一个表情，其余回执故障落日志。重启保留已记录的回执，重复事件不重新入队。代码与文档缓存复用同一请求的证据，读取真实新来源才用查询额度。

用量、付款订单和生成 API 响应是不同入口。逐单费用及 CSV 字段按 Zeus `PlatformCreditController`、`PlatformUsageExportService` 与 `UsageCsvWriter` 复查。要证实具体收款只查目标组织的授权账本，公开单价只用于估算。审核比较按两个生产项目读取已生效的 `jobs.options.extra.moderation`，沿 `MagiGenerationAdmission` 把服务码和按组织或用户适用的跳过项区分开。供应商相同，仍须核实服务码和任务策略才能比较行为。[双区审核取证入口](../../sandai-platform/refs/athena-output-video-moderation-entrypoints.md) · [计费查证入口](../../sandai-platform/refs/model-pricing-entrypoints.md)


### 2026-12-04 生产审核配置与按任务号查实扣

**Why:** 两站调用文档能查接口差异和公开价。要回答实际审核配置和任务已扣金额，还需要分别读取生产生效快照和任务结算账本。

**How to apply:** 试点 `src/production-review.mjs` 从受限的 Athena 生产项目取六个时间窗的双站样本，返回实际服务码和审核跳过项的分组计数。审核配置样本、全站默认、供应商阈值分别取证。 `src/production-billing.mjs` 用本机已登录 Zeus 管理台的区域任务详情 GET，按精确 Task ID 校验账本身份，仅回传原扣积分、金额、币种及退款状态。实际退款金额要另核退款流水。把接口 401、无权限、任务未找到和原扣字段为空分别处理。公开费率不能替代账务结果。

按原飞书提问逐字重放，检查调用日志是否真的先执行了生产配置工具，再组合源码和公开文档。单笔金额用有授权的已知任务复验，生产回执与本地格式及拦截测试分别记录。用户登录失效时，账务工具应如实返回阻塞，更新机器人不等于刷新管理员登录。[账务核对入口](../../sandai-platform/refs/model-pricing-entrypoints.md) · [生产审核取证](../../sandai-platform/refs/athena-output-video-moderation-entrypoints.md)

本轮复验已实际读到国内与海外各一个任务结算记录，并分别核对币种与退款状态。授权恢复需用同一实际工具再验，不能仅用浏览器页面已打开或回执格式测试代替。

### 2026-12-04 原话题 CSV 和生产任务诊断

**Why**

飞书话题能接文字和图片时，后续上传的文件仍可能没有创建工作项任务。模型缺少附件里的任务号，便会再次要求上传。账单 CSV 也可把 `Fail` 和 `Canceled` 都导出为失败。Athena 取消终态的失败字段可能为空；取消前发生的 Worker 发布和回报错误要按 Job 单独验证。

**How to apply**

查看本机试点 `src/adapters.mjs`、`src/mention-chats.mjs` 和 `src/message-task-files.mjs`。按群、原话题、消息及发送方校验 `file` 事件，通过同一消息的在线资源读取 CSV。只从表里提取定位及对账字段，跳过汇总行、重复任务和凭据列。仅附件的回复沿已绑定的 Codex 工作项继续执行。验收要使用真实话题上传及原回复回读，结合 `feishu-tool-turn` 确认真正查了生产。

查 `src/task-file-lookup.mjs`，沿 Task ID 关联 Athena Job、Worker 日志、Zeus 终态和任务账本。分别写取消前的异常、取消触发证据和退款状态。账单状态及金额映射看 Zeus `PlatformUsageMapper.xml`，自动退款触发看 `TaskExecutionStateService` 和 `TaskDispatchStateService`。取消发起人应从对应入口或操作审计回查。用 [Worker 发布故障查证](../../sandai-platform/refs/inference-concurrency-dashboard-entrypoints.md#创建批次滞留与-worker-回报失败) 对齐逐 Job 的错误证据。

### 2026-12-05 顶层提及漏接与多维表格

**Why**

Mac 上的飞书订阅进程停机时，新发的顶层提及不会进入工作项。按已有话题补读只能恢复有记录的话题。群卡片可定位 Wiki/Base 对象，读取 Base 记录由独立的应用权限控制。

**How to apply**

先在既有试点运行 `pnpm run local:status`，按飞书原消息 ID 对照接单表情、SQLite 工单和原话题回复。查 `src/adapters.mjs` 的 `recoverGroupMentions` 和 `src/store.mjs` 的 `mention_cursor_ms`。从已确认的游标回读授权内部群，按真实人类提及恢复工作项。末页成功再推进游标，保留消息 ID 去重，并回读已恢复的回复。首次安装以启动时刻为起点。

群内的 Wiki 链接同时给出表和视图时，先按 Wiki 节点定位 Base。按机器人身份核对 `base:record:read` 以及目标表的资源权限。单次使用已有授权的用户视图做补查时，应只投影所需列，并用分页回执核对范围。审核按精确任务号匹配 Athena，再按同一审核项的 DataId 或供应商 TaskId 回读 Green 结果。文本找不到原回执时可扩大时间窗后重查同一 DataId。

### 2026-12-26 飞书收件与 Orca 恢复边界

**Why:** 本机 `feishu-codex-agent` 由网关进程监听飞书事件并触发 Orca。自动化已启用不能证明某条消息已收到。启动时还会按持久化游标补读群消息、扫描历史话题，即使 `pending` 为空，也可能在多个群触发回帖。

**How to apply:**

1. 核对原消息的结构化 @ 对象，按消息 ID 查入队记录，再沿工作项找到对应的 Orca 会话和原话题的最终回复回执。接单表情只能证明接单。
2. 若缺少入队记录，核对事件发生时的网关进程、租约（lease）续租记录，以及自启动服务是否实际安装并加载。将进程退出证据与时间线对齐。单凭 Wi-Fi 异常、日志停写或后续开机，都无法确定最早停收的原因。
3. 恢复前逐群核对游标覆盖的时间段、历史话题范围、消息去重记录和既有回复回执，排除重复回帖。先确认所有受影响群和允许补回的范围，授权不明确时暂停恢复。
