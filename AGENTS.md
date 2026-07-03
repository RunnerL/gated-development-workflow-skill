# Agent Instructions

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
