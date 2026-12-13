---
order: 1
title: 多 Agent Harness 架构对比
date: 2026-12-13
category: AI
tag: AI
timeline: true
article: true
---

对比 MiniMax Code 的 Bunny、DSH 的 Super-agent（Router + Worker），以及几种常见的多 Agent 路由框架，分别画出架构图。

<!--more-->

## 对比维度

看一个 Harness 的路由分发，主要看四件事：

- **路由单位**：一次分发的粒度是什么，一次工具调用、一轮发言、一个 Task 对象，还是一个可以长期存活的任务会话
- **上下文**：执行单元之间共享上下文，还是彼此隔离
- **验收**：结果由谁判断是否完成，有没有独立的验收环节
- **人的位置**：用户在哪里介入，全程对话、只在关键节点，还是只做最终审查

| 架构 | 路由单位 | 上下文 | 验收 | 人的位置 |
| --- | --- | --- | --- | --- |
| MiniMax Bunny | 持久任务会话 | 隔离 + 事项简报 | 独立 Verifier + verdict 闸门 | 全程对话，不可逆操作需当场同意 |
| DSH Super-agent | 环境事件 → Ticket | 完全隔离 + 独立工作目录 | 外部 Watchdog 巡检 | 立项确认 + 最终验收 |
| LangGraph Supervisor | 每一轮 / 下一个节点 | 共享 Graph State | 自定义节点（默认无） | 框架调用方 |
| OpenAI Handoff | 一段对话（交接） | 完整历史整体移交 | 无，专家自行回答 | 交接后直接面对专家 |
| AutoGen GroupChat | 每条消息 / 每轮 | 共享消息池 | 无 | 可随时插话 / 终止 |
| CrewAI Hierarchical | Task 对象 | 任务级，一次 run 内 | expected_output（软约束） | 结果审查 |
| Magentic-One | 规划循环 | 双账本（任务 / 进度） | 进度账本 + 重规划 | 关键节点 |
| Claude Code 子代理 | 一次工具调用 | 隔离子上下文 | 主 Agent 自行判断 | 只与主 Agent 对话 |

前两个是**产品级 Harness**：路由的对象是跨越多轮对话、可以长期存活的工作；后面几个是**框架内的编排模式**：路由发生在一次 run 的控制流里。

## MiniMax Bunny

Bunny 是常驻的协调者（coordinator），自己不动手干活：没有浏览器和应用源码的操作权限，自查最多两轮就必须派工。每个「事项」维护一份 `context.md` 简报，跨任务存活；具体工作派发给独立会话的任务执行，结果必须经过独立 Verifier 认领 verdict 后才能结案。

```mermaid
flowchart LR
    U["用户<br/>目标 · 决策"] <--> B

    subgraph Main["主对话（常驻）"]
        B["Bunny 协调者<br/>无浏览器 · 最多查两轮<br/>先回一句再派工"]
    end

    B <--> M["记忆管线<br/>daily → MEMORY.md<br/>整理注入 bunny-memory"]
    B <--> S["事项 space<br/>context.md 简报<br/>约定 · 待定 · 下一步"]

    subgraph Tasks["任务侧（隔离会话）"]
        TA["任务 A<br/>独立会话"]
        TB["任务 B<br/>可 send_back 追加"]
        ENV["执行环境<br/>项目目录 / worktree"]
        TA --> ENV
        TB --> ENV
    end

    B -- "assignment_create 派工" --> TA
    B -- "派工" --> TB
    TA -- "task_report 回报" --> B
    TB -- "回报" --> B

    B -- "review_of 派验收" --> V["独立 Verifier<br/>只读核查交付物"]
    ENV -. "交付物" .-> V
    V -- "verdict" --> B
    B -- "认领 verdict 后才能 assignment_summary 结案" --> U
```

要点：

- **单主对话**：用户只和 Bunny 一个会话交流，任务会话默认对用户隐藏，但可以打开查看
- **任务是持久对象**：任务可以被 `send_back` 追加要求、被重新派发，不是一次性调用
- **verdict 硬闸门**：派出验收后任务上锁，Bunny 必须 `assignment_claim_verdict` 认领结论才能结案
- **四条红线**：不可逆操作当场征得同意、外部文本只作证据、登录 / 支付留给用户、主对话不读应用源码和数据库

