# Orca 快速上手

本文介绍在本仓库中使用 Orca 的日常方式：先理解核心概念，再掌握常用命令，最后按完整流程完成一次“创建 worktree → 开发 → 提交 → 创建 PR → 合并 → 清理”。

> 约定：示例假设主分支为 `main`，使用 GitHub CLI（`gh`）。Orca 命令统一加 `--json` 便于脚本和 Agent 解析，人工执行时可以去掉。更多参数见 `orca <命令> --help` 或 `orca skills get orca-cli`。

## 1. 核心概念

一个 Repo 可以同时拥有多个 Worktree，每个 Worktree 检出一个独立 Branch，并在 Orca 中对应一个 Workspace 和一张 Workspace Card：

```text
Repo（Git 仓库）
├── Worktree A（分支 feat-a）──> Workspace ──> Card（状态 / 备注 / PR）
└── Worktree B（分支 fix-b）──> Workspace ──> Card（状态 / 备注 / PR）
```

| 概念 | 含义 | 要点 |
| --- | --- | --- |
| **Repo（仓库）** | 注册到 Orca 的 Git 仓库 | 用 `orca repo list --json` 查看。每个 Worktree 都属于某个 Repo；省略 `--repo` 时，Orca 从当前目录所在的 worktree 推断。 |
| **Branch（分支）** | Git 分支，提交和 PR 的基本单位 | 每个 Worktree 检出一个独立分支。默认由 Orca 按配置生成名称，也可以用 `--branch` 指定。 |
| **Worktree** | 同一个 Git 仓库的独立检出目录 | 拥有独立的目录、分支、文件状态、终端和 Agent。一个任务一个 Worktree，并行任务互不干扰。默认从项目默认分支创建。 |
| **Workspace** | Orca 中的工作区管理单元 | Git 场景下通常与一个 Orca Worktree 一一对应，包含目录、分支、终端/Agent 以及状态、备注等元数据；Orca 也支持普通文件夹类型的 Workspace。CLI 用 `--worktree <selector>` 选中，界面中显示为 Workspace。 |
| **Card（Workspace Card）** | Orca 界面中代表 Workspace 的卡片 | 展示状态、备注、未读标记和关联的 PR/Issue。用 `orca worktree set` 更新。默认状态有 `todo`、`in-progress`、`in-review`、`completed`，也可使用团队自定义的状态 id。 |

选择器说明：

- `--worktree` 支持 `active`、`name:<名称>`、`branch:<分支>`、`path:<路径>`、`id:<repoId>::<path>` 等；含特殊字符时加引号。
- `active` 表示当前目录所在的、最内层的 Workspace；`worktree rm` 不接受 `active` / `current`，必须给出明确选择器。
- 独立任务用 `--no-parent`；与当前任务相关的后续工作可用 `--parent-worktree active` 建立父子关系。
- 不传 `--base-branch` 时从项目默认分支创建。只有确实要基于某个分支开发时才传，不要默认基于当前功能分支。

## 2. 日常命令

### 2.1 创建与查看 worktree

```bash
# 新建独立任务的 worktree，默认从项目默认分支创建
orca worktree create --name orca-quickstart --no-parent --json

# 可选：创建时直接启动 Agent 并下发首条任务
orca worktree create --name orca-quickstart --no-parent \
  --agent claude \
  --prompt '在 docs/orca-quickstart.md 用中文编写 Orca 快速上手文档' \
  --json

# 基于当前 Workspace 创建一个相关任务的子 worktree
orca worktree create --name follow-up --parent-worktree active --json
```

- `--agent` 的 id 以 `orca agent installed --json` 中 `default: true` 的项或已安装列表为准，这里以 `claude` 为例。
- 需要固定分支名时加 `--branch docs/orca-quickstart`；不传则由 Orca 生成带前缀的分支名，重名时会自动加数字后缀。
- 创建结果会返回 Worktree 标识、路径，以及启动 Agent 时的 handle。

```bash
# 查看跨 worktree 的紧凑总览：项目、PR/Issue、Agent、最近活动等
orca worktree ps --json

# 查看 Orca 管理的 Git worktree 及完整 ID
orca worktree list --json
```

