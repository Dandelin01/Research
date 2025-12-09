# agent 自我优化

- [https://microsoft.github.io/Trace/](https://microsoft.github.io/Trace/)
- [https://github.com/EvoAgentX/EvoAgentX
- [https://arxiv.org/abs/2410.10762](https://github.com/EvoAgentX/EvoAgentX)
- https://arxiv.org/abs/2406.07496



**主要看了这几篇篇论文， Trace, EvoAgentX, AFlow， TextGrad**

**Trace** : 提出 **OPTO (Optimization with Trace Oracle)** 框架，将 Agent 优化建模为图优化问题。开发了 **OptoPrime** 优化器，利用 LLM 对 **“最小执行子图”** 进行一次性全局优化。

**EvoAgentX**: 主要是集成了各种算法， 创新点较少，提出了一个 **多智能体自动化生成与进化平台**。通过集成多种优化算法（如 TextGrad, AFlow），实现从 Prompt 到工作流结构的全方位进化。

**AFlow** : 提出将 Agent 工作流视为 **代码搜索空间**，利用 **MCTS (蒙特卡洛树搜索)** 算法，配合 LLM 扩展和经验反向传播，**从零自动生成**最优工作流结构。 将 MCTS 运用到 智能体构建中

**TextGrad** : 提出 **“文本梯度” (Textual Gradients)** 概念。将 AI 系统视为计算图，通过反向传播自然语言反馈，对每个组件（Prompt/变量）进行微调。相比于 trace ， 每个节点都需要迭代， 实验需要消耗更多的 API





# Trace

阅读完论文后的 ai 总结，下面的page中

[Trace: AI Agent 时代的端到端生成式优化](agent%20%E8%87%AA%E6%88%91%E4%BC%98%E5%8C%96/Trace%20AI%20Agent%20%E6%97%B6%E4%BB%A3%E7%9A%84%E7%AB%AF%E5%88%B0%E7%AB%AF%E7%94%9F%E6%88%90%E5%BC%8F%E4%BC%98%E5%8C%96%202c473b980244806a921add9822facc62.md)

文章提出理论框架

**OPTO (Optimization with Trace Oracle) ： 将 agent workflow  转换成计算图的形式**

### OPTO 三要素 (Θ, ω, 𝒯)

1. **Θ (Parameter Space)**：参数空间（Prompt, Code, Hyper-params）。
2. **ω (Context)**：优化目标/上下文（例如"修复 Bug"或"提高成功率"）。
3. **𝒯 (Trace Oracle)**：轨迹预言机。
    - **输入**：参数 θ。
    - **输出**：τ = (f, g)。
        - **f (Feedback)**：结果反馈。
        - **g (Graph)**：**执行轨迹图 (DAG)**，记录从输入到输出的完整路径。

建立框架之后， 就需要使用方向传播的形式， 更新框架中的参数

### Trace 框架

Trace 运行 **最小子图算法 (Minimal Subgraph Algorithm)**，从 Output 倒推，提取出连接“参数”和“输出”的因果链。

- **`node`**：包装数据（如 Prompt 字符串），将其注册为计算图节点。类似 PyTorch 的 `Tensor`。
- **`bundle`**：包装函数，将其注册为算子，并**自动追踪其执行**。类似 PyTorch 的 `Module`。

找到最小图， 然后把图中数据 以及算子提取出来

### **OptoPrime**

使用伪代码， 将最小化的图， 转发给 LLM ， 根据伪代码， 对整个工作流进行调整

工作原理 (ReAct + In-Context Learning)

1. **翻译 (Translate)**：将 Trace 传来的“最小子图”翻译成一份 **伪代码报告 (Pseudo-code Report)**。
2. **推理 (Reasoning)**：
    - Prompt 引导 LLM 分析：“根据反馈，输出 $z$ 需要变大。$z$ 是由 $y$ 计算来的，而 $y$ 受参数 $x$ 影响。为了让 $z$ 变大，我应该如何修改 $x$？”
3. **更新 (Update)**：LLM 生成具体的修改建议（重写代码或修改 Prompt），应用到 Python 对象上。
4. **记忆 (Memory)**：维护一个 History，记录“尝试过的参数 -> 得到的反馈”，避免重复错误。

相关文章对比

Trace:  这篇文章的思路， 是建模一个计算图，然后根据图中的变量， 重新更新 整个工作流

跟这篇文章思路差不多的， TextGrad 使用逐个节点进行优化的思路

| **特性维度** | **Trace (OptoPrime)** | **TextGrad** |
| --- | --- | --- |
| **核心理念** | **图级优化 (Graph-level)**：将整个执行轨迹视为一个计算图，利用“最小子图”进行一次性的全局优化。 | **节点级优化 (Node-level)**：将每个组件视为带有“梯度”的变量，通过反向传播“文本反馈”来逐个节点优化。 |
| **比喻** | 它是 **AutoDiff**，但更像是在做 **代码重构**。它捕捉的是**逻辑 (Logic)**。 | 它是 **反向传播 (Backprop)**，但用的是自然语言。它传播的是 **“文本梯度” (Feedback)**。 |
| **优化对象** | **异构参数**：Prompt、超参数（数字）、**Python 代码逻辑**。 | **文本变量**：主要是 Prompt 和文本输入/输出。 |
| **效率 (Speed)** | **高**：优化器 (OptoPrime) 看到的是整个子图，只需调用 **一次** LLM 就能提出修改建议。 | **低**：为了计算梯度，可能需要对反向传播路径上的**每个节点**都调用一次 LLM。 |
| **控制流支持** | **强**：原生支持 Python 的动态控制流（循环、分支），通过 `node` 和 `bundle` 自动捕获。 | **中**：更关注文本变量的流动，对复杂代码逻辑的直接优化能力较弱。 |
| **适用场景** | 复杂 Agent、**代码生成**、机器人控制、算法设计。 | Prompt 工程、RAG 优化、多步推理链调优。 |

调整 Agent 工作流：模块化 agent  workflow 

使用模块化的方式， 逐个进行调整

**Optimization by PROmpting (OPRO)** (DeepMind, 2024 ICLR)  黑盒模型， 对黑盒进行调参数

agent 架构自动化创建

**AFlow: Automating Agentic Workflow Generation** (2024/2025)
AutoPDL: Automatic Prompt Optimization for LLM Agents

# EvoAgent

内置集成三种优化算法： TextGrad、AFlow 和 MIPRO

- **Prompt 优化**：利用 **TextGrad**（基于文本梯度的反向传播）和 **MIPRO**（多阶段指令优化），自动修改 Prompt，让 Agent 更聪明。
- **架构搜索**：利用 **AFlow**，自动搜索最优的 Agent 组合方式（例如，是串行还是并行？是否需要一个 Manager Agent？）。

Related Works:

- 多智能体系统 (Multi-Agent Systems, MAS)
    - **CAMEL AI**、**CrewAI**、**LangGraph**
    - 需要手动 搭建  以及连接智能体架构
- 多智能体优化 (Multi-Agent Optimization)
    - Prompt 优化 ： **DSPy**, **TextGrad**
    - 拓扑结构优化： **DyLAN**, **Captain Agent**
    - 搜索与强化学习流派： **AutoFlow**, **GPTSwarm**, **ScoreFlow**
    - 联合优化流派 (Joint Optimization)： **ADAS**, **FlowReasoner**, **MaAS**

本文主要集成了  Multi-agents 构建  以及优化的整体工具链

**核心架构：五层模型** EvoAgentX 的架构像积木一样，分为五个核心层级：

**1. 基础组件层 (Basic Component Layer)**  

记录配置文件， 以及 API 接口相关数据

**2. 智能体层 (Agent Layer)** 这一层定义了什么是“Agent”。在 EvoAgentX 中，Agent 是由三个积木拼起来的： • **大脑 (LLM)**：负责推理和决策。 • **记忆 (Memory)**：负责存储上下文。 • **行动 (Actions)**：定义 Agent 能做什么（比如：搜索、写代码、总结）。 • **形式化定义**：*ai* = ⟨*LLM*, *Mem*, {*Acti*(*j*)}⟩。 • **意义**：这种模块化设计使得“进化”变得容易。因为进化本质上就是“替换积木”（比如把 GPT-3.5 换成 GPT-4，或者给它加一个“搜索”工具）。

**3. 工作流层 (Workflow Layer)** 这一层决定了 Agent 之间如何协作。它把单个 Agent 变成了团队。 • **核心概念**：工作流被建模为一个 **有向图 (Directed Graph) *W* = (*V*, *E*)**。 ◦ **节点 (*V*)**：代表一个任务（Task）。 ◦ **边 (*E*)**：代表任务之间的依赖关系（数据流向）。 • **两种模式**： ◦ **WorkFlowGraph (通用图)**：你可以手动设计复杂的逻辑（并行、条件分支）。 ◦ **SequentialWorkFlowGraph (顺序图)**：这是“自动化”的关键。系统可以根据任务描述，自动推断出 A -> B -> C 的线性流程，无需人工画图。

**4. 进化层 (Evolving Layer)**  最核心、最创新的部分。它集成了三个“优化器”来让系统自我进化：

 • **Agent Optimizer (智能体优化器)**：

 ◦ **目标**：让单个 Agent 变得更强。

 ◦ **算法**：使用 **TextGrad**（基于梯度的文本优化）和 **MIPRO**（多阶段指令优化）。 

◦ **操作**：它会自动修改 Agent 的 Prompt（比如让指令更清晰），或者调整工具配置。 

- **Workflow Optimizer (工作流优化器)**：
  
    ◦ **目标**：让团队协作更顺畅。
    
     ◦ **算法**：使用 **AFlow** 和 **SEW**。 ◦ **操作**：它会自动重构图结构。比如，发现任务太难，就在中间插入一个“Reviewer Agent”节点；或者发现两个任务没依赖，就改成并行执行。 
    

• **Memory Optimizer (记忆优化器)**： 

◦ **目标**：让 Agent 记性更好。 

◦ **状态**：目前还在开发中，旨在优化信息的留存和检索策略（RAG）。

**5. 评估层 (Evaluation Layer)**  进行 Task Evaluation , 对workflow 进行打分分析， 然后给进化层数据， 方便迭代更新



# AFlow

agent workflow 

作者将工作流 $W$ 定义为一系列由 **边 (Edges)** 连接的 **节点 (Nodes)**：$W = (\mathcal{N}, E)$。

- **节点 (Nodes, $\mathcal{N}$)**：每个节点代表一次 LLM 的调用（Action）。一个节点 $N_i$ 包含以下关键参数：
    - **Model ($M$)**：使用哪个模型（如 GPT-4, Claude）。
    - **Prompt ($P$)**：给模型的提示词。
    - **Temperature ($T$)**：随机性参数。
    - **Output Format ($F$)**：输出格式（JSON, XML 等）。
    - **代码抽象**：附录 A.2 展示了节点在代码层面的结构。
- **边 (Edges, $E$)**：定义了节点之间的执行顺序和逻辑关系。作者对比了三种表示边的方式：
    - **Graph (图)**：适合表示层级、顺序、并行，但难以表达复杂的条件逻辑（如 if-else）。
    - **Neural Network (神经网络)**：灵活但不可控。
    - **Code (代码)**：**这是作者的选择。** 代码可以表达顺序、条件分支、循环，具有最强的表达能力和控制力。

自动化工作流

给定一个任务 $T$ 和一个评估函数 $G$（比如准确率），优化的目标是找到一个工作流 $W^*$，使得 $G(W, T)$ 最大化。

$$W^* = \mathop{\arg\max}\limits_{W \in \mathcal{S}} G(W, T)$$

这里的搜索空间 $\mathcal{S}$ 非常巨大，包含了所有可能的节点参数组合（模型、Prompt 等）和所有可能的边结构（代码逻辑）。

本文使用**全代码**的方式， 表示出 agent 的计算图， 

**简化搜索空间 (引入 "Operators")**：
• 如果让算法从零开始写代码，难度太大（搜索空间无限）。
• 作者固定了模型 $M$、温度 $T$ 等参数，只搜索 **Prompt ($P$)** 和 **边 ($E$)**。
• **核心创新：引入 "Operators" (算子)**。
    ◦ 算子是预定义好的、通过验证有效的“节点组合积木”。
    ◦ 例如：**Ensemble (集成)**、**Review & Revise (审查与修正)**。


# AFlow：Agent 工作流

模型将 agent 定义成代码块的形式， 不用原先图的结构

---

![image.png](agent%20%E8%87%AA%E6%88%91%E4%BC%98%E5%8C%96/image.png)

![image.png](agent%20%E8%87%AA%E6%88%91%E4%BC%98%E5%8C%96/image%201.png)

使用  **Monte Carlo Tree Search MCTS 进行搜索**  (主要创新点)

找到最优的 workflow 

![image.png](agent%20%E8%87%AA%E6%88%91%E4%BC%98%E5%8C%96/image%202.png)

[https://blog.csdn.net/caozixuan98724/article/details/103213795](https://blog.csdn.net/caozixuan98724/article/details/103213795) 

算法的原理参考链接中的内容

这里使用的 Monte Carlo Tree Search 方法是在开放空间中进行的， 寻找最优的工作流的整个框架

论文中的有关代码

![image.png](agent%20%E8%87%AA%E6%88%91%E4%BC%98%E5%8C%96/image%203.png)

[Aflow 框架](agent%20%E8%87%AA%E6%88%91%E4%BC%98%E5%8C%96/Aflow%20%E6%A1%86%E6%9E%B6%202c473b980244804d985ce8e5bcc08d85.md)

在进行搜索的过程中， 使用 已经搭建好的 Operator 进行集成，

→ workflow 就不需要一步一步完成 代码的构建， 加快生成的速度