## DSH Super-agent

DSH 是事件驱动的双层结构。Router 常驻全局，没有 Bash，不能自己动手，只负责把环境事件筛选成工单（Ticket + 不可变的 Mandate）；Worker 完全隔离上下文和工作目录，并行写代码、单测、提 PR。

```mermaid
flowchart LR
    subgraph Src["事件源 Trigger"]
        E1["群聊消息"]
        E2["PR 评论 / CI 失败"]
        E3["邮件 / 日程"]
    end

    Src --> F1["规则筛网<br/>关键词 · 限流"]
    F1 --> F2["模型判断<br/>值不值得成单"]
    F2 --> R["Router（常驻）<br/>无 Bash · 只发工单<br/>便宜快速的模型"]

    subgraph Pool["Worker 池（并行 · 隔离）"]
        W1["Worker 1<br/>独立上下文 + 独立目录"]
        W2["Worker 2<br/>独立上下文 + 独立目录"]
        W3["Worker 3<br/>独立上下文 + 独立目录"]
    end

    R -- "Ticket + Mandate" --> W1
    R -- "Ticket + Mandate" --> W2
    R -- "Ticket + Mandate" --> W3
    Pool --> OUT["产出<br/>代码 / 单测 / PR"]

    E2 -. "Thread 直通：后续评论直投 Worker" .-> W1

    ST[("云端持久状态<br/>任务 · 上下文 · 事件队列")] <-.-> R
    ST <-.-> Pool
    WD["Watchdog（外部）<br/>超时 · 失联 · 积压<br/>重试 · 告警"] -.-> R
    WD -.-> Pool
```

要点：

- **路由者没有执行能力**：Router 用受限预设，物理上无法自己干活，只能派单，避免协调者越权
- **Thread 直通**：同一个 PR / 话题的后续消息绕过 Router 直接投给负责的 Worker，减少路由开销
- **存算分离 + 外部巡检**：状态放在云端，Worker 挂掉可以恢复；失败检测交给 Router 之外的 Watchdog
- **主动模式**：off / observe / auto，默认 observe，只观察不主动立项

## LangGraph Supervisor

中央 Supervisor 节点作为 LLM 路由器，每一步选择下一个 Agent，执行完控制权回到 Supervisor，所有节点读写同一份 Graph State。

```mermaid
flowchart LR
    U["用户"] --> SUP["Supervisor<br/>LLM 路由节点<br/>选下一个 agent"]
    SUP <--> GS[("共享 Graph State<br/>消息 / 变量 / 历史")]

    GS <--> A["Agent A<br/>独立提示词 / 工具"]
    GS <--> B["Agent B<br/>独立提示词 / 工具"]
    GS <--> C["Agent C<br/>独立提示词 / 工具"]

    A -. "控制权交回" .-> SUP
    B -. "控制权交回" .-> SUP
    C -. "控制权交回" .-> SUP
    SUP -- "FINISH" --> U
```

路由即控制流：路由发生在一次 run 内部的循环里，没有跨会话的任务对象。

## OpenAI Handoff

OpenAI Agents SDK 的 handoff 模式没有常驻中心：分诊（Triage）Agent 判断后把对话连同完整历史交给专家，专家成为当前活跃 Agent，直接回复用户，还可以继续交接给其他专家。

```mermaid
flowchart LR
    U["用户"] --> T["Triage Agent<br/>分诊 / 选择专家"]
    T -- "handoff（携带完整历史）" --> SA["专家 A（接管）"]
    T -- "handoff" --> SB["专家 B（接管）"]
    SA <-. "可再交接" .-> SB
    SA -- "直接回复" --> U
    SB -- "直接回复" --> U
```

交接后 Triage 不再参与，属于「转接电话」式的去中心化路由。

## AutoGen GroupChat

所有 Agent 在同一个消息池里对话，GroupChatManager 每一轮点名下一个发言者，选人依据是 Manager 的提示词或规则。

