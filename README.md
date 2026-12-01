# pi-learn-to-build

学习 [pi agent](https://github.com/earendil-works/pi)（原 badlogic/pi-mono）的笔记 + 从零复现一个 mini 版 agent 框架。

> 笔记的完整版（含 web 站点）见 [buchidonggua/dg-ai-notes](https://github.com/buchidonggua/dg-ai-notes)；本仓库是其快照 + 复现实践的落脚点。

## 仓库结构

```
├── notes/                  # 源码剖析笔记（10 章，基于 v0.80.x 撰写、已对照 main 1.6.x 修订）
│   ├── 00-学习路线.md       # ← 从这里开始：章节 → 复现里程碑的映射
│   ├── 第1章-开篇-…md
│   ├── …
│   ├── 第10章-会话管理-…md
│   └── assets/             # 章节配图（svg/html）
├── mini-pi/                # 复现项目：TypeScript + pnpm workspaces
│   ├── packages/
│   │   ├── ai/             # 统一模型层：协议适配器（对标 @earendil-works/pi-ai）
│   │   ├── agent-core/     # Agent Loop / 状态 / 事件（对标 pi-agent-core）
│   │   ├── coding-agent/   # 工具系统 / CLI（对标 pi-coding-agent）
│   │   └── tui/            # 终端渲染（对标 pi-tui，可选）
│   └── README.md           # 复现路线图与里程碑
└── docs/
    └── devlog.md           # 复现日志：每个里程碑的实现记录与踩坑
```

## 核心三件套的分层规则（复现时必须遵守）

1. **依赖方向单向向上**：`ai` 不知道 `agent-core`，`agent-core` 不知道 `coding-agent`
2. **每层可独立使用**：只用 `ai` 能调模型；`ai + agent-core` 能跑任意 Agent；三层全用才是编程助手
3. **类型递进扩展**：`Tool`（模型看的名片）→ `AgentTool`（循环要的执行信息）→ `ToolDefinition`（产品要的 UI 信息），每层只加字段不改底层

详见 [notes/第2章](notes/第2章-三层架构-Pi-Agent项目的骨骼.md)。

## 学习 / 复现路线（概览）

| 里程碑 | 对应笔记 | 产出 |
|---|---|---|
| M0 环境与选型 | 第 1 章 | 跑通官方 pi，定下复现范围 |
| M1 统一模型层 | 第 4 章 | `packages/ai`：1 种协议（anthropic-messages 或 openai-completions）+ 统一 stopReason |
| M2 Agent Loop | 第 3 章 | `packages/agent-core`：双层循环 + steering/followUp |
| M3 工具系统 | 第 5 章 | Tool/AgentTool 类型递进 + 内置工具（read/bash/edit） |
| M4 消息系统 | 第 6 章 | 两层消息 + convertToLlm 边界 |
| M5 事件驱动 | 第 7 章 | 事件流 + processEvents 落账 |
| M6 上下文工程与压缩 | 第 8、9 章 | 系统提示词组装 + compaction |
| M7 会话管理 | 第 10 章 | JSONL 会话树 + 分支/fork |

详细说明见 [mini-pi/README.md](mini-pi/README.md)。

## 参考

- pi 源码：<https://github.com/earendil-works/pi>
- 笔记仓库：<https://github.com/buchidonggua/dg-ai-notes>
- 官方文档：<https://pi.buildwithant.com> （pi 的文档站，如失效以仓库 README 为准）
