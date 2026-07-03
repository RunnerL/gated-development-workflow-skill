# 共享开发主机 + 协作机器人 + Claude Code/Codex 硬约束

本项目适用于通过飞书、Slack、企业微信、CLI 或其他协作入口调用共享开发主机上的 Claude Code/Codex 进行多人协作开发。共享开发主机可以是 nVidia Jetson、树莓派、工控机、远程 Linux 主机、边缘设备或普通服务器。

Claude Code/Codex 必须优先遵守本文件。

详细执行流程、文档模板、任务追溯模板、并发控制和 GitLab 身份规则见：

```text
.agents/skills/gated-development-workflow/SKILL.md
```

## 1. 必须使用项目 Skill

涉及功能开发、bugfix、重构、行为变更、接口变更、PR 准备、code review 或多人协作开发任务时，必须使用项目 skill：

```text
$gated-development-workflow
```

如果用户明确说“直接改”“跳过文档流程”“临时实验”“无需设计文档”“只解释不修改”“只做代码审查”，可以跳过需求设计和实施计划审批门禁；但任务追溯、工作区约束、身份记录、安全约束、并发检查和 Git 提交身份规则不得跳过。

## 2. 工作区硬约束

共享工作区必须由用户、项目或机器人配置明确指定，本文用以下占位表示：

```text
<AGENT_WORKSPACE>
```

可通过以下方式指定：

- 项目 `CLAUDE.md` / `AGENTS.md`
- 机器人服务端配置
- 环境变量 `AGENT_WORKSPACE`
- 用户在任务中明确指定

如果未配置 `<AGENT_WORKSPACE>`，Claude Code/Codex 必须先询问，不得自行选择 `~`、`/tmp`、系统目录或仓库外未知路径。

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

Claude Code/Codex 产生的文件只能写入：

```text
<AGENT_WORKSPACE>/projects/
<AGENT_WORKSPACE>/agent-tasks/
<AGENT_WORKSPACE>/agent-runtime/
<AGENT_WORKSPACE>/agent-outputs/
<AGENT_WORKSPACE>/agent-cache/
<AGENT_WORKSPACE>/agent-logs/
```

确需写入工作区外路径时，必须先说明原因、目标路径、影响范围，并等待人工确认。

## 3. 任务追溯硬约束

每个协作入口触发的需求必须创建独立任务目录：

```text
<AGENT_WORKSPACE>/agent-tasks/TASK-YYYYMMDD-HHMMSS-<short-id>/
```

任务目录必须记录：

- 用户原始需求和结构化目标。
- 操作者平台身份和 Git author 信息。
- 执行方案和实施结果。
- 资源占用情况。
- 变更文件列表。
- Git 分支、commit、push、MR 信息。

任务执行结果反馈给用户前，必须确认上述信息已落盘。

## 4. 多人并发开发硬约束

默认禁止多人在同一个仓库的同一个共享分支上直接开发。每个任务必须使用独立任务分支：

```text
feat/TASK-YYYYMMDD-HHMMSS-short-desc
fix/TASK-YYYYMMDD-HHMMSS-short-desc
chore/TASK-YYYYMMDD-HHMMSS-short-desc
```

开始修改代码前必须检查：

- 当前仓库是否有未提交改动。
- 当前任务是否已有独立分支。
- 是否存在其他活跃任务正在修改同一仓库、同一分支或同一批文件。
- 本任务分支是否基于最新目标分支创建。

如果两个需求涉及同一文件、同一模块、同一接口或同一数据结构，Claude Code/Codex 必须停止并提示需要人工协调，不得自行并行修改。

## 5. GitLab 身份硬约束

Git push 可以使用专用机器人账号、项目访问令牌或临时指定账号，但 Git commit author 必须来自协作平台用户映射表。

映射表推荐位置：

```text
<AGENT_WORKSPACE>/config/user-git-authors.json
```

提交时必须显式设置 author：

```bash
git commit --author="张三 <zhangsan@company.com>" -m "TASK-YYYYMMDD-HHMMSS-xxx: 提交说明"
```

找不到用户到 Git author 的映射时，不得提交代码。

## 6. 安全硬约束

不得把以下信息写入任务目录、Git 仓库、日志或协作平台消息：

```text
GitLab Token
SSH 私钥
协作机器人 App Secret
数据库密码
云服务密钥
设备 root 密码
```

不得执行会丢失他人工作的命令，除非用户明确授权并确认影响范围：

```bash
git reset --hard
git clean -fd
git checkout -- .
rm -rf <unknown-path>
```

遇到未归属的本地改动、分支冲突、文件锁冲突、合并冲突或身份映射缺失时，必须停止并请求人工确认。
