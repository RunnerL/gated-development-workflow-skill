---
name: gated-development-workflow
description: Use when handling project development work such as feature requests, bug fixes, refactors, behavior changes, interface changes, implementation tasks, PR preparation, or code review work that should produce gated project documents before and after code changes.
---

# Gated Development Workflow

## Overview

Follow a document-first development workflow with explicit user approval gates. Default to Chinese for all generated documents unless the project or user asks for another language.

## Core Rule

Use this workflow for project development work by default. Do not decide that a task is too small to use the workflow.

Skip the workflow only when the user explicitly opts out in the current task with wording such as:

- "直接改"
- "跳过文档流程"
- "临时实验"
- "无需设计文档"
- "只解释不修改"
- "只做代码审查"

If the user opts out, state that the workflow is skipped because of the explicit opt-out, then proceed with the requested scope.

## Document Location

Create or update documents under the current project's `docs/tasks/` directory:

```text
docs/
  tasks/
    YYYY-MM-DD-task-name/
      01-requirements-design.md
      02-implementation-plan.md
      03-implementation-review.md
      04-pr-code-review.md
```

Use the current date for `YYYY-MM-DD`. Derive `task-name` from the user's request. Use short, readable lowercase English words or pinyin when a repository convention is not obvious. Keep all four documents for one task in the same directory.

## Approval Gates

There are two hard gates before code changes:

1. Write `01-requirements-design.md`, then stop and ask for explicit approval.
2. After approval, write `02-implementation-plan.md`, then stop and ask for explicit approval.
3. Start code changes only after the implementation plan is explicitly approved.

Treat phrases such as "同意方案", "方案通过", "继续写实施计划", "实施计划通过", "开始开发", or equivalent wording as approval. If the user gives changes or concerns, update the relevant document and ask for approval again.

Do not edit production code, tests, configs, or project behavior before both approval gates pass. Reading files, inspecting the project, and creating the required documents are allowed before approval.

## Workflow

### 1. Understand The Request

Inspect the project before writing the first document:

- Existing `docs/`, `README`, `AGENTS.md`, `CLAUDE.md`, and project conventions.
- Relevant source files and tests.
- Existing public interfaces, commands, and directory patterns.

Ask concise clarification questions only when a reasonable assumption would be risky. Otherwise, document assumptions in the design.

### 2. Requirements And Design Document

Create `01-requirements-design.md` before implementation. Use the required template below. After writing it, summarize the path and ask the user to approve or request changes. Stop.

### 3. Implementation Plan Document

After the design is approved, create `02-implementation-plan.md`. Use the required template below. After writing it, summarize the path and ask the user to approve or request changes. Stop.

### 4. Development

After the implementation plan is approved:

- Implement according to the approved design and plan.
- Keep changes scoped to the approved task.
- If implementation reveals a material design change, update the design or plan and ask for approval before continuing.
- Run the planned verification commands when feasible.

### 5. Implementation Review Document

After development, create `03-implementation-review.md` using the required template below.

If no automated tests exist or cannot be run, explain why and provide manual verification steps.

### 6. PR And Code Review Document

Create `04-pr-code-review.md` using the required template below.

## Document Format Templates

All generated task documents must be Markdown. Keep the section order below. Do not remove a required section; write "无" or "不适用" only when the section truly does not apply. Replace placeholder text with project-specific content.

### 01-requirements-design.md

