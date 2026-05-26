# 产品定位与对标

## 产品定位

Agentic DevOps 是一个面向 AI coding agent 的 DevOps 平台。

它关注的不是“把人类任务面板搬给 agent 用”，而是围绕 agent 的真实执行痛点设计：

- 需求如何被 agent 理解。
- Agent Task 如何启动、计时、结束和复盘。
- 失败、阻塞和长耗时如何被结构化归因。
- 缺少哪些权限、环境、上下文、CI/CD 能力。
- 交付是否有证据，而不是只靠 agent 口头汇报。
- 本次任务产生的经验如何进入项目知识库，改善下一次执行。

## 目标用户

### 直接用户

- 使用 Codex、Claude Code、Hermes Agent、OpenClaw 或自研 coding agent 的开发者。
- 需要管理多个 agent 执行任务的人类 controller。
- 希望把 agent 执行过程标准化、可审计、可复盘的团队。

### 间接用户

- 项目 owner。
- 研发负责人。
- 平台工程团队。
- DevOps / SRE / Infra 团队。

## 对标范围

Agentic DevOps 可以参考多类已有平台，但不是复制其中任何一个。

### DevOps / 研发平台

可参考对象包括但不限于：

- GitLab
- GitHub
- Azure DevOps
- Atlassian Jira / Bitbucket / Compass
- JetBrains Space
- 腾讯蓝鲸 DevOps
- 阿里云云效
- 华为 CodeArts
- Harness
- CircleCI
- Jenkins
- TeamCity

这些平台主要面向人类研发团队，Agentic DevOps 则面向 AI Agent 的研发执行与交付闭环。

### 项目与需求管理

可参考对象包括但不限于：

- Jira
- Linear
- GitHub Issues / Projects
- Notion
- Asana
- Trello
- ClickUp

Agentic DevOps 不以替代这些工具为第一目标，而是补足“Agent 执行层”的记录、复盘和知识反馈。

### 平台工程 / 开发者门户

可参考对象包括但不限于：

- Backstage
- Port
- Cortex
- Humanitec

这些系统启发了服务目录、项目目录、权限与交付上下文管理。Agentic DevOps 需要面向 agent 暴露更结构化的项目上下文。

### AI Agent 运行与观测

可参考对象包括但不限于：

- LangSmith
- Langfuse
- Helicone
- AgentOps
- OpenTelemetry 生态

这些系统更偏 LLM 调用链路、observability 或 agent app 观测。Agentic DevOps 更偏 coding agent 的研发任务、交付证据、权限改进和项目知识沉淀。

## 差异化

传统平台默认“人类会理解上下文”。Agentic DevOps 默认“Agent 需要被喂给正确上下文”。

传统平台默认“人类知道如何复盘”。Agentic DevOps 要求每次 Task 结束都结构化记录：

- 谁执行。
- 何时开始/结束。
- 花了多久。
- 成功还是失败。
- 卡在哪里。
- 缺少什么权限。
- 产生什么经验。
- 有哪些交付证据。
- 哪些内容应该进入项目知识库。

传统平台的记忆在人的脑子里，Agentic DevOps 的记忆必须进入系统和项目文档。

## 非目标

MVP 阶段不做：

- 完整替代 Jira / Linear / GitHub Issues。
- 完整 CI/CD 编排系统。
- 大规模组织权限和计费系统。
- 自动修改业务代码。
- 无人工确认地自动写入项目长期文档。

MVP 阶段重点是：

- 需求与 Agent Task 生命周期。
- CLI 可用。
- 执行报告可沉淀。
- Web 可查看。
- 后续知识回灌路径清晰。
