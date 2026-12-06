# cs.LG | Machine Learning | 2026-12-04

#arxiv #ComputerScience

**论文数**: 7

### [[20_Research/Papers/强化学习/SuGA_Surgical_Gradient_Alignment_for_Multi-Task_Robot_Learning|SuGA: Surgical Gradient Alignment for Multi-Task Robot Learning]]

![[assets/2612.06289_figure.png|800]]

- **arXiv**: [2612.06289](https://arxiv.org/abs/2612.06289)
- **PDF**: https://arxiv.org/pdf/2612.06289
- **详细分析**: [[20_Research/Papers/强化学习/SuGA_Surgical_Gradient_Alignment_for_Multi-Task_Robot_Learning|SuGA: Surgical Gradient Alignment for Multi-Task Robot Learning]]
- **作者**: Aditya Dutt, Rong Xue, Benjamin J Kolligs, Junjie Ye, Yuliang Guo
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《SuGA: Surgical Gradient Alignment for Multi-Task Robot Learning》归入 机器人、具身智能 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：ABC-Sim。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robotic foundation models require post-training for contact-rich manipulation, ideally in one multi-task policy instead of per-task specialists. Yet simply pooling task data often collapses precision skills and leaves positive transfer unrealized. Analyzing how cross-task gradients interact during post-training reveals two properties. First, transfer flips sign across action-denoising noise levels: tasks that aid coarse motion at high noise can interfere with fine control at low noise. Second, transfer differs across vision, language, and action modules: tasks cooperating in one module can clash in another, while larger modules mask these local clashes in the whole-model gradient. Guided by these findings, we present SuGA (Surgical Gradient Alignment), an online post-training framework with zero inference overhead. On the forward pass, a constrained controller jointly schedules task probabilities and per-task noise distributions without degrading individual tasks. On the backward pass, module-wise gradient gating and task-routed LoRA damp conflicting trunk updates and isolate task-specific adaptations only where modules clash. Across $π_{0.5}$, ABC-DiT, and 5B XR-1, SuGA closes 51%-95% of the simulation specialist gap on conflicting skills and gains up to 12.8 points over joint fine-tuning under visual randomization with zero added parameters. On physical bimanual robots, SuGA raises success from 20.0% to 55.0% on $π_{0.5}$ and from 55.0% to 66.7% on XR-1, where it outperforms single-task specialists on every task.

</details>

---

### [[20_Research/Papers/具身智能/StyleWarp_Phase-Aligned_Gait_Models_for_Stylized,_Velocity-Controllable_Robot_Locomotion|StyleWarp: Phase-Aligned Gait Models for Stylized, Velocity-Controllable Robot Locomotion]]

![[assets/2612.06111_figure.png|800]]

- **arXiv**: [2612.06111](https://arxiv.org/abs/2612.06111)
- **PDF**: https://arxiv.org/pdf/2612.06111
- **详细分析**: [[20_Research/Papers/具身智能/StyleWarp_Phase-Aligned_Gait_Models_for_Stylized,_Velocity-Controllable_Robot_Locomotion|StyleWarp: Phase-Aligned Gait Models for Stylized, Velocity-Controllable Robot Locomotion]]
- **作者**: David Müller, Sammy Christen, Dario Mylonopoulos, Moritz Bächer
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 强化学习, 世界模型
- **相关性评分**: 3.82（加权：具身智能 1.8，强化学习 0.36，世界模型 0.16，机器人 1.5）
- **关联关键词**: Robotics, RL, Security

#### 研究背景与动机

《StyleWarp: Phase-Aligned Gait Models for Stylized, Velocity-Controllable Robot Locomotion》归入 具身智能、机器人、强化学习 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robotic characters require believable, stylized locomotion under precise velocity control. Their style is usually defined by animators, who can typically author only a few gait cycles per character, and these often differ in period, phase, and contact timing. Existing approaches struggle in this sparse setting: motion blending degrades when clips are misaligned, procedural gait generators are tailored to specific morphologies, and adversarial imitation learning suffers from style degradation under unseen velocity commands. We introduce StyleWarp, a two-stage framework that achieves fine-grained velocity control across diverse robot morphologies while preserving artistic style. First, an encoder-decoder gait model, trained jointly with a learned phase warp, aligns a sparse set of gait cycles and their contact timings to synthesize kinematic references across continuous velocity commands. Second, a reinforcement learning (RL) policy conditioned on the model's latent code learns to track these references in simulation. In simulated experiments with three morphologically diverse robots, our method produces more plausible references and more accurate velocity tracking than motion blending and adversarial imitation learning. We then demonstrate the resulting policies on all three robots in the real world. Finally, we show that our method enables stylized, velocity-controllable locomotion on a simulated humanoid from only a few gait cycles of the 100STYLE dataset.

</details>

---

### [[20_Research/Papers/强化学习/CARAT_Contrast-Aware_Token-Normalized_Rollout_Allocation_for_Efficient_Group-Relative_Policy_Optimization|CARAT: Contrast-Aware Token-Normalized Rollout Allocation for Efficient Group-Relative Policy Optimization]]

![[assets/2612.05757_figure.png|800]]

- **arXiv**: [2612.05757](https://arxiv.org/abs/2612.05757)
- **PDF**: https://arxiv.org/pdf/2612.05757
- **详细分析**: [[20_Research/Papers/强化学习/CARAT_Contrast-Aware_Token-Normalized_Rollout_Allocation_for_Efficient_Group-Relative_Policy_Optimization|CARAT: Contrast-Aware Token-Normalized Rollout Allocation for Efficient Group-Relative Policy Optimization]]
- **作者**: Caleb Nguyen, Meilin Chen, Nadia Kowalski, Arjun Subramanian
- **cs 子类**: cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 世界模型
- **相关性评分**: 1.32（加权：强化学习 1.16，世界模型 0.16）
- **关联关键词**: RL

#### 研究背景与动机

《CARAT: Contrast-Aware Token-Normalized Rollout Allocation for Efficient Group-Relative Policy Optimization》归入 强化学习、世界模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：FastRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Group Relative Policy Optimization (GRPO) drives modern reinforcement learning with verifiable rewards (RLVR), yet rollout generation dominates training compute while spending a large share of tokens on zero-gradient groups. Recent prompt selectors and adaptive rollout allocators reduce this waste by targeting non-degenerate prompts, but retain two structural mismatches: they price cost in rollouts rather than generated tokens---ignoring that failing reasoning traces are often $2\times$--$3\times$ longer than successful ones---and they treat group informativeness as a binary non-degeneracy event rather than a continuous gradient-contrast quantity. We introduce CARAT (Contrast-Aware Rollout Allocation per Token), a multi-wave rollout allocator built on within-group effective contrast $C(n,k)=k(n{-}k)/n$. We derive an exact closed-form Beta--Binomial decomposition of the expected marginal contrast gain into aleatoric frontier variance and an imbalance-rescue term, couple it with a concave signal-to-noise utility $U(C)=C/(C{+}τ)$ and a lightweight dual-head conjugate predictor of outcome probabilities and conditional success/failure lengths, and dispatch variable-size rollout waves by water-filling over marginal utility per expected token. We prove that token-weighted water-filling strictly dominates unit-cost allocators by an exact factor $1+CV_w^2(\sqrt{\ell})$, and introduce a wave-causal baseline that eliminates optional-stopping gradient bias. Across four backbones (1.5B--7B) and six math benchmarks, CARAT surpasses GRPO by $+5.0$ to $+6.1$ average points and outperforms the strongest 2026 baselines (VIGOR, DUET) by $+1.6$ to $+2.1$ points at matched compute while reaching GRPO's accuracy $2.4\times$--$3.0\times$ faster.

</details>

---

### [[20_Research/Papers/强化学习/QUEST_Q-Learning_for_Uncertainty-Guided_Efficient_Search_Teams|QUEST: Q-Learning for Uncertainty-Guided Efficient Search Teams]]

![[assets/2612.04948_figure.png|800]]

- **arXiv**: [2612.04948](https://arxiv.org/abs/2612.04948)
- **PDF**: https://arxiv.org/pdf/2612.04948
- **详细分析**: [[20_Research/Papers/强化学习/QUEST_Q-Learning_for_Uncertainty-Guided_Efficient_Search_Teams|QUEST: Q-Learning for Uncertainty-Guided Efficient Search Teams]]
- **作者**: Arsh Verma, Tejus Gupta, Jeff Schneider
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 机器人, 具身智能, 世界模型
- **相关性评分**: 2.12（加权：具身智能 0.3，强化学习 0.96，世界模型 0.16，机器人 0.7）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《QUEST: Q-Learning for Uncertainty-Guided Efficient Search Teams》归入 强化学习、机器人、具身智能 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；关注鲁棒性或泛化表现。 可见文本中出现的评测对象/数据集包括：MARL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robot teams searching large outdoor areas must make online decisions about where each robot should sense next, with the goal of locating all objects in as little time as possible. Searching efficiently requires the robots to spread across different regions and to weigh long-term benefit over immediate gain, for example clearing a small unsearched area nearby before departing for a distant part of the map. Each decision commits a robot to a multi-step route, and poor waypoint choices waste budget: a robot revisits ground that it or a teammate has already searched, or heads early for a remote region, spending travel on the way and leaving nearby gaps that cost a return trip and erode overall coverage. We present QUEST, a decentralized graph Q-learning framework in which each robot makes independent, asynchronous decisions based on the shared belief about the environment, its remaining budget, and information about its teammates' positions and chosen routes, if available. QUEST learns the long-term value of each waypoint choice with graph-attention Q-networks trained on a standard Bellman objective, and one interface serves single robots, homogeneous teams, and heterogeneous UAV-UGV teams. In simulation, our results show that its advantage over baselines grows as more robots contribute to searching the same unsearched ground. With four ground robots it reaches an F-score of 0.910, versus 0.875 for the strongest learned baseline over 1,000 episodes. This widening lead remains consistent across three independent training seeds and persists under communication outages and robot failures never seen in training. We further show that the same formulation supports a single heterogeneous policy that transfers to team compositions it never trained on, finding objects earlier with 10% less travel and 12% less redundant coverage.

</details>

---

### [[20_Research/Papers/机器人/An_Integrated_Framework_for_Robotic_Assembly_Sequence_Discovery_with_Gripper-Aware_Feasibility_and_Force-Guided_Execution|An Integrated Framework for Robotic Assembly Sequence Discovery with Gripper-Aware Feasibility and Force-Guided Execution]]

![[assets/2612.04597_figure.jpg|800]]

- **arXiv**: [2612.04597](https://arxiv.org/abs/2612.04597)
- **PDF**: https://arxiv.org/pdf/2612.04597
- **详细分析**: [[20_Research/Papers/机器人/An_Integrated_Framework_for_Robotic_Assembly_Sequence_Discovery_with_Gripper-Aware_Feasibility_and_Force-Guided_Execution|An Integrated Framework for Robotic Assembly Sequence Discovery with Gripper-Aware Feasibility and Force-Guided Execution]]
- **作者**: Anton Kim, Chang Shu, Aigerim Nurbayeva, Shinkyu Park
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.6（加权：具身智能 0.3，机器人 1.3）
- **关联关键词**: Agent, Robotics, Systems

#### 研究背景与动机

《An Integrated Framework for Robotic Assembly Sequence Discovery with Gripper-Aware Feasibility and Force-Guided Execution》归入 机器人、具身智能 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：结果验证了方案可行性；通过评测分析了方法表现；关注鲁棒性或泛化表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

We present an integrated framework for automated robotic assembly sequence planning of multi-part structures, combining graph-based planning, gripper-aware feasibility recovery, learned computational acceleration, and force-guided execution on a physical robot. The assembly problem is formulated as a search over a graph in which each node represents a structurally stable subassembly and each edge corresponds to a feasible assembly action, evaluated through a multi-level hierarchy that applies inexpensive stability and dislocation checks before high-fidelity physics simulation. When gripper geometry disconnects the assembly graph, we restore connectivity with a non-prehensile pushing skill and a sampling-based method for identifying grasp-to-push transitions. Since edges verified as feasible without considering gripper geometry typically remain feasible once it is included, we train a Graph Neural Network (GNN) on less expensive gripper-unaware labels to prioritize candidate assembly sequences, relying on downstream verification and grasp-to-push recovery for the exceptions. Within the full framework, this prioritization reduces pre-feasibility checking time by 89% across 24 assembly sets. The complete framework is validated on a physical UR10e platform, completing multi-part assemblies of up to 12 parts with force servoing for contact-force regulation.

</details>

---

### [[20_Research/Papers/强化学习/ShatterNet_Progress-Dependent_Parameter_Sharing_for_Multi-Agent_Reinforcement_Learning|ShatterNet: Progress-Dependent Parameter Sharing for Multi-Agent Reinforcement Learning]]

![[assets/2612.04531_figure.png|800]]

- **arXiv**: [2612.04531](https://arxiv.org/abs/2612.04531)
- **PDF**: https://arxiv.org/pdf/2612.04531
- **详细分析**: [[20_Research/Papers/强化学习/ShatterNet_Progress-Dependent_Parameter_Sharing_for_Multi-Agent_Reinforcement_Learning|ShatterNet: Progress-Dependent Parameter Sharing for Multi-Agent Reinforcement Learning]]
- **作者**: William Stone, Jayanth Mani, Leo Kozachkov
- **cs 子类**: cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型, 世界模型
- **相关性评分**: 1.52（加权：大模型 0.4，强化学习 0.96，世界模型 0.16）
- **关联关键词**: Agent, RL, Systems

#### 研究背景与动机

《ShatterNet: Progress-Dependent Parameter Sharing for Multi-Agent Reinforcement Learning》归入 强化学习、大模型、世界模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：HARL, MARL, ShatterNet。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Parameter sharing (PS) is widely used in multi-agent reinforcement learning (MARL) for its sample efficiency and stability, but a fully shared policy cannot express the per-agent specialization that the best joint behaviors require. Existing partial sharing schemes recover some specialization, but fix their sharing structure in advance, overlooking the temporal structure of the tradeoff: sharing pays off most early, when learning is volatile and non-stationarity most acute, while specialization matters most late, once a shared policy nears the limits of what it can learn. To capitalize upon this, we propose \shatternet, a progress-dependent PS strategy that starts fully shared and gradually shatters into independent per-agent networks. A convergence signal, derived from how quickly the shared network is still changing, decides when neurons may split into per-agent copies; a per-agent gradient-conflict signal decides which split first. Splits are permanent, so sharing decreases monotonically as training proceeds. Across a range of PS strategies on MaMuJoCo continuous control benchmarks, \shatternet matches or exceeds every baseline, with its clearest gains in environments of intermediate agent heterogeneity.

</details>

---

### [[20_Research/Papers/大模型/LOCAL_Local-Curvature_Advantage_Logit_Regression_for_Scalable_Policy_Optimization|LOCAL: Local-Curvature Advantage Logit Regression for Scalable Policy Optimization]]

![[assets/2612.04462_figure.png|800]]

- **arXiv**: [2612.04462](https://arxiv.org/abs/2612.04462)
- **PDF**: https://arxiv.org/pdf/2612.04462
- **详细分析**: [[20_Research/Papers/大模型/LOCAL_Local-Curvature_Advantage_Logit_Regression_for_Scalable_Policy_Optimization|LOCAL: Local-Curvature Advantage Logit Regression for Scalable Policy Optimization]]
- **作者**: Yingxiao Huo, Yihe Zhou, Adrian Mircea Nenu, Wendelin Böhmer, Mingfei Sun
- **cs 子类**: cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 世界模型, 大模型
- **相关性评分**: 1.42（加权：大模型 0.1，强化学习 1.16，世界模型 0.16）
- **关联关键词**: LLM, RL

#### 研究背景与动机

《LOCAL: Local-Curvature Advantage Logit Regression for Scalable Policy Optimization》归入 强化学习、世界模型、大模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架；围绕策略学习或控制策略展开；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、世界模型、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Policy optimization should account for how parameter updates change the policy distribution rather than their magnitude in parameter space. Natural policy gradient (NPG) and policy mirror descent (PMD) achieve this through parameter-space and state-wise curvature, respectively, and yield the same Boltzmann policy update for tabular softmax policies. This update determines the target logits only up to a state-dependent offset (SDO), since adding a common constant to all logits leaves the policy unchanged. While therefore negligible in the tabular setting, we show that the SDO becomes consequential under function approximation: fixing it during target fitting alters the curvature beyond the local Fisher geometry. We introduce LOCAL (Local-Curvature Advantage Logit Regression), which analytically profiles out the SDO and regresses only the policy-relevant relative logit changes. We show that the resulting objective preserves the local Fisher curvature in logit space and that its local linearization recovers NPG. We further derive a first-order implementation and a Top-$K$ approximation that makes the method practical for very large action spaces. LOCAL outperforms strong baselines on Atari and Procgen and performs comparably to PPO and GRPO in LLM post-training with RLHF and RLVR, showing that properly handling this seemingly redundant degree of freedom is important for policy learning with function approximation.

</details>

---
