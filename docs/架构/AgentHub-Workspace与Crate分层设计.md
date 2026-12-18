# AgentHub Workspace 与 Crate 分层设计

> 文档版本：v1.0（正式）  
> 状态：已确认  
> 确认日期：2026-12-18  
> 对应 Issue：[#7](https://github.com/borenchan/agenthub-platform/issues/7)（M1 · 第 2 周）  
> 依据：[总体项目架构设计](AgentHub-总体项目架构设计.md)、[ROADMAP.md](../../ROADMAP.md)  
> 说明：本文只定代码边界与依赖方向，不实现业务逻辑；后续随评审演进，不作为不可调整的最终决定。

## 1. 目标与约束

让代码边界与架构层一致：依赖单向无环、核心不认基础设施、按 crate 组织测试与编译。约束来自 #7：不实现具体业务、不引入未经验证的第三方依赖、不构建发布包。

## 2. Workspace 目录草案

```text
agenthub-platform/
├── Cargo.toml              # workspace 根，统一 [workspace.dependencies]
├── crates/
│   ├── common/             # 极薄基础：ID/时间/统一错误/配置载体
│   ├── core/               # 领域模型 + 生命周期状态机 + ports（trait 契约）
│   ├── model/              # Model Gateway：Provider 抽象落地与适配器
│   ├── runtime/            # Agent Runtime：执行循环/上下文/事件
│   ├── tool/               # Tool System：契约/注册/校验/MCP Client
│   ├── app/                # 应用服务层：会话/任务/Agent 管理用例编排
│   ├── api/                # 协议接入层：REST/SSE、认证限流 middleware
│   ├── store/              # 持久化层：Repository 实现（引擎待选型）
│   ├── telemetry/          # 治理·可观测：tracing/OTel 初始化与导出
│   └── server/             # 唯一 bin：组合根，装配与启动
└── docs/
```

所有 crate 均为 lib，仅 `server` 含 `src/main.rs`。目录用短名，package 名用 `agenthub-*` 前缀。

## 3. Crate 清单与职责

| Crate | 架构层 | 职责 | 承载 Issue | 依赖 |
|---|---|---|---|---|
| common | 横切基础 | ID/时间/统一错误/配置载体 | #9 | 无 |
| core | 核心·领域 | 领域模型、任务生命周期状态机、ports trait | #8、#15 | common |
| model | 核心·Model Gateway | Provider 抽象落地、适配器、流式、重试超时 | #11、#40、#12-#14、#32 | core、common |
| runtime | 核心·Agent Runtime | 执行循环、上下文、事件发布 | #16-#19 | core、common |
| tool | 核心·Tool System | 工具契约/注册/参数校验、MCP Client | #20-#24 | core、common |
| app | 应用服务层 | 会话/任务用例、Agent 管理用例、事务与权限边界 | #42、#41 | core、common |
| api | 协议接入层 | REST/SSE、DTO 映射、认证限流 middleware | #10、#30、#31 | app、core、common |
| store | 持久化层 | Repository 实现；先 trait+内存，驱动待选型 | #25-#29 | core、common |
| telemetry | 治理·可观测 | 日志/指标/链路初始化与导出 | #33、#34 | common |
| server(bin) | 组合根 | 装配适配器进端口、启动、优雅停机 | #10、#37 | 全部 |

Memory/Workflow/Skill 等后续能力（#43-#45）**不提前建空 crate**，backlog 启动时再按同样层序加入。

## 4. 依赖方向与禁止规则

```mermaid
flowchart TD
    COMMON["common"] --> CORE["core（领域+ports）"]
    CORE --> MODEL["model"]
    CORE --> TOOL["tool"]
    CORE --> RUNTIME["runtime"]
    CORE --> STORE["store"]
    CORE --> APP["app"]
    APP --> API["api"]
    COMMON --> TELE["telemetry"]
    MODEL --> SERVER["server (bin)"]
    TOOL --> SERVER
    RUNTIME --> SERVER
    STORE --> SERVER
    API --> SERVER
    TELE --> SERVER
```

禁止依赖规则：

- core 不依赖任何实现 crate、web 框架、db 驱动；
- runtime/app 不依赖 model/tool/store 具体 crate，只依赖 core 的 ports；
- model/tool/store 互不依赖；
- api 不直接碰 store/model/tool，只经 app；
- 只有 server 依赖全部（组合根豁免）；
- 全图单向，无循环依赖。

## 5. 端口与适配器

ports 是 core 内声明的 trait 契约（六边形架构的"端口"），实现侧叫适配器：

- `ModelProvider`：统一模型调用契约，厂商差异留在 model 适配器内部；
- `ToolExecutor`：统一工具执行契约，tool/MCP 是其适配器；
- `TaskRepository` 等：持久化契约，store 是其适配器。

runtime/app 只认 trait；server 启动时把具体适配器装配进端口。测试给 runtime 注入 mock `ModelProvider` 即可离线跑执行循环。换厂商、换数据库都不动核心。

## 6. 二进制与依赖管理

- 唯一 bin 为 server；后续 CLI 等客户端另加 bin，不在第一阶段。
- `[workspace.dependencies]` 统一第三方版本；内部 crate 用 path + version 引用。
- 第三方最小化：tokio/serde/thiserror/tracing 为基线候选；axum、sqlx、OTel、MCP 库仍为候选，经对应 Issue 论证后引入，符合 #7"不引入未验证依赖"。
- 编译与测试按 crate 组织：core 状态机单测、runtime 用 mock ports、store 用内存/集成测试、api 用路由级测试。

## 7. 拆分权衡与替代

- **替代 A·单 crate 多 module**：起步最快、boilerplate 最少，但边界靠自觉、易腐化、编译串行。适合原型，不适合长期演进的平台。
- **替代 B·粗粒度 6 crate**（core/gateway/runtime+tool/store/server）：折中，但 runtime 与 tool 耦合、gateway 与适配器混在一起，后续拆要动依赖。
- **推荐中粒度 10 crate**：边界=架构层，core 改动只重编下游、可并行编译、测试按 crate 隔离；代价是 crate 数与装配代码多一点，由组合根集中承担。拆比合容易，故一次到位。

## 8. 已确认决策（2026-12-18）

1. 中粒度 10 crate + 单 bin 组合根。
2. ports trait 放 core 内 ports module，不另建 ports crate。
3. common 独立成极薄 crate，core 保持纯领域。
4. 治理横切：认证/限流做 api 内 middleware，观测独立 telemetry crate。
5. store 先 trait + 内存实现起步，具体引擎待 #26 论证后加驱动子 crate。
6. package 名 `agenthub-*` 前缀，workspace 目录短名；后续能力不建空 crate。

## 9. 与架构和计划的映射

| 架构层 | Crate | Milestone |
|---|---|---|
| 横切基础 | common | M1（#9） |
| 核心·领域与生命周期 | core | M1（#8）、M2（#15） |
| 核心平台层 | model、runtime、tool | M2 |
| 应用服务层 | app、api | M2（#41）、M3（#42、#10） |
| 持久化层 | store | M3 |
| 治理与可观测性 | telemetry + api middleware | M4 |
| 组合根/基础设施 | server | M3（#10 启动）、M4（#37 部署） |

本方案可直接指导 #8（领域模型落 core）、#9（错误配置落 common）、#10（服务骨架落 api/server）的骨架搭建。