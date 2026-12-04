---
title: 多智能体编排三模式：Supervisor / Pipeline / Swarm
tags: [技术, agent, 架构, 多智能体]
updated: "2026-12-03"
---

# 多智能体编排三模式：Supervisor / Pipeline / Swarm

## 简介
把多个 agent 组织起来干活，业内最常被拿来对比的是三种编排模式：**Pipeline**（流水线）、**Supervisor**（主管）、**Swarm**（蜂群）。

它们的差别不体现在"有几个 agent"上，而只取决于一个问题：**循环掌握在谁手里，以及委派边界上传递的是什么**。

| 模式 | 谁持有循环 | 边界上传递什么 |
|---|---|---|
| Pipeline | 外层代码（固定阶段表） | 上一阶段的输出 |
| Supervisor | 一个中心 agent | 子任务描述 + 返回的结果 |
| Swarm | 当前活跃的那个 agent（会转移） | 整个对话 + 控制权 |

> 先对齐一个更上层的区分。Anthropic 把 agentic system 分成两类：**workflow** 是"LLM 与工具通过预定义代码路径编排"，**agent** 是"LLM 自己决定过程与工具用法"。三种模式里，Pipeline 是纯 workflow；Supervisor 是混合（路由由模型决定，但控制权始终回到中心）；Swarm 最接近 agent 网络。

## 先拆一个歧义：Swarm 指两种不同的东西

这是本主题最容易踩的坑。同一个词，两个拓扑：

| 叫法 | 出处 | 实际拓扑 | 控制流 |
|---|---|---|---|
| **Handoff 式 swarm** | OpenAI Swarm → Agents SDK、langgraph-swarm | 去中心；同一时刻只有一个活跃 agent | 控制权**转移**，原 agent 不再持有 |
| **并发式 swarm** | Azure 的 concurrent orchestration、Anthropic 的 parallelization | 多个 agent 同时处理同一任务 | **并行**执行 + 聚合（投票 / 加权 / LLM 汇总） |

前者是"接力棒"，后者是"分头干"。看到"swarm"这个词，第一个问题永远是：**是 handoff 还是 parallel？**

本文的 Swarm 一节讲前者（handoff 式），因为它是"三种编排模式"语境下的通常所指；并发式归到 Supervisor 的并行变体与 Pipeline 的 fan-out 里讨论。

> 另需注意：**OpenAI Swarm 是一个实验性/教学用库，官方已明确由 OpenAI Agents SDK 取代**，README 里写着"experimental, educational"。生产环境不该直接依赖 Swarm，应使用 Agents SDK 的 handoff 机制。

## 一、Pipeline（流水线 / 顺序编排）

### 机制

```
输入 → [阶段A] → 门禁? → [阶段B] → 门禁? → [阶段C] → 输出
```

- **拓扑**：线性 DAG，静态。
- **控制流**：代码写死顺序，模型不参与"下一步是谁"的决策。
- **别名**：Anthropic 叫 prompt chaining；Azure 叫 sequential orchestration / linear delegation；架构上等价于 Pipes and Filters。

### 真正的价值：阶段之间的程序化门禁

这是单次 agent 调用给不了的东西——**每一步之间都可以插入确定性检查**：

```python
# 典型形态：不是"再问一次模型"，而是断言
data = extract(doc)
validate_schema(data)          # 不通过就抛错，别付下一次调用的钱
if not data["amount"] > 0:
    raise ValueError("抽取结果可疑，人工介入")
summary = summarize(data)
```

Schema 校验、正则闸门、人工审批、缓存命中判断，都可以卡在阶段之间，且**不需要模型同意**。

### 失败模式

| 失败 | 表现 |
|---|---|
| **刚性** | 上一阶段产出垃圾，下一阶段照样加工；没有任何阶段有权说"计划本身错了" |
| **无法回溯** | 需要回退、跳过、并发时，只能堆条件判断，最后长成一棵 if-else 树 |
| **误用** | 阶段本身很简单（两个 prompt 的事），却拆成五个 agent，纯属加延迟 |

### 适用判断

**能在看到输入之前就把阶段画在白板上** → 用 Pipeline。文档处理（抽取→转换→摘要→格式化）、草稿→审校→润色、多语言翻译链，都属于这一类。

## 二、Supervisor（主管 / 编排者-工作者）

### 机制

```
            ┌──────────────┐
            │  Supervisor  │  ← 拆任务、派活、汇总
            └──┬───┬───┬───┘
               ↓   ↓   ↓
             W1   W2   W3      （worker 之间不通信）
```

- **拓扑**：星型 / 树型，控制与状态集中。
- **控制流**：中心 agent 决定调用谁、传什么、什么时候停；worker 干完返回，**控制权回到中心**。
- **别名**：Anthropic 的 orchestrator-workers；Azure 的 manager agent；LangChain 的 supervisor / subagents-as-tools。

