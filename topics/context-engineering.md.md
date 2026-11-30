# **Context Engineering：上下文工程核心问题研究**

## 1. 什么是上下文工程？一个 Agent 的上下文究竟是如何构成的？

### 1.1 上下文工程的本质：从指令表达走向信息管理

当我们使用 Codex 或 Claude Code 时，可能只输入一句话：“分析这个 Java 服务的 Dubbo 线程池为什么会被耗尽。”但模型实际收到的并不只有这句话，还可能包括项目规范、工作目录、历史消息、工具定义，以及后续读取到的代码和日志。

Anthropic 在《Effective context engineering for AI agents》中，将上下文工程视为 Prompt Engineering 的自然演进。随着模型从单次问答走向持续推理与工具调用，工程师关注的对象也从提示词扩展到了整个模型输入的信息环境。[1]

**上下文工程（Context Engineering），是围绕当前任务，在有限的上下文窗口内，对模型推理所需的信息进行获取、组织和持续管理的工程实践。**

首先需要区分三个概念：

| 概念           | 含义                                                         |
| -------------- | ------------------------------------------------------------ |
| Prompt         | 狭义上指任务指令、提示词与示例；广义上也可以指完整的模型输入 |
| Context        | 当前推理过程中模型能够利用的输入信息                         |
| Context Window | 模型单次推理能够处理的 Token 容量上限，通常需要同时考虑输入与生成输出 |

从 Agent 工程视角看，Prompt Engineering 解决的是如何表达任务，Context Engineering 解决的是如何为模型提供决策所需的信息，而 Harness Engineering 还涉及工具执行、权限控制和结果验证等系统能力。三者的工程范围有所重叠，并非严格的层级定义。

### 1.2 一个 Agent 的上下文究竟由什么构成？

以 Codex 为例，其官方文章公开了基于 Responses API 的请求构建过程：`instructions` 承载基础指令，`tools` 描述可调用能力，`input` 则承载用户消息、项目说明、环境信息及后续执行轨迹等。[2]

从信息来源而不是 API 字段出发，可以将 Agent 的输入上下文划分为七类：

| 上下文组成                      | 作用与典型来源                   |
| ------------------------------- | -------------------------------- |
| System / Developer Instructions | 角色、行为约束、开发者指令       |
| User Messages                   | 当前任务、需求及补充要求         |
| Conversation History            | 此前的用户与助手消息、执行轨迹   |
| Tool Definitions                | 工具名称、功能说明、参数结构     |
| Tool Results                    | 文件内容、命令输出、API 返回结果 |
| Knowledge & Memory              | 业务知识、项目文档、历史经验     |
| Environment Context             | 工作目录、运行环境、任务状态等   |

![图 1：Agent 的输入上下文与上下文窗口](./images/context-window.svg)

这些类别描述的是信息的逻辑来源，而非互斥的消息类型。例如，历史工具结果既属于执行轨迹，也属于工具结果；知识和环境信息也可能通过普通消息或工具结果传递给模型。

在实际调用中，Harness 将这些信息组织为结构化请求，模型服务再转换为模型可处理的输入表示。消息角色、工具定义等结构具有各自的语义，不能简单理解为无区别的文本拼接。

这里需要建立一个关键认知：**Agent 能够访问的信息，不等于模型当前能够看到的信息。** Claude Code 可以访问项目中的大量源代码，但只有相关文件内容通过工具读取或其他机制进入当前输入之后，模型才能直接利用这些信息。工具定义描述的是能力，而工具结果提供的是实际获得的证据。[3]



这里补充一个问题：System Message、User Message、Assistant Message、Tool Result 最终不都是模型的输入吗？模型如何区分它们？

从模型 API 的视角看，上下文通常以结构化消息及工具定义的形式传递；从模型推理的视角看，这些信息需要经过模型特定的格式转换与编码。不同角色的消息可以通过特殊 Token、角色标记及消息边界进行表达，模型通过训练学习这些结构所代表的语义和指令优先级。因此，上下文构建并非简单的字符串拼接，而是具有明确语义的结构化信息组织过程。

