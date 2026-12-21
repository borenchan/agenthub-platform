# AgentHub 总体项目架构设计

> 文档版本：v1.0（正式）  
> 状态：架构已确认  
> 说明：本文描述 AgentHub 确认后的目标架构与组件边界。阶段交付范围与任务排期由 ROADMAP 与 GitHub Project 管理，不在本文展开。

## 1. 定位与设计原则

AgentHub 是一个**开源企业级 AI Agent 开发与运行平台**，提供从 Agent 构建、模型与工具集成、知识增强、工作流编排到任务执行、治理与可观测性的统一底座。

实现按阶段推进：先跑通 Rust 核心平台主线，知识增强、工作流、记忆、多 Agent 等生态能力随后补齐。

设计原则：

1. **Rust 为主、Python 为辅**：核心平台由 Rust 实现；Python 只承担知识增强等生态辅助能力，不承载 Agent 主执行循环。
2. **模块化单体**：一个主服务进程，内部按层与模块隔离，不提前拆微服务，也不为拆分而拆分。
3. **模块化正向依赖**：模块通过公开接口暴露能力，依赖只允许自上而下；Runtime 不直接依赖数据库与 Web 框架，模型厂商差异隔离在 Model Gateway 内部。
4. **进程内异步执行**：不做任务队列和调度器；重启后保证已持久化状态与历史可读，恢复只在明确边界内做。
5. **选型先论证后定**：Web 框架、存储引擎、Provider 协议、流式传输等先列候选，经技术论证后确认。
6. **可测试、可观测、可恢复**：关键链路可测、可查、可定位；不承诺任意断点续跑，不伪造成功状态。

## 2. 总体架构

![AgentHub 企业级 AI 架构全景图](<AgentHub 企业级 AI 架构全景图.png>)

全景图自上而下分为七层，治理与可观测性作为横切能力贯穿，生态扩展能力以侧栏形式挂接核心平台层：

| 层 | 职责 |
|---|---|
| 客户端层 | 多角色接入：Web 控制台、CLI、开发者集成（SDK/API）、第三方应用 |
| 协议接入层 | REST API、SSE Streaming、ACP 协议接入、认证与限流 |
| 应用服务层 | 业务编排：Agent Service、Conversation Service、Task Service、Admin Service |
| 核心平台层 | Agent 管理、任务生命周期管理、Agent Runtime、Model Gateway、Tool System、Memory、Workflow |
| 治理与可观测性（横切） | 认证授权、安全策略、限流配额、审计日志、监控告警、链路追踪 |
| 持久化层 | 数据库（可选型）、文件存储（向量/文档）、缓存（可选） |
| 基础设施层 | 容器与部署（Docker）、Linux/Windows、云平台（可选） |
| 生态扩展能力（侧栏） | Skill、Graph Workflow、Multi-Agent 等可插拔扩展 |

核心平台层各模块职责：

- **Agent 管理**：Agent 创建与配置、版本管理、发布与管理、运行策略。
- **任务生命周期管理**：状态管理、状态转换、取消与重试、历史记录；是任务状态的权威管理者。
- **Agent Runtime**：Agent 执行循环、上下文管理、工具调用、执行控制。
- **Model Gateway**：模型接入、路由与管理、调用监控；屏蔽厂商差异。
- **Tool System**：工具集成、MCP 支持、工具调用管理。
- **Memory 记忆**：上下文记忆、长期记忆、检索与更新。
- **Workflow 工作流**：流程编排、多 Agent 协作、任务流转。

## 3. 核心组件与边界

