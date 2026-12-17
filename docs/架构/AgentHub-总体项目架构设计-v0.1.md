# AgentHub 总体项目架构设计

> 文档版本：Architecture Draft v0.1\
> 状态：待评审\
> 范围：总体架构、模块职责、服务边界、核心执行链路与演进边界\
> 说明：本文只确定架构与职责边界，暂不锁定具体技术选型、Crate
> 划分、数据库表结构和 API 字段。

------------------------------------------------------------------------

## 1. 设计目标与基本原则

AgentHub 是一个以 Rust 为核心的 AI Agent
后端与平台系统。它围绕统一模型接入、Agent
执行、工具调用、任务管理、状态持久化和运行治理构建，为上层应用提供稳定、可扩展的
Agent 能力。

### 1.1 第一阶段目标

第一阶段交付一个可独立部署、可实际运行的 Agent 平台，至少具备：

-   统一模型接入：通过统一接口调用模型，优先支持 OpenAI 兼容协议。
-   单 Agent
    执行：完成从接收任务、构建上下文、调用模型、执行工具到结束的完整执行循环。
-   工具系统：支持内置工具和外部工具接入，并通过 MCP 接入真实工具服务。
-   持久化任务：任务创建、状态查询、取消、执行事件记录，以及可控的失败恢复。
-   会话与消息：保存会话、消息、任务及必要的执行记录。
-   Python AI 能力：仅承担适合 Python
    生态的辅助能力，例如文档解析、Embedding 和检索处理；不承担 Agent
    主执行循环。
-   工程治理：认证、并发控制、超时、重试、日志、追踪、指标和部署能力。

### 1.2 架构原则

1.  **Rust 优先**：平台核心、业务编排、Agent
    Runtime、任务生命周期和工具调度均由 Rust 实现。
2.  **模块化单体优先**：第一阶段以一个 Rust
    主服务为核心，内部模块边界清晰，不因模块划分而提前拆成多个微服务。
3.  **Python 是辅助能力服务**：只承载确有生态或实现效率优势的 AI
    辅助能力；通过明确的服务契约与 Rust 主服务交互。
4.  **异步任务是核心模型**：Agent 执行不依赖 HTTP
    请求持续存活；任务状态和执行事件需要持久化。
5.  **领域逻辑与基础设施隔离**：Runtime 不直接依赖具体数据库、模型供应商
    SDK 或 HTTP 框架。
6.  **先完成单 Agent 闭环**：第一阶段不同时实现完整多 Agent 平台和通用
    Graph Workflow。
7.  **为演进留边界，不提前实现复杂能力**：通过接口和数据模型保留扩展空间，但不为了未来可能性过度抽象。
8.  **可测试、可观测、可恢复**：核心执行过程应可追踪、可验证，关键状态变化可审计。

------------------------------------------------------------------------

## 2. 总体架构

AgentHub 采用"一个 Rust 主服务 + 一个可选 Python 辅助服务 +
共享基础设施"的部署形态。

-   **Rust 主服务**：系统主体，承载 API、应用服务、Model Gateway、Agent
    Runtime、Tool System、Task
    Engine、会话与持久化访问、治理和可观测性。
-   **Python AI Service**：辅助服务，负责文档处理、Embedding、检索相关的
    Python 生态能力。它不拥有 Agent 任务生命周期，也不直接控制 Runtime。
-   **基础设施**：关系型持久化、可选向量检索能力、模型供应商 API、MCP
    Server，以及部署和观测设施。

### 2.1 总体逻辑架构图

![AgentHub 智能体平台架构图](<AgentHub 智能体平台架构图.png>)


### 2.2 逻辑分层

  -------------------------------------------------------------------------------------------------------------
  层次                    主要职责                                       不应该承担的职责
  ----------------------- ---------------------------------------------- --------------------------------------
  API 接入层              协议接入、身份识别、请求校验、REST/SSE 响应    Agent
                                                                         决策、模型供应商细节、数据库业务逻辑

  应用服务层              将 API                                         实现 Agent Loop、直接拼装底层 SQL
                          请求组织成业务用例，协调任务、会话和配置       

  核心领域层              定义任务、会话、模型、工具和执行语义           依赖具体 Web 框架或数据库驱动

  执行能力层              执行 Agent、模型调用、工具调度、任务状态推进   直接管理 HTTP 连接生命周期

  基础设施层              数据库存取、模型 HTTP 调用、MCP                决定领域状态和业务规则
                          传输、外部服务适配                             

  横切治理层              认证授权、限流、并发、超时、日志、追踪、指标   侵入式地承载业务流程
  -------------------------------------------------------------------------------------------------------------

