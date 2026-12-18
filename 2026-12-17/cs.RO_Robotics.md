# cs.RO | Robotics | 2026-12-17

#arxiv #ComputerScience

**论文数**: 39

### [[20_Research/Papers/强化学习/Force_Sensorless_Learning-Based_Adaptive_Admittance_Control_for_Cooperative_Dual-Arm_Manipulations|Force Sensorless Learning-Based Adaptive Admittance Control for Cooperative Dual-Arm Manipulations]]

![[assets/2612.27036_figure.png|800]]

- **arXiv**: [2612.27036](https://arxiv.org/abs/2612.27036)
- **PDF**: https://arxiv.org/pdf/2612.27036
- **详细分析**: [[20_Research/Papers/强化学习/Force_Sensorless_Learning-Based_Adaptive_Admittance_Control_for_Cooperative_Dual-Arm_Manipulations|Force Sensorless Learning-Based Adaptive Admittance Control for Cooperative Dual-Arm Manipulations]]
- **作者**: Nuo Chen, Ya-Jun Pan, Jayant Singh, Jing Zhou
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 强化学习, 具身智能
- **相关性评分**: 1.2（加权：具身智能 0.3，强化学习 0.4，机器人 0.5）
- **关联关键词**: Robotics, RL, Systems

#### 研究背景与动机

《Force Sensorless Learning-Based Adaptive Admittance Control for Cooperative Dual-Arm Manipulations》归入 机器人、强化学习、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架；围绕策略学习或控制策略展开；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、强化学习、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Physical human-robot interaction (pHRI) in dual-arm manipulation requires reliable force feedback and adaptive compliance. However, force and torque sensors increase hardware costs and usually are quite noisy in measurements, while fixed admittance parameters may not adapt to varying payloads and interaction forces. This paper proposes a learning-based adaptive admittance framework without force/torque measurements for cooperative manipulation tasks. A three-layer neural network (NN) trained with real robot data compensates for residual errors in a momentum-based force observer. The estimated forces are used by a Cartesian admittance controller, whose stiffness is adjusted online through a proximal policy optimization (PPO) policy in reinforcement learning (RL). The policy is trained in a randomized MuJoCo dual-arm cooperative transportation environment and then transferred to two physical UFactory xArm7 manipulators. Simulation and real-time experiments demonstrate the feasibility of integrating sensorless force estimation with learning-based compliance adaptation for cooperative manipulation.

</details>

---

### [[20_Research/Papers/强化学习/MonoCatch_Learning_to_Intercept_and_Secure_Thrown_Objects_with_a_Dexterous_Hand|MonoCatch: Learning to Intercept and Secure Thrown Objects with a Dexterous Hand]]

![[assets/2612.26945_figure.png|800]]

- **arXiv**: [2612.26945](https://arxiv.org/abs/2612.26945)
- **PDF**: https://arxiv.org/pdf/2612.26945
- **详细分析**: [[20_Research/Papers/强化学习/MonoCatch_Learning_to_Intercept_and_Secure_Thrown_Objects_with_a_Dexterous_Hand|MonoCatch: Learning to Intercept and Secure Thrown Objects with a Dexterous Hand]]
- **作者**: Xiyue Dong, Ke Zhang, Jie Tan, Lixin Xu, Jiaju Yin, Menghao Yin, Senming Tan, Renjing Xu
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 强化学习, 大模型
- **相关性评分**: 2.0（加权：具身智能 1.2，大模型 0.1，强化学习 0.2，机器人 0.5）
- **关联关键词**: Agent, Robotics, EmbodiedAI

#### 研究背景与动机

《MonoCatch: Learning to Intercept and Secure Thrown Objects with a Dexterous Hand》归入 具身智能、机器人、强化学习 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架；引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

At close range, a robot has little time to intercept a thrown object. Even if the palm arrives in time, a rigid object can rebound before the fingers close. Using the first few frames from one fixed RGB camera, MonoCatch predicts where and when to intercept the object. Its intercept prediction module combines a learned depth prior with a gravity-based trajectory fit. We train the arm and hand with multi-agent reinforcement learning. The palm moves with the object to cushion impact. The hand uses the current arm action to time finger closure. A toss into a basket tests whether the grasp holds through the swing. Sparse ray tracing models occlusion in 25,000 parallel environments on one GPU. Trained on 40 objects, MonoCatch achieves a mean catch rate of 79.55% on ten unseen objects. The catch rate falls to 62.52% without intercept prediction, 73.40% without the pre-contact cushioning reward, and 70.38\% without arm-action conditioning. We calibrate joint dynamics, object-palm contact, and visual delay through real-to-sim system identification. Without further training, the real robot catches 88 of 120 throws across 12 objects and completes the catch and toss in 78 trials.

</details>

---

### [[20_Research/Papers/强化学习/TrustIntervene_Certified_Interventions_via_World_Modeling_for_Real-Robot_Agentic_Reinforcement_Learning|TrustIntervene: Certified Interventions via World Modeling for Real-Robot Agentic Reinforcement Learning]]

![[assets/2612.26920_figure.png|800]]

- **arXiv**: [2612.26920](https://arxiv.org/abs/2612.26920)
- **PDF**: https://arxiv.org/pdf/2612.26920
- **详细分析**: [[20_Research/Papers/强化学习/TrustIntervene_Certified_Interventions_via_World_Modeling_for_Real-Robot_Agentic_Reinforcement_Learning|TrustIntervene: Certified Interventions via World Modeling for Real-Robot Agentic Reinforcement Learning]]
- **作者**: Zeyi Liu, Kexian Li, Yicong Ye, Yudong Lin, Haoyuan Deng, Hongye Cao, Chunhua Yang, Weihua Gui, Keke Huang, Ziwei Wang
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 强化学习, 具身智能, 大模型, 世界模型
- **相关性评分**: 2.6（加权：具身智能 0.3，大模型 0.2，强化学习 0.8，世界模型 0.2，机器人 1.1）
- **关联关键词**: Agent, Robotics, RL

#### 研究背景与动机

《TrustIntervene: Certified Interventions via World Modeling for Real-Robot Agentic Reinforcement Learning》归入 机器人、强化学习、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、强化学习、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：AutoSERL, HIL-RL, HIL-SERL, RoleWorld。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Human-in-the-Loop reinforcement learning (HIL-RL) enables robots to learn precise manipulation in the real world, but its training relies on extensive interventions from human supervisors. Recent work introduces intervention agents that automate these interventions by replaying demonstrations or learning from human recovery experience. However, existing agents intervene open-loop, without anticipating the consequences of their corrections. Unverified corrections waste costly robot interaction and contaminate the replay buffer, trading sample efficiency for reduced human effort. We propose TrustIntervene, a closed-loop agentic intervention framework in which a hierarchical policy proposes corrections and a world model certifies them before execution. Specifically, we train RoleWorld, an action-conditioned world model that imagines the future as task-role masks with metric depth and estimates task progress. We then compose skills for stage recognition, progress recovery, and safe fallback into a training-free intervention hierarchy. Finally, the agent imagines each correction with RoleWorld and filters out those that would reduce progress and degrade task-role relations before execution. Experiments on six real-robot tasks show that TrustIntervene achieves the highest 93.8% task success rate and reduces the human intervention rate by 9.0%, substantially improving the training efficiency of real-world RL.

</details>

---

### [[20_Research/Papers/强化学习/StreamRUA_Full-Duplex_Streaming_Robot-Use_Agents|StreamRUA: Full-Duplex Streaming Robot-Use Agents]]

![[assets/2612.26902_first_page.png|800]]

- **arXiv**: [2612.26902](https://arxiv.org/abs/2612.26902)
- **PDF**: https://arxiv.org/pdf/2612.26902
- **详细分析**: [[20_Research/Papers/强化学习/StreamRUA_Full-Duplex_Streaming_Robot-Use_Agents|StreamRUA: Full-Duplex Streaming Robot-Use Agents]]
- **作者**: Lin Yao, Jian Ma, Junbiao Zhang, Yuanzhe Lan, Nuo Sun, Rui Wang, Xiaohan Yi, Shizhao Sun
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 大模型, 具身智能
- **相关性评分**: 2.0（加权：具身智能 0.3，大模型 0.4，机器人 1.3）
- **关联关键词**: Agent, Robotics, RL

#### 研究背景与动机

《StreamRUA: Full-Duplex Streaming Robot-Use Agents》归入 机器人、大模型、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、大模型、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：OneTwoVLA, RoboHarness-RL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robot-Use Agents (RUAs) generalize zero-shot across manipulation tasks but idle while generating full plans. Porting sub-second desktop command streaming to 3D robotics fails under time-scale inversion: token streaming finishes in about 0.2 s whereas Line 1 executes for 1.5-3.5 s, leaving queued commands stale whenever objects move, grasps slip, or humans redirect the goal. We present StreamRUA, a line-streaming dual-lane RUA runtime over unmodified OSC_POSE control without privileged state or policy retraining. Built on FlashRUA's perception, reflexes, and frozen pi0.5 interface, StreamRUA validates every buffered line at commit time against live 3D object tracks and proprioception: small drifts trigger silent pose re-binding, larger shifts or overrides close the SSE stream (aclose()) and replan, and a release gate blocks unsupported drops. StreamRUA reaches 290.9 ms post-scan Time-to-First-Motion without thinking, eliminates paced 20 Hz drift invalidations (22 to 0), cuts paced override latency from 8.09 s to 0.41 s, and achieves 63.8% on LIBERO-PRO (80 tasks, 25.7 s), 62.5% on standard LIBERO (40), and 92.0% on RoboSuite 1.5 (25).

</details>

---

### [[20_Research/Papers/具身智能/GigaBrain-R0_Recursive_Self-Improvement-Empowered_Online_RL_for_Precise_Robotic_Manipulation|GigaBrain-R0: Recursive Self-Improvement-Empowered Online RL for Precise Robotic Manipulation]]

![[assets/2612.26856_figure.png|800]]

- **arXiv**: [2612.26856](https://arxiv.org/abs/2612.26856)
- **PDF**: https://arxiv.org/pdf/2612.26856
- **详细分析**: [[20_Research/Papers/具身智能/GigaBrain-R0_Recursive_Self-Improvement-Empowered_Online_RL_for_Precise_Robotic_Manipulation|GigaBrain-R0: Recursive Self-Improvement-Empowered Online RL for Precise Robotic Manipulation]]
- **作者**: GigaBrain Team, Angen Ye, Guan Huang, Hengyu Zhong, Kai Liu, Lv Feng, Pengfei Yi, Weijie Ke, Xiaofeng Wang, Xinze Chen, Yang Wang, Yifei Nie...
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 强化学习, 大模型
- **相关性评分**: 3.6（加权：具身智能 1.8，大模型 0.1，强化学习 0.4，机器人 1.3）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《GigaBrain-R0: Recursive Self-Improvement-Empowered Online RL for Precise Robotic Manipulation》归入 具身智能、机器人、强化学习 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：DSRL, HIL-SERL, OpenVLA, SERL, SmoothRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Precise robotic manipulation requires adapting learned skills to the poses, contacts, and execution errors encountered in deployment. We present GigaBrain-R0, a flexible and effective online reinforcement learning framework for precise robotic manipulation that supports both Human-in-the-Loop (HIL) and Agent-in-the-Loop (AIL), with AIL enabling Recursive Self-Improvement (RSI). For robotic RSI, we use a fixed GPT-6 Astra supervisor to assess task outcomes, reset the scene and robot arm, and handle unexpected states, enabling continuous experience collection and autonomous evolution. GigaBrain-R0 consists of two stages: offline preparation and online learning. During offline preparation, joint action and task-progress supervision establishes a manipulation prior, reusable task features, and progress estimates. Online learning freezes the VLA and progress branch and updates a lightweight actor-critic from new interaction. Training-time real-time chunking (RTC) conditions subsequent action generation on committed commands after online adjustment, allowing inference and execution to overlap. Experiments cover five precise manipulation tasks across multiple robot platforms, including the AgileX PiPER, AgileX PiPER-X, and Maker H01. All reported online runs reach a trailing window of 10 successful attempts, first attained between episodes 27 and 49. As a demonstration of performance, we performed at least 10 consecutive trials for each task, achieving a success rate close to 100% across all tasks. Recorded RSI sequences further demonstrate repeated practice, scene-dependent resets, and exception handling. The results demonstrate that the proposed framework can improve precise robotic manipulation through continuous interaction under both human supervision and autonomous supervision. Training code will be released.

</details>

---

### [[20_Research/Papers/具身智能/Integrating_Large_Language_Models_with_Decentralized_Robotic_Control_for_Complex_Manipulation_in_Healthcare_Environments|Integrating Large Language Models with Decentralized Robotic Control for Complex Manipulation in Healthcare Environments]]

![[assets/2612.26796_first_page.png|800]]

- **arXiv**: [2612.26796](https://arxiv.org/abs/2612.26796)
- **PDF**: https://arxiv.org/pdf/2612.26796
- **详细分析**: [[20_Research/Papers/具身智能/Integrating_Large_Language_Models_with_Decentralized_Robotic_Control_for_Complex_Manipulation_in_Healthcare_Environments|Integrating Large Language Models with Decentralized Robotic Control for Complex Manipulation in Healthcare Environments]]
- **作者**: Aydin Saberi, Maryam Hosseini, Arash Mohammadi
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 2.6（加权：具身智能 0.6，大模型 0.5，机器人 1.5）
- **关联关键词**: LLM, Multimodal, Agent

#### 研究背景与动机

《Integrating Large Language Models with Decentralized Robotic Control for Complex Manipulation in Healthcare Environments》归入 机器人、具身智能、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：实时应用对效率提出要求；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Assistive robots capable of understanding natural language instructions and performing complex manipulation tasks have the potential to enhance human--robot interaction in healthcare and rehabilitation environments. This work presents the evolution of the Embodied Large Language Model-enabled Robot (ELLMER) framework, which integrates GPT-4o with a Retrieval-Augmented Generation (RAG) architecture to enable a Kinova Gen3 robotic arm to execute long-horizon tasks based on verbal commands. The original framework was developed using ROS 1 and demonstrated the feasibility of autonomous task execution for complex manipulation scenarios, such as beverage preparation and object arrangement. In this work, we migrate the ELLMER architecture to ROS2 Jazzy and introduce a modular decentralized design with dedicated components for vision processing and task planning. This redesign aims to improve system extensibility, maintainability, and integration with modern robotic platforms while supporting real-time multimodal interaction. The developed system is evaluated via the faithfulness score metric through different representative assistive robotic tasks illustrating potentials of the proposed redesigned ELLMER framework.

</details>

---

### [[20_Research/Papers/机器人/High-Order_Adaptive_Inverse_Optimal_Safety_Filters_For_Uncertain_Robotic_Manipulators|High-Order Adaptive Inverse Optimal Safety Filters For Uncertain Robotic Manipulators]]

![[assets/2612.26747_figure.png|800]]

- **arXiv**: [2612.26747](https://arxiv.org/abs/2612.26747)
- **PDF**: https://arxiv.org/pdf/2612.26747
- **详细分析**: [[20_Research/Papers/机器人/High-Order_Adaptive_Inverse_Optimal_Safety_Filters_For_Uncertain_Robotic_Manipulators|High-Order Adaptive Inverse Optimal Safety Filters For Uncertain Robotic Manipulators]]
- **作者**: Kaixin Lu, Ziliang Lyu, Minghao Xu, Chengqian Zhou, Darong Huang, Marcelo H. Ang, Haoyong Yu
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: Robotics

#### 研究背景与动机

《High-Order Adaptive Inverse Optimal Safety Filters For Uncertain Robotic Manipulators》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；给出系统化方法或工具；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；关注鲁棒性或泛化表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

In this paper, we propose a high-order adaptive inverse optimal safety filter for robotic manipulators with parametric uncertainties and input uncertainties. While the existing literature mainly focuses on model uncertainties, addressing input uncertainties poses a notably more challenging scenario, as the resulting control gain is unknown and it is unclear how large the safety filters must be to override the unsafe actions via a quadratic program. We overcome this challenge by exploiting the gain margin of inverse optimality. Specifically, we formulate the safety filter design problem as a zero-sum two-player differential game, where the two players are the safety filter and parameter estimation error. We solve the game problem in an inverse manner. To make the game meaningful, it is necessary to decouple the control, learning and safety designs. To this end, we propose an adaptive modular design method with an x-swapping identifier for manipulators, which allows considerable freedom in selecting an estimator best suited to the task at hand. We provide provable guarantees for the gain margin of inverse optimal safety filters. The gain margin is useful, as it can cope with input uncertainties, which, to the best of our knowledge, cannot be addressed by current safety filters. The proposed methods are validated on simulations and hardware experiments on a Franka Research 3 robotic manipulator.

</details>

---

### [[20_Research/Papers/具身智能/Can_Astra_Guide_a_VLA_to_Solve_RoboMME_A_Self-Evolving_Harness_for_Memory-Dependent_Manipulation|Can Astra Guide a VLA to Solve RoboMME? A Self-Evolving Harness for Memory-Dependent Manipulation]]

![[assets/2612.26742_figure.png|800]]

- **arXiv**: [2612.26742](https://arxiv.org/abs/2612.26742)
- **PDF**: https://arxiv.org/pdf/2612.26742
- **详细分析**: [[20_Research/Papers/具身智能/Can_Astra_Guide_a_VLA_to_Solve_RoboMME_A_Self-Evolving_Harness_for_Memory-Dependent_Manipulation|Can Astra Guide a VLA to Solve RoboMME? A Self-Evolving Harness for Memory-Dependent Manipulation]]
- **作者**: Xingping Chen, Zihao Mo, Yimin Chen, Yu Lu, Zhanghui Kuang, Guanbin Li
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.6（加权：具身智能 2.1，机器人 0.5）
- **关联关键词**: Multimodal, Robotics

#### 研究背景与动机

《Can Astra Guide a VLA to Solve RoboMME? A Self-Evolving Harness for Memory-Dependent Manipulation》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：SimpleMemVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robot manipulation often requires information from past observations to guide current actions. We present a self-evolving harness that combines GPT-6 Astra with the official RoboMME GroundSG vision-language-action model (VLA) for memory-dependent manipulation. Astra reasons over task history to determine subgoals and delegates their execution to the VLA. To balance execution autonomy with supervision, Astra assigns execution budgets that specify the maximum number of control steps before the next review, selects robot-state monitors that can trigger earlier review, and directly intervenes when corrective control is needed. Starting from subtask-duration priors, the harness accumulates and revises experience across episodes, progressively informing supervision decisions without updating the VLA weights. Across 800 evaluation episodes spanning all 16 RoboMME tasks, our harness achieves 97.1% success, with 54.9% of control steps executed without additional Astra review. These results demonstrate that high task success can coexist with reduced supervision frequency, highlighting the potential of experience-guided coordination between high-level reasoning and low-level robot control.

</details>

---

### [[20_Research/Papers/具身智能/TGS-Planner_Trajectory-Guided_Surface_Mapping_and_Planning_for_Ground_Robot_Navigation_in_Multi-Level_Environments|TGS-Planner: Trajectory-Guided Surface Mapping and Planning for Ground Robot Navigation in Multi-Level Environments]]

![[assets/2612.26670_figure.png|800]]

- **arXiv**: [2612.26670](https://arxiv.org/abs/2612.26670)
- **PDF**: https://arxiv.org/pdf/2612.26670
- **详细分析**: [[20_Research/Papers/具身智能/TGS-Planner_Trajectory-Guided_Surface_Mapping_and_Planning_for_Ground_Robot_Navigation_in_Multi-Level_Environments|TGS-Planner: Trajectory-Guided Surface Mapping and Planning for Ground Robot Navigation in Multi-Level Environments]]
- **作者**: Xin Li, Xinlian Deng, Xingxing Li, Xiao Sun, Yuxuan Zhou
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.6（加权：具身智能 1.5，机器人 1.1）
- **关联关键词**: Agent, Robotics, EmbodiedAI

#### 研究背景与动机

《TGS-Planner: Trajectory-Guided Surface Mapping and Planning for Ground Robot Navigation in Multi-Level Environments》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Ground robots often perform tasks in multi-level buildings and on rough terrain. Sparse scans of stairs or turning landings can fragment traversable paths in the map. Moreover, simple height thresholds struggle to distinguish mapped steps from low obstacles and to detect unexpected gaps in the ground. We present TGS-Planner, a lightweight, trajectory-guided surface mapping and navigation framework for multi-level environments. Given a pre-built 3D point cloud map and its collection trajectory, TGS-Planner tracks traversable surfaces along the trajectory to separate overlapping floors, link stairs and ramps, and complete surfaces across small gaps. A boundary-aware global planner then searches the surface graph for continuous cross-level routes that maintain clearance from drop-offs. During navigation, a prior-live fusion module aligns live LiDAR scans with surfaces along the route. It retains mapped steps while isolating low obstacles and detecting missing ground support via ray crossings. Evaluations on public datasets, closed-loop simulations, and real-world quadruped experiments show reliable cross-level connectivity, safe navigation, and real-time onboard execution.

</details>

---

### [[20_Research/Papers/具身智能/SpokeSLAM_GNSS-Denied_SLAM_using_the_Raw_Polar_Spokes_of_a_Marine_X-Band_Radar|SpokeSLAM: GNSS-Denied SLAM using the Raw Polar Spokes of a Marine X-Band Radar]]

![[assets/2612.26667_figure.png|800]]

- **arXiv**: [2612.26667](https://arxiv.org/abs/2612.26667)
- **PDF**: https://arxiv.org/pdf/2612.26667
- **详细分析**: [[20_Research/Papers/具身智能/SpokeSLAM_GNSS-Denied_SLAM_using_the_Raw_Polar_Spokes_of_a_Marine_X-Band_Radar|SpokeSLAM: GNSS-Denied SLAM using the Raw Polar Spokes of a Marine X-Band Radar]]
- **作者**: Jan Steckel
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: EmbodiedAI, Systems

#### 研究背景与动机

《SpokeSLAM: GNSS-Denied SLAM using the Raw Polar Spokes of a Marine X-Band Radar》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现；关注鲁棒性或泛化表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Marine X-band radar is installed on virtually every commercial vessel, and it keeps working in fog, rain and at night, which makes it an attractive sensor for navigation when satellite positioning is jammed, spoofed or simply unavailable. However, existing radar odometry and SLAM methods for ships work on Cartesian radar images at a fixed range setting, and they struggle with the low update rate and the coarse resolution of these radars. In this paper, we introduce SpokeSLAM, a GNSS-denied SLAM system that works directly on the raw polar spokes of a marine X-band radar. It combines a fixed-lag factor-graph smoother with per-spoke motion compensation, dense warping of the raw polar images, yaw estimation from circular correlation of azimuth profiles, and the ship compass with an online estimate of its bias, with circular place recognition and loop closures managed in groups that can be withdrawn. We evaluate the system on nine runs of the REFRACT dataset, covering 241 km and 17.6 hours of coastal and estuary navigation with range settings from 400 m to 27.5 km. With the radar alone, our odometry has a lower drift than the state of the art in marine X-band radar odometry, also in two range-adaptive variants, on seven of the nine runs, and with the ship compass it has a lower drift and ATE than all baselines on all nine runs, as the only method that keeps track on all of them. In addition, the system relocalizes the vessel in the map of another run without any prior position. Half of the start points relocalize within 6.6 km, and no first relocalization is at a wrong place.

</details>

---

### [[20_Research/Papers/强化学习/Sampling-based_Model_Predictive_Control_over_Latent_World_Models_for_Interaction-Aware_Planning|Sampling-based Model Predictive Control over Latent World Models for Interaction-Aware Planning]]

![[assets/2612.26579_figure.png|800]]

- **arXiv**: [2612.26579](https://arxiv.org/abs/2612.26579)
- **PDF**: https://arxiv.org/pdf/2612.26579
- **详细分析**: [[20_Research/Papers/强化学习/Sampling-based_Model_Predictive_Control_over_Latent_World_Models_for_Interaction-Aware_Planning|Sampling-based Model Predictive Control over Latent World Models for Interaction-Aware Planning]]
- **作者**: Andrei-Carlo Papuc, Diego Martinez-Baselga, Javier Alonso-Mora
- **cs 子类**: cs.RO
- **归属领域**: 世界模型
- **相关领域**: 世界模型, 强化学习
- **相关性评分**: 1.2（加权：强化学习 0.2，世界模型 1）
- **关联关键词**: Agent, RL, WorldModel

#### 研究背景与动机

《Sampling-based Model Predictive Control over Latent World Models for Interaction-Aware Planning》归入 世界模型、强化学习 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；设计端到端框架；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 世界模型、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：DRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robots operating in interactive environments must anticipate how their actions affect both their own state and the surrounding world. We address this challenge with a motion-planning framework that combines an offline-trained latent world model, which decouples learning interaction dynamics from specifying downstream tasks, with sampling-based model predictive control, also referred to as Model Predictive Path Integral Control (MPPI). A history- and action-conditioned predictor generates autoregressive rollouts in latent space, while a jointly trained decoder recovers the physical state variables required for task-cost evaluation. MPPI uses these predictions to optimize actions in a receding-horizon loop, enabling task objectives to be changed without retraining the dynamics model. We evaluate the approach with a simulated mobile manipulator interacting with a box. Training uses interaction data recorded from an expert that reaches goal positions with the end effector producing incidental box motion, rather than demonstrations tailored to every downstream objective. The framework is evaluated on reaching, reaching with base and box clearance, and box pushing tasks. The proposed method achieves higher observed success than IQL and TD3+BC offline reinforcement learning baselines with the same encoder architecture and observation history, demonstrating its higher effectiveness even in tasks that are different from the ones of the expert in the dataset recording.

</details>

---

### [[20_Research/Papers/具身智能/TLS_Transitional_Limit_Surface_Theory_for_Modeling_Frictional_Contact_during_Incipient_Slip|TLS: Transitional Limit Surface Theory for Modeling Frictional Contact during Incipient Slip]]

![[assets/2612.26550_first_page.png|800]]

- **arXiv**: [2612.26550](https://arxiv.org/abs/2612.26550)
- **PDF**: https://arxiv.org/pdf/2612.26550
- **详细分析**: [[20_Research/Papers/具身智能/TLS_Transitional_Limit_Surface_Theory_for_Modeling_Frictional_Contact_during_Incipient_Slip|TLS: Transitional Limit Surface Theory for Modeling Frictional Contact during Incipient Slip]]
- **作者**: Mingxuan Li, Tiemin Li, Yao Jiang
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.3（加权：具身智能 0.6，机器人 0.7）
- **关联关键词**: Robotics, EmbodiedAI

#### 研究背景与动机

《TLS: Transitional Limit Surface Theory for Modeling Frictional Contact during Incipient Slip》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Robotics 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：围绕论文提出的建模、算法或系统设计进行实验验证。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robotic grasping and in-hand manipulation with compliant fingertips typically enter an incipient-slip regime before macro slip, where part of the contact sticks while the remainder slips. The classical limit surface (LS) bounds the admissible frictional wrenches before macro slip but does not specify the extent of partial slip at an interior wrench. This article proposes the transitional limit surface (TLS) for compliant contacts with near-circular contact regions and axisymmetric pressure distributions. TLS represents a continuous family of frictional wrench envelopes parameterized by the incipient slip degree. As the stick region vanishes, TLS converges to the classical LS. We derive a semi-analytical model for Hertzian elastic contact under coupled tangential-torsional loading, compute theoretical TLS samples with an accelerated projected-gradient solver, and fit practical ellipsoidal and quartic models for online use. Finite-element simulations and robot experiments evaluate the model. The predicted force limit of ellipsoidal TLS was within 20% of its calibrated reference at 70.1% of the 4,950 partial-slip observations. The median relative error was 10.3% for TLS and 28.6% for classical LS. Results show that TLS can estimate the macro-slip friction limit from partial-slip observations or estimate the incipient slip degree from the measured wrench.

</details>

---

### [[20_Research/Papers/强化学习/FreeStrike_Learning_Humanoid_Badminton_with_Compatible_Task_Objectives|FreeStrike: Learning Humanoid Badminton with Compatible Task Objectives]]

![[assets/2612.26546_figure.png|800]]

- **arXiv**: [2612.26546](https://arxiv.org/abs/2612.26546)
- **PDF**: https://arxiv.org/pdf/2612.26546
- **详细分析**: [[20_Research/Papers/强化学习/FreeStrike_Learning_Humanoid_Badminton_with_Compatible_Task_Objectives|FreeStrike: Learning Humanoid Badminton with Compatible Task Objectives]]
- **作者**: Bozhou Chen, Xingyun Wang, Rui Yang, Xingyang Gong, Yixin Zhu, Wenxin Li
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 强化学习
- **相关性评分**: 2.8（加权：具身智能 1.5，强化学习 0.2，机器人 1.1）
- **关联关键词**: RL, Systems

#### 研究背景与动机

《FreeStrike: Learning Humanoid Badminton with Compatible Task Objectives》归入 具身智能、机器人、强化学习 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；围绕策略学习或控制策略展开；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Humanoid badminton couples whole-body balance, precise racket--shuttle contact, and control of the outgoing shuttle. We present FreeStrike, a reinforcement learning system that trains whole-body policies to satisfy these objectives jointly. Its balance reward admits a range of striking postures, and its approach reward scores the closest racket--shuttle encounter within a descending flight window. The outgoing-shot reward is conditional on contact with the intended racket face and a valid body state at the time of reward. In earlier court-return simulations, a clear policy hit the shuttle without a fall or excessive-tilt termination on 99.84% of attempts, and separately trained clear, drop, and lift policies reached their target regions on 64.65-82.23% of attempts. Across 27 hardware sessions, 54 of 84 identified feeds (64.3%) met the outgoing speed and direction criteria, with a median outgoing speed of 12.48 m/s among the qualifying shots. (https://github.com/ailab-pku/BadmintonLab-Motion/tree/main)

</details>

---

### [[20_Research/Papers/具身智能/MemFrontier_Unifying_Memory_and_Exploration_for_Long-Term_Robot_Navigation|MemFrontier: Unifying Memory and Exploration for Long-Term Robot Navigation]]

![[assets/2612.26544_figure.jpg|800]]

- **arXiv**: [2612.26544](https://arxiv.org/abs/2612.26544)
- **PDF**: https://arxiv.org/pdf/2612.26544
- **详细分析**: [[20_Research/Papers/具身智能/MemFrontier_Unifying_Memory_and_Exploration_for_Long-Term_Robot_Navigation|MemFrontier: Unifying Memory and Exploration for Long-Term Robot Navigation]]
- **作者**: Xander Yap, Boyang Sun, Esteban Padilla-Cerdio, Sunghwan Hong, Marc Pollefeys, Hermann Blum, Zuria Bauer
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.5（加权：具身智能 1.2，大模型 0.2，机器人 1.1）
- **关联关键词**: LLM, Multimodal, Robotics

#### 研究背景与动机

《MemFrontier: Unifying Memory and Exploration for Long-Term Robot Navigation》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：FrontierNet, GOAT-Bench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

To find an object, a robot must either search for it by exploring its environment or retrieve useful hints from its past observations. While both cases are usually investigated in isolation, real-world deployments in semi-static environments require robots to continuously switch between the two behaviors: objects can often be found where last seen, yet can also be misplaced or moved without the robot's knowledge. To enable such seamless switching between search and retrieval, we present MemFrontier, an image-only framework for long-term object-goal navigation in semi-static environments. Unlike approaches that separately use dense 3D maps for exploration and persistent scene graphs for recall, MemFrontier unifies both capabilities in a single queryable visual memory. During exploration, the robot passively stores posed RGB-D keyframes of observed places together with visual frontiers representing unexplored, information-rich directions in a shared embedding space. For each new query, a unified retrieve-and-verify pipeline evaluates both entry types with a vision-language model: matching keyframes are grounded into 3D targets for direct navigation, while unsuccessful retrieval reactivates goal-consistent remembered frontiers to guide continued exploration. On arrival, the robot verifies the target's presence and updates its memory when changes are detected, allowing robust operation in semi-static scenes. MemFrontier requires neither dense reconstruction nor task-specific fine-tuning, and achieves state-of-the-art zero-shot performance while jointly supporting efficient target discovery and reliable revisitation.

</details>

---

### [[20_Research/Papers/具身智能/Kernel-Guided_Optimal_Transport_for_Visual_Token_Compression_in_Vision-Language-Action_Policies|Kernel-Guided Optimal Transport for Visual Token Compression in Vision-Language-Action Policies]]

![[assets/2612.26459_figure.png|800]]

- **arXiv**: [2612.26459](https://arxiv.org/abs/2612.26459)
- **PDF**: https://arxiv.org/pdf/2612.26459
- **详细分析**: [[20_Research/Papers/具身智能/Kernel-Guided_Optimal_Transport_for_Visual_Token_Compression_in_Vision-Language-Action_Policies|Kernel-Guided Optimal Transport for Visual Token Compression in Vision-Language-Action Policies]]
- **作者**: Haoyuan Guan, Yue Cao, Haojia Gao, Guanqiu Guo, Bokui Chen, Zhuo Zou, Xueqian Wang
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.3（加权：具身智能 1.8，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《Kernel-Guided Optimal Transport for Visual Token Compression in Vision-Language-Action Policies》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：EfficientVLA, FlashVLA, KGOT-VLA, OpenVLA, TEAM-VLA, TinyVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action policies process long visual sequences each time they predict a new action chunk. Many tokens describe the same surface and add to prediction cost, while a few patches carry distinct cues about the end effector or target. We propose KGOT-VLA, a training-free method that compresses visual tokens at the input to a frozen policy's language backbone. It probes current visual features with time-aligned action queries from the last prediction adopted by the controller. A joint affinity kernel combines visual similarity and query responses to select complementary anchors and guide optimal transport of source features to them. The compressed visual tokens retain anchor positions and use mass-dependent attention biases. We measure prediction latency on an RTX~4090. At 87.5% pruning on LIBERO, KGOT-VLA speeds up prediction by $1.62\times$ for OpenVLA-OFT and $1.20\times$ for $π_{0.5}$. Their success rates are 96.55% and 95.75%, compared with 97.00% and 96.90% unpruned. At 75% pruning on RoboTwin 2.0, FlashVLA $π_{0.5}$ and DM0.5 achieve $1.47\times$ and $1.41\times$ speedups, with success rates of 88.86% and 92.28%, respectively. On a physical robot, $π_{0.5}$ at 75% pruning succeeds in 28 of 30 bottle pick-and-place trials and 25 of 30 BinFill trials, matching its unpruned success rates on both tasks.

</details>

---

### [[20_Research/Papers/世界模型/EventGate_Hand-Object_Interaction-Weighted_Event_Gating_for_Proactive_Robotic_Assistance|EventGate: Hand-Object Interaction-Weighted Event Gating for Proactive Robotic Assistance]]

![[assets/2612.26362_figure.png|800]]

- **arXiv**: [2612.26362](https://arxiv.org/abs/2612.26362)
- **PDF**: https://arxiv.org/pdf/2612.26362
- **详细分析**: [[20_Research/Papers/世界模型/EventGate_Hand-Object_Interaction-Weighted_Event_Gating_for_Proactive_Robotic_Assistance|EventGate: Hand-Object Interaction-Weighted Event Gating for Proactive Robotic Assistance]]
- **作者**: Lisheng Chen, Fengkai Liu, Liyun Zhang
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 世界模型
- **相关性评分**: 1.8（加权：具身智能 0.3，世界模型 0.2，机器人 1.3）
- **关联关键词**: Robotics, WorldModel

#### 研究背景与动机

《EventGate: Hand-Object Interaction-Weighted Event Gating for Proactive Robotic Assistance》归入 机器人、具身智能、世界模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：FlowNet, InstructVLA, MONet, OpenVLA, YOLO-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Conventional request-driven human-robot interaction (HRI) relies on user-issued requests to initiate robotic assistance. During collaborative manipulation, task-directed human behavior provides visual cues about unexpressed assistance needs. In dynamic workspaces, background motion can obscure task-state transitions, and continuous semantic reasoning incurs computation outside task-relevant event windows. We propose EventGate, a world model-based gating framework that selects event windows from observed human behavior for targeted assessment of assistance needs. The proposed InteractFormer combines object-centric prediction with hand--object interaction weighting to localize task-state transitions within coarse motion intervals. Evaluations spanning dynamic assembly scenes, real-world manipulation tasks, and physical tool delivery demonstrate the feasibility of the proposed framework. By restricting semantic reasoning to selected event windows, EventGate limits redundant inference and supports timely proactive robotic assistance.

</details>

---

### [[20_Research/Papers/强化学习/Fast_Monitor,_Slow_Agent_Learning_Phase-Aware_Monitors_for_Robot_Code_Policies_via_Dynamically_Stratified_GRPO|Fast Monitor, Slow Agent: Learning Phase-Aware Monitors for Robot Code Policies via Dynamically Stratified GRPO]]

![[assets/2612.26338_figure.png|800]]

- **arXiv**: [2612.26338](https://arxiv.org/abs/2612.26338)
- **PDF**: https://arxiv.org/pdf/2612.26338
- **详细分析**: [[20_Research/Papers/强化学习/Fast_Monitor,_Slow_Agent_Learning_Phase-Aware_Monitors_for_Robot_Code_Policies_via_Dynamically_Stratified_GRPO|Fast Monitor, Slow Agent: Learning Phase-Aware Monitors for Robot Code Policies via Dynamically Stratified GRPO]]
- **作者**: Chen Chen, Jiawei An, Jun Ma, Jinming Ma, Haiyi Liu, Shiyi Chen, Haiyan Mao, Chun Zhang, Minglei Li
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 大模型, 具身智能, 强化学习
- **相关性评分**: 2.0（加权：具身智能 0.3，大模型 0.4，强化学习 0.2，机器人 1.1）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《Fast Monitor, Slow Agent: Learning Phase-Aware Monitors for Robot Code Policies via Dynamically Stratified GRPO》归入 机器人、大模型、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、大模型、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：FailBench, OpenVLA, SentryVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language models (VLMs) are increasingly used to generate robot control programs from natural language instructions and visual observations. In Code as Policies (CaP), a program can advance even when an action fails, yet asking the agent to verify every step can slow execution. We present Fast Monitor, Slow Agent (FMSA), which learns when to interrupt a robot code policy for review. The monitor applies phase-specific rules and requests a pause if execution deviates from the plan. The CaP agent then decides whether to resume, revise the code, or terminate the task. We train the monitor with dynamically stratified Group Relative Policy Optimization (GRPO). Periodic reassessment prioritizes video windows that elicit decision or formatting errors. We test Qwen3.5-9B offline on 607 video windows from 20 simulated pick-and-place trials, scoring each response separately. Fine-tuning raises intervention recall from 19.82% to 96.40% and lowers the false-positive rate from 3.77% to 0.26%. On 35 trials with unseen objects and scene layouts, recall reaches 98.31% at a 2.80% false-positive rate. In a closed-loop ASPIRE simulation, a 27B monitor flags a placement error. The agent revises the code, and the robot completes the task without a reset.

</details>

---

### [[20_Research/Papers/具身智能/RoboRookie_Benchmarking_Embodied_Manipulation_in_Realistic_Hidden-State_Search_Tasks|RoboRookie: Benchmarking Embodied Manipulation in Realistic Hidden-State Search Tasks]]

![[assets/2612.26252_figure.png|800]]

- **arXiv**: [2612.26252](https://arxiv.org/abs/2612.26252)
- **PDF**: https://arxiv.org/pdf/2612.26252
- **详细分析**: [[20_Research/Papers/具身智能/RoboRookie_Benchmarking_Embodied_Manipulation_in_Realistic_Hidden-State_Search_Tasks|RoboRookie: Benchmarking Embodied Manipulation in Realistic Hidden-State Search Tasks]]
- **作者**: Kai Ye, Songyang Ding, Hongru Zhang, Zewei Ye, Chengyang Dong, Kai Wang, Yanzhi Hua, Songyuan Wu, Jie Zhao, Bo Zhao
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.4（加权：具身智能 1.5，大模型 0.2，机器人 0.7）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《RoboRookie: Benchmarking Embodied Manipulation in Realistic Hidden-State Search Tasks》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：EmbodiedBench, FurnitureBench, RLBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Most robotic manipulation benchmarks evaluate short-horizon execution on tidy tabletops where targets are fully visible, target counts are known, and the simulator automatically terminates upon physical success. Real domestic manipulation rarely offers such guarantees: after pulling two soup cans from a box of packing foam, a robot has no external signal telling it whether a third remains buried underneath. We introduce RoboRookie, a photorealistic dual-arm tabletop manipulation benchmark for generalist multimodal agents. It centers on hidden-state search with unknown target cardinality (K greater than or equal to 0, including target-free K = 0 episodes) and autonomous stopping. RoboRookie spans five domestic occlusion scenarios covering articulated containers, everyday clutter, loose packing material, self-occluded surfaces, and tool use. All tasks share a task-agnostic prompt and a unified 6-DoF control interface, requiring agents to autonomously interleave active observation, low-level bimanual manipulation, and episode termination. We evaluate models across three evaluation tracks: vision-only (RGB), visible-surface depth projection (RGB-D), and ground-truth 3D poses with exact target counts (Oracle), disentangling 3D grounding, active verification, and low-level control bottlenecks. Evaluating multiple frontier multimodal models reveals sharp capability cliffs across our benchmark. In RGB, half of the models fail on all target-present episodes, while even the most capable models struggle with active underside inspection and sustained tool manipulation. Moreover, confirming target absence under unknown K imposes substantial verification overhead even on successful runs.

</details>

---

### [[20_Research/Papers/机器人/HOI2ROI_Toward_Reliable_Indoor_Humanoid_Loco-Manipulation_from_Generated_Human-Object_Interaction|HOI2ROI: Toward Reliable Indoor Humanoid Loco-Manipulation from Generated Human-Object Interaction]]

![[assets/2612.26246_figure.png|800]]

- **arXiv**: [2612.26246](https://arxiv.org/abs/2612.26246)
- **PDF**: https://arxiv.org/pdf/2612.26246
- **详细分析**: [[20_Research/Papers/机器人/HOI2ROI_Toward_Reliable_Indoor_Humanoid_Loco-Manipulation_from_Generated_Human-Object_Interaction|HOI2ROI: Toward Reliable Indoor Humanoid Loco-Manipulation from Generated Human-Object Interaction]]
- **作者**: Tuan Anh Tran, Phan Trong Dai, Quoc Bao Pham, Viet-Thanh Nguyen, Mai Thanh Nhat Truong, Hieu Cao, Omair Shahzad Bhatti, Alexander Fabisch, Erwin Wu, Melya Boukheddimi, An Thai Le, Vien Anh Ngo...
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.8（加权：具身智能 1.5，机器人 1.3）
- **关联关键词**: Robotics, ComputerVision

#### 研究背景与动机

《HOI2ROI: Toward Reliable Indoor Humanoid Loco-Manipulation from Generated Human-Object Interaction》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；通过评测分析了方法表现；关注鲁棒性或泛化表现。 可见文本中出现的评测对象/数据集包括：DSRL, HOI2ROI-Bench, Mimicking-Bench, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Teaching humanoids human-like whole-body interactions in everyday rooms is bottlenecked by data: robot teleoperation is costly to scale, and motion capture covers few objects and scenes. Two recent advances could lift this bottleneck. Generative human-object interaction (HOI) models synthesize diverse rearrangement motions in 3D scenes, and foundation trackers such as SONIC imitate unseen human motions on real humanoids. Together, they would turn any HOI generator into a zero-shot skill planner. Yet chaining them fails: generated motions contain penetrations and floating objects, and the tracker drifts in pace and position, so the robot closes its hands next to the box and bumps into furniture. Rather than retraining the generator for each robot, we keep it frozen and make the execution robust. Our method, HOI2ROI, builds on SONIC with two simple components. Online latent steering shifts SONIC's tokens along a calibrated basis to keep pace with the plan and avoid obstacles, without any training. Instead of engineering rewards, flaw-aware augmentation fine-tunes SONIC on references corrupted the way generators fail, so it recovers the intended interaction rather than copying the flaws; a gate uses this fine-tuned SONIC for interaction and the original one for walking. To evaluate this setting, we introduce HOI2ROI-Bench, 346 tasks from three HOI generators in rooms reconstructed from real scans. Trained only on OMOMO pick-and-place, HOI2ROI raises the pickup success rate from 0% to 88.7% in single rooms and 87.1% in multi-room houses, generalizes to unseen generators and rooms, and reaches 88.3% on a real Unitree G1. To our knowledge, this is the first work to pose, solve, and benchmark the direct execution of off-the-shelf generated HOI, on a real humanoid in real indoor scenes.

</details>

---

### [[20_Research/Papers/大模型/LLM$^{2}$RBTP_Verified_Multi-Robot_Behavior_Tree_Planning_and_Runtime_Adaptation|LLM$^{2}$RBTP: Verified Multi-Robot Behavior Tree Planning and Runtime Adaptation]]

![[assets/2612.26157_figure.png|800]]

- **arXiv**: [2612.26157](https://arxiv.org/abs/2612.26157)
- **PDF**: https://arxiv.org/pdf/2612.26157
- **详细分析**: [[20_Research/Papers/大模型/LLM$^{2}$RBTP_Verified_Multi-Robot_Behavior_Tree_Planning_and_Runtime_Adaptation|LLM$^{2}$RBTP: Verified Multi-Robot Behavior Tree Planning and Runtime Adaptation]]
- **作者**: Yevgeniy Dikun, Aditya Narendra, Rawda Alsamahi, Ramy Kachwaa, Fares Abu-Dakka, Abdalla Swikir
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 大模型, 具身智能
- **相关性评分**: 2.0（加权：具身智能 0.3，大模型 0.6，机器人 1.1）
- **关联关键词**: LLM, Agent, Robotics

#### 研究背景与动机

《LLM$^{2}$RBTP: Verified Multi-Robot Behavior Tree Planning and Runtime Adaptation》归入 机器人、大模型、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、大模型、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Heterogeneous robot teams need policies that respect capabilities, dependencies, and resources while adapting to failures. We present LLM$^{2}$RBTP, which uses a large language model (LLM) to author complete synchronized behavior tree (BT) forests. Static validation checks grounding, causality, synchronization, and resources; bounded contract simulation checks executability. Rejections trigger budgeted correction without deterministic repair. Continuations start from measured failure states and pursue contract-defined goals. Atomic commit checks mission, revision, state, and artifact identity under a mission gate; rejection refreshes context within the remaining call budget. We compare six methods on 50 Isaac Sim tasks with ten configurations each and conduct 40 hardware trials covering thermal inspection, intervention, obstructions, and no-anomaly monitoring. Nominal simulation completion is 90.0%, fault-contract success 80.0%, and hardware success 85.0%. Verification, commit, and physical success remain distinct endpoints.

</details>

---

### [[20_Research/Papers/机器人/asFinger_Harnessing_Parametric_Design_for_Robot_Learning_with_A_Simple_Finger|asFinger: Harnessing Parametric Design for Robot Learning with A Simple Finger]]

![[assets/2612.26141_figure.png|800]]

- **arXiv**: [2612.26141](https://arxiv.org/abs/2612.26141)
- **PDF**: https://arxiv.org/pdf/2612.26141
- **详细分析**: [[20_Research/Papers/机器人/asFinger_Harnessing_Parametric_Design_for_Robot_Learning_with_A_Simple_Finger|asFinger: Harnessing Parametric Design for Robot Learning with A Simple Finger]]
- **作者**: Jinqi Wei, Zhibin Li, Mohamad Halwani, Dunxing Zhang, Jia Pan, Fang Wan, Chaoyang Song
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: Robotics, Systems

#### 研究背景与动机

《asFinger: Harnessing Parametric Design for Robot Learning with A Simple Finger》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robots are usually developed in a line, which we call Build-then-Learning: a mechanism is designed, fabricated, and a simulation model is built by hand; only then are policies learned. We propose Design-to-Learning (D2L). The system is designed once, as a parametric description. From this description we generate, within seconds, three consistent assets: a mesh that is both printed and simulated, an MJCF model for learning, and an editable CAD model with its full edit history for manufacturing. Learning and fabrication then run in parallel, and both send their results back to the description. The description, its generators, its rules, and these feedback loops form a harness for the design: with an idea in hand, we design the system, specify the intent, build feedback loops, and test the idea within hours. We study D2L on the simplest end-effector, a finger with zero degrees of freedom that carries a phone as its camera and a high-density tactile skin on its tip; we call it asFinger. The same finger mounts on different robots and on a hand-held grip, so a person and a robot use the same tool. Trained policies in simulation chose the finger's camera before anything was printed, and one operator recorded 590 real demonstrations of flipping a cube in 78 minutes. Policies trained on these demonstrations use the tactile skin during contact, when the finger hides the contact from its own camera: on the real arm, touch raises the share of successful flips from 54% to 64% and halves the attempts in which the finger misses the cube.

</details>

---

### [[20_Research/Papers/具身智能/Extending_Behavior_Foundation_Models_for_Interaction-Aware_Humanoid_Control|Extending Behavior Foundation Models for Interaction-Aware Humanoid Control]]

![[assets/2612.26057_figure.png|800]]

- **arXiv**: [2612.26057](https://arxiv.org/abs/2612.26057)
- **PDF**: https://arxiv.org/pdf/2612.26057
- **详细分析**: [[20_Research/Papers/具身智能/Extending_Behavior_Foundation_Models_for_Interaction-Aware_Humanoid_Control|Extending Behavior Foundation Models for Interaction-Aware Humanoid Control]]
- **作者**: Kangning Yin, Weishuai Zeng, Xiang Zhuo, Qiang Zhang, Yang Li, Kailin Li, Dahua Lin, Ming Zhou, Weinan Zhang
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 3.2（加权：具身智能 2.1，机器人 1.1）
- **关联关键词**: Robotics

#### 研究背景与动机

《Extending Behavior Foundation Models for Interaction-Aware Humanoid Control》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Point-Set。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Humanoid control requires accurate responses to diverse commands, coordinated whole-body motion, and robust generalization across environments. Behavior Foundation Models (BFMs) have recently emerged as a promising paradigm for achieving these capabilities. By decoupling behavior learning from task specifications, BFMs enable large-scale pretraining of general humanoid controllers that respond reliably to diverse behavioral specifications. Despite their strong performance in locomotion, however, existing BFMs struggle to achieve comparable proficiency in interaction tasks. In this work, we present \textbf{ExtendBFM}, a novel pretraining framework that extends BFMs to interaction-aware humanoid control. First, we identify limitations in the existing pretraining paradigm and introduce a unified objective that jointly learns how the humanoid should satisfy kinematic constraints through coordinated whole-body motions and how the surrounding environment should evolve in response to the humanoid's behavior. Second, we extend the current control interface with reference contact labels that convey when and where contact is expected without exposing the contacted entity, preserving a humanoid-centric formulation while providing sufficient expressiveness to capture diverse interaction patterns. Third, we conduct extensive experiments in simulation and the real world to validate the proposed unified paradigm and control interface design, and develop a deployment scheme that delineates the role of BFMs in sim-to-real transfer. Our method achieves superior performance across both locomotion and interaction tasks, establishing ExtendBFM as a promising step toward general-purpose humanoid whole-body control.

</details>

---

### [[20_Research/Papers/具身智能/LARO_Look-Ahead_and_Roll-Out_with_a_Dual-Mode_World-Action_Model_for_Visual_Navigation|LARO: Look-Ahead and Roll-Out with a Dual-Mode World-Action Model for Visual Navigation]]

![[assets/2612.26008_figure.png|800]]

- **arXiv**: [2612.26008](https://arxiv.org/abs/2612.26008)
- **PDF**: https://arxiv.org/pdf/2612.26008
- **详细分析**: [[20_Research/Papers/具身智能/LARO_Look-Ahead_and_Roll-Out_with_a_Dual-Mode_World-Action_Model_for_Visual_Navigation|LARO: Look-Ahead and Roll-Out with a Dual-Mode World-Action Model for Visual Navigation]]
- **作者**: Zonghui Hua, Hao Su, Yuehao Huang, Jingke Wang, Xiaoman Wang, Yong Liu, Jiajun Lv
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 世界模型
- **相关性评分**: 1.5（加权：具身智能 0.6，世界模型 0.4，机器人 0.5）
- **关联关键词**: Agent, EmbodiedAI, WorldModel

#### 研究背景与动机

《LARO: Look-Ahead and Roll-Out with a Dual-Mode World-Action Model for Visual Navigation》归入 具身智能、机器人、世界模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：STRNet, SkipWorld。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Image-goal visual navigation requires balancing fast reactive control with forward planning: end-to-end policies lack action verification, whereas generative world models incur high diffusion latency. We propose LARO (Look-Ahead and Roll-Out), a dual-mode world-action model that uses one latent world model to guide trajectory generation and evaluate candidates in real time. Look-Ahead predicts goal-conditioned future states and decodes a draft via inverse dynamics to guide diffusion sampling and fusion. Roll-Out masks the goal to predict all candidates' visual outcomes in one pass, then ranks them by similarity to the goal image. To avoid costly pixel reconstruction, we learn a compact latent space for navigation in two stages. Stage I combines spatiotemporal fusion, navigation supervision, and VGGT distillation to encode ego-motion and 3D geometry. Stage II freezes an encoder copy to provide stable future latent targets. LARO reaches 1.13/0.33 macro ATE/RPE across four real-world navigation datasets, 41.5% simulation and 86.7% zero-shot quadruped success rates with substantially fewer collisions, and 10 Hz onboard deployment.

</details>

---

### [[20_Research/Papers/具身智能/EffectVLA_Grounding_Action_Representations_through_Effect_Prediction|EffectVLA: Grounding Action Representations through Effect Prediction]]

![[assets/2612.25986_figure.png|800]]

- **arXiv**: [2612.25986](https://arxiv.org/abs/2612.25986)
- **PDF**: https://arxiv.org/pdf/2612.25986
- **详细分析**: [[20_Research/Papers/具身智能/EffectVLA_Grounding_Action_Representations_through_Effect_Prediction|EffectVLA: Grounding Action Representations through Effect Prediction]]
- **作者**: Menglin Zou, Zhirui Sun, Qin Wan, Xuetao Xing, Huaxia Xia
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.0（加权：具身智能 1.5，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《EffectVLA: Grounding Action Representations through Effect Prediction》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：CosSim, EffectVLA, FoMoVLA, OpenVLA, PLaW-VLA, WorldVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Recent vision-language-action (VLA) models leverage future prediction to enhance robotic manipulation. However, many existing approaches predict future observations from vision-language representations, leaving the relationship between actions and the resulting environmental changes largely implicit. We introduce EffectVLA, a framework that grounds action representations through action-conditioned effect prediction. Rather than directly predicting future observations, EffectVLA predicts action-induced changes in latent visual space from the internal representations of the action expert, explicitly connecting action generation with its observable consequences. This auxiliary objective requires no additional computation during inference. We further extend EffectVLA to high-dimensional dexterous manipulation through structured bimanual action representations and paired action refinement. Experiments on LIBERO, LIBERO-Plus, and DexJoCo demonstrate competitive performance, with improvements across multiple generalization and dexterous manipulation settings.

</details>

---

### [[20_Research/Papers/大模型/DextraVerse_A_Unified_Platform_for_Tactile-Rich_Bimanual_Dexterous_Manipulation|DextraVerse: A Unified Platform for Tactile-Rich Bimanual Dexterous Manipulation]]

![[assets/2612.25982_figure.png|800]]

- **arXiv**: [2612.25982](https://arxiv.org/abs/2612.25982)
- **PDF**: https://arxiv.org/pdf/2612.25982
- **详细分析**: [[20_Research/Papers/大模型/DextraVerse_A_Unified_Platform_for_Tactile-Rich_Bimanual_Dexterous_Manipulation|DextraVerse: A Unified Platform for Tactile-Rich Bimanual Dexterous Manipulation]]
- **作者**: Xiangyu Chen, Chuhao Zhou, Jiaxiao Shi, Yuxuan Hu, Yue Yang, Jianfei Yang
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型, 强化学习
- **相关性评分**: 2.2（加权：具身智能 1.5，大模型 0.2，强化学习 0.2，机器人 0.3）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《DextraVerse: A Unified Platform for Tactile-Rich Bimanual Dexterous Manipulation》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Diverse hardware, sensing modalities, and learning algorithms offer complementary capabilities for dexterous manipulation, but fragmented implementations hinder their systematic investigation and integration. We present DextraVerse, a unified and versatile research platform that addresses this fragmentation through shared control and data interfaces connecting teleoperation, multimodal sensing, imitation learning (IL), reinforcement learning (RL), and execution in simulation and on real robots. These interfaces support two complementary capabilities: identifying common patterns across learning paradigms and combining platform components into new manipulation workflows. Tactile representation benchmarks across IL and RL reveal that compact force-based inputs can improve task performance, while deformation maps offer substantial benefits in selected evaluations but remain challenging to exploit consistently. To demonstrate component integration, we use simulation-trained RL hand skills to assist real-world demonstration collection for downstream IL, enabling a single operator to collect approximately 75 demonstrations per hour. Tactile-informed rewards provide another example of component integration, using contact information to guide finger participation and grasp configuration. To support further extension of these workflows, DextraVerse provides Repository Retrieval Maps for AI-assisted development. A seven-agent study reports average reductions of 51.3% in repository-inspection calls and 25.2% in token usage with these maps across the full sample. Together, these studies demonstrate DextraVerse's utility as a reusable experimental foundation for investigating sensing and learning choices and integrating complementary components for multifingered dexterous manipulation.

</details>

---

### [[20_Research/Papers/具身智能/Demonstration-Free_VLA_Adaptation_by_Inferring_Actions_from_Task-Agnostic_Probing|Demonstration-Free VLA Adaptation by Inferring Actions from Task-Agnostic Probing]]

![[assets/2612.25949_figure.png|800]]

- **arXiv**: [2612.25949](https://arxiv.org/abs/2612.25949)
- **PDF**: https://arxiv.org/pdf/2612.25949
- **详细分析**: [[20_Research/Papers/具身智能/Demonstration-Free_VLA_Adaptation_by_Inferring_Actions_from_Task-Agnostic_Probing|Demonstration-Free VLA Adaptation by Inferring Actions from Task-Agnostic Probing]]
- **作者**: Donghyun Shin, Jimin Ryu, Byeonghwi Kim, Yejun Kim, Seongwon Cho, Jonghyun Choi
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.3（加权：具身智能 1.8，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《Demonstration-Free VLA Adaptation by Inferring Actions from Task-Agnostic Probing》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) policies degrade under different deployment configurations such as repositioned cameras or reoriented robot bases even when tasks remain unchanged. Adapting to new configurations often requires new demonstrations. Some demonstration-free methods instead train auxiliary predictors that adapt the policy's representations while leaving the task action expert unchanged. To address these, we propose Probing-Based Environment Adaptation for VLAs (ProBE), which combines policy-based inverse dynamics learning from task-agnostic probing with task-preserving layer regularization. A robot records its actions and resulting observations during simple motions in the new configuration. The policy then learns inverse dynamics by inferring executed actions from observation pairs with the same action expert used for manipulation. To retain manipulation skills, we allow layers likely to encode knowledge common to manipulation and inverse dynamics to adapt more freely, while tempering the others. Without demonstrations, ProBE improves average success rates of 54.0% -&gt; 87.7% across six configuration changes in LIBERO and 54.2% -&gt; 92.4% on a real UR10e robot. Project page: https://donghyun1228.github.io/projects/probe/

</details>

---

### [[20_Research/Papers/机器人/Buoyancy-Assisted_Phase-Change_Actuation_of_a_Soft_Robotic_Limb_Using_Ambient_Thermal_Stimuli|Buoyancy-Assisted Phase-Change Actuation of a Soft Robotic Limb Using Ambient Thermal Stimuli]]

![[assets/2612.25893_figure.png|800]]

- **arXiv**: [2612.25893](https://arxiv.org/abs/2612.25893)
- **PDF**: https://arxiv.org/pdf/2612.25893
- **详细分析**: [[20_Research/Papers/机器人/Buoyancy-Assisted_Phase-Change_Actuation_of_a_Soft_Robotic_Limb_Using_Ambient_Thermal_Stimuli|Buoyancy-Assisted Phase-Change Actuation of a Soft Robotic Limb Using Ambient Thermal Stimuli]]
- **作者**: Kawinna Nipatphonsakun, Tetsuyou Watanabe
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: Robotics, Systems

#### 研究背景与动机

《Buoyancy-Assisted Phase-Change Actuation of a Soft Robotic Limb Using Ambient Thermal Stimuli》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：围绕论文提出的建模、算法或系统设计进行实验验证。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Phase-change actuators provide a compact approach for untethered soft robotics by converting thermal energy into volumetric expansion of a working fluid. This study investigates a phase-change pouch actuator operating in a hybrid air-water environment, where thermal excitation and buoyancy jointly influence motion. A pouch filled with HFE-71DE was integrated into a lightweight exoskeletal limb that produces rotational bending at a hinge. Temperature response under different heating methods was examined, followed by evaluation of actuator geometries, energy consumption for vapor expansion, limb actuation, and submerged conditions. Experimental results show that the thick pouch actuator generated a larger volumetric expansion of 8.5 mm, compared with 5.8 mm for the flat design, while the flat actuator exhibited slightly higher actuation efficiency of 1.91 °/kJ compared with 1.88 °/kJ. Submerged experiments reveal that cold water suppresses phase change by acting as a thermal sink, whereas warm water provides convective heating and buoyancy assistance, enabling complete limb bending with an efficiency of 1.84 °/kJ. These results demonstrate the potential of environmentally assisted actuation for amphibious soft robotics.

</details>

---

### [[20_Research/Papers/具身智能/RAMP_Risk-Aware_Memory-Guided_Planning_for_Embodied_Agents|RAMP: Risk-Aware Memory-Guided Planning for Embodied Agents]]

![[assets/2612.25795_figure.png|800]]

- **arXiv**: [2612.25795](https://arxiv.org/abs/2612.25795)
- **PDF**: https://arxiv.org/pdf/2612.25795
- **详细分析**: [[20_Research/Papers/具身智能/RAMP_Risk-Aware_Memory-Guided_Planning_for_Embodied_Agents|RAMP: Risk-Aware Memory-Guided Planning for Embodied Agents]]
- **作者**: Ziyang Sun, Rundong Jia, Yuhang Wang, Yaxuan Wang, Bowen Ye, Yifan Xiang, Yitong Peng, Yuanjing Lin, Wenming Zhou, Tong Yang
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 大模型, 机器人
- **相关性评分**: 2.3（加权：具身智能 1.5，大模型 0.5，机器人 0.3）
- **关联关键词**: Agent, EmbodiedAI, Systems

#### 研究背景与动机

《RAMP: Risk-Aware Memory-Guided Planning for Embodied Agents》归入 具身智能、大模型、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、大模型、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Embodied agents operating under partial observability must decide when to act, acquire information, or stop. Past experience can inform these decisions only when its applicability is established and its evidence is connected to execution constraints. We present RAMP, a risk-aware memory-guided planning framework for embodied navigation. RAMP organizes source records, risk memory cards, and cross-case rules into a traceable hierarchy that preserves applicability conditions, action outcomes, and mitigation measures. Under a fixed context budget, role-conditioned retrieval supplies complementary evidence to an Advocate, a Critic, and a Decision agent. Scene- and memory-based risk assessments and deliberation-informed uncertainty constrain deterministic skill selection, followed by an independent pre-execution check. On a 160-scenario simulated authorization benchmark, RAMP reduces violation episodes from 13 to zero and increases zero-violation completion from 70.6% to 80.0% relative to a single-agent planner. In a 12-building curriculum with supplied failure records, RAMP avoids the hidden hazard in 78% of the 36 building-attempt pairs, against 42% for a planner given raw history and 8% for a single planner with no history. Across deployment snapshots, RAMP records fewer violation episodes than the single-agent planner, while completion gains remain snapshot-dependent.

</details>

---

### [[20_Research/Papers/具身智能/Where_Does_Cluttered_Manipulation_Stand_A_Six-Paradigm_SOTA_Audit_on_FetchBench++|Where Does Cluttered Manipulation Stand? A Six-Paradigm SOTA Audit on FetchBench++]]

![[assets/2612.25782_figure.png|800]]

- **arXiv**: [2612.25782](https://arxiv.org/abs/2612.25782)
- **PDF**: https://arxiv.org/pdf/2612.25782
- **详细分析**: [[20_Research/Papers/具身智能/Where_Does_Cluttered_Manipulation_Stand_A_Six-Paradigm_SOTA_Audit_on_FetchBench++|Where Does Cluttered Manipulation Stand? A Six-Paradigm SOTA Audit on FetchBench++]]
- **作者**: Yixuan Zhou, Tianyu Huang, Hesheng Wang
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 1.0（加权：具身智能 0.6，大模型 0.1，机器人 0.3）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《Where Does Cluttered Manipulation Stand? A Six-Paradigm SOTA Audit on FetchBench++》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：CoRL, EdgeGraspNet, FAST-DROID, FetchBench, GraspNet, RLBench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

How reliably can robots retrieve objects from cluttered shelves, drawers, and deep bins without collisions? We audit six manipulation paradigms on 52 FetchBench tasks in 74 runs, including 64 open-source runs on NVIDIA GeForce RTX 4090 GPUs and 10 local runs (five pairs) with computer-use agents powered by two cloud model families. We measure strictly collision-free retrieval (StrictCF) using exact triangle-mesh checks with FCL. With partial point clouds and no ground-truth grasps, the best open-source modular pipeline, GraspGen + VAMP RRT-Connect, solves 21.2% of tasks (11/52). Given oracle grasps, OMPL RRT-Connect leads on exact meshes at 63.5% (33/52). On partial point clouds, Neural MP (30.8%), OMPL (28.8%), and VAMP (26.9%) differ by at most two tasks. With OMPL held fixed, VN-EdgeGraspNet leads 6-DoF grasp generation on exact meshes (48.1%) and ties EdgeGraspNet on partial point clouds (17.3%). Under occlusion, three GraspNet-1Billion detectors score 7.7% to 13.5%. Three zero-shot vision-language-action models score 0.0%, while Fast-RUA-4B and Fast-RUA-9B each reach 15.4% (8/52) with VAMP. Computer-use agents relying on Cartesian GUI clicks alone achieve 0.0% to 3.8% and solve none of 22 shelf tasks. Adding depth-based pregrasp poses, lateral alignment, and VAMP planning raises gpt-6.3-astra's StrictCF score from 3.8% to 25.0% (13/52, including 6/22 shelf tasks) via Codex CLI. With streaming Freefall, the same model scores 42.3% under the original protocol but only 13.5% under StrictCF, a gap of 28.8 percentage points. DeepSeek-V4.1-Flash reaches 9.6% StrictCF with maximum reasoning and no time cap, versus 0.0% with low reasoning and a 300 s cap. These results suggest combining closed-loop control with semantic and geometric planning and local contact skills. We release FetchBench++, our drop-free 35 N MuJoCo evaluation stack, and a signed public leaderboard.

</details>

---

### [[20_Research/Papers/机器人/SCOUT_Task-Driven_Robotic_Ultrasound_Scanning_for_Anatomical_Target_Localization|SCOUT: Task-Driven Robotic Ultrasound Scanning for Anatomical Target Localization]]

![[assets/2612.25719_figure.png|800]]

- **arXiv**: [2612.25719](https://arxiv.org/abs/2612.25719)
- **PDF**: https://arxiv.org/pdf/2612.25719
- **详细分析**: [[20_Research/Papers/机器人/SCOUT_Task-Driven_Robotic_Ultrasound_Scanning_for_Anatomical_Target_Localization|SCOUT: Task-Driven Robotic Ultrasound Scanning for Anatomical Target Localization]]
- **作者**: Guohao Huo, Zeyu Zhang, Jia Li, Hao Tang
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: Robotics

#### 研究背景与动机

《SCOUT: Task-Driven Robotic Ultrasound Scanning for Anatomical Target Localization》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：SonoGym。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

A robot localizing a lumbar vertebra under a limited acquisition budget must choose each probe motion before it can see the candidate images. A clear view may repeat a boundary already observed and do little to reduce localization error. We introduce Sequential Cross-modal Observation for Ultrasound Targeting (SCOUT), which uses a fixed localizer to estimate an L4 reference point from tracked ultrasound images. Offline, we replay alternative next views from dense scans and label each by the signed reduction in error from the same starting estimate. A geometric scorer learns to rank motions before acquisition from pose history, candidate pose and slice overlap. In internal cross-fitting over 12 simulated lumbar anatomies, replacing contrast supervision with gain supervision reduced mean error at a six-observation budget from 43.39 to 40.20 mm, while atlas guidance achieved 37.38 mm. In online simulation at 12 shared starting poses across three of these anatomies, mean errors were 37.07 mm for SCOUT, 46.30 mm for random scanning and 41.77 mm for atlas guidance. These results support gain supervision for coarse localization and show that its advantage over a spatial prior depends on the evaluation protocol.

</details>

---

### [[20_Research/Papers/强化学习/World-Model-Based_System_Identification_and_Adaptive_Humanoid_Control|World-Model-Based System Identification and Adaptive Humanoid Control]]

![[assets/2612.25700_figure.png|800]]

- **arXiv**: [2612.25700](https://arxiv.org/abs/2612.25700)
- **PDF**: https://arxiv.org/pdf/2612.25700
- **详细分析**: [[20_Research/Papers/强化学习/World-Model-Based_System_Identification_and_Adaptive_Humanoid_Control|World-Model-Based System Identification and Adaptive Humanoid Control]]
- **作者**: Wenxi Chen, Vittorio Pastore, Alessandro Roncone, Mac Schwager
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 强化学习, 世界模型
- **相关性评分**: 3.7（加权：具身智能 1.8，强化学习 0.2，世界模型 0.2，机器人 1.5）
- **关联关键词**: Robotics, RL, ComputerVision

#### 研究背景与动机

《World-Model-Based System Identification and Adaptive Humanoid Control》归入 具身智能、机器人、强化学习 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；给出系统化方法或工具；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：EXI-Net, MBRL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Efficient and reliable system identification is essential for bridging the sim-to-real gap and adapting robot policies to changing physical conditions. We present WMsysID, which leverages differentiable world models for system identification in both model-based and model-free reinforcement learning. By optimizing dynamics parameter inputs to minimize multi-step prediction errors on hardware rollouts, WMsysID enables gradient-based identification without requiring simulator evaluations. WMsysID generalizes across diverse robot morphologies, including humanoids, quadrupeds, and robotic manipulators, achieving accurate identification within seconds in simulation. WMsysID scales from 5 to 94 domain randomization (DR) parameters with only a modest increase in computation time, achieving a normalized identification error of 0.073 when jointly estimating 65 humanoid dynamics parameters. Through an extensive identifiability analysis, we demonstrate that calibrated loss curvature provides a meaningful measure of identification uncertainty and enables the detection of unreliable parameter estimates. On humanoid hardware, uncertainty-aware DR refinement facilitates real-to-sim iteration, reducing unwanted stepping from 24.9\% to 5.9\%. The computational efficiency of WMsysID further enables online payload identification and provides updated dynamics parameter estimates as privileged observations to a dynamics-conditioned policy, reducing post-stop stepping from 32.2\% to 19.0\% when carrying a payload.

</details>

---

### [[20_Research/Papers/机器人/Sample-Efficient_Coverage_of_Pareto_Fronts_for_Multi-Objective_Robot_Planning|Sample-Efficient Coverage of Pareto Fronts for Multi-Objective Robot Planning]]

![[assets/2612.25613_figure.png|800]]

- **arXiv**: [2612.25613](https://arxiv.org/abs/2612.25613)
- **PDF**: https://arxiv.org/pdf/2612.25613
- **详细分析**: [[20_Research/Papers/机器人/Sample-Efficient_Coverage_of_Pareto_Fronts_for_Multi-Objective_Robot_Planning|Sample-Efficient Coverage of Pareto Fronts for Multi-Objective Robot Planning]]
- **作者**: Krishna Kalavadia, Nils Wilde, Yash Vardhan Pant, Stephen L. Smith
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: Agent, Robotics

#### 研究背景与动机

《Sample-Efficient Coverage of Pareto Fronts for Multi-Objective Robot Planning》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

In many scenarios, robot planning requires simultaneously optimizing multiple competing objectives. The Pareto front represents the optimal trade-offs among these objectives. However, computing the full Pareto front is often computationally intractable, motivating the problem of constructing a finite representative sample set. To address this challenge, we introduce a general sampling framework based on weighted maximum (WM) scalarization. Our proposed algorithm constructs a finite set of solutions that approximates the optimal WM cost for any scalarization weight vector in the feasible weight space. Under exact solves, we derive global upper and lower bounds on the optimal WM cost and provide an anytime upper bound on the maximum WM cost error incurred by choosing from the sample set. Through extensive simulations across discrete and continuous multi-objective robot planning problems, we demonstrate the sample efficiency of our approach and its improved objective-space coverage relative to existing baselines.

</details>

---

### [[20_Research/Papers/具身智能/SkillGEM_Agentic_Skill_Discovery_through_Action-Effect_Mining_-_A_Case_Study_on_Real-World_Robot_Garment_Manipulation|SkillGEM: Agentic Skill Discovery through Action-Effect Mining - A Case Study on Real-World Robot Garment Manipulation]]

![[assets/2612.25417_figure.png|800]]

- **arXiv**: [2612.25417](https://arxiv.org/abs/2612.25417)
- **PDF**: https://arxiv.org/pdf/2612.25417
- **详细分析**: [[20_Research/Papers/具身智能/SkillGEM_Agentic_Skill_Discovery_through_Action-Effect_Mining_-_A_Case_Study_on_Real-World_Robot_Garment_Manipulation|SkillGEM: Agentic Skill Discovery through Action-Effect Mining - A Case Study on Real-World Robot Garment Manipulation]]
- **作者**: Jieao Shi, Yudi Lin, Chongkai Gao, Yoonchang Sung, Lin Shao
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 1.9（加权：具身智能 0.6，大模型 0.2，机器人 1.1）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《SkillGEM: Agentic Skill Discovery through Action-Effect Mining - A Case Study on Real-World Robot Garment Manipulation》归入 机器人、具身智能、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Recent advances in vision-language agents have enabled strong zero-shot performance on semantically grounded robot manipulation tasks, such as long-horizon pick-and-place tasks. However, their effectiveness remains limited in more complex tasks like real-world garment unfolding, where severe self-occlusion and complex deformable dynamics lead to inefficient exploration and low success rates. To address these challenges, we present SkillGEM, a framework for Generalizable Skill Discovery through Action-Effect Mining (GEM). It discovers and consolidates reusable manipulation skills from an agent's own zero-shot garment unfolding experience. Our key insight is to identify transitions with discrepancies between the agent's stated intentions and observed outcomes, then consolidate them into reusable observation-conditioned manipulation skills after assessing their capability to solve previously encountered challenging observations. Real-world garment unfolding experiments demonstrate that SkillGEM largely improves task success rates and expands the range of challenging configurations the agent can resolve. With the skill library frozen after acquisition on a single source T-shirt, SkillGEM achieves a 93.3% unfolding success rate on seven unseen T-shirts, compared with 52.4% for the zero-shot base agent.

</details>

---

### [[20_Research/Papers/机器人/EgoTrack_Learning_Humanoid_Loco-Manipulation_from_Human_Egocentric_Demonstrations|EgoTrack: Learning Humanoid Loco-Manipulation from Human Egocentric Demonstrations]]

![[assets/2612.25410_figure.png|800]]

- **arXiv**: [2612.25410](https://arxiv.org/abs/2612.25410)
- **PDF**: https://arxiv.org/pdf/2612.25410
- **详细分析**: [[20_Research/Papers/机器人/EgoTrack_Learning_Humanoid_Loco-Manipulation_from_Human_Egocentric_Demonstrations|EgoTrack: Learning Humanoid Loco-Manipulation from Human Egocentric Demonstrations]]
- **作者**: Bin Wang, Zenghao Tang, Pingrui Zhang, ZiRui Wang, Zhangrui Chen, Furui Xu, Liangjun Xing, Yufei Xue, Xinyi Chen, Kaixu Chen, Xiaoxu Xu, Jingbo Wang...
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.8（加权：具身智能 1.5，机器人 1.3）
- **关联关键词**: Robotics, ComputerVision

#### 研究背景与动机

《EgoTrack: Learning Humanoid Loco-Manipulation from Human Egocentric Demonstrations》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

We present EgoTrack, a two-stage framework for learning humanoid loco-manipulation from egocentric human demonstrations with limited teleoperation. A shared whole-body action space connects public videos, task demonstrations recorded without a robot, and teleoperated episodes. In public videos, we preserve the recorded viewpoint and replace the demonstrator's arms with robot arms that follow the retargeted motion. We use the resulting 308K rendered episodes to pretrain a 6B-parameter world action model that jointly predicts future video and motion. When a humanoid follows a demonstration, tracking errors can shift both its hands and its viewpoint. For task adaptation, we replay the retargeted motion through the deployment controller in simulation and correct wrist and pelvis commands with iterative learning control. We pair the corrected commands with simulated body states and images reconstructed from the head-camera poses of the same rollout. We adapt the model on these examples and a few teleoperated demonstrations. EgoInfra connects capture, alignment, training, and closed-loop deployment through a common episode format. We evaluate a Unitree G1 on three real-world tasks, giving partial credit for completing intermediate stages. With the same teleoperation budget, EgoTrack achieves a mean process success rate of 63.2%, compared with 32.9% for teleoperation alone. Our code and demo are coming soon.

</details>

---

### [[20_Research/Papers/具身智能/RUABench_A_Real-Time_Dynamic_Manipulation_Benchmark_for_Robot-Use_Agents|RUABench: A Real-Time Dynamic Manipulation Benchmark for Robot-Use Agents]]

![[assets/2612.25287_figure.png|800]]

- **arXiv**: [2612.25287](https://arxiv.org/abs/2612.25287)
- **PDF**: https://arxiv.org/pdf/2612.25287
- **详细分析**: [[20_Research/Papers/具身智能/RUABench_A_Real-Time_Dynamic_Manipulation_Benchmark_for_Robot-Use_Agents|RUABench: A Real-Time Dynamic Manipulation Benchmark for Robot-Use Agents]]
- **作者**: RUABench Team, Yixian Zhang, Peihong Wang, Shengbang Liu, Shengjie Ye, Xingyu Liu, Huanming Zhang, Yuzhuo Miao, Mingjie Wei, Le Yu, Chang Ge, Haoyang Yu...
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 2.7（加权：具身智能 0.9，大模型 0.5，机器人 1.3）
- **关联关键词**: Agent, Robotics, EmbodiedAI

#### 研究背景与动机

《RUABench: A Real-Time Dynamic Manipulation Benchmark for Robot-Use Agents》归入 机器人、具身智能、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：BiGym, EmbodiedBench, FurnitureBench, Meta-World, RLBench, RUABench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robot-use agents powered by foundation models have emerged as a promising paradigm for general-purpose robotic manipulation, bringing strong reasoning and planning capabilities to physical tasks. However, their substantial inference latency threatens reliable deployment in dynamic environments where scenes evolve continuously under finite temporal windows. Existing manipulation benchmarks either freeze simulation during inference or approximate latency without capturing continuous closed-loop interaction, obscuring how decision delays govern execution. To bridge this gap, we introduce the Robot-Use Agent Benchmark (RUABench), comprising 73 dynamic task configurations across household, logistics, and laboratory scenarios, four robot embodiments pairing single or dual arms with grippers or dexterous hands, and five core manipulation capabilities. Across four progressive timing modes from offline execution to real-time pacing, RUABench binds physical simulation time to wall-clock inference latency so that action timing becomes a direct criterion for task success. To sustain accurate real-time simulation, we introduce systematic runtime optimizations with strict timing monitoring and a unified non-blocking interface. Evaluating representative robot-use agents and end-to-end policies reveals steep real-time degradation and complementary trade-offs between generalization and responsiveness across paradigms. Our diagnostic analysis further shows that while deeper reasoning brings substantial gains under relaxed timing, its advantage over low-effort reasoning narrows sharply under real-time deadlines, as synchronous turn-based execution leaves most online time blocked on inference. The project page is available at https://ruabench.github.io/ .

</details>

---

### [[20_Research/Papers/大模型/Towards_LLM-Driven_Automated_Testing_of_small_Uncrewed_Aerial_Systems|Towards LLM-Driven Automated Testing of small Uncrewed Aerial Systems]]

![[assets/2612.25189_figure.png|800]]

- **arXiv**: [2612.25189](https://arxiv.org/abs/2612.25189)
- **PDF**: https://arxiv.org/pdf/2612.25189
- **详细分析**: [[20_Research/Papers/大模型/Towards_LLM-Driven_Automated_Testing_of_small_Uncrewed_Aerial_Systems|Towards LLM-Driven Automated Testing of small Uncrewed Aerial Systems]]
- **作者**: Ankit Agrawal, Bohan Zhang, Michael Vierhauser, Michael Prokop, Lucas Griesser
- **cs 子类**: cs.RO
- **归属领域**: 大模型
- **相关领域**: 大模型, 机器人, 具身智能
- **相关性评分**: 1.3（加权：具身智能 0.3，大模型 0.5，机器人 0.5）
- **关联关键词**: LLM, Agent, Systems

#### 研究背景与动机

《Towards LLM-Driven Automated Testing of small Uncrewed Aerial Systems》归入 大模型、机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 大模型、机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：AirSim。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Autonomous small Uncrewed Aerial Systems (sUAS), or drones, are increasingly driven by complex AI components and deployed in safety-critical missions. Their behavior emerges from interactions among mission logic, flight controllers, onboard autonomy, vehicle configuration, and uncertain environments, making conventional validation, including simulation testing, difficult to apply systematically. To understand these challenges in practice, we conducted 14 online and 8 in-person semi-structured interviews with drone practitioners from academia and industry. The study identified three recurring gaps: weak traceability between requirements and test evidence, limitations in representing realistic operating conditions, and fragmented automation across the testing workflow. Based on these findings, we frame simulation-based validation as a Software Engineering workflow rather than an isolated testing activity. Our primary contribution is a practitioner-informed architectural vision that combines specialized LLM agents, BDD-based specifications, and a shared organizational knowledge base to coordinate scenario generation, simulation execution, result interpretation, and traceability management. Early prototypes demonstrate the feasibility of selected scenario-generation and analytics capabilities, providing initial support for this architectural vision. Although this vision may apply to other safety-critical autonomous systems, its generalization beyond drones remains a direction for future research.

</details>

---

### [[20_Research/Papers/大模型/Ad_hoc_Protocols_with_Code-as-Policy_for_Decentralized_Multi-Robot_Control|Ad hoc Protocols with Code-as-Policy for Decentralized Multi-Robot Control]]

![[assets/2612.25186_figure.png|800]]

- **arXiv**: [2612.25186](https://arxiv.org/abs/2612.25186)
- **PDF**: https://arxiv.org/pdf/2612.25186
- **详细分析**: [[20_Research/Papers/大模型/Ad_hoc_Protocols_with_Code-as-Policy_for_Decentralized_Multi-Robot_Control|Ad hoc Protocols with Code-as-Policy for Decentralized Multi-Robot Control]]
- **作者**: Maksymilian Wolski, Eduardo Sebastián, Ajay Shankar, Amanda Prorok
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 1.5（加权：具身智能 0.3，大模型 0.1，机器人 1.1）
- **关联关键词**: LLM, Agent, Robotics

#### 研究背景与动机

《Ad hoc Protocols with Code-as-Policy for Decentralized Multi-Robot Control》归入 机器人、具身智能、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；实时应用对效率提出要求；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：ARL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robots deployed in the wild will often need to collaborate with robots they have never encountered before. Successful coordination may require going beyond high-level planning to establishing coupled low-level control to overcome partial observability, information asymmetry, or heterogeneity, all while staying safe and robust to asynchronous and dynamic deployment conditions. To address this, we present Protocols with Code-as-Policy (P-CaP). P-CaP enables robots to develop and deploy ad hoc communication protocols according to task demands, achieving coordinated control while remaining fully decentralized. Each robot relies on an LLM that first negotiates the message schema and content with its peers in natural language. Then, each robot implements its side of the agreed protocol directly in its control code. Once deployed, policies and protocols run inside each individual robot's control loop, decoupled from the LLM, which keeps reasoning, renegotiating, and redeploying code as the task unfolds. We evaluate P-CaP on four asynchronous coordination tasks that involve private information and complementary sensing under partial observability. P-CaP matches or outperforms language-only and communication-free baselines on every task, solves time-critical situations, completes tasks faster than language-only coordination, and exhibits good performance when teams mix robots driven by different LLMs. Website --- https://www.proroklab.org/protocols-with-cap/

</details>

---

### [[20_Research/Papers/机器人/AMPLIFIED_A_Modular_Toolchain_for_Evaluating_Deliberative_Planning_and_Verifiable_Execution_in_Robotics|AMPLIFIED: A Modular Toolchain for Evaluating Deliberative Planning and Verifiable Execution in Robotics]]

![[assets/2612.25167_figure.png|800]]

- **arXiv**: [2612.25167](https://arxiv.org/abs/2612.25167)
- **PDF**: https://arxiv.org/pdf/2612.25167
- **详细分析**: [[20_Research/Papers/机器人/AMPLIFIED_A_Modular_Toolchain_for_Evaluating_Deliberative_Planning_and_Verifiable_Execution_in_Robotics|AMPLIFIED: A Modular Toolchain for Evaluating Deliberative Planning and Verifiable Execution in Robotics]]
- **作者**: Baptiste Pelletier, Jane Jean Kiam, Kai Sommer, Alexandre Albore, Caroline P C Chanel
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: Agent, Robotics, ComputerVision

#### 研究背景与动机

《AMPLIFIED: A Modular Toolchain for Evaluating Deliberative Planning and Verifiable Execution in Robotics》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现；关注鲁棒性或泛化表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

The wide catalogue of planners enables mission-planning solutions to be tailored to assumptions made on the environment and user needs. However, in robotics, the execution of plans and policies created by these planners is not always straightforward, because autonomous robots deployed in open and dynamic environments undergo fluctuating environmental conditions, partial information, and uncertain execution times. On top of bare engineering issues, planner integration and usability requires reliable and verifiable execution frameworks. We propose AMPLIFIED, a complete toolchain to plan and execute in complex environments, with the goal to assess the quality of the integrated solution. AMPLIFIED is modular, thereby allowing the integration of community-made elements, from the decisional layer to low-level controllers. Building upon an antipoaching scenario, we illustrate how AMPLIFIED can be used to qualitatively evaluate different planners and the executability of their solutions. The complete open-source code is available as a dockerized environment for reproducibility and easy deployment, with results updated as new use-cases, planners and execution frameworks are tested (https://gitlab.com/webots\_plugins/amplified\_bringup). Finally, a demonstration video showcasing the anti-poaching use-case, both in Webots and in a laboratory setting, is available (https://youtu.be/znwcHL5m1a4?si=vWvNtmclAudmUi2h).

</details>

---

### [[20_Research/Papers/具身智能/Toward_Low-Altitude_Electromagnetic_Embodied_Intelligence_An_Ultra-Broad-Spectrum_World_Action_Modeling_Framework|Toward Low-Altitude Electromagnetic Embodied Intelligence:An Ultra-Broad-Spectrum World Action Modeling Framework]]

![[assets/2612.25164_figure.png|800]]

- **arXiv**: [2612.25164](https://arxiv.org/abs/2612.25164)
- **PDF**: https://arxiv.org/pdf/2612.25164
- **详细分析**: [[20_Research/Papers/具身智能/Toward_Low-Altitude_Electromagnetic_Embodied_Intelligence_An_Ultra-Broad-Spectrum_World_Action_Modeling_Framework|Toward Low-Altitude Electromagnetic Embodied Intelligence:An Ultra-Broad-Spectrum World Action Modeling Framework]]
- **作者**: Baolin Chong, Fuhui Zhou, Qihui Wu, Guojun Cao
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.0（加权：具身智能 1.5，机器人 0.5）
- **关联关键词**: Agent, EmbodiedAI

#### 研究背景与动机

《Toward Low-Altitude Electromagnetic Embodied Intelligence:An Ultra-Broad-Spectrum World Action Modeling Framework》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Emerging low-altitude demands are driving networks from connectivity infrastructure toward task-oriented embodied intelligent systems. As heterogeneous electromagnetic capabilities converge on unmanned aerial vehicle (UAV) platforms, the coordinated use of ultra-broad-spectrum (UBS) information provides new opportunities for robust environmental cognition and task-oriented action. However, heterogeneous observations, dynamic observability, and task requirements remain insufficiently connected within a unified predictive process. To address this issue, we propose a UBS world action modeling (WAM) framework for low-altitude electromagnetic embodied intelligence. The framework maintains a persistent cross-spectrum world state from heterogeneous electromagnetic observations, predicts how candidate electromagnetic and spatial actions affect future environments and observations, and generates task-driven multi-UAV actions through a unified prediction-action closed loop. The case study shows that UBS complementarity improves task robustness under individual observation degradation, while UBS-WAM further outperforms current-state-driven and analytical predictive planning methods under combined degradation, demonstrating the value of unifying cross-spectrum world cognition, future prediction, and embodied action formation.

</details>

---