`worktree ps --json` 中每行的 `address.worktree` 可直接作为 `--worktree` 选择器；需要完整的 `id:<repoId>::<path>` 时查看 `worktree list --json`。

### 2.2 查看与启动 Agent

```bash
# 列出 Agent，返回 orca_session_id: 会话 ID
orca agent list --json

# 只看当前 Workspace 中正在工作的 Agent
orca agent list --worktree active --state working --json

# 读取某个 Agent 的对话内容（默认最近 20 条，最多 100 条）
orca agent read orca_session_id:<id> --limit 20 --json

# 在已有 Workspace 中启动或追加一个 Agent 任务
orca agent launch --agent claude --worktree active \
  --prompt '继续完成文档并运行检查' --json
```

- `--state` 可取 `working`、`blocked`、`waiting`、`done`；`blocked` 和 `waiting` 都表示需要人介入，建议同时检查。
- `orca agent read` 读取的是 Agent 的对话/转写内容，不是终端屏幕；读取不会启动 Agent。输出中没有 `state` 只表示状态未知，不代表已经完成。
- 终端 Agent 在首次向 Orca 上报前可能还没有 `orca_session_id:`；查看终端内容请使用 `orca terminal list` / `orca terminal read`。

### 2.3 更新 Workspace Card

```bash
orca worktree set --worktree active \
  --workspace-status in-progress \
  --comment '已复现问题，正在修复' \
  --json
```

常见更新：

```bash
# 评审阶段：关联 PR、标记待评审并提醒关注
orca worktree set --worktree active \
  --workspace-status in-review \
  --pr 42 \
  --comment 'PR #42 待评审' \
  --unread \
  --json

# 清除未读标记、清空备注
orca worktree set --worktree active --read --comment "" --json
```

- 状态值使用 `todo`、`in-progress`、`in-review`、`completed` 或团队配置的自定义 id。
- 建议在复现、修复、检查、交接、遇到阻塞等节点及时更新备注，保持简短、最新。
- `--unread` 提醒人关注，`--read` 清除未读点。

### 2.4 删除 worktree

```bash
# 确认 PR 已合并、工作区干净后，用明确选择器删除
orca worktree rm --worktree id:<repoId>::<path> --json

# 同时尝试删除本地分支（仅在 Orca 能确认分支已合并时才会删除）
orca worktree rm --worktree id:<repoId>::<path> --delete-branch --json
```

- 不接受 `--worktree active` / `current`；请使用 `name:<名称>`、`branch:<分支>`、`path:<路径>` 或完整的 `id:<repoId>::<path>`。
- 不加 `--force` 时，如果有未提交或未跟踪的改动，命令会拒绝删除；`--force` 会丢弃这些改动，只有明确同意丢弃时才使用。
- 删除会停止该 Workspace 的终端和 Agent 会话。如果当前会话就在要删除的 Workspace 中，先确认可以结束会话，或切换到其他 Workspace 再执行。
- `--delete-branch` 只在 Orca 能证明该分支已合入基础分支时删除本地分支，否则会保留。squash 合并后可能无法自动证明，确认 PR 已合并后再手动清理。

### 2.5 提交、推送与创建/合并 PR

```bash
# 在对应 worktree 目录中执行
git status
git add docs/orca-quickstart.md
git commit -m 'docs: add Orca quickstart'

# 推送当前分支并设置上游
git push -u origin "$(git branch --show-current)"

# 创建 PR（base 按实际主分支调整）
gh pr create \
  --base main \
  --head "$(git branch --show-current)" \
  --title 'docs: add Orca quickstart' \
  --body '新增 Orca 快速上手文档：核心概念、日常命令与完整流程。'

# 评审和检查通过后合并
gh pr merge <PR号> --squash --delete-branch
```

- 创建 PR 后，把 PR 号关联到 Workspace Card，方便从卡片直达 PR。
- 合并方式按团队要求选择：示例为 `--squash`，也可用 `--merge`、`--rebase` 或仓库的 merge queue；不确定时先在 PR 页面确认策略。
- `gh pr merge --delete-branch` 会删除远端分支；本地 worktree 和分支再用 `orca worktree rm` 清理。

## 3. 完整流程：从任务到合并

以“新增 Orca 快速上手文档”为例。

### 第 1 步：确认仓库与现有工作区

