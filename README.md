# Gated Development Workflow Skill

`gated-development-workflow` 是一个项目级 Agent Skill，用于让 Codex、Claude Code 等编程 agent 在开发任务中遵守“先文档、再审核、再实施、最后评审”的门禁流程。

新版同时支持多人共用一台共享开发主机的协作场景，例如通过飞书、Slack、企业微信、CLI 或其他入口调用开发板、边缘设备、远程 Linux 主机或服务器上的 Claude Code/Codex 完成开发任务。

## 这次升级的核心变化

相较于 2026-07-02 的旧版，本次升级重点包括：

- 从单纯的项目文档门禁，扩展为“文档门禁 + 任务追溯 + 并发控制 + Git 身份映射”。
- 从 nVidia Nano 单一场景，泛化为任意可运行 Claude Code/Codex 的共享开发主机。
- 移除固定 `/home/nvidia/agent-workspace` 路径，改为由用户、项目或机器人指定 `<AGENT_WORKSPACE>`。
- 新增一任务一分支、活跃任务锁、计划修改文件重叠检测和冲突处理规则。
- 新增协作平台用户到 GitLab commit author 的映射规范。
- 将长模板拆分到 `references/`，保持 `SKILL.md` 精简。

## 用途

启用后，agent 在处理功能开发、bugfix、重构、行为变更、接口变更、PR 准备或 code review 相关任务时，会默认执行以下流程：

1. 在 `docs/tasks/YYYY-MM-DD-task-name/01-requirements-design.md` 生成需求理解及方案设计文档。
2. 等待用户明确审核通过。
3. 在 `docs/tasks/YYYY-MM-DD-task-name/02-implementation-plan.md` 生成实施计划文档。
4. 再次等待用户明确审核通过。
5. 开始代码实现。
6. 实现完成后生成 `03-implementation-review.md`，比对方案与代码实现，并说明功能、目录结构、对外接口能力、使用方法和验证结果。
7. 生成 `04-pr-code-review.md`，用于 PR 描述、自查和 code review 记录。

在共享开发主机协作场景下，还会要求：

1. 使用用户或项目指定的 `<AGENT_WORKSPACE>`。
2. 为每个协作任务创建 `agent-tasks/TASK-YYYYMMDD-HHMMSS-<short-id>/`。
3. 记录操作者、目标、方案、结果、资源占用、变更文件和 Git 信息。
4. 每个任务使用独立分支，提交前检查活跃任务锁和文件重叠。
5. commit author 根据协作平台用户映射表设置，push 账号可以是机器人账号或项目访问令牌。

默认文档语言为中文。

## 适用场景

- 功能开发
- bugfix
- 重构
- 行为变更
- 对外接口变更
- 项目实施任务
- PR 准备
- code review 记录
- 多人通过飞书、Slack、企业微信等入口操作同一台开发主机
- Claude Code/Codex 运行在开发板、边缘设备、远程 Linux 主机或服务器上的团队协作开发

如果当前任务需要跳过文档审批门禁，用户必须显式说明，例如：

- `直接改`
- `跳过文档流程`
- `临时实验`
- `无需设计文档`
- `只解释不修改`
- `只做代码审查`

注意：共享开发主机场景下，即使跳过文档审批门禁，也不能跳过任务追溯、工作区边界、身份记录、并发检查和 Git author 映射。

## 工作区配置

本 skill 不写死工作目录。共享开发主机工作区用 `<AGENT_WORKSPACE>` 表示，可通过以下方式指定：

- 项目 `CLAUDE.md` / `AGENTS.md`
- 机器人服务端配置
- 环境变量 `AGENT_WORKSPACE`
- 用户在任务中明确指定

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

如果 `<AGENT_WORKSPACE>` 未配置，agent 必须先询问，不得自行选择 `~`、`/tmp`、系统目录或仓库外未知路径。

## 仓库结构

```text
.
├── .agents/
│   └── skills/
│       └── gated-development-workflow/
│           ├── SKILL.md
│           ├── CHANGELOG.md
│           ├── agents/
│           │   └── openai.yaml
│           └── references/
│               ├── collaboration-task-templates.md
│               ├── concurrency-control.md
│               └── gitlab-identity.md
├── AGENTS.md
├── CLAUDE.md
├── README.md
└── .gitignore
```

## 安装方法

### 方式一：复制到单个项目

1. 克隆本仓库：

```bash
git clone git@github.com:RunnerL/gated-development-workflow-skill.git
```

2. 将以下文件复制到目标项目根目录：

```text
.agents/skills/gated-development-workflow/
AGENTS.md
CLAUDE.md
```

3. 在目标项目中配置 `<AGENT_WORKSPACE>`。例如在项目 `CLAUDE.md` 中写明，或由机器人服务端设置环境变量 `AGENT_WORKSPACE`。

4. 重新打开 Codex 或 Claude Code 会话，让 agent 读取项目指令。

### 方式二：只安装 skill，不覆盖项目指令

如果目标项目已经有自己的 `AGENTS.md` 或 `CLAUDE.md`，只复制：

```text
.agents/skills/gated-development-workflow/
```

然后把下面内容合并到目标项目已有的 `AGENTS.md` 或 `CLAUDE.md`：

```markdown
## Gated Development Workflow

For feature requests, bug fixes, refactors, behavior changes, interface changes, implementation tasks, PR preparation, code review work, or shared-host collaboration tasks, use the project skill `$gated-development-workflow`.

Default behavior:

- Write generated task documents in Chinese unless the user or project explicitly asks for another language.
- Use `docs/tasks/YYYY-MM-DD-task-name/` for project development documents.
- Use the configured `<AGENT_WORKSPACE>` for shared-host task traceability, outputs, logs, and caches.
- Do not start code changes until both required approval gates pass unless the user explicitly opts out.
- Do not skip task traceability, workspace boundaries, identity records, concurrency checks, or Git author mapping for shared-host collaboration tasks.

The document approval gates may be skipped only when the user explicitly opts out in the current task with wording such as "直接改", "跳过文档流程", "临时实验", "无需设计文档", "只解释不修改", or "只做代码审查".

If `<AGENT_WORKSPACE>` is not configured, ask the user or administrator for it before creating files outside the repository.
```

## 使用方法

普通项目开发任务：

```text
请给用户模块增加手机号登录能力。
```

agent 应先生成：

```text
docs/tasks/YYYY-MM-DD-phone-login/01-requirements-design.md
```

并等待你明确回复类似：

```text
方案通过，继续写实施计划。
```

共享开发主机任务：

```text
通过飞书用户张三提交需求：请修复设备启动后日志目录不存在导致服务失败的问题。工作区是 /data/agent-workspace。
```

agent 应先确认或使用 `<AGENT_WORKSPACE>`，建立任务追溯目录，检查并发冲突，再进入文档和实施流程。

## 维护

- 修改 skill 行为或模板时，请同步更新 `.agents/skills/gated-development-workflow/CHANGELOG.md`。
- `SKILL.md` 是 agent 实际读取的核心流程文件。
- `references/` 存放按需读取的长模板和细则。
- `AGENTS.md` 和 `CLAUDE.md` 是项目级触发指令示例，可按项目需要合并或改写。

## 验证

可以使用 Codex skill creator 的校验脚本验证 skill 基本格式：

```bash
$env:PYTHONUTF8='1'
python path/to/skill-creator/scripts/quick_validate.py .agents/skills/gated-development-workflow
```

期望输出：

```text
Skill is valid!
```
