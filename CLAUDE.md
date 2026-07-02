# Claude Code Instructions

## Gated Development Workflow

For feature requests, bug fixes, refactors, behavior changes, interface changes, implementation tasks, PR preparation, or code review work, follow `.agents/skills/gated-development-workflow/SKILL.md`.

Default behavior:

- Write project documents in Chinese unless the user or project explicitly asks for another language.
- Use `docs/tasks/YYYY-MM-DD-task-name/` for all task documents.
- Do not start code changes until both required approval gates pass.
- Do not skip the workflow because a task seems small.

The workflow may be skipped only when the user explicitly opts out in the current task with wording such as "直接改", "跳过文档流程", "临时实验", "无需设计文档", "只解释不修改", or "只做代码审查".