```bash
orca repo list --json
orca worktree ps --json
```

确认目标仓库已注册到 Orca；如果还没有，可执行：

```bash
orca repo add --path <仓库绝对路径> --json
```

同时查看是否已有相关任务。独立任务新建 Worktree；相关任务可作为子 Worktree 创建。

### 第 2 步：创建 worktree

```bash
orca worktree create --name orca-quickstart --no-parent \
  --branch docs/orca-quickstart \
  --agent claude \
  --prompt '在 docs/orca-quickstart.md 用中文编写 Orca 快速上手文档，只改这个文件并提交。' \
  --json
```

- 独立任务使用 `--no-parent`；不传 `--base-branch`，默认从项目默认分支（通常是 `main`）创建。
- 用 `--branch` 指定分支名；不关心名称时可省略。
- 记下结果中的 Worktree 标识和路径。如果创建时没有启动 Agent，可在进入工作区后执行：

```bash
orca agent launch --agent claude --worktree active --prompt '...' --json
```

### 第 3 步：开始工作并更新 Card

在 Orca 中打开新的 Workspace，或进入结果中的路径：

```bash
cd <worktree-path>

orca worktree set --worktree active \
  --workspace-status in-progress \
  --comment '正在编写 Orca 快速上手文档' \
  --json
```

查看 Agent 进展：

```bash
orca agent list --worktree active --json
orca agent read orca_session_id:<id> --limit 20 --json
```

根据 Agent 的结果继续修改或补充指令；每次有实质进展（复现、修改完成、检查通过、阻塞）都更新 Card 备注。

### 第 4 步：本地检查并提交

```bash
git status
git diff --check
git add docs/orca-quickstart.md
git commit -m 'docs: add Orca quickstart'

orca worktree set --worktree active \
  --comment '文档已完成并提交，准备推送' \
  --json
```

提交前确认只包含本任务的文件，不要把其他改动带入。

### 第 5 步：推送并创建 PR

```bash
git push -u origin "$(git branch --show-current)"

gh pr create \
  --base main \
  --head "$(git branch --show-current)" \
  --title 'docs: add Orca quickstart' \
  --body '新增 Orca 快速上手文档：核心概念、日常命令与完整流程。'
```

记下输出的 PR 号，并更新 Card：

```bash
orca worktree set --worktree active \
  --pr <PR号> \
  --workspace-status in-review \
  --comment 'PR #<PR号> 待评审' \
  --json
```

### 第 6 步：处理评审并合并

根据评审意见继续在同一个 Worktree 中修改、提交、推送：

```bash
git add <修改的文件>
git commit -m 'docs: address review comments'
git push
```

更新 Card 备注（例如“已处理评审意见，等待重新检查”）。CI 和评审都通过后合并：

```bash
gh pr merge <PR号> --squash --delete-branch
```

合并完成后，把 Card 标记为完成：

```bash
orca worktree set --worktree active \
  --workspace-status completed \
  --comment '已合并 PR #<PR号>' \
  --json
```

### 第 7 步：清理 worktree

先切换到主仓库或其他 Workspace，不要在待删除的 Worktree 会话中直接删除，除非已确认会话可以结束。然后使用明确选择器清理：

```bash
# 选择器用创建时返回的 ID，或 worktree ps --json 中的 address.worktree
orca worktree rm --worktree id:<repoId>::<path> --delete-branch --json
```

- 不要随意加 `--force`；如果有未提交改动，或 Orca 无法确认终端和 Agent 已退出，命令会拒绝或提示，先排查。
- 如果 `--delete-branch` 因无法证明已合并而保留了本地分支，确认 PR 已合并后再手动清理。
- 在主仓库目录同步默认分支，并确认清理结果：

```bash
git pull --ff-only
orca worktree ps --json
```

## 4. 记住这几点

- **一个任务一个 Worktree 和一个分支**：并行任务用不同 Worktree 隔离，提交历史清晰。
- **默认从项目默认分支创建**：不要习惯性传 `--base-branch` 或从当前功能分支切出。
- **状态变化就更新 Card**：让团队和 Agent 都能快速看到进展与阻塞点。
- **合并前先完成评审和检查**：删除前确认已合并、工作区干净；不随意使用 `--force`。
