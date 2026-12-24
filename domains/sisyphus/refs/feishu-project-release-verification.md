---
name: sisyphus-feishu-project-release-verification
type: reference
created: 2026-12-17
updated: 2026-12-24
tags: [sisyphus, feishu-project, delivery, evidence]
links: [feishu-release-read-errors, sisyphus-change-validation-architecture-review, sisyphus-shared-suite-scope-and-evidence-freshness, sisyphus-scenario-archive-and-runtime-observation-verification]
---

# 飞书项目上线单与分区验收的联动核对

**Why**　发布意图、实际部署和验证结论由不同系统负责。飞书项目保留上线单、负责人和审批，业务流水线提供实际生效的版本与部署回执，Sisyphus 按修订、服务、地区和批次保存验证依据。收到一条通知、能打开工作项链接、能导入导出件和已接通双向同步，需要分别验证。范围见[架构蓝图](https://j0yswlgboxz.feishu.cn/wiki/J9E1wB5gaimrb6kqYtYcLyVDnjd)。

**How to apply**

1. 在目标空间核实实际工作项类型、节点流或状态流及可读写字段。核对[项目插件授权](https://project.feishu.cn/b/helpcenter/1p8d7djs/4id4bvnf)和[字段配置](https://project.feishu.cn/b/helpcenter/1p8d7djs/3tsposa2)。通用飞书机器人、云文档权限和项目插件权限要分别取证。
2. 对照[事件监听](https://project.feishu.cn/b/helpcenter/1p8d7djs/lvojfwht)检查重复、乱序、重发和超时。用事件标识过滤重复通知，按租户、空间、工作项类型和 ID [回读原单](https://project.feishu.cn/b/helpcenter/1p8d7djs/r9jxqxnd)。核对同步源的缺口和补偿记录，避免用最后到达的通知直接覆盖范围。
3. 从 [Sisyphus 变更集](https://github.com/world-sim-dev/sisyphus/pull/152/files)定位 `scripts/release/delivery_export.py` 的导入映射及 `backend/internal/modules/deliveries/freeze.go` 的冻结条件。检查关联键和单号生成逻辑。相同单号及版本的幂等回放不能证明同一飞书工作项只生成一组验收记录。
4. 实测仅改负责人、增加迁移、回滚节点和迟到结果四条路径。按[证据适用范围](../pitfalls/shared-suite-scope-and-evidence-freshness.md)复核旧证据。若已获授权，按[更新工作项](https://project.feishu.cn/b/helpcenter/1p8d7djs/3e73r2k5)核对限定字段的写入及读回，确认旧版本不能覆盖最新结论，回写不会触发重复验证，审批节点没有被推进。

## 原有历史上线单导入与纯投影边界

**Why**　原有历史上线表格常含标题行、中间空行、旧抽样快照、未勾选行、短标签以及预发或已取消的作业记录；同时，参数化部署流水的工作流 `head_sha` 常与实际传入的被部署版本参数不同，同一窗口内也可能穿插异版或重复部署。若导入校验忽略表头偏移、允许抽样与全表混用，或只按 `head_sha`、单次流水结果、注册表所在区推断生产实测，就会漏掉真实部署或污染冻结历史单。

**How to apply**

1. **表头偏移与空行对账：** 明确物理第 1 行为表头的偏移口径（去表头后有效行数 = 服务行数 + 空行数）。必测硬拒绝反例（服务行或空行落在第 1 行表头、超出物理末行越界、服务行/空行/明细重号、服务行与空行重叠、明细指向空行或不存在行、注入非空实测字段）与部分降级反例（`headers_excluded=false` 时降级为未核实部分记录且前端拒绝渲染未核实空行与标签；缺空行、漏行、勾选计数或来源/修订缺失时保持 `reconciled=false`）。
2. **抽样与全表双向冲突及双文件错配拦截：** 同项目、同修订下，先冻全表再导入旧抽样、或先冻旧抽样再导入全表，均须返回冲突（`ErrConflict`）且保留原有冻结记录；仅完全同内容重放幂等返回同一 ID。主文件与行明细允许逆序输入产出等值清单，但文档来源不同、修订号不同、抽样主文件配全表明细、篡改完整提交号计数、双主文件、双明细、已嵌入行账本再配明细、超文件数或受控清单混配明细均须拒绝。
3. **短标签不推演，预发与取消不可代生产：** 短标签（即便与邻行完整提交号前缀相同）只保留原 `Tag`，不得自动推断完整提交号；未勾选服务仍保留声明版本。预发成功与生产已取消作业绝不转为生产实测，也不得把旧取消任务覆盖为成功；历史单冻结后保持无生产观测、分区状态为空数组 `[]`（非 `null`）与空事件，并拒绝部署回执、巡检、指派与结单写操作。
4. **按实际部署参数逐条核对流水，分开七项事实：** 对照原单（如[2026-12-15 Release 原单](https://j0yswlgboxz.feishu.cn/wiki/ZeqNwNwOuixverkbkbKcC8H9nCb)）回查部署流水时，不能只按工作流 `head_sha` 检索——工作流自身提交与实际被部署参数可以不同（参考[部署回执示例](https://github.com/world-sim-dev/vidmuse-zeus/actions/runs/49756839030/job/153282174218)），否则会漏掉真实部署。须按实际部署参数、服务与 Job 元数据逐条核对，并分开七项事实：① **被部署参数**（完整提交号或完整标签）；② **镜像摘要**（核对冒烟与部署镜像摘要，但不等同于 Pod 正在运行的镜像）；③ **目标环境**（区分预发与生产，不能从镜像注册表所在区推断实际运行地区）；④ **部署结果**（记录单次成功或失败）；⑤ **公开发布**（客户端/CLI 须将部署成功、[公开发布结果](https://github.com/world-sim-dev/vidmuse-services/actions/runs/49800625529/job/153433965414)与最终用户可下载分开）；⑥ **运行观测**（集群 Pod 运行镜像与现场实采）；⑦ **授权批次**（灰度批次与当前有效采集授权）。同一窗口内同一服务若有相同版本两次部署、中间夹杂异版或随后另有版本，须逐条保留，不得合并视作同一版；历史流水成功不能直接计入生产验收通过。证据仅留原单修订、稳定 Job 链接、原始提交号与镜像摘要，不保存原始日志、凭据或用户内容。
5. **对接前同区多批纯投影边界：** 同区多仓服务须按各自仓库范围比较批次；单次比较混入多个仓库须触发整组 `scope_mismatch`（零回执），历史单调用返回空切片；未正式对接真实外部采集授权前，核查批次比较代码（如 `deliveries/batch_observations*.go`）无 HTTP 或 workflow 提前接线。
6. **已证明范围：** 2026-12-17 基于基线 `5cc04951001f163d9ef4fc33c40ebe0141a2c9ae` 与候选提交 `aebd9de1c9b3a472a106d78b54b4a2ded7941ef2`（父提交 `891a9ab0122a2385c606a8b3b942a1b0f55abc7b`）的隔离 MySQL 与定向单测仅构成候选增量差异的有限复核，未跑真实浏览器、全量 CI、真实外部授权/水位服务或后续迁移。脱敏导入文件的 `reconciled=true` 只证明导入文件自身物理行数、勾选计数与提交号计数自洽，**无法证明**原飞书文档完整性、未脱敏源站一致性、当前采集授权、已合入状态或生产实际部署；历史部署流水复核同样仅证明流水参数与作业结果，不证明灰度批次、运行地区、在途 Pod 制品或生产验收通过。

## 2026-12-23 VidMuse 单号只读首验与分区复核

**Why**　网页能显示已保存的明细，只能证明网页会话能读。插件可能看不到该字段，Sisyphus 也可能在请求飞书之前就返回错误。历史部署与计划版本吻合，仍需另查触发来源。

**How to apply**

1. **核原单。** 重新打开已保存的工作项，按单号定位页面详情响应中的对象。此次网页的部署明细是二维数组，逐行按单元格的 `field_key` 取 `value`，误取 `field_value` 会报空。按空间字段配置核仓库、服务、版本、地区、批次，保留空批次，不按行序或时间补值。工作项更新时间不能分摊给各行。
2. **限定插件读取范围。** 按[插件权限管理](https://project.feishu.cn/b/helpcenter/1p8d7djs/5bkub0oc)核正式安装空间、实际接口和受管只读角色。仅申请[工作项详情查询](https://project.feishu.cn/b/helpcenter/1p8d7djs/r9jxqxnd)，权限组含写入则暂停。查询 POST 显式使用[严格权限模式](https://project.feishu.cn/b/helpcenter/1p8d7djs/x7bjo7aw) `x-auth-mode=1`。应用另限目标项目、空间、类型、单个获准的 `work_item_ids` 元素和仅含部署明细的 `fields`。不开放搜索、关联读取、确认或回填。独立核对插件响应的对象、修订和字段结构，勿套用网页解析规则。
3. **定位失败层。** 沿[只读同步排查](../pitfalls/feishu-release-read-errors.md)逐副本核来源配置。若请求在本地因项目来源未配置返回 503，飞书权限仍未知。只有飞书实际返回拒读证据才归为上游拒绝，另列单据未找到和字段不匹配。用隔离反例确认越界请求未发出，首验前后回读上线单、冻结记录、执行和通知，确认无新增或回写。
4. **按区追溯。** 统一时区比较建单、触发和部署完成时间。部署早于建单只能作历史比对，即使建单在先，也要查单号及修订与作业的触发关联。按服务逐区追构建、复制、部署作业的实际标签与摘要。“国内”不能指定城市，单区成功不能放行双区。
5. **另行获准重跑时**，锁定项目、地区、批次、检查项及原 Run/Attempt，核对执行类型和计划，区分整套重跑与仅重跑失败项。失败列表筛选不限定按钮提交范围。核请求对象和响应，拒绝时检查可见错误与有无新增执行。受理后按回执定位新运行或尝试，独立回读新终态和原失败记录。“执行中”提示不能证明受理，非套件请求被拒也不能推断有效套件重跑失败。

## 2026-12-24 怎样判断上线单真的填了版本

[VidMuse 上线单](https://project.feishu.cn/vidmuse/vm_release/homepage)的服务部署清单是复合字段。列表模式用画布展示行，仅提取页面文字时可能只得到“添加一组”。先滚到字段位置让可见行加载，核对仓库、服务、候选、地区与批次。需要自动核查时，用受限读身份按单号查询指定字段。不得据空文本重建清单或补写批次。显示样式切换为表单后，再查一次原单的操作记录，并核对修改前后的字段标识与实际数据。

提单阶段允许保留待填项。到上线前检查时，按服务和地区逐行确认仓库、服务、候选版本和发布地区。候选可是任意命名的分支或固定提交。地区选了“待确认”只满足非空条件，仍然缺少实际目标。分区发布填写实际版本及回执，线上验收沿用同一字段，追加结果和证据链接。完成表单负责收集资料，是否启用自动审查、能否建立计划和谁有放量权需要分别核对。

复制旧单会带来旧版本的风险。保持空间现有复制设置，不批量同步旧实例。联调时要求 Sisyphus 对每个新单号单独核对项目授权、服务、仓库、地区、当前分支或提交与同一目标在服版本。不能沿用源单结论。复制来的候选若与在服版本相同、已过期或无法确认来源，应保留待核原因，避免用流水线触发分支推断部署结果。

## 2026-12-24 先保存触发规则，再新建或复制上线单

在[上线单触发规则与候选校验](https://github.com/world-sim-dev/sisyphus/pull/196)中，按目标记录规则生效时间。只按最近更新时间筛选会把改过标题或补过清单的历史单带进新流程。检查时同时核对[飞书项目搜索条件](https://project.feishu.cn/b/helpcenter/1p8d7djs/1l8il0l6)中的创建与更新时间，按单号重读结构化清单。只补构建批次不会产生新的分支评估。

实际接入时先确认管理员保存了该服务和地区的规则，再用生效后新建的单或副本。任意分支都能绑定，可改成等唯一已就绪的同仓 PR 或指定工作流成功，也能单独允许固定提交。是否跟进分支的新提交由管理员决定。分支名全是十六进制字符时使用 `refs/heads/` 前缀，避免与短提交号混淆。

没有评估时，先看当前规则版本的轮询心跳，再看读取、匹配、等候和新增计数。按单号查询的试读权限不含自动发现。没有心跳时，先检查 worker 是否启用了相应来源和受管引用。候选与同区在服一致时要区分复制旧值和只改运行配置。评估只提供风险、差异及用例范围，冻结和放行仍需各自的依据。详细步骤见[操作说明](https://github.com/world-sim-dev/sisyphus/blob/1bc9fdc877548be7e9419ea1359e2f5edb3c588f/docs/operations/order-reviews.md)。

## 2026-12-24 · 企业插件按业务接入

### 为什么各空间应共用插件

企业内分发和空间内读取是两个不同的授权步骤。每个业务复制插件会造成权限和版本分散。按[飞书项目发布说明](https://project.feishu.cn/b/helpcenter/1p8d7djs/61c1qm8q)选择企业插件并设为租户内全部空间可见。各空间从「空间配置 → 插件管理 → 添加插件 → 企业插件」搜索「Sisyphus 上线单只读」并独立安装。只要获取工作项实例信息这一项读取能力。按单号查询和单空间条件查询共用此能力，Sisyphus 仍分别控制是否启用自动发现。无需公开链接或事件订阅。

### 新业务如何接入

按[上线单评估配置](https://github.com/world-sim-dev/sisyphus/blob/bc0d7f05257162136d55c797803dc4643a8b1195/docs/operations/order-reviews.md)为各项目分别核定只读用户和受管引用。用空间标识、简称、工作项类型、路由和复合字段键匹配业务，自定义列名映射仓库、服务、地区、候选和批次。服务图、同区基线和范围权限各自核对。保存触发规则后再新建或复制，保留复制设置和历史单。项目 1 的单号试读开关不承担新业务接入。

在第二个合成项目更换空间、类型、全部六个字段和地区后，新单与复制单分别入档。错误空间返回在候选解析前被拒绝。该验证使用真实数据库和本地外部接口替身。线上可用性分别以企业商店检索、各空间安装状态、按项目的检查心跳和真实报告回读为准。

## 2026-12-24 · 分别判断页面查单、自动评估和真实验收

**为什么要分开。** 业务团队可能只需要在页面上核对一张单。给同一项目开通条件查询并不会自动授权后台评估。一个企业插件可以服务多个空间，各空间仍应使用各自的只读身份和字段映射，防止同号单据串项目。

**如何选择入口。** 按[项目接入说明](https://github.com/world-sim-dev/sisyphus/blob/92d153cad95fe93603b4d42c83e41411f053e6b8/docs/operations/order-reviews.md)配置。只查单时给项目声明空的 `api_grants` 列表，无需给 API 注入 GitHub 差异令牌。要做冻结行的版本差异分析再给 API 指定该项目授权。自动评估单独用 `grants`，核实工作进程、评估身份和生效规则。两种入口分开挂载受管引用。保留复制方式，启用新规则后再新建或复制一单。

**如何看页面状态。** [上线单来源](https://github.com/world-sim-dev/sisyphus/blob/92d153cad95fe93603b4d42c83e41411f053e6b8/frontend/src/pages/releases/ReleaseSources.tsx)显示配置只代表 API 本地状态，按单号取得实际结果后才能判断可见性。来源已配置但读取暂停时保留旧手工清单查看，不能改走手工冻结。自动评估看本版规则的[最近检查](https://github.com/world-sim-dev/sisyphus/blob/92d153cad95fe93603b4d42c83e41411f053e6b8/backend/internal/workflows/review_settings.go)，再核对单号、目标、地区、候选提交与落盘报告。没有心跳不能解释为没有新单。

**上线前先确认变更范围。** 使用[仅换镜像并保留运行账号](https://github.com/world-sim-dev/sisyphus/blob/92d153cad95fe93603b4d42c83e41411f053e6b8/scripts/release/render_arguments.sh#L22-L30)时不能附带上线单来源配置。常规路径又可能触发[账号配置](https://github.com/world-sim-dev/sisyphus/blob/92d153cad95fe93603b4d42c83e41411f053e6b8/scripts/release/deploy.sh#L109-L131)。需要保留账号的环境应先按受审范围交付应用，再另行核对配置变更能否只影响指定组件和项目。没有独立的配置交付条件时保持停用。

**为什么列表里有记录，详情却读不出来。** 列表摘要与[归档正文](https://github.com/world-sim-dev/sisyphus/blob/92d153cad95fe93603b4d42c83e41411f053e6b8/backend/internal/modules/changes/reports.go)来自不同的读取步骤。恢复旧隔离样例时，[本机启动脚本](https://github.com/world-sim-dev/sisyphus/blob/92d153cad95fe93603b4d42c83e41411f053e6b8/scripts/local/app.py#L92-L103)会在配置缺失时生成新的本机配置。2026-12-24 的本机副本中，两份对象均与原件逐字节一致，重新引用同一份演练的受管配置后，旧详情恢复。恢复时同时核对同一批数据库、对象与受限配置的归属。缺少原配置时停止恢复，不把配置值放进演示包，也不关闭校验。线上同类报错仍要查各自的应用日志和对象读写回执。

## 2026-12-24 · 同一个环境里多个服务如何选基线

**为什么要先问版本依据。** 服务 A 和 B 可以共用环境编号，其他项目也可能出现重号。只看环境无法确定目标。部署作业有触发提交，运行采样有镜像摘要，两者单独都不足以定位实际在服的源代码。

**如何判断。** 参考[多服务采集规则](https://github.com/world-sim-dev/sisyphus/blob/8722d1b7db9784cf68d0d2af05b6e22402ce0435/docs/architecture/version-collector.md)，按项目和服务仓库绑定分组，组内按实际地区分别核对授权代次和工作负载。环境标记为 default 时先核实地区映射。[只读采样的追加入口](https://github.com/world-sim-dev/sisyphus/blob/8722d1b7db9784cf68d0d2af05b6e22402ce0435/backend/internal/workflows/version_projection.go#L37-L57)只接受运行摘要。同一映射目标也不能由另一写入方补入推测的发布信息。

上线单[选取生产基线](https://github.com/world-sim-dev/sisyphus/blob/8722d1b7db9784cf68d0d2af05b6e22402ce0435/backend/internal/modules/deliveries/review_baseline.go)要核实同一授权和仓库，另查[单版本、流量、凭证和时效](https://github.com/world-sim-dev/sisyphus/blob/8722d1b7db9784cf68d0d2af05b6e22402ce0435/backend/internal/modules/deliveries/version.go#L165-L189)。运行观测适合追踪镜像变化，做源代码审查须先准备能证明构建、部署和流量归属的独立依据。遇到 baseline_unknown 保留缺项，禁止从镜像标签猜测源提交或从就绪副本数推算满流量。

## 2026-12-24 · 以服务为单位跟踪发布

[飞书上线单与 Sisyphus 的流程图、架构图及跨仓案例](https://j0yswlgboxz.feishu.cn/docx/O2X9dZUnloi2VUxzxZlcXjG8nOf)适用于新业务接入。先按服务和真实部署范围登记。统一部署只登记一次，分区部署逐区留证。同仓不同服务、同服务不同地区不借用彼此的基线。

**为什么不按任务计数。** 常驻 Worker 有独立的部署和版本，可以作为服务。按次创建的 Runner Job、Pod 和重试会随任务量变化。把它们逐项算入服务数会误报覆盖缺口，也会把单次任务异常当成服务故障。

**如何处理模板。** 将[版本配置](https://github.com/world-sim-dev/aion/blob/f50ef07d551625a95145b2de5912365f5266e194/.github/workflows/runner-deploy.yml#L100-L111)、[任务代理](https://github.com/world-sim-dev/aion/blob/f50ef07d551625a95145b2de5912365f5266e194/runtime-sidecar/deploy/prod-sh/README.md#L3-L5)和预热池的发布记录关联回使用它们的服务。镜像或模板真正变更时检查兼容性与回退。单个实例只在具体排障时追溯。缺少单次任务记录不独立阻断上线。若有共同故障迹象，按受影响的服务和业务范围核实。

## 2026-12-24 · 开放平台复用企业插件时如何选择工作项

**为什么先看字段。** [Magi War Room 工作项管理](https://project.feishu.cn/magi-war-room/setting/workObjectSetting)将「平台功能上线」「模型版本发布」「制品版本」分开。[平台功能上线](https://project.feishu.cn/magi-war-room/story/homepage)的系统标识是 `story`。核对时这里的模型版本、更新说明和流程版本都无法表达一个服务在哪个地区部署哪次提交。仅凭标题或节点名称识别服务会把模型、应用及共享镜像的多个角色混在一起。

**如何接线。** 选定承载服务发布意图的工作项类型，按该空间的复合字段、列键和地区选项值映射仓库、服务、候选、地区和批次。没有结构化字段时先准备映射，保留既有复制策略及历史单。核对[企业插件](https://project.feishu.cn/openapp/MII_6B2CB569E8038BFB)后分别打开 [VidMuse 的插件管理](https://project.feishu.cn/vidmuse/setting/integrationManagement)和 [Magi War Room 的插件管理](https://project.feishu.cn/magi-war-room/setting/integrationManagement)。商店可见、空间安装、获准字段可读和后台规则运行要分别判断。是否接通看当前项目对新单的读取结果，在 [Sisyphus 上线单](https://sisyphus.sandaii.cn/#/projects/3/changes/deliveries)和变更中心核对，不能用另一个项目的成功记录代替。

## 2026-12-24 · 确认新建页能填写，平台也能按行识别

**为什么要分两处核对。** 飞书项目中工作项的显示名、路由和类型键可能不同。开放平台使用[平台功能上线](https://project.feishu.cn/magi-war-room/story/homepage)，类型键仍为 `story`。表单设计器中可见的列名也不能替代接口返回的字段键。插件安装只授予应用读取能力，实际可见范围还受查单用户限制。

**怎么核对。** 在空间配置中选中承载发布的工作项，新增可重复的「服务部署清单」，按行放置代码仓库、服务、候选版本、发布地区、批次与前置条件。先看新建页是否跟随详情布局，再打开真实新建弹窗，连续添加两行，确认每行独立选择地区并取消。保留原复制设置，跳过会同步已有实例的变更。复制得到的旧候选由 Sisyphus 再查当前引用、同区在服版本和来源时效。

**怎么接到平台。** [查单接口](https://github.com/world-sim-dev/sisyphus/blob/8385b9c79540ecbd04442e94e871b0f73df23dce/backend/internal/workflows/release_fields.go#L73-L88)逐项匹配仓库短名、服务键和地区选项值。按空间单独配置这些字段与服务编号，先用[限定范围的页面查单](https://github.com/world-sim-dev/sisyphus/blob/8385b9c79540ecbd04442e94e871b0f73df23dce/docs/operations/order-reviews.md)核对真实单据。另查后台规则的最近检查和变更报告。新增来源引用会改变容器配置，[只换镜像的发布入口](https://github.com/world-sim-dev/sisyphus/blob/8385b9c79540ecbd04442e94e871b0f73df23dce/scripts/release/render_arguments.sh#L25-L31)会拒绝该组合。