------------------------------------------------------------------------

## 3. Rust 主服务内部模块

Rust 主服务是 AgentHub
的主体。第一阶段采用模块化单体：模块在代码组织和依赖方向上隔离，但部署为一个主服务进程。未来确有独立扩缩容或故障隔离需求时，再考虑拆分。

### 3.1 API 接入层

职责：

-   提供 Agent、会话、任务、工具和知识库相关的外部 API。
-   接收创建任务、查询任务、取消任务等请求。
-   提供任务事件流接口，将执行事件以 SSE 等方式推送给客户端。
-   执行请求级身份认证、参数校验和基础限流。
-   将外部 DTO 转换为应用层命令或查询对象。

边界：

-   不在 API Handler 中运行完整 Agent Loop。
-   不将数据库模型直接作为公共 API 数据结构。
-   客户端断开 SSE
    连接，不应自动等同于取消后台任务；取消必须通过明确的业务操作表达。

### 3.2 Application 应用服务层

职责：

-   实现创建 Agent 任务、查询任务、取消任务、创建会话、读取历史等用例。
-   协调 Task Engine、Conversation/Context 和配置能力。
-   管理用例级事务边界和权限检查。
-   将核心领域结果转换为 API 可返回的数据。

边界：

-   不实现模型供应商协议。
-   不承担具体工具执行。
-   不把应用服务变成包含所有业务逻辑的"大控制器"。

### 3.3 Task Engine 任务引擎

Task Engine 管理一次 Agent 执行任务的生命周期，与 Agent Runtime 分离。

职责：

-   创建任务并分配稳定的任务标识。
-   管理任务状态及合法状态转换。
-   调度任务执行，控制并发和执行资源。
-   支持查询、取消、超时和失败处理。
-   记录任务事件、执行进度和必要的恢复信息。
-   服务重启后识别未完成任务，并按明确策略处理或恢复。

建议的第一阶段任务状态：

``` mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Queued
    Queued --> Running
    Running --> Completed
    Running --> Failed
    Running --> Cancelling
    Cancelling --> Cancelled
    Pending --> Cancelled
    Queued --> Cancelled
    Running --> TimedOut
    Queued --> Failed
```

说明：

-   状态机是领域规则，不应由 API Handler 任意修改。
-   取消是协作式取消：Task Engine 发出取消信号，Runtime
    和正在执行的工具需要在可控边界检查并响应。
-   "服务重启后恢复"不意味着可以无条件从任意指令位置继续执行。第一阶段应先明确可恢复边界、幂等要求和不确定执行的处理方式。
-   对于可能产生外部副作用的工具调用，必须考虑重复执行风险；不能仅凭任务状态推断工具一定没有执行。

### 3.4 Agent Runtime

Agent Runtime 是 AgentHub 的核心执行引擎，负责一次 Agent
运行过程中的决策与执行循环。

第一阶段职责：

1.  接收任务输入、Agent 配置和执行上下文。
2.  构建当前轮次的模型输入。
3.  调用 Model Gateway。
4.  解析模型返回的文本、结构化内容或 Tool Call。
5.  对 Tool Call 做权限、参数和执行次数等校验。
6.  调度 Tool System 执行工具。
7.  将工具结果加入上下文并继续模型循环。
8.  判断完成、失败、超时、取消或达到执行限制。
9.  发出标准化执行事件，供 Task Engine 持久化和 API 流式推送。

第一阶段明确不做：

-   通用多 Agent 协作调度。
-   通用 Graph Workflow 引擎。
-   自主规划的无限循环或无上限工具调用。
-   任意代码执行沙箱平台。
-   跨任务的复杂长期记忆系统。

Runtime 应提供清晰的输入、输出、事件和取消语义。它不直接持有 HTTP
Response，也不直接依赖数据库实现。

