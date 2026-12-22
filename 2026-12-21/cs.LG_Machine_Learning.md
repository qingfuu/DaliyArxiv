# cs.LG | Machine Learning | 2026-12-21

#arxiv #ComputerScience

**论文数**: 8

### [[20_Research/Papers/强化学习/A_Multi-Compartment_Pickup_and_Delivery_Problem_Parallel_and_Reinforcement_Learning-Guided_ALNS_Approach|A Multi-Compartment Pickup and Delivery Problem: Parallel and Reinforcement Learning-Guided ALNS Approach]]

![[assets/2612.31324_first_page.png|800]]

- **arXiv**: [2612.31324](https://arxiv.org/abs/2612.31324)
- **PDF**: https://arxiv.org/pdf/2612.31324
- **详细分析**: [[20_Research/Papers/强化学习/A_Multi-Compartment_Pickup_and_Delivery_Problem_Parallel_and_Reinforcement_Learning-Guided_ALNS_Approach|A Multi-Compartment Pickup and Delivery Problem: Parallel and Reinforcement Learning-Guided ALNS Approach]]
- **作者**: Mikele Gajda, Bissan Ghaddar, Olivier Gallay
- **cs 子类**: cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 世界模型
- **相关性评分**: 1.32（加权：强化学习 1.16，世界模型 0.16）
- **关联关键词**: RL

#### 研究背景与动机

《A Multi-Compartment Pickup and Delivery Problem: Parallel and Reinforcement Learning-Guided ALNS Approach》归入 强化学习、世界模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：DRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

We introduce and investigate the Multi-Compartment Pickup and Delivery Problem with Time Windows and Alternative Destinations (MCPDP-TWAD). Inspired by omnichannel and multi-retail delivery systems, we consider a fleet of vehicles with compartmentalized capacity serving multiple customer orders simultaneously. Each order consists of products, possibly with different pickup locations, and potential delivery points with specific time windows. We formulate the problem as a Mixed Integer Linear Programming (MILP) model, derive valid inequalities and optimality-preserving reductions, and develop a Branch-and-Cut algorithm for exact solutions. To tackle real-world scale instances, we first develop a sequential Adaptive Large Neighborhood Search (sALNS) algorithm. To improve computational efficiency, we explore parallelization techniques, leading to a parallel ALNS variant (pALNS). We also investigate Deep Reinforcement Learning (DRL) to improve solution quality, resulting in a DRL Hyperheuristic (DRLH) tailored to our problem. Finally, combining the strengths of both extensions, we propose a modular metaheuristic framework (DRL-pALNS) that integrates parallelization and reinforcement learning capabilities, performing strongly on the largest and most difficult instances while offering potential for adaptation to other combinatorial optimization problems. We construct an extensive set of instances based on CVRPLIB and evaluate all heuristics under an equal-CPU-time budget (120 s per run) across 250 instances spanning five scale categories (a-e, up to 95 customers). Under equal CPU effort, DRL-pALNS reduces the mean objective relative to sALNS by 2.32% overall and by 4.11% on the largest category e, while delivering a 3.30x wall-clock speedup.

</details>

---

### [[20_Research/Papers/世界模型/Propagation-Aware_Roll-in_Training_for_Long-Horizon_World_Model_Prediction|Propagation-Aware Roll-in Training for Long-Horizon World Model Prediction]]

![[assets/2612.30937_first_page.png|800]]

- **arXiv**: [2612.30937](https://arxiv.org/abs/2612.30937)
- **PDF**: https://arxiv.org/pdf/2612.30937
- **详细分析**: [[20_Research/Papers/世界模型/Propagation-Aware_Roll-in_Training_for_Long-Horizon_World_Model_Prediction|Propagation-Aware Roll-in Training for Long-Horizon World Model Prediction]]
- **作者**: Yunxuan Fang, Zeshan Ma, Yangyang Zuo
- **cs 子类**: cs.LG
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 强化学习
- **相关性评分**: 1.12（加权：强化学习 0.16，世界模型 0.96）
- **关联关键词**: Agent, WorldModel

#### 研究背景与动机

《Propagation-Aware Roll-in Training for Long-Horizon World Model Prediction》归入 世界模型、强化学习 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

World models support planning and decision-making by predicting the future consequences of actions, yet their reliability over extended horizons depends on how errors evolve under recursive prediction. We investigate this process by separating newly introduced prediction errors from the propagation of existing errors and distinguishing physical perturbations from model-generated deviations. This analysis motivates propagation-aware roll-in training (PAT), which augments multi-step dynamics training with offline predictions from a frozen reference model, paired with the time-aligned continuation of their originating trajectories. PAT modifies the training input distribution while preserving the student architecture and inference cost. In eight paired HalfCheetah experiments, PAT reduces horizon-averaged propagation MSE in seven seeds, with a median relative reduction of 10.12% (95% bootstrap interval: 1.04--19.96%). Mean 50-step NRMSE decreases by 25.73%, with a paired interval spanning zero. State-swap experiments attribute the improvement in the examined divergence cases to the states visited before divergence, suggesting that training on prediction-induced deviations can improve long-horizon reliability through changes in the rollout distribution.

</details>

---

### [[20_Research/Papers/具身智能/One_Advantage,_Many_Denoising_Steps_Credit_Assignment_in_Flow-VLA_Reinforcement_Learning|One Advantage, Many Denoising Steps: Credit Assignment in Flow-VLA Reinforcement Learning]]

![[assets/2612.30083_figure.png|800]]

- **arXiv**: [2612.30083](https://arxiv.org/abs/2612.30083)
- **PDF**: https://arxiv.org/pdf/2612.30083
- **详细分析**: [[20_Research/Papers/具身智能/One_Advantage,_Many_Denoising_Steps_Credit_Assignment_in_Flow-VLA_Reinforcement_Learning|One Advantage, Many Denoising Steps: Credit Assignment in Flow-VLA Reinforcement Learning]]
- **作者**: Lang Qin, Jingwen Li, Xiang Wang, Juan Gabriel Kostelec, Christos Sourmpis, Axel Laborieux, Xiaowen Dong, Qinghai Guo
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 强化学习, 机器人, 世界模型
- **相关性评分**: 3.22（加权：具身智能 1.8，强化学习 0.96，世界模型 0.16，机器人 0.3）
- **关联关键词**: Multimodal, RL

#### 研究背景与动机

《One Advantage, Many Denoising Steps: Credit Assignment in Flow-VLA Reinforcement Learning》归入 具身智能、强化学习、机器人 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Machine Learning 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架；围绕策略学习或控制策略展开；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、强化学习、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：AcceRL, Flow-VLA, RL-VLA, StructRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Flow-based vision-language-action (VLA) policies generate each action chunk through several stochastic denoising steps, but reinforcement learning returns only one advantage per chunk. We study how to assign that advantage to the steps with Denoising-Aware Policy Credit (DAPC), in two variants. DAPC-Static applies a fixed schedule over the steps. DAPC-Learned derives credit from a critic on partially denoised actions, trained with a Bellman target along the denoising chain, an anchor and a monotone refinement term. We show that learned credit decomposes exactly into an analytic schedule plus two corrections, and that joint normalization lets even fixed weights change the sign of normalized credit. On $π_0$/LIBERO, Static outperforms single-step PPO with matched data arrival on Goal and Spatial, and leads it at all eight main checkpoints in each of two training runs. Learned stays at 98.2-99.0% over the last 100 updates on Object, where Static falls to 77.8%, and finishes best on LIBERO-Long (82.2% versus 74.6%). An Analytic ablation that keeps Learned's analytic schedule and drops its critic leads Learned on Goal and keeps most of its stability on Object (95.6% at update 400). Neither variant wins everywhere: a fixed schedule is already a strong baseline, and the benefit of learned corrections depends on the task and the budget.

</details>

---

### [[20_Research/Papers/具身智能/DiPA-WM_Diffusion_Policy_Adaptation_with_Continual_World_Modeling|DiPA-WM: Diffusion Policy Adaptation with Continual World Modeling]]

![[assets/2612.29789_figure.png|800]]

- **arXiv**: [2612.29789](https://arxiv.org/abs/2612.29789)
- **PDF**: https://arxiv.org/pdf/2612.29789
- **详细分析**: [[20_Research/Papers/具身智能/DiPA-WM_Diffusion_Policy_Adaptation_with_Continual_World_Modeling|DiPA-WM: Diffusion Policy Adaptation with Continual World Modeling]]
- **作者**: Imran Adham, Hang Wang, Boqi Zhao, Shatadal Mishra, Ahmadreza Moradipari, Nejib Ammar, Junshan Zhang
- **cs 子类**: cs.LG
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 强化学习, 世界模型, 机器人, 大模型
- **相关性评分**: 2.02（加权：具身智能 0.6，大模型 0.1，强化学习 0.56，世界模型 0.56，机器人 0.2）
- **关联关键词**: Agent, Robotics, RL

#### 研究背景与动机

《DiPA-WM: Diffusion Policy Adaptation with Continual World Modeling》归入 具身智能、强化学习、世界模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、强化学习、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：DSRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

World models enable sample-efficient policy learning by allowing agents to optimize action decisions through rollouts based on physical environment representation. In the offline-to-online reinforcement learning setting, the data distribution often shifts as the policy improves, requiring the world model to continuously adapt to on-policy data. In this work, we propose DiPA-WM (Diffusion Policy Adaptation with Continual World Modeling), which addresses this tension through a factorized two-stage design, outlined as follows. In Stage 1, the world model is pretrained on offline data and a 1-step Gaussian policy is learned over imagination; and the context encoder is frozen after Stage 1 training. In Stage 2, a diffusion policy is initialized via behavior cloning and then trained further over imagination while the adapter is updated on freshly collected on-policy data. The frozen context encoder provides stationary conditioning features, mitigating representation drift; the world model adapter enables continual adaptation of the world model dynamics to the evolving policy distribution. To address possible non-stationarity, we further develop a nested two-loop adaptation for the world model and diffusion policy, facilitated by periodic updates of context encoder on a larger timescale. DiPA-WM is modular and general: it consistently improves multiple diffusion policy optimization methods across continuous locomotion, robotic manipulation, and autonomous driving benchmarks, outperforming frozen-world-model and model-free baselines without modifying any core training objectives.

</details>

---

### [[20_Research/Papers/世界模型/A_JEPA_World_Model_at_Two_Bits_per_Weight_Leech_Lattice_Codes_Compound_Slower_and_Plan_Better_than_Scalar_GPTQ|A JEPA World Model at Two Bits per Weight: Leech Lattice Codes Compound Slower and Plan Better than Scalar GPTQ]]

![[assets/2612.29741_first_page.png|800]]

- **arXiv**: [2612.29741](https://arxiv.org/abs/2612.29741)
- **PDF**: https://arxiv.org/pdf/2612.29741
- **详细分析**: [[20_Research/Papers/世界模型/A_JEPA_World_Model_at_Two_Bits_per_Weight_Leech_Lattice_Codes_Compound_Slower_and_Plan_Better_than_Scalar_GPTQ|A JEPA World Model at Two Bits per Weight: Leech Lattice Codes Compound Slower and Plan Better than Scalar GPTQ]]
- **作者**: Pier-Jean Malandrino
- **cs 子类**: cs.LG
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 强化学习
- **相关性评分**: 1.12（加权：强化学习 0.16，世界模型 0.96）
- **关联关键词**: Agent, WorldModel

#### 研究背景与动机

《A JEPA World Model at Two Bits per Weight: Leech Lattice Codes Compound Slower and Plan Better than Scalar GPTQ》归入 世界模型、强化学习 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；使用 Transformer/基础模型结构；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

A world model that plans feeds its own predictions back into itself, so a quantization error made at one step is carried into the next. We quantize the 96 weight matrices of LeWM, an 18-million-parameter JEPA world model, to about 2 bits per weight with three codes of the same rate: scalar GPTQ, and two codes built on the Leech lattice. Before any correction, we estimate that the scalar error grows 1.57 times more than the Leech error over a 5-step rollout, once we adjust for the error on the first step (95% interval 1.22 to 2.09). A per-row scale correction trained on the rollout brings the two estimated growths together, though our preregistered test for that came back inconclusive. The difference in level remains. After the same correction, GPTQ leaves 2.9 times the added error and 2.4 times the drift of the Leech code Tetra at step 5. On the PushT planning task, over 500 episodes and three quantization seeds, Tetra succeeds 84.5% of the time after correction against 78.9% for GPTQ at the same rate, a gap of 5.7 points (2.7 to 8.7). Full precision succeeds 85.8%. Everything runs on one laptop, and each experiment was preregistered and timestamped before it was measured.

</details>

---

### [[20_Research/Papers/强化学习/Action-coordinate_world_models_for_precise_control_from_offline_data|Action-coordinate world models for precise control from offline data]]

![[assets/2612.29612_figure.png|800]]

- **arXiv**: [2612.29612](https://arxiv.org/abs/2612.29612)
- **PDF**: https://arxiv.org/pdf/2612.29612
- **详细分析**: [[20_Research/Papers/强化学习/Action-coordinate_world_models_for_precise_control_from_offline_data|Action-coordinate world models for precise control from offline data]]
- **作者**: Tobias Schmähling, Edgar Wolf, Tobias Windisch
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 强化学习
- **相关性评分**: 1.32（加权：强化学习 0.16，世界模型 1.16）
- **关联关键词**: RL, WorldModel

#### 研究背景与动机

《Action-coordinate world models for precise control from offline data》归入 世界模型、强化学习 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

World models are trained to predict and then used to plan. Where the task demands precision, the two objectives come apart: a model that fits its observations can still leave the planner without a route to the target. We study tasks in which objects have to be placed precisely to maximize a signal, although their positions are never observed directly and a context both displaces them and distorts every movement. For them, we introduce action-coordinates, latent representations in which actions act linearly and the target sits at the origin, and build a world model architecture on top of them that moves structure from the planner into the representation. Our theory gives conditions under which action-coordinates exist, the structure they impose, and when they can be learned from high-dimensional observations, together with a closed-form policy and conditions under which it is optimal. On challenging benchmarks of high-fidelity, visually observed tasks, action-coordinate world models outperform planner-based and gradient-based world models and confirm the assumptions of our theory.

</details>

---

### [[20_Research/Papers/世界模型/Post-training_World_Models_for_Control|Post-training World Models for Control]]

![[assets/2612.29520_first_page.png|800]]

- **arXiv**: [2612.29520](https://arxiv.org/abs/2612.29520)
- **PDF**: https://arxiv.org/pdf/2612.29520
- **详细分析**: [[20_Research/Papers/世界模型/Post-training_World_Models_for_Control|Post-training World Models for Control]]
- **作者**: Francesco Capuano, Tanish Baranwal, James Harvey, Alex Goldie, Uljad Berdica, Lucas Maes, Bidipta Sarkar, Mattie Fellows, Ingmar Posner, Joao F Henriques, Jakob N Foerster
- **cs 子类**: cs.LG
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 强化学习
- **相关性评分**: 1.12（加权：强化学习 0.16，世界模型 0.96）
- **关联关键词**: Agent

#### 研究背景与动机

《Post-training World Models for Control》归入 世界模型、强化学习 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Machine Learning 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

The premise of Joint Embedding Predictive Architecture World Models (JEPA WMs) is to enable planning by predicting dynamics in latent space. Yet JEPA WMs are never trained for planning itself, so prior works focusing on downstream performance rely on hand-engineered modifications deemed useful for control, such as using expert demonstrations, auxiliary loss terms, or more sophisticated planners. In contrast, we present a recipe to directly train WMs for planning: first, learn environmental dynamics from offline data via a standard JEPA objective; then, post-train for downstream performance using zeroth-order optimization. On new, challenging control tasks, post-training raises the average success rate across four simulated environments from 67\% to 88\% under the reference planning budget, and from 28\% to 55\% under \(30\times\) more restricted planning. In both settings, post-trained WMs outperform many methods that rely on hand-engineered heuristics: a Bitter Lesson for training world models for control.

</details>

---

### [[20_Research/Papers/强化学习/Reinforcement_Learning_for_Adaptive_Dispatch_Timing_and_Order_Consolidation_in_Drone_Delivery_Fleets|Reinforcement Learning for Adaptive Dispatch Timing and Order Consolidation in Drone Delivery Fleets]]

![[assets/2612.29461_figure.png|800]]

- **arXiv**: [2612.29461](https://arxiv.org/abs/2612.29461)
- **PDF**: https://arxiv.org/pdf/2612.29461
- **详细分析**: [[20_Research/Papers/强化学习/Reinforcement_Learning_for_Adaptive_Dispatch_Timing_and_Order_Consolidation_in_Drone_Delivery_Fleets|Reinforcement Learning for Adaptive Dispatch Timing and Order Consolidation in Drone Delivery Fleets]]
- **作者**: Ibrahim Althamary, Yunes Alqudsi, Talal Alkharobi, Gamil Ahmed
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 强化学习, 具身智能, 世界模型
- **相关性评分**: 2.32（加权：具身智能 0.3，强化学习 0.76，世界模型 0.16，机器人 1.1）
- **关联关键词**: RL

#### 研究背景与动机

《Reinforcement Learning for Adaptive Dispatch Timing and Order Consolidation in Drone Delivery Fleets》归入 机器人、强化学习、具身智能 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；围绕策略学习或控制策略展开；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、强化学习、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Immediate dispatch can shorten delivery times but limit opportunities to consolidate orders. We model dispatch as a partially observed, event-driven semi-Markov decision process. For each available drone, a hierarchical attention policy chooses whether to wait or dispatch and then selects a wait duration or a feasible trip. A safeguard disables waiting if a trip is feasible and either the backlog is large or deadline slack is low. During training, we replay all allowed actions at each sampled decision using identical future orders. We simulated 4 DJI Matrice 600 Pro drones in three districts of Dammam, Saudi Arabia. We calibrated the energy model to two published hover durations and derived 8 weather classes from airport observations. Episode cost combines energy use, delivery time, lateness, and unfinished orders. Across 300 paired test episodes per arrival rate and 5 training seeds, mean cost was 0.026 to 0.125 lower for the learned policy than for 5-minute batching and two tuned rules. All nine comparisons favored the learned policy under the Bonferroni-adjusted decision rule. All methods delivered every order in the core tests. At 0.5 orders/min, the learned policy used 5.2 Wh more per order than the threshold rule but reduced mean delivery time by 4.4 min. Removing the option to wait increased cost most at this rate. At 1.5 orders/min, we detected no cost difference when we removed that option. Rolling OR-Tools used less energy per order than the learned policy but had a higher mean episode cost at each core rate.

</details>

---
