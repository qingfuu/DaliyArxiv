# cs.CL | Computation and Language | 2026-12-16

#arxiv #ComputerScience

**论文数**: 3

### [[20_Research/Papers/大模型/More_Agents,_More_Echo_Why_LLM_Multi-Agent_Systems_Overlook_What_Only_One_Agent_Knows|More Agents, More Echo: Why LLM Multi-Agent Systems Overlook What Only One Agent Knows]]

![[assets/2612.24280_first_page.png|800]]

- **arXiv**: [2612.24280](https://arxiv.org/abs/2612.24280)
- **PDF**: https://arxiv.org/pdf/2612.24280
- **详细分析**: [[20_Research/Papers/大模型/More_Agents,_More_Echo_Why_LLM_Multi-Agent_Systems_Overlook_What_Only_One_Agent_Knows|More Agents, More Echo: Why LLM Multi-Agent Systems Overlook What Only One Agent Knows]]
- **作者**: Enhao Huang, Nanjun Zhou, Yiming Li, Mengze Hong, Benying Tan, Zhan Qin, Kui Ren
- **cs 子类**: cs.CL
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 1.35（加权：大模型 1.35）
- **关联关键词**: LLM, Agent, Systems

#### 研究背景与动机

《More Agents, More Echo: Why LLM Multi-Agent Systems Overlook What Only One Agent Knows》归入 大模型 方向。该论文围绕 Computation and Language 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；关注鲁棒性或泛化表现。 可见文本中出现的评测对象/数据集包括：HiddenBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

When the facts that favor the right answer are spread across agents while the facts they all share point elsewhere, LLM multi-agent systems follow the shared facts, and adding agents makes them worse. Social psychology knows this failure of human groups as the hidden-profile trap. Viewing the decision as truth discovery over the agents' messages, we trace the failure to echo, a dependence among sources that the system creates itself: agents spend their messages on what recipients already hold, and each added agent repeats every shared fact once more, so shared facts gain weight as the system grows; scripted confederates confirm that repeating shared facts lowers accuracy while repeating a hidden fact raises it. Existing remedies decide what to say from the sender's side, without seeing who holds what. We introduce a back-channel that makes holdings visible, so that each fact reaches the decision once: agents broadcast 8-byte fingerprints of their facts and relay only what some recipient lacks. It needs no training and plugs into any protocol, textual or latent. Across four models, it raises accuracy from 30.0% to 93.8% with Gemma, above all ten baselines, and from 20.7% to 96.6% with Qwen3.6-Plus, using fewer tokens; with 17 Gemma agents, it stays above 91% while the default falls to 10.2%. The trap and the remedy carry over to orchestrator-worker systems, latent communication and real web documents. Code and data are available at https://github.com/EonHao/AgentEcho.

</details>

---

### [[20_Research/Papers/大模型/PACE_Progress-Aware_Curriculum_from_Execution_Feedback_for_Agentic_Reinforcement_Learning|PACE: Progress-Aware Curriculum from Execution Feedback for Agentic Reinforcement Learning]]

![[assets/2612.23090_figure.png|800]]

- **arXiv**: [2612.23090](https://arxiv.org/abs/2612.23090)
- **PDF**: https://arxiv.org/pdf/2612.23090
- **详细分析**: [[20_Research/Papers/大模型/PACE_Progress-Aware_Curriculum_from_Execution_Feedback_for_Agentic_Reinforcement_Learning|PACE: Progress-Aware Curriculum from Execution Feedback for Agentic Reinforcement Learning]]
- **作者**: Hongyu Wang, Li Wang, Zhechen He, Haotian Zhou, Haoxuan Ma, Haoran Xu, Huiming Wang, Lei Lv, Feng Hong, Mengyu Zhou, Dexin Wang, Ruihui Li...
- **cs 子类**: cs.CL
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型
- **相关性评分**: 1.15（加权：大模型 0.35，强化学习 0.8）
- **关联关键词**: LLM, Agent, RL

#### 研究背景与动机

《PACE: Progress-Aware Curriculum from Execution Feedback for Agentic Reinforcement Learning》归入 强化学习、大模型 方向。该论文围绕 Computation and Language 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；结果验证了方案可行性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：ALFWorld, PivoARL, PivotRL, SkillRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Reinforcement learning for LLM agents is costly because trajectory collection requires repeated model generation and environment interaction. Partial rollouts from historical pre-error contexts avoid regenerating prefixes and concentrate exploration near failures, but their allocation must account for learning progress across failure modes and the changing relevance of historical contexts to the evolving policy. We propose PACE, a Progress-Aware Curriculum from Execution Feedback that combines hierarchical curriculum scheduling, skill-conditioned on-policy self-distillation, and error-incidence-weighted policy updates. PACE maintains a pool of pre-error contexts grouped by task type and diagnosed error type, then prioritizes categories with larger recent reductions in diagnosed error incidence. Within each selected category, it favors contexts with lower prefix policy drift, less recent reuse, and larger predictive entropy differences relative to the task's initial context. The current policy learns jointly from fresh partial and full-task rollouts using outcome advantages and skill-derived token-level advantages, with current category error incidence scaling their combination for local updates. Full-task rollouts preserve learning from initial states and continually refresh the error statistics and context pool. Experiments on ALFWorld, WebShop, and search-based question answering across two model sizes demonstrate the effectiveness of PACE.

</details>

---

### [[20_Research/Papers/大模型/Self-Evolving_LLM_Counseling_Agents_with_Auditable_Human-in-the-Loop_Control|Self-Evolving LLM Counseling Agents with Auditable Human-in-the-Loop Control]]

![[assets/2612.23032_first_page.png|800]]

- **arXiv**: [2612.23032](https://arxiv.org/abs/2612.23032)
- **PDF**: https://arxiv.org/pdf/2612.23032
- **详细分析**: [[20_Research/Papers/大模型/Self-Evolving_LLM_Counseling_Agents_with_Auditable_Human-in-the-Loop_Control|Self-Evolving LLM Counseling Agents with Auditable Human-in-the-Loop Control]]
- **作者**: Joongho Ahn, Moonsoo Kim
- **cs 子类**: cs.CL, cs.CY, cs.HC
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 1.15（加权：大模型 1.15）
- **关联关键词**: LLM, Agent

#### 研究背景与动机

《Self-Evolving LLM Counseling Agents with Auditable Human-in-the-Loop Control》归入 大模型 方向。该论文围绕 Computation and Language 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入智能体式建模或搜索；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Test-Set。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Large language model (LLM) agents in client-facing services should improve without regressing on what already works, yet frequent revisions and shifting evaluation criteria make changes hard to trace. This paper presents a controlled self-evolution loop for LLM counseling agents and applies it to five employment counselors of a Korean artificial intelligence (AI) service. In each cycle, an AI coding assistant drafts revised counselor instructions; simulated clients converse with baseline and revised versions; a blind LLM judge, supplemented by code checks in later runs, scores the dialogues; and the revision is promoted automatically only if it passes decision rules stated before each run. Changes were tested singly, combined, then bundled into redesigns. Human reviewers set the direction of revisions and read the dialogues, and release is reserved for management. Forty-two runs, with the main comparisons re-judged under one rubric by judges from two vendors, address four research questions. (1) Instruction form mattered: situational rule sentences reduced the failures they targeted, the same knowledge given as lists did not measurably change them, and restructuring mainly reduced input length. (2) Narrow rules removed or reduced specific risky behaviors, most clearly unanswered eligibility questions. (3) Human reading revealed an echo habit that the rubric itself had rewarded. (4) Within the loop, the gains depended on how rules were combined and on the judge. On ten held-out scenarios with a protocol fixed in advance, loop-selected versions outscored production versions in all three counselor-model and judge conditions. The results suggest that counseling agents can evolve largely automatically while remaining auditable and under human control, provided that promotions are required to hold across judges.

</details>

---
