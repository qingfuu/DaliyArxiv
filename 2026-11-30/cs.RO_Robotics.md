# cs.RO | Robotics | 2026-11-30

#arxiv #ComputerScience

**论文数**: 45

### [[20_Research/Papers/机器人/Sharing_the_Spotlight_Evaluating_Robot_Shadow_Art_in_a_Shared_Human-Robot_Environment|Sharing the Spotlight: Evaluating Robot Shadow Art in a Shared Human-Robot Environment]]

![[assets/2611.37915_first_page.png|800]]

- **arXiv**: [2611.37915](https://arxiv.org/abs/2611.37915)
- **PDF**: https://arxiv.org/pdf/2611.37915
- **详细分析**: [[20_Research/Papers/机器人/Sharing_the_Spotlight_Evaluating_Robot_Shadow_Art_in_a_Shared_Human-Robot_Environment|Sharing the Spotlight: Evaluating Robot Shadow Art in a Shared Human-Robot Environment]]
- **作者**: Soujanya C Aryal, Simin Liu, Ivy Xiao He, Adriana Schulz, Stefanie Tellex
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.6（加权：具身智能 0.3，机器人 1.3）
- **关联关键词**: Robotics, ComputerVision, Systems

#### 研究背景与动机

《Sharing the Spotlight: Evaluating Robot Shadow Art in a Shared Human-Robot Environment》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robot performance is often evaluated by task success in a fixed environment, even when robots must adapt their behavior around people. We present UMBRA, a multi-robot shadow-art system that uses staged, image-space-decomposed optimization to arrange robotic arms into target silhouettes, and a wall camera to adapt those compositions when a person's shadow enters the projection. On an empty wall, UMBRA achieves 0.77 mean IoU across 562 silhouettes using the best result from ten optimization seeds per target, and 34 study participants recognized 85.8% of its simulated and 68.8% of its physical shadows. We then use UMBRA to study three aspects of behavior in a shared visual environment: accommodating the person, preserving the task, and verifying predicted outcomes. In simulated intrusions, a reaction that explicitly preserves the target retains more of it than one prioritizing clearance and motion (0.84 vs. 0.76), with slightly higher residual overlap. Under simulated model mismatch, predicted clearance often disagrees with the resulting projection. In 11 physical trials with a fixed cardboard-hand stand-in, wall-camera verification and retry let both reactions meet an image-space clearance threshold in the visible margin around the stand-in. These results show why task retention, visual interference, and agreement between predicted and observed outcomes should be reported together.

</details>

---

### [[20_Research/Papers/强化学习/Safe_Physical_Human-Robot_Rolling_Technique_on_Realistic_Human_Models_using_Reinforcement_Learning|Safe Physical Human-Robot Rolling Technique on Realistic Human Models using Reinforcement Learning]]

![[assets/2611.37831_figure.png|800]]

- **arXiv**: [2611.37831](https://arxiv.org/abs/2611.37831)
- **PDF**: https://arxiv.org/pdf/2611.37831
- **详细分析**: [[20_Research/Papers/强化学习/Safe_Physical_Human-Robot_Rolling_Technique_on_Realistic_Human_Models_using_Reinforcement_Learning|Safe Physical Human-Robot Rolling Technique on Realistic Human Models using Reinforcement Learning]]
- **作者**: Diego Williams, Elizabeth Peiros, Michael Owens, Soofyian Atar, Yuheng Zhi, Chris D'Ambrosia, Ananya Rao, Michael C. Yip
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 强化学习, 具身智能
- **相关性评分**: 1.8（加权：具身智能 0.3，强化学习 0.6，机器人 0.9）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《Safe Physical Human-Robot Rolling Technique on Realistic Human Models using Reinforcement Learning》归入 机器人、强化学习、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；围绕策略学习或控制策略展开；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、强化学习、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：OpenSim。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Rolling and maneuvering patients is a critical task required in healthcare and in field medicine. While robots have demonstrated an ability to roll human-shaped objects, there has not yet been a work to define safe policies for realistic interactions. In this work, we developed a policy for safely rolling patients or injured persons with a realistic human model. The model includes mass, all major body joints, scalability, mass distribution, and inertia properties defined through biomechanics literature. Our policy properly constrains the desired motion of the human during the roll to protect the spinal column, the lumbar-thoracic region, which is the focal point for safety in these types of maneuvers. Our model also considers the safety of any joints known to be injured and penalizes motion of injured joints in the policy development. The developed policies with these safety considerations were deployed on 5 real human models and were able to execute safe successful rolling maneuvers 70.2% of the time. With injury awareness, the policies were able to reduce the motion of the injured joint by a maximum of 31%.

</details>

---

### [[20_Research/Papers/机器人/Propeller_Damage_Detection_Adapting_Models_to_Diverse_UAV_Sizes|Propeller Damage Detection: Adapting Models to Diverse UAV Sizes]]

![[assets/2611.37770_figure.png|800]]

- **arXiv**: [2611.37770](https://arxiv.org/abs/2611.37770)
- **PDF**: https://arxiv.org/pdf/2611.37770
- **详细分析**: [[20_Research/Papers/机器人/Propeller_Damage_Detection_Adapting_Models_to_Diverse_UAV_Sizes|Propeller Damage Detection: Adapting Models to Diverse UAV Sizes]]
- **作者**: Gabriel Torre, Claudio Pose, Juan Giribet
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: ComputerVision

#### 研究背景与动机

《Propeller Damage Detection: Adapting Models to Diverse UAV Sizes》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

This study introduces a methodology to train a model for detecting propeller damage in unmanned aerial vehicles (UAVs), and demonstrates how this model can be modified for use in various UAV sizes through a novel domain adaptation method anchored in the vehicles' physics. The damage detection model is trained by simulating propeller failure, specifically by chipping away the tip of a propeller. A key feature is that the detection model uses only inertial sensors that are standard in commercial UAVs, making it broadly applicable without the need for additional hardware.

</details>

---

### [[20_Research/Papers/具身智能/Bridging_Stability_and_Flexibility_in_Deformable_Object_Robotics_Grasping_across_FEM,_SPH_and_Spring-Regularized_SPH_Models|Bridging Stability and Flexibility in Deformable Object Robotics Grasping across FEM, SPH and Spring-Regularized SPH Models]]

![[assets/2611.37740_first_page.png|800]]

- **arXiv**: [2611.37740](https://arxiv.org/abs/2611.37740)
- **PDF**: https://arxiv.org/pdf/2611.37740
- **详细分析**: [[20_Research/Papers/具身智能/Bridging_Stability_and_Flexibility_in_Deformable_Object_Robotics_Grasping_across_FEM,_SPH_and_Spring-Regularized_SPH_Models|Bridging Stability and Flexibility in Deformable Object Robotics Grasping across FEM, SPH and Spring-Regularized SPH Models]]
- **作者**: Leyi Ye, Stanley C. Obilikpa, John Oyekan
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.9（加权：具身智能 1.8，机器人 1.1）
- **关联关键词**: Robotics, EmbodiedAI, ComputerVision

#### 研究背景与动机

《Bridging Stability and Flexibility in Deformable Object Robotics Grasping across FEM, SPH and Spring-Regularized SPH Models》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：围绕论文提出的建模、算法或系统设计进行实验验证。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；关注鲁棒性或泛化表现。 可见文本中出现的评测对象/数据集包括：DefGraspSim。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Accurate simulation of deformable objects is im- portant for robotic manipulation tasks such as food handling and packaging. The Finite Element Method (FEM) is widely used for solid mechanics and grasp simulation, but its fixed mesh connectivity makes extreme deformation, separation and rupture difficult to represent. Smoothed Particle Hydrodynamics (SPH), by contrast, is mesh-free and naturally accommodates large deformations and complex contact. However, in grasping it can become overly compliant and lose cohesion. In this work, we compare three approaches: (i)FEM represented by DefGraspSim; (ii) SPH implementations in PySPH and Taichi and (iii) a spring-regularized SPH variant (SPH+MSM) that overlays a sparse mass-spring network on the particle set to improve shape retention during grasping. The results show that FEM is the most reliable in mid-range material regimes but struggles at extreme stiffness and near-incompressibility, while baseline SPH captures deformation and slip behaviour more nat- urally but often fails to maintain stable load-bearing contact. The proposed SPH+MSM model substantially improves cohesion and expands the range of stable grasps, while preserving the mesh- free advantages of SPH, at the cost of additional hyperparameter calibration. The Taichi implementation also provides a substantial speed advantage over CPU-based PySPH. Our results show that augmenting SPH with a sparse elastic network can turn an unstable particle-based grasp model into a practical simulator for a broader range of deformable-object grasping tasks. This positions the spring-regularized SPH model as a practical middle ground between the robustness of FEM and the flexibility of mesh-free particle methods for robotic grasp simulation of deformable 3D objects.

</details>

---

### [[20_Research/Papers/强化学习/Learning_Maximal_Lyapunov_Functions_for_Deep_Reinforcement_Learning-based_Controllers_on_Matrix_Lie_Groups|Learning Maximal Lyapunov Functions for Deep Reinforcement Learning-based Controllers on Matrix Lie Groups]]

![[assets/2611.37732_figure.png|800]]

- **arXiv**: [2611.37732](https://arxiv.org/abs/2611.37732)
- **PDF**: https://arxiv.org/pdf/2611.37732
- **详细分析**: [[20_Research/Papers/强化学习/Learning_Maximal_Lyapunov_Functions_for_Deep_Reinforcement_Learning-based_Controllers_on_Matrix_Lie_Groups|Learning Maximal Lyapunov Functions for Deep Reinforcement Learning-based Controllers on Matrix Lie Groups]]
- **作者**: Hamza Tariq, Matthieu Barreau, Adeel Akhtar
- **cs 子类**: cs.RO
- **归属领域**: 强化学习
- **相关领域**: 强化学习
- **相关性评分**: 1.6（加权：强化学习 1.6）
- **关联关键词**: RL, Security, Systems

#### 研究背景与动机

《Learning Maximal Lyapunov Functions for Deep Reinforcement Learning-based Controllers on Matrix Lie Groups》归入 强化学习 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Deep reinforcement learning (RL) is effective at generating policies for orientation and pose control on matrix Lie groups, but gives no estimate of their region of attraction (ROA). We estimate this ROA by a sublevel set of a maximal Lyapunov function, the undiscounted sum of squared distances to the goal, which a neural network learns from its one-step equation. In practice, an actuator may scale its command or act along rotated axes, which can invalidate this estimate. Once this error is identified, we recompute the region for the same policy, without retraining. The regions are verified by interval arithmetic on $\mathsf{SO}(2)$ and checked by sampling and adversarial search on $\mathsf{SO}(3)$, $\mathsf{SE}(2)$ and $\mathsf{SE}(3)$. On 39 policies trained with four RL algorithms, they match or exceed the regions of squared-norm and linearization-based Lyapunov functions. With actuator errors, they exceed both on all 55 closed loops and those of a neural Lyapunov baseline on 49. In MuJoCo simulations of a CubeSat and an underwater vehicle, no trajectory that starts in an estimated region leaves it, including the regions recomputed after actuator errors. Code and animations are available at https://gradslab.github.io/maxlyap_lie_rl .

</details>

---

### [[20_Research/Papers/大模型/Where_Do_You_Mean_Relational_Belief_Communication_for_Functional_Robot_Cooperation|Where Do You Mean? Relational Belief Communication for Functional Robot Cooperation]]

![[assets/2611.37673_figure.png|800]]

- **arXiv**: [2611.37673](https://arxiv.org/abs/2611.37673)
- **PDF**: https://arxiv.org/pdf/2611.37673
- **详细分析**: [[20_Research/Papers/大模型/Where_Do_You_Mean_Relational_Belief_Communication_for_Functional_Robot_Cooperation|Where Do You Mean? Relational Belief Communication for Functional Robot Cooperation]]
- **作者**: Yina Jian
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 大模型, 具身智能
- **相关性评分**: 1.7（加权：具身智能 0.3，大模型 0.3，机器人 1.1）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《Where Do You Mean? Relational Belief Communication for Functional Robot Cooperation》归入 机器人、大模型、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架；引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、大模型、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：ESI-Bench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Spatial intelligence in a robot team depends on whether evidence from one viewpoint can guide another robot's actions. In functional cooperation, robots have different observations, capabilities, costs, and beliefs, and no fixed cooperative sequence is supplied. We ask whether functionally heterogeneous foundation-model agents can construct, revise, and exploit complementary spatial, behavioral, and action-consequence beliefs to self-organize in unseen environments. An overhead observer may see a target but cannot move it, while mobile teammates can pick, push, throw, catch, or transport, yet no single agent can finish the task. We introduce Task-Relevant Relational Belief Communication (TRBC), a human-inspired framework in which each agent uses partial visual observations, ordinary dialogue, and task context to maintain private beliefs and a bounded model of what a particular teammate may know and intend. Messages are treated as uncertain testimony rather than shared state. Agents compare acting, sharing, asking, and remaining silent by their predicted effect on a shared cost-sensitive return. Multimodal foundation models propose referents, relations, utterances, and semantic options, while explicit belief updates and a deterministic verifier retain numerical and execution authority. The inter-agent channel excludes coordinates, maps, structured tokens, and motor commands. We define a frozen protocol spanning pick-load-deliver, obstacle-clearing, physical toss-relay, and held-out task compositions under procedural layouts, occlusion, physical failures, and matched resource budgets. It tests whether distributed belief supports grounded dialogue, adaptive division of labor, recovery, and delivery rather than fluent execution of a fixed script.

</details>

---

### [[20_Research/Papers/具身智能/How_Much_Has_Embodied_AI_Progressed_A_Meta-Analysis_on_Robot_Manipulation_Benchmarks_vs._VLA,_WAM,_and_LLM_Agents|How Much Has Embodied AI Progressed? A Meta-Analysis on Robot Manipulation Benchmarks vs. VLA, WAM, and LLM Agents]]

![[assets/2611.37509_figure.png|800]]

- **arXiv**: [2611.37509](https://arxiv.org/abs/2611.37509)
- **PDF**: https://arxiv.org/pdf/2611.37509
- **详细分析**: [[20_Research/Papers/具身智能/How_Much_Has_Embodied_AI_Progressed_A_Meta-Analysis_on_Robot_Manipulation_Benchmarks_vs._VLA,_WAM,_and_LLM_Agents|How Much Has Embodied AI Progressed? A Meta-Analysis on Robot Manipulation Benchmarks vs. VLA, WAM, and LLM Agents]]
- **作者**: Gang Yang, Nigel Jian Wei Goh, Shuo Sun, Christina Dao Wen Lee, Xinru Wang, Alok Prakash, Chee Leong Teo, Marcelo H. Ang, Thomas W. Malone
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 6.6（加权：具身智能 4.5，大模型 1，机器人 1.1）
- **关联关键词**: LLM, Multimodal, Agent

#### 研究背景与动机

《How Much Has Embodied AI Progressed? A Meta-Analysis on Robot Manipulation Benchmarks vs. VLA, WAM, and LLM Agents》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：OpenVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robot manipulation policies, from vision-language-action models (VLAs) and world-action models (WAMs) to, most recently, large language model (LLM) agents, now improve within months. However, each benchmark separates them only over a narrow range: older benchmarks saturate, while on newer ones most policies score in the single digits, so policies evaluated on different benchmarks cannot be compared and the pace of progress cannot be measured. We place policy capabilities and task difficulties from different benchmarks on one Elo scale, linking the benchmarks through the policies they share, as test linking does for exams in educational measurement; on this scale, a policy's odds of success on a task are the ratio of its capability to the task's difficulty. Applied to 44 policies released between December 2022 and October 2026 on LIBERO, SimplerEnv, RoboTwin 2.0 and RoboDojo (212 test cases, 395,092 trials), the scale predicts a policy's results on a benchmark hidden from the fit with an error of 6.8 points in mean score, against 11.9 for the per-task average. On this unified scale, today's best policy is about 18 times as capable as RT-1. On average, policy capability doubled every 8.5 months, and since June 2026 the best policy has improved about ten times as fast as before. Meanwhile, the difficulty of new benchmarks grew about 8.5-fold a year (95% CI: 2-36): the median task of today's hardest benchmark, RoboDojo, is about 1,200 times as difficult as LIBERO's. Benchmarks that were hard at release saturated 7 to 21 months later, and every benchmark except RoboDojo is already saturated. If the pace since June 2026 holds, the best policy will saturate RoboDojo around September 2027, and the tasks that remain hard, open-ended tasks in randomized scenes, are where the next benchmark should build.

</details>

---

### [[20_Research/Papers/机器人/Geometry-Aware_Keyframe_Selection_for_Efficient_Gaussian_Splatting_SLAM|Geometry-Aware Keyframe Selection for Efficient Gaussian Splatting SLAM]]

![[assets/2611.37444_figure.png|800]]

- **arXiv**: [2611.37444](https://arxiv.org/abs/2611.37444)
- **PDF**: https://arxiv.org/pdf/2611.37444
- **详细分析**: [[20_Research/Papers/机器人/Geometry-Aware_Keyframe_Selection_for_Efficient_Gaussian_Splatting_SLAM|Geometry-Aware Keyframe Selection for Efficient Gaussian Splatting SLAM]]
- **作者**: Phuc Nguyen Xuan, Xiem HoangVan, Huu-Hung Nguyen
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: ComputerVision

#### 研究背景与动机

《Geometry-Aware Keyframe Selection for Efficient Gaussian Splatting SLAM》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Redundant keyframes can increase storage consumption and optimization overhead in Gaussian Splatting SLAM. Existing insertion strategies often rely on temporal sampling or individual motion-based criteria, which may not explicitly account for the geometric relationship between a candidate observation and the current reference keyframe. This paper presents a reference-relative keyframe selection framework that evaluates candidate observations using geometric consistency, relative camera motion, and rotation-compensated image displacement. Sparse SuperPoint-LightGlue correspondences are geometrically verified using two-view estimation, and the resulting inlier ratio provides a measure of consistency between the candidate and reference observations. The resulting cues are combined into a utility criterion for selecting keyframes with sufficient geometric consistency and viewpoint variation. Experiments on ReplicaMultiagent and AriaMultiagent show that the proposed method reduces storage consumption by up to 71.0\% and end-to-end runtime by up to 42.8\% compared with Coko-SLAM on the evaluated sequences, while achieving competitive rendering quality. On ReplicaMultiagent, the proposed method reduces average tracking ATE by 21.2-57.9\% compared with Coko-SLAM across the evaluated sequences. An ablation comparing motion-only selection with the proposed criterion further evaluates the effect of incorporating multiple selection cues. Overall, the results show that the proposed keyframe selection strategy can reduce computational overhead while retaining competitive tracking and rendering performance in the evaluated settings.

</details>

---

### [[20_Research/Papers/具身智能/Imagination_Needs_the_Right_History_World-Action_Models_versus_VLAs_for_Long-Horizon_Dexterous_Bimanual_Manipulation|Imagination Needs the Right History: World-Action Models versus VLAs for Long-Horizon Dexterous Bimanual Manipulation]]

![[assets/2611.37173_figure.png|800]]

- **arXiv**: [2611.37173](https://arxiv.org/abs/2611.37173)
- **PDF**: https://arxiv.org/pdf/2611.37173
- **详细分析**: [[20_Research/Papers/具身智能/Imagination_Needs_the_Right_History_World-Action_Models_versus_VLAs_for_Long-Horizon_Dexterous_Bimanual_Manipulation|Imagination Needs the Right History: World-Action Models versus VLAs for Long-Horizon Dexterous Bimanual Manipulation]]
- **作者**: Ji Pei
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.0（加权：具身智能 1.5，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《Imagination Needs the Right History: World-Action Models versus VLAs for Long-Horizon Dexterous Bimanual Manipulation》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Q-VLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

World-action models (WAMs) predict future video together with actions, on the premise that a policy which imagines the future acts better. We test whether this foresight survives deployment, on a nine-stage bimanual routine with two 7-DoF arms and two 20-DoF hands, learned from 2,932 glove-teleoperated demonstrations. A flow-matching VLA and a video-diffusion WAM are trained on the same data with the same action space, served through the same interface and compared offline on held-out episodes. Deployment takes three things from the WAM. History: with the dense visual history it was trained on, the WAM is 1.9 mm more accurate than the VLA, and a control trained without video prediction attributes 0.8 mm of this to imagining the future; with the one frame per request that a robot actually sends, the lead is gone. Time: scored on the actions executed after each policy's measured latency (100 vs. 308 ms), the VLA is 4.0 mm more accurate, and the WAM stays ahead only in keeping a resting hand still. Continuity: both policies jump about 19 mm where consecutive action chunks meet, three times the natural per-frame motion. We turn these observations into four falsifiable hypotheses and a paired, operator-blind real-robot protocol.

</details>

---

### [[20_Research/Papers/具身智能/A_Prior_Knowledge-Based_Deep_Reinforcement_Learning_Method_Enhancing_Autonomous_Guidewire_Navigation_Training_Effect_for_Endovascular_Surger|A Prior Knowledge-Based Deep Reinforcement Learning Method Enhancing Autonomous Guidewire Navigation Training Effect for Endovascular Surgeries]]

![[assets/2611.37128_figure.png|800]]

- **arXiv**: [2611.37128](https://arxiv.org/abs/2611.37128)
- **PDF**: https://arxiv.org/pdf/2611.37128
- **详细分析**: [[20_Research/Papers/具身智能/A_Prior_Knowledge-Based_Deep_Reinforcement_Learning_Method_Enhancing_Autonomous_Guidewire_Navigation_Training_Effect_for_Endovascular_Surger|A Prior Knowledge-Based Deep Reinforcement Learning Method Enhancing Autonomous Guidewire Navigation Training Effect for Endovascular Surgeries]]
- **作者**: Chong Yang, Shuxiang Guo, Weihao Wu, Haoyu Xie
- **cs 子类**: cs.RO
- **归属领域**: 强化学习
- **相关领域**: 强化学习
- **相关性评分**: 1.6（加权：强化学习 1.6）
- **关联关键词**: EmbodiedAI, RL, Systems

#### 研究背景与动机

《A Prior Knowledge-Based Deep Reinforcement Learning Method Enhancing Autonomous Guidewire Navigation Training Effect for Endovascular Surgeries》归入 强化学习 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：DRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

This research aims to address the critical challenges of applying Deep Reinforcement Learning (DRL) to autonomous guidewire navigation in vascular interventional surgery, namely the sample inefficiency of training and the anatomically misleading signals from conventional reward metrics. A novel DRL framework that strategically integrates anatomical prior knowledge is presented. A Dijkstra-based geodesic distance metric is employed in place of the Euclidean distance to define a reward signal that better reflects vascular anatomy. In addition, an efficient discretized, stacked state-space representation is introduced to substantially reduce dimensionality and alleviate partial observability. These components are integrated within a Deep Q-Network (DQN) architecture featuring an action-differentiated reward scheme. Simulations are conducted on a hepatic venous model and the results demonstrated that the proposed method substantially accelerated training convergence and effectively suppressed oscillatory behaviors, learning more direct and optimal trajectories.

</details>

---

### [[20_Research/Papers/机器人/Control_of_a_Biomimetic_Robotic_Finger_Using_Antagonistic_Twisted_and_Coiled_Polymer_Actuators_Simulation_and_Experimental_Validation|Control of a Biomimetic Robotic Finger Using Antagonistic Twisted and Coiled Polymer Actuators: Simulation and Experimental Validation]]

![[assets/2611.37099_figure.png|800]]

- **arXiv**: [2611.37099](https://arxiv.org/abs/2611.37099)
- **PDF**: https://arxiv.org/pdf/2611.37099
- **详细分析**: [[20_Research/Papers/机器人/Control_of_a_Biomimetic_Robotic_Finger_Using_Antagonistic_Twisted_and_Coiled_Polymer_Actuators_Simulation_and_Experimental_Validation|Control of a Biomimetic Robotic Finger Using Antagonistic Twisted and Coiled Polymer Actuators: Simulation and Experimental Validation]]
- **作者**: Mahdi Nozari, Aghil Yousefi-Koma, Alireza Naeini
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 2.1（加权：具身智能 0.6，机器人 1.5）
- **关联关键词**: Robotics

#### 研究背景与动机

《Control of a Biomimetic Robotic Finger Using Antagonistic Twisted and Coiled Polymer Actuators: Simulation and Experimental Validation》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：围绕论文提出的建模、算法或系统设计进行实验验证。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

The advancement of smart materials has contributed to their expanded role in robotics, despite their typically low operational frequency. Examples of these materials include SMA wires and TCPs, which are activated by heat and require cooling to return to their original state without external forces. This study introduces a new mechanism for the Surena-V humanoid robot's finger, inspired by the function of the human hand. The design incorporates two TCP actuators and tendons to control the flexion and extension motion of the finger joint in contrast to studies where a spring returned mechanism is cooled with air flow or water to allow the actuator to expand. The force to voltage transfer function of the TCP actuators were established. Additionally, a PD controller was implemented to regulate the joint angle, with real-time angle measurements recorded via a potentiometer. The resulting data demonstrated that utilizing two antagonistic actuators can effectively control the joint angle without steady-state error or oscillations, without the need to provide cooling or spring return.

</details>

---

### [[20_Research/Papers/具身智能/Benchmarking_Bimanual_Occluded_Grasping_through_State-Grounded_Progress_and_Interaction_Precision|Benchmarking Bimanual Occluded Grasping through State-Grounded Progress and Interaction Precision]]

![[assets/2611.37091_figure.png|800]]

- **arXiv**: [2611.37091](https://arxiv.org/abs/2611.37091)
- **PDF**: https://arxiv.org/pdf/2611.37091
- **详细分析**: [[20_Research/Papers/具身智能/Benchmarking_Bimanual_Occluded_Grasping_through_State-Grounded_Progress_and_Interaction_Precision|Benchmarking Bimanual Occluded Grasping through State-Grounded Progress and Interaction Precision]]
- **作者**: Haodi Liu, Xinhang Yang, Zijie Wei, Sen Cui, Zeyu Zhang, Changshui Zhang
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.8（加权：具身智能 1.5，机器人 0.3）
- **关联关键词**: Robotics, EmbodiedAI, RL

#### 研究背景与动机

《Benchmarking Bimanual Occluded Grasping through State-Grounded Progress and Interaction Precision》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；结果验证了方案可行性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：BiGym, DuoBench, IMBench, RoboEval。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

In bimanual occluded grasping (BOG), one arm creates and, when needed, maintains space for the other to grasp and lift an otherwise inaccessible object. BOG is a representative setting for complex manipulation, combining precise contact, coordination between arms, and multi-stage physical dependencies. As task success alone offers little insight into the execution process, we present Bi-TRACE, a diagnostic benchmark that systematically evaluates bimanual policies along four complementary dimensions: selecting appropriate grasp-enabling strategies from visual observations, assigning assisting and grasping roles according to scene layout, achieving verifiable physical progress across successive task stages, and accurately posing grippers at critical interaction sites. We train six general-purpose policies jointly on four tasks and test them on new layouts of these tasks and on four additional tasks with unseen objects and recolored surroundings. Policies often attempt suitable actions without producing the required physical changes: 98% of failures on the training tasks occur before a firm grasp is secured, and the best policy succeeds in only 30.8% of episodes on these tasks and 2.5% on the new tasks. Moreover, accurate gripper positioning alone does not guarantee successful task execution. These systematic evaluations reveal capability boundaries of current policies and identify concrete targets for improving bimanual grasping and multi-stage manipulation.

</details>

---

### [[20_Research/Papers/具身智能/Beyond_Global_Instructions_Stage-Aware_Coordination_for_Long-Horizon_VLA_Manipulation|Beyond Global Instructions: Stage-Aware Coordination for Long-Horizon VLA Manipulation]]

![[assets/2611.37013_figure.png|800]]

- **arXiv**: [2611.37013](https://arxiv.org/abs/2611.37013)
- **PDF**: https://arxiv.org/pdf/2611.37013
- **详细分析**: [[20_Research/Papers/具身智能/Beyond_Global_Instructions_Stage-Aware_Coordination_for_Long-Horizon_VLA_Manipulation|Beyond Global Instructions: Stage-Aware Coordination for Long-Horizon VLA Manipulation]]
- **作者**: Jingwei Zhang, Xiangrong Sun, Lu Zhang, Zhi-yong Liu
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.0（加权：具身智能 1.5，大模型 0.2，机器人 0.3）
- **关联关键词**: Multimodal, Robotics

#### 研究背景与动机

《Beyond Global Instructions: Stage-Aware Coordination for Long-Horizon VLA Manipulation》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Despite recent progress in VLA models, achieving reliable long-horizon manipulation remains a significant challenge. Our experiments reveal that model success rates drop sharply as task length increases; we hypothesize that as execution unfolds, both task progress and cross-stage dependencies become obscured, posing challenges that current end-to-end approaches have yet to resolve. Based on this observation, we first identify two interrelated bottlenecks in coordinating the different stages of a task: (1) "When to switch": verifying both current-stage completion and next-stage readiness without privileged simulator states or frequent VLM queries; (2) "How to switch": conveying stage information without disrupting the pretrained executor's action generation. To address these issues, we introduce a lightweight stage manager that can be integrated into pretrained VLAs. For "when", a fast monitor combines execution-status predictions and temporal action discrepancy to invoke VLM-based semantic verification. For "how", we employ context-preserving prompting or a lightweight stage residual adapter for prompt-sensitive executors. Experiments show our approach achieves increasingly pronounced gains on longer task compositions. On six RoboCasa365 tasks with at least six subtasks, our stage management improves GR00T N1.5 success from 11.67% to 23.00%, and XR-1 success from 36.33% to 40.00%. On five RoboTwin 2.0 tasks, pi0.5 improves from 58.00% to 67.60%. These findings highlight explicit stage coordination and executor-compatible conditioning as important directions for reliable long-horizon VLA manipulation.

</details>

---

### [[20_Research/Papers/具身智能/GroundedDream_Aligning_Physical_Dynamics_in_World_Models_for_Policy_Optimization|GroundedDream: Aligning Physical Dynamics in World Models for Policy Optimization]]

![[assets/2611.36926_figure.png|800]]

- **arXiv**: [2611.36926](https://arxiv.org/abs/2611.36926)
- **PDF**: https://arxiv.org/pdf/2611.36926
- **详细分析**: [[20_Research/Papers/具身智能/GroundedDream_Aligning_Physical_Dynamics_in_World_Models_for_Policy_Optimization|GroundedDream: Aligning Physical Dynamics in World Models for Policy Optimization]]
- **作者**: Hui Liu, Fangqi Zhu, Junhao Li, Xiaoyi Pang, Huang Jiarui, Zhuo Han, Yue Lin, Ying Chen, Hongrui Yin, Xuanzhi Feng, Jie Zhang, Song Guo
- **cs 子类**: cs.RO
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 强化学习, 具身智能, 机器人
- **相关性评分**: 3.1（加权：具身智能 0.6，强化学习 0.8，世界模型 1.2，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《GroundedDream: Aligning Physical Dynamics in World Models for Policy Optimization》归入 世界模型、强化学习、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、强化学习、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Ctrl-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Generative world models hold great promise for scalable robot policy evaluation and optimization in imagined environments. However, their pixel-level training objectives emphasize appearance, so rollouts often look realistic but mispredict the outcomes of actions, especially when errors unfold across multiple video chunks. We introduce GroundedDream, a post-training framework for video world models based on Physical Dynamics Alignment (PDA). Instead of comparing rollouts in pixel space, PDA learns a conditional critic in a predictive latent space that distinguishes the model's own multi-chunk rollouts from reference rollouts. Because the critic is differentiable, the world model can directly minimize the Wasserstein distance estimated by the critic, aligning all chunks of a rollout jointly while flow matching preserves visual fidelity. The aligned model then serves as an imagined environment for policy evaluation and model-based reinforcement learning (RL) of vision-language-action models (VLAs) and world action models (WAMs). Experiments in simulation and on four real-robot tasks show that GroundedDream (1) improves both the physical correctness and the visual quality of long-horizon predictions, (2) evaluates policies more accurately, and (3) yields better policies from model-based RL than other world models, improving real-robot success by 20.0 percentage points over the initial supervised fine-tuned (SFT) policy.

</details>

---

### [[20_Research/Papers/强化学习/PIVOT_Learning_Cooperative_Humanoid_Loco-Manipulation_in_Confined_Spaces|PIVOT: Learning Cooperative Humanoid Loco-Manipulation in Confined Spaces]]

![[assets/2611.36906_figure.png|800]]

- **arXiv**: [2611.36906](https://arxiv.org/abs/2611.36906)
- **PDF**: https://arxiv.org/pdf/2611.36906
- **详细分析**: [[20_Research/Papers/强化学习/PIVOT_Learning_Cooperative_Humanoid_Loco-Manipulation_in_Confined_Spaces|PIVOT: Learning Cooperative Humanoid Loco-Manipulation in Confined Spaces]]
- **作者**: Amir Hossain Raj, Dibyendu Das, Harsh Rangwala, Xuesu Xiao
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 强化学习
- **相关性评分**: 3.0（加权：具身智能 1.5，强化学习 0.2，机器人 1.3）
- **关联关键词**: Robotics, RL, Systems

#### 研究背景与动机

《PIVOT: Learning Cooperative Humanoid Loco-Manipulation in Confined Spaces》归入 具身智能、机器人、强化学习 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；结果验证了方案可行性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

While humanoid robots can walk, carry, and manipulate on their own, many everyday objects, from ladders to dining tables, can be too large for one robot to transport alone and require two to work as a team. In this paper, we develop a learning framework for vision-based cooperative transport, allowing two humanoid robots to carry long and large objects through confined passages. Our approach treats the two robots as a single system built around the load they share: their views are fused in a frame attached to the load, and one policy plans its motion together with both carriers. A unified training pipeline combines simulation, human demonstrations, and real-robot data to supervise one centralized policy, which is then refined with reinforcement learning. Deployed on two humanoid robots, the resulting policy transports diverse objects through corridors with turns, narrowings, and low ceilings, and generalizes to layouts and objects not seen in training.

</details>

---

### [[20_Research/Papers/具身智能/GROW_Grounding_with_Long-Term_Awareness_for_Skill-Incremental_Robotic_Manipulation|GROW: Grounding with Long-Term Awareness for Skill-Incremental Robotic Manipulation]]

![[assets/2611.36825_figure.png|800]]

- **arXiv**: [2611.36825](https://arxiv.org/abs/2611.36825)
- **PDF**: https://arxiv.org/pdf/2611.36825
- **详细分析**: [[20_Research/Papers/具身智能/GROW_Grounding_with_Long-Term_Awareness_for_Skill-Incremental_Robotic_Manipulation|GROW: Grounding with Long-Term Awareness for Skill-Incremental Robotic Manipulation]]
- **作者**: Haozhi Cao, Yasuhiro Kato, Naoki Morihira, Akinobu Hayashi, Ziteng Cui, Yuan Gan, Tatsuya Harada
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.6（加权：具身智能 1.5，机器人 1.1）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《GROW: Grounding with Long-Term Awareness for Skill-Incremental Robotic Manipulation》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：RLBench, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Skill-incremental robotic manipulation requires continuously acquiring new skills while preserving previously learned capabilities. A widely adopted paradigm formulates manipulation as keyframe-wise action prediction, where the policy predicts the next keyframe action from the current observation and instruction. Applying skill-incremental learning to such keyframe-based manipulation introduces a fundamental level mismatch: local keyframe supervision and replay provide limited explicit guidance for preserving the long-term semantics of complete skill execution. To address this discrepancy, we propose GROW (Grounding with Long-Term Awareness), a continual manipulation framework that incorporates long-horizon action semantics across perception, action prediction, and replay, enabling skill-level semantics to be better captured and preserved across stages. At the perception level, GROW introduces dual-horizon grounding to regularize cross-modal attention toward both immediate interaction targets and long-horizon task goals. An auxiliary action chain predictor further captures how each skill evolves toward completion through instruction-conditioned future action prediction. The resulting action-chain predictions are additionally exploited for chain-based replay herding, enabling replay selection based on trajectory-level skill semantics. Experiments on RLBench simulation and real-world manipulation tasks show that GROW consistently improves performance over prior skill-incremental learning approaches. Code will be released upon acceptance.

</details>

---

### [[20_Research/Papers/大模型/Predictive_Code_Worlds_Write_the_World_First,_Then_Predict_It,_for_Robot_Code_Agents|Predictive Code Worlds: Write the World First, Then Predict It, for Robot Code Agents]]

![[assets/2611.36808_figure.png|800]]

- **arXiv**: [2611.36808](https://arxiv.org/abs/2611.36808)
- **PDF**: https://arxiv.org/pdf/2611.36808
- **详细分析**: [[20_Research/Papers/大模型/Predictive_Code_Worlds_Write_the_World_First,_Then_Predict_It,_for_Robot_Code_Agents|Predictive Code Worlds: Write the World First, Then Predict It, for Robot Code Agents]]
- **作者**: Ge Wang, Zhixin Mai, Zheng Sun, Mingkai Jia, Ziyue Zhu, Zhen Li
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 大模型, 具身智能
- **相关性评分**: 2.0（加权：具身智能 0.3，大模型 0.6，机器人 1.1）
- **关联关键词**: LLM, Agent, Robotics

#### 研究背景与动机

《Predictive Code Worlds: Write the World First, Then Predict It, for Robot Code Agents》归入 机器人、大模型、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、大模型、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Code-as-policy agents write robot programs on top of perception and motion APIs, and how well they do depends heavily on the language model behind them. Masks, depth and bounding boxes are not a model of the task's world, so the model has to work that world out by itself. We present Predictive Code World (PCW), in which the agent writes the world down before the policy and then makes that world predictive. The agent first writes a code world, an executable model of its task that keeps measured facts, predicts what each action should change and judges progress toward the goal, and writes its skill on it. Once the skill works, the code world also predicts the observable outcome of each subgoal. These world predictions come from the same agent as the skill they check and are not trusted by default: faults injected during development label their verdicts, and only predictions certified on these labels may roll the program back. With a small open-weight model, Qwen3.8-Flash, and self-improvement, PCW reaches 89.4% success on 80 LIBERO-Pro tasks, surpassing ASPIRE with the same model, a larger open-weight model, and even the closed-source Claude Opus 4.6; its gains carry over to Robosuite and BEHAVIOR-1K. Under disturbances, world predictions catch failures that would otherwise go unnoticed and recover from them.

</details>

---

### [[20_Research/Papers/具身智能/How_Force_Enters_Matters_FiLM_Conditioning_for_Behavior-Cloned_VLA_Policies|How Force Enters Matters: FiLM Conditioning for Behavior-Cloned VLA Policies]]

![[assets/2611.36786_first_page.png|800]]

- **arXiv**: [2611.36786](https://arxiv.org/abs/2611.36786)
- **PDF**: https://arxiv.org/pdf/2611.36786
- **详细分析**: [[20_Research/Papers/具身智能/How_Force_Enters_Matters_FiLM_Conditioning_for_Behavior-Cloned_VLA_Policies|How Force Enters Matters: FiLM Conditioning for Behavior-Cloned VLA Policies]]
- **作者**: Chanho Lee
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.3（加权：具身智能 1.8，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《How Force Enters Matters: FiLM Conditioning for Behavior-Cloned VLA Policies》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；给出系统化方法或工具；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；结果验证了方案可行性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：FM-VLA, ForceVLA, TA-VLA, Tactile-VLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) policies increasingly receive wrist wrench and contact signals in their state, yet a behavior-cloned policy given the full wrench can still fail to bind its behavior to it. On a real-robot suction picking task with a force-sensitive payload -- a hard contact-force limit, so that force must govern when the descent ends -- a naively fine-tuned VLA shows the familiar failure: the wrench in its state does not come to govern its behavior, and it presses on through contact until an external safety limit intervenes. We present a conditioning pathway that changes how force is delivered, not what is delivered: a condition vector $\hat{c}$ (contact, force magnitude, seal) computed from signals the policy already receives and fed to the VLA through a FiLM layer. The pathway has three properties. It is drop-in: no backbone change, no new information, no cost in imitation error, and, since it touches only the state input, it applies to any VLA that consumes a proprioceptive state. It is retrofittable: attached to an already-trained naive policy and trained further on the same demonstrations, it rewires how that policy responds to force. And it generalizes beyond the demonstrations: because force magnitude reaches the action through FiLM's affine modulation, the policy brakes harder the harder it is pressed, stopping and retreating at forces beyond the demonstrations, where imitation alone leaves the response unspecified; and because the stop is tied to force rather than to appearance, picks succeed at a stack height absent from training. We also ran it on our robot: every FiLM-policy pick stops on its own at low contact force, whereas the naive policy drives contact force past the limit in every attempt, and on-robot counterfactual probes reproduce the offline crossover.

</details>

---

### [[20_Research/Papers/具身智能/Latent_Safety_Filtering_for_Humanoid_Locomotion_Using_Hamilton-Jacobi_Reachability|Latent Safety Filtering for Humanoid Locomotion Using Hamilton-Jacobi Reachability]]

![[assets/2611.36684_figure.png|800]]

- **arXiv**: [2611.36684](https://arxiv.org/abs/2611.36684)
- **PDF**: https://arxiv.org/pdf/2611.36684
- **详细分析**: [[20_Research/Papers/具身智能/Latent_Safety_Filtering_for_Humanoid_Locomotion_Using_Hamilton-Jacobi_Reachability|Latent Safety Filtering for Humanoid Locomotion Using Hamilton-Jacobi Reachability]]
- **作者**: Junyi Li
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 强化学习, 大模型
- **相关性评分**: 4.1（加权：具身智能 2.7，大模型 0.1，强化学习 0.2，机器人 1.1）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《Latent Safety Filtering for Humanoid Locomotion Using Hamilton-Jacobi Reachability》归入 具身智能、机器人、强化学习 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架；使用 Transformer/基础模型结构；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Safe locomotion remains a challenge for humanoid robots navigating environments with obstacles. Although learning-based locomotion controllers enable effective velocity tracking, they do not necessarily ensure navigation safety. This project develops a learning-based safety filtering framework to reduce collisions while maintaining the velocity-tracking capabilities of a nominal locomotion controller. The proposed safety filter maps visual observations and LiDAR point clouds and nominal velocity commands to safe ones. The filter is based on Hamilton-Jacobi reachability and is trained using actor-critic algorithms. The actor estimates the safest policy and the critic estimates the safety of that policy at different states. We evaluate vision-based, LiDAR-based, and multimodal safety filters, and the results demonstrate that they improve navigation safety. The LiDAR-Vision safety filters achieve the highest navigation success rate, the lowest collision rate, and the largest minimum obstacle distance, highlighting the benefits of combining complementary sensing modalities for safe navigation. We further deploy the framework on a Unitree G1 humanoid after fine-tuning the filters using trajectories collected from physical demonstrations. These findings show the potential of learning-based safety filtering and multimodal sensing for safer humanoid locomotion.

</details>

---

### [[20_Research/Papers/具身智能/LEAF_Do_Agent-as-Policy_Robots_Notice_and_Fix_Their_Own_Failures|LEAF: Do Agent-as-Policy Robots Notice and Fix Their Own Failures?]]

![[assets/2611.36670_figure.png|800]]

- **arXiv**: [2611.36670](https://arxiv.org/abs/2611.36670)
- **PDF**: https://arxiv.org/pdf/2611.36670
- **详细分析**: [[20_Research/Papers/具身智能/LEAF_Do_Agent-as-Policy_Robots_Notice_and_Fix_Their_Own_Failures|LEAF: Do Agent-as-Policy Robots Notice and Fix Their Own Failures?]]
- **作者**: Yuxiang Xie, Chenyu Zhang, Ho-Jui Fang, Enqiao Lu, Yu-Chiao Huang, Xuanting Ding, Jiaxin Fang, Junqi Jing, Pingyue Sheng, Weikang Wan, Yuxiang Gao, Mengdi Xu
- **cs 子类**: cs.RO
- **归属领域**: 大模型
- **相关领域**: 大模型, 具身智能, 机器人
- **相关性评分**: 1.7（加权：具身智能 0.6，大模型 0.6，机器人 0.5）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《LEAF: Do Agent-as-Policy Robots Notice and Fix Their Own Failures?》归入 大模型、具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型、具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：CoVer-VLA, LEAF-Bench, LLF-Bench, RobotWorld, VRL-Bench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

General-purpose multimodal agents increasingly serve as robot policies that perceive, reason, and act through tools, but whether they use their own failures to improve subsequent actions remains unclear. Existing evaluations conflate clean execution with recovery, while success over repeated attempts can improve through resampling alone. We introduce LEAF (Learning From Failure Benchmark), comprising 40 manipulation tasks built around hidden traps that cannot be resolved by blindly repeating the initial strategy. LEAF supports interchangeable agent and robot harnesses above one MCP interface, while a fine-grained evaluator separates clean success, in-attempt repair, and cross-attempt recovery against memory-free controls. Evaluations establish causal diagnosis as the primary bottleneck for frontier agents: revealing the hidden cause largely eliminates their errors, while weaker agents struggle with diagnosis and execution. VLA and WAM policies show limited recovery after success-only fine-tuning. Retaining interaction history consistently outperforms memory-free retries, yet agents rarely restore undone subgoals and often rationalize subtle anomalies into false completion claims. LEAF-Lite, a prompt-only robot harness derived from these insights, achieves the highest observed first- and three-attempt success rates in our controlled harness comparison while reducing token use. We release the benchmark, code, interface, and over 6 million labeled replay frames with agent reasoning traces.

</details>

---

### [[20_Research/Papers/具身智能/Multi-Robot_Coordination_via_Stochastic_Dynamic_Games_with_Strategic_Decentralized_Sparse_Estimation|Multi-Robot Coordination via Stochastic Dynamic Games with Strategic Decentralized Sparse Estimation]]

![[assets/2611.36620_figure.png|800]]

- **arXiv**: [2611.36620](https://arxiv.org/abs/2611.36620)
- **PDF**: https://arxiv.org/pdf/2611.36620
- **详细分析**: [[20_Research/Papers/具身智能/Multi-Robot_Coordination_via_Stochastic_Dynamic_Games_with_Strategic_Decentralized_Sparse_Estimation|Multi-Robot Coordination via Stochastic Dynamic Games with Strategic Decentralized Sparse Estimation]]
- **作者**: Tianyu Qiu, Filippos Fotiadis, Ufuk Topcu, David Fridovich-Keil
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: Robotics, EmbodiedAI, RL

#### 研究背景与动机

《Multi-Robot Coordination via Stochastic Dynamic Games with Strategic Decentralized Sparse Estimation》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架；引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Multi-robot systems often coordinate using individual, noisy state observations under sensing limitations. Stochastic dynamic games model these robot interactions, but the coupling between control decisions and individual state estimates makes computing equilibrium strategies challenging. We study this problem in N-robot linear-quadratic Gaussian (LQG) games with noisy individual observations. We derive first-order necessary conditions for local Nash equilibrium within the affine feedback class of strategies for fixed linear estimators. Then, we use these conditions in an alternating control-estimation iteration to compute affine feedback equilibrium policies and stepwise minimum-variance estimators. We extend the framework to smooth nonlinear games through iterative linear-quadratic (iLQ) approximations. To reduce sensor usage per robot, we leverage a policy-adaptive group-lasso regularization scheme, assigning smaller group-lasso penalties to estimators associated with larger feedback-gain blocks. It allows robots to allocate observations according to their control needs. Across multi-robot tasks, our method reduces mean robot cost by up to 40.0\% and task-specific metrics (tracking error in formation and minimum separation in navigation) by up to 52.7\% vs. deterministic Nash baselines. Policy-adaptive sparse estimation reduces the need for sensor usage by up to 79.2\%, at the expense of a 4.2\% increase in robot cost compared to dense estimation, offering a tunable trade-off between robot cost and sensor usage.

</details>

---

### [[20_Research/Papers/具身智能/The_Right_Kind_of_Wrong_Counterfactual_Data_for_Reward_Learning_in_Manipulation|The Right Kind of Wrong: Counterfactual Data for Reward Learning in Manipulation]]

![[assets/2611.36563_figure.png|800]]

- **arXiv**: [2611.36563](https://arxiv.org/abs/2611.36563)
- **PDF**: https://arxiv.org/pdf/2611.36563
- **详细分析**: [[20_Research/Papers/具身智能/The_Right_Kind_of_Wrong_Counterfactual_Data_for_Reward_Learning_in_Manipulation|The Right Kind of Wrong: Counterfactual Data for Reward Learning in Manipulation]]
- **作者**: Gokul Kannan Thiruvenkadam, Vishal M. Patel, Homanga Bharadhwaj
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 强化学习, 大模型
- **相关性评分**: 1.6（加权：具身智能 0.6，大模型 0.1，强化学习 0.4，机器人 0.5）
- **关联关键词**: Robotics, RL, ComputerVision

#### 研究背景与动机

《The Right Kind of Wrong: Counterfactual Data for Reward Learning in Manipulation》归入 具身智能、机器人、强化学习 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：DSRL, Real2Sim。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Reinforcement learning (RL) can improve robot policies beyond imitation learning, but it requires rewards that capture task progress and failure. Learning such rewards requires not only successful demonstrations, but also informative counterfactual failures that can guide the model on behaviors to penalize. However, large-scale robot datasets are dominated by successful behavior, and collecting failures on real hardware is expensive. This raises a practical question: given a limited data-collection budget, which sources of counterfactual experience are worth investing in? We compare four sources of failure data: kinesthetic-teaching failures, policy rollouts, human video, and real2sim rollouts, across five real-world manipulation tasks. By keeping the task suite, successful demonstrations, and the evaluation setup fixed, we study the effect of these sources through LoRA adaptation of a reward model and few-shot prompting of a frozen model in two different data scale scenarios. We evaluate the resulting reward models on a custom held-out benchmark of 250 human-annotated policy rollouts, measuring trajectory ranking and success detection. Finally, we use selected reward models to guide RL post-training of $π_0$ and test whether improvements in offline reward quality translate into better robot behavior. In sum, our study examines whether inexpensive counterfactual sources can match or surpass smaller amounts of faithful real-robot failure data when scaled, for improving rewards models in robot manipulation.

</details>

---

### [[20_Research/Papers/具身智能/Do_Navigation_VLA_Models_Ground_What_They_Are_Told_An_Empirical_Audit_of_Landmark-Vision_Alignment_in_VLN|Do Navigation VLA Models Ground What They Are Told? An Empirical Audit of Landmark-Vision Alignment in VLN]]

![[assets/2611.36423_figure.png|800]]

- **arXiv**: [2611.36423](https://arxiv.org/abs/2611.36423)
- **PDF**: https://arxiv.org/pdf/2611.36423
- **详细分析**: [[20_Research/Papers/具身智能/Do_Navigation_VLA_Models_Ground_What_They_Are_Told_An_Empirical_Audit_of_Landmark-Vision_Alignment_in_VLN|Do Navigation VLA Models Ground What They Are Told? An Empirical Audit of Landmark-Vision Alignment in VLN]]
- **作者**: Josh Qixuan Sun, Xiaoying Xing, Yurun Chen, Huaiyuan Weng, Wentao Zhu, Mark Crowley
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.8（加权：具身智能 1.5，机器人 0.3）
- **关联关键词**: Multimodal, EmbodiedAI, ComputerVision

#### 研究背景与动机

《Do Navigation VLA Models Ground What They Are Told? An Empirical Audit of Landmark-Vision Alignment in VLN》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：InternVLA, OmniVLA, OneVLA, TIC-VLA, VQA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-and-language navigation (VLN) requires models to connect route instructions with visual observations when selecting actions, but standard navigation metrics do not reveal which visual evidence supports those actions. We introduce LandMarkVLN, a 7,228-sample evaluation dataset constructed from VLN benchmarks. Each sample contains a navigation instruction, a landmark phrase naming one physical object, current and historical observations, same-instance landmark masks, and local reference actions. Using LandMarkVLN, we audit eight released navigation VLA models with two complementary analyses. First, attribution-based vision-action (VxA) analysis measures whether visual attribution localizes the named landmark and whether such localization is more frequent for acceptable local actions. Only two of 60 VxA evaluations support a positive vision-action association. Second, matched visual intervention compares the output change caused by editing the landmark region with that caused by applying the same edit to a comparable non-landmark region. To distinguish landmark-specific effects from general visual responsiveness, we also apply a full-frame edit that removes image structure from all observations in the evaluated temporal scope. All 23 configurations show a positive mean response to the full-frame edit, but only six support a larger response to the landmark than to the matched control. These results show that acceptable local actions and broad visual sensitivity are not, by themselves, reliable evidence that navigation VLA models rely on the instructed landmarks.

</details>

---

### [[20_Research/Papers/具身智能/HuScale_Scalable_Task-Level_Data_Generation_for_Humanoid_Loco-Manipulation_with_KeypointVLA|HuScale: Scalable Task-Level Data Generation for Humanoid Loco-Manipulation with KeypointVLA]]

![[assets/2611.36260_figure.png|800]]

- **arXiv**: [2611.36260](https://arxiv.org/abs/2611.36260)
- **PDF**: https://arxiv.org/pdf/2611.36260
- **详细分析**: [[20_Research/Papers/具身智能/HuScale_Scalable_Task-Level_Data_Generation_for_Humanoid_Loco-Manipulation_with_KeypointVLA|HuScale: Scalable Task-Level Data Generation for Humanoid Loco-Manipulation with KeypointVLA]]
- **作者**: Guanyu Cai, Zheng Cao, Quanbao Lin, Tengjie Zhu, Guanzhu Ren, Yu Zhang, Tianchen Deng, Yao Mu
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.9（加权：具身智能 1.8，机器人 1.1）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《HuScale: Scalable Task-Level Data Generation for Humanoid Loco-Manipulation with KeypointVLA》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：KeypointVLA, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Scaling humanoid loco-manipulation requires diverse demonstrations of whole-body interaction. However, reliance on human motion demonstrations or per-trajectory engineering remains a major bottleneck to scaling up data generation. We introduce HuScale, a pipeline for scalable task-level data generation and humanoid loco-manipulation with KeypointVLA. For data generation, reusable atomic skills are calibrated through object-centric keypoint poses specified at keyframes by human operators or GPT6 Astra. HuScale then composes these skills into whole-body reference sequences. A shared whole-body tracker is trained to execute these references across randomized scenes, both in simulation and in the real world, enabling scalable task-level data generation without task-specific human motion demonstrations. Successful rollouts yield synchronized visual observations and whole-body actions paired with task instructions. For policy learning and execution, KeypointVLA uses a keypoint-based action head to learn spatial targets from the generated demonstrations. Conditioned on previous action chunks, it learns through blended-target supervision to support error correction and continuity across chunks. Experiments show that HuScale generates up to 683 trajectories (8.62 hours of demonstration data) per hour on a single NVIDIA RTX 4090. A data study across three VLA backbones and six tasks verifies the utility of the generated demonstrations for policy training. We also demonstrate that KeypointVLA, combined with visual augmentation, enables zero-shot transfer to a physical Unitree G1 without real-world demonstrations.

</details>

---

### [[20_Research/Papers/具身智能/PACE-Bench_Physical-interaction_Attribution_and_Capability_Evaluation_for_Vision-Language-Action_Policies|PACE-Bench: Physical-interaction Attribution and Capability Evaluation for Vision-Language-Action Policies]]

![[assets/2611.36256_figure.PNG|800]]

- **arXiv**: [2611.36256](https://arxiv.org/abs/2611.36256)
- **PDF**: https://arxiv.org/pdf/2611.36256
- **详细分析**: [[20_Research/Papers/具身智能/PACE-Bench_Physical-interaction_Attribution_and_Capability_Evaluation_for_Vision-Language-Action_Policies|PACE-Bench: Physical-interaction Attribution and Capability Evaluation for Vision-Language-Action Policies]]
- **作者**: Ta Khanh Ly, Dung D Le
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.1（加权：具身智能 1.8，机器人 0.3）
- **关联关键词**: Multimodal, RL

#### 研究背景与动机

《PACE-Bench: Physical-interaction Attribution and Capability Evaluation for Vision-Language-Action Policies》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：OpenVLA, PACE-Bench, RoboEval, SafeVLA-Bench, StructVLA, UniVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Task-success rates rank Vision-Language-Action (VLA) policies, but a single end-to-end score cannot explain where one policy gains an advantage over another during physical interaction. We introduce PACE-Bench, an interaction-centric evaluation framework that maps closed-loop VLA execution into physically meaningful stages: APPROACH, CONTACT, GRASP, STABLE HOLD, and GOAL COMPLETION. Using evaluator-only simulator state, PACE-Bench supports capability profiling, cross-model capability comparison, stage-wise failure attribution, and matched performance-gap attribution, which decomposes an observed task-success difference into net contributions from stage-specific failure modes on matched episodes. We evaluate pi_0.5, UniVLA, and OpenVLA on 380 matched episodes per policy across four LIBERO suites, obtaining task success rates of 97.4%, 90.8%, and 71.1%, respectively. The attribution analysis reveals that different performance gaps have distinct interaction-level compositions. For UniVLA over OpenVLA, 60% of the net gap is associated with pre-grasp failures, whereas Place/Insert is the largest classified contributor to the pi_0.5-UniVLA gap (36%). Meanwhile, conditional on an observed grasp, STABLE HOLD is nearly saturated across all three policies (98.5-99.7%) despite task-success gaps as large as 26.3 points. PACE-Bench therefore turns aggregate benchmark differences into stage-level behavioral diagnoses, revealing not only whether VLA performance differs, but which physical failure modes are associated with the observed performance gap.

</details>

---

### [[20_Research/Papers/具身智能/DiNBV-Grasp_Real-Time,_Distance-Aware_Two-Stage_Next-Best-View_Planning_for_Robotic_Grasping|DiNBV-Grasp: Real-Time, Distance-Aware Two-Stage Next-Best-View Planning for Robotic Grasping]]

![[assets/2611.36201_figure.png|800]]

- **arXiv**: [2611.36201](https://arxiv.org/abs/2611.36201)
- **PDF**: https://arxiv.org/pdf/2611.36201
- **详细分析**: [[20_Research/Papers/具身智能/DiNBV-Grasp_Real-Time,_Distance-Aware_Two-Stage_Next-Best-View_Planning_for_Robotic_Grasping|DiNBV-Grasp: Real-Time, Distance-Aware Two-Stage Next-Best-View Planning for Robotic Grasping]]
- **作者**: Zilong Xie, Jingyu Gong, Xin Tan, Zhizhong Zhang, Yanyun Qu, Lizhuang Ma, Yuan Xie
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 3.0（加权：具身智能 1.5，大模型 0.4，机器人 1.1）
- **关联关键词**: LLM, Multimodal, Agent

#### 研究背景与动机

《DiNBV-Grasp: Real-Time, Distance-Aware Two-Stage Next-Best-View Planning for Robotic Grasping》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；相关基准、数据或方法仍不充分；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：BitVLA, CoMe-VLA, Contact-GraspNet, FACNet, InstructVLA, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Next-Best-View (NBV) planning is widely adopted for robotic grasping in cluttered and occluded environments. However, existing methods typically assume that a single observation at an arbitrary camera-object distance is sufficient for accurate grasp prediction. This overlooks a critical factor: grasp perception quality is highly sensitive to viewing distance, and the optimal distance varies significantly across object categories and scales. To address this limitation, we propose DiNBV-Grasp, a real-time, distance-aware two-stage NBV framework. In Stage I, we distill a large vision-language model (VLM) into a lightweight planner for global semantic NBV exploration, resolving occlusions and generating an initial grasp hypothesis with low-latency inference. In Stage II, we introduce a local distance-aware refinement mechanism that explicitly models the relationship between viewing distance and grasp success probability. During manipulator approach, a lightweight scoring network evaluates intermediate observations and selects the most informative one for final grasp prediction. Extensive simulation and real-world experiments demonstrate that DiNBV-Grasp consistently improves grasp success rates across diverse objects, particularly for small and occluded targets, while preserving real-time performance, highlighting the importance of distance-aware perception in NBV-based grasping. Our code is available at https://github.com/XieZilongAI/DiNBV-Grasp.

</details>

---

### [[20_Research/Papers/强化学习/DexGO_Dexterous_Grasp_Transition_with_Object_Relocation|DexGO: Dexterous Grasp Transition with Object Relocation]]

![[assets/2611.36195_figure.png|800]]

- **arXiv**: [2611.36195](https://arxiv.org/abs/2611.36195)
- **PDF**: https://arxiv.org/pdf/2611.36195
- **详细分析**: [[20_Research/Papers/强化学习/DexGO_Dexterous_Grasp_Transition_with_Object_Relocation|DexGO: Dexterous Grasp Transition with Object Relocation]]
- **作者**: Jiaxin Li, Hui Zhang, Mark Zander, Mirko Meboldt
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 强化学习
- **相关性评分**: 1.7（加权：具身智能 1.2，强化学习 0.2，机器人 0.3）
- **关联关键词**: EmbodiedAI, RL

#### 研究背景与动机

《DexGO: Dexterous Grasp Transition with Object Relocation》归入 具身智能、机器人、强化学习 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Different tasks require an object to be held in different ways. Humans therefore often adjust their grasp while moving an object into place. Motivated by this, we study grasp transition with object relocation: given a target grasp and a desired object world pose, the hand must transition from its initial grasp to the target grasp while relocating the object to the specified pose. This problem is challenging because the goals specify only the final state without intermediate guidance, and their complexity varies widely, from minor in-hand adjustments to grasp type changes coupled with long-distance relocations. In this work, we present DexGO, a reinforcement learning framework that trains a single policy through progressive task composition. Specifically, we introduce a prerequisite graph that organizes four basic capabilities and their increasingly complex combinations, allowing simpler tasks to provide intermediate guidance for learning more complex ones. We further introduce a task-wise annealed kernel reward and a nonlinear encoding of spatial observations to facilitate precise reaching across a wide range of goal distances. Experiments demonstrate that a single policy can achieve diverse target grasps and object world poses across a wide range of task complexities, producing precise and controllable motions. Project page: https://egoista0326.github.io/dexgo/

</details>

---

### [[20_Research/Papers/具身智能/RoboField_Unstructured_Scene_Generation_and_Task-Adaptive_Simulation|RoboField: Unstructured Scene Generation and Task-Adaptive Simulation]]

![[assets/2611.36161_figure.png|800]]

- **arXiv**: [2611.36161](https://arxiv.org/abs/2611.36161)
- **PDF**: https://arxiv.org/pdf/2611.36161
- **详细分析**: [[20_Research/Papers/具身智能/RoboField_Unstructured_Scene_Generation_and_Task-Adaptive_Simulation|RoboField: Unstructured Scene Generation and Task-Adaptive Simulation]]
- **作者**: Yujia Xie, Pengjun Niu, Yimo Wang, Yubo Zhao, Lechen Ruan, Ke Liu
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 强化学习, 大模型
- **相关性评分**: 1.9（加权：具身智能 0.9，大模型 0.1，强化学习 0.2，机器人 0.7）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《RoboField: Unstructured Scene Generation and Task-Adaptive Simulation》归入 具身智能、机器人、强化学习 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Interactive unstructured scenes are essential for robotics, yet their generation and physical simulation remain particularly time-consuming. RoboField connects multimodal-model-guided scene planning, retrieval and on-demand generation of missing assets, and procedural synthesis to task-adaptive simulation through a shared scene representation. We construct ten environment categories with five visual configurations and use the generated scenes for robot interaction, navigation planning evaluation, and reinforcement learning-based navigation and motion-control training. We further assess task-adaptive simulation through excavation, worm locomotion, and real-robot manipulation replay. Compared with a uniformly fine numerical reference, excavation runtime decreases by 22.8%, with a 0.79% final bucket-load difference. Compared with full-domain simulation, worm locomotion runtime decreases by 44.0%, with a 3D center-of-mass trajectory root-mean-square error (RMSE) of 0.338 mm. Across three layouts and 64 recorded JAKA Mini2 trajectories, task-adaptive replay reduces runtime by 15.0%, while simulated task outcomes agree with real-world observations in 98.44% of cases.

</details>

---

### [[20_Research/Papers/强化学习/Interactive_Diffusion_Policy_Safe_Reactive_Avoidance_through_Proximity_Sensing_in_Human-Robot_Shared_Environments|Interactive Diffusion Policy: Safe Reactive Avoidance through Proximity Sensing in Human-Robot Shared Environments]]

![[assets/2611.36128_figure.png|800]]

- **arXiv**: [2611.36128](https://arxiv.org/abs/2611.36128)
- **PDF**: https://arxiv.org/pdf/2611.36128
- **详细分析**: [[20_Research/Papers/强化学习/Interactive_Diffusion_Policy_Safe_Reactive_Avoidance_through_Proximity_Sensing_in_Human-Robot_Shared_Environments|Interactive Diffusion Policy: Safe Reactive Avoidance through Proximity Sensing in Human-Robot Shared Environments]]
- **作者**: Yeong Gwang Son, Hyunchang Kang, Youngbin Song, Hyunjoon Cho, Hyouk Ryeol Choi
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 世界模型
- **相关性评分**: 1.6（加权：具身智能 0.3，世界模型 0.2，机器人 1.1）
- **关联关键词**: Robotics, RL, WorldModel

#### 研究背景与动机

《Interactive Diffusion Policy: Safe Reactive Avoidance through Proximity Sensing in Human-Robot Shared Environments》归入 机器人、具身智能、世界模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Manipulators sharing a workspace with humans must avoid approaching obstacles while completing their tasks. Such avoidance requires obstacle detection, but camera-based detection can be hindered by occlusion. Avoidance can also move the robot outside the demonstration distribution, making task resumption difficult for a learned policy. These challenges call for a method that integrates reactive avoidance with recovery from out-of-distribution states. In this paper, we propose Interactive Diffusion Policy (IDP), which connects task execution, reactive avoidance, and recovery. Diffusion Policy generates a reference target, and a lower level RMPflow controller integrates target tracking and obstacle avoidance using distance information from proximity sensors. Robot mounted capacitive proximity sensors provide local distance information to compensate for camera observation limitations. Sensor experiments confirmed that the proximity sensors supported avoidance even for occluded and transparent objects that a depth camera failed to detect. To resume the task after avoidance, recovery data are collected by human guidance from off-path states caused by actual RMPflow avoidance. These data are used to train the dynamics model of the Latent Policy Barrier (LPB), which guides task resumption after avoidance. Manipulator experiments under various obstacle conditions showed that the robot resumed the task after avoidance and achieved a task success rate of 91.3%. These results show that IDP integrates collision avoidance and task resumption, enabling task execution that considers both safety and task capability in human shared workspaces.

</details>

---

### [[20_Research/Papers/机器人/Real-Time_Arm_Posture_Estimation_for_Robot-Aided_Physiotherapy_via_RGB-D--Robot_Sensor_Fusion|Real-Time Arm Posture Estimation for Robot-Aided Physiotherapy via RGB-D--Robot Sensor Fusion]]

![[assets/2611.36118_figure.png|800]]

- **arXiv**: [2611.36118](https://arxiv.org/abs/2611.36118)
- **PDF**: https://arxiv.org/pdf/2611.36118
- **详细分析**: [[20_Research/Papers/机器人/Real-Time_Arm_Posture_Estimation_for_Robot-Aided_Physiotherapy_via_RGB-D--Robot_Sensor_Fusion|Real-Time Arm Posture Estimation for Robot-Aided Physiotherapy via RGB-D--Robot Sensor Fusion]]
- **作者**: Yuxuan Hu, Aditya Srivastava, Luka Peternel, Laura Marchal-Crespo, J. Micah Prendergast
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: Robotics

#### 研究背景与动机

《Real-Time Arm Posture Estimation for Robot-Aided Physiotherapy via RGB-D--Robot Sensor Fusion》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：OpenSim。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Real-time estimation of human arm posture and movement can support biomechanical feedback during robot-aided physiotherapy. We present a markerless sensor-fusion framework that combines arm-segment directions from an RGB-D camera with hand pose and twist derived from the robot end effector using a biomechanics-constrained extended Kalman filter (EKF). We evaluated joint-angle and joint-velocity estimation for a seven-degree-of-freedom arm model in 10 participants performing a physical human-robot interaction task, using motion-capture-based biomechanical inverse kinematics as the reference. With participant-specific grip transformations fitted to the motion-capture reference, pooled median absolute errors were 5.8 degrees for joint angles and 5.0 degrees per second for joint velocities. In a matched ablation, fusion reduced median joint-angle error by 27.0% relative to the robot-only EKF. The framework produced estimates at an average of 58.5 Hz on a laptop. Distal joint-angle estimates were sensitive to the assumed hand-to-end-effector transformation. A proof-of-concept demonstration used the estimated arm posture to provide real-time, model-derived shoulder strain feedback during robot-aided physiotherapy movements. The code and dataset are publicly available on GitHub.

</details>

---

### [[20_Research/Papers/具身智能/MoMa-MO_LLM-Guided_Mobile_Manipulation_Among_Movable_Obstacles_with_Attribute-Grounded_Obstacle_Memory|MoMa-MO: LLM-Guided Mobile Manipulation Among Movable Obstacles with Attribute-Grounded Obstacle Memory]]

![[assets/2611.36101_figure.png|800]]

- **arXiv**: [2611.36101](https://arxiv.org/abs/2611.36101)
- **PDF**: https://arxiv.org/pdf/2611.36101
- **详细分析**: [[20_Research/Papers/具身智能/MoMa-MO_LLM-Guided_Mobile_Manipulation_Among_Movable_Obstacles_with_Attribute-Grounded_Obstacle_Memory|MoMa-MO: LLM-Guided Mobile Manipulation Among Movable Obstacles with Attribute-Grounded Obstacle Memory]]
- **作者**: Qijin Song, Weibang Bai
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 大模型, 具身智能
- **相关性评分**: 1.9（加权：具身智能 0.6，大模型 0.6，机器人 0.7）
- **关联关键词**: LLM, Robotics, EmbodiedAI

#### 研究背景与动机

《MoMa-MO: LLM-Guided Mobile Manipulation Among Movable Obstacles with Attribute-Grounded Obstacle Memory》归入 机器人、大模型、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、大模型、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；结果验证了方案可行性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Mobile manipulation in cluttered environments often encounters blocked access to target objects or placement locations, leading to long detours or task failure. Pushing these obstacles offers an alternative, but choosing between pushing and taking a detour requires assessing whether the robot can move them. Semantic and geometric attributes provide initial cues, yet unobserved properties such as loading and friction can cause an apparently movable obstacle to resist pushing. To address this challenge, we introduce a large language model (LLM)-guided framework for Mobile Manipulation among Movable Obstacles (MoMa-MO). The framework incorporates Attribute-Grounded Obstacle Memory (AGOM) to associate semantic and geometric attributes with movability estimates and pushing outcomes in persistent obstacle records. By combining these records with current task and route context, the LLM plans navigation, obstacle pushing, and target manipulation, and revises its plan when execution feedback indicates an ineffective push. Experiments on a quadruped manipulator demonstrate correction of initial movability judgments during repeated observations, adaptation after ineffective pushes, and an overall task success rate of 88\% across five obstacle instances. In a matched comparison with an available detour, the framework maintains the same observed task success rate as navigation-only execution while reducing mean completion time by 31.8\% and mean base travel distance by 48.9\% over successful trials.

</details>

---

### [[20_Research/Papers/具身智能/TrailBlazer-R_Speculative_Decoding_for_Autoregressive_Vision-Language-Action_Models_in_Robotics|TrailBlazer-R: Speculative Decoding for Autoregressive Vision-Language-Action Models in Robotics]]

![[assets/2611.36064_figure.png|800]]

- **arXiv**: [2611.36064](https://arxiv.org/abs/2611.36064)
- **PDF**: https://arxiv.org/pdf/2611.36064
- **详细分析**: [[20_Research/Papers/具身智能/TrailBlazer-R_Speculative_Decoding_for_Autoregressive_Vision-Language-Action_Models_in_Robotics|TrailBlazer-R: Speculative Decoding for Autoregressive Vision-Language-Action Models in Robotics]]
- **作者**: Haibo Hu, Weilan Wang, Qiao Li, Nan Guan, Chun Jason Xue
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 3.2（加权：具身智能 2.1，机器人 1.1）
- **关联关键词**: Multimodal, Robotics

#### 研究背景与动机

《TrailBlazer-R: Speculative Decoding for Autoregressive Vision-Language-Action Models in Robotics》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：CEED-VLA, DeeR-VLA, OpenVLA, PD-VLA, RynnVLA, WorldVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Low-latency inference is essential for deploying autoregressive vision-language-action (VLA) models in robotic manipulation. However, existing acceleration methods often reduce computation without fully addressing the serial dependencies of action generation. We introduce TrailBlazer-R, an approximate speculative decoding framework whose lightweight drafters chart candidate action paths ahead of the frozen target, creating opportunities for parallel inference. We simplify complex seven-dimensional action prediction into three focused behavioral tasks: translational continuity, rotational continuity, and grasp timing. This decomposition enables accurate proposals from lightweight, non-autoregressive drafters trained on target-generated actions. Speculative parallel generation then brings these independently generated components together for joint evaluation in one causal target-model forward pass. Controller-aware acceptance applies motion tolerances in physical units and requires gripper-state agreement, providing interpretable criteria for accepting complete actions while maintaining comparable task performance. Experiments with WorldVLA and RynnVLA-002 achieve $1.42$--$1.44\times$ task-completion speedups across four LIBERO suites on NVIDIA L20 servers, within 0.2 percentage points of the native policies' success rates on average. Deployment on Jetson AGX Orin 64GB further achieves $1.42$--$1.52\times$ task-completion speedups on selected LIBERO-Spatial tasks. Our code is https://github.com/DanileHaibo/Trailblazer-R

</details>

---

### [[20_Research/Papers/具身智能/Speculative_Action_Generation_for_World_Action_Models|Speculative Action Generation for World Action Models]]

![[assets/2611.36009_figure.png|800]]

- **arXiv**: [2611.36009](https://arxiv.org/abs/2611.36009)
- **PDF**: https://arxiv.org/pdf/2611.36009
- **详细分析**: [[20_Research/Papers/具身智能/Speculative_Action_Generation_for_World_Action_Models|Speculative Action Generation for World Action Models]]
- **作者**: Lingkun Xiu, Xiaobo Wang, Bingwen Wei, Ruoyu Zhao, Jiahong Ning, Maoqing Li, Renquan Wan, Xiao-Ping Zhang, Jincheng Yu, Xinlei Chen
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.6（加权：具身智能 0.9，机器人 0.7）
- **关联关键词**: Multimodal, Robotics

#### 研究背景与动机

《Speculative Action Generation for World Action Models》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；结果验证了方案可行性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

World Action Models (WAMs) have shown strong capabilities in robotic manipulation by jointly predicting actions and future visual observations. However, iterative denoising incurs high inference latency, hindering continuous robot control in real time. Although recent methods have reduced the cost of visual prediction at inference, action denoising still requires multiple sequential calls to the action diffusion transformer (DiT) and accounts for over 70% of total inference latency. To address this bottleneck, we propose Speculative Action Generation (SAG), a plug-and-play speculative sampling framework that enables multiple denoising steps per action DiT call without additional training or auxiliary models. Specifically, SAG implements two alternative algorithms: (1) SAG-Residual adapts speculative sampling to deterministic action denoising using a local residual criterion for acceptance and Euler updates for correction. (2) SAG-Coupling reformulates action denoising as a stochastic differential equation to enable probabilistic acceptance and uses coupling for correction. Extensive experiments on simulated and real-world tasks demonstrate that SAG accelerates WAM action generation by $1.7$--$3.3\times$ with comparable task performance and can be extended to flow-based vision language action (VLA) models with up to a $2.9\times$ speedup on $π_{0.5}$. Our project page is available at https://sag-wam.github.io/.

</details>

---

### [[20_Research/Papers/具身智能/GeoAlign_Distilling_Geometric_Priors_for_Real-Time_Robot_Manipulation|GeoAlign: Distilling Geometric Priors for Real-Time Robot Manipulation]]

![[assets/2611.35867_figure.png|800]]

- **arXiv**: [2611.35867](https://arxiv.org/abs/2611.35867)
- **PDF**: https://arxiv.org/pdf/2611.35867
- **详细分析**: [[20_Research/Papers/具身智能/GeoAlign_Distilling_Geometric_Priors_for_Real-Time_Robot_Manipulation|GeoAlign: Distilling Geometric Priors for Real-Time Robot Manipulation]]
- **作者**: Xiangyang Liu, Haosong Peng, Sicheng Tian, Shuhan Zhao, Wenchao Xu, Yufeng Zhan, Yuanqing Xia
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.8（加权：具身智能 1.5，机器人 1.3）
- **关联关键词**: Robotics, ComputerVision

#### 研究背景与动机

《GeoAlign: Distilling Geometric Priors for Real-Time Robot Manipulation》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：Real-World, SpatialVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Imitation-learning policies for robotic manipulation largely rely on 2D visual representations with limited spatial awareness. Large 3D vision foundation models can recover rich geometric priors directly from multi-view RGB observations, but their high computational cost precludes per-frame use in real-time control. We present GeoAlign, a spatial compression framework that distills the last-block features of VGGT into a lightweight, patch-aligned geometry tokenizer without additional 3D sensors. To integrate the resulting geometry tokens with 2D semantic features, we introduce Dual-Gated Cross-Attention, which performs input-adaptive, bidirectional alignment: geometric cues highlight spatially relevant semantic features, while semantic context selects task-relevant geometry before patch-level cross-attention. Experiments on four RoboTwin benchmark tasks and two real-world bimanual manipulation tasks show that GeoAlign outperforms simple feature concatenation, retains 89.2% of the non-deployable teacher's simulation success rate while requiring only 37.9% of its observation-encoding time, and achieves a 75.0% average success rate on the real robot.

</details>

---

### [[20_Research/Papers/具身智能/Anchoring_Attention_in_Clutter_Mask-Guided_Latent_Distillation_for_Vision-Language-Action_Towards_Dexterous_Grasping|Anchoring Attention in Clutter: Mask-Guided Latent Distillation for Vision-Language-Action Towards Dexterous Grasping]]

![[assets/2611.35840_figure.png|800]]

- **arXiv**: [2611.35840](https://arxiv.org/abs/2611.35840)
- **PDF**: https://arxiv.org/pdf/2611.35840
- **详细分析**: [[20_Research/Papers/具身智能/Anchoring_Attention_in_Clutter_Mask-Guided_Latent_Distillation_for_Vision-Language-Action_Towards_Dexterous_Grasping|Anchoring Attention in Clutter: Mask-Guided Latent Distillation for Vision-Language-Action Towards Dexterous Grasping]]
- **作者**: Xuanyu Zhang, He Li, Xinxiang Lou, Lu Chen, Yuxiang Cui, Zhongxiang Zhou, Rong Xiong
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 4.7（加权：具身智能 4.2，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《Anchoring Attention in Clutter: Mask-Guided Latent Distillation for Vision-Language-Action Towards Dexterous Grasping》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；围绕策略学习或控制策略展开；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：OpenVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Dexterous grasping in densely packed same-category clutter remains challenging for Vision-Language-Action (VLA) policies, in part because text-prompted VLAs provide little guidance for selecting among visually identical instances. Although external object masks are commonly provided as visual prompts, making the mask visible does not ensure that the policy maintains focused attention on the masked object -- a failure mode especially consequential for dexterous-hand grasping, where small object-grounding errors directly affect contact and closure. We introduce FOCUS, a novel method for Foreground-aware, Object-anchored Continuous grasping that Uses Self-distillation to turn the mask from a passive visual prompt into a training-time alignment signal internalized by the action pathway. During training, FOCUS injects a mask-derived additive bias into the action expert's cross-attention and distills the resulting object-anchored representation into a bias-free pathway, encouraging control to be related to the mask-specified object region rather than object-specific appearance or illumination. To support sequential grasping across multiple objects, a lightweight progress query token co-attends with state and action tokens to trigger subtask termination and provide phase-aware context. In real-robot experiments at two levels of inter-instance distinguishability, FOCUS achieves 67.5% average grasp success, surpassing all four VLA baselines by at least 26.9 percentage points, with the largest margin (+34.6 points) on the most challenging setting. Additional experiments confirm FOCUS's robustness to unseen object categories (58.4%) and unseen lighting conditions (60.1%), where all four baselines fall below 31%.

</details>

---

### [[20_Research/Papers/机器人/Robot_View_Calibrated_RGB-D_and_LiDAR_Mapping_Across_Viewer_Restarts_on_an_Articulated_Mobile_Robot|Robot View: Calibrated RGB-D and LiDAR Mapping Across Viewer Restarts on an Articulated Mobile Robot]]

![[assets/2611.35826_figure.png|800]]

- **arXiv**: [2611.35826](https://arxiv.org/abs/2611.35826)
- **PDF**: https://arxiv.org/pdf/2611.35826
- **详细分析**: [[20_Research/Papers/机器人/Robot_View_Calibrated_RGB-D_and_LiDAR_Mapping_Across_Viewer_Restarts_on_an_Articulated_Mobile_Robot|Robot View: Calibrated RGB-D and LiDAR Mapping Across Viewer Restarts on an Articulated Mobile Robot]]
- **作者**: Junyao He, Zaide Zhang
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.9（加权：具身智能 0.6，机器人 1.3）
- **关联关键词**: Robotics, Systems

#### 研究背景与动机

《Robot View: Calibrated RGB-D and LiDAR Mapping Across Viewer Restarts on an Articulated Mobile Robot》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Inspection robots commonly mount their RGB-D cameras on an articulated head while the LiDAR remains fixed to the chassis, so a single rigid extrinsic between the two sensors is valid only at the joint configuration in which it was measured. In this paper, we present Robot View, a mapping and inspection system for the XR2 wheeled humanoid that maintains a persistent RGB-D and LiDAR map across viewer restarts. The camera-LiDAR mount is estimated at a reference posture from a planar checkerboard with a known outer boundary, using residuals on both the board plane and its measured outline; the system then uses forward kinematics to apply this correction at other head postures. Surface appearance is retained as oriented Gaussian primitives, range measurements are kept in a short-lived scan buffer alongside a persistent voxel archive, and a reopened map remains read-only until two independently timestamped scans agree with the archived geometry. On the six fixed-posture board placements used to select the correction, the mean per-placement 95th percentile of absolute point-to-plane error decreases from 206.52 to 23.53 mm, and five of the six placements satisfy all three acceptance criteria. The calibration is evaluated quantitatively, while the mapping and recovery components are demonstrated on the robot; their quantitative evaluation is left to future work.

</details>

---

### [[20_Research/Papers/大模型/RoboFACTS_A_Declarative_Experiment_Design_Framework_for_Multi-Robot_Trials_in_Simulation_and_on_Hardware|RoboFACTS: A Declarative Experiment Design Framework for Multi-Robot Trials in Simulation and on Hardware]]

![[assets/2611.35798_first_page.png|800]]

- **arXiv**: [2611.35798](https://arxiv.org/abs/2611.35798)
- **PDF**: https://arxiv.org/pdf/2611.35798
- **详细分析**: [[20_Research/Papers/大模型/RoboFACTS_A_Declarative_Experiment_Design_Framework_for_Multi-Robot_Trials_in_Simulation_and_on_Hardware|RoboFACTS: A Declarative Experiment Design Framework for Multi-Robot Trials in Simulation and on Hardware]]
- **作者**: Alejandro Lorite-Mora
- **cs 子类**: cs.RO, cs.SE
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 2.3（加权：具身智能 0.6，大模型 0.2，机器人 1.5）
- **关联关键词**: LLM, Agent, Robotics

#### 研究背景与动机

《RoboFACTS: A Declarative Experiment Design Framework for Multi-Robot Trials in Simulation and on Hardware》归入 机器人、具身智能、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；结果验证了方案可行性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Results in multi-robot research come from trials, in simulation and with physical robots. The conditions of each trial are often tracked by hand, so a trial that did not run as declared can still count as evidence and change the reported result without anyone noticing. We present RoboFACTS (Factors, A Contract, and checked Trials in Simulation and on hardware), a declarative experiment design framework. The researcher declares the factors of an experiment, their levels, and the fields that every trial must record. The framework plans the trials that are still missing, checks the setup before each trial and the recording after it, and counts only the trials that pass, in simulation and on hardware. We evaluated it with ROS 2 in four studies, in our laboratory with a quadruped robot and small drones and in simulation. In the laboratory, the checks rejected trials whose software had exited normally, and counting them would have raised the measured error of one condition by 7%. With faults injected on real robots and in simulated teams of up to 20 robots, the checks refused every faulty attempt, and in the teams the record named the faulty robot in almost every case. Faults that no working check covered were counted and changed the result. The share of laboratory recordings with a complete record rose from 6.3% to 86.2%, in part because no contract existed before. Large language models (LLMs) matched the requested design in every declaration but not in every free-form script, and an LLM coding agent declared and ran a new experiment from the documentation alone. A counted trial can be wrong only in a factor that no working check covers, and every failure we observe becomes a new check. The framework is open source, and its core fits any experiment that software runs, because it needs only a command that starts the experiment, a recorder, and a script for each check.

</details>

---

### [[20_Research/Papers/具身智能/Mem-TTT_Plug-in_Memory_for_Pretrained_VLAs_via_Recall-Supervised_Test-Time_Training|Mem-TTT: Plug-in Memory for Pretrained VLAs via Recall-Supervised Test-Time Training]]

![[assets/2611.35793_figure.png|800]]

- **arXiv**: [2611.35793](https://arxiv.org/abs/2611.35793)
- **PDF**: https://arxiv.org/pdf/2611.35793
- **详细分析**: [[20_Research/Papers/具身智能/Mem-TTT_Plug-in_Memory_for_Pretrained_VLAs_via_Recall-Supervised_Test-Time_Training|Mem-TTT: Plug-in Memory for Pretrained VLAs via Recall-Supervised Test-Time Training]]
- **作者**: Mingzhe Ye, Xiao Xia, Congsheng Xu, Zhongxi Chen, Jianbo Zhou, Wenchao Yue, Xinjun Sheng, Zhijie Deng
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型, 强化学习
- **相关性评分**: 2.1（加权：具身智能 1.2，大模型 0.2，强化学习 0.2，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《Mem-TTT: Plug-in Memory for Pretrained VLAs via Recall-Supervised Test-Time Training》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：RMBench, StarVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Test-time training (TTT) equips vision-language-action (VLA) policies with episodic memory by adapting fast weights online. However, training one flat state end to end with the action loss can overwrite early cues, leaves retention unsupervised, and forces slow sequential optimization. We present Mem-TTT, a plug-in, self-supervised multimodal memory bank for pretrained VLAs. Parallel visual and action streams write frozen-VLM tokens and executed action chunks into bounded short-window fast-weight encoders, then recursively fold completed windows into a hierarchical merge tree in logarithmic depth. Supervised via timestamped recall to reconstruct past visual features and actions from raw demonstrations, memory learning decouples from policy control, unlocking exact offline causal caching and $7.1\times$ faster policy optimization steps via near-zero-initialized gated adapters. Across VLA backbones, Mem-TTT boosts GR00T N1.7 on RMBench from 23.4% to 79.9%, nearly doubles $π_{0.5}$ success on RoboMME while outperforming the benchmark's end-to-end TTT baseline by 12.7 points, and lifts four-task mean success on real-robot bimanual dexterous manipulation from 33.5% to 77.8%. Project website: https://mem-ttt.github.io/

</details>

---

### [[20_Research/Papers/具身智能/LAPSE_An_Egocentric_Indoor_Benchmark_for_Continual_Visual_Place_Recognition_across_Scenes_and_Illumination|LAPSE: An Egocentric Indoor Benchmark for Continual Visual Place Recognition across Scenes and Illumination]]

![[assets/2611.35750_figure.png|800]]

- **arXiv**: [2611.35750](https://arxiv.org/abs/2611.35750)
- **PDF**: https://arxiv.org/pdf/2611.35750
- **详细分析**: [[20_Research/Papers/具身智能/LAPSE_An_Egocentric_Indoor_Benchmark_for_Continual_Visual_Place_Recognition_across_Scenes_and_Illumination|LAPSE: An Egocentric Indoor Benchmark for Continual Visual Place Recognition across Scenes and Illumination]]
- **作者**: Guangyu Li, Peijun Dong, Xiangze Meng, Xiao Li, Yina Jian, Tao Tang, Chio-In Ieong, Mingkun Xu
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.6（加权：具身智能 0.9，机器人 0.7）
- **关联关键词**: Robotics, EmbodiedAI

#### 研究背景与动机

《LAPSE: An Egocentric Indoor Benchmark for Continual Visual Place Recognition across Scenes and Illumination》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Visual place recognition (VPR) is a core problem in robot navigation, yet indoor VPR remains under-studied even as mobile robots proliferate indoors. Reliable metric ground truth is a major practical obstacle: GNSS is generally unavailable indoors, while motion capture is typically limited to instrumented areas. Existing indoor VPR benchmarks include long-term revisits under varying lighting, but offer limited support for studying paired sessions under light and dark conditions separately from scene changes. We present LAPSE, an indoor VPR benchmark collected autonomously by a quadruped with an egocentric camera across five everyday scenes, four with separate traversals under light and dark conditions, plus a corridor recorded only under the light condition. Ground-truth poses are obtained by relocalizing every traverse to a prior LiDAR map of its scene; trajectory accuracy is assessed against an independent AprilTag reference in one room-scale area. Across thirteen methods spanning 2016--2026, results are tightly clustered for same-scene, same-condition retrieval, whereas light-to-dark cross-session retrieval has lower accuracy and more than twice the between-method spread. The scene and lighting-condition axes further support a continual VPR benchmark in which environments and lighting conditions arrive in sequence. The dataset and evaluation code will be released.

</details>

---

### [[20_Research/Papers/具身智能/AngularFM_Flow_Matching_on_Joint_Circles_for_Robot_Manipulation|AngularFM: Flow Matching on Joint Circles for Robot Manipulation]]

![[assets/2611.35721_figure.png|800]]

- **arXiv**: [2611.35721](https://arxiv.org/abs/2611.35721)
- **PDF**: https://arxiv.org/pdf/2611.35721
- **详细分析**: [[20_Research/Papers/具身智能/AngularFM_Flow_Matching_on_Joint_Circles_for_Robot_Manipulation|AngularFM: Flow Matching on Joint Circles for Robot Manipulation]]
- **作者**: Jiahang Tu, Yucheng Wang, Yuzhuo Chen, Xiaohan Li, Xinyu Wang, Yue Ma, Liwen Mei, Wenhu Zhang, Fengyu Yang, Sifan Zhou, Guoxin Zhang, Pengfei Wan...
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.6（加权：具身智能 1.5，机器人 1.1）
- **关联关键词**: Multimodal, Robotics

#### 研究背景与动机

《AngularFM: Flow Matching on Joint Circles for Robot Manipulation》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Many robot policies, including vision-language-action models and world action models, generate actions using diffusion or flow matching. For a fixed robot, generating joint-position targets avoids inverse kinematics. Revolute-joint angles can be represented on the unit circle $\mathbb{S}^1$, motivating three design criteria: continuous representations, consistency with circular geometry, and manifold-preserving generation. The raw scalar representation cuts the circle open and maps it to an interval on the real line, introducing a discontinuity and distorting angular distances. The sine-cosine representation restores continuity, but unconstrained Euclidean flow matching can produce off-manifold predictions that decode to incorrect joint angles. We therefore propose AngularFM, a flow matching method that represents each joint angle as a phase on $\mathbb{S}^1$ and learns an angular velocity field over flow time to generate joint-position targets. Starting from noise sampled around the current joint angles, AngularFM evolves each phase along its circle, satisfying all three design criteria by construction. We introduce a suite of rotation-sensitive manipulation tasks and show that AngularFM improves the overall success rate. It also achieves high success rates on LIBERO and RoboTwin 2.0 and outperforms baselines on six real-world tasks using Franka and AgileX robots.

</details>

---

### [[20_Research/Papers/具身智能/Trust_to_Teach_Intra-IMU_Spectral_Encoding_and_Cross-IMU_Mutual_Learning_for_Inertial_Odometry|Trust to Teach: Intra-IMU Spectral Encoding and Cross-IMU Mutual Learning for Inertial Odometry]]

![[assets/2611.35719_figure.png|800]]

- **arXiv**: [2611.35719](https://arxiv.org/abs/2611.35719)
- **PDF**: https://arxiv.org/pdf/2611.35719
- **详细分析**: [[20_Research/Papers/具身智能/Trust_to_Teach_Intra-IMU_Spectral_Encoding_and_Cross-IMU_Mutual_Learning_for_Inertial_Odometry|Trust to Teach: Intra-IMU Spectral Encoding and Cross-IMU Mutual Learning for Inertial Odometry]]
- **作者**: Yan Li, Yang Liu, Yuanchao Shu, Jiming Chen, Liang Li
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.6（加权：具身智能 0.9，机器人 0.7）
- **关联关键词**: EmbodiedAI

#### 研究背景与动机

《Trust to Teach: Intra-IMU Spectral Encoding and Cross-IMU Mutual Learning for Inertial Odometry》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：IONet。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Neural inertial odometry typically estimates motion from a single inertial measurement unit (IMU). On wearable systems and embodied platforms, IMUs at different locations capture complementary cues to body motion, allowing a velocity estimate from one IMU to serve as a training signal for the other. The reliability of this signal, however, varies with local motion, and either sensor stream may be interrupted. The central challenge is to derive reliable cross-IMU supervision from observations of varying quality while retaining the ability to estimate body motion from either IMU alone. To this end, we introduce ICML, a dual-IMU odometry framework that combines Intra-IMU spectral encoding with Cross-IMU Mutual Learning. Within each branch, a Local Dynamics Expert (LDE) captures multiscale motion changes from wavelet subbands, while a Global Spectral Expert (GSE) models cross-frequency dependencies in the full-window Fourier spectrum. A learned gate fuses these representations, enabling each branch to independently estimate the velocity of a common body reference point and its componentwise uncertainty. For each synchronized window, we jointly model the branches' predictive variances and error correlation to derive minimum-variance fusion weights for each velocity component. These weights fuse the estimates at inference and determine how strongly each branch teaches its peer during training, allowing either branch to take the lead as motion and relative reliability vary across axes. Experiments on RoNIN, CoWear, GrandTour, and a self-collected UAV dataset span wearable, aerial, and quadruped motion. Against the strongest reported single-IMU baselines, ICML reduces ATE by 12.4--30.5% across the four datasets. The code is publicly available at https://github.com/Ly041021/ICML.

</details>

---

### [[20_Research/Papers/具身智能/SGMR_Learning_Sparse_Geometric_Motion_Representations_for_Robust_Robotic_Manipulation|SGMR: Learning Sparse Geometric Motion Representations for Robust Robotic Manipulation]]

![[assets/2611.35591_figure.png|800]]

- **arXiv**: [2611.35591](https://arxiv.org/abs/2611.35591)
- **PDF**: https://arxiv.org/pdf/2611.35591
- **详细分析**: [[20_Research/Papers/具身智能/SGMR_Learning_Sparse_Geometric_Motion_Representations_for_Robust_Robotic_Manipulation|SGMR: Learning Sparse Geometric Motion Representations for Robust Robotic Manipulation]]
- **作者**: Hu Fu, Junjie Huang, Fang Li, Zhixiang Duan, Teng Chen, Pengyi Li, Fangzhen Li, Wei Li, Bing Wang, Guang Chen, Yihua Tan, Zehan Zhang...
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 3.0（加权：具身智能 1.8，大模型 0.1，机器人 1.1）
- **关联关键词**: Multimodal, Robotics

#### 研究背景与动机

《SGMR: Learning Sparse Geometric Motion Representations for Robust Robotic Manipulation》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：ACoT-VLA, AVA-VLA, CogVLA, InstructVLA, MemoryVLA, MergeVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action models inherit visual-semantic knowledge from pretrained vision-language models, yet remain vulnerable to distribution shifts in observations, instructions, and manipulation conditions. A key limitation is that pretrained VLMs lack explicit spatial awareness required for manipulation. Recent methods mitigate this limitation by aligning VLA representations with geometric teacher features. However, directly injecting such supervision into shared visual representations may severely interfere with the visual-semantic priors inherited from pretraining. Moreover, static spatial representations fail to capture how actions change subsequent observations and robot states, which restricts the adaptation of subsequent actions under perturbations. To alleviate these issues, we introduce \textbf{SGMR}. To enhance spatial awareness while alleviate interference with pretrained visual-semantic priors, sparse spatial query distillation uses two independent query transformers to distill dense spatial knowledge from frozen VGGT and SAM3 teachers into compact tokens that give the action expert complementary world-grounded context. To support adaptive action generation, the action response residual flow relates recent executed actions to the subsequent changes in robot states and spatial tokens, which carry information about the current visual-motor relationship, and refine the next action chunk through a residual flow. Experiments on LIBERO and VLABench,LIBERO-Plus and LIBERO-PRO, demonstrate that SGMR achieves outstanding manipulation performance while generalizing robustly across diverse perturbations. On a Language-extended Benchmark, SGMR achieves higher success rates under instruction rewrites and greater representational similarity to the pretrained VLM than both the baseline and direct feature alignment.

</details>

---

### [[20_Research/Papers/具身智能/SteerUMI_Robot-Free_Human-in-the-Loop_Post-Training_on_Distributed_UMI_Devices|SteerUMI: Robot-Free Human-in-the-Loop Post-Training on Distributed UMI Devices]]

![[assets/2611.35507_figure.jpg|800]]

- **arXiv**: [2611.35507](https://arxiv.org/abs/2611.35507)
- **PDF**: https://arxiv.org/pdf/2611.35507
- **详细分析**: [[20_Research/Papers/具身智能/SteerUMI_Robot-Free_Human-in-the-Loop_Post-Training_on_Distributed_UMI_Devices|SteerUMI: Robot-Free Human-in-the-Loop Post-Training on Distributed UMI Devices]]
- **作者**: Jiafeng Xu, Qi Li, Xinke Chai, Xiurui Guo, Xiaoqi Li, Xuanming Cheng, Xiang Li, Shaowen He, Hongfei Niu, Bingye Chen, Songpeng Zhang, Yifan Yang...
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 2.0（加权：具身智能 0.9，机器人 1.1）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《SteerUMI: Robot-Free Human-in-the-Loop Post-Training on Distributed UMI Devices》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：HIL-SERL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Adapting vision-language-action (VLA) models to a deployment requires demonstrations that cover the states the policy actually visits, yet robot-executed human-in-the-loop methods rely on costly physical policy rollouts. We present SteerUMI, a cloud-edge framework for robot-free, policy-guided post-training using distributed handheld Universal Manipulation Interface (UMI) devices. During collection, we take timestamp-aligned human--policy disagreement as a proxy for policy-specific challenging regions, referred to operationally as out-of-distribution (OOD) regions. Asynchronous evaluation provides feedback without pausing human collection, while augmented reality (AR) guidance encourages locally compatible corrective demonstrations. The collected data support automated DAgger-style iterative aggregation and policy updates. We evaluate five real-world dual-arm manipulation tasks using 2-8 devices per experiment within a deployment of over 50 UMI devices. With matched per-round episode counts, SteerUMI achieves a 28.6% mean relative improvement in final-round Task Progress Score (TPS) over conventional UMI collection, averaged across the five tasks. On stack cubes, it narrows the gap to real-robot HG-DAgger to 3.0 TPS points after three rounds, and with one additional round it achieves a higher final TPS in less collection time, reducing per-round collection time by 33.3% in our single-unit comparison.

</details>

---

### [[20_Research/Papers/大模型/Bio-Skin-Palm_An_Open-Source_Multimodal_Tactile_Sensor_for_the_Palm_of_Dexterous_Robotic_Hands|Bio-Skin-Palm: An Open-Source Multimodal Tactile Sensor for the Palm of Dexterous Robotic Hands]]

![[assets/2611.35402_figure.jpg|800]]

- **arXiv**: [2611.35402](https://arxiv.org/abs/2611.35402)
- **PDF**: https://arxiv.org/pdf/2611.35402
- **详细分析**: [[20_Research/Papers/大模型/Bio-Skin-Palm_An_Open-Source_Multimodal_Tactile_Sensor_for_the_Palm_of_Dexterous_Robotic_Hands|Bio-Skin-Palm: An Open-Source Multimodal Tactile Sensor for the Palm of Dexterous Robotic Hands]]
- **作者**: Haoran Guo, Sicheng Xiong, Ruilin Zhang, Haoyang Wang, Chenxi Xiao
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 3.0（加权：具身智能 1.5，大模型 0.4，机器人 1.1）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《Bio-Skin-Palm: An Open-Source Multimodal Tactile Sensor for the Palm of Dexterous Robotic Hands》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Tactile sensing is critical for dexterous manipulation, yet most robotic hands remain largely fingertip-centric, leaving the palm, the hand's largest continuous interaction surface, unsensed. Our insight is that palm sensing should complement rather than replicate fingertip sensing by providing multimodal perception throughout the interaction lifecycle: pre-contact, contact, and post-contact. We present Bio-Skin-Palm, an open-source, cost-effective multimodal palm sensor for dexterous hands. Its 5.1 mm thick layered structure integrates four sensing modalities: fifteen single-axis Hall channels for distributed normal force, a triaxial Hall sensor for global shear force, two time-of-flight arrays for pre-contact proximity and coarse geometry, and a heater-thermistor pair for active thermal perception. To improve electromagnetic robustness, a permalloy layer passively homogenizes external magnetic fields, while an overlaid force-sensitive resistor layer enables active compensation of residual Hall-sensor bias. The resulting sensor provides 0-5 N measurement ranges for both normal and shear force. Passive shielding reduces static offset and dynamic RMS error by up to 36.7%, while active compensation reduces Hall-sensor RMSE by about 75%. Integrated with a LEAP Hand, Bio-Skin-Palm enables RGB-free teleoperated retrieval from an opaque duffel bag and thermal material discrimination, both achieving over 88% success. An autonomous closed-loop experiment further demonstrates its potential for long-horizon manipulation involving heterogeneous sensing modalities. With a fabrication cost below 30 USD, Bio-Skin-Palm provides an affordable and open-source platform for multimodal palm sensing in dexterous manipulation.

</details>

---

### [[20_Research/Papers/强化学习/VIRGO_A_Visuomotor_Generalist_for_Whole-Body_Humanoid_Interaction|VIRGO: A Visuomotor Generalist for Whole-Body Humanoid Interaction]]

![[assets/2611.35328_figure.png|800]]

- **arXiv**: [2611.35328](https://arxiv.org/abs/2611.35328)
- **PDF**: https://arxiv.org/pdf/2611.35328
- **详细分析**: [[20_Research/Papers/强化学习/VIRGO_A_Visuomotor_Generalist_for_Whole-Body_Humanoid_Interaction|VIRGO: A Visuomotor Generalist for Whole-Body Humanoid Interaction]]
- **作者**: Jinxian Zhou, Lin Wu, Xiangyu Huang, Yifan Sun, Siyuan Li, Peiqi Yu, Ziyu Xu, Changliu Liu
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 强化学习
- **相关性评分**: 3.5（加权：具身智能 1.8，强化学习 0.2，机器人 1.5）
- **关联关键词**: Robotics, RL, ComputerVision

#### 研究背景与动机

《VIRGO: A Visuomotor Generalist for Whole-Body Humanoid Interaction》归入 具身智能、机器人、强化学习 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：PointNet, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

A key open challenge in humanoid robotics is learning a single policy that autonomously performs diverse whole-body interactions using onboard perception. Existing motion trackers often lack visual feedback, whereas perceptive policies typically specialize in individual task families. Contact-rich robot data remains costly to collect. We introduce VIRGO, a visual sim-to-real framework that learns diverse interactions from human demonstrations without teleoperated robot training data. Our approach trains state-based Reinforcement Learning (RL) experts on retargeted motion-capture (MoCap) trajectories and distills them into one reference-conditioned visuomotor diffusion policy through mixed Behavior Cloning (BC) and online DAgger. The resulting policy follows MoCap or video-derived references, using egocentric visual feedback to maintain the intended interaction in a closed loop. Experiments span moving-object interaction, climbing, and sitting, with a mean trajectory completion ratio of 0.828 on held-out object-interaction references, outperforming the evaluated deployable baselines. The same frozen policy transfers zero-shot to a Unitree G1 across human references and scene variations, without task-specific fine-tuning. Project website: https://virgo-humanoid.github.io/.

</details>

---