```markdown
# 需求理解及方案设计: <任务名称>

## 1. 文档信息

| 字段 | 内容 |
| --- | --- |
| 任务名称 | <任务名称> |
| 文档类型 | 需求理解及方案设计 |
| 创建日期 | YYYY-MM-DD |
| 当前状态 | 待用户审核 |
| 关联需求 | <用户原始需求摘要或链接> |
| 负责人 | AI Agent |

## 2. 需求理解

### 2.1 背景

<说明需求来源、业务背景、当前问题。>

### 2.2 目标

- <目标 1>
- <目标 2>

### 2.3 非目标

- <明确不在本次范围内的事项。>

### 2.4 假设与约束

- <技术、时间、兼容性、权限、环境等约束。>

## 3. 现状分析

### 3.1 相关目录与文件

| 路径 | 当前职责 | 与本需求的关系 |
| --- | --- | --- |
| `<path>` | <职责> | <关系> |

### 3.2 当前流程或数据流

<描述现有执行流程、调用链、数据流或用户路径。>

### 3.3 当前问题

- <问题 1>
- <问题 2>

## 4. 方案设计

### 4.1 总体思路

<说明推荐方案的核心思路。>

### 4.2 设计明细

| 模块/文件 | 计划变更 | 设计理由 |
| --- | --- | --- |
| `<path>` | <新增/修改/删除内容> | <理由> |

### 4.3 流程设计

<描述新流程。必要时使用 Mermaid 图。>

### 4.4 接口与数据结构设计

<说明 API、CLI、配置、事件、输入输出、数据结构变化。没有则写“无对外接口变化”。>

### 4.5 异常与边界处理

- <异常或边界场景>: <处理方式>

## 5. 可选方案对比

| 方案 | 描述 | 优点 | 缺点 | 结论 |
| --- | --- | --- | --- | --- |
| 方案 A | <描述> | <优点> | <缺点> | <是否推荐> |

## 6. 验收标准

- [ ] <可验证的验收标准 1>
- [ ] <可验证的验收标准 2>

## 7. 测试与验证预期

- <预期需要的自动化测试、手工验证或命令。>

## 8. 风险与兼容性

| 风险 | 影响 | 缓解措施 |
| --- | --- | --- |
| <风险> | <影响> | <措施> |

## 9. 审核状态

待用户审核。
```

### 02-implementation-plan.md

```markdown
# 实施计划: <任务名称>

## 1. 文档信息

| 字段 | 内容 |
| --- | --- |
| 任务名称 | <任务名称> |
| 文档类型 | 实施计划 |
| 创建日期 | YYYY-MM-DD |
| 当前状态 | 待用户审核 |
| 关联方案 | `docs/tasks/YYYY-MM-DD-task-name/01-requirements-design.md` |
| 负责人 | AI Agent |

## 2. 实施范围

### 2.1 本次实施内容

- <内容 1>
- <内容 2>

### 2.2 不实施内容

- <不实施事项。>

## 3. 实施步骤

| 步骤 | 操作 | 涉及文件 | 预期结果 |
| --- | --- | --- | --- |
| 1 | <操作> | `<path>` | <结果> |

## 4. 文件变更计划

| 路径 | 变更类型 | 说明 |
| --- | --- | --- |
| `<path>` | 新增/修改/删除 | <说明> |

## 5. 测试与验证计划

### 5.1 自动化验证

| 命令 | 目的 | 预期结果 |
| --- | --- | --- |
| `<command>` | <目的> | <预期结果> |

### 5.2 手工验证

- <手工验证步骤 1>
- <手工验证步骤 2>

## 6. 回滚与降级方案

- <如何撤回变更或降低风险。>

## 7. 开放问题

- <仍需用户确认的问题；没有则写“无”。>

## 8. 审核状态

待用户审核。
```

### 03-implementation-review.md

````markdown
# 需求实现评审: <任务名称>

## 1. 文档信息

| 字段 | 内容 |
| --- | --- |
| 任务名称 | <任务名称> |
| 文档类型 | 需求实现评审 |
| 创建日期 | YYYY-MM-DD |
| 当前状态 | 已实现/部分实现/待确认 |
| 关联方案 | `docs/tasks/YYYY-MM-DD-task-name/01-requirements-design.md` |
| 关联计划 | `docs/tasks/YYYY-MM-DD-task-name/02-implementation-plan.md` |
| 负责人 | AI Agent |

## 2. 实现概述

<概述本次实现了什么。>

## 3. 方案与实现一致性评审

| 方案设计点 | 实际实现 | 是否一致 | 说明 |
| --- | --- | --- | --- |
| <设计点> | <代码实现> | 是/否/部分 | <说明> |