### 3.5 Model Gateway

职责：

-   提供统一的模型调用入口。
-   第一阶段优先支持 OpenAI 兼容协议。
-   屏蔽不同服务商的连接配置、认证方式和响应差异。
-   统一处理普通响应和流式响应。
-   统一表达 Tool Calling、模型能力、Token Usage 和错误信息。
-   支持模型配置与基础选择策略。

边界：

-   Runtime 依赖统一模型接口，而不是某个具体供应商。
-   OpenAI 兼容协议是第一阶段接入策略，不是整个领域模型本身。
-   不在第一阶段建设复杂的智能路由、自动评测和成本优化系统。
-   对不同 Provider 的能力差异应显式表达，不能假设所有模型能力完全一致。

### 3.6 Tool System

职责：

-   定义统一工具描述、参数结构和执行结果。
-   管理工具注册、发现和调用。
-   对工具参数进行结构校验。
-   执行权限检查、超时、并发和调用次数限制。
-   将工具执行结果转换为 Runtime 可消费的统一格式。
-   记录工具调用事件和错误。

工具来源：

-   **内置工具**：由 AgentHub 自身提供，例如知识库检索工具。
-   **MCP 工具**：通过 MCP Client 连接外部 MCP
    Server，发现并调用远程工具。
-   **未来扩展工具**：可增加其他适配器，但必须遵守统一 Tool 契约。

边界：

-   MCP 是 Tool System 的一种接入方式，不应成为 Runtime 的核心抽象。
-   Runtime 不需要知道某个工具来自内置实现还是 MCP Server。
-   工具执行必须有明确的超时、权限和副作用语义。

### 3.7 Conversation & Context

职责：

-   管理会话和消息。
-   组织历史消息与当前任务输入。
-   根据上下文策略构建模型输入。
-   管理消息顺序、角色和必要的元数据。
-   关联会话、任务和执行记录。

需要区分：

-   **Conversation**：长期存在的会话容器。
-   **Message**：会话中的用户、助手或工具消息。
-   **Task**：一次具体的 Agent 执行请求。
-   **Execution Event**：任务执行过程中的状态或行为记录。

不要把会话、任务和执行事件合并成一个概念。一个会话可以产生多个任务；一个任务可以产生多条消息和多条执行事件。

### 3.8 Persistence 持久化访问

职责：

-   为任务、会话、消息、工具调用和执行事件提供持久化能力。
-   通过 Repository 或明确的存储接口隔离领域逻辑与数据库实现。
-   定义事务边界、唯一性约束和并发更新规则。
-   支持任务查询、历史查询和恢复所需的数据读取。

第一阶段不在本文确定具体表结构，也不预先承诺所有执行状态都能从任意中断点恢复。需要在后续数据模型设计中明确持久化粒度。

------------------------------------------------------------------------

## 4. Python AI Service 的职责边界

Python 服务是 AgentHub 的辅助 AI 能力层，而不是第二套 Agent 平台。

### 4.1 第一阶段承担的职责

优先考虑以下能力：

-   文档格式解析与文本提取。
-   文本清洗、切分和元数据整理。
-   Embedding 模型调用与批处理。
-   知识库检索适配。
-   可选的 Rerank 能力适配。
-   检索效果评估所需的辅助逻辑。

### 4.2 明确不承担的职责

-   不拥有 Agent Runtime。
-   不管理 Agent 任务状态和生命周期。
-   不负责主模型对话循环。
-   不负责 MCP Client 的统一调度。
-   不维护与 Rust 主服务重复的会话和任务体系。
-   不为了使用 Python 而把普通业务逻辑迁移到 Python。

### 4.3 调用关系

Rust 主服务通过稳定的内部服务契约调用 Python AI
Service。调用应有超时、错误分类、请求标识和可观测性上下文。

Python 服务不可用时：

-   不应导致不使用知识库的普通 Agent 任务全部不可用。
-   依赖知识库的任务应返回明确、可识别的能力错误。
-   Rust 主服务应控制重试，避免对不可恢复错误进行无意义重试。

### 4.4 Python 服务的演进原则

