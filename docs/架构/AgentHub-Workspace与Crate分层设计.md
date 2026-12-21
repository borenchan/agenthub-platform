# AgentHub Workspace 与 Crate 分层设计

> 文档版本：v2.0（正式）  
> 状态：已确认  
> 确认日期：2026-12-21（取代 2026-12-18 版中六边形/ports 与独立 common 两条决策）  
> 对应 Issue：[#7](https://github.com/borenchan/agenthub-platform/issues/7)（M1 · 第 2 周）  
> 依据：[总体项目架构设计](AgentHub-总体项目架构设计.md)、[ROADMAP.md](../../ROADMAP.md)  
> 说明：本文只定代码边界与依赖方向，不实现业务逻辑；后续随评审演进，不作为不可调整的最终决定。

## 1. 目标与范式

让代码边界与架构层一致，用**普通模块化架构**控制耦合：每个模块公开接口，依赖规则明确且**正向**（自上而下），更好理解、更好审查。不采用六边形架构的 ports/适配器倒置与组合根注入。约束来自 #7：不实现具体业务、不引入未经验证的第三方依赖、不构建发布包；不为拆分而拆分。

## 2. Workspace 目录草案

```text
agenthub-platform/
├── Cargo.toml              # workspace 根，统一 [workspace.dependencies]
├── crates/
│   ├── core/               # 领域模型 + 生命周期状态机 + 基础类型/错误/配置
│   ├── model/              # Model Gateway：Provider 抽象落地与厂商适配
│   ├── runtime/            # Agent Runtime：执行循环/上下文/事件
│   ├── tool/               # Tool System：契约/注册/校验/MCP Client
│   ├── app/                # 应用服务层：组织状态变化、执行流程与持久化调用
│   ├── api/                # 协议接入层：REST/SSE、认证限流 middleware
│   ├── store/              # 持久化层：存储接口与实现（引擎待选型）
│   ├── telemetry/          # 治理·可观测：tracing/OTel 初始化与导出
│   └── server/             # 唯一 bin：启动、配置、装配具体模块
└── docs/
```

9 个 crate：8 lib + 1 bin。第一阶段**不单独抽 common crate**，ID/时间/统一错误/配置载体放 core；等出现真实复用压力再拆。目录短名，package 名 `agenthub-*`。

## 3. Crate 清单与公开接口

| Crate | 架构层 | 职责 | 公开接口（示例） | 承载 Issue |
|---|---|---|---|---|
| core | 核心·领域 | 领域模型、生命周期状态机、基础类型/错误/配置 | 领域类型、`lifecycle::decide_transition`、统一错误 | #8、#9、#15 |
| model | 核心·Model Gateway | Provider 抽象落地、厂商适配、流式、重试超时 | `ModelGateway::{chat, stream}`、注册配置 | #11、#40、#12-#14、#32 |
| runtime | 核心·Agent Runtime | 执行循环、上下文、事件发布 | `Runtime::spawn`、执行事件通道 | #16-#19 |
| tool | 核心·Tool System | 工具契约/注册/参数校验、MCP Client | `ToolRegistry::{register, execute}` | #20-#24 |
| app | 应用服务层 | 组织状态变化、执行流程与持久化调用；会话/任务/Agent 管理用例 | `TaskService::{submit, cancel, query}`、`ConversationService`、`AgentService` | #42、#41 |
| api | 协议接入层 | REST/SSE、DTO 映射、认证限流 middleware | 路由与 middleware、事件流端点 | #10、#30、#31 |
| store | 持久化层 | 存储接口与实现；先 trait+内存，驱动待选型 | `ConversationStore`、`TaskStore`、`EventStore` | #25-#29 |
| telemetry | 治理·可观测 | 日志/指标/链路初始化与导出 | 初始化与导出配置 | #33、#34 |
| server(bin) | 启动入口 | 启动、配置加载、装配具体模块、优雅停机 | main | #10、#37 |

调用方只认模块公开接口，不碰内部私有实现。store 的存储接口用 trait 公开是为了 #26 换引擎，属模块接口契约，**不是**六边形装配。Memory/Workflow/Skill 等后续能力（#43-#45）不提前建空 crate。

## 4. 正向依赖方向与禁止规则

```mermaid
flowchart TD
    API["api"] --> APP["app"]
    APP --> CORE["core"]
    APP --> RUNTIME["runtime"]
    APP --> STORE["store"]
    RUNTIME --> CORE
    RUNTIME --> MODEL["model"]
    RUNTIME --> TOOL["tool"]
    MODEL --> CORE
    TOOL --> CORE
    STORE --> CORE
    TELE["telemetry"] --> CORE
    SERVER["server (bin)"] --> API
    SERVER --> APP
    SERVER --> RUNTIME
    SERVER --> MODEL
    SERVER --> TOOL
    SERVER --> STORE
    SERVER --> TELE
```

依赖规则：

- 只允许自上而下正向依赖：api→app→{core, runtime, store}；runtime→{core, model, tool}；model/tool/store→core；telemetry→core。
- core 不依赖任何其它 crate。
- 禁止反向与横向越层：model/tool/store 互不依赖，也不依赖 runtime/app/api；runtime 不依赖 store/app/api（持久化与编排归 app）。
- api 只经 app 访问核心与存储，不直连 store/model/tool。
- server 依赖全部，但只做启动与装配具体模块，不是 DI 容器。
- 全图单向，无循环依赖。

与主文档链路一致：app 组织状态变化（调 core 生命周期裁决）、执行流程（调 runtime）与持久化调用（调 store）；生命周期管理只裁决转换，不直接写库。

## 5. 二进制与依赖管理

- 唯一 bin 为 server；后续 CLI 等客户端另加 bin，不在第一阶段。
- `[workspace.dependencies]` 统一第三方版本；内部 crate 用 path + version 引用。
- 第三方最小化：tokio/serde/thiserror/tracing 为基线候选；axum、sqlx、OTel、MCP 库仍为候选，经对应 Issue 论证后引入。
- 测试按 crate 组织：core 状态机单测；runtime/app 用模块接口替身（mock ModelGateway/ToolRegistry/Store）离线测试；store 用内存/集成测试；api 用路由级测试。

## 6. 拆分权衡与替代

- **替代 A·六边形架构（ports+适配器+组合根注入）**：核心更"纯"，但间接层多、依赖倒置的理解与审查成本高；本项目规模下收益不抵成本，弃用，改正向模块化。
- **替代 B·单 crate 多 module**：起步最快，但边界靠自觉、易腐化、编译串行，弃用。
- **替代 C·粗粒度 6 crate**：runtime 与 tool 耦合、gateway 与适配器混在一起，后续拆要动依赖，弃用。
- **替代 D·独立 common crate**：第一阶段基础类型量少，独立 crate 收益小，属为拆分而拆分；并入 core，待真实复用压力再拆。
- **推荐 9 crate 中粒度**：边界=架构层，正向依赖直观，core 改动只重编下游、可并行编译、按 crate 测试。

## 7. 已确认决策（2026-12-21）

1. 普通模块化架构：模块公开接口 + 正向依赖规则；不采用六边形/依赖倒置装配。
2. 9 crate（8 lib + server bin）；core 含基础类型/错误/配置，不单独抽 common。
3. 取消 ports 概念；模块公开接口即契约；store trait 仅为换引擎保留。
4. 治理横切：认证/限流做 api 内 middleware，观测独立 telemetry crate。
5. store 先 trait + 内存实现起步，具体引擎待 #26 论证后加驱动实现。
6. package 名 `agenthub-*`、目录短名；后续能力不建空 crate。
7. app 组织状态变化、执行流程与持久化调用；生命周期管理只裁决转换、不直接写库。

## 8. 与架构和计划的映射

| 架构层 | Crate | Milestone |
|---|---|---|
| 核心·领域与基础 | core | M1（#8、#9）、M2（#15） |
| 核心平台层 | model、runtime、tool | M2 |
| 应用服务层 | app、api | M2（#41）、M3（#42、#10） |
| 持久化层 | store | M3 |
| 治理与可观测性 | telemetry + api middleware | M4 |
| 启动入口/基础设施 | server | M3（#10 启动）、M4（#37 部署） |

本方案可直接指导 #8（领域模型落 core）、#9（错误配置落 core）、#10（服务骨架落 api/server）的骨架搭建。