| 组件 | 职责 | 输入 | 输出 | 依赖 | 失败边界 |
|---|---|---|---|---|---|
| 协议接入层 | HTTP 接入、认证、校验、事件输出 | HTTP 请求、凭据 | 响应、事件流 | 应用服务层 | 参数/认证错误直接返回；断连清理资源，不等同取消任务 |
| 应用服务层 | 组织状态变化、执行流程与持久化调用；会话/任务用例、权限与事务边界 | 命令、查询、执行事件 | 用例结果、事件转发 | 核心层、持久化 | 用例失败返回明确错误；不替代 Runtime 推进执行 |
| 任务生命周期管理 | 状态与合法转换裁决、取消/超时规则、恢复判定 | 状态变化请求 | 合法状态/转换决定 | 领域模型 | 非法转换拒绝；恢复不了标记中断/失败，不伪造成功；不直接持久化 |
| Agent Runtime | 执行循环、上下文、调模型、调度工具、发事件 | 任务输入、配置、上下文 | 执行事件、结果 | Model Gateway、Tool System | 模型/工具失败、超时、取消按策略终止上报；不直接写库 |
| Model Gateway | Provider 抽象、统一请求响应、流式、注册配置、超时重试 | 统一请求、Provider 配置 | 统一响应、流式事件 | Provider 适配器 | 错误/超时/取消映射统一错误；重试有明确边界；不改上层状态 |
| Tool System | 工具契约与注册、Tool Calling、参数校验、MCP | Tool Call、参数、工具定义 | 统一工具结果、事件 | 工具实现、MCP Client | 参数非法不执行；失败/超时/取消返回结构化错误 |
| 持久化 | 数据模型、Repository 抽象、存取与历史查询 | 领域实体、查询 | 持久化/查询结果 | 具体存储实现 | 存储失败返回明确错误并保持事务边界 |
| 治理与可观测性 | 认证权限、限流并发、重试超时、日志/指标/链路 | 请求与执行上下文 | 身份上下文、拒绝响应、观测数据 | 配置、观测导出 | 观测关闭/导出失败不影响核心；超限返回可识别错误 |

几个关键边界：

- **生命周期 vs Runtime**：任务生命周期管理管状态与合法转换；Runtime 管执行循环，不另造状态机，也不让 API Handler 随意改状态。
- **编排与持久化**：应用服务层组织状态变化、执行流程与持久化调用；任务生命周期管理只裁决状态转换，不直接写库。
- **取消与超时**：协作式取消，Runtime 与工具在检查点响应；已发生的外部副作用不保证撤销，记录如实反映。
- **重启与恢复**：重启后至少读回已持久化状态、事件与历史；能否继续按明确判定规则，不支持的明确标记中断或失败。
- **事件与持久化**：事件只做过程记录与通知，不代表状态权威；事件顺序、慢消费者、断连清理与落库一致性边界需明确定义。
- **Python 边界**：Python 辅助服务不拥有任务与会话主数据；不可用时不影响普通 Agent 任务，依赖知识增强的任务返回明确能力错误。

## 4. 关键执行链路

一次带工具调用的完整执行：


```mermaid
sequenceDiagram
    autonumber
    participant C as 客户端
    participant API as 协议接入层
    participant APP as 应用服务层
    participant LC as 任务生命周期管理
    participant RT as Agent Runtime
    participant MG as Model Gateway
    participant MP as 模型 Provider
    participant TS as Tool System
    participant MCP as MCP Server
    participant DB as 持久化

    C->>API: 提交 Agent 请求（会话、消息）
    API->>APP: SubmitTask
    APP->>LC: 创建 Task / 初始化状态
    LC-->>APP: 返回初始状态
    APP->>DB: 持久化 Task 和用户消息
    DB-->>APP: 保存成功
    APP->>RT: 启动异步执行
    APP-->>API: 返回 Task ID
    API-->>C: 返回 Task ID

    RT-->>APP: ExecutionStarted
    APP->>LC: 校验状态转换
    LC-->>APP: 返回 Running 状态
    APP->>DB: 持久化 Running 状态

    RT->>MG: 模型请求
    MG->>MP: Provider 请求
    MP-->>MG: 模型响应 / Tool Call
    MG-->>RT: 统一响应 / 流式事件
    RT-->>APP: 执行事件
    APP-->>API: 转发事件
    API-->>C: SSE 事件
    APP->>DB: 追加执行事件

    opt 模型要求调用工具
        RT->>TS: 校验并执行 Tool Call
        opt 使用 MCP 工具
            TS->>MCP: MCP 工具调用
            MCP-->>TS: 工具结果
        end
        TS-->>RT: 统一工具结果
        RT->>MG: 携带工具结果继续请求模型
        MG->>MP: 后续模型请求
        MP-->>MG: 最终响应
        MG-->>RT: 最终响应
    end

    RT-->>APP: 执行结果 / 终止原因
    APP->>LC: 校验最终状态转换
    LC-->>APP: 返回最终状态
    APP->>DB: 持久化终态、结果和消息
    APP-->>API: 发布任务完成事件
    API-->>C: 完成事件

    C->>API: 查询任务 / 订阅事件 / 读取历史
    API->>APP: 查询请求
    APP->>DB: 读取任务、事件和消息
    DB-->>APP: 查询结果
    APP-->>API: 查询结果
    API-->>C: 返回状态 / 事件 / 历史
    
```

