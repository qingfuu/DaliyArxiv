# cs.CL | Computation and Language | 2026-12-21

#arxiv #ComputerScience

**论文数**: 2

### [[20_Research/Papers/大模型/Credit-Guided_Scaffolding_for_Reinforcement_Learning_of_LLM_Reasoning|Credit-Guided Scaffolding for Reinforcement Learning of LLM Reasoning]]

![[assets/2612.30147_first_page.png|800]]

- **arXiv**: [2612.30147](https://arxiv.org/abs/2612.30147)
- **PDF**: https://arxiv.org/pdf/2612.30147
- **详细分析**: [[20_Research/Papers/大模型/Credit-Guided_Scaffolding_for_Reinforcement_Learning_of_LLM_Reasoning|Credit-Guided Scaffolding for Reinforcement Learning of LLM Reasoning]]
- **作者**: Guangming Lu, Huimin Han, Cong Feng, Mengyin Lu, Yu Sun
- **cs 子类**: cs.CL, cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型, 世界模型
- **相关性评分**: 1.57（加权：大模型 0.45，强化学习 0.96，世界模型 0.16）
- **关联关键词**: LLM, RL

#### 研究背景与动机

《Credit-Guided Scaffolding for Reinforcement Learning of LLM Reasoning》归入 强化学习、大模型、世界模型 方向。该论文围绕 Computation and Language 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Reinforcement learning with verifiable rewards (RLVR) has become the dominant paradigm for eliciting sophisticated reasoning in large language models, but it often suffers from low sample efficiency when the initial policy struggles to explore high-reward trajectories: on the hardest problems -- those where the base policy rarely produces a correct rollout -- few positive trajectories are sampled, on-policy updates have little successful behavior to amplify, and the student effectively stops improving on the problems that most require improvement. We address this sample-efficiency bottleneck through scaffolding: during training we transiently expose the student to a portion of a stronger teacher's correct reasoning, and gradually withdraw that scaffolding so that the final stage of training is plain RL under the verifiable reward alone. The scaffolding restores a learning signal on problems where the verifiable reward by itself provides little, while the fading schedule ensures the converged policy is still trained against the verifiable objective. We call this framework Credit-Guided Scaffolding (CGS). On a constructed strict-difficulty subset of MATH, CGS reaches 15.37% test-hard accuracy -- +12.2 pp over outcome-only GRPO (3.17%), and +1.2 pp over SFT followed by outcome GRPO (14.21%).

</details>

---

### [[20_Research/Papers/大模型/ForgeLM_a_solver-grounded_language_model_for_steel_frame_design|ForgeLM: a solver-grounded language model for steel frame design]]

![[assets/2612.29850_figure.png|800]]

- **arXiv**: [2612.29850](https://arxiv.org/abs/2612.29850)
- **PDF**: https://arxiv.org/pdf/2612.29850
- **详细分析**: [[20_Research/Papers/大模型/ForgeLM_a_solver-grounded_language_model_for_steel_frame_design|ForgeLM: a solver-grounded language model for steel frame design]]
- **作者**: Mingyu Li, Ruda Zhang
- **cs 子类**: cs.CL, cs.LG
- **归属领域**: 大模型
- **相关领域**: 大模型, 强化学习, 世界模型
- **相关性评分**: 1.37（加权：大模型 0.65，强化学习 0.36，世界模型 0.36）
- **关联关键词**: LLM, Agent, RL

#### 研究背景与动机

《ForgeLM: a solver-grounded language model for steel frame design》归入 大模型、强化学习、世界模型 方向。该论文围绕 Computation and Language 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型、强化学习、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Language-model design agents can return a structural design that fails the code check with no sign that it does. Borrowing the world-model idea from model-based reinforcement learning, we fine-tune an 8B language model on finite-element results to predict, before any analysis, whether a planar steel frame under one load combination passes the code check, which provisions it fails and which member governs. We test this checker in two roles on a benchmark of 479 problems over four design tasks, which will be released with the finite-element engine. As a reviewer of a general-purpose language model's designs, it raises the share delivered compliant on every task, by 12 to 28 percentage points. As the acceptance test of a search that removes steel without any solver result, it returns frames lighter than direct generation and nearer an optimiser reference weight, at some loss of compliance. The checker's predictions stay calibrated inside a measured range of the training distribution; beyond it, the checker still ranks designs but its predicted utilisations lose calibration. A learned code check can thus screen designs while they are formed, with the solver confirming the final design once.

</details>

---
