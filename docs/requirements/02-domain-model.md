# 领域模型：需求与 Task

## 命名原则

Agentic DevOps 使用“需求 / Task”模型，而不是“Task / Run”模型。

```text
Requirement / 需求
  └── Task / Agent 执行任务
```

原因：

- 需求表达用户或业务目标。
- Task 表达一次 agent/human 为达成需求而执行的动作。
- 一个需求可以经历多次实现、修复、验证、部署、复盘。
- Task 更符合 CLI 和 agent 执行语义。

## Requirement / 需求

需求是长期语义对象，描述“要达成什么目标”。

### 需求标题原则

需求标题尽量不要以“修复”为主语。

不推荐：

```text
修复 report 页面看不到的问题
修复 AI 托管直接对话 bug
```

推荐：

```text
支持查看 Agent Task Report
支持 AI 托管直接对话
```

修复、返工、补测试、补部署验证，默认作为原需求下的新 Task。

### 允许单独创建修复类需求的情况

以下情况可以单独创建修复类 Requirement：

1. 线上事故、安全问题、数据问题。
2. 影响范围跨多个需求或多个项目模块。
3. 原需求已经关闭很久，且修复本身有独立价值。
4. 原需求不存在或无法定位。
5. 修复本身需要完整设计、多阶段执行或迁移。

### 字段建议

- `id`
- `project_id`
- `title`
- `description`
- `type`
  - `feature`
  - `improvement`
  - `operation`
  - `research`
  - `incident`
  - `bugfix`
- `status`
  - `draft`
  - `open`
  - `in_progress`
  - `blocked`
  - `completed`
  - `cancelled`
- `source_type`
  - `manual`
  - `github_issue`
  - `github_pr`
  - `linear_issue`
  - `url`
- `source_url`
- `source_external_id`
- `acceptance_criteria`
- `created_by_user_id`
- `created_at`
- `updated_at`

## Task / Agent 执行任务

Task 是具体执行单元，可以由 agent 或 human/controller 创建、启动、结束。

同一个 Requirement 下可以有多个 Task：

```text
需求：支持查看 Agent Task Report

Task 1：设计报告数据结构
Task 2：实现 CLI report 提交
Task 3：实现 Web report 查看
Task 4：修复用户提交后自己看不到 report 的权限问题
Task 5：补充 report 权限测试
Task 6：整理本次经验，生成知识沉淀候选
```

### 字段建议

- `id`
- `requirement_id`
- `project_id`
- `title`
- `description`
- `type`
  - `implementation`
  - `fix`
  - `test`
  - `review`
  - `deploy`
  - `verification`
  - `documentation`
  - `investigation`
  - `rollback`
  - `migration`
  - `knowledge_update`
- `status`
  - `pending`
  - `running`
  - `succeeded`
  - `failed`
  - `blocked`
  - `cancelled`
- `agent_type`
  - `codex`
  - `claude_code`
  - `hermes_agent`
  - `openclaw`
  - `custom`
- `agent_name`
  - 例如 `eino`
- `created_by_user_id`
- `started_by_user_id`
- `finished_by_user_id`
- `started_at`
- `ended_at`
- `duration_seconds`

### 执行上下文字段

- `repository_id`
- `branch`
- `worktree`
- `commit_sha`
- `pr_url`
- `issue_url`
- `session_id`
- `model`
- `token_input`
- `token_output`
- `token_total`

## User / Organization

### User

- `id`
- `name`
- `email`
- `avatar_url`
- `created_at`

### Organization

- `id`
- `name`
- `slug`
- `owner_user_id`
- `created_at`

创建组织时，同时创建或绑定个人用户，该用户默认为组织 owner，拥有最大权限，包括成员管理和踢人。

### Membership

- `organization_id`
- `user_id`
- `role`
  - `owner`
  - `admin`
  - `member`
  - `viewer`

## Project / Repository

### Project

项目可以归属个人，也可以归属组织。

- `id`
- `owner_type`: `user` / `organization`
- `owner_id`
- `name`
- `slug`
- `description`
- `created_at`

### Repository

一个项目可以绑定一个或多个代码仓库。

- `id`
- `project_id`
- `provider`: `github` first
- `url`
- `owner`
- `repo`
- `default_branch`
- `created_at`

## Execution Report / 执行报告

Task 结束时必须生成执行报告。报告字段见 [04-cli-and-reporting.md](04-cli-and-reporting.md)。

## Knowledge Candidate / 知识沉淀候选

Task 报告中的经验不应直接写入长期项目文档，而是先形成候选项，经过确认后再应用。

状态：

- `candidate`
- `accepted`
- `rejected`
- `applied`
- `superseded`