## 5. 数据与状态边界

- 一个 Conversation 可有多条 Message，也可产生多个 Task；一个 Task 对应一次执行。
- 一次执行产生多条 Execution Event 与若干 Tool Invocation。
- Tool Definition、Model Provider/Configuration 是可被多次引用的配置数据，不属于某一次执行。
- 状态权威归任务生命周期管理；应用服务层组织持久化调用；持久化层只管存取与事务；事件流只负责通知与传输。
- 执行事件类别：执行开始/完成/失败/取消、模型请求开始/完成、内容增量、工具调用开始/完成/失败、状态变化。

## 6. 部署形态

基线为自托管、单主服务进程：

```mermaid
flowchart LR
    CLIENT["调用方"]
    subgraph HOST["自托管环境（可选 Docker）"]
        RUST["AgentHub Rust 主服务"]
    end
    DB[("持久化存储")]
    MODEL["外部模型 API"]
    MCP["外部 MCP Server"]

    CLIENT --> RUST
    RUST --> DB
    RUST --> MODEL
    RUST --> MCP
```

- 容器化（Docker）为可选部署方式；云平台为可选扩展。
- 模型 API 与 MCP Server 可在外部网络；凭据经配置/环境变量传入，仓库不放真实密钥。
- 缓存、向量库、消息队列、独立 Python 服务等按能力需要引入，不属于基线部署。
- 健康检查、配置校验、优雅停机；观测可配置，关闭不影响主流程。

## 7. 已确认架构决策

1. 长期方向 **Rust 为主、Python 为辅**，模块划分以确认全景图为准；实现按阶段推进，Rust 核心平台先行。
2. **不设独立 Task Engine**，保留任务生命周期管理；不做任务队列与调度器。
3. **进程内异步执行**；重启只保证已持久化数据与历史可读，恢复按明确规则，不承诺任意点续跑。
4. **治理与可观测性作为横切能力**贯穿各层。
5. 持久化只定 **Repository 抽象与一致性边界**，具体引擎不在总体架构锁死。
6. Provider 协议、流式传输、存储引擎等**保留候选、不在本文锁死**，经技术论证后确认。
7. 采用已确认的《AgentHub 企业级 AI 架构全景图》作为目标架构图；**本文描述最终对齐状态**，阶段交付范围与任务排期由 ROADMAP 与项目计划管理。
8. 文档形态：**单一主文档**，术语表置文末；ADR 待真正形成技术决策后单独创建；评审结论记录于 Issue #6。
9. 采用**普通模块化架构**：模块公开接口 + 明确正向依赖规则控制耦合，**不采用六边形架构/依赖倒置装配**。
10. 第一阶段**不单独抽 common crate**，基础类型与错误/配置并入 core；不为拆分而拆分。
11. **应用服务层组织状态变化、执行流程与持久化调用**；任务生命周期管理只裁决状态转换，不直接负责持久化。

## 8. 术语表

| 术语 | 定义 | 边界 |
|---|---|---|
| Agent | 具备模型、工具与配置的智能体实体 | 单 Agent 为基线；多 Agent 为扩展 |
| Conversation | 用户与 Agent 交互的会话容器 | 可关联多个任务；不负责任务调度 |
| Message | 会话中的消息记录 | 属于会话，可关联任务 |
| Task | 用户提交的一次执行请求及其生命周期 | 状态需持久化可查询；无队列/调度器 |
| Execution Event | 执行过程的状态或行为记录 | 用于流式输出与历史；不等于任务状态 |
| Tool Definition | 工具描述、参数 schema、来源与能力 | 可被多 Agent/任务引用 |
| Tool Invocation | 一次具体工具执行记录 | 属于某次执行；校验失败不执行 |
| Tool Calling | 模型返回工具调用、Runtime 调度执行并回传结果的机制 | 不与 MCP 混同 |
| Model Provider | 提供模型服务的上游 | 差异隔离在 Model Gateway 内部 |
| Model Configuration | 模型标识、Provider、凭据引用、默认参数 | 由 Gateway 注册校验；凭据不落仓库 |
| MCP | 统一连接外部工具/能力服务的协议 | Client 侧接入为基线 |
| Repository | store 模块公开的存储接口 | 业务层经接口存取，不拼厂商私有查询 |
| 任务生命周期管理 | 任务/执行状态集合、合法转换、取消与超时规则 | 状态权威；只裁决转换，不直接持久化 |