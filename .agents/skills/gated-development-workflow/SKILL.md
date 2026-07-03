---
name: gated-development-workflow
description: Use when handling project development work such as feature requests, bug fixes, refactors, behavior changes, interface changes, implementation tasks, PR preparation, code review work, or Feishu/Slack/IM-driven Claude Code or Codex collaboration on a shared development board, edge device, remote Linux host, or server. Enforces gated documents, task traceability, configurable workspace discipline, concurrency checks, resource recording, and GitLab commit author identity mapping.
---

# 门禁式多人协作开发流程

## 概览

使用“先文档、再审批、再实现、再评审”的开发流程，并为共享开发主机上的多人协作增加任务追溯、工作区约束、并发控制和 GitLab 身份映射。

正文默认使用中文。YAML frontmatter 中的 `name` 和 `description` 建议保留英文或中英混合，因为它们用于触发 skill。

本 skill 适用于任何能运行 Claude Code 或 Codex 的共享开发环境，包括但不限于 nVidia Jetson、树莓派、工控机、远程 Linux 主机、边缘设备和普通服务器。

## 核心规则

开发类任务默认使用本流程，不要因为任务小就跳过。

只有用户在当前任务中明确说出以下类似表达时，才可以跳过“需求设计”和“实施计划”的审批门禁：

- “直接改”
- “跳过文档流程”
- “临时实验”
- “无需设计文档”
- “只解释不修改”
- “只做代码审查”

即使用户跳过文档审批门禁，只要任务来自飞书、Slack、企业微信等多人协作入口，或者在共享开发主机上执行，仍不得跳过：

- 任务追溯
- 工作区边界
- 操作者记录
- 敏感信息保护
- 并发冲突检查
- Git commit author 身份映射

## 工作区配置

本 skill 不写死工作目录。项目或机器人必须提供一个共享工作区，本文统一称为：

```text
<AGENT_WORKSPACE>
```

`<AGENT_WORKSPACE>` 可以来自：

- 项目 `CLAUDE.md` / `AGENTS.md`
- 机器人服务端配置
- 环境变量 `AGENT_WORKSPACE`
- 用户在任务中明确指定的路径

如果没有找到明确工作区，必须先询问用户或管理员，不得自行选择 `~`、`/tmp`、系统目录或仓库外未知路径。

推荐结构：

```text
<AGENT_WORKSPACE>/
  projects/
  agent-tasks/
  agent-runtime/
  agent-outputs/
  agent-cache/
  agent-logs/
  config/
```

AI 产生的临时文件、日志、交付物和任务记录必须留在 `<AGENT_WORKSPACE>` 内。除非用户明确批准具体路径和原因，不得写入工作区外路径。

## 必读引用

按任务需要读取以下引用文件：

- 任务目录和文档模板：`references/collaboration-task-templates.md`
- GitLab author、pusher、分支和 MR 规则：`references/gitlab-identity.md`
- 多人并发、任务锁、文件重叠和冲突处理：`references/concurrency-control.md`

## 任务目录

每个多人协作入口触发的开发任务，都必须创建：

```text
<AGENT_WORKSPACE>/agent-tasks/TASK-YYYYMMDD-HHMMSS-<short-id>/
```

最小文件：

```text
task.md
operator.json
plan.md
result.md
resource-usage.md
files-planned.txt
files-changed.txt
git-info.md
logs/
```

修改项目代码前，必须先记录任务。

## 并发模型

默认策略：一个任务，一个分支，一个追溯目录。

不要让多名用户直接在同一个共享分支上开发。每个任务从最新目标分支创建独立任务分支：

```text
feat/TASK-YYYYMMDD-HHMMSS-short-desc
fix/TASK-YYYYMMDD-HHMMSS-short-desc
chore/TASK-YYYYMMDD-HHMMSS-short-desc
```

修改代码前必须：

1. 检查仓库状态和当前分支。
2. 确认没有不属于当前任务的未提交改动。
3. 检查活跃任务锁、计划修改文件和已修改文件。
4. 如果其他活跃任务涉及同一文件、模块、接口、schema 或配置，停止并请求人工协调。
5. 如果没有重叠，创建或更新当前任务锁后继续。

冲突风险不明确时，保守处理：停止并询问，不要猜。