### 关键区别：和并行化的差别不在形状

Anthropic 特别强调：orchestrator-workers 与 parallelization **拓扑相似但性质不同**——并行化的子任务是预先定义的，orchestrator 的子任务是**运行时根据输入决定的**。前者是"我知道要分三路"，后者是"我看完这单才知道要分几路、分给谁"。

### 数据点

Anthropic 披露的多智能体研究系统是这条路线最完整的公开案例：主 agent（Opus 4）分析查询，派生 3–5 个子 agent（Sonnet 4）并行检索，各自独立上下文与工具，最后汇总。其内部研究评测上比单 agent 版本高约 **90.2%**，复杂查询的耗时最多降低 **90%**。

代价同样明确：token 消耗随 agent 数量线性上涨，且**汇总环节会把所有 worker 的输出塞进主上下文**。

### 失败模式

| 失败 | 原因 | 表现 |
|---|---|---|
| **委派歧义** | 主 worker 之间的接口只有一段自然语言描述 | 两个 worker 查同一件事，第三个漏了；没人报错，只是多付了钱 |
| **上下文膨胀** | 汇总时把所有子结果拼进主上下文 | 主 agent 越到后面越糊涂，长任务直接爆窗 |
| **层级过深** | supervisor 套 supervisor | 成本指数上升，故障无法归因 |
| **写冲突** | 多个 worker 同时改共享状态 | 后写的覆盖先写的，且难以复现 |

> 一条收敛经验：**默认让 worker 只读并行，写操作只留一个 writer**。这也是公开案例里几乎唯一稳定的形态。

## 三、Swarm（蜂群 / 点对点交接）

### 机制

```
用户 → [Triage] --handoff--> [Billing] --handoff--> [Refund]
                     ↑ 控制权转移，不返回原 agent
```

- **拓扑**：去中心图。
- **控制流**：当前活跃 agent 一直跑，直到它调用 handoff 把控制权（连同对话历史）交给另一个 agent。
- **没有栈帧**：交接不是"调用并返回"，是"你下场，我上场"。这一点决定了它所有的优缺点。

### 实现层面的两个关键事实

**OpenAI 系（Swarm → Agents SDK）**：handoff 就是一个工具。交给 `Refund Agent` 的 handoff，工具名默认是 `transfer_to_refund_agent`。

```python
from agents import Agent, handoff

billing = Agent(name="Billing agent")
refund  = Agent(name="Refund agent")
triage  = Agent(name="Triage agent", handoffs=[billing, handoff(refund)])
```

原版 Swarm 更直白：**工具函数返回一个 Agent 对象，就表示交接**。

```python
def transfer_to_spanish_agent():
    "Transfer spanish speaking users immediately."
    return spanish_agent          # 返回 Agent = 转移控制权
```

**LangGraph 系（langgraph-swarm）**：handoff 工具返回 `Command(goto=<目标>, graph=Command.PARENT)`，同时把 `active_agent` 写进共享状态。

```python
from langgraph_swarm import create_swarm, create_handoff_tool

alice = create_agent(model, tools=[add, create_handoff_tool(agent_name="Bob")],
                     system_prompt="You are Alice.", name="Alice")
bob   = create_agent(model, tools=[create_handoff_tool(agent_name="Alice")],
                     system_prompt="You are Bob.", name="Bob")

workflow = create_swarm([alice, bob], default_active_agent="Alice")
app = workflow.compile(checkpointer=checkpointer)   # 必需
```

**`checkpointer` 不是可选项**：拓扑存在状态里而不是代码里，没有检查点，第二轮对话就丢了"当前是谁在说话"，会用错 agent 继续。

### 失败模式

| 失败 | 说明 |
|---|---|
| **无限交接** | A 交给 B，B 觉得该找 A，来回打转；必须设 `max_turns` / handoff 次数上限 |
| **归属不清** | 最终答案是谁负责的？没有中心，就没有天然的汇总点 |
| **隐式决策不跨界** | 最隐蔽的一种。Cognition 举的例子：把"做个 Flappy Bird"拆给两个 agent，一个画背景、一个做小鸟，结果风格完全不搭——没有哪条指令说"要像素风"，第一个 agent 的动作里隐含了这个决定，但它没跨过边界 |
| **状态丢失** | 没有检查点就没有活跃 agent 与历史 |

### 适用判断

**"该由谁处理"只能在运行中才知道，且需要专家一直持有这段对话** → 用 Swarm。典型是客服分诊：计费 / 技术 / 退款，进哪个分支取决于用户说了什么，且切换后应该是那个专家在对话，而不是回到总机。

**不要**用 Swarm 拆分同一个产物的多个部分（上面 Flappy Bird 的例子）——那是它的结构性弱点。