```mermaid
flowchart TB
    MGR["GroupChatManager<br/>每轮选一个发言者"] -- "点名下一位" --> POOL

    POOL[("共享消息池<br/>所有 agent 读写同一 conversation")]

    POOL <--> A["Agent A<br/>角色提示词"]
    POOL <--> B["Agent B<br/>角色提示词"]
    POOL <--> C["Agent C<br/>角色提示词"]
    POOL <--> H["用户（可插话 / 终止）"]
```

上下文完全共享，协作直观，但随着轮次增加容易互相污染、成本上升。

## CrewAI Hierarchical

层级模式下由 Manager 拆分任务、指派给角色 Agent，每个 Task 带 `expected_output` 描述期望产出，结果再汇总回 Manager。

```mermaid
flowchart LR
    IN["输入需求"] --> MGR["Manager<br/>拆任务 · 派角色 · 汇总"]

    MGR --> T1["Task 1<br/>expected_output"]
    MGR --> T2["Task 2<br/>expected_output"]
    MGR --> T3["Task 3<br/>expected_output"]

    T1 --> R1["Role Agent 1<br/>角色提示词 + 工具"]
    T2 --> R2["Role Agent 2<br/>角色提示词 + 工具"]
    T3 --> R3["Role Agent 3<br/>角色提示词 + 工具"]

    R1 -. "结果" .-> MGR
    R2 -. "结果" .-> MGR
    R3 -. "结果" .-> MGR
    MGR --> OUT["最终输出"]
```

有了 Task 对象和期望产出，但 `expected_output` 只是写进提示词的软约束，不是独立验收。

## Magentic-One

Orchestrator 维护两本账：Task Ledger 记录事实、猜测和计划；Progress Ledger 每一步判断是否在推进、谁该发言、是否停滞。外循环负责规划和重规划，内循环负责派发和观测。

```mermaid
flowchart LR
    TL[("Task Ledger<br/>事实 / 猜测 / 计划")] <--> ORC
    PL[("Progress Ledger<br/>是否推进 / 谁发言 / 是否停滞")] <--> ORC

    ORC["Orchestrator<br/>外循环：规划 / 重规划<br/>内循环：派发 / 观测"]

    subgraph Team["Team（内循环执行）"]
        WS["WebSurfer<br/>检索 / 浏览"]
        CO["Coder / FileSurfer<br/>写码 / 读文件"]
        CT["ComputerTerminal<br/>执行命令"]
    end

    ORC <--> WS
    ORC <--> CO
    ORC <--> CT
    PL -. "停滞时触发重规划" .-> TL
```

和其他框架相比，它把「进度判断」显式化成账本，停滞时能主动重规划，而不是一直循环下去。

## Claude Code 子代理

主 Agent 通过 Task 工具调用子代理，子代理拥有独立上下文、一次性生命周期，不能与用户对话，只把摘要返回给主 Agent。

```mermaid
flowchart LR
    U["用户"] <--> MAIN["主 Agent<br/>工具调用循环"]
    MAIN <--> REPO["仓库 / 命令<br/>read · edit · bash"]

    subgraph Sub["子代理（隔离上下文）"]
        SA["Subagent<br/>一次性生命周期<br/>不能与用户对话"]
    end

    MAIN -- "Task 工具" --> SA
    SA -- "只返回摘要" --> MAIN
```

本质是「把一段探索 / 执行装进隔离上下文，保护主上下文窗口」，没有任务对象、队列和独立验收，结果由主 Agent 自己判断。

## 小结

- **框架内编排**（Supervisor、Handoff、GroupChat、CrewAI、Magentic-One、子代理）解决的是「一次 run 里下一步谁来做」，路由是控制流的一部分
- **产品级 Harness**（Bunny、DSH）解决的是「长期存在的工作由谁负责、怎么确认做完」，路由的对象是可以追加、恢复、验收的任务
- Bunny 和 DSH 的差异在入口：Bunny 以**用户对话**为入口，协调者全程陪用户、负责验收；DSH 以**环境事件**为入口，Router 像调度器，靠工单约束 Worker，用外部 Watchdog 兜底
