# mini-pi：从零复现 pi agent

对标 [earendil-works/pi](https://github.com/earendil-works/pi) 的核心三件套，用最小实现跑通"调用模型 → 执行工具 → 再调用模型"的完整循环。

## 里程碑路线

### M1 · packages/ai —— 统一模型层
- [ ] `Model<TApi>` / `Message` / `Tool` / `StopReason` 统一类型
- [ ] 1 种协议实现起步（建议 `anthropic-messages`，SSE 解析练手价值最高；或 `openai-completions` 走 SDK）
- [ ] `stream()` 查表派活 + `streamSimple()` 思考级别翻译
- [ ] 统一事件流：start → *start/delta/end ×3 → done/error（12 种事件）
- [ ] `stopReason`：toolUse/stop/length 来自 API；error/aborted 由 catch 注入

### M2 · packages/agent-core —— Agent Loop
- [ ] 双层循环：内层 `while (hasMoreToolCalls || pendingMessages.length > 0)`，外层 followUp
- [ ] `stopReason` 三路处理：toolUse 继续转 / stop+length 准备停 / error+aborted 硬停止
- [ ] length 截断的工具调用按失败回填（不执行）
- [ ] steering（getSteeringMessages）/ followUp（getFollowUpMessages）两个通道
- [ ] `Agent` 类：快照（createContextSnapshot）+ 事件回流（message_end 逐条落账）

### M3 · 工具系统
- [ ] `Tool` → `AgentTool` 类型递进（executionMode / prepareArguments / execute(signal)）
- [ ] 并行调度：一票否决串行；串行按模型输出顺序；结果按原序回填
- [ ] terminate = every
- [ ] 内置工具：read / bash（signal 取消）→ 再加 edit / write

### M4 · 消息系统
- [ ] `Message`（4 种标准）与 `AgentMessage`（+自定义）两层
- [ ] `convertToLlm`：默认过滤版 + 应用覆写版（compactionSummary → UserMessage）
- [ ] `excludeFromContext` 过滤

### M5 · 事件驱动（agent-core 内完成）
- [ ] 事件类型定义 + emit（await 所有 listener）
- [ ] `processEvents` 落账 + TUI 最小渲染（可先用 console）

### M6 · 上下文工程与压缩
- [ ] buildSystemPrompt：guidelines → 项目上下文（Markdown）→ skills 清单（XML，可选）
- [ ] shouldCompact 阈值 + findCutPoint + 6-section 结构化摘要
- [ ] estimateContextTokens：主路径真实 usage，尾部 chars/4

### M7 · 会话管理
- [ ] JSONL append-only 树（id/parentId，认父不认子）
- [ ] SessionManager：create/open/continueRecent/forkFrom
- [ ] buildSessionContext：root→leaf 路径 + 压缩摘要插入
- [ ] 首条 user 消息即落盘；openSync("wx") 原子首写

## 工程约束（对应笔记第 2 章）

- pnpm workspaces；`packages/*` 四个包
- 依赖方向：`tui ← coding-agent → agent-core → ai`，**严禁反向 import**
- 每个 milestone 结束跑一次"可独立使用"测试：删掉上层依赖，下层 `tsc --noEmit` 仍通过
- 不追求 API 兼容 pi 本尊——追求**语义一致**（同名概念、同套规则），接口细节从简
