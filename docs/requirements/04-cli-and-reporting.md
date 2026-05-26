# CLI 与执行报告

## CLI 定位

CLI 是 Agentic DevOps 的核心入口之一。

原因：

- coding agent 执行任务时通常在终端环境中运行。
- 人类 controller 也常在终端分配、启动、结束任务。
- Web 适合查看与管理，CLI 适合执行流集成。

CLI 暂定命令名：

```bash
agentic-devops
```

可以提供短别名：

```bash
adevops
```

最终命名可在开发前再定。

## 登录

### 交互式登录

```bash
agentic-devops login
```

### Token 登录

```bash
agentic-devops login --token <token>
```

Token 绑定个人用户。组织权限通过该用户的 membership 判断。

### 查看当前身份

```bash
agentic-devops whoami
```

输出示例：

```text
user: junhui
workspaces:
  - personal: junhui
  - organization: agenticim
current_workspace: agenticim
```

## 需求命令

### 创建需求

```bash
agentic-devops requirement create \
  --project agents-im \
  --title "支持查看 Agent Task Report" \
  --bind "https://github.com/wujunhui99/agents_im/issues/236"
```

返回：

```text
requirement_id: req_abc123
status: open
url: https://ms.agenticim.xyz/requirements/req_abc123
```

### 查看需求

```bash
agentic-devops requirement view req_abc123
```

### 列出需求

```bash
agentic-devops requirement list --project agents-im
```

## Task 命令

### 创建 Task

```bash
agentic-devops task create \
  --requirement req_abc123 \
  --title "实现 Web report 查看" \
  --agent codex
```

返回：

```text
task_id: task_xyz789
status: pending
url: https://ms.agenticim.xyz/tasks/task_xyz789
```

### 创建并启动 Task

真实使用中常需要一步创建并开始：

```bash
agentic-devops task start \
  --requirement req_abc123 \
  --title "实现 Web report 查看" \
  --agent codex
```

返回：

```text
task_id: task_xyz789
status: running
started_at: 2026-05-26T10:00:00Z
```

### 启动已有 Task

```bash
agentic-devops task start task_xyz789 --agent codex
```

启动时记录当前时刻。

可选字段：

```bash
agentic-devops task start task_xyz789 \
  --agent codex \
  --session-id "codex-session-id" \
  --branch "feat/codex/report-view" \
  --worktree "/home/ws/project/worktrees/report-view"
```

### 结束 Task

```bash
agentic-devops task finish task_xyz789
```

默认进入交互式填写。

也支持参数模式：

```bash
agentic-devops task finish task_xyz789 \
  --status succeeded \
  --summary "完成 report 查看页面并通过本地验证" \
  --blocker "" \
  --improvement "给 agent 增加 CI 查看权限可以减少人工转述" \
  --lesson "报告页面必须按提交者和组织 membership 同时校验权限" \
  --pr "https://github.com/org/repo/pull/123" \
  --commit "abc123"
```

## Agent 类型

内置 agent 类型：

- `codex`
- `claude_code`
- `hermes_agent`
- `openclaw`
- `custom`

自定义名称示例：

```bash
agentic-devops task start task_xyz789 \
  --agent custom \
  --agent-name eino
```

## 执行报告字段

### 基础结果

- `task_id`
- `status`
  - `succeeded`
  - `failed`
  - `blocked`
  - `cancelled`
- `result_summary`
- `started_at`
- `ended_at`
- `duration_seconds`

### Agent 信息

- `agent_type`
- `agent_name`
- `session_id`
- `model`
- `token_input`
- `token_output`
- `token_total`

### 代码与交付信息

- `repository_url`
- `branch`
- `worktree`
- `commit_sha`
- `pr_url`
- `issue_url`

### 阻塞与长耗时原因

枚举建议：

- `missing_permission`
- `missing_context`
- `unclear_requirement`
- `test_failure`
- `dependency_issue`
- `environment_issue`
- `ci_cd_issue`
- `production_access_issue`
- `database_access_issue`
- `kubernetes_access_issue`
- `github_permission_issue`
- `agent_capability_issue`
- `human_waiting`
- `other`

自由文本：

- `blocker_reason`
- `long_duration_reason`

### 改进策略

重点记录权限、环境、流程和上下文改进：

- `permission_improvement`
- `context_improvement`
- `workflow_improvement`
- `tooling_improvement`

权限类示例：

- 给 agent GitHub PR review 权限。
- 给 agent CI/CD 查看权限。
- 给 agent Kubernetes read 权限。
- 给 agent 数据库 schema read 权限。
- 给 agent 日志系统 read 权限。

### 经验沉淀

- `learned_experience`
- `knowledge_candidate_type`
  - `project_convention`
  - `debugging_method`
  - `testing_method`
  - `deployment_method`
  - `common_pitfall`
  - `permission_or_environment`
  - `agent_prompt_improvement`
- `knowledge_candidate_text`

### 证据 Evidence

证据可以是结构化文本或附件链接：

- test command
- test output summary
- CI URL
- deploy URL
- smoke test result
- screenshot
- log excerpt
- PR URL
- commit SHA

## 结束 Task 的交互式流程

```text
1. 结果状态？ succeeded / failed / blocked / cancelled
2. 简要总结？
3. 是否有阻塞原因？
4. 是否有长耗时原因？
5. 缺少哪些权限或环境？
6. 有什么改进策略？
7. 积累了什么经验？
8. 有哪些交付证据？
9. 是否生成知识沉淀候选？
```

## 设计约束

- CLI 输出必须适合 agent 解析。
- 所有 create/start/finish 成功后都返回 ID 和 URL。
- 支持 JSON 输出：

```bash
agentic-devops task finish task_xyz789 --json
```

- 支持非交互模式，方便 agent 自动调用。
- 支持交互模式，方便人类 controller 使用。
