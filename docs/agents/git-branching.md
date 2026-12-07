# Git Branching & Worktrees

建/切/删工作树或分支、提交/推送、开/合 PR/MR、多票集成或并行写入前阅读。分支前缀、禁 `main` 直提与禁推 `wip:` 由 `tools/check-git.sh` 强制。

## 1. 建树前分流

- 独立任务票：基于最新远端 `main` 开独立任务分支与工作树。
- Map/Spec 多票集成：先确认父 issue 已登记集成分支、基线 SHA、合并目标与单一写者并推送，再从集成分支派生子工作树。

## 2. 分支与工作树纪律

- 主目录固定检出 `main`，同步只用 `git merge --ff-only origin/main`；工作树建、列、搬迁脏改动与回收按 `git-worktree` Skill 执行。
- 单分支单写者；`.env` 与只读依赖从主目录复用，可写状态隔离在各自工作树内。
- 禁止使用全局 `git worktree prune` 误伤他人工作树；未获明确授权不删除他人树或改写远端历史。

## 3. 推送与合并授权

- 禁止裸 `--force`；确需强推且获明确授权时只用 `--force-with-lease`。
- 合并前检查目标仓库合并策略（rebase/ff-only 仓库不得引入 merge commit），合并后读回远端状态确认。