### 1.3 LLM 的无状态推理与 Agent 的有状态执行

假设第一次调用模型时，告诉它“当前服务使用 Dubbo 2.7.4”；第二次调用时，只询问“我们使用的 Dubbo 是什么版本？”。如果没有传递此前的信息，也没有借助服务端会话恢复上下文，模型就无法从第一次交互中得知答案。

原因在于，一次常规的 LLM 推理并不会更新模型权重，也不会自动形成持久的业务记忆。即使 API 支持服务端会话，也仍然需要外围系统管理历史状态。

这与 Java 后端的无状态服务架构十分相似。服务可以借助 Session Store 维持业务连续性，Agent 也可以借助外部状态维持任务连续性。不同的是，Agent 每次调用模型前，还需要将相关状态转换为模型能够理解的上下文。

Google 在介绍 ADK（Agent Development Kit）的上下文架构时，提出了一个非常值得关注的设计思想：[4]

> Context is a compiled view over a richer stateful system.

即：**上下文是建立在一个更丰富的有状态系统之上的编译视图。**

Google ADK 将 Working Context、Session、Memory 和 Artifacts 区分开来。Session 维护会话事件及状态，Memory 提供跨会话信息，Artifacts 保存文件等执行产物。Working Context 则是面向当前模型调用构建的工作视图。

![图 2：Agent 状态与 Working Context 的关系](./images/compiled-context.svg)

可以将这一设计类比为数据库中的完整存储模型与面向某次请求构建的 DTO：前者负责保存事实和状态，后者负责表达当前需要的信息。

因此，Session 并不等于 Context，Memory 也不等于 Context。Agent 的完整状态可以远大于上下文窗口，模型只需获得本轮推理所需的视图。**上下文不是 Agent 的状态本身，而是 Agent 状态及相关信息在当前模型调用中的表达。**

### 1.4 Agent Loop 中上下文是如何动态构建的？

在典型的 Agent Loop 中，上下文并不是任务开始时生成的一份固定输入，而是随执行过程不断变化。

以一个研发 Agent 分析线程池耗尽为例，假设它可以读取代码、日志及监控数据：

| 模型调用 | 本轮获得的新信息             | 模型的下一步决策   |
| -------- | ---------------------------- | ------------------ |
| 第 1 轮  | 用户任务、项目规范、工具定义 | 搜索 Dubbo 配置    |
| 第 2 轮  | 线程池容量配置为 400         | 查看异常日志       |
| 第 3 轮  | 部分实例线程池满载           | 获取异常实例线程栈 |
| 第 4 轮  | 假设线程栈显示下游 RPC 阻塞  | 检查下游调用耗时   |
| 第 5 轮  | 假设监控显示下游延迟升高     | 综合证据，给出结论 |

以上是用于说明机制的假设案例，并非实际故障诊断。

![图 3：Agent Loop 中的上下文构建与反馈](./images/context-loop.svg)

每轮模型推理可能生成工具调用请求。Harness 执行工具，将模型输出及工具结果写入任务状态，再为下一轮推理构建上下文。Codex 的官方实现说明中，一次用户交互（Turn）就可以包含多轮模型推理和工具执行。[2]

从工程角度，可以将这一过程抽象为如下伪代码：

```java
while (!state.isCompleted()) {
    ModelRequest request = contextBuilder.build(state);
    ModelResponse response = modelClient.invoke(request);
    state.append(response);

    if (response.hasToolCalls()) {
        state.append(toolExecutor.execute(response.getToolCalls()));
    } else {
        state.complete(response);
    }
}
```

这里最值得关注的是 `contextBuilder.build(state)`。它表达了状态管理与模型输入构建之间的边界：Agent 持续维护任务状态，而每次模型调用都以当时的状态为基础构建工作上下文。新的上下文可以包含此前的结果，也可以重新组织已有信息，并非必须不断拼接原始历史。

