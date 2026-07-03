# GitLab 身份规则

Git 身份分为两层：

1. Commit author：真实的任务操作者或需求负责人。
2. Push account：实际向 GitLab 推送分支的账号、机器人账号、deploy key 或 project access token。

推荐使用专用 GitLab 机器人账号或 project access token 进行 push，例如：

```text
agent-bot
```

每次 commit 都必须从协作平台用户映射表中设置真实 author：

```bash
git commit --author="张三 <zhangsan@company.com>" -m "TASK-YYYYMMDD-HHMMSS-xxx: 提交说明"
```

GitLab 中通常会显示：

```text
Author: 张三 <zhangsan@company.com>
Pushed by: agent-bot
```

如果临时使用个人 GitLab 账号 push，也必须设置真实 author，并在 `git-info.md` 中记录审计含义：

```text
Author: 实际需求操作者
Pushed by: 当前 GitLab 认证账号
```

## 映射表位置

本文使用 `<AGENT_WORKSPACE>` 表示用户或项目指定的共享工作区。

推荐映射表位置：

```text
<AGENT_WORKSPACE>/config/user-git-authors.json
```

如果团队只使用飞书，也可以命名为：

```text
<AGENT_WORKSPACE>/config/feishu-git-users.json
```

示例：

```json
{
  "ou_xxx": {
    "platform": "feishu",
    "display_name": "张三",
    "git_author_name": "张三",
    "git_author_email": "zhangsan@company.com"
  },
  "slack_U123": {
    "platform": "slack",
    "display_name": "李四",
    "git_author_name": "李四",
    "git_author_email": "lisi@company.com"
  }
}
```

规则：

- `git_author_email` 应使用对应人员 GitLab 账号已验证的邮箱。
- 映射表只存用户 ID、姓名、邮箱、平台等身份信息。
- 不得在映射表中存 GitLab token、密码、SSH 私钥、飞书/Slack/企业微信 secret。
- 找不到映射时，不得 commit，必须要求管理员补充或确认。

## Commit Message

协作任务创建的 commit 必须包含 task ID：

```text
TASK-YYYYMMDD-HHMMSS-xxx: 简短说明
```

## Branch And MR

优先推送任务分支并创建 Merge Request。除非明确批准，不得直接推送到 `main`、`master`、`dev` 或其他共享分支。

在 `git-info.md` 中记录：

- 仓库路径
- remote URL
- base branch
- task branch
- commit hash
- author name/email
- pusher account
- pushed branch
- MR URL 或 ID