## 项目文档位置

开发文档放在当前项目仓库：

```text
docs/
  tasks/
    YYYY-MM-DD-task-name/
      01-requirements-design.md
      02-implementation-plan.md
      03-implementation-review.md
      04-pr-code-review.md
```

同一个任务的四份文档必须放在同一目录。

## 审批门禁

代码修改前有两个硬门禁，除非用户明确跳过：

1. 写 `01-requirements-design.md`，然后停止并请求明确审批。
2. 审批通过后写 `02-implementation-plan.md`，然后停止并请求明确审批。
3. 实施计划明确通过后，才可以修改生产代码、测试、配置或项目行为。

“同意方案”“方案通过”“继续写实施计划”“实施计划通过”“开始开发”等同类表达视为审批通过。用户提出修改意见时，更新对应文档并再次请求审批。

读取文件、了解项目、创建任务记录和创建审批文档可以在审批前执行。

## 执行流程

### 1. 识别操作者和任务

对于来自飞书、Slack、企业微信等入口的任务：

- 识别用户 ID、open ID、union ID 或平台等价身份。
- 从身份映射表解析 Git author name/email。
- 创建任务目录。
- 写入 `task.md` 和 `operator.json`。
- 记录初始资源占用。

如果身份映射缺失，可以继续做分析和文档，但不得提交代码。

### 2. 检查项目

写设计文档前检查：

- `README`、`AGENTS.md`、`CLAUDE.md`、已有 `docs/`、测试、脚本和构建命令。
- 相关源码和公共接口。
- 当前分支、远端、仓库状态和已有未提交改动。

只有当合理假设风险较高时才提问；否则把假设写进文档。

### 3. 规划分支和并发

实施前：

- 确定目标分支。
- 创建或选择任务分支。
- 检查活跃锁和计划修改文件重叠。
- 实施计划明确后写入 `files-planned.txt`。
- 如存在重叠，停止并请求协调。

### 4. 需求和方案

按模板创建 `01-requirements-design.md`，同时更新任务目录中的 `plan.md`。请求明确审批并停止。

### 5. 实施计划

方案审批通过后，按模板创建 `02-implementation-plan.md`，包含计划修改文件和验证命令。请求明确审批并停止。

### 6. 开发实施

审批通过后：

- 按已批准的方案和计划实现。
- 变更范围限制在任务分支和任务目录内。
- 不覆盖无关用户改动。
- 如果出现重大方案变化，先更新文档并请求确认。
- 可行时运行计划中的验证命令。

### 7. 评审和追溯

开发后：

- 创建 `03-implementation-review.md`。
- 创建 `04-pr-code-review.md`。
- 写入 `files-changed.txt`。
- 记录最终 `resource-usage.md`。
- 更新 `result.md`。
- 更新 `git-info.md`。

### 8. 提交和推送

提交前确认：

- commit message 包含 task ID。
- Git author 来自 `operator.json`。
- 当前分支是任务分支。
- 没有包含无关改动。

使用：

```bash
git commit --author="<git_author_name> <git_author_email>" -m "<task-id>: <message>"
```

优先推送任务分支并创建 MR。除非项目明确允许且用户确认，不得直接推送到共享分支。

## 常见错误

| 错误 | 正确行为 |
| --- | --- |
| 多人同时修改同一共享分支 | 每个任务创建独立分支。 |
| 只写设计就开始改代码 | 等设计和实施计划都审批通过。 |
| 把沉默当审批 | 等明确审批表达。 |
| 忽略活跃任务的文件重叠 | 停止并请求人工协调。 |
| 把 push 账号当 commit author | author 必须来自操作者映射。 |
| 把生成文件写到工作区外 | 产物必须留在 `<AGENT_WORKSPACE>` 内。 |
| 没运行测试却声称通过 | 先运行命令，或说明无法运行的原因。 |

## 完成标准

任务完成必须满足：

- 多人协作入口任务已有追溯文件。
- 除非明确跳过，已存在审批通过的设计和实施计划文档。
- 代码变更符合已批准文档，或记录了已批准的偏差。
- 已存在实现评审和 PR/code review 文档。
- 已记录资源占用和变更文件。
- 如创建 commit，commit author 身份正确。
- 已记录验证结果。