## 横向对比

| 维度 | Pipeline | Supervisor | Swarm |
|---|---|---|---|
| 拓扑 | 线性 DAG（静态） | 星型 / 树 | 去中心图 |
| 控制流 | 代码固定顺序 | 中心委派并回收 | 控制权转移，不回收 |
| 任务图能否预先画出 | 能 | 不能（子任务运行时定） | 部分能 |
| 是否可并行 | fan-out 时能 | 能（主模式） | 本质是串行接力 |
| 中途重路由 | 不支持 | 支持 | 支持（这是它的核心） |
| 相对成本 | 最低 | 中（N+1 次调用 + 汇总） | 高（历史随交接复制） |
| 调试难度 | 低（每段可单测） | 中 | 高 |
| 主要风险 | 刚性，错误顺流而下 | 委派歧义、上下文膨胀 | 无限交接、归属不清 |
| 最终答案归属 | 明确（最后一段） | 明确（supervisor） | **模糊** |

## 生产系统里的嵌套

三种模式不是互斥选项，生产系统通常是嵌套的。最常见的形态：

```
入口 routing（分类）→ supervisor（编排）→ 某个 worker 内部是 pipeline
                                              └─ 需要时才起一小组并行 worker
```

关键不是"选一个模式"，而是**给每条边界明确指定一个模式**，别让它自然长出来。反过来说，如果一段流程里出现了两种模式的特征（既有中心派活，又有对等交接），那通常意味着边界没画清楚。

## 什么时候根本不该上多智能体

多智能体是**为隔离和并行付的税**，不是组织架构的审美。满足以下任一条才值得：

1. **上下文隔离有收益**——子任务需要互不相干、各自很大的上下文，合并会爆窗或污染推理；
2. **存在真并行**——独立分支并发执行，墙钟时间的收益是实在的；
3. **角色是对抗或专用的**——生成者与评审者、规划者与执行者必须分开，避免互相合理化对方的错误；
4. **单 agent 工具面过大**——几百个工具会显著降低选择准确率，按角色切分能恢复。

**四条都不满足，就是过度设计。** 典型征兆：一个"研究员"和一个"写作者"永远固定顺序、从不分支（那其实就是一个 pipeline，甚至只是两个 prompt）；五个 agent 各调一次工具就交回（那是串行调用，不是协作）。

## 实践建议

1. **从单 agent + 工具开始**。多智能体是复杂度预算，不是能力证明。
2. **Pipeline 的门禁要写死**：schema 校验、字段断言、阈值检查，能省掉的是真金白银的下一次调用。
3. **Supervisor 的 worker 契约要具体**：输入是什么、输出格式是什么、不许碰什么。委派歧义的根因是任务描述写成了散文。
4. **Supervisor 层级不超过两层**，再深就归因不了。
5. **Swarm 必须设上限**：`max_turns`、handoff 次数、总 token 预算，三者任缺其一都可能烧穿。
6. **Swarm 必须配检查点**，否则多轮对话直接用错 agent。
7. **每个边界都打点**：谁交给了谁、传了什么、返回了什么、耗时多少。多智能体系统出问题时，日志是唯一的定位手段。

## 与其他笔记的分界

本笔记讲的是**拓扑**（多个 agent 怎么连）。另外两篇讲的是不同维度，别混：

- [Agent 范式：流水线 vs 模型原生](Agent_Paradigm_Pipeline_vs_ModelNative.md) —— 那里说的"流水线"是**决策权在代码还是权重**，本笔记的"Pipeline"是**阶段怎么排**。同名不同轴。
- [Loop Engineering 循环工程](Loop_Engineering.md) —— 单个 agent 的循环怎么设计（终止条件、预算、状态）。

## 参考资料

- [Anthropic · Building Effective Agents](https://www.anthropic.com/research/building-effective-agents) —— workflow 与 agent 的区分、prompt chaining、routing、parallelization、orchestrator-workers、evaluator-optimizer
- [Anthropic · How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system) —— supervisor 型系统的公开数据与失败复盘
- [Azure Architecture Center · AI Agent Orchestration Patterns](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/ai-agent-design-patterns) —— sequential / concurrent / group chat / handoff 的分类
- [OpenAI Agents SDK · Handoffs](https://openai.github.io/openai-agents-python/handoffs/) / [OpenAI Swarm（已归档）](https://github.com/openai/swarm) —— handoff 作为工具的实现
- [langgraph-swarm](https://github.com/langchain-ai/langgraph-swarm-py) / [langgraph-supervisor](https://github.com/langchain-ai/langgraph-supervisor) —— `create_swarm`、`create_handoff_tool`、`active_agent` 状态
- Cognition · Don't Build Multi-Agents —— 上下文共享与"动作隐含决策"的反面论证

*Last updated: 2026-12-03*
