# Gated Development Workflow Skill

`gated-development-workflow` 是一个项目级 Agent Skill，用于让 Codex、Claude Code 等编程 agent 在开发任务中遵守“先文档、再审核、再实施、最后评审”的门禁流程。

它适合希望在每个项目内保留需求理解、方案设计、实施计划、实现评审、PR 描述和 code review 记录的团队或个人。

## 用途

启用后，agent 在处理功能开发、bugfix、重构、行为变更、接口变更、PR 准备或 code review 相关任务时，会默认执行以下流程：

1. 在 `docs/tasks/YYYY-MM-DD-task-name/01-requirements-design.md` 生成需求理解及方案设计文档。
2. 等待用户明确审核通过。
3. 在 `docs/tasks/YYYY-MM-DD-task-name/02-implementation-plan.md` 生成实施计划文档。
4. 再次等待用户明确审核通过。
5. 开始代码实现。
6. 实现完成后生成 `03-implementation-review.md`，比对方案与代码实现，并说明功能、目录结构、对外接口能力、使用方法和验证结果。
7. 生成 `04-pr-code-review.md`，用于 PR 描述、自查和 code review 记录。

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

如果当前任务需要跳过流程，用户必须显式说明，例如：

- `直接改`
- `跳过文档流程`
- `临时实验`
- `无需设计文档`
- `只解释不修改`
- `只做代码审查`

## 仓库结构

```text
.
├── .agents/
│   └── skills/
│       └── gated-development-workflow/
│           ├── SKILL.md
│           ├── CHANGELOG.md
│           └── agents/
│               └── openai.yaml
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

3. 在目标项目中重新打开 Codex 或 Claude Code 会话，让 agent 重新读取项目指令。

### 方式二：只安装 skill，不覆盖项目指令

如果目标项目已经有自己的 `AGENTS.md` 或 `CLAUDE.md`，只复制：

```text
.agents/skills/gated-development-workflow/
```

然后把下面内容合并到目标项目已有的 `AGENTS.md`：

```markdown
## Gated Development Workflow

For feature requests, bug fixes, refactors, behavior changes, interface changes, implementation tasks, PR preparation, or code review work, use the project skill `$gated-development-workflow`.

Default behavior:

- Write project documents in Chinese unless the user or project explicitly asks for another language.
- Use `docs/tasks/YYYY-MM-DD-task-name/` for all task documents.
- Do not start code changes until both required approval gates pass.
- Do not skip the workflow because a task seems small.

The workflow may be skipped only when the user explicitly opts out in the current task with wording such as "直接改", "跳过文档流程", "临时实验", "无需设计文档", "只解释不修改", or "只做代码审查".
```

Claude Code 项目则把同等规则合并到 `CLAUDE.md`，并指向：

```text
.agents/skills/gated-development-workflow/SKILL.md
```

## 使用方法

安装后，正常向 agent 提开发需求即可。例如：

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

实施计划通过后，agent 才会开始改代码。

## 维护

- 修改 skill 行为或文档模板时，请同步更新 `.agents/skills/gated-development-workflow/CHANGELOG.md`。
- `SKILL.md` 是 agent 实际读取的核心流程文件。
- `AGENTS.md` 和 `CLAUDE.md` 是项目级触发指令示例，可按项目需要合并或改写。

## 验证

可以使用 Codex skill creator 的校验脚本验证 skill 基本格式：

```bash
python path/to/skill-creator/scripts/quick_validate.py .agents/skills/gated-development-workflow
```

期望输出：

```text
Skill is valid!
```