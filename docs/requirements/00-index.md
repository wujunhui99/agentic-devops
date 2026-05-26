# Agentic DevOps 需求文档总览

## 背景

传统 DevOps / 研发管理平台主要服务人类研发团队。人类可以依赖经验、上下文记忆、组织权限理解和跨系统判断完成研发协作。

AI coding agent 的工作方式不同：

- 上下文经常是一次性的，新会话缺少历史记忆。
- 执行过程需要结构化记录，否则难以复盘。
- 成功/失败不能只靠 agent 自述，需要交付证据。
- 长耗时与失败通常来自权限、环境、项目知识、CI/CD、数据库、生产验证等缺口。
- 经验必须沉淀到项目文档或外部知识库，才能改善下一次 agent 开发效率。

Agentic DevOps 的目标是为 AI Agent 重新设计研发协作与交付流程。

## 核心对象

```text
Workspace / 个人或组织空间
  └── Project / 项目
        ├── Repository / 代码仓库
        └── Requirement / 需求
              └── Task / Agent 执行任务
                    ├── Execution Report / 执行报告
                    ├── Evidence / 交付证据
                    └── Knowledge Candidate / 知识沉淀候选
```

## 核心原则

1. **需求描述目标，不描述一次修复动作。**
   - 修复、返工、补验证、补文档，默认作为原需求下的新 Task。
   - 只有事故、跨需求影响、原需求不可定位、独立风险较大等情况，才单独创建修复类需求。

2. **Task 是 Agent 的执行单元。**
   - 一个需求可以有多个 Task。
   - 不同 Task 可以由 Codex、Claude Code、Hermes Agent、OpenClaw 或自定义 agent 执行。

3. **执行结束必须沉淀结构化报告。**
   - 成功/失败/阻塞状态。
   - 耗时、阻塞原因、权限缺口、改进策略、经验、证据。

4. **经验不能只留在聊天记录里。**
   - 需要形成可审查、可接受、可拒绝、可应用的 Knowledge Candidate。
   - 最终可以回灌到项目文档，如 `AGENTS.md` 引用的详细文档。

5. **人类监管，Agent 执行。**
   - 平台要给 Agent 使用，也要给人类看得懂、管得住、审得清。

## 文档拆分

- [01-positioning.md](01-positioning.md)：产品定位、对标范围、非目标。
- [02-domain-model.md](02-domain-model.md)：用户、组织、项目、仓库、需求、Task、报告、知识候选。
- [03-mvp-requirements.md](03-mvp-requirements.md)：第一阶段必须实现的功能范围。
- [04-cli-and-reporting.md](04-cli-and-reporting.md)：CLI 命令、token 登录、Task 生命周期、执行报告字段。
- [05-knowledge-feedback.md](05-knowledge-feedback.md)：经验沉淀、项目文档回灌、AGENTS.md 引用策略。
