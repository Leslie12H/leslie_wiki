---
name: zeus-dev-release-image-tag-drift
type: pitfall
created: 2026-12-08
updated: 2026-12-09
tags: [sandai, zeus, openapi, ark, dev, deployment]
links: [sandai-api-platform-development-entrypoints]
---

# Zeus Dev 验收从实际镜像标签追到源码

**Why**　2026-12-08，方舟详情分辨率修复 [Zeus #570](https://github.com/world-sim-dev/zeus/pull/570) 已合入 `dev`。此前 [PR 分支镜像的 Dev 发布](https://github.com/world-sim-dev/zeus/actions/runs/47830234706) 已就绪。随后 [Batch 热修的 Dev 发布](https://github.com/world-sim-dev/zeus/actions/runs/48001414826) 从含 #570 的 `dev` 提交运行，实际部署使用独立填写的 Batch 分支镜像。该镜像源码仍按成片短边返回 `resolution`。在实际 Pod 上回查三条请求 `1080p` 的旧 fake 任务，详情均成功返回视频地址，`resolution` 均为 `480p`。

**How to apply**　先在发布 job 的 `updating` 和 `ready` 事件取目标服务、镜像 tag 和 digest，再回读实际 Pod，按镜像 tag 查对应 Controller。GitHub Actions 的 `headSha` 标识工作流运行的提交，手动发布指定的镜像 tag 决定容器内的代码。同环境的 API、OpenAPI 和 Dispatcher 也可能运行不同版本，按验收入口核对对应服务。发布回执、实际 Pod、接口实测和本地回归各自保留证据。

方舟规格回归使用同组织 API Key 调用 `GET /compatible/ark/api/v3/contents/generations/tasks/{id}`，选择已成功且成片短边与请求档位不同的任务，断言 `resolution` 等于请求档位。fake 历史任务可验证详情回包，从历史创建记录或请求回执确认原始参数。需要核对真实画幅和成片像素时，另取真实模型产物检查视频流。

## 2026-12-08 重部署后回查同一批任务

Dev OpenAPI 在北京时间 15:11 就绪。按 [Magi Dev 重部署](https://github.com/world-sim-dev/zeus/actions/runs/48007926540) 与 ACK 实际 Pod 镜像摘要确认，镜像源码包含 #570 的方舟改动和 #571 的 Batch 改动。15:14 用同组织临时 Key 读回同样的三条历史 fake 任务，创建时均请求 `1080p`，画幅为 `1:1`、`21:9` 和 `16:9`。三条详情均从 `480p` 改为 `1080p`，均为 HTTP 200 和 `succeeded`，都带视频地址，各自的 `duration` 保持一致。无 Key 查询仍返回 401。临时 Key 已禁用。

复验按原 Task ID 对照 `resolution`、终态与视频地址，无需重新生成。该证据覆盖保存了请求档位的历史任务。旧数据缺少档位时的回退分支从 [#570 的 Controller 回归](https://github.com/world-sim-dev/zeus/pull/570/files) 回查。

## 2026-12-08 Staging CN 的 1080p 六画幅

[双 Staging 发布](https://github.com/world-sim-dev/zeus/actions/runs/48011962717) 的 OpenAPI 和 Batch Dispatcher 均上线含 #570 与 #571 的镜像，CN 与 Global 的实际 Pod 摘要一致。CN 使用真实 `magi-2` 各生成 4 秒的 `1080p` 样片，六条均成片，方舟详情全部返回 `1080p`。实际像素分别为 `1:1` 1440×1440、`3:4` 1248×1664、`4:3` 1664×1248、`21:9` 2206×946、`9:16` 1080×1920、`16:9` 1920×1080。

`21:9` 样片的 `ratio` 字段省略，另外五条正常。`2206:946` 约分为 `1103:473`，无法命中支持的 `21:9` 枚举。该版本仅在成片像素精确匹配时用像素回填 `ratio`，也可以采用相同资产的产物显示比例元数据。要定位元数据为何未被采用，按任务 ID `878919621003845` 和回包 Trace `9c031257e29007226f0c88b22d0bb929` 回查对应资产。 [方舟 GET 规格契约](https://github.com/world-sim-dev/zeus/blob/3aa193a8565bac8966cf2e589915cf9db123c7dd/docs/openapi-ark.md)

## 2026-12-08 Staging Global 的 1080p fake 对照

同一 [双 Staging 发布](https://github.com/world-sim-dev/zeus/actions/runs/48011962717) 后，Global 测试组织当次仅有 `magi-2-fake`，用其两种可选画幅 `16:9`、`9:16` 各生成 4 秒。两条任务分别为 `878921592600773` 与 `878921595295941`，均成功，详情均返回 `1080p`，实际 fake 视频均为 720×480，详情省略 `ratio`。历史 `720p` 任务 `872950286054533` 回查也返回 `720p`。这组对照能证明分辨率字段读取的请求档位，真实画幅的成片证据见同日 CN 用例。

## 2026-12-09 指定模型复验与 ratio 修复

[双区 Staging 发布](https://github.com/world-sim-dev/zeus/actions/runs/48218292740) 的 OpenAPI 镜像包含 [固定比例优先回显](https://github.com/world-sim-dev/zeus/commit/038a93a0e2cea69d006dcbdd7cf63542969c47a6)；后续 [CN Platform 单独发布](https://github.com/world-sim-dev/zeus/actions/runs/48226937314) 对应不同镜像，不能据此推断 OpenAPI 已换版本。按用户指定用 CN `test-magi-2` 生成六种固定画幅，六条均成功回传 `1080p` 及各自请求的 `ratio`。`21:9` 成片仍为 2206×946，详情已返回 `21:9`，任务 `879260915768645`。

Global 测试组织登录有效，目录当时只有 `magi-2-fake`。按指定模型 `magi-2` 实发 `1080p 16:9` 后，建单返回 HTTP 400 `InvalidEndpointOrModel.NotFound`，字段为 `model`，Trace `445fa47d749652534141afab6408bdc6`。该镜像在产品模型配置缺失或停用时返回此错误，组织访问策略在模型解析之后处理。复查沿目标环境实际模型目录与同一组织的正常创建入口进行。 [模型解析](https://github.com/world-sim-dev/zeus/blob/038a93a0e2cea69d006dcbdd7cf63542969c47a6/modules/domain/src/main/java/co/sandai/zeus/domain/modelconfig/ModelConfigService.java)

### 2026-12-09 Global 真实模型恢复后复验

[双区后续部署](https://github.com/world-sim-dev/zeus/actions/runs/48249194074) 将两区 OpenAPI 更新到 `b8335a40`，实际 Pod 读回与发布摘要一致。随后 Global 同组织目录可见 `magi-2`，使用真实模型以 `1080p` 分别生成 `16:9`、`1:1`、`3:4`、`4:3`、`21:9`、`9:16`，六条均交付，方舟 GET 的 `resolution` 和 `ratio` 与请求一致。Global `21:9` 任务 `879264325835717`、CN `test-magi-2` 的对照任务 `879264321912517` 均实际为 2206×946，详情均返回 `1080p` 和 `21:9`。这次复验以新的实际镜像、模型目录和生成回执为依据。
