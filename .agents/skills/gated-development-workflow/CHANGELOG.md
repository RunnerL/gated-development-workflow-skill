# Changelog

This file records iterations of the `gated-development-workflow` skill.

## 2026-07-03 - v1.1.0

### Changed

- Changed the skill body and references to Chinese-first wording.
- Generalized the skill from nVidia Nano-specific usage to any shared development board, edge device, remote Linux host, or server that can run Claude Code or Codex.
- Replaced fixed `/home/nvidia/agent-workspace` paths with configurable `<AGENT_WORKSPACE>` guidance.
- Expanded identity wording from Feishu-only to generic collaboration-platform users while keeping Feishu-compatible examples.

## 2026-07-03 - v1.0.0

### Added

- Added shared-host task traceability requirements for collaboration-platform driven development.
- Added workspace boundaries for generated files, logs, cache, outputs, and project code.
- Added GitLab commit author mapping rules for collaboration-platform operators.
- Added concurrency-control guidance for one-task-one-branch development, active locks, overlapping file checks, push timing, and conflict handling.
- Added references:
  - `references/collaboration-task-templates.md`
  - `references/gitlab-identity.md`
  - `references/concurrency-control.md`

### Changed

- Integrated the previous gated document workflow with shared development-host collaboration rules.
- Moved long templates and detailed operational rules into references to keep `SKILL.md` focused.

## 2026-07-02 - v0.2.1

### Fixed

- Fixed the `03-implementation-review.md` template code fence so sections `8. 验证结果` and `9. 偏差与遗留问题` remain inside the implementation review document template.

## 2026-07-02 - v0.2.0

### Added

- Added `CHANGELOG.md` to record skill iteration history.
- Added explicit Markdown templates for all generated task documents:
  - `01-requirements-design.md`
  - `02-implementation-plan.md`
  - `03-implementation-review.md`
  - `04-pr-code-review.md`
- Added a skill maintenance rule requiring future skill changes to update this changelog.

### Changed

- Clarified that required document sections must remain present and use `无` or `不适用` only when truly inapplicable.
- Replaced loose document content descriptions with fixed headings, metadata tables, review tables, and verification sections.

## 2026-07-02 - v0.1.0

### Added

- Created the repo-local `gated-development-workflow` skill.
- Added approval gates for requirements/design and implementation plan documents.
- Added default Chinese output rule.
- Added task document location rule: `docs/tasks/YYYY-MM-DD-task-name/`.
- Added explicit opt-out phrases for skipping the workflow.
- Added project-level `AGENTS.md` and `CLAUDE.md` integration instructions.
