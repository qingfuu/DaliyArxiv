# cs.LG | Machine Learning | 2026-12-07

#arxiv #ComputerScience

**论文数**: 8

### [[20_Research/Papers/大模型/One_Reeds--Shepp_Primitive_at_a_Time_Learning_Long-Horizon_Closed-Loop_Planning|One Reeds--Shepp Primitive at a Time: Learning Long-Horizon Closed-Loop Planning]]

![[assets/2612.07732_first_page.png|800]]

- **arXiv**: [2612.07732](https://arxiv.org/abs/2612.07732)
- **PDF**: https://arxiv.org/pdf/2612.07732
- **详细分析**: [[20_Research/Papers/大模型/One_Reeds--Shepp_Primitive_at_a_Time_Learning_Long-Horizon_Closed-Loop_Planning|One Reeds--Shepp Primitive at a Time: Learning Long-Horizon Closed-Loop Planning]]
- **作者**: Ibrahim Ibrahim, Wilm Decré
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 强化学习, 具身智能, 世界模型
- **相关性评分**: 1.32（加权：具身智能 0.3，强化学习 0.36，世界模型 0.16，机器人 0.5）
- **关联关键词**: Agent, Robotics, RL

#### 研究背景与动机

《One Reeds--Shepp Primitive at a Time: Learning Long-Horizon Closed-Loop Planning》归入 机器人、强化学习、具身智能 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、强化学习、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：MPNet。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

On a known occupancy map, a car-like robot must reach its goal without collision while respecting a minimum turning radius. Tight spaces demand fine control of straight lengths and turn angles in forward and reverse. We propose RS-MoE, a closed-loop policy that predicts one complete Reeds--Shepp primitive per decision, parameterized by maneuver type, direction, and magnitude. Each decoded primitive is kinematically admissible by construction, and geometric masking restricts selection to collision-free magnitudes. Coarse-to-fine bins let the policy assign probability over a broad range of straight lengths and turn angles at fine geometric resolution. The maneuver type routes magnitude prediction to the straight or shared-turn expert. The policy combines global guidance with local clearance. Both observations and actions are scaled by the minimum turning radius. Behavior cloning and dataset aggregation provide supervised training, followed by proximal policy optimization on the policy's own closed-loop rollouts. Across three independently trained policies, RS-MoE achieves 99.80% mean success on 9,218 held-out test scenarios with varying map dimensions and turning radii, compared with 81.37% for RRT* with a 10-second search budget. Mean success reaches 99.99% on a separate 50,000-scenario fixed-radius benchmark, compared with 92.44% for Hybrid A* with a 10-second search budget. Without retraining, the same policies transfer to map families absent from training and to worlds larger and grids finer than those used in training. These results support complete Reeds--Shepp primitives as an effective learned action representation for long-horizon closed-loop planning.

</details>

---

### [[20_Research/Papers/世界模型/ExAbs-JEPA_Learning_Execution-Aware_Abstractions_for_Hierarchical_World_Models|ExAbs-JEPA: Learning Execution-Aware Abstractions for Hierarchical World Models]]

![[assets/2612.07358_figure.png|800]]

- **arXiv**: [2612.07358](https://arxiv.org/abs/2612.07358)
- **PDF**: https://arxiv.org/pdf/2612.07358
- **详细分析**: [[20_Research/Papers/世界模型/ExAbs-JEPA_Learning_Execution-Aware_Abstractions_for_Hierarchical_World_Models|ExAbs-JEPA: Learning Execution-Aware Abstractions for Hierarchical World Models]]
- **作者**: Junhao Chen, Zhen Tian, Ling Chen, Liangjian Wen, Xia Hua, Richard Yu
- **cs 子类**: cs.LG
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 机器人, 强化学习
- **相关性评分**: 1.32（加权：强化学习 0.16，世界模型 0.96，机器人 0.2）
- **关联关键词**: Agent, Robotics

#### 研究背景与动机

《ExAbs-JEPA: Learning Execution-Aware Abstractions for Hierarchical World Models》归入 世界模型、机器人、强化学习 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；关注鲁棒性或泛化表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Hierarchical world models extend planning horizons by letting a high-level model propose waypoints for a short-horizon controller to reach. Their temporal abstractions, however, are typically learned from offline trajectories without regard to the controller that must realize them: a transition that is easy to predict may be infeasible for the controller within its budget, and similarity between full latent states can overlook the specific change a waypoint requests. In execution-aware abstraction learning (ExAbs), the controller shapes both what the hierarchy learns to request and how each request is pursued. Trained on closed-loop outcomes, an Achievability Model (AM) estimates the probability that the controller reaches a waypoint within budget. AM uses these estimates to select segment boundaries for high-level training and to score candidate waypoints during planning. Planner-Executor Transition Abstraction Learning (PETAL) distills the decisions of a frozen planner into compact, source-relative effect representations, so that local search can compare requested and predicted changes while retaining the waypoint anchor. Collecting AM labels with the PETAL-enabled controller ties the learned temporal units to the executor that carries them out. Across seven primary simulated tasks on four world-model backbones and three physical-robot tasks, ExAbs improves success over the hierarchical baseline without lengthening the local planning horizon. Success rises from 77.5% to 90.0% on hard Maze queries and from 0% to 21.7% on sequential Button-Window trials. In separate ablations, learned effects improve on the waypoint anchor alone, and training AM on the deployed controller's own outcomes improves success across all four settings tested.

</details>

---

### [[20_Research/Papers/大模型/Cooperative_agents_specialize_more_but_explore_less|Cooperative agents specialize more but explore less]]

![[assets/2612.07273_figure.png|800]]

- **arXiv**: [2612.07273](https://arxiv.org/abs/2612.07273)
- **PDF**: https://arxiv.org/pdf/2612.07273
- **详细分析**: [[20_Research/Papers/大模型/Cooperative_agents_specialize_more_but_explore_less|Cooperative agents specialize more but explore less]]
- **作者**: Bufan Gao, James Evans, Xuechunzi Bai
- **cs 子类**: cs.LG
- **归属领域**: 大模型
- **相关领域**: 大模型, 强化学习, 世界模型
- **相关性评分**: 1.42（加权：大模型 0.7，强化学习 0.56，世界模型 0.16）
- **关联关键词**: LLM, Agent, RL

#### 研究背景与动机

《Cooperative agents specialize more but explore less》归入 大模型、强化学习、世界模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架；引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型、强化学习、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Cooperation is essential for multi-agent systems to succeed. Prior work has focused on making agents more cooperative, but we argue that cooperation is only the beginning of the problem. We study deep reinforcement learning and large language model agents in sequential social dilemmas, where agents face a tension between producing immediate rewards and maintaining shared resources that sustain future production. We find cooperative agents specialize more but explore less, which can eventually undermine group performance. Otherwise identical agents who work to maximize collective rewards are more cooperative and achieve higher performance by self-organizing into maintenance or production roles. Once agents specialize, maintenance agents explore significantly less than production agents, and their search narrows further over time. They then fail to replenish sufficient resources, leaving production agents with fewer resources to use. Group performance can consequently decline by up to 93% long after cooperation has been established. These results identify a potential failure mode that can emerge after successful cooperation and highlight the importance of preserving exploration as agents specialize in multi-agent systems.

</details>

---

### [[20_Research/Papers/大模型/Critical_Batch_Size_for_LLM_Policy_Optimization|Critical Batch Size for LLM Policy Optimization]]

![[assets/2612.07110_figure.png|800]]

- **arXiv**: [2612.07110](https://arxiv.org/abs/2612.07110)
- **PDF**: https://arxiv.org/pdf/2612.07110
- **详细分析**: [[20_Research/Papers/大模型/Critical_Batch_Size_for_LLM_Policy_Optimization|Critical Batch Size for LLM Policy Optimization]]
- **作者**: Rachit Bansal, Clara Mohri, Natalie Abreu, David Alvarez-Melis, Sham Kakade
- **cs 子类**: cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型, 世界模型
- **相关性评分**: 1.52（加权：大模型 0.4，强化学习 0.96，世界模型 0.16）
- **关联关键词**: LLM, RL

#### 研究背景与动机

《Critical Batch Size for LLM Policy Optimization》归入 强化学习、大模型、世界模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Policy optimization has become the dominant post-training technique for large language models, but it is computationally expensive. In pretraining, the critical batch size (CBS) characterizes the limit of efficient batch scaling: below this scale, increasing the batch size yields approximately proportional reductions in the training steps needed to reach a target performance. However, CBS remains poorly understood in LLM policy optimization, where batch size depends on both the number of prompts and the number of generations per prompt, and the objective changes with the policy. We provide theoretical and empirical insights into the CBS for LLM policy optimization, specifically for on-policy GRPO. Our theoretical framework decomposes gradient noise into between-prompt and within-prompt components, suggesting that increasing the number of prompts reduces both sources of noise, whereas increasing the number of generations per prompt reduces only the latter. Empirically, we find that, as in pretraining, the number of training steps needed to reach a target performance scales approximately inversely with batch size below the CBS. Scaling prompts sustains this relationship to substantially larger batch sizes than scaling generations per prompt. We further characterize learning-rate scaling, how CBS evolves over training, the effects of advantage estimation noise and KL regularization.

</details>

---

### [[20_Research/Papers/强化学习/Thinking_Faster_Direct_Control_vs_Code_as_Policy_vs_PPO_in_Fast_Dynamics|Thinking Faster: Direct Control vs Code as Policy vs PPO in Fast Dynamics]]

![[assets/2612.06920_figure.png|800]]

- **arXiv**: [2612.06920](https://arxiv.org/abs/2612.06920)
- **PDF**: https://arxiv.org/pdf/2612.06920
- **详细分析**: [[20_Research/Papers/强化学习/Thinking_Faster_Direct_Control_vs_Code_as_Policy_vs_PPO_in_Fast_Dynamics|Thinking Faster: Direct Control vs Code as Policy vs PPO in Fast Dynamics]]
- **作者**: Sam Padilla
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.1（加权：具身智能 0.6，机器人 0.5）
- **关联关键词**: RL

#### 研究背景与动机

《Thinking Faster: Direct Control vs Code as Policy vs PPO in Fast Dynamics》归入 具身智能、机器人 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Two reasons are usually given for why large language models do not control machines at the motor command level. The first is speed. A fast machine needs a new command every few tens of milliseconds, and a frontier model takes seconds to minutes to produce one. The other is grounding. The model may not know the dynamics well enough to choose those commands, however long it thinks. We test them separately on bicycle riding, a clear case of fast control that depends on the dynamics. A simulated Unitree G1 humanoid rides through a slalom in three setups, from an e-bike it is bolted to, to a bike it sits on freely and has to pedal. In the first arm, direct control, frontier models choose joint targets at every step, while we freeze the simulation between steps to give them unlimited time to think. With time frozen, Claude Opus 5.5 finished 5 of 9 first-attempt rides, while Claude Fable 5.2 and GPT 6.2 Astra each finished 2 of their 3. With three seconds per step or in real time no ride finished. In the second arm, code as policy, the same models write a controller and practice it on full rides, within a fixed range of sideways shoves, backpacks and tyre grips. In the third, PPO trains a policy on the same range. Opus's controllers finished 122 of 126 held-out rides inside the practice range against 95 for PPO, and 67 against 55 beyond it. They pedal in full circles, while every PPO policy settled on ratcheting the cranks back and forth. We show that the clock, not missing knowledge, is what stops direct control on two of the three setups, and that writing and practicing code is a promising approach to supply what is still missing on the third, matching or beating PPO on every setup with under a thousandth of its experience. We contribute a design that changes only the clock, a like-for-like comparison with PPO on the same held-out rides, and the code, prompts and data behind every number.

</details>

---

### [[20_Research/Papers/强化学习/Reinforcement_Learning_Can_Prevent_Regime_Transitions_in_Idealized_Atmospheric_Models_Without_Forecasts_During_Control|Reinforcement Learning Can Prevent Regime Transitions in Idealized Atmospheric Models Without Forecasts During Control]]

![[assets/2612.06740_figure.png|800]]

- **arXiv**: [2612.06740](https://arxiv.org/abs/2612.06740)
- **PDF**: https://arxiv.org/pdf/2612.06740
- **详细分析**: [[20_Research/Papers/强化学习/Reinforcement_Learning_Can_Prevent_Regime_Transitions_in_Idealized_Atmospheric_Models_Without_Forecasts_During_Control|Reinforcement Learning Can Prevent Regime Transitions in Idealized Atmospheric Models Without Forecasts During Control]]
- **作者**: Pumeng Lyu, Nicholas Chin, James Franke, Dorian S. Abbot
- **cs 子类**: cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 世界模型
- **相关性评分**: 1.12（加权：强化学习 0.96，世界模型 0.16）
- **关联关键词**: RL, Systems

#### 研究背景与动机

《Reinforcement Learning Can Prevent Regime Transitions in Idealized Atmospheric Models Without Forecasts During Control》归入 强化学习、世界模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：围绕策略学习或控制策略展开；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Practical control of weather has long been a technological dream. Transitions between distinct dynamical regimes, common in atmospheric systems and often deadly importance to human society, represent an ideal target for prediction and control. Most current control methods are based on model predictive control (MPC). These methods optimize perturbations added to the system using forecast models at every control step. The computing time thus grows with control length and model complexity. An alternative is to apply reinforcement learning (RL) to instead learn, from the system directly or a model of it, a policy that maps input states to control actions. Once trained, the policy applies a control action directly without repeated optimization. Here we apply both control methods to the Lorenz-63 model and the stochastic Holton-Mass model of stratospheric dynamics. In the Lorenz-63 model we prevent transitions between lobes of the strange attractor and in the Holton-Mass model we prevent transitions between metastable states that crudely represents sudden stratospheric warming. With enough training, RL learns a policy that prevents all regime transitions with small perturbation actions at the scale of forecast uncertainty. MPC also prevents all transitions if its forecast horizon is long enough. During control, RL is about 80 times faster than MPC in Lorenz-63 and 760 times faster in Holton--Mass. Our results suggest that reinforcement learning can be a practical alternative to model predictive control when the simulation model is expensive to run and control is needed for a long time.

</details>

---

### [[20_Research/Papers/强化学习/Decentralized_Q-Learning_in_Markov_Potential_Games|Decentralized Q-Learning in Markov Potential Games]]

![[assets/2612.06568_first_page.png|800]]

- **arXiv**: [2612.06568](https://arxiv.org/abs/2612.06568)
- **PDF**: https://arxiv.org/pdf/2612.06568
- **详细分析**: [[20_Research/Papers/强化学习/Decentralized_Q-Learning_in_Markov_Potential_Games|Decentralized Q-Learning in Markov Potential Games]]
- **作者**: Onur Unlu, Eilyan Bitar, Francesca Parise
- **cs 子类**: cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 世界模型, 大模型
- **相关性评分**: 1.02（加权：大模型 0.1，强化学习 0.76，世界模型 0.16）
- **关联关键词**: Agent, RL

#### 研究背景与动机

《Decentralized Q-Learning in Markov Potential Games》归入 强化学习、世界模型、大模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、世界模型、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

We propose a fully decentralized $Q$-learning dynamic for infinite-horizon discounted Markov potential games in which agents observe the global state and their own realized payoffs, but do not know the reward functions, the transition probabilities, the potential function, or the policies and the actions of the other players. In the proposed dynamic, each player maintains a local estimate of its continuation payoff for each state and action and updates its policy through a smoothed best response. Importantly, the smoothing parameter is adjusted by using an online estimate of the aggregate discounted state-visitation mass across initial states, so that players explore more in rarely visited states while exploitation is encouraged in states that are frequently visited. We prove that the induced policy sequence converges almost surely to a set of approximate Nash equilibria of the Markov potential game, with an approximation guarantee that depends only on easily computable parameters. We illustrate the performance of the proposed learning dynamic via numerical experiments on a routing game and compare it with existing independent learning schemes based on persistent $θ$-greedy exploration.

</details>

---

### [[20_Research/Papers/大模型/Nacra_Toward_Large-Scale,_Open-Source_Infrastructure_for_Agent_Evaluation_and_RL_Environments|Nacra: Toward Large-Scale, Open-Source Infrastructure for Agent Evaluation and RL Environments]]

![[assets/2612.06559_first_page.png|800]]

- **arXiv**: [2612.06559](https://arxiv.org/abs/2612.06559)
- **PDF**: https://arxiv.org/pdf/2612.06559
- **详细分析**: [[20_Research/Papers/大模型/Nacra_Toward_Large-Scale,_Open-Source_Infrastructure_for_Agent_Evaluation_and_RL_Environments|Nacra: Toward Large-Scale, Open-Source Infrastructure for Agent Evaluation and RL Environments]]
- **作者**: Yuan Gao, Junnan Li, Yongzhe Kindred Yi, TianMing Sha, Yanchuan Tang, Anhao Li, Ziqi Liu, Zhaoting Sun, Zeren Yang
- **cs 子类**: cs.LG
- **归属领域**: 大模型
- **相关领域**: 大模型, 强化学习, 世界模型
- **相关性评分**: 1.12（加权：大模型 0.6，强化学习 0.36，世界模型 0.16）
- **关联关键词**: LLM, Agent, RL

#### 研究背景与动机

《Nacra: Toward Large-Scale, Open-Source Infrastructure for Agent Evaluation and RL Environments》归入 大模型、强化学习、世界模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型、强化学习、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Open-source infrastructure for model serving (vLLM, SGLang) and distributed reinforcement learning (verl, OpenRLHF, AReaL, slime) has matured rapidly, yet the layer that executes interactive agent environments at scale - scheduling trials across heterogeneous compute and sandboxes, separating infrastructure faults from model failures, versioning tasks, preventing credential leaks, and converting raw trajectories into queryable training data - remains ad hoc. We present Nacra, a lightweight, open-source (Apache 2.0) control plane that decouples large-scale agent evaluation and RL rollout generation from GPU inference and training. A single deterministic control-plane service backed by an append-only, hash-chained event log owns all run state, serving human operators (CLI/HTTP) and AI coding agents (MCP) under uniform server-enforced permissions and human-only approval gates. Nacra delegates placement, qualification, and reward-hacking audit rules to user-written CEL policies and MCP-connected LLM judges, guarantees that infrastructure faults, voided exploits, and stale runs never carry numeric rewards, tracks task edits at the subtree level to invalidate only affected evidence, and packs secret-scrubbed rollouts into seekable compressed archives with content-addressed deduplication and a rebuildable Parquet/DuckDB catalog. In sustained stress tests and security audits, Nacra sustains 344 trials/min on a single control-plane process, passes a 2,144-call authorization audit with zero mismatches, cuts rollout storage by 5.6x (and per-token logprobs by 16.4x), reaches a first passing trial in 15.4 s for new users, and ships native built-in adapters for Harbor, OpenEnv, and NeMo Gym.

</details>

---
