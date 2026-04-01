# Claude Code Source Snapshot for Security Research
# Claude Code 源码快照 - 安全研究

> This repository mirrors a **publicly exposed Claude Code source snapshot** that became accessible on **March 31, 2026** through a source map exposure in the npm distribution. It is maintained for **educational, defensive security research, and software supply-chain analysis**.
>
> 本仓库镜像了 **2026年3月31日** 通过 npm 分发中的 source map 暴露而公开的 Claude Code 源码快照，用于**教育、防御性安全研究和软件供应链分析**。

---

## 目录 / Table of Contents

- [研究背景 / Research Context](#研究背景--research-context)
- [代码规模 / Code Scale](#代码规模--code-scale)
- [核心架构 / Core Architecture](#核心架构--core-architecture)
- [启动流程 / Startup Flow](#启动流程--startup-flow)
- [工具系统 / Tool System](#工具系统--tool-system)
- [命令系统 / Command System](#命令系统--command-system)
- [请求处理流程 / Request Processing Flow](#请求处理流程--request-processing-flow)
- [权限系统 / Permission System](#权限系统--permission-system)
- [技术栈 / Tech Stack](#技术栈--tech-stack)

---

## 研究背景 / Research Context

This repository is maintained by a **university student** studying:

- software supply-chain exposure and build artifact leaks
- secure software engineering practices
- agentic developer tooling architecture
- defensive analysis of real-world CLI systems

本仓库由一名**大学生**维护，研究方向包括：

- 软件供应链暴露和构建产物泄露
- 安全软件工程实践
- 代理开发者工具架构
- 真实世界 CLI 系统的防御性分析

Related research writing / 相关研究文献:

- [Local archive copy — March 9, 2026: "Is legal the same as legitimate: AI reimplementation and the erosion of copyleft"](2026-03-09-is-legal-the-same-as-legitimate-ai-reimplementation-and-the-erosion-of-copyleft.md)
- [Original publication — Hong Minhee, *Is legal the same as legitimate: AI reimplementation and the erosion of copyleft*](https://writings.hongminhee.org/2026/03/legal-vs-legitimate/)

---

## 代码规模 / Code Scale

| 指标 / Metric | 数值 / Value |
|---------------|--------------|
| 文件数量 / Files | ~1,900 |
| 代码行数 / Lines of Code | 512,000+ |
| 工具数量 / Tools | 43 |
| 命令数量 / Commands | 101 |

---

## 核心架构 / Core Architecture

### 架构分层图 / Architecture Layer Diagram

```mermaid
graph TB
    subgraph 入口层["🚀 入口层 / Entry Layer"]
        main["main.tsx<br/>CLI 入口 / CLI Entry"]
        init["entrypoints/init.ts<br/>初始化逻辑 / Init Logic"]
    end

    subgraph 核心层["⚙️ 核心层 / Core Layer"]
        query["QueryEngine.ts<br/>LLM 查询引擎 / LLM Query Engine"]
        context["context.ts<br/>上下文管理 / Context Manager"]
        tools["tools.ts + Tool.ts<br/>工具注册 / Tool Registry"]
        commands["commands.ts<br/>命令注册 / Command Registry"]
    end

    subgraph 服务层["🔧 服务层 / Service Layer"]
        api["services/api/<br/>API 客户端 / API Client"]
        mcp["services/mcp/<br/>MCP 协议 / MCP Protocol"]
        permissions["utils/permissions/<br/>权限系统 / Permissions"]
    end

    subgraph UI层["🖥️ UI层 / UI Layer"]
        ink["ink/<br/>终端渲染 / Terminal Render"]
        components["components/<br/>React 组件 / React Components"]
        screens["screens/<br/>全屏界面 / Full Screens"]
    end

    main --> init
    init --> query
    query --> tools
    query --> commands
    query --> api
    query --> mcp
    main --> ink
    ink --> components
```

### 层次职责说明 / Layer Responsibilities

| 层次 / Layer | 职责 / Responsibility | 关键文件 / Key Files |
|--------------|----------------------|---------------------|
| 入口层 / Entry | CLI 解析、启动初始化 / CLI parsing, startup initialization | main.tsx, entrypoints/init.ts |
| 核心层 / Core | LLM 调用、工具管理 / LLM calls, tool management | QueryEngine.ts, Tool.ts, tools.ts |
| 服务层 / Service | API 通信、权限控制 / API communication, permission control | services/api/, services/mcp/ |
| UI层 / UI | 终端渲染、用户交互 / Terminal rendering, user interaction | components/, screens/ |

---

## 启动流程 / Startup Flow

### 启动流程图 / Startup Flow Diagram

```mermaid
flowchart TD
    A[("🎬 启动开始<br/>CLI Entry")] --> B["并行预取<br/>Parallel Prefetch"]

    B --> B1["MDM 设置读取<br/>MDM Settings"]
    B --> B2["Keychain 预取<br/>Keychain Prefetch"]
    B --> B3["GrowthBook 初始化<br/>Feature Flags"]

    B1 & B2 & B3 --> C["信任对话框<br/>Trust Dialog"]
    C --> D{"用户信任?<br/>User Trust?"}
    D -->|否 No| E[("退出<br/>Exit")]
    D -->|是 Yes| F["加载配置<br/>Load Config"]

    F --> G["初始化遥测<br/>Init Telemetry"]
    G --> H["加载 MCP 服务器<br/>Load MCP Servers"]
    H --> I["加载插件和技能<br/>Load Plugins & Skills"]
    I --> J["初始化权限上下文<br/>Init Permission Context"]
    J --> K["启动 REPL<br/>Launch REPL"]
    K --> L[("🎯 等待用户输入<br/>Wait for Input")]
```

### 启动阶段说明 / Startup Stages

| 阶段 / Stage | 职责 / Responsibility | 关键文件 / Key File |
|--------------|----------------------|---------------------|
| 并行预取 / Parallel Prefetch | 提前启动耗时操作 / Start expensive operations early | main.tsx:12-20 |
| 信任验证 / Trust Validation | 检查目录信任状态 / Check directory trust status | utils/config.ts |
| 配置加载 / Config Loading | 合并用户/项目/策略设置 / Merge user/project/policy settings | utils/settings/settings.ts |
| MCP 初始化 / MCP Init | 连接 MCP 服务器 / Connect to MCP servers | services/mcp/client.ts |
| REPL 启动 / REPL Launch | 进入交互循环 / Enter interactive loop | replLauncher.tsx |

---

## 工具系统 / Tool System

### 工具分类图 / Tool Classification Diagram

```mermaid
flowchart LR
    subgraph 文件操作["📁 文件操作 / File Operations"]
        FR["FileReadTool<br/>读取文件"]
        FW["FileWriteTool<br/>写入文件"]
        FE["FileEditTool<br/>编辑文件"]
        GL["GlobTool<br/>文件搜索"]
        GR["GrepTool<br/>内容搜索"]
    end

    subgraph 执行操作["⚡ 执行操作 / Execution"]
        BA["BashTool<br/>Shell 命令"]
        AG["AgentTool<br/>子代理"]
        SK["SkillTool<br/>技能执行"]
    end

    subgraph 计划模式["📋 计划模式 / Plan Mode"]
        EP["EnterPlanModeTool<br/>进入计划"]
        EX["ExitPlanModeTool<br/>退出计划"]
    end

    subgraph MCP工具["🔌 MCP工具 / MCP Tools"]
        MC["MCPTool<br/>MCP 调用"]
        LS["ListMcpResourcesTool<br/>列出资源"]
    end

    subgraph 任务管理["📝 任务管理 / Task Management"]
        TC["TaskCreateTool<br/>创建任务"]
        TU["TaskUpdateTool<br/>更新任务"]
        TL["TaskListTool<br/>列出任务"]
    end
```

### 工具统计 / Tool Statistics

**总数量 / Total: 43 个工具 / 43 tools**

| 分类 / Category | 数量 / Count | 代表工具 / Representative Tools |
|-----------------|--------------|--------------------------------|
| 文件操作 / File Operations | 5 | FileRead, FileWrite, FileEdit, Glob, Grep |
| 执行操作 / Execution | 3 | Bash, Agent, Skill |
| MCP 集成 / MCP Integration | 4 | MCPTool, McpAuthTool, ListMcpResources |
| 计划模式 / Plan Mode | 2 | EnterPlanMode, ExitPlanMode |
| 任务管理 / Task Management | 5 | TaskCreate, TaskUpdate, TaskList, TaskGet, TaskStop |
| 其他 / Others | 24 | WebSearch, LSP, TodoWrite, Config 等 |

---

## 命令系统 / Command System

### 命令分类图 / Command Classification Diagram

```mermaid
flowchart TD
    subgraph Git相关["🔀 Git相关 / Git Commands"]
        C1["/commit - 提交"]
        C2["/review - 代码审查"]
        C3["/commit-push-pr - 提交并PR"]
        C4["/pr_comments - PR评论"]
    end

    subgraph 配置相关["⚙️ 配置相关 / Config Commands"]
        C5["/config - 设置管理"]
        C6["/login - 登录"]
        C7["/logout - 登出"]
        C8["/mcp - MCP管理"]
    end

    subgraph 会话相关["💬 会话相关 / Session Commands"]
        C9["/resume - 恢复会话"]
        C10["/compact - 压缩上下文"]
        C11["/share - 分享会话"]
        C12["/clear - 清除上下文"]
    end

    subgraph 工具相关["🛠️ 工具相关 / Tool Commands"]
        C13["/skills - 技能管理"]
        C14["/doctor - 环境诊断"]
        C15["/memory - 记忆管理"]
        C16["/theme - 主题切换"]
    end
```

### 命令统计 / Command Statistics

**总数量 / Total: 101 个命令 / 101 commands**

| 分类 / Category | 数量 / Count | 代表命令 / Representative Commands |
|-----------------|--------------|-----------------------------------|
| Git 工作流 / Git Workflow | 8 | /commit, /review, /pr_comments |
| 配置管理 / Config Management | 6 | /config, /login, /mcp |
| 会话管理 / Session Management | 5 | /resume, /compact, /share |
| 技能/插件 / Skills & Plugins | 4 | /skills, /plugins |
| 诊断工具 / Diagnostics | 3 | /doctor, /usage, /cost |
| 其他 / Others | 75+ | /vim, /voice, /theme 等 |

---

## 请求处理流程 / Request Processing Flow

### 请求处理时序图 / Request Processing Sequence Diagram

```mermaid
sequenceDiagram
    participant U as 用户<br/>User
    participant R as REPL<br/>交互循环
    participant Q as QueryEngine<br/>查询引擎
    participant A as API<br/>Anthropic API
    participant T as Tools<br/>工具系统
    participant P as Permissions<br/>权限系统

    U->>R: 输入消息<br/>Input message
    R->>Q: 处理请求<br/>Process request
    Q->>Q: 构建上下文<br/>Build context
    Q->>A: 调用 LLM API<br/>Call LLM
    A-->>Q: 流式响应<br/>Stream response

    loop 工具调用循环 / Tool Call Loop
        A-->>Q: 工具调用请求<br/>Tool use request
        Q->>P: 检查权限<br/>Check permission
        alt 需要确认 / Needs Confirmation
            P->>U: 请求确认<br/>Ask confirmation
            U-->>P: 用户决定<br/>User decision
        end
        P-->>Q: 权限结果<br/>Permission result
        Q->>T: 执行工具<br/>Execute tool
        T-->>Q: 工具结果<br/>Tool result
        Q->>A: 继续对话<br/>Continue
    end

    A-->>Q: 最终响应<br/>Final response
    Q-->>R: 完成处理<br/>Complete
    R-->>U: 显示结果<br/>Display result
```

### 处理阶段说明 / Processing Stages

| 阶段 / Stage | 说明 / Description |
|--------------|-------------------|
| 上下文构建 / Context Building | 收集系统消息、用户消息、历史记录 / Collect system messages, user messages, history |
| API 调用 / API Call | 流式调用 Anthropic API / Stream call to Anthropic API |
| 权限检查 / Permission Check | 根据权限模式决定是否需要确认 / Decide confirmation based on permission mode |
| 工具执行 / Tool Execution | 执行工具并返回结果 / Execute tool and return result |
| 响应渲染 / Response Rendering | 将结果渲染到终端 / Render result to terminal |

---

## 权限系统 / Permission System

### 权限流程图 / Permission Flow Diagram

```mermaid
flowchart TD
    A["工具调用请求<br/>Tool Call Request"] --> B{"权限模式<br/>Permission Mode"}

    B -->|default| C["提示用户确认<br/>Prompt User"]
    B -->|plan| D["计划模式<br/>Plan Mode"]
    B -->|auto| E["自动判断<br/>Auto Classify"]
    B -->|bypassPermissions| F["直接执行<br/>Direct Execute"]

    C --> G{"用户选择<br/>User Choice"}
    G -->|允许| H["执行工具<br/>Execute Tool"]
    G -->|拒绝| I["阻止工具<br/>Block Tool"]

    E --> J{"安全检查<br/>Safety Check"}
    J -->|安全| H
    J -->|风险| I

    D --> K["收集计划<br/>Collect Plan"]
    K --> L["批量审批<br/>Batch Approve"]
    L --> H
```

### 权限模式说明 / Permission Modes

| 模式 / Mode | 中文名称 | 行为 / Behavior |
|-------------|----------|-----------------|
| `default` | 默认模式 | 每次操作都需要用户确认 / Requires user confirmation for each operation |
| `plan` | 计划模式 | 收集操作后批量审批 / Collects operations for batch approval |
| `auto` | 自动模式 | AI 自动判断安全风险 / AI automatically assesses safety risks |
| `bypassPermissions` | 绕过模式 | 跳过所有权限检查 / Skips all permission checks |

---

## 技术栈 / Tech Stack

| 类别 / Category | 技术 / Technology |
|-----------------|-------------------|
| 运行时 / Runtime | [Bun](https://bun.sh) |
| 语言 / Language | TypeScript (strict) |
| 终端 UI / Terminal UI | [React](https://react.dev) + [Ink](https://github.com/vadimdemedes/ink) |
| CLI 解析 / CLI Parsing | [Commander.js](https://github.com/tj/commander.js) |
| Schema 验证 / Schema Validation | [Zod v4](https://zod.dev) |
| 代码搜索 / Code Search | [ripgrep](https://github.com/BurntSushi/ripgrep) |
| 协议 / Protocols | [MCP SDK](https://modelcontextprotocol.io), LSP |
| API | [Anthropic SDK](https://docs.anthropic.com) |
| 遥测 / Telemetry | OpenTelemetry + gRPC |
| 功能开关 / Feature Flags | GrowthBook |
| 认证 / Auth | OAuth 2.0, JWT, macOS Keychain |

---

## 核心文件说明 / Core Files Description

### 核心文件清单 / Core Files List

| 文件 / File | 规模 / Size | 职责 / Responsibility |
|-------------|-------------|----------------------|
| `main.tsx` | ~803KB | CLI 入口，启动流程 / CLI entry, startup flow |
| `QueryEngine.ts` | ~46KB | LLM 调用核心引擎 / LLM query engine |
| `Tool.ts` | ~29KB | 工具类型定义 / Tool type definitions |
| `commands.ts` | ~25KB | 斜杠命令注册 / Slash command registry |
| `tools.ts` | ~17KB | 工具注册表 / Tool registry |

### 目录结构 / Directory Structure

```text
src/
├── main.tsx                 # 入口文件 / Entry file
├── QueryEngine.ts           # 查询引擎 / Query engine
├── Tool.ts                  # 工具类型 / Tool types
├── tools.ts                 # 工具注册 / Tool registry
├── commands.ts              # 命令注册 / Command registry
├── context.ts               # 上下文管理 / Context manager
│
├── tools/                   # 工具实现 / Tool implementations (43)
├── commands/                # 命令实现 / Command implementations (101)
├── components/              # UI组件 / UI components (~140)
├── services/                # 服务层 / Service layer
├── utils/                   # 工具函数 / Utilities
├── hooks/                   # React hooks
├── screens/                 # 全屏界面 / Full screens
├── state/                   # 状态管理 / State management
├── bridge/                  # IDE桥接 / IDE bridge
├── coordinator/             # 多代理协调 / Multi-agent coordinator
├── skills/                  # 技能系统 / Skill system
├── plugins/                 # 插件系统 / Plugin system
└── bootstrap/               # 启动状态 / Bootstrap state
```

---

## 设计模式 / Design Patterns

### 并行预取 / Parallel Prefetch

Startup time is optimized by prefetching MDM settings, keychain reads, and API preconnect in parallel before heavy module evaluation begins.

启动时间优化：在重型模块加载之前，并行预取 MDM 设置、Keychain 读取和 API 预连接。

```typescript
// main.tsx — fired as side-effects before other imports
// main.tsx — 在其他导入之前作为副作用触发
startMdmRawRead()
startKeychainPrefetch()
```

### 懒加载 / Lazy Loading

Heavy modules (OpenTelemetry, gRPC, analytics, and some feature-gated subsystems) are deferred via dynamic `import()` until actually needed.

重型模块（OpenTelemetry、gRPC、分析系统等）通过动态 `import()` 延迟加载，直到实际需要时才加载。

### 代理集群 / Agent Swarms

Sub-agents are spawned via `AgentTool`, with `coordinator/` handling multi-agent orchestration. `TeamCreateTool` enables team-level parallel work.

通过 `AgentTool` 生成子代理，`coordinator/` 处理多代理编排，`TeamCreateTool` 支持团队级并行工作。

### 技能系统 / Skill System

Reusable workflows defined in `skills/` are executed through `SkillTool`. Users can add custom skills.

在 `skills/` 中定义的可复用工作流通过 `SkillTool` 执行，用户可添加自定义技能。

---

## 研究/所有权声明 / Research / Ownership Disclaimer

- This repository is an **educational and defensive security research archive** maintained by a university student.
- It exists to study source exposure, packaging failures, and the architecture of modern agentic CLI systems.
- The original Claude Code source remains the property of **Anthropic**.
- This repository is **not affiliated with, endorsed by, or maintained by Anthropic**.

- 本仓库是由大学生维护的**教育和防御性安全研究档案**。
- 其目的是研究源码暴露、打包失败和现代代理 CLI 系统的架构。
- 原始 Claude Code 源码仍归 **Anthropic** 所有。
- 本仓库**不隶属于、不经 Anthropic 认可、也不由 Anthropic 维护**。

---

*架构文档由 Superpowers Brainstorming 技能生成*
*Architecture documentation generated by Superpowers Brainstorming skill*