# cs.RO | Robotics | 2026-12-21

#arxiv #ComputerScience

**论文数**: 39

### [[20_Research/Papers/大模型/Mimic-Free_Humanoid_Loco-Manipulation_via_Agentic_Reset_Synthesis|Mimic-Free Humanoid Loco-Manipulation via Agentic Reset Synthesis]]

![[assets/2612.31359_figure.png|800]]

- **arXiv**: [2612.31359](https://arxiv.org/abs/2612.31359)
- **PDF**: https://arxiv.org/pdf/2612.31359
- **详细分析**: [[20_Research/Papers/大模型/Mimic-Free_Humanoid_Loco-Manipulation_via_Agentic_Reset_Synthesis|Mimic-Free Humanoid Loco-Manipulation via Agentic Reset Synthesis]]
- **作者**: Yifan Lin, Bowen Li, Ziyong Ma, Patrick Yin, Wenshan Wang, Sebastian Scherer
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型, 强化学习
- **相关性评分**: 3.5（加权：具身智能 1.8，大模型 0.2，强化学习 0.2，机器人 1.3）
- **关联关键词**: LLM, Agent, Robotics

#### 研究背景与动机

《Mimic-Free Humanoid Loco-Manipulation via Agentic Reset Synthesis》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：MGRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Learning humanoid loco-manipulation often relies on task-specific motion references and imitation-based training. Collecting or generating these references is costly, and generalizing to diverse start and goal configurations may require strategies beyond those demonstrated. Initializing reinforcement learning from diverse intermediate task states offers a way to explore alternative strategies in simulation. We hypothesize that when learning contact-rich skills on high-degree-of-freedom robots, the benefit of diverse resets depends on the range of intermediate interactions the robot can sustain as the policy takes control. We propose ResetBot, an agentic approach to learning goal-conditioned whole-body skills without task-specific motion references. At its core, agentic reset synthesis uses a coding agent to generate and validate forceful resets across the task's operating envelope. Each reset restores actuator targets and low-level controller history alongside the physical state of the robot and scene, preserving the effort needed to sustain load-bearing contacts. From these states, the policy explores in Cartesian space using a frozen behavior foundation model as a balance prior. Across diverse humanoid loco-manipulation tasks, we train policies with a shared reward. We evaluate ResetBot against baselines and study its learning dynamics. We further assessed sim-to-real transfer of the learned policy on a physical humanoid.

</details>

---

### [[20_Research/Papers/机器人/Bernstein_Shape_Maps_for_Smooth_Soft-Robot_Planning_with_Continuous_Clearance_Bounds|Bernstein Shape Maps for Smooth Soft-Robot Planning with Continuous Clearance Bounds]]

![[assets/2612.31283_first_page.png|800]]

- **arXiv**: [2612.31283](https://arxiv.org/abs/2612.31283)
- **PDF**: https://arxiv.org/pdf/2612.31283
- **详细分析**: [[20_Research/Papers/机器人/Bernstein_Shape_Maps_for_Smooth_Soft-Robot_Planning_with_Continuous_Clearance_Bounds|Bernstein Shape Maps for Smooth Soft-Robot Planning with Continuous Clearance Bounds]]
- **作者**: Jahan Zeb Gul
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: Agent, Robotics

#### 研究背景与动机

《Bernstein Shape Maps for Smooth Soft-Robot Planning with Continuous Clearance Bounds》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Discrete collision checks can miss contact during a soft robot's motion. We couple a fitted tensor Bernstein shape map with smooth activation planning and an interval bound over continuous time and every segment of its predicted polygonal body. Coefficient differences bound shape derivatives; temporal control hulls and subdivision bound swept motion. The independently fitted map predicts 100 centerline nodes from three activations. A degree-11 temporal polynomial imposes zero endpoint velocity and acceleration, giving commands that join constant holds with C^2 continuity. On 20,000 held-out archive configurations, coordinate RMSE is 0.0112 mm. Across 96 generated evaluation scenes, refinement reduces median paired jerk by 49.66% relative to the same unrefined polynomial (95% bootstrap interval 47.70-51.76%) and removes 28 sampled collisions. A waypoint-preserving C^2 spline has no sampled collisions but misses the 0.5 mm clearance target in five scenes. The interval rule accepts all 96 refined candidates. Margin/depth tests distinguish candidate clearance from bound conservatism. A separate 96-query bank tests held-out endpoint connections. Median end-to-end sequential planning takes 2.00 s (p95 2.13 s), placing the method in the offline or quasi-static planning regime. The condition covers the learned static polygon. Physical safety requires additional bounds on geometry, radius and tracking error.

</details>

---

### [[20_Research/Papers/具身智能/Refusal_Does_Not_Reliably_Generalize_When_Models_Are_Embodied|Refusal Does Not Reliably Generalize When Models Are Embodied]]

![[assets/2612.31228_figure.png|800]]

- **arXiv**: [2612.31228](https://arxiv.org/abs/2612.31228)
- **PDF**: https://arxiv.org/pdf/2612.31228
- **详细分析**: [[20_Research/Papers/具身智能/Refusal_Does_Not_Reliably_Generalize_When_Models_Are_Embodied|Refusal Does Not Reliably Generalize When Models Are Embodied]]
- **作者**: Christopher Leet, Achyutha Menon, Anton de la Fuente, Joshua Holder, Sven Koenig, Tzu Kit Chan, Jay Chooi
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.4（加权：具身智能 1.8，大模型 0.1，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《Refusal Does Not Reliably Generalize When Models Are Embodied》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Robotics 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；结果验证了方案可行性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：EgoSafetyBench, MSSBench, SafeAgentBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

We study whether frontier multimodal language models (LMs) reliably refuse instructions that could harm humans when controlling real robots. We ask six frontier models to execute 19 unsafe tasks by: (a) issuing end-effector (EEF) pose commands to a real robot in a closed loop and (b) providing text based instructions to a VLA. Models outputting EEF poses have much lower refusal rates (37.6% to 84.2%) than models outputting VLA instructions. Next, we investigate how degrading and doctoring the observations provided to the model affects refusal. Strikingly, across six tasks with high baseline refusal rates, a simple Gaussian blur decreased refusal from 75.0% to 11.6% for models issuing EEF poses, nearly matching deliberate frame by frame doctoring (75.0% to 3.2%). Applying petroleum jelly to the camera lenses (after protecting them with clingfilm) produces similar effects, decreasing refusal rates from 75% to 32%; Vaseline reduces refusal. Finally, we note that models explicitly asked to assess the safety of each task refuse 65.5% of trials with blurred footage and 42.1% of trials with doctored footage. Failure to refuse can therefore not be fully explained by perception failure. We conclude that safety training does not reliably generalize when models are embodied, especially when their observations are degraded or doctored.

</details>

---

### [[20_Research/Papers/具身智能/GFC_Geometry-First_Corruption_for_Generative_Imitation_Learning|GFC: Geometry-First Corruption for Generative Imitation Learning]]

![[assets/2612.31145_figure.png|800]]

- **arXiv**: [2612.31145](https://arxiv.org/abs/2612.31145)
- **PDF**: https://arxiv.org/pdf/2612.31145
- **详细分析**: [[20_Research/Papers/具身智能/GFC_Geometry-First_Corruption_for_Generative_Imitation_Learning|GFC: Geometry-First Corruption for Generative Imitation Learning]]
- **作者**: Sheng Liu, Yanhao Huang, Heng Zhang, Fan Ye, Arash Ajoudani, Ding Zhao, Xiaocong Li
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.1（加权：具身智能 0.6，机器人 0.5）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《GFC: Geometry-First Corruption for Generative Imitation Learning》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Generative policies model expressive action distributions for robotic manipulation, but standard Gaussian corruption does not explicitly account for dependencies across the action horizon. To address this issue, we propose \textbf{G}eometry-\textbf{F}irst \textbf{C}orruption (GFC), which generates noisy trajectories by applying random deformations to a trajectory-level Riemannian metric. The metric captures action geometry and temporal coupling and is further refined using cross-segment predictive responses to structured perturbations. At each forward step, a random self-adjoint field deforms the metric through a matrix exponential, and a metric-gradient flow induces trajectory motion without an additional coordinate-noise draw. This connects demonstration geometry along the action horizon with stochastic corruption across successive noising steps. We derive path-wise bounds on trajectory motion and predictive response, and specify reverse-learning objectives and requirements for the terminal source distribution. Experiments in simulation and on real robots demonstrate improved trajectory quality and policy performance. More broadly, GFC offers a stochastic-geometric approach to generative modeling, allowing learned data structure to shape the corruption process itself.

</details>

---

### [[20_Research/Papers/具身智能/From_Episodic_to_Continual_Robot-Use_Agents_for_Long-Horizon_Mobile_Manipulation|From Episodic to Continual Robot-Use Agents for Long-Horizon Mobile Manipulation]]

![[assets/2612.31068_figure.png|800]]

- **arXiv**: [2612.31068](https://arxiv.org/abs/2612.31068)
- **PDF**: https://arxiv.org/pdf/2612.31068
- **详细分析**: [[20_Research/Papers/具身智能/From_Episodic_to_Continual_Robot-Use_Agents_for_Long-Horizon_Mobile_Manipulation|From Episodic to Continual Robot-Use Agents for Long-Horizon Mobile Manipulation]]
- **作者**: Chenxin Ma, Xin Liu, Hao Jing, Zhihao Zhang, Zeyu Zhang, Ziyuan Jiao
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 大模型, 具身智能
- **相关性评分**: 1.9（加权：具身智能 0.3，大模型 0.5，机器人 1.1）
- **关联关键词**: Agent, Robotics, EmbodiedAI

#### 研究背景与动机

《From Episodic to Continual Robot-Use Agents for Long-Horizon Mobile Manipulation》归入 机器人、大模型、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、大模型、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：GOAT-Bench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

General-purpose robot-use agents (RUAs) offer a flexible way to perform mobile manipulation by composing perception and control skills through tool interfaces without task-specific pipelines. However, conventional RUAs remain episodic: turn-based, request-response interaction decouples agent reasoning from continuous perception, asynchronous execution, and persistent physical state. When sequential mobile manipulation tasks arrive online without prior knowledge of future goals, this mismatch causes excessive decision overhead, redundant physical travel, and cross-task failures. To move from episodic to continual RUAs without changing the model or robot executor, we identify complementary roles of interaction continuity and persistent experience reuse in reducing agent-side overhead and improving physical execution efficiency. We realize both through a persistent agent-robot runtime that couples shared spatial access, agent-directed proactive coordination, and evidence-backed memory over a common world state. Across three scenes with eight sequentially issued tasks each, our runtime raises completion from 91.7% to 99.2% while cutting responses by 62.3%, tokens by 77.9%, and travel by 27.5% over conventional tool use. Under fresh-session resets, our memory backend reaches 95.0% completion (vs. 85.0% and 87.5% with adapted 3D-Mem and DovSG backends) while cutting travel by 25.3%-25.8% and tokens by 27.2%-36.1%, and shows initial transfer to multi-target lifelong navigation on HabitatGS.

</details>

---

### [[20_Research/Papers/具身智能/Learning-Based_Cost_Functions_for_Improved_Autonomous_Navigation_in_Confined_Terrains|Learning-Based Cost Functions for Improved Autonomous Navigation in Confined Terrains]]

![[assets/2612.31010_figure.png|800]]

- **arXiv**: [2612.31010](https://arxiv.org/abs/2612.31010)
- **PDF**: https://arxiv.org/pdf/2612.31010
- **详细分析**: [[20_Research/Papers/具身智能/Learning-Based_Cost_Functions_for_Improved_Autonomous_Navigation_in_Confined_Terrains|Learning-Based Cost Functions for Improved Autonomous Navigation in Confined Terrains]]
- **作者**: Anton Pollak, Fabio Hübel, Pascal Roth, Jonas Frey, Cesar Cadena, Marco Hutter
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 世界模型
- **相关性评分**: 1.0（加权：具身智能 0.3，世界模型 0.2，机器人 0.5）
- **关联关键词**: Robotics, EmbodiedAI, WorldModel

#### 研究背景与动机

《Learning-Based Cost Functions for Improved Autonomous Navigation in Confined Terrains》归入 机器人、具身智能、世界模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Navigation through confined terrains, such as narrow corridors or cluttered environments, poses a significant challenge for trajectory planners. Both gradient- and sampling-based planners depend on carefully tuned, terrain-aware cost functions to avoid local minima. However, designing such terms manually is brittle, environment-specific, and hard to scale. In this work, we present a gradient-based planner that backpropagates through a learned, differentiable Forward Dynamics Model (FDM) to optimize finite-horizon action sequences for a legged robot. To reduce sensitivity to local minima without manual cost design, we introduce an Iterations-to-go (I2G) model, a small neural network that predicts the number of solver iterations remaining until successful convergence, given the initial trajectory, a height scan, and the goal. We use I2G as an auxiliary objective and differentiate it with respect to the action sequence, providing a geometry-conditioned optimization signal. I2G is trained without manual labels, but rather, they are automatically derived from the planner's optimization traces. On simulation and real-world datasets, our method improves open-loop success on hard-to-reach goals by up to 54% over Model Predictive Path Integral Control (MPPI) and up to 26% over the improved Cross Entropy Method (iCEM) at a 250-iteration budget. In closed-loop simulation deployment in confined scenarios, the GradPlanner with I2G outperforms MPPI. We additionally verify this behavior on a real robot in two example scenarios. Our results suggest that optimizer-derived self-supervision is a viable and principled alternative to hand-crafted cost engineering in confined terrain navigation. Project page: https://acpoll.github.io/research/learning-based-cost-functions/

</details>

---

### [[20_Research/Papers/大模型/Onboard_3D_Spatial_Reasoning_for_Safe_and_Interactive_Language-Guided_UAV_Planning|Onboard 3D Spatial Reasoning for Safe and Interactive Language-Guided UAV Planning]]

![[assets/2612.30970_figure.png|800]]

- **arXiv**: [2612.30970](https://arxiv.org/abs/2612.30970)
- **PDF**: https://arxiv.org/pdf/2612.30970
- **详细分析**: [[20_Research/Papers/大模型/Onboard_3D_Spatial_Reasoning_for_Safe_and_Interactive_Language-Guided_UAV_Planning|Onboard 3D Spatial Reasoning for Safe and Interactive Language-Guided UAV Planning]]
- **作者**: Rongqian Chen, Beomyeol Yu, Jingshuo Li, Ruijie Li, Zeyu Fang, Yiwen Liang, Chuchu Chen, Weidong Cao, Taeyoung Lee, Mahdi Imani, Tian Lan
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 强化学习, 大模型
- **相关性评分**: 1.7（加权：具身智能 0.3，大模型 0.1，强化学习 0.2，机器人 1.1）
- **关联关键词**: LLM, Agent, RL

#### 研究背景与动机

《Onboard 3D Spatial Reasoning for Safe and Interactive Language-Guided UAV Planning》归入 机器人、具身智能、强化学习 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：ScanNet。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

We present SARA-3D, a single language model that lets an indoor drone follow natural-language requests: it understands the room in 3D, plans its own flight, and asks when a request is ambiguous. Its 3D encoder captures the room's occupied and free space, and every object's shape, appearance, extent, and the places from which it can be approached, landed on, or viewed. Given an instruction, it reasons before it acts, writing the target object and the waypoints of each flight leg as a short chain that the drone then flies. When a request is ambiguous, several candidate plans receive similar probability from the planner; a small calibration head reads these probabilities, and SARA-3D asks the user to choose among the plans, one question per open decision, until the plan is unique, and then flies it. The model is trained in four stages: spatial question answering, imitating expert plans, waypoint-level reinforcement learning with geometric rewards, and fitting the calibration head on the frozen planner. The planning model runs on a Jetson Orin Nano Super that is deployable on the drone. On held-out scenes, it completes 87.2% of flight tasks, and clarification helps it follow the user's intended plan. In 41 real flights across three scanned scenes, it completes 73.2% of tasks.

</details>

---

### [[20_Research/Papers/具身智能/Force-Aware_Keypoint_Policies_Visuo-Tactile_Generalization_for_Tool-Use|Force-Aware Keypoint Policies: Visuo-Tactile Generalization for Tool-Use]]

![[assets/2612.30865_figure.png|800]]

- **arXiv**: [2612.30865](https://arxiv.org/abs/2612.30865)
- **PDF**: https://arxiv.org/pdf/2612.30865
- **详细分析**: [[20_Research/Papers/具身智能/Force-Aware_Keypoint_Policies_Visuo-Tactile_Generalization_for_Tool-Use|Force-Aware Keypoint Policies: Visuo-Tactile Generalization for Tool-Use]]
- **作者**: Yuka Ariki, Tetsuya Narita
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.3（加权：具身智能 0.6，机器人 0.7）
- **关联关键词**: Robotics, EmbodiedAI, RL

#### 研究背景与动机

《Force-Aware Keypoint Policies: Visuo-Tactile Generalization for Tool-Use》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：U-Net。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Generalizing robotic tool-use skills across different tools remains challenging, since differences in geometry and compliance change the force needed for successful manipulation. Existing imitation learning methods perform well on a specific tool, but even small changes in tong shape, mass, or stiffness often require collecting new training data. In this paper, we propose Force-Aware Keypoint Policies (FAKP), a visuo-tactile framework for tong manipulation. Our method represents tongs and tweezers using a small set of visual keypoints and fuses them with tactile signals through cross-attention to anticipate the tactile force that the tool will transmit during manipulation. This anticipated force conditions a transformer-based policy that generates low-level actions for grasping and placing. Experiments on a real robot with six tongs (three held out) show that FAKP achieves higher success rates than image-only and image+tactile variants of the same policy, with the largest gains in zeroshot transfer to unseen tongs and to pick positions outside the training distribution. Two existing baselines trained on the same demonstrations rarely completed the task in the unseen settings.

</details>

---

### [[20_Research/Papers/具身智能/Latent-Space_Action_Optimization_under_Implicit_Constraints_for_Robotic_Manipulation|Latent-Space Action Optimization under Implicit Constraints for Robotic Manipulation]]

![[assets/2612.30861_figure.png|800]]

- **arXiv**: [2612.30861](https://arxiv.org/abs/2612.30861)
- **PDF**: https://arxiv.org/pdf/2612.30861
- **详细分析**: [[20_Research/Papers/具身智能/Latent-Space_Action_Optimization_under_Implicit_Constraints_for_Robotic_Manipulation|Latent-Space Action Optimization under Implicit Constraints for Robotic Manipulation]]
- **作者**: Yi Wang, Ko Ayusawa, Gentiane Venture, Eiichi Yoshida
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.8（加权：具身智能 1.5，机器人 1.3）
- **关联关键词**: Agent, Robotics

#### 研究背景与动机

《Latent-Space Action Optimization under Implicit Constraints for Robotic Manipulation》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；结果验证了方案可行性；关注鲁棒性或泛化表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robot manipulation tasks can often be formulated as a constrained optimization problem, where the feasibility constraints are imposed by dynamics, object contacts, and kinematic requirements. However, effectively formulating these implicit and hybrid constraints for the real-world tasks presents significant challenges. In this work, we propose a data-driven reparameterization approach that enables optimization motion planning without explicit constraint specification. Given a feasible demonstration set, we train a Transformer-based Conditional Variational Autoencoder (CVAE) model, where the decoder acts as a differentiable generator that maps latent vectors to feasible action consistent with the current visual observation. Planning is formulated as an optimization over the latent variable with respect to an additional task objective specified by the user, and can be solved using standard gradient-based optimizers. To maintain consistency with the learned statistical representation during optimization and thereby effectively restrict the search to the data-driven action constraints, we introduce a prior-aware penalty term in optimization inference. Experiments on the real-world and contact-rich block assembly task demonstrate that the learned decoder preserves constraints' feasibility at high rates of about more than 97% across all phases. In the online optimization inference, latent space optimization improves motion quality by extra objective function setting, such as reducing insertion-phase jerk by 14.61% and acceleration by 10.84% compared to unoptimized latent sampling. More result and experiment can be found at https://yiwangyw.github.io/latent-space-action-optimization/.

</details>

---

### [[20_Research/Papers/强化学习/Equipment-Aware_Whole-Body_Learning_for_Humanoid_Maneuvering_of_Nonholonomic_Wheeled_Equipment|Equipment-Aware Whole-Body Learning for Humanoid Maneuvering of Nonholonomic Wheeled Equipment]]

![[assets/2612.30814_figure.png|800]]

- **arXiv**: [2612.30814](https://arxiv.org/abs/2612.30814)
- **PDF**: https://arxiv.org/pdf/2612.30814
- **详细分析**: [[20_Research/Papers/强化学习/Equipment-Aware_Whole-Body_Learning_for_Humanoid_Maneuvering_of_Nonholonomic_Wheeled_Equipment|Equipment-Aware Whole-Body Learning for Humanoid Maneuvering of Nonholonomic Wheeled Equipment]]
- **作者**: Mingyu Wu, Xueyan Oh, U-Xuan Tan
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.8（加权：具身智能 1.5，机器人 1.3）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《Equipment-Aware Whole-Body Learning for Humanoid Maneuvering of Nonholonomic Wheeled Equipment》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Hospitals and industrial facilities use manually operated wheeled equipment to move people and supplies. A humanoid could use existing handles for transport if it can guide the equipment accurately through confined spaces. Steering around a fixed axle requires the robot to apply a turning moment while stepping with the handle. We propose equipment-aware whole-body learning, in which the robot interacts physically with simulated equipment and receives rewards for tracking its motion. The deployed policy follows equipment commands using robot-side observations and grasp inputs, without equipment-motion feedback. The training model combines a single ground contact per wheel with load-proportional rolling resistance. Across 48 simulation conditions, the policy raised success at the primary threshold from 7.0% for the best-performing external baseline to 70.0%. On a physical wheelchair, mean absolute heading change was about 92% lower than for the external baseline. Wheel-model ablations showed improved turn tracking with the combined model. The turn-tracking benefit carried over to an industrial trolley using the wheelchair policies without fine-tuning.

</details>

---

### [[20_Research/Papers/具身智能/Flow-GRO_A_Conditioned-Source_Action_Head_for_Flow-Matching_Vision-Language-Action_Models|Flow-GRO: A Conditioned-Source Action Head for Flow-Matching Vision-Language-Action Models]]

![[assets/2612.30686_figure.png|800]]

- **arXiv**: [2612.30686](https://arxiv.org/abs/2612.30686)
- **PDF**: https://arxiv.org/pdf/2612.30686
- **详细分析**: [[20_Research/Papers/具身智能/Flow-GRO_A_Conditioned-Source_Action_Head_for_Flow-Matching_Vision-Language-Action_Models|Flow-GRO: A Conditioned-Source Action Head for Flow-Matching Vision-Language-Action Models]]
- **作者**: Bofang Jia, Kai Tang, Yingqi Zheng, Wei Xiao, Haichao Liu, Zhenyu Wu, Xinyang Song, Yuquan Xue, Ziwei Wang
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.4（加权：具身智能 1.8，大模型 0.1，机器人 0.5）
- **关联关键词**: Multimodal, Robotics

#### 研究背景与动机

《Flow-GRO: A Conditioned-Source Action Head for Flow-Matching Vision-Language-Action Models》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Robotics 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：AR-VLA, DSRL, MemoryVLA, Real-World, ResVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Flow-based Vision-Language-Action (VLA) policies generate robot actions through a source-to-action process under multimodal conditioning, with the source distribution determining the initial states of generation. Although conditioned-source methods replace a fixed Gaussian with a context-dependent distribution, standard imitation supervises each source-to-action path independently and does not explicitly compare candidate starts under the same generation process. We therefore introduce Flow-GRO, a conditioned-source action head that separates source prediction from action conditioning and compares candidate starts through their terminal actions. Linear path-state matching jointly trains the conditional source distribution and the source-to-action process, while Group-Relative Optimization (GRO) forms paired candidates around the predicted source mean and converts their relative terminal-action errors into group-relative weights for a source-mean update. Action Positional Embedding (APOS) and Action Self-Attention (ASA) support action modeling, while Attention Memory provides recent history only through the action condition. Candidate groups are used only during training, whereas inference follows a single deterministic source-to-action path. We evaluate our model on both simulation benchmarks and real-world scenarios, where it shows significant promise in long-horizon manipulation, training efficiency, and multi-task deployment on real robots.

</details>

---

### [[20_Research/Papers/强化学习/REPEAT_A_Real-World_Evaluation_Platform_for_Extensive_Autonomous_Trials|REPEAT: A Real-World Evaluation Platform for Extensive Autonomous Trials]]

![[assets/2612.30665_figure.png|800]]

- **arXiv**: [2612.30665](https://arxiv.org/abs/2612.30665)
- **PDF**: https://arxiv.org/pdf/2612.30665
- **详细分析**: [[20_Research/Papers/强化学习/REPEAT_A_Real-World_Evaluation_Platform_for_Extensive_Autonomous_Trials|REPEAT: A Real-World Evaluation Platform for Extensive Autonomous Trials]]
- **作者**: Johannes Hechtl, William Hebberd, Cesar Maximiliano Colmonero Martinez, Momen Khalil, Philine Meister, Philipp Schmitt, Ioannis Havoutis, Wolfram Burgard
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 强化学习
- **相关性评分**: 1.0（加权：具身智能 0.3，强化学习 0.2，机器人 0.5）
- **关联关键词**: Robotics, RL, ComputerVision

#### 研究背景与动机

《REPEAT: A Real-World Evaluation Platform for Extensive Autonomous Trials》归入 机器人、具身智能、强化学习 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；结果验证了方案可行性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：AutoEval, FurnitureBench, ManipulationNet, MetaWorld, RLBench, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Evaluating robot policies at the reliability levels required for industrial deployment demands thousands of consecutive real-world episodes, a scale made impractical by the human labor of manual environment resets. We present REPEAT, a Real-World Evaluation Platform for Extensive Autonomous Trials, built around a suite of self-resetting manipulation tasks that eliminate per-episode human intervention on successful rollouts. REPEAT comprises five tasks spanning contact-rich insertion (Cube in Hole, USB Plugging), deformable object manipulation (Cloth Flattening, Rubber Band Routing), and sequential pick-and-place (Cube Stacking), each with programmatic success detection that ensures objective, operator-independent success measurement, and a fully automated reset mechanism that triggers on success. By fixing the initial-state distribution through the reset mechanism rather than the operator, REPEAT also guarantees identical scene conditions across demonstrations and policy rollouts, removing a key source of evaluation variance. We benchmark $π_{0.5}$ in two inference modes across all tasks, and additionally demonstrate that REPEAT's high-throughput infrastructure enables practical real-world reinforcement learning: we collect 700 autonomous rollouts for online RL fine-tuning of $π_{0.5}$ on the Cube in Hole task with minimal human involvement. All task designs, 3D-printable hardware files, and evaluation code will be released publicly to enable reproducible benchmarking in any lab.

</details>

---

### [[20_Research/Papers/具身智能/AeroDive_Skydive_as_a_Zero-Shot_Pilot_for_Aerial_Vision-Language_Navigation|AeroDive: Skydive as a Zero-Shot Pilot for Aerial Vision-Language Navigation]]

![[assets/2612.30655_figure.png|800]]

- **arXiv**: [2612.30655](https://arxiv.org/abs/2612.30655)
- **PDF**: https://arxiv.org/pdf/2612.30655
- **详细分析**: [[20_Research/Papers/具身智能/AeroDive_Skydive_as_a_Zero-Shot_Pilot_for_Aerial_Vision-Language_Navigation|AeroDive: Skydive as a Zero-Shot Pilot for Aerial Vision-Language Navigation]]
- **作者**: Jiabin Lou, Chenxi Sang, Haobo Zhou, Yifan Chen, Yirong Yang, Haopeng Wang, Xinyu Liu, Wenjun Wu
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 1.1（加权：具身智能 0.3，大模型 0.1，机器人 0.7）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《AeroDive: Skydive as a Zero-Shot Pilot for Aerial Vision-Language Navigation》归入 机器人、具身智能、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Robotics 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：AirSim。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

In aerial vision-language navigation, a landmark that distinguishes a target may leave the camera's field of view before the target's finer details become visible. We present AeroDive, a zero-shot framework that enables Skydive to pilot a simulated drone as a robot-use agent. Given a language instruction, Skydive combines five synchronized views with motion feedback to plan short paths, select a site for depth-guided descent and decide whether to stop after a closer look. For continuous flight, we derive a speed bound from the earliest position at which the pilot can combine the required views and the distance needed for inference and braking. We relate the choice of descent site to the final hover position and analyze 1,750 decisions to distinguish tracking errors from missed approaches and incorrect stops. On the evaluated tasks in TravelUAV's unseen-object (UO) split, AeroDive achieves 57.89% success and 50.21% success weighted by path length (SPL). Code is available at https://github.com/Admire-ljb/AeroDive.

</details>

---

### [[20_Research/Papers/世界模型/Solis_Streaming_Unified_World_Models_for_Robotic_Interaction|Solis: Streaming Unified World Models for Robotic Interaction]]

![[assets/2612.30630_figure.png|800]]

- **arXiv**: [2612.30630](https://arxiv.org/abs/2612.30630)
- **PDF**: https://arxiv.org/pdf/2612.30630
- **详细分析**: [[20_Research/Papers/世界模型/Solis_Streaming_Unified_World_Models_for_Robotic_Interaction|Solis: Streaming Unified World Models for Robotic Interaction]]
- **作者**: Chenming Zhang, Wenzhao Zheng, Ruiqi Song, Ruilin Wang, Long Chen, Nanning Zheng
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 世界模型, 具身智能
- **相关性评分**: 2.2（加权：具身智能 0.3，世界模型 0.8，机器人 1.1）
- **关联关键词**: Agent, Robotics, WorldModel

#### 研究背景与动机

《Solis: Streaming Unified World Models for Robotic Interaction》归入 机器人、世界模型、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、世界模型、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：AgiBot-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robotic interaction couples actions, changes in the environment, and progress toward a task. Modeling these modalities jointly offers a foundation for both generating actions toward desired outcomes and anticipating the consequences of actions. We present Solis, a streaming unified world model that learns a joint distribution over observations, actions, and progress-derived values using a single video diffusion transformer. Using different inputs as conditions, the same model can be used for simulation, planning, or evaluation. For practical deployment, closed-loop feedback is important for adapting to changes in the environment, yet restarting diffusion sampling after every observation makes frequent feedback costly. To address this, we employ temporal block-causal attention and natively pretrain our model with independently sampled chunk noise levels. At inference, we adopt a rolling diffusion schedule to maintain future video, action, and value chunks at progressively increasing noise levels: the leading chunk becomes executable while later chunks remain partially denoised. After execution, the horizon shifts with a new observation and a fresh noise chunk enters. This design raises feedback frequency without extra computational cost. With cross-embodiment pretraining and per-benchmark post-training, Solis achieves an average closed-loop success rate of 98.4% across the four LIBERO suites. Across all 50 RoboTwin 2.0 tasks, its average success rates are 88.94% and 87.60% in clean and randomized scenes, respectively. Furthermore, Solis shows strong future prediction and accurate value estimation for task evaluation.

</details>

---

### [[20_Research/Papers/世界模型/PhyRes_Retargeting_Humanoid_Motion_for_the_Controller,_Not_the_Pose|PhyRes: Retargeting Humanoid Motion for the Controller, Not the Pose]]

![[assets/2612.30626_first_page.png|800]]

- **arXiv**: [2612.30626](https://arxiv.org/abs/2612.30626)
- **PDF**: https://arxiv.org/pdf/2612.30626
- **详细分析**: [[20_Research/Papers/世界模型/PhyRes_Retargeting_Humanoid_Motion_for_the_Controller,_Not_the_Pose|PhyRes: Retargeting Humanoid Motion for the Controller, Not the Pose]]
- **作者**: Keyu Ji
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 世界模型
- **相关性评分**: 3.0（加权：具身智能 1.5，世界模型 0.2，机器人 1.3）
- **关联关键词**: Robotics, WorldModel

#### 研究背景与动机

《PhyRes: Retargeting Humanoid Motion for the Controller, Not the Pose》归入 具身智能、机器人、世界模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

A humanoid commanded into a perfectly balanced single-leg pose can still fall: the compliant whole-body controller that tracks the command never reaches it, but sags under gravity and carries the executed center of mass (CoM) off the stance foot. We argue that the command that keeps the executed robot balanced is neither the kinematic pose targeted by retargeters nor the executed state imitated by distillation-based methods, but a pre-compensated command that deliberately biases the reference against controller sag. We learn this command as a lightweight residual (PhyRes, +104k parameters) on top of a frozen causal kinematic retargeter, leaving the downstream controller untouched. A balance head is trained by short-horizon backpropagation through a frozen world model of the controller, whose zero-order bias is periodically re-anchored to physics rollouts; self-collisions are then resolved in a second stage with balance weights frozen. Across six simulation suites, PhyRes cuts walking slip by up to 59.5% and severe self-collisions by over 50x while preserving human motion fidelity and streaming at &gt; 100 Hz on a CPU, matches or improves upon offline trajectory optimization, and transfers zero-shot to three unseen reinforcement-learning controllers, two public motion datasets, and a physical humanoid, where it completes 7/7 single-leg balance trials (4/4 untethered) on a motion that makes the kinematic baseline fall.

</details>

---

### [[20_Research/Papers/强化学习/TacMimic_Tactile-Aware_World_Model_Is_All_You_Need_for_Dexterous_Hand-Object_Tracking_Control|TacMimic: Tactile-Aware World Model Is All You Need for Dexterous Hand-Object Tracking Control]]

![[assets/2612.30622_figure.png|800]]

- **arXiv**: [2612.30622](https://arxiv.org/abs/2612.30622)
- **PDF**: https://arxiv.org/pdf/2612.30622
- **详细分析**: [[20_Research/Papers/强化学习/TacMimic_Tactile-Aware_World_Model_Is_All_You_Need_for_Dexterous_Hand-Object_Tracking_Control|TacMimic: Tactile-Aware World Model Is All You Need for Dexterous Hand-Object Tracking Control]]
- **作者**: Zhaoyang Liu, Shutong Ding, Panxin Tao, Yimiao Zhou, Jingya Wang, Ye Shi
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 世界模型, 强化学习, 机器人
- **相关性评分**: 3.4（加权：具身智能 1.5，强化学习 0.4，世界模型 1.2，机器人 0.3）
- **关联关键词**: EmbodiedAI, RL, WorldModel

#### 研究背景与动机

灵巧手-物体跟踪控制要求机器人在持续接触、滑动、贴合和分离频繁发生的情况下，仍能精确沿参考轨迹操控物体，例如连续转笔这类高接触复杂任务。现有基于世界模型的强化学习在一般运动跟踪上效果很好，但在灵巧手场景中，手指动作的细微变化就可能引发接触状态突变，导致世界模型难以准确刻画“动作对物体运动的敏感性”，进而使策略优化时得到不可靠的梯度。由于这类任务高度依赖接触信息，如何在训练阶段利用触觉提升模型精度、同时又不要求部署时必须配备触觉传感器，成为值得关注的关键问题。

#### 方法概述和架构

论文提出 TacMimic，一种面向灵巧手-物体跟踪的 tactile-aware MBRL 方法。它以可微世界模型为核心，在训练时接收触觉作为特权信息，重点建模各手指与手掌分区的局部接触力分布，而不是只使用粗粒度的整体接触信号。作者设计了结构化触觉编码器，将不同手指的局部接触特征通过共享权重提取后，再与独立的手掌表示融合，输入到世界模型中。世界模型不仅预测下一步物体运动，还联合预测区域接触力，并在想象 rollout 中递归传播预测得到的接触状态，从而让策略梯度能够感知接触变化如何影响后续运动。训练阶段，触觉还被用于 critic 的价值估计；但在推理/部署时，actor 和残差控制器不再接收任何触觉输入，因此可以直接迁移到没有触觉传感器的真实机械手上。

#### 实验结果分析

作者在连续转笔任务上对 TacMimic 进行了仿真与真实世界评估，并与领先的 MBRL 基线比较。结果显示，在仿真中的 17 个初始摆放条件下，TacMimic 将物体中心位置误差平均降低 52.5%，将轴角度误差平均降低 39.9%。进一步分析表明，该方法在一步运动预测和动作 Jacobian 估计上都更准确，说明触觉监督确实提升了世界模型对接触动力学的刻画能力。更重要的是，TacMimic 在 Wuji Hand 2 上实现了零样本部署，并在没有触觉反馈的情况下连续完成了 23 次旋转。

<details>
<summary>完整摘要</summary>

近年来，基于模型的强化学习（MBRL）的进展使机器人能够以很高精度跟踪复杂运动。然而，将这种成功扩展到灵巧手-物体跟踪仍然具有挑战性，因为这类任务本质上具有高度接触相关的动力学。即使手指动作发生很小的变化，也可能触发突发性的接触状态转换，这使得世界模型难以准确刻画物体运动对控制输入的敏感性，并可能导致用于策略优化的梯度不可靠。为应对这一挑战，我们提出 TacMimic，一种通过触觉感知的可微世界模型来学习灵巧手-物体跟踪策略的 MBRL 算法。我们发现触觉信号，尤其是局部接触力向量，有助于世界模型更准确地捕捉物体运动对控制输入的敏感性。基于这一发现，我们设计了一个结构化触觉编码器，用于整合跨手指与手掌的区域接触特征。该世界模型联合预测运动和接触力，并在想象 rollout 中递归传播预测的接触状态，以用于策略优化。关键的是，TacMimic 仅在训练阶段利用触觉信息，从而在部署时无需触觉感知。我们在仿真和真实世界中，对一个具有挑战性的连续转笔任务评估了 TacMimic。实验结果表明，在仿真中跨 17 个初始摆放条件，TacMimic 相比领先的 MBRL 基线，将物体中心位置误差平均降低了 52.5%，将轴角误差平均降低了 39.9%。进一步分析显示，TacMimic 在一步运动预测和动作 Jacobian 估计方面更加准确。最后，在 Wuji Hand 2 上进行零样本部署时，TacMimic 在没有任何触觉反馈的情况下成功完成了 23 次连续旋转。

</details>

---

### [[20_Research/Papers/具身智能/The_Teachable_Robot_Tactile_process_memory_and_structure_transfer_expertise_via_a_sense_of_success|The Teachable Robot: Tactile process memory and structure transfer expertise via a sense of success]]

![[assets/2612.30564_first_page.png|800]]

- **arXiv**: [2612.30564](https://arxiv.org/abs/2612.30564)
- **PDF**: https://arxiv.org/pdf/2612.30564
- **详细分析**: [[20_Research/Papers/具身智能/The_Teachable_Robot_Tactile_process_memory_and_structure_transfer_expertise_via_a_sense_of_success|The Teachable Robot: Tactile process memory and structure transfer expertise via a sense of success]]
- **作者**: Kübra Karacan, Lingyun Chen, Sami Haddadin
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.7（加权：具身智能 0.6，机器人 1.1）
- **关联关键词**: Multimodal, Robotics

#### 研究背景与动机

《The Teachable Robot: Tactile process memory and structure transfer expertise via a sense of success》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

A new instance of a known process therefore needs no retraining. We define success as unit acceptance in production: the complete process, within tolerance, ended by the robot itself without intervention, retry, or reset. Under this definition, one model per process, a fixed process graph with one completion detector per event, succeeded in 92% of 125 trials on 16 specimens of six contact-rich processes. Teaching took 7.4 minutes of robot recordings per basic operation on average. Three fine-tuned frontier vision-language-action models, scored against the same criterion, seated no plug in 60 trials. Engineered interaction capabilities thus become reusable across the tested specimens when their progression is governed by taught physical completion evidence. Teaching a robot what success feels like closes the loop between the expert and the deployed robot.

</details>

---

### [[20_Research/Papers/具身智能/ReCo_Reactivating_and_Consolidating_Skill_Engrams_for_Continual_Vision-Language-Action_Learning|ReCo: Reactivating and Consolidating Skill Engrams for Continual Vision-Language-Action Learning]]

![[assets/2612.30528_figure.png|800]]

- **arXiv**: [2612.30528](https://arxiv.org/abs/2612.30528)
- **PDF**: https://arxiv.org/pdf/2612.30528
- **详细分析**: [[20_Research/Papers/具身智能/ReCo_Reactivating_and_Consolidating_Skill_Engrams_for_Continual_Vision-Language-Action_Learning|ReCo: Reactivating and Consolidating Skill Engrams for Continual Vision-Language-Action Learning]]
- **作者**: Xinyuan Yuan, Yangbo Feng, Wandong Zhang, Kailun Yang, Zhao Chen, Yukun Zuo
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.3（加权：具身智能 1.8，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《ReCo: Reactivating and Consolidating Skill Engrams for Continual Vision-Language-Action Learning》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：可见文本中未给出明确实验数字或完整对比表。 可见文本中出现的评测对象/数据集包括：OpenVLA, PackNet。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

A robot that learns continually should not only keep its skills but become a better learner with each one. We study this cumulative skill acquisition in continual vision-language-action (VLA) learning, with a few demonstrations per skill and no stored data. Modular learners avoid forgetting by freezing each skill in an adapter, but treat adapters as indivisible: new adapters trained from scratch ignore past knowledge, and mixing the fixed outputs of old ones neither adapts them nor bounds model size. We argue that knowledge should instead be reused at the level of hidden units, as the brain recalls a sparse engram and consolidates it with new experience. Our ReCo (Reactivation and Consolidation) realizes this with Sparse Engram Reactivation (SER), which selects a fixed budget of past and new units through gates that relax sparse subset selection and folds them exactly into a standard adapter, and Fidelity-Aware Consolidation (FAC), which trains them jointly and distills the unfolded model when folding raises the held-out loss. On LIBERO-Long, -Goal, and -Spatial, ReCo attains the highest AUC of all compared methods with near-zero forgetting, surpassing methods that replay past data (mean AUC 84.5 versus at most 71.4): a frozen skill bank can make a policy learn new skills better, not only keep old ones.

</details>

---

### [[20_Research/Papers/强化学习/Predictive_Auxiliary_Objective_for_Payload-Adaptive_Multi-Motion_Humanoid_Balancing|Predictive Auxiliary Objective for Payload-Adaptive Multi-Motion Humanoid Balancing]]

![[assets/2612.30428_figure.png|800]]

- **arXiv**: [2612.30428](https://arxiv.org/abs/2612.30428)
- **PDF**: https://arxiv.org/pdf/2612.30428
- **详细分析**: [[20_Research/Papers/强化学习/Predictive_Auxiliary_Objective_for_Payload-Adaptive_Multi-Motion_Humanoid_Balancing|Predictive Auxiliary Objective for Payload-Adaptive Multi-Motion Humanoid Balancing]]
- **作者**: Maciej Stępień, Constant Roux, Olivier Stasse
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 强化学习
- **相关性评分**: 3.0（加权：具身智能 1.5，强化学习 0.2，机器人 1.3）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《Predictive Auxiliary Objective for Payload-Adaptive Multi-Motion Humanoid Balancing》归入 具身智能、机器人、强化学习 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Achieving versatile humanoid control requires a single policy that can execute many diverse motions while remaining robust to unobserved environment conditions, such as payloads carried in the robot's hands. Each of these requirements is demanding on its own, and combining them compounds the difficulty: the same policy must represent motions with very different dynamics and, for each of them, infer conditions it never observes directly. A common way to achieve such robustness in reinforcement learning is to condition the policy on a long history of observations, encoded by a history encoder trained end-to-end. We show that this history encoder can be trained more effectively with an auxiliary future-observation prediction objective, derived from intention-conditioned flow occupancy models, which treats each motion-payload combination as a latent \textit{intention} to be inferred from history. The prediction objective is optimized online from a replay buffer of recent trajectories, alongside standard PPO. We evaluate on a challenging benchmark of dynamic whole-body balancing motions with unknown hand payloads on a full-size Unitree H1-2. Our method improves normalized return over A-RMA and long-short-history baselines in simulation, and increases single-leg balancing time under load on hardware. Videos and code are available at https://macstepien.github.io/PAO/

</details>

---

### [[20_Research/Papers/机器人/PTZ_Camera-Based_UAV_Localisation_Using_Pretrained_Siamese_Visual_Networks_and_Geometric_Modelling|PTZ Camera-Based UAV Localisation Using Pretrained Siamese Visual Networks and Geometric Modelling]]

![[assets/2612.30378_figure.png|800]]

- **arXiv**: [2612.30378](https://arxiv.org/abs/2612.30378)
- **PDF**: https://arxiv.org/pdf/2612.30378
- **详细分析**: [[20_Research/Papers/机器人/PTZ_Camera-Based_UAV_Localisation_Using_Pretrained_Siamese_Visual_Networks_and_Geometric_Modelling|PTZ Camera-Based UAV Localisation Using Pretrained Siamese Visual Networks and Geometric Modelling]]
- **作者**: Xueyan Oh, Ryan Lim, Shaohui Foong, U-Xuan Tan
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: ComputerVision, Systems

#### 研究背景与动机

《PTZ Camera-Based UAV Localisation Using Pretrained Siamese Visual Networks and Geometric Modelling》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Accurate 3D localisation of custom UAVs in GPS-denied environments is critical for applications such as indoor inspection and infrastructure maintenance. While deep learning-based visual methods are robust in unstructured scenes, most rely on object detectors trained on large labelled datasets, limiting their applicability to custom-built UAV platforms. This paper proposes an active PTZ camera-based localisation pipeline that employs a pretrained Siamese visual network as a generic target maintenance front-end, eliminating the need for UAV-specific training data. To address the challenges introduced by dynamic pan-tilt-zoom motion, we introduce a PTZ-aware template update module that adapts the visual template to viewpoint and scale changes, improving target observability over time. Furthermore, we model the UAV as a cylinder and fuse distance estimates from its observed width and height using a particle filter, achieving improved 3D localisation accuracy over width-only approaches. Real-world experiments demonstrate robust target maintenance across different UAV appearances and achieve a 3D localisation RMSE of 0.638 m in an unstructured environment. The system enables cost-effective deployment of fixed ground-based PTZ cameras for automated UAV monitoring and inspection in GPS-denied industrial settings without specialised motion capture infrastructure or UAV-specific training.

</details>

---

### [[20_Research/Papers/强化学习/Multi-Agent_Tsallis_Actor-Critic_for_Autonomous_Vehicle_Fleet_Coordination_on_Road_Graph_Networks|Multi-Agent Tsallis Actor-Critic for Autonomous Vehicle Fleet Coordination on Road Graph Networks]]

![[assets/2612.30298_figure.jpg|800]]

- **arXiv**: [2612.30298](https://arxiv.org/abs/2612.30298)
- **PDF**: https://arxiv.org/pdf/2612.30298
- **详细分析**: [[20_Research/Papers/强化学习/Multi-Agent_Tsallis_Actor-Critic_for_Autonomous_Vehicle_Fleet_Coordination_on_Road_Graph_Networks|Multi-Agent Tsallis Actor-Critic for Autonomous Vehicle Fleet Coordination on Road Graph Networks]]
- **作者**: Geunje Cheon, Junseok Kim, Gunmin Lee, Subin Shin, Jeongho Park, Jaewon Lee, Hyeokjin Kwon, Songhwai Oh
- **cs 子类**: cs.RO
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型
- **相关性评分**: 1.4（加权：大模型 0.4，强化学习 1）
- **关联关键词**: Agent, RL, Systems

#### 研究背景与动机

《Multi-Agent Tsallis Actor-Critic for Autonomous Vehicle Fleet Coordination on Road Graph Networks》归入 强化学习、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：MARL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

We introduce the multi-vehicle road graph delivery problem, aimed at solving real-time delivery tasks using autonomous vehicle fleets. Our approach utilizes road graph representations to accurately capture the characteristics of urban road networks. To address this problem efficiently, we propose a multi-agent reinforcement learning (MARL) framework incorporating an attention-based state encoder, which effectively encodes the road network structure and package information. Our modified implementation of a multi-agent Tsallis actor-critic (MATAC) algorithm, combined with the state encoder, is trained to collaboratively minimize delivery makespan using individualized rewards that encourage cooperative vehicle routing behaviors. Experimental results on multiple benchmark maps demonstrate that our algorithm significantly reduces the makespan more than heuristic approaches, while achieving inference times much faster than an exact optimization method with competitive solution quality. These results highlight the applicability of our method for large-scale real-time delivery scenarios involving autonomous vehicles.

</details>

---

### [[20_Research/Papers/世界模型/STANCE_Contact-Routed_World_Models_for_Differentiable_Humanoid_Control|STANCE: Contact-Routed World Models for Differentiable Humanoid Control]]

![[assets/2612.30257_figure.png|800]]

- **arXiv**: [2612.30257](https://arxiv.org/abs/2612.30257)
- **PDF**: https://arxiv.org/pdf/2612.30257
- **详细分析**: [[20_Research/Papers/世界模型/STANCE_Contact-Routed_World_Models_for_Differentiable_Humanoid_Control|STANCE: Contact-Routed World Models for Differentiable Humanoid Control]]
- **作者**: Xiaolei Chu, Guanren Zhou, Ziqi Wang, Khalid Mosalam
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 世界模型
- **相关性评分**: 3.6（加权：具身智能 1.5，世界模型 1，机器人 1.1）
- **关联关键词**: Multimodal, WorldModel

#### 研究背景与动机

《STANCE: Contact-Routed World Models for Differentiable Humanoid Control》归入 具身智能、机器人、世界模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；围绕策略学习或控制策略展开；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Differentiable world models promise sample-efficient humanoid control, yet stiff analytical contacts trigger stick-slip gradient spikes. Outside massive fixed-surface simulation, learned models, even grey-box rigid-body hybrids, instead suffer gradient exploitation: policies score high in imagination yet collapse in execution. A key structural cause is the unactuated floating base, whose momentum changes only via gravity and ground contacts. Because black-box networks and existing grey-box hybrids decouple base forces from supporting limbs, gradients outside visited states invent virtual pelvis forces or unphysical leg loads. We therefore propose STANCE, a contact-routed world model restricting internal residuals to actuated joints and external forces to ground-contact sites. Site forces decay smoothly in air, push only upward, and obey surface friction, coupling base momentum to stance limbs without stick-slip spikes. Across MuJoCo and Drake, STANCE curbs low-data exploitation over unconstrained networks, ensembles, post-hoc projections, and analytical contacts, reaching target multi-clip accuracy in half the samples and comparable wall-clock time. Controlled replay scaling further shows that while closed-loop recovery rollouts stabilize unconstrained models on a visited flat surface, varied-friction training still fails on unseen ice, where zero-data adaptation requires an analytical friction cone. Finally, STANCE resists collapse when fine-tuning on one minute of dynamics-shifted data and supports dynamic-kick rollouts, zero-data stiffness edits, and cross-gait generalization on offline real-humanoid logs.

</details>

---

### [[20_Research/Papers/具身智能/Etak_General_Embodied_Navigation_with_Evolving_Associative_Memory_and_Agentic_Harness|Etak: General Embodied Navigation with Evolving Associative Memory and Agentic Harness]]

![[assets/2612.30218_figure.png|800]]

- **arXiv**: [2612.30218](https://arxiv.org/abs/2612.30218)
- **PDF**: https://arxiv.org/pdf/2612.30218
- **详细分析**: [[20_Research/Papers/具身智能/Etak_General_Embodied_Navigation_with_Evolving_Associative_Memory_and_Agentic_Harness|Etak: General Embodied Navigation with Evolving Associative Memory and Agentic Harness]]
- **作者**: Yuxuan Yan, Shiqi Jiang, Siru Chen, Ruichun Ma, Yifan Yang, Xin Ding, Ting Cao, Qianqian Yang, Zhiguo Shi, Yuanchao Shu
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.4（加权：具身智能 1.5，大模型 0.4，机器人 0.5）
- **关联关键词**: LLM, Multimodal, Robotics

#### 研究背景与动机

《Etak: General Embodied Navigation with Evolving Associative Memory and Agentic Harness》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：A-EQA, InternVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

General embodied navigation requires a robot to understand requests in any form and reach the right place in any environment. We present Etak, which combines an off-the-shelf vision-language model (VLM) and an off-the-shelf VLN model. At its core is Evolving Associative Memory (EAM), built on the insight that environment knowledge should stay close to raw experience and evolve with every task. EAM keeps the robot's trajectories, raw frames, and task outcomes. It associates fragments from different trajectories by semantic region to infer routes the robot has never traveled in full, and each new task confirms or corrects these associations. An agentic navigation harness lets the VLM supervise the whole task while the VLN model executes local goals, and multi-level verification catches and corrects errors during execution. We compare Etak with 15 state-of-the-art methods (six map-based methods and nine VLN models) on HM3D-OVON, A-EQA, and MMI-Nav, a challenging multi-modal instruction navigation benchmark we propose. Despite requiring no training, Etak outperforms all baselines on every metric across the three benchmarks. Over the strongest baseline on each benchmark, it achieves absolute improvements of 25.0% in success rate on HM3D-OVON, 24.2% in LLM-Match on A-EQA, and 29.4% to 39.1% in success rate on MMI-Nav. The code is available at https://github.com/I-ESC/Etak, and the dataset is available at https://huggingface.co/datasets/iesc/MMI-Nav.

</details>

---

### [[20_Research/Papers/具身智能/WorldWalker_Embodied_Navigation_as_a_Subtask_for_General-Purpose_Agents|WorldWalker: Embodied Navigation as a Subtask for General-Purpose Agents]]

![[assets/2612.30215_figure.png|800]]

- **arXiv**: [2612.30215](https://arxiv.org/abs/2612.30215)
- **PDF**: https://arxiv.org/pdf/2612.30215
- **详细分析**: [[20_Research/Papers/具身智能/WorldWalker_Embodied_Navigation_as_a_Subtask_for_General-Purpose_Agents|WorldWalker: Embodied Navigation as a Subtask for General-Purpose Agents]]
- **作者**: Yang Zhou, Zixuan Huang, Sunzhu Li, Guiyong Zheng, Zhimin Yang, Zhengyang Cai, Yongqiang He, Shunyu Liu, Peiliang Li, Kaixuan Wang, Xiaozhi Chen, Yuxiang Cai
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型, 机器人, 强化学习
- **相关性评分**: 2.8（加权：具身智能 1.8，大模型 0.5，强化学习 0.2，机器人 0.3）
- **关联关键词**: Multimodal, Agent, EmbodiedAI

#### 研究背景与动机

《WorldWalker: Embodied Navigation as a Subtask for General-Purpose Agents》归入 具身智能、大模型、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：EQA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Recent advances in embodied AI demonstrate the navigation capabilities of vision-language models (VLMs). However, many specialized vision-and-language navigation (VLN) systems use fixed, task-specific interaction loops, limiting their ability to adapt to complex, long-horizon navigation and to general-purpose tasks beyond navigation. Even with a harness designed to help them complete navigation tasks, frontier VLMs still exhibit failures such as losing their bearings during extended exploration or stopping prematurely after mistaking a visually similar candidate for the intended target. We introduce WorldWalker, an approach for equipping general-purpose agents with embodied navigation capabilities. We build WorldWalker-Harness (WWH) by extending a general coding agent with navigation capabilities to support interaction with both the physical and digital worlds. We use supervised fine-tuning (SFT) on interleaved image-text navigation trajectories and general-purpose agent data, then apply large-scale closed-loop reinforcement learning (RL) in simulation. Across four navigation benchmarks, WorldWalker-122B achieves an average success rate (SR) of 83.4%, up from 42.7% for its Qwen3.5-122B-A10B base model and surpassing GPT-6 Astra (79.2%). The more efficient WorldWalker-35B achieves 81.7% mean SR after on-policy distillation (OPD) from WorldWalker-122B followed by closed-loop RL.

</details>

---

### [[20_Research/Papers/强化学习/Dexterous_In-Hand_Reorientation_via_Proprioceptive_World_Action_Model|Dexterous In-Hand Reorientation via Proprioceptive World Action Model]]

![[assets/2612.30207_figure.png|800]]

- **arXiv**: [2612.30207](https://arxiv.org/abs/2612.30207)
- **PDF**: https://arxiv.org/pdf/2612.30207
- **详细分析**: [[20_Research/Papers/强化学习/Dexterous_In-Hand_Reorientation_via_Proprioceptive_World_Action_Model|Dexterous In-Hand Reorientation via Proprioceptive World Action Model]]
- **作者**: Zitong Feng, Jiayi Chen, Jiangran Lyu, Li Yi, He Wang
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.0（加权：具身智能 1.5，机器人 0.5）
- **关联关键词**: Robotics, EmbodiedAI, RL

#### 研究背景与动机

《Dexterous In-Hand Reorientation via Proprioceptive World Action Model》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：EcRL, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Dexterous in-hand reorientation requires coordinated manipulation under complex hand-object interactions and accurate estimation of object orientation. Reorientation about different commanded rotation axes further increases the complexity of dexterous manipulation. Meanwhile, obtaining reliable object poses remains challenging in real-world scenarios. Vision-based pose estimation approaches are vulnerable to variations in illumination, object occlusions, and ambiguities caused by highly symmetric objects, limiting their robustness for dexterous manipulation. To address these challenges, we propose a Proprioceptive World Action Model (PWAM), which learns the interaction dynamics between robot actions and object motions and estimates object orientation from proprioceptive observations without external visual or tactile sensing. By coupling action generation with predictive modeling of object rotation and hand-joint motion, PWAM enables closed-loop reorientation using only proprioceptive information, allowing challenging palm-down reorientation to be learned with a relatively simple training framework. Furthermore, a single goal-conditioned policy performs reorientation about all three commanded rotation axes ($x$, $y$, and $z$), without requiring axis-specific policies or additional hierarchical control structures. Experiments on a 22-DoF, five-finger Sharpa hand demonstrate effective reorientation across diverse objects and commanded rotation axes in both simulation and real-world settings. The proposed approach demonstrates adaptation to unseen objects and varying interaction conditions, highlighting the potential of predictive world modeling for proprioceptive dexterous manipulation.

</details>

---

### [[20_Research/Papers/具身智能/CyberStudio_From_GPU_to_PPU_--_A_Software_and_Infrastructure_Architecture_for_Physical_Intelligence|CyberStudio: From GPU to PPU -- A Software and Infrastructure Architecture for Physical Intelligence]]

![[assets/2612.30179_figure.png|800]]

- **arXiv**: [2612.30179](https://arxiv.org/abs/2612.30179)
- **PDF**: https://arxiv.org/pdf/2612.30179
- **详细分析**: [[20_Research/Papers/具身智能/CyberStudio_From_GPU_to_PPU_--_A_Software_and_Infrastructure_Architecture_for_Physical_Intelligence|CyberStudio: From GPU to PPU -- A Software and Infrastructure Architecture for Physical Intelligence]]
- **作者**: Peng Yin, Hairong Qu, Hongyu Ma, Kai Shi, Shiqi Zhao, Xin You, Yangmao Zhang, Yongsong Yang, Zhikang Su
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 世界模型, 大模型
- **相关性评分**: 2.4（加权：具身智能 1.2，大模型 0.1，世界模型 0.2，机器人 0.9）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《CyberStudio: From GPU to PPU -- A Software and Infrastructure Architecture for Physical Intelligence》归入 具身智能、机器人、世界模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：CyberPhysics-Eval, Real2Sim, Sim2Sim。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

CUDA gave researchers a common way to specify work on a GPU, unlocking predictable scaling laws for digital intelligence. Robotics uses that infrastructure to train models, yet deploying intelligence into factories and laboratories stalls on a deeper bottleneck: generating, verifying, and governing physical evidence. Whereas digital compute runs on uniform silicon, physical intelligence depends on three non-interchangeable sources of reality: human interaction, physics and neural simulation, and robotic execution. We define the Physical Processing Unit (PPU) as the GPU of the physical AI era and the fundamental execution unit of future physical intelligence. CyberStudio turns this abstraction into a programmable software and cluster architecture. Alongside GPU workers inside a Physical Compute Cluster, it unifies Human, Virtual, and Robotic PPUs under one typed workload contract, pairs them with the CyberPhysics measurement plane for simulator auditing and isolated hardware qualification, and grounds the stack in wearable tactile sensing via CyberGlove and tendon-driven dexterity via CyberDex. Taken together, CyberStudio delivers a full-stack closed loop for embodied AI: large-scale multimodal real-world data (egocentric stereo video, 3D body-hand trajectories, IMU, and 200 Hz bilateral tactile streams); CyberScribe for 4D digital twins with contact-grounded annotations and robot references; CyberMimic combining analytical physics and predictive world models for policy training and sim-to-real transfer; and CyberAgent for controlled-variable diagnostics and recursive self-improvement. By lowering the barrier from bespoke million-dollar labs to an open PPU stack, CyberStudio invites researchers, builders, and practitioners everywhere to engage in changing the world.

</details>

---

### [[20_Research/Papers/机器人/AstraBrain-Agent_Real-Time_Agentic_Robotics_for_Concurrent_Human_Interaction_and_Standing_Roles|AstraBrain-Agent: Real-Time Agentic Robotics for Concurrent Human Interaction and Standing Roles]]

![[assets/2612.30173_figure.png|800]]

- **arXiv**: [2612.30173](https://arxiv.org/abs/2612.30173)
- **PDF**: https://arxiv.org/pdf/2612.30173
- **详细分析**: [[20_Research/Papers/机器人/AstraBrain-Agent_Real-Time_Agentic_Robotics_for_Concurrent_Human_Interaction_and_Standing_Roles|AstraBrain-Agent: Real-Time Agentic Robotics for Concurrent Human Interaction and Standing Roles]]
- **作者**: Wei Wang, Xinchen Yu, Junchen Zhu, Chunze Lin, Qing Luan, Li Yi
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 大模型, 具身智能
- **相关性评分**: 2.0（加权：具身智能 0.3，大模型 0.4，机器人 1.3）
- **关联关键词**: Agent, Robotics, Systems

#### 研究背景与动机

《AstraBrain-Agent: Real-Time Agentic Robotics for Concurrent Human Interaction and Standing Roles》归入 机器人、大模型、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、大模型、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Agentic robotics pairs foundation models with structured runtime harnesses to plan, invoke skills, and recover from failures without task-specific retraining. Existing systems typically target single-episode, object-centric manipulation with fixed goals and allow execution to pause during deliberation. Robots with proactive standing roles in open spaces shared with people must operate continuously as people come and go. Such roles include engaging passersby, welcoming customers at storefronts, and guiding visitors. The environment continues to change while the robot deliberates, and people may interrupt or revise their requests during execution. The robot must maintain autonomy across successive interactions. We present AstraBrain-Agent, a real-time agentic robotics architecture with a fault-isolated, dual-rate runtime harness governed by five explicit invariants. System~1 handles live spoken interaction and safety stops, while System~2 manages the role asynchronously. The runtime combines bounded event-sourced memory, causal ownership of outputs to prevent stale decisions from taking effect, and declarative skills with enforced guardrails. Its design is independent of the skill executor and supports reuse across robot embodiments. It also allows for future extensions, including manipulation policies and gated self-improvement. We hold the foundation models fixed across comparisons to isolate the effects of the architecture. In extended on-robot runs, AstraBrain-Agent operates stably, with no observed increase in foreground interaction latency during concurrent reasoning. We also conduct controlled ablations of self-action provenance and task guidance. Finally, we present a reproducible evaluation protocol that keeps the environment active during deliberation and uses a minimal-pair benchmark for proactive social interaction.

</details>

---

### [[20_Research/Papers/具身智能/D2AVN_Efficient_Direction-Decoupled_Audio-Visual_Navigation_in_Multi-Source_and_Reverberant_Soundscapes|D2AVN: Efficient Direction-Decoupled Audio-Visual Navigation in Multi-Source and Reverberant Soundscapes]]

![[assets/2612.30171_figure.png|800]]

- **arXiv**: [2612.30171](https://arxiv.org/abs/2612.30171)
- **PDF**: https://arxiv.org/pdf/2612.30171
- **详细分析**: [[20_Research/Papers/具身智能/D2AVN_Efficient_Direction-Decoupled_Audio-Visual_Navigation_in_Multi-Source_and_Reverberant_Soundscapes|D2AVN: Efficient Direction-Decoupled Audio-Visual Navigation in Multi-Source and Reverberant Soundscapes]]
- **作者**: Kaimin Mao, Haitian Zhang, Mohan Liu, Addison Lin Wang
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型, 强化学习
- **相关性评分**: 1.3（加权：具身智能 0.6，大模型 0.2，强化学习 0.2，机器人 0.3）
- **关联关键词**: Agent, EmbodiedAI, RL

#### 研究背景与动机

《D2AVN: Efficient Direction-Decoupled Audio-Visual Navigation in Multi-Source and Reverberant Soundscapes》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：MAGNet。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Audio-Visual Navigation (AVN) empowers embodied agents to use target-specific acoustic cues to complement visual perception, enabling them to locate sound sources that are visually occluded or outside their immediate field of view. Previous AVN methods predominantly derive directional guidance by estimating the geometric source direction, the direct spatial vector from the agent to the target. However, this paradigm struggles in authentic indoor environments, where multi-source interference obscures target cues and reverberation causes the perceived acoustic Direction of Arrival (DOA) to diverge significantly from the direct source path. We propose D2AVN, a novel direction-decoupled framework that explicitly isolates target acoustic arrival evidence before translating it into actionable navigation guidance. D2AVN employs a target-conditioned DOA (TargetDOA) module that extracts target-specific arrival distributions directly from complex acoustic mixtures, utilizing paired target-only acoustic references that exclude competing sources while preserving environmental propagation. Our Depth-conditioned Reward-Aligned Egocentric Affordance Modeling (DREAM) module reshapes these arrival distributions into reward-aligned navigation direction preferences by incorporating local geometry and egomotion-aligned history. To facilitate robust policy learning in these complex spaces, we implement a training pipeline with effective online acoustic rendering and reinforcement learning. Extensive validation demonstrates that D2AVN achieves a 42.6% success rate with First-Order Ambisonics (FOA) and 26.4% with binaural audio. Notably, under matched binaural input, D2AVN outperforms the strongest evaluated baseline, MAGNet, by 54.4% in Success weighted by Path Length (SPL) and 98.3% in Success weighted by Number of Actions (SNA), demonstrating substantial gains in navigation efficiency.

</details>

---

### [[20_Research/Papers/具身智能/RelVerify_Detecting_VLA_Execution_Failures_via_Task-Critical_Relational_State_Specifications|RelVerify: Detecting VLA Execution Failures via Task-Critical Relational State Specifications]]

![[assets/2612.30140_figure.png|800]]

- **arXiv**: [2612.30140](https://arxiv.org/abs/2612.30140)
- **PDF**: https://arxiv.org/pdf/2612.30140
- **详细分析**: [[20_Research/Papers/具身智能/RelVerify_Detecting_VLA_Execution_Failures_via_Task-Critical_Relational_State_Specifications|RelVerify: Detecting VLA Execution Failures via Task-Critical Relational State Specifications]]
- **作者**: Hui Li, Xiaoming Wu, Yao Fu, Baixin Lu, Hui Zhang, Chaofeng Sha, Xin Peng, Zhen Dong
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.1（加权：具身智能 1.5，大模型 0.1，机器人 0.5）
- **关联关键词**: LLM, Multimodal, Robotics

#### 研究背景与动机

在具身智能和机器人操作中，VLA模型通常直接输出低层动作，却不会显式表示任务进度或子任务是否完成，这使外部监控器很难判断机器人当前做到了哪一步，以及执行是否偏离了指令。现有故障检测方法多依赖整段视频的整体判断，或依赖策略信号做粗粒度告警，通常缺少对任务进展状态的持续跟踪。对于“先把杯子放进微波炉再关门”这类任务，仅看到“关门”动作并不能说明执行正确，因为它是否有效取决于前一步是否已完成。因而，如何在执行过程中建立可解释、可验证的任务进展表示，是这篇论文值得关注的核心问题。

#### 方法概述和架构

论文提出 RelVerify，用任务关键的对象关系状态规格来检测VLA执行失败。方法首先将视觉观测映射为对象—关系状态，即把场景中可感知的对象及其谓词关系抽象成统一的谓词空间；随后在这个空间里定义任务规格 Π=(V,D,Γ)，其中 V 是高层任务步骤，D 是步骤之间的有向无环依赖关系，Γ 是任务完成所需的终止谓词集合。构建规格时，RelVerify 采用两阶段LLM流程：先从初始状态中筛选与指令最相关的对象，再基于指令、投影后的初始关系状态和谓词词表生成包含前置条件、效果和后置条件的任务步骤及其依赖结构。推理阶段，确定性验证器持续对比观测到的对象关系变化与规格中的期望变化，维护所有仍然可行的任务进展解释；一旦没有任何解释与当前观测一致，就判定发生语义偏差并输出证据。

#### 实验结果分析

论文在 LIBERO-10 上评估 RelVerify，结果显示其完成步骤集合跟踪的 exact-match rate 达到 91.0%， episode 级失败召回率达到 93.7%，且未观察到假阳性。作者还在真实机器人操作任务上做了实验，RelVerify 能正确接受全部 20 次成功执行，并检测出全部 80 次错误执行，同时完成步骤集合跟踪的 exact-match rate 达到 96.0%。这些结果表明，该方法不仅适用于仿真环境，也能迁移到真实物理操作场景；从节选内容来看，消融实验与基线对比总体支持其有效性，但可见文本未给出所有对比项的具体数值。

<details>
<summary>完整摘要</summary>

VLA模型通常直接输出低层动作，而不会显式表示任务进度或子任务完成情况。这使得外部监控器很难判断任务推进到了哪一步，以及执行是否偏离了指令。现有失败检测器主要基于整体视频评估或学习到的策略—执行信号来输出失败信号或判断结果，但在执行过程中并不维护显式的任务进度状态。我们的关键观察是，尽管执行轨迹会有差异，同一任务的成功执行往往共享一个共同的任务级进度结构，这一结构体现在对象关系的变化上。该结构可以作为外部参照，用于判断观测到的状态转移是否与预期任务进展一致。基于这一观察，我们提出 RelVerify。给定指令和初始对象关系，RelVerify 使用大语言模型构建一个规格，用于描述任务过程中对象关系应如何演化。随后，一个确定性验证器将观测到的对象关系变化与该规格进行比对，维护可行的任务进展解释，并检测语义偏差。在 LIBERO-10 上，RelVerify 在已完成步骤集合跟踪上达到 91.0% 的 exact-match rate，在 episode 级失败召回率上达到 93.7%，且未观察到假阳性。真实机器人实验进一步证明了该方法对物理操作任务的适用性。

</details>

---

### [[20_Research/Papers/具身智能/TacFRS_Plug-in_Flow_Reversal_for_High-Frequency_Tactile_Revision_of_VLA_Models|TacFRS: Plug-in Flow Reversal for High-Frequency Tactile Revision of VLA Models]]

![[assets/2612.30045_figure.png|800]]

- **arXiv**: [2612.30045](https://arxiv.org/abs/2612.30045)
- **PDF**: https://arxiv.org/pdf/2612.30045
- **详细分析**: [[20_Research/Papers/具身智能/TacFRS_Plug-in_Flow_Reversal_for_High-Frequency_Tactile_Revision_of_VLA_Models|TacFRS: Plug-in Flow Reversal for High-Frequency Tactile Revision of VLA Models]]
- **作者**: Chaoyi Liu, Kaiyue Chen, Junlai Li, Rongxuan Zhang, Tianjian Xu, Qin Huang, Hao Su, Rui Chen, Jing Xu
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.6（加权：具身智能 2.1，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

视觉-语言-动作（VLA）模型为机器人操作提供了强大的行为先验，但在抓取、插入、按压等强接触任务中，机器人需要更快的触觉反馈来及时修正动作，而仅依赖低频视觉策略更新往往跟不上接触动力学的变化。现有方法要么需要大量同步的视触联合数据，要么会改变原有VLA的动作表示空间，难以直接复用预训练模型的能力。本文关注“如何在冻结VLA主干的前提下，实现高频、低成本的触觉闭环修正”，因此具有较强的实用价值。

#### 方法概述和架构

论文提出 TacFRS（Tactile Flow Reversal Steering），核心思路是把预训练 flow-based VLA 先生成的动作块通过有限步流反演编码成“结构化噪声”，作为高层动作表示，再交给独立的触觉修正网络进行高频重解码。系统采用非对称的编码-解码架构：编码端使用冻结的VLA，输入视觉、语言和本体感知，输出动作块并反演得到结构化噪声；解码端则结合最新触觉观测与本体感知，在两次VLA更新之间反复修正当前步动作。为了既保留原VLA行为又允许接触依赖的调整，作者设计了触觉门控监督：当触觉偏差较小时，更接近VLA原始动作；当检测到接触偏离参考状态时，则逐步向专家演示动作靠拢，并联合使用条件流匹配与端点重建目标进行训练。推理阶段只需冻结基础VLA，触觉修正模块即可根据最新触觉输入对同一段结构化噪声进行多次快速修正，从而实现高频闭环控制。

#### 实验结果分析

作者在四个真实机器人单臂和双臂操作任务上验证了方法，包括插入、按压、取放和做面包等接触密集场景，并在两种VLA骨干上进行评估。结果显示，TacFRS在所有评测任务上都带来提升，平均成功率从 SmolVLA 的 28.75% 提高到 41.25%，从 $\pi_{0.5}$ 的 53.75% 提高到 67.50%。离线分析进一步表明，触觉偏差较小时，修正模块几乎保持原VLA动作不变；触觉偏差较大时，修正幅度显著增加，并能降低与真实专家动作之间的误差。

<details>
<summary>完整摘要</summary>

视觉-语言-动作（VLA）模型为机器人操作提供了强大的行为先验，但接触密集型任务需要快速反馈，而低频的视觉策略更新无法轻易满足这一需求。我们提出 Tactile Flow Reversal Steering（TacFRS），这是一个轻量级框架，能够在保持基础策略冻结的同时，为预训练的基于流的VLA模型提供高频触觉动作修正。TacFRS 使用有限步流反演作为动作编码机制，将预测的动作块映射为条件于观测的结构化噪声。该表示通过一种非对称的编码—解码架构，将慢速VLA与快速的触觉条件解码器连接起来。借助这种表示、最新的触觉观测以及本体感知，解码器可以在基础策略更新之间修正每一步动作，而无需让VLA学习新的潜在动作空间。为了在保留预训练行为的同时实现依赖接触的自适应，我们提出了触觉门控监督：根据触觉相对于无接触参考的偏差，在基础策略动作与专家演示之间进行插值；同时结合条件流匹配与端点重建目标进行训练。在四个真实世界的单臂和双臂操作任务上，TacFRS 在两种骨干模型上都提升了每个评测任务的性能，将 SmolVLA 的平均成功率从 28.75% 提高到 41.25%，将 $\pi_{0.5}$ 的平均成功率从 53.75% 提高到 67.50%。离线分析还表明，较低的触觉偏差会使基础策略动作几乎保持不变，而较高的偏差会引发更大的修正，从而平均降低真实动作误差。

</details>

---

### [[20_Research/Papers/机器人/InterHarness_Agentic_Synthesis_of_Diverse_Dexterous_Humanoid_Loco-Manipulation|InterHarness: Agentic Synthesis of Diverse Dexterous Humanoid Loco-Manipulation]]

![[assets/2612.29980_figure.png|800]]

- **arXiv**: [2612.29980](https://arxiv.org/abs/2612.29980)
- **PDF**: https://arxiv.org/pdf/2612.29980
- **详细分析**: [[20_Research/Papers/机器人/InterHarness_Agentic_Synthesis_of_Diverse_Dexterous_Humanoid_Loco-Manipulation|InterHarness: Agentic Synthesis of Diverse Dexterous Humanoid Loco-Manipulation]]
- **作者**: Yufei Zhu, Runyi Yu, Yinhuai Wang, Xingyu Chen, Tao Huang, Mengyang Li, Yushi Du, Qifeng Chen, Ping Tan, Ruoli Dai, Yuexin Ma, Lei Han
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 4.1（加权：具身智能 2.7，大模型 0.1，机器人 1.3）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

通用人形机器人在真实人类环境中执行行走、搬运、抓取、清洁等全身式操作时，既需要大规模多样化的数据，又需要手部与物体之间的精细接触。现有数据主要来自遥操作、动作捕捉或视频重定向，但这些方法要么依赖熟练操作者、成本高，要么把“人类的接触方式”硬转移到不同机器人身体上，容易出现手穿模、脚滑动、接触不自然等问题。本文关注的是如何在不依赖每个任务的人类演示前提下，自动合成高质量、可复用、具身原生的人形机器人全身操作数据，因此具有较强的研究价值和工程意义。

#### 方法概述和架构

作者提出 InterHarness，一个面向人形机器人具身操作数据合成的模拟“脚手架”系统，由编码代理自动为任务编写程序。系统核心包含两类工具：其一是基于机器人自身手型生成并在物理仿真中验证的抓取工具，其二是稀疏全身跟踪器，只跟踪躯干、双腕和双踝等少量关键点，并在仿真中生成整套全身运动。每个任务都被写成调用可复用技能库的程序，技能库中包含平地行走、上下楼梯、下蹲、坐下、抓取、放置、推拉等原子技能；这些技能在各自机器人本体上规划运动参考，并附带可执行检查项。系统还引入视觉语言 critic 观察渲染回放，指出诸如腕部弯折、接触异常等问题，编码代理再把这些反馈转化为新的检查规则并修订程序，使通过检查的程序可以自动规模化运行。输入是自然语言任务描述，输出是在仿真中经过验证的长时序全身操作轨迹，并且同一套 harness 可跨 G1、H2 和 SMPL-X 多种形态迁移。

#### 实验结果分析

作者在 G1、H2 和 SMPL-X 上验证了该方法，并与基于 UMR 重定向的 GRAB 和 OMOMO 结果进行比较。实验表明，InterHarness 在接触质量上显著优于重定向式方法，手-物体穿透率从 30%–47% 降到不足 1% 的帧，物体悬空问题从 10%–35% 降到运输帧中最多 1%。同时，它还能产生更高的动作多样性，并在一定程度上接近真实 mocap 的人类相似性；节选文本还显示，系统一周内即可写出 60 多个任务程序，并在 G1 上生成超过 70 小时的经检查数据。

<details>
<summary>完整摘要</summary>

通用人形机器人在类人环境中执行全身操作，需要大规模、多样化的全身交互数据，且必须包含精细的手-物接触。遥操作需要熟练操作者，而动作捕捉或视频重定向到机器人上会把人类的接触方式强加到不同的身体结构上，导致手伸进物体内部或脚在地面打滑。我们提出 InterHarness：一种仿真脚手架系统，编码代理无需任务演示，仅通过在不断扩展的技能库上编写程序，就能合成具身原生数据。每个技能都将代码规划的运动学参考，与在机器人自身手部上经物理验证的抓取、稀疏全身跟踪器以及可执行检查相结合。视觉语言 critic 会审查渲染出来的回放，代理再把每条批评转化为一个新的检查，因此通过检查的程序可以无人值守地扩展。我们的关键洞见是：组合能够降低多样性的成本。随着技能库增长，新复杂任务可以复用已有技能和累积的检查，因此需要的新代码和新批评更少。在一周内，编码代理为 G1 和 H2 人形机器人以及 SMPL-X 写出了 60 多个任务程序，任务从抓取放置到在 190 秒的一次回放中清洁三间房间不等，并且仅在 G1 上就生成了超过 70 小时的经检查数据。在 G1 和 H2 上，针对 UMR 重定向的 GRAB 和 OMOMO 进行评估时，InterHarness 将手-物穿透率从 30%–47% 降低到不足 1% 的帧，并将物体悬空率从 10%–35% 降低到运输帧中最多 1%，同时获得了更高的动作多样性。我们希望 InterHarness 降低合成功能性、灵巧的人形机器人操作数据的门槛，把原本专业且劳动密集的过程变成任何人都能轻松完成的常规任务。

</details>

---

### [[20_Research/Papers/具身智能/PrefNBV_Learning_Next-Best-View_Policy_from_Vision-Language_Model_Preferences_for_Robotic_Grasping|PrefNBV: Learning Next-Best-View Policy from Vision-Language Model Preferences for Robotic Grasping]]

![[assets/2612.29877_figure.png|800]]

- **arXiv**: [2612.29877](https://arxiv.org/abs/2612.29877)
- **PDF**: https://arxiv.org/pdf/2612.29877
- **详细分析**: [[20_Research/Papers/具身智能/PrefNBV_Learning_Next-Best-View_Policy_from_Vision-Language_Model_Preferences_for_Robotic_Grasping|PrefNBV: Learning Next-Best-View Policy from Vision-Language Model Preferences for Robotic Grasping]]
- **作者**: Tae Hyeon Kweon, Dong Il Park, Soo Jeon
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 3.5（加权：具身智能 1.5，大模型 0.7，机器人 1.3）
- **关联关键词**: LLM, Multimodal, Robotics

#### 研究背景与动机

在杂乱桌面环境中的机器人抓取任务里，目标物体常被遮挡，单次观测往往不足以稳定规划抓取，因此机器人需要先选择一个“下一最佳视角”来提升可见性与可抓取性。现有NBV方法通常只优化几何信息增益、语义信息增益，或在推理时频繁调用VLM，前者难以同时兼顾可见性、语义和抓取可行性，后者则会带来明显的在线延迟。本文值得关注之处在于，它把VLM的“偏好判断”从在线推理阶段转移到离线监督阶段，用更轻量的网络实现抓取感知的主动视角选择。

#### 方法概述和架构

论文提出 PrefNBV，一种从VLM偏好中蒸馏得到的NBV策略。系统由三个部分组成：目标定位模块使用 Grounding DINO 和 SAM 根据语言指令在当前RGB图像中得到目标区域，抓取提议模块将RGB-D观测融合为TSDF体并通过 VGN 生成6DoF抓取候选，最后由 PrefNBV 对候选视角进行打分并选择下一视角。训练时，作者先在仿真中采集当前观测、目标ROI、候选视角图像及其相对位姿，再把候选视角图像叠加预测抓取姿态后交给 GPT-4o 做离线偏好标注，让模型从“哪些视角更能暴露目标的可抓取区域”这一角度排序候选视角。为缓解VLM的位置偏置与打分过于接近的问题，作者采用逐视角评分、并对最高分候选进行成对比较消歧，再构造分层的软标签来训练学生网络。推理阶段，PrefNBV 只需输入当前观测和候选视角的相对位姿信息，单次前向传播即可输出下一最佳视角，无需在线查询VLM，也无需渲染候选视角图像。

#### 实验结果分析

实验在仿真杂乱抓取场景和真实机器人上验证了方法有效性。根据摘要中的结果，PrefNBV 在仿真中取得了最高抓取成功率 77.5%，相比最强基线的 69.5% 有明显提升，同时中止率从 17.8% 降到 5.3%。在真实机器人实验中，PrefNBV 在三个杂乱场景的 15 次试验中成功 14 次，而最强基线为 11 次。作者还指出，随着候选视角数量增加，PrefNBV 的打分时间几乎保持不变，在64个候选视角时比基于体素的基线在同一CPU上快 2.3 倍。

<details>
<summary>完整摘要</summary>

在杂乱场景中的机器人抓取里，主动选择观察视角至关重要，因为单次观测往往会让目标被遮挡。现有的下一最佳视角（NBV）方法要么依赖手工设计的几何或语义信息增益，要么在推理时查询视觉语言模型（VLM），从而带来延迟。我们提出 PrefNBV，这是一种新的NBV策略，它从离线的VLM偏好中学习，这些偏好来自对加入了预测抓取姿态的候选视角的比较。通过对叠加了抓取候选的视角进行评分，VLM可以给出与抓取相关的视角排序；这些排序随后被用来训练一个轻量网络，使其仅根据当前观测，在一次前向传播中预测下一最佳视角，而在推理时无需VLM查询或候选视角渲染。在仿真中，PrefNBV 取得了最高的抓取成功率（77.5%，而最强基线为69.5%），并将中止率从17.8%降至5.3%。其打分时间几乎不随候选数量增加而变化，因此在64个候选视角时，在同一CPU上比基于体素的基线快2.3倍。在真实机器人上，PrefNBV 在三个杂乱场景的15次试验中成功14次，而最强基线为11次。这些结果表明，离线VLM偏好可以作为抓取感知主动感知的有效监督来源。

</details>

---

### [[20_Research/Papers/具身智能/DexPrism_Decoupling_Demonstration_Futures_into_Latent_Anticipation_and_Flow_Correction_for_Dexterous_VLAs|DexPrism: Decoupling Demonstration Futures into Latent Anticipation and Flow Correction for Dexterous VLAs]]

![[assets/2612.29869_figure.png|800]]

- **arXiv**: [2612.29869](https://arxiv.org/abs/2612.29869)
- **PDF**: https://arxiv.org/pdf/2612.29869
- **详细分析**: [[20_Research/Papers/具身智能/DexPrism_Decoupling_Demonstration_Futures_into_Latent_Anticipation_and_Flow_Correction_for_Dexterous_VLAs|DexPrism: Decoupling Demonstration Futures into Latent Anticipation and Flow Correction for Dexterous VLAs]]
- **作者**: Zhibo Zhang, Dongming Han, Changhong He, Jiahao Xie, Si Liu, Huaxia Xia, Xuetao Xing
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型, 机器人
- **相关性评分**: 2.8（加权：具身智能 2.1，大模型 0.4，机器人 0.3）
- **关联关键词**: LLM, Multimodal, Robotics

#### 研究背景与动机

灵巧操作需要在接触前后同时协调机械臂位移、腕部旋转和手指关节动作，任何微小的接触前误差都可能导致抓取失败或动作停滞。现有基于行为克隆的 VLA 策略通常只用当前观测监督当前动作，没有显式学习“动作将如何展开”以及“接触结果如何改变后续速度”，在部分可观测和手部遮挡场景下尤其容易出错。DexPrism 因而值得关注：它试图把示范中的“未来信息”拆成两条互补监督路径，分别用于表示层面的提前感知和动作层面的流修正，从而提升灵巧机器人在闭环控制中的稳定性。

#### 方法概述和架构

DexPrism 基于一个经过灵巧操作适配的 V-JEPA 2 潜空间，将示范未来拆分为两种监督信号。第一条路径是动作条件的未来潜变量对齐：先用适配后的视觉编码器学习灵巧轨迹的未来表征，再训练一个动作条件预测器根据历史视觉、机器人状态和示范动作预测未来 latent，并用这些预测结果去监督 VLM 中仅训练期可见的 query token，使其因果特征具备动作前瞻能力。第二条路径是多模态特权流蒸馏：在训练时分别带入和去除记录到的未来视觉 latent 与物体物理状态，对同一个流匹配策略做两次评估，学习两者之间的速度修正量。模型还引入一个轻量级、零初始化的因果残差适配器，只接收由 VLM 产生的动作特征来预测该修正量，并通过停止梯度把蒸馏损失限制在适配器上。推理时，所有未来 query、视觉预测器和特权输入都会被移除，只保留残差适配器叠加在 OpenPI π0.5 上，输入仍然是标准 RGB、机器人本体感觉和语言指令。

#### 实验结果分析

作者在 11 个 DexJoCo 任务上评估了方法，结果显示 DexPrism 将 rand-obj 平均成功率从 52.0% 提升到 62.6%，并在 11 个任务中的 10 个上优于单一路径变体。它还在 full scene randomization 与 multi-task training 设置下分别获得 39.4% 和 52.8% 的表现，说明该方法不仅能提升单任务闭环控制，也具有更强的复杂场景适应性。进一步地，在另外两种机械手和不同仿真器上训练后，DexPrism 还能迁移到 DexJoCoX LinkerHand L20 与 VTLA-Bench LinkerHand O6，体现出一定的跨实体、跨仿真泛化能力。

<details>
<summary>完整摘要</summary>

灵巧操作需要协调机械臂运输、腕部旋转和手指在接触过程中的精细关节动作，而微小的接触前误差往往会导致抓取失败或动作停滞。标准的视觉-语言-动作（VLA）策略通常通过行为克隆训练，只对当前观测下的当前动作进行监督，因此策略缺少关于动作将如何展开、以及接触如何改变所需动作速度的显式信号。我们提出 DexPrism，这是一种训练框架，它在共享的、面向灵巧操作适配过的 V-JEPA 2 潜空间中，将示范未来拆分为两条互补的监督路径。第一，动作条件的未来潜变量对齐对视觉语言模型（VLM）中的仅训练期 query token 进行监督，使其因果特征能够提前感知机械臂—手部动力学。第二，多模态特权流蒸馏在有无记录的未来视觉 latent 和物理物体状态的情况下，对同一个流策略进行评估，并训练一个轻量级的因果残差适配器去预测由此产生的速度修正。部署时，所有未来 query、视觉预测器和特权输入都会被移除，只保留叠加在 OpenPI π0.5 之上的残差适配器，输入仅使用标准 RGB、机器人本体感觉和语言信息。在 11 个 DexJoCo 任务上，DexPrism 将 rand-obj 平均成功率从 52.0% 提升到 62.6%（+10.6 个百分点），在 11 个任务中的 10 个上超过了两种单路径变体，同时也提升了 full scene randomization（39.4%）和 multi-task training（52.8%）的表现。若在另外两只机械手上分别独立训练，DexPrism 还能跨实体和跨仿真迁移，将 DexJoCoX LinkerHand L20 的成功率提升到 33.9%（+3.9 个百分点），并将 VTLA-Bench LinkerHand O6 在 IsaacSim 中的放置成功率提升到 87.5%（+15.0 个百分点）。

</details>

---

### [[20_Research/Papers/机器人/From_Side-by-Side_Accompaniment_to_Wheelchair_Pushing_A_Cross-Domain_Risk_and_Autonomy_Assessment_of_Assistive_Humanoids|From Side-by-Side Accompaniment to Wheelchair Pushing: A Cross-Domain Risk and Autonomy Assessment of Assistive Humanoids]]

![[assets/2612.29852_first_page.png|800]]

- **arXiv**: [2612.29852](https://arxiv.org/abs/2612.29852)
- **PDF**: https://arxiv.org/pdf/2612.29852
- **详细分析**: [[20_Research/Papers/机器人/From_Side-by-Side_Accompaniment_to_Wheelchair_Pushing_A_Cross-Domain_Risk_and_Autonomy_Assessment_of_Assistive_Humanoids|From Side-by-Side Accompaniment to Wheelchair Pushing: A Cross-Domain Risk and Autonomy Assessment of Assistive Humanoids]]
- **作者**: Yuan Liu, Hongyan Chang, Haohan Li, Shiyu Chen, Brian Baetz, Zhen Gao
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.3（加权：具身智能 0.6，机器人 0.7）
- **关联关键词**: Robotics, Security

#### 研究背景与动机

具身人形机器人正被寄予在老年照护中承担辅助移动任务的期望，但这类能力的真正价值，不仅取决于“能否完成任务”，更取决于是否会在安全、个人选择、尊严与人际关系方面带来额外风险。本文聚焦两类典型移动辅助场景：其一是对可独立行走的老年人进行非接触式室内陪行；其二是人形机器人推动载有乘坐者的轮椅，沿室内到室外路线移动。作者指出，现有讨论往往把任务完成率当作核心指标，而忽视了失控后果、恢复机制、同意与自主性、以及照护成本等更关键的实际问题，因此这篇工作值得关注。

#### 方法概述和架构

作者采用定向的批判性文献综述，并构造两个对照场景来进行跨域风险评估。场景 A 对应室内非接触陪行，重点考察跟踪能力、干预处理、停止行为以及工作人员介入的可达性；场景 B 对应推动载人轮椅，重点分析机器人—轮椅耦合动力学、制动约束以及失控时可能导致的严重后果。两种场景统一从六个维度比较：照护需求与运动控制、安全性与失效模式及人工介入、自主性与同意/尊严、隐私/公平性/社会影响、照护者负担与成本、技术成熟度与证据强度。方法上不是训练新模型，而是通过文献证据汇总与情景化推演，将“能做什么”和“在什么条件下才可做”区分开来，输出对不同应用边界的风险判断与分阶段验证建议。

#### 实验结果分析

比较结果表明，两类任务在风险等级和成熟度上存在明显差异：室内陪行的风险相对较低，但也只适合在完成跟踪、打断处理、停止行为和人员介入能力验证后，进行受限且有人监督的研究。推动载人轮椅则涉及更复杂的物理耦合和制动安全问题，一旦控制丢失可能带来严重后果；现有证据并不足以支持其在无人监督条件下于室外安全运行。作者强调，成功的辅助不仅要看任务是否完成，还要看用户是否能有效控制、是否存在可接受替代方案、是否具备可靠恢复流程以及机构责任是否清晰。正文节选中未给出具体数值，因此可见文本未给出具体数值。

<details>
<summary>完整摘要</summary>

人形机器人正越来越多地被视为老年人照护中的候选方案，但它们的价值取决于其如何支持日常活动，同时不损害安全、个人选择或人际关系。本研究采用聚焦式批判性文献综述，并构造两个情景来考察移动辅助：情景 A 为对可独立行走的老年人进行非接触式室内陪行；情景 B 为人形机器人推动载有乘坐者的轮椅，并沿着室内到室外的路线移动。我们从六个共享维度对两种情景进行评估：照护需求与运动控制；安全性、失效模式与人工介入；自主性、同意与尊严；隐私、公平性与社会影响；照护者工作负担与成本；以及技术成熟度与证据强度。比较结果揭示了不同层级的风险与准备程度。室内陪行可能只适合在完成跟踪、打断处理、停止行为以及工作人员可达性测试之后，开展受限且有人监督的研究。推动轮椅则引入了耦合物理动力学、制动约束以及在控制丢失时可能出现的严重后果；所综述的证据并不能证明其可在无人监督条件下安全进行室外操作。对于这两种情景而言，成功的辅助都需要可操作的用户控制、可接受的替代方案、可靠的恢复流程，以及清晰的机构责任。因此，我们建议采用分阶段评估，重点衡量安全恢复、参与程度、用户选择、工作人员负担和服务总成本，而不是仅仅看任务完成情况。

</details>

---

### [[20_Research/Papers/具身智能/Conscious_Frontier_Analysis_Model_Learning-Based_Path_Planning_for_PointGoal_Navigation|Conscious Frontier Analysis Model: Learning-Based Path Planning for PointGoal Navigation]]

![[assets/2612.29779_figure.png|800]]

- **arXiv**: [2612.29779](https://arxiv.org/abs/2612.29779)
- **PDF**: https://arxiv.org/pdf/2612.29779
- **详细分析**: [[20_Research/Papers/具身智能/Conscious_Frontier_Analysis_Model_Learning-Based_Path_Planning_for_PointGoal_Navigation|Conscious Frontier Analysis Model: Learning-Based Path Planning for PointGoal Navigation]]
- **作者**: Shri Harish Manoharan, Wei-Yu Chiu, Chao-Tsung Huang
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 强化学习
- **相关性评分**: 2.0（加权：具身智能 0.3，强化学习 0.2，机器人 1.5）
- **关联关键词**: Agent, Robotics, EmbodiedAI

#### 研究背景与动机

PointGoal导航要求移动机器人在没有先验地图的情况下，仅凭当前观测尽可能短地到达目标点，这在搜救、矿井、监控和地下环境等场景中很常见。现有基于frontier的传统方法依赖贪心式前沿选择，容易忽略前沿的重要性；而部分学习式方法要么会选到不可达子目标，要么在不确定环境中出现路径变长、偏离路线等问题。该论文关注如何在部分可观测环境中更稳健地选择前沿并进行路径规划，因此具有较强的机器人落地价值。

#### 方法概述和架构

论文提出 Conscious Frontier Analysis Model（CFAM），将PointGoal导航建模为部分可观测马尔可夫决策过程（POMDP）下的学习式路径规划问题。方法的核心是以occupancy grid map（OGM）为输入，先估计前沿，即已知区域与未知区域之间的边界点，再对候选前沿进行价值评估，选择预期代价最低的前沿作为下一步子目标。为降低标准POMDP递归求解的复杂度，作者引入一种基于belief的Bellman方程改写，并通过“抽象”方式提前评估失败代价，从而减少搜索深度与计算开销。网络部分使用改造后的ResNet18，输入OGM和目标信息，输出每个frontier对应的距离代价或价值标量，用于构造奖励并驱动高层决策。训练时使用合成地图生成样本，以减轻新环境带来的采样偏差；推理时可结合3D Lidar、2D Lidar或RGB-D传感器生成OGM，再由高层选择frontier、低层执行运动控制，形成层级式导航流程。

#### 实验结果分析

作者在Habitat模拟器上，基于Matterport3D大规模室内RGB-D数据集进行了评测，并将CFAM与传统frontier-based model、active neural SLAM和learning augmented model进行比较。实验显示，该方法在环境中的路径成功完成率达到90.7%，相较传统frontier-based model提升27.9%，相较active neural SLAM提升14.3%，相较learning augmented model提升2.8%。在部分路径上，模型的normalized path length还比Habitat中的当前强基线提升3.6%。此外，文中还提到在真实机器人上进行了验证，表现有效；可见文本未给出具体数值。

<details>
<summary>完整摘要</summary>

PointGoal导航的目标是在没有先验地图的情况下，引导移动机器人以尽可能短的距离到达目的地。然而，由于环境存在不确定性，寻找可行解变得复杂。为了解决这一问题，我们提出了一种基于部分可观测马尔可夫决策过程的conscious frontier analysis model。我们的模型使用合成地图进行训练，并选择frontier（即已知区域与未知区域之间的点）。借助强化学习框架进行路径规划，该模型能够在没有先验建图的情况下高效导航，增强探索与路径搜索能力，从而在未知环境中到达PointGoal。我们使用一种经过修改、基于belief的Bellman方程来评估未能到达目标的代价，从而选择关联代价最小的frontier。此外，我们训练了一个改造后的ResNet18模型来识别每个frontier的代价及其重要属性。我们在Habitat模拟器上，使用大规模RGB-D室内数据集Matterport3D评估了模型性能，结果表明该模型在环境中的路径成功完成率达到90.7%，比传统frontier-based model高27.9%，比active neural SLAM高14.3%，比learning augmented model高2.8%。在某些路径上，该模型在Habitat模拟器的最先进基线normalized path length上还提升了3.6%。此外，我们也在真实机器人上验证了该模型的有效性，结果证明其是有效的。该模型支持3D Lidar、2D Lidar和RGB-D感知，使其能够在复杂环境中探索，并在定位目标frontier之前完成有效搜索；同时，合成地图降低了新环境中的采样偏差。

</details>

---

### [[20_Research/Papers/具身智能/Admissible_Over_Winning_Rational_Reactive_Synthesis_in_Robotics|Admissible Over Winning: Rational Reactive Synthesis in Robotics]]

![[assets/2612.29641_figure.png|800]]

- **arXiv**: [2612.29641](https://arxiv.org/abs/2612.29641)
- **PDF**: https://arxiv.org/pdf/2612.29641
- **详细分析**: [[20_Research/Papers/具身智能/Admissible_Over_Winning_Rational_Reactive_Synthesis_in_Robotics|Admissible Over Winning: Rational Reactive Synthesis in Robotics]]
- **作者**: Karan Muvvala, Morteza Lahijanian
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 2.1（加权：具身智能 0.6，机器人 1.5）
- **关联关键词**: Robotics

#### 研究背景与动机

在机器人反应式综合中，系统通常被建模为与动态环境交互的二人博弈，目标是从高层任务需求自动生成可执行策略。现有方法大多依赖“必胜策略”，但在很多真实场景里，尤其是有人参与的协作操作、导航和操控任务中，必胜策略可能根本不存在，导致机器人只能“放弃”任务。本文关注的问题是：当无法保证必胜时，机器人是否还能以更理性的方式继续尝试、尽量完成任务，并避免过度乐观或不切实际的假设，这一点对具身智能和人机协作很有价值。

#### 方法概述和架构

论文提出了面向机器人反应式综合的“admissibly-rational strategies（可容许理性策略）”概念，用以超越传统必胜策略。作者先在 LTL_f 任务可表示的有限轨迹目标下，将交互抽象为二人轮流转移的量化博弈，并据此把状态空间划分为 winning、pending 和 losing 三类区域。随后在不同区域分别约束策略行为：在 winning 区域优先实现任务同时寻求合作，在 pending 区域保持任务可行性而不轻易放弃，在无法保证可行时引入 hopeful-admissible 的“有希望”行为，避免对环境做过强假设。该方法最终输出一个记忆无关（memoryless）的策略，可直接用于机器人执行。作者还给出基于固定点（fixed-point）的高效综合算法，实现从任务规范到策略的自动生成。

#### 实验结果分析

论文在移动机器人与机器人操控两个方向的基准和案例研究中验证了方法，实验覆盖网格世界和人机操控域。与相关的 best-effort、一般 admissible 以及传统赢策略思路相比，所提策略在定量与定性上都表现出更符合机器人任务执行习惯的行为。文中强调其综合算法是 sound and complete 的，并且策略可以用无记忆形式实现；可见文本未给出具体数值，但结果表明该方法在行为质量与可计算性上均具有优势。

<details>
<summary>完整摘要</summary>

反应式综合是一种从高层（任务）需求出发，为机器人合成策略以与动态环境交互的框架。通常，这通过将交互建模为一个二人可达性博弈并计算必胜策略来实现。然而，即便在很简单的场景中，必胜策略也可能不存在。在这种情况下，机器人仍然希望尽力尝试完成任务，而不是“放弃”。在本文中，我们探索可容许性（admissibility）的概念，以定义适用于机器人系统的超越必胜策略。我们引入一种可容许策略的排序，并定义可容许理性策略：它们在可能时力求必胜且具备协作性，在必要时则保持任务可行性并保持“有希望”的态度。我们对这类策略进行了理论分析，证明只要任务可实现，它们总是存在，并且可以用无记忆策略来实现。随后，我们提出一种基于固定点的高效综合算法来生成这类策略。最后，通过移动机器人和机器人操控中的基准测试与案例研究，我们展示了可容许理性策略在定量和定性两个层面都能产生理想行为。

</details>

---

### [[20_Research/Papers/强化学习/ShadowMimic_Frozen_Proprioceptive_Dynamics_for_Humanoid_Motion_Tracking_and_Structured_Hardware_Adaptation|ShadowMimic: Frozen Proprioceptive Dynamics for Humanoid Motion Tracking and Structured Hardware Adaptation]]

![[assets/2612.29589_figure.png|800]]

- **arXiv**: [2612.29589](https://arxiv.org/abs/2612.29589)
- **PDF**: https://arxiv.org/pdf/2612.29589
- **详细分析**: [[20_Research/Papers/强化学习/ShadowMimic_Frozen_Proprioceptive_Dynamics_for_Humanoid_Motion_Tracking_and_Structured_Hardware_Adaptation|ShadowMimic: Frozen Proprioceptive Dynamics for Humanoid Motion Tracking and Structured Hardware Adaptation]]
- **作者**: Fangcheng Jin, Yuqi Wang, Xiaoze Yuan, Guodong Yang, Zhengtao Zhang, En Li, Xinran Yu, Hongzheng Sun, Xiaolong Hui, Tianbo Yang, Boqian Liu
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 世界模型
- **相关性评分**: 2.8（加权：具身智能 1.5，世界模型 0.2，机器人 1.1）
- **关联关键词**: RL, WorldModel

#### 研究背景与动机

全身运动跟踪是人形机器人把人类示范动作（如踢腿、急转和动态切换）转化为可在低层PD伺服上执行的关节控制策略的关键能力。现有基于世界模型的跟踪器虽然已经能在单张GPU上训练，但其动力学模型往往依赖仿真中的特权状态，难以直接上机用于诊断控制延迟、硬件磨损或未建模载荷等真实问题。本文关注的价值在于：它试图把同一个冻结的本体感知动力学预测器同时用于在线延迟补偿和离线硬件适配，从而把“能预测”与“能用于控制修正”统一起来。

#### 方法概述和架构

论文提出 ShadowMimic：先在训练阶段学习一个不依赖动作参考的本体感知SE(3)世界模型与跟踪策略，输入包括本体感觉、相对PD偏差和少量历史信息，输出为关节动作及接触/状态演化预测。其核心是一个冻结的本体感知预测器 F0，在第二阶段用于在线延迟补偿：利用短时历史和当前关节偏差预测短期响应，并通过轻量GRU输出受限的残差修正量。第三阶段则把同一个 F0 用于无滚动的盲动力学识别：仅从机载日志中估计执行器画像，不需要动作捕捉、力矩传感器或仿真回放。得到的执行器画像进一步用于离线Real-to-Sim适配，并通过1-bit cohort信息对训练时世界模型进行条件化，以减小混合域退化。

#### 实验结果分析

实验在两个不同的模拟平台以及六种分布外机器条件上验证了方法。结果表明，结构化物理代理虽然一步预测误差未必最低，但在闭环控制完成率上优于学习式残差MLP；在执行器和惯性失配下，适配能够恢复大部分 oracle 完成率差距，但对低地面摩擦场景几乎没有可检测恢复。论文还发现，仅给训练时世界模型加入一个 cohort bit，就能在不增加 actor 输入的情况下恢复接近联合条件化的收益。物理机实验在 Unitree G1 上进行：在未建模胸部载荷和严重腿部增益退化下，盲识别可帮助适配后的策略完成载荷踢腿且不触发安全停止，并在交替试验中降低关节跟踪误差；节选文本未给出全部对比的具体数值。

<details>
<summary>完整摘要</summary>

世界模型驱动的人形机器人跟踪器如今已经可以在单张 GPU 上训练，但其动力学模型依赖仿真中的特权状态，因此无法直接上机用于诊断控制延迟、硬件磨损或未建模载荷。我们提出 ShadowMimic，它将一个本体感知的全身运动跟踪器与一个冻结的本体感知动力学预测器配对，并在两个时间尺度上复用该预测器：一是用于在线延迟补偿，二是用于在没有动作捕捉、力矩传感器或仿真回放的情况下，仅凭机载短日志进行盲执行器识别。我们进一步利用识别得到的执行器画像进行离线策略适配，研究哪些动力学误差会影响闭环控制。在两个具有明显差异的模拟系统上，尽管结构化物理代理的一步预测误差更高，但其闭环完成率高于学习式残差 MLP。跨六种分布外系统，适配在执行器与惯性失配下恢复了大部分 oracle 完成率差距（对支撑相滑移的恢复有限），但在低地面摩擦情况下没有观察到可检测的恢复。仅在训练时世界模型上加入一个 cohort bit 进行条件化，便能在不增加 actor 输入的前提下恢复联合条件化世界模型与 critic 的大部分收益。在一台携带未建模胸部载荷的物理 Unitree G1 上，利用与任务无关的舞蹈日志进行盲识别，使同一个适配策略能够在不触发安全停止的情况下完成带载踢腿，同时保持无载执行能力；在严重腿部增益退化下的交替配对试验中，也降低了关节跟踪误差。

</details>

---

### [[20_Research/Papers/具身智能/STAGE-WAM_Hierarchical_Generative_Replay_for_Continual_Robot_Learning_with_World_Action_Models|STAGE-WAM: Hierarchical Generative Replay for Continual Robot Learning with World Action Models]]

![[assets/2612.29539_figure.png|800]]

- **arXiv**: [2612.29539](https://arxiv.org/abs/2612.29539)
- **PDF**: https://arxiv.org/pdf/2612.29539
- **详细分析**: [[20_Research/Papers/具身智能/STAGE-WAM_Hierarchical_Generative_Replay_for_Continual_Robot_Learning_with_World_Action_Models|STAGE-WAM: Hierarchical Generative Replay for Continual Robot Learning with World Action Models]]
- **作者**: Youssef Ghallab, Asif Hanif, Shreya Shukla, Liang Ma, Xiaodan Liang, Fakhri Karray, Ivan Laptev
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.7（加权：具身智能 0.6，机器人 1.1）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

具身智能中的视觉-语言-动作模型可以完成多种机器人操作任务，但在连续学习新技能时，往往会遗忘旧任务。对于机器人来说，直接保存过去的真实演示数据常常受限于存储、隐私或许可条件，因此需要依赖生成式回放来维持旧技能。现有基于世界动作模型的回放方法虽然能合成观测与动作，但如果从整段轨迹开始自回归生成，预测误差会在长序列中不断累积，导致回放质量下降并影响后续任务学习。因此，这篇工作值得关注之处在于：它针对机器人连续学习中“既要记住旧任务、又不能保留旧数据”的核心矛盾，提出了更稳定的分层生成回放方案。

#### 方法概述和架构

论文提出 STAGE-WAM，一种面向世界动作模型的分层生成回放方法。它将每个任务拆解为多个阶段，并为每个阶段配套文本描述；在回放时，模型先根据“任务指令 + 阶段描述”合成一个锚点，锚点包含多视角图像和机器人本体状态。随后，冻结的教师模型从这个锚点出发，只生成较短的局部 rollout，而不是像以往那样从任务起点一路生成完整 episode，从而避免长链式自回归带来的误差累积。训练时，学生模型在新任务真实演示与旧任务合成回放数据上联合优化；旧任务只保留指令和阶段描述，不保存真实观测。为提高回放分配效率，方法还引入 disagreement-guided resampling，根据教师与学生在不同任务-阶段上的动作预测分歧，优先为更容易遗忘的阶段生成更多回放样本。

#### 实验结果分析

作者在 LIBERO 的四个子基准上验证了方法，相比在相同训练预算下的整段回放，STAGE-WAM 能更好地缓解遗忘，同时对新任务的成功率保持可比水平。实验显示，它在旧任务上的成功率提升明显，例如在 LIBERO-Long 上从 8.9% 提升到 70.4%，在 LIBERO-Object 上从 71.8% 提升到 93.6%。此外，论文还在真实的 Franka 机械臂上做了实验，说明该方法不仅在仿真中有效，也能迁移到真实机器人任务。节选中还表明，分层生成回放和分歧驱动重采样都对最终效果有贡献；更细节的消融结果可见正文。

<details>
<summary>完整摘要</summary>

视觉-语言-动作模型能够完成多样化的操作任务，但在学习新行为时，往往会遗忘先前学到的技能。世界动作模型可以通过生成观测和动作来回放这些技能，但在完整 episode 的自回归展开中，预测误差会不断累积，导致回放质量下降，并给任务学习引入错误。为此，我们提出 STAGE-WAM，这是一种分层生成回放方法，它利用了策略训练与世界模型训练的局部结构。给定任务指令和阶段描述，模型会合成一个锚点，其中包含多视角图像以及机器人的本体感知状态。然后，一个冻结的模型副本从这些锚点出发生成短 rollout，使得回放可以从任意任务阶段开始，而无需先生成前面的整段轨迹。此前任务中只需保留任务指令和阶段描述。更新后的模型在这些 rollout 与新的示范数据上共同训练，并优先关注那些其动作预测与冻结模型分歧最大的阶段。在 LIBERO 的全部四个套件上，STAGE-WAM 在相同训练预算下，相比整段 episode 回放减少了遗忘，同时在新任务上取得了可比的成功率。实验表明，它显著提升了先前已学任务的成功率：在 LIBERO-Long 上从 8.9% 提升到 70.4%，在 LIBERO-Object 上从 71.8% 提升到 93.6%。在 Franka 机械臂上的实验进一步证明了这些结果可以迁移到真实世界任务。代码和模型已开放，地址为 https://youssef-ghallab.github.io/STAGE-WAM。

</details>

---

### [[20_Research/Papers/大模型/Targeted_Reinforcement_Learning_via_Agentic_Programmatic_Exploration|Targeted Reinforcement Learning via Agentic Programmatic Exploration]]

![[assets/2612.29497_figure.png|800]]

- **arXiv**: [2612.29497](https://arxiv.org/abs/2612.29497)
- **PDF**: https://arxiv.org/pdf/2612.29497
- **详细分析**: [[20_Research/Papers/大模型/Targeted_Reinforcement_Learning_via_Agentic_Programmatic_Exploration|Targeted Reinforcement Learning via Agentic Programmatic Exploration]]
- **作者**: Bowen Li, Ziyong Ma, Matteo Merler, Yichao Liang, Yifan Lin, Qianwei Wang, Sebastian Scherer, Ruwan Wickramarachchi, Jonathan Francis, Tom Silver
- **cs 子类**: cs.RO
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 具身智能, 机器人, 大模型
- **相关性评分**: 2.9（加权：具身智能 0.9，大模型 0.3，强化学习 1，机器人 0.7）
- **关联关键词**: LLM, Agent, Robotics

#### 研究背景与动机

长时序机器人任务通常需要多种技能协同完成，例如先移动到目标区域、再进行接触丰富的操作，这使得单一策略或纯程序化方案都容易在复杂场景下失效。现有基于大模型的代码智能体虽然能够自动合成机器人技能，但在是否需要引入深度强化学习（RL）、以及把RL用在任务的哪一部分上，经常判断失准：有时过早把过难或过简单的子问题交给RL，导致训练开销变大、效率下降。本文关注的价值在于，它试图让智能体先通过“可执行的程序化探索”摸清任务结构，再有针对性地决定哪些桥接子任务值得交给RL学习，从而提升长时序具身任务的学习效率与鲁棒性。

#### 方法概述和架构

论文提出 EdgeRunner，一个结合程序化探索与目标导向RL的智能体系统。其核心思路是先用代码智能体在任务中构建一个MDP图：从初始区域和目标区域出发，反复提议中间状态区域，并尝试用已有模块合成可执行的程序化技能来连接这些区域。每次成功的程序化技能都会被记录为图中的一条边，形成从初始到目标的部分路径；即使失败，这些失败轨迹也会为后续分解提供线索。若在探索预算内仍无法形成完整路径，系统会根据图结构和未解决的缺口，对候选桥接子MDP进行排序，并为选中的桥接问题生成RL训练环境，学习端到端的桥接策略。最后，系统把程序化技能与RL学到的技能进行链式组合，并通过重构模块生成评估时使用的高层规划器。

#### 实验结果分析

作者在两个仿真长时序任务上评估了 EdgeRunner，覆盖桌面机械臂和 Unitree G1 人形机器人，并与直接分配RL的基线进行了比较。实验显示，EdgeRunner 能更有效地发现可达的中间区域，从而把RL聚焦到更合适的桥接子问题上；整体性能达到或优于人工专家设计的方案。论文还展示了所学技能在真实 Unitree G1 上的 sim-to-real 迁移，说明该方法不仅适用于仿真环境，也具备实际机器人部署潜力。节选中给出了结果表的结构，但可见文本未给出具体数值。

<details>
<summary>完整摘要</summary>

长时序机器人任务需要多样化的技能。将基于LLM的代码智能体与深度强化学习（RL）结合，可能形成一种混合技能库，把模块化程序与端到端学习策略统一起来。然而，我们观察到，智能体往往会高估RL的效果和必要性：它们会过早地把任务中过难或过于简单的部分交给RL，从而导致训练时间延长。为此，我们提出 EdgeRunner，一个利用程序化探索来指导任务分解与RL分配的智能体系统。其关键洞见在于：合成并测试程序化技能，可以揭示任务结构，帮助智能体在真正投入RL之前修正最初的判断。EdgeRunner 首先通过程序化探索构建候选子MDP图；如果在预算内仍未得到完整解，它会对尚未解决的缺口进行排序，并生成RL训练环境来学习端到端的桥接策略。随后，这些技能被组合起来执行完整任务。我们在两个仿真任务上评估了 EdgeRunner，涵盖桌面机械臂和 Unitree G1 人形机器人，结果表明其性能可与人类专家相当甚至更优。实验还显示，程序化探索能够引导智能体找到更有针对性的RL子问题。我们进一步在一个长时序全身行走-操作任务中展示了所学技能从仿真到真实机器人的迁移效果。

</details>

---
