# cs.AI | Artificial Intelligence | 2026-12-03

#arxiv #ComputerScience

**论文数**: 24

### [[20_Research/Papers/机器人/AfterMath_Predicting_3D_World_Motion_from_Human_and_Robot_Actions|AfterMath: Predicting 3D World Motion from Human and Robot Actions]]

![[assets/2612.04328_figure.png|800]]

- **arXiv**: [2612.04328](https://arxiv.org/abs/2612.04328)
- **PDF**: https://arxiv.org/pdf/2612.04328
- **详细分析**: [[20_Research/Papers/机器人/AfterMath_Predicting_3D_World_Motion_from_Human_and_Robot_Actions|AfterMath: Predicting 3D World Motion from Human and Robot Actions]]
- **作者**: Suyu Ye, Yash Jangir, Tianmin Shu, Homanga Bharadhwaj
- **cs 子类**: cs.AI, cs.CV, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: Robotics, ComputerVision

#### 研究背景与动机

《AfterMath: Predicting 3D World Motion from Human and Robot Actions》归入 机器人、具身智能 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：PointWorld。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Anticipating how the world will respond to our actions is a central aspect of physical intelligence. We study this problem through action-conditioned 3D point trajectory prediction: given an initial image, its 3D pointmap, and a sequence of intended human or robot motions, we predict how points in the scene will move. We present AfterMath, which repurposes a pretrained video diffusion backbone to forecast these trajectories in a single forward pass, without iterative denoising. On a single RTX PRO 6000 Blackwell, AfterMath forecasts 21 future frames in one second, with peak GPU memory usage of 8.7 GB. We represent actions through the 3D surface geometry of human hands and robot arms, providing a common geometric input across embodiments. To predict the motion of objects over time, we jointly predict point displacement, velocity, and acceleration, with motion-aware supervision and consistency constraints among these predictions. We evaluate this formulation on human interaction videos and demonstrations from five robot embodiments. On out-of-distribution human evaluations, AfterMath improves dynamics quality (DQS) by 53.3% over state-of-the-art methods. It also reaches comparable dynamics quality with 4.6x fewer training epochs on the human benchmark. Finally, we translate human gestures performed without an object into predicted object trajectories that guide robot execution across five real-world manipulation tasks.

</details>

---

### [[20_Research/Papers/具身智能/Actor-Critic_Neural_Control_Barrier_Functions_for_Metric_Temporal_Logic_Tasks|Actor-Critic Neural Control Barrier Functions for Metric Temporal Logic Tasks]]

![[assets/2612.04327_figure.png|800]]

- **arXiv**: [2612.04327](https://arxiv.org/abs/2612.04327)
- **PDF**: https://arxiv.org/pdf/2612.04327
- **详细分析**: [[20_Research/Papers/具身智能/Actor-Critic_Neural_Control_Barrier_Functions_for_Metric_Temporal_Logic_Tasks|Actor-Critic Neural Control Barrier Functions for Metric Temporal Logic Tasks]]
- **作者**: Shubham Sanjeev Kolhe, Jie Fu
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 机器人, 具身智能
- **相关性评分**: 1.6（加权：具身智能 0.3，强化学习 0.8，机器人 0.5）
- **关联关键词**: Robotics, EmbodiedAI, RL

#### 研究背景与动机

《Actor-Critic Neural Control Barrier Functions for Metric Temporal Logic Tasks》归入 强化学习、机器人、具身智能 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Recent works have developed control barrier function (CBF) based methods for enforcing safety and temporal constraints in robotic systems. However, synthesizing feedback controllers for nonlinear systems under metric temporal logic specifications remains challenging, due to the stringent timing requirements in metric temporal logic. The problem is especially difficult when both the controller and the certificate for satisfying the formula must be learned from data. In this paper, we propose an Actor-Critic Neural Control Barrier Function (AC-CBF) framework for jointly learning feedback policies and neural CBF certificates that satisfy a subclass of metric temporal logic tasks. We focus on specifications involving the bounded Until operator, where state constraints must be maintained until performance conditions are achieved before a prescribed deadlines, for example, the system must stay in region A during time until region B is reached within a specific time frame. By leveraging the recursive property of the Until operator, we propose a new learning algorithm for a neural barrier critic using a Bellman-style target induced by the logical semantics of the specification. The actor is then optimized to satisfy a discrete-time control barrier condition through the learned critic. We then extend the learning framework to disjunction of metric temporal logic formulas with bounded until operators. Simulation results on holonomic and non-holonomic robotic navigation tasks show that the learned policies satisfy time-constrained goal-reaching objectives while avoiding obstacles. We further visualize the learned barrier functions to illustrate the time-dependent reachability structure captured by the critic.

</details>

---

### [[20_Research/Papers/大模型/From_Solving_Ability_to_Solvability_A_Two-Stage_Verifiable_Reward-based_Policy_Optimization_Framework_for_Math_Word_Problem_Generation|From Solving Ability to Solvability: A Two-Stage Verifiable Reward-based Policy Optimization Framework for Math Word Problem Generation]]

![[assets/2612.03981_figure.png|800]]

- **arXiv**: [2612.03981](https://arxiv.org/abs/2612.03981)
- **PDF**: https://arxiv.org/pdf/2612.03981
- **详细分析**: [[20_Research/Papers/大模型/From_Solving_Ability_to_Solvability_A_Two-Stage_Verifiable_Reward-based_Policy_Optimization_Framework_for_Math_Word_Problem_Generation|From Solving Ability to Solvability: A Two-Stage Verifiable Reward-based Policy Optimization Framework for Math Word Problem Generation]]
- **作者**: Zhuoxuan Jiang, Jing Chen, Tianyang Zhang, Wen Si, Shaohua Zhang
- **cs 子类**: cs.AI, cs.LG
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 世界模型, 大模型
- **相关性评分**: 1.42（加权：大模型 0.1，强化学习 1.16，世界模型 0.16）
- **关联关键词**: LLM, RL

#### 研究背景与动机

《From Solving Ability to Solvability: A Two-Stage Verifiable Reward-based Policy Optimization Framework for Math Word Problem Generation》归入 强化学习、世界模型、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、世界模型、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：GeneratorQA, SolverQA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Automatically generating reliable math word problems (MWPs) is both important and challenging. Although recent approaches based on large language models (LLMs) have shown promising progress, they still struggle to guarantee the solvability of generated problems. In this paper, we investigate how the intrinsic problem-solving capabilities of LLMs affect solvability in MWP generation and propose a novel Two-stage Verifiable Reward-based Policy Optimization framework (TVRPO) for training a more reliable problem generation model. In Stage 1, we introduce Solver-Enhanced Policy Optimization (SEPO) to train a Problem Solver Model, termed ProSolver, with substantially enhanced problem-solving ability. In Stage 2, ProSolver is repurposed as a calibration reward model to guide the training of a Problem Generator Model, termed ProGenerator, through our proposed Generation-Calibrated Policy Optimization (GCPO) method. For both stages, we design new verifiable reward functions and use carefully curated small-scale datasets to guide the training process. Extensive experiments using various LLM backbones demonstrate that TVRPO consistently improves the generation of solvable MWPs compared with strong baselines. Our work highlights the promising potential of explicitly incorporating problem-solving ability into the generation of mathematically rigorous content.

</details>

---

### [[20_Research/Papers/世界模型/CALICO_Why_Planning_Agents_Become_Overconfident_When_Composing_Heterogeneous_World_Models|CALICO: Why Planning Agents Become Overconfident When Composing Heterogeneous World Models]]

![[assets/2612.03945_figure.png|800]]

- **arXiv**: [2612.03945](https://arxiv.org/abs/2612.03945)
- **PDF**: https://arxiv.org/pdf/2612.03945
- **详细分析**: [[20_Research/Papers/世界模型/CALICO_Why_Planning_Agents_Become_Overconfident_When_Composing_Heterogeneous_World_Models|CALICO: Why Planning Agents Become Overconfident When Composing Heterogeneous World Models]]
- **作者**: Hengjie Xie, Qiang Chen, Hui Liu, Yi Xu, Hao Guo, Xiu Su, Yi Chen
- **cs 子类**: cs.AI, cs.LG
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 大模型, 强化学习
- **相关性评分**: 1.72（加权：大模型 0.4，强化学习 0.16，世界模型 1.16）
- **关联关键词**: Agent, WorldModel

#### 研究背景与动机

《CALICO: Why Planning Agents Become Overconfident When Composing Heterogeneous World Models》归入 世界模型、大模型、强化学习 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；相关基准、数据或方法仍不充分；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、大模型、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；结果验证了方案可行性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

The real world involves many mechanisms that are difficult for a single world model to capture comprehensively. Consequently, planning agents increasingly compose separately trained heterogeneous world models, each specialising in a different mechanism. However, composing these models through point predictions makes the planner overconfident. Point predictions ignore the residual errors that remain even between accurate models, so search selects exactly the plans whose failure risk is most underestimated. We propose pairwise-calibrated distributional composition (CALICO), which composes error distributions instead of point predictions. It calibrates the error of each connection from pairwise data alone. By propagating these errors through the frozen experts, it predicts each plan's expected return and failure probability. Thus, its risk estimates include these residual errors, so search no longer favours underestimated plans and regret grows only logarithmically in the number of candidates. Experiments on simulated composites and real production-line and wind-farm data show that it largely removes overconfidence and lowers regret on every data set. Code is available at https://github.com/Nihe404/CALICO.

</details>

---

### [[20_Research/Papers/强化学习/Learning_over_Imagined_Observations_for_N-Agent_Ad_Hoc_Teamwork|Learning over Imagined Observations for N-Agent Ad Hoc Teamwork]]

![[assets/2612.03884_first_page.png|800]]

- **arXiv**: [2612.03884](https://arxiv.org/abs/2612.03884)
- **PDF**: https://arxiv.org/pdf/2612.03884
- **详细分析**: [[20_Research/Papers/强化学习/Learning_over_Imagined_Observations_for_N-Agent_Ad_Hoc_Teamwork|Learning over Imagined Observations for N-Agent Ad Hoc Teamwork]]
- **作者**: Felipe Procaci Kestelman, Mateus Levi Simões Fernandes, Alberto Sardinha
- **cs 子类**: cs.AI
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 大模型, 强化学习
- **相关性评分**: 1.3（加权：大模型 0.5，强化学习 0.2，世界模型 0.6）
- **关联关键词**: Agent, RL, WorldModel

#### 研究背景与动机

《Learning over Imagined Observations for N-Agent Ad Hoc Teamwork》归入 世界模型、大模型、强化学习 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、大模型、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：MARL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

N-agent ad hoc teamwork (NAHT) requires a controlled subteam of agents to cooperate with uncontrolled teammates whose behaviors are unknown in advance. Existing solutions are model-free and must experience many team compositions directly in the environment, which makes learning sample inefficient. We propose LION (Learning on Imagined Observations for N-agent Ad hoc teamwork), which brings model-based reinforcement learning to NAHT: a multi-agent world model is learned from the controlled agents' own interaction, and the controlled agents' policies are optimized on trajectories imagined with that model. Because the uncontrolled teammates are part of the dynamics the model must predict, teammate behavior is considered even without an explicit agent-modeling module or teammate labels. On the StarCraft Multi-Agent Challenge, LION reaches within 400k environment steps the return that the model-free POAM baseline attains only after about 13M, needing between 52 and 123 times fewer environment steps across performance levels, and its return is unchanged when deployed with teammates it never trained with. A linear probe of the frozen world model shows that the teammates' type becomes decodable from its latent state within the first steps of an episode, without any teammate label in training. Our results indicate that world models are a practical route to sample-efficient NAHT.

</details>

---

### [[20_Research/Papers/具身智能/Action_from_a_Reference_Image|Action from a Reference Image]]

![[assets/2612.03827_figure.png|800]]

- **arXiv**: [2612.03827](https://arxiv.org/abs/2612.03827)
- **PDF**: https://arxiv.org/pdf/2612.03827
- **详细分析**: [[20_Research/Papers/具身智能/Action_from_a_Reference_Image|Action from a Reference Image]]
- **作者**: Yuhan Qi, Chiacheng Chang, Shijie Zhang, Ruoxi Du, Kairui Zhou, Haoze Jiang, Fei Gao, Yifan Zhang, Qiang Cheng, Qigong Sun, Lanjun Wang
- **cs 子类**: cs.AI, cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 1.3（加权：具身智能 0.9，大模型 0.1，机器人 0.3）
- **关联关键词**: Multimodal, Agent, EmbodiedAI

#### 研究背景与动机

《Action from a Reference Image》归入 具身智能、机器人、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Natural language alone is often insufficient to precisely specify embodied tasks, especially operations such as excavation that lack well-defined target objects. To address this limitation, we employ reference images as a versatile prompting modality for specifying spatial regions, objects, and semantic categories. We present RefWAM, a WAMbased framework that translates reference images into executable actions. Through temporally elastic buffer and stage action trend, the framework integrates an imageediting model with a world-action model (WAM), while goal-state information tracks task progress and informs subsequent planning. To facilitate systematic evaluation of language-underspecified tasks, we build two customized construction machinery platforms, equipped with dedicated sandbox environments and data-collection systems, and introduce JouleClaw. Covering five construction operations, JouleClaw contains 38,232 trajectories amounting to 340.95 hours of data. Extensive experiments on JouleClaw, RoboCasa365, and LIBERO-Plus show that our framework achieves higher task success rates and greater robustness than the evaluated VLA and WAM baselines, with the most pronounced improvements on tasks that cannot be adequately specified through language alone.

</details>

---

### [[20_Research/Papers/世界模型/C-PHAST_Compositional_Port-Hamiltonian_World_Models_for_Structured_Dynamics_Transfer|C-PHAST: Compositional Port-Hamiltonian World Models for Structured Dynamics Transfer]]

![[assets/2612.03677_figure.png|800]]

- **arXiv**: [2612.03677](https://arxiv.org/abs/2612.03677)
- **PDF**: https://arxiv.org/pdf/2612.03677
- **详细分析**: [[20_Research/Papers/世界模型/C-PHAST_Compositional_Port-Hamiltonian_World_Models_for_Structured_Dynamics_Transfer|C-PHAST: Compositional Port-Hamiltonian World Models for Structured Dynamics Transfer]]
- **作者**: Shubham Bhardwaj, Chandrajit Bajaj
- **cs 子类**: cs.AI, cs.LG, cs.RO
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 机器人, 具身智能, 强化学习
- **相关性评分**: 2.62（加权：具身智能 0.6，强化学习 0.16，世界模型 1.16，机器人 0.7）
- **关联关键词**: Robotics, WorldModel, Systems

#### 研究背景与动机

《C-PHAST: Compositional Port-Hamiltonian World Models for Structured Dynamics Transfer》归入 世界模型、机器人、具身智能 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Predicting how a physical system behaves after a structural change, such as wiring a new generator into a power grid or reusing a leg model on another robot, is hard because the proposed configuration has no training data and testing it directly risks failure. We introduce C-PHAST, a compositional port-Hamiltonian world model that separates how components store and dissipate energy from how they interact. Repeated components share one learned local law, while power-preserving interconnections assemble them into new configurations without retraining and infer hidden starting states from partial measurement histories. For known linear systems, we establish when one component's damping drains energy from another and when an existing sensor improves estimation of a hidden state elsewhere. We also derive error margins under which predictions certify which of two proposed configurations scores better. Across microgrid reconfiguration, partial-sensing forecasting, and zero-shot quadruped transfer, C-PHAST outperforms compositional and black-box baselines. On real Boston Dynamics Spot recordings, a compact composed model matches far larger unconstrained world models on battery-cost movement selection. Probing those exact trained models without refitting exposes what trajectory replay conceals. Unconstrained baselines fit gait correlations and break under direct torque, coasting, or payload changes, whereas C-PHAST learns causal mechanics that stay passive, equivariant, and physically editable without retraining.

</details>

---

### [[20_Research/Papers/强化学习/KPG_Kalman_Policy_Gradient|KPG: Kalman Policy Gradient]]

![[assets/2612.03626_figure.png|800]]

- **arXiv**: [2612.03626](https://arxiv.org/abs/2612.03626)
- **PDF**: https://arxiv.org/pdf/2612.03626
- **详细分析**: [[20_Research/Papers/强化学习/KPG_Kalman_Policy_Gradient|KPG: Kalman Policy Gradient]]
- **作者**: Hossein Abdi, Parsa Ghezelbash, Angelo Cangelosi, Mingfei Sun
- **cs 子类**: cs.AI, cs.LG, cs.RO
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 世界模型
- **相关性评分**: 1.32（加权：强化学习 1.16，世界模型 0.16）
- **关联关键词**: RL

#### 研究背景与动机

《KPG: Kalman Policy Gradient》归入 强化学习、世界模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：Kalman-RL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

We introduce \textbf{Kalman Policy Gradient (KPG)}, a novel policy optimization algorithm that formulates policy updates as a recursive state estimation problem. By leveraging the Kalman filtering recursion, KPG maintains a running estimate of the inverse preconditioner matrix without explicit matrix inversion. We prove rigorously that the resulting updates are mathematically equivalent to the Natural Policy Gradient (NPG) direction. On the theoretical side, we establish stationary convergence guarantees with a sample complexity of $\mathcal{O}(\varepsilon^{-2})$ to reach an $\varepsilon$-stationary point, which matches standard rates for both PG and NPG methods. Furthermore, under standard regularity assumptions, we provide global convergence guarantees with a sample complexity of $\mathcal{O}(\varepsilon^{-3})$, which matches NPG and improves over vanilla PG by one order of magnitude. Empirically, we evaluate KPG on a diverse set of MuJoCo benchmarks. KPG consistently outperforms or matches strong baselines, including TRPO, PPO, K-FAC, and Diagonal Fisher, which demonstrates that recursive Kalman-based preconditioning offers a principled and computationally efficient path to natural gradient policy optimization.

</details>

---

### [[20_Research/Papers/强化学习/Real-to-Sim-to-Real_Apple_Picking_Targeted_Domain_Randomization_via_System_Identification|Real-to-Sim-to-Real Apple Picking: Targeted Domain Randomization via System Identification]]

![[assets/2612.03552_figure.png|800]]

- **arXiv**: [2612.03552](https://arxiv.org/abs/2612.03552)
- **PDF**: https://arxiv.org/pdf/2612.03552
- **详细分析**: [[20_Research/Papers/强化学习/Real-to-Sim-to-Real_Apple_Picking_Targeted_Domain_Randomization_via_System_Identification|Real-to-Sim-to-Real Apple Picking: Targeted Domain Randomization via System Identification]]
- **作者**: Abhinav Jain, Stefan Lee, Cindy Grimm
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.0（加权：具身智能 1.5，机器人 0.5）
- **关联关键词**: Robotics, RL, Systems

#### 研究背景与动机

《Real-to-Sim-to-Real Apple Picking: Targeted Domain Randomization via System Identification》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；关注鲁棒性或泛化表现。 可见文本中出现的评测对象/数据集包括：OrchardBench, Real-World, Real-to-Sim。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Automated apple harvesting remains a challenging domain for robotics due to large variation in tree structures and deformable branches and stems. While data-driven manipulation strategies offer a promising solution, training robust picking policies requires vast amounts of interaction data that are difficult to obtain for apples that grow seasonally. Simulation provides a scalable alternative for data generation, but existing simulators poorly capture the compliance of real trees, creating a sim-to-real gap that prevents learned policies from being deployed reliably on physical hardware. In this work, we present a deformable apple-picking simulator and learn a force-feedback apple picking policy in simulation. For improved policy learning, rather than unconstrained randomization, we use system identification to estimate a distribution over simulation parameter using data from a physical apple tree proxy. Compared to training on widely randomized environments, policies trained on our identified ranges require $3.1\times$ fewer samples to reach 90\% success rates on the system-identified set in simulation. Further, the learned policy applies reduced wrenches on the primary--spur junction which often fails as compared to manually tuned baselines. We also show zero-shot sim-to-real transfer on a physical proxy, where targeted identification yields faster policies.

</details>

---

### [[20_Research/Papers/具身智能/From_World_Dynamics_to_Task_Progress_Task-State_World_Models_for_Embodied_Decision-Making|From World Dynamics to Task Progress: Task-State World Models for Embodied Decision-Making]]

![[assets/2612.03548_figure.png|800]]

- **arXiv**: [2612.03548](https://arxiv.org/abs/2612.03548)
- **PDF**: https://arxiv.org/pdf/2612.03548
- **详细分析**: [[20_Research/Papers/具身智能/From_World_Dynamics_to_Task_Progress_Task-State_World_Models_for_Embodied_Decision-Making|From World Dynamics to Task Progress: Task-State World Models for Embodied Decision-Making]]
- **作者**: Peng-zhe Mao, Yu-Wei Zhan, Qihe Pan, Xiao-Qian Liu, Zhen-Duo Chen, Xin Luo, Wenzheng Chen, Xin-Shun Xu
- **cs 子类**: cs.AI
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 世界模型, 大模型
- **相关性评分**: 2.4（加权：具身智能 1.2，大模型 0.2，世界模型 1）
- **关联关键词**: Multimodal, EmbodiedAI, WorldModel

#### 研究背景与动机

《From World Dynamics to Task Progress: Task-State World Models for Embodied Decision-Making》归入 具身智能、世界模型、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、世界模型、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：EmbodiedBench, PlaNet, ScanQA, VSI-Bench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Long-horizon embodied tasks require effective action selection and reliable task-completion assessment. Existing methods based on multimodal large language models (MLLMs) make decisions from instructions and interaction histories, but typically lack explicit modeling of task-progress dynamics, limiting reliable completion assessment and termination. Environment-centric world models predict environmental changes, yet environmental dynamics are not equivalent to task progress, and such predictions alone are insufficient to determine task completion. To this end, we propose World Dynamics to Task Progress (W2P), a task-state-driven framework for reliable embodied decision-making. We formulate task progress as an instruction-conditioned latent dynamical process driven by observations and executed actions. A Task-State World Model maintains an evolving task state and predicts subsequent states conditioned on actions, providing temporal evidence for completion assessment and action selection. To combine this evidence with current scene semantics, we introduce a Dual-Evidence Decision Fusion module that injects task-state evidence into MLLM representations and fuses the two sources using differentiated strategies for termination decisions and candidate action selection. We further introduce Trajectory-Guided Curriculum Learning, which first learns from successful and never-complete trajectories, then emphasizes missed stopping opportunities, and finally jointly optimizes action selection and decision fusion. Experiments demonstrate state-of-the-art performance on CVDN, R2R, REVERIE, and ScanQA, as well as generalization gains on EmbodiedBench and VSI-Bench.

</details>

---

### [[20_Research/Papers/具身智能/SnapAct_Efficient_Visual-Action_Memory_for_Long-Horizon_Vision-Language-Action_Models|SnapAct: Efficient Visual-Action Memory for Long-Horizon Vision-Language-Action Models]]

![[assets/2612.03522_figure.png|800]]

- **arXiv**: [2612.03522](https://arxiv.org/abs/2612.03522)
- **PDF**: https://arxiv.org/pdf/2612.03522
- **详细分析**: [[20_Research/Papers/具身智能/SnapAct_Efficient_Visual-Action_Memory_for_Long-Horizon_Vision-Language-Action_Models|SnapAct: Efficient Visual-Action Memory for Long-Horizon Vision-Language-Action Models]]
- **作者**: Lufang Chiang, Yu-Cheng Lin, Kang-Shuo Li, Chi-Pin Huang, Fu-En Yang, Yu-Chiang Frank Wang
- **cs 子类**: cs.AI, cs.CV, cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.3（加权：具身智能 1.8，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《SnapAct: Efficient Visual-Action Memory for Long-Horizon Vision-Language-Action Models》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：ActMem-VLA, ContextVLA, CronusVLA, MemoryVLA, OpenVLA, SimpleMemVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Long-horizon memory-dependent manipulation requires Vision-Language-Action (VLA) models to remember past observations and executed actions. While existing methods attach a memory module to maintain visual history, adding more frames to their memory state increases computation and storage overhead without necessarily improving performance, and visual history alone does not record what the robot has done. In this paper, we propose SnapAct, an efficient VLA memory framework that achieves a lightweight and informative memory via visual-action tokens. SnapAct takes a snapshot as a visual anchor at each policy call, and trains a self-supervised action module to summarize the actions executed between these anchors into a token through reconstruction. These visual-action tokens enable memory-enhanced policy learning, turning the VLA into a history-aware policy conditioned on what it saw and did before. Extensive experiments on two long-horizon memory benchmarks demonstrate that SnapAct achieves strong performance with up to $12.8\times$ less computation and $49\times$ less storage than state-of-the-art memories. Its memory further helps the policy imitate demonstrated motions in an action-native manner, while each action token can be decoded back into robot actions, keeping every past moment retrievable.

</details>

---

### [[20_Research/Papers/具身智能/World-as-Prompt_Rewriting_Robot_Observations_for_Robust_Policy_Execution|World-as-Prompt: Rewriting Robot Observations for Robust Policy Execution]]

![[assets/2612.03472_figure.png|800]]

- **arXiv**: [2612.03472](https://arxiv.org/abs/2612.03472)
- **PDF**: https://arxiv.org/pdf/2612.03472
- **详细分析**: [[20_Research/Papers/具身智能/World-as-Prompt_Rewriting_Robot_Observations_for_Robust_Policy_Execution|World-as-Prompt: Rewriting Robot Observations for Robust Policy Execution]]
- **作者**: Jianjie Fang, Ziyou Wang, Yichun Zheng, Zhaolu Wang, Rongze Tang, jiacheng xu, Xvyuan Liu, Chen Gao, Wei Wu, Xinlei Chen, Yong Li
- **cs 子类**: cs.AI
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 1.5（加权：具身智能 0.6，大模型 0.1，机器人 0.8）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《World-as-Prompt: Rewriting Robot Observations for Robust Policy Execution》归入 机器人、具身智能、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：HarnessVLA, World2World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) and world-action model (WAM) policies can fail at familiar tasks when lighting, sensor noise, object color, or workspace texture changes. Collecting action-labeled trajectories and retraining policies across visual conditions is time-consuming. Even a policy trained on individual variations may fail on new combinations. Agent or planner wrappers still leave the shifted observation in the control loop. We introduce World-as-Prompt (WAP), which uses an in-domain reference image and a structured appearance description to specify the visual world a frozen policy expects. A world-to-world translator combines this prompt with depth estimated from the current view to render an RGB observation in the policy's training domain without new action labels or policy updates. We implement WAP with a pretrained 38B generator and evaluate it on RoboTwin2.0 Clean2Random, on held-out trajectories from LIBERO-Plus configurations used in translator training, and on a real robot folding cloth under unseen visual conditions. In closed-loop trials, WAP improves task success for every VLA and WAM tested with the translator, with gains ranging from 10.3 to 53.3 percentage points. Our error analysis identifies inaccurate depth estimates, distorted gripper-object contact geometry, and incomplete appearance translation as recurring sources of failure. The current translator adds 7-9 seconds per policy query. Because WAP operates on the RGB observations that robot policies already use, a single translator serves different VLA and WAM architectures without policy-specific fine-tuning or additional action-labeled demonstrations. Together, these experiments demonstrate the feasibility of WAP's central idea and highlight observation rewriting as a promising direction for future research on extending learned robot skills to new visual environments.

</details>

---

### [[20_Research/Papers/具身智能/MetricBridge_Metric_State_Readout_from_a_Frozen_Embodied_Model_for_Multi-Embodiment_Manipulation|MetricBridge: Metric State Readout from a Frozen Embodied Model for Multi-Embodiment Manipulation]]

![[assets/2612.03290_figure.png|800]]

- **arXiv**: [2612.03290](https://arxiv.org/abs/2612.03290)
- **PDF**: https://arxiv.org/pdf/2612.03290
- **详细分析**: [[20_Research/Papers/具身智能/MetricBridge_Metric_State_Readout_from_a_Frozen_Embodied_Model_for_Multi-Embodiment_Manipulation|MetricBridge: Metric State Readout from a Frozen Embodied Model for Multi-Embodiment Manipulation]]
- **作者**: Xiwen Chen, Zelin Li, Zhiruo Zhou, Yinghao Wang, Xiaojun Zhu, Houde Liu
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型, 强化学习
- **相关性评分**: 3.3（加权：具身智能 2.4，大模型 0.2，强化学习 0.2，机器人 0.5）
- **关联关键词**: LLM, Multimodal, Robotics

#### 研究背景与动机

《MetricBridge: Metric State Readout from a Frozen Embodied Model for Multi-Embodiment Manipulation》归入 具身智能、机器人、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；相关基准、数据或方法仍不充分；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：IMPACT-VLA, OpenVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robot manipulation depends on metric state: object and end-effector positions and orientations in physical units. Vision-language-action models encode this information in latent features, making state errors difficult to measure or link to failures. We present MetricBridge, the first metric state interface between a frozen embodied vision-language model and a shared multi-embodiment policy. A lightweight readout head estimates state from the frozen model's features. A dynamics prediction module, learned autonomously from positions, provides controller states unavailable from images. A shared policy converts these states into short action sequences (action chunks) for three robot types. With only 17M trainable parameters (0.4% of the frozen 4B backbone), checkpoints trained with the same setup cover four benchmark suites under official protocols. Replacing state estimates with ground truth one component at a time links the WidowX performance loss to the grasped object's pose. MetricBridge achieves state-of-the-art success on WidowX (77.8%) and Google Robot Variant Aggregation (75.9%) among simulator-trained methods that use no reinforcement learning or test-time search, matching or exceeding several recent systems fine-tuned on real-robot data. Without training on perturbed data, it reaches 55.2% on the LIBERO-Plus robot-initial-state tests, well above the highest official leaderboard score. On a real robot arm, initializing from simulation-trained weights raises success from 57.6% to 78.8% compared with training from scratch across five tasks, bridging the sim-to-real gap and generalizing to a task absent from simulation.

</details>

---

### [[20_Research/Papers/具身智能/EmbodiEvo_Continual_Experience_Evolution_for_Self-Improving_Embodied_Agents|EmbodiEvo: Continual Experience Evolution for Self-Improving Embodied Agents]]

![[assets/2612.03276_figure.png|800]]

- **arXiv**: [2612.03276](https://arxiv.org/abs/2612.03276)
- **PDF**: https://arxiv.org/pdf/2612.03276
- **详细分析**: [[20_Research/Papers/具身智能/EmbodiEvo_Continual_Experience_Evolution_for_Self-Improving_Embodied_Agents|EmbodiEvo: Continual Experience Evolution for Self-Improving Embodied Agents]]
- **作者**: Zhifeng Gu, Ying Chen, Zhe Hu, Rui Jiang, Zhengjie Zhang, Lei Yi, Wenwei Zhang, Yixiao Ge, Bing Wang
- **cs 子类**: cs.AI, cs.CV, cs.LG, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型, 机器人
- **相关性评分**: 2.2（加权：具身智能 1.5，大模型 0.4，机器人 0.3）
- **关联关键词**: Agent, EmbodiedAI

#### 研究背景与动机

《EmbodiEvo: Continual Experience Evolution for Self-Improving Embodied Agents》归入 具身智能、大模型、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：EB-Habitat, EmbodiedCLBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

As environments and task demands change, previously useful experience may become less effective, requiring embodied agents to continually evolve their stored experience. Experiences are inherently interdependent: revising one can alter when and how others apply, calling for experiences and their relations to evolve together. We present EmbodiEvo, a self-improvement framework that uses execution feedback to drive continual experience evolution. At its core is a Compositional Experience Graph that explicitly represents experiences and their relations. State-Grounded Experience Composition retrieves paths connecting current and target states, composing experiences from different tasks to guide execution in new tasks. Joint Experience Evolution uses execution trajectories and usage feedback to jointly plan updates to experiences and their relations while accounting for their dependencies. Extensive experiments demonstrate that EmbodiEvo continually improves held-out task success, outperforming the strongest baselines by 9.0%, 5.7%, and 10.0% on EB-Habitat, EB-ALFRED, and EmbodiedCLBench benchmarks, respectively.

</details>

---

### [[20_Research/Papers/具身智能/Not_Where_You_Think_Which_Steps_Matter_to_Robot_Policies|Not Where You Think: Which Steps Matter to Robot Policies]]

![[assets/2612.03212_figure.png|800]]

- **arXiv**: [2612.03212](https://arxiv.org/abs/2612.03212)
- **PDF**: https://arxiv.org/pdf/2612.03212
- **详细分析**: [[20_Research/Papers/具身智能/Not_Where_You_Think_Which_Steps_Matter_to_Robot_Policies|Not Where You Think: Which Steps Matter to Robot Policies]]
- **作者**: Haoyun Yang, Ziheng Huang, Ruixi Zhou, Junhao Wu, Xueyang Zhou, Yi Ding, Yongchao Chen
- **cs 子类**: cs.AI, cs.CV, cs.LG, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 强化学习, 世界模型
- **相关性评分**: 2.52（加权：具身智能 0.9，强化学习 0.36，世界模型 0.16，机器人 1.1）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《Not Where You Think: Which Steps Matter to Robot Policies》归入 机器人、具身智能、强化学习 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；使用 Transformer/基础模型结构；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现；关注鲁棒性或泛化表现。 可见文本中出现的评测对象/数据集包括：OpenVLA, RynnVLA, VLABench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

A common assumption in robot learning is that the steps that matter are the contact events, such as grasping an object and releasing it. We test it for closed-loop vision-language-action models and world action models with two measures at each phase of an episode. Breaking measures what an error costs: two branches from the same saved simulator state differ only by a brief horizontal push of the hand. Fixing measures what a correction can recover: a residual policy trained with reinforcement learning may act only inside one short window. The assumption does not hold. A push costs the most during the approach before contact, not at the grasp: 7.4 to 34.1 percentage points of success against 4.4 to 13.6 across eight task suites from four benchmarks, significantly more on six. Corrections are hardest to learn at the grasp. We find the cause of this reversal in the closed loop. After a push the hand recovers at most 3.9% of the offset per control step, and the gripper closes once the hand looks close to the object, without waiting for alignment. An offset made just before the grasp is thus still there when the gripper closes; an earlier one has time to shrink. A model built from these measured parts predicts how often an approach push fails: what an error costs depends on how much of it is left when the gripper closes, not on the contact event itself.

</details>

---

### [[20_Research/Papers/大模型/DoG_Sniffing_Out_Overconfidence_in_LLM_Agents_via_Post-hoc_Trajectory_Restructuring|DoG: Sniffing Out Overconfidence in LLM Agents via Post-hoc Trajectory Restructuring]]

![[assets/2612.03206_figure.png|800]]

- **arXiv**: [2612.03206](https://arxiv.org/abs/2612.03206)
- **PDF**: https://arxiv.org/pdf/2612.03206
- **详细分析**: [[20_Research/Papers/大模型/DoG_Sniffing_Out_Overconfidence_in_LLM_Agents_via_Post-hoc_Trajectory_Restructuring|DoG: Sniffing Out Overconfidence in LLM Agents via Post-hoc Trajectory Restructuring]]
- **作者**: Hyunjun Jeon, Dongha Lim, Kunwoong Kim, Daewon Choi, Jinwoo Shin
- **cs 子类**: cs.AI, cs.CL, cs.LG
- **归属领域**: 大模型
- **相关领域**: 大模型
- **相关性评分**: 1.25（加权：大模型 1.25）
- **关联关键词**: LLM, Agent

#### 研究背景与动机

《DoG: Sniffing Out Overconfidence in LLM Agents via Post-hoc Trajectory Restructuring》归入 大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：GPQA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

The overconfidence of Large Language Model (LLM) agents poses a critical challenge to their reliable deployment for complex, high-stakes tasks. Current confidence estimation methods predominantly treat agent execution as a flat, time-ordered sequence. This oversimplification fundamentally fails to capture the complex logical dependencies, branching paths, error propagation, and tool interactions inherent in agentic reasoning. To address this, we introduce DAG of Grounds (DoG), a novel method for agent confidence estimation via post-hoc trajectory restructuring. By transforming linear trajectories into Directed Acyclic Graphs (DAGs), DoG explicitly maps the grounding of an agent's final answer to its intermediate reasoning steps and tool outputs. We evaluate DoG on three benchmarks (GAIA, GPQA, and HLE), which involve long-horizon reasoning and iterative tool use. DoG outperforms existing calibration methods designed for general LLM outputs, performs comparably to or better than methods specifically designed for agent trajectories, and remains well calibrated across different LLM backbones and tool settings when its calibrator is fit on each. Without refitting, its ranking of trajectories also transfers across benchmarks, backbones, and tool settings. Furthermore, we release an interactive diagnostic tool that offers interpretability for analyzing opaque failure modes. Together, these contributions establish a structured, graph-based paradigm for confidence estimation that "sniffs out" overconfidence in autonomous systems.

</details>

---

### [[20_Research/Papers/强化学习/DexUnison_A_Benchmark_and_Automated_Data_Engine_for_Dexterous_Manipulation|DexUnison: A Benchmark and Automated Data Engine for Dexterous Manipulation]]

![[assets/2612.03165_figure.png|800]]

- **arXiv**: [2612.03165](https://arxiv.org/abs/2612.03165)
- **PDF**: https://arxiv.org/pdf/2612.03165
- **详细分析**: [[20_Research/Papers/强化学习/DexUnison_A_Benchmark_and_Automated_Data_Engine_for_Dexterous_Manipulation|DexUnison: A Benchmark and Automated Data Engine for Dexterous Manipulation]]
- **作者**: Zhongjin Luo, Haiyang Sun, Naiyu Fang, Zhenwei Wu, Shuhan Fang, Zhoujian Li, Siyuan Huang, Jianbo Liu, Hongsheng Li
- **cs 子类**: cs.AI, cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 强化学习
- **相关性评分**: 2.2（加权：具身智能 1.5，强化学习 0.2，机器人 0.5）
- **关联关键词**: Robotics, EmbodiedAI, RL

#### 研究背景与动机

《DexUnison: A Benchmark and Automated Data Engine for Dexterous Manipulation》归入 具身智能、机器人、强化学习 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：LingBot-VLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Large-scale demonstration datasets and standardized benchmarks have advanced gripper-based manipulation, yet extending this progress to dexterous hands requires resources that capture fine-grained hand-object interactions within functional tasks. Script-based generators require task-specific engineering, while teleoperation incurs substantial operator effort, limiting the behaviors available for learning and evaluation. We introduce DexUnison, a simulation benchmark comprising 100 tabletop tasks across diverse application settings, covering sustained in-hand manipulation and independent finger actuation within functional activities. Each task pairs demonstrations for policy learning with executable environments, configurable initial states, and task-specific evaluators. We propose DexFactory, an automated Data Engine coordinating scene construction, manipulation synthesis, and evaluator generation. Code-as-Policy (CaP) generates task objects and control programs from language prompts, while reference-guided reinforcement learning transforms retargeted human interactions from videos and 3D data into robot policies. These learned policies provide demonstrations and callable skills, connecting dexterous contact control with CaP's geometric reasoning and task sequencing. CaP incorporates a recursive self-improvement (RSI) mechanism, coupling within-task debugging with cross-task reuse of validated code and procedural knowledge to support incremental benchmark expansion. Evaluation of representative policies shows that DexUnison remains highly challenging, establishing a testbed for advancing reliable dexterous manipulation. The project page is available at https://dexunison.github.io/

</details>

---

### [[20_Research/Papers/具身智能/RobotZero_Learning_Embodiment-Agnostic_Action-Contact_World_Modeling_from_Human_Videos|RobotZero: Learning Embodiment-Agnostic Action-Contact World Modeling from Human Videos]]

![[assets/2612.03019_figure.png|800]]

- **arXiv**: [2612.03019](https://arxiv.org/abs/2612.03019)
- **PDF**: https://arxiv.org/pdf/2612.03019
- **详细分析**: [[20_Research/Papers/具身智能/RobotZero_Learning_Embodiment-Agnostic_Action-Contact_World_Modeling_from_Human_Videos|RobotZero: Learning Embodiment-Agnostic Action-Contact World Modeling from Human Videos]]
- **作者**: Jiayi Wu, Hadi Alzayer, Botao He, Zihao He, Cornelia Fermuller, Jia-Bin Huang, Furong Huang, Ruoshi Liu, Yiannis Aloimonos
- **cs 子类**: cs.AI, cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 世界模型, 大模型
- **相关性评分**: 2.4（加权：具身智能 1.2，大模型 0.1，世界模型 0.4，机器人 0.7）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《RobotZero: Learning Embodiment-Agnostic Action-Contact World Modeling from Human Videos》归入 具身智能、机器人、世界模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；使用 Transformer/基础模型结构；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：ContactWorld, Ctrl-World, IRASim, Real-World, RynnWorld。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robot world models often rely on embodiment-specific action interfaces and robot interaction data, so they transfer poorly across embodiments. Human egocentric videos often capture more diverse, flexible, and natural interactions than robot manipulation videos collected in controlled environments, and may therefore provide a particularly effective source of experience for world modeling. The key challenge is to bridge embodiments through a shared representation. A human is one embodiment among many. If observations, actions, and contact share one representation across bodies, human interactions alone could post-train a pretrained video model that transfers directly to diverse robot embodiments. We introduce RobotZero, a world model built on a pretrained video diffusion backbone. After post-training only on human egocentric interactions, RobotZero predicts action consequences and contact for grippers and dexterous hands, including humanoid platforms, without robot-specific parameter updates. Its embodiment-agnostic, dense action--contact representation has two parts. Visual Geometry Action (VGA) describes body motion through dense surface normals in the observing camera's frame, while Visual Contact Field (VCF) represents contact in the same camera frame without fixed finger or joint indexing. Given historical RGB, VGA, and the camera trajectory, RobotZero jointly predicts future RGB and contact. It reads VCF directly from video-token features, without additional contact tokens or historical contact input. Across five robot embodiments, RobotZero ranks first on 18 of 20 dataset--metric pairs for video fidelity and action following against recent world models. It also outperforms the respective state-of-the-art contact prediction methods on human and robot videos. VLM-based ranking of predicted candidate rollouts can further improve the success rate of offline rollout selection.

</details>

---

### [[20_Research/Papers/具身智能/AeroVLA+_A_Minimalist_End-to-End_Vision-Language-Action_Framework_for_UAV_Navigation_with_Onboard_Deployment|AeroVLA+: A Minimalist End-to-End Vision-Language-Action Framework for UAV Navigation with Onboard Deployment]]

![[assets/2612.03001_figure.png|800]]

- **arXiv**: [2612.03001](https://arxiv.org/abs/2612.03001)
- **PDF**: https://arxiv.org/pdf/2612.03001
- **详细分析**: [[20_Research/Papers/具身智能/AeroVLA+_A_Minimalist_End-to-End_Vision-Language-Action_Framework_for_UAV_Navigation_with_Onboard_Deployment|AeroVLA+: A Minimalist End-to-End Vision-Language-Action Framework for UAV Navigation with Onboard Deployment]]
- **作者**: Peng Xu, Chengcheng Wang, Linbo Wang, Xiaoheng Deng, Shaohua Wan
- **cs 子类**: cs.AI, cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.8（加权：具身智能 1.8，大模型 0.1，机器人 0.9）
- **关联关键词**: Multimodal, EmbodiedAI, RL

#### 研究背景与动机

《AeroVLA+: A Minimalist End-to-End Vision-Language-Action Framework for UAV Navigation with Onboard Deployment》归入 具身智能、机器人、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；相关基准、数据或方法仍不充分；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：AeroVLA, AirSim, OpenVLA, RaceVLA, Real-World, SpatialSky-Bench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language navigation for unmanned aerial vehicles requires visual interpretation and continuous control in three-dimensional environments. Existing hierarchical approaches often rely on dense oracle guidance or auxiliary object detectors, limiting navigation autonomy and potentially creating semantic gaps between multimodal perception and action. To address these limitations, we propose AeroVLA, a minimalist end-to-end vision-language-action framework. First, we introduce a dual-view perception strategy that reduces visual redundancy while preserving cues for forward navigation and precise grounding. Second, to improve navigation autonomy, we replace step-by-step oracle guidance with fuzzy hints that convey the approximate relative direction of the target. Finally, we unify continuous 3-degree-of-freedom kinematic commands and an intrinsic landing signal in a single control space, allowing the policy to decide when to stop without an external object detector. On TravelUAV, AeroVLA performs well in seen environments and shows strong generalization to unseen maps. We further examine the empirical basis of directional hint design, compare hint granularities and representations in closed loop, and probe policy attention and responses to textual edits. A Q8-quantized policy deployed on a Jetson Orin NX achieves an inference rate of 1.17 Hz, with real-world trials providing preliminary evidence of sim-to-real transfer without real-world fine-tuning.

</details>

---

### [[20_Research/Papers/大模型/ReSOAR_Towards_Responsive_and_Self-organizing_Agentic_Robot_Systems|ReSOAR: Towards Responsive and Self-organizing Agentic Robot Systems]]

![[assets/2612.02952_figure.jpg|800]]

- **arXiv**: [2612.02952](https://arxiv.org/abs/2612.02952)
- **PDF**: https://arxiv.org/pdf/2612.02952
- **详细分析**: [[20_Research/Papers/大模型/ReSOAR_Towards_Responsive_and_Self-organizing_Agentic_Robot_Systems|ReSOAR: Towards Responsive and Self-organizing Agentic Robot Systems]]
- **作者**: Jan Stiefel, Arthur Alleaume, Jonathan Allen, Qi Wu, Brendan Tidd, Jiajun Liu
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 2.1（加权：具身智能 0.6，大模型 0.2，机器人 1.3）
- **关联关键词**: LLM, Multimodal, Robotics

#### 研究背景与动机

《ReSOAR: Towards Responsive and Self-organizing Agentic Robot Systems》归入 机器人、具身智能、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Artificial Intelligence 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Agentic robot systems, in which multimodal large language models (MLLMs) plan and act through tools, can follow open-ended instructions. When controlling a physical robot that works alongside people, however, they are slow to react and hard to extend: a capable model needs seconds per decision, so a robot told to stop keeps walking until the model finishes its turn, and every new behavior still requires new code or training data. We present ReSOAR, a transferable framework that makes agentic robots responsive and adaptive. It reaches the robot only through a tool interface, so it is not tied to particular hardware, and it keeps the LLM out of the control loop wherever possible. A planner self-organizes each task once, at run time, as a semi-formal task graph: steps in natural language, joined by formal rules for when each starts and stops, with priorities and signals. While it runs, background reflexes driven by a fast decision model and an operating-system-style interrupt hierarchy halt, resume, preempt or redirect the robot directly in code, and the planner is consulted only when something needs its judgment. The same components make the robot adaptive: from a single sentence, optionally with one demonstration, the system composes a new reflex or task graph and has it running within seconds, without collecting data or training any model. We implement ReSOAR with Razmo, an articulated sensor head with color, depth, thermal and audio sensing and onboard compute that lets the robot look around without turning its body and can be mounted on different robots. With Razmo on a Unitree G1 humanoid, ReSOAR carries out open-ended tasks that need a newly acquired reflex, a search conditioned on object relationships, or an active search for a hidden object within a confined area.

</details>

---

### [[20_Research/Papers/具身智能/Scaling_Gain_Estimator_Learning_to_Allocate_Test-Time_Compute_Dynamically_for_Vision-Language-Action_Models|Scaling Gain Estimator: Learning to Allocate Test-Time Compute Dynamically for Vision-Language-Action Models]]

![[assets/2612.02941_figure.png|800]]

- **arXiv**: [2612.02941](https://arxiv.org/abs/2612.02941)
- **PDF**: https://arxiv.org/pdf/2612.02941
- **详细分析**: [[20_Research/Papers/具身智能/Scaling_Gain_Estimator_Learning_to_Allocate_Test-Time_Compute_Dynamically_for_Vision-Language-Action_Models|Scaling Gain Estimator: Learning to Allocate Test-Time Compute Dynamically for Vision-Language-Action Models]]
- **作者**: Yangchenchen Jin, Yuning Han, Yudong Liu, Yunze Man, Lin Duan, Tamer Kahveci, Hongxu Yin, Jingwei Sun
- **cs 子类**: cs.AI, cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.1（加权：具身智能 1.8，机器人 0.3）
- **关联关键词**: Multimodal, RL

#### 研究背景与动机

《Scaling Gain Estimator: Learning to Allocate Test-Time Compute Dynamically for Vision-Language-Action Models》归入 具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Test-time scaling (TTS) improves the performance of vision-language-action (VLA) models by sampling multiple candidate actions and selecting the best one at each action step. However, applying TTS at every step introduces substantial computational overhead from both candidate generation and selection, significantly increasing task completion time. We observe that the effectiveness of TTS varies substantially between action steps, and applying TTS at certain steps can even reduce task success rates. Motivated by this observation, we propose the Scaling Gain Estimator (SGE), which learns "when to scale" by predicting the expected improvement in task success from applying TTS at the current step. SGE is a lightweight linear model built on the frozen VLA policy's representations. It is trained using only binary success/failure feedback from TTS rollouts, requiring neither expert demonstrations nor state resets. By selectively allocating additional computation only to steps where TTS is predicted to be beneficial, SGE improves both task success rates and execution efficiency over full-time TTS. We evaluate SGE in both simulation and real-world environments over multiple VLA policies and TTS strategies. Code and demo videos are available on our project page: https://yangchenchen-jin.github.io/SGE-page/

</details>

---

### [[20_Research/Papers/具身智能/Loop2Scenic_A_Self-Refining_Agentic_Framework_with_Closed-Loop_Visual_Feedback_for_Multimodal_Safety-Critical_Driving_Scenario_Generation|Loop2Scenic: A Self-Refining Agentic Framework with Closed-Loop Visual Feedback for Multimodal Safety-Critical Driving Scenario Generation]]

![[assets/2612.02878_figure.png|800]]

- **arXiv**: [2612.02878](https://arxiv.org/abs/2612.02878)
- **PDF**: https://arxiv.org/pdf/2612.02878
- **详细分析**: [[20_Research/Papers/具身智能/Loop2Scenic_A_Self-Refining_Agentic_Framework_with_Closed-Loop_Visual_Feedback_for_Multimodal_Safety-Critical_Driving_Scenario_Generation|Loop2Scenic: A Self-Refining Agentic Framework with Closed-Loop Visual Feedback for Multimodal Safety-Critical Driving Scenario Generation]]
- **作者**: Yuan Gao, Chen Li, Lim Yung Loon, Finn Rasmus Schäfer, Felix Jahncke, Mattia Piccinini, Qunying Song, Sebastian Schmidt, Johannes Betz
- **cs 子类**: cs.AI, cs.CV, cs.RO
- **归属领域**: 大模型
- **相关领域**: 大模型, 具身智能, 机器人, 强化学习
- **相关性评分**: 1.8（加权：具身智能 0.6，大模型 0.7，强化学习 0.2，机器人 0.3）
- **关联关键词**: LLM, Multimodal, RL

#### 研究背景与动机

《Loop2Scenic: A Self-Refining Agentic Framework with Closed-Loop Visual Feedback for Multimodal Safety-Critical Driving Scenario Generation》归入 大模型、具身智能、机器人 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型、具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：Dashcam-to-Sim, Dashcam2Sim, SafeBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Scenario-based testing of automated driving systems must cover safety-critical corner cases, which are difficult to collect on real roads and laborious to script in simulation. Existing methods use language models to generate programs in Scenic, a human- and machine-readable domain-specific language for representing driving scenarios. However, generating diverse, executable scenarios that faithfully reflect the user's query remains challenging. We present Loop2Scenic, a self-refining agentic framework for multimodal driving scenario generation with closed-loop visual feedback, uniquely combining text, image, and video inputs with retrieval-augmented generation. Given a text, image, or video query, it retrieves a Scenic program as a seed and executes it in CARLA. A vision-language model critic evaluates rendered views and actor trajectories against query-derived criteria, guiding program acceptance, targeted repair, or regeneration. Further, we introduce a multimodal benchmark of 250 queries across five input modalities with human-written criteria for evaluating whether generated scenarios match their queries. On this benchmark, five-round Loop2Scenic achieves a compilation success rate (CSR) of 100% and framework accuracy (FA) of 80.2%, outperforming four state-of-the-art methods using the same underlying model. The strongest baseline achieves 65.2% CSR and 54.5% FA. Mean scenario quality rises from 70.5% at zero rounds to 79.0% at three and 80.2% at five. Further, Loop2Scenic achieves observed mean SafeBench scores 2.7-14.1% lower than the four baselines on matched queries, averaged over three reinforcement learning policies, indicating more critical scenarios. We further evaluate driving systems on the generated scenarios, extending Scenic-based closed-loop testing from modular systems to vision-language-action driving stacks and from non-reactive to reactive traffic.

</details>

---

### [[20_Research/Papers/具身智能/Learning_from_Failures_via_Privileged_Self-Distillation_in_VLAs_for_Autonomous_Driving|Learning from Failures via Privileged Self-Distillation in VLAs for Autonomous Driving]]

![[assets/2612.02720_figure.png|800]]

- **arXiv**: [2612.02720](https://arxiv.org/abs/2612.02720)
- **PDF**: https://arxiv.org/pdf/2612.02720
- **详细分析**: [[20_Research/Papers/具身智能/Learning_from_Failures_via_Privileged_Self-Distillation_in_VLAs_for_Autonomous_Driving|Learning from Failures via Privileged Self-Distillation in VLAs for Autonomous Driving]]
- **作者**: Milan Ganai, Brett Barkley, Katie Luo, Dragomir Anguelov, Mingxing Tan, Payam Nikdel, Kaylee Burns
- **cs 子类**: cs.AI, cs.CV, cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 1.3（加权：具身智能 0.9，大模型 0.1，机器人 0.3）
- **关联关键词**: Multimodal, Agent, RL

#### 研究背景与动机

《Learning from Failures via Privileged Self-Distillation in VLAs for Autonomous Driving》归入 具身智能、机器人、大模型 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：ELF-VLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Open-source vision-language-action (VLA) models for autonomous driving can make systematic errors on challenging scenarios, and additional supervised training can exacerbate these failures. Privileged self-distillation promises to convert information available at training time into improvements in a deployment-time policy. We introduce CritiqueWheel, a critique-privileged self-distillation framework that uses critiques of a model's failures as privileged supervision for trajectory-producing VLAs. After pretraining a driving VLA, we mine poor trajectory predictions and generate textual critiques with a VLM critic that diagnose each error using the ground-truth trajectory. We use the failed trajectory and critique as privileged context for a teacher, then distill its behavior into a student that receives only deployment-time inputs. To prevent the teacher from over-relying on information unavailable to the student, we introduce a privileged information bottleneck that regularizes it toward the original unprivileged VLA. We find that the most accurate privileged teacher is not the best distillation target, revealing a trade-off between exploiting corrective feedback and preserving distillability. Compared with continued supervised training, standard self-distillation, and variants without informative feedback, our method substantially improves downstream driving metrics. On the WOD-E2E benchmark, CritiqueWheel achieves state-of-the-art rater feedback score; on NAVSIM benchmarks, it improves pseudo-closed-loop planning across multiple VLA backbones and continues to improve over repeated cycles of failure mining. Our results demonstrate that self-distilling corrective critiques can turn privileged information available only during training into improved deployment-time policies, while showing that controlling teacher reliance on this information is important for effective transfer.

</details>

---

### [[20_Research/Papers/具身智能/How_would_you_like_intelligence_in_your_robots_Interdisciplinary_perspectives_on_intelligent_machines_-_Proceedings|How would you like intelligence in your robots? Interdisciplinary perspectives on intelligent machines - Proceedings]]

> 主图未能自动提取，需后续人工补图。

- **arXiv**: [2612.02469](https://arxiv.org/abs/2612.02469)
- **PDF**: https://arxiv.org/pdf/2612.02469
- **详细分析**: [[20_Research/Papers/具身智能/How_would_you_like_intelligence_in_your_robots_Interdisciplinary_perspectives_on_intelligent_machines_-_Proceedings|How would you like intelligence in your robots? Interdisciplinary perspectives on intelligent machines - Proceedings]]
- **作者**: Simona Casini, Giulio Pisaneschi, Andrea Caiti
- **cs 子类**: cs.AI, cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.5（加权：具身智能 0.6，机器人 0.9）
- **关联关键词**: Robotics, EmbodiedAI

#### 研究背景与动机

《How would you like intelligence in your robots? Interdisciplinary perspectives on intelligent machines - Proceedings》归入 机器人、具身智能 方向。该论文围绕 Artificial Intelligence 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：围绕论文提出的建模、算法或系统设计进行实验验证。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：关注鲁棒性或泛化表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

What does it mean for a robot to be intelligent? This workshop strives to answer this question from different perspectives. Although nowadays intelligence in robotics is frequently associated with artificial intelligence and learning-based schemes, intelligent behaviours may also emerge as natural consequences of cognitive processes, robust and optimal control strategies, physical embodiment, morphology, and continuous interaction with the environment. The workshop brings together four nearly complementary viewpoints on robotic intelligence: cognitive intelligence, artificial intelligence, control-theoretic intelligence, and embodied or physical intelligence. Cognitive intelligence frames robotics through the lens of cognitive science, exploring how notions such as perception, representation, reasoning, intentionality, and goal-directed action can contribute to the understanding and design of intelligent robotic systems. Artificial intelligence focuses on the computational and learning mechanisms that support autonomous behaviour. Control-theoretic offers a perspective based on feedback, regulation, robustness, adaptation, and optimality. Embodied or physical intelligence shifts the focus toward the robot's body, morphology, material properties, and interaction with the environment as sources of intelligent behaviour. By bridging these perspectives, we aim to explore how different notions of intelligence can shape the design, analysis, and understanding of robotic systems, thereby contributing to a unified vision for the machines of the future. With this regard, the workshop will address a central question for robotics and intelligent machines: what makes intelligence robotic? Is it located in its internal representations, learning mechanisms, feedback loops, body, or in the interaction among all these potentially orthogonal dimensions?

</details>

---
