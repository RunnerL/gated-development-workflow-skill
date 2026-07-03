# 协作任务模板

本文使用 `<AGENT_WORKSPACE>` 表示用户或项目指定的共享工作区。

任务文件放在：

```text
<AGENT_WORKSPACE>/agent-tasks/<task-id>/
```

## task.md

```markdown
# Task

## Task ID

TASK-YYYYMMDD-HHMMSS-<short-id>

## Source

- Platform: Feishu / Slack / WeCom / CLI / Other
- Chat ID:
- Message ID:
- Received At:

## Original Request

<粘贴用户原始需求>

## Normalized Goal

<Claude Code 或 Codex 对需求的结构化理解>

## Success Criteria

- <验收标准 1>
- <验收标准 2>
```

## operator.json

不存储 secret。

```json
{
  "source_platform": "feishu",
  "platform_user_id": "",
  "platform_open_id": "",
  "platform_union_id": "",
  "display_name": "",
  "git_author_name": "",
  "git_author_email": "",
  "requested_at": "",
  "approved_by": ""
}
```

## plan.md

```markdown
# Plan

## Context

<当前项目、分支、相关模块>

## Proposed Changes

- <变更点 1>
- <变更点 2>

## Concurrency Check

- Target branch:
- Task branch:
- Active overlapping tasks:
- Planned files:
- Decision: Continue / Stop for coordination

## Risk

- <风险点>

## Verification

- <测试或检查命令>
```

## result.md

```markdown
# Result

## Summary

<完成内容摘要>

## Delivered Artifacts

- <交付文件或链接>

## Verification Result

- <执行过的测试、检查、构建结果>

## Known Issues

- <未解决问题；没有则写 None>
```

## resource-usage.md

```markdown
# Resource Usage

## Before

- Workspace disk usage:
- Project disk usage:
- Available disk:

## After

- Workspace disk usage:
- Project disk usage:
- Available disk:

## Created Paths

- <path>

## Large Files

- <path> - <size>

## Cleanup Recommendation

- <可清理目录；没有则写 None>
```

建议命令：

```bash
df -h
du -sh <AGENT_WORKSPACE>
du -sh <AGENT_WORKSPACE>/projects/<project-name>
du -sh <AGENT_WORKSPACE>/agent-tasks/<task-id>
```

## files-planned.txt

实施计划明确后列出计划修改路径：

```text
path/to/file-a
path/to/file-b
```

如果只能确定模块目录，标记为 broad：

```text
path/to/module/  # broad
```

## files-changed.txt

建议命令：

```bash
git status --short
git diff --name-only
```

## git-info.md

```markdown
# Git Info

## Repository

- Path:
- Remote:
- Base Branch:
- Working Branch:

## Commit

- Commit Hash:
- Commit Author:
- Commit Author Email:
- Committer:
- Commit Message:

## Push

- Pushed By Account:
- Pushed Branch:
- Merge Request:
```

## Project Documents

项目开发文档放在当前项目仓库：

```text
docs/tasks/YYYY-MM-DD-task-name/
  01-requirements-design.md
  02-implementation-plan.md
  03-implementation-review.md
  04-pr-code-review.md
```

必备内容：

- `01-requirements-design.md`：文档信息、需求理解、现状分析、方案设计、可选方案、验收标准、验证预期、风险、审核状态。
- `02-implementation-plan.md`：文档信息、实施范围、步骤、文件变更计划、验证计划、回滚方案、开放问题、审核状态。
- `03-implementation-review.md`：文档信息、实现概述、方案一致性、验收证据、目录变化、接口变化、使用方法、验证结果、偏差。
- `04-pr-code-review.md`：文档信息、PR 标题、PR 描述、变更清单、自查清单、review 发现、后续事项。
