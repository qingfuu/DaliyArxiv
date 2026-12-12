# cs.LG | Machine Learning | 2026-12-10

#arxiv #ComputerScience

**论文数**: 11

### [[20_Research/Papers/强化学习/Phycoder_Physical_Coding_Model_via_Efficient_Reinforcement_Learning_for_Generalizable_and_Native_Robot-Use|Phycoder: Physical Coding Model via Efficient Reinforcement Learning for Generalizable and Native Robot-Use]]

![[assets/2612.15470_figure.png|800]]

- **arXiv**: [2612.15470](https://arxiv.org/abs/2612.15470)
- **PDF**: https://arxiv.org/pdf/2612.15470
- **详细分析**: [[20_Research/Papers/强化学习/Phycoder_Physical_Coding_Model_via_Efficient_Reinforcement_Learning_for_Generalizable_and_Native_Robot-Use|Phycoder: Physical Coding Model via Efficient Reinforcement Learning for Generalizable and Native Robot-Use]]
- **作者**: Xvyuan Liu, Honglin Zhang, Zhiheng Zheng, Zhaolu Wang, Zhuohang Li, Jingbo Xu, Yuwei Du, Jianjie Fang, Xin Zhang, Rongze Tang, Wentao Jiang, Zinuo Zhang...
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 强化学习, 具身智能, 世界模型, 大模型
- **相关性评分**: 2.62（加权：具身智能 0.3，大模型 0.1，强化学习 0.96，世界模型 0.16，机器人 1.1）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《Phycoder: Physical Coding Model via Efficient Reinforcement Learning for Generalizable and Native Robot-Use》归入 机器人、强化学习、具身智能 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、强化学习、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：ERQA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Turning generalist vision-language models into native robot-use agents via online reinforcement learning promises to unify reasoning and physical control without demonstrations or bespoke action heads. Yet existing end-to-end RL pipelines concatenate every past frame and thought into one growing transcript, spending 33k H100 GPU-hours on LIBERO while hitting 256k context limits, whereas distillation pipelines rely on closed-source teachers and external 3D tools that sacrifice native reasoning. We trace this bottleneck to two root causes: conflating per-turn deliberation depth with cross-turn transcript length, and applying single-state text RL across branching physical trajectories. We present Phycoder, a physical coding model trained directly from binary simulation rewards via SPARK, our efficient robot-use RL framework. Inside a constant Markov state of live RGB views and verified physical receipts, Phycoder compiles scene understanding into executable 6-DoF motion chunks while preserving native &lt;think&gt;, optimized by SPARK through state-aligned credit assignment, balanced thought-action gradients, and frontier self-replay with zero demonstrations, zero 3D tools, and zero manual curricula. Trained from the Qwen3.8-27B base model across all 40 LIBERO tasks from Step 0, Phycoder surpasses PEAR at 75.0% versus 74.4% in 3.1k H100 GPU-hours, using over 10x less compute, 6.8x fewer interaction rounds, and zero context overflow. It further reaches 72.5% zero-shot on LIBERO-Plus, leading PEAR by 10.3 percentage points overall and doubling initial-state robustness to 80.0%.

</details>

---

### [[20_Research/Papers/具身智能/AGX_Cave_A_Physics-Based_Learning_Framework_for_Autonomous_Heavy_Machinery_and_Mobile_Robots|AGX Cave: A Physics-Based Learning Framework for Autonomous Heavy Machinery and Mobile Robots]]

![[assets/2612.15111_figure.jpg|800]]

- **arXiv**: [2612.15111](https://arxiv.org/abs/2612.15111)
- **PDF**: https://arxiv.org/pdf/2612.15111
- **详细分析**: [[20_Research/Papers/具身智能/AGX_Cave_A_Physics-Based_Learning_Framework_for_Autonomous_Heavy_Machinery_and_Mobile_Robots|AGX Cave: A Physics-Based Learning Framework for Autonomous Heavy Machinery and Mobile Robots]]
- **作者**: Karam Daaboul, Viktor Wiberg, Erik Wallin, Daniel Lindmark, Anna Johansson, Nikolaos Iakovidis, Gerhard Neumann, Martin Servin
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.3（加权：具身智能 1.2，机器人 1.1）
- **关联关键词**: Robotics, RL, Systems

#### 研究背景与动机

《AGX Cave: A Physics-Based Learning Framework for Autonomous Heavy Machinery and Mobile Robots》归入 具身智能、机器人 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；结果验证了方案可行性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robot learning for machines operating in complex physical environments requires simulation of coupled dynamics, contact, and material deformation. Integrating such models into learning environments, however, demands expertise in both computational physics and robotics. AGX Cave is a framework that connects physics-based simulation with configurable robot-learning environments. Built on AGX Dynamics and OpenPLX, it separates reusable physical models and robot assets from scene composition, task definitions, and learning workflows. The framework supports articulated machines interacting with objects and deformable terrain, as illustrated through RL and imitation learning in applications ranging from robotic manipulation and locomotion to forestry, space robotics, and excavation. In simulation, excavation experiments show how soil properties affect learned bucket-filling behaviour and rock-capturing success. For repeated truck loading, a high-level policy selects among independently trained RL policies to solve a long-horizon task in which each scoop reshapes the pile for the next. For humanoid locomotion, training on yielding ground produces a gait better adapted to changes in support as the foot deforms the ground. AGX Cave thus provides a common framework for investigating robot learning in settings where physical interactions are central to the task. AGX Cave is open source on GitHub: https://github.com/Algoryx/agxcave

</details>

---

### [[20_Research/Papers/强化学习/A_Structure-Aware_Gradient_Conflict_Mitigation_Framework_for_Parameter_Sharing_in_Multi-Agent_Reinforcement_Learning|A Structure-Aware Gradient Conflict Mitigation Framework for Parameter Sharing in Multi-Agent Reinforcement Learning]]

![[assets/2612.15094_figure.png|800]]

- **arXiv**: [2612.15094](https://arxiv.org/abs/2612.15094)
- **PDF**: https://arxiv.org/pdf/2612.15094
- **详细分析**: [[20_Research/Papers/强化学习/A_Structure-Aware_Gradient_Conflict_Mitigation_Framework_for_Parameter_Sharing_in_Multi-Agent_Reinforcement_Learning|A Structure-Aware Gradient Conflict Mitigation Framework for Parameter Sharing in Multi-Agent Reinforcement Learning]]
- **作者**: Qi Xiang, Mingsheng Fu, Liwei Huang, Naizhuo Zeng, Hong Qu
- **cs 子类**: cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型, 世界模型
- **相关性评分**: 1.52（加权：大模型 0.4，强化学习 0.96，世界模型 0.16）
- **关联关键词**: Agent, RL, Systems

#### 研究背景与动机

《A Structure-Aware Gradient Conflict Mitigation Framework for Parameter Sharing in Multi-Agent Reinforcement Learning》归入 强化学习、大模型、世界模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：AL-GCM-MARL, MARL, PS-MARL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Parameter sharing (PS) is widely used in multi-agent reinforcement learning (MARL). However, PS couples different agent-wise optimization processes by forcing heterogeneous gradients to update the same parameters, which can induce conflicting optimization interference and suboptimal learning. In this paper, we analyze gradient conflicts in MARL and reveal key structural patterns: conflicts are localized across layers and tensors, conflict-prone regions dynamically change during training, and full-network aggregation can obscure fine-grained interference. Motivated by these observations, we propose AL-GCM-MARL, a general structure-aware gradient conflict mitigation framework that exploits conflict structures through adaptive layer localization and tensor-level conflict resolution. The framework is compatible with different conflict resolution operators, and applicable to both value-decomposition and policy-gradient MARL methods. Extensive experiments demonstrate that AL-GCM-MARL consistently improves cooperative performance across diverse MARL backbones, while preserving PS parameter efficiency without additional agent-specific parameters.

</details>

---

### [[20_Research/Papers/强化学习/Aligning_Denoising_Generative_Models_with_Reinforcement_Learning_for_Structure-based_Drug_Design|Aligning Denoising Generative Models with Reinforcement Learning for Structure-based Drug Design]]

![[assets/2612.15018_figure.png|800]]

- **arXiv**: [2612.15018](https://arxiv.org/abs/2612.15018)
- **PDF**: https://arxiv.org/pdf/2612.15018
- **详细分析**: [[20_Research/Papers/强化学习/Aligning_Denoising_Generative_Models_with_Reinforcement_Learning_for_Structure-based_Drug_Design|Aligning Denoising Generative Models with Reinforcement Learning for Structure-based Drug Design]]
- **作者**: Yizhen Luo, Jiashuo Wang, Suyuan Zhao, Zaiqing Nie
- **cs 子类**: cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 世界模型
- **相关性评分**: 1.12（加权：强化学习 0.96，世界模型 0.16）
- **关联关键词**: RL

#### 研究背景与动机

《Aligning Denoising Generative Models with Reinforcement Learning for Structure-based Drug Design》归入 强化学习、世界模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Machine Learning 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：GFlowNet。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Denoising generative models have been proven effective in structure-based drug design (SBDD), yet aligning them with molecular properties via gradient guidance or direct preference optimization often suffers from biased value estimation, inefficient data utilization, and off-policy issues. In this paper, we introduce RL4SBDD, a reinforcement learning framework that provides theoretical unification of existing alignment methods and formalization of their limitations. To address these limitations, we propose RL4SBDD-M, comprising (1) a reward-conditioned policy to avoid value estimations and fully leverage training data, (2) iterative self-distillation to mitigate the off-policy problem, and (3) a sampling strategy with mixed guidance and noise reduction to improve generation quality and efficiency. Optimizing for both binding affinity and synthesizability, RL4SBDD-M achieves a state-of-the-art success rate of 58.1\% on the CrossDocked2020 benchmark. With oracle-guided evaluation, this rises to 93.0\% within 50 generations, demonstrating promising potential for real-world therapeutic discovery. Code is available at https://github.com/PharMolix/RL4SBDD.

</details>

---

### [[20_Research/Papers/强化学习/Olympus_A_Modular_Framework_for_Training_Deployment-Ready_Reinforcement_Learning-Based_Congestion_Control|Olympus: A Modular Framework for Training Deployment-Ready Reinforcement Learning-Based Congestion Control]]

![[assets/2612.14711_figure.png|800]]

- **arXiv**: [2612.14711](https://arxiv.org/abs/2612.14711)
- **PDF**: https://arxiv.org/pdf/2612.14711
- **详细分析**: [[20_Research/Papers/强化学习/Olympus_A_Modular_Framework_for_Training_Deployment-Ready_Reinforcement_Learning-Based_Congestion_Control|Olympus: A Modular Framework for Training Deployment-Ready Reinforcement Learning-Based Congestion Control]]
- **作者**: Mihai Mazilu, James Knowles, George Parisis
- **cs 子类**: cs.LG, cs.NI
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 世界模型, 大模型
- **相关性评分**: 1.22（加权：大模型 0.1，强化学习 0.96，世界模型 0.16）
- **关联关键词**: Agent, RL, ComputerVision

#### 研究背景与动机

《Olympus: A Modular Framework for Training Deployment-Ready Reinforcement Learning-Based Congestion Control》归入 强化学习、世界模型、大模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、世界模型、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：RayNet。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Reinforcement learning-based congestion control has attracted sustained attention as a promising approach to adapting sending behaviour to diverse and changing network conditions. However, existing schemes are often embedded in bespoke training and deployment pipelines, making them difficult to extend and their experimental evaluations difficult to reproduce or compare. We present Olympus, a modular framework that separates the environment, state representation, action space, reward function, and learner into interchangeable components. Olympus supports single-agent and multi-agent training, parallel experience collection, simulated and real transport stacks, including controlled emulation, under a common orchestration model. It also decouples policy execution from the traffic generator used during training, allowing learnt schemes to operate with unchanged client and server applications. Using Olympus, we implemented and successfully reproduced the behaviour of single-agent (Orca) and multi-agent (Astraea) schemes. To demonstrate Olympus' extendability, we also implemented a model based DreamerV3-based scheme, further demonstrating Olympus' flexibility and fidelity using heterogeneous experience mixing, continuous simulation-to-emulation refinement, continual adaptation after deployment, and evaluation with off-the-shelf video-streaming and file-transfer applications.

</details>

---

### [[20_Research/Papers/强化学习/Applying_Reinforcement_Learning_to_Fast_Matrix_Multiplication_via_Flip_Graphs|Applying Reinforcement Learning to Fast Matrix Multiplication via Flip Graphs]]

![[assets/2612.14593_first_page.png|800]]

- **arXiv**: [2612.14593](https://arxiv.org/abs/2612.14593)
- **PDF**: https://arxiv.org/pdf/2612.14593
- **详细分析**: [[20_Research/Papers/强化学习/Applying_Reinforcement_Learning_to_Fast_Matrix_Multiplication_via_Flip_Graphs|Applying Reinforcement Learning to Fast Matrix Multiplication via Flip Graphs]]
- **作者**: Haoshuo Fu, Masood S. Mortazavi
- **cs 子类**: cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 世界模型
- **相关性评分**: 1.12（加权：强化学习 0.96，世界模型 0.16）
- **关联关键词**: RL

#### 研究背景与动机

《Applying Reinforcement Learning to Fast Matrix Multiplication via Flip Graphs》归入 强化学习、世界模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；使用 Transformer/基础模型结构；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Beginning with Volker Strassen's discovery, which reduced the rank for $2 \times 2 \times 2$ matrix multiplication from $8$ to $7$, a variety of schemes have been developed and used to discover rank reductions -- some direct and some dependent on earlier reductions. The problem poses challenges related to the large exploration space and the plethora of symmetries involved. In the present work, we first review and advance a scheme for finding reductions by random walks on (term-rewriting) ``flip graphs''. Next, inspired by reinforcement learning ideas, we develop a model for inferring more effective tours of flip graphs. We train a decision transformer using successful and efficient random-walk sequences that reduce the $2 \times 2 \times 2$ multiplication rank from $8$ to $7$. We use the trained decision transformer to infer rank reductions in other small-format matrix multiplications such as $2 \times 3 \times 3$, $2 \times 3 \times 4$, and $3 \times 3 \times 3$. This transition proves that our model has generalization capabilities, and that our scheme can be an effective method for rank reduction in a range of formats. Furthermore, our model significantly decreases the number of steps required to arrive at reduced ranks.

</details>

---

### [[20_Research/Papers/具身智能/Adaptive_Sensing_for_Cooperative_Multi-Agent_Reinforcement_Learning|Adaptive Sensing for Cooperative Multi-Agent Reinforcement Learning]]

![[assets/2612.14359_figure.png|800]]

- **arXiv**: [2612.14359](https://arxiv.org/abs/2612.14359)
- **PDF**: https://arxiv.org/pdf/2612.14359
- **详细分析**: [[20_Research/Papers/具身智能/Adaptive_Sensing_for_Cooperative_Multi-Agent_Reinforcement_Learning|Adaptive Sensing for Cooperative Multi-Agent Reinforcement Learning]]
- **作者**: Sehyeok Kang, Se-Young Yun
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 具身智能, 大模型, 机器人, 世界模型
- **相关性评分**: 3.02（加权：具身智能 0.9，大模型 0.5，强化学习 0.96，世界模型 0.16，机器人 0.5）
- **关联关键词**: Agent, Robotics, EmbodiedAI

#### 研究背景与动机

《Adaptive Sensing for Cooperative Multi-Agent Reinforcement Learning》归入 强化学习、具身智能、大模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：ActiveVision-RL, MARL, SUGARL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

In many reinforcement learning settings, observations are treated as fixed inputs provided by the environment. However, embodied agents can often control how they acquire information, requiring them to determine both how to act and what to observe. This challenge becomes more pronounced in multi-agent systems, where agents must adapt their sensing decisions to local situations and roles while coordinating toward a shared objective. To formalize active sensing in such cooperative settings, we introduce Sensing Control for Optimized Perception and Execution in MARL (SCOPE), a cooperative multi-agent active sensing formulation in which each agent selects a task action that affects the environment and a sensing action that determines its subsequent observation. In environments formulated under SCOPE, sensing influences task performance only indirectly through future observations, making credit assignment for sensing decisions challenging. We therefore propose Counterfactual Adaptive Sensing Assignment (CASA), which separates task and sensing policies and introduces a sensing-specific critic. CASA assigns sensing-specific credit by counterfactually comparing the selected sensing mode with alternative modes under the same local context. Experiments on SCOPE-formulated variants of cooperative MARL benchmarks show that CASA consistently outperforms fixed, random, and learned sensing baselines. Additional analyses and real-robot experiments show that the sensing policy adapts to task contexts and agent roles, demonstrating successful sim-to-real transfer.

</details>

---

### [[20_Research/Papers/具身智能/Bind-and-Reconstruct_Post-Training_for_VLA_In-Context_Learning|Bind-and-Reconstruct Post-Training for VLA In-Context Learning]]

![[assets/2612.14355_figure.png|800]]

- **arXiv**: [2612.14355](https://arxiv.org/abs/2612.14355)
- **PDF**: https://arxiv.org/pdf/2612.14355
- **详细分析**: [[20_Research/Papers/具身智能/Bind-and-Reconstruct_Post-Training_for_VLA_In-Context_Learning|Bind-and-Reconstruct Post-Training for VLA In-Context Learning]]
- **作者**: Taewook Kang, Minjae Lee, Minjae Lee, Jonghyun Choi
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.2（加权：具身智能 1.8，大模型 0.1，机器人 0.3）
- **关联关键词**: Multimodal

#### 研究背景与动机

《Bind-and-Reconstruct Post-Training for VLA In-Context Learning》归入 具身智能、机器人、大模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：CoVer-VLA, RA-VLA, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-Language-Action (VLA) policies are fine-tuned to perform new tasks. However, fine-tuning for each newly encountered task incurs cumulative computational costs and task execution delays. Recent approaches thus enable In-Context Learning (ICL) in VLA policies through post-training, since pretrained VLA policies do not readily support ICL. Yet these approaches do not fully utilize demonstration information given as context, limiting task adaptation. To address this, we propose BRIDGE (Binding and Reconstruction for In-context Demonstration-Guided Execution), a post-training recipe that enhances the use of multimodal information in demonstrations by (1) binding action tokens to observation and instruction tokens within each demonstration to better capture their mappings and (2) reconstructing demonstration actions to encourage the use of demonstration information when predicting actions for the query. Experiments on multiple VLA backbones and benchmarks show that BRIDGE enables effective adaptation to new tasks, making use of multimodal information and outperforming state-of-the-art VLA ICL methods.

</details>

---

### [[20_Research/Papers/强化学习/CMA-MAPPO_Integrating_Covariance_Matrix_Adaptation_Evolution_Strategy_with_Multi-Agent_Proximal_Policy_Optimization_for_enhanced_exploration|CMA-MAPPO: Integrating Covariance Matrix Adaptation Evolution Strategy with Multi-Agent Proximal Policy Optimization for enhanced exploration in sparse-reward environments]]

![[assets/2612.14101_figure.png|800]]

- **arXiv**: [2612.14101](https://arxiv.org/abs/2612.14101)
- **PDF**: https://arxiv.org/pdf/2612.14101
- **详细分析**: [[20_Research/Papers/强化学习/CMA-MAPPO_Integrating_Covariance_Matrix_Adaptation_Evolution_Strategy_with_Multi-Agent_Proximal_Policy_Optimization_for_enhanced_exploration|CMA-MAPPO: Integrating Covariance Matrix Adaptation Evolution Strategy with Multi-Agent Proximal Policy Optimization for enhanced exploration in sparse-reward environments]]
- **作者**: Amir Hossein Khatami
- **cs 子类**: cs.LG, cs.NE
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型, 世界模型
- **相关性评分**: 1.52（加权：大模型 0.4，强化学习 0.96，世界模型 0.16）
- **关联关键词**: Agent, RL

#### 研究背景与动机

《CMA-MAPPO: Integrating Covariance Matrix Adaptation Evolution Strategy with Multi-Agent Proximal Policy Optimization for enhanced exploration in sparse-reward environments》归入 强化学习、大模型、世界模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：Evolutionary-RL, MARL, MERL, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

CMA-MAPPO combines multi-agent Proximal Policy Optimization (MAPPO) with the Covariance Matrix Adaptation Evolution Strategy (CMA-ES) to improve exploration in dynamic environments with sparse rewards. An inner PPO loop trains a shared policy with agent identity embeddings and local and joint-state critics under centralized training with decentralized execution. An outer CMA-ES loop periodically adapts the distribution of initial agent states. Training draws 70% of initial states from the default task distribution and 30% from the curriculum, while evaluation uses only the default distribution. We evaluate CMA-MAPPO on six dynamic optimization benchmarks in three dimensions, with additional experiments in up to 100 dimensions. We compare it with eight baselines: MAPPO, IPPO, MAPPO-RND, ALP-GMM, GoExplore-Restart, MERL, CMA-ES, and Differential Evolution. CMA-MAPPO achieves the best overall mean rank (1.000). A Friedman test finds differences among the algorithms ($p &lt; 0.001$), and comparisons on individual benchmarks show significant gains over evolutionary baselines.

</details>

---

### [[20_Research/Papers/具身智能/Ranking_Is_Not_Deciding_Anytime_Regret_Guarantees_for_Robot_Policy_Deployment|Ranking Is Not Deciding: Anytime Regret Guarantees for Robot Policy Deployment]]

![[assets/2612.13815_figure.png|800]]

- **arXiv**: [2612.13815](https://arxiv.org/abs/2612.13815)
- **PDF**: https://arxiv.org/pdf/2612.13815
- **详细分析**: [[20_Research/Papers/具身智能/Ranking_Is_Not_Deciding_Anytime_Regret_Guarantees_for_Robot_Policy_Deployment|Ranking Is Not Deciding: Anytime Regret Guarantees for Robot Policy Deployment]]
- **作者**: Hamed Khosravi, Ville Kuosmanen, Felix Widmaier, Xiaoming Huo
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.9（加权：具身智能 0.6，机器人 1.3）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《Ranking Is Not Deciding: Anytime Regret Guarantees for Robot Policy Deployment》归入 机器人、具身智能 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：ArmnetBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

A robotics team may have several trained policies for the same task but needs to choose one to deploy. Each policy controls the robot's actions, and choosing a poor one can lead to repeated failures. To compare them, the team can run each policy on a real robot, but these trials require robot and operator time. With limited trials, one policy may appear best even when another performs better. This raises a practical question: is there enough evidence to deploy the current choice, or should we spend more time testing? Simulation-based evaluation offers inexpensive policy estimates, but real-robot deployment still requires accounting for performance uncertainty. Sequential methods guide testing and stopping, but their estimates of the risk of a poor choice can be loose or unavailable before stopping. We seek to determine when there is enough evidence to confidently deploy a policy close to the best with minimal robot time. We introduce DRIVE (Deployment Regret Inference via Experiments), which gives a high-confidence bound on how much worse the chosen policy could perform than the best after every trial. The bound remains valid even if testing stops early. DRIVE can asymptotically minimize testing cost for a chosen performance gap. It also allows teams to start with a less strict performance requirement and tighten it as testing continues, with theoretical guarantees for both. Across all 12 ArmnetBench tasks, DRIVE selects the highest-ranked policy, yet the recorded trials certify a 10-percentage-point deployment guarantee on only one. DRIVE reduces testing time in replays of recorded trials and in simulated vision-language-action evaluations. In live SO-101 and TriFinger experiments, DRIVE adaptively selects robot trials and requires the fewest trials to certify deployment.

</details>

---

### [[20_Research/Papers/具身智能/Watch_Your_Step_Learning_Semantically-Guided_Locomotion_in_Cluttered_Environment|Watch Your Step: Learning Semantically-Guided Locomotion in Cluttered Environment]]

![[assets/2603.02657_figure.png|800]]

- **arXiv**: [2603.02657](https://arxiv.org/abs/2603.02657)
- **PDF**: https://arxiv.org/pdf/2603.02657
- **详细分析**: [[20_Research/Papers/具身智能/Watch_Your_Step_Learning_Semantically-Guided_Locomotion_in_Cluttered_Environment|Watch Your Step: Learning Semantically-Guided Locomotion in Cluttered Environment]]
- **作者**: Denan Liang, Yuan Zhu, Ruimeng Liu, Thien-Minh Nguyen, Shenghai Yuan, Lihua Xie
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 强化学习, 机器人, 世界模型
- **相关性评分**: 2.02（加权：具身智能 1.2，强化学习 0.36，世界模型 0.16，机器人 0.3）
- **关联关键词**: Robotics, EmbodiedAI, RL

#### 研究背景与动机

《Watch Your Step: Learning Semantically-Guided Locomotion in Cluttered Environment》归入 具身智能、强化学习、机器人 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、强化学习、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Although legged robots demonstrate impressive mobility on rough terrain, using them safely in cluttered environments remains a challenge. A key issue is their inability to avoid stepping on low-lying objects, such as high-cost small devices or cables on flat ground. This limitation arises from a disconnection between high-level semantic understanding and low-level control, combined with errors in elevation maps during real-world operation. To address this, we introduce SemLoco, a Reinforcement Learning (RL) framework designed to avoid obstacles precisely in densely cluttered environments. SemLoco uses a two-stage RL approach that combines both soft and hard constraints. It performs pixel-wise foothold safety inference, which enables more accurate foot placement. Additionally, SemLoco integrates semantic map, allowing it to assign traversability costs instead of relying only on geometric data. SemLoco greatly reduces collisions and improves safety around sensitive objects, enabling reliable navigation in situations where traditional controllers would likely cause damage. Experimental results further show that SemLoco can be effectively applied to more complex, unstructured real-world environments. A demo video can be view at https://youtu.be/FSq-RSmIxOM.

</details>

---
