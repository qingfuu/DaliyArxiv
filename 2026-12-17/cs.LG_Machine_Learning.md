# cs.LG | Machine Learning | 2026-12-17

#arxiv #ComputerScience

**论文数**: 14

### [[20_Research/Papers/强化学习/Supercharging_Visual_Generation_Observations,_Insights,_and_Recipes_for_Scaling_Diffusion_Reinforcement_Learning|Supercharging Visual Generation: Observations, Insights, and Recipes for Scaling Diffusion Reinforcement Learning]]

![[assets/2612.26994_first_page.png|800]]

- **arXiv**: [2612.26994](https://arxiv.org/abs/2612.26994)
- **PDF**: https://arxiv.org/pdf/2612.26994
- **详细分析**: [[20_Research/Papers/强化学习/Supercharging_Visual_Generation_Observations,_Insights,_and_Recipes_for_Scaling_Diffusion_Reinforcement_Learning|Supercharging Visual Generation: Observations, Insights, and Recipes for Scaling Diffusion Reinforcement Learning]]
- **作者**: Zhenglin Wan, Jiayu Chen, Weijia Mao, Pengfei Zhou, Wangbo Zhao, Fangyuan Kong, Pengfei Wan, Kun Gai, Yang You
- **cs 子类**: cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 世界模型
- **相关性评分**: 1.32（加权：强化学习 1.16，世界模型 0.16）
- **关联关键词**: RL

#### 研究背景与动机

《Supercharging Visual Generation: Observations, Insights, and Recipes for Scaling Diffusion Reinforcement Learning》归入 强化学习、世界模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：围绕策略学习或控制策略展开；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Reinforcement learning (RL) is emerging as a powerful way to push visual generation beyond the capabilities acquired through pretraining. Yet scaling diffusion RL remains challenging: training can be prohibitively inefficient, highly sensitive to hyperparameters, or unexpectedly unstable. Despite rapid algorithmic progress, a fundamental understanding of what makes diffusion RL efficient, stable, and scalable remains largely underexplored. In this work, we firstly provide an overview of existing paradigms, and then take a unified view of diffusion RL through the lens of policy optimization in continuous time and space. Starting from a series of counterintuitive experimental observations, we develop a common mental model that reveals the underlying mechanisms, fundamental limitations, and design trade-offs of three major diffusion RL paradigms: reverse-process, forward-process, and mixed forward-reverse RL. Guided by these insights, we formalize Flow-GRPO-Fast and introduce DiffusionART-Flash, demonstrating how training on substantially fewer timesteps can improve efficiency without sacrificing generation quality. We further distill our findings into practical recipes for algorithm design, hyperparameter tuning, and large-scale post-training, including the training recipe for MiniMax-H3. We hope this work will lay the groundwork for a more principled approach to designing and scaling diffusion RL algorithms, advancing both research and industrial applications in visual generation and beyond.

</details>

---

### [[20_Research/Papers/强化学习/PAWM+_A_Policy-Agnostic_Plug-in_World_Model_for_Generalist_Production_Scheduling_via_Latent_Action_Imagination|PAWM+: A Policy-Agnostic Plug-in World Model for Generalist Production Scheduling via Latent Action Imagination]]

![[assets/2612.26977_figure.png|800]]

- **arXiv**: [2612.26977](https://arxiv.org/abs/2612.26977)
- **PDF**: https://arxiv.org/pdf/2612.26977
- **详细分析**: [[20_Research/Papers/强化学习/PAWM+_A_Policy-Agnostic_Plug-in_World_Model_for_Generalist_Production_Scheduling_via_Latent_Action_Imagination|PAWM+: A Policy-Agnostic Plug-in World Model for Generalist Production Scheduling via Latent Action Imagination]]
- **作者**: Ziyi Lu, Rongkai Wang, Litao Zhang, Ruxiang Li, Taihang Dong, Bin Qian, Zhezhuang Xu, Shibo He
- **cs 子类**: cs.LG
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 强化学习
- **相关性评分**: 1.12（加权：强化学习 0.16，世界模型 0.96）
- **关联关键词**: RL, WorldModel

#### 研究背景与动机

《PAWM+: A Policy-Agnostic Plug-in World Model for Generalist Production Scheduling via Latent Action Imagination》归入 世界模型、强化学习 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：DRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Neural approaches to shop scheduling, especially those handling multiple problem variants, are gaining increasing attention. However, existing methods are only general at the framework level: they still train a separate model for each problem type. To address this limitation, we propose PAWM+, a plug-and-play universal world model that solves a wide range of shop scheduling problems with a single set of trained weights. First, we build the first world model for shop scheduling: on top of an existing base policy, it imagines the consequences of candidate actions in a latent space and grounds them in the exact scheduling environment, coupling virtual prediction with real simulation; this lends the base policy foresight and lets PAWM+ slot in as a plug-in. Second, we design a generalized disjunctive graph that unifies the operations, machines, and constraints of all problem types, so that one set of weights processes any problem type and size. Third, we introduce a relative comparator that weighs each candidate against the base action in the imagined future, letting virtual foresight steer real execution: PAWM+ departs from the base policy only when the imagined outcome is better. Extensive experiments on JSSP, FJSP, FFSP, and PFSP show that a single PAWM+ model outperforms dispatching rules and state-of-the-art neural models designed for specific variants across problem types, scales, and distributions. Furthermore, as a plug-in, PAWM+ enhances diverse neural schedulers without additional policy training, underscoring its transferability across solver architectures.

</details>

---

### [[20_Research/Papers/强化学习/Knowing_Is_Not_Acting_When_Better_Representations_Fail_to_Improve_Robot_Control|Knowing Is Not Acting: When Better Representations Fail to Improve Robot Control]]

![[assets/2612.26909_first_page.png|800]]

- **arXiv**: [2612.26909](https://arxiv.org/abs/2612.26909)
- **PDF**: https://arxiv.org/pdf/2612.26909
- **详细分析**: [[20_Research/Papers/强化学习/Knowing_Is_Not_Acting_When_Better_Representations_Fail_to_Improve_Robot_Control|Knowing Is Not Acting: When Better Representations Fail to Improve Robot Control]]
- **作者**: Qihang Chen, Tengjie Li, Hongwei Lu, Shikui Tu
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《Knowing Is Not Acting: When Better Representations Fail to Improve Robot Control》归入 机器人、具身智能 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：OpenVLA, SpatialVLA, Track4World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

A robot policy can encode its arm pose more accurately yet fail more often when deployed from an unfamiliar starting configuration. We investigate this discrepancy in $π_{0.5}$ through paired closed-loop manipulation rollouts spanning auxiliary objectives, supervision interfaces, and adaptation regimes. Under low-rank adaptation, dense geometric supervision increases held-out arm-state probe $R^2$ from 0.698 to 0.727 and reduces position error from 8.21 to 7.58 cm, yet success across 372 perturbed initial states drops from 72.04% to 62.37%. A broader fixed-recipe screen of 14 learned feature sources and two controls shows that the largest closed-loop regressions concentrate under initial-state perturbations. Holding teacher identity fixed, replacing direct dense patch matching with area-pooled targets on training-only query tokens recovers 3.77 to 5.11 percentage points on perturbed starts across VGGT, DINOv3, and Track4World; for Track4World, however, losses across the remaining six perturbation categories outweigh that recovery. Furthermore, lower held-out flow-matching loss and smaller best-of-eight action error can favor weaker closed-loop controllers. Conversely, a three-seed comparison on CALVIN illustrates a boundary regime in which explicit auxiliary modules improve control, with gains already emerging on the first instructed subtask. Together, these findings show how the choice of readout, baseline comparator, and target deployment distribution can reverse the conclusions drawn from a representation-alignment study.

</details>

---

### [[20_Research/Papers/强化学习/Constrained_Multi-Agent_Reinforcement_Learning_for_Airborne_Separation_Assurance_in_Free_Flight|Constrained Multi-Agent Reinforcement Learning for Airborne Separation Assurance in Free Flight]]

![[assets/2612.26895_first_page.png|800]]

- **arXiv**: [2612.26895](https://arxiv.org/abs/2612.26895)
- **PDF**: https://arxiv.org/pdf/2612.26895
- **详细分析**: [[20_Research/Papers/强化学习/Constrained_Multi-Agent_Reinforcement_Learning_for_Airborne_Separation_Assurance_in_Free_Flight|Constrained Multi-Agent Reinforcement Learning for Airborne Separation Assurance in Free Flight]]
- **作者**: Arsyi Aziz, Jan Groot, Alex Zongo, Peng Wei
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型, 世界模型
- **相关性评分**: 1.52（加权：大模型 0.4，强化学习 0.96，世界模型 0.16）
- **关联关键词**: Agent, RL, Systems

#### 研究背景与动机

《Constrained Multi-Agent Reinforcement Learning for Airborne Separation Assurance in Free Flight》归入 强化学习、大模型、世界模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架；使用 Transformer/基础模型结构；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Dec-MARL, MARL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Free flight can support more flexible and efficient aircraft trajectories, but requires aircraft to maintain safe separation in dense and dynamic airborne traffic. This paper investigates whether multi-agent reinforcement learning (MARL) can learn such behavior across diverse multi-aircraft encounters. To this end, we develop an end-to-end constrained MARL framework for three-dimensional decentralized autonomous flight. We formulate separation assurance as a constrained Markov decision process (CMDP) with soft constraints and train the policy using PPO-Lagrangian. A cross-attention network parameterizes the policy to generate heading, speed, and altitude advisories in a continuous action space. To promote generalization, training scenarios were randomized across traffic patterns, aircraft initial conditions, and conflict geometries. The learned policies were evaluated both within the training distribution and on a separate suite of 84 evaluation episodes. Across these environments, the conflict-constrained policies achieved high flight-completion rates and relatively low conflict rates. On the evaluation suite, these policies achieved lower conflict rates and lower or comparable loss-of-separation rates than the geometric Modified Voltage Potential (MVP) method. However, MVP maintained greater separation during loss-of-separation events, with shallower incursions. These results indicate that MARL can learn effective free-flight behavior, although further improvement in separation robustness is necessary before safety-critical deployment.

</details>

---

### [[20_Research/Papers/强化学习/Context-conditioned_reinforcement_learning_for_greenhouse_climate_control_When_does_conditioning_on_physical_coefficients_help|Context-conditioned reinforcement learning for greenhouse climate control: When does conditioning on physical coefficients help?]]

![[assets/2612.26788_figure.png|800]]

- **arXiv**: [2612.26788](https://arxiv.org/abs/2612.26788)
- **PDF**: https://arxiv.org/pdf/2612.26788
- **详细分析**: [[20_Research/Papers/强化学习/Context-conditioned_reinforcement_learning_for_greenhouse_climate_control_When_does_conditioning_on_physical_coefficients_help|Context-conditioned reinforcement learning for greenhouse climate control: When does conditioning on physical coefficients help?]]
- **作者**: Gürkan Soykan, Önder Babur, Qingzhi Liu, Bedir Tekinerdogan
- **cs 子类**: cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 世界模型
- **相关性评分**: 1.32（加权：强化学习 1.16，世界模型 0.16）
- **关联关键词**: RL

#### 研究背景与动机

《Context-conditioned reinforcement learning for greenhouse climate control: When does conditioning on physical coefficients help?》归入 强化学习、世界模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现；关注鲁棒性或泛化表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Greenhouses differ in physical coefficients that are largely constant within a season, so a controller trained for one greenhouse faces different dynamics in another. Single-glass covers, for instance, can have two to three times the heat-transfer coefficient of double-glass covers. Reinforcement learning studies that vary these coefficients treat them as parametric uncertainty and mostly resample them at every step without supplying their values to the policy. It remains unclear for which coefficients a policy gains from receiving the value as context, and whether the gain depends on how the coefficient varies. In a simulated lettuce greenhouse, we ranked its seven greenhouse coefficients with a model-based screen before training soft actor-critic policies with or without each coefficient in their observation. Conditioning gave a detectable return gain only for the two coefficients ranked highest, the cover heat-transfer coefficient and the radiative heat load. The cover coefficient was fixed within a season or resampled at every step, and evaluation used held-out weather years. With the coefficient fixed within a season, conditioning raised profit by 0.47 EUR m$^{-2}$ per season, mainly through 8% lower heating cost. With per-step resampling, conditioning made no statistically significant difference to profit. An online estimate from routine measurements kept profit statistically equivalent to that with the true value, whereas a policy receiving six hours of observations did not. For a policy that transfers between greenhouses without retraining, these simulation results suggest selecting the coefficient before training from the greenhouse model and holding it fixed within each training season.

</details>

---

### [[20_Research/Papers/大模型/Silent_Failures_in_Tool-Using_LLM_Agents|Silent Failures in Tool-Using LLM Agents]]

![[assets/2612.26750_first_page.png|800]]

- **arXiv**: [2612.26750](https://arxiv.org/abs/2612.26750)
- **PDF**: https://arxiv.org/pdf/2612.26750
- **详细分析**: [[20_Research/Papers/大模型/Silent_Failures_in_Tool-Using_LLM_Agents|Silent Failures in Tool-Using LLM Agents]]
- **作者**: Adnan Malkani
- **cs 子类**: cs.LG
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 0.9（加权：大模型 0.9）
- **关联关键词**: LLM, Agent

#### 研究背景与动机

《Silent Failures in Tool-Using LLM Agents》归入 大模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Machine Learning 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：HotpotQA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Tool-using LLM agents often look reliable because their answers are fluent. I tested what they do when their search tool fails. Each of 150 HotpotQA questions was run under six conditions that differ only in what the tool returns, across eight model configurations (7,199 episodes). When the failure was visible, agents almost always stopped: only 1.2% answered after a tool error and 1.8% after an empty result. When the gold evidence was removed but the tool still returned normal-looking paragraphs (C1), they answered in 33.9% of episodes, and 78% of those answers were wrong by the primary EM/F1 label (61% by the lenient containment label). A larger model did not help: Qwen 3.5 showed no monotonic improvement from 2B to 9B. Thinking did: on Qwen 3.5 9B it cut C1 silent failures from 52.0% to 12.7%, and in an exploratory analysis the thinking model used its full 3-search budget in 96.9% of C1-C3 episodes, against 2.4% without thinking. Checking answers afterwards worked only in part. On the pre-registered set covering all six conditions, a different model caught more failures than the agent checking itself (43.4% vs. 38.5% recall, p &lt; 0.001), and with thinking on, Qwen's self-check caught only 8.5% of its failures, against 27.7% for the cross-check. A string-matching support check passed 42.0% of C1 silent failures because the answer appeared verbatim in a returned distractor. On C1-C3 silent failures alone (exploratory), self-checking and cross-checking did not differ significantly (67.7% vs. 70.9%, p = 0.170), and combining a rule check with a cross-check caught 84.7% of them while also flagging 15.0% of correct answers.

</details>

---

### [[20_Research/Papers/强化学习/Spectral_Distributional_Reinforcement_Learning_A_Statistical_Analysis|Spectral Distributional Reinforcement Learning: A Statistical Analysis]]

![[assets/2612.26577_first_page.png|800]]

- **arXiv**: [2612.26577](https://arxiv.org/abs/2612.26577)
- **PDF**: https://arxiv.org/pdf/2612.26577
- **详细分析**: [[20_Research/Papers/强化学习/Spectral_Distributional_Reinforcement_Learning_A_Statistical_Analysis|Spectral Distributional Reinforcement Learning: A Statistical Analysis]]
- **作者**: Zhongze Cai, Ziyi Wei, Huaiyang Zhong
- **cs 子类**: cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 世界模型
- **相关性评分**: 1.12（加权：强化学习 0.96，世界模型 0.16）
- **关联关键词**: RL

#### 研究背景与动机

《Spectral Distributional Reinforcement Learning: A Statistical Analysis》归入 强化学习、世界模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Spectral distributional reinforcement learning represents the distribution of discounted cumulative rewards (i.e., returns) at each state through its characteristic function. This representation simplifies the distributional Bellman equation. Despite its advantages, the statistical properties of spectral distributional reinforcement learning remain largely unexplored. This paper provides one of the first comprehensive statistical analyses of spectral distributional reinforcement learning. We establish the contraction properties of the Bellman operator under a class of weighted distances between characteristic functions. By representing return distributions as finite mixtures of reference distributions, we study how the choice of mixture components affects the approximation accuracy. For offline estimation, we derive finite-sample bounds that account for the errors due to distribution approximation, estimation of the underlying Markov decision process, and the use of a finite set of frequencies in place of integration over the entire frequency domain. For online estimation, we analyze spectral temporal-difference learning and show that the stochastic error decreases at a rate of $O(T^{-1/2})$ under both independent and trajectory sampling. Numerical experiments illustrate our theoretical findings and demonstrate the benefits of learning return distributions in the spectral domain.

</details>

---

### [[20_Research/Papers/强化学习/Anchored_Graph_Reinforcement_Learning_with_Optimization_Guidance_for_Real-Time_Airport_Ground_Service_Vehicle_Dispatching_under_Flight-Time_|Anchored Graph Reinforcement Learning with Optimization Guidance for Real-Time Airport Ground Service Vehicle Dispatching under Flight-Time Uncertainty]]

![[assets/2612.26519_figure.png|800]]

- **arXiv**: [2612.26519](https://arxiv.org/abs/2612.26519)
- **PDF**: https://arxiv.org/pdf/2612.26519
- **详细分析**: [[20_Research/Papers/强化学习/Anchored_Graph_Reinforcement_Learning_with_Optimization_Guidance_for_Real-Time_Airport_Ground_Service_Vehicle_Dispatching_under_Flight-Time_|Anchored Graph Reinforcement Learning with Optimization Guidance for Real-Time Airport Ground Service Vehicle Dispatching under Flight-Time Uncertainty]]
- **作者**: Xinyun Lao, Baichuan Mo, Zhuojian Zhang, Yu Shen, Yuchuan Du
- **cs 子类**: cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 世界模型
- **相关性评分**: 1.52（加权：强化学习 1.36，世界模型 0.16）
- **关联关键词**: RL, Systems

#### 研究背景与动机

《Anchored Graph Reinforcement Learning with Optimization Guidance for Real-Time Airport Ground Service Vehicle Dispatching under Flight-Time Uncertainty》归入 强化学习、世界模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；通过评测分析了方法表现；关注鲁棒性或泛化表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Uncertain flight timing and evolving fleet availability complicate online coordination of heterogeneous airport ground service vehicles. We develop a reinforcement learning framework that refines vehicle selection while preserving learned flight-choice probabilities. A frozen pretrained multilayer perceptron supplies these probabilities, and a bipartite graph attention network ranks feasible vehicles conditional on each candidate flight. During proximal policy optimization, bounded rolling-horizon mixed-integer optimization supplies assignment recommendations, and a reward based on schedule scenarios accounts for delay risk through a finite-scenario upper-tail mean. The deployed policy acts without the optimization expert. Simulations using data from Shanghai Pudong International Airport compare eight PPO configurations trained with four seeds and evaluated on 100 common randomized flight scenarios, together with deep Q-learning, three dispatching heuristics, and adapted GA-Improve and Neural-AGH benchmarks. All evaluated methods complete all required flight services on the tested scenarios. With a 15-min guidance horizon, the fully guided anchored policy reduces the vehicle task-count coefficient of variation (CV) by 34.5% relative to its guided pretrained anchor, with a mean change in daily schedule margin of +0.24 min. Its mean daily schedule margin is 1972.15 min, exceeding GA-Improve by 3.75% and Neural-AGH trained on this study's objective by 9.05%. The unanchored guided graph policy increases mean daily schedule margin by 4.86% and reduces vehicle task-count CV by 57.2% relative to deep Q-learning. These results support refining conditional vehicle selection to balance task allocation while retaining the timing buffer of a learned flight-choice policy.

</details>

---

### [[20_Research/Papers/世界模型/Characterizing_Responsiveness_in_Interactive_World_Model_Serving|Characterizing Responsiveness in Interactive World Model Serving]]

![[assets/2612.25931_figure.png|800]]

- **arXiv**: [2612.25931](https://arxiv.org/abs/2612.25931)
- **PDF**: https://arxiv.org/pdf/2612.25931
- **详细分析**: [[20_Research/Papers/世界模型/Characterizing_Responsiveness_in_Interactive_World_Model_Serving|Characterizing Responsiveness in Interactive World Model Serving]]
- **作者**: Jimin Lee, Sanghyeon Lee, Hongbeen Kim, Jaehyuk Huh
- **cs 子类**: cs.LG
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 机器人, 强化学习, 大模型
- **相关性评分**: 1.42（加权：大模型 0.1，强化学习 0.16，世界模型 0.96，机器人 0.2）
- **关联关键词**: Agent, Robotics, WorldModel

#### 研究背景与动机

《Characterizing Responsiveness in Interactive World Model Serving》归入 世界模型、机器人、强化学习 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：使用 Transformer/基础模型结构；引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：LingBot-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Interactive world models, which generate a world as video while a player or an agent acts in it, are moving into games, agent training, and robotics. Their serving is judged by throughput, which developers raise by adding GPUs per session. A session at the native frame rate of its video can still respond slowly, however, because the model applies a new action only at the boundary between the chunks that it generates. This paper characterizes the action-to-frame latency and throughput of four open models on NVIDIA H100 GPUs, from the kernels of one chunk to sessions driven by recorded user input. The chunk sets both metrics. A finer chunk shortens both the wait for a boundary and the render time, but lowers throughput, because its per-chunk overhead recurs more often. This trade-off matters because users change their actions faster than a released chunk size applies them. Added GPUs supply the throughput that a finer chunk spends, but they help different terms: a separate decoder GPU mainly removes decoding from the wait, whereas splitting the generative network also speeds up the render time. For a model that supports several chunk sizes, choosing the size together with the GPUs meets a latency target with fewer GPUs than keeping the released size.

</details>

---

### [[20_Research/Papers/世界模型/Emergent_Effective_Physics_Inside_Frozen_Neural_World_Models|Emergent Effective Physics Inside Frozen Neural World Models]]

![[assets/2612.25794_first_page.png|800]]

- **arXiv**: [2612.25794](https://arxiv.org/abs/2612.25794)
- **PDF**: https://arxiv.org/pdf/2612.25794
- **详细分析**: [[20_Research/Papers/世界模型/Emergent_Effective_Physics_Inside_Frozen_Neural_World_Models|Emergent Effective Physics Inside Frozen Neural World Models]]
- **作者**: Teng Cao, Yu Deng, Kristian Kersting
- **cs 子类**: cs.LG
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 强化学习
- **相关性评分**: 1.12（加权：强化学习 0.16，世界模型 0.96）
- **关联关键词**: WorldModel

#### 研究背景与动机

《Emergent Effective Physics Inside Frozen Neural World Models》归入 世界模型、强化学习 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Machine Learning 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

If an AI scientist lived inside a frozen world model, what physics would it discover---and could it tell when the simulator was lying? Across five recurrent, Transformer, and diffusion paradigms, we pair an exact Bayesian laboratory with blind scientists. We show that a world model's engineering choices silently become the laws of physics inside its simulated universe. First, finite memory sets a sharp precision floor, while stateless sliding windows carry evicted history through generated pixels---decoupling what is retained from what is usefully forecast. More subtly, imbalanced losses and unscaled diffusion breed silent calibration illusions that hold inside yet shatter in reality; balancing objectives or scaling the sampler rescues transfer whenever uncertainty is learned, whereas deterministic bias resists repair. Most fundamentally, global mixing leaks early signals outside the physical propagation cone that persist across $64\times$ more training data under matched compute. Sparse factorized conduits learn physical wave speed straight from pixels, suppress instantaneous shortcuts, and---under frozen gate swaps---causally rewrite the speed of light discovered by blind scientists.

</details>

---

### [[20_Research/Papers/具身智能/Reinforcement_Learning_for_Spatial_Decision_Making_Methodological_Gaps_in_GIScience_and_a_Research_Agenda|Reinforcement Learning for Spatial Decision Making: Methodological Gaps in GIScience and a Research Agenda]]

![[assets/2612.25789_figure.png|800]]

- **arXiv**: [2612.25789](https://arxiv.org/abs/2612.25789)
- **PDF**: https://arxiv.org/pdf/2612.25789
- **详细分析**: [[20_Research/Papers/具身智能/Reinforcement_Learning_for_Spatial_Decision_Making_Methodological_Gaps_in_GIScience_and_a_Research_Agenda|Reinforcement Learning for Spatial Decision Making: Methodological Gaps in GIScience and a Research Agenda]]
- **作者**: Ebenezer Afrifa-Yamoah, Stephen Bradshaw, Yaw Kwaafo Awuah-Mensah, Bright Wiredu Nuakoh, Wei Hong Tan, Wallelgn Melese Tema, Francky Fouedjio, Emet Arya
- **cs 子类**: cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 机器人, 世界模型, 大模型
- **相关性评分**: 1.42（加权：大模型 0.1，强化学习 0.96，世界模型 0.16，机器人 0.2）
- **关联关键词**: Agent, Robotics, EmbodiedAI

#### 研究背景与动机

《Reinforcement Learning for Spatial Decision Making: Methodological Gaps in GIScience and a Research Agenda》归入 强化学习、机器人、世界模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、机器人、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Reinforcement learning (RL) is increasingly used for spatial decision-making, including navigation, coordination, sensor placement, and resource allocation, but evaluation practices remain underdeveloped. This scoping review synthesises spatial RL research across computer science, robotics, ecology, conservation, water management, forestry, transportation, and GIScience within a common Markov decision process framework. We identify six methodological gaps: spatial state representation, reward specification, evaluation under geographic distribution shift, safety-aware deployment, cross-geography generalisation, and simulation-to-reality transfer. Four small, reproducible simulations (30 independent seeds each) illustrate these gaps; they are didactic and do not rank methods. In one, with the learning algorithm fixed, adding the other agent's position to the state increased two-agent success in a one-lane corridor from 0% to 97%; in another, policies that solved all training configurations of a moving-obstacle task failed partly or completely on held-out rows, depending on state representation. To address the gaps, we propose encoder benchmarks, reward-ablation reporting, a six-step held-out geography protocol, a practitioner flowchart, and a three-level safety maturity framework.

</details>

---

### [[20_Research/Papers/具身智能/Surviving_the_Delay_Cliff_in_Continuous_Control_RL_When_Smooth_Open-Loop_Smith_Prediction_Beats_Recurrent_Policies_and_Neural_Filtering|Surviving the Delay Cliff in Continuous Control RL: When Smooth Open-Loop Smith Prediction Beats Recurrent Policies and Neural Filtering]]

![[assets/2612.25689_first_page.png|800]]

- **arXiv**: [2612.25689](https://arxiv.org/abs/2612.25689)
- **PDF**: https://arxiv.org/pdf/2612.25689
- **详细分析**: [[20_Research/Papers/具身智能/Surviving_the_Delay_Cliff_in_Continuous_Control_RL_When_Smooth_Open-Loop_Smith_Prediction_Beats_Recurrent_Policies_and_Neural_Filtering|Surviving the Delay Cliff in Continuous Control RL: When Smooth Open-Loop Smith Prediction Beats Recurrent Policies and Neural Filtering]]
- **作者**: Manu Pareek, Arya Shah, Atul Purohit
- **cs 子类**: cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 强化学习, 机器人, 世界模型
- **相关性评分**: 1.42（加权：具身智能 0.6，强化学习 0.36，世界模型 0.16，机器人 0.3）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《Surviving the Delay Cliff in Continuous Control RL: When Smooth Open-Loop Smith Prediction Beats Recurrent Policies and Neural Filtering》归入 具身智能、强化学习、机器人 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、强化学习、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：Delayed-RL, Sim-to-Sim。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Continuous-control reinforcement learning policies trained without latency can lose most of their return when actions are delayed. Across five MuJoCo locomotion benchmarks, vanilla PPO loses 91% of its return under out-of-distribution delays of three to five steps. Recurrent and action-buffer baselines either generalize poorly to longer delays or sacrifice nominal return. Lightly regularized neural Smith prediction performs well under clean delays but is sensitive to observation noise. We compare open-loop prediction with learned innovation filtering using same-checkpoint and matched-regularization ablations across PPO, TD3, and zero-shot simulator transfer. At a four-step delay and Gaussian observation noise with standard deviation 0.05, matched-regularization open-loop prediction reaches a PPO-normalized interquartile mean return of 0.750, versus 0.380 for lightly regularized open loop. Regularizing policy actions along predictor residuals improves performance under a 25% gravity increase and under delay jitter, with a trade-off in nominal return. Learned filtering shows a narrower benefit: at noise standard deviation 0.10, it raises interquartile mean return from 0.719 to 0.724 on the same residual-coupled checkpoints (one-sided paired Wilcoxon p = 0.040). We derive a directional error-gain bound on action discrepancy and report a negative within-environment association between a rollout-based error-gain proxy and return. The results characterize when regularized open-loop prediction is sufficient and where filtering may help.

</details>

---

### [[20_Research/Papers/强化学习/Interpretable_Models_for_Reinforcement_Learning_in_Constrained_Control|Interpretable Models for Reinforcement Learning in Constrained Control]]

![[assets/2612.25553_figure.png|800]]

- **arXiv**: [2612.25553](https://arxiv.org/abs/2612.25553)
- **PDF**: https://arxiv.org/pdf/2612.25553
- **详细分析**: [[20_Research/Papers/强化学习/Interpretable_Models_for_Reinforcement_Learning_in_Constrained_Control|Interpretable Models for Reinforcement Learning in Constrained Control]]
- **作者**: Ning Ning
- **cs 子类**: cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 世界模型
- **相关性评分**: 1.52（加权：强化学习 0.96，世界模型 0.56）
- **关联关键词**: Agent, RL, WorldModel

#### 研究背景与动机

《Interpretable Models for Reinforcement Learning in Constrained Control》归入 强化学习、世界模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Model-based reinforcement learning for constrained control requires interpretable models of how actions and physical mechanisms determine state evolution. We study model-based reinforcement learning for systems with known convex state constraints, nonsmooth dissipative interactions, and actions held between observations. We make structural interpretability a primary modeling requirement: the dynamics distinguish applied forcing, stochastic disturbances, interior resistance, and boundary reactions. We introduce differential-form stochastic variational inequalities (SVIs) with nonsmooth interior interactions and convex state constraints as an interpretable dynamics framework for model-based reinforcement learning. A feedback policy selects the actions. We develop joint proximal SVI (Joint) and splitting SVI (Split) planners that turn this structure into held-action transition models and accumulated costs for feedback policy construction at prescribed observation times. A fixed-clock dynamic programming principle establishes policy construction in arbitrary finite dimension, and a conditional error bound relates model approximation to policy loss. A remapping identity identifies artificial covariance introduced by interpolation. Numerical experiments assess the computational usefulness of this interpretable model: in a strong-noise benchmark, Joint and Split construct policies 3.82 and 3.28 times faster than finite-volume dynamic programming while meeting a $\pm1\%$ mean-cost equivalence criterion at two rollout resolutions. Simulated control using an electromechanical positioning model calibrated from real data gives 2.38-2.97-fold speedups. The contribution is a physically interpretable transition model with practical planning methods.

</details>

---

### [[20_Research/Papers/强化学习/Learning_to_Coexist_Asymmetrically_Constrained_Multi-Agent_Reinforcement_Learning_for_Conflicting_Applications_in_Open_RAN|Learning to Coexist: Asymmetrically Constrained Multi-Agent Reinforcement Learning for Conflicting Applications in Open RAN]]

![[assets/2612.25260_figure.png|800]]

- **arXiv**: [2612.25260](https://arxiv.org/abs/2612.25260)
- **PDF**: https://arxiv.org/pdf/2612.25260
- **详细分析**: [[20_Research/Papers/强化学习/Learning_to_Coexist_Asymmetrically_Constrained_Multi-Agent_Reinforcement_Learning_for_Conflicting_Applications_in_Open_RAN|Learning to Coexist: Asymmetrically Constrained Multi-Agent Reinforcement Learning for Conflicting Applications in Open RAN]]
- **作者**: Yeonseo Jeong, Wonhyeok Ko, Songnam Hong
- **cs 子类**: cs.LG, cs.NI
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型, 世界模型
- **相关性评分**: 1.62（加权：大模型 0.5，强化学习 0.96，世界模型 0.16）
- **关联关键词**: Agent, RL, Systems

#### 研究背景与动机

《Learning to Coexist: Asymmetrically Constrained Multi-Agent Reinforcement Learning for Conflicting Applications in Open RAN》归入 强化学习、大模型、世界模型 方向。该论文围绕 Machine Learning 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：LyMARL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

In Open RAN, energy saving and load balancing operate as separate applications with different objectives and control time scales. Their actions are coupled through cell loads, so independently selected control decisions can conflict and de grade service. Our analysis shows that myopic control can cause persistent conflict even when service-feasible operation is possible, and that load observations alone are insufficient to predict the service impact of cell deactivation. To account for these interactions while preserving the applications' distinct objectives, we formulate coexistence as an asymmetrically constrained Markov game: load balancing penalizes service degradation in its reward, whereas energy saving minimizes energy consumption subject to a service constraint. We propose ACCORD, a decentralized multi-agent reinforcement learning method in which each application learns from measured network effects using its own observations and critics and acts at its respective control time scale, without exchanging control configurations. Simulations show that ACCORD achieves greater energy saving than rule-based and partially learned alternatives while satisfying the nominal service requirement, with performance comparable to a centralized controller. Energy-saving and load-balancing agents paired across separate training runs also achieve performance comparable to jointly trained pairs after recalibration and validation.

</details>

---
