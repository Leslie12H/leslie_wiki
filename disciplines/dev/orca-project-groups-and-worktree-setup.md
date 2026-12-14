---
name: orca-project-groups-and-worktree-setup
type: pitfall
created: 2026-12-14
updated: 2026-12-14
tags: [orca, git, worktree, pnpm]
links: [relocated-git-worktree-repair]
---

# Orca 项目分组与工作树依赖安装

## Why

侧栏的项目组管理归类和显示顺序。跨仓工作区的 Source Control 范围取决于工作区类型和实际挂载的 Git 工作树。要一起审查多个仓的改动，逐项核对面板列出的仓库。

工作树初始化从工作树根目录运行。被登记的仓库若把 Node 项目放在子目录，直接填写 `pnpm install` 会找不到目标 `package.json`。

## How to apply

1. 归类使用项目行的「移至群组」。拖拽后展开目标组回读成员。用 `orca repo show --repo <项目> --json` 确认 Orca 登记的是 Git 还是 Folder。跨仓联调时再到 Source Control 确认两个仓的名称均可见。 [Orca Worktrees](https://orca.dev/docs/model/worktrees)
2. 核对目标基准分支的 `package.json`、`pnpm-workspace.yaml` 和 `pnpm-lock.yaml`。项目根目录有 Node 清单时用 `pnpm install`。Node 项目位于子目录时，用 `pnpm --dir <相对目录> install`。
3. 在「项目设置 → 钩子与清理」更新本机设置脚本，回读脚本、运行策略与实际命令源。本机脚本存在时，界面可能显示「仅限本地」，同时 CLI 的 `commandSourcePolicy` 仍为空。命令来源选项和覆盖优先级以当前版本为准。配置回读与新建工作树后安装成功是两项验收。 [Orca 初始化脚本与命令来源](https://orca.dev/docs/model/orca-yaml)