先以少量、边界清晰的能力接口开始。只有当文档处理、Embedding
或检索能力确实需要独立扩缩容、独立部署或独立依赖管理时，才继续扩展服务边界。

------------------------------------------------------------------------

## 5. 核心业务执行链路

### 5.1 创建并执行 Agent 任务

``` mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant API as Rust API
    participant APP as Application
    participant TASK as Task Engine
    participant DB as Persistence
    participant RT as Agent Runtime
    participant MG as Model Gateway
    participant P as Model Provider
    participant TOOL as Tool System
    participant MCP as MCP Server

    C->>API: 创建 Agent 任务
    API->>APP: CreateTask Command
    APP->>TASK: 创建任务
    TASK->>DB: 持久化 Pending / Queued
    TASK-->>APP: 返回 task_id
    APP-->>API: 返回任务信息
    API-->>C: 返回 task_id

    TASK->>DB: 更新 Running
    TASK->>RT: 启动执行
    RT->>MG: 发送模型请求
    MG->>P: Provider 请求
    P-->>MG: 模型响应 / Tool Call
    MG-->>RT: 统一响应

    alt 模型要求调用工具
        RT->>TOOL: 执行 Tool Call
        TOOL->>MCP: MCP 工具调用（如适用）
        MCP-->>TOOL: 工具结果
        TOOL-->>RT: 统一工具结果
        RT->>MG: 携带工具结果继续请求
        MG->>P: 后续模型请求
        P-->>MG: 最终响应或下一次 Tool Call
        MG-->>RT: 统一响应
    else 模型直接完成
        RT-->>TASK: 执行完成结果
    end

    RT-->>TASK: 执行事件 / 最终结果
    TASK->>DB: 持久化事件和终态
    C->>API: 查询任务状态 / 订阅事件
    API->>APP: QueryTask / SubscribeEvents
    APP->>DB: 读取状态或事件
    DB-->>APP: 状态 / 事件
    APP-->>API: 查询结果 / 事件流
    API-->>C: 返回状态 / SSE 事件
```

上图表达逻辑顺序。实际实现中，事件持久化、事件通知和 SSE
推送之间需要定义一致性策略，不能因为客户端连接断开而丢失任务状态。

### 5.2 RAG 知识库调用链路

``` mermaid
flowchart TB
    U["用户上传文档"] --> API["Rust API / 知识库用例"]
    API --> PY["Python AI Service"]
    PY --> PARSE["解析与清洗"]
    PARSE --> CHUNK["文本切分"]
    CHUNK --> EMB["Embedding"]
    EMB --> VS[("向量检索存储")]

    Q["Agent 任务中的检索请求"] --> RT["Rust Agent Runtime"]
    RT --> TOOL["知识库 Tool"]
    TOOL --> PYQ["Python 检索接口"]
    PYQ --> VS
    VS --> RESULTS["候选片段"]
    RESULTS --> RERANK["可选 Rerank"]
    RERANK --> TOOL
    TOOL --> RT
    RT --> MODEL["Model Gateway"]
    MODEL --> ANSWER["生成回答"]
```

说明：

-   文档处理是写入链路，知识检索是查询链路。
-   Agent 通过统一 Tool 契约使用知识库，不直接依赖 Python 内部实现。
-   向量存储的具体产品和部署方式留待技术选型阶段决定。
-   第一阶段应先保证完整、可验证的端到端 RAG
    闭环，不追求复杂的多路召回和高级检索策略。

### 5.3 取消任务链路

``` mermaid
sequenceDiagram
    participant C as Client
    participant API as Rust API
    participant TASK as Task Engine
    participant RT as Agent Runtime
    participant TOOL as Tool System
    participant DB as Persistence

    C->>API: Cancel Task
    API->>TASK: 请求取消
    TASK->>DB: 更新为 Cancelling
    TASK->>RT: 发送取消信号
    RT->>TOOL: 通知当前工具执行取消（支持时）
    TOOL-->>RT: 结束 / 返回取消结果
    RT-->>TASK: 确认停止
    TASK->>DB: 更新为 Cancelled
    TASK-->>API: 返回取消结果
    API-->>C: 返回任务状态
```

取消不能保证撤销已经发生的外部副作用。对于不支持取消的外部调用，需要等待其超时或结束，并通过任务状态和工具调用记录反映真实结果。

