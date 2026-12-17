# cs.RO | Robotics | 2026-12-16

#arxiv #ComputerScience

**论文数**: 43

### [[20_Research/Papers/强化学习/Modeling_Interaction-Aware_Driving_Behavior_using_Graph-Based_Representations_and_Multi-Agent_Reinforcement_Learning|Modeling Interaction-Aware Driving Behavior using Graph-Based Representations and Multi-Agent Reinforcement Learning]]

![[assets/2612.25046_figure.png|800]]

- **arXiv**: [2612.25046](https://arxiv.org/abs/2612.25046)
- **PDF**: https://arxiv.org/pdf/2612.25046
- **详细分析**: [[20_Research/Papers/强化学习/Modeling_Interaction-Aware_Driving_Behavior_using_Graph-Based_Representations_and_Multi-Agent_Reinforcement_Learning|Modeling Interaction-Aware Driving Behavior using Graph-Based Representations and Multi-Agent Reinforcement Learning]]
- **作者**: Fabian Konstantinidis, Moritz Sackmann, Ulrich Hofmann, Christoph Stiller
- **cs 子类**: cs.RO
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型
- **相关性评分**: 1.2（加权：大模型 0.4，强化学习 0.8）
- **关联关键词**: Agent, RL

#### 研究背景与动机

《Modeling Interaction-Aware Driving Behavior using Graph-Based Representations and Multi-Agent Reinforcement Learning》归入 强化学习、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；结果验证了方案可行性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：MARL, SARL, VectorNet。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Modeling the driving behavior of traffic participants in highly interactive traffic situations, such as roundabouts, poses a significant challenge due to the complex interactions and the variety of traffic situations. To address this task, we propose a combination of graph-based representations of the environment with MARL. By utilizing a graph-based representation of the local environment of each vehicle, our approach efficiently accounts for road structures and a varying number of surrounding vehicles interacting with each other. Building upon this representation, MARL enables us to learn a driving policy based on a minimal set of principles: drivers want to move along the road while avoiding collisions and maintaining comfortable accelerations. Sharing the learned policy among all agents allows us to leverage PPO, a policy gradient RL algorithm. To evaluate our proposed model, we conduct experiments in a roundabout scenario from the INTERACTION dataset and compare it to a model learned via BC. The results demonstrate that our proposed model is capable of maneuvering through dense traffic, indicating that our graph-based representation is well suitable for modeling and understanding complex road layouts and interactions between agents.

</details>

---

### [[20_Research/Papers/强化学习/Parameter_Sharing_Reinforcement_Learning_for_Modeling_Multi-Agent_Driving_Behavior_in_Roundabout_Scenarios|Parameter Sharing Reinforcement Learning for Modeling Multi-Agent Driving Behavior in Roundabout Scenarios]]

![[assets/2612.25028_figure.PNG|800]]

- **arXiv**: [2612.25028](https://arxiv.org/abs/2612.25028)
- **PDF**: https://arxiv.org/pdf/2612.25028
- **详细分析**: [[20_Research/Papers/强化学习/Parameter_Sharing_Reinforcement_Learning_for_Modeling_Multi-Agent_Driving_Behavior_in_Roundabout_Scenarios|Parameter Sharing Reinforcement Learning for Modeling Multi-Agent Driving Behavior in Roundabout Scenarios]]
- **作者**: Fabian Konstantinidis, Moritz Sackmann, Oliver De Candido, Ulrich Hofmann, Jörn Thielecke, Wolfgang Utschick
- **cs 子类**: cs.RO
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 大模型
- **相关性评分**: 1.1（加权：大模型 0.5，强化学习 0.6）
- **关联关键词**: Agent, RL

#### 研究背景与动机

《Parameter Sharing Reinforcement Learning for Modeling Multi-Agent Driving Behavior in Roundabout Scenarios》归入 强化学习、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架；引入智能体式建模或搜索；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；结果验证了方案可行性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：MARL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Modeling other drivers' behavior in highly interactive traffic situations, such as roundabouts, is a challenging task. We address this task using a MARL approach that learns a driving policy based on a minimal set of assumptions: drivers want to move forward and avoid collisions while maintaining low accelerations. Each agent's actions depend only on his observation of the local environment; no explicit communication between agents is possible. In order to teach the agents to safely interact with each other, and for example, respect right-of-way rules, we use parameter sharing: During training all vehicles are controlled by the same policy and the aggregated experiences are used to improve the policy. Moreover, parameter sharing enables us to use the efficient SAC algorithm for training. The approach is evaluated in a roundabout setting with different traffic densities. Furthermore, the ability of the model to generalize is assessed in an untrained roundabout. In both settings, success rates above 97% demonstrate that a safe and transferable policy is learned.

</details>

---

### [[20_Research/Papers/机器人/Grounding_Dexterous_World_Action_Models_in_Physical_Representations|Grounding Dexterous World Action Models in Physical Representations]]

![[assets/2612.24998_figure.png|800]]

- **arXiv**: [2612.24998](https://arxiv.org/abs/2612.24998)
- **PDF**: https://arxiv.org/pdf/2612.24998
- **详细分析**: [[20_Research/Papers/机器人/Grounding_Dexterous_World_Action_Models_in_Physical_Representations|Grounding Dexterous World Action Models in Physical Representations]]
- **作者**: Chaojian Shi, Xulan Qiu, Hangxu Liu, Kaipeng Fang, Xuekun Jiang, Jinghao Yan, Jiafei Cao, Zhaoyang Lyu, Jiarong Xu, Yunsong Zhou
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.0（加权：具身智能 1.5，机器人 0.5）
- **关联关键词**: Robotics, EmbodiedAI, ComputerVision

#### 研究背景与动机

《Grounding Dexterous World Action Models in Physical Representations》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；使用 Transformer/基础模型结构；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：PointWorld。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

World action models (WAMs) learn robot policies from the physical priors of video generators by jointly predicting future videos and actions, yet leave the correspondence between the two to be learned implicitly. This suffices for parallel grippers, whose actions translate almost directly into visible motion, but breaks down for dexterous hands, where pixels reflect an action only through hand-object interaction and finger articulation, two processes that images expose only partially. Our key insight is that dexterous video-action correspondence can be physically factorized along these two processes, rather than inferred from underdetermined pixel observations. We present Sage-DexMan, a physically grounded world action model for dexterous manipulation that jointly predicts the chain mediating this correspondence: video, 3D point flow of hand-object interaction, kinematically defined hand topology, and robot actions. Camera projection, local 3D motion, and forward kinematics constrain the three adjacent links, respectively, holding every joint command accountable for the hand and object motion it produces. On 22 simulated and six real-world dexterous manipulation tasks, Sage-DexMan outperforms state-of-the-art VLAs and WAMs, with absolute gains in average success rate over the strongest baseline of 5.6 percentage points in simulation and 16.7 percentage points in real-world experiments.

</details>

---

### [[20_Research/Papers/具身智能/HWM-0_Technical_Report_Scaling_Robot_Learning_through_Unified_World_Modeling|HWM-0 Technical Report: Scaling Robot Learning through Unified World Modeling]]

![[assets/2612.24933_figure.png|800]]

- **arXiv**: [2612.24933](https://arxiv.org/abs/2612.24933)
- **PDF**: https://arxiv.org/pdf/2612.24933
- **详细分析**: [[20_Research/Papers/具身智能/HWM-0_Technical_Report_Scaling_Robot_Learning_through_Unified_World_Modeling|HWM-0 Technical Report: Scaling Robot Learning through Unified World Modeling]]
- **作者**: Xinjiang Wang, Xia Chen, Zhihao Sun, Taojun Ding, Wenhao Hu, Tingyang Xiao, Wei Feng, Yuhan Guo, Haoyi Jiang, Yu Zhong, Wenkang Hu, Jiawei Li...
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 世界模型, 大模型
- **相关性评分**: 2.3（加权：具身智能 0.9，大模型 0.1，世界模型 0.2，机器人 1.1）
- **关联关键词**: Agent, Robotics, EmbodiedAI

#### 研究背景与动机

《HWM-0 Technical Report: Scaling Robot Learning through Unified World Modeling》归入 机器人、具身智能、世界模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：GigaWorld。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Building generalist robots requires learning from diverse world experience beyond robot demonstrations. We introduce HWM-0 (Horizon World Model), a unified world model that integrates embodied understanding, world prediction, and action prediction. By jointly modeling task semantics, visual dynamics, and shared task-space actions, HWM-0 learns from over 100,000 hours of human, robot, and simulated experience. A single checkpoint achieves competitive performance across five robot benchmarks without benchmark-specific post-training. Scaling egocentric experience improves action prediction and closed-loop robot execution. HWM-0 achieves leading performance across multiple robot benchmarks and demonstrates strong instruction following in understanding, prediction, and execution. Real-world experiments further demonstrate generalist manipulation, dexterous adaptation, and agent-guided execution. These results support unified world modeling as a scalable foundation for robot learning.

</details>

---

### [[20_Research/Papers/具身智能/Camera_is_All_You_Need_Teaching_VLA_Contact-rich_Manipulation_without_Force_Sensors|Camera is All You Need: Teaching VLA Contact-rich Manipulation without Force Sensors]]

![[assets/2612.24864_figure.png|800]]

- **arXiv**: [2612.24864](https://arxiv.org/abs/2612.24864)
- **PDF**: https://arxiv.org/pdf/2612.24864
- **详细分析**: [[20_Research/Papers/具身智能/Camera_is_All_You_Need_Teaching_VLA_Contact-rich_Manipulation_without_Force_Sensors|Camera is All You Need: Teaching VLA Contact-rich Manipulation without Force Sensors]]
- **作者**: Wenrui Xie, Ziyu Wan, Jialong Li, Davide Tateo, Maj Stenmark, Lin Zhao, Volker Krueger
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.3（加权：具身智能 1.8，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《Camera is All You Need: Teaching VLA Contact-rich Manipulation without Force Sensors》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：CompVLA, FWBC-VLA, ForceDelta-VLA, TA-VLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action models (VLAs) have become remarkably capable at visually guided manipulation, yet they still struggle with contact-rich tasks such as insertion and pressing, which depend on how hard the robot presses as well as where it moves. The usual remedy is to add force/torque sensors or tactile skins and feed their readings to the policy, adding cost and hardware. We argue that the force is already in the demonstrations. On a compliant arm, pressing means commanding a position the arm cannot reach, so the demonstrations record a small contact offset between the commanded and the reached position. We present ExTra (External-Torque Residual Adaptation), which uses this offset to decouple motion from contact: a VLA trained on reached positions predicts where to move from images and language, and a lightweight residual predicts the contact offset from external joint torque, estimated from the robot's own joint motion and motor effort. ExTra needs no force sensors, few demonstrations, and no change to the VLA architecture. On four real-robot contact-rich tasks, it more than doubles the success rate of $π_{0.5}$, from 40% to 85%, improves all three VLAs we tested, and carries over to a second robot with a different compliant controller.

</details>

---

### [[20_Research/Papers/机器人/Toward_Accessible_Surgical_Robotics_Research_Wrist-Mapped_Teleoperation_of_a_7-DoF_Industrial_Manipulator|Toward Accessible Surgical Robotics Research: Wrist-Mapped Teleoperation of a 7-DoF Industrial Manipulator]]

![[assets/2612.24847_figure.png|800]]

- **arXiv**: [2612.24847](https://arxiv.org/abs/2612.24847)
- **PDF**: https://arxiv.org/pdf/2612.24847
- **详细分析**: [[20_Research/Papers/机器人/Toward_Accessible_Surgical_Robotics_Research_Wrist-Mapped_Teleoperation_of_a_7-DoF_Industrial_Manipulator|Toward Accessible Surgical Robotics Research: Wrist-Mapped Teleoperation of a 7-DoF Industrial Manipulator]]
- **作者**: Lou Genoud, Richard Clough, Etienne Burdet, Joshua Brown
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.8（加权：具身智能 0.3，机器人 1.5）
- **关联关键词**: Robotics, Systems

#### 研究背景与动机

《Toward Accessible Surgical Robotics Research: Wrist-Mapped Teleoperation of a 7-DoF Industrial Manipulator》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Industrial robotic arms could broaden access to surgical robotics research, but whole-arm inverse kinematics can distribute orientation commands across redundant joints, producing undesirable proximal motion in confined multi-robot workspaces. This work compares two wrist-orientation strategies for teleoperation of a seven degrees-of-freedom (DoF) KUKA LBR iiwa 7 R800 using an Omega.7 haptic interface. Both modes use Cartesian differential inverse kinematics for translation. Mode 1 resolves orientation hierarchically within the approximate translational null space, whereas Mode 2 maps master pitch and roll directly to joints J6 and J7. Identical time-stamped master inputs were replayed from the same initial robot configuration. Mode 2 strongly reduced cross-axis and proximal joint motion during isolated rotations and substantially reduced J4 excursion during coupled translation - rotation, at the cost of increased translational tracking error. Hybrid direct mapping therefore provides predictable joint allocation, but sacrifices independent yaw control and automatic redistribution near joint limits. Future work will evaluate Cartesian accuracy, collision clearance, and independent yaw control and apply the system to study surgeon performance in complex teleoperation tasks.

</details>

---

### [[20_Research/Papers/强化学习/Identifying_Embodiment_Gaps_as_Context_for_Cross-Embodiment_Robotic_Policy_Learning|Identifying Embodiment Gaps as Context for Cross-Embodiment Robotic Policy Learning]]

![[assets/2612.24804_figure.png|800]]

- **arXiv**: [2612.24804](https://arxiv.org/abs/2612.24804)
- **PDF**: https://arxiv.org/pdf/2612.24804
- **详细分析**: [[20_Research/Papers/强化学习/Identifying_Embodiment_Gaps_as_Context_for_Cross-Embodiment_Robotic_Policy_Learning|Identifying Embodiment Gaps as Context for Cross-Embodiment Robotic Policy Learning]]
- **作者**: Zhaolong Shen, Chenyu Su, Xiaopeng Lin, Shijie Lian, Bin Yu, Haipeng Cao, Zishen Zhuang, Cong Huang, Kai Hu, Zhirui Zhang, Kai Chen, Quan Quan
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: Robotics, RL, ComputerVision

#### 研究背景与动机

《Identifying Embodiment Gaps as Context for Cross-Embodiment Robotic Policy Learning》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；达到作者报告的目标性能；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：OpenVLA, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Demonstrations from diverse robots offer complementary task knowledge for learning cross-embodiment manipulation policies. However, this knowledge is entangled with embodiment-dependent observation and dynamics characteristics, hindering transfer across systems even under a unified action representation. We propose INSIDE (IN-context learning with System IDentification for Embodiment adaptation), a system-identification-inspired method that infers system information from robot interactions. Leveraging measured motion as a common reference, INSIDE encodes command-response and motion-image relationships into complementary dynamics and observation contexts. These contexts condition a shared generative policy, enabling action generation to account for system-specific observation and dynamics characteristics. We construct a cross-embodiment simulation benchmark spanning five robot embodiments with varied observation and dynamics configurations. INSIDE achieves 52.0% mean success across three training seeds in the mixed-embodiment evaluation, compared with 40.0% for the strongest evaluated baseline. Across three real-world bimanual platforms, it increases mean success from 42.6% to 60.7% over pooled training using the same demonstrations. Further experiments demonstrate transfer to unseen configurations and task-embodiment combinations, together with cross-task context reuse.

</details>

---

### [[20_Research/Papers/具身智能/Predicting_Semantic_Latents_for_Robust_and_Efficient_World-Action_Models|Predicting Semantic Latents for Robust and Efficient World-Action Models]]

![[assets/2612.24777_figure.png|800]]

- **arXiv**: [2612.24777](https://arxiv.org/abs/2612.24777)
- **PDF**: https://arxiv.org/pdf/2612.24777
- **详细分析**: [[20_Research/Papers/具身智能/Predicting_Semantic_Latents_for_Robust_and_Efficient_World-Action_Models|Predicting Semantic Latents for Robust and Efficient World-Action Models]]
- **作者**: Yiming Gong, Peter Schaldenbrand, Sandeep Zachariah, Kaihua Chen, Tarasha Khurana, Deva Ramanan
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 世界模型
- **相关性评分**: 1.3（加权：具身智能 0.6，世界模型 0.2，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《Predicting Semantic Latents for Robust and Efficient World-Action Models》归入 具身智能、机器人、世界模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：OpenVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

World-Action Models (WAMs) adapt pretrained video generative models for robot control by jointly predicting future pixels and actions. But pixel generation can be sensitive to nuisance factors such as lighting and appearance that are irrelevant to robot control. We argue that pixel generation is the right pre-training objective because it scales well and teaches models general priors about dynamics, but the wrong post-training objective because sensitivity to nuisance factors can reduce policy robustness. We introduce Semantic Latent Action Post-Training (SLAP), a pipeline for post-training video generation models to predict future semantic latents (e.g., encodings of future frames from a frozen DINO model) and actions. We explore design choices that enable post-training with limited robot data and real-time deployment on a robot. We design SLAP as an inverse dynamics model (IDM) that first regresses future semantic latents in a single forward pass, eliminating the need for expensive iterative video denoising during deployment. SLAP then conditions action denoising on the intermediate keys and values cached during semantic latent prediction. We further show that reading out features from intermediate layers of the video transformer and discarding the remaining layers improves both the accuracy and efficiency of action generation. On real-world manipulation tasks with 30 demonstrations per task, SLAP outperforms the vision-language-action model $π_{0.5}$, particularly under out-of-distribution perturbations. On LIBERO-Plus, a challenging out-of-distribution simulation benchmark, SLAP achieves near-state-of-the-art results, matching the performance of Flex-$π$ (joint) while running over twice as fast and using only 1/50 as much robot training data.

</details>

---

### [[20_Research/Papers/机器人/How_Do_Large_Language_and_Vision-Language_Models_Pack_a_Box_Evaluating_AI_Models_for_Grocery_Packing_Sequences|How Do Large Language and Vision-Language Models Pack a Box? Evaluating AI Models for Grocery Packing Sequences]]

![[assets/2612.24717_figure.png|800]]

- **arXiv**: [2612.24717](https://arxiv.org/abs/2612.24717)
- **PDF**: https://arxiv.org/pdf/2612.24717
- **详细分析**: [[20_Research/Papers/机器人/How_Do_Large_Language_and_Vision-Language_Models_Pack_a_Box_Evaluating_AI_Models_for_Grocery_Packing_Sequences|How Do Large Language and Vision-Language Models Pack a Box? Evaluating AI Models for Grocery Packing Sequences]]
- **作者**: Nuno Ferreira Duarte, Jose Santos-Victor
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.1（加权：具身智能 0.6，机器人 0.5）
- **关联关键词**: Multimodal, Agent, ComputerVision

#### 研究背景与动机

《How Do Large Language and Vision-Language Models Pack a Box? Evaluating AI Models for Grocery Packing Sequences》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

If robots are to succeed in our world they must understand human implicit principles, to avoid costly errors. Even simple tasks like grocery packing require decision-making grounded in human preferences. In this paper, we evaluate the ability of Large Language Models and Vision-Language Models from three major AI providers (OpenAI GPT, Google Gemini, and Anthropic Claude) to perform human-like packing sequences in a grocery task. We benchmark these models output across three prompt modalities: (i) text-only, providing an unordered list of grocery items; (ii) image-only, providing a top-down view of the items and box; and (iii) combined image and text. We analyse which items models tend to place first and last, how closely their sequences align with human preferences, and the degree to which models hallucinate non-existent objects when item lists are not explicitly provided. We identify three cross-cutting findings relevant to deployment: (i) frontier models partially replicate human packing heuristics at a global level but exhibit systematic failures at sequence boundaries; (ii) visual input improves performance for capable models but actively degrades it for weaker ones, revealing a capability asymmetry with implications for robust deployment; and (iii) output reliability and sequencing quality are independent dimensions, both of which must be evaluated for real-world integration. These findings suggest that while LLMs and VLMs offer a promising foundation for implicit task planning in humanoid systems, constraint enforcement and human oversight remain essential for physical safety.

</details>

---

### [[20_Research/Papers/具身智能/Think,_SteerACT,_and_Verify_Orchestrating_Intent-Driven_Robot_Systems_in_Real_Time|Think, SteerACT, and Verify: Orchestrating Intent-Driven Robot Systems in Real Time]]

![[assets/2612.24688_figure.png|800]]

- **arXiv**: [2612.24688](https://arxiv.org/abs/2612.24688)
- **PDF**: https://arxiv.org/pdf/2612.24688
- **详细分析**: [[20_Research/Papers/具身智能/Think,_SteerACT,_and_Verify_Orchestrating_Intent-Driven_Robot_Systems_in_Real_Time|Think, SteerACT, and Verify: Orchestrating Intent-Driven Robot Systems in Real Time]]
- **作者**: Qianpu Sun, Jiajun Li, Ying Li, Ning Chen, He Zhang, Shanghang Zhang, Sirui Han
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 2.0（加权：具身智能 0.9，机器人 1.1）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《Think, SteerACT, and Verify: Orchestrating Intent-Driven Robot Systems in Real Time》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

End-to-end robot foundation models, such as vision-language-action (VLA) and world action models (WAMs), face two bottlenecks in long-horizon manipulation. First, fine-tuning pretrained backbones on robot data causes catastrophic forgetting. Second, jointly training vision, language, and action in one model creates prohibitive data demands. Meanwhile, existing hierarchical or modular pipelines remain cumbersome, relying on heavy VLA/WAM controllers or complex external toolchains with high latency. To address these limitations, we present Think, SteerACT, and Verify (TSV), a lightweight dual-timescale framework that keeps pretrained backbones frozen. Outside the control loop, Think plans instruction-focus subtasks and is invoked on demand only for goal review and replanning. At control rate, SteerACT guides a frozen visual encoder with spatial attention bias and anchored temporal memory (16.6 ms per call; $11.5\times$ and $34\times$ lower per-call latency than $π_{0.5}$ and Fast-WAM), while Verify runs asynchronously on the same features to drive transitions and flush stale chunks. Across 7,050 simulation trials, our 470M-parameter policy achieves 98.70% on LIBERO, 48.07% on LIBERO-CF ($&gt;2\times$ $π_{0.5}$), and 52.28% on LIBERO-Dynamic. Moreover, trained on 450 real-robot demonstrations without VLA pretraining, TSV reaches 71.7% across eight generalization probes (480 trials), outperforming $π_{0.5}$ by 27.1%.

</details>

---

### [[20_Research/Papers/具身智能/WeaveVLA_Should_Long-Horizon_Robot_Policies_Keep_Their_Weights_Fixed|WeaveVLA: Should Long-Horizon Robot Policies Keep Their Weights Fixed?]]

![[assets/2612.24678_figure.png|800]]

- **arXiv**: [2612.24678](https://arxiv.org/abs/2612.24678)
- **PDF**: https://arxiv.org/pdf/2612.24678
- **详细分析**: [[20_Research/Papers/具身智能/WeaveVLA_Should_Long-Horizon_Robot_Policies_Keep_Their_Weights_Fixed|WeaveVLA: Should Long-Horizon Robot Policies Keep Their Weights Fixed?]]
- **作者**: Guodong Du, Wanyu Lin
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.7（加权：具身智能 0.6，机器人 1.1）
- **关联关键词**: Multimodal, Robotics

#### 研究背景与动机

《WeaveVLA: Should Long-Horizon Robot Policies Keep Their Weights Fixed?》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：AVA-VLA, AtomicVLA, CoRL, CoT-VLA, GenVLA, HiF-VLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

In long-horizon household manipulation, geometry and contact conditions change even when the skill instruction stays the same. We ask whether adapting weights to the current context improves control over shared static adapters. WeaveVLA fuses the skill instruction, camera images, and robot state before the vision-language Transformer. Two hypernetworks use this shared context to generate the LoRA parameters for the vision-language and action modules of a frozen backbone. We train the hypernetworks through action supervision. Each action query refreshes these parameters once, and all sampling steps for its action chunk reuse them. We compare shared static adapters, skill-entry generation, and per-query generation with live observations and the same action-query schedule. On 50 planner-guided BEHAVIOR-1K activities, WeaveVLA achieves the highest mean full-task success and partial goal completion on each of three VLA backbones. With QwenPI_v3, it reaches 34.5% full-task success, 3.1 percentage points above adapted NestedVLA and 4.7 points above shared LoRA. Its partial goal completion score is 56.8 out of 100, a gain of 3.0 points over the strongest baseline on this backbone.

</details>

---

### [[20_Research/Papers/具身智能/Learning_Motion_Priors_for_Robust_Human-Like_Path-Conditioned_Humanoid_Whole-Body_Control|Learning Motion Priors for Robust Human-Like Path-Conditioned Humanoid Whole-Body Control]]

![[assets/2612.24638_figure.png|800]]

- **arXiv**: [2612.24638](https://arxiv.org/abs/2612.24638)
- **PDF**: https://arxiv.org/pdf/2612.24638
- **详细分析**: [[20_Research/Papers/具身智能/Learning_Motion_Priors_for_Robust_Human-Like_Path-Conditioned_Humanoid_Whole-Body_Control|Learning Motion Priors for Robust Human-Like Path-Conditioned Humanoid Whole-Body Control]]
- **作者**: Hang Zhou, Zhenqi Wei, Peiwen Lin, Chuang Wang
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.9（加权：具身智能 1.8，机器人 1.1）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《Learning Motion Priors for Robust Human-Like Path-Conditioned Humanoid Whole-Body Control》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Human-like path-conditioned humanoid locomotion presents two challenges. Local path commands underspecify whole-body coordination, and closed-loop policy adaptation can degrade motion priors learned from human demonstrations. We propose a three-stage framework that transfers human locomotion priors to path-conditioned whole-body control. First, a state-conditioned motion encoder and an auxiliary reconstruction objective learn a control-oriented representation that retains whole-body motion information. Second, cross-condition latent distillation transfers this representation to a path encoder. Third, differentiable world-model gradients jointly optimize the path encoder and action decoder on student-visited states, while teacher-student alignment on both offline and online state distributions helps preserve the learned motion prior. We further introduce bounded path augmentation derived from execution residuals to improve robustness to command perturbations. On 100 paired simulation trajectories, closed-loop optimization reduces planar velocity and whole-body position errors by approximately 49% and 58%, respectively, compared with offline distillation. The resulting policy supports multidirectional locomotion and continuous gait transitions without an online motion generator or explicit whole-body references. We deploy the policy on a 29-DoF A3 humanoid at 50 Hz with a mean onboard inference time of 2.286 ms.

</details>

---

### [[20_Research/Papers/具身智能/27_Years_of_Robofest_Design_Principles_and_an_AI-Era_Framework_for_Pre-College_Autonomous_Robotics_Competitions|27 Years of Robofest: Design Principles and an AI-Era Framework for Pre-College Autonomous Robotics Competitions]]

![[assets/2612.24621_first_page.png|800]]

- **arXiv**: [2612.24621](https://arxiv.org/abs/2612.24621)
- **PDF**: https://arxiv.org/pdf/2612.24621
- **详细分析**: [[20_Research/Papers/具身智能/27_Years_of_Robofest_Design_Principles_and_an_AI-Era_Framework_for_Pre-College_Autonomous_Robotics_Competitions|27 Years of Robofest: Design Principles and an AI-Era Framework for Pre-College Autonomous Robotics Competitions]]
- **作者**: Chan-Jin Chung, Joshua Siegel, Shannan Palonis, Elmer Santos, Vijay John, Christopher Cartwright
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 2.2（加权：具身智能 0.9，机器人 1.3）
- **关联关键词**: Robotics, EmbodiedAI, ComputerVision

#### 研究背景与动机

《27 Years of Robofest: Design Principles and an AI-Era Framework for Pre-College Autonomous Robotics Competitions》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：可见文本中未给出明确实验数字或完整对比表。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Autonomous robotics competitions provide a setting in which pre-college students integrate programming, sensing, control, mechanical design, and real-time problem solving. This paper examines 27 years (1999-2026) of program-level participation and assessment data from Robofest, an international pre-college robotics competition built around full robot autonomy, student self-efficacy and self-actualization, hardware and software agnosticism, unknown tasks revealed on the competition day, and complementary constrained and open-ended competition tracks providing students creative freedom and direction. We analyze longitudinal program trends in participation, robot platforms, programming environments, and annual student and coach assessments with particular attention paid to student attitudes towards STEM, career interest, and teamwork, creativity, and problem-solving outcomes. Results indicate consistently positive post-participation attitudes toward STEM and strong coach-reported development of problem-solving and collaborative skills. Measures associated with STEM career interest and preparedness are less consistent across years. Based on these findings and observed patterns of AI use among participating teams (specifically generative AI for code generation), we identify five durable competition design principles and propose a competition framework compatible with the forthcoming AI era. This framework draws upon computer vision, edge AI, embodied AI, simulation-to-real workflows, AI use disclosure, and responsible AI education. The study presents empirical observations and design recommendations for autonomous robotics competitions seeking to preserve authentic student learning while responsibly incorporating rapidly evolving AI capabilities.

</details>

---

### [[20_Research/Papers/具身智能/CHIMERA_Compact_Hybrid_Intelligence_for_Precise_Long-Horizon_Robotic_Assembly|CHIMERA: Compact Hybrid Intelligence for Precise Long-Horizon Robotic Assembly]]

![[assets/2612.24612_figure.png|800]]

- **arXiv**: [2612.24612](https://arxiv.org/abs/2612.24612)
- **PDF**: https://arxiv.org/pdf/2612.24612
- **详细分析**: [[20_Research/Papers/具身智能/CHIMERA_Compact_Hybrid_Intelligence_for_Precise_Long-Horizon_Robotic_Assembly|CHIMERA: Compact Hybrid Intelligence for Precise Long-Horizon Robotic Assembly]]
- **作者**: Kei Suzuki, Alexander Schperberg, Jing Liu, Toshiaki Koike-Akino
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 3.1（加权：具身智能 1.8，机器人 1.3）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《CHIMERA: Compact Hybrid Intelligence for Precise Long-Horizon Robotic Assembly》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：BitVLA, EfficientVLA, FurnitureBench, FurnitureVLA, HIL-SERL, MERL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Recent advances in Vision-Language-Action (VLA) models have demonstrated promising capabilities in robotic manipulation. However, accomplishing long-horizon tasks involving precision-critical and contact-rich manipulation remains challenging, particularly under limited computational resources. We present CHIMERA (Compact Hybrid Intelligence for Multi-skill Efficient Robotic Autonomy), a framework for long-horizon robotic assembly. CHIMERA integrates three complementary components: (i) a hybrid architecture that orchestrates both learned policies and model-based control through high-level reasoning, (ii) human-in-the-loop residual learning that improves manipulation precision and recovery capabilities, and (iii) model compression that facilitates the deployment of multiple models on a single GPU. We evaluate the proposed method on a challenging humanoid furniture assembly task involving grasping, alignment, insertion, thread engagement, fastening, and table flipping. CHIMERA completed the full assembly task in 80% of trials, compared with 0% for the $π_{0.5}$ baseline. Our compression method reduces GPU memory use for Qwen and $π_{0.5}$, with no observed degradation in task success rates.

</details>

---

### [[20_Research/Papers/强化学习/Under_Pressure_Characterizing_the_Reliability_of_Learned_Rewards_in_Real-World_Robot_Reinforcement_Learning|Under Pressure: Characterizing the Reliability of Learned Rewards in Real-World Robot Reinforcement Learning]]

![[assets/2612.24602_figure.png|800]]

- **arXiv**: [2612.24602](https://arxiv.org/abs/2612.24602)
- **PDF**: https://arxiv.org/pdf/2612.24602
- **详细分析**: [[20_Research/Papers/强化学习/Under_Pressure_Characterizing_the_Reliability_of_Learned_Rewards_in_Real-World_Robot_Reinforcement_Learning|Under Pressure: Characterizing the Reliability of Learned Rewards in Real-World Robot Reinforcement Learning]]
- **作者**: Zhaolong Shen, Chenyu Su, Shijie Lian, Bin Yu, Xiaopeng Lin, Haipeng Cao, Weiwei Shang, Zhirui Zhang, Cong Huang, Kai Chen, Quan Quan
- **cs 子类**: cs.RO
- **归属领域**: 强化学习
- **相关领域**: 强化学习, 机器人, 具身智能
- **相关性评分**: 2.6（加权：具身智能 0.3，强化学习 1.2，机器人 1.1）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《Under Pressure: Characterizing the Reliability of Learned Rewards in Real-World Robot Reinforcement Learning》归入 强化学习、机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 强化学习、机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：HIL-SERL, Real-World, SERL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Real-world robot reinforcement learning (RL) leverages learned rewards to improve sample efficiency under sparse terminal feedback. Yet learned progress (LP) rewards can be incomplete with respect to physical task completion. Policy optimization can amplify this proxy-completion mismatch, yielding policies with high reward but low success. We formalize the weight in LP reward shaping as reward pressure and introduce reward-pressure response to systematically characterize the resulting changes in policy reliability under increasing reward pressure. Building on extensive real-world training and evaluation across 3 structurally distinct manipulation tasks, our evaluation integrates online controlled RL sweeps, static proxy diagnostics, fixed-data offline RL screening, and controlled reward contrasts using privileged diagnostics (PD) reward. We find that acceptable pressure boundaries decrease as ambiguity in completion-critical predicates increases. Retrospectively, offline RL screening can substantially reduce online robot validation workload by pruning invalid pressure configurations. Matched LP-PD recovery profiles further localize plausible LP failure sources, providing actionable insights for completion-aware reward redesign. Our findings demonstrate that learned-reward reliability is not an intrinsic model property, but a task-dependent behavior emerging from the interplay of proxy incompleteness, reward pressure, and task completion structure.

</details>

---

### [[20_Research/Papers/具身智能/PHASE_History-Aware_Perception_for_Memory-Dependent_Robot_Manipulation|PHASE: History-Aware Perception for Memory-Dependent Robot Manipulation]]

![[assets/2612.24579_figure.png|800]]

- **arXiv**: [2612.24579](https://arxiv.org/abs/2612.24579)
- **PDF**: https://arxiv.org/pdf/2612.24579
- **详细分析**: [[20_Research/Papers/具身智能/PHASE_History-Aware_Perception_for_Memory-Dependent_Robot_Manipulation|PHASE: History-Aware Perception for Memory-Dependent Robot Manipulation]]
- **作者**: Zhiwei Yang, Qingda Hu, Wanruo Zhang, Bingqian Wu, Shanshuai Yuan, Hanwen Huang, Bobin Niu, Zihan Li, Moyang Liu, Ziwei He, Jieru Zhao, Wenchao Ding
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.7（加权：具身智能 1.8，机器人 0.9）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《PHASE: History-Aware Perception for Memory-Dependent Robot Manipulation》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：BridgeVLA, ContextVLA, EventVLA, MemoryVLA, OpenVLA, PHASE-TurboVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

In memory-dependent manipulation, the same view can arise at different stages of a task and call for different actions, which vision-language-action (VLA) policies acting on the present observation cannot tell apart. Inspired by one-shot perceptual learning in humans, where a single glimpse of a clear image reshapes how visual cortex represents an ambiguous one, we present PHASE (Perception with History-Aware State Encoding), which treats memory as a context of perception rather than as extra content for a planner or action model. A frozen auxiliary encoder writes the past once into a compact cache, and the current frame reads this history to modulate the policy's own visual tokens, leaving the host architecture intact. The native encoder can thus be fine-tuned or frozen independently of the memory, and training is a single stage with the host's own objective, without annotations or auxiliary losses. PHASE improves all five hosts we test, spanning visuomotor policies, VLAs and a WAM: PHASE-QwenOFT reaches 77.1% average success on RMBench, the state of the art among annotation-free VLA policies, and PHASE raises X-VLA from 12.8% to 58.2% with 0.3% added trainable parameters and OpenWAM from 26.0% to 61.6%. On a real xArm7, PHASE raises X-VLA from 20.0% to 72.5% over four memory-dependent tasks. It also raises X-VLA from 68.0% to 82.8% on the 50 standard RoboTwin 2.0 tasks in clean scenes. The same interface also reads demonstrations: given one RGB-only demonstration, a VLA's success on unseen tasks rises from 15.3% to 66.9%, showing the potential of PHASE for in-context imitation.

</details>

---

### [[20_Research/Papers/机器人/Monocular_Autonomous_Drone_Racing_From_Lab_to_Field_Lessons_From_the_A2RL_x_DCL_2025_Championship|Monocular Autonomous Drone Racing From Lab to Field: Lessons From the A2RL x DCL 2025 Championship]]

![[assets/2612.24436_figure.png|800]]

- **arXiv**: [2612.24436](https://arxiv.org/abs/2612.24436)
- **PDF**: https://arxiv.org/pdf/2612.24436
- **详细分析**: [[20_Research/Papers/机器人/Monocular_Autonomous_Drone_Racing_From_Lab_to_Field_Lessons_From_the_A2RL_x_DCL_2025_Championship|Monocular Autonomous Drone Racing From Lab to Field: Lessons From the A2RL x DCL 2025 Championship]]
- **作者**: Sara Kiade, Gyordan Caminati, Michael Bosello, Flavio Pinzarrone, Davide Aguiari, Yvo Keuter, Kei Long Wong, Ka Seng Chou, Aaesha AlShehhi, Junaid Halepota, Fares Alneyadi, Giovanni Pau
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: Systems

#### 研究背景与动机

《Monocular Autonomous Drone Racing From Lab to Field: Lessons From the A2RL x DCL 2025 Championship》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：A2RL, CNet, GateNet, U-Net。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Autonomous drone racing has advanced rapidly in research settings as the de facto benchmark for testing autonomous agility, but real competitions remain a major challenge. The A2RL x DCL 2025 drone championship pushed this challenge further by requiring all teams to compete using identical onboard hardware, relying solely on a monocular rolling-shutter camera and the flight controller's embedded IMU, without any external instrumentation. Beyond these sensing and computing constraints, teams also faced operational challenges typical of competitive racing environments, including limited testing opportunities at the venue and strict schedules that had to be followed throughout the race event. Furthermore, the competition took place during a public event, resulting in a largely unconstrained environment with continuously changing backgrounds, moving spectators, and other real-world disturbances. This paper reports the technical details of the race and the lessons learned, and reviews the different approaches of the finalists. We also present the TII Racing system, which placed second in the Grand Challenge, the main time-trial event, and first in the Multi-Drone Race. We focus on the integration choices that enabled reliable high-speed flight in the field. The results show that classical, model-based methods can remain competitive when supported by accurate estimation, low latency, and careful integration.

</details>

---

### [[20_Research/Papers/具身智能/From_States_to_Transitions_Revisiting_Representation_Alignment_in_World-Action_Models|From States to Transitions: Revisiting Representation Alignment in World-Action Models]]

![[assets/2612.24271_figure.png|800]]

- **arXiv**: [2612.24271](https://arxiv.org/abs/2612.24271)
- **PDF**: https://arxiv.org/pdf/2612.24271
- **详细分析**: [[20_Research/Papers/具身智能/From_States_to_Transitions_Revisiting_Representation_Alignment_in_World-Action_Models|From States to Transitions: Revisiting Representation Alignment in World-Action Models]]
- **作者**: Zhihao Xie, Yuanhao Wang, Jingxin Wang, Yuxin Cheng, Ziyang Ye, Haobo Li, Yanzhe Wu, Boyao Han, Evelyn Zhang, Junchao Huang, Junfeng Wu, Xinting Hu...
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.1（加权：具身智能 0.6，机器人 0.5）
- **关联关键词**: Robotics, RL, ComputerVision

#### 研究背景与动机

《From States to Transitions: Revisiting Representation Alignment in World-Action Models》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：Real-World, UniVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

World-Action Models (WAMs) adapt pretrained video generators for robot manipulation, but pixel-level future prediction entangles action-induced visual changes with scene appearances unrelated to the action, making control brittle under visual distribution shifts. Aligning policies with future static representation, such as semantic or geometric features, offers an alternative source of supervision, but these representations may still retain irrelevant background information. We propose DRAWAM, which disentangles physical dynamics from visual appearance through Dynamic Representation Alignment. DRAWAM uses learnable action queries to predict latent action targets provided by a pretrained Unified Latent Action Model (UniLAM). UniLAM integrates semantic and geometric transitions into a single latent action space for alignment, providing the policy with comprehensive and robust dynamic guidance. Experiments show that DRAWAM achieves strong in-distribution performance on the standard LIBERO benchmark and robust zero-shot OOD generalization on LIBERO-Plus and real-world robot deployments. In particular, DRAWAM attains an 83.7% average success rate on LIBERO-Plus, improving over the Fast-WAM-Joint baseline by 9.7%. Code will be released.

</details>

---

### [[20_Research/Papers/具身智能/When_to_Observe_Again_Adaptive_Execution_Horizons_for_World_Action_Models|When to Observe Again: Adaptive Execution Horizons for World Action Models]]

![[assets/2612.24268_figure.png|800]]

- **arXiv**: [2612.24268](https://arxiv.org/abs/2612.24268)
- **PDF**: https://arxiv.org/pdf/2612.24268
- **详细分析**: [[20_Research/Papers/具身智能/When_to_Observe_Again_Adaptive_Execution_Horizons_for_World_Action_Models|When to Observe Again: Adaptive Execution Horizons for World Action Models]]
- **作者**: Xinyu Shao, Xiu Li
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.1（加权：具身智能 0.6，机器人 0.5）
- **关联关键词**: Agent, Robotics, RL

#### 研究背景与动机

《When to Observe Again: Adaptive Execution Horizons for World Action Models》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；提出新的模型、框架或算法。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Real-World, VideoVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

World Action Models (WAMs) jointly generate robot actions and imagined visual futures. Each generated chunk leaves one decision open: when should the robot observe again? Our analysis of Motus reveals that mean per-token attention density decreases for observed visual tokens and increases for imagined-future tokens along a chunk. The log-ratio of these densities varies across planning decisions, even at the same action position. We introduce WM-Horizon (WMH), a training-free method that uses this relative attention sequence to adapt each chunk's execution horizon, reusing policy attention already available at inference time. We evaluate WMH using Motus on RoboTwin and Cosmos-Policy on RoboCasa, alongside three real robot manipulation tasks using a shared Motus policy. Compared with Fixed-16, WMH increases success from 80.53% to 89.22% on RoboTwin and from 67.50% to 75.25% on RoboCasa, where it also reduces policy invocations by 29.5%. In real robot experiments, WMH succeeds in 51 of 60 trials, compared with 37 for Fixed-16. Together, these results demonstrate that relative attention provides a signal for selecting when a robot should stop executing and observe again.

</details>

---

### [[20_Research/Papers/具身智能/Learning_What_Not_to_See_Saliency-Guided_Counterfactual_Recomposition_for_Robust_Vision-Language-Action_Policies|Learning What Not to See: Saliency-Guided Counterfactual Recomposition for Robust Vision-Language-Action Policies]]

![[assets/2612.24176_figure.jpg|800]]

- **arXiv**: [2612.24176](https://arxiv.org/abs/2612.24176)
- **PDF**: https://arxiv.org/pdf/2612.24176
- **详细分析**: [[20_Research/Papers/具身智能/Learning_What_Not_to_See_Saliency-Guided_Counterfactual_Recomposition_for_Robust_Vision-Language-Action_Policies|Learning What Not to See: Saliency-Guided Counterfactual Recomposition for Robust Vision-Language-Action Policies]]
- **作者**: Lei Zhao, Yongsheng Zhao, Ji Ge, Han Gao, Gongxin Yao, Deng Liang, Huimin Chen, Jiayin Deng, Ze'an Liu, Jingyao Tang, Xuanzhang Wen, Baoping Cheng
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.3（加权：具身智能 1.8，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《Learning What Not to See: Saliency-Guided Counterfactual Recomposition for Robust Vision-Language-Action Policies》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：StableVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) policies are fine-tuned on demonstrations recorded in tidy workspaces, yet often fail among clutter, unfamiliar surfaces and changing light. We argue that this failure is one of \emph{underspecification}: clean demonstrations say little about which visual content the action should ignore, so nothing prevents the policy from depending on it. We introduce \emph{Saliency-Guided Counterfactual Recomposition} (\method), which imposes the missing invariance through interventions chosen by the policy itself. The gradient of the action loss, a by-product of the training backward pass, noisily indicates which image regions matter for the current action; \method resamples the content of low-attribution regions from other training scenes, jointly perturbs the illumination, and requires the action to stay unchanged, without segmentation, generative models, simulators, external data or changes at inference. Trained only on clean demonstrations, \method raises clean-to-randomized success on the 50 RoboTwin~2.0 tasks from 40.0% to 61.5% for \dmz, from 48.1% to 64.0% for \pifive and from 14.1% to 25.3% for \groot with a frozen backbone, outperforming prior saliency- and overlay-based augmentation while maintaining or improving in-distribution success. On a real robot, it raises the average closed-loop success with unseen objects on the table from 41.4% to 88.0% over five task settings, while matching or improving clean success. Analyses show that attribution-guided placement outperforms random placement, and also an encoder saliency that localizes objects more accurately, and that on \pifive the gains grow with the number of frames the content can come from.

</details>

---

### [[20_Research/Papers/具身智能/Realtime-VLA_TURBO_Unlocking_Faster-than-Demonstration_Execution_Without_Retraining|Realtime-VLA TURBO: Unlocking Faster-than-Demonstration Execution Without Retraining]]

![[assets/2612.24127_figure.png|800]]

- **arXiv**: [2612.24127](https://arxiv.org/abs/2612.24127)
- **PDF**: https://arxiv.org/pdf/2612.24127
- **详细分析**: [[20_Research/Papers/具身智能/Realtime-VLA_TURBO_Unlocking_Faster-than-Demonstration_Execution_Without_Retraining|Realtime-VLA TURBO: Unlocking Faster-than-Demonstration Execution Without Retraining]]
- **作者**: Silong Zhang, Wenyi Tan, Tiancai Wang, Yucheng Zhao
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.1（加权：具身智能 1.8，机器人 0.3）
- **关联关键词**: Multimodal, RL

#### 研究背景与动机

《Realtime-VLA TURBO: Unlocking Faster-than-Demonstration Execution Without Retraining》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：OpenVLA, Realtime-VLA, TempoVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Faster inference alone does not guarantee faster task completion on real robots. We present Realtime-VLA TURBO, a systems framework that accelerates the physical execution of vision-language-action (VLA) policies without speed-specific training. Specifically, TURBO stabilizes visual observations across speeds via fixed exposure and dense sampling, adapts chunk pacing from demonstration motion statistics without altering waypoint positions or order, and tracks timed references with feedforward control. On a real-world three-pen pick-and-place task, TURBO completed all 30 trials (100% success) in 10.88 s on average, achieving a $2.67\times$ speedup over human demonstrations and a $2.43\times$ speedup over nominal-rate policy execution. Videos and additional demonstrations are available at https://dexmal.github.io/realtime-vla-turbo/.

</details>

---

### [[20_Research/Papers/具身智能/From_Visual_Priors_to_Actions_Vision-First_Language-Conditioned_Manipulation|From Visual Priors to Actions: Vision-First Language-Conditioned Manipulation]]

![[assets/2612.24082_figure.png|800]]

- **arXiv**: [2612.24082](https://arxiv.org/abs/2612.24082)
- **PDF**: https://arxiv.org/pdf/2612.24082
- **详细分析**: [[20_Research/Papers/具身智能/From_Visual_Priors_to_Actions_Vision-First_Language-Conditioned_Manipulation|From Visual Priors to Actions: Vision-First Language-Conditioned Manipulation]]
- **作者**: Zijian Song, Jinyang Xiao, Dianmo Sheng, Jiaze Li, Zhenlong Yuan, Liang Lin, Guangrun Wang
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.7（加权：具身智能 1.2，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, EmbodiedAI

#### 研究背景与动机

《From Visual Priors to Actions: Vision-First Language-Conditioned Manipulation》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：BridgeVLA, OpenVLA, SpatialVLA, TraceVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-Language-Action (VLA) models connect language instructions, visual observations, and robot actions, yet reliable manipulation still depends on representations that preserve fine-grained object structure and spatial relations. We study a vision-first language-conditioned policy in which pretrained Vision Transformers (ViTs) serve as the principal policy workspace, while language provides task-level conditioning. We instantiate this design with DINO-v3 and PE-Spatial, which provide dense correspondence and spatially structured visual features, respectively. A standard Mixture-of-Transformers mechanism lets the two visual backbones exchange information across depth, and a hierarchical action readout converts their visual representations into continuous action chunks. Without large-scale robot-action or embodied pretraining, our policy reaches 96.95\% average success on LIBERO and 68.3\% aggregate success on the complete LIBERO-Plus benchmark. On the first 12 RoboTwin tasks under single-task training, it reaches 69.25\% clean and 26.75\% randomized success. On a Franka real-robot platform, it achieves 73.64\% average success across five tasks and tested out-of-distribution scene variations, exceeding both baselines fine-tuned on the same demonstrations. These results support pretrained visual representations as a strong policy workspace for language-conditioned physical manipulation, while the remaining gap under language perturbations and broader multi-task evaluation identifies the next evidence needed for a complete robustness claim.

</details>

---

### [[20_Research/Papers/机器人/Strike_and_Release_Proximity-Guided_Transient-Contact_Control_for_Robotic_Percussion|Strike and Release: Proximity-Guided Transient-Contact Control for Robotic Percussion]]

![[assets/2612.24042_figure.png|800]]

- **arXiv**: [2612.24042](https://arxiv.org/abs/2612.24042)
- **PDF**: https://arxiv.org/pdf/2612.24042
- **详细分析**: [[20_Research/Papers/机器人/Strike_and_Release_Proximity-Guided_Transient-Contact_Control_for_Robotic_Percussion|Strike and Release: Proximity-Guided Transient-Contact Control for Robotic Percussion]]
- **作者**: Hongyi Yang, Ran Duan, Chenxi Xiao
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.6（加权：具身智能 0.3，机器人 1.3）
- **关联关键词**: Robotics

#### 研究背景与动机

《Strike and Release: Proximity-Guided Transient-Contact Control for Robotic Percussion》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；结果验证了方案可行性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robotic percussion requires precisely timed impacts followed by rapid mallet retraction to produce clear, repeatable tones. Contact-feedback strategies initiate retraction only after impact and are therefore affected by sensing and actuation delays, whereas fixed joint-position triggering is sensitive to calibration and tracking errors as well as variations in the relative geometry of the robot and instrument. To address these limitations, we propose a proximity-guided transient-contact framework that triggers retraction relative to the observed instrument surface. A wrist-mounted time-of-flight sensor monitors the final approach and generates a pre-contact event that reverses the commanded distal-joint velocity. Residual momentum completes the strike, while joint-space impedance control accommodates impact and geometric uncertainty. Minimum-jerk interpolation generates smooth transitions from the terminal configuration of one strike to the ready configuration of the next. We evaluated the framework on a Franka Research 3 robot performing five multi-note sequences comprising 1,580 commanded strikes. In the evaluated setup, the proposed method increased the aggregate strike success rate from 74.18% to 97.34% compared with a fixed joint-position-triggering baseline. Across 122 paired transitions, minimum-jerk interpolation reduced the median terminal joint-velocity root-mean-square (RMS) from 0.1553 rad/s to 0.0049 rad/s. These results demonstrate that pre-contact proximity triggering provides an effective execution primitive for repeated transient-contact percussion.

</details>

---

### [[20_Research/Papers/具身智能/NavDATA_Dynamic-Aware_Trajectory_Augmentation_from_Action-Free_RGB_Videos_for_Navigation_Learning|NavDATA: Dynamic-Aware Trajectory Augmentation from Action-Free RGB Videos for Navigation Learning]]

![[assets/2612.24029_first_page.png|800]]

- **arXiv**: [2612.24029](https://arxiv.org/abs/2612.24029)
- **PDF**: https://arxiv.org/pdf/2612.24029
- **详细分析**: [[20_Research/Papers/具身智能/NavDATA_Dynamic-Aware_Trajectory_Augmentation_from_Action-Free_RGB_Videos_for_Navigation_Learning|NavDATA: Dynamic-Aware Trajectory Augmentation from Action-Free RGB Videos for Navigation Learning]]
- **作者**: Jiayi Zeng, Hao Su, Bingran Chen, Yuehao Huang, Kai Tang, Zonghui Hua, Xiaoman Wang, Yong Liu, Jiajun Lv
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.3（加权：具身智能 0.6，机器人 0.7）
- **关联关键词**: Robotics, EmbodiedAI, RL

#### 研究背景与动机

《NavDATA: Dynamic-Aware Trajectory Augmentation from Action-Free RGB Videos for Navigation Learning》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：Real-World, Track4World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Learning to navigate in dynamic environments requires diverse scenes and interactions, which are captured at scale in the vast collections of RGB videos available on the Internet. However, the recorded camera trajectories reflect human motion that may not satisfy the target robot's kinematics, while providing only a single demonstrated path through each scene and leaving alternative navigation behaviors unexplored. We introduce NavDATA, a framework that learns a dynamic-aware navigation policy from large-scale RGB videos using diverse, kinematically feasible trajectories generated by a geometry-based planner that accounts for future obstacle motion. NavDATA reconstructs metric geometry and estimates obstacle motion from video history to build a spatiotemporal occupancy map, enabling the planner to generate trajectories for multiple goals and initial velocities while maintaining collision avoidance in dynamic scenes. The generated large and diverse set of time-indexed trajectories provides rich data for causal visual policy training, without requiring the reconstructed map or offline geometry planner at deployment. NavDATA converts 31.41 hours of RGB video spanning diverse locations, weather, lighting conditions, and pedestrian interactions into 1.376 million goal-conditioned trajectories. Evaluation in NVIDIA Isaac Sim with the Nova Carter wheeled robot and Unitree Go2 quadruped demonstrates improved trajectory safety with comparable goal progress, while zero-shot real-world experiments on an AgileX wheeled robot evaluate how effectively the trained policy anticipates pedestrian motion and navigates dynamic environments.

</details>

---

### [[20_Research/Papers/具身智能/Object-Centric_Tactile_Sensing_for_Human-to-Robot_Grasp_Interaction|Object-Centric Tactile Sensing for Human-to-Robot Grasp Interaction]]

![[assets/2612.24003_figure.jpg|800]]

- **arXiv**: [2612.24003](https://arxiv.org/abs/2612.24003)
- **PDF**: https://arxiv.org/pdf/2612.24003
- **详细分析**: [[20_Research/Papers/具身智能/Object-Centric_Tactile_Sensing_for_Human-to-Robot_Grasp_Interaction|Object-Centric Tactile Sensing for Human-to-Robot Grasp Interaction]]
- **作者**: Yatao Leng, Yitao Zhang, Jingtong Zhang, Xiyan Huang, Feiyu Zhao, Chenxi Xiao
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.7（加权：具身智能 0.6，机器人 1.1）
- **关联关键词**: Robotics, EmbodiedAI, Systems

#### 研究背景与动机

《Object-Centric Tactile Sensing for Human-to-Robot Grasp Interaction》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；设计端到端框架；使用优化建模或搜索过程。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；结果验证了方案可行性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Embedding tactile sensing into everyday objects enables the capture of rich hand-object interactions without constraining natural human motion or suffering from the occlusion limitations of vision-based systems. In this paper, we present Smart Tangible Objects (STOs), everyday artifacts instrumented with highly conformable, textile-based piezoresistive tactile skins that provide high-resolution spatiotemporal pressure maps over their surfaces. We first characterize the sensing performance of the proposed interface and then conduct a human study using five representative object geometries to investigate how object shape influences grasp strategies, finger contributions, and contact-pressure distributions. The results reveal distinct fingertip contact patterns during precision grasps and more distributed pressure profiles when palm support is involved. Building on these observations, we use the measured tactile maps as human contact priors and develop a contact-map-guided, optimization-based framework for one-shot cross-embodiment grasp retargeting. The current robot study is a simulation-validated feasibility demonstration: fingertip targets are manually selected from the tactile maps, and the results are assessed through generated Shadow Hand configurations rather than physical-robot success trials. Together, these results establish object-centric tactile sensing as a practical framework for studying natural grasping behavior and provide a clearly scoped foundation for future automated and physical transfer.

</details>

---

### [[20_Research/Papers/大模型/CROSS_2_Multi-Session_Mapping_with_Change-Robust_Relocalization|CROSS 2: Multi-Session Mapping with Change-Robust Relocalization]]

![[assets/2612.23926_figure.png|800]]

- **arXiv**: [2612.23926](https://arxiv.org/abs/2612.23926)
- **PDF**: https://arxiv.org/pdf/2612.23926
- **详细分析**: [[20_Research/Papers/大模型/CROSS_2_Multi-Session_Mapping_with_Change-Robust_Relocalization|CROSS 2: Multi-Session Mapping with Change-Robust Relocalization]]
- **作者**: Jiaming Wang, Jizhuo Chen, Zhiwei Xue, Volodymyr Shcherbyna, Linh Kästner, Harold Soh
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 大模型
- **相关性评分**: 1.6（加权：具身智能 0.6，大模型 0.1，机器人 0.9）
- **关联关键词**: LLM, Robotics, Systems

#### 研究背景与动机

《CROSS 2: Multi-Session Mapping with Change-Robust Relocalization》归入 机器人、具身智能、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；相关基准、数据或方法仍不充分；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Relocalization that is robust to changes in illumination, season and scene layout enables map reuse across sessions and rapid recovery from tracking failures, such as those caused by sensor outages or textureless environments. We present CROSS 2, a multi-session mapping system that builds on CROSS, a topological memory that maintains multiple pose hypotheses in $\mathrm{SE}(3)$ and filters them over time. CROSS 2 estimates relative poses with VGGT-X, a geometric foundation model that we fine-tune for cross-session registration and covisibility prediction, recovers the metric scale of each forward pass from onboard measurements, and verifies each registration statistically before it enters the map. The model proposes registrations where conventional feature matching fails, and temporal verification, which accepts a registration only after it is consistent with the robot's motion and the map, removes most of its confident errors in perceptually aliased environments. On ROVER, across 14 months and at night, CROSS 2 with odometry relocalizes in 95-96% of the trials, compared with 76% with feature matching in the same system, 53% for CROSS and at most 33% for other SLAM systems, and over all real datasets 94-96% of the poses it returns are correct. It also ends every mapping run with one map, whereas nearly half of the ORB-SLAM3 maps become fragmented or fail. In a real robot experiment with a quadruped that mapped 1.5 km of indoor and outdoor routes, it relocalizes in 96-99.5% of 207 trials. Project website https://jiaming.im/CROSS/

</details>

---

### [[20_Research/Papers/大模型/Cosmos-Latent-Policy_Video_Foundation_Model_is_Action_Policy_Learner_in_Latent_Space|Cosmos-Latent-Policy: Video Foundation Model is Action Policy Learner in Latent Space]]

![[assets/2612.23913_first_page.png|800]]

- **arXiv**: [2612.23913](https://arxiv.org/abs/2612.23913)
- **PDF**: https://arxiv.org/pdf/2612.23913
- **详细分析**: [[20_Research/Papers/大模型/Cosmos-Latent-Policy_Video_Foundation_Model_is_Action_Policy_Learner_in_Latent_Space|Cosmos-Latent-Policy: Video Foundation Model is Action Policy Learner in Latent Space]]
- **作者**: Ziyu Shan, Xiao Ma, Gaoyuan Wu, Dikai Liu, Yatian Pang, Lu Shi, Daquan Zhou, Ruihua Zhang, Duomin Wang, Ming-Yu Liu, Ziwei Wang
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 大模型, 具身智能, 世界模型
- **相关性评分**: 1.5（加权：具身智能 0.3，大模型 0.3，世界模型 0.2，机器人 0.7）
- **关联关键词**: LLM, Multimodal, Robotics

#### 研究背景与动机

《Cosmos-Latent-Policy: Video Foundation Model is Action Policy Learner in Latent Space》归入 机器人、大模型、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、大模型、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；关注鲁棒性或泛化表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

World-action models (WAMs) couple future forecasting with robotic control, but their reliance on large video generators makes training costly and slows inference with iterative future synthesis. Our key insight is that the latent states that condition the generator of a video world model carry the motion priors it needs from the prompt, so a policy can exploit these states without generating videos. We therefore present Cosmos-Latent-Policy, an efficient two-stage framework that trains a lightweight latent gateway through the generator of the world model and learns to act through it, saving training resources while remaining competitive with WAMs. First, learnable queries with only about 1M parameters form the sole conditioning interface between the frozen vision-language reasoner and video generator of Cosmos3-Nano. Trained with the generator's native denoising objective on curated web, egocentric, and robot videos, this gateway matches the original model in video quality and caption following. Second, a lightweight action expert reads task semantics from the query states and spatial details from the visual states without attending to the text, and is midtrained across embodiments with action supervision alone. As a result, Cosmos-Latent-Policy is the most robust to perturbed robot initial states on LIBERO-Plus (88.1%), surpasses all compared WAMs on SimplerEnv, and is on par with the best on LIBERO (99.1%) and RoboTwin 2.0 (90.8%). It also outperforms its 16B base WAM with 9B parameters, 2.7x/1.9x fewer post-training FLOPs/GPU-hours at matched SimplerEnv success, and up to 5x lower action-chunk latency. On five real-world tasks, it reaches 81.0% average success versus 54.5% for the best baseline.

</details>

---

### [[20_Research/Papers/具身智能/SIFT-VLA_Attention-Map-Free_Relevance-Diversity_Pruning_for_FlashAttention-Compatible_Vision-Language-Action_Inference|SIFT-VLA: Attention-Map-Free Relevance-Diversity Pruning for FlashAttention-Compatible Vision-Language-Action Inference]]

![[assets/2612.23894_figure.png|800]]

- **arXiv**: [2612.23894](https://arxiv.org/abs/2612.23894)
- **PDF**: https://arxiv.org/pdf/2612.23894
- **详细分析**: [[20_Research/Papers/具身智能/SIFT-VLA_Attention-Map-Free_Relevance-Diversity_Pruning_for_FlashAttention-Compatible_Vision-Language-Action_Inference|SIFT-VLA: Attention-Map-Free Relevance-Diversity Pruning for FlashAttention-Compatible Vision-Language-Action Inference]]
- **作者**: Woo-Jin Wang, Eun-Sol Park, Seong-Jun Kim, Su-Min Kim, Yong-Goo Shin
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 3.0（加权：具身智能 2.7，机器人 0.3）
- **关联关键词**: Multimodal, Robotics

#### 研究背景与动机

《SIFT-VLA: Attention-Map-Free Relevance-Diversity Pruning for FlashAttention-Compatible Vision-Language-Action Inference》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；在目标指标上带来改进；达到作者报告的目标性能。 可见文本中出现的评测对象/数据集包括：EfficientVLA, FlashVLA, OpenVLA, SIFT-VLA, SpecPrune-VLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) models incur substantial inference cost from repeatedly processing dense visual-token sequences during closed-loop control. Visual-token pruning reduces this burden by removing redundant tokens before subsequent processing, yet many task-aware methods rely on explicit attention maps to determine which tokens should be retained. Accessing these maps can require their materialization during inference, limiting compatibility with implementations such as FlashAttention. This tension motivates task-aware token selection that does not depend on explicit attention-map extraction. To this end, we propose SIFT-VLA, a training-free visual-token pruning framework that operates directly on hidden representations. SIFT-VLA measures instruction relevance through visual--language hidden-state similarity and complements it with subset-dependent feature diversity to preserve task-relevant and complementary visual evidence. Their relative influence is adjusted according to the current selection state, avoiding a manually tuned relevance-diversity trade-off. This attention-map-free method preserves compatibility with FlashAttention execution. Experiments across multiple VLA architectures and simulation benchmarks demonstrate that SIFT-VLA maintains strong manipulation performance under aggressive token reduction and outperforms competing pruning methods. Latency measurements accounting for Transformer computation, token-pruning overhead, and generation-loop overhead further demonstrate that combining SIFT-VLA with FlashAttention yields additional inference speedups. Code is available at https://github.com/KU-AIVS/SIFT-VLA.

</details>

---

### [[20_Research/Papers/具身智能/CR-Grasp_Dexterous_Grasp_Optimization_via_Differentiable_Contact_Refinement|CR-Grasp: Dexterous Grasp Optimization via Differentiable Contact Refinement]]

![[assets/2612.23841_figure.png|800]]

- **arXiv**: [2612.23841](https://arxiv.org/abs/2612.23841)
- **PDF**: https://arxiv.org/pdf/2612.23841
- **详细分析**: [[20_Research/Papers/具身智能/CR-Grasp_Dexterous_Grasp_Optimization_via_Differentiable_Contact_Refinement|CR-Grasp: Dexterous Grasp Optimization via Differentiable Contact Refinement]]
- **作者**: Xiangyu Zhang, Zhiyuan Wu, Aiguo Song, Yongqiang Zhao, Xuyang Zhang, Emmanouil Spyrakos-Papastavridis, Jiankang Deng, Shan Luo
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 2.3（加权：具身智能 1.8，机器人 0.5）
- **关联关键词**: Robotics, EmbodiedAI, Systems

#### 研究背景与动机

《CR-Grasp: Dexterous Grasp Optimization via Differentiable Contact Refinement》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Recent dexterous grasp planners can predict diverse grasp poses from visual observations. However, perception errors or object motion can lead to a mismatch between planned grasps and actual hand-object contacts. Existing refinement methods use contact feedback during execution, but they regulate finger closure or contact forces without optimizing the grasp pose, require retraining for different hands and sensor layouts, or are limited to predefined contact features or two-finger grasps. To address these limitations, we propose CR-Grasp, a training-free dexterous grasp optimization framework that refines grasp poses using contact feedback during execution. By fixing the binary contact readings within each refinement iteration, CR-Grasp obtains a differentiable contact-based objective through forward kinematics and optimizes the wrist pose and finger joint angles toward force closure. A closed-loop grasping system then executes the optimized grasp and repeats the optimization with updated contacts. Real-robot experiments show that CR-Grasp improves the average success rate over open-loop execution by 34.7 to 39.3 percentage points across three grasp planners, compared with at most 9.3 for a force-regulation baseline with the same sensing. Without retuning, it raises the average success rate on a second dexterous hand from 55.7% to 90.0%, paving the way for reliable dexterous grasping with binary contact sensing.

</details>

---

### [[20_Research/Papers/具身智能/Worlds_Teach,_Actions_Execute_Decoupled_World-to-Action_Distillation_for_Robot_Manipulation|Worlds Teach, Actions Execute: Decoupled World-to-Action Distillation for Robot Manipulation]]

![[assets/2612.23828_figure.png|800]]

- **arXiv**: [2612.23828](https://arxiv.org/abs/2612.23828)
- **PDF**: https://arxiv.org/pdf/2612.23828
- **详细分析**: [[20_Research/Papers/具身智能/Worlds_Teach,_Actions_Execute_Decoupled_World-to-Action_Distillation_for_Robot_Manipulation|Worlds Teach, Actions Execute: Decoupled World-to-Action Distillation for Robot Manipulation]]
- **作者**: Yajie Li, Bozhou Zhang, Chun Gu, Xiaofei Wei, Nan Song, Xiatian Zhu, Li Zhang
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 世界模型
- **相关性评分**: 2.5（加权：具身智能 1.2，世界模型 0.2，机器人 1.1）
- **关联关键词**: Robotics, WorldModel, ComputerVision

#### 研究背景与动机

《Worlds Teach, Actions Execute: Decoupled World-to-Action Distillation for Robot Manipulation》归入 具身智能、机器人、世界模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；设计端到端框架；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：OpenVLA, Real-World, UniVLA, WorldVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

World action models improve robot control by learning to predict future scenes alongside robot actions. However, running a large video model during control is costly. Recent methods reduce or skip video generation, but still need to run the video backbone at deployment. We introduce DAWN (Decoupled Action from World kNowledge), which uses a world model only as a training-time teacher and deploys a standalone action model. However, the teacher's future-scene features encode both object and gripper motion and visual appearance, such as background textures. Direct feature matching can therefore divert the action model's capacity toward visual details irrelevant to control. We address this by introducing an auxiliary image-generation branch to model appearance. During training, this branch and the action model jointly reconstruct the teacher's future-scene features, encouraging the action model to focus on changes relevant to manipulation. After training, both the world model and the auxiliary branch are dropped; the action model predicts actions directly from current observations and language instructions. Experiments on LIBERO, LIBERO-Plus, RoboTwin 2.0, and six real-world tasks demonstrate competitive manipulation performance. In our RTX 4090 comparison, DAWN reduces the reported inference latency from 148.5 to 79.6 ms (a 46.4% reduction) in comparison to a variant that always runs the world model, while achieving similar benchmark success rates.

</details>

---

### [[20_Research/Papers/具身智能/Learning_to_Walk_from_CAD_PPO-Based_Locomotion_Control_for_the_PaiByTwo_Biped|Learning to Walk from CAD: PPO-Based Locomotion Control for the PaiByTwo Biped]]

![[assets/2612.23809_figure.png|800]]

- **arXiv**: [2612.23809](https://arxiv.org/abs/2612.23809)
- **PDF**: https://arxiv.org/pdf/2612.23809
- **详细分析**: [[20_Research/Papers/具身智能/Learning_to_Walk_from_CAD_PPO-Based_Locomotion_Control_for_the_PaiByTwo_Biped|Learning to Walk from CAD: PPO-Based Locomotion Control for the PaiByTwo Biped]]
- **作者**: Dr Gaurav Bhardwaj
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 强化学习
- **相关性评分**: 1.9（加权：具身智能 1.2，强化学习 0.2，机器人 0.5）
- **关联关键词**: Robotics, RL, Systems

#### 研究背景与动机

《Learning to Walk from CAD: PPO-Based Locomotion Control for the PaiByTwo Biped》归入 具身智能、机器人、强化学习 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；鲁棒性和泛化能力是核心问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；使用 Transformer/基础模型结构；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现；关注鲁棒性或泛化表现。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

We present a pipeline that turns a mechanical CAD assembly of a 1.32m bipedal robot directly into a learned walking controller. The single-file STL of the PaiByTwo biped is segmented into rigid links, and the servo pivot axes are located from the U-bracket geometry. The result is a MuJoCo model with five actuated joints per leg: hip yaw, hip pitch, knee, ankle pitch and ankle roll. A velocity-commandconditioned walking policy is then trained with Proximal Policy Optimization (PPO) in MuJoCo MJX, which simulates 8192 robots in parallel on one NVIDIA H100 GPU. The policy runs at 50 Hz and outputs joint position targets around a crouched nominal stance; these are tracked by simulated servo PD loops at 250 Hz. Its reward combines exponential velocity tracking, a phase-locked alternating foot-contact term driven by a 0.7 s gait clock, a foot air-time term and posture, effort and smoothness penalties. Training for 150M environment steps took 10.4 min at about 370 000 steps per second. In simulation the policy walks at 0.41 m/s against a 0.4 m/s command (RMS speed error 0.025 m/s) with a 0.70 s stride and 12% double support, using at most 23Nm of joint torque. It follows a mixed course of forward, turning, lateral and backward commands, and stays upright through three 0.5 m/s pushes, recovering commanded speed within 0.8 s after a sagittal push and 1.4 s after a leftward push. The trained network is exported to a dependency-free NumPy implementation, numerically identical to the training graph, for deployment on an NVIDIA Jetson Orin.

</details>

---

### [[20_Research/Papers/强化学习/SurgForge_A_Multi-Physics_Simulation_and_Synthetic_Data_Platform_for_Surgical_Robot_Learning|SurgForge: A Multi-Physics Simulation and Synthetic Data Platform for Surgical Robot Learning]]

![[assets/2612.23756_figure.jpg|800]]

- **arXiv**: [2612.23756](https://arxiv.org/abs/2612.23756)
- **PDF**: https://arxiv.org/pdf/2612.23756
- **详细分析**: [[20_Research/Papers/强化学习/SurgForge_A_Multi-Physics_Simulation_and_Synthetic_Data_Platform_for_Surgical_Robot_Learning|SurgForge: A Multi-Physics Simulation and Synthetic Data Platform for Surgical Robot Learning]]
- **作者**: Yunxi Tang, Shutao Zhang, Zixing Jiang, Yiguo Fan, Patrick Chau, Lin Zhang, Kwok Wai Samuel Au, Xiangyu Chu
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能, 强化学习
- **相关性评分**: 2.3（加权：具身智能 0.6，强化学习 0.2，机器人 1.5）
- **关联关键词**: Robotics, RL, Systems

#### 研究背景与动机

《SurgForge: A Multi-Physics Simulation and Synthetic Data Platform for Surgical Robot Learning》归入 机器人、具身智能、强化学习 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：IsaacGym, LapGym, Real-World, SplatSim, SurgVLA-Bench。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Autonomous surgical robotics has made signifi- cant progress in both ex vivo and in vivo settings. However, real-world surgical interaction data, particularly synchronized robot states, actions, and visual observations, remain scarce. Simulation is therefore essential for scalable data generation, policy development, and systematic evaluation. Yet, existing platforms are often tied to specific physics solvers or ren- derings, limiting their extensibility across robotic systems and learning workflows. To address these challenges, we present SurgForge, a GPU-accelerated simulation platform for surgical robot learning that integrates simulation and synthetic-data generation within an extensible infrastructure built on the Newton physics engine. Unlike task-specific surgical simulators, SurgForge provides a unified platform that integrates multiple physics solvers to support diverse surgical robotic systems and deformable tissue models. SurgForge supports both interactive simulation and large-scale parallel rollouts, while decoupling visual rendering from physics to enable diverse, annotated datasets to be generated from reusable interaction trajectories. SurgForge currently provides over 20 tasks, primarily developed for the commercial Sentire Surgical System (C1000) developed by Cornerstone Robotics (CSR), with additional support for the open-source da Vinci Research Kit (dVRK). Together, these capabilities provide a common foundation for simulation, data generation, and policy development. Experiments demon- strate support for reinforcement learning, imitation learning, and agentic research like code-as-polices, alongside sim-to-real transfer of visuomotor policies.

</details>

---

### [[20_Research/Papers/具身智能/TrustLoco_Robust_Quadrupedal_Parkour_via_Trust-Aware_Vision-Proprioception_Fusion|TrustLoco: Robust Quadrupedal Parkour via Trust-Aware Vision-Proprioception Fusion]]

![[assets/2612.23745_figure.png|800]]

- **arXiv**: [2612.23745](https://arxiv.org/abs/2612.23745)
- **PDF**: https://arxiv.org/pdf/2612.23745
- **详细分析**: [[20_Research/Papers/具身智能/TrustLoco_Robust_Quadrupedal_Parkour_via_Trust-Aware_Vision-Proprioception_Fusion|TrustLoco: Robust Quadrupedal Parkour via Trust-Aware Vision-Proprioception Fusion]]
- **作者**: Shengqian Chen, Zijie Zhao, Jifan Liu, Xiaoxu Wang, En Wang, Zhonghong Ye, Yuanheng Zhu, Dongbin Zhao, Guoxiong Wu, Chenfei Wang, Yifei Zhan
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 1.6（加权：具身智能 0.9，机器人 0.7）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《TrustLoco: Robust Quadrupedal Parkour via Trust-Aware Vision-Proprioception Fusion》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：RENet, Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Robust locomotion in challenging terrain requires proprioceptive feedback to track body motion and contact states during execution, together with visual perception, such as depth, to anticipate upcoming geometry before contact. However, sensor noise, physical occlusion, and illumination-induced artifacts in real-world deployment can locally corrupt depth observations, thereby degrading locomotion performance and even causing unrecoverable failure states. To address this challenge, we propose TrustLoco, a unified locomotion policy that uses trust-aware vision--proprioception fusion to remain robust under visual degradation. The Trust-Conditioned Fusion (TCF) module fuses proprioceptive observations with trusted visual observations within a unified actor policy, while the Visual Trust Estimator (VTE) module identifies and masks unreliable regions in the visual input. A student-centric training scheme progressively transfers the unified policy from privileged geometric guidance to its deployable student interface within a single reinforcement-learning process. We deploy the learned policy on a wheeled quadruped robot and test it in both laboratory and outdoor environments. Across visual degradation levels, TrustLoco enables robust locomotion for climbing (0.8 m, twice the standing height), leaping (0.9 m, twice the body length), and traversing heterogeneous real world terrain. Together, these results demonstrate the potential of TrustLoco as a practical solution for robust locomotion under visual degradation in challenging outdoor environments.

</details>

---

### [[20_Research/Papers/机器人/Physics_Dogma_Fast_and_High-Fidelity_Multiphysics_Simulation_for_Robotic_Applications|Physics Dogma: Fast and High-Fidelity Multiphysics Simulation for Robotic Applications]]

![[assets/2612.23728_figure.png|800]]

- **arXiv**: [2612.23728](https://arxiv.org/abs/2612.23728)
- **PDF**: https://arxiv.org/pdf/2612.23728
- **详细分析**: [[20_Research/Papers/机器人/Physics_Dogma_Fast_and_High-Fidelity_Multiphysics_Simulation_for_Robotic_Applications|Physics Dogma: Fast and High-Fidelity Multiphysics Simulation for Robotic Applications]]
- **作者**: Jinu Jeong, Mingyo Seo
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.6（加权：具身智能 0.3，机器人 1.3）
- **关联关键词**: Agent, Robotics

#### 研究背景与动机

《Physics Dogma: Fast and High-Fidelity Multiphysics Simulation for Robotic Applications》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；现有方法存在能力或适用范围限制。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Real-to-Sim, SoftGym。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

We developed a multiphysics simulation framework for robotic applications spanning design, evaluation, planning, and learning. Simulation enables these activities when physical experiments or representative data are unavailable, but these applications require accurate predictions of interaction dynamics. Computational approximations can distort material responses and interaction forces, while detailed physical models remain costly. We present Physics Dogma, a physics engine that couples deformable robots with different objects and environments. The framework supports deformable solids, shells, liquids, granular media, and environmental loads. Reduced-order models, parallel computation on graphics processors, and contact-triggered solves reduce computational cost, while differentiable simulation fits physical parameters to measurements. Physics simulation ran faster than real time on average in 14 of 16 representative task types on a single workstation, excluding rendering. We evaluated the framework in Franka Emika Panda robot scenarios and validated its physical responses through four experimental comparisons and four theoretical benchmarks.

</details>

---

### [[20_Research/Papers/具身智能/EnvDex_Learning_Dexterous_Manipulation_with_Environmental_Contacts_from_One_Object_Trajectory_and_Scene_Geometry|EnvDex: Learning Dexterous Manipulation with Environmental Contacts from One Object Trajectory and Scene Geometry]]

![[assets/2612.23722_figure.png|800]]

- **arXiv**: [2612.23722](https://arxiv.org/abs/2612.23722)
- **PDF**: https://arxiv.org/pdf/2612.23722
- **详细分析**: [[20_Research/Papers/具身智能/EnvDex_Learning_Dexterous_Manipulation_with_Environmental_Contacts_from_One_Object_Trajectory_and_Scene_Geometry|EnvDex: Learning Dexterous Manipulation with Environmental Contacts from One Object Trajectory and Scene Geometry]]
- **作者**: Yicheng Ma, Xidan Zhang, Hongze Ke, Muyang Shi, Yiyang Liu, Huixu Dong
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 强化学习
- **相关性评分**: 2.7（加权：具身智能 1.8，强化学习 0.2，机器人 0.7）
- **关联关键词**: Robotics, EmbodiedAI, RL

#### 研究背景与动机

《EnvDex: Learning Dexterous Manipulation with Environmental Contacts from One Object Trajectory and Scene Geometry》归入 具身智能、机器人、强化学习 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：给出系统化方法或工具；设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：Real-World。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Objects that are difficult to grasp directly often require sliding or pivoting against the environment before grasping. Learning such multi-stage behaviors is challenging, as changing contacts demand coordinated finger and wrist motions that are difficult to demonstrate or discover through reinforcement learning (RL) exploration. Object-pose trajectories provide compact task guidance but leave the required hand contacts unspecified. We present EnvDex, which learns dexterous manipulation with environmental contacts from a single object-pose trajectory and reconstructed scene geometry per task, without task-specific robot demonstrations as input. Our contact reset-state generator synthesizes grasp configurations and searches backward through preceding nonprehensile frames, combining mode-conditioned mechanical screening, inverse kinematics, and collision checks to construct temporally compatible reset states across Slide, Pivot, and Grasp modes. Using these reset states, Local Transition RL trains a shared goal-conditioned teacher on local object-motion transitions with adaptive resets and successful rollout-state propagation. Whole-Task RL then refines the policy for continuous whole-task execution. We distill successful teacher rollouts into point-cloud visuomotor policies for real-world deployment. Across five tasks, EnvDex achieves over 99% whole-task success with RL on two simulated robotic platforms and 35-70% success with distilled visuomotor policies on real-world UR5e-LEAP.

</details>

---

### [[20_Research/Papers/机器人/PRED_Proprioception-Aware_Event-Stream_Decomposition_for_Independently_Moving_Objects_Segmentation_and_Forecasting_on_Humanoids|PRED: Proprioception-Aware Event-Stream Decomposition for Independently Moving Objects Segmentation and Forecasting on Humanoids]]

![[assets/2612.23708_figure.png|800]]

- **arXiv**: [2612.23708](https://arxiv.org/abs/2612.23708)
- **PDF**: https://arxiv.org/pdf/2612.23708
- **详细分析**: [[20_Research/Papers/机器人/PRED_Proprioception-Aware_Event-Stream_Decomposition_for_Independently_Moving_Objects_Segmentation_and_Forecasting_on_Humanoids|PRED: Proprioception-Aware Event-Stream Decomposition for Independently Moving Objects Segmentation and Forecasting on Humanoids]]
- **作者**: Guanxiang Jing, Zhiling Chen, Jingzhan Ge, Ruimin Chen, Mohsen Imani, Farhad Imani
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.3（加权：具身智能 0.6，机器人 0.7）
- **关联关键词**: Robotics, ComputerVision, Systems

#### 研究背景与动机

《PRED: Proprioception-Aware Event-Stream Decomposition for Independently Moving Objects Segmentation and Forecasting on Humanoids》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：该工作聚焦 Robotics 方向中的具体问题。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：EVDodgeNet。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

As humanoids begin working among people, they must detect and anticipate whatever moves around them, and event cameras offer the microsecond resolution to do so. Yet when a humanoid walks, most events come from its own motion. Event-only methods must infer this motion from the very events they segment and cannot foresee how it will continue. The robot, however, already measures this motion with joint and inertial sensors and issues the commands that will move it next. We present Proprioception-Aware Event-Stream Decomposition (PRED), which lets this proprioception explain the events the robot causes and learns only the rest. From these measurements, PRED renders ego-motion flow, a body mask, and motion-compensated events, then segments background, robot body, and independently moving objects (IMOs). It forecasts the masks up to 100 ms ahead by adding a bounded learned residual to the displacement induced by the robot's predicted motion. On two simulated humanoids, PRED improves object recall by 3.5 to 5.6 points over the same network without proprioception, in both segmentation and 100 ms forecasts. On a physical humanoid, without fine-tuning, proprioception cuts false IMO detections during walking sixfold, from 4.2% to 0.7% of pixels. Code and benchmark will be released.

</details>

---

### [[20_Research/Papers/具身智能/$Σ_0$_From_Human_Interaction_and_Motion_to_Humanoid_Loco-Manipulation|$Σ_0$: From Human Interaction and Motion to Humanoid Loco-Manipulation]]

![[assets/2612.23701_figure.png|800]]

- **arXiv**: [2612.23701](https://arxiv.org/abs/2612.23701)
- **PDF**: https://arxiv.org/pdf/2612.23701
- **详细分析**: [[20_Research/Papers/具身智能/$Σ_0$_From_Human_Interaction_and_Motion_to_Humanoid_Loco-Manipulation|$Σ_0$: From Human Interaction and Motion to Humanoid Loco-Manipulation]]
- **作者**: Zerong Guan, Xuhua Song, Duo Liu, Erxin Guo, Jiaxu Kang, Feifan Wen, Shuo Yang, Weili Guan
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人
- **相关性评分**: 3.1（加权：具身智能 1.8，机器人 1.3）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《$Σ_0$: From Human Interaction and Motion to Humanoid Loco-Manipulation》归入 具身智能、机器人 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；现有方法存在能力或适用范围限制；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；给出系统化方法或工具；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本中出现的评测对象/数据集包括：Real-World, WholeBodyVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Humanoid loco-manipulation requires a robot to preserve a hand-object interaction while adapting its whole-body motion across varying initial states. Collecting synchronized whole-body teleoperation demonstrations is costly, yet egocentric videos offer scalable supervision at different action granularities: fine-grained wrist and fingertip trajectories capture object interaction, whereas sparse skeletal motion describes whole-body coordination. This supervision-execution asymmetry motivates learning the two priors separately and coupling them during robot control. We present $Σ_0$, a vision-language-action framework that learns an interaction prior through hand-action prediction and a coordination prior by jointly reconstructing observed skeletal motion and forecasting its future evolution. During robot-supervised post-training, the policy integrates both priors through proprioception-conditioned serial cross-attention, directly predicting robot-native body and hand actions without retargeting human pretraining trajectories. Across six SIMPLE tasks, $Σ_0$ achieves 92.8% success, surpassing the strongest baseline by 8.1 percentage points. With matched UnifoLM robot post-training, $Σ_0$ achieves 83.3% success using 10 task-specific demonstrations per task, versus 75.0% for the variant without human-prior pretraining using 100. These results support data-efficient humanoid control from complementary human priors.

</details>

---

### [[20_Research/Papers/强化学习/SCALPEL_a_SCoped_Action-Level_Patching_and_Evaluation_Loop_for_Robot_Code_Policies|SCALPEL: a SCoped Action-Level Patching and Evaluation Loop for Robot Code Policies]]

![[assets/2612.23648_figure.png|800]]

- **arXiv**: [2612.23648](https://arxiv.org/abs/2612.23648)
- **PDF**: https://arxiv.org/pdf/2612.23648
- **详细分析**: [[20_Research/Papers/强化学习/SCALPEL_a_SCoped_Action-Level_Patching_and_Evaluation_Loop_for_Robot_Code_Policies|SCALPEL: a SCoped Action-Level Patching and Evaluation Loop for Robot Code Policies]]
- **作者**: Yihua Ren, Zhuoyuan Yu, Jinghan Tan, Yuhang Zhang, Jianfei Yang, Lejia Sun
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.4（加权：具身智能 0.3，机器人 1.1）
- **关联关键词**: Robotics, RL

#### 研究背景与动机

《SCALPEL: a SCoped Action-Level Patching and Evaluation Loop for Robot Code Policies》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；给出系统化方法或工具；引入智能体式建模或搜索。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本中出现的评测对象/数据集包括：AtomicVLA, CaP-RL, CoT-VLA, LifelongVLA, OpenVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

A robot policy is never finished at deployment. Every failure needs a fix, and every fix must be shown not to break what already worked. On physical robots, each check takes robot time, so verification can cost more than the repair itself. Code policies should make repairs local, since behavior is built from editable action functions. Whole-program refinement loses this advantage. In our simulated experiments on LIBERO, 73.3% of revisions modify functions other than the one that failed, and 46.7% break a previously passing case. Verification takes 73.1% of refinement time. We argue that the scope of verification should match the scope of the change. We present SCALPEL, a SCoped Action-Level Patching and Evaluation Loop. SCALPEL repairs only the responsible action and limits the patch to explicit physical applicability conditions. It then tests only the modified action and checks its output against the entry conditions of the next action. These tests cover the current failure and a risk-guided third of past successes, and all model weights stay frozen. We apply SCALPEL to three code-policy refinement systems on the LIBERO, LIBERO-PRO, and RoboDojo simulated benchmarks. It reduces average iteration time in all nine settings, by 12.0-58.1%, and raises task success in eight of them, by up to 9.3 percentage points. For COAP on LIBERO, iteration time falls from 289.0 to 121.2 min, a 58.1% relative reduction. Matching the scope of verification to the scope of the change thus cuts the cost of updating code policies without retraining any model.

</details>

---

### [[20_Research/Papers/强化学习/Super_Visual_Mimic_Learning_Perceptive_Humanoid_Control_in_Hours|Super Visual Mimic: Learning Perceptive Humanoid Control in Hours]]

![[assets/2612.23596_figure.png|800]]

- **arXiv**: [2612.23596](https://arxiv.org/abs/2612.23596)
- **PDF**: https://arxiv.org/pdf/2612.23596
- **详细分析**: [[20_Research/Papers/强化学习/Super_Visual_Mimic_Learning_Perceptive_Humanoid_Control_in_Hours|Super Visual Mimic: Learning Perceptive Humanoid Control in Hours]]
- **作者**: Yilang Liu, Haoxiang You, Xihang Yu, Eric Yang Yu, Yandong Ji, Songyuan Zhang, Chuchu Fan, Ian Abraham
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 世界模型
- **相关性评分**: 2.8（加权：具身智能 1.5，世界模型 0.2，机器人 1.1）
- **关联关键词**: RL, WorldModel, ComputerVision

#### 研究背景与动机

《Super Visual Mimic: Learning Perceptive Humanoid Control in Hours》归入 具身智能、机器人、世界模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：引入数据集或数据收集流程；设计端到端框架；围绕策略学习或控制策略展开。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、世界模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：相对已有方法取得更好表现；达到作者报告的目标性能；实验或分析展示了方法有效性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

While recent model-based methods have made learning humanoid whole-body control highly efficient, learning generalist \textit{perceptive} controllers remains computationally expensive and typically relies on multi-stage training pipelines. We introduce Super Visual Mimic, an efficient model-based learning framework that trains image-conditioned humanoid controllers over challenging terrains in a single stage. Our approach learns a terrain-aware differentiable world model and jointly optimizes a privileged motion tracker and a visual policy with a shared motor decoder. On challenging parkour tasks, our method requires less than 2 GPU-hours to outperform the PHP baseline trained for 41 GPU-hours. With 7 hours of training on a single GPU, Super Visual Mimic learns a generalist perceptive controller capable of executing a diverse repertoire of highly dynamic whole-body motions. The learned policy generalizes to unseen terrains, autonomously selects and composes motor skills without a separate motion generator, and transfers zero-shot across multiple physics simulators.

</details>

---

### [[20_Research/Papers/具身智能/GazeSafe_A_Multi-Arm_Simulation_Benchmark_for_Gaze-Guided_Heavy-Load_Assistance|GazeSafe: A Multi-Arm Simulation Benchmark for Gaze-Guided Heavy-Load Assistance]]

![[assets/2612.23479_figure.png|800]]

- **arXiv**: [2612.23479](https://arxiv.org/abs/2612.23479)
- **PDF**: https://arxiv.org/pdf/2612.23479
- **详细分析**: [[20_Research/Papers/具身智能/GazeSafe_A_Multi-Arm_Simulation_Benchmark_for_Gaze-Guided_Heavy-Load_Assistance|GazeSafe: A Multi-Arm Simulation Benchmark for Gaze-Guided Heavy-Load Assistance]]
- **作者**: Trong-Thang Pham, Phu Loc Nguyen, Hao Vo, Ngo Xuan Cuong, Anh Nguyen, Hien Van Nguyen, Ngan Le
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 强化学习
- **相关性评分**: 1.3（加权：具身智能 0.6，强化学习 0.2，机器人 0.5）
- **关联关键词**: Multimodal, Robotics, RL

#### 研究背景与动机

《GazeSafe: A Multi-Arm Simulation Benchmark for Gaze-Guided Heavy-Load Assistance》归入 具身智能、机器人、强化学习 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：任务本身具有较高难度；系统成本或推理开销是关键约束；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；使用 Transformer/基础模型结构。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、强化学习 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：在目标指标上带来改进；实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：HandoverSim, MA-VLA, MemoryVLA, OpenVLA, RLBench, SimpleVLA-RL。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Helping a person hold a heavy load changes standard robot safety. Unlike tabletop tasks where idling is safe, pausing under a suspended battery tray or engine shield drops the part onto the human worker, while early motion pinches hands. Because people look at a fastener before reaching, wearable eye gaze signals when to brace and which arms must wait. We introduce GazeSafe, a physics-based benchmark for gaze-guided multi-arm safety across seven industrial workspaces (two to four arms, 5 to 34 kilogram loads) with 7,000 training demonstrations, 700 unseen trials, perturbations, and camera controls. Across eleven learned policies, wearable eye gaze improves Safe Success on every policy with little speed cost, while fixed head cameras match gaze-free baselines and task-only Success Rate misses many safety failures. Even with 1,000 demonstrations, multi-stage Safe Success stays low, larger vision-language-action models and online reinforcement learning trail top action-chunking and multi-arm policies, three- and four-arm scaling fails from lost load support and wrong arm choice, and most policies remain too slow for real-time closed-loop control.

</details>

---

### [[20_Research/Papers/具身智能/SlicerCR_Open-Source_Continuum_Robot_Visualization_and_Control_Architecture_in_3D_Slicer|SlicerCR: Open-Source Continuum Robot Visualization and Control Architecture in 3D Slicer]]

![[assets/2612.23281_figure.png|800]]

- **arXiv**: [2612.23281](https://arxiv.org/abs/2612.23281)
- **PDF**: https://arxiv.org/pdf/2612.23281
- **详细分析**: [[20_Research/Papers/具身智能/SlicerCR_Open-Source_Continuum_Robot_Visualization_and_Control_Architecture_in_3D_Slicer|SlicerCR: Open-Source Continuum Robot Visualization and Control Architecture in 3D Slicer]]
- **作者**: Letian Ai, Chang Zhou, Yifan Wang, Samuel Wilcox, Aravindan Kolandaivelu, Junichi Tokuda, Yue Chen
- **cs 子类**: cs.RO
- **归属领域**: 机器人
- **相关领域**: 机器人, 具身智能
- **相关性评分**: 1.6（加权：具身智能 0.3，机器人 1.3）
- **关联关键词**: Robotics, EmbodiedAI, ComputerVision

#### 研究背景与动机

《SlicerCR: Open-Source Continuum Robot Visualization and Control Architecture in 3D Slicer》归入 机器人、具身智能 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法存在能力或适用范围限制；相关基准、数据或方法仍不充分；实时应用对效率提出要求。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：提出新的模型、框架或算法；设计端到端框架。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 机器人、具身智能 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Continuum robots have demonstrated remarkable potential in minimally invasive surgery owing to their slender structures, mechanical compliance, and high dexterity. However, there is a lack of a framework that seamlessly integrates continuum robot visualization, control, and image guidance for efficient operations. This paper presents Slicer Continuum Robot (SlicerCR), an open-source architecture built on 3D Slicer for real-time continuum robot visualization by extending conventional Unified Robot Description Format (URDF) concept. The framework also supports dedicated communication for robot control as well as integration of sensor feedback via TCP/IP, UDP, and serial protocols. The robot shape was computed and updated in the 3D Slicer scene at real-time rates of 37--92 Hz. Application directed functionality of SlicerCR was validated by three representative use cases: 1) a continuum-robot-assisted 3D reconstruction, 2) a catheter training simulator, and 3) a robotic catheter navigation framework. SlicerCR creates a unified, modular, and cross-platform visualization and control foundation for developing image-guided continuum robot applications. The seamless integration of visualization and control has strong potential to accelerate development and facilitate rapid translational research in continuum robots. The source code is available at https://github.com/BM2Lab/SlicerCR.

</details>

---

### [[20_Research/Papers/大模型/Human,_Meta-Human,_Humanoid_One_Small_Step_Toward_Scaling_Whole-Body_Dexterous_Humanoid_Data_from_Third-Person_Videos|Human, Meta-Human, Humanoid: One Small Step Toward Scaling Whole-Body Dexterous Humanoid Data from Third-Person Videos]]

![[assets/2612.23185_figure.png|800]]

- **arXiv**: [2612.23185](https://arxiv.org/abs/2612.23185)
- **PDF**: https://arxiv.org/pdf/2612.23185
- **详细分析**: [[20_Research/Papers/大模型/Human,_Meta-Human,_Humanoid_One_Small_Step_Toward_Scaling_Whole-Body_Dexterous_Humanoid_Data_from_Third-Person_Videos|Human, Meta-Human, Humanoid: One Small Step Toward Scaling Whole-Body Dexterous Humanoid Data from Third-Person Videos]]
- **作者**: Weijie Shen, Yitian Liu, Zhixuan Liang, Yiming Meng, Yusen Qin, Yichao Yan, XiaoKang Yang, Feng Yang, Lei Xu, Xinping Guan, Yao Mu
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 4.0（加权：具身智能 2.4，大模型 0.3，机器人 1.3）
- **关联关键词**: Multimodal, Agent, Robotics

#### 研究背景与动机

《Human, Meta-Human, Humanoid: One Small Step Toward Scaling Whole-Body Dexterous Humanoid Data from Third-Person Videos》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：现有方法仍面临挑战；任务本身具有较高难度；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系；引入数据集或数据收集流程；给出系统化方法或工具。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：达到作者报告的目标性能；实验或分析展示了方法有效性；结果验证了方案可行性。 可见文本未明确列出完整数据集名称。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Everyday activities offer a rich source of whole-body manipulation demonstrations for humanoid robots. A single third-person camera can capture how people coordinate their hands, shift their weight, and navigate obstacles as they manipulate objects. What would it take to turn these everyday observations into physically executable humanoid demonstrations? We present Human, Meta-Human, Humanoid, a three-stage framework for monocular video. First, Agent-Guided 4D Reconstruction (A4R) fits human and object motion using contact intervals identified by multimodal agents. Within each stable hold, a shared object-relative wrist pose lets clear frames constrain blurred or occluded ones. Second, Contact-Guided Whole-Body Retargeting (CWBR) maps contact regions to robot wrist targets and optimizes posture and foot placement for balance and clearance. Finally, Differentiable World-Model Control (DWMC) trains residual policies for tracking under load by differentiating through predicted object motion and contact. On 18 InterCap clips, A4R achieves a macro contact F1 of 0.941 versus 0.690 for CARI4D-Wild. Across six tasks, 85 of 125 videos yielded whole-body references. Tracking succeeded in 76.7% of 10,880 randomized MuJoCo trials without mid-episode object resets. Project updates will be posted at https://swjthedad.github.io/hmh/.

</details>

---

### [[20_Research/Papers/具身智能/BitVLA_on_an_Edge_FPGA_Ternary_Vision-Language-Action_Inference_End_to_End|BitVLA on an Edge FPGA: Ternary Vision-Language-Action Inference End to End]]

![[assets/2612.23092_first_page.png|800]]

- **arXiv**: [2612.23092](https://arxiv.org/abs/2612.23092)
- **PDF**: https://arxiv.org/pdf/2612.23092
- **详细分析**: [[20_Research/Papers/具身智能/BitVLA_on_an_Edge_FPGA_Ternary_Vision-Language-Action_Inference_End_to_End|BitVLA on an Edge FPGA: Ternary Vision-Language-Action Inference End to End]]
- **作者**: Sangram Rout
- **cs 子类**: cs.RO
- **归属领域**: 具身智能
- **相关领域**: 具身智能, 机器人, 大模型
- **相关性评分**: 2.4（加权：具身智能 1.8，大模型 0.1，机器人 0.5）
- **关联关键词**: LLM, Multimodal, Robotics

#### 研究背景与动机

《BitVLA on an Edge FPGA: Ternary Vision-Language-Action Inference End to End》归入 具身智能、机器人、大模型 方向。该论文围绕 Robotics 中的具体任务展开，重点关注方法在真实场景、复杂环境或高可靠性要求下的表现。从摘要和可见正文判断，研究动机主要来自：相关基准、数据或方法仍不充分；系统成本或推理开销是关键约束。当前为无 LLM 兜底摘要，未直接粘贴英文证据句。

#### 方法概述和架构

方法上，论文主要涉及：构建或使用基准评测体系。分析时应重点检查方法名称、输入输出、核心模块、训练或推理流程，以及这些模块如何服务于 具身智能、机器人、大模型 场景。由于当前未启用 LLM 深读，这里只给出结构化中文兜底，不保留英文原句。

#### 实验结果分析

实验结果方面，可见文本显示：实验或分析展示了方法有效性；通过评测分析了方法表现。 可见文本中出现的评测对象/数据集包括：BitNet, BitVLA, SmolVLA。 如果需要进一步判断价值，应继续核对原文中的主实验表、消融实验和失败案例。

<details>
<summary>完整摘要</summary>

Vision-language-action (VLA) models turn camera images and an instruction into robot actions, and are usually served on GPUs. Ternary (1.58-bit) weights make edge FPGAs a plausible target. We run BitVLA, a 2.82-billion-parameter ternary VLA, end to end on an AMD Kria KV260 board. Four fabric engines stream the ternary matrices from DDR, and an integer attention unit of our own serves both the language model and the vision encoder. The method rests on three rules. Every build must return its baseline's output bytes on the board. Every change of arithmetic becomes a new baseline, tied through a PC model and a GPU emulator to closed-loop task success. Every board run is preceded by a frozen prediction of its speed. One 8-action chunk takes 15.24 s and 96 J (module power), 51$\times$ faster than the board's CPU cores alone, and the deployed arithmetic solves 488 of 500 LIBERO-Spatial episodes in emulation, against the float reference's 483. To our knowledge this is the first ternary VLA run end to end on an FPGA.

</details>

---
