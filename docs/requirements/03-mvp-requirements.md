# MVP 需求范围

## MVP 目标

第一版目标不是做完整平台，而是打通最小闭环：

```text
注册/登录
  -> 创建个人或组织空间
  -> 创建项目并绑定仓库
  -> 创建需求
  -> 创建并启动 Agent Task
  -> 结束 Task 并提交执行报告
  -> Web 查看需求、Task、报告和基础统计
```

## P0：必须实现

### 1. 登录注册

#### 个人注册

用户可以注册个人账号。

必填：

- 名称
- 邮箱或登录标识
- 密码或第三方登录信息

#### 组织注册

用户可以以组织形式注册。

创建组织时必须同时创建或绑定个人用户：

- 组织信息
- 个人信息
- 创建者自动成为组织 owner
- owner 拥有最大权限，包括踢人、改角色、删除项目等高危操作

#### 个人加入组织

个人用户后续可以加入组织。

MVP 可以先支持管理员邀请或手动添加，不要求复杂审批流。

### 2. 项目管理

项目可以归属：

- 个人用户
- 组织

项目字段：

- 名称
- 描述
- 归属
- 绑定仓库列表

### 3. 仓库绑定

项目可以绑定一个或多个仓库。

MVP 支持手动填写 GitHub 仓库 URL。

后续可扩展：

- GitHub App 安装
- GitLab
- Gitea
- 多仓库角色识别
- 自动同步 issue / PR 状态

### 4. 需求管理

支持创建 Requirement。

必填：

- 项目
- 标题

可选：

- 描述
- 绑定对象，如 GitHub Issue URL
- 验收标准
- 类型

需求状态：

- `open`
- `in_progress`
- `blocked`
- `completed`
- `cancelled`

创建需求时，如果标题包含 `fix`、`bug`、`修复`、`hotfix` 等关键词，系统应提示：

> 这个看起来像修复任务。如果它属于已有需求，建议在原需求下新建 Task，而不是创建新的 Requirement。

提示只引导，不强制阻止。

### 5. Agent Task 管理

支持在需求下创建 Task。

Task 必填：

- 需求
- 名称
- agent 类型或名称

Task 状态：

- `pending`
- `running`
- `succeeded`
- `failed`
- `blocked`
- `cancelled`

### 6. CLI 工具

CLI 必须支持：

- 登录
- token 登录
- 查看当前身份
- 创建需求
- 创建 Task
- 启动 Task
- 结束 Task
- 提交执行报告

详细见 [04-cli-and-reporting.md](04-cli-and-reporting.md)。

### 7. 执行报告

Task 结束时必须记录：

- 结束状态：成功、失败、阻塞、取消
- 开始时间
- 结束时间
- 耗时
- agent 类型/名称
- 阻塞或长耗时原因
- 改进策略，尤其是权限类策略
- 积累经验
- 其他说明

建议支持证据：

- PR URL
- commit SHA
- branch
- worktree
- test command/result
- CI URL
- 部署验证 URL
- screenshot/log 片段

### 8. Web 查看

MVP Web 至少包含：

- 登录页
- 个人/组织切换
- 项目列表
- 项目详情
- 需求列表
- 需求详情
- Task 列表
- Task 详情
- 执行报告详情
- 基础统计

基础统计包括：

- 总 Task 数
- running Task 数
- 成功/失败/阻塞数量
- 平均耗时
- 高频阻塞原因
- 高频权限需求

## P1：第二阶段

### 1. GitHub 集成

- 从 GitHub Issue URL 自动识别 owner/repo/issue number。
- 显示 issue 状态。
- 显示 PR 状态。
- 支持 GitHub webhook 同步 issue/PR 状态。

### 2. Knowledge Candidate

- 从执行报告中提取知识沉淀候选。
- 用户可接受/拒绝/应用。
- 支持生成项目文档 patch。

### 3. 权限建议矩阵

聚合 Task 报告中的权限缺口，生成项目级建议：

- GitHub 权限
- CI/CD 查看权限
- CI/CD 管理权限
- Kubernetes read/write
- 数据库 read/migration
- 日志系统
- secrets 管理

### 4. Agent 效率分析

- 不同 agent 平均耗时
- 不同 agent 成功率
- 不同任务类型耗时
- 高频失败原因
- 项目知识缺口

## P2：后续方向

- GitHub App 深度集成。
- 自动创建知识库 PR。
- Agent Task 编排。
- 多 agent 协作流。
- CI/CD pipeline 集成。
- 项目服务目录。
- 组织级权限治理。
- Agent 权限沙箱。
- 审计与合规。

## MVP 不做

- 不做完整 Jira/Linear 替代。
- 不做复杂流程引擎。
- 不做完整 CI/CD 编排。
- 不做自动无审查写入项目长期文档。
- 不做复杂 billing。
- 不做多个代码托管平台，先聚焦 GitHub。