由此可以理解，Agent 的持续执行并不依赖模型自行记住此前发生的一切，而依赖 Harness 将历史、状态和新的执行反馈转化为下一轮推理所需的信息。至于如何选择、压缩及跨窗口恢复这些信息，则属于后续问题。



在 Codex Harness 的 App Server 中，OpenAI 定义了 Thread、Turn、Item 三个核心会话原语，用于组织 Agent 的交互与执行过程。

| 层次   | 含义                                                         |
| ------ | ------------------------------------------------------------ |
| Thread | 持久化的会话容器，包含多个 Turn                              |
| Turn   | 由用户输入触发的一次完整 Agent 执行过程                      |
| Item   | 最小的结构化输入或输出单元，例如用户消息、模型消息、工具执行及文件变更等 |

一次用户交互（Turn）并不等于一次模型调用。一个 Turn 内部可以经历多次 Agent Loop 迭代，持续产生新的 Item，而每次模型推理都有其对应的 Working Context。Agent 通过记录执行过程、更新任务状态并构建后续上下文，将多次模型调用组织为一个连续的任务执行过程。

因此，Thread、Turn、Item 描述的是 Agent 的会话组织与数据模型，而 Agent Loop 描述的是其实际推理与执行过程。

![图 3：Agent Loop 中的上下文构建与反馈](./images/thread-turn-item.svg)

参考资料补充：

