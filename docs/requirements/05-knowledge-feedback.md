# 项目知识沉淀机制

## 背景

AI coding agent 的核心问题之一是缺少长期项目记忆。

例如 Codex、Claude Code 等工具经常以新会话方式执行任务。如果经验只存在于某次聊天记录、某个 PR 评论或某个临时报告中，下一次 agent 仍然会重复踩坑。

Agentic DevOps 需要把每次 Task 的经验变成可复用资产。

## 目标

知识沉淀机制要解决：

1. 本次 Task 产生了哪些经验。
2. 哪些经验值得长期保留。
3. 应该写入哪个项目文档。
4. 是否需要 human review。
5. 如何让下次 agent 自动读到。

## 不直接写入 AGENTS.md

不建议把所有经验直接追加到 `AGENTS.md`。

原因：

- `AGENTS.md` 应该是入口和导航，不应该无限膨胀。
- Task 经验有临时性，需要筛选。
- 不同经验适合不同文档。
- 自动追加容易污染长期上下文。

推荐方式：

```text
AGENTS.md
  -> docs/agent-guides/project-conventions.md
  -> docs/agent-guides/debugging.md
  -> docs/agent-guides/testing.md
  -> docs/agent-guides/deployment.md
  -> docs/agent-guides/permissions.md
  -> docs/agent-guides/common-pitfalls.md
```

AGENTS.md 只保留短 map，详细知识进入 docs。

## Knowledge Candidate

Task 结束后，从执行报告中形成知识候选。

### 状态

- `candidate`：候选，未处理。
- `accepted`：确认值得沉淀。
- `rejected`：不沉淀。
- `applied`：已应用到项目文档。
- `superseded`：被更新的知识替代。

### 类型

- `project_convention`：项目约定。
- `debugging_method`：调试方法。
- `testing_method`：测试方法。
- `deployment_method`：部署方法。
- `common_pitfall`：常见坑。
- `permission_or_environment`：权限或环境。
- `agent_prompt_improvement`：agent prompt 改进。
- `reference`：外部参考。

### 字段

- `id`
- `task_id`
- `project_id`
- `type`
- `title`
- `content`
- `suggested_target_file`
- `status`
- `created_at`
- `reviewed_by_user_id`
- `applied_pr_url`

## 从报告到知识的流程

```text
Task finish
  -> Execution Report
  -> Extract Knowledge Candidate
  -> Human review
  -> Generate docs patch
  -> Optional GitHub PR
  -> Applied
```

MVP 阶段可以只做到前四步：

```text
Task finish
  -> Execution Report
  -> Manual Knowledge Candidate
  -> Web review
```

## 文档回灌策略

### 1. 项目约定

适合文件：

```text
docs/agent-guides/project-conventions.md
```

示例：

```text
本项目数据库迁移以 db/migrations 为唯一可执行 SQL 来源，db/change_log 仅保留 Markdown 审计说明。
```

### 2. 调试方法

适合文件：

```text
docs/agent-guides/debugging.md
```

示例：

```text
生产环境路由问题必须验证 live public route 行为，不能只看本地配置。
```

### 3. 测试方法

适合文件：

```text
docs/agent-guides/testing.md
```

示例：

```text
涉及权限判断的页面必须同时覆盖 owner、member、viewer 和 anonymous 场景。
```

### 4. 部署方法

适合文件：

```text
docs/agent-guides/deployment.md
```

示例：

```text
Kubernetes manifest 删除资源时，kubectl apply 不会自动 prune，必须显式删除旧资源并 smoke test retired endpoint。
```

### 5. 权限与环境

适合文件：

```text
docs/agent-guides/permissions.md
```

示例：

```text
需要验证线上 deploy 时，agent 至少需要 CI/CD read、k8s read 和服务日志 read 权限。
```

### 6. 常见坑

适合文件：

```text
docs/agent-guides/common-pitfalls.md
```

示例：

```text
不要把 agent 的“exit 0”当作任务完成，必须由 controller 验证 evidence。
```

## AGENTS.md 引用策略

项目内 `AGENTS.md` 推荐结构：

```markdown
# Agent Guide

This file is a short map. Read detailed docs before coding.

## Required Reading

- docs/agent-guides/project-conventions.md
- docs/agent-guides/testing.md
- docs/agent-guides/deployment.md
- docs/agent-guides/permissions.md
- docs/agent-guides/common-pitfalls.md
```

Agentic DevOps 未来可以检查：

- 项目是否存在 AGENTS.md。
- AGENTS.md 是否引用了知识文档。
- Knowledge Candidate 是否已经被应用。
- 应用后是否需要开 PR。

## 质量控制

知识沉淀必须避免：

- 把一次性任务进度写成长期规则。
- 把临时 bug 写成永久约定。
- 把 PR 号、commit SHA、短期状态写入长期文档。
- 重复沉淀相同经验。
- 未经确认自动覆盖项目规范。

推荐规则：

- 会在 7 天内过期的信息，不进入长期项目文档。
- 可复用的流程、约定、坑、权限需求，可以进入长期文档。
- 具体 Task 结果保留在 Execution Report，不进入 AGENTS.md。

## 未来能力

- 自动生成文档 patch。
- 自动开 GitHub PR。
- 检测重复知识。
- 检测知识过期。
- 给不同 agent 生成不同上下文包。
- 在启动 Task 前自动提示必读文档。
- 根据失败原因自动推荐补充项目文档。