------------------------------------------------------------------------

## 6. 数据与状态边界

本文先确定概念边界，不确定数据库表和字段。

  -----------------------------------------------------------------------------------
  概念                    含义                             关系
  ----------------------- -------------------------------- --------------------------
  Agent Definition        Agent 的配置与能力定义           可被多个任务引用

  Conversation            用户与 Agent 交互的会话容器      一个会话可关联多个任务

  Message                 会话中的消息记录                 属于一个会话，可关联任务

  Task                    一次具体执行请求及其生命周期     属于或关联一个会话

  Execution Event         任务执行过程中的事件             属于一个任务，按序记录

  Tool Definition         工具描述、参数和能力信息         可被多个 Agent 使用

  Tool Invocation         一次具体工具调用                 属于一个任务执行过程

  Model Configuration     模型服务商、模型标识和调用配置   被 Gateway 使用

  Knowledge Base          文档集合及检索配置               通过知识库工具向 Agent
                                                           提供能力
  -----------------------------------------------------------------------------------

### 6.1 需要坚持的状态归属

-   Task Engine 是任务生命周期状态的权威管理者。
-   Agent Runtime 负责当前执行过程，不自行创造另一套任务状态机。
-   Conversation 模块负责会话和消息，不承担任务调度。
-   Tool System 负责工具调用结果和调用元数据，不替代 Task Engine。
-   Python AI Service 负责 AI 辅助处理，不拥有 AgentHub
    的任务和会话主数据。

### 6.2 执行事件

建议第一阶段定义一组稳定的事件类别，例如：

-   `task.created`
-   `task.queued`
-   `task.started`
-   `agent.message.delta`
-   `model.request.started`
-   `model.request.completed`
-   `tool.call.started`
-   `tool.call.completed`
-   `tool.call.failed`
-   `task.completed`
-   `task.failed`
-   `task.cancelling`
-   `task.cancelled`

事件名称仅为概念示例，最终命名、载荷和版本策略应在接口设计阶段确定。事件需要具备任务标识、顺序信息、发生时间和必要的关联标识。

------------------------------------------------------------------------

## 7. 部署视图

第一阶段建议以自托管部署为主，保持组件数量克制。

``` mermaid
flowchart TB
    USER["用户 / 上层应用"]
    subgraph DEPLOY["AgentHub 自托管部署环境"]
        PROXY["入口代理 / TLS（可选）"]
        RUST["AgentHub Rust 主服务"]
        PY["Python AI Service（可选启用）"]
        DB[("主持久化存储")]
        VEC[("向量检索能力（按 RAG 方案启用）")]
    end
    MODEL["外部模型 API"]
    MCP["外部 MCP Servers"]

    USER --> PROXY
    PROXY --> RUST
    RUST --> DB
    RUST --> MODEL
    RUST --> MCP
    RUST -.-> PY
    PY --> DB
    PY --> VEC
```

部署约束：

-   Rust 主服务是必需组件。
-   Python AI Service
    在启用文档知识库等能力时部署；不使用这些能力时，主服务仍可独立运行。
-   模型 API 和 MCP Server 可以位于外部网络。
-   数据库和向量检索能力的具体选型、是否共用存储以及是否作为独立容器，留待技术选型阶段确定。
-   第一阶段不引入 Kubernetes、消息队列集群或复杂服务网格作为运行前提。

------------------------------------------------------------------------

## 8. 第一阶段范围与非目标

### 8.1 第一阶段必须完成

1.  Rust 主服务模块化架构。
2.  统一 Model Gateway，优先支持 OpenAI 兼容协议。
3.  单 Agent Runtime 完整执行循环。
4.  Tool System，支持内置工具和 MCP 接入。
5.  持久化异步 Task Engine，支持状态查询和取消。
6.  Conversation、Message、Task、Execution Event 的持久化。
7.  Python 辅助 AI Service，完成至少一条真实文档处理与检索链路。
8.  Agent 通过知识库 Tool 完成 RAG 问答。
9.  基础认证、并发控制、超时、重试和可观测性。
10. 可复现的本地部署和端到端测试。

### 8.2 第一阶段明确不做

