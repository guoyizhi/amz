# Branch 与 Worktree 的区别

## 1. 核心概念

- **Branch（分支）**：Git 中的一条提交线，本质上是一个指向某次提交的可移动指针。分支只记录历史，不提供独立的工作目录。
- **Worktree（工作树）**：一个与仓库关联的独立工作目录，拥有自己的暂存区（index）和 `HEAD`，可以检出任意分支或提交。`git worktree` 命令用于管理这些附加工作目录。

简而言之：**分支是"历史分叉"，worktree 是"物理目录"**。传统做法是在同一个目录里用 `git checkout` / `git switch` 切换分支；而 worktree 让多个分支可以同时存在于不同目录中。

## 2. 关键区别

| 维度 | 单个工作目录 + 多分支 | 多 Worktree |
| --- | --- | --- |
| 工作目录 | 所有分支共用同一个目录 | 每个 worktree 有独立目录 |
| 同时检出 | 同一时刻只能检出一个分支 | 可同时检出多个分支 |
| 工作区状态 | 切换分支时需处理未提交改动，容易冲突或丢失上下文 | 各 worktree 的未提交改动互不影响 |
| 暂存区（index） | 全局共用 | 每个 worktree 独立 |
| 共享内容 | 共享 `.git` 中的提交、分支引用、远端、stash、hooks 等 | 共享同一个仓库对象库，不复制历史 |
| 资源占用 | 只占一份工作目录 | 每个 worktree 都需要一份磁盘空间，但对象库共享、创建很轻量 |
| `HEAD` | 只有一个 | 每个 worktree 各有自己的 `HEAD` |

> 注意：同一个分支默认不能被多个 worktree 同时检出（否则两处提交会互相干扰）。如需临时脱离分支操作，可使用 detached `HEAD`。

## 3. Worktree 相对传统多分支的优势

1. **真正并行**：可以在一个 worktree 上开发功能 A，同时在另一个 worktree 上修复紧急 bug 或进行代码评审，无需反复 stash / checkout。
2. **上下文不被打断**：每个任务的构建产物、编辑器窗口、终端会话、IDE 索引都保留在各自目录中，切换任务只是切换目录，而不是破坏当前工作区。
3. **减少未提交改动带来的风险**：不同任务的修改分处不同目录，不会因误切换分支、误 `checkout -- .` 或 `reset --hard` 而波及别处。
4. **方便多 Agent / 多工具协作**：可以让不同的人或 AI Agent 各占一个 worktree 并行修改，互不抢占文件锁、互不污染工作区。
5. **创建成本低**：worktree 共享底层对象库，创建和删除都很快，不需要像 `git clone` 那样复制完整仓库历史。
6. **便于对比与验证**：可以在一个 worktree 运行主分支基线，在另一个 worktree 运行改动版本，同时做对比测试。

## 4. 注意事项

1. **同一分支不可重复检出**：Git 默认阻止在多个 worktree 中检出同一分支。需要并行开发时，请为每个 worktree 创建对应分支。
2. **每个 worktree 独立管理未跟踪文件和依赖**：`.env`、`node_modules`、构建缓存等通常不会被 Git 共享，需要按需重新安装或配置，注意磁盘空间占用。
3. **共享仓库级配置与引用**：stash 栈、reflog（部分）、远端配置、hooks 等由所有 worktree 共享。使用 stash 时要留意可能影响或误取其他 worktree 的条目，建议使用带说明的 stash 或临时提交。
4. **及时清理**：任务完成后应移除不再需要的 worktree（`git worktree remove`），并删除已合并的分支，避免目录和元数据堆积；目录被手动删除后可用 `git worktree prune` 清理记录。
5. **分支占用关系**：一个分支被某个 worktree 检出时，在其他目录无法直接切换过去，需要先在该 worktree 中释放或使用 detached `HEAD`。
6. **路径与环境假设**：脚本、IDE 配置、绝对路径、端口占用、本地服务等可能假设只有一个仓库目录。多个 worktree 同时运行服务时，注意端口冲突和缓存目录隔离。
7. **不要在主仓库之外随意移动或删除目录**：worktree 的 `.git` 文件记录了与主仓库的关联路径，直接 `mv` 或 `rm` 可能造成失效引用。
8. **提交与推送仍遵循常规流程**：每个 worktree 只是独立的工作目录，分支推送、PR、合并策略与普通分支一致，不会自动同步或合并。

## 5. 常用命令速查

```bash
# 基于现有分支或新分支创建 worktree
git worktree add ../feature-a feature-a
git worktree add -b feature-b ../feature-b main

# 查看所有 worktree
git worktree list

# 移除 worktree（工作区有未提交改动时需加 --force，谨慎使用）
git worktree remove ../feature-a

# 清理已被手动删除目录的 worktree 记录
git worktree prune
```