- [Unlocking the Codex harness: how we built the App Server](https://openai.com/index/unlocking-the-codex-harness/?utm_source=chatgpt.com) — 重点阅读 **The conversation primitives**。
- [Unrolling the Codex agent loop](https://openai.com/index/unrolling-the-codex-agent-loop/?utm_source=chatgpt.com) — 重点理解模型调用与工具执行的循环机制。



### 1.5 经典问题

- **什么是上下文工程？一个 Agent 的上下文究竟是如何构成的？**

- Context Engineering 与 Prompt Engineering 有什么区别？为什么 Agent 不能仅依靠一个静态 Prompt？
- Agent 的 Session、Memory 与当前 Context 有什么区别？为什么 Google ADK 将 Context 视为编译视图？
- 如果 LLM 的推理是无状态的，Agent 如何通过多次模型调用持续执行同一个任务？工具定义和工具结果在其中分别承担什么职责？



上下文工程是围绕当前任务，在有限的上下文窗口内，对模型推理所需的信息进行获取、组织和持续管理的工程实践。

它与传统 Prompt Engineering 的区别在于，Prompt Engineering 主要关注如何表达任务和指令，而 Context Engineering 关注的是模型进行决策时所依赖的完整信息环境。

在一个典型的 Agent 中，上下文主要由系统及开发者指令、用户消息、会话历史、工具定义、工具执行结果、知识与记忆，以及环境信息七个部分构成。

但这里有一个重要的架构边界：Agent 所拥有的信息并不等于模型当前能够看到的信息。由于 LLM 的推理通常是无状态的，因此 Agent 需要通过外部系统维护会话、记忆和任务状态，并在每次调用模型之前构建当前的 Working Context。

Google ADK 对此有一个很好的设计思想，即将 Context 视为有状态系统之上的编译视图。这类似于后端系统中的完整存储模型与面向当前请求构建的 DTO，二者不应该直接等同。

在 Agent Loop 中，模型基于当前上下文进行推理，生成工具调用请求，Harness 执行工具并更新任务状态，再基于新的状态构建下一轮上下文。通过这种方式，Agent 将多次相互独立的模型推理组织为一个连续的任务执行过程。

因此，上下文工程不仅是提示词设计问题，更是连接 Agent 外部状态与模型推理的信息管理工程。



### 1.6 参考资料

**[1] Anthropic — [Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)**

重点阅读：Context engineering vs. prompt engineering；The anatomy of effective context（关注上下文组成）。建立上下文工程的基本认知。

**[2] OpenAI — [Unrolling the Codex agent loop](https://openai.com/index/unrolling-the-codex-agent-loop/)**

重点阅读：The agent loop；Model inference；Building the initial prompt；The first turn。理解模型请求如何构建，以及工具结果如何参与下一轮推理。可结合 [Codex 开源仓库](https://github.com/openai/codex) 阅读。

**[3] Anthropic — [How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works)**

重点阅读：The agentic loop；Tools；What Claude can access。理解模型、工具与外部运行环境之间的关系。

**[4] Google — [Architecting efficient context-aware multi-agent framework for production](https://developers.googleblog.com/en/architecting-efficient-context-aware-multi-agent-framework-for-production/)**

重点阅读：上下文编译视图的设计论述，以及 Working Context、Session、Memory、Artifacts 的分层关系。本节先理解架构思想，暂不研究生产级多 Agent 上下文隔离和处理机制。





## 2. 为什么上下文窗口越来越大，上下文工程却越来越重要？

**Long Context & Context Rot**

研究优先级：P0 · 底层原理

这是我认为最值得优先学习的问题之一，因为它解释了上下文工程存在的技术本质。

如果未来模型能够支持百万甚至千万 Token，上下文工程还是否有存在的必要？

**核心研究内容：**

- Context Window 与 Effective Context Length（有效上下文长度）的区别。
- Lost in the Middle：为什么相关信息的位置会影响模型表现？
- Context Rot：为什么输入长度增加后，模型在部分任务上的表现可能下降？
- Context Pollution：冗余、错误、过时和冲突的信息如何影响模型决策？
- Agent 长任务中的目标遗忘、错误累积与上下文退化。
- 长上下文模型能解决什么问题，又不能解决什么问题？

Lost in the Middle 现象示意，非实际实验数据，并非所有模型和任务均呈现相同曲线。

**典型面试问题：** 为什么长上下文可能降低模型的回答质量？百万 Token 的模型是否意味着我们不再需要 RAG 或上下文压缩？

**核心参考：**

[Lost in the Middle: How Language Models Use Long Contexts](https://arxiv.org/abs/2307.03172?utm_source=chatgpt.com)

[Context Rot: How Increasing Input Tokens Impacts LLM Performance](https://www.trychroma.com/research/context-rot?utm_source=chatgpt.com)

这部分有真实论文和受控实验作为研究基础，值得适当深入。

arXiv+1



## 3. 如何让 Agent 在正确的时间获取正确的上下文？

**Context Selection & Dynamic Retrieval**

研究优先级：P0 · 核心工程能力

这部分主要研究上下文的**输入侧**，也就是信息进入模型之前，我们应该如何进行选择、过滤与组织。

它与你之前提到的本地多个代码仓库、多个微服务、需要反复告诉 AI 每个服务是做什么的问题直接相关。

**核心研究内容：**

- Preloading 与 Just-in-Time Retrieval：预加载与即时检索。
- Progressive Disclosure：渐进式信息披露。
- RAG 与 Agentic Search：基于检索的知识供给与 Agent 主动探索。
- AGENTS.md、CLAUDE.md、Skills 等机制在上下文供给中的作用。
- 文件系统、代码搜索、向量检索、结构化索引的适用场景。
- 如何进行相关性过滤、去重、信息来源校验与 Token 预算分配。
- 如何避免将大量无关的知识库内容和工具定义注入模型。

**典型面试问题：** 如果一个企业内部有数十个代码仓库和大量技术文档，你会如何为 Coding Agent 设计上下文供给机制？是否需要将所有代码向量化？

**核心参考：** OpenAI Harness Engineering、Anthropic Effective Context Engineering、Google ADK 上下文架构。

OpenAI 在 Harness Engineering 实践中就采用了简短的 AGENTS.md 作为知识导航入口，再引导 Agent 获取更深入的信息，而不是直接注入一份庞大的指导文档。

OpenAI+2



我认为这一部分可以作为你的重点研究方向，最终甚至可以直接应用到你自己的本地研发环境中。

## 4. 如何管理不断增长的上下文？如何设计上下文压缩机制？

**Context Compaction & Lifecycle Management**

研究优先级：P0 · 面试与工程核心

这是公开面经中非常突出的一类问题，也是 Codex、Claude Code 等长任务 Agent 必须解决的问题。

它主要研究上下文的**消耗侧与生命周期**：当任务不断执行、信息持续增长时，哪些信息应该留下，哪些应该淘汰？

**核心研究内容：**

- Sliding Window：滑动窗口与历史消息截断。
- Context Pruning：低价值上下文裁剪。
- Context Summarization：历史消息摘要与信息压缩。
- Context Compaction：上下文压缩与重建机制。
- Context Offloading：将大型工具结果卸载到外部存储，按需恢复。
- 压缩触发策略：Token 阈值、任务阶段、信息密度与恢复成本。
- 如何保留任务目标、关键约束、决策依据及未完成事项。
- 压缩过程中的信息损失、摘要失真与可恢复性。

指令

历史

工具结果

冗余信息

任务状态

**典型面试问题：** 当一个 Agent 已经使用了 80% 的上下文窗口，你会如何进行压缩？怎样保证压缩不会丢失关键业务约束？为什么不能简单地每次删除最早的消息？

**核心参考：**

- [OpenAI Compaction 官方文档](https://developers.openai.com/api/docs/guides/compaction?utm_source=chatgpt.com)
- [How Claude Code Works](https://code.claude.com/docs/en/how-claude-code-works?utm_source=chatgpt.com)
- Anthropic Effective Context Engineering

这部分值得研究具体实现，特别是 Codex 和 Claude Code 各自公开的压缩机制。公开资料已经能够提供较好的研究起点。

OpenAI API+2



## 5. 如何让 Agent 跨越多个上下文窗口持续执行任务？

**Task Continuity & Context Isolation**

研究优先级：P0 · 高级工程能力

这个问题与 Q4 有一定关联，但是两者的研究目标不同。

Q4 解决的是如何管理有限的上下文空间；Q5 解决的是**即使原有上下文被清理、替换甚至完全丢弃，Agent 如何保持任务连续性。**

**核心研究内容：**

- Context 与 State 的区别：模型当前看到的信息与系统真实执行状态的区别。
- 如何将任务目标、计划、进度、关键决策持久化。
- Structured Notes、Progress Files、Checkpoint 等外部状态机制。
- 如何跨 Session、Context Window 恢复任务。
- Sub-Agent 如何实现上下文隔离，避免探索过程污染主 Agent。
- 多 Agent 或多个执行阶段之间如何进行 Context Handoff。
- 如何避免长任务中的目标漂移、重复执行和错误继承。

通过持久化状态连接多个独立的上下文窗口。

**典型面试问题：** 如何设计一个可以连续工作数小时、甚至跨天执行的 Agent？如果会话中断或者上下文窗口重新初始化，Agent 如何知道自己应该继续做什么？

**核心参考：**

[Effective Harnesses for Long-Running Agents — Anthropic](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents?utm_source=chatgpt.com)

[Harness Design for Long-Running Apps — Anthropic](https://www.anthropic.com/research/harness-design-long-running-apps?utm_source=chatgpt.com)

Anthropic 的相关实践已经明确探索了跨上下文窗口工作、环境初始化、结构化交接产物和任务持续推进机制。

Anthropic+1



这部分与传统后端的任务状态机、断点恢复、持久化执行存在一定相似性，比较容易结合你的工程经验进行理解。

## 6. 如何优化上下文的 Token 成本与推理效率？

**Prompt Caching & Context Efficiency**

研究优先级：P1 · 生产环境核心

这部分容易被普通 Agent 教程忽略，但对于真正部署到生产环境的 Agent，具有非常直接的工程价值。

一个 Agent 可能需要调用模型几十次甚至上百次。如果每次都需要重新处理大量重复的输入，成本和延迟都会成为问题。

**核心研究内容：**

- LLM 推理中 Prefill 与 Decode 的基本区别。
- KV Cache 的作用，以及为什么能够减少重复计算。
- Prompt Caching 与 KV Cache、普通业务结果缓存的区别。
- Prefix Matching：为什么上下文前缀稳定性如此重要？
- System Prompt、工具定义、动态消息的组织顺序。
- 上下文压缩与缓存命中之间的权衡。
- 如何通过减少工具输出、按需加载和缓存友好型设计降低成本。
- 如何监控 Input Tokens、Cached Tokens、Cache Hit Rate 与端到端延迟。

第一次模型调用

稳定前缀

历史消息

新输入

第二次模型调用：复用匹配前缀

缓存复用

缓存复用

追加内容

前缀缓存原理示意。实际命中范围、缓存策略和计费方式取决于模型服务商。

**典型面试问题：** Agent 每一轮都会携带大量历史上下文，如何避免重复计算？Prompt Cache 如何生效？为什么修改 System Prompt 或工具定义可能导致缓存失效？

**核心参考：**

[Prompt Caching — OpenAI](https://developers.openai.com/api/docs/guides/prompt-caching?utm_source=chatgpt.com)

Manus Context Engineering、Google ADK Context Architecture。

Manus 将缓存命中率视为生产 Agent 的关键指标；Google ADK 的上下文架构也明确考虑了稳定前缀和动态信息的组织顺序。

manus.im+2



这部分只需要深入到能够理解并设计应用层优化方案的程度，不必为了学习上下文工程而展开整套 GPU 推理框架知识。

## 7. 如何设计一个生产级的 Agent 上下文管理系统，并评估其有效性？

**Production Context Architecture & Evaluation**

研究优先级：P0 · 综合系统设计

这是整个专题最终的收敛点，也是一道非常典型的高级 Agent 系统设计题。

前面六个问题解决的是局部机制，这个问题解决的是如何将这些能力组织成一个完整的工程系统。

**核心研究内容：**

- Context Manager 应该承担哪些职责？
- Session History、Working Context、Task State、External Knowledge 如何分层？
- 如何设计上下文构建、动态检索、预算控制、压缩及恢复链路？
- 上下文管理由业务系统、Harness 还是模型服务商负责？
- 如何处理不同用户、会话、Agent 之间的上下文隔离？
- 如何防止不可信外部信息覆盖可信指令？
- 如何评估上下文工程对任务成功率、约束遵循率、成本与延迟的贡献？
- 如何通过对照实验与可观测性定位上下文问题？

### **生产级 Context Manager 概念架构**

综合设计示例，不代表某一家厂商的实际内部架构。

**典型面试问题：** 如果让你从零设计一个支持多轮交互、工具调用、长任务执行的 Agent，你会如何设计它的上下文管理模块？如何证明你的方案比直接传递完整历史消息更好？

**核心参考：** Google ADK 生产级上下文架构、Anthropic Context Engineering、OpenAI Harness Engineering。

我建议这部分最终设计一个小型工程实验，而不仅仅是总结理论。

例如，让同一个模型执行同一组跨服务代码分析任务，对比以下几种上下文策略：

| 实验组 | 上下文策略                   |
| ------ | ---------------------------- |
| A      | 全量注入可用信息             |
| B      | 静态知识索引 + 按需读取      |
| C      | B + 上下文裁剪与压缩         |
| D      | C + 外部任务状态与上下文隔离 |

控制模型、任务和工具环境，比较任务成功率、关键约束保留率、Token 消耗、执行耗时和重复工具调用次数。

通过这个实验，我们能够验证前面所研究的技术到底有没有实际价值，而不是仅仅知道这些技术名词。