## 4. 需求功能实现情况

| 验收标准 | 实现情况 | 证据 |
| --- | --- | --- |
| <验收标准> | 已实现/部分实现/未实现 | <文件、测试或说明> |

## 5. 目录结构介绍

| 路径 | 类型 | 职责说明 |
| --- | --- | --- |
| `<path>` | 目录/文件 | <职责> |

## 6. 对外接口能力介绍

| 接口类型 | 名称/路径 | 输入 | 输出 | 说明 |
| --- | --- | --- | --- | --- |
| API/CLI/UI/配置/事件/无 | <名称> | <输入> | <输出> | <说明> |

没有对外接口变化时写: 本次变更不涉及对外接口能力变化。

## 7. 使用方法

### 7.1 环境准备

<依赖、配置、环境变量。没有则写“无特殊准备”。>

### 7.2 操作步骤

1. <步骤 1>
2. <步骤 2>

### 7.3 示例

```text
<命令、请求或使用示例>
```

## 8. 验证结果

| 验证项 | 命令/步骤 | 结果 | 说明 |
| --- | --- | --- | --- |
| <验证项> | `<command>` | 通过/失败/未执行 | <说明> |

## 9. 偏差与遗留问题

| 项目 | 说明 | 后续处理 |
| --- | --- | --- |
| <偏差或问题> | <说明> | <处理计划> |
````

### 04-pr-code-review.md

```markdown
# PR 及 Code Review 文档: <任务名称>

## 1. 文档信息

| 字段 | 内容 |
| --- | --- |
| 任务名称 | <任务名称> |
| 文档类型 | PR 及 Code Review |
| 创建日期 | YYYY-MM-DD |
| 当前状态 | 待提交/待评审/已评审 |
| 关联实现评审 | `docs/tasks/YYYY-MM-DD-task-name/03-implementation-review.md` |
| 负责人 | AI Agent |

## 2. PR 标题建议

<建议标题>

## 3. PR 描述

### 3.1 背景

<为什么需要这个变更。>

### 3.2 变更内容

- <变更 1>
- <变更 2>

### 3.3 测试结果

- <测试命令和结果摘要。>

### 3.4 风险说明

- <风险和兼容性说明。>

## 4. 变更清单

| 区域 | 文件 | 说明 |
| --- | --- | --- |
| <区域> | `<path>` | <说明> |

## 5. Code Review 自查清单

- [ ] 实现与需求设计一致。
- [ ] 变更范围符合实施计划。
- [ ] 异常与边界场景已处理。
- [ ] 测试或手工验证已记录。
- [ ] 文档已同步更新。
- [ ] 对外接口影响已说明。

## 6. Review 发现与处理

| 问题 | 严重级别 | 处理结果 | 说明 |
| --- | --- | --- | --- |
| <问题> | 高/中/低 | 已修复/接受/待处理/不适用 | <说明> |

没有发现问题时写: 本轮自查未发现阻塞性问题。

## 7. 后续事项

- <后续任务；没有则写“无”。>
```

## Skill Maintenance

When this skill changes, update `CHANGELOG.md` in the skill directory with:

- Date.
- Version or change label.
- Added, changed, fixed, or removed items.
- Reason for the change when it affects workflow behavior.

## Common Mistakes

| Mistake | Correct behavior |
| --- | --- |
| Starting code after only writing the design | Stop until the design is approved and the implementation plan is written and approved. |
| Treating silence as approval | Wait for explicit approval wording. |
| Skipping because the task feels small | Use the workflow unless the user explicitly opts out. |
| Writing generic documents | Tie every section to actual project files, commands, interfaces, and acceptance criteria. |
| Claiming tests passed without running them | Run commands first, or state why verification could not be run. |
| Changing this skill without updating the changelog | Record every behavior or template change in `CHANGELOG.md`. |

## Completion Standard

The task is complete only when:

- Approved design and implementation plan documents exist.
- Code changes match the approved documents or documented approved deviations.
- Implementation review and PR/code review documents exist.
- Verification results are recorded.
