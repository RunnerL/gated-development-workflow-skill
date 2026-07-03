# 并发控制

多人共用一台开发主机或开发板时，风险主要来自：任务修改文件重叠、共享分支冲突、本地工作区混杂、生成产物互相覆盖、提交和推送时机不清楚。

默认保守处理：不确定是否冲突时，停止并请求人工协调。

## 基本策略

1. 一个任务使用一个独立分支。
2. 不直接在共享分支上开发。
3. 不在同一个工作区混入无关任务改动。
4. 不把无关本地改动放进当前任务 commit。
5. 两个活跃任务如果涉及同一文件、模块、接口、数据库 schema、配置或生成产物，必须停止并协调。

## 工作区占位

本文使用 `<AGENT_WORKSPACE>` 表示用户或项目指定的共享工作区。它应由项目 `CLAUDE.md`、`AGENTS.md`、机器人配置或环境变量 `AGENT_WORKSPACE` 提供。

如果 `<AGENT_WORKSPACE>` 未配置，不得自行选择路径。

## 推荐锁目录

使用锁文件：

```text
<AGENT_WORKSPACE>/agent-tasks/_locks/
```

推荐结构：

```text
_locks/
  repos/
    <repo-name>.json
  branches/
    <repo-name>__<branch-name>.json
  files/
    <repo-name>__<normalized-path>.json
```

每个锁建议记录：

```json
{
  "task_id": "",
  "repo_path": "",
  "branch": "",
  "operator": "",
  "files": [],
  "created_at": "",
  "expires_at": "",
  "status": "active"
}
```

小团队可以先使用文件锁。团队规模变大后，建议把锁迁移到 SQLite、Postgres、Redis 或机器人服务端数据库。

## 修改前检查

修改代码前执行：

```bash
git status --short
git branch --show-current
git remote -v
git fetch origin
```

然后确认：

- 当前分支是任务分支。
- 任务分支基于最新目标分支创建。
- 未提交改动为空，或全部属于当前任务。
- 当前任务计划修改文件没有和活跃任务锁重叠。

如果发现未知本地改动，必须停止。未经人工确认，不得 stash、reset、clean 或覆盖。

## 重叠检测

将当前任务的 `files-planned.txt` 与活跃任务的 `files-planned.txt`、`files-changed.txt` 对比。

以下情况视为冲突：

- 相同文件。
- 相同模块目录，且其中至少一个任务标记为 broad。
- 相同 API route、CLI 命令、配置文件、migration、生成文件或共享 schema。
- 一个任务修改测试，另一个任务正在修改该测试假设的行为。

发现冲突时报告：

- 当前 task ID 和操作者。
- 冲突 task ID 和操作者。
- 重叠路径。
- 建议协调方式。

建议协调方式：

1. 先完成并合并较早任务，再让后续任务 rebase。
2. 拆分职责，让每个任务拥有不同文件或模块。
3. 将两个需求合并成一个任务和一个分支。
4. 请求维护者决定设计归属和合并顺序。

## 提交和推送时机

一个可验证的工作单元完成后再 commit。推荐小而清晰的任务内 commit，不要把多个无关需求混在一个大 commit。

推送前执行：

```bash
git status --short
git log --oneline --decorate -5
git fetch origin
```

如果目标分支已经前进，应按项目约定 rebase 或 merge。出现冲突时，除非解决方式非常明确，否则停止并请求确认。

只推送任务分支：

```bash
git push origin <task-branch>
```

共享分支优先通过 MR 合入。直接 push 到共享分支必须是例外，并且需要明确批准。

## 冲突处理

发生 merge 或 rebase 冲突时：

1. 将冲突记录到任务目录日志。
2. 识别冲突文件和相关任务负责人。
3. 不猜业务意图。
4. 请求相关操作者或维护者确认解决方案。
5. 解决后在 `result.md` 和 `git-info.md` 记录决策。

## 清理

不得删除其他活跃任务的锁。清理过期锁必须满足：

- 任务已标记完成或废弃。
- 操作者或维护者确认。
- 清理动作记录到任务日志。