-   完整多租户 SaaS 能力及复杂租户资源隔离。
-   通用多 Agent 协作平台。
-   通用 Graph Workflow 引擎。
-   大规模分布式任务调度集群。
-   复杂智能模型路由和自动模型评测平台。
-   任意代码执行与复杂沙箱。
-   复杂长期记忆、自动反思和无限自主规划。
-   为未来扩展而提前拆分大量微服务。

### 8.3 后续演进方向

  -----------------------------------------------------------------------------------------
  阶段                    能力                                   前置条件
  ----------------------- -------------------------------------- --------------------------
  第一阶段                单 Agent、Tool                         核心执行链路稳定
                          Calling、MCP、持久化任务、RAG          

  第二阶段                Graph                                  Runtime 事件和状态语义稳定
                          Workflow、节点状态、条件分支、检查点   

  第三阶段                多 Agent 委派、协作、结果汇总          工作流编排能力稳定

  后续                    多租户、分布式 Worker、复杂路由等      有明确使用场景和规模需求
  -----------------------------------------------------------------------------------------

------------------------------------------------------------------------

## 9. 关键架构约束与待决策事项

### 9.1 当前已确认的架构约束

-   第一阶段以自托管为主要部署场景。
-   第一阶段采用持久化异步任务模式。
-   Model Gateway 优先支持 OpenAI 兼容协议。
-   第一阶段以单 Agent + Tool Calling 为核心。
-   项目采用 Rust 优先、Python 辅助的跨语言架构。
-   Python 不承载 Agent 主执行循环。
-   第一阶段采用模块化单体，不提前微服务化。

### 9.2 后续需要单独评审

以下内容不在本次总体架构文档中提前定案：

1.  Rust Workspace 与 Crate 划分。
2.  具体 Web、异步、数据库、HTTP 和序列化技术选型。
3.  PostgreSQL 与向量检索的具体方案。
4.  任务执行模型：进程内 Worker、独立 Worker 进程或后续可替换方案。
5.  任务事件的持久化、投递、顺序和 SSE 断线续传机制。
6.  任务重启恢复、执行租约、幂等和重复执行策略。
7.  Python 服务的具体 API 契约和数据所有权。
8.  Agent、Tool、Provider、Model 等配置管理方式。
9.  认证主体、权限粒度和密钥存储方案。
10. 多租户与分布式部署的未来兼容边界。

------------------------------------------------------------------------

## 10. 架构评审验收标准

在进入 Crate 划分和详细接口设计之前，架构应满足：

-   [ ] Rust 主服务和 Python 辅助服务的职责边界清晰。
-   [ ] API、Application、Core、Infrastructure 的依赖方向明确。
-   [ ] Task Engine 与 Agent Runtime 的职责没有混淆。
-   [ ] Conversation、Message、Task、Execution Event 概念彼此独立。
-   [ ] Model Gateway 不绑定单一供应商协议。
-   [ ] Runtime 不直接依赖数据库、Web 框架和具体 Provider。
-   [ ] Tool System 对内置工具与 MCP 工具提供统一调用语义。
-   [ ] Python 服务不是 Agent 主执行链路的强制依赖。
-   [ ] 任务取消、失败、超时和重启恢复有明确的设计入口。
-   [ ] 第一阶段范围与后续 Graph、多 Agent 演进边界明确。
-   [ ] 所有尚未确定的技术选型和实现细节被显式列为待决策事项。

------------------------------------------------------------------------

## 11. 本文结论

AgentHub 第一阶段采用 **Rust 优先的模块化单体 + 少量 Python 辅助服务**。

Rust 主服务拥有平台核心能力：API、应用用例、Model Gateway、Agent
Runtime、Tool System、Task
Engine、会话与任务持久化、治理和可观测性。Python
只承接文档解析、Embedding、检索等适合其生态的辅助 AI 能力。

执行模型以持久化异步任务为基础，第一阶段集中完成单 Agent + Tool
Calling + MCP + RAG 的完整工程闭环。Graph Workflow 和多 Agent
作为后续演进能力，不纳入第一阶段的完整交付范围。

本架构文档确认后，再进入技术选型、依赖方向、Workspace/Crate
划分、领域接口和数据模型设